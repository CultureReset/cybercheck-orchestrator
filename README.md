# cybercheck-orchestrator

The Ghost platform kernel, rebuilt from PDF printouts. It is an Express and Postgres service with modules for workspaces, policy, approvals, providers, signed packages, receipts and an Android driver, served per business under `/api/b/:slug`.

The working source survived only as printouts and four SQL files; this repo turns them back into code. **Read `RECOVERY.md` first:** it lists what was copied exactly, what was repaired from the PDF text, and how each repair was checked. Every recovered `.js` file parses and the SQL migrations are byte-identical to the originals. A design record, not a running service.

## How it works

- **The kernel** (`src/kernel/`) holds no business features: workspaces, the policy engine, the approval ledger, signed package install, the provider registry, the event bus, the executor and the router.
- **Everything else is a removable package** in `modules/`. Apps have their own data and dashboard; channel apps are real Android apps driven through `src/drivers/android.js`.
- **The database:** without `DATABASE_URL` it runs on an in-memory Postgres (pg-mem); with it, on real Postgres. The schema is in `db/001`–`004`.

## Run it

```bash
npm install
npm run verify        # proves the safety loop runs
npm run demo          # also demo:device, demo:modular, demo:surfaces
npm start
```

Sample output of each demo is in `docs/demos/`. `docs/STATUS.md` and `docs/ghost-modular-build-plan.md` describe the plan. The default branch is `claude/admin-dashboard-repos-review-903d4i`.
