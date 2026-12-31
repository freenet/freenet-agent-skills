# Identity & Addressing Patterns

How to give users a short, stable, shareable identifier — an "address" — without
leaking raw key material or coupling identity to a contract's WASM version.

This file is for any dApp where one user needs to reference another: messaging,
contacts, profiles, follow graphs, mentions. River identifies a room by the
owner's `VerifyingKey`; an email-style app identifies an inbox by its owner. The
patterns below generalize that idea and fix the two ways the naive version goes
wrong: identifiers that are **too big to share** and identifiers that **break on
every WASM upgrade**.

## The problem: don't make raw key material the identifier

The naive design embeds a public key directly in whatever users copy around — a
`contact://` blob, a profile URL, a parameters struct. That works until the key
is large.

Post-quantum keys are large: ML-DSA public keys are 1.3 to 2.6 KB and ML-KEM keys 0.8
to 1.6 KB, and an identity needs one of each. A JSON byte array spends about 4
characters per byte, and base64 adds a third more. About 3 KB of raw keys became a
15 KB `contact://` blob in freenet-email. Whatever key material you use, **keep it
out of identifiers and out of routinely-transmitted parameters.**

## The pattern: self-certifying short identifiers

Make the identifier a **24-byte hash of the identity's first signing key set**: every signing
key, not just one. Keep the full keys in contract *state*, not in parameters, and have the
contract verify the binding.

```
addr_bytes = key_set_id(domain, initial_key_set)[..24]   // freenet-crypto, BLAKE3 inside
address    = base58(addr_bytes)                          // display form, at most 33 characters
params     = { addr_bytes }                              // the same 24 bytes, nothing else
state      = { initial_key_set, ... }                    // full keys live here
```

**The parameter is the same 24 bytes, not the full 32-byte hash.** A link has to be enough to
compute the contract key, and nobody can get 32 bytes back from 24 without a lookup service. For
the same reason, every other parameter must be a constant or travel in the link too. Use the full
32 bytes only for an id that nobody types or shares and no link has to reproduce, such as a
member id inside state.

base58 is only the *display* encoding for humans; parameters and state store the
raw `addr_bytes`. Don't put a base58 string in parameters.

The contract's `validate_state` rejects any state whose initial keys do not hash to the
address. The identifier is then **self-certifying**: given an address you can
fetch the contract, read the full keys from its state, and verify them yourself:
no directory, no trusted lookup.

### Contract side

The example uses `freenet_crypto::VerifyingKeySet`, the identity's tagged
signing keys. With Ed25519 + ML-DSA-65 it is about 2 KB, which is exactly the
case this pattern exists for. Its `Serialize` and `Deserialize` impls are behind an
optional feature that is off by default, and `InboxState` below does not compile without it:

```toml
freenet-crypto = { version = "0.1.1", features = ["serde"] }
```

```rust
use freenet_crypto::{key_set_id, VerifyingKeySet, HYBRID_DEFAULT};

/// Length of the address, in bytes. See "Choosing N" below:
/// this is a security parameter, not just a UX one.
pub const ADDRESS_BYTES: usize = 24; // about 2^96 work to make two key sets for one address

/// Domain string: names the app, the purpose and the version.
const ADDRESS_DOMAIN: &str = "myapp 2026-12 inbox address v1";

/// `keys` is the identity's first key set, with every signing key in it.
pub fn address_of(keys: &VerifyingKeySet) -> [u8; ADDRESS_BYTES] {
    let digest = key_set_id(ADDRESS_DOMAIN.as_bytes(), keys)
        .expect("a non-empty domain is always accepted");
    digest[..ADDRESS_BYTES]
        .try_into()
        .expect("slice length matches ADDRESS_BYTES")
}

#[derive(Serialize, Deserialize)]
pub struct InboxParameters {
    /// The whole identity of this contract instance — small and stable.
    /// Raw bytes, not the base58 display form.
    pub address: [u8; ADDRESS_BYTES],
}

#[derive(Serialize, Deserialize)]
pub struct InboxState {
    /// The signing keys the address is derived from. They never change.
    /// Kilobytes (post-quantum). Lives in state, never in parameters.
    pub initial_keys: VerifyingKeySet,
    pub messages: Vec<InboxMessage>,
    // ...
}

fn validate_state(
    parameters: Parameters<'static>,
    state: State<'static>,
    _related: RelatedContracts<'static>,
) -> Result<ValidateResult, ContractError> {
    // `decode` here is whatever deserializer the contract uses (e.g. ciborium —
    // see state-authorization-patterns.md on canonical encoding).
    let params: InboxParameters = decode(&parameters)?;
    let st: InboxState = decode(&state)?;

    // Bind state to the address. Without this check an untrusted peer could
    // serve a contract at this address carrying somebody else's keys.
    if address_of(&st.initial_keys) != params.address {
        return Ok(ValidateResult::Invalid);
    }
    // Exactly the algorithms this app expects. If you add a reserve key (see
    // "Replacing keys later"), list its algorithm here too.
    if !st.initial_keys.keys().iter().map(|k| k.alg()).eq(HYBRID_DEFAULT.iter().copied()) {
        return Ok(ValidateResult::Invalid);
    }

    // ...then verify every signed field against st.initial_keys as usual
    // (see contract-patterns.md "Cryptographic Verification").
    Ok(ValidateResult::Valid)
}
```

