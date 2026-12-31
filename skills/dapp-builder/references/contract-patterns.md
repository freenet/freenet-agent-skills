# Contract Patterns

Contracts define shared, replicated state that runs on untrusted peers across the Freenet network.

## ContractInterface Trait

Every contract must implement this trait from `freenet-stdlib`:

```rust
use freenet_stdlib::prelude::*;

struct MyContract;

#[contract]  // Generates WASM FFI boilerplate
impl ContractInterface for MyContract {
    /// Verify state validity given parameters and related contracts
    fn validate_state(
        parameters: Parameters<'static>,
        state: State<'static>,
        related: RelatedContracts<'static>,
    ) -> Result<ValidateResult, ContractError>;

    /// Update state with new data. This is the merge: see "Merge Law
    /// Requirements" below.
    fn update_state(
        parameters: Parameters<'static>,
        state: State<'static>,
        data: Vec<UpdateData<'static>>,
    ) -> Result<UpdateModification<'static>, ContractError>;

    /// Generate concise state summary for delta computation
    fn summarize_state(
        parameters: Parameters<'static>,
        state: State<'static>,
    ) -> Result<StateSummary<'static>, ContractError>;

    /// Generate state delta from summary (what the requester is missing).
    /// See "The Delta to an Up-to-Date Peer" below.
    fn get_state_delta(
        parameters: Parameters<'static>,
        state: State<'static>,
        summary: StateSummary<'static>,
    ) -> Result<StateDelta<'static>, ContractError>;
}
```

## Composable State

River builds state with `freenet-scaffold` (`use freenet_scaffold_macro::composable;`).
`#[composable]` generates `verify`, `summarize`, `delta` and `apply_delta` from each
field's `ComposableState` impl, and applies fields in declaration order, so a field
that reads another during `apply_delta` must be declared after it. See River's
`common/src/room_state.rs`.

One crafted entry must not refuse a whole delta. See `merge-law-compliance.md` →
"Applying a delta: decide what one bad entry does".

## The Delta to an Up-to-Date Peer

When a peer's summary shows it already holds everything you have, the delta carries
no information.

- **MUST NOT** return the state, or anything near its size. Read the `summary`
  argument.
- **SHOULD** return a literally empty `StateDelta` (`vec![]`). Core treats a zero-byte
  result as converged even when the summary bytes differ; anything else reads as "this
  peer is stale" and gets sent. `freenet-scaffold`'s `#[composable]` collapses an
  all-`None` delta to `None`. A hand-rolled delta struct serializes to framing bytes,
  so collapse it to `vec![]` before encoding.
- **Acceptable:** tens of bytes of framing. What matters is delta size relative to
  state size.

