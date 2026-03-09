# LucraLab Drift Audit Policy

## Purpose
Drift occurs when production VPS files diverge from GitHub `main`. This policy defines
weekly verification steps to detect and resolve drift before it causes incidents.

## Frequency
- **Weekly**: Full drift audit on all production services
- **After every hotfix**: Targeted audit on affected service
- **Before major deployments**: Confirm clean baseline

## Audit Steps

### 1. Repo HEAD vs origin/main
```bash
cd /root/lucralab-projects/<service>
git fetch origin
git log --oneline HEAD..origin/main  # commits in GitHub not in local
git log --oneline origin/main..HEAD  # commits in local not in GitHub (DRIFT WARNING)
```
If local has commits not in origin/main, those must be committed/pushed or discarded.

### 2. PM2 Entrypoint Verification
```bash
pm2 show <process-name> | grep 'script path'
```
The script path must match the entrypoint declared in `docs/OPERATIONS.md`.

Verify the file exists and has not been replaced:
```bash
node --check <entrypoint-file>
```

### 3. Untracked File Check
```bash
cd /root/lucralab-projects/<service>
git status --short
```
Any untracked or modified files in the service directory should be reviewed.
If they represent production-only additions, they must be committed.

### 4. Dependency Check
```bash
cd /root/lucralab-projects/<service>
node -e "const pkg = require('./package.json'); console.log(Object.keys(pkg.dependencies).length, 'deps')"
npm ls --depth=0 2>&1 | grep -i 'missing' || echo 'No missing deps'
```

### 5. Health Endpoint Check
```bash
curl -s http://localhost:<port>/health | python3 -m json.tool
```
Expected: `{"status":"healthy"}` with database and services sections.

## Drift Resolution
If drift is detected:
1. Identify the drifted files
2. Commit them to a branch named `drift-fix/<service>-<date>`
3. PR -> merge -> redeploy following deployment policy
