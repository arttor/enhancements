---
title: KMS-backed Volume Encryption Keys

iep-number: TBD

creation-date: 2026-08-10

status: implementable

authors:
- "@TBD"

reviewers:
- "@TBD"

---

# IEP-TBD: KMS-backed Volume Encryption Keys

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [Volume API](#volume-api)
  - [KMS plugin](#kms-plugin)
  - [Installing a plugin](#installing-a-plugin)
  - [Pools backed by another ironcore cluster](#pools-backed-by-another-ironcore-cluster)
- [Alternatives considered](#alternatives-considered)

## Summary

[IEP-6](06-storage-encryption.md) added volume encryption with a user-supplied key, held in a `Secret` in
the ironcore API server, and listed KMS support as a non-goal. A `Secret` is still the only place a
`Volume` can name its key.

This proposal lets a `Volume` name a key held in an external key management system instead. A plugin
outside ironcore resolves that name to the key the volume needs. No KMS-specific code enters the
repository.

## Motivation

**To encrypt a volume, a user has to give ironcore the key.** It is stored in an ordinary `Secret`, so it
lands in the API server's database and in every backup of that database. Holding other people's keys makes
ironcore a key store, and a key store is the component an audit expects to be certified. [BSI
C5](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html),
the catalogue German public-sector cloud use is assessed against, asks for the opposite in CRY-10.01B:

> [...] ensuring separation of the key management system from the application and middleware layers [...]

A KMS the user trusts should hold that key, or hold the key that wraps it. Either way ironcore stops being
the key store.

**Why this needs an API change.** `spec.encryption` has one field and it is a `Secret` reference, so the
only key a `Volume` can name is one that has been copied into ironcore.

### Goals

- Let a `Volume` name its encryption key in an external KMS rather than in a `Secret`.
- Keep that key out of the ironcore API server.
- Resolve the key through the KMS on every create and every attach, so revoking access there prevents
  further attachments.
- Keep KMS-specific code out of ironcore.
- Keep `secretRef` working as it does today.

### Non-Goals

- KMS backend implementations in the ironcore repository.
- A KMS supplied by a user rather than configured by the operator.
- Naming a KMS key on a `VolumeSnapshot`.
- Removing the copy of the key that a volume provider keeps for the life of the volume.
- Encryption through `ironcore-csi-driver`.

## Proposal

Three keys are involved. The rest of this document uses these three names.

- **DEK**, the data encryption key. librbd creates it, keeps it inside the LUKS header at the front of the
  RBD image, and encrypts the disk data with it. No ironcore component ever sees it.
- **KEK**, the key encryption key. 32 bytes supplied by the user, which unlock the DEK. Today the user puts
  it in a `Secret` under `encryptionKey`.
- **KMS key**, the user's own key inside an external KMS, never stored in the ironcore API server.
  Depending on the KMS it is either the KEK itself, or a second key that wraps the KEK.

### Volume API

Today a `Volume` names the `Secret` that holds the KEK. This proposal does not change that:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret
```

A `Volume` may name a key in a KMS instead:

```yaml
spec:
  encryption:
    kmsID: vault-a                                              # names a KMS plugin
    kmsKeyID: vault://team-a/volume-keys/db-primary?version=3   # mutually exclusive with secretRef
status:
  state: Available
  # status.encryption and EncryptionKeyUpToDate come from the key rotation proposal
  encryption:
    kmsID: vault-a
    kmsKeyID: vault://team-a/volume-keys/db-primary?version=3
  conditions:
  - type: EncryptionKeyUpToDate
    status: "True"
```

Exactly one of `secretRef` and the `kmsID`/`kmsKeyID` pair is set, so `secretRef` becomes optional, and
`kmsID` and `kmsKeyID` are set together. A `Volume` that names a `Secret` behaves exactly as it does today,
and so does every component that reads one.

`kmsID` names a KMS plugin. `kmsKeyID` names the KMS key, and is a string that ironcore never interprets.
`kmsID` and `kmsKeyID` together are the reference, and ironcore does one thing with a reference: it compares
it to another for equality. Two KMS instances can each hold a key called `db-primary`, and only `kmsID`
tells those instances apart.

Moving an already encrypted volume onto a KMS key is a rotation, and the
[key rotation proposal](24-volume-encryption-key-rotation.md) covers it with nothing added. `volumepoollet`
resolves the outgoing reference, asks the plugin for the incoming KEK, and the volume provider installs a
keyslot without learning that the source changed.

### KMS plugin

KMS APIs come in two shapes that differ in what they do with the KEK. A **key-retrieval** KMS stores the KEK
and returns it by name. A **key-wrapping** KMS never releases the KMS key, and wraps and unwraps the KEK with
it instead. Vault offers both shapes. Azure Key Vault keys, AWS KMS and a hardware security module are
key-wrapping only.

A plugin resolves a reference to a KEK. `kmsID` selects which plugin to call, so `kmsID` is not in the
request:

```proto
service KMS {
  rpc GetKey(GetKeyRequest) returns (GetKeyResponse) {};
}

message GetKeyRequest {
  // the kmsKeyID from the Volume, verbatim
  string key_id = 1;
  // the Kubernetes namespace of that Volume, so a plugin serving more than one
  // namespace can refuse a key_id that does not belong to that namespace
  string volume_namespace = 2;
}

message GetKeyResponse {
  // byte for byte as it would appear under encryptionKey in a Secret
  bytes kek = 1;
}
```

The call returns the KEK because librbd requires the KEK value as an input parameter. ceph-provider passes it
in when it writes the LUKS header. QEMU's librbd passes it in again every time it opens the image. So a
poollet has to hold the KEK, and a key-retrieval KMS is the only shape a poollet can use unaided.

A plugin fronting a key-wrapping KMS stores the wrapped KEK itself. The plugin has the KMS wrap the KEK once
and puts the result somewhere of its own, a Kubernetes `Secret` for example. On every later call the plugin
sends that wrapped KEK to the KMS and gets the KEK back. ironcore never sees the wrapped KEK.

Generating a KEK inside ironcore and storing it wrapped would let a key-wrapping KMS be used without a plugin
holding anything, but that approach does not generalise. ceph-provider already works that way, wrapping every
KEK it persists under a local key given by `--ceph-kek-path`. The machine provider cannot reach
ceph-provider's store, and it needs the same KEK on every attach.

The flow with a KMS in it:

```mermaid
sequenceDiagram
    actor T as User
    participant API as ironcore API
    participant VP as volumepoollet
    participant MP as machinepoollet
    participant K as KMS plugin
    participant SP as volume provider
    participant MPR as machine provider

    T->>API: Volume with spec.encryption.kmsID and kmsKeyID
    API-->>VP: reconcile
    Note over VP,K: kmsID selects the plugin
    VP->>K: GetKey(kmsKeyID, volume namespace)
    K-->>VP: KEK
    VP->>SP: CreateVolume with the KEK and the reference
    Note over SP: writes the LUKS header

    T->>API: Machine referencing that Volume
    API-->>MP: reconcile
    MP->>K: GetKey(kmsKeyID, volume namespace)
    K-->>MP: KEK
    MP->>MPR: attach the volume with the KEK
    Note over MPR: QEMU opens the image
```

### Installing a plugin

The operator installs the plugins and names them. A user selects one by name and never supplies one.

The plugins run beside the poollets and are reached over unix sockets. One set runs next to
`volumepoollet`. One runs on every hypervisor, next to `machinepoollet`.

Each poollet takes one named endpoint per KMS:

```
--kms-endpoint=vault-a=unix:///var/run/ironcore/kms-vault-a.sock
--kms-endpoint=vault-b=unix:///var/run/ironcore/kms-vault-b.sock
```

A `kmsID` that `volumepoollet` has no endpoint for leaves the volume unavailable, the way a missing `Secret`
does today. The names have to agree across every poollet that may serve a volume, because a machine can
schedule onto any hypervisor.

Filesystem permissions on a socket decide who may call the plugin behind that socket. The `volume_namespace`
in the request lets a plugin refuse a `key_id` that does not belong to that namespace.

The operator gives each plugin a credential that can reach every key any volume that poollet serves may name.

### Pools backed by another ironcore cluster

`volumebroker` and `machinebroker` serve a pool by brokering a `Volume` or a `Machine` into a second
ironcore cluster. IRI carries the KEK bytes, so a broker writes them into a `Secret` in that cluster and
points the brokered `Volume` at that `Secret`. A broker doing that with a KMS-resolved KEK would put the key
back into an API server, which is what this proposal removes.

So the reference travels down beside the KEK, and the broker sets the reference on the `Volume` it creates
instead of writing a `Secret`. The key rotation proposal already adds `key_ref` to the volume side of IRI for
the same reason, with one source in `key_ref`. This proposal adds a second source, and adds `key_ref` to the
machine side:

```diff
 // iri/apis/volume/v1alpha1/api.proto
 // KeyRef comes from the key rotation proposal
 message KeyRef {
   string secret_name = 1;
+  // exactly one of secret_name and kms is set
+  KMSKey kms = 2;
 }

+message KMSKey {
+  string id = 1;        // the kmsID from the Volume
+  string key_id = 2;    // the kmsKeyID from the Volume, verbatim
+}
```

```diff
 // iri/apis/machine/v1alpha1/api.proto
 message VolumeConnection {
   map<string, bytes> encryption_data = 5;
   int64 effective_storage_bytes = 6;
+  KeyRef key_ref = 7;
 }
```

`KeyRef` is declared in both the volume and machine packages, as those runtimes already declare their
encryption fields separately.

A volume provider goes on doing what the key rotation proposal gives a volume provider to do with `key_ref`,
which is store it and report it back. The volume provider never looks inside.

The second cluster needs a plugin installed under the same name, pointing at the same KMS. The same
reference then resolves to the same KEK in both clusters.

## Alternatives considered

**A controller that copies the KEK out of the KMS into a `Secret`.** The
[External Secrets Operator](https://github.com/external-secrets/external-secrets) does this today, and it
needs no ironcore change at all. Rejected for two reasons. The KEK comes to rest in the API server, which
is what this proposal removes. And when the controller refreshes that `Secret` in place, `spec.encryption`
does not change while the KEK behind it does, so ironcore cannot tell that the KEK was replaced.
