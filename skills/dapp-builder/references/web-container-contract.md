# The Web Container Contract — Your Webapp URL Is Stable

**The one thing to know: a Freenet webapp is upgraded *in place*. Shipping a new
release does not move its URL.** Your UI is the container contract's *state*, not
its code, so publishing v2 is a signed state update at the same address users
already bookmarked.

This is the single most commonly missed fact about publishing on Freenet, and
missing it is expensive: developers who assume the URL rotates go and build a
redirect/pointer contract to paper over a problem that does not exist. If you are
about to write one, read this page first.

**One planned exception:** a single future move to post-quantum keys will change every
webapp's URL. See "The planned move to post-quantum keys" below.

## Why the URL doesn't move

A contract key is `BLAKE3(BLAKE3(wasm) || params)`. For a web container:

| Input | What it is | Changes when you ship a new UI? |
|---|---|---|
| `wasm` | The **generic web container contract** — the same pre-built artifact for every site | **No** |
| `params` | Exactly 32 bytes: your Ed25519 **publisher verifying key** | **No** |
| `state` | `[meta_len u64 BE][metadata CBOR][web_len u64 BE][webapp.tar.xz]` — **your entire UI** | Yes, every release |

Both key inputs are fixed, so the key is fixed. The UI lives entirely in the
third row, which is not an input to the key at all. Rebuilding your UI cannot
move your URL, because your UI was never part of your address.

The metadata is `{ version: u32, signature: [u8; 64] }`, and the signature covers
`version.to_be_bytes() || webapp_tar_xz_bytes` — the raw archive, not the packed
state.

**Authorization is split across two entry points, and this matters if you ever
write your own container.** The Ed25519 signature is verified in
**`validate_state`**, against the publisher key in `params`. Version monotonicity
(strictly greater than the stored version) is enforced in **`update_state`**,
which does *not* look at signatures at all. Neither is self-securing; the pair is
sound only because the node runs `validate_state` on the update path too. If you
fork a container contract, do not assume `update_state` is guarding anything.

Net effect: whoever holds the signing key can replace the site's content at the same
address, release after release.

River is the standing proof. Its UI has lived at
`raAqMhMG7KUpXBU2SxgCQ3Vh4PYjttxdSWd9ftV7RLv` across many dozens of releases,
publishing each one with the *same* committed `web_container_contract.wasm` and
the *same* committed `webapp.parameters`.

## Publishing: use `fdev website`

freenet-core ships a generic website contract and a CLI for it. You do **not**
need to write a container contract, a signing tool, or a build pipeline. The
commands below match current `fdev`:

```bash
# Once, ever. Generates an Ed25519 keypair, saves it under your platform config
# dir, and prints the contract key/URL it will publish to.
#   Linux: ~/.config/freenet/website-keys/<name>.toml
#   macOS: ~/Library/Application Support/freenet/website-keys/<name>.toml
fdev website init my-app

# fdev writes that file with default permissions. Tighten it yourself.
chmod 600 ~/.config/freenet/website-keys/my-app.toml

# v1.
fdev website publish ./dist/ --key my-app

# v2, v3, v50 — same command shape, SAME URL. No redirect, no pointer, no
# bookmark churn. `update` calls the same code path as `publish`; the only
# difference is that the new state carries a higher version.
fdev website update ./dist/ --key my-app

# Your keys and the contract key each one owns. Caveat if you pin the container
# WASM with --contract-wasm: `list` ignores the pin. See below.
fdev website list
```

The directory must contain an `index.html`. `fdev` tars it, xz-compresses it,
signs `version || archive_bytes`, and sends a **`ContractRequest::Put`** — for
updates too. A `ContractRequest::Update` does exist in the client API; `fdev
website` simply doesn't use it, and lets the node merge instead. On a re-PUT the
node runs **both** `update_state` (merge, which enforces the version bump) and
`validate_state` (which enforces the signature).

## Versioning

The version is a **`u32`**, signed as 4 big-endian bytes. `update_state` requires
each new version to be **strictly greater** than the stored one (`<=` is
rejected); `validate_state` additionally rejects `0`, so versions are 1-based.
Gaps are fine — only strict monotonicity is enforced.

