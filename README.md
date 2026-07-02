# Incident Response Tooling

Automation and templates for production incident response.

## Contents

```
templates/
  severity-matrix.md
  status-update.md
  postmortem.md
scripts/
  incident-timeline.sh    # Append timestamped events to timeline file
  slack-status.sh         # Format status block for Slack (placeholder)
docs/
  severity-definitions.md
  on-call-expectations.md
```

## Severity matrix

| Level | Impact | Response |
|-------|--------|----------|
| SEV1 | Customer-facing outage or data risk | Immediate, all-hands until stable |
| SEV2 | Major degradation, workaround exists | On-call + platform, hourly updates |
| SEV3 | Minor impact, limited scope | Next business day fix |
| SEV4 | Cosmetic / internal only | Backlog |

## Philosophy

Tooling supports humans under pressure. It does not replace an incident commander.

## Status

Scaffold in progress.
