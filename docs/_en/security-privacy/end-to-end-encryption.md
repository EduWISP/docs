---
title: End-to-end encryption (design draft)
parent: Security & privacy
nav_order: 9
---

# End-to-end encryption: design draft

> **Draft, to be reviewed.** This is the technical design for [ADR-0032](/docs/decisioni/0032-cifratura-da-capo-a-capo/), written on 27 December 2026. No code yet. Before use with real data it needs the **external cryptographic review** the ADR requires. Questions for reviewers are at the end. The Italian page is the reference.

## Goal

Whoever administers or hosts the family server must not be able to read or forge family-control data: location, app usage and app list, places, contacts, requests and rules. The server stores and relays encrypted blobs it cannot open.

Out of scope, and to be declared: **metadata** (who, when, how big), anyone holding an unlocked phone, and a modified app installed instead of the real one (covered by signed updates, ADR-0034, and reproducible builds).

## Principles

- **No home-made cryptography.** Only standard constructions with public specifications and test vectors, from maintained free libraries.
- **Same library wherever possible:** [Tink](https://github.com/tink-crypto) (Apache-2.0) for Java/Kotlin, Go and Python. On iPhone, when it comes (ADR-0014), Apple CryptoKit implements the same standard constructions, so formats stay compatible. Nothing an app store could forbid.
- **The server does no new cryptography:** it stores opaque blobs.

## Constructions

| Use | Construction | Specification |
|---|---|---|
| Encrypt to one recipient | HPKE base mode, `DHKEM(X25519, HKDF-SHA256)`, `HKDF-SHA256`, `ChaCha20-Poly1305` | RFC 9180 |
| Encrypt content once | `ChaCha20-Poly1305` with a random 256-bit key | RFC 8439 |
| Sign | Ed25519 | RFC 8032 |
| Fingerprints and log chain | SHA-256 | FIPS 180-4 |
| Recovery code → keys | HKDF-SHA256 from 128 random bits | RFC 5869 |

ChaCha20-Poly1305 rather than AES-GCM because it is fast on cheap phones without AES instructions. HPKE handles nonces itself.

## Keys

Each **device** has two long-term key pairs, generated on the device and never sent: one to **sign** (Ed25519) and one to **receive** encrypted data (X25519). Devices: the child's phone and computer, and each family member's phone with the Parent app. The web portal has no keys and therefore does not show this data.

**Storage.** Android Keystore does not support X25519/Ed25519 on every phone. As Tink already does, keys live in a keyset encrypted with an AES-256-GCM key that never leaves the Keystore (StrongBox where present). On Windows, Linux and Mac the keyset is protected by the system keychain (DPAPI, Secret Service, Keychain).

## Device log

Each family has a **device log**: a chain of entries, each with a sequence number and the SHA-256 of the previous entry; the operation (added, removed), the kind (child, parent, recovery), the display name, both public keys; and the **signature** of a parent device already in the log (or of the recovery key).

The server stores and distributes the log but cannot add entries. Every device checks the whole chain, remembers the last entry seen and rejects a log that goes back or forks. Every new entry shows a notification on **all** devices, the child's included (ADR point 4). The first entry, signed by the parent's first phone, is the family's **trust anchor**.

## QR pairing

Besides the pairing code, the QR carries the fingerprint of the last log entry and a **128-bit secret** that never goes through the server. The child's phone generates its keys and sends its public key with an HMAC-SHA256 under that secret. The parent's phone checks the HMAC and signs the log entry adding the child; the child checks that the log it receives matches the fingerprint in the QR.

**Typed code** (no camera): 10 characters are too few to act as a secret, so both screens show **six verification digits** and the parent confirms they match. The digits cannot come from the two keys alone: a server in the middle would try a million keys until they match. A **commitment** is used, as in Bluetooth numeric comparison: the child first sends a hash of its keys and a random nonce; only then the parent sends its keys and nonce; then the child reveals its own. The digits come from keys and nonces, so an attacker in the middle has a one-in-a-million chance.

## Child to parents

For each item (e.g. a location) the child's device signs the content (with type, time and log number) with its Ed25519 key, encrypts it **once** with a random key, encrypts that key with HPKE for **each parent device** in the log, and sends the blob. Child, data type and log number go into the associated data, so the server cannot move a blob between children or types unnoticed. A parent phone added later **cannot read older history**, by design; a removed phone receives nothing from then on.

## Parents to child

Rules become a document with an always-increasing **version number**, the log number and the signature of the parent phone that changed them, encrypted with HPKE to the child's devices. The child rejects rules without a valid parent signature or with a version not higher than the current one. **Emergency numbers never depend on the rules.**

## New phone and recovery

- **Another family member is paired:** the new phone shows a QR with its keys; the member scans it and signs the log entry.
- **Recovery code:** when the family is created, the Parent app generates 128 random bits shown once as **12 words** to keep on paper. HKDF derives two recovery keys whose public halves are in the log. The words sign the addition of a new phone, then a new code is offered.
- **All phones and the code lost:** history cannot be read any more. The child's device re-pairs with a new log, which will require **an action on the child's device** (for instance the parent PIN already set there), so that stealing the parent's account is not enough. Still to be designed, as the ADR says.

## Server changes

| Today | With end-to-end encryption |
|---|---|
| Decrypts location, apps, places, contacts, filter attempts | Stores opaque blobs, with date and type in clear |
| Computes usage totals and alerts | The child's device computes them and sends the alert encrypted |
| Notifies the parent with the content | Notifies only «there is a new alert» |
| Shows data in the web portal | The portal shows only non-sensitive data |
| Map tiles from its own server | To decide: regions downloaded to the phone, or a declared external tile service |

## Work plan

1. **Prototype** outside the modules, in Kotlin and Go with Tink, with shared **test vectors**. **Done:** [eduwisp-cifratura](https://github.com/EduWISP/eduwisp-cifratura), with the byte-level format.
2. **External review** of the prototype and this page.
3. **Location** first, behind a protocol version: a family switches only when **all** its devices support it.
4. Then app usage, app list, places, contacts, requests and web filter attempts.
5. Rules signed by parents.

## Questions for reviewers

1. Is a hash-chained log signed by parent devices enough, or is public key transparency needed?
2. Pairing with an HMAC under a QR secret, and the commitment with six digits for the typed code: any server attacks during the 15-minute validity?
3. Sign-then-encrypt to several recipients: is the chosen associated data enough against moving blobs?
4. Tink keyset wrapped by a Keystore key: adequate on phones without StrongBox?
5. 128-bit recovery code as 12 words: adequate length and derivation?
6. Re-pairing after losing everything: is an action on the child's device enough against a stolen parent account?