Putting a short code in parameters does **not** make the contract *key* smaller
— `contract_key = BLAKE3(BLAKE3(wasm) || params)` is a fixed-size hash either
way. What it makes smaller is the **address users share** and the **parameters
every client must carry** to GET/PUT/subscribe the instance. The full key still
has to exist somewhere for signature verification — that somewhere is state, and
the `address_of` check is what keeps it trustless.

**Which keys does the address commit to?** All the identity's **signing** keys, and no others. A
hybrid identity (Ed25519 + ML-DSA, see `cryptography.md`) commits to the whole set, so neither
half can be swapped on its own. `key_set_id` does this: it hashes a domain string and every
algorithm-tagged key. Store the ML-KEM and other encryption keys as ordinary state fields signed by the
identity keys, and have `validate_state` reject any state where that signature is
missing or invalid (see `state-authorization-patterns.md`). They are then bound
to the identity through the signature, and the user can rotate an encryption key without their
address changing.

**Two shortcuts that break the binding:**

- **Never use a prefix of the key itself.** It commits to one key at most and ignores the rest of
  that key. An ML-DSA public key even begins with a 32-byte seed that its maker can choose freely,
  so anyone can make a different key with the same prefix.
- **Never use a non-cryptographic hash** (FNV, CRC, xxHash, `DefaultHasher`). Matching inputs can
  be computed, whatever the length.

### Choosing N (this is a security parameter)

Two different attacks set the length, and the second one is easy to forget:

- **Matching someone else's address.** An attacker looks for a key set of their own that hashes to
  *your* address. With N bytes that takes about 2^(8N) attempts.
- **Making two key sets for one address of their own.** This is a birthday search, so it takes only
  about 2^(4N). Both key sets pass the `address_of` check, so different nodes can hold different
  owners for one contract. The attacker can show one owner to some users and another to the rest,
  or change the owner after others have come to rely on it.

The contract cannot repair either one afterwards. "First writer wins" cannot be enforced, because
there is no global clock. Any fixed rule for choosing between two key sets makes nodes agree, but
the attacker still decides when to reveal the winning set. **Length is the only real defense.**

| Bytes (N) | base58 chars (at most) | Match an existing address | Make two key sets for one address | Use for |
|---|---|---|---|---|
| 8 | 11 | 2^64: feasible for a well-funded attacker | 2^32: minutes | Nothing that identifies an owner |
| 16 | 22 | 2^128: infeasible | 2^64: feasible for a well-funded attacker | Nothing new |
| **24** | **33** | 2^192: infeasible | 2^96: infeasible | **Default: every address, link and the parameter behind it** |
| 32 | 44 | 2^256: infeasible | 2^128: infeasible | Ids that nobody types or shares and no link must reproduce |

Use **24 bytes**. If 33 characters are too many for people to handle, give them aliases or a QR
code, not a shorter address. Quantum computers do not change the choice: the known quantum speed-ups for
these searches either cannot be spread over many machines efficiently or need impractical amounts of quantum memory.

**If your app is already live with another length, do not just edit the constant.** The length, the
domain string and the key set all feed the address, and the address is the parameter, so changing
any of them gives every user a new address and an empty contract. Make it part of a planned move
(`cryptography.md` → "Apps already live on Ed25519 or X25519 alone", `upgrade-and-migration.md`).

### Replacing keys later

The address commits to the *initial* key set for good, so a later change of signing keys must not
touch it. Put a **successor record** in state instead. It holds a version number and the new key set,
and it is signed under a domain of its own, over the address, the version and the new key set, by
keys from the initial set and by the new keys. The contract:

- keeps checking the initial keys against the parameter;
- checks that the new key set has exactly the algorithms in `HYBRID_DEFAULT`, so that a successor
  cannot drop the post-quantum key (a reserve key stays in the initial set only);
- keeps one successor: the highest version, then the smaller hash of the new key set, then the
  smaller hash of the whole record, signatures included. The last step matters because one key set
  can come with different valid signatures.

Two "moved" records are both kept (`cryptography.md`) because anyone who breaks Ed25519 can forge
one. Naming a successor should need keys that still hold, so here a conflict comes from the owner's
own devices, or from a thief, whom no rule in the contract can stop. A client should still tell the
user when the keys it remembers have changed.

**Decide before the first release which keys may sign it.** They must be in the initial key set,
because adding one later changes the address. For an identity meant to last, add a reserve key from a
different family, SLH-DSA, and require it together with the everyday keys. Then someone
who breaks Ed25519 and ML-DSA still cannot name a successor. Without a reserve key, they can, with a
higher version than yours.

