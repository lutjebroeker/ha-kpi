---
phase: 01-complete-workflow
plan: 01
subsystem: workflow
tags: [n8n, home-assistant, obsidian, markdown, cron, rest-api]

# Dependency graph
requires: []
provides:
  - Importable n8n workflow JSON (workflow.json) with Schedule Trigger and Code node
  - Nightly KPI sync from Obsidian scorecard to HA input_number helpers
  - All 8 KPI values: execution_this_week, execution_cumulative, g1/g2/g3 this_week and cumulative
affects: []

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Single Code node for all parsing and HTTP (avoids 8 separate HTTP Request nodes)"
    - "Environment variables for all secrets (HA_HOST, HA_TOKEN, VAULT_SCORECARD_PATH)"
    - "Promise.all for concurrent HA POST requests"

key-files:
  created:
    - workflow.json
  modified: []

key-decisions:
  - "Used single Code node with inline https.request instead of n8n HTTP Request nodes to keep workflow simple and avoid credential setup per call"
  - "Sorted rows by week descending to identify current week — handles non-sequential week entries"
  - "avg() rounds to 1 decimal place for clean HA sensor values"

patterns-established:
  - "workflow.json is the sole deliverable — no build step or package manager needed"
  - "All sensitive config via process.env — zero hardcoded values in workflow.json"

requirements-completed: [SCHED-01, FILE-01, FILE-02, PARSE-01, PARSE-02, PARSE-03, PARSE-04, HA-01, HA-02, HA-03, HA-04, HA-05, HA-06, HA-07, HA-08, HA-09, IMPL-01, IMPL-02]

# Metrics
duration: 1min
completed: 2026-03-01
---

# Phase 1 Plan 01: Complete Workflow Summary

**Importable n8n workflow with nightly 20:30 cron trigger, markdown scorecard parser, and HTTPS push of 8 KPI values to Home Assistant input_number helpers — all secrets via process.env**

## Performance

- **Duration:** 1 min
- **Started:** 2026-03-01T12:06:41Z
- **Completed:** 2026-03-01T12:07:44Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- workflow.json created as valid, importable n8n workflow with 2 nodes
- Schedule Trigger configured for 20:30 daily (cron: `30 20 * * *`)
- Code node reads Obsidian scorecard, parses markdown table, strips % and casts to numbers
- Identifies current week by sorting rows descending; computes cumulative averages across all rows
- POSTs all 8 input_number helper values to HA via HTTPS using environment variables for all secrets
- Returns structured execution log output with all 8 pushed values

## Task Commits

Each task was committed atomically:

1. **Task 1: Write workflow.json** - `3025cc2` (feat)

**Plan metadata:** (docs commit — see below)

## Files Created/Modified
- `workflow.json` - Complete n8n workflow with Schedule Trigger and Code node; reads Obsidian scorecard and pushes 8 KPI values to HA

## Decisions Made
- Used single Code node with `https.request` to post to all 8 HA helpers concurrently via `Promise.all` — avoids needing 8 HTTP Request nodes with separate credentials
- Sorted data rows by week number descending to robustly identify the current (latest) week
- Used `Math.round(...* 10) / 10` in `avg()` to produce 1-decimal-place values suitable for HA sensors

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

Before importing the workflow into n8n, configure these environment variables in n8n:

- `VAULT_SCORECARD_PATH` — absolute path to the Obsidian scorecard markdown file
- `HA_HOST` — Home Assistant hostname or IP (without http/https prefix)
- `HA_TOKEN` — Long-lived access token from HA user profile

The 8 `input_number` helpers must exist in Home Assistant before the first run:
- `input_number.execution_this_week`, `input_number.execution_cumulative`
- `input_number.g1_this_week`, `input_number.g1_cumulative`
- `input_number.g2_this_week`, `input_number.g2_cumulative`
- `input_number.g3_this_week`, `input_number.g3_cumulative`

## Next Phase Readiness

- workflow.json is complete and importable — ready for use
- This is the sole deliverable of the project; no further phases planned

## Self-Check: PASSED

- workflow.json: FOUND
- 01-01-SUMMARY.md: FOUND
- Commit 3025cc2: FOUND

---
*Phase: 01-complete-workflow*
*Completed: 2026-03-01*
