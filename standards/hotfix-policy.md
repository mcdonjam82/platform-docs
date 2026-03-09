# LucraLab Hotfix Policy

## Emergency Server Edits
In a production emergency, direct edits to VPS files are permitted under these conditions:
1. The edit must be the minimum change needed to restore service
2. The same edit must be committed to GitHub **within the same day**
3. A PR must be opened documenting what was changed, why, and what the long-term fix is

## Hotfix Workflow
```
Emergency occurs
  -> Direct VPS edit to restore service
  -> Verify service health
  -> IMMEDIATELY: git add + git commit on VPS repo
  -> git push to origin (non-main branch)
  -> Open PR: title "hotfix: <description>"
  -> PR body must include:
      - What broke
      - What was changed
      - Why it was an emergency
      - Long-term fix plan
  -> Merge PR same day
```

## Forbidden Hotfix Actions
- Editing `.env` files in another service's directory to solve a problem in your service
- Hardcoding absolute paths to another service's configuration
- Commenting out authentication or security middleware
- Disabling TCPA compliance checks

## Post-Hotfix Audit
After any hotfix, run the drift audit procedure (see `drift-audit-policy.md`) to confirm
no other inconsistencies were introduced.
