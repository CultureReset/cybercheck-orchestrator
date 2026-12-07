# cybercheck-orchestrator

**What it is:** the "Ghost platform" kernel (npm package name `ghost-platform`), rebuilt from PDF printouts. It is a Node/Express service on Postgres (or in-memory pg-mem) with:
- multi-tenant workspaces and grant-based permissions
- an approval ledger and a hash-chained receipt ledger
- signed package installs and a provider registry
- an Android device driver
- per-business APIs under `/api/b/:slug`

**What it does now:** `npm run verify` and `npm test` run the kernel safety loop: policy gate, approval, execute, verify, receipt. Since 2026-11-29, any capability whose disposition is "ask" can run only with a single-use, action-bound, Ed25519-signed grant from the NODE approval gateway (:7795).

**Status:** partial. The kernel works. `npm start` and the four demos do not run, because the demo scripts and 12 of the 14 packages are missing (see `RECOVERY.md`). The default branch is `claude/admin-dashboard-repos-review-903d4i`.

## Where it fits

This is an early design of the A NEXT GENT "kernel": canonical business facts, policy tiers, approvals and receipts, and channel apps driven on an Android phone with read-back verification. It is wired to the live NODE **approval-gateway** (127.0.0.1:7795). The `ask` disposition files `POST /v1/approvals` and then redeems the grant through `POST /v1/grants/consume`, the same single-use, action-bound grant model the box uses for SMS YES/PIN/passkey approvals.

It is not the current box runtime. Paperclip, ang-agent and the other node-* services carry that. Treat this repo as the reference kernel and design record.

## How it works

1. **Boot.** `src/platform.js` calls `boot()`, which runs `db.connect()`. `src/db.js` (reconstructed) applies `db/001`–`005` in filename order. It uses real Postgres if `DATABASE_URL` is set, and pg-mem with a hand-registered `gen_random_uuid()` otherwise. `boot()` then loads packages from `modules/` (`registry.js`), registers their capabilities (`policy.js`) and binds provider slots (`providers.js`).
2. **Context.** `src/http/server.js` uses `withContext` to build `ctx` from the `x-person-id` header and the `:slug` route parameter (or the `x-business` header). Identity is stubbed on purpose.
3. **The action loop** (`src/kernel/executor.js`):
   1. `request()` resolves the disposition (`auto`, `ask` or `never`) from grants (`policy.js`) and inserts an `execution`.
   2. On `ask`, it calls `node-approvals.ask()`, which files a gateway request with idempotency key `cybercheck:<execution id>`. It then parks the execution in `approval` (`node_request_id`) and emits `approval.requested`.
   3. `decide()` (approve) calls `node-approvals.requireGrant(grantId, actionFor(execution))`. That redeems the grant at the gateway and checks four things: the Ed25519 signature against the gateway public key, that `action_hash` equals sha256 of the canonical JSON of the action, that the grant is consumed, and that it has not expired. Any failure (including gateway down) means refused, so it fails closed.
   4. `run()` executes the capability, calls its verifier to re-read the fact (`verified` / `unknown`), and writes a hash-chained receipt (`ledger.js`, `verifyChain`).
4. **Canonical data and channels.**
   - `canonical.js` holds business facts, hours, observations, a 9-tier authority rank and `drift()`.
   - `fanout.js` and `channels.js` push facts to channel apps and record `channel_sync_state`.
   - `workspace.js` and `drivers/android.js` provide device sessions, app installs and screenshots. On this branch the driver is a **Simulator**; the real ADB driver is on the `claude/android-device-control-*` branches.
5. **Other kernel parts:**
   - `automation.js`: shared automations and a marketplace.
   - `mcp.js`: public and private MCP surfaces with access tokens.
   - `links.js`: link-in-bio and embed HTML renderers.
   - `directory.js`, `projection.js`: public profile and directory.
   - `providers.js`, `router.js`: model and provider slots and routing decisions.
   - `harness.js`, `builder.js`: build plans with approve/reject.
   - `importer.js`: repo import jobs.
   - `installer.js`, `signing.js`: package installs with signatures (`PACKAGE_SIGNING_KEY`).
   - `gateway.js`, `events.js`: capability gateway and outbox.

## What's inside

