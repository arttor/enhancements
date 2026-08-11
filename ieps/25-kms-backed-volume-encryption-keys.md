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

[IEP-6](06-storage-encryption.md) made a volume's encryption key a `Secret` in the ironcore API server,
and listed KMS support as a non-goal. That `Secret` is still the only key source ironcore has.

This proposal adds a second key source. A `Volume` may name a key held in an external key management
system, and a plugin outside ironcore turns that name into the key. No KMS-specific code enters the
repository.

## Motivation

**To encrypt a volume, a user has to give ironcore the key.** It is stored in an ordinary `Secret`, so it
lands in the API server's database and in every backup of that database. Holding other people's keys makes
ironcore a key store, and a key store is the component an audit expects to be certified. [BSI
C5](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Empfehlungen-nach-Angriffszielen/Cloud-Computing/Kriterienkatalog-C5/kriterienkatalog-c5_node.html),
the catalogue German public-sector cloud use is assessed against, asks for the opposite in CRY-10.01B:

> [...] ensuring separation of the key management system from the application and middleware layers [...]

The key should stay in a KMS the user trusts, which takes ironcore out of the key-store role.

**Why this needs an API change.** `spec.encryption` has one field and it is a `Secret` reference, so the
only key a `Volume` can name is one that has been copied into ironcore.

### Goals

- Let a `Volume` name a key held in an external KMS.
- Keep key material out of the ironcore API server.
- Ask the KMS for the key on every use, so revoking it there has effect.
- Keep KMS-specific code out of ironcore.
- Keep `secretRef` working as it does today.

### Non-Goals

- KMS backend implementations in the ironcore repository.
- A KMS supplied by a user rather than configured by the operator.
- Naming a KMS key on a `VolumeSnapshot`.
- Removing the copy of the key that a volume provider keeps for the life of the volume.
- Encryption through `ironcore-csi-driver`.

## Proposal

Three keys are involved. The rest of this document uses these three names and no others.

- **master key** — librbd creates it, keeps it inside the LUKS header at the front of the RBD image, and
  encrypts the disk data with it. No ironcore component ever sees it.
- **passphrase** — 32 bytes supplied by the user, which unlock the master key. Today the user puts it in a
  `Secret`.
- **KMS key** — the user's key inside an external KMS. It never leaves the KMS.

### Volume API

Today a `Volume` names the `Secret` that holds the passphrase. This proposal does not change that:

```yaml
spec:
  encryption:
    secretRef:
      name: encryption-key-secret
```

This proposal lets a `Volume` name a KMS key instead:

```yaml
spec:
  encryption:
    kmsKeyID: vault://team-a/volume-keys/db-primary?version=3   # mutually exclusive with secretRef
status:
  state: Available
  # status.encryption and the condition come from the key rotation proposal
  encryption:
    kmsID: vault-a        # the operator's default, pinned on first resolution
    kmsKeyID: vault://team-a/volume-keys/db-primary?version=3
  conditions:
  - type: EncryptionKeyUpToDate
    status: "True"
```

`kmsKeyID` is a string. ironcore never interprets it. `secretRef` becomes optional, and exactly one of
`secretRef` and `kmsKeyID` must be set. A `Volume` that uses a `Secret` behaves exactly as it does today,
and so does every component that reads such a `Volume`.

`kmsID` names one of the KMSes the operator has configured on the poollets. It may also be set in `spec`,
and when it is left out the operator's default applies. Either way the name in effect is pinned into
`status` the first time the key is resolved, so a `Volume` goes on meaning the same key after that default
changes.

The pair is the reference, and ironcore compares two of them byte for byte to tell whether the key changed.
Both halves matter: two KMS instances can each hold a key called `db-primary`, and only the `kmsID`
separates them.

### KMS plugin

KMS APIs come in two shapes. A **key-retrieval** KMS resolves a key by name and returns it. A
**key-wrapping** KMS never returns the key, and instead encrypts and decrypts data with it. Vault and Azure
Key Vault offer both. AWS KMS and a hardware security module are key-wrapping only.

The plugin interface. The `kmsID` picks which plugin to call, so it does not appear in the request:

```proto
service KMS {
  rpc GetKey(GetKeyRequest) returns (GetKeyResponse) {};
}

message GetKeyRequest {
  // the kmsKeyID from the Volume, verbatim
  string key_id = 1;
  // the Kubernetes namespace of that Volume, so a plugin serving more than one
  // namespace can refuse a key_id that does not belong to it
  string volume_namespace = 2;
}

message GetKeyResponse {
  // byte for byte as it would appear under encryptionKey in a Secret
  bytes passphrase = 1;
}
```

The call returns the passphrase because librbd takes a passphrase as an input parameter and cannot call a
KMS itself. ceph-provider passes it in when it writes the LUKS header, and QEMU's librbd passes it in again
every time it opens the image. So ironcore has to hold the passphrase, and a key-retrieval KMS is the only
kind it can use directly.

A key-wrapping KMS never hands a key back, so a plugin fronting one, such as AWS KMS, has to keep the
passphrase itself. It encrypts the passphrase with the KMS key once and stores the result somewhere of its
own, a Kubernetes `Secret` for example, then sends that ciphertext to the KMS to be decrypted on every
call. All of that is inside the plugin. ironcore sees only the passphrase.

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

    T->>API: Volume with spec.encryption.kmsKeyID
    API-->>VP: reconcile
    VP->>K: GetKey(kmsKeyID, volume namespace)
    K-->>VP: passphrase
    VP->>SP: CreateVolume with the passphrase and the kmsKeyID
    Note over SP: writes the LUKS header

    T->>API: Machine referencing that Volume
    API-->>MP: reconcile
    MP->>K: GetKey(kmsKeyID, volume namespace)
    K-->>MP: passphrase
    MP->>MPR: attach the volume with the passphrase
    Note over MPR: QEMU opens the image
```

### Installing a plugin

The operator installs the plugins and names them. A user may select one by name, and never supplies one.

The plugins run beside the poollets and share unix sockets with them: one set next to `volumepoollet`, and
one on every hypervisor next to `machinepoollet`. Filesystem permissions on a socket are the only control
over who may call the plugin behind it.

Each poollet is given one endpoint per KMS, named, and one of those names as the default:

```
--kms-endpoint=vault-a=unix:///var/run/ironcore/kms-vault-a.sock
--kms-endpoint=vault-b=unix:///var/run/ironcore/kms-vault-b.sock
--kms-default=vault-a
```

A `kmsID` that no poollet has an endpoint for leaves the volume unavailable, the way a missing `Secret`
does today. The names have to agree across the poollets that may serve a volume, because a machine can
schedule onto any hypervisor.

The operator gives each plugin the credential it uses to reach its KMS. That credential can reach every key
any host may need.

### Pools backed by another ironcore cluster

The `Volume` API above does not cover the broker case. `volumebroker` and `machinebroker` use IRI to
broker a `Volume` or a `Machine` into a second ironcore cluster. IRI carries the passphrase today, and a
broker copies that passphrase into a `Secret` in the second cluster. A broker that copied a KMS-resolved
passphrase into such a `Secret` would defeat the purpose of this proposal.

So the poollet sends the opaque key reference down with the passphrase, in the map the poollet already
sends, under the two reserved keys `kms.ironcore.dev/id` and `kms.ironcore.dev/keyID`. A broker reads
both reserved keys out of that map and copies each value into the second cluster as it stands.

IRI does not change. Both of its encryption fields are opaque maps already:

```proto
// unchanged, iri/apis/volume/v1alpha1/api.proto
message EncryptionSpec {
  map<string, bytes> secret_data = 1;      // the passphrase, plus the two reserved keys
}

// unchanged, iri/apis/machine/v1alpha1/api.proto
message VolumeConnection {
  map<string, bytes> encryption_data = 5;  // the passphrase, plus the two reserved keys
  // ...
}
```

No provider changes either. Each provider looks up `encryptionKey` and never enumerates the map, so the
two reserved keys pass through untouched.

The second cluster needs a KMS plugin installed, and that plugin has to point at the same KMS instance.
The same key reference then resolves to the same passphrase in both clusters.

## Alternatives considered

**A controller that copies KMS keys into `Secret`s.** The
[External Secrets Operator](https://github.com/external-secrets/external-secrets) does this today, and it
needs no ironcore change at all. Rejected for two reasons. The passphrase comes to rest in the API server,
which is what this proposal removes. And when the controller refreshes that `Secret` in place,
`spec.encryption` does not change while the passphrase behind it does, so ironcore cannot tell that the key
was replaced.
