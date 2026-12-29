---
name: pr-review
description: Executes a risk-tiered, multi-perspective PR review — triages the change, runs specialist subagents in parallel (code-first, testing, skeptical, big-picture) plus an external model pass, then posts a consolidated review to the PR.
license: LGPL-3.0
---

# PR Reviewer

Run a comprehensive PR review covering all four Freenet review perspectives, plus an
external (non-Claude) model, and post a consolidated review to the PR.

## When to Use

Invoke `/freenet:pr-review <PR-NUMBER>` after a PR is ready for review, before merging.
The PR number is passed as the skill argument (`$1`); if none is given, detect the PR
for the current branch with `gh pr view --json number -q .number`.

## How This Skill Works

This skill **orchestrates** a review — it does not do all the perspectives by hand.
It checks out the PR, triages the change to a risk tier, spawns specialist subagents
in parallel (scaled to that tier) plus an external model pass, reconciles their
findings into one report, and posts that report to the PR.

The four subagents ship with this plugin as first-class agent types — invoke them
directly with the `Agent` tool's `subagent_type` parameter. Where those types are
available, do **not** paste agent definitions into a `general-purpose` prompt; that is
obsolete. (Without the plugin, see the fixed-lens rule in Step 2.)

## Step 1: Check Out the PR, Gather Context, and Triage Risk

**Critical:** reviewers must read the PR's *actual code*, and the review must not
disturb the user's working tree. Check the PR out into a **dedicated worktree** — do
NOT use `gh pr checkout`, which switches the user's working branch and drags any
uncommitted changes onto the PR branch, contaminating the review.

```bash
PR=<PR-NUMBER>          # the $1 skill argument

# Start in the main checkout: the shell may still be inside a leftover review worktree,
# which is deleted below. Cleanup returns here.
REPO_ROOT="$(git worktree list --porcelain | sed -n '1s/^worktree //p')"
cd "${REPO_ROOT:?}"

BASE="$(gh pr view "$PR" --json baseRefName -q .baseRefName)"   # the PR's base branch
PR_HEAD="$(gh pr view "$PR" --json headRefOid -q .headRefOid)"   # not FETCH_HEAD: concurrent reviews share it

git fetch origin "$BASE"                 # fresh base branch for the diff
git fetch origin "pull/$PR/head"         # the PR's commits
REVIEW_DIR="${TMPDIR:-/tmp}/pr-review-$PR"
git worktree remove --force "$REVIEW_DIR" 2>/dev/null || true   # prune a stale prior worktree
git worktree add --detach "$REVIEW_DIR" "$PR_HEAD"              # PR code, isolated
cd "$REVIEW_DIR"                                                # run the review from here
echo "REPO_ROOT=$REPO_ROOT REVIEW_DIR=$REVIEW_DIR"               # note both for cleanup
```

Gather context (from the worktree):

```bash
gh pr view "$PR"
gh pr diff "$PR" --name-only
gh pr checks "$PR"                    # CI status
gh issue view <ISSUE_NUMBER>          # linked issue (from "Fixes #" / "Closes #")

# Existing review feedback — read it so the review ADDRESSES it, not duplicates it:
gh pr view "$PR" --json comments,reviews
# Inline review comments, one JSON object per line:
gh api --paginate "repos/{owner}/{repo}/pulls/$PR/comments?per_page=100" \
  --jq '.[] | {id, in_reply_to_id, user: .user.login, path, line, original_line, created_at, body}'
```

The `gh api .../comments` call above is the reliable way to get inline comments —
they are easy to miss. Keep `--paginate`: without it GitHub returns only the first page,
oldest first, so the newest comments are silently left out. The `--jq` filter drops bulky
metadata; if your tool still cuts the output short, save it to a file and read all of it.

**Large diffs:** if the diff exceeds ~2000 changed lines or ~40 files, instruct each
subagent to review by file batches rather than loading the whole diff into context.