`summarize_state(S)` must be far smaller than `S`. A contract that ignores the summary
and returns its whole state, with a summary that copies the state, re-ships everything
on every reconciliation (freenet-core#5056). `fdev verify-merge` reports
`self_delta_empty` and `whole_state_self_delta` as diagnostics, which never fail the
command.

Pin it with a test: for a populated state, assert that
`get_state_delta(state, summarize_state(state))` is negligible (under 256 bytes, or
`== 0` if you collapse) and that the summary is well under the state's size.

### Keep summaries small

Summaries are a large share of network traffic. A heartbeat carries only a digest of each
summary, but the full summary goes to interested peers on every state change and whenever
digests disagree, and it sets the floor for how cheaply a peer can be brought up to date.

1. **Every summary field must be read by `delta()`.** Grep each field against the `delta()`
   bodies. A field nothing reads is dead weight.
2. **A value only compared for equality must be a fixed-width digest, never the thing it
   fingerprints.** Replacing raw signatures with a 16-byte digest took River's `member_info`
   from 135 to 28 bytes per entry.
3. **Size a digest by who controls the colliding inputs.** If a party can grind both sides, 64
   bits is a 2^32 birthday search, so use 128. If the attacker controls one side, 64 may do.
   Put the threat model in the doc comment. A collision is a record that silently never
   propagates.
4. **Assert the encoding; never derive it.** The same 64 bytes cost 66 CBOR bytes as a byte
   string and 119 as a derived tuple, because ciborium maps `serialize_tuple` to an array where
   every byte >= 24 costs two. Hand-write `Serialize` with `serialize_bytes` for fixed-size
   arrays, and pin it with a golden vector: one fixed input, one expected digest, one expected
   length.
5. **Measure size with realistic keys.** A `FastHash(i)` for small `i` encodes in 1-3 CBOR
   bytes and a real key in 9, so a test built from `0..N` understates per-entry cost by about
   30%.
6. **Keep a summary O(1) or sub-linear in what it describes,** or state the element cap that
   bounds it and check `cap × per-entry` against your budget.
7. **A lossy summary is legal when applying an already-held element is a no-op.** K fixed
   buckets, each an 8-byte digest of its contents, give a constant-size summary (River measured
   145 bytes at K=16 against 3,894 for the flat form at 139 members), and `get_state_delta` may
   then return a superset of the true delta. Verify idempotence first. One changed element
   resends its whole bucket, so measure bytes on your own traffic before committing.
8. **A capped or pruning collection needs a retention horizon in the summary.** Without one,
   `delta()` is a pure set difference: the receiver prunes what it received, neither summary
   changes, and the pair re-sends forever. Publish the oldest key held, only at capacity, so it
   strictly increases each exchange.
9. **A summary must not reveal what a recipient is not entitled to.** It reaches more peers,
   more often, than state does.
10. **A summary is a wire-format commitment.** Its hash, width, byte order and serialization
    are frozen at publish. Changing any of them re-keys the contract and strands every existing
    copy, and a stranded generation keeps costing anti-entropy bandwidth (freenet-core#5158).
    Keep a registry of past generations and batch summary changes.

## Outbound Bandwidth Budgets and Throttling

Nodes protect their own upload bandwidth by bounding how much any single contract can put on
the wire. Design your contract and update rate for those limits from v1:

- **Per-contract outbound byte budget (since node v0.2.171, freenet-core#5057):** Each node bounds
  outbound broadcast bytes per contract with a token bucket (a burst allowance for normal
  interactive spikes or initial syncs, plus a sustained refill rate capped against the node's
  configured upload limit). This applies **regardless of subscriber count** and regardless of
  whether the contract labels its payload a "delta" or full state. When a contract exhausts its
  bucket, peers do not drop the contract or lose updates: they **defer and coalesce** pending
  broadcasts until tokens refill. The contract still converges, but propagation slows down
  noticeably.
- **Cost-pressure eviction (freenet-core#4861):** Heavy zero-demand contracts (no local or
  downstream subscribers and no recent genuine reads or writes) can be evicted outright under
  sustained broadcast or CPU load.

The three patterns that burn through per-contract budgets are:

1. **Whole-state or oversized deltas:** `get_state_delta` ignoring the peer summary or shipping
   multi-hundred-KB / multi-MB diffs on frequent updates.
2. **Non-converging merges:** `update_state` returning `UpdateModification::valid(...)` with
   altered bytes on identical, non-canonical, or cycling inputs, causing core to treat the
   state as changed and keep broadcasting forever.
3. **Using a web container for live data:** Republishing a multi-MB web container contract for
   frequently changing dashboards, feeds, or indexes instead of keeping the UI static and
   putting dynamic data in compact data contracts (see `web-container-contract.md` → "Split a
   large or frequently updated site").

**Troubleshooting slow propagation:** If updates for your contract take seconds or minutes to
reach peers while other contracts (such as River) propagate normally, do not assume a core
networking bug. First check your contract's per-update delta size, update frequency, and
`fdev verify-merge` diagnostics: per-contract budget pacing (#5057) is the expected node
behavior when a contract exceeds its sustained outbound share.

## Merge Law Requirements

`update_state` is the merge: core applies an incoming full state as
`update_state(current, [UpdateData::State(incoming)])`. Aim for a join-semilattice:
associative, commutative and idempotent, so peers converge whatever order updates
arrive in. An empty state `I` with `merge(A, I) == A` is a design convenience the
network does not check, and it does not imply idempotence: a merge that appends
rather than unions passes it and fails `merge(A, A) == A`.

`merge-law-compliance.md` states the laws as the network checks them, including what
a cap or eviction may do, and the tests to write. Every contract should have them.
Common causes of a commutativity failure: random or clock-read tie-breakers, `Vec`
where order matters, and keeping only "newer" items without a conflict rule.

**Canonical encoding is a requirement.** Peers decide they have converged by
comparing bytes, so two peers holding the same logical state in a different byte
order heal forever. A `HashMap` or `HashSet` serializes in iteration order, which
differs across peers. Use `BTreeMap`/`BTreeSet`, or sort before serializing, in state
and in summaries. A contract that merges correctly but encodes non-canonically is
reported under commutativity, and the finding says so when both results hold the
same bytes in a different order.

## Commutativity Strategies

### 1. Set-Based Operations

```rust
// Members stored as a set: adding is commutative. Each record is signed by the
// member it names. A hybrid key set is about 2 KB, so key the map on its id
// (`member_id`, under "Cryptographic Verification" below).
pub struct MembersV1 {
    members: BTreeMap<[u8; 32], SignedMember>,
}

impl MembersV1 {
    fn merge(&mut self, other: &MembersV1, params: &RoomParameters) {
        for (key, member) in &other.members {
            // The sender picks the map key and no signature covers it, so check
            // that it is the id of the member this record names.
            if *key != member_id(&member.keys) {
                continue;
            }
            // Verify from the record and parameters, never from held state:
            // what is held depends on what arrived first.
            if member.verify(params).is_err() {
                continue;
            }
            // Two records under one key: a rule over their own bytes picks the
            // same one on every peer. A bare `insert` lets arrival order pick.
            // A signature tie-break is safe only when the key is the signer,
            // because a signer can grind signatures. Where someone else signs,
            // rank by authority first and a digest last.
            match self.members.get(key) {
                Some(held) if held.signatures.to_bytes() >= member.signatures.to_bytes() => {}
                _ => { self.members.insert(*key, member.clone()); }
            }
        }
        // Caps, removals and dependencies are decided here, after the union.
        self.cleanup(params);
    }
}
```

**Check that every record belongs under its map key.** A valid signature shows who signed a
record, not where it belongs. Without the key check above, anyone can take a validly signed
record, their own included, and file it under another member's key, replacing that member's
record. Do this for every map of signed records:

- **Where several parties sign** (`MembersV1`, and `MessagesV1` below), compute the key from the
  record's signed fields and require the map key to equal it. Where the key names the signer, take
  that part from the key the signature verifies under. Adding the map key to the signed bytes is
  not a substitute: a member can sign another member's key with their own.
- **Where one key signs every record**, such as the owner's in "Cryptographic Verification" below,
  it is enough to pass the map key to `verify` as part of the signed bytes.
- **In a delta**, send a list of records and compute each key on arrival.
- **In `validate_state`**, make the same check and reject the state on a mismatch. A peer that does
  not hold the contract yet stores a PUT after validation only, without running the merge.
- **Test the merge twice.** Give it one member's valid record under another member's key, first with
  that key empty and then with it held by a record that loses the tie-break. Otherwise the test can
  pass without the check. Include a correctly filed record and assert that it still lands. Assert
  too that `validate_state` refuses a state holding the misfiled record.
- **In a published contract**, adding the check is a re-key (`upgrade-and-migration.md`). One
  misfiled record in the old state would make the new `validate_state` refuse all of it, so when you
  carry the state over, re-file each record that verifies under its computed key, through the merge.
  Test that with an old state holding a misfiled record. If old records do not carry enough signed
  fields to compute the key, or `verify` now covers more bytes, every old record fails: see
  `upgrade-and-migration.md` → "A New Version Must Accept Old State" first.

### 2. Timestamp-Based Ordering

```rust
pub struct MessagesV1 {
    messages: BTreeMap<MessageId, SignedMessage>,
}

// MessageId includes timestamp for deterministic ordering
pub struct MessageId {
    timestamp: DateTime<Utc>,
    author: [u8; 32],  // `member_id` of the author's keys
    sequence: u32,  // Tie-breaker
}
```

The timestamp here comes from the **author's signed payload**, carried in the
state, never from `freenet_stdlib::time::now()` inside the merge. It is an untrusted
hint: it may rank an author's own records, and must not decide whose records are
evicted.

**Note what `MessageId` above does and does not bind.** It identifies a message
by its author and position, not by its content, so the same author can sign two
different bodies under one id — the defect described under "Record Identity"
below. And the `BTreeMap` keyed on it is itself a reader relying on that id: the
map holds one of the two bodies, and unless the merge carries an explicit
deterministic tie-break (the last-writer-wins pattern below has one; a bare
`insert` does not) *which* one is decided by arrival order, so peers diverge.
Add a digest of the signed payload as a **trailing** field of `MessageId` —
trailing because the id is also the map's ordering key, and a leading content
hash would destroy the timestamp ordering this section is about.

### 3. Last-Writer-Wins with Version

```rust
pub struct ConfigurationV1 {
    value: RoomConfig,
    version: u64,
    signatures: SignatureSet,
}

fn merge(a: &Self, b: &Self) -> Self {
    if a.version > b.version { a.clone() }
    else if b.version > a.version { b.clone() }
    else {
        // Deterministic tie-breaker (e.g., lexicographic signatures)
        if a.signatures.to_bytes() > b.signatures.to_bytes() { a.clone() }
        else { b.clone() }
    }
}
```

## Cryptographic Verification

**CRITICAL: Every field in contract state must be covered by a signature.** Contracts run on untrusted peers who can modify state. The contract's `validate_state` checks signatures, but only for fields included in the signing bytes. An unsigned field is effectively world-writable.

```rust
use freenet_crypto::{key_set_id, SignatureSet, VerifyingKeySet, HYBRID_DEFAULT};

// One domain per use. `HYBRID_DEFAULT` is Ed25519 and ML-DSA-65, both required. A member's
// id covers all their keys, so changing this set gives every member a new id: they must
// enrol again, and old records need a transition rule.
const MEMBER_KEYS: &[u8] = b"myapp:member-keys";
const MEMBER: &[u8] = b"myapp:member";
const MESSAGE: &[u8] = b"myapp:message";

/// 32 bytes that stand for a member's whole hybrid key set.
pub fn member_id(keys: &VerifyingKeySet) -> [u8; 32] {
    key_set_id(MEMBER_KEYS, keys).expect("a non-empty domain is always accepted")
}

/// The keys must be for exactly the required algorithms, with nothing added.
fn check_algs(keys: &VerifyingKeySet) -> Result<(), String> {
    if keys.keys().iter().map(|k| k.alg()).eq(HYBRID_DEFAULT.iter().copied()) {
        Ok(())
    } else {
        Err("wrong set of key algorithms".into())
    }
}

#[derive(Clone)]
pub struct SignedMember {
    pub keys: VerifyingKeySet,
    pub signatures: SignatureSet,
}

impl SignedMember {
    /// Shows that the holder of these keys asked to join this room. Whether they
    /// may join (an invitation, a ghost key) is a separate check.
    pub fn verify(&self, params: &RoomParameters) -> Result<(), String> {
        check_algs(&self.keys)?;
        let mut payload = params.owner_id.to_vec(); // these two name the room
        payload.extend_from_slice(&params.room_id);
        payload.extend_from_slice(&member_id(&self.keys)); // binds the whole key set
        self.keys
            .verify_exact(HYBRID_DEFAULT, MEMBER, &payload, &self.signatures)
            .map_err(|e| format!("invalid signature: {e}"))
    }
}

pub struct SignedMessage {
    pub content: MessageContent,
    pub author: [u8; 32],  // `member_id`: state holds each author's keys once
    pub signatures: SignatureSet,
}

impl SignedMessage {
    /// `author_keys` comes from the verified member record filed under `self.author`.
    pub fn verify(&self, params: &RoomParameters, author_keys: &VerifyingKeySet) -> Result<(), String> {
        if member_id(author_keys) != self.author {
            return Err("these are not the author's keys".into());
        }
        let mut payload = params.owner_id.to_vec(); // these two bind the message to this room
        payload.extend_from_slice(&params.room_id);
        payload.extend_from_slice(&self.author);    // binds it to the author's whole key set
        payload.extend_from_slice(&self.content.to_bytes());
        author_keys
            .verify_exact(HYBRID_DEFAULT, MESSAGE, &payload, &self.signatures)
            .map_err(|e| format!("invalid signature: {e}"))
    }
}
```

Three things to get right around it:

- **Sign the signer's `key_set_id`, in every signed record.** Each signature in a set covers its own
  algorithm's key and nothing says which keys belong together. Without the id in the signed bytes,
  anyone can add a spare key to a member's public key set, or mix two members' sets, and get a new
  id under which the old signatures still verify. Test both cases for every signed record.
- **Merge the members before you look up an author's keys**, and drop messages from unknown
  authors in the cleanup after the union. Otherwise the result depends on which arrived first.
- **Check the owner's keys against the parameters.** The parameters hold only the first 24 bytes
  of their `key_set_id`, so `validate_state` computes the same from the keys in state and compares
  before it uses them (`identity-and-addressing.md`).

To derive serde's traits on these structs, turn on the crate's `serde` feature.

When adding new fields to signed structs, include them in the signing bytes immediately. If old data has signatures that do not cover the new field, use versioned signatures, and accept the old version only with the new field at its default. A contract cannot tell an old record from a new one shaped to look old, so the default must carry no power.

```rust
fn push_field(buf: &mut Vec<u8>, bytes: &[u8]) {
    buf.extend_from_slice(&(bytes.len() as u32).to_le_bytes());
    buf.extend_from_slice(bytes);
}

// One domain per form. `freenet-crypto` signs the domain with its length in front, so a
// v1 signature never verifies as v2. If you frame signed bytes yourself, tags must be
// prefix-free: with `myapp:item:` and `myapp:item:v2:`, a crafted v1 could equal a v2.
const ITEM_V1: &[u8] = b"myapp:item";
const ITEM_V2: &[u8] = b"myapp:item2";

// V1 payload (original)
fn payload_v1(id: u64, title: &str, content: &str) -> Vec<u8> {
    let mut buf = id.to_le_bytes().to_vec();
    push_field(&mut buf, title.as_bytes());
    push_field(&mut buf, content.as_bytes());
    buf
}

// V2 adds `order`. It also binds `room_id` and `owner_id` from the parameters. Together they
// name this instance across re-keys. `owner_id` is also the signer's id, as long as the owner's
// keys are never replaced (`identity-and-addressing.md`, "Replacing keys later").
fn payload_v2(params: &RoomParameters, id: u64, title: &str, content: &str, order: u32) -> Vec<u8> {
    let mut buf = params.room_id.to_vec();
    buf.extend_from_slice(&params.owner_id);
    buf.extend_from_slice(&id.to_le_bytes());
    push_field(&mut buf, title.as_bytes());
    push_field(&mut buf, content.as_bytes());
    buf.extend_from_slice(&order.to_le_bytes());
    buf
}

// V2 sorts above V1, so ranking on this enum prefers the newer form.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)]
enum SignedForm { V1, V2 }

impl SignedItem {
    // `owner` is the key set in state, already checked against `params.owner_id`.
    fn verify(&self, id: u64, params: &RoomParameters, owner: &VerifyingKeySet) -> Result<SignedForm, String> {
        let v2 = payload_v2(params, id, &self.title, &self.content, self.order);
        if owner.verify_exact(HYBRID_DEFAULT, ITEM_V2, &v2, &self.signatures).is_ok() {
            return Ok(SignedForm::V2);
        }
        // A v1 signature does not cover `order`, so a v1 record must hold its default.
        if self.order != 0 {
            return Err("v1 signature cannot authorize a non-default order".into());
        }
        let v1 = payload_v1(id, &self.title, &self.content);
        owner
            .verify_exact(HYBRID_DEFAULT, ITEM_V1, &v1, &self.signatures)
            .map(|_| SignedForm::V1)
            .map_err(|e| format!("invalid signature: {e}"))
    }

    // The merge keeps the higher rank for one id, whichever arrives first.
    fn rank(&self, form: SignedForm) -> (SignedForm, Vec<u8>) {
        (form, self.signatures.to_bytes())
    }
}
```

Both forms stay valid, so the merge has to rank them. Here both are hybrid. If the old form is
Ed25519 alone, accepting it lets anyone who breaks Ed25519 write "old" records: see
`cryptography.md` → "Apps already live on Ed25519 or X25519 alone".

**Write a test for every signed field** that verifies tampering with it causes verification to fail.

## Update Cost: Verify Only What Is New

Every peer that hosts a contract runs `update_state` on every update, so its cost is paid once per host per update. A merge that re-verifies every signature in the state grows with state size times update rate. River's room contract did this: one message to a room of 187 members, 400 bans and 200 messages cost about 1,800 Ed25519 checks across `update_state` and the `validate_state` call that follows it, roughly 0.8 s of CPU per host (river#1031). After the changes below, `update_state` makes one real check for that message and takes about 0.1-0.2 s.

- **`update_state` may treat its `state` argument as valid.** It is a state the node stored, and the node checks a stored state with `validate_state` before trusting it. Verify signatures only on the records the update adds.
- **Decide "already verified" on the whole input, never on a record id.** Key the memo on the kind of check, the verifying key, the signed bytes (or their hash) and the signature. Keyed on an id, a forged record that reuses an existing id is taken as verified.
- **Keep `validate_state` a full check.** It is what runs on a state the node has never seen.
- **Opt in to `update_validates`** (`#[contract(update_validates)]`, freenet-stdlib 0.12.2 / freenet-macros 0.3.2, honoured by freenet-core 0.2.167 and later). Without it the node calls `validate_state` before and after every update, which re-verifies everything anyway. The opt-in is a promise: `update_state`, given a stored state, treats every `UpdateData`, a full state included, as untrusted, and returns `Err` unless its output would pass `validate_state`. Opt in only when that holds and a test shows it, because the node then stops checking for you.
- **Build the signature and hash crates for speed** (`build-system.md` → "Signature-heavy contracts: build the crypto crates for speed").
- **Test the cost, not just the result.** Count real signature checks per update in a test (one new record should cost one check), and compare the memo path against full validation on random operation orders, including duplicate records and records whose signature is corrupted.

The opt-in and the profile change are both part of the WASM, so adding either to a deployed contract re-keys it: do it in a planned re-key with migration (`upgrade-and-migration.md`). Reference implementation: River's `common/src/room_state/sigcheck.rs` and `contracts/room-contract/src/lib.rs` (freenet/river#1031, #1042).

## Record Identity

Signatures answer *who wrote this*. They do not answer *which record is this*,
and that second question is the one that gets designed badly.

**An id that does not cover every term of the record it names lets one author
sign two different records under one id.** A listing id derived from
`(seller, created_at, title)` and not the price is two prices for one listing.
A message identified by a writer-supplied nonce lets a counterparty submit a
different message under an existing nonce and displace it. Both pass every
signature check, because both really were signed by their author.

Under a first-writer-wins merge that is **permanent divergence, and it cannot
heal**: each peer keeps whichever it saw first, both peers' summaries already
name the id, so neither can ever tell the other that anything is missing. This
is worse than a rejected write — the state is diverged and converged-looking at
the same time.

Two rules:

1. **Derive the id from the record's own terms, and compute it in the contract.**
   Never accept an id or a nonce supplied by the writer as identity. If the id
   is a hash, hash *everything a reader will later rely on the id to bind* — the
   price, the payment address, the recipient — not just the fields that felt
   like "the key" when you wrote it.
2. **Exactly one function answers "are these the same thing", and every site
   calls it.** `verify`, `summarize`, `delta`, the dedup check, each merge arm,
   and any migration fold all decide sameness, and they must not each decide it
   themselves. In one app six sites compared a writer-supplied nonce; five were
   correct on the day they were written, and then the identity moved in one file
   and nothing compelled the other five to notice.

A source-scrape test can enforce rule 2 (assert no site derives sameness
itself) — but see `upgrade-and-migration.md` on what such a scrape has to assert
about its own coverage before you can believe it.

**Changing a derivation after publishing is a breaking change to users' data,
not an internal refactor** — every record published under the old rule becomes
unverifiable. Get the coverage right before launch; see
`upgrade-and-migration.md` → "A New Version Must Accept Old State" for what it
costs afterwards.

## Contract Parameters

Parameters are fixed at contract creation and determine the contract's identity:

```rust
#[derive(Serialize, Deserialize)]
pub struct RoomParameters {
    pub owner_id: [u8; 24],  // first 24 bytes of `key_set_id` of the owner's initial keys, which live in state
    pub room_id: [u8; 32],   // only if one owner has several rooms; a link must then carry it too
                             // and signatures must cover both, as another owner can reuse it
}

// Contract key = BLAKE3(BLAKE3(wasm) || parameters)
// Different parameters = different contract instance
```

**A parameter you might want to set later cannot be set later — ever, for that
instance.** Parameters are hashed into the address, so changing one produces a
different contract with empty state; there is no "configure it after creation" for
anything you put here. Shipping a parameter you intend to fill in afterwards is a
permanent defect that is only discovered when someone tries. A marketplace shipped
an empty trusted-bridge list meaning to configure it post-launch; every store
created under it is permanently unable to accept payment. Anything mutable belongs
in *state*, gated by a signature, with the parameter holding only the id
of the keys that authorize the change.

**Keep parameters small.** Every client must carry the exact parameter bytes to
GET/PUT/subscribe an instance, and the parameters often become the basis of a
user-facing identifier. Post-quantum public keys run to kilobytes, so store only the
first 24 bytes of the hash of the key set in parameters and put the full keys in state, with
`validate_state` checking that they hash to the parameter. Older contracts, River's
among them, embed a 32-byte Ed25519 key directly; do not copy that. See `identity-and-addressing.md` for the full pattern.

## WASM Environment

A contract must not read the host clock (`state-authorization-patterns.md` → "Time
Handling"). The same requirement applies to `freenet_stdlib::rand::rand_bytes`, though
it is not deprecated: randomness drawn inside `update_state`, `summarize_state` or
`get_state_delta` makes the result depend on which peer evaluated it. Use it on the
client side for key generation and nonces, not inside a merge.

## Contract WASM Upgrade & State Migration

A contract's key is `BLAKE3(BLAKE3(wasm) || params)`, so any change to the WASM,
including a dependency or compiler bump, moves the key. Without a migration plan,
state under the old key is stranded. Design for this before the first release:
see `upgrade-and-migration.md`. A user's stable identity must never be a contract
key (`identity-and-addressing.md`).

## River Contract Reference

See [River's room-contract](https://github.com/freenet/river/blob/main/contracts/room-contract/src/lib.rs) for a complete implementation. For upgrades, River's [`contract-upgrade.md`](https://github.com/freenet/river/blob/main/.claude/rules/contract-upgrade.md) covers how clients follow a room to its new key, and [`delegate-migration.md`](https://github.com/freenet/river/blob/main/.claude/rules/delegate-migration.md) has the migration workflow for a WASM change.

State components in [common/src/room_state/](https://github.com/freenet/river/tree/main/common/src/room_state):
- `configuration.rs`
- `member.rs`
- `message.rs`
- `ban.rs`
