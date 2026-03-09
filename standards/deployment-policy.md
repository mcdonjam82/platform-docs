# LucraLab Deployment Policy

## Canonical Source of Truth
`main` branch on GitHub is the single source of truth for all LucraLab services.
Any code running in production that is not in `main` is considered **drift** and must be resolved.

## Pre-Deployment Requirements
1. All changes must be committed to a branch and reviewed before merge to `main`
2. All runtime dependencies must be declared in `package.json` -- no implicit transitive dependencies
3. A rollback anchor (known-good commit SHA) must be recorded before deployment
4. `npm install` must succeed cleanly after any `package.json` change

## Staging Before Production
Every deployment must pass a staging validation:
- Run the service on an isolated port (e.g., 13999, 14001) in a temp directory
- Confirm the health endpoint returns HTTP 200
- Confirm the correct port binds
- Confirm no MODULE_NOT_FOUND errors in startup logs
- Staging must pass before any PM2 restart on production

## Deployment Procedure
1. Merge branch to `main`
2. Push `main` to GitHub
3. SSH to VPS, `cd` to repo, `git pull origin main`
4. `npm install` (always run after pull)
5. `pm2 restart <process-name>` (or stop/delete/start if entrypoint changed)
6. Wait 10-15 seconds for startup
7. Confirm health endpoint returns 200
8. Record proof artifact in `/root/lucralab-projects/proofs/`

## Dependency Declaration Rule
All packages `require()`d by production code must be listed in `package.json` under `dependencies`.
Do not rely on packages that are only reachable via `devDependencies` or transitive hoisting.

## Rollback Anchor
Before deploying, record the current commit SHA:
```bash
git rev-parse HEAD  # save this before deploying
```
If deployment fails, use the rollback procedure in each service's `docs/ROLLBACK.md`.