- It adds only 38 bytes to the key set, but its signature is 7,856 bytes and slow to make
  (`cryptography.md`). Ordinary records must still require `HYBRID_DEFAULT` only.
- Generate it from a seed of its own and keep that offline. `SigningKeySet::from_seed` derives all its
  keys from one seed, so a thief who gets that seed gets the reserve key too. Join the public keys
  with `VerifyingKeySet::new`.
- The code that checks successors can come later, in a contract upgrade that keeps the address. The
  key cannot.
- **Keep the initial secrets for the life of the address**, even after replacing the keys. Every
  successor needs all of them, and whoever steals them all can name one too.

**Cancelling what the old keys signed can break merging.** If the old keys may be broken, you
will want a successor to cancel the records they signed, because a contract cannot tell an old record
from one forged later. The owner signs the ones worth keeping again, encryption keys included,
and publishes them in the same update as the successor. But then the merged result can depend on how
merges were grouped, and nodes end up with different states. Randomized models showed three causes,
each with its remedy:

- **A cap shared by the owner's records and other people's.** An old owner record takes a slot and
  pushes out someone else's. If the successor arrives before that, the other record stays. If it
  arrives after, both are lost. *Cap each author's records separately.*
- **Two signed versions of one record compared without looking first at which keys signed them.** The
  version signed by the old keys wins, is then cancelled, and the newer one is already gone.
  *Compare first by the order that picks the successor: version, then hash of the key set. The
  version alone is not enough when two successors share it.*
- **A key set that a later successor names again.** Nodes then disagree about whether a record signed
  under its first use was cancelled. *Sign the successor's version into every owner record, next to
  the signer's `key_set_id`, and keep a record only if both match the current successor. Before any
  successor the version is 0.*

With all three remedies the models found no differences. They are small and do not include your other
rules, so this is a starting point and not a proof. Test your real merge for
`merge(merge(a, b), c) == merge(a, merge(b, c))` on random states that include full lists and
successors, some with the same version and some that name an earlier key set again. Testing only that
`merge(a, b) == merge(b, a)` misses all three causes.

## Identity must not be a contract key

A user's identity has to survive contract upgrades. The address does; a contract
key does not:

- `address = base58(key_set_id(domain, initial_key_set)[..24])` depends **only on the user's
  first key set**. It never changes, even when a successor record replaces the keys.
- `contract_key = BLAKE3(BLAKE3(wasm) || params)` changes **every time the
  contract WASM changes** (code edits, dependency bumps; see
  `upgrade-and-migration.md`).

So:

- **Publish and share the address, never a contract key.** "Send me mail at
  `AmcVD92D3U…`" must resolve correctly after the next WASM release.
- The app resolves `address → contract_key` itself, by hashing the address with
  the WASM it currently bundles. Old clients compute the old key, updated
  clients compute the new key.
- On a WASM upgrade the address is unchanged; only the contract key moves. The
  migration playbook in `upgrade-and-migration.md` ("Contract mechanics") copies
  state from the old key to the new key, **both under the same address**.

River already follows the spirit of this: a room's identity is the owner's
`VerifyingKey` (key-derived and stable), not the room contract key, and
migration moves the contract under that stable owner key. The refinement here is
only for when the key itself is too large to *be* the identifier: hash the
key set to a 24-byte address and use that. If you ever find yourself about to hand a user a
contract key as their permanent handle, stop: the next WASM change will break
every copy of it.

## Keep it out of the user's face

Users interact with aliases and contacts, not raw addresses. Importing an address is
a one-time copy-paste, deep link or QR scan, and an address also works directly as a
destination. Only the address is shared between users; the contract key is recomputed
locally and never travels.

## Checklist

- [ ] User-facing identifier is the first 24 bytes of `key_set_id` over the initial key set, with
      every signing key in it. Not a key, a prefix of a key, or a non-cryptographic hash.
- [ ] The contract parameter is the same 24 bytes, so a link is enough to compute the contract key.
- [ ] The full keys live in state, and `validate_state` rejects state whose initial keys do not
      hash to the address.
- [ ] Any key that may later authorize a key change is already in the initial key set, and the
      initial secrets are kept for good.
- [ ] If a successor cancels older records, the merge is tested for grouping as well as order.
- [ ] The identity users share is the address, never a contract key.
- [ ] WASM-upgrade migration copies state across contract keys but keeps the
      address fixed (see `upgrade-and-migration.md`).
- [ ] UI exposes aliases; raw addresses appear only at import/export time.
- [ ] If strangers can write to the contract, you have decided how an identity is
      made costly (`sybil-resistance.md`).

## Cross-references

- `contract-patterns.md`, "Contract Parameters".
- `upgrade-and-migration.md`, "Contract mechanics".
- `state-authorization-patterns.md`: verifying signed state against the key,
  cross-context binding, and per-context identity (River's pattern of
  context-scoped keys, where a user deliberately has *no* global address, the
  opposite design choice to this doc, valid when unlinkability matters more than
  a stable handle).
- `delegate-patterns.md`: where the user's private keys are actually stored.
- `sybil-resistance.md`: making an identity costly.