**Cleanup (mandatory — do this even if the review aborts partway):** leave the worktree,
then remove it. Removing it while the shell is still inside leaves the shell in a deleted
directory, where later commands fail. If your shell does not keep variables between calls,
set both again from the values Step 1 printed. This ends in the main checkout: if you started
in another worktree, go back to it before you edit anything.

```bash
cd "${REPO_ROOT:?}" && git worktree remove --force "${REVIEW_DIR:?}"
```

Do NOT run a code-simplifier or any other mutating step here — this skill reviews the
PR as submitted; editing the checked-out code would make reviewers judge something
other than the PR.

### Pick the Risk Tier

Choose the tier by checking these in order — **first match wins** — or honor an
explicit tier the user named (e.g. "full review of PR 42"):

1. **Skip** — the *entire* diff is mechanical: typo / comment-only / formatting /
   version bump / CHANGELOG-only. Judge this against the whole diff, not the PR title —
   a PR labelled "version bump" that also edits logic is **not** Skip. Report
   "trivial — CI is the only gate" and **stop**; do not spawn reviewers.
2. **Full** — the change touches a high-risk surface (below), OR the diff is large or
   cross-cutting, OR you are genuinely uncertain. Run the complete process.
3. **Light** — everything else: a low-to-moderate-risk change with no high-risk
   surface. Spawn a reduced reviewer set (Step 2) plus the external model pass (Step 3).

These tiers are exhaustive — Light is the catch-all. When torn between two, pick the
heavier one.

**High-risk surfaces — always Full:** concurrency / async, cryptography / security /
auth, state authorization, data or schema migration, wire format / protocol /
serialization (freenet-stdlib enums), consensus / routing, transport / NAT traversal,
contract or delegate WASM, deploy / release / CI config, the hosting budgets (state
bytes, resident overhead) or anything that feeds them, such as a memory profile.

State the chosen tier and the one-line reason before proceeding.

## Step 2: Spawn the Review Subagents in Parallel

Spawn the reviewers with the `Agent` tool in a **single message** so they run
concurrently, each with `run_in_background: true`. Which reviewers run depends on the
tier picked in Step 1:

- **Full** — spawn all four.
- **Light** — spawn `freenet:skeptical-reviewer`; also spawn `freenet:big-picture-reviewer`
  if the diff removes code or spans multiple components.

| `subagent_type` | Perspective |
|-----------------|-------------|
| `freenet:code-first-reviewer` | Reads the code before the description; flags gaps between stated intent and implementation |
| `freenet:testing-reviewer` | Test-coverage gaps at unit / integration / simulation / E2E levels |
| `freenet:skeptical-reviewer` | Adversarial — bugs, race conditions, edge cases, failure modes |
| `freenet:big-picture-reviewer` | Goal alignment, removed tests/fixes, scope creep, stale skills/docs |

These `subagent_type` values are plugin-namespaced: `freenet:` is the plugin name and
the files in `agents/` carry the bare name (`skeptical-reviewer`, etc.). Use the
`freenet:`-prefixed form exactly as shown.

In each subagent's prompt, include: the PR number, the repo (`owner/repo`), and the
path to the review worktree from Step 1 (`$REVIEW_DIR`), so the agent can `Read`/`Grep`
the PR's actual code — not just the diff — for surrounding context. Each agent already
carries its own review methodology; you do not need to supply it.

**The tier fixes the lens set; the PR author does not choose it.** This holds for every
author: Claude, Gemini/Antigravity (`agy`), Codex or a human driving any of them. You may
ADD lenses (a change-specific failure-mode lens is often worth it), but never drop,
replace or rename the tier's standard lenses above. A harness that cannot load these
`subagent_type`s (a non-Claude harness, or Claude without this plugin) runs each
standard lens as a blind subagent whose prompt is that agent's definition file plus the
PR context above. Fetch the definition from this plugin's repo, not the PR's repo:
`gh api repos/freenet/freenet-agent-skills/contents/agents/<name>.md -H "Accept: application/vnd.github.raw"`.
Why: freenet-core #6527 was reviewed by author-chosen lenses that all checked the code
against its stated goal; none questioned the goal, and the PR reduced network-wide
hosting capacity.

