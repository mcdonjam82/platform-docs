# LucraLab Platform Docs

Operations standards and runbooks for all LucraLab production services.

## Contents

### Standards
- [`standards/deployment-policy.md`](standards/deployment-policy.md) -- Deployment process, staging requirements, dependency rules
- [`standards/hotfix-policy.md`](standards/hotfix-policy.md) -- Emergency hotfix workflow and forbidden actions
- [`standards/drift-audit-policy.md`](standards/drift-audit-policy.md) -- Weekly drift detection and resolution

### Runbooks
- [`runbooks/proof-artifact-standard.md`](runbooks/proof-artifact-standard.md) -- Proof artifact format for all deployments and audits

## Services
- [AI Receptionist](https://github.com/mcdonjam82/lucralab-ai-receptionist) -- Port 3000, PM2: lucralab-ai-receptionist
- [AI SDR](https://github.com/mcdonjam82/lucralab-ai-sdr-platform) -- Port 3001, PM2: ai-sdr-backend
