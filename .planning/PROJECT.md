# HA KPI Sync

## What This Is

An n8n workflow that reads weekly KPI scores from an Obsidian markdown scorecard and pushes them to Home Assistant input_number helpers via the REST API. Runs nightly at 20:30 so the HA dashboard always reflects current 12-week-year progress.

## Core Value

KPI scores from the Obsidian scorecard are always visible in Home Assistant — without manual data entry.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Read the weekly scorecard markdown file from the Obsidian vault
- [ ] Parse the markdown table to extract the latest week's scores (Execution, G1, G2, G3)
- [ ] Calculate cumulative averages across all weeks in the table
- [ ] Push 8 values to HA input_number helpers via REST API
- [ ] Schedule the workflow to run nightly at 20:30
- [ ] Validate file path exists before parsing; throw descriptive error if missing
- [ ] Log all pushed values to n8n execution output for debugging
- [ ] Use a single Code node for parsing + HTTP calls (no 8 separate HTTP Request nodes)

### Out of Scope

- Writing back to the markdown file — HA is read-only consumer
- Parsing historical archives or multiple scorecard files
- HA automations/alerts based on thresholds — just get the data in, use it later
- Mobile notifications — out of scope for v1

## Context

- n8n runs on Proxmox (Docker container)
- Obsidian vault is accessible from n8n (path to be configured as n8n env var or credential)
- Home Assistant runs at a local IP on port 8123
- Authentication via HA long-lived access token (stored in n8n credential, not hardcoded)
- Scorecard table format: `| Week | Execution | G1 Score | G2 Score | G3 Score | Notes |`
- Percentages stored as `"86%"` strings — strip `%` and cast to number before pushing to HA
- G1/G2/G3 map to fixed HA helpers: `input_number.g1_this_week`, etc.

## Constraints

- **Tech stack**: n8n workflow (JSON) — no external packages, no build step
- **Single Code node**: All parsing and HTTP calls in one node to keep the workflow maintainable
- **Secrets**: HA IP, token, and vault path must never be hardcoded in workflow JSON

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Single Code node for parsing + HTTP | Avoids proliferation of 8 HTTP Request nodes; easier to maintain | — Pending |
| input_number helpers as HA target | Simplest HA entity type; works with Lovelace dashboards out of the box | — Pending |
| Nightly schedule (not on file change) | Avoids filesystem watching complexity; 20:30 aligns with end-of-day review | — Pending |

---
*Last updated: 2026-03-01 after initialization*