| Path | Contents |
|---|---|
| `src/platform.js` | `boot()`, `contextFor()`, `defaults()` (binds default providers). |
| `src/db.js` | Reconstructed DB layer: `q`, `one`, `j`, `connect` (Postgres or pg-mem). |
| `src/http/server.js` | Express app on `PORT` (default 3000). About 48 routes, in these groups: app store (`/api/packages`, `/api/capabilities`), per-business routes (`/api/b/:slug/...`), public pages (`/p/:slug`, `/l/:slug`, `/embed/:slug/:section`, `/public/:slug/availability/search`), MCP (`/mcp/:slug`, `/mcp/:slug/private`), and package signatures. Per-business routes cover installs, invoke, approvals, receipts, drift, workspaces, device apps, sessions and screen, sync, repairs, automations, tokens, intent, providers, think, routing, harness, build approve/reject, and import. |
| `src/kernel/` (24 files) | The kernel modules listed above, plus `node-approvals.js` (gateway client, added 2026-11-29). |
| `src/drivers/android.js` | Android device driver. A simulator here; the `adb` seam is marked "not written yet". |
| `modules/availability/` | The one surviving full package: `manifest.json` and `index.js`, with capabilities `availability.define`, `search`, `hold` and `release`. |
| `modules/business_profile/index.js` | Business profile package (references `business.set_fact`). `business.set_hours` and `business.set_temporary_closure` are defined in `src/kernel/canonical.js`. |
| `db/001_kernel.sql` … `004_marketplace.sql` | Schema of 44 tables, recovered byte-identical. Among them: person, business, membership, grant_row, package, install, capability, business_fact, regular_hours, observation, channel_sync_state, execution, approval, receipt, event_outbox, workspace, device_session, appmap, repair_item, listing, subscription, offer, provider_slot, provider_binding, routing_decision, import_job, package_signature, build_plan, harness_run, access_token and search_intent. |
| `db/005_node_approval.sql` | Adds `approval.node_request_id`. |
| `verify.mjs` | A 10-step kernel check (migrations, packages, capability run, receipt chain, policy refusal). |
| `test/node-approvals.test.mjs` | 6 `node:test` cases: park, refuse without grant, wrong action, forged signature, reject, YES grant runs once with a receipt. |
| `RECOVERY.md` | **Read first.** It explains what was recovered from the PDFs, the five character repairs, what is missing, and how `src/db.js` was reconstructed. |
| `docs/` | The original author's `README.md` and `STATUS.md` (claims not re-verified here), `ghost-modular-build-plan.md`, `02-foundation-build-guide.md`, `CORPUS-INDEX.md` (an index of an uploaded document corpus) and `demos/` (sample outputs of the missing demo scripts). |
| `package.json` | Scripts and dependencies: `express` ^5, `pg` ^8, `pg-mem` ^3. ESM. |

## Run / deploy

```bash
npm install
npm run verify      # kernel safety loop; all 10 steps print OK/expected
npm test            # node --test test/*.mjs
npm start           # node src/http/server.js on PORT (default 3000) — currently fails at defaults() (android_cloud package missing)
npm run demo        # also demo:device, demo:modular, demo:surfaces — scripts are not in the repo
```

**Verified here (2026-12-07):** `npm ci` took about 3 seconds. `npm test` passed 6 of 6. `node verify.mjs` printed all 10 steps, including `state=succeeded verification=verified`, `{"ok":true,"count":1}` and the expected refusal of `business.set_hours`.

**Config (env var names):**
- `PORT`
- `DATABASE_URL` (optional; pg-mem if unset)
- `CYBERCHECK_APPROVAL_GATEWAY` (gateway base URL, default `http://127.0.0.1:7795`; `off` disables it for offline development)
- `APPROVAL_PUBKEY` (path to the gateway's Ed25519 public key; it falls back to `/etc/node-approvals/grant-ed25519.pub` or `~/.config/node-approvals/grant-ed25519.pub`)
- `PACKAGE_SIGNING_KEY`

There is no Dockerfile, systemd unit or deploy config.

## Last month

- **2026-11-11** `ee7344f`: README added (docs).
- **2026-11-29** `b5daf4e`: **routed the kernel's `ask` through the NODE approval gateway, failing closed.**
  - New `src/kernel/node-approvals.js` and `db/005_node_approval.sql`.
  - `executor.js`: `request()` files a gateway request, and `decide()` requires a verified grant.
  - `server.js`: passes `grantId` through.
  - Adds the `npm test` script and 6 tests.
  - The same work sits on `node-approval-gateway-wiring` (2026-11-29, test-glob fix) and `sync/node-approval-gateway-wiring` (2026-10-26).

Other branches (not merged into the default):
- `docs/readme-accuracy-2026-11-02`
- `claude/android-device-control-arch-*` (real ADB device control, repair loop, Aug–Sep 2026)
- `claude/repo-architecture-review-4q452u` (real adb driver)
- `claude/linux-build-cleanup-dfpu0e` (`channel.explore`)
- `claude/new-session-kwipiw` (lets `defaults()` skip a missing package)
- `claude/review-codebase-zips-hck9hd` (voice provider)
- `claude/modular-web-app-store-32zh3e` (moves the app store out)
- `claude/repo-code-analysis-y4n1k7` (README)

## Gaps and risks

- **Missing code:** `demo*.js`, and 12 of 14 packages (`qr_menu`, `forms`, `crm`, `facebook`, `google_business`, `yelp`, `android_cloud`, `android_local_node`, `hosted_models`, `local_models`, `loop_harness`, `composer`). As a result `npm start` fails at `defaults()`. The fix on `claude/new-session-kwipiw` is not merged.
- **Work split across branches:** the real ADB driver and the repair loop exist only on unmerged `claude/*` branches. The default branch has the simulator.
- **Stub identity:** `withContext` trusts the `x-person-id` header. Do not expose the server.
- **Naming mismatch** (from `RECOVERY.md`): singular tables and `/api/b/:slug` here, versus plural names and `/v1/businesses/{id}` in the 66-screen contract map.
- **Unverified docs:** the claims in `docs/STATUS.md` ("BUILT", 3,557 lines, 39 files) describe the original tree, not this recovery.
- **Overlap:** there is design overlap with the live approval-gateway, node-door and Paperclip services. This kernel must not become a second place where approvals are decided. The current wiring delegates to the gateway, and that delegation should stay.
- No secrets committed. `.gitignore` excludes `.env`.
