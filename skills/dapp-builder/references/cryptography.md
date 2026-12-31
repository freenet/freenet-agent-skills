# Choosing Cryptographic Algorithms

Which algorithms to use in contracts, delegates and UIs, and how to store keys, signatures
and ciphertexts so the algorithm can change later. Current as of December 2026; the plan for
the Freenet ecosystem is tracked in freenet-core#6561.

## Why this matters now

X25519, Ed25519 and ECDSA (secp256k1 included) are at risk from two directions, and NIST's
[transition page](https://csrc.nist.gov/projects/crypto-transitions) cites both:

- **New mathematics.** On December 30, 2026, ODNI, ONCD, NSA, CISA and NIST published a
  [joint statement](https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography)
  that cites "mathematical discoveries" as the reason for more urgency. It asks for accelerated
  migration from cryptography on prime-field elliptic curves other than P-384 and P-521. It
  names Ed25519, and the description also fits X25519 and secp256k1. It calls DSA, deprecated
  Diffie-Hellman groups and pairing-based cryptography "the most vulnerable", to be "mitigated
  immediately". It does not list RSA, gives no details of the findings, and does not say that
  Ed25519 is broken.
- **Quantum computers.** A large enough one breaks all of these, and RSA too. A March 2026 estimate
  (arXiv 2603.28846) puts breaking 256-bit elliptic curves below RSA-2048, at under 1,450
  logical qubits.

Neither is known to threaten AES-256, ChaCha20 or 256-bit hashes such as BLAKE3 and SHA-256.

NIST now lists curves under 384 bits, Ed25519 included, as deprecated, and disallows them after
December 31, 2027 except for legacy use such as verifying old signatures. RSA, P-384 and P-521 are
deprecated after December 31, 2028. These dates do not bind Freenet, but they show how urgent NIST
thinks the move is. NIST says it remains confident in ML-KEM, ML-DSA and SLH-DSA.

Freenet apps have two kinds of exposure:

- **Record now, decrypt later.** Contract state is public and any peer can copy it. Anything
  encrypted with X25519 alone and stored in state, or sent over the network, can be recorded
  today and decrypted whenever X25519 falls. This exposure starts on the day you publish, so new
  designs must not create it.
- **Forgery.** Whoever can break Ed25519 can sign as any user or publisher. Do not wait for news
  of a quantum computer: a mathematical attack needs none, and might not be announced. Moving
  also takes a long time, because keys end up in contract ids, invites, URLs and shipped binaries.

**So choose the post-quantum half of a hybrid as if it stood alone.** The classical half is an
extra layer, in case a young post-quantum implementation or its mathematics turns out to be
flawed. It does not excuse a weak or optional post-quantum half.

Lattice schemes (ML-KEM, ML-DSA) also carry some uncertainty. A November 2026 theoretical
quantum attack on module lattices is impractical at the standard sizes, but the Cryptography
Incident Review Group (https://cirg.org/statements/1/) recommends hybrids that combine
different kinds of math, the highest security level each application can afford, and designs
where one algorithm can be swapped out. The rules below follow that advice.

## Rules

1. **Encrypt to a hybrid KEM: X25519 + ML-KEM.**
   - Use ML-KEM-768 by default because it is smaller, and ML-KEM-1024 wherever the extra
     bytes don't matter. CIRG's advice is the highest level each application can support.
   - Never X25519 alone in new designs.
   - Never ML-KEM alone either: the crates are young, and the hybrid keeps today's security
     if one half fails.
   - Combine the two shared secrets with a KDF whose input also includes both ciphertexts and
     both public keys. That is a conservative generic combiner; X-Wing (draft-connolly-cfrg-xwing-kem)
     is a vetted specialisation that drops the ML-KEM terms. Use `freenet-crypto` (below) rather
     than writing your own.
   - Never use a raw Diffie-Hellman or KEM output directly as a cipher key.
2. **Sign with a hybrid: Ed25519 + ML-DSA-65, and the verifier requires both.**
   - ML-DSA-65 is NIST's recommended default; use ML-DSA-87 where size doesn't matter, and do
     not go below 65.
   - Keeping Ed25519 as one half is fine. NIST allows a disallowed algorithm as one component of
     a dual signature if another component is approved. Do not swap it for P-384, which the
     statement offers only as an interim step: ML-DSA already does that job, and P-384 is itself
     deprecated after 2028.
   - Where a forged signature cannot be undone and size does not matter, add SLH-DSA, which
     depends only on hash functions. Examples: update manifests, and root or owner keys that
     authorize other keys. Web-container signatures are a freenet-core matter, because the
     stock container takes a 32-byte Ed25519 key and a 64-byte signature (freenet-core#6568).
3. **Tag every key, signature and ciphertext with its algorithm.**
   - Store `alg: u16 | len: u32 | bytes`, never a bare `[u8; 32]` or `[u8; 64]`.
   - Each algorithm has one exact length; reject anything else.
   - Store the id as a raw integer, not a serde enum, so old code can carry entries it does not
     understand instead of failing to deserialize the whole state. An unknown id is kept as
     opaque bytes under a fixed overall size bound, and never counts towards the required set.
   - The tag goes inside the signed bytes, so a signature cannot be reinterpreted under
     another algorithm. `freenet_crypto::signed_message` frames a length-prefixed domain, then
     the alg id, then the payload.
4. **The verifier decides which algorithms are required, never the signer.**
   - The required set comes from contract parameters or owner-signed configuration.
   - If the signer's tag chose the algorithm, an attacker would choose the weakest one.
   - Accept at most one signature per algorithm, and ignore unknown extras.
   - A change to the required set must itself verify under the current required set, and
     must never drop a post-quantum family. Otherwise a forger who can break Ed25519 rewrites
     the configuration down to Ed25519 only.
5. **Include verifiers for two post-quantum families**, ML-DSA and SLH-DSA, even if you
   require only one. For SLH-DSA, use `freenet-crypto` 0.1.1 or later with its `slh-dsa`
   feature. A contract id is the hash of its code, so adding a verifier later is a re-key. If
   the code already has one, switching algorithms is a configuration change, though each identity
   that adds a key gets a new `key_set_id`.
6. **Hash the key set into the parameters; keep the keys in state.**
   - ML-DSA and ML-KEM keys are 1.2-2.6 KB, so a contract parameter or link that embeds one
     becomes unusable.
   - Put a domain-separated hash of the tagged signing-key set in the parameters (all
     algorithms of a hybrid identity, not just one), and have `validate_state` check the full
     keys in state against it.
   - For anything a link must lead to, the parameter is the first 24 bytes of `key_set_id`, the
     same bytes as in the link. `identity-and-addressing.md` explains the length, and why a key
     that may later authorize a key change must be in the set from the start. Quantum computers
     do not threaten a hash binding of that length.
   - A signature binds one key, not the set. Put the signer's `key_set_id` in the bytes of every
     signed record, and refuse key sets with algorithms you did not ask for. Otherwise anyone can
     add a key to someone's public set and get a new identity under which the existing signatures
     still verify (`contract-patterns.md` → "Cryptographic Verification"). Rule 3 is about
     decoding: code may carry an entry it does not know, but must not accept it as part of an identity.
7. **Use 256-bit symmetric crypto:** AES-256-GCM or (X)ChaCha20-Poly1305. Derive keys with
   HKDF-SHA256 or BLAKE3 `derive_key`, with a context string naming the app, the purpose and
   the version.
8. **Never put raw keys in invites, links or QR codes.** One ML-DSA-65 key plus one signature
   is over 5 KB, while a QR code holds at most 2.3-2.9 KB depending on its error-correction
   level. Share the 24-byte address (at most 33 base58 characters) and read the keys from state
   (`identity-and-addressing.md`).

9. **Never use DSA or pairing-based cryptography**, not even as half of a hybrid.
   - Pairings are behind BLS signatures, BBS credentials, Groth16 proofs and KZG commitments
     (and so many PLONK variants). They are a tempting choice for aggregating signatures or for
     anonymity. The statement puts them in the most urgent group.
   - Ring signatures and Bulletproofs on ordinary curves avoid pairings but have the same
     problem as Ed25519 alone.
   - To aggregate, store the signatures separately and put digests in summaries. For anonymous
     credentials there is no standard post-quantum replacement yet, so raise it with the
     developer before designing around one. Proof systems built only on hashes (STARKs) avoid
     curves, but measure proof size and verification time in WASM first.

## Apps already live on Ed25519 or X25519 alone

Start planning the move now. Changing a contract's or delegate's cryptography re-keys it, so put
the changes into one planned re-key (`upgrade-and-migration.md`) instead of several.

**What to move first:**

1. **Encryption of anything that must stay secret.** Send new content keys through the hybrid
   KEM, and replace long-lived symmetric keys that were shared with X25519 alone. This protects
   new content only: assume that ciphertext already published has been copied.
2. **Keys that authorize other keys or code:** owner and root keys, release and update signing. One
   forgery there gives an attacker everything below it. The web container is the exception: it
   waits for a shared replacement (`web-container-contract.md`).
3. **Keys of individual users and records**, the most valuable first.

**Link the old key to the new one while the old one is still trusted.** The old key signs a
"moved" record that names the `key_set_id` of the new hybrid key set. The new keys sign the same
record, which also names the old key, so that nobody can claim an identity that is not theirs.
Give it a signing domain of its own, name the app or instance it applies to, and store the new
keys with it, because an id alone verifies nothing. Such a record is worth most today: once
Ed25519 can be forged, a forged one looks exactly the same.

- A contract cannot tell which of two "moved" records came first. If two valid ones name different
  successors, it should keep one record for each of two different successors, chosen by a
  deterministic rule, so that the conflict stays visible. If it keeps only one record, or two for the
  same successor, a forger can grind signatures until the real one is pushed out.
- Clients should remember the first successor they saw, and stop and warn on a conflict instead of
  following either.
- For the most valuable keys, also announce the successor somewhere that does not depend on
  Ed25519. An app release served from a web container does depend on it.

**Decide what old signatures still count for.** A contract has no clock, so it cannot tell an old
Ed25519 record from one forged later. Accepting all old state, as `upgrade-and-migration.md`
advises, leaves that door open. Either:

- have each author sign their own records again with their new keys. Records of authors who never
  return are lost; or
- have the owner sign, with the new keys, a list of digests of the old records to keep, "moved"
  records included. The migration copies only listed records, and the merge drops unlisted ones in
  its cleanup instead of refusing the whole state. Do not mark the migration finished before the list
  exists: a record missing from it is lost, including one an old client writes later; or
- accept old records without a list, but only where a forged one does little harm, and never let
  one override a hybrid record or change permissions or configuration. A "moved" record is the one
  old signature that changes a key, which is why a conflict between two must stop the client.

**Do not promise users that old web addresses will redirect.** No redirect from an old web
container to a new one has been tested yet (freenet-core#6568).

## Sizes (bytes)

| Algorithm | Public key | Signature or ciphertext |
|---|---|---|
| Ed25519 | 32 | 64 |
| ML-DSA-44 / 65 / 87 | 1,312 / 1,952 / 2,592 | 2,420 / 3,309 / 4,627 |
| SLH-DSA-SHA2-128s / 128f | 32 | 7,856 / 17,088 |
| X25519 | 32 | 32 |
| ML-KEM-768 / 1024 | 1,184 / 1,568 | 1,088 / 1,568 |

Budget state for these sizes from the start (`contract-patterns.md` on state size):

- A hybrid ML-DSA-65 signature on every chat message turns a 200-byte message into about 3.5 KB.
- Ways to reduce it: put digests of signatures in summaries (River's `member_info` does this,
  so its anti-entropy traffic does not grow); do one KEM exchange per sender and recipient pair
  instead of one per message; publish a member's KEM key only once they need it.
- Re-measure work bounds and per-call time in WASM (`build-system.md`), because
  verification costs differ from Ed25519.

## Crates

- **Use `freenet-crypto`** (crates.io, in the freenet-stdlib repo). It implements the rules
  above: tagged `VerifyingKeySet`/`SignatureSet`, `verify(required, ..)` and `verify_exact`
  with `HYBRID_DEFAULT` (Ed25519 + ML-DSA-65), `key_set_id` for parameters, and the hybrid KEM
  (`KemSecretKey::from_seed`, `encapsulate` with caller-supplied coins). Its default features
  build for `wasm32-unknown-unknown` without `getrandom`. Every output byte is a wire format, so
  **commit `Cargo.lock`**: a dependency bump re-keys your contracts and delegates. Two
  features are off by default and safe in WASM:
  - `serde`: needed to derive `Serialize`/`Deserialize` on a struct that holds a
    `VerifyingKeySet` or `SignatureSet`.
  - `slh-dsa`: SLH-DSA-SHA2-128s, for the verifier in rule 5. Use 0.1.1 or later, which pins
    the final `slh-dsa` 0.2.0; 0.1.0 pinned a release candidate.
- **Don't assume SLH-DSA signing fits in a delegate call.** Verifying takes about 1 ms natively,
  but signing takes about 0.75 s natively on a desktop and longer in WASM, against the node's
  default limit of 5 s per call. Measure it in WASM on slow hardware, or sign in a native tool.
- **Store or hash only what `verify_exact` accepted.** `verify` ignores extra entries, so a
  set that passed it can carry entries anyone added. Even an exact set is not a unique
  function of the payload, because the signer can produce other valid ML-DSA signatures, so
  never use signature bytes as an id.
- **If you must use RustCrypto directly,** use `ml-kem` >= 0.3.4 and `ml-dsa` >= 0.1.2 (earlier
  versions lack timing and zeroization fixes), `slh-dsa` >= 0.2.0 (the first final 0.2 release), `default-features = false` (the `ml-dsa`
  defaults pull in `getrandom`, which the node's WASM runtime cannot instantiate), and enable
  `alloc` and `zeroize`. None of these crates has been audited, which is one more reason to
  stay hybrid.
- **Don't use aws-lc-rs in contracts or delegates.** It does not build for
  `wasm32-unknown-unknown`.
- **Avoid the `pqcrypto-*` crates** (C bindings, stale) and pre-standard Kyber or Dilithium
  implementations. Use the FIPS 203/204/205 versions.
- **FN-DSA (Falcon, FIPS 206) is not final.** Don't wait for it.

## Randomness in contracts and delegates

- **Contracts** have no randomness and must reach the same verdict on the same bytes forever
  (rule 7 in `SKILL.md`). Verification needs none, so this only matters if a contract were
  tempted to generate keys, which it must not.
- **Delegates** must never use `getrandom` or `rand` (it breaks instantiation, river#241). Use
  freenet-stdlib's `rand::rand_bytes` host function for encapsulation randomness and key
  generation.
- **When the output must be reproducible** (River's chat delegate derives everything from its
  inputs so that every run produces identical bytes), derive 64 bytes of encapsulation coins
  with `blake3::Hasher::new_derive_key(<your context>)` and `finalize_xof()`, from a secret, the recipient's key **and a per-message or
  per-version input**, and pass it as the 64 coins of `freenet_crypto::encapsulate`. The coins
  must never repeat across recipients or messages: repeated coins give the same shared key
  twice.

## Checklist

- [ ] Nothing new is encrypted to X25519 alone, nor to ML-KEM alone.
- [ ] The post-quantum half is required, and is strong enough on its own.
- [ ] Nothing uses DSA or pairings (BLS, BBS, Groth16, KZG).
- [ ] Signatures are hybrid. Unrecoverable-forgery cases use or add SLH-DSA.
- [ ] Every key, signature and ciphertext carries an algorithm id and an exact length.
- [ ] The required algorithms come from parameters or owner-signed configuration, not from
      the signer.
- [ ] The tag is inside the signed bytes, and so is the signer's `key_set_id`.
- [ ] Verifiers for both ML-DSA and SLH-DSA are in the contract.
- [ ] Changing the required set needs signatures under the current set and never drops a post-quantum family.
- [ ] Parameters hold the first 24 bytes of the hash of the whole key set. Keys live in state.
      Invites carry the same 24 bytes, not keys.
- [ ] State, deltas and work bounds were sized and measured with post-quantum sizes.
- [ ] Crate versions are at or above the fixed releases listed above, with `default-features = false` and `zeroize` on.
