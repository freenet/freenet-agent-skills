---
name: release
description: Orchestrate a new freenet-core release. Runs the MANDATORY pre-cut gates (no concurrent cut, auto-update updater diff + canary suites, no untriaged security advisories, a 30-minute real-NAT soak of the exact ship SHA, a telemetry baseline), then determines the version, confirms with the user, triggers the release pipeline via GitHub Actions, and monitors telemetry through the 0-4h auto-update stagger. Use when the user says "do a release", "new release", "cut a release", "release", or "/release".
license: LGPL-3.0
---

# Freenet Release Skill

This is the **single entry point** for cutting a freenet-core release. The order is fixed:

1. **MANDATORY PRECONDITIONS** P0-P4 (below). Every one must pass, and you must report each result.
2. Steps 1-5: version, trigger with the soaked commit as `ship_sha`, watch, verify artifacts, River smoke test.
3. **Step 6: post-cut monitoring** (telemetry and River-room user reports) through the 0-4h auto-update stagger.

**Do not dispatch a live `release.yml` run until P0-P4 have passed.** That workflow is the only way to cut a release: `scripts/release.sh` refuses a live run and supports only `--dry-run`. No "quick release", "routine patch" or "CI is green" path skips them. The only things you may run beforehand are `scripts/release.sh --dry-run` and `gh workflow run release.yml --field dry_run=true` from a ref that contains the guard from #5939 (current `main`; the bug it fixes is #5936). A dry run pushes no branch and tags nothing (a maintainer's soak hook may still require a soak marker for it). It exercises only the ship-commit checks, the bump and the packaging check, not the token check, the release-branch CI, the tag, Gate A or the publish, so a green dry run is not a gate. Dispatched from a ref older than #5939, `dry_run` still pushes and auto-merges a bump PR.

