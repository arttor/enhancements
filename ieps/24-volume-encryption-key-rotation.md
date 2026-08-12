---
title: Volume Encryption Key Rotation

iep-number: TBD

creation-date: 2026-08-07

status: implementable

authors:
- "@TBD"

reviewers:
- "@TBD"

---

# IEP-TBD: Volume Encryption Key Rotation

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [Volume API](#volume-api)
  - [Provider interface](#provider-interface)
  - [Where the KEK is held](#where-the-kek-is-held)
  - [Pools backed by another ironcore cluster](#pools-backed-by-another-ironcore-cluster)
- [Alternatives considered](#alternatives-considered)
- [Open Questions](#open-questions)

## Summary

[IEP-6](06-storage-encryption.md) added volume encryption with a user-supplied key, and left rotation out
of scope. That key is fixed for the life of the volume.

This proposal makes `spec.encryption` mutable and reports in `status` the key reference currently in
effect. Rotating is pointing the reference at a new `Secret`. A component that has to act on a rotation
compares the two, and resolves both to get the outgoing key and the incoming one.

## Motivation

**Key compromise.** A volume's encryption key can leak. It is stored in the API server and copied to
every host that runs the workload, so there is more than one way for that to happen. Audits have a
control for it. [BSI C5](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html),
the criteria catalogue German public-sector cloud use is assessed against, calls it CRY-13, "Handling of
Compromised Keys". Other regimes have equivalents.

> The cloud service provider manages the use of compromised cryptographic keys to ensure they are only
> used in controlled circumstances and solely for decryption [...]

**Why this needs an API change.** `spec.encryption` is immutable, so a `Volume` cannot be pointed at a
different key. The only way to replace a key today is to create a second `Volume` with the new key, copy
the data across, and delete the first. That takes the workload down for as long as the copy runs, needs
room for a second copy of the data, and leaves the compromised key opening the data until the first
`Volume` is gone.

### Goals

- Replace a `Volume`'s encryption key while it stays attached and its workload keeps running.
- Make the previous key unusable on that volume, once the replacement is proven to work.
- Make a rotation observable on the `Volume`: what was asked for, and what is actually in effect.
- Keep the key user-supplied.

### Non-Goals

- Rotating the key of a `VolumeSnapshot`.
- Key sources other than a Kubernetes `Secret`. A follow-up IEP proposes KMS-backed sources.
- Re-encrypting volume data, or cryptographic erasure.
- Owning a rotation schedule or policy.

## Proposal

Two keys are involved, and only one of them rotates. The rest of this document uses these two names.

- **DEK**, the data encryption key. librbd creates it, keeps it inside the LUKS header at the front of the
  RBD image, and encrypts the disk data with it. No ironcore component ever sees it, and a rotation never
  touches it.
- **KEK**, the key encryption key. 32 bytes supplied by the user, which unlock the DEK. The user puts it in
  a `Secret`, and `spec.encryption` names that `Secret`. This is what rotates.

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

To rotate, create a `Secret` holding the new KEK and point the `Volume` at it. The `Secret` has the same
shape IEP-6 defined, with the KEK under `encryptionKey`. While the rotation runs, `status` still names the
KEK in effect:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret-2      # changed
status:
  state: Available                       # unchanged; the volume still works
  encryption:
    secretRef:
      name: encryption-key-secret        # still the KEK in effect
  conditions:
  - type: EncryptionKeyUpToDate
    status: "False"
    reason: RotationInProgress
```

The provider sets `status.encryption` once it has verified the new KEK opens the volume, and the condition
returns to `True`. The user then deletes the old `Secret`, removing the last stored copy of the retired
KEK. The outgoing `Secret` must exist until then, because the provider needs the outgoing KEK to install
the replacement.

The KEK reference is the only part of `spec.encryption` that may change. Encryption cannot be enabled on
an unencrypted `Volume`, or disabled on an encrypted one.

```mermaid
sequenceDiagram
    actor T as User
    participant API as ironcore API
    participant VP as volumepoollet
    participant SP as volume provider
    participant V as volume

    T->>API: create Secret with the new KEK
    T->>API: point spec.encryption at it

    API-->>VP: reconcile triggered
    Note over VP: spec.encryption != status.encryption
    VP->>API: set EncryptionKeyUpToDate False
    Note over VP: read both Secrets
    VP->>SP: RotateVolumeEncryptionKey(current, desired)

    SP->>V: install the new KEK beside the old
    Note over V: both KEKs open the volume
    SP->>V: read back, confirm the new KEK opens it
    SP->>V: retire the old KEK

    VP->>SP: ListVolumes (periodic relist)
    SP-->>VP: encryption.key_ref = the new reference
    VP->>API: set status.encryption, condition True

    T->>API: delete the old Secret
```

[`volumepoollet`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/volumepoollet/controllers/volume_controller.go) drives the rotation. When
`spec.encryption` and `status.encryption` differ it resolves both `Secret`s, calls the provider, and
writes back what the provider reports.

[`machinepoollet`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go) changes in two ways. It
resolves the attach KEK from `status.encryption` rather than `spec.encryption`, so an attach during a
rotation gets the KEK currently in effect. And it treats an encryption change as an in-place
volume update. Today [only a size difference qualifies for one](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go#L358-L375)
and everything else detaches the disk, so without that second change a rotation detaches the volume from a
running machine. The source already carries a `// TODO: Add support for credential rotation` there.

### Provider interface

The provider is given both KEKs and reports which one is in effect. It never returns a KEK, so it
reports an identifier instead. `volumepoollet` supplies that identifier, and the provider treats it as
opaque. The call returns once the provider has accepted the request rather than when the rotation has
finished, so the reported identifier is the only completion signal.

```diff
 // iri/apis/volume/v1alpha1/api.proto
 service VolumeRuntime {
   rpc CreateVolume(CreateVolumeRequest) returns (CreateVolumeResponse) {};
   rpc ExpandVolume(ExpandVolumeRequest) returns (ExpandVolumeResponse) {};
+  rpc RotateVolumeEncryptionKey(RotateVolumeEncryptionKeyRequest)
+      returns (RotateVolumeEncryptionKeyResponse) {};
 }

 // VolumeSpec.encryption, already carried by CreateVolume
 message EncryptionSpec {
   map<string, bytes> secret_data = 1;
+  // key_ref identifies the KEK held in secret_data. Opaque to the provider,
+  // which stores it and reports it back in VolumeStatus. Brokers pass it
+  // through unchanged.
+  KeyRef key_ref = 2;
 }

+message KeyRef {
+  // the Secret named by spec.encryption.secretRef
+  string secret_name = 1;
+}
+
+message RotateVolumeEncryptionKeyRequest {
+  string volume_id = 1;
+  // A provider MUST NOT retire current until it has verified desired against the
+  // persisted volume, and MUST NOT report a key_ref it has not verified.
+  // The call is idempotent: at every point at least one of the two KEKs opens
+  // the volume, and repeating it continues the same rotation. If current is not
+  // the KEK the provider has in effect, it fails the call.
+  EncryptionSpec current = 2;
+  EncryptionSpec desired = 3;
+}
+
+message RotateVolumeEncryptionKeyResponse {}
+
+message EncryptionStatus {
+  KeyRef key_ref = 1;
+}
+
 // Volume.status, reported by ListVolumes
 message VolumeStatus {
   VolumeState state = 1;
   VolumeAccess access = 2;
   VolumeResources resources = 3;
+  EncryptionStatus encryption = 4;
 }
```

A provider that does not implement rotation returns `UNIMPLEMENTED`, which surfaces on the condition.
Machine providers need no interface change. libvirt-provider must apply the new KEK on a volume update;
today it stores the KEK without applying it.

A machine whose volume is rotating is unaffected. It holds the DEK, which
a rotation does not change. An attach during a rotation uses the outgoing KEK, which stays installed until
the rotation completes. The one exception is an attach that lands between the provider retiring the
outgoing KEK and the new `status` reaching the API server. It fails, is retried, and succeeds. The user
sees a slower attach, not a failed one.

### Pools backed by another ironcore cluster

[`volumebroker` and `machinebroker`](https://github.com/ironcore-dev/ironcore/tree/288a2b0950a30b0a8e4d3a1574628428bdd16d49/broker)
serve a pool by brokering the volume into a second ironcore cluster, where a second poollet and a real
provider handle it. A broker never sees the `Volume` object. It receives IRI calls, and the
`EncryptionSpec` in those calls carries the KEK bytes, not the name of the `Secret` the first cluster read
them from. So the broker stores those bytes in a `Secret` of its own, under a generated name, and points
the brokered `Volume` at that. The two clusters hold the same KEK under two different names.

Two components change here, and IRI does not. `volumebroker` implements `RotateVolumeEncryptionKey`: it
writes the incoming KEK to a second `Secret`, repoints the brokered `Volume` at it, and the second cluster
then runs the rotation described above against its own provider. It deletes the outgoing `Secret` once
that completes, because the user cannot reach it. `machinebroker` sets `status.encryption` on the
`Volume`s it creates, which `machinepoollet` now reads in place of `spec.encryption`.

```mermaid
sequenceDiagram
    participant VP1 as volumepoollet
    participant B as volumebroker
    participant API2 as ironcore API (second cluster)
    participant VP2 as volumepoollet (second cluster)
    participant SP as volume provider

    VP1->>B: RotateVolumeEncryptionKey(current, desired)
    B->>API2: create Secret with the incoming KEK
    B->>API2: point spec.encryption at it
    Note over B,API2: key_ref crosses unchanged

    Note over VP2: spec.encryption != status.encryption
    VP2->>SP: RotateVolumeEncryptionKey(current, desired)
    Note over SP: installs, verifies, retires
    VP2->>API2: set status.encryption, condition True

    B->>API2: delete the outgoing Secret
    VP1->>B: ListVolumes (periodic relist)
    B-->>VP1: encryption.key_ref = the new reference
```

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

This still needs the same mutable `spec.encryption` and the same IRI method, because something has to
point the `Volume` at the new `Secret` once the rotation succeeds. What it replaces is
`status.encryption`: progress lives on the rotation object instead. So the `Volume` can only answer which
KEK it is on while that object is kept, and a controller ends up writing to `spec` rather than to
`status`.

Both can work. This proposal picks the declarative one, which fits the style of the rest of the ironcore
API.

## Open Questions

**Should encryption be fixed for snapshot-restored volumes and for the CSI driver, and should that happen
here or separately?** Neither path works today, and this proposal changes neither.

- A `Volume` restored from an encrypted snapshot inherits the source volume's KEK and is rejected if it
  sets `spec.encryption`. The attach path reads the KEK from `spec.encryption`
  ([`machine_controller_volume.go#L185-L226`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go#L185)),
  so such a volume is attached with no KEK at all.
- `ironcore-csi-driver` has no encryption support; every `PersistentVolume` it provisions is plaintext.

Fixing either one means giving it a KEK reference of its own. A restored volume needs one because
inheritance leaves it nothing to point at. The CSI driver needs one because it cannot create the user's
KEK itself. Both are adjacent to this proposal without being part of it.