`fdev website` derives the version from unix seconds and takes no version
argument, which is fine for ordinary use. Two failure modes matter for a
hand-rolled signer, both seen on River's and freenet/mail's own pipelines rather
than on `fdev website`:

- **Same-granularity ties.** A scheme of `unix_seconds / 60` gives two publishes
  in one minute the same version. The publisher's own node accepts and serves the
  new build, but subscribed peers reject the broadcast with "must be higher than
  current version" and keep serving the old one, so it looks published to you and
  stale to everyone else. `fdev` moved to second granularity because of this
  (freenet-core#4064).
- **A version from the future.** If the on-network version ends up far above what
  your scheme generates (clock skew or a hand-bump), every publish is rejected
  until your counter catches up. Recovery is manual: seed a committed counter
  above the stuck value. Nobody waits this out.

**Do not switch schemes casually, and never switch downward.** This is the one
mistake on this page that permanently bricks a live site:

> `fdev website` versions are unix **seconds** (about 1.8e9). A fresh
> counter seeded at `1`, or at a River-style value (~3.0e7), is
> **far below** the stored version, so `update_state` rejects it and every
> subsequent publish, forever. There is no recovery: you cannot lower the stored
> version, and the address is derived from your key, so the site is frozen.

If you do need your own scheme — publishing from CI, from more than one machine,
or more than once a second — then:

1. **Read the current on-network version first** and seed your counter strictly
   above it. River's Makefile hard-errors rather than let you skip this step; its
   own counter is small only because that pipeline predates the seconds scheme.
2. **Never mix the two schemes in either direction** on one contract.
3. Understand that `fdev website publish|update` accept **no version flag**
   (`generate_version()` is unconditional), so this means **leaving `fdev
   website` and signing yourself** — River's route, via its own
   `web-container-tool sign --version` fed from a committed
   `contract-version.txt`, which `build-system.md` documents as the legacy path.

Keep any hand-rolled counter well under 2^32. Unix-seconds versions themselves
overflow `u32` in 2106.

## What *does* move the URL (and how to not let it)

Only two things, neither of which is a UI release (the planned post-quantum move below
changes both at once):

1. **The container WASM changes.** A newer `fdev` may embed a newer
   `website_contract.wasm`, which re-keys. `--contract-wasm <path>` lets you keep
   publishing against the exact container artifact your site was created with.

   **This is a genuine trade-off, not a free win.** Pinning keeps your
   address from moving by accident and costs you a frozen third-party contract implementation: the
   upstream container has already changed several times, and a pinned copy can
   never receive fixes to `validate_state` / `update_state` / `summarize_state` /
   `get_state_delta` — including the summary/delta path that governs how your
   updates propagate and heal. A pinned copy would also be stranded outright if
   the runtime ever retires that contract API version. Decide deliberately: pin
   if a stable URL is the higher value (a published site with real users),
   float if you would rather track upstream (early development, no audience yet).

   If you pin, two practicalities the CLI does not help with:

   - **Do not rebuild the container from source to get the file.** A WASM
     rebuild is byte-identical only under a fully reproducible setup, so it
     usually yields different bytes, a different key, and a silent publish to a
     brand-new URL while you believe you pinned the old one. The WASM is `include_bytes!`-embedded in `fdev` with no export
     subcommand, so the only correct source is
     `crates/fdev/resources/website_contract.wasm` from the freenet-core repo **at
     the tag matching your `fdev --version`**. Copy it out on day one; if you
     upgrade `fdev` before extracting it, there is no documented way to recover
     the original artifact.
   - **`fdev website list` and `init` ignore your pin.** Both always derive the
     key from fdev's built-in WASM. They are correct when you first run them, and
     start printing a *different* key for the same key file after an fdev
     upgrade. Record your contract ID at first publish and trust that, not
     `list`.
2. **The publisher key changes.** Your key *is* half your address. Rotating it is
   a new site, not an upgrade.

**Losing the signing key is unrecoverable.** `params` holds only the public half,
so with the private half gone no future state can ever verify: the site is frozen
at its last published version, permanently, with no way to migrate it, and no
facade or redirect can rescue it either (that indirection needs its *own* live
key to flip).

Treat the key like a CA root, before your first publish:

- **Back it up in three independent places** — password manager, encrypted
  offline media, and a printed copy in physical storage. Not one, not two.
- **Decide custody up front if more than one person will publish.** A key that
  lives only on one laptop means one broken laptop ends the site.
- **Never commit it**, and `chmod 600` it — `fdev website init` writes it with
  default permissions, not 0600. Add a pre-commit check if the key ever lives
  near a repo path.
- **Know where it actually is on your platform.** The path follows the OS config
  dir, so on macOS it is `~/Library/Application Support/freenet/website-keys/`,
  not `~/.config`. Backing up the wrong path is indistinguishable from having a
  backup until the day you need it.

## The planned move to post-quantum keys

The container trusts one Ed25519 key, and that key is half of the address. Anyone who could
forge Ed25519 signatures could replace your UI for every user, and the replacement could then
talk to your app's delegate. `cryptography.md` explains why Ed25519 alone is no longer enough.
The container cannot check a second signature, so the fix is a new shared container with a
hybrid key, and **every existing webapp's URL will change once when it moves**. The design is in
freenet-core#6568 and the order of work in freenet-core#6561. There is no date yet.

Until it ships:

- **Keep publishing with `fdev website`.** The shared replacement is meant to cover its sites too.
- **Do not build your own container, redirect or facade for this move.** Each one is another
  contract to migrate, and no redirect from an old container has been tested yet, so do not tell
  users that old links will forward.
- **Keep the old key safe.** You will need it to vouch for the new address.
- **Keep a list of every place that holds your URL or contract id:** docs, share links, DNS records,
  directories, other apps. Do not put it in contract parameters.
- **Plan for your delegate to accept a second web app id.** Delegates usually separate secrets by the
  calling web app's contract id (`delegate-patterns.md`), so a UI at a new address sees an empty
  store until the delegate also accepts the new id and gives it the secrets stored under the old one.
  Allow that exact id once it is known, never any caller. Ship that delegate, and let it copy the
  secrets, while users still open the old address. Drop the old id once they have moved, because a
  forged UI at the old address could still use it. Each of these changes re-keys the delegate, so carry its secrets forward
  (`delegate-migration.md`).

## Rehearse before your first production publish

The publish is signed and permanent, so do a dry run against a **local node**
first (`fdev` defaults to `127.0.0.1:7509`). Publish the site under a
throwaway key, load it in a browser through the gateway, then do a second
publish to confirm the update path works and lands at the same URL. Only then
run `fdev website init` for the key you intend to keep.

This catches the two mistakes that are expensive later: a broken or empty
archive (missing `index.html`, wrong build output directory), and a version
scheme that can't produce a strictly greater number on the second publish. See
`production-smoke-testing.md` for verifying a published site actually mounts.

## Size budget

The node enforces a hard `MAX_STATE_SIZE` of **50 MiB** on total state;
`fdev website publish` pre-flights it. Design against 50 MiB and ignore the
larger `MAX_WEB_SIZE` (100 MiB) in the container contract, which can never bind.
Treat 50 MiB as a wall, not a target: the whole state transfers before the page
renders, so a fat bundle is felt as load latency by every visitor. Serve large
media from their own contracts; see "Split a large or frequently updated site"
below.

## Split a large or frequently updated site

**Every publish costs the whole site.** The container has no partial update:
`get_state_delta` returns the entire state whenever the version is newer. A
one-line fix in a 30 MB site therefore sends 30 MB to every peer hosting it,
including peers where nobody has opened it, each time you publish. Size times
publish rate times hosts is the bandwidth your site costs the network, and the
peers paying for it are other people's machines.

**Never store frequently changing live data inside a web container.** Keep the
web container strictly for static UI code and assets, and put live data
(dashboards, feeds, indexes, metrics) in separate compact data contracts with
real deltas. Repeatedly republishing a multi-MB web container will exhaust
peers' per-contract outbound bandwidth budgets (since node v0.2.171,
freenet-core#5057), causing nodes to pace and coalesce broadcasts so updates
propagate slowly (see `contract-patterns.md` → "Outbound Bandwidth Budgets and
Throttling").

So keep the site small and keep what changes apart from what doesn't.

1. **Find what is big and stable.** List the build output by size. The usual
   suspects are WASM runtimes, ML models, fonts and media. If most of the bytes
   do not change between releases, they do not belong in the contract you update
   most often.
2. **Move them into a second site with its own key.** It is an ordinary web
   container, and you update it only when those files change. `publish` requires
   an `index.html` in the directory, so add a stub one to an assets-only folder:

   ```bash
   fdev website init myapp-assets     # prints the contract key
   fdev website publish ./assets-dist --key myapp-assets
   fdev website update ./assets-dist --key myapp-assets   # later versions
   ```

   The 50 MiB limit applies to each site separately, and to the compressed
   archive, not the raw files. WASM usually compresses well, so a file over the
   limit may still fit. If the assets do not fit, use more than one assets site.

3. **Load them by path from the main site.** The contract key stays the same
   across versions (see "What *does* move the URL" for the exceptions), so the
   main site can hold it as a constant:

   ```js
   const ASSETS = "/v1/contract/web/<assets-contract-key>";
   const bytes = await (await fetch(`${ASSETS}/model.bin`)).arrayBuffer();
   const wasm = await (await fetch(`${ASSETS}/engine.wasm`)).arrayBuffer();
   const module = await WebAssembly.compile(wasm);
   ```

   Use a path starting with `/`, not a full `http://127.0.0.1:7509/...` URL, so
   the site also works on hosted nodes and other ports. **Fetch named files only:**
   the sandbox can read another contract's files, but a `fetch` of the bare
   contract URL fails with a CORS error, because that URL is its outer shell page.
   Fetch binary files such as WASM and models rather than `.js`, which the node
   rewrites as text when it serves it, so the bytes are not identical.

   Record the assets key when you first publish, and pin the container WASM for
   this site too (see "What *does* move the URL"). A re-key would otherwise leave
   the main site asking for a contract that no longer gets updates.

4. **Plan for the assets arriving late or not at all.** They are a separate
   download, so load them when first needed, show progress, and keep the rest of
   the app usable while they load. This also gives you a faster first page.
   **Always retry:** on a node that does not hold the assets contract yet, the
   first request can fail with a 404 or 503 while the contract is fetched, and
   the node may keep refusing for a short while afterwards.
5. **Put content hashes in the asset filenames** if you ever replace a file, so
   the main site asks for exactly the version it was built against. Publish the
   assets site first and the main site second, and keep the old filenames in the
   new assets version until no published main site uses them. The two contracts
   spread independently, so a peer can briefly see the new main site before the
   new assets, which is another reason for the retry above.
6. **Publish in batches.** Group changes into a release instead of publishing
   every commit. A development build can run on a local node, and that costs the
   network nothing.

For content users create, such as images in posts, use a contract per item keyed
by the hash of its bytes, read over the WebSocket API. It never needs updating,
so it never needs resending.

This is not the redirect contract described below: each site keeps its own stable
URL, and the second one only holds files.

## Do not build a redirect contract

A pointer, redirect or facade contract for "my URL changes every release" buys
nothing and costs a second contract, a second signing key, a loader page and a
navigation hop. The one narrow case for indirection is moving an existing
audience to a **different contract**: a container-WASM migration you cannot
avoid with `--contract-wasm`, or a publisher-key rotation. That is a rare,
deliberate event; see `facade-pattern.md`. The planned post-quantum move above is
not a reason to build one now.

## This does not make your *data* contracts stable

Container stability is about your **UI's address**. Your app's data contracts are
separate, and a change to *their* WASM does re-key them — that is what
`upgrade-and-migration.md` is about. The two are independent:

- New UI, unchanged data contracts → in-place update, nothing else to do.
- Data contract WASM changes → register the outgoing code hash and let clients
  migrate state forward, per `upgrade-and-migration.md`. Your webapp URL is
  unaffected either way.

## Cross-references

- `facade-pattern.md` — the narrow "move to a different contract" case.
- `build-system.md` — packaging the archive, signing, and keeping the container
  WASM byte-stable.
- `upgrade-and-migration.md` — the separate problem of migrating *data contract*
  state across a re-key.
- `production-smoke-testing.md` — verifying a published site actually mounts.