## Step 3: External Model Review (runs concurrently with Step 2)

Run this for both Light and Full tiers. The external model's blind spots do not correlate with Claude-authored code, so it is the highest-value single pass. From the review worktree, diff against the PR's base branch (fetched fresh in Step 1), never a possibly stale local `main`:

```bash
codex review --base "origin/$BASE"
```

(If your environment provides a `codex-review` skill, it wraps this command.)

### When the external model is unavailable

If `codex` errors, returns no findings summary, or reports exhausted quota or capacity, retry once, then substitute a Claude-lens pass and carry on. Never wait for it to come back; the substituted review counts as complete, including before merge or deploy.

The substitute is at least three independent, blind reviewers with distinct adversarial lenses (four or five for a high-risk Full review): skeptical bug-hunt, code-first, and the failure mode specific to this change (wire change: compatibility and serialization; auth: authorization bypass; migration: data loss and rollback). Use the reviewer subagents plus extra lens prompts. If you cannot spawn subagents, run the lenses serially in your own context, one distinct pass each, then synthesize as in Step 5.

Record in the posted review which external model you tried, the exact failure, and which lenses ran.

## Step 4: Freenet Bug-Pattern Check

Do this for **Full** reviews, and for **Light** reviews whose change has non-trivial logic. For freenet-core, read the sections of `.claude/rules/` that match the paths the PR touches (`code-style.md`, `ring.md`, `transport.md`, `channel-safety.md`, `deployment.md`, `bug-prevention-patterns.md`) and check the PR against them. Those files, not this skill, are the pattern list.

## Step 5: Synthesize — Reconcile and Verify

When all spawned subagents and the external model pass (or its Claude-lens substitute) have returned, **do not just
concatenate their reports.** Synthesize them with the Step 4 findings:

1. **Deduplicate** — the same finding will surface from multiple reviewers; merge it
   into one entry.
2. **Reconcile contradictions** — if two reviewers disagree, investigate the code
   yourself and decide; note the disagreement in the report if it is genuinely open.
3. **Verify before reporting** — subagents and Codex can cite wrong line numbers or
   hallucinate. Open every cited `file:line` and confirm the finding is real before it
   goes in the report. Drop false positives; downgrade speculative ones to questions.
4. **Classify severity** — map every surviving finding to Must Fix / Should Fix /
   Consider (see Output Format).
5. **Check documentation** — new public items have doc comments? CLI/config changes
   documented? Any existing doc now contradicted by the change?

## Step 6: Post the Consolidated Review to the PR

Post the synthesized report to the PR as a review comment:

```bash
gh pr review "$PR" --comment --body-file <report-file>
```

Use `--comment` — not `--approve` or `--request-changes`. This skill produces a
review; it does not gate merge or speak for a human approver. Also print the report
in the conversation.

## Output Format

Produce a consolidated review report:

```markdown
## Comprehensive PR Review: #<NUMBER>

### Summary
- **PR Title:** <title>
- **Type:** <feat/fix/refactor/etc>
- **CI Status:** <passing/failing/pending>
- **Linked Issues:** <issue numbers or "none">
- **Review tier:** <Light / Full>
- **Reviewers run:** <the tier's standard lenses that ran, by name (`code-first`, `testing`, `skeptical`, `big-picture`), then any added lenses and external models. A review that does not list the tier's standard lenses is not the required review>

---

### Lens findings

One section per lens that actually ran (code-first, testing, skeptical, big-picture, external model), each containing only findings you verified, with `file:line`, severity and why. The testing lens states whether a regression test fails without the fix. Omit lenses that did not run; say so in "Reviewers run".

---

### Documentation
- Code docs: <complete/incomplete/missing>
- Architecture docs: <up-to-date/needs-update/n/a>
- User docs: <up-to-date/needs-update/n/a>

---

### Recommendations

#### Must Fix (Blocking)
1. <critical issues that must be addressed>

#### Should Fix (Important)
1. <significant issues that should be addressed>

#### Consider (Suggestions)
1. <minor improvements or style suggestions>

---

### Verdict
**State:** <Ready to Merge / Needs Changes — Re-review Required After Fix / Needs Changes — Light Re-Check Sufficient / Needs Discussion>
**HEAD SHA reviewed:** <sha>

<If not ready, summarize what's needed. If re-review is required, list which findings triggered it so the next pass can confirm they're addressed.>
```

