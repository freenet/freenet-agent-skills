# Changelog

All notable changes to this project will be documented in this file.

## 1.46.17 (2027-01-01)

**release: check for untriaged security advisories before asking for approval.** P1 has a new step 5: run freenet-core's `scripts/rustsec-watch.sh list <ship SHA>` from up-to-date `main` before the soak, and again just before P4. Each advisory it lists must be triaged first, and a check that could not run never counts as clear. The output stays private.

## 1.46.16 (2026-12-31)

**dapp-builder: addresses are 24 bytes and cover the whole key set.** `identity-and-addressing.md` recommended 16 bytes. That stops anyone matching an existing address, but about 2^64 work makes two key sets for one address of your own, and then nodes can disagree about who the owner is. The address is now the first 24 bytes (at most 33 base58 characters) of `key_set_id` over the identity's first key set, and the contract parameter is the same 24 bytes, so a link is enough to find the contract.

- New: how to replace keys later without changing the address, which keys must be in the first key set for that, and how cancelling old records can make nodes disagree.
- New: never use a prefix of a key or a non-cryptographic hash as an address.
- The room example in `contract-patterns.md` now signs `owner_id` as well as `room_id`, because another owner can reuse a `room_id`. If you copied it, changing the signed bytes needs a versioned signature.
- The parameter examples in `contract-patterns.md` and `state-authorization-patterns.md` use 24 bytes too.
- An app that is already live should not just change the length: that gives every user a new address. The page says what to do instead.

## 1.46.15 (2026-12-30)

**dapp-builder, skeptical-reviewer: update the cryptography advice for the December 30 US government statement on elliptic curves.** The skill said signatures could be forged only once a quantum computer exists. The statement also cites new mathematical results, and NIST now lists Ed25519 as deprecated. Hybrid Ed25519 + ML-DSA and X25519 + ML-KEM remain the advice.

- New: never use DSA or pairings (BLS, BBS, Groth16, KZG), and what to move first in an app already live on Ed25519 or X25519 alone.
- The signature examples in `contract-patterns.md` and `state-authorization-patterns.md` are now hybrid, using `freenet-crypto`, and sign the signer's key-set id. The old one used Ed25519 alone.
- Webapp URLs are no longer called permanent: one planned move to post-quantum keys will change them. The page says what to do until then.
- Ghost keys are described as an entry cost, not the only protection for something valuable, because they rest on Ed25519 and RSA.
- The skeptical reviewer now flags new uses of classical cryptography alone, and of pairings.

## 1.46.14 (2026-12-30)

**release: the River test message in the soak has a time limit.** The check asked only whether the message arrived, so it could pass while the room was minutes behind, as it was for almost four days after 1.0.0. The test message must now reach the soak peer within 60 seconds, and the median delay of the room's messages during the soak must be 10 seconds or less. Exceeding either fails the soak. The skill has the commands that time them.

## 1.46.13 (2026-12-29)

**release: repair missing binaries by re-running cross-compile only on a draft.** The advice did not say what a second run does to a published release. It now says to check first, and for a published release points to "A published release is missing assets" in freenet-core `scripts/RELEASE_RECOVERY.md`. On a published release a second run replaces nothing and normally fails; for v1.0.0 and older it overwrites the published assets.

## 1.46.12 (2026-12-29)

**pr-creation, systematic-debugging: run the tests for what changed, not the full suite before every push.** CI runs the full suites on every PR, but agents followed the old `cargo test` line again after each review fix. In five days, repeat runs within a single task used 23 CPU hours on one machine. For freenet-core changes to Rust code in `crates/core`, one plain `cargo test -p freenet --lib` per branch stays, because CI's nextest cannot show tests interfering with each other.

## 1.46.11 (2026-12-28)

**pr-review: setup works from a leftover review worktree.** Step 1 now moves to the main checkout before it fetches and removes an old review worktree. Run from inside that worktree, it used to delete its own directory and fail with "Unable to read current working directory". Cleanup now returns to the main checkout. The PR commit comes from GitHub by SHA instead of `FETCH_HEAD`, which concurrent reviews in one checkout overwrite. The CI version check compares with the current tip of the base branch, so a bump that a PR merged in from the base branch no longer counts as its own.

## 1.46.10 (2026-12-28)

