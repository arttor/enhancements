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
- [Changes required](#changes-required)
- [Notes on the design](#notes-on-the-design)
- [Alternatives considered](#alternatives-considered)
- [Open Questions](#open-questions)

## Summary

[IEP-6](06-storage-encryption.md) added volume encryption with a tenant-supplied key. It works, but the
key is static: `spec.encryption` is immutable, so a volume keeps the same key for its whole life.
Rotation was out of scope, and the only way to replace a key today is to create a second `Volume` with a
different key, copy the data across, and delete the first.

This proposal makes `spec.encryption` mutable and reports in `status` the key reference currently in
effect. Rotating is pointing the reference at a new `Secret`. A component that has to act on a rotation
compares the two, and resolves both to get the outgoing key and the incoming one.

## Motivation

**Key compromise.** A volume's encryption key can leak. It is stored in the API server and copied to
every host that runs the workload, so there is more than one way for that to happen. Audits have a
control for it: [BSI C5](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html),
the criteria catalogue German public-sector cloud use is assessed against, calls it CRY-13, "Handling of
Compromised Keys". Other regimes have equivalents.

> The cloud service provider manages the use of compromised cryptographic keys to ensure they are only
> used in controlled circumstances and solely for decryption [...]

**Why this needs an API change.** Recreating the volume, the only remedy today, costs downtime
proportional to the size of the data, a second copy of it for the duration, and a window in which the
leaked key still opens the original. Nothing cheaper is expressible: `spec.encryption` is immutable, so a
`Volume` cannot be pointed at a different key, and `VolumeStatus` says nothing about encryption, so
nothing records which key a volume is on — no component can tell that a rotation is wanted, and no user
can tell whether one happened. Nor can it be handled outside the API, because the `Volume` is the object
a tenant has and the object other components watch: rotation state kept in a provider-specific object, or
driven by a tool talking to a provider directly, sits where neither can see it, while the `Volume` goes
on advertising an encryption spec that no longer describes it.

### Goals

- Replace a `Volume`'s encryption key while it stays attached and its workload keeps running.
- Make the previous key unusable on that volume, once the replacement is proven to work.
- Make a rotation observable — what was asked for and what is actually true, both on the `Volume`.
- Keep the key tenant-supplied.

### Non-Goals

- Rotating the key of a `VolumeSnapshot`.
- Key sources other than a Kubernetes `Secret`. A follow-up IEP proposes KMS-backed sources.
- Re-encrypting volume data, or cryptographic erasure.
- Owning a rotation schedule or policy.

## Proposal

`spec.encryption` becomes mutable. `status` gains the key reference the volume is actually encrypted
with, which the volume provider sets once it has verified it. `status` also gains a condition reporting
whether the two agree.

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

To rotate, create a `Secret` holding the new key and point the `Volume` at it. The `Secret` has the same
shape IEP-6 defined, with the key under `encryptionKey`. While the rotation runs, `status` still names
the key that opens the volume:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret-2      # changed
status:
  state: Available                       # unchanged; the volume still works
  encryption:
    secretRef:
      name: encryption-key-secret        # still the key in effect
  conditions:
  - type: EncryptionKeyUpToDate
    status: "False"
    reason: RotationInProgress
```

When it completes, `status.encryption` names the new `Secret` and the condition returns to `True`. The
tenant then deletes the old `Secret`, removing the last stored copy of the retired key. The outgoing
`Secret` must exist until then, because the provider needs its key to install the replacement.

```mermaid
sequenceDiagram
    actor T as Tenant
    participant API as ironcore API
    participant VP as volumepoollet
    participant SP as volume provider
    participant V as volume

    T->>API: create Secret with the new key
    T->>API: point spec.encryption at it

    API-->>VP: reconcile triggered
    Note over VP: spec.encryption != status.encryption
    VP->>API: set EncryptionKeyUpToDate False
    Note over VP: read both Secrets
    VP->>SP: RotateVolumeEncryptionKey(current, desired)

    SP->>V: install the new key beside the old
    Note over V: both keys open the volume
    SP->>V: read back, confirm the new key opens it
    SP->>V: retire the old key

    VP->>SP: ListVolumes (periodic relist)
    SP-->>VP: encryption.key_ref = the new reference
    VP->>API: set status.encryption, condition True

    T->>API: delete the old Secret
```

## Changes required

**API** — [`storage.ironcore.dev/v1alpha1`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/api/storage/v1alpha1/volume_types.go). `spec.encryption`
stops being immutable, though encryption still cannot be enabled on an unencrypted `Volume` or disabled
on an encrypted one. `status.encryption` has the same shape as `spec.encryption`, and
`EncryptionKeyUpToDate` is the first `VolumeConditionType` the API defines. A `Volume` created before
this change has no recorded reference until its provider reports one, so how that is backfilled is left
to the implementation.

**Interface** — [`iri/apis/volume/v1alpha1`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/iri/apis/volume/v1alpha1/api.proto). The provider is
given both keys and reports which one is in effect. It never returns key material, so it reports an
identifier instead, which `volumepoollet` supplies and the provider treats as opaque. The call returns
once the provider has accepted the request rather than when the rotation has finished, so the reported
identifier is the only completion signal.

```diff
 service VolumeRuntime {
   rpc CreateVolume(CreateVolumeRequest) returns (CreateVolumeResponse) {};
   rpc ExpandVolume(ExpandVolumeRequest) returns (ExpandVolumeResponse) {};
+  rpc RotateVolumeEncryptionKey(RotateVolumeEncryptionKeyRequest)
+      returns (RotateVolumeEncryptionKeyResponse) {};
 }

 message EncryptionSpec {
   map<string, bytes> secret_data = 1;
+  // key_ref identifies the key this material was resolved from. Opaque to the
+  // provider, which stores it and reports it back in VolumeStatus.
+  string key_ref = 2;
 }

+message RotateVolumeEncryptionKeyRequest {
+  string volume_id = 1;
+  // A provider MUST NOT retire current until it has verified desired against the
+  // persisted volume, and MUST NOT report a key_ref it has not verified.
+  // The call is idempotent: at every point at least one of the two keys opens
+  // the volume, and repeating it continues the same rotation. If current is not
+  // the key the provider has in effect, it fails the call rather than guessing.
+  EncryptionSpec current = 2;
+  EncryptionSpec desired = 3;
+}
+
+message RotateVolumeEncryptionKeyResponse {}
+
+message EncryptionStatus {
+  string key_ref = 1;
+}
+
 message VolumeStatus {
   VolumeState state = 1;
   VolumeAccess access = 2;
   VolumeResources resources = 3;
+  EncryptionStatus encryption = 4;
 }
```

A provider that does not implement rotation returns `UNIMPLEMENTED`, which surfaces on the condition.

**Controllers.** [`volumepoollet`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/volumepoollet/controllers/volume_controller.go) drives the
rotation: when `spec.encryption` and `status.encryption` differ it resolves both `Secret`s, calls the new
method, and writes back what the provider
reports. [`machinepoollet`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go) resolves
the key from `status.encryption` rather than `spec.encryption`, so an attach during a rotation gets the
key that currently opens the volume, and treats an encryption change as an in-place volume update. Today
[only a size difference qualifies for one](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go#L358-L375)
and everything else detaches the disk, so without this a rotation detaches the volume from a running
machine. The source already carries a `// TODO: Add support for credential rotation` there.

**Providers.** A volume provider such as
[ceph-provider](https://github.com/ironcore-dev/ceph-provider) implements the new method and reports the
identifier it has in effect. Machine providers need no interface change, but libvirt-provider needs a fix:
it must apply the new key on a volume update, where today it stores the key without applying it.

## Notes on the design

**What happens to a machine while its volume is rotating?** Nothing, in almost every case. `machinepoollet`
uses `status.encryption`, which names the outgoing key until the rotation completes, and that key stays
installed throughout. An already running machine is unaffected too: it holds the volume's internal key
from when it opened the volume.

The exception is an attach landing between the provider retiring the outgoing key and the new `status`
reaching the API server. It gets the old key and fails, then is retried and succeeds. The user sees a
slower attach, not a failed one.

**Does this make more components hold the key, or hold it longer?** No.

| | has the key | for how long |
|---|---|---|
| `Secret` | always | until the tenant deletes it |
| volumepoollet | building a create or rotate call | the call — two keys instead of one during a rotation |
| volume provider | always | life of the volume, wrapped in its own store |
| machinepoollet | every attach reconcile | the call |
| hypervisor | while the volume is attached | until it is detached, surviving domain restarts |

## Alternatives considered

**A job-style rotation resource.** Rotation is requested by creating an object rather than by moving the
reference on the `Volume` — the shape
[csi-addons](https://github.com/csi-addons/kubernetes-csi-addons) uses for `ceph-csi`:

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

This still needs the same mutable `spec.encryption`, because something has to point the `Volume` at the
new `Secret` once the rotation succeeds, and the same IRI method. What it replaces is `status.encryption`:
progress lives on the rotation object instead. So the `Volume` can only answer which key it is on while
that object is kept, and a controller ends up writing to `spec` rather than to `status`.

Both can work. This proposal picks the declarative one, which fits the style of the rest of the ironcore
API.

## Open Questions

**Is encryption meant to be supported for snapshot-restored volumes and through the CSI driver, and
should that be settled here or separately?** Neither works today, and this proposal neither improves nor
worsens either.

- A `Volume` restored from an encrypted snapshot inherits the source volume's key and is rejected if it
  sets `spec.encryption`. The attach path reads the key from `spec.encryption`
  ([`machine_controller_volume.go#L185-L226`](https://github.com/ironcore-dev/ironcore/blob/288a2b0950a30b0a8e4d3a1574628428bdd16d49/poollet/machinepoollet/controllers/machine_controller_volume.go#L185)),
  so such a volume is attached with no key at all.
- `ironcore-csi-driver` has no encryption support; every `PersistentVolume` it provisions is plaintext.

To be fixed, both would need a key reference of their own. A restored volume needs one because
inheritance leaves it nothing to point at, and the driver needs one because it cannot create tenant key
material itself. That makes them adjacent to this proposal without being part of it, so the question is
whether the fix belongs here.
