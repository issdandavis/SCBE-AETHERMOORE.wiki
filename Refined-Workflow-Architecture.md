# Refined Workflow Architecture

## Overview

SCBE-Aethermoore uses a multi-platform automated workflow system connecting GitHub, HuggingFace, Zapier, Notion, and cloud services for redundancy, automation, and continuous delivery.

## Workflow Diagram

```
GitHub (Primary Source)
  |
  +--[push to main]--> GitHub Actions: HF Sync Workflow
  |                      |
  |                      +---> HuggingFace DC1 (spiralverse-ai-federated-v1)
  |                      +---> HuggingFace DC2 (phdm-21d-embedding)
  |                      +---> HuggingFace DC3 (scbe-aethermoore-datasets)
  |
  +--[commit]--> Zapier: ChatGPT Analysis + Email Notification
  |
  +--[daily cron]--> GitHub Actions: Kiro Workflow Architect
  |                    |
  |                    +---> Code Review Bot
  |                    +---> Test Generator
  |                    +---> Documentation Writer
  |                    +---> Bug Fixer
  |
  +--[CI]--> Layer 11 Coherence Gate (validation)
```

## Data Centers (Fallback Architecture)

| Priority | Location | Type | Auto-Sync |
|---|---|---|---|
| 1 (Primary) | GitHub | Source Code | N/A |
| 2 | HuggingFace DC1 | Model + Code | Daily + On Push |
| 3 | HuggingFace DC2 | Model Backup | Daily + On Push |
| 4 | HuggingFace DC3 | Dataset Backup | Daily + On Push |
| 5 | npm Registry | Package | On Release |

## Automation Pipelines

### 1. GitHub -> HuggingFace Sync
- **Trigger**: Push to main, daily at 6AM UTC, manual dispatch
- **Workflow**: `.github/workflows/huggingface-sync.yml`
- **Actions**: Upload src/, docs/, README.md to 3 HF repos
- **Health Check**: Verifies all repos accessible after sync

### 2. Zapier Commit Notification
- **Trigger**: New GitHub commit
- **Flow**: Commit -> ChatGPT summary -> Email notification
- **Status**: Published and active

### 3. Kiro AI Agent Runner
- **Trigger**: Daily cron schedule
- **Agents**: code-reviewer, test-generator, documentation-writer
- **Status**: Active (maintenance passing, agent runner needs API key)

### 4. CI/CD Pipeline
- **Tests**: Node.js test suite, lint, security audit
- **Validation**: Layer 11 Coherence Gate (phi-based thresholds)
- **Labels**: Auto-assigned (ci, kubernetes, size/*)

## Platform Registry

| Platform | Purpose | URL |
|---|---|---|
| GitHub | Source code, CI/CD, Wiki | github.com/issdandavis/SCBE-AETHERMOORE |
| HuggingFace | Model hosting, datasets | huggingface.co/issdandavis |
| Zapier | Workflow automation | zapier.com |
| Notion | Documentation, templates | notion.so/aethermoorgames |
| npm | Package distribution | npmjs.com/package/scbe-aethermoore |
| Substack | Articles, updates | issacdavis.substack.com |
| Gumroad | Product sales | aetherdavis.gumroad.com |
| Google Docs | Patent docs, env vars | docs.google.com |
| ORCID | Research profile | orcid.org |
| USPTO | Patent filing | uspto.gov |

## Secret Management

Required GitHub Secrets for full automation:
- `HF_TOKEN` - HuggingFace API token (for sync workflow)
- `OPENAI_API_KEY` - For Kiro AI agent runner
- `NPM_TOKEN` - For npm publishing

## Next Steps

- [ ] Add HF_TOKEN to GitHub Secrets for auto-sync
- [ ] Configure AWS/GCP as additional fallback tiers
- [ ] Set up Proton Drive integration for document backup
- [ ] Create monitoring dashboard for all datacenters

---
*Last updated: 2026-02-15 | Patent: #63/961,403*