The release pipeline runs entirely in GitHub Actions, and it ships **exactly the commit you soaked** (freenet-core#6362): `release.yml` takes that commit as `ship_sha`, commits the version bump on top of it, pushes the result as branch `release/vX.Y.Z`, waits for ci.yml's full suite on that push, runs `cargo publish --dry-run`, then tags it and creates the draft GitHub release. The tag's `cross-compile.yml` run builds the binaries, runs Gate A, publishes to crates.io and un-drafts. The `release.published` event then auto-triggers `gateway-update.yml` (which HMAC-POSTs each gateway's release-agent), `release-announce.yml` (Matrix and River posts), `docker-publish.yml` (the `ghcr.io/freenet/freenet-core` image) and `release-sync.yml` (the merge-back of the version bump into `main`). The release never reads `main`'s tip, so **`main` stays open during a cut: no merge freeze**.

**The first release after #6362 must ship a SHA that contains both #6361 and #6362.** `validate` refuses an older `ship_sha`, because the tag-triggered workflows run from the tag's tree and an older one would release with the old cascade and no merge-back. The previous release was cut with the PR flow, so `main` already carries its version: cut the next one. CI does **not** exercise a real NATed peer, and it does not exercise the shipping binary's own updater. That is why the preconditions exist.

## MANDATORY PRECONDITIONS: run all of these before ANY trigger

> **Maintainers:** the environment-specific parts of these gates live in your local
> `freenet-release` skill, and **you must run it**. That covers which real-NAT peer you
> soak on, how to reach it and deploy the binary there, gateway hosts, and the traps
> specific to your setup. This skill defines **what** must pass; the local skill says
> **how** in your environment. If you have no local companion, you still have to meet
> every gate by equivalent means. Write down what you did; do not skip a gate.
> Some maintainer environments enforce this with a hook that refuses the trigger unless
> the local soak procedure has recorded a passing result for the dispatch's `ship_sha`.

### P0: No concurrent cut

Two cuts racing each other force-push and tag over each other's release branches. The live pre-flight in `release.yml` now refuses another queued or running release run, a leftover bump PR, and an unfinished release (a tag or `release/v*` branch above the latest published release), but it does not see a previous tag's still-running `cross-compile.yml`. Check:

```bash
gh run list --workflow release.yml --repo freenet/freenet-core --limit 5 \
    --json databaseId,status,conclusion,createdAt,displayTitle
gh run list --workflow cross-compile.yml --repo freenet/freenet-core --limit 5 \
    --json databaseId,status,headBranch,event,createdAt   # the previous tag's publish/un-draft
gh pr list --repo freenet/freenet-core --state open --search 'build: release in:title'   # legacy flow only
```

**Stop** in any of these cases:

- a `release.yml` run is `queued` or `in_progress`
- a tag's `cross-compile.yml` run is still running (that is where the previous release publishes and un-drafts)
- a `build: release` PR is open (left over from the older PR flow)
- another maintainer is mid-soak or mid-cut (ask in the dev channel if unsure)

Coordinate first. **Re-run these checks immediately before Step 2**: the soak takes 30+ minutes, and the state can change during it.

### P1: Auto-update is not broken (updater diff + BOTH canary suites), plus the River legacy-delegate gate and the security-advisory check

Auto-update is the highest-consequence subsystem in a release because a peer's update path has only one leg. Every stage of it is the binary being replaced. A broken updater therefore **cannot be recovered in the field**: the affected cohort never self-heals and has to be fixed by hand. v0.2.120/v0.2.121 (#5221) did exactly this and went unnoticed for two releases. Answer "is auto-update safe?" with commands, not from memory, and not from the fact that CI is green.

**Step 1: does the payload touch the updater?**

```bash
R=<your freenet-core checkout>
git -C "$R" fetch -q origin --tags
SHIP=$(git -C "$R" rev-parse origin/main)     # the commit you will soak and ship; keep it for P2 and Step 2
# The latest PUBLISHED release. Since #6362 its tag sits on release/vX.Y.Z, not on main,
# so `git describe` from main would find an older one.
LAST_TAG=$(gh release list --repo freenet/freenet-core --exclude-drafts --exclude-pre-releases \
    --limit 50 --json tagName -q '.[].tagName' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
git -C "$R" diff --stat "$LAST_TAG" "$SHIP" -- \
  crates/core/src/bin/commands/auto_update.rs \
  crates/core/src/bin/commands/update.rs crates/core/src/bin/commands/update/ \
  crates/core/src/bin/freenet.rs \
  crates/core/src/bin/commands/service.rs crates/core/src/bin/commands/service/ \
  crates/core/src/bin/commands/rollback.rs \
  scripts/auto-update-canary.sh scripts/auto-update-canary_test.sh \
  scripts/auto-update-canary_lifecycle_test.sh scripts/release_canary_wiring_test.sh \
  .github/workflows/cross-compile.yml .github/workflows/release.yml
```

If any file changed, read the full diff. A diff that is entirely comments is not a behaviour change, but **prove** that rather than eyeballing it. For a shell script, strip whole-line comments only. Stripping everything after a `#` would also delete executable `${x##*/}` and `${1#v}` expansions, and could falsely report "identical".

```bash
f=scripts/auto-update-canary.sh
diff <(git -C "$R" show "$LAST_TAG:$f" | sed '/^[[:space:]]*#/d;/^[[:space:]]*$/d') \
     <(git -C "$R" show "$SHIP:$f" | sed '/^[[:space:]]*#/d;/^[[:space:]]*$/d') \
  && echo "IDENTICAL apart from whole-line comments"
```

**Step 2: run BOTH canary self-test suites.** They are fast and hermetic, and need no node. A failure blocks the cut.

```bash
cd "$R"
bash scripts/auto-update-canary_test.sh            # wiring pins: markers, trigger sites, frozen constants
bash scripts/auto-update-canary_lifecycle_test.sh  # Gate B retries INDETERMINATE, never a real failure
```

**Step 3: know what CI's gates do not cover.** Gate A (pre-flight, which blocks the crates.io publish) and Gate B (self-update canary from the previous release to this one, post-publish and non-blocking) run automatically in the **`cross-compile.yml` run for the release tag**, not in `release.yml`. They have two structural gaps that no green tick reveals:

- **Gate B runs the PREVIOUS release's updater.** The shipping binary's own installer half (checksum, signature, extract, swap, restart) is never exercised in its own release.
- **The canary is Linux musl x86_64 only.** macOS has partial cover through the dmg-swap E2E. **Windows has no auto-update gate at all** (#5341).

The P2 soak peer runs with auto-update **enabled**. It is the only real-NAT observer of the released updater, so never disable auto-update on it. If you need to freeze its version, stop the service instead.

**Step 4: old River chat delegates still run on this core.** River users' room data lives under the keys of every past chat-delegate build, and recovery re-runs the OLD WASM on the CURRENT host, so a core, stdlib or wasmtime change that stops an old build executing strands that data (river#630). Run it from a scratch worktree of River at the CURRENT `origin/main` (the manifest and registry are read from that tree, and the long-lived `river/main` checkout is often on a stale branch). Needs full git history and `b3sum`:

```bash
git -C <river repo> fetch origin
git -C <river repo> worktree add --detach ~/code/scratch/<id>/river-gate origin/main   # never run it from river/main
cd ~/code/scratch/<id>/river-gate && git rev-parse HEAD        # record this River SHA
export CARGO_TARGET_DIR=~/code/scratch/legacy-delegate-gate/target   # shared cache across SHAs
set -o pipefail      # without it the exit code is tee's, so a failed gate (1 or 2) reads as 0, a pass
scripts/legacy-delegate-gate.sh --core-rev <ship SHA> 2>&1 | tee ~/code/scratch/<id>/legacy-gate.log
```

It hash-verifies each old chat-delegate WASM from River history against `legacy_delegates.toml`, runs it on that core's real runtime with a real secrets store (empty-store probe, store, read back, read back after reopen), and checks the known-dead generations are still exactly the expected set. Each new ship SHA compiles `freenet` once (about 20 minutes with a warm shared `CARGO_TARGET_DIR`, longer cold), so start it early, alongside the soak; a re-run on the same SHA takes seconds. It also fails if a retired generation in River history is missing from its manifest. Exit codes:

- **0**: pass. This is soak-marker gate `river_legacy_delegates` (the soak hook requires it): write `--gate river_legacy_delegates=pass` and put the River SHA and the log path in the marker `--notes`. Report it in P4. This run tests the SHIP SHA; the `cargo make legacy-delegate-gate` step in River's own publish tests the locally installed core and is a separate check.
- **1**: an old delegate no longer works on this core. **Blocks the cut.** Read the failure lines: `host error:` or `HASH MISMATCH` means a real break (core, stdlib or wasmtime), so tell Ian users' rooms are at risk; `storage:`, `runtime:` or `store_delegate:` errors mean the harness needs fixing against this core (as for exit 2).
- **2**: setup failed; read the `SETUP ERROR` line (missing `b3sum`, shallow clone, fetch failure, manifest guard); the usual cause after a core refactor is that the harness does not build against this core (the gate injects a test into core's internal test module). This is NOT a pass and NOT a reason to skip: fix `scripts/legacy-delegate-gate/` in River against this core, re-run, and only proceed on exit 0.

**Step 5: no untriaged security advisory in the ship SHA.** Run this before the soak, because a fix changes the ship SHA, and **again just before P4**, because advisories appear daily. It needs `cargo-audit` and `jq`. The accepted advisories are read from the checkout you run it in, so use a fresh worktree of `origin/main`, not a checkout that may be behind:

```bash
A=<absolute path of a new scratch dir>   # $R and $SHIP from step 1; for the re-run, $SHIP is the SHA you soaked
git -C "$R" fetch -q origin && git -C "$R" worktree add --detach "$A" origin/main && cd "$A" &&
  { rc=0; scripts/rustsec-watch.sh list "$SHIP" || rc=$?; echo "advisory check: exit $rc"; }
cd "$R" && git worktree remove "$A"
```

- **Exit 0**: clear.
- **Exit 1**: each row is an advisory that nobody has accepted, or whose acceptance has expired. Triage every row as freenet-core `docs/security-advisories.md` says, before you ask for approval. Tell the maintainer **privately** about any that affects us and is not fixed in `$SHIP`; they decide whether this release waits for the fix. If a fix goes in first, pick the new `origin/main` HEAD as `$SHIP` and start again from P0. Accepting an advisory on `main` does not change `$SHIP`.
- **Any other exit, or no `advisory check:` line**: it could not check. Find out why and run it again. Never treat this as clear.

**Keep the output private**: no issue, PR, commit message, CI log, changelog or chat room. That an advisory affects Freenet is not public until a release with the fix is out.

### P2: Real-NAT pre-release soak of the exact ship SHA (30 minutes)

Unit, simulation and CI tests miss regressions that only real subscription and UPDATE traffic over a NAT link surface. Examples are the #4345 GET-stream-assembly failures, connection-teardown bugs and log spam. All of the following are required:

- **Lib tests at the release version, before the soak starts.** Release-marker tests (the `*_SHIPPED_IN` pattern in freenet-core `docs/RELEASING.md`) pass on `main` and fail only once `Cargo.toml` carries the release version, so CI on `main` cannot see them. Run them in a throwaway worktree of the ship SHA, never the tree you build the soak binary from, because the bump makes it dirty:

  ```bash
  VER=X.Y.Z; T=<scratch dir>           # $SHIP from P1 step 1
  # The pipeline's own rewrite. It also moves fdev's `freenet` dependency, without which a major bump does not resolve.
  # fdev keeps its version here; release.yml picks the real one. The `&&` chain keeps a failed step from editing or testing another tree.
  git -C "$R" worktree add --detach "$T" "$SHIP" && cd "$T" &&
    FDEV_VER=$(grep -m1 '^version' crates/fdev/Cargo.toml | cut -d'"' -f2) &&
    bash scripts/apply_version_bump.sh "$VER" "$FDEV_VER" && cargo test -p freenet --lib
  ```

  For a new **major** version, also run the next-major rehearsal on the ship commit first (freenet-core `docs/RELEASING.md`, "Rehearsing a major version bump").

  Any failure blocks the soak: fix it on `main` (for a marker test, record what the release ships, as RELEASING.md describes), pick the new `origin/main` HEAD as `$SHIP`, and re-run. `$SHIP` must be the SHA you soak and dispatch. Why: a marker test that fails in the release branch's CI, after the soak, costs a fix PR and a re-soak.

- **Exact ship SHA.** Build `$SHIP`, a commit on `main` (normally its HEAD when you start). That exact commit is what ships: Step 2 passes it as `ship_sha`, and the release commit is `$SHIP` plus the version files and nothing else (`wait_for_ci` checks this before anything is tagged). `main` may keep moving during the soak and the cut; whatever merges meanwhile is simply not in this release. There is **no merge freeze**.
- **Clean, non-dirty build.** `git status --short` must be empty, **including untracked files**. `build.rs` stamps the build from `git status --porcelain`, and **a `-dirty` build has auto-update DISABLED**, so a soak of a dirty binary proves nothing about the updater (freenet-core#5613). Check the **artifact**: `freenet --version` on the soak peer must show the ship SHA with no `-dirty` suffix.
- **A real NATed peer, upgraded to that binary.** It must not be a gateway, a loopback simulation or a datacenter host with a public IP. Auto-update must stay enabled on it (see P1).
- **Telemetry on for every soak node.** From freenet-core 0.2.178 telemetry is off unless the node opts in. Turn it on for each soak or test node, including any `env -i` test instance or second node, so the soak also proves that the ship binary's telemetry reaches the collector. Use `FREENET_TELEMETRY_ENABLED=true` in the node's own environment (for a service, the unit's environment, not your shell), `--telemetry-enabled=true` (the `=` is required), or `telemetry-enabled = true` in its `config.toml`. Then confirm that the collector has a `startup` event from the soak node's peer ID carrying the ship version, timed after the upgrade; older records from before the restart do not count.
- **River room check.** On the soak peer's own node, the Freenet Official room must load: members render, the composer is present, it is not stuck on "Subscribing…", and there is no WASM panic. River renders inside an **iframe**, so assertions against the top-level document see an empty page and report a healthy room as dead. Select the content frame.
- **Subscribe/UPDATE test message, with a time limit.** Time every message that reaches the soak peer. First wait until the soak peer has at least 3 ring connections, or the test measures how long the node took to join the network. If it does not get there within about 10 minutes, the check fails. Use `fdev diagnostics` as below: `fdev query` also lists gateway links that are not in the ring yet, and the River room check can pass from the node's saved state. Then start the stream and leave it running for the rest of the soak:

  ```bash
  # ROOM_VK: see "Step 5: River Compatibility Smoke Test". NODE: the WebSocket URL of the SOAK PEER's node, not riverctl's default (the node on this machine).
  fdev --node-url "$NODE" diagnostics | grep 'Active connections'    # ring connections (printed twice): wait for 3 or more

  # riverctl must already be a member of the room.
  riverctl --node-url "$NODE" -f json message stream "$ROOM_VK" -s |
    while IFS= read -r m; do printf '%s\t%s\n' "$(date +%s)" "$m"; done > stream.tsv
  ```

  About 30 seconds later, send one innocuous message to the Freenet Official room, with unique text and no apostrophe (it would break the command below). Maintainers: the local `river-official-room` skill says which identity to post as; otherwise use your own membership of the room. Send it from the machine that runs the stream, so that one clock times both ends, but through a different node from the soak peer's, so that it crosses the network. Each delay is the arrival time in `stream.tsv` minus the message's own `timestamp`. At the end of the soak, check that the stream is still running, then:

  ```bash
  jq -nRc --arg test '<text of the test message>' '[inputs | split("\t") | (.[0] | tonumber) as $seen | .[1] | fromjson | select(.type == "message")
    | {delay: ($seen - (.timestamp[:19] + "Z" | fromdate)), content}] | sort_by(.delay)
    | {n: length, median: .[length / 2 | floor].delay, slowest: .[-3:],
       test: map(select(.content == $test))}' stream.tsv     # an empty `test` means it never arrived
  ```

  The check passes only if all of these hold:
  - the test message reached the stream **within 60 seconds** and appears in the soak peer's UI
  - the **median delay is 10 seconds or less**, over at least 10 messages (if fewer arrived, keep the stream running until there are 10)

  Anything else **fails the check**, and so the soak. Do not resend the test message to get a faster one. The one exception is a stream that exited early (`riverctl` does not reconnect): if the test message was already more than 60 seconds late when it exited, arrived or not, that is a failure. Otherwise it proves nothing either way: find out why it exited, then repeat the whole measurement with a new stream and a new message. The median is needed because one message can be lucky: in the 1.0.1 soak, when the room was badly delayed, the median was 20 seconds and the slowest took 194, yet three messages in four arrived within 60. In the healthy 1.0.2 soak the median was 4 seconds and the slowest took 32. Other senders' clocks can be wrong, but the median absorbs a few odd delays. Most of the network still runs the previous release, so the cause may be there and not in the ship binary. That is still a failure: tell the user, who alone can decide to release anyway, for example because this release carries the fix.

  This proves that the new binary applies contract UPDATEs over its live subscription, and that they arrive promptly. It does not test how fast a busy gateway running the new binary sends them on.
- **Large-state and website check, inside the 30-minute window.** From the soak peer, PUT fresh contracts holding states of about 50 KB, 5 MB and 50 MB (50,000,000 bytes, just under the node's 50 MiB `MAX_STATE_SIZE`). Before testing, wait for both the soak peer and a second, separate node to establish ring connections (`fdev diagnostics`, as above); if either does not connect within about 10 minutes, the check fails. Have the second node GET each state, then subscribe both nodes and UPDATE in both directions, comparing every payload by hash, not by exit code. Then publish or update a small test website with `fdev website` through the soak peer and fetch it over HTTP through the second node. Delete the test data afterwards: the test contract should accept a final "tombstone" state that no later version can outrank, so the 50 MB does not stay on the network. Record per-step timings and the soak peer's memory; an UPDATE that reaches a live subscriber only after minutes arrived via anti-entropy repair rather than live fan-out, and a step that got slower than the previous release's is a regression to investigate. Maintainers: the local `freenet-release` skill's `large-state/large-state-check.sh` does all of this. Otherwise script it with `fdev execute put/get/subscribe/update` and `fdev website`.
- **A 30-minute log and behaviour watch on the new binary.** This is the standard duration. Shorter does not count. Watch for panics or service restarts, the #4345 stream-assembly signature, connection failures and timeouts, and log spam (one message repeating hundreds of times). Save the log excerpt; it becomes the pre-release baseline that Step 6 compares gateways against.

**If no real-NAT peer is available**, the default is to **wait**. A weaker fallback exists for one narrow case only, and it needs the user's **explicit approval**:

- **Eligibility:** config, telemetry or CI-only releases, with no transport, subscribe, UPDATE or contract-runtime change. Show the user the changed files and why each one qualifies.
- **The fallback:**
  - the full simulation suite green
  - a 30-minute smoke test of the ship binary on a **non-service test instance** next to a gateway (never overwrite a gateway's service binary), exercising River
  - heightened Step 6 monitoring
  - the real-NAT gap stated in the release report
- **Anything touching those runtime paths:** do not ship without real-NAT validation. Wait for a NATed peer, or stand one up: a real NATed host, such as a cloud VM behind a NAT gateway. A loopback, netns or container "NAT" simulation does not count.

**Gate:** if anything regressed, **do not release**. Roll the soak peer back to its previous binary and investigate.

### P3: Pre-cut telemetry baseline

Step 6 is only meaningful against a baseline taken **before** the cut. Using the dashboard at telemetry.freenet.org (or the maintainer-local `freenet-telemetry-monitor` skill), record and save the following:

- GET, PUT, SUBSCRIBE and UPDATE success rates and latency
- peer and connection counts
- hosting capacity of non-gateway peers (from `router_snapshot` events; gateways are identified by `is_gateway` on `startup` events): median `hosting_contract_count` and `hosting_resident_overhead_budget_bytes`, and the rate of `hosting_resident_overhead_evictions_total` and `hosting_budget_evictions_total`
- the current version distribution
- gateway error rates and log growth (about 1 MB/h is normal)

Note the time window you measured. Save it somewhere you can diff against later, not just in chat.

From 0.2.178 telemetry is opt-in, so only nodes whose operators turned it on report. Counts and rates cover that opted-in group, not the whole network. Compare like with like: a baseline taken before 0.2.178 spread includes peers that stopped reporting once they updated.

### P4: Report the gates and confirm

Before Step 2, tell the user which gates ran and what each returned: P0-P3 (including the River legacy-delegate gate and the re-run of the security-advisory check), plus the soak SHA, `--version` output, soak duration, room result, and message delays (the test message, the median and the number timed). "CI is green" is not an answer to "did we break auto-update". The canary suites and the soak answer that, and they are different signals. Then confirm the version and changelog (Step 1).

## Arguments

- If an argument is provided (e.g., `/release 0.2.65`), use it as the target version.
- If no argument is provided, increment the patch of the latest published release (`$LAST_TAG` from P1). `main`'s `Cargo.toml` lags a release until its merge-back PR lands, so do not derive the version from it alone. The pre-flight refuses a version that is not above **both** the latest release and `crates/core/Cargo.toml` at `$SHIP`; an equal one is refused too, because the bump commit would be empty. So never bump `Cargo.toml` on `main` ahead of a release, not even for a minor or major: pass the new version as the input. If a PR has already bumped it above the latest release, that exact version cannot be cut from `$SHIP`: either pick a higher one, or revert the bump on `main` and soak the new commit.
- **Always pass the chosen version to the workflow explicitly (`--field version=X.Y.Z`). Never leave `version` blank.** A blank input makes `release.yml` auto-bump the patch of the latest **crates.io** release, which ignores `Cargo.toml` and can differ from the version you confirmed with the user.

## Step 1: Determine Version and Show Changelog

```bash
cd <your freenet-core checkout>
git fetch -q origin --tags
SOAKED=<the SHA you soaked in P2, i.e. $SHIP>
LAST_TAG=$(gh release list --repo freenet/freenet-core --exclude-drafts --exclude-pre-releases \
    --limit 50 --json tagName -q '.[].tagName' | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1)
CARGO_VERSION=$(git show "$SOAKED:crates/core/Cargo.toml" | grep -m1 '^version' | cut -d'"' -f2)
echo "Latest published release: $LAST_TAG"
echo "Cargo.toml at the ship SHA: $CARGO_VERSION"
git merge-base --is-ancestor "$SOAKED" origin/main && echo "ship SHA is on main"
git log --oneline "$LAST_TAG".."$SOAKED"                       # what this release adds
```

Pick the target version (see Arguments above). Present the user with the current version, target version and a categorised changelog. **Confirm before triggering.**

## Step 2: Trigger the Release Workflow

**Only after P0-P4 have passed for the SHA you are about to ship.** Run Steps 2 and 3 from the up-to-date freenet-core checkout from Step 1.

```bash
VER=X.Y.Z                                     # the version confirmed in Step 1
SOAKED=<the SHA you soaked in P2>
T0=$(date -u +%FT%TZ)                         # recorded BEFORE the trigger; used to ignore older runs and PRs
gh workflow run release.yml --repo freenet/freenet-core --field version="$VER" --field ship_sha="$SOAKED"
```

Inputs (see `gh workflow view release.yml --yaml`):

- `version`: **always set it explicitly** to the version confirmed in Step 1. Never leave it blank: blank auto-bumps from the latest crates.io release, not from `Cargo.toml` (see Arguments).
- `ship_sha`: **required for a live run.** The full 40-character SHA you soaked, never a branch or tag name (those can move between the soak and the cut). `validate` refuses one that is not on `main`, does not contain the previous release's ship commit, or predates this flow.
- `dry_run`: rehearses the cut and mutates nothing when run from a ref with the #5939 guard. Never use it from an older ref. Without `ship_sha` it rehearses on the dispatch commit.

Get the id of the run you just started. `gh run list --limit 1` right after the trigger often still returns the previous run, so filter by `T0`:

```bash
RUN_ID=""
until [ -n "$RUN_ID" ]; do
  RUN_ID=$(gh run list --workflow release.yml --repo freenet/freenet-core --event workflow_dispatch --limit 5 \
      --json databaseId,createdAt -q "[.[] | select(.createdAt >= \"$T0\")][0].databaseId // empty")
  [ -n "$RUN_ID" ] || sleep 10
done
echo "release run: $RUN_ID"
```

## Step 3: Watch the Release Run

`release.yml` runs these jobs in order:

1. `validate` checks `ship_sha` and the version and runs the live pre-flight. A refusal here has created nothing.
2. `update_versions` checks out `ship_sha`, commits the version bump on top (the release commit), and pushes it as branch `release/v$VER`. There is no PR.
3. `wait_for_ci` checks that the release commit's only parent is `ship_sha` and that it changes only the version files, then waits (up to 75 minutes) for ci.yml's full suite on that push, requiring every gate job to have passed. **This is the ship-vs-soak check**, done by the pipeline before anything is tagged; there is no script to run beside it.
4. `verify_publishable` runs `cargo publish --dry-run` (about 4-5 minutes).
5. `create_release` refuses a stale draft for `v$VER` left by an earlier cut, then pushes the `vX.Y.Z` tag on the release commit and creates the draft release.

The whole run takes roughly 30-60 minutes. The tag push starts the tag's `cross-compile.yml` run, which publishes to crates.io and un-drafts the release; that starts the 0-4h auto-update stagger.

Once the tag exists, you can confirm it independently:

```bash
git fetch -q origin --tags
[ "$(git rev-parse "v$VER^{commit}^")" = "$SOAKED" ] && echo "tag's parent is the soaked commit"
git diff --name-only "$SOAKED" "v$VER"     # only Cargo.lock, crates/core/Cargo.toml, crates/fdev/Cargo.toml, apps/freenet-ping/Cargo.lock
```

### If you need to stop a cut

To stop a run before the tag (for example, a problem found in the soak peer's logs after dispatch), cancel it with `--force`: `verify_publishable` and `create_release` carry `if: always()`, which a plain cancel does not override. Then **keep both safety checks**:

```bash
gh run cancel "$RUN_ID" --repo freenet/freenet-core --force
gh run view "$RUN_ID" --repo freenet/freenet-core --json status,jobs \
    -q '.status, (.jobs[] | "\(.name): \(.status) \(.conclusion)")'    # first line must be completed, and "Create GitHub release" not success
TAGS=$(git ls-remote --tags https://github.com/freenet/freenet-core.git "refs/tags/v${VER:?}") && echo "tag: ${TAGS:-none}" || echo "tag: UNKNOWN"   # must say none
```

The cancel only takes effect after a delay, and until the run's status is `completed` it can still push the tag. Repeat the last two commands until it is; an earlier `tag: none` proves nothing.

If the cancel lost the race and `v$VER` exists, act fast. The tag's `cross-compile.yml` run reaches `attach-to-release` about 25 minutes after the tag push, and that job runs Gate A and then publishes to crates.io. Cancel it first. The run can take a while to register after the tag push, so wait for it, and cancel every active run for the tag (a manual dispatch queues behind the first one). The block can take several minutes, so give it a command timeout of 10 minutes or more:

```bash
VER=X.Y.Z                               # the version you are stopping
CC_IDS=""
for _ in $(seq 18); do                  # up to 3 minutes
  CC_IDS=$(gh run list --workflow cross-compile.yml --repo freenet/freenet-core --branch "v$VER" --limit 20 \
      --json databaseId,status -q '.[] | select(.status != "completed") | .databaseId // empty')
  [ -z "$CC_IDS" ] || break
  sleep 10
done
[ -n "$CC_IDS" ] || echo "NOTHING CANCELLED: no active cross-compile run found for v$VER"
for id in $CC_IDS; do
  gh run cancel "$id" --repo freenet/freenet-core --force || echo "cancel of $id FAILED"
done
for id in $CC_IDS; do
  for _ in $(seq 24); do                # up to 2 minutes; until it has stopped it can still publish
    STATUS=$(gh run view "$id" --repo freenet/freenet-core --json status -q .status)
    [ "$STATUS" != completed ] || break
    sleep 5
  done
  echo "cross-compile run $id: ${STATUS:-unknown}"   # must say completed
done
```

While a run says anything but `completed`, repeat the block and do not go on. `NOTHING CANCELLED` means that the run has already finished, that it never started (`RELEASE_PAT` missing or expired), or that `gh` failed (its error is printed above). Find out which with `gh run list --workflow cross-compile.yml --repo freenet/freenet-core --branch "v$VER"`, and go on only when that command works and shows no active run.

`--force` also stops the `always()` canary-failure notifier. If it posts anyway, add a note to the dev channel saying the cancel was deliberate and is not an auto-update failure.

**The crates.io check.** Only now ask whether `$VER` was published. Ask for that exact version and read the HTTP status. Do not parse the body or use `cargo search`: crates.io answers 403 to a request without a descriptive User-Agent, which a body parse turns into `null` or nothing, and the search index lags. Both can make a published version look unpublished.

```bash
VER=X.Y.Z                               # the version you are stopping or rolling back
CODE=$(curl -sS -o /dev/null -w '%{http_code}' -A 'freenet-release-driver' \
    --max-time 30 --retry 3 --retry-all-errors \
    "https://crates.io/api/v1/crates/freenet/$VER") || CODE=curl-failed
[[ "$VER" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]] || CODE="bad version '$VER'"   # a mistyped version would also get 404
case "$CODE" in
  200) echo "PUBLISHED: do NOT roll back" ;;
  404) echo "NOT PUBLISHED: the tag and draft may be deleted" ;;
  *)   echo "UNKNOWN ($CODE): treat as published until a re-run answers 200 or 404" ;;
esac
```

**On `PUBLISHED`, the crates are out. Do NOT roll back; stop and escalate to the user.** On `UNKNOWN`, delete nothing and run the check again. **Only on `NOT PUBLISHED`**, delete the tag and the draft release. `release-rollback.sh` must run from the root of a freenet-core checkout, because it uses that checkout's git remote. It asks for an interactive `yes`; in a non-interactive shell, pipe it in, or it aborts and deletes nothing:

```bash
cd <your freenet-core checkout>
printf 'yes\n' | ./scripts/release-rollback.sh --version "$VER"   # deletes the tag and the GitHub release; no --yank-crates
TAGS=$(git ls-remote --tags https://github.com/freenet/freenet-core.git "refs/tags/v${VER:?}") && echo "tag: ${TAGS:-none}" || echo "tag: UNKNOWN"   # must say none
```

Nothing reached `main` (the merge-back fires only on publish), so a re-cut of the **same** `$VER` is native: land any fix on `main` through a normal PR, start again from P0 with a soak of the fixed commit, and dispatch the same `version` with the new `ship_sha`. `update_versions` replaces `release/v$VER`. Delete the old draft first, or `create_release` refuses it as stale, after the release branch's whole CI run. freenet-core `scripts/RELEASE_RECOVERY.md`, "Re-cutting the same version", has the details. Tell the user what happened and agree the version.

### Watch the tag's cross-compile run

`release.yml` going green is **not** the end. The tag push starts a `cross-compile.yml` run, and that run builds the binaries, runs **Gate A** (which blocks publish), publishes to crates.io, un-drafts the release and runs **Gate B**. Watch that run too, and the release run itself, each with `gh run watch` in a backgrounded call; never poll by hand:

```bash
gh run watch "$RUN_ID" --repo freenet/freenet-core --interval 30 --exit-status
gh run view "$RUN_ID" --repo freenet/freenet-core --log-failed | tail -100   # on failure
gh run list --workflow cross-compile.yml --repo freenet/freenet-core --branch "v$VER" --limit 1 \
    --json databaseId,status,conclusion
gh run watch <that id> --repo freenet/freenet-core --interval 30 --exit-status
```

### Merge-back

The release commit lives only on `release/v$VER` and its tag. When the release is published, `release-sync.yml` regenerates the same version bump on the current `main` and opens `build: sync main to X.Y.Z after release`, with auto-merge. Until it merges, `main`'s `Cargo.toml` says the previous version; that is expected, and the next release may start before it lands (versions come from the input and the published tags). Check it merged:

```bash
gh pr list --repo freenet/freenet-core --state all --search "build: sync main to $VER" --json number,state,url
```

If it is stuck (a red check, or `RELEASE_PAT` missing, which makes the sync refuse), fix the cause and re-run it with `gh workflow run release-sync.yml --repo freenet/freenet-core --field version=$VER`. It is idempotent: it rebuilds the branch on the `main` it sees, and does nothing if `main` is already at `$VER` or above.

## Step 4: Verify the Release Artifacts

```bash
VER=X.Y.Z
cargo search freenet --limit 1                                  # new version
cargo search fdev --limit 1                                     # bumped fdev
gh release view "v$VER" --repo freenet/freenet-core --json assets --jq '.assets[].name'
for w in gateway-update release-announce docker-publish release-sync; do   # the release.published cascade
  echo "== $w"; gh run list --workflow "$w.yml" --repo freenet/freenet-core --branch "v$VER" --limit 1
done
```

**Required assets:** the `freenet-*` and `fdev-*` archives for linux-musl (x86_64, aarch64), apple-darwin (x86_64, aarch64) and windows-msvc (`.zip`), `freenet.exe`, `Freenet-X.Y.Z.dmg` and `Freenet.dmg`, `SHA256SUMS.txt`, `SHA256SUMS.txt.sig` and, from the first hybrid-signed release (planned as 0.2.172), `SHA256SUMS.txt.sigset`.

- **`.sigset`, the hybrid Ed25519 + ML-DSA-87 signature set (freenet-core#6564):**
  - Nodes from that release on read ONLY this. Without it they log a WARN and retry, with no strike against the version, so they never update and nothing alerts until Gate B checks the published asset list.
  - CI refuses to upload without it.
  - It needs the `FREENET_RELEASE_PQ_SIGNING_SEED` secret. A live `release.yml` run's `validate` job fails before anything is created if that secret is missing, or if `check-release-keys.sh` finds placeholder keys. A bare tag push or a manual cross-compile dispatch skips `validate`; in that case `attach-to-release` fails at the Sign step, after the builds, leaving a draft.
- **`.sig`, the raw Ed25519 signature:** it is still required, for nodes older than 0.2.172, the install scripts, `gateway-auto-update.sh` and Docker (#6575 tracks moving those over).
  - Since freenet-core#6361 a missing `FREENET_RELEASE_SIGNING_KEY` fails the tag's cross-compile run while the release is still a draft. So no release cut since then should be published without `.sig`; a hand un-draft is the only remaining way to get one.
  - If it is missing, stop and tell the user. Older nodes accept an unsigned release without verifying it, and `docker-publish.yml` fails on it.
  - A present `.sig` does not prove the key is right. The check of the key against the baked-in public key runs only in cross-compile's `verify-signing-key` job, on a manual dispatch.

**Signature-set gates** (#6564). All of them block, and a red one means STOP. Never bypass one:
- every build job runs its own binary's `freenet verify-release` against the committed fixtures;
- `check-release-keys.sh` refuses placeholder keys;
- the draft's `SHA256SUMS.txt*` are re-downloaded and verified by THIS release's binary, then by the PREVIOUS release's binary (the highest published non-prerelease version below this one), then (from the release after 0.2.173) by the OLDEST hybrid release's binary.

A failure in the previous-release or oldest-release check means nodes already in the field would refuse this release. That is the single unrecoverable failure on the auto-update path, so diagnose it; never re-run past it.

**`PQ_SIGNING_FIRST_VERSION` is set to 0.2.172** in `scripts/release-sigset-gate.sh`. A test-only copy in `release_keys.rs` pins it. Confirm it at the first hybrid cut (freenet-core `docs/RELEASING.md`, ceremony step 9). The previous-release check may be skipped only while this release is at most the next patch after the constant. Past that, it fails whenever the predecessor is still below the constant. So if the first hybrid release ships later than the constant, raise the constant to that version, or the cut after next fails.

**Lost or retired signing key:** follow the manual recovery runbook in freenet-core `docs/RELEASING.md`, "Recovery signing". The recovery seed is offline with Ian, so ask him. Never generate or commit new key sets on your own.

All four cascade workflows should show a run for `v$VER`. If any is missing, `RELEASE_PAT` may have expired (see freenet-core's AGENTS.md, and "The cascade didn't fire" under Common Workflow Failures). A run you dispatch by hand is listed under `main`, not under the tag.

## Step 5: River Compatibility Smoke Test

Protocol changes can silently break River clients even when every freenet-core test passes. Examples are new wire variants, streaming defaults and serialization changes.

`ROOM_VK` is the Freenet Official room's **owner verifying key**. Take it from the "Room Owner VK" entry in the maintainer-local `river-official-room` skill; without that skill, ask the room owner. It changes when the room is re-created, so look it up each release and do not hardcode it.

```bash
ROOM_VK=<Room Owner VK from the river-official-room skill>
cd <your river checkout>
cargo run -p riverctl -- member list "$ROOM_VK"
```

A bincode deserialization error means **STOP: a published release cannot be rolled back, so ship a patch (see "Rollback")**. File an issue, and rebuild River against the new stdlib. In v0.2.11, enabling WebSocket streaming by default broke riverctl, which was pinned to stdlib 0.1.40.

## Step 6: Post-cut monitoring (telemetry and user reports) through the 0-4h stagger

Peers adopt a release over a **0-4h decentralised-discovery stagger**, so a regression in the shipped binary keeps spreading for hours after the gateways look fine. Keep monitoring until the stagger has fully elapsed. The release is not done when the workflow goes green.

1. **Gateways (+10-15 min):** each gateway runs the new version, and its logs are clean against the P2 baseline. Maintainers: host access is in the local `freenet-release` and `freenet-gateway-ops` skills. Grep for signatures specific to the subsystems **this** release touched, not just generic errors.
2. **Telemetry at roughly +30 min, +1 h, +2 h and +4 h**, compared with the P3 baseline:
   - From 0.2.178 on, read every item below with P3's opt-in note in mind: peers that update without opting in stop reporting, so falling report counts are expected and do not mean crashes, and the new-version group is a self-selected subset. The project gateways must stay opted in across the upgrade, or the gateway comparisons go blind.
   - version adoption is climbing
   - GET/SUBSCRIBE/UPDATE success rates and latency hold
   - connection counts hold
   - hosting capacity holds (`router_snapshot` events, which carry the version but not the gateway flag; join on peer id to `startup` events, which carry `is_gateway`): compare non-gateway peers on the new version with those still on the previous one, in the same window. `hosting_resident_overhead_budget_bytes` and the eviction rate (`hosting_resident_overhead_evictions_total`, `hosting_budget_evictions_total`) are the clean signals. `hosting_contract_count` dips after any restart, so compare it only at matched uptime. A budget that falls with the version, or a sustained eviction spike on it, is a regression under item 4, unless a PR in the release stated that cut in its `## Network effect` section and the drop is no larger than stated.
   - no new error classes appear
   - log growth is normal
3. **User reports in the Freenet Official River room** at the same checkpoints (+30 min, +1 h, +2 h, +4 h) and once more around +8-12 h. Read new messages for anyone reporting a problem (can't connect, room won't load or stuck on "Subscribing...", messages not arriving, crashes, high CPU or memory) and compare with what telemetry shows. Users often notice a regression before an aggregate metric moves. Maintainers: reading the room is in the local `river-official-room` skill. Answer reporters briefly, and treat a report you can corroborate as a regression under item 4.
4. **Act at once (see "Rollback")** on crashes, log spam, data loss, a clear success-rate regression or an unstated hosting-capacity drop. Open an issue with the evidence, and post a notice on Matrix.

Watch for log spam (it can fill disks within hours), new error patterns, connection failures (`connection refused`, `timeout`, `handshake failed`) and resource exhaustion (`out of memory`, `no space left`, `too many open files`).

## Rollback

A published release cannot be rolled back across the network: the release-agent refuses downgrades, so peers that have updated stay updated. Recovery is a new patch release carrying the fix. `docs/RELEASING.md` ("Rollback") has that command and the operator path for downgrading a gateway directly.

`release-rollback.sh` removes the tag and GitHub release. It does not move any peer back. Use it for a cut that has not reached users, and only when the crates.io check in Step 3 ("If you need to stop a cut") says `NOT PUBLISHED`. `--yank-crates` is the exception: it is for a published version, and only when the user has explicitly decided to yank it.

```bash
# From the root of a freenet-core checkout. Each prompts for "yes"; pipe it in a non-interactive shell.
./scripts/release-rollback.sh --version <VERSION>                # keeps crates.io
./scripts/release-rollback.sh --version <VERSION> --yank-crates  # disruptive; undo with cargo yank --undo
./scripts/release-rollback.sh --version <VERSION> --dry-run
```

## Common Workflow Failures

- **`wait_for_ci` is slow or failed.** It waits for ci.yml's full suite (Unit & Integration, Simulation, NAT Validation) on the push to `release/vX.Y.Z`: expect 20-30 min, timeout 75. A real failure means the ship commit is not releasable: fix it on `main`, soak the new commit, and dispatch again with the new `ship_sha` (the same version is fine). freenet-core `docs/RELEASING.md`, "`wait_for_ci` failed", covers the other cases. Never tag around it by hand.
- **`create_release` says "Stale release vX.Y.Z".** A draft from an earlier cut of the same version exists. It refuses before the tag push, so nothing has started: run the crates.io check in Step 3, delete the draft only on `NOT PUBLISHED`, and re-run the job.
- **The cascade didn't fire after `release.published`.** `RELEASE_PAT` is missing or expired. Renew it first, because `release-sync.yml` refuses to run without it. Then dispatch whichever of the four did not run:

  ```bash
  gh workflow run gateway-update.yml   --repo freenet/freenet-core --field version=X.Y.Z
  gh workflow run release-announce.yml --repo freenet/freenet-core --field version=X.Y.Z
  gh workflow run docker-publish.yml   --repo freenet/freenet-core --field tag=vX.Y.Z      # `tag`, with the v; do not add --ref
  gh workflow run release-sync.yml     --repo freenet/freenet-core --field version=X.Y.Z
  ```
- **Cross-compile attached partial binaries.** First check whether the release is still a draft: `gh release view "v$VER" --repo freenet/freenet-core --json isDraft`.
  - **Draft:** find the failed target with `gh run view <run-id> --log-failed`, then re-run it with `gh run rerun <run-id> --failed`, or, if no run for the tag is still active, start a new one with `gh workflow run cross-compile.yml --repo freenet/freenet-core --ref "v$VER"`. The `--ref` must be the tag: `attach-to-release` is skipped on any other ref, so a run on `main` goes green and attaches nothing.
  - **Published:** do neither; follow "A published release is missing assets" in freenet-core `scripts/RELEASE_RECOVERY.md`. A second run replaces nothing and normally fails, because it adds a missing asset only if its hash is in the published `SHA256SUMS.txt`, and rebuilt files normally differ. For v1.0.0 and older, a second run overwrites the published assets.
- **Re-announcing by hand.** Check that every required asset is attached first. The automatic cascade waits for `release.published`, which fires only after the binaries exist; a manual re-trigger does not wait.
- **A draft release has NO Windows assets.** Windows Authenticode signing is fail-closed by design. The `Verify signatures` step throws before upload, so an empty Windows slot is the expected shape of a signing failure. Read that step's output first. **Never strip the signing steps** to force a release through.

## Incident Learnings

- **Don't run release steps by hand** (`cargo publish`, `gh release create`, `gh release edit`). Doing so caused a user-facing 404 during v0.1.177.
- **Log spam can fill disks within hours.** v0.2.62 hit about 10 GB/day on gateways (#4251).
- **PATH shadowing.** A stale `~/.cargo/bin/freenet` can shadow the installed binary, so use absolute paths when verifying versions.
- **A binary on disk is not the running process.** Verify with `/proc/<MainPID>/exe`.

## Success Criteria

The release is complete when all of these hold:

- ✓ P0-P4 passed and were reported **before** the trigger, and the soak covered the exact ship SHA for 30 minutes
- ✓ the security-advisory check, re-run just before P4, exited 0, or every advisory it listed was triaged and the maintainer was told privately about any that affects us
- ✓ the `release.yml` workflow succeeded, AND the tag's `cross-compile.yml` run succeeded, including Gate A and Gate B
- ✓ the dispatch's `ship_sha` was the soaked SHA, and the tag's commit is that SHA plus version files only (`wait_for_ci` checks this before tagging)
- ✓ crates.io shows the new version for both `freenet` and `fdev`
- ✓ the GitHub release is tagged, with all required assets attached
- ✓ the `gateway-update.yml`, `release-announce.yml` and `docker-publish.yml` cascade runs succeeded, and the `release-sync.yml` merge-back PR merged
- ✓ the River smoke test passes
- ✓ gateways run the new version and their logs are clean
- ✓ telemetry stayed healthy against the P3 baseline through the full 0-4h stagger