## Re-Review After Fixes (Mandatory When Findings Were Significant)

A review is per-CODE-CONTENT, not per-PR. If the review surfaced significant problems and the author then pushed fixes, the previously-completed review is **stale** and does not authorize merge — the new code has not been reviewed. Run the full review process again on the updated HEAD.

### When re-review is required

Re-run the full review (all of Steps 1–6) if **any** of the following is true after fixes are pushed:

- **One or more "Must Fix" (blocking) findings** were addressed — even a single blocking fix can introduce its own bugs.
- **Three or more "Should Fix" findings** were addressed in aggregate — many small changes compound into substantial new surface area.
- **Any finding in a high-risk area** was addressed: security, cryptography, state authorization, contract/delegate migration, concurrency, persistence, wire format, deployment.
- **The diff changed by more than ~30 lines** in response to review, regardless of severity classification.
- **Conflict resolution during rebase, `git commit --amend`, or any force-push** altered the diff vs. main — this counts as new code even if no review finding prompted it.

When in doubt, re-review. The cost of a second pass is small; the cost of merging unreviewed code is large.

### When a follow-up pass can be lighter

Only skip re-review if all of these hold:

- All findings were trivially mechanical (typo, comment wording, rename of a private symbol).
- No "Must Fix" findings existed.
- The diff vs. the previously-reviewed HEAD is purely additive and obviously safe (e.g. a CHANGELOG line, a version bump, a single `// TODO` comment).
- No rebase or amend occurred.

In that case, do a focused diff-of-the-diff check (just the new commits since the prior review) and note in the verdict that a light re-check was performed rather than a full re-review.

### How to re-review

Confirm CI is green on the current HEAD SHA (`gh pr view <NUMBER> --json statusCheckRollup,headRefOid`), then re-run Steps 1-6 on the new HEAD, reading the full diff, not only the fix commits. Re-triage against the whole PR diff; the tier may rise but never falls below the original. In the Verdict, say this is a re-review and list the prior findings it resolves. Repeat until no blocking finding is left standing on the current HEAD. Never give "Ready to Merge" on a review whose HEAD SHA differs from the PR's current HEAD.

Before you fix blocking findings and review again, unless the fix is small and local, ask someone who has not worked on the change (a fresh subagent will do) to look at all of it, not the latest diff, and answer: "Is this still a sensible size and design for the problem, or is there a simpler way?" The answer is advice. The author decides, and says why in a sentence or two on the PR.

A blocking finding may be answered without code: "too rare to be worth the code; it fails safely with a clear message". A reviewer who did not write the code reads the original finding and the code, not only the author's answer, and judges whether that is reasonable; if so, the finding no longer blocks. If they disagree, it still blocks: fix it rather than ask another reviewer. This is not allowed for anything that could lose data, weaken security (including a rare case someone could trigger on purpose) or falsely report success.

Post the outcome on the PR, whether the reviewer agreed or not: the finding, the answer, who judged it and why. If they agreed and nothing else blocks, post an updated Verdict for the same HEAD SHA that lists the finding as answered without code. Later reviews do not raise a cleared finding again unless the code it concerns has changed or they have new evidence.
