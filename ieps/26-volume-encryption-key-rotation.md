---
title: Volume Encryption Key Rotation

iep-number: 26

creation-date: 2026-08-14

status: implementable

authors:
- "@arttor"
- "@Greenpepper15"

reviewers:
- "@gonzolino"
- "@SamiraBriongos"

---

# IEP-26: Volume Encryption Key Rotation

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [Volume API](#volume-api)
  - [Reconciliation](#reconciliation)
  - [Machines](#machines)
  - [Provider interface](#provider-interface)
  - [Pools backed by another ironcore cluster](#pools-backed-by-another-ironcore-cluster)
  - [Dependency on Ceph](#dependency-on-ceph)
- [Alternatives considered](#alternatives-considered)
- [Open Questions](#open-questions)

## Summary

[IEP-6](06-storage-encryption.md) added volume encryption with a user-supplied passphrase, and left rotation
out of scope. That passphrase is fixed for the life of the volume.

This proposal makes `spec.encryption` mutable and reports in `status` the passphrase reference currently in
effect. Rotating is pointing `spec.encryption` at a new `Secret`. `volumepoollet` compares `spec.encryption`
with the reference the volume provider reports, and triggers the rotation in the provider.

## Motivation

**Key compromise.** A volume's passphrase can leak. It is stored in the API server and copied to
every host that runs the workload, so there is more than one way for it to leak. Audits have a
control for key compromise. [BSI C5](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html),
the criteria catalogue German public-sector cloud use is assessed against, calls that control CRY-13,
"Handling of Compromised Keys". Other regimes have equivalents.

> The cloud service provider manages the use of compromised cryptographic keys to ensure they are only
> used in controlled circumstances and solely for decryption [...]

**Key lifecycle management.** C5 also asks for detailed records of each key from creation to destruction,
including any status changes (CRY-17.02B). Today no such record is accessible through the ironcore API.

**Why this needs an API change.** Replacing a passphrase today means replacing the volume. `spec.encryption`
is immutable, so the only route is to create a second `Volume` with the new passphrase, copy the data across,
and delete the original. That takes the workload down for as long as the copy runs, needs room for a second
copy of the data, and leaves the compromised passphrase opening the data until the original `Volume` is gone.

### Goals

- Replace a `Volume`'s passphrase while the `Volume` stays attached and its workload keeps running.
- Make the previous passphrase unusable on the `Volume`, once the replacement is proven to work.
- Make a rotation observable on the `Volume`: what was asked for, and what is actually in effect.
- Keep the passphrase user-supplied.

### Non-Goals

- Rotating the passphrase of a `VolumeSnapshot`.
- Key sources other than a Kubernetes `Secret`. A follow-up IEP proposes KMS-backed sources.
- Re-encrypting volume data, or cryptographic erasure. The DEK never changes, so a leaked DEK, or a retired
  passphrase together with an old copy of the LUKS header, still opens the data.
- Owning a rotation schedule or policy.

## Proposal

Two keys are involved, and only one of them rotates. The rest of this document uses these two names.

- **DEK**, the data encryption key. librbd creates it, keeps it in the LUKS header at the front of the
  RBD image, and encrypts the disk data with it. The DEK never leaves librbd: ceph-provider, volumepoollet
  and machinepoollet never handle it. A rotation never touches it.
- **Passphrase**, supplied by the user, which unlocks the DEK through a LUKS keyslot. The user puts the
  passphrase in a `Secret`, and `spec.encryption` names that `Secret`. The passphrase is what rotates.

### Volume API

A `Volume` that has never rotated:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret
status:
  state: Available
  encryption:
    secretRef:
      name: encryption-key-secret
  conditions:
  - type: EncryptionKeyUpToDate
    status: "True"
```

To rotate, create a `Secret` holding the new passphrase and point the `Volume` at that `Secret`. The new
`Secret` has the same shape IEP-6 defined, with the passphrase under `encryptionKey`. While the rotation
runs, `status` still names the passphrase in effect:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret-2      # changed
status:
  state: Available                       # unchanged; the volume still works
  encryption:
    secretRef:
      name: encryption-key-secret        # still the passphrase in effect
  conditions:
  - type: EncryptionKeyUpToDate
    status: "False"
    reason: RotationInProgress
```

`status.encryption` changes once the provider has verified that the new passphrase opens the volume, and
the condition returns to `True`. The user then deletes the old `Secret`, removing the last stored copy of the
retired passphrase. The old `Secret` must exist until the rotation completes. Until then `status.encryption`
still names the old `Secret`, and a machine that attaches the volume uses the old passphrase.

If a rotation fails, the condition stays `False` with reason `RotationFailed` and a message, and the volume
keeps working with the old passphrase.

The `Secret` reference is the only part of `spec.encryption` that may change. Encryption cannot be enabled on
an unencrypted `Volume`, or disabled on an encrypted `Volume`.

### Reconciliation

The provider is the source of truth for which passphrase is in effect. It keeps the passphrase that opens the
volume, stores the `Secret` reference with it, and reports the reference in `ListVolumes`. A rotation request
therefore carries only the new passphrase.

`volumepoollet` never reads `status.encryption` to decide anything. It compares `spec.encryption` with the
reference the provider reports, the same way a resize compares `spec.resources` with what the provider reports.
It writes `status.encryption` from that report. A lost status write therefore heals on the next relist.
If the provider reports no reference, as for volumes created before this IEP, `volumepoollet` treats the
`Secret` in `spec.encryption` as the one in effect.

```mermaid
sequenceDiagram
    actor T as User
    participant API as ironcore API
    participant VP as volumepoollet
    participant SP as volume provider
    participant V as volume

    T->>API: create Secret with the new passphrase
    T->>API: point spec.encryption at the new Secret

    API-->>VP: reconcile triggered
    Note over VP: spec.encryption != reference reported by the provider
    VP->>API: set EncryptionKeyUpToDate False
    Note over VP: resolve the new Secret to a passphrase
    VP->>SP: RotateVolumeEncryptionKey(new passphrase)

    SP->>V: install the new passphrase beside the old
    Note over V: both passphrases open the volume
    SP->>V: confirm the new passphrase opens it
    SP->>V: retire the old passphrase
    Note over SP: store the new reference

    VP->>SP: ListVolumes (periodic relist)
    SP-->>VP: encryption.key_ref = the new reference
    VP->>API: set status.encryption, condition True

    T->>API: delete the old Secret
```

Checking a passphrase is expensive, so the provider does not check it on every reconcile. It compares
references, and checks passphrases only during a rotation.

The provider follows the add, verify, remove order of
[`cryptsetup luksChangeKey`](https://man7.org/linux/man-pages/man8/cryptsetup-luksChangeKey.8.html), so
that at every step at least one known passphrase opens the volume. It verifies the new passphrase without
disturbing a machine that has the volume attached, and a failed rotation must leave the LUKS header usable.
`RotateVolumeEncryptionKey` must be idempotent: a call can repeat after a crash, or arrive twice for the same
rotation.

### Machines

`machinepoollet` needs two changes.

First, `machinepoollet` reads the passphrase for an attach from `status.encryption` instead of
`spec.encryption`. During a rotation, `spec.encryption` already names the new passphrase, but the volume can
still only be opened with the old one. `status.encryption` names the passphrase that opens the volume right now.
Some volumes have no `status.encryption`, for example volumes created before this IEP. For those volumes,
`machinepoollet` reads the passphrase from `spec.encryption`, as it does today.

Second, when `status.encryption` changes, `machinepoollet` sends the new passphrase to the machine runtime with
`UpdateVolume`. The volume stays attached to the machine. The machine runtime stores the new passphrase, so that
the next start of the machine uses it. The machine runtime then returns the new passphrase in `ListMachines`.
This tells `machinepoollet` that the update is done, so it does not send it again.

A running machine keeps working during a rotation. The machine loaded the DEK when the volume was attached, and
a rotation does not change the DEK.


### Provider interface

These are the changes the API change forces on IRI, the interface between the poollets and the providers.

```diff
 // iri/apis/volume/v1alpha1/api.proto
 service VolumeRuntime {
   rpc CreateVolume(CreateVolumeRequest) returns (CreateVolumeResponse) {};
   rpc ExpandVolume(ExpandVolumeRequest) returns (ExpandVolumeResponse) {};
+  rpc RotateVolumeEncryptionKey(RotateVolumeEncryptionKeyRequest)
+      returns (RotateVolumeEncryptionKeyResponse) {};
 }

+message RotateVolumeEncryptionKeyRequest {
+  string volume_id = 1;
+  EncryptionSpec encryption = 2;
+}
+
+message RotateVolumeEncryptionKeyResponse {}
+
 message EncryptionSpec {
   map<string, bytes> secret_data = 1;
+  KeyRef key_ref = 2;
 }

+message KeyRef {
+  string secret_name = 1;
+}
+
+message EncryptionStatus {
+  // the passphrase reference the provider has installed and verified, reported by ListVolumes
+  KeyRef key_ref = 1;
+}
+
 message VolumeStatus {
   VolumeState state = 1;
   VolumeAccess access = 2;
   VolumeResources resources = 3;
+  EncryptionStatus encryption = 4;
 }
```

### Pools backed by another ironcore cluster

A `VolumePool` can be backed by a second ironcore cluster instead of by storage hardware. A `MachinePool` can be
backed by a second ironcore cluster in the same way. In both cases a broker runs as a sidecar in the first
cluster. The broker receives the IRI calls and creates the matching objects in the second cluster. The two cases
are independent: the volumes and the machines can be in different clusters.

**Volume pools.**
[`volumebroker`](https://github.com/ironcore-dev/brokers/tree/33c67dbe0f3553551f95d9c2e8e4e1483bbcc9a2/volumebroker)
is the broker for volume pools. It uses the same IRI method defined above for key rotation. The `Volume`
resource is updated in both clusters, but the LUKS header changes only once, in the provider of the second
cluster.

```mermaid
sequenceDiagram
    participant VP1 as volumepoollet
    participant B as volumebroker
    participant API2 as ironcore API (second cluster)
    participant VP2 as volumepoollet (second cluster)
    participant SP as volume provider

    VP1->>B: RotateVolumeEncryptionKey(new passphrase)
    B->>API2: create Secret with the new passphrase
    B->>API2: point spec.encryption at the new Secret
    Note over B,API2: key_ref crosses unchanged

    API2-->>VP2: reconcile triggered
    Note over VP2: spec.encryption != reference reported by the provider
    Note over VP2: resolve the new Secret to a passphrase
    VP2->>SP: RotateVolumeEncryptionKey(new passphrase)
    Note over SP: the only change to the LUKS header
    VP2->>API2: set status.encryption, condition True

    VP1->>B: ListVolumes (periodic relist)
    B->>API2: read the brokered Volume
    Note over B: rotation complete
    B->>API2: delete the old Secret
    B-->>VP1: encryption.key_ref = the new reference
```

**Machine pools.**
[`machinebroker`](https://github.com/ironcore-dev/brokers/tree/33c67dbe0f3553551f95d9c2e8e4e1483bbcc9a2/machinebroker)
is the broker for machine pools. When `machinepoollet` in the first cluster sends a new passphrase with
`UpdateVolume`, `machinebroker` updates the passphrase that the second cluster uses for this volume. It then
returns the new passphrase in `ListMachines`, like any other machine runtime. The `machinepoollet` of the second
cluster sees that the passphrase changed, and sends it to its own machine runtime with `UpdateVolume`.

The LUKS header does not change in this flow. Only the provider of the volume changes the LUKS header.

### Dependency on Ceph

librbd currently has no way to add or remove a LUKS keyslot. Rotation on Ceph depends on that being added to
librbd, which is planned work upstream.

## Alternatives considered

**A job-style rotation resource.** Rotation is requested by creating an object rather than by moving the
reference on the `Volume`. [csi-addons](https://github.com/csi-addons/kubernetes-csi-addons) uses that
shape for `ceph-csi`:

```yaml
apiVersion: storage.ironcore.dev/v1alpha1
kind: VolumeEncryptionKeyRotation
metadata:
  name: rotate-db-primary
spec:
  volumeRef:
    name: db-primary
  secretRef:
    name: encryption-key-secret-2
status:
  state: Succeeded
```

A rotation resource still needs the same mutable `spec.encryption` and the same IRI method, because something
has to point the `Volume` at the new `Secret` once the rotation succeeds. What a rotation resource replaces is
`status.encryption`: progress lives on the rotation object instead. So the `Volume` can only answer which
passphrase it is on while that object is kept, and a controller ends up writing to `spec` rather than to `status`.

A rotation resource and a mutable `spec.encryption` can both work. This proposal picks the mutable
`spec.encryption`, which fits the style of the rest of the ironcore API.

**A user key wrapping the passphrase.** A key the user owns wraps the passphrase, and rotating the user key
only re-wraps it, without touching the LUKS header or the storage backend. That decouples user-key rotation
from the Ceph dependency above. It needs a migration of existing volumes and does not remove the need to
rotate the passphrase, which a compromised host leaks. It is left to the KMS follow-up IEP.

## Open Questions

**What is the current state and plan for volume encryption on snapshots and through the CSI driver, and
should this proposal take them into account?**

- A `Volume` restored from an encrypted snapshot has no `spec.encryption` of its own, and uses the passphrase
  of the volume the snapshot came from.
- `ironcore-csi-driver` has no encryption support.