**dapp-builder: fix examples that did not compile, and update stale claims.**
- `ui-patterns.md`: the delegate example imports `DelegateRequestT`, and the note about Vite aliases is gone because the package exports those subpaths.
- `state-authorization-patterns.md`: the related-contracts `validate_state` example no longer calls `self`, which the trait function does not have.
- `identity-and-addressing.md`, `cryptography.md`: serializing `freenet-crypto` key and signature sets needs its `serde` feature.
- `cryptography.md`: `slh-dsa` 0.2.0 is final and `freenet-crypto` 0.1.1 uses it, so contracts can include the SLH-DSA verifier now. Signing is slow against the 5 s call limit.
- `build-system.md`: `freenet local` does honour an explicit `Subscribe`; it ignores the flag on `Get` and `Put`. Native-speed signature verification (freenet-core#6000) is not planned.
- Per-contract outbound budgets (freenet-core#5057) shipped in v0.2.171. The pointer to River's upgrade guide names files that exist.

## 1.46.9 (2026-12-28)

**dapp-builder: build a TypeScript `ContractKey` from two values.** `ui-patterns.md` passed one injected hash as both the instance id and the code hash, and said they are the same when a contract has no parameters. They never are: the instance id is `BLAKE3(code_hash || params)`. A UI that followed the recipe with the code hash addressed a contract nobody published. The recipe now writes the id from `fdev inspect <file> key` and the code hash from `fdev inspect <file> code` at build time, shows the Vite helper that reads and trims them, injects both, and says what to do for contracts with parameters.

## 1.46.8 (2026-12-28)

**dapp-builder: a user's own node also limits delegate secrets.** `delegate-patterns.md` said a user's own node has no secret quota. From freenet-core 0.2.177 (freenet-core#6819) it refuses writes that would grow one delegate's secrets past 64 MiB by default. The guide now states the limit, the 4 KiB charge per file, how overwrite snapshots count, the 16 MiB limit on one value, and what still works once the limit is reached. The contract-state backup advice and rule 11 in `SKILL.md` mention it too.

## 1.46.7 (2026-12-28)

**dapp-builder: background runs can message other delegates.** `delegate-patterns.md` said a contract-notification, lifecycle or wake-up run could not message another delegate, and that a target's reply was filtered out. Both have worked since freenet-core 0.2.164 (freenet-core#6335, freenet-core#6340). It now gives the limits (16 attempts per node-started run, one reply per message, no self-messages, no delivery guarantee) and tells receiving delegates to authorize on the caller's key and not to assume a client is present.

## 1.46.6 (2026-12-28)

**dapp-builder: check that a record belongs under its map key.** The set-merge example in `contract-patterns.md` now skips a record whose map key is not the key of the member it names. The new text covers maps with several signers and with one, the same check in `validate_state`, how to test both, and how to carry old state over. Rule 6 in `SKILL.md` points to it. If you copied the earlier example, add both checks; in a published contract that is a re-key.

## 1.46.5 (2026-12-28)

**dapp-builder: the CI smoke-test recipe fails when the publish fails.** In `production-smoke-testing.md`, a failed `fdev website publish` left `FREENET_BASE_URL` empty, the spec skipped its only test, and the job passed with nothing tested. This could happen to a good site too, because the recipe published without waiting for the node to start. It now stops on any failed command, waits for the node to answer before publishing, exits with an error when the publish log has no website URL, and stops the node at the end. If you copied the old recipe, check that your job's log shows the test passed and was not skipped.

## 1.46.4 (2026-12-28)

**release: gates and recovery commands that failed open.**
- Stopping a cut: the crates.io check asks for the exact version and reads the HTTP status, with a User-Agent. Only a 404 allows deleting the tag and draft; the old command printed `null` or nothing on a 403 or an outage, which read as "not published". The checks that the tag is gone no longer read a failed lookup as "no tag". The cancel waits for the tag's `cross-compile.yml` run to register and to stop, instead of cancelling an empty run id.
- The River legacy-delegate gate runs with `pipefail`, so `tee` no longer hides exit codes 1 and 2.
- A partial cross-compile is re-run with `--ref "v$VER"`; on `main` the attach job is skipped.
- The cascade lists and the manual fallback include `docker-publish.yml` and `release-sync.yml`.
- The pre-soak lib tests bump the version with `scripts/apply_version_bump.sh`, which also works for a major version. A version already in `Cargo.toml` cannot be cut, and `scripts/release.sh` supports only `--dry-run`; the skill said otherwise.

## 1.46.3 (2026-12-28)

**pr-review, code-first-reviewer: read all of a PR's comments.**
- `pr-review`: the command for reading inline comments returned only the oldest 30, so on a busy PR the reviewer never saw the newest feedback. It now fetches all pages, and keeps only the fields a reviewer needs so the output is about a tenth of the size.
- `code-first-reviewer`: Step 2 says to read the PR's comments, but its command showed only the description when run by an agent. It now also runs `gh pr view --comments`.

## 1.46.2 (2026-12-28)

**Plugin version, and stale or broken commands in six skills.**
- The plugin version moves from `metadata.version`, which Claude Code ignores, to `plugins[0].version`. Installs were identified by git commit; they now show this version, and update only when it is bumped. The CI check reads the new field, fails if it is missing or not higher than before, and also runs when `.claude-plugin/` changes.
- `local-dev`: hourly log files are named in UTC, so the `tail -f` command uses `date -u`.
- `pr-review`: cleanup leaves the review worktree before removing it, so the shell is not left in a deleted directory.
- `pr-creation`: `rule-review/warnings` is advisory; the required check is the `Claude Rule Review` job. The retired `outcome()`/`Irrelevant` example is gone.
- `systematic-debugging`: the default connection maximum is 64 for regular peers (200 is for gateways only), `create_max_tasks_todo_list` takes `max_tasks`, and the transport notes cover native and upgraded QUIC paths.
- `linux-test`, `release`: remove the misspelled `user_invocable` key. Claude Code ignored it, and user-invocable is the default.

## 1.46.1 (2026-12-27)

**dapp-builder: correct what the migration guide says about River.** `delegate-migration.md` and `upgrade-and-migration.md` said River seals its delegate migration. River removed the seal over the whole migration (freenet/river#768) and asks the completeness journal on every load; it still marks each resolved predecessor durably, and both files now say so. `build-system.md` said River is on stdlib 0.8.5; it has moved to the 0.12 line.

## 1.46.0 (2026-12-27)

**pr-review, pr-creation: ask whether a growing fix still makes sense, and let a reviewer clear a rare finding.**
- Before a fix for blocking findings that is not small and local, someone who has not worked on the change looks at all of it and says whether its size and design still suit the problem. The answer is advice; the author decides and says why.
- A blocking finding may be answered without code when it is too rare to be worth it and fails safely with a clear message, if a reviewer who did not write the code agrees after reading it. Never for anything that could lose data, weaken security or falsely report success. The outcome is posted on the PR.
- Re-review repeats until no blocking finding is left standing, instead of until a pass is clean. The line saying there is no cap on rounds is gone; no cap was added.
- `pr-creation` names both rules where authors handle review feedback, and allows a finding a reviewer has cleared as an exception to its high bar for dismissing feedback.

## 1.45.3 (2026-12-23)

**dapp-builder: a delegate PUT publishes the contract.** From freenet-core 0.2.181 (freenet-core#6409) a delegate's `PutContractRequest` runs a real network PUT, so `delegate-patterns.md` no longer tells authors to publish new contracts from a client, except on older nodes. It now states what `Ok` and `Err` mean, how to recover a publish that was given up or lost in a restart (PUT the current state again; an UPDATE does not publish), and that even an unchanged PUT can cost a network operation, so updates belong in `UpdateContractRequest`.

## 1.45.2 (2026-12-15)

**release: soak nodes must opt in to telemetry.** freenet-core 0.2.178 turns telemetry off by default (freenet-core#6516). P2 now requires every soak or test node to opt in (environment, `--telemetry-enabled=true` or `config.toml`) and to show a post-upgrade `startup` event at the collector; P3 and Step 6 note that from 0.2.178 telemetry covers only opted-in nodes, so baselines taken before and after the change are not directly comparable.

## 1.45.1 (2026-12-06)

**dapp-builder: verify only what an update adds.** `contract-patterns.md` gains "Update Cost: Verify Only What Is New": `update_state` treats the stored state as valid and verifies only added records (memo keyed on key, signed bytes and signature, never a record id), keeps `validate_state` a full check, opts in to `update_validates` (freenet-stdlib 0.12.2, freenet-core 0.2.167), points to `build-system.md` for the crypto-crate opt-level, notes that both re-key the WASM, and tests the signature count per update. Rule 6 in `SKILL.md` points to it. Prompted by River's room contract, where one message to an Official-room-sized room cost about 1,800 Ed25519 checks per host before river#1031/#1042.

## 1.45.0 (2026-12-05)

**pr-review, big-picture-reviewer, pr-creation, release: review and monitoring changes after freenet-core #6527**, a desktop memory-profile PR that also lowered the hosting resident-overhead budget (shipped in v0.2.172).
- `pr-review`: the tier fixes the lens set. An author (any model or harness) may add lenses but never drop or replace the tier's standard ones; a harness without this plugin runs each from its `agents/<name>.md`, fetched from this repo. The posted review must name the standard lenses that ran. Hosting budgets, and anything that feeds them, join the always-Full surfaces.
- `big-picture-reviewer`: new "Network cost" step for footprint cuts. It separates hosting budgets (evicting drops network data) from caches (reload from disk), and makes a missing network-effect statement and telemetry check Must Fix for hosting-budget changes.
- `pr-creation`: such PRs add a `## Network effect` section.
- `release`: the P3 baseline and Step 6 compare hosting capacity (`router_snapshot` budget, contract count and eviction counters), for non-gateway peers, between the new and previous versions; a drop no PR stated is an act-at-once regression.

## 1.44.0 (2026-12-04)

**release: post-quantum release signatures (freenet-core#6564).**
- The required assets now include `SHA256SUMS.txt.sigset`, which nodes from 0.2.172 on read exclusively. `.sig` stays required for older consumers.
- The skill documents the new `FREENET_RELEASE_PQ_SIGNING_SEED` secret and the blocking signature-set gates (this release's, the previous release's and the oldest hybrid release's verifiers). It also covers the `PQ_SIGNING_FIRST_VERSION` trap and where the manual recovery runbook lives.

## 1.43.0 (2026-12-03)

**release: large-state and website check in the P2 soak.** With both nodes connected first (failing to connect fails the check), the soak peer PUTs, GETs and UPDATEs states of about 50 KB, 5 MB and 50 MB with a second node, comparing payloads by hash, publishes a test website with `fdev website` and fetches it from the second node, then deletes the large test data with a tombstone state.

## 1.42.1 (2026-12-03)

**dapp-builder: point the post-quantum guidance at `freenet-crypto` 0.1.0**, now published (freenet-core#6562).

- `cryptography.md`: use `freenet-crypto` (`HYBRID_DEFAULT`, `verify_exact`, `key_set_id`, `encapsulate` with caller coins); commit `Cargo.lock`; store or hash only what `verify_exact` accepted; deterministic coins replace the `ml-kem` hazmat recipe; the signed-message framing matches the crate.
- `identity-and-addressing.md`: the address example hashes a `VerifyingKeySet` with `key_set_id`.

## 1.42.0 (2026-12-03)

**dapp-builder: post-quantum algorithm guidance (freenet-core#6561).**

- New `skills/dapp-builder/references/cryptography.md`: hybrid X25519 + ML-KEM for anything encrypted (contract state is public, so X25519-only ciphertext can be recorded now and decrypted later), hybrid Ed25519 + ML-DSA signatures with SLH-DSA where forgery is unrecoverable, algorithm-tagged keys/signatures/ciphertexts with verifier-chosen required sets, shipping verifiers for two post-quantum families, sizes, crate versions (`ml-kem` >= 0.3.4, `ml-dsa` >= 0.1.2), and deterministic encapsulation in delegates.
- `SKILL.md`: new rule 14 (hybrid post-quantum crypto from the first release; hash the key set into parameters); later rules renumbered 15-20; "Where to read" row for `cryptography.md`.
- `identity-and-addressing.md`: a hybrid identity's address commits to every signing key, and the `address_of` example uses a domain string over the tagged key set; note on quantum computers and truncated hashes.
- `contract-patterns.md`: the Ed25519-only verification example points to `cryptography.md`.

## 1.41.1 (2026-11-30)

**dapp-builder: warn about per-contract outbound bandwidth budgets and throttling (freenet-core#5057).**

- `skills/dapp-builder/SKILL.md`: extend rule 5 and the "Where to read" table to note zero-demand cost-pressure eviction (#4861), upcoming per-contract outbound bandwidth budgets (#5057), and not storing frequently updated live data in web container contracts.
- `skills/dapp-builder/references/contract-patterns.md`: add "Outbound Bandwidth Budgets and Throttling" explaining token-bucket pacing/coalescing, the three common triggers, and how to diagnose throttled propagation instead of mistaking it for a core bug.
- `skills/dapp-builder/references/web-container-contract.md`: warn explicitly against republishing multi-MB web containers for live dynamic data and cross-reference `contract-patterns.md`.

## 1.41.0 (2026-11-24)

**release: ship an exact soaked commit; no merge freeze (freenet-core#6362).**

- Step 2 dispatches `release.yml` with `--field ship_sha=<soaked SHA>`. The release is that commit plus a version bump, pushed as `release/vX.Y.Z` and tagged there, so `main` stays open during a cut.
- The P2 merge-freeze requirement and the background ship-vs-soak script in Step 3 are gone: `wait_for_ci` checks that the release commit is `ship_sha` plus version files before anything is tagged.
- New "Merge-back" subsection: `release-sync.yml` opens `build: sync main to X.Y.Z after release` on publish.
- The previous release is the latest PUBLISHED release tag (tags no longer sit on `main`), for the P1 updater diff, the version choice and the changelog.
- Stopping a cut, same-version re-cuts, and the workflow-failure list are rewritten for the new jobs. The first release after #6362 must ship a SHA that contains #6361 and #6362.

## 1.40.7 (2026-11-23)

**release: two lines made stale by freenet-core#6361.**

- Step 3's re-cut note said re-using the same version after a cancelled cut was fine. The live pre-flight now refuses it while the cut's PR, tag or merged bump remains, so the default is the next patch; a same-version re-cut is the hand procedure in `scripts/RELEASE_RECOVERY.md`.
- Step 4 said a missing `SHA256SUMS.txt.sig` means an unsigned release. A missing signing key now fails while the release is still a draft, so a release cut since #6361 should not lack `.sig` unless it was un-drafted by hand.

## 1.40.6 (2026-11-22)

**release: P1 step 4, the River legacy-delegate gate.**

Before a cut, old River chat-delegate builds must still run on the ship SHA's core (`scripts/legacy-delegate-gate.sh --core-rev <SHA>` in River; river#630, Ian's Decision 9). Exit 1 blocks the cut; exit 2 means fix the harness against this core and re-run, never skip.

## 1.40.5 (2026-11-22)

**dapp-builder: compact old delegate generations, don't delete them.**

Corrects 1.40.4. Old generations' entries should be rewritten without their re-fetchable bulk while keeping the key and unrecoverable fields. Deleting keys can wedge a migration journal that distrusts a generation exporting fewer items, and can lose an identity key. Found while building River's fix (freenet/river#968).

## 1.40.4 (2026-11-22)

**dapp-builder: delegate secret storage is budgeted on hosted nodes.**

`delegate-patterns.md` → "Resource Limits" now covers the hosted per-user secret quota (4 MiB default, 16 MiB on try.freenet.org), which spans every delegate generation. It says to store secrets rather than contract-state copies, and to prune old generations' copies (keeping one rollback generation) once migrated. Rule 11 and the contract-state backup pattern point to it. Found when River's duplicated room copies filled a user's quota on try.freenet.org.

## 1.40.3 (2026-11-18)

**release: watch the Freenet Official River room for user reports after a cut.**

Step 6 now reads the room at each telemetry checkpoint and once more at +8-12 h, for anyone reporting a problem.

## 1.40.2 (2026-11-18)

**pr-review: posted reviews no longer end with the AI-assisted tag.**

The tag stays on PR and issue bodies; comments and reviews go without it.

## 1.40.1 (2026-11-08)

**dapp-builder: nodes do not remove contracts for breaking a merge law.**

`references/merge-law-compliance.md` still described a planned enforcement in
which a peer could stop hosting a contract for good after reproducing a
violation. That plan was dropped on 2026-11-06 (freenet-core#5906). The file
now says no law leads to removal, names the payload skip that replaced it
(freenet-core#6125) and what it does not fix, renames the law table's
"Removal" column to "Report-only", and states that deltas must be idempotent
instead of calling that an open question.

## 1.40.0 (2026-11-02)

**Audit of the whole plugin: remove redundancy, drop what an agent can infer,
correct advice that no longer matches the code.**

Everything under `skills/` and `agents/` went from 691 KB to 425 KB. The
`SKILL.md` files, which load every time a skill fires, went from 172 KB to 81 KB,
and `dapp-builder/SKILL.md` from 63.6 KB to 11.6 KB. No skill was renamed. Claims
were checked against freenet-core 057fc222f7 (v0.2.154), freenet-stdlib 0.12.1,
river 7666a57e79 and freenet-migrate 0.8.0. The audit applied the v1.37.3 rule:
keep the rule and the shortest reason for it, and point at the source for
mechanism.

**Corrections that change what an agent does:**

- Delegates are no longer told to call `rand::random()`. The node discards
  `cipher` and `nonce`, and `rand` in a delegate fails at instantiation.
- The stdlib has no `delegate` feature. `build-system.md` now documents what was
  missing: `#[contract]` and `#[delegate]` emit exports only when your crate
  declares `freenet-main-contract` or `freenet-main-delegate`.
- `freenet-migrate` fixes the stdlib line, so one app cannot follow the old
  "mirror River, 0.11+ for delegates" advice. `build-system.md` holds one
  compatibility table, and new apps start on the newest of both.
- The versioned-signature example no longer leaves a new field unsigned on v1
  records, and signed fields gain length prefixes.
- `NewestSnapshotWins` is no longer called right for most apps. It stops at the
  first silent predecessor.
- The facade loader no longer branches on `__sandbox=1`, which the gateway's
  iframe URL always carries. The manual webapp cache removal is gone, since
  freenet-core#3977 is closed.
- `local-dev` gateway recipes gain `--public-network-port`, without which the
  node exits. The corrected recipe was run, with a peer joining it.
- `build-system.md`'s "clean-node" no longer deletes the default node data
  directory. `fdev execute update` and `fdev test` commands now parse.
- Delegate sample code uses current stdlib types and passes `cargo check`
  (native target). About 5 KB of `ui-patterns.md` Rust that did not compile is
  gone.
- The summary rules follow the current protocol: heartbeats carry a digest, and
  full summaries go out on state change.
- `merge-law-compliance.md` gains a Removal column. Several laws are report-only,
  and a node flags a merge that does not settle, not every absorption failure.
- There is no node-level delegate secret migration today, and the skills now say
  that rather than "never". Do not wait for one. freenet-core#2776 tracks status.
- ghostkeys does publish a pointer. River has no inbox contract.
- `release`: a dry run from current main mutates nothing, and "Rollback" now says
  what rollback can and cannot do. `pr-creation`: the rule-review check is
  `rule-review/warnings`, with no `/ack`. `pr-review`: Gemini is gone.
  `systematic-debugging`: simulation commands name a real test target and enable
  the required features. `module-debugging.md` no longer describes the retired
  operations mediator.
- The tombstone, sybil-proof and signing guidance is tightened after review:
  removal tombstones are never evicted, a proof that only `update_state` checks
  is skipped by a PUT, and signatures bind a stable anchor rather than a contract
  instance id, which moves on every re-key.

**Policy change, not a correction:** the anti-flood recommendation changes. It
was proof-of-work by default with a ghost key to skip the wait. A service that
spends resources per request now leads with ghost keys, and a slow proof-of-work
is the fallback for actions that must stay free. Other open write paths keep
proof-of-work with a ghost key as the way to skip it. Ghost keys fund Freenet, so
agents must ask the developer and wait for the decision before wiring one in.

**Structure:**

- New references: `delegate-migration.md`, `sybil-resistance.md` and
  `local-dev/references/node-isolation-and-debugging.md`.
- The contract upgrade manual moved from `contract-patterns.md` to
  `upgrade-and-migration.md` ("Contract mechanics").
- `dapp-builder/SKILL.md` is now the model, 19 rules and a routing table. Its
  summary, related-contract, illegal-material and author-contact sections moved
  to the references that fit them.
- `facade-pattern.md` is cut to the rules, with freenet/mail as the reference
  implementation.

**Removed:**

- `hooks/`: the Claude Code hook exited 1, which does not block, and freenet-core
  has its own pre-commit configuration.
- `index.js`, `package.json` and the npm instructions: the package was never
  published, so the recommended install command failed.

## 1.39.11 (2026-11-02)

**`dapp-builder`: make the site-splitting example generic.**

- Replaces an example filename and a file size in `web-container-contract.md` with generic wording.

## 1.39.10 (2026-11-02)

**`dapp-builder`: split large or frequently updated sites.**

- `web-container-contract.md` gains a section on the cost of publishing: the
  container sends its whole state on any newer version, so a site costs size
  times publish rate times hosts. It covers moving big, stable files to a second
  site, loading them by path, and publishing in batches.
- Checked in a sandboxed page on a node at 0.2.146: `fetch` of a file in another
  contract works, including a WASM file passed to `WebAssembly.compile`, and a
  contract the node had not unpacked was unpacked on the first file request. A
  `fetch` of the bare contract URL fails on CORS. A contract the node does not
  hold at all was not run; the retry advice for that case comes from reading
  `path_handlers.rs`.

## 1.39.9 (2026-10-29)

**`release`: run the freenet-core lib tests at the bumped version before the soak.**

- P2 now starts by bumping `crates/core/Cargo.toml` to the release version in a
  throwaway worktree of the ship SHA and running `cargo test -p freenet --lib`. Release-marker tests
  (the `*_SHIPPED_IN` pattern in freenet-core `docs/RELEASING.md`) pass on
  `main` and fail only at the release version, and the skill never ran tests
  there. 0.2.151 went out five hours late because its marker test
  (added by freenet-core#6011) failed in the bump PR's merge queue, after the
  soak, which took a fix PR (freenet-core#6014) and a re-soak.

## 1.39.8 (2026-10-28)

**`dapp-builder`: re-check the delegate capability claims against freenet-core v0.2.151.**

- `references/delegate-patterns.md` "Delegate Capabilities": a delegate
  subscription now counts as local hosting demand like a WebSocket client's
  (freenet-core#5855, v0.2.145). The file said `contract_in_use` had no delegate
  term. GET and SUBSCRIBE rows and prose now carry the release that made them
  reach the network (v0.2.135; restart persistence v0.2.137), the 4-operation
  cap names its source (`delegate_park.rs:242`) and the operations that share
  it, and every drifted file:line cite is refreshed.
- "Host Functions": the removed `put` / `update` / `subscribe_contract` imports
  are dated to core v0.2.136 and stdlib 0.8.5 is named as affected; the message
  path works on every stdlib version.
- "Resource Limits": app registrations are bounded by count only. The 30-minute
  `REGISTRATION_TTL` expiry was removed in v0.2.147 (freenet-core#5920).
- `local-dev`: "Verified against" updated to the same freenet-core commit.

## 1.39.7 (2026-10-28)

**`dapp-builder`: check that merge-law tests reach every branch, and add automated mutation testing.**

- `references/merge-law-compliance.md` → "Testing" gains two practices next to
  "Mutation-check the fuzzer": run the fuzzer and unit tests under branch
  coverage (`cargo llvm-cov --branch`) on the update, validate, summary,
  delta, filter, cap and pruning code, failing CI on an unvisited branch unless
  it is listed with a reason; and run `cargo-mutants` on the same functions,
  reviewing every missed mutant (cfg-gated or uncalled code says nothing about
  the assertions; unviable and timed-out are not kills).
- `references/contract-patterns.md` → "Tests That Would Have Caught It" notes
  that automated tools mostly replace function bodies and flip operators, so
  they supplement the hand-written wrong-but-plausible mutants rather than
  replace them.

## 1.39.6 (2026-10-26)

**`dapp-builder`: build signature and hash crates for speed in signature-heavy contracts.**

- `references/build-system.md` gains a section on building `curve25519-dalek`,
  `ed25519-dalek`, `sha2` and `blake3` at `opt-level = 3` while the rest of the
  contract stays at `"z"`: `verify_strict` drops from 327 us to 227 us per
  signature in a wasmtime host configured like freenet-core's engine (median of
  5 runs). It records that forcing the 64-bit curve backend on `wasm32` is about
  2x slower, that `ed25519-compact` is slower too, that a profile change re-keys
  the contract, and how to budget the node's 5 s per-call limit (an incoming
  full-state update runs `validate_state` twice plus `update_state`) by measuring
  the largest valid state in WASM. Native-speed verification is freenet-core#6000.

## 1.39.5 (2026-10-21)

**`dapp-builder` merge-law guidance corrected after an accuracy audit.**

- Rule 6 allows dependencies toward the authority: a record may be verified
  against the records it depends on (a message against its author's member
  record). It says how to choose among several records for one id, to read
  only a dependency's fixed key, to bound the walk to the authority, and to
  drop an orphan inside the canonical cleanup. A delta's orphan is skipped
  and never a reason for `Err`; `validate_state` rejects a whole state that
  holds one, and the merge may refuse such a state. The `Err` section says
  the same.
- Rules 2 to 4 keep their advice with new reasons, each from a measured case:
  a member kept only because other records need it, under a member cap, gives
  merge results the verifier reports as a violation; and a cap whose order or
  admission reads which records are present ranks differently once cleanup
  removes them. A
  ban cap ranks and admits by the ban record alone and carries the proof of
  its issuer's authority. Two small worked examples show both; the
  inactivity example says when its bad version fails.
- A new list of design choices the file does not settle: who may ban whom,
  why a capped ban list is not a lasting removal, whether removing an inviter
  removes their invitees, the order of member cap, orphan drop and message
  cap (the order that passed in a small model is given), which members a
  member cap keeps, and configuration changes to caps.
- Rule 5 (owner-signed pruning checkpoint) is marked as an unbuilt sketch and
  breaks equal cutoffs by signature bytes instead of relying on the owner.
- Rule 1 says what runs today: `fdev verify-merge` and opt-in shadow peers,
  which remove nothing, plus a node check that stops broadcasting a contract
  whose state never stops changing when merged with itself. Planned removal
  is per peer. A PUT skips the merge only on a peer that does not yet hold
  the contract.
- Every `fdev verify-merge` example passes `--params`: without it fdev uses
  empty parameters, and a contract whose parameters do not decode from empty
  bytes comes back all inconclusive with exit 0.
- Smaller corrections: the reason delta idempotence is a diagnostic, path and
  transition path agreement as checked, absorption follows from strict
  associativity, the freenet and fdev versions that have the heal check,
  `--transition` argument order, greedy admission and associativity, and
  related-contract citations by function name instead of line number.
- `contract-patterns.md` matches rule 6 and says client-built UPDATE deltas
  must carry their dependencies, drops an unsupported claim about a survey of
  live contracts, cites freenet-core#5153 as commutativity failures, stops
  suggesting `HashMap` for ordered collections, and its test templates test
  `merge(a, a) == a` and say when strict associativity applies.
- `state-authorization-patterns.md`: the signed-timestamp example ignores a
  state that is not newer instead of returning `Err` and breaks ties on the
  whole state's bytes; a replayed older version or a banned member's record
  is dropped rather than "rejected".

## 1.39.4 (2026-10-21)

**`dapp-builder` states the validity rule the network enforces.** In
`references/merge-law-compliance.md`: each state law must hold for every state
`validate_state` accepts, including states anyone can assemble offline from a
contract's public records, and a failure there is removal-eligible once
enforcement is enabled. `validate_state` must reject states the merge would
rewrite; an upgrade-path exception stays a violation until the next re-key.
The fuzzer guidance adds non-canonical order, recombined records and older
signed versions, and asks for raw valid states as well as merge outputs.

## 1.39.3 (2026-10-19)

**`dapp-builder` adds state-design rules that keep a merge lawful by
construction.** A new section at the top of
`references/merge-law-compliance.md`, linked from the Phase 1 key questions in
`SKILL.md`: assume any valid state reaches the merge; dependencies point toward
authority and removal cascades down only; liveness from a record's own fields;
caps ordered by creation; wider pruning as a signed checkpoint; records
verifiable from their own bytes plus parameters; accept only states the merge
produces; judge by freenet-core's verdicts. Includes a worked inactivity-pruning
example.

## 1.39.2 (2026-10-19)

- release: the ship-vs-soak check allows `apps/freenet-ping/Cargo.lock` (re-synced by the bump once freenet-core#5935 lands) and fails closed if either SHA cannot be read or the diff fails.

## 1.39.1 (2026-10-19)

**`release` checks ship-vs-soak before the tag is pushed.** The check that the
shipped commit differs from the soaked SHA only in version files ran after the
tag's `cross-compile.yml` run, by which point crates.io was published and the
auto-update stagger had begun. Step 3 now runs it in a backgrounded script as
soon as the bump PR merges, before `create_release` pushes the tag, using the
PR's merge commit, and the script itself force-cancels the `release.yml` run on
a mismatch (the window is only `verify_publishable`'s 4-5 minutes). The run and
the bump PR are found by a pre-trigger timestamp and the `release/v$VER` head
branch, so the lookup cannot pick up an earlier attempt or spin on a PR that
does not exist yet. If the tag is already pushed, the skill says to
force-cancel the tag's `cross-compile.yml` run before `attach-to-release`, to
stop and escalate if crates.io already has the version, and otherwise to run
`release-rollback.sh` from a checkout with `yes` piped in. P2 adds a merge
freeze on `main` from soak start until the bump PR merges. Also: P2 now says to
soak the SHA the bump PR will sit on top of (the tag lands on the bump PR's
merge commit, not on that SHA); agents
must always pass `version=` explicitly, because a blank input auto-bumps from
crates.io rather than `Cargo.toml`; Step 6 is no longer labelled as a
precondition ("P5"); and Step 5 says where `$ROOM_VK` comes from.

## 1.39.0 (2026-10-19)

**`release` now opens with MANDATORY PRECONDITIONS before any trigger step.**
The pre-cut gates previously lived only in one maintainer's local skill, so a
session using `freenet:release` alone had no soak or auto-update gate and nearly
cut a release without them. The skill now requires, before `release.yml` is
dispatched: P0 no concurrent cut; P1 the auto-update updater diff and both
canary self-test suites; P2 a 30-minute real-NAT soak of the exact ship SHA
(clean non-`-dirty` build, River room check through the iframe, a
subscribe/UPDATE test message, log and behaviour watch); P3 a pre-cut telemetry
baseline; P4 reporting each gate. Post-cut telemetry monitoring through the
0-4h auto-update stagger is now Step 6 (P5) and part of the success criteria.
Environment-specific soak recipes stay in maintainers' local `freenet-release`
skill, which this skill points to. Also: a `dry_run=true` dispatch is
documented as a real trigger (its version-bump job still opens and auto-merges
the release PR); Step 3 watches the tag's `cross-compile.yml` run, where Gate A,
Gate B and the crates.io publish actually run, and checks that the shipped tag
differs from the soaked SHA only in version files; the updater diff covers
`update/`, `service/`, `rollback.rs` and the wiring test; machine-specific
gateway names were removed; and a generic Windows-signing failure note was added.

## 1.38.7 (2026-10-18)

**`dapp-builder` documents merge-law compliance.** A new
`references/merge-law-compliance.md`, linked from `SKILL.md` and
`contract-patterns.md`, covers the laws as freenet-core checks them
(freenet-core#5320) with their severities, heal-guarded associativity for
bounded-retention contracts (freenet-core#5924), and absorption; building a merge as one
canonical procedure with every cap as its last filter and removals and caps in
one loop to a fixpoint; deduplicating within a delta; summaries that tell
different content apart; work bounds that do not break the laws; never failing
a merge on a validly signed record; and testing with a merge-law fuzzer, fork
tests across many seeds, `fdev verify-merge` on real states, and mutation
checks of the fuzzer.

## 1.38.6 (2026-10-17)

**`dapp-builder` documents reloading an open tab after a re-key.**
A new section in `references/upgrade-and-migration.md` covers how an
already-open tab detects a re-key and reloads safely, from freenet/river#580
and freenet/river#792: watching pointer records as the signal, GET + subscribe
transport, the strictly-higher-version judgement, reloading through the
shell's `navigate`, loop guards, not losing the user's work, testing, and
publishing the pointer after the UI.

## 1.38.5 (2026-10-12)

**`dapp-builder` teaches the `freenet-migrate` 0.7.0 completeness journal.**
`delegate-patterns.md` now names 0.7.0 and the `AppImport` outcomes
(`Flagged`, `AlreadyImported`, any other variant: do not write) and the rule
"any `Err`: skip, retry later".

## 1.38.4 (2026-10-07)

**`dapp-builder` no longer says delegates have no scheduled wakeup.** A
delegate can now declare periodic wake-ups in its manifest
(`#[delegate(manifest(lifecycle = [NodeStarted], capabilities = [Background], wakeups = [heartbeat = 300]))]`,
freenet-stdlib 0.12.1 / freenet-macros 0.3.1, freenet/freenet-stdlib#137) and
receives `WakeupFired { tag }` on freenet-core v0.2.139+ (freenet-core#5747).
It can also ask for `Installed` / `NodeStarted` lifecycle events
(freenet-core#5730, v0.2.138). Both need the user's one-time Background grant
and share one duty budget. `references/delegate-patterns.md` gains a
"Background runs" section covering the bounds (interval clamped to 60 s..7 d,
tags 1..=64 bytes, at most 4), re-arming at node start rather than
persistence, the inter-delegate hop being suppressed on these runs, one build
working on older nodes, and the manifest section surviving only if the build
does not strip custom sections. The skill also no longer says a delegate's
subscription is lost on node restart: freenet-core#5728 (v0.2.137) persists
and restores it. The audit against v0.2.142 and stdlib 0.12.1 also corrected
the `process()` signature (it takes `ctx` first), the UPDATE not-found error,
the parked network GET and its per-run cap, the Resource Limits list (which
now has the Background-run budget), the wire-tag pin test (every variant is
pinned since stdlib 0.10.0), the stdlib release list in the version advice,
the `local-dev` note that lifecycle events and wake-ups never fire under
`freenet local`, and drifted file:line references.

## 1.38.3 (2026-10-07)

**`dapp-builder` now says every system that shows users other people's content
needs a way to identify and remove illegal material.** Without one, a system
risks being delisted from Atlas and having its links banned from the Freenet
Official River room. Images and video are where this matters most. Phase 3 gains
a section that sets out the requirement and lists ways to identify material:
curated publishing, active moderators, or user reports, where it notes that
reports suit some services and not others. It also covers how to remove material:
a tombstone that keeps a content-hash id, drops the bytes and is never evicted,
or an author-signed denylist that the UI filters against. It also says what
removal does not do. For apps that take reports, it suggests ghost keys as an
optional gate against floods and bad-faith reports, while keeping a free
proof-of-work path. A Phase 1 key question asks who can remove an
item and whether the removal sticks across merges.

## 1.38.2 (2026-10-06)

**`dapp-builder` now explains what reads cost: a GET for a key nobody has PUT
is slow, and serialized GETs add up.** A live directory app took about 100
seconds to show all its content. It sharded data by month × category, and on
every load it GETted about 13 shards nobody had written yet, one after another.
Each `NotFound` took 4–14 seconds at the node, while every contract the gateway
already held came back in milliseconds. The skill already told authors to shard
by time-window, but said nothing about how readers find out which shards exist.
`references/ui-patterns.md` gains a "Reading Contracts Efficiently" section:
list shards in a manifest readers already fetch, keep optional reads off the
critical path, treat a cached `NotFound` only as a short-lived hint (kept in a
delegate, since a published webapp has no browser storage), and send independent
GETs concurrently, which needs stdlib TS 0.4.0 or later. The State Size Budget
bullet in Phase 1 now points there. Also corrects three places that still said
npm's latest stdlib TS package was 0.3.0; 0.4.0 has been published since
2026-08-31.

## 1.38.1 (2026-09-25)

**`dapp-builder` now strongly recommends that every dApp shows a way to reach
its author and find its source.** Many sites on Freenet today offer no way to
contact whoever made them, so users can't report bugs, ask questions or audit
the code. Phase 3 gains a section that lists acceptable channels: a source
repo, an email address, or a River member ID given with its full verifying key,
because the short ID is a 40-bit truncation that two members can share. It says
a pseudonymous channel is fine, and that the info belongs in the first release.
Phase 4's publish step now checks for it before the first `fdev website publish`.

## 1.38.0 (2026-09-21)

**The delegate host functions these skills told authors to call do not exist.**
`dapp-builder`'s `references/delegate-patterns.md` documented
`ctx.put_contract_state`, `ctx.update_contract_state` and
`ctx.subscribe_contract` as the "V2" way to reach contract state, and
`local-dev` repeated two of them as the things that still work under `freenet
local`. freenet-core withdrew all three from the wasmtime linker (#5638), and
freenet-stdlib removed the `DelegateCtx` wrappers in 0.11.0 along with
`subscribe_contract_checked`, `list_subscriptions` and `schedule_wakeup` —
three that no released node ever registered, and one of which 0.10.0's own
documentation told authors to *prefer*.

The failure mode is what makes this worth a release on its own: a delegate
calling one of those wrappers compiles and links, and then fails at module
*instantiation*. The node stays healthy and the app is silently dead, after
publishing. On 0.11.0 it is a compile error at the call site instead.

The guidance is replaced rather than deleted. Writing and subscribing is done by
emitting `PutContractRequest`, `UpdateContractRequest` or
`SubscribeContractRequest`; `list_subscriptions` and `schedule_wakeup` have no
replacement and never had a host implementation to replace.
`DelegateCtx::get_contract_state` survives and is unchanged — and is NOT the
synchronous spelling of `GetContractRequest`, because it reads only state this
node already holds.

The "two live delegate API versions" framing goes with them. There is one
contract API now, so `## V2 Host Functions: Direct Contract Access` is
`## Host Functions on DelegateCtx`, and the V1/V2 qualifiers elsewhere in the
file are gone.

Four adjacent claims were re-verified against freenet-core `7fa2c6605`
(v0.2.136) while fixing the above, and all four had gone stale:

- A delegate GET now falls through to a real network GET on a local miss, and a
  delegate SUBSCRIBE now takes a real network subscription and registers demand
  (freenet-core#5615). The capability table said neither reached the network at
  all. What freenet-core#4669 still tracks is durability across a restart.
- Emitting `UnsubscribeContractRequest` is not a no-op — the node fails the
  whole delegate run naming freenet-core#5600, deliberately, so it cannot read
  as a successful unsubscribe.
- Delegate execution does now get the wall-clock backstop and panic capture
  (freenet-core#5480, closed); the file listed their absence under "no guard
  today".
- The subscription registry is bounded at 256 contracts per delegate. It was
  documented as unbounded. It is still process-global (freenet-core#4824).

**Version pins.** `0.8.5` is River's pin, not the current release — 0.9.0 and
0.10.0 followed it, and `dapp-builder` said in three places that it was current.
The example manifests still mirror River, because that is what they are for, but
they now say so and carry the delegate caveat: a delegate crate wants 0.11.0 or
later. A note claiming 0.9.0 was unpublished was also corrected.

## 1.37.5 (2026-09-17)

**pr-review: never wait for an unavailable external model.** The skill told a
reviewer to *prefer waiting* for Codex or Gemini when the quota reset was
"near", and to prefer running the real external pass before merging a
high-risk change even after a Claude-lens substitution. The global review rule
already said availability is not a blocker, so the two disagreed, and the skill
won. An agent held a reviewed PR with green CI for a Codex quota reset two days
away, and put the choice to the maintainer, who answered: "don't wait on codex -
if codex is unavailable you can use claude instead".

Both sentences are replaced. When an external model is unavailable, substitute
the diverse-Claude-lens pass and proceed. That review is complete for the merge
gate, and an external model that comes back later is optional, never something
to wait for.

`pr-creation`'s "External Skeptical Review with Codex" step and its merge
checklist required Codex with no fallback, so they now point at the same
substitution.

## 1.37.4 (2026-09-08)

The previous release said a claim about mechanism expires. This one is that
claim expiring, eight days later, on the very page that said it.

**The corrected fact.** Related state resolved during *validation* is captured
by the conformance system, and has been since **v0.2.131 (2026-08-24)** —
freenet-core#5393 and #5402. The skill said it never was, citing #5376 as open.
So a whole class of contract — anything whose validity depends on another
contract, which the authorization chain does routinely — was described as
permanently exempt from conformance checking when it had been judgeable in
released builds for a fortnight.

**Two ways the correction was nearly got wrong, both worth keeping.** The issue
closed on 2026-09-06, so a first pass reported the fix as two days old rather
than two weeks. **A close date is bookkeeping; the release tag is what makes a
mechanism available.** And confirming it by searching the log fails: the repo
squash-merges, so the SHAs an issue timeline cites are branch commits that exist
in no tag. Searching for them, or for the issue number, returns nothing and
reads exactly like "never shipped". Go by PR number.

**Judgeable is not judged**, which is the half that survives the good news. The
verifier never *fetches* related state — it replays only what the bundle already
carries, and maps any `RequestRelated` to `Inconclusive::RelatedRequired`.
Capture keeps just the most-recently-observed state per related contract, so a
defect needing a specific or older one yields no verdict: 1,567 of 5,856 replayed
cases inconclusive, five contracts with no verdict on any case. And
`fdev verify-merge --state <files>` leaves `related` unconditionally empty, so a
contract of this shape comes back 100% inconclusive on every property — which,
skimmed for violations, reads as a clean bill. Hence the checks now stated with
it: use `--bundle`, confirm `related_entries > 0`, count explicit verdicts, and
treat inconclusive as not a pass.

Every failure in this entry has one shape. The instrument returned something
clean-looking rather than an error: a closed issue that read as a recent fix, a
log search that read as never-shipped, an inconclusive run that reads as a pass.
A measuring instrument should not share the failure mode of the thing it
measures.

## 1.37.3 (2026-09-06)

A trim, and the reason for it is the release's own lesson.

**A rule does not expire; a claim about mechanism does.** *"`update_state` must
never produce a state its own `validate_state` would refuse"* holds for as long
as contracts have those two functions. Every sentence describing which internal
function calls which, in what order, and what its caller does with the result is
true only until freenet-core changes — and nobody re-reads a skill to check. So
each paragraph of node internals is a future false claim with a delay fuse, in a
document whose own thesis is that confident false claims are the expensive kind.

That was not hypothetical: across 1.37.0–1.37.2 the mechanism paragraphs were the
part that broke, twice, in opposite directions, and one wrong version shipped.
The rule survived every pass unchanged.

- **The State Size Budget section is cut from 89 lines to 73**, and what went is
  the call-graph detail: which executor function validates what, the log-severity
  predicates, the self-healing-fetch consequence, the #3109 preconditions. What
  stays is the rule, the three things a reader can act on (give the contract
  something that shrinks; nothing is corrupted and nothing diverges; the failure
  is loud, not silent), and the two order-independence rules — which are about
  *your* code, so they do not go stale. It is renamed to **"Bound It In
  `update_state`, Never Only In `validate_state`"**, since the rule rather than
  the mechanism is now the subject.
- **The detail is replaced by a pointer**, with a note saying why: read
  `crates/core/src/contract/executor/runtime/{executor_impl,contract_ops}.rs`
  rather than trusting a paraphrase of it, including this one.
- **The worked example under "Tests That Would Have Caught It" is kept exactly as
  strong**, and gains the conclusion the trim itself demonstrates: write the rule,
  write the shortest reason that makes it stick, point at the source for the rest —
  both errors it describes were in the part that should have been a pointer.

The 1.37.0 entry's superseded bullet stays marked in place rather than rewritten.
That version shipped; the record should say what it said.

## 1.37.2 (2026-09-06)

1.37.0 and 1.37.1 got the *mechanism* right and then drew a false conclusion from
it, in two places, with the same reasoning error. Both are corrected here, and the
error is now written into the skill as its own worked example, because it is
precisely the failure mode the release's testing section is about.

- **"A merge is a join, so it never shrinks the state" — true premise, false
  conclusion, twice.** A join is monotone in the **lattice** order, not in item
  count: adding a tombstone is a lawful join that shrinks the materialised set,
  and this file's own `RecipientState.purged` is exactly that. So the "nothing
  can repair it" claim in both the size-cap section and the past-skew paragraph
  was wrong. In each case the true statement is more useful than the one it
  replaces.
- **The size-cap trap, corrected.** What is refused is the merge whose *output*
  exceeds the cap, not every update — one whose merged result lands back under
  the cap validates and commits normally, so a contract with a purge or a
  removing tombstone can recover, and making sure one exists is cheap insurance.
  And the section was missing its own good news: the stored state was validated
  when it was committed, so it is **valid, it propagates, and peers agree on it.**
  The contract is not broken, it is full.
- **The past-skew trap, corrected, with a better argument for why it is
  permanent.** An update dropping the offending message passes and commits, so it
  is not an instant dead end. What makes it permanent is that the freeze
  **re-arms** as each next-oldest message crosses the window, and that **every
  peer's copy aged into the same condition independently, so there is no valid
  donor state anywhere in the network.** The #3109 wholesale-replacement risk is
  kept but demoted to what it is: reachable only when the merge *also* fails.
- **The two traps are not the same failure**, which 1.37.0 said they were. Under a
  cap the held state is valid and merely out of room; under past-skew it is
  invalid, which is what makes it unpushable and puts the #3109 recovery in reach.
  One wants a prune added; the other wants the rule removed.
- **"Silently" was the opposite of the truth.** The error carries the cause
  `"invalid outcome state"`, which starts with neither `"execution error"` nor
  `"execution error: invalid contract update"`, so it matches neither
  `is_invalid_update_rejection` nor `is_contract_exec_rejection` and falls to the
  default arm at both log sites: **ERROR** from `log_update_contract_failure`, and
  **WARN** plus a *spurious self-healing GET* from
  `log_broadcast_to_streaming_failure`, fetching contract code that is already
  present. Loud and mildly wasteful. Worth correcting rather than leaving: a skill
  that teaches people to fear silent failure devalues the label by misapplying it.
- **The >10 related-contracts limit is the host's, not yours.** The bullet and its
  pitfalls row described it as your `validate_state` refusing state. The host
  rejects the request when the contract asks for more than ten
  (`"contract requested N related contracts, limit is 10"`), so the operation
  fails outright.
- **`contract-patterns.md` → "Tests That Would Have Caught It" gains a worked
  example, and it is this release.** Six adversarial passes; five found that the
  previous round's fix had introduced a new error. The costly shape is not a claim
  that looks shaky — it is one whose premise is true, whose wording is confident,
  and whose inference does not follow, because nothing about reading it suggests
  checking. The two specimens: a platform-behaviour claim produced by grepping for
  a literal where the real call was routed through a helper (**read the call
  graph, not the string** — and a confident *correction* is trusted more than what
  it corrects, so getting one wrong costs more than the original error did), and
  the join/shrink inference above, whose counterexample was two hundred lines up
  in the file the sentence was written into.

The 1.37.0 entry's cap bullet is marked superseded in place rather than rewritten.

Verified for this release by reading the call graph rather than grepping:
`validation_error` and its cause string (`executor_impl.rs`),
`is_invalid_update_rejection` / `is_contract_exec_rejection` (`contract/executor.rs`),
`log_update_contract_failure` and `log_broadcast_to_streaming_failure` including
its return value (`operations/update.rs`), and the
`MAX_RELATED_CONTRACTS_PER_REQUEST` rejection site (`executor_impl.rs`).

## 1.37.1 (2026-09-06)

Corrections to 1.37.0, which merged while its review was still running. Three
more adversarial passes ran after that merge and each found a real error in the
text that shipped. The pattern is worth naming because it is the same one 1.37.0's
own testing section is about: **a correct mechanism paired with a consequence
drawn from it that runs backwards.** Six passes in total; five of them found that
the previous round's fix had introduced a new error of exactly that shape.

- **`validate_state` is run on what your merge produces, and 1.37.0 said the
  opposite in one place while relying on the truth of it in another.** The host
  validates the state arriving at a PUT/UPDATE *and* the state `update_state`
  returns, before committing it (`bridged_upsert_contract_state_inner`,
  `get_updated_state`, and the re-PUT branch). Nothing is rolled back; the commit
  simply does not happen. This is the finding a reviewer that reads only the
  function you named will get wrong — `attempt_state_update` neither validates nor
  commits, and both facts are its caller's.
- **The past-skew ending was wrong in both earlier versions.** A rule whose truth
  expires does not merely freeze the state. If the merge still succeeds, the
  post-merge validation refuses the result and the contract freezes; if the merge
  fails too — ordinary for the monotonic-version envelopes this skill recommends,
  since a stale re-push is rejected — the node has a merge failure alongside a
  locally-invalid state, which is what its corrupted-state recovery keys on
  (freenet-core#3109), and it may replace the state wholesale. Both endings are
  now named, with the conditions that select between them, and the earlier claim
  that the size-cap trap is distinguishable "by construction" is hedged: the
  recovery's local check is a bare `validate_state` with no related-contract
  resolution and can trap or run out of gas.
- **The bound must live inside `update_state`, and the way it does so matters as
  much as where.** A bound checked only in `validate_state` is one your merge does
  not know about, and the day it binds the contract refuses every write that would
  change it. But "evict until it fits" and "refuse the eleventh" decide which
  entries survive from arrival order, so peers diverge — a merge-law violation
  traded for a bound. The convergent form is a count cap keeping the N smallest by
  a **unique** key the entries determine, paired with a per-item size cap when you
  need a byte bound. A running byte budget over the sorted list looks equivalent
  and is not; the counterexample is in the text, along with the caution that a
  byte budget has more than one plausible semantics and each needs its own check.
- **Rank a party's records only against that party's own — including when the key
  is a hash.** An intermediate draft said a content-derived ranking key was safe
  "since nobody can aim it". A hash is aimable by grinding the content: beating
  the smallest of a thousand costs about a thousand hashes. A content hash is a
  fine tie-break and a bad global eviction rank.
- **Two shapes converge for an authorization filter that reads state, and
  "make membership add-only" is not one of them.** With add-only membership,
  *acceptance* is stable but *rejection* is not, so a peer holding `add M` keeps
  M's message and a peer that does not yet hold it drops one — a non-commutative
  merge. What monotonicity buys is that a dropped entry can be picked up again by
  anti-entropy. The shapes that actually converge: have the entry carry its own
  signed authorization proof rooted in the contract's parameters, or keep the
  entry and authorize at read time over the merged state.
- **`#[serde(default)]` is not enough when a signature covers the encoding — in
  all four places that said it was.** 1.37.0 corrected one. The Bundled Signature
  pattern and its code comment, and both migration architecture invariants, gave
  the unqualified advice; the migration one bites hardest, since a fold
  deserializes old state and re-serializes it under new WASM, which is the exact
  re-encode that invalidates the signatures.
- **`validate_state` does not run on every state *load*.** A GET serves from the
  state store without validating. It runs on every incoming state and on every
  state `update_state` returns. Both places that relied on the wrong version keep
  their conclusions, which is why the error survived so long.
- Smaller corrections in the same sweep: the `MessageId` example makes a
  writer-supplied id the record identity, which the new Record Identity section
  calls a defect — annotated, with the note that a content digest belongs in a
  *trailing* field since the id is also the map's ordering key; the
  related-contracts limit and its pitfalls row gave opposite advice, and now both
  say to bound the count structurally; the tombstone paragraph's union-merge
  failure ran backwards (a resurrected tombstone keeps *suppressing* its message —
  what fails is that the eviction never sticks); and the dedup-as-you-go argument
  leaned on "content-derived id" where the load-bearing property is that the id
  covers *every* term.

Every mechanism claim above was checked against freenet-core's
`contract/executor/runtime/{executor_impl,contract_ops}.rs`, freenet-stdlib's
`delegate_host.rs` / `delegate_interface.rs` / `contract_composition.rs`, and
`freenet-migrate` 0.6.0's `src/delegate.rs`.

## 1.37.0 (2026-09-06)

Findings from a day of building and adversarially reviewing a Freenet
marketplace app — three PRs across two repositories, eight review rounds. The
counts below are real, and each one is a case where a full test suite, clippy on
both targets, and at least one review round had already passed.

- **Record identity, and the one function that decides it.**
  `contract-patterns.md` gains a "Record Identity" section. An id that does not
  cover every term of the record it names lets one author sign two different
  records under one id, and under a
  first-writer-wins merge that is *permanent divergence that cannot heal* —
  both peers' summaries already name the id, so neither can tell the other
  anything is missing. Eight instances in one app: six sites deciding "already
  held" by a writer-supplied nonce (five correct on the day they were written,
  and then the identity moved in one file), plus order and listing ids that
  hashed only some of their terms. Derive from content, compute in the contract,
  and route every sameness decision through one function.
- **A new contract version must accept old state.** New section in
  `upgrade-and-migration.md`, carrying Ian's framing: *any UI should be able to
  upgrade a contract, because the state just needs to be transferred from old to
  new — the assumption being that new contracts always accept old contract
  state.* That property is what lets a user who never opens the app again be
  carried forward by whoever does. A derivation change breaks it by
  construction, which makes it a breaking change to users' data rather than an
  internal refactor. Covers why accepting the old format in `verify` is not the
  answer (it reopens the hole, and a contract has no history so it cannot be
  scoped to old data), the owner-assisted re-issue fallback and the "any UI can
  migrate" property it spends, and the four-step rule for someone about to
  change a derivation.
- **Migration fixtures built with the current derivation cannot see the past.**
  `upgrade-and-migration.md` → "Test the upgrade path". Every fixture in a repo
  builds records the current way, so none can hold what a predecessor produced —
  which is exactly why the change above passed everything. Wherever old bytes
  and new code meet, the fixture must be bytes, not a constructor call. The
  mirror-image trap for the guard against a *future* change: pin the current
  derivation's own output, because a fixture hard-coding the *old* value is
  refused whatever the derivation is and so fires on nothing.
- **Decide what one bad entry in a delta does.** New subsection in
  `contract-patterns.md`. "Mutate as you go, return `Err` on the first bad entry"
  is neither of the two safe designs, and was wrong in three of three composable
  state types in one app. Atomic is right for one indivisible update from one
  author; for entries independently signed by *different* parties it is a denial
  vector — one crafted entry refuses every legitimate entry travelling with it,
  and once in state every subsequent apply fails against it. That is how a single
  write with no key permanently killed a mailbox. Also: do not snapshot the dedup
  set before the loop, or two entries in the same delta colliding on the key both
  pass.
- **Prune in `update_state`; never let `validate_state` refuse what your own
  merge produces.** `state-authorization-patterns.md` → State Size Budget. The
  host runs `validate_state` on the state arriving at a PUT/UPDATE *and* on the
  state `update_state` returns, before committing it, so a `validate_state` cap
  corrupts nothing — it does something quieter. **(Superseded in 1.37.2:** this
  bullet went on to say the contract "silently goes read-only for good, because
  the only operation that could shrink the state is an update and every update is
  now refused", and called it the same failure as the past-skew check. Both halves
  are wrong — an update whose merged output lands back under the cap commits
  normally, and the failure is loud rather than silent. See the 1.37.2 entry.**)**
- **A value one party supplies may only decide the fate of that party's own
  records.** Same file, under Replay Protection — stated as a boundary rather
  than a ban, because the monotonic-counter and last-writer-wins patterns already
  in this skill rank on writer-supplied values and are fine. Three violations in
  one day: mailbox retention driven by an unauthenticated `sent_at` (one forged
  message emptied a mailbox), a fold tie-break steered by submission order, and
  an eviction ranking reading a timestamp out of an imported backup string.
  Usually the whole fix is to cap per author.
- **A symmetric key cannot establish authorship.** Same file, under
  Authentication Patterns. Both parties hold the key by necessity, so a
  direction label inside the ciphertext is something the counterparty can write.
  Decryption proves membership; authorship needs its own signature.
- **`#[serde(default)]` is not enough when a signature covers the encoding.**
  Same file, under Wire-Format Stability, correcting text that previously
  presented `#[serde(default)]` as the whole answer. A new `Option` field that
  serialises as `null` when absent turns ciborium's `map(13)` into `map(14)` and
  invalidates every signature ever made over that type, including on records
  already published. Use `skip_serializing_if`, and test against a hand-written
  byte literal of the old shape — building a modern struct with the field set to
  `None` only proves today's code agrees with itself.
- **Put the delegate's origin gate at the boundary, not per handler.**
  `delegate-patterns.md`. A payment-hijack hole existed because a third request
  family was added past the one function that held the origin check; the two
  older families were still gated and the code looked consistent. Uses
  `freenet-migrate`'s `OriginPolicy`, whose two real variants fail closed on an
  unattested `None` (`Any` does not, and is documented as local-testing only).
  Paired with the reason that hole had no test: `DelegateCtx`'s secret
  methods are inert stubs off `wasm32` (freenet-stdlib's `delegate_host.rs`,
  the `#[cfg(not(target_family = "wasm"))]` arms), so a handler taking a
  `DelegateCtx` cannot be exercised under `cargo test` at all. Take
  `impl SecretStore` instead.
- **Tests that would have caught it.** New closing section in
  `contract-patterns.md`. Deletion is the weakest mutation, so substitute a
  wrong-but-plausible implementation; test a guard against a *simulated future
  change* rather than the bug you already fixed; and treat a comment asserting a
  safety property as a claim needing a test rather than as evidence. Twelve such
  comments in one round asserted properties the code did not have.
- **Correction: `validate_state` does not run on every state *load*.** Two places
  said it did. A GET serves from the state store without validating. What it
  actually runs on is every incoming state (PUT, UPDATE, and the GET caching
  path) and every state `update_state` returns before it is committed — which is
  still often, so the conclusions in both places survive: `identity-and-addressing.md`'s
  argument against verifying a certificate per member, and
  `state-authorization-patterns.md`'s past-skew paragraph, whose mechanism is now
  stated as the freeze it actually is (the inbox is refused by every peer *and*
  by every attempt to modify it, and the one operation that could drop the
  offending message is itself an update).

Verified against freenet-stdlib `rust/src/delegate_host.rs`,
`rust/src/delegate_interface.rs` and `rust/src/contract_composition.rs`,
`freenet-migrate` 0.6.0's `src/delegate.rs`, and freenet-core's
`contract/executor/runtime/{executor_impl,contract_ops}.rs` — rather than taken
on report. Two independent adversarial reviews ran. The first found four
blocking errors in these API claims; the second found that one of the four was
itself wrong, and that the fix for it had replaced a true statement with a false
one (`validate_state` **is** run on the output of `update_state`, at
`bridged_upsert_contract_state_inner`, `get_updated_state`, and the re-PUT
branch). Worth recording, because it is the finding this release's own testing
section is about: the reviewer that reads only the function you named will
confirm whatever that function does.

## 1.36.0 (2026-09-04)

Field findings from a night of building and deploying a Freenet app. Two are
corrections to text that was already here.

- **The fallback rule, corrected.** `building-on-other-apps.md` opened by saying
  that for an app with no pointer, a resolve returns `NeverPublished` **or**
  `Unavailable` "and the baked-in fallback is legitimately what you use". That
  licensed the fallback on `Unavailable`, contradicting the same file's own
  outcome table, its "true for `NeverPublished` and nothing else" line, and
  `PointerOutcome::may_use_baked_in_fallback`. Treating "could not reach it" as
  "it does not exist" is a free downgrade for anyone who can drop a GET, and the
  wrong sentence was in the opening call-out, aimed at first-run readers.
- **`--remap-path-prefix` on your own source is not enough.** Release binaries
  embed panic locations as `file:line`, and cargo passes absolute paths for
  dependencies, so the cargo registry root lands in the WASM. Measured in a real
  contract: twelve registry roots, 21 occurrences. Since the address is
  `BLAKE3(BLAKE3(wasm) ‖ params)`, every contract built was bound to its build
  machine, and a runner and a dev box produced different contracts from one
  commit. `CARGO_HOME` and `RUSTUP_HOME` must be remapped too, the replacement
  names become part of the contract's identity, and the check must be
  fail-closed — refuse the build if any build-machine path survives.
- **A stale `target/` silently changes contract identity.** `cargo clean -p` on
  workspace crates is insufficient: dependency artifacts are reused and under fat
  LTO yield a different module. Build into a throwaway target dir for anything
  whose hash you record. The CI `wasm-staleness` sample was updated to go through
  the canonical script from a `mktemp -d` rather than a bare `cargo build`, which
  under the new doctrine would have failed on the runner's own paths.
- **The pointer's I/O seam.** `PointerFetch` is three-way (`State` / `Absent` /
  `Unreachable`) for the same reason `ProbeAnswer` is: a transport wired as a
  two-way `Option` can never reach `NeverPublished` and so silently deletes its
  own fallback. And a pointer GET must not request the contract code — 100 bytes
  of answer against ~130 KB of WASM — which is why `PointerIo` exists separately
  from `ProbeIo`, and what `ConservativeProbeIo` costs.
- **Author-side pointer publishing.** A publish at an already-used version is a
  silent no-op *success*, so re-read the pointer afterwards; the network will
  never tell you a release was ignored. Losing the version counter's store
  freezes the pointer at a generation you no longer write to, and recovering the
  version from the network is safe only from a record that verifies under your
  own key — an unverified read-back gets **you** to sign just below the
  unsupersedable `u32::MAX - 1` ceiling.
- **`SuccessorPointer` named as the fourth pointer-like thing**, with its own
  signing domain (`freenet-migrate/successor-v1`), alongside the pointer
  contract, `OptionalUpgrade` and `FacadePointer`. Importing the wrong one
  compiles.

Review of the above turned up four more corrections to existing text, all of the
"doctrine changed here, the worked example still teaches the old thing" kind:

- **`-Ctrim-paths` does not exist.** The byte-reproducibility section offered it
  as an equivalent alternative to `--remap-path-prefix`. `rustc -Ctrim-paths=all`
  is an "unknown codegen option", and Cargo's `trim-paths = "all"` profile
  setting is still unstable on Rust 1.96.0, which is what the exemplar project
  pins. `--remap-path-prefix` is the option that works today.
- **The canonical `Makefile.toml` example built the contract and the delegate in
  two separate bare `cargo build -p` invocations** — simultaneously the
  feature-unification footgun the same file warns about three sections later, and
  an unremapped build. It now calls one script that co-builds both.
- **Two more places recorded a hash out of a long-lived shared `target/`** (the
  plain-Makefile delegate recipe and the `ui-patterns.md` constant injection),
  and `facade-pattern.md`'s list of reasons a byte-equality check fails did not
  include either new cause. All three now cross-reference the rule.
- **The withdrawal-floor exception was missing from the doctrine-owning skill.**
  "Keep the key you last resolved" inverts under a withdrawal floor — following
  it there resurrects code the author retired. `freenet-app-migration` declares
  itself the winner in a disagreement, so the exception had to be in it.

Also corrected in the new text itself: a miscounted number of embedded registry
roots, an overstated claim about wall-clock timestamps landing at `u32::MAX`, and
an attribution of the throwaway target dir to the build script rather than to its
callers.

## 1.35.0 (2026-09-04)

Resolves the blocking review finding on 1.34.0's marker rule, and adds two
pieces of doctrine that came out of the same app.

- **Marker placement, corrected.** 1.34.0 said to keep a contract migration
  marker in browser `localStorage`. That does not work in the environment this
  skill targets: the gateway serves a webapp in an iframe whose `sandbox` omits
  `allow-same-origin`, so the app frame has an opaque origin and
  `localStorage` throws. It fails *safe* — unreadable reads as "not migrated",
  so the walk repeats rather than being skipped — which is why the bug was
  silent in a real app until the sandbox attribute was re-read. The delegate's
  secret store is the only durable client store a Freenet webapp has, and
  1.34.0's "never keep a contract marker in the delegate" is withdrawn.
- **The real question is whether the marker travels with a delegate export**,
  and it turns on what the marker *names*. A marker naming a predecessor
  **delegate** must not travel — copying it forward forges migration state for
  the successor (River). A marker naming a **contract** generation should
  travel — a delegate re-key does not change that fact (Harvest puts its
  markers inside the exported prefix deliberately). Written as a table with the
  deciding question, plus ghostkeys' third case (no durable marker at all), and
  the note that the crate's own `PRED_DONE_MARKER_KEY_PREFIX` markers are not a
  substitute. `contract-patterns.md`'s delegate-KV recipe and
  `delegate-patterns.md`'s opaque-origin note now agree with it and point at it.
- **A delegate marker request takes an id, not a raw storage key.** The
  delegate prepends its own namespace, so nothing the caller sends can name a
  key outside it. The same secret store holds private keys, so a raw-key write
  would let a migration note overwrite an RSA private key — a general hazard
  for any delegate with a shared secret namespace.
- **NEW: a parameter-struct change is itself a migration, and the lineage
  cannot express it.** A contract's address is
  `BLAKE3(code_hash ‖ parameter_bytes)`, but `ContractLineageEntry` carries only
  a code hash and `predecessor_ids(params, lineage)` maps the *current* build's
  parameter bytes over every entry. So editing a parameter struct orphans every
  instance ever published, and the probe reports a clean "nothing to migrate"
  with green tests, green CI and no runtime symptom. Remedy: a frozen
  generation boundary and a frozen copy of the old struct, deriving each
  predecessor under the encoding it was published with. Scoped to contracts —
  `DelegateLineageEntry` stores the full `delegate_key` and the walk never
  re-derives it, so the delegate registry does not have this hazard.
- **Excluding a marker from an export is an explicit predicate, not a
  placement.** River keeps its markers in the ordinary key space and filters
  them on both the fetch and the import path, because a predecessor read by key
  enumeration has no export prefix to hide behind. Also notes that markers
  carried inside an export consume `HOST_ENUMERATION_CAP`, and restores the
  "mint the ids as hex" instruction that the rewrite had reduced to "ASCII at
  the boundary".
- **Sealing needs a precondition the skill only stated in one of its two
  homes.** A definitive answer is necessary and not sufficient: the prior
  question is whether the predecessor store is genuinely frozen after the
  re-key. Added beside the placement material and beside `fetch_secrets`.
- **`SeedLocal` no longer appears in `contract-patterns.md`'s "may seal"
  list.** It contradicted a paragraph twelve lines above it in the same file,
  and the `freenet-app-migration` skill that owns the rule. `freenet-migrate`
  0.6.0 settles it: *"`Outcome::SeedLocal` deliberately does not claim to be
  sealable"* (`src/driver.rs:160`). Pre-existing since 1.33.0.
- **`contract-patterns.md`'s registry description said contract rows carry
  "the params bytes used to derive the key".** They do not, which is the whole
  premise of the new parameter rule. Corrected, with the warning placed on the
  backward-probe recipe itself rather than only in `upgrade-and-migration.md`.
- **The parameter rule got two limits from the external review pass.** A
  generation boundary only works while each historical encoding maps onto a
  distinct code hash — `freenet-migrate-build` rejects a duplicate contract code
  hash, so two parameter-only re-keys on byte-identical WASM cannot both be
  rows; the general answer is an app-derived `(code_hash, params)` candidate
  list. And *noticing* you need a row is silent on the delegate side too: a
  parameters-only re-key leaves the WASM unchanged, so a code-hash-comparing
  publish guard says "unchanged" and `validate()` cannot object to a row nobody
  wrote. An earlier draft of this entry claimed the delegate side "fails the
  build"; only the registry *format* differs, not the detection.
- **NEW: `Ok(vec![])` is a positive claim and seals a predecessor
  permanently.** An empty-success answer from `fetch_secrets` is
  indistinguishable from "nothing was there" and writes a
  `Done { had_data: false }` marker that is never revisited; the crate's own
  words are "the cost of a wrong `Err` is one retry, the cost of a wrong
  `Ok(vec![])` is the user's data". Placed beside the forward-only section,
  with the generalisation: silence and absence must stay distinguishable at the
  type level, because only one of them may seal.

## 1.34.0 (2026-09-04)

Seven corrections from actually adopting `freenet-migrate` in a live app
(Harvest, `feat/bitcoin-payments`). These are field findings, not review
speculation — each one is something the skill as written would have led an
engineer into.

- **A delegate migration is FORWARD-ONLY, and that changes when you adopt.**
  `delegate-patterns.md` read as though adopting the crate carries an app's
  existing delegate secrets forward. It does not: the successor *asks*, and only
  a predecessor whose already-deployed WASM can answer will. New section, "A
  delegate migration is forward-only", because this is a scheduling decision
  before it is a coding one: **every release shipped without an export handler
  adds one permanently unrecoverable generation**, which makes "we have no
  migration to do yet" the argument for adopting sooner rather than a reason to
  defer. Covers `handle_export_request`, fail-closed origin policy, prefix vs.
  whole-scope export, and the two residual limits (`HOST_ENUMERATION_CAP`
  truncation refusal, pre-registry keys). Cross-linked from
  `upgrade-and-migration.md` step 4.
- **"There is no export handler" was stale and read as a general claim.** True
  of the stdlib wire protocol; false of `freenet-migrate`, which has shipped
  `handle_export_request` since 0.3.0. Corrected in all three places it appeared
  (`SKILL.md`, `delegate-patterns.md`, `upgrade-and-migration.md`). River's
  predecessors need no *special* handler only because its chat delegate already
  answered a general-purpose `GetRequest`/`ListRequest` over its own secret
  namespace — which most delegates do not. Note the caller is the app, not the
  successor delegate: River's `check_origin` rejects delegate-to-delegate calls
  outright, and the UI bridges the two generations under a stable WebApp
  origin.
- **Registry placement gets the constraint that actually forbids the wrong
  choice.** "Placement follows who probes" (added in 1.33.0) is right, but does
  not rule anything out on its own. Added the invariant that does: **a one-line
  registry edit must not change the contract WASM bytes**, or the registry
  causes the migration it exists to record. Two shapes satisfy it — the registry
  outside the contract build graph (Harvest: `harvest-common` compiles into all
  three contracts and the delegate, `harvest-ui` into none), or inside it but
  `#[cfg]`-gated off the contract builds (River's `river-core`, which an outside
  integrator needs). Verify with a WASM hash check, not `cargo tree`, which
  reports crate edges rather than whether bytes moved.
- **`ProbeDriver`, not `migrate_contract`, in shared-handler environments.**
  `migrate_contract` needs awaitable request/response correlation; a browser
  app on stdlib's Rust `WebApi` has none, because it delivers every response to a single
  app-registered handler. `contract-patterns.md` now says which entry point
  suits which environment and gives the hand-pump sequence.
- **A guard that provably cannot fail needs a source-scrape pin, not a
  behavioural test.** "Verify by mutation" has no answer for a wildcard arm over
  a `#[non_exhaustive]` enum: while every variant is named, the arm is
  unreachable, so inverting it to the unsafe default leaves the suite green
  (Harvest's `seal_decision`). The remedy is a source pin kept *alongside* the
  behavioural test — otherwise the general warning about source pins gets
  applied to the one case where a source pin is correct.
- **Never put a contract migration marker in the delegate.**
  **(SUPERSEDED in 1.35.0 — this rule was wrong. `localStorage` throws at
  the opaque origin a published webapp runs at; the delegate's secret store
  is the right home. See the 1.35.0 entry.)** It is the obvious
  home and it is wrong: the marker is lost when the *delegate* re-keys, which
  silently resets every contract marker at exactly the moment the contracts
  re-keyed too. Browser `localStorage`, hex-encoded, keyed by artifact +
  instance + current code hash; unreadable storage must report "not migrated"
  so the probe repeats.
- **`DEFAULT_CIPHER`/`DEFAULT_NONCE` is not the only stdlib break on the way to
  current.** `ContractInstanceId::from_bytes` is deprecated in favour of
  `from_base58` as of **0.8.5** (it does not exist in 0.8.2–0.8.4), which fails a
  build under `-D warnings`. Also notes what the rename reveals:
  it parses base58 *text*, so code passing it a raw 32-byte id was already
  wrong and wants `ContractInstanceId::new`.

## 1.33.1 (2026-09-04)

`ui-patterns.md` told you to derive the WebSocket URL and, 30 lines earlier,
told you to hardcode it. A real dApp split the difference with a port sniff and
shipped it.

- **The connection-model table no longer says "hardcode" for browser pages.**
  The "outside the gateway" row covered both a native CLI and a page served by
  a dev server, and its advice — "Hardcode or configure
  `ws://127.0.0.1:7509/...`" — read as a blanket exemption from the
  "NEVER hardcode" rule two sections below. The row now sends browser pages to
  the new dev-server proxy section and keeps configure-with-a-default for CLIs
  and scripts. Its actual subject, who sends `Authenticate`, is unchanged.
- **New: "Dev servers: proxy instead of hardcoding".** Proxying `/v1` in the
  dev server makes the page same-origin in development, so the derivation
  applies everywhere and app code has one path instead of two. Includes the
  `changeOrigin: true` requirement (the node's `--allowed-host` is a
  Host-header allowlist; plain loopback gets away without it because the
  upgrade guard short-circuits on a localhost `Origin`, but `vite --host` or a
  phone on the same wifi is rejected 403), an env var for the node address, and
  a `curl` upgrade probe — an unproxied dev server answers `/v1/...` with its
  own index, which surfaces as a hang rather than an error. Notes explicitly
  that a proxy is transport only: no shell appears, so such a page still owns
  its own auth, and that a *missing* token is accepted by the node in every
  mode (only an invalid one closes the socket), so forgetting to authenticate
  is silent in dev.
- **"NEVER hardcode" now names the near-miss.** A port sniff
  (`location.port === "7509" ? location.host : "127.0.0.1:7509"`) is not a
  derivation — it breaks as soon as the node serves the app on another port,
  the exact case "works on any host/port" exists to protect.
- **The TypeScript example derives the scheme**, as the Rust example above it
  already did. It hardcoded `ws://`, which is a mixed-content failure under an
  https-served shell.

## 1.33.0 (2026-09-04)

Makes the `freenet-app-migration` skill the single owner of migration
doctrine and fixes two things `dapp-builder` was teaching wrongly.

**The probe-trigger doctrine was backwards.** `upgrade-and-migration.md`
recommended gating migration on "destination is empty," which is exactly the
shape that lost River's rooms (freenet/river#621): any write to the successor
satisfies the gate first and the probe never fires, silently. `SKILL.md` and
`contract-patterns.md` paraphrased the same framing. The rule is now: probe
unconditionally per `(instance, current_code_hash)`, seeded from the client's
own snapshot; gate only the REPEAT, on a durable marker. The working
reference is the freenet-bitcoin bridge (`bridge/src/freenet.rs:92`,
`bridge/src/store.rs:145`).

**Legacy-registry placement was wrong.** `contract-patterns.md` said to keep
`legacy_contracts.toml` at the repo root. River's own
`common/legacy_room_contracts.toml` header says the opposite and explains
why: it lives inside the `common` crate so it ships inside the published
`river-core` crate, and a tool built from crates.io still has the full
registry. A root registry is invisible to anyone depending on your crate.

The worked example under "Resumable / self-healing" sealed the completion
marker on `has_new_format_data()` — the empty-destination gate in disguise,
fifteen lines above the property that now forbids it. It seals on a definitive
probe outcome instead, and the "audit your own app" procedure (name the
condition under which your migration does *not* run, then grep every write that
can make it true) is kept here rather than moved out with the doctrine.

The three duplicated copies of the doctrine are reduced to orientation plus a
pointer — that duplication is *why* the two errors survived, since no file
owned the rule and nobody reconciling one copy saw the others. The two skills
also contradicted each other on River's delegate status; both now say
hand-rolled (authoritative) with the crate walk dual-running.

New material:

- **Which `Outcome`s may seal a completion marker.** `Outcome` is
  `#[non_exhaustive]`, so a wildcard arm defaulting to "done" writes a
  permanent marker wrongly. May seal: `Recovered` with no unresolved
  candidates and no truncated fold; `SeedLocal`. Must not: `Indeterminate`,
  `Recovered` with unresolved or truncated, any error, any unmatched variant.
- **`cargo fmt` re-keys contracts** (`build-system.md`) — panic locations
  embed `file:line`, so reformatting moves the WASM bytes and the address.
- **Two `freenet-stdlib` versions cannot co-link** (`ui-patterns.md`) —
  `__frnt_set_id` is `#[no_mangle]` in both, so it is a link-time
  impossibility, not a tidiness preference.
- **Never gate an *item's* validity on a value that can decrease**
  (`state-authorization-patterns.md`, under "Related-Contracts Mechanism") — an
  already-accepted item whose validity rests on a live cross-contract read, or
  on a mutable aggregate elsewhere in the same state, flips valid to invalid
  over time and peers permanently disagree. Scoped deliberately: a check
  confined to the bytes in front of `validate_state`, `balance >= 0` included,
  is deterministic and fine.
- **Delegate-secret migration must precede contract migration** when a secret
  is an input to the contract's parameters — lose the secret and predecessor
  ids are underivable, and the probe may seal on `SeedLocal`.
- **A state version that skips signature verification is a footgun**
  (`state-authorization-patterns.md`) — the version tag is attacker-chosen.

Consequences added to sections that were otherwise correct:

- Contract parameters: a parameter you might want to set later cannot be set
  later, ever, for that instance.
- State size budget: a count cap over variable-size values bounds nothing;
  multiply by the largest value the other side may send.

## 1.32.0 (2026-08-31)

`dapp-builder` taught contract authors to read the host clock, and freenet-core
**v0.2.132** deprecated exactly that. The file that mattered most said "This is
correct" about the future-skew check — verbatim the pattern the #5465 census
found in every clock-importing contract on the network, and the one being
removed. Stale and confident is worse than missing.

- **`state-authorization-patterns.md` → "Time Handling" is rewritten.** The
  section headed "`freenet_stdlib::time::now()` Exists" is now "Contracts Must
  Not Read the Host Clock", and it gives the reason rather than asserting the
  rule: `update_state` has to be a function of its inputs, because that is what
  makes replicas converge, so a merge that reads the wall clock doesn't merely
  break the merge laws — they stop being well-formed statements about it. Two
  peers eleven minutes apart produce different states from the same delta and
  neither is wrong.
- **What v0.2.132 actually does is stated precisely, without overstating it:** a
  node warns on loading a contract that imports the clock, `fdev verify-merge`
  reports a `host_clock_import` code diagnostic, and nothing traps, nothing
  refuses to load, and no deployed contract broke. The staged plan
  (freenet-core#5465) is named separately, including that the future failure is
  per-*call*, so a contract that imports the symbol without reaching it keeps
  working and needs no re-key.
- **The alternative is given properly, with its cost.** Carry a client-signed
  timestamp inside the state and enforce only monotonicity (`new > current`);
  `freenet-weather`'s `BeaconState.timestamp_ms` is the worked example. A
  client-supplied timestamp is an untrusted hint, so it cannot do the anti-grief
  job the skew check was doing — an author who swaps it in and keeps treating it
  as authoritative has moved the bug. Anti-grief on a per-author log wants a
  count cap or a monotonic counter; capability expiry has no clean in-contract
  substitute, and the entry says so.
- **The sharp edge in the usual replacement is named**, because it is easy to
  walk into: deriving a retention window from the state's own newest timestamp
  is a logical clock, and one future-dated entry sets the reference permanently
  with nothing to heal it, where a wall-clock rule would have recovered.
- **The blessing is gone, not softened.** "This is correct" about the
  future-skew check is replaced by an explicit note that an earlier version of
  the file blessed it, that it is not rescuable by passing the operation's
  timestamp in (an originator-supplied `now` is attacker-controlled), and that
  11 measured contracts silently *prune* future-dated entries, making state a
  function of the evaluating peer's clock. The past-skew self-DoS lesson is kept
  — it never depended on the clock.
- **`fdev verify-merge` is finally named.** `contract-patterns.md` said "the
  conformance checker will tell you which of the two it is" without ever giving
  the command. It now gives it, in both files and in `SKILL.md`:
  `fdev verify-merge --wasm your_contract.wasm --state s1.bin --state s2.bin`.
  A code diagnostic never changes the exit status; the bare no-corpus form
  prints the clock diagnostic on stderr and then exits non-zero asking for a
  corpus, which is a complaint about the corpus and not about the clock.
- **Delegates are unaffected and the docs keep that visible** (private per-node
  state, never replicated, no merge laws). The native-stub UB note survives,
  re-scoped to delegate host-side tests, where it is still live: the
  `MaybeUninit::assume_init()` stub is unchanged in freenet-stdlib `main`.
- Smaller sites: the WASM-utilities block in `contract-patterns.md` marks
  `time::now()` delegates-only, the commutativity-bug list names the clock, the
  timestamp-ordering strategy says the timestamp comes from the signed payload,
  the pitfalls table gains two rows, and `SKILL.md`'s merge-law section carries
  the rule where a reader meets the laws. Also notes that `rand_bytes` is not
  deprecated but is subject to the same determinism requirement inside a merge.

Verified against freenet-core `v0.2.132` (`0ca7e02b`) and freenet-stdlib `main`
@ `99ee584`.

## 1.31.0 (2026-08-30)

Adds one thing to `local-dev` that `dapp-builder` learned in 1.30.0: a delegate's
contract requests are never serviced under `freenet local`.

Every node recipe in the `local-dev` skill already uses `freenet network`, so the
skill does not steer anyone wrong today. The gap is that it never says why that
matters, and `freenet local` is the subcommand a reader of a local-development
skill will reach for on their own. Its own help text calls local mode useful for
development.

- `handle_delegate_with_contract_requests` (`crates/core/src/contract.rs:537`)
  has two call sites, both reached from `contract_handling` (`:1268`) through
  `handle_delegate_notification` (`:2076`) and `handle_contract_event` (`:2209`),
  and `contract_handling` is spawned from one production site,
  `node/p2p_impl.rs:948`, the network node.
  `run_local_node` (`node.rs:5768`) handles `ClientRequest::DelegateOp` by
  calling `executor.delegate_request(...)` straight through (`:5851`), which runs
  `process()` and hands back its outbound messages without acting on them. So a
  delegate's GET, PUT, UPDATE and SUBSCRIBE all do nothing under `freenet local`,
  with no error anywhere. freenet-core#5273 records the `RequestUserInput`
  symptom of the same root cause.
- Delegate notification is dead in local mode as well:
  `send_delegate_contract_notifications` returns immediately when
  `delegate_notification_tx` is `None` (`executor_impl.rs:2169-2172`), and only
  `RuntimePool` sets that field.
- The V2 host functions are the exception, and the entry says so rather than
  flattening it: `get_contract_state`, `put_contract_state` and
  `update_contract_state` are wasmtime imports resolved inside the delegate's own
  execution, so they do reach the local store. `subscribe_contract` registers and
  can never fire.
- A row in the "Common issues" table points at the new section, since a silent
  no-op is exactly what sends someone to that table.

Verified against freenet-core `main` @ `b863ee7c6`.

## 1.30.0 (2026-08-30)

Corrects what `dapp-builder` says a delegate can do with contracts, and adds the
resource limits it never documented. Verified against freenet-core `main` @
`b863ee7c6` and freenet-stdlib `main` @ `99ee584`.

The dangerous claim was in `references/delegate-patterns.md`: a delegate that
subscribes to a contract "is woken by `InboundDelegateMsg::ContractNotification`
whenever that contract's state changes, with no UI open". Notification delivery
does work, but `send_delegate_contract_notifications`
(`crates/core/src/contract/executor/runtime/executor_impl.rs:2168`) fires on any
*local* state commit, so a write that happened elsewhere reaches the delegate only
if the node is subscribed to that contract by some other route. In practice that
route is the app's own UI WebSocket, which goes away when the tab closes, so the
background-service pattern stops working at exactly the moment it was supposed to
earn its keep. That is the failure freenet/delta#30 hit. Delivery is also
best-effort: a `try_send` on a bounded channel, dropped when full.

- **"Read, write, and subscribe to contracts" moved out of "implemented and
  usable today" into a new "implemented, but local to this node" section**, with
  a per-verb table and the evidence for each. A delegate GET is gated on
  `lookup_key` resolving locally (`crates/core/src/contract.rs:759`) and bottoms
  out in `perform_contract_get` (`executor_impl.rs:1431`), a bare
  `state_store.get(&key)`; the V2 error code says so in words,
  `ERR_CONTRACT_NOT_FOUND (-7): contract not in local store`. A delegate PUT
  calls `upsert_contract_state` and emits `NodeEvent::BroadcastStateChange`,
  which fans out to peers *already* interested, where a client PUT opens a
  `put::PutMsg` transaction and routes toward the key
  (`crates/core/src/client_events.rs:519`). A delegate subscribe only inserts
  into `DELEGATE_SUBSCRIPTIONS` (`wasm_runtime/native_api.rs:40`); nothing in
  `ring/` reads it and `contract_in_use` (`ring/hosting.rs:1725`) has no delegate
  term, so it sets no demand, enters no renewal, and exempts nothing from
  eviction. Both gaps are open under freenet-core#4669 and the freenet-core#5467
  epic with no fix merged as of 2026-08-30, and the text says so rather than
  describing a fix as done or as imminent.
- **"Creating other delegates from within a delegate" is no longer listed as
  unimplemented.** The old reasoning was that no such variant exists on
  `OutboundDelegateMsg`. The variant genuinely does not exist and the capability
  is a host function, `DelegateCtx::create_delegate` (stdlib
  `rust/src/delegate_host.rs:642`), registered in the
  `freenet_delegate_management` namespace at
  `crates/core/src/wasm_runtime/engine/wasmtime_engine.rs:2117`.
- **Both message-enum listings were pre-v0.5 and simply wrong.** They showed
  `GetSecretRequest` / `GetSecretResponse` / `SetSecretRequest` as variants, none
  of which exist any more, and omitted every contract variant. Replaced with the
  real definitions from `freenet-stdlib/rust/src/delegate_interface.rs`
  (inbound `:526`, outbound `:701`), including the asymmetry that matters when
  writing a delegate: `InboundDelegateMsg` IS `#[non_exhaustive]` so a `match`
  needs a wildcard arm, while `OutboundDelegateMsg` is NOT, so adding a variant
  there is a breaking change. The doc comment at `delegate_interface.rs:518-519`
  claims otherwise and is wrong; the file now warns about it, and tells the
  reader to check the attribute in the stdlib version they build against.
- **New section on the V2 host-function API**, which was undocumented despite
  being registered and live: the `freenet_delegate_contracts` namespace
  (`get_contract_state`, `get_contract_state_len`, `put_contract_state`,
  `update_contract_state`, `subscribe_contract`), how core detects a V2 module
  by scanning imports, and the traps. The load-bearing one is that **the two API
  versions expose the same operations under the same names and do not do the
  same thing on writes.** V1 PUT and UPDATE go through `upsert_contract_state`
  into `commit_state_update` (`executor_impl.rs:1996`), which emits
  `NodeEvent::BroadcastStateChange` and notifies subscribed delegates. V2
  `put_contract_state` / `update_contract_state` bottom out in
  `put_contract_state_sync` / `update_contract_state_sync` (`native_api.rs:796`,
  `:849`), raw ReDb writes whose own comment says "the V2 path bypasses the
  executor `state_store` chokepoint" (`native_api.rs:814-816`); there is no
  broadcast and no delegate
  notification on that path, so a V2 write lands on local disk and stops. The
  call returns success and reads back locally, so a single-node test cannot see
  it. That is freenet-core#5479, open, and the section says to use the V1
  messages for any write other peers need to see. Also: reads and the subscribe
  gap do apply to V2 identically, and `update_contract_state` is a full state
  replacement that does not run the contract's `update_state` merge. Alongside
  it, the V1 loop's bound, `MAX_CONTRACT_REQUEST_ITERATIONS = 100`, which
  returns a truncated result rather than an error on overflow
  (freenet-core#5454).
- **New section on `freenet local`, which does not run the delegate contract
  loop at all.** `handle_delegate_with_contract_requests`
  (`crates/core/src/contract.rs:537`) has two call sites, both under
  `contract_handling` (`:1268`), which is spawned from one production site,
  `node/p2p_impl.rs:948`, the network node. `run_local_node` (`node.rs:5768`)
  handles `ClientRequest::DelegateOp` by calling `executor.delegate_request(...)`
  directly (`:5851`), so a V1 delegate's `GetContractRequest`,
  `PutContractRequest`, `UpdateContractRequest` and `SubscribeContractRequest`
  are never serviced and nothing reports an error. freenet-core#5273 records the
  `RequestUserInput` symptom of the same root cause; the contract verbs are not
  recorded there. Three of the V2 host functions do work locally, because they
  are wasmtime imports resolved inside the delegate's own execution and
  `Executor::from_config_local` wires the store behind them
  (`contract/executor/runtime.rs:366`, `:380`): `get_contract_state`,
  `put_contract_state` and `update_contract_state` all hit the local store.
  `subscribe_contract` is the exception, and notification delivery is dead
  locally for both API versions, because `delegate_notification_tx` is set only
  by `RuntimePool` (`pool.rs:538`) and `freenet local` builds a plain `Executor`
  (`bin/freenet.rs:183`) that leaves it `None` (`contract/executor.rs:1685`).
  This matters because an agent building a dApp will reach for `freenet local`
  first, see nothing happen, and have no way to tell why.
- **The notification path is narrower than "any local commit".**
  `send_delegate_contract_notifications` has a single call site, inside
  `commit_state_update` (`executor_impl.rs:2108`), which is the merge path.
  Initial-state install and resync-driven applies take a different branch and
  never reach it (freenet-core#5481), and the V2 write path does not notify at
  all (freenet-core#5479).
- **New "Resource Limits" section.** Epoch interruption is the real preemption
  guard: a 100 ms global tick with a per-execution deadline derived from
  `max_execution_seconds` (default 5.0) and `epoch_deadline_trap()`, armed on
  every guest entry including the V2 delegate one. Memory is capped at 256 MiB
  by a wasmtime `ResourceLimiter`. **Fuel metering is off by default in
  production** (`enable_metering = false`), so it is not a live guard and the
  section says not to reason about cost in terms of it. Child-delegate creation
  is bounded by depth 4, 8 per call, 1024 per node and a 10 MiB WASM cap; app
  registrations by `MAX_APPS_PER_DELEGATE = 128`, `MAX_DELEGATES_PER_CLIENT =
  256` and a 30-minute TTL sweep. The section then names what has no guard: no
  cross-invocation cost accounting, an unbounded subscription registry
  (freenet-core#4824), no quarantine or circuit breaker for a delegate that
  panics every invocation (freenet-core#5467 Phase 4, designed not built), and
  no per-delegate observability at all (Phase 0) which is why the subscription
  gap survived so long. Two gaps specific to execution, both freenet-core#5480:
  the epoch trap interrupts guest code only, so a delegate parked inside a host
  call runs to completion whatever the deadline says
  (`wasmtime_engine.rs:695-698`); and delegates do not reach
  `execute_wasm_blocking` (`:2326`, called only from the contract entry points
  at `:1210` and `:1287`), so they get neither the wall-clock backstop nor the
  panic capture contracts get. If the epoch ticker thread dies, contracts fall
  back to the wall-clock poll and delegates fall back to nothing;
  freenet-core#4864 added a heartbeat because that thread stopping is a real
  scenario. The section deliberately does not say delegates are unguarded: they
  are guarded per invocation, and the gaps are specific.
- **New "What a Delegate Is Not Good For Yet" section**: durable pinning of
  content, autonomous background work (there is no scheduled wakeup;
  freenet-core#3972, freenet-stdlib#82 draft, shelved host side in
  freenet-core#4666), fetching arbitrary contracts from the network, and knowing
  its own subscriptions after a restart.
- Smaller corrections in the same file: UPDATE accepts only `UpdateData::State`
  and `UpdateData::Delta` and rejects every compound and `Related*` variant;
  subscribe requires the contract to be known locally on both registration
  paths; there is no explicit unsubscribe, and the `TODO(#2830)` that marks it
  cites an issue that is now closed. The header note no longer says user
  permission requests "may have limited support" and the "User Permission
  Pattern (Limited Support)" heading loses its qualifier: the flow is wired end
  to end through `DashboardPrompter`
  (`crates/core/src/contract/user_input.rs:188`, constructed at
  `node/p2p_impl.rs:950`), which opens the permission page in the browser when
  no dashboard tab is connected and auto-denies after 60 seconds.
- `SKILL.md` Phase 2 suggests splitting delegates "per long-running background
  task", which reads as an endorsement of a capability that is not there yet. It
  now carries a short caveat pointing at the reference section, and that caveat
  also says to test delegate contract access against a real node rather than
  `freenet local`.

## 1.29.0 (2026-08-28)

Corrects the `dapp-builder` claim that contracts cannot read each other's
state, and adds the constraint that actually governs when you may.

The skill said "Contracts reading other contracts' state is planned but not
yet implemented". That is wrong and it misled a reader today. Verified
against freenet-core `main`: `validate_state` can return
`ValidateResult::RequestRelated(Vec<ContractInstanceId>)`, and
`fetch_related_for_validation_network`
(`crates/core/src/contract/executor/runtime/contract_ops.rs`) resolves those
ids and re-invokes with `RelatedContracts` populated, on both the PUT and
UPDATE paths. The supporting machinery is real, not a stub: off-loop
deferral bounded by `MAX_INFLIGHT_DEFERRALS = 256`, an RAII `ResumeGuard`
giving exactly-once resume, and backpressure that surfaces `MissingRelated`
rather than growing unboundedly (freenet-core#4391). freenet-core#2870 is
still open but is itself partly stale — the UPDATE-path `todo!()` it cites
at `runtime.rs:946` no longer exists anywhere in that file.

- The load-bearing addition is the safety rule, not the capability. A
  contract's verdict must be a function of its inputs or replicas diverge,
  so reading an immutable or once-true-always-true fact is safe, and gating
  validity on mutable or growing state is not — "reject if the other party
  has more than N entries" flips as their state grows, and peers validating
  at different moments never converge. That belongs in client-side policy.
- Documents the practical limits: one round only (a `RequestRelated` is
  fetched and retried exactly once, `contract_ops.rs:431-432`, capped at
  `MAX_RELATED_CONTRACTS_PER_REQUEST = 10`), `RelatedStateAndDelta` is the
  client-submittable UPDATE form while bare `RelatedState`/`RelatedDelta`
  are runtime-internal, a related fetch that times out can wedge an UPDATE
  merge (freenet-core#4077), related state resolved during *validation* is
  never captured by the conformance system so such a contract is
  unjudgeable and reads exactly like a clean one (freenet-core#5376), and
  `freenet-scaffold`'s `#[composable]` has no inter-contract awareness
  (freenet-core#2870).

`references/state-authorization-patterns.md` already documented the mechanism
and its limits, so SKILL.md was contradicting its own reference file; SKILL.md
now points at it. That reference told authors to do cross-contract auth in
`validate_state` because `update_state` has no `related` parameter. The
premise is literally true and the conclusion is now the worse advice:
`UpdateModification::requires(vec![...])` exists (stdlib
`src/contract_interface/update.rs:51`) and the host re-invokes `update_state`
with the results as `UpdateData::RelatedState`, and that is the path
conformance can actually see. Section rewritten, with `validate_state` kept as
the documented backstop.

Also corrects two stale version claims found while checking the first:

- "As of May 2026 — River pins `freenet-stdlib = "0.6.0"` but the upstream
  crate is now `0.8`" is out of date in both halves. River's workspace
  `Cargo.toml` pins `0.8.5`, which is the current crates.io release, so the
  reference dApp and upstream no longer diverge. The "track this against
  stdlib 0.8 once River bumps" conditional is dropped.
- The security section attributed the `DEFAULT_CIPHER` / `DEFAULT_NONCE`
  removal to stdlib v0.6.0. Both constants are still present in the
  published 0.6.0 and 0.6.1 sources and gone by 0.8.2; freenet-stdlib PR #75
  merged 2026-05-16T18:00Z and 0.8.0 was published four minutes later, so
  the removal shipped in **0.8.0**. Code referencing them fails against 0.8
  or newer, not 0.6 or newer. The upgrade note now says 0.6 → 0.8 rather
  than stepping through 0.7, which was never published to crates.io.
- The same sweep over `references/`: `build-system.md` carried a
  "(0.6→0.7→0.8)" comment attributing changes to a release that never
  shipped, and its workspace stanza plus `ui-patterns.md` pinned `0.8`,
  `0.6.0` and `dioxus 0.7.3` while claiming to mirror River. River pins
  `freenet-stdlib 0.8.5` (workspace) and `dioxus 0.7.9` (`ui/Cargo.toml`);
  those four pins now say so. The `=0.8.0` pin in `build-system.md`'s
  contract-crate example is deliberately left alone — that section teaches
  pinning every WASM-affecting dependency with `=x.y.z` for contract-ID
  reproducibility, and every dependency in the example is a frozen exact
  pin, so the numbers illustrate the technique rather than tracking a
  release.

## 1.28.1 (2026-08-22)

Corrects the TypeScript client docs' claim about `subscribe`/`disconnect`,
and makes the claim version-explicit so it doesn't go wrong again as
freenet-stdlib ships.

`ui-patterns.md` and `SKILL.md` said stdlib TS made `subscribe` and
`disconnect` promise-based the same way as `get`/`put`/`update` — resolving
on the matching response, rejecting on timeout/close/host-error. Checked
against freenet-stdlib's `typescript/src/websocket-interface.ts`: on every
npm-published version through 0.3.0 (latest on the registry as of
2026-08-22), `get`/`put`/`update` really do await a per-request
pending-queue entry, but `subscribe()` and `disconnect()` just call the
synchronous `sendRequest()` and return — the promise resolves on send, never
on response, so it can't catch a subscribe failure (e.g. the per-client
subscription cap). A developer hit exactly this: their subscribe failures
were silently invisible because a `try/catch` around `await api.subscribe()`
can never fire on those versions.

While this fix was in flight, freenet-stdlib PR #94 landed on `main`
(2026-08-22) making `subscribe()` genuinely correlate to its response —
ships as TS package **0.4.0**, not yet published to npm. `disconnect()` is
untouched by #94 and stays fire-and-forget in every version.

- `ui-patterns.md` and `SKILL.md` now state both behaviors explicitly by
  version: pre-0.4.0 (the callback-based workaround via
  `onSubscribeResponse`/`onErr`) and 0.4.0+ (the `try/catch` pattern is
  correct).
- `disconnect` is documented as resolving on send in every version, with no
  version caveat needed.

## 1.28.0 (2026-08-21)

The guide taught HOW to resolve a pointer but never WHO should, so a reader had
no way to tell whether it applied to them. Adding resolution where it cannot help
buys a network dependency and a new failure path in exchange for nothing.

- **The pinned-in-time test.** You need a pointer if a copy of your code can still
  be running long after the artifact it addresses has moved: anything installed,
  vendored or bundled, and anything deployed on its own schedule. You do not, on
  engineering grounds, if you are rebuilt and redelivered whenever that artifact
  changes, which is the ordinary case for a Freenet web app served from a
  container republished in place.
- **Vendoring a copy is the same trap with an extra step**, and looks like a build
  artifact rather than a stale reference. One app in this ecosystem vendored a
  delegate six generations and three months stale and registered it on startup.
- **A backward-searching recovery cannot rescue a stale anchor.** If your idea of
  "current" is out of date, the live state is FORWARD of everywhere your probe
  looks, and you may write an ancient copy onto a retired address. A build-time
  assertion that your bundled hash is current protects the binary when built, not
  when run.
- **River's UI is documented as a deliberate exception rather than left as a
  contradiction.** It resolves despite the test saying it need not, because it is
  the reference people read when learning to build Freenet apps. Copying that
  choice means copying its constraint: resolving forward inverts the
  compatibility direction, so an old client can meet newer state, and the
  dangerous half is WRITING, not reading. The bound to adopt is refusing to write
  to an unrecognised generation and staying read-only until reloaded.

## 1.27.0 (2026-08-19)

Two additions to `building-on-other-apps.md`, both from the delegate-succession
work, which is the first consumer to treat a pointer record as an authorization
input rather than as an address. That raises the bar on two things the file
previously stated too weakly.

- **How durable the anti-rollback floor must be.** "Persist it" invites
  `localStorage`, which an attacker can clear. The rule is now a test: the floor
  must be at least as durable as whatever it guards, and stored beside it,
  because clearing the floor is exactly as useful to an attacker as defeating
  it. With the reassuring corollary, so nobody defends against it: a freshly
  installed old version has an empty floor AND an empty store, so floor and data
  are born together and the danger is only in separating them later.
- **The scope note now names a failure that is silent on both sides.** Freenet's
  host secret enumeration is best-effort by design: `list_secret_keys` calls
  `unwrap_or_default()` on an unreadable registry and returns an EMPTY LIST
  rather than an error, and `register_key` can store a value while declining to
  register it, warning only on the node. So a handover can enumerate, ship what
  it found, report an honest success, and still have moved a subset, with
  nothing the user or the app can inspect. Verified in freenet-core's
  `secrets_store/store.rs` (`list_secret_keys` at :1508, the cap
  `MAX_REGISTERED_KEYS_PER_SCOPE = 4096` at :102), not taken from a summary.
  The rule that falls out: treat "the data arrived" as a separate claim needing
  its own evidence, and never infer it from the mover reporting success.

## 1.26.0 (2026-08-19)

Three gaps freenet-core#2776 lists as outstanding for this skill.

**The `freenet-migrate` writer seam** (`delegate-patterns.md`). The crate decides
what to migrate; the app supplies the write, and four constraints on that write
are invisible to the crate. Never-clobber is the app's choice and
`UnionAllGenerations` rests entirely on it, so an overwriting writer installs the
*oldest* generation's value with a clean report. An aggregate secret is
read-merge-write, where skipping hides entries and overwriting deletes them.
Markers must be durable when `record_marker` returns, since the crate never
flushes one. And the cross-generation policy is a deliberate choice with a cost
either way, not a default to leave alone.

**Two operational facts** (`build-system.md`). Build-caching bugs cannot be
reproduced in a git worktree: `.git` is a file there, so a `build.rs` naming
`../.git/HEAD` in `cargo:rerun-if-changed` makes the script always-dirty, which
is why Delta's stale-table bug survived investigation. `cargo:` directives are
also parsed from stdout only, so `eprintln!("cargo:warning=...")` renders nothing
and a `cargo:warning` is never a gate. Separately, a publish gate must be wired
into the publish task itself: ghostkeys' author-key check lived only in CI while
the publish path depended on a different script.

**Three review questions** (`upgrade-and-migration.md`). Does the guard at a seam
check both sides of it? Is the test double above or below the bug you care about?
Is the operation idempotent with respect to the UI as well as to stored data?
The last one is Delta's editor bug, where a storage-idempotent no-op merge still
wiped the user's unsaved typing.

## 1.25.0 (2026-08-18)

Summary SIZE guidance, alongside the determinism guidance that was already here.

Summaries turn out to be ~23.7% of all outbound bytes on the network, with a
fleet-mean summary of 16,675 bytes against a protocol digest-entry size of 21
(freenet-core#5153). The skill told authors to make summaries deterministic and
smaller than state, but gave them nothing to check against — so a summary could
satisfy every stated rule and still be two orders of magnitude too big.

Adds ten checkable rules under "Keep summaries small", each grounded in a
measured finding from a River audit rather than general advice. The ones most
likely to change what an agent writes:

- A value only ever compared for equality must be a digest, not the thing it
  fingerprints. River carried raw Ed25519 signatures to run `>` and `contains()`;
  the digest form measured 135.27 -> 28.01 bytes/entry.
- Assert the encoding, never derive it. The same 64 bytes cost 66 CBOR bytes as a
  byte string and 119 as a derived tuple; a wrong figure survived an issue, a PR
  body and a review.
- A lossy bucketed summary is legal when apply_delta is idempotent, and makes the
  summary constant-size (K=16 -> 145 bytes, independent of N).
- A summary is a wire-format commitment: changing it re-keys the contract and
  strands a generation that keeps failing anti-entropy forever.

## 1.24.0 (2026-08-18)

Pointer adoption went from two records to five, so the adoption table in
`building-on-other-apps.md` was stale within a day of being written. That table
is the one thing in this skill that goes wrong purely by the passage of time —
it states which apps an integrator can rely on resolving *today*.

- **Atlas and Delta have published.** The table now lists all five live records:
  River's two, Atlas's `atlas.index-contract`, and Delta's `site-contract` and
  `site-delegate`. All five were verified by resolving them from the live
  network, not by reading the repos that generated them.
- **Author keys are deliberately not listed here.** The table carries pointer
  *addresses* only, which are public routing information, and sends the reader
  to each app's own `FREENET.md` for the verifying key. Reading a trust anchor
  out of a third-party table is the exact mistake the surrounding section warns
  against, and listing them here invited it.
- **Noted that the author-key encodings differ** — River's and Delta's are
  `river:v1:vk:`-prefixed base58, Atlas's is bare hex, and both decode to the
  same 32 raw bytes. An integrator who writes one parser and assumes will fail
  on the second app they try.
- **Called out that ghostkeys still has no record.** It is the app whose re-keys
  motivated this file, so a reader is most likely to reach for a pointer exactly
  where one does not yet exist; that reader needs the bundle-fetch fallback.

## 1.23.0 (2026-08-17)

> Updated 2026-08-18: the pointer contract is now LIVE. River published the
> first two records (`river.room-contract`, `river.chat-delegate`), both
> verified from the network and resolved through `resolve_app_pointer`. Adoption
> is still thin — Atlas and Delta have records prepared but unpublished, and
> everything else including ghostkeys has none — so the bundle-fetch fallback in
> `building-on-other-apps.md` remains the right path for those apps.
>
> **Superseded by 1.24.0 (later on 2026-08-18):** Atlas and Delta have since published.
> The adoption note above is kept as it stood on the 18th; the current list is
> the table in `building-on-other-apps.md`.

The skill covered how to survive *your own* re-keys and said nothing about
surviving *someone else's*, which is the problem third-party integrators
actually have.

- **New `references/building-on-other-apps.md`** — the consumer side of
  addressing. A backward probe searches backward from a key you already hold, so
  it cannot help an integrator who is pinned to a key that has since moved;
  neither can pinning a version of the author's crate, which pins you to their
  view of the key as of their release. The answer is to resolve the author's
  pointer at runtime. Covers the three things integrators get wrong (deriving
  with the pointer's params instead of your own, not persisting the anti-rollback
  floor — including after a withdrawal — and handling only the two `PointerOutcome`
  arms that carry a record, which silently no-ops on the other five), and states
  the scope boundary: the pointer solves **addressing only** and says nothing
  about whether state or secrets under the old key survived.
- **The resolver is published, and the skill said no resolver existed.**
  `references/upgrade-and-migration.md` described the pointer contract as
  "emerging, not yet consumable" with "no client resolver exists yet". A
  resolver ships in `freenet-migrate` 0.6.0 (`freenet_migrate::pointer`), so
  that text was out of date; corrected, with the author-side and consumer-side
  halves cross-linked. Note this is a claim about the *resolver*, not about
  adoption: pointer adoption is thin, so the new file and the SKILL.md callout
  both say to expect the webapp-bundle fallback to be the working path for most
  apps today.
- **`delegate-patterns.md` → "Depending on Someone Else's Delegate"** now offers
  the pointer as the principled mechanism alongside the existing webapp-bundle
  fetch, and is explicit about what the bundle pattern does not give you: no
  author signature over the answer, no rollback protection, no withdrawal signal.
- **Skill description now names integration**, so the skill loads for "how do I
  read another app's contract" and not only for building or upgrading your own.
- **Version housekeeping:** `marketplace.json` was still at 1.20.0 while this
  changelog had already published 1.21.0 and 1.22.0 — both landed directly on
  main, and the version-bump workflow only triggers on `pull_request`, so it
  never ran for them. Bumped straight to 1.23.0. The CI trigger gap is filed
  separately; this entry only fixes the drift.

## 1.22.0 (2026-08-17)

Canonical serialization was documented for summaries only, and the commutativity
example stored state in a `HashMap` — teaching the defect it warns about
elsewhere.

- **State must serialize canonically, stated as a requirement.** Peers decide they
  have converged by comparing state *bytes*, so two peers holding the same logical
  state in a different byte order heal forever without agreeing. A `HashMap`
  anywhere in state serializes in insertion order, which depends on the order
  updates happened to arrive.
- **Fixed the "Set-Based Operations" example** to use `BTreeMap` rather than
  `HashMap<VerifyingKey, SignedMember>` for state.
- **`SKILL.md`: the rule now covers state as well as summaries**, and says why the
  merge laws are checked on exact bytes — canonical encoding is a platform
  requirement (freenet-core #5320), which is what makes exact comparison correct
  rather than over-strict.

## 1.21.0 (2026-08-17)

The merge laws were stated as a commutative monoid: associativity, commutativity
and identity. Idempotence was missing, which is the one Freenet's delivery model
makes unavoidable and the one live contracts are actually breaking.

- **`contract-patterns.md`: idempotence is now a stated law**, with its own
  property test, and the section is framed as a join-semilattice rather than a
  commutative monoid. Delivery is at-least-once, so the same state or delta
  legitimately arrives more than once (a retry, a re-subscribe, anti-entropy
  healing a divergence); a merge that changes the state on re-application never
  settles, and gossips an endless stream of "new" states while doing it.
- **Called out that identity does not imply idempotence.** `merge(A, I) == A`
  and `merge(A, A) == A` are different requirements, and a merge that appends
  rather than unions satisfies the first while failing the second — which is the
  shape of the defects found in the wild.
- **`SKILL.md`: the one-line summary named only commutativity**; it now names all
  three laws and points at the detail.
- **Renamed the section from "Commutative Monoid Requirement" to "Merge Law
  Requirements"**, and updated every cross-reference. A heading naming three of
  the four laws while the body named four is the same drift that lost idempotence
  in the first place. The `update_state` doc comment in the trait example said
  only "MUST be commutative"; it now names all three laws and points out that
  merging IS `update_state`.

Evidence: freenet-core #5153 attributed the largest single source of network
traffic to contracts whose merges do not converge, and the #5320 conformance
survey found a live contract whose `merge(A, A)` never reaches a fixpoint, plus
three more breaking commutativity.

## 1.20.0 (2026-08-13)

Two ways the recommended upgrade mechanism loses user data silently. The docs
described one of them as correct behaviour, and did not mention the other at all.

- **`freenet-migrate` is 0.6.0** on crates.io (published 2026-08-13);
  `freenet-migrate-build` stays 0.2.0. The break is on the contract half only.
  Adopters (River, Delta, ghostkeys, Atlas) pin `0.5` and do not pick it up
  automatically, so the "adopters drive it at 0.5.0" statements are left alone.
- **`contract-patterns.md`: the `ProbeDriver` description was pre-0.6.0 and
  described the bug 0.6.0 fixed.** It said "a timeout advances" and "exhaustion
  seeds the local snapshot". Replaced with the shipped semantics: `ProbeIo::get`
  returns a three-way `ProbeAnswer` (`State` / `Absent` / `Unknown`), a timeout is
  `Unknown` and never a miss, `on_timeout` is deprecated and is not a drop-in,
  `SeedLocal` requires every candidate to have answered, and
  `Indeterminate { local, unresolved }` is the new outcome for an incomplete walk.
  Adds the limit the crate now states outright: a Freenet `NotFound` is the
  strongest negative the network can give and is still not proof of absence, so no
  outcome licenses recording the migration as finished.
- **New: `upgrade-and-migration.md` → "Probe before you write to the new key".**
  The migration trigger is "the new key has no real state yet", so any earlier
  write to the new key permanently suppresses it. Silent, and it reads as success.
  River has shipped this since 2026-05-20 across seven room-contract re-keys
  (freenet/river#621), found by a rehearsal rather than by CI, because the pin over
  it asserted the probe call *exists* while it was unreachable. Existence is not
  reachability: pin the outcome, not the call. Cross-referenced from `SKILL.md`,
  `contract-patterns.md`, and playbook step 5.

## 1.19.1 (2026-08-12)

Corrects the delegate-half status again. 1.19.0 replaced "still a documented
stub" with "no production adopters yet" and "sound design, unproven in the
field". That is now wrong too: `freenet-migrate` 0.5.0 is on crates.io and
River, Delta and ghostkeys all drive its delegate-side entry points on `main`
(verified against each repo's `origin/main`, not a local checkout).

- Version references updated from 0.4.0 to 0.5.0 across `SKILL.md`,
  `contract-patterns.md`, `delegate-patterns.md` and `upgrade-and-migration.md`.
  `freenet-migrate-build` stays at 0.2.0, which is still the published latest.
- `delegate-patterns.md`: the "two options, weigh the crate's zero-adopter
  status" framing is replaced with a single recommendation. ghostkeys no longer
  belongs in it as the hand-rolled alternative, because ghostkeys' own sweep now
  drives the crate; its adoption is described as the shape to copy instead.
- Documents `SuccessorSecretsIo`, the load-bearing part of the 0.5.0 breaking
  change. The raw `(key, value)` copy it replaced is wrong for any app whose
  stored items carry cross-entry invariants, and it fails silently.
- The mocked-I/O caveat is kept, since it is still true that the crate has no
  integration test against a real node or a real WASM delegate. The field
  evidence comes from the adopters. ghostkeys and Delta each gated their
  adoption on a differential test against their prior sweep.
- Adds pointers to the `freenet-migrate-adoption` skill from the four places
  that assert "existing apps adopt it without a rewrite". That claim is about
  const shapes and is not a procedure; the procedure lives in that skill.

## 1.19.0 (2026-08-09)

Delegate secret migration docs described the node-level copy-forward as a
work-in-progress stub. It isn't in progress — it was designed, shipped, found
forgeable, and disabled, and after three rejected trust-model designs,
app-level migration is now settled standing policy rather than an interim
measure. The skill previously said "still a documented stub" and "future
work"; both read as "wait for it," which is the wrong guidance for an agent
building a dApp today.

- `delegate-patterns.md`: adds "Delegate secret migration: no core mechanism,
  and why" — the full history (`RegisterDelegateWithPredecessors`,
  freenet-core#4908, shipped then disabled by freenet-core#5199; wire variant
  removed from freenet-stdlib `main` in #91 but **0.9.0 is unreleased**, so
  crates.io is still 0.8.5 and what protects nodes is the call-site disable),
  the three rejected trust-model designs, and concrete guidance.
- Documents that app-level does **not** mean bespoke-per-app:
  `freenet-migrate` 0.4.0 already packages the delegate-side probe
  (`migrate_delegate_secrets`, `register_delegate_with_migration`,
  `PredecessorSecretsIo`) — with the honest caveat that it has no production
  adopters and its ~50 tests all drive mocked I/O, so ghostkeys' hand-rolled
  sweep remains the field-proven shape it codifies. Also names the
  no-user-consent limitation explicitly.
- Resolves an internal contradiction on River's `signing_key:` secret: it is
  never *exported* from the old delegate, but `migrate_signing_key` re-seeds
  the new delegate's copy from `RoomData.self_sk`. Keeps the freenet/river#612
  warning about `self_sk`'s incidental survival.
- `upgrade-and-migration.md` and `contract-patterns.md`: correct the same
  "still a documented stub" / "future work" framing to match.
- `upgrade-and-migration.md`: documents the ecosystem-standard pointer
  contract (freenet-core#5194 record format settled, governance questions
  open; merged via freenet-migrate#9 as a deliberately unpublished in-repo
  crate whose frozen WASM is the deliverable) as an addressing option —
  explicitly flagged as unconsumed scaffolding with no client resolver yet.
- Corrects stale `freenet-migrate` 0.3.0 → 0.4.0 across all four files
  (`freenet-migrate-build` 0.2.0 is still current and unchanged).
- All four touched files now point to
  [freenet-core#2776](https://github.com/freenet/freenet-core/issues/2776) as
  the live-maintained canonical status source, so future drift is a stale
  link to fix rather than restated claims to re-verify.

## 1.18.0 (2026-08-06)

Webapps are upgraded IN PLACE at a permanent URL. The skill said the opposite.

A dApp developer built their own redirect contract to get a stable URL, because
the skill told them every release rotates it. It doesn't. A web container
contract's key is `BLAKE3(container_wasm || publisher_key)`, and the UI is
neither — it is the contract's *state*. Rebuilding a UI cannot move its address.
River has published dozens of releases to one unchanging key this way, and
`fdev website update` is the supported one-command path.

The skill contradicted itself: `delegate-patterns.md` stated the mechanism
correctly, while `facade-pattern.md` opened on the false premise and `SKILL.md`
told every developer shipping more than one release to plan a facade contract
"from day one" — i.e. to hand-build exactly the redirect that isn't needed.

- Adds `references/web-container-contract.md`: how a webapp is addressed, why
  the URL is permanent, `fdev website init/publish/update`, and the operational
  hazards around it — including one that permanently bricks a live site.
  `fdev` versions are unix seconds (~1.78e9), so replacing them with a
  hand-rolled counter seeded below that value makes every future publish fail
  forever, with no recovery. The page now says to keep fdev's versioning unless
  you have a reason not to, and to seed strictly above the current on-network
  version if you switch.
- Documents the `--contract-wasm` pin as a real trade-off rather than a free
  win: it buys a permanently stable address and costs you a frozen container
  implementation that can no longer receive upstream fixes. Also covers where
  the WASM actually comes from (rebuilding it from source yields different
  bytes and silently publishes to a new URL), and that `fdev website list` and
  `init` ignore the pin and will report a different key after an fdev upgrade.
- Covers unrecoverable signing-key loss with real custody guidance (three
  backups, `chmod 600` since `init` doesn't, and the macOS config path, since
  backing up the wrong path looks identical to having a backup), the 50 MiB
  state cap, and rehearsing the first publish against a local node.
- Rewrites `facade-pattern.md` around what it is actually for: moving an
  audience to a *different* contract after a deliberate container-WASM
  migration or key rotation. Not release mechanics.
- Corrects `build-system.md`'s "contract ID reproducibility caveat", which
  blamed ID rotation on the signer's timestamp. That timestamp goes into the
  webapp metadata, which is state; it changes the state at an unchanged ID,
  which is the upgrade mechanism itself.
- Scopes `upgrade-and-migration.md`'s "there is no in-place upgrade" to WASM
  changes, since read flatly it is the sentence that causes this whole mistake.

## 1.17.0 (2026-08-04)

Document where large binary assets (audio, video, images, uploads) belong:
their own contract, not the webapp bundle.

The existing "State Size Budget" guidance already said to shard unbounded
data by write-concurrency unit, but never spelled out the mechanism for the
common case of a UI wanting to serve a media file — an agent following only
"vendor your assets" from the CSP section would reasonably conclude large
files need to ship inside the webapp bundle too, which hits the 50 MiB hard
cap fast and forces re-publishing every asset byte on any unrelated UI
change.

**New section in `ui-patterns.md`**: any contract's non-HTML files are
servable at `/v1/contract/web/{KEY}/{path}`, and that path is same-origin
with the UI's own iframe no matter whose key it names, so a UI can embed
`<audio src="/v1/contract/web/{ASSET_CONTRACT_KEY}/track.mp3">` pointing at
a *different* contract instance without tripping the gateway CSP. Splitting
assets out this way also lets demand-driven hosting retain/evict each asset
independently of the UI contract's own popularity.

## 1.16.0 (2026-08-04)

Make the delegate-reference problem something an agent will actually *find*.

1.15.0 documented it, but only where an agent already reading about delegates
would look. The people most affected have apps that already work and no reason
to open that page.

**A grep, at the top of SKILL.md.** An agent picking up an existing Freenet app
is now told, before anything else, to check whether it hardcodes a platform
delegate's key — with the command to run. That constant goes stale on every
re-key of a delegate the app does not own, including a bare version bump, and
the failure is silent: every request comes back looking like "this user has
nothing stored".

**How to read client-side delegate errors**, which the skill had never covered.
`Missing` means the delegate is not registered — almost always a stale
hardcoded key, and *not* "the user has no data". `ExecutionError` covers rate
limiting and is transient. Includes the caveat that `Missing` is never proof a
user has nothing, since `UnregisterDelegate` leaves secrets behind, and a
version note: up to freenet-core v0.2.119 the websocket layer also emitted
`Missing` when throttling, so on those nodes the two cannot be told apart at
all (fixed in freenet-core#5146).

That overloading is why the August 2026 ghostkeys breakage was hard to
diagnose. The affected app's error handling was correct and still produced a
misleading message, because the protocol gave it nothing to distinguish an app
that needed updating from a user who had never bought a key.

## 1.15.0 (2026-08-04)

Add the consumer side of delegate re-keying, which the skill had never covered.

Everything about delegate migration was written from the **author's**
perspective: your delegate re-keys, so migrate your users' secrets forward. The
other half was missing — **you are a consumer of other people's delegates too**,
and their re-keys break you in a way no migration fixes, because your reference
to them is a build-time constant.

The failure is silent and actively misleading. After a re-key your requests
address an empty namespace, and every response looks exactly like "this user has
nothing stored" — not like an error. No amount of care in your error handling
distinguishes them, because at the protocol level they are identical.

It happened: the ghostkeys delegate was re-keyed twice in one day, every
integration broke, and the first anyone knew was a user reporting their Ghost
Key working in the vault but not elsewhere — the app had told them to go and buy
one they already owned (freenet/ghostkeys#21).

The guidance is to fetch the current key at runtime from something whose address
is stable — a webapp contract's id survives every update of its own state — plus
what to do when that fetch fails (not: fall back to a stored key), and an honest
note that one hardcoded constant remains.

Also states the obligation in the other direction: if you publish a delegate
others depend on, its key is a public API whether or not you intended it.
Publish the current one in the same operation that changes it, gate the publish
on the two agreeing, and never bump a version alone — a bump re-keys the
delegate and breaks every consumer for nothing.

## 1.14.0 (2026-08-04)

Pin the coverage-oriented review agents to Sonnet. They previously carried no
`model:` field, so every one of them inherited Opus from the session — and a
Full-tier review spawns four or five at once.

Measured over the Aug 2-4 window on the uprizer account: subagent sidechains
were 13,007 of 19,615 API calls and roughly 58% of consumption. These agents
read a diff and report `file:line` findings; that is not work that needs Opus.

- `big-picture-reviewer`, `testing-reviewer`, `code-first-reviewer`,
  `codebase-investigator`: `model: sonnet`.
- `skeptical-reviewer` deliberately stays on the session model. It is the
  adversarial bug-hunt lens and the main regression defense, which is the
  thing least worth economizing on.

## 1.13.0 (2026-08-03)

Two additions to the ghost key purchase round trip, both from watching the flow
end to end rather than from reading the API.

**`return_path`.** `return_to` only ever landed a donor on the app's *root*, so
an app that sent them off from a deep-linked view got them back with their
place lost. It now takes a relative route alongside the contract id — a
sub-path, a `#route`, or both — while the vault still synthesises the
`/v1/contract/web/<id>/` prefix itself, so the route only decides what follows
and is refused if it could climb out of the contract.

**Do not gate the action on a cached identity check.** This is the failure that
actually bites in this flow, and it is silent: an app checks `HasIdentity` at
load, renders "buy a ghost key", the user buys one — and the tab they return to
is the one that already checked. There is no callback from the vault, and the
vault opens in a *new* tab, so the original can sit there indefinitely
insisting they have no key.

The fix is not polling or focus listeners; it is not depending on the cached
answer. Use `HasIdentity` to decide what to **offer**, never to decide whether
the user may **attempt**. Let them try, call `SignWithDefault`, and branch on
the result — it prompts if the app holds no grant and returns
`NoIdentityAvailable` only when there is genuinely nothing to sign with. An app
written that way detects nothing, and a stale tab costs one extra click instead
of dead-ending.

## 1.12.0 (2026-08-03)

Bring the ghost key integration guidance in line with the delegate published
today (`ghostkey-common` 0.2.4, live on the network). The old text described an
API that has since changed shape, and developers are reading it now.

**`HasIdentity` is new, and is what most apps want first.** It answers "does
this user have a ghost key at all" *without prompting*, and is deliberately not
permission-filtered — so an app can decide whether to show a buy-a-key button
before asking the user for anything. Nothing could answer that before:
`RequestAnyAccess` always prompts so it cannot be polled, and `ListGhostKeys`
is permission-filtered, so an app holding no grant sees an empty list and
cannot distinguish "the user has none" from "I have not been allowed yet". It
also reports `unusable` — identities whose certificate is present but whose
signing key is gone, which appear healthy in a key list right up until they
fail to sign.

**`SignWithDefault` is now the recommended signing path.** It needs no
fingerprint, and where the app holds no grant the delegate shows a key picker
and replays the request on approval — so the separate `RequestAnyAccess` step
the sketch used to lead with is no longer required. It remains the right call
when you want the fingerprint itself, to display or to store.

**`NoIdentityAvailable` was described wrongly.** The skill said it "means the
user has no ghost key". It means no identity is available *to sign with*:
either the vault is empty, or every identity in it has lost its signing key. It
is specifically *not* returned because the caller lacks permission — that was
the old delegate behaviour, and following it sent users who had already paid
off to buy a second key.

Also documents `GetDefaultKey` returning `None` as "you have no grant" rather
than "the user has no key" (it never prompts, deliberately — an app must not be
able to put a dialog in front of someone by asking a question), and the
`/ghostkey/create/?return_to=<contract id>` round trip so an app can get its
users back after a purchase instead of stranding them in the vault.

The maturity note gains the rough edge worth naming for anyone building a
delegate: a republish moves the delegate key, recovery depends on a committed
registry of previous keys, and both the recovery sweep (freenet/ghostkeys#8)
and build reproducibility (#9) have had real bugs there. Both are closed; the
shape of the risk is permanent.

## 1.11.0 (2026-08-03)

Correct two stale claims that were actively steering readers toward worse
designs. Both were found while designing ghost-key-gated room membership; both
had already been overtaken by shipped freenet-core work.

**`delegate-patterns.md` said delegates cannot run background tasks or touch
contracts.** It listed "create, read and modify contracts", "request user
permission" and "run background tasks" as *planned but not yet fully
implemented* — contradicting this skill's own SKILL.md, which describes
background tasks as a delegate capability. The implemented reality:
`OutboundDelegateMsg` carries `GetContractRequest`, `PutContractRequest`,
`UpdateContractRequest`, `SubscribeContractRequest`, `SendDelegateMessage` and
`RequestUserInput`, each with handlers in freenet-core, and core keeps a
`DELEGATE_SUBSCRIPTIONS` registry that delivers `ContractNotification` to a
subscribed delegate when contract state changes — with no UI open. That is the
long-running background service the doc said did not exist, and the ghostkeys
delegate already ships the permission-prompt path in production. Only
*creating* a delegate from within a delegate remains unimplemented.

Consequence of the error: a reader designing anything that needs verification
too expensive to sit in a contract's validation path would conclude there was
nowhere to put it, and either abandon the design or reach for a centralized
server.

**SKILL.md documented freenet-core#4857 as a live limitation.** That issue —
"State updates permanently lost for rarely-changing fields: silent
ContractQueueFull drop + sender-side neighbor-summary poisoning" — is CLOSED.
The section told readers to expect multi-minute staleness on config, permission
and ban-list fields, and to let important changes "ride alongside a field that
ships frequently". The shipped fix has the queue-full receiver emit a
`ResyncRequest` that clears the sender's poisoned summary, throttled to one per
(contract, peer) per 30s (#4251 showed one-per-dropped-delta amplifies into a
full-state storm; #4862 hardened it against bridge backpressure).

The genuinely useful part of that section — `BTreeMap` never `HashMap` in
summary types, because ciborium serializes `HashMap` nondeterministically and
breaks core's byte-level convergence check — is kept and promoted to its own
heading, since it stands independently of the bug.
## 1.10.5 (2026-08-01)

Warn against unqualified mobile deployment. `SKILL.md` listed the UI's
location as "Web Browser (SPA) or native app" with no caveat, which reads
as license to generate a mobile wrapper on request.

- `SKILL.md`: note under the User Interface component that "native app"
  means desktop — Freenet does not currently support running a full node
  on mobile. Any production mobile wrapper must be clearly flagged as
  experimental, with likely bandwidth/battery/thermal/CPU/background-
  execution problems called out, resource measurements required before
  it's called viable, and no representation as an official Freenet client
  without Freenet Project approval.

## 1.10.4 (2026-08-01)

Publish as an npm package for OpenCode compatibility (originally PR #4). Adds
`package.json` and an `index.js` programmatic API (`listSkills`, `getSkill`,
`readSkill`, `listPlugins`, `getPluginSkills`, etc.) so agents/tools can
consume skills without a Claude Code-specific install path.

The original PR hardcoded the skill list (3 of the then-current 7 skills)
and invented a two-bundle plugin structure that didn't match
`.claude-plugin/marketplace.json`'s actual single `freenet` bundle. Both had
already gone stale by review time. Rewrote `index.js` to discover skills
from the `skills/` directory and plugin bundles from
`.claude-plugin/marketplace.json` at require-time instead of hardcoding
either, so this can't drift out of sync again. Updated README's Available
Skills, OpenCode install, Repository Structure, and Programmatic API
sections to match the current 7-skill lineup.

Review also found: `package.json`'s `files` field omitted `.claude-plugin/`
(so a real npm install would ship without `marketplace.json` and
`listPlugins()`/`getPluginSkills()` would silently return empty — fixed),
and `readReference()` had no path-containment check (fixed). Skill/plugin
maps now use `Object.create(null)` so a `__proto__` lookup returns `null`
instead of `Object.prototype`.

## 1.10.3 (2026-08-01)

Add a strong recommendation to keep contract state small. `dapp-builder`
covered the 50 MiB hard cap (`state-authorization-patterns.md` → "State
Size Budget") but never framed state size as a UX concern — a GET
transfers the entire state before the UI can render, so size is felt
directly as load latency, and WASM execution cost scales with it too.

- `SKILL.md`: new Phase 1 key question — target well under 4 MB per
  contract instance, not just under the 50 MiB cap, and shard by the
  natural unit of write concurrency (per room/user/time-window/shard-key)
  when a kind of data can grow unbounded, rather than letting one
  instance absorb it all.
- `references/state-authorization-patterns.md`: new "Design target: stay
  well under 4 MB per instance" paragraph in the State Size Budget
  section, distinguishing the correctness backstop (50 MiB) from the UX
  design target (4 MB). The existing inbox example (~32 MiB worst case)
  is reframed as a bound the new target argues for revisiting, not one
  that's already settled.

## 1.10.2 (2026-07-30)

Correct the delta requirement added in 1.10.1. That version stated it as a flat
"`get_state_delta` MUST return zero bytes to an up-to-date peer", which is wrong
as a hard rule and would mark a correct live app noncompliant.

Atlas's index contract hand-rolls `get_state_delta` around a plain, non-`Option`
delta struct and serializes it unconditionally, so against its own summary it
returns `IndexDelta { key_auth: None, records: [] }`, about 20 bytes of CBOR
rather than zero (ciborium serializes structs as maps and writes the field
names). Atlas is behaving correctly. It has no all-`None` collapse because it
does not use `freenet-scaffold`; River clears the zero-byte bar only because the
`#[composable]` macro gives it one. A rule that flags Atlas is a false positive
aimed at a real app.

The requirement is now three tiers:

- **MUST NOT** return a delta containing the state, or approaching its size. This
  is the actual defect: freenet/freenet-core#5056 returns 25,403 bytes against a
  24,832-byte state.
- **SHOULD** return a literally empty `StateDelta`. Zero bytes is the only result
  that passes core's converged check.
- **Acceptable**: a few tens of bytes of encoding framing from an all-empty
  struct. Not ideal, not a bug, no penalty.

The discriminator is delta size relative to state size, not an absolute byte
count. Roughly 20 bytes against a 500 KB state versus a state-sized delta is five
orders of magnitude, and no encoding choice moves a contract across that gap.

- `references/contract-patterns.md`: section retitled "The Delta to an Up-to-Date
  Peer" and restated in the three tiers. The all-`None` code block is now framed
  as why you may see a few tens of bytes and why that is tolerable, rather than
  as a defect, and the byte figure is corrected (28 bytes measured for the
  three-field CBOR example, against the 10-15 claimed in 1.10.1, which assumed an
  encoding that does not write field names). Adds the actionable difference for
  an author: `#[composable]` gives you zero bytes for free, a hand-rolled
  `get_state_delta` has to add the collapse itself. Describes core's converged
  test as it actually works, byte-identical summaries first and the
  `get_state_delta` probe only when summary bytes differ
  (`ring/interest.rs`, `broadcast_queue.rs`). The test now asserts the size bound
  that is the real requirement rather than `== 0`.
- `SKILL.md`: same reframing in the *Data Synchronization & Consistency*
  paragraph and Phase 1 step 4.

The companion stdlib change carries the same correction: the "may result in the
contract being deprioritized or removed" consequence is scoped to the MUST NOT
tier only (freenet/freenet-stdlib#90).

## 1.10.1 (2026-07-30)

Document a contract-correctness requirement that was previously undocumented
anywhere: **`get_state_delta(S, summarize_state(S))` must return a literally
empty `StateDelta`, zero bytes.** If a peer's summary matches your state, that
peer already holds everything you have, so there is nothing to send. A contract
that returns anything non-empty there re-ships data the peer already has on
every reconciliation, forever, and the two peers never register as converged.

The trap is that "empty" must mean zero bytes rather than "a struct whose fields
are all empty": a CBOR or bincode encoding of a struct of all-`None` fields is
10-15 bytes on the wire and core cannot tell that from real content. River gets
this right via a mechanism an author may not realise they depend on, the
`freenet-scaffold` `#[composable]` derive collapsing an all-`None` delta struct
to `None`, which the room contract maps to `StateDelta::from(vec![])`. A
contract that hand-rolls `get_state_delta` has no such collapse.

This is currently costing the network real bandwidth: one live contract never
reads the summary argument and returns its whole state as its delta, and is
55.6% of all broadcast sends on Freenet (freenet/freenet-core#5056). Core is
adding a probe that will flag violating contracts, so the guidance needs to
exist before the enforcement does.

- `references/contract-patterns.md`: new "The Delta to an Up-to-Date Peer Must
  Be Zero Bytes" section next to the commutative monoid requirement, showing the
  wrong shape (serializing an all-`None` struct) beside the right one, the
  `freenet-scaffold` collapse that River relies on, and a test pinning both the
  zero-byte self-delta and the summary-much-smaller-than-state signal. The
  `ContractInterface` trait listing now carries the requirement inline on
  `get_state_delta` and `summarize_state`, matching the existing
  "MUST be commutative" convention on `update_state`.
- `SKILL.md`: states the requirement where Summaries and Deltas are introduced
  under "Data Synchronization & Consistency", and folds it into Phase 1
  implementation step 4 alongside the commutative monoid requirement.

## 1.10.0 (2026-07-29)

Cover a topic `dapp-builder` had nothing on: how a dApp decides there is a real
person behind a key. Any contract that accepts writes from strangers eventually
needs this, and the skill previously said nothing about it, so an agent building
one would either invent a proof-of-work scheme or ship no gate at all. Adds
[ghost keys](https://github.com/freenet/ghostkeys) as the recommended
alternative, with an explicit conflict-of-interest disclosure.

- `references/identity-and-addressing.md`: new "Cryptographic CAPTCHA: is a real
  person behind this key?" section. Frames the problem as a CAPTCHA replacement
  rather than narrow sybil resistance, since that is the range of things ghost
  keys cover (signup, posting, joining, voting, rate limits). Covers
  proof-of-work honestly — where it wins (zero friction, no payment, no prior
  setup) and its four weaknesses, the load-bearing ones being that GPU-vs-phone
  asymmetry runs backwards and that its cost is *burned* as waste heat rather
  than transferred. Covers ghost keys: blind-signed (RFC 9474) certificate
  proving an anonymous donation, so cost is monetary and cannot be beaten with
  hardware, is graduated by amount and date rather than pass/fail, is paid once
  per user rather than once per app, and verifies offline. Includes an
  integration sketch against `ghostkey-common` 0.2.3, the `NoIdentityAvailable`
  / `AccessDenied` UI states, a note that verifying a certificate per member on
  every `validate_state` load scales badly, a "where ghost keys do not fit"
  section, and a maturity caveat with recourse (file at `freenet/ghostkeys`;
  issues blocking app developers are prioritized).
- Same file: **"Recommended: proof-of-work with a ghost key escape hatch"**, which
  is the section's actual recommendation. The two mechanisms compose better than
  they compete: run proof-of-work as the always-sufficient default so nobody is
  ever excluded, and offer a ghost key as a way to *skip the wait*, surfaced
  while the grind is running and the user is blocked with nothing to do. That
  cancels each mechanism's worst property — difficulty can be set by what deters
  an attacker rather than by what the slowest device tolerates, the attacker
  faces both a money wall and a compute wall, and payment plus the centralized
  mint become an accelerator rather than a gate. Includes an `AdmissionProof`
  enum accepting either proof against the same challenge, and three guardrails:
  keep the free path genuinely completable, never slow the grind to drive
  conversions (named as the dark pattern it would be, given the disclosed
  funding interest), and do not grant ghost keys privileges users actually need
  or the paywall is rebuilt.
- Same file: a **"The centralized mint"** section. Ghost keys are anonymous but
  centrally issued, which is a real cost on a platform built to remove central
  points of trust. States precisely what that costs (issuance is a single point
  of failure, there is a trust root to compromise, the payment rail can
  decline or geo-block) and what it does not (verification stays offline, so
  existing keys survive the mint disappearing; blind signing means it is not a
  privacy centralization). Links Freenet's own "Why donations?" rationale and
  Proof of Trust as the decentralized alternative being explored, then says
  plainly that choosing proof-of-work over it is coherent rather than stubborn.
  Proof-of-work's "no issuer, no trust root" advantage added to its own section
  as the counterpart.
- Same file: a **disclosure** section stating that Freenet is funded by the
  donations that mint ghost keys, separating the parts of the argument that are
  independent of who receives the money (hardware-proof cost, blind signing,
  transferred-not-burned) from the part that is not (that the recipient is
  Freenet), and instructing agents to surface the tradeoff to the developer
  rather than wiring ghost keys in silently. Kept distinct from the
  centralization section on the grounds that an incentive disclosure and an
  architectural limitation are different objections and neither answers the
  other. Plus a new checklist item.
- `SKILL.md`: new Phase 1 key question ("can strangers write to this contract?")
  pointing at the section and carrying the same present-the-choice instruction;
  new Phase 2 key question on borrowing an existing platform delegate rather
  than building one, with ghostkeys as the example; expanded description of
  `identity-and-addressing.md` in the Phase 1 reference list.

## 1.9.1 (2026-07-29)

Recommend browser automation for validating a `dapp-builder` UI *while building
it*, not only at release time. Playwright was already covered in Phase 4 (the
post-publish `production-liveness.spec.ts`) and listed as the `offline` tier in
the test-tier table, but Phase 3 (UI Design), where the UI is actually written,
said nothing about validating it in a browser and the `offline` tier had no
recipe anywhere. A Dioxus UI ships as a WASM bundle whose real render path only
runs in a browser, so without browser automation a UI has no automated coverage
at all until after publish.

- `SKILL.md` Phase 3: new "Validate the UI in a real browser (both options)"
  subsection covering Dioxus and TypeScript alike. Drive the UI with Playwright
  from the first screen onward; gate PRs on the dev-server (`offline`) tier;
  assert a clean browser console, since WASM panics and CSP blocks surface only
  as console or network errors; re-run the same flows against the gateway-served
  webapp (`iso` tier), which needs `frameLocator` and an absolute-URL `goto`.
  Points at the Playwright MCP browser tools (`local-dev` skill) for interactive
  debugging, and expands the Phase 3 reference list to include
  `production-smoke-testing.md`.
- `references/production-smoke-testing.md`: new "Validating the UI during
  development (the `offline` tier)" section with a starter `ui-smoke.spec.ts`
  (mount assertion plus one real interaction plus console-error gate) and the two
  WASM-specific gotchas: wait on rendered content rather than `page.goto`
  resolving, and make sure the run is testing the current build rather than a
  stale `dx serve` bundle.

## 1.9.0 (2026-07-21)

Update the `dapp-builder` upgrade/migration guidance to match the now-shipped,
field-deployed reality of `freenet-migrate`. The v1.6.0/v1.7.0 corrections fixed
the framing and v1.8.0 fixed discoverability while the crate was still v0.1.0 and
aspirational ("prefer over hand-rolling"); it is now **`freenet-migrate` 0.3.0 /
`freenet-migrate-build` 0.2.0 on crates.io** and is the mechanism River's
contract-migration path runs in production. Corrections to match shipped source,
not new speculation. Ground truth verified 2026-07-21: crate versions on
crates.io; River's adoption PRs freenet/river#434 (build codegen), #436 (UI
decision-driver), and #437 (riverctl decision-driver) all merged; riverctl 0.1.80
/ river-core 0.1.16 on crates.io. Refs freenet-core#2776.

- Crate **version + status** across `SKILL.md`, `contract-patterns.md`,
  `delegate-patterns.md`, and `upgrade-and-migration.md`: `freenet-migrate` is now
  **0.3.0** (with `freenet-migrate-build` **0.2.0**), no longer "published as
  v0.1.0". Reframed from the "prefer over hand-rolling" aspiration to the shipped,
  reviewed, field-deployed mechanism River's contract-migration path runs live
  (browser UI + `riverctl`).
- **Existing apps adopt it without a rewrite** (`contract-patterns.md`,
  `delegate-patterns.md`, and the SKILL.md / upgrade bullets):
  `freenet-migrate-build` reads the River-style `[[entry]]` registries
  (`entry_registry`) and emits byte-array *view* consts matching hand-rolled const
  shapes (`contract_hash_view`, `delegate_pair_view`); views-only mode
  (`canonical_consts(false)`) needs no runtime dependency; registries accept hex or
  base58; every build re-derives `delegate_key == blake3(code_hash || params)`
  (`irregular_key = true` for grandfathered pre-standard keys). Worked example:
  freenet/river#434.
- **Sans-IO decision driver** (`contract-patterns.md`, SKILL.md upgrade bullet):
  documented the 0.3.0 `ProbeDriver` (newest-first by the generation field,
  first-real-hit wins, timeout/undecodable advances, single-shot late responses,
  hop cap, exhaustion seeds the local snapshot) with the app pumping I/O and
  supplying `ProbeStateOps` (`decode` / `is_real` / merges / `prepare_forward`, the
  #427 pointer-strip seam), plus `SelectionPolicy::NewestFirstWins` (default) vs
  `FoldAll` (tombstoned states with a commutative + idempotent merge, ack-gated).
  Worked examples: freenet/river#436 (UI event-driven pump), #437 (riverctl
  synchronous recovery).
- **Delegate path kept honest, not overstated** (`delegate-patterns.md`, SKILL.md
  delegate bullet, `upgrade-and-migration.md`): the node-mediated transport into a
  predecessor *delegate* is still a documented stub, so delegate secret migration
  still runs the River/Delta app-side re-run-old-WASM way; delegate-side entry
  points and a node copy-forward primitive remain future work (freenet-core#2776).
  The crate's field-deployed carry-forward today is the *contract* path only.

## 1.8.1 (2026-07-18)

Warn `dapp-builder` users about a current-core state-propagation limitation that
dApp contract designers must design around, and give them the cheap mitigations.
In current Freenet core, an UPDATE to a rarely-changing field (config, metadata,
an authority/permission field, a ban list) can be silently lost between two peers
and stay missing until the slow (~5 min) anti-entropy heal catches up, which can
itself drop again under load. Fields that change often self-mask the bug; rarely
changing ones do not. Tracked and being fixed in core: freenet/freenet-core#4857.

- `SKILL.md` Data Synchronization & Consistency: added a "Known limitation: a
  rarely-changing field can lag between peers" subsection. Developer-facing
  description of the symptom plus three mitigations: (1) use `BTreeMap` never
  `HashMap` in your `Summary` type (a `HashMap` serializes in nondeterministic
  order, breaking core's byte-level summary comparison, the single cheapest fix);
  (2) do not assume a one-shot change to a rarely-updated field propagates
  instantly, make sure state genuinely converges via `summarize`/`delta`/`apply`
  and test it; (3) when debugging "some peers do not see my update," suspect this
  core limitation before your own `apply` logic.
- `references/contract-patterns.md` Common Commutativity Bugs: added a
  code-adjacent note that `Summary` types must serialize deterministically
  (`BTreeMap`, not `HashMap`), cross-referencing the SKILL.md limitation.

## 1.8.0 (2026-07-12)

Make the `dapp-builder` **upgrade** knowledge discoverable and consolidated, so a
future agent (or dev) prompted "upgrade my Freenet dApp" / "bump stdlib" / "ship
contract v2" lands on ONE clear, complete playbook and does not fall into the
"recreate everything / dead invites" trap. The v1.6.0/v1.7.0 corrections fixed the
*framing*; this release fixes *discoverability + completeness*. Grounded in River's
live 0.6→0.8 stdlib re-key (verified 2026-07-12): rooms auto-migrated on refresh,
invites survived, the 78-member Official room stayed intact, no recreation.
Refs freenet-core#2776.

- `SKILL.md` frontmatter **description**: added upgrade/migration to the routing
  triggers ("upgrade an existing dApp — bump freenet-stdlib, ship a new
  contract/delegate version (v2), fix a bug that re-keys the WASM, or migrate state
  across a key change without breaking invites or losing data"). The skill had deep
  upgrade content but the description advertised only *new*-dApp use cases, so an
  agent asked to upgrade might not be routed here.
- `SKILL.md` Development Workflow: added a prominent "Already shipped v1 and here to
  UPGRADE?" signpost routing straight to the consolidated playbook, so the upgrade
  path is not buried across Phase 1 / Phase 2 / Phase 4 steps.
- `upgrade-and-migration.md`: added the consolidated **"Upgrading a Freenet dApp —
  the painless path"** playbook as the discoverable hub — six numbered steps tying
  together the v1 design precondition (choose a **stable identity anchor
  independent of the WASM** — never expose the raw contract key as identity; the
  anchor options are owner/user key [e.g. River], a fixed namespace/singleton
  params, a DID, or an index contract — this is general, NOT owner-key-only),
  reproducible builds (commit lockfile, pin toolchain), register
  the outgoing code hash BEFORE changing the WASM (`cargo make add-migration` /
  `add-room-contract-migration`), the `freenet-migrate` crate (crates.io v0.1.0)
  for the carry-forward, publish + per-client auto-migrate on next load, and the
  explicit "do NOT recreate instances / rotate keys / warn of dead invites"
  (recreation is only for a deliberate owner-identity change). Honest caveats kept:
  self-authorizing + backward-compatible state OR a written carry-forward;
  per-client on next load; a fresh device has no local state. The existing
  deep-dives (contract/delegate patterns, five-properties discipline, test harness)
  remain as references the playbook links to — no duplication.

## 1.7.0 (2026-07-12)

Reframe the `dapp-builder` contract/delegate **upgrade** guidance so third-party
developers learn the correct headline: a routine WASM/stdlib bump is **low-risk
and mechanical when you design for it**, not "recreate everything and all invites
die". Grounded in River's real 0.6→0.8 re-key + republish on the live network
(verified 2026-07-12). Corrections, not new speculation. Refs freenet-core#2776.

- `SKILL.md` (Phase 1, step 6): lead with the low-risk/mechanical outcome and
  state the key property explicitly — when identity is anchored on a stable
  owner/user key (not the contract key), **owner-key-derived references survive a
  re-key** (invites, share links, membership, external services keep working
  because the client re-derives the new contract key from the unchanged owner
  key), state auto-migrates on next load, and the one required step is
  registering the outgoing code hash before republishing. Recreation is only for
  deliberately changing the *owner* identity.
- `contract-patterns.md` ("Contract WASM Upgrade & State Migration"): added a
  "what this buys you" paragraph making the invites/references-survive property
  prominent, framed honestly as a consequence of designing for it (key-derived
  identity + legacy registry + self-authorizing, backward-compatible state) with
  the caveats kept (per-client on next load; fresh device has no local state to
  migrate). Grounded in River's `Invitation` embedding the room owner's verifying
  key rather than the room contract key.
- Corrected the now-stale **`freenet-migrate` publish status** across
  `contract-patterns.md`, `delegate-patterns.md`, and `upgrade-and-migration.md`:
  the crate (and `freenet-migrate-build`) is **published on crates.io as v0.1.0**,
  not "not yet published / once it lands". Kept the honest v0.1.0 caveat (targets
  stdlib 0.8.x; the node-mediated predecessor-*delegate* transport is a documented
  stub, so delegate migration still runs the River/Delta re-run-the-old-WASM way).

## 1.6.0 (2026-07-10)

Correct the `dapp-builder` contract/delegate **upgrade & migration** advice to
match how River and Delta actually work (verified against source), and add
byte-reproducibility as a first-class best-practice. Corrections, not new
speculation. Refs freenet-core#2776.

- `delegate-patterns.md`: removed the fictional `ExportSecrets` handler. River's
  real mechanism is a backward probe that messages each old delegate key via
  `DelegateRequest::ApplicationMessages`, **re-running the old WASM** to read its
  secrets; per-room signing keys are carried forward and encryption secrets are
  re-derived. Documented that this re-run is **fragile** — it breaks after a
  freenet-stdlib/ABI bump makes the frozen old WASM un-runnable (River V4–V6 lost
  data this way, freenet/river#204). Kept the `legacy_delegates.toml` + `build.rs`
  registry; added the key-derived-identity precondition.
- `contract-patterns.md`: re-framed the **backward-probe from a committed
  legacy-code-hash registry** (River #292, Delta) as the shipped baseline, and
  the author-signed `OptionalUpgrade` pointer as an optional straggler layer that
  no app drives migration off of (re-labeled, not deleted). Stated the
  preconditions as hard requirements (mergeable/commutative state, strict
  self-authorizing `validate_state`, backwards-compatible format, key-derived
  identity, release-signing key for the pointer path).
- `build-system.md`: added "the lockfile is necessary but NOT sufficient" —
  commit `Cargo.lock` (River's was gitignored, freenet/river#393) + pin the
  toolchain + build `--locked`, plus the caveats the lockfile misses
  (`wasm-opt`/binaryen version, the `dx` UI-toolchain version, absolute
  build-path embedding → `-Ctrim-paths`) and the build-command footgun (a
  contract built alone vs co-built unifies features and yields different bytes —
  always use the canonical build script).
- `SKILL.md`, `upgrade-and-migration.md`: aligned the phase steps and reference
  bullets with the above; pointed at the reusable `freenet/freenet-migrate` crate
  (recommended direction, not yet on crates.io — prefer it over hand-rolling once
  it lands).

## 1.5.2 (2026-06-21)

Finish absorbing the freenet-email v0.1.x publish/debug lessons (issue #23).
Patterns 1, 3, and 4 from that issue landed earlier (PRs #34/#35/#36); this
fills the two remaining "pattern 2" gaps:

- `local-dev`: documented the `WS_API_PORT` environment variable for
  targeting a non-default node when publishing through a `cargo-make`
  `publish-*` task (which has no `--port` flag). Notes the unhelpful
  `put failed after 4 attempts` failure mode of a misdirected cargo-make
  publish.
- `dapp-builder` (`references/production-smoke-testing.md`): documented the
  wasm-bindgen `onerror` shim crash (`imported JS function that was not
  marked as 'catch' threw an error: expected a string argument, found
  undefined`) as known-benign console noise from the gateway WebSocket
  bridge. Explains why the smoke test gates on a curated
  `FATAL_CONSOLE_PATTERNS` allowlist instead of asserting
  `consoleErrors === []`, and to leave this message out of the fatal list.

## 1.5.1 (2026-06-09)

- `pr-review`: Step 3 now specifies a fallback when external models are
  unavailable. If `codex` fails, try `gemini`; if both are down (quota /
  capacity / outage), the review no longer fails — it substitutes a
  diverse-Claude-lens pass (at least three independent adversarial lenses,
  per `~/.claude/rules/multi-model-review.md`) and records the substitution
  in the posted review. Previously the skill described only the external pass
  with no documented behavior when it could not run. Also: prefer waiting for
  the external model when the change isn't time-sensitive and the quota reset
  is near, and run the lenses serially within your own context when you can't
  spawn subagents (background / dispatched agents without the Agent/Task tool).

## 1.5.0 (2026-06-05)

- `dapp-builder`: added `references/upgrade-and-migration.md` — the operational
  discipline for upgrading contracts and delegates without losing user data,
  distilled from River's production incidents (freenet/river#345 per-entity CAS
  keys, #352 resumable/interrupted-migration recovery, #253 regression-gated
  legacy probe). Covers the five properties of a safe migration (idempotent,
  resumable, non-destructive, regression-gated, observable), sharding mutable
  storage by unit-of-concurrent-change with compare-and-swap instead of blind
  overwrite, enumerating dynamic key families, coupled-artifact lockstep, the
  upgrade test harness (old-state -> new-code plus interrupted-migration
  recovery), and staged reversible rollout. Linked from SKILL.md Phase 1/2
  migration steps and Phase 4.

## 1.3.0 (2026-05-28)

Sync Freenet-specific dApp practices proven out in freenet/mail through
May 2026 (issues #198, #199, #200, #206, #213, #251). Generic engineering
practices (CI runner sizing, version-drift guards, pre-commit hooks, QA
matrices, upstream-bug quarantine) deliberately left out of this version
— they belong in a separate non-Freenet skill set.

- `local-dev`: documented the **isolated multi-node harness pattern** —
  `--config-dir` per node (NOT `--data-dir`) is what isolates
  `config.toml` and transport keypairs across two `freenet` instances on
  one host. On CI runners with `XDG_CONFIG_HOME` set, a `HOME=…`
  override is bypassed and only `--config-dir` works.
- `dapp-builder/build-system.md`: documented **per-contract lockfile
  isolation** (`[workspace.exclude]` + own `Cargo.lock` + `=x.y.z` pins
  + `CARGO_TARGET_DIR=<crate>/target` on every `fdev build`). Without
  this pattern, a workspace dep bump silently rotates contract WASM
  bytes and IDs, orphaning every user's stored state. Also documents
  the **contract-ID reproducibility caveat**: signed-payload version is
  a unix timestamp at signing time → contract IDs are NOT reproducible
  from source, the committed `contract-id.txt` / `facade-id.txt` are
  authoritative.
- `dapp-builder/references/contract-patterns.md`: documented the
  **chained-migration recipe** — append-only `LEGACY_*_CODE_HASHES`
  walked oldest→newest on UI startup when an identity's recorded WASM
  hash drifts from current; `pending_migration_from` on the delegate
  for cross-session retry; recipient WASM hash captured at contact
  import so upgraded senders can deliver to non-upgraded recipients;
  the `current_hash_not_in_legacy` test invariant.
- `local-dev`: documented installing `fdev` / `freenet` from the
  freenet-core release tag's prebuilt `.tar.gz` rather than
  `cargo install` — same binary CI uses, ~5s vs 10–15 min, and pins
  you to a known fdev API surface (matters for the `--as-state` flag
  used by facade pointer flips).
- `dapp-builder/build-system.md`: documented the **pre-commit hook for
  signed-and-committed publishing** — block stray `.wasm` outside
  `published-contract/`, require `contract-id.txt` co-staged alongside
  any WASM change. Without it, build artifacts leak into commits and
  snapshot drift goes unnoticed.
- `dapp-builder/references/production-smoke-testing.md`: documented the
  **four Freenet dApp test tiers** (offline / iso / liveness / rust),
  what each catches and what each misses, so a project doesn't ship
  thinking a liveness smoke covers real round-trip behavior.
- `systematic-debugging`: documented **structured-field log assertions**
  in E2E — modern freenet-core (0.2.6x) emits tracing fields like
  `phase="update_complete"` and `phase="relay_started"`. Asserting on
  legacy wire-level markers (`UPDATE_PROPAGATION`) gives silent false
  positives. Also: quarantine upstream bugs with `skip-with-reason`,
  do not remove the test.
- **NEW** `dapp-builder/references/facade-pattern.md`: full **stable-URL
  facade contract architecture** — facade WASM (never rebuilt per
  release) + facade-types crate + `FacadePointer { version,
  current_app_id, prev_app_ids }` state + `fdev execute update
  --as-state` (default `UpdateData::Delta` is silently rejected) +
  `postMessage`-to-parent loader (gateway's `X-Frame-Options: DENY`
  blocks same-window redirects from inside the sandbox iframe) +
  webapp-cache busting after pointer flips + CI byte-equality check
  with non-linux/amd64 bootstrap flow.

## 1.2.3 (2026-05-26)
- `dapp-builder`: documented the gateway CSP, iframe shell, and post-publish
  smoke testing — three "only show up in production" pitfalls every Freenet
  webapp hits (issue #22, distilled from freenet/mail v0.1.0).
  - **Vendor your assets.** New "Gateway CSP: Vendor Your Assets" section in
    `ui-patterns.md` explains the same-origin CSP (both `default-src` and
    `connect-src`), why CDN `<link>` / `<script>` tags and cross-origin
    `fetch` calls work in `dx serve` / `vite dev` but fail under
    `fdev publish`, and the right way to bundle stylesheets / fonts under
    `ui/assets/vendor/` (Dioxus `asset_dir` convention, matching River).
    Cross-linked from SKILL.md Phase 3.
  - **Iframe shell + Playwright recipe.** New
    `references/production-smoke-testing.md` documents the
    `<iframe id="app">` shell architecture (with a "source of truth"
    pointer to `freenet-core/crates/core/src/server/{client_api,path_handlers}.rs`)
    and the two Playwright idioms it breaks (`page.locator(...)` finds
    only the shell; `page.goto("/")` lands on the dashboard). Includes a
    `production-liveness.spec.ts` template that:
    - waits for the shell bridge to assign `iframe#app[src]`,
    - asserts the bundled `<h1>` mounts inside the iframe,
    - asserts vendored CSS loaded via `getComputedStyle(...).fontWeight`
      (more stable than `fontSize`, matching the proven
      freenet/mail#28 assertion),
    - filters console errors via `FATAL_CONSOLE_PATTERNS` (CSP /
      `Refused to ...` / `net::ERR_`) so benign warnings don't flake.
    Also includes a `playwright.config.ts` snippet and a CI bash sketch
    that boots a local node, publishes, and exports `FREENET_BASE_URL`.
    Cross-linked from SKILL.md Phase 4 and from `ui-patterns.md`'s "Two
    Connection Models" section.
  - **Tooling preflight.** New section in `build-system.md` noting that
    the gateway port is `7509` (older docs reference the legacy `50509`)
    and offering optional `gnu-tar --sort=name --mtime=@0 --owner=0
    --group=0 --numeric-owner` flags for byte-reproducible webapp archives
    across macOS/Linux build hosts (recommended, not required —
    `fdev publish` itself uses the Rust `tar` crate).

## 1.2.2 (2026-05-26)
- `local-dev` skill: document two silent isolation gotchas that bit users
  during freenet-email E2E debugging (issue #24).
  - **`--data-dir` does not isolate the gateway bootstrap list.** `freenet`
    reads `gateways.toml` from the global config dir (`~/Library/Application
    Support/The-Freenet-Project-Inc.Freenet/` on macOS, `~/.config/freenet/`
    on Linux) regardless of `--data-dir`. On a machine with an existing
    Freenet install, a "local" test node silently dials public gateways and
    joins the live network. New subsection documents the `HOME` override
    workaround and a log-grep verification step.
  - **`fdev` defaults to port 7509.** Without `--port`, `fdev publish`
    silently targets whichever node owns 7509 — typically the system
    service, not the test node. Surface symptom: `"Signature verification
    failed"` on a fresh publish. New callout warns about this and the
    common-issues table now lists both new symptoms.
  - Replaces the misleading "Each node is fully isolated" claim with a
    pointer to the new pitfalls section.

## 1.2.1 (2026-05-25)
- `release` skill rewritten to use `gh workflow run release.yml --field
  version=X.Y.Z` instead of the legacy `./scripts/release.sh` invocation.
  AGENTS.md in freenet-core already documented the workflow as the canonical
  path; the skill had drifted out of date and was telling agents to run the
  script locally (which bails on the "must be on main" branch check from any
  worktree). New flow: trigger workflow → `gh run watch` → verify cascade
  (gateway-update.yml + release-announce.yml fire on `release.published`) →
  River smoke test → post-release health check. Net effect: skill shrunk
  from 312 to ~145 lines and now matches what the pipeline actually does.

## 1.4.0 (2026-05-28)

Stacked on top of 1.3.0 (mail-practices sync). Aligns `dapp-builder` +
`local-dev` with freenet-stdlib v0.8.0 (Rust) and
`@freenetorg/freenet-stdlib` v0.2.0 (TypeScript). Pre-existing 0.6.0
pins were two releases behind; this catches up and documents the deltas
in between. Bumped the inbox-contract lockfile-isolation example added
in 1.3.0 from `=0.6.0` to `=0.8.0` to match.
- `dapp-builder/SKILL.md`:
  - Added **TypeScript + Vite** as a first-class UI option (Phase 3 / Option B) alongside Dioxus, including a parallel project structure template and an npm/Vite dependency table.
  - Bumped Rust `freenet-stdlib` pins from `"0.6.0"` to `"0.8"` (workspace + UI crate); added TypeScript pin `"@freenetorg/freenet-stdlib": "^0.2.0"`.
  - Added security note about stdlib v0.6.0 removal of public `DEFAULT_CIPHER`/`DEFAULT_NONCE` constants (PR #75) — delegates must now generate random cipher/nonce per session.
- `dapp-builder/references/ui-patterns.md`:
  - New TypeScript + Vite section covering the FlatBuffers serialization model, contract/delegate hash injection at build time, and the dynamic-import pattern for internal `-T` types.
  - Bumped Cargo.toml stdlib pin to `"0.8"`.
  - Completed the `ResponseHandler` example with v0.2.0 callbacks `onContractNotFound`, `onSubscribeResponse`, `onClose`.
  - Converted `api.get/put/update/subscribe` examples to the **promise-based API** (`await api.X(...)` + try/catch). Noted that callbacks still fire alongside promises for backward compatibility and that the default request timeout is 30 s.
  - New section "Large state handling (streaming)" covers `CHUNK_THRESHOLD = 512 KB`, `CHUNK_SIZE = 256 KB`, `ReassemblyBuffer`, and the v0.2.0 concurrency limits.
  - Added warning above the `(api as any).sendRequest(...)` cast — internal SDK method, may break on any minor SDK bump; track stdlib for a public delegate-message builder.
- `dapp-builder/references/delegate-patterns.md`:
  - Renamed `attested: Option<&'static [u8]>` parameter to `origin: Option<MessageOrigin>` in `DelegateInterface::process()` examples (stdlib v0.5 breaking change).
  - New section "Inter-delegate messaging" covering `MessageOrigin::WebApp(ContractInstanceId)` vs `MessageOrigin::Delegate(DelegateKey)` (PR #65), with a whitelist-based authorization pattern and the note that an inter-delegate message replaces (not composes with) any inherited `WebApp` origin.
  - Added wildcard `_ => {}` arms to all `InboundDelegateMsg` matches with comments noting the `#[non_exhaustive]` requirement from stdlib v0.6.0 (PR #66).
  - Added API drift note flagging that the pre-v0.5 secrets-by-message pattern is now `DelegateCtx::get_secret/set_secret` synchronously.
- `dapp-builder/references/build-system.md`:
  - Added TypeScript + Vite plain-`Makefile` block alongside the Rust + cargo-make flow; documented that River uses cargo-make and freenet-microblogging uses plain Make + Vite.
  - **`fdev publish` differs for contracts vs delegates.** Contracts take raw `target/wasm32-unknown-unknown/release/*.wasm`; delegates take the packaged file from `build/freenet/` produced by `fdev build --package-type delegate`. Wrong file type → silent failure or cryptic errors.
  - Documented the ANSI-strip pattern when piping `fdev` output (`sed 's/\x1b\[[0-9;]*m//g'`) and the `clean-node` pattern for republishing under the same key during dev.
  - Bumped Rust workspace stdlib pin from `"0.6.0"` to `"0.8"`; bumped the inbox-contract lockfile-isolation example added in 1.3.0 to `=0.8.0` to match.
- `local-dev/SKILL.md`:
  - Renamed "seeding contracts" → "hosting contracts" in `NodeDiagnosticsConfig` comment to match the stdlib terminology rename (PR #64).
  - Added wire-format note: `NodeDiagnosticsResponse.contract_states` is now `HashMap<String, ContractState>` with Base58-encoded keys (PR #70, v0.7.0 bidirectional bincode break).

## 1.2.0 (2026-05-21)
- Added `dapp-builder` reference `identity-and-addressing.md`: how to give users a
  short, stable, shareable identifier without leaking raw key material or coupling
  identity to a contract's WASM version.
  - **Self-certifying short identifiers.** Make the user-facing "address" a short
    hash of the public key; keep the full key in contract state (not parameters)
    and have `validate_state` verify the key hashes to the address.
  - **Crypto key sizing.** Elliptic-curve keys are 32 bytes; post-quantum public
    keys (ML-DSA, ML-KEM) run to kilobytes and need a separate key per operation —
    keep large key material out of identifiers and parameters.
  - **Address truncation is a security parameter.** Guidance on choosing the hash
    truncation length for second-preimage resistance (16 bytes / 128-bit default).
  - **Identity must not be a contract key.** A user's stable handle has to be
    key-derived so it survives WASM upgrades; migration moves state across
    contract keys while the address stays fixed.
- `contract-patterns.md`: "Contract Parameters" now warns against embedding large
  keys in parameters; the migration section notes identity must be key-derived.
  Cross-references added from `SKILL.md` Phase 1 and the skill README.

## 1.1.0 (2026-05-20)
- Reworked `pr-review` to match current Claude Code capabilities and PR-review
  best practices:
  - **Risk-tiered review.** The skill triages each PR to Skip / Light / Full and
    scales the reviewer set to match — trivial changes are not put through the full
    multi-model treatment; high-risk surfaces (concurrency, crypto, migrations, wire
    format, transport, contract/delegate WASM) always get the full review.
  - **Parallel subagents are now the default path**, not an optional addendum.
    The skill orchestrates the four reviewers concurrently rather than walking
    one agent through six perspectives by hand.
  - **Invokes the reviewers as first-class subagents** (`freenet:code-first-reviewer`,
    `freenet:testing-reviewer`, `freenet:skeptical-reviewer`,
    `freenet:big-picture-reviewer`) via the `Agent` tool's `subagent_type` with
    `run_in_background: true`. Removed the obsolete "spawn `general-purpose` and
    paste the agent definition into the prompt" instructions.
  - **Reviews from a dedicated worktree** of the PR's code, so reviewers `Read`/`Grep`
    the PR's actual code (not `main`'s) without disturbing the user's working tree —
    avoids `gh pr checkout` clobbering uncommitted work. Added checkout-awareness
    notes to all four agent definitions.
  - **Fetches existing PR review comments** up front (issue-level and inline) so
    the review addresses prior feedback instead of duplicating it.
  - **Added a synthesis step**: deduplicate overlapping findings, reconcile
    reviewer disagreements, and verify every cited `file:line` before reporting.
  - **Posts the consolidated review to the PR** via `gh pr review --comment`.
  - Replaced the vague "ask Codex" instruction with a concrete external-model pass
    (`codex review`), optionally wrapped by a `codex-review` / `gemini-cli-review`
    skill when the environment provides one.
  - De-staled the Freenet bug-pattern guidance: SKILL.md and the skeptical/testing
    agents now point at the canonical, continuously-updated
    `.claude/rules/bug-prevention-patterns.md` in freenet-core and no longer claim
    the frozen Feb-2025 snapshot of five patterns is complete.
  - Added large-diff (file-batching) guidance and a mandatory worktree-cleanup step.

## 1.0.19 (2026-05-06)
- Reordered concepts in `dapp-builder/SKILL.md`: the "Core Concept: The
  Contract is the Key" section used to come before the components were
  introduced, so it forward-referenced "the WASM that controls the data"
  and the table-row analogy. Moved the key-derivation explanation below
  "The Three Kinds of Components" and renamed it "How Contract Keys Work
  (and Why Freenet is Trustless)" so the reader knows what a contract is
  before reading how its key is formed. Trimmed the contracts-section
  bullet to defer the addressing mechanism to the new section.

## 1.0.18 (2026-05-06)
- Clarified `dapp-builder/SKILL.md` to make explicit that a Freenet app can
  have multiple contracts and multiple delegates (the previous "The Contract"
  / "The Delegate" framing implied exactly one of each). Reframed the
  contract analogy from "Backend or Database" to a database **table**: the
  WASM is the schema, and each parametrized instance is a row with its own
  key and state. Updated Phase 1 / Phase 2 wording and the project-structure
  template to reflect the per-concern split.

## 1.0.17 (2026-05-06)
- Fixed install instructions in `README.md` and `skills/dapp-builder/README.md`:
  the marketplace exposes a single bundled plugin named `freenet`, but the
  READMEs told users to run `/plugin install freenet-dapp-builder` and
  `/plugin install freenet-core-dev` (neither exists). Replaced with the
  correct `/plugin install freenet@freenet-agent-skills` form.

## 1.0.16 (2026-04-29)
- Fixed release skill: documented the new tiered merge_group model
  (freenet/freenet-core#3973). Release merge_group entries now run the FULL
  suite (Unit & Integration, Simulation, NAT Validation) as the pre-publish
  gate. Non-release merge_group entries skip Simulation and NAT Validation
  (covered by PR-level CI). Updated wait timings: 60 min PR-merge wait, ~20-30
  min for the release gate. Replaced the obsolete "skip on release" lesson with
  the corrected understanding (the previous "main CI already validated"
  premise was wrong — main push doesn't run those jobs at all).

## 1.0.15 (2026-04-24)
- Fixed dapp-builder: stale dependency versions across SKILL.md and references
  - `freenet-stdlib` pinned to `0.6.0` (was `0.1` / `0.3.5`) to match current River
  - `freenet-scaffold` / `freenet-scaffold-macro` pinned to `0.2.2` (was `0.1`)
  - `dioxus` pinned to `0.7.3` with `features = ["web"]`
  - Added warning about stdlib version drift and wire-format errors
- Fixed dapp-builder/build-system.md: replaced stale `fdev publish --state ...` example
  with current `fdev -p 7509 publish ... contract --webapp-archive --webapp-metadata`
  form and noted `--code`/`--parameters` argument ordering vs the `contract` subcommand
- Added dapp-builder/contract-patterns.md "Contract WASM Upgrade & State Migration":
  end-to-end playbook for upgrading contract WASM without stranding state
  (authorized-state precondition, backwards-compatible serialization,
  `OptionalUpgrade` pointer, `legacy_contracts.toml` registry, CLI republish)
- Added Phase 1 step to plan contract upgrade from v1 alongside delegate migration
- Clarified two WebSocket connection models in ui-patterns.md: shell-managed
  (inside the gateway iframe, token injected, no manual `Authenticate`) vs raw
  (CLI / dev-server / direct node access, manual `Authenticate` required)
- Includes prior unreleased commit 265a7de: release skill Step 6 now enumerates
  the 12 required platform binaries explicitly (freenet/freenet-core#3825)
## 1.0.14 (2026-04-10)
- Fixed dapp-builder: WebSocket connection documentation was incorrect
  - WebSocket URL must be derived from `window.location`, not hardcoded to `ws://127.0.0.1:7509`
  - Must use path `/v1/contract/command?encodingProtocol=native`
  - Documented sandboxed iframe architecture (shell page postMessage bridge)
  - Added required `getrandom` js feature for wasm32-unknown-unknown
  - Added `freenet-stdlib` `net` feature requirement for WebApi
  - Bug discovered during ghostkey delegate development: hardcoded URL fails in gateway

## 1.0.13 (2026-04-07)
- Fixed release skill: River announcements now use `cargo run -p riverctl` from river repo instead of installed binary
- Installed `riverctl` embeds stale room_contract.wasm causing "missing contract parameters" failures
- Updated Room Owner VK in release skill to current value
- Added incident learning about stale WASM in installed riverctl

## 1.0.12 (2026-03-27)
- Updated systematic-debugging skill: added Phase 1b "When the Bug Is Reported from the Live Network" -- bridge from network telemetry observations to simulation reproduction with concrete translation table
- Added guidance for optional `telemetry-monitor` project-local skill integration
- Reinforced simulation-first philosophy: telemetry constrains the problem space, simulation reproduces it

## 1.0.11 (2026-03-27)
- Updated release skill: added 30-minute soak test step on non-gateway peer (nova local, or SSH peers framework/technic)
- Soak test runs between gateway update and announcements to catch resource leaks, log spam, and protocol regressions
- Skippable for urgent releases

## 1.0.10 (2026-03-26)
- Merged local-node skill content into local-dev: HTTP endpoints, dashboard scraping, WebSocket API protocol details, NodeDiagnostics config, config.toml reference, ring distance formula, fdev query/diagnostics commands

## 1.0.9 (2026-03-26)
- Updated release skill: River smoke test step, tmux tab naming, release.sh enforcement, matrix-commander Markdown fix, merge queue optimization docs
- Updated pr-creation skill: added Claude Rule Review handling
- Fixed phantom fdev commands in dapp-builder skill
- Added issue assignment checks to prevent duplicate work

## 1.0.8 (2026-03-08)
- Added local-dev skill for local node management and dApp iteration (`/freenet:local-dev`)

## 1.0.7 (2026-02-26)
- Added linux-test skill: runs integration tests requiring Linux loopback range via Docker (`/freenet:linux-test`)
- Uses existing `docker/test-runner/` infrastructure for containerized test execution
- Includes known test mapping for macOS-incompatible tests (connectivity, blocked peers, delegate messaging)

## 1.0.6 (2026-02-25)
- Added 5 recurring bug-prevention patterns (from Feb 2025 fix review of 25 bugs) to review agents and skills
- Updated skeptical-reviewer: added Freenet-specific bug patterns section (select! fairness, fire-and-forget, state cleanup, backoff/jitter, deployment)
- Updated testing-reviewer: added test gap checklist for the 5 patterns
- Updated pr-review skill: added 5-pattern checklist to skeptical review step
- Updated pr-creation skill: added bug-prevention patterns section and checklist item
- Based on freenet-core#3271 analysis

## 1.0.5 (2026-02-22)
- Updated release skill: gateways are now updated immediately after cross-compile binaries are available (no 10-min polling delay)
- Removed --deploy-local and --deploy-remote flags (gateway updates are now automatic)
- Added incident learning: version mismatch when users install before gateways update

## 1.0.4 (2026-02-20)
- Updated release skill with universal content from local nova skill: error recovery, rollback, cross-compile binary waiting, incident learnings, common issues
- Removed nova-specific SSH commands from plugin release skill (those stay in local freenet-release skill)

## 1.0.3 (2026-02-20)
- Updated systematic-debugging: added 6 recurring bug patterns to hypothesis phase (silent failures, resource exhaustion, incomplete wiring, TTL races, safe-change regressions, mock divergence)
- Updated pr-creation: CI gap tests must be in same PR, simulation health metrics required not suggested, added wiring completeness and resource invariant sections
- Based on CI gap analysis from freenet-core#3141

## 1.0.2
- Added release skill

## 1.0.1 (2026-02-14)
- Added claude.md for version tracking
- Established version update workflow

## 1.0.0 (Initial Release)
- dapp-builder skill for building Freenet applications
- pr-creation skill for Freenet PR guidelines
- systematic-debugging skill for debugging methodology
- pr-review skill
- Claude Code hooks for cargo fmt and clippy
- Git pre-commit hooks
