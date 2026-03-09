# Proof Artifact Standard

## Purpose
Every deployment, hotfix, and audit must produce a proof artifact -- a Markdown file
recording what happened, what was verified, and the final verdict.

## Location
All proof files are stored on the VPS at:
```
/root/lucralab-projects/proofs/
```

## Naming Format
```
PROOF_<ACTION>_<UTCSTAMP>.md
```
Examples:
- `PROOF_AI_RECEPTIONIST_DEPLOY_20260309T120000Z.md`
- `PROOF_AI_SDR_HOTFIX_20260309T154500Z.md`
- `PROOF_DRIFT_AUDIT_20260315T090000Z.md`

## Required Fields

```markdown
# PROOF: <Action Description>

**Date:** YYYY-MM-DD
**Service:** <service name>
**Engineer:** <who performed the action>
**Status:** SUCCESS | FAILED | ROLLED BACK

## What Was Done
<1-3 sentences describing the action taken>

## Pre-Action State
- Commit SHA before: <sha>
- PM2 status before: <online/stopped/errored>
- Health before: <HTTP status>

## Changes Applied
<list of files changed, commits made, PRs merged>

## Staging Validation
- Staging port: <port>
- Port bound: YES/NO
- Health HTTP status: <200/500/etc>
- Error log excerpt: <any errors or "None">

## Production Verification
PORT CHECK:
  <output of ss -tlnp | grep <port>>

HEALTH CHECK (http://localhost:<port>/health):
  <full JSON response>

## Commit SHAs
- Before: <sha>
- After: <sha>

## Final Verdict
<DEPLOYED SUCCESSFULLY | ROLLED BACK | ACTION FAILED>
```

## Archiving
Proof files must never be deleted. They form the audit trail for all production changes.
Copy proof files to a local machine for off-VPS backup (scp to Downloads/).
