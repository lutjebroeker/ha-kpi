# Requirements: HA KPI Sync

**Defined:** 2026-03-01
**Core Value:** KPI scores from the Obsidian scorecard are always visible in Home Assistant — without manual data entry.

## v1 Requirements

### Scheduling

- [x] **SCHED-01**: Workflow runs automatically every evening at 20:30

### File Reading

- [x] **FILE-01**: Workflow reads the Obsidian scorecard markdown file from a configurable path
- [x] **FILE-02**: Workflow validates the file path exists before attempting to parse; throws a descriptive error if missing

### Parsing

- [x] **PARSE-01**: Workflow parses the markdown table and extracts all rows
- [x] **PARSE-02**: Workflow identifies the latest row (highest week number = current week)
- [x] **PARSE-03**: Percentage strings (e.g. "86%") are stripped of "%" and cast to numeric values
- [x] **PARSE-04**: Workflow calculates cumulative average for each score column across all rows

### HA Integration

- [x] **HA-01**: Workflow pushes `execution_this_week` to `input_number.execution_this_week`
- [x] **HA-02**: Workflow pushes `execution_cumulative` to `input_number.execution_cumulative`
- [x] **HA-03**: Workflow pushes `g1_this_week` to `input_number.g1_this_week`
- [x] **HA-04**: Workflow pushes `g2_this_week` to `input_number.g2_this_week`
- [x] **HA-05**: Workflow pushes `g3_this_week` to `input_number.g3_this_week`
- [x] **HA-06**: Workflow pushes `g1_cumulative` to `input_number.g1_cumulative`
- [x] **HA-07**: Workflow pushes `g2_cumulative` to `input_number.g2_cumulative`
- [x] **HA-08**: Workflow pushes `g3_cumulative` to `input_number.g3_cumulative`
- [x] **HA-09**: HA IP and long-lived token are stored in n8n credentials/env vars — not hardcoded in workflow JSON

### Implementation Constraints

- [x] **IMPL-01**: All parsing and HTTP calls are implemented in a single Code node (not 8 separate HTTP Request nodes)
- [x] **IMPL-02**: All 8 pushed values are logged to the n8n execution output

## v2 Requirements

### Resilience

- **RES-01**: Retry failed HA API calls with exponential backoff
- **RES-02**: Send a notification (e.g. Telegram/email) if the workflow fails

### Extensibility

- **EXT-01**: Support additional columns if the scorecard format changes
- **EXT-02**: Support pushing to HA sensor entities (not just input_number)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Write-back to markdown | HA is a read-only consumer; Obsidian is the source of truth |
| Multiple scorecard files | Single-file workflow; multi-file adds complexity without clear need |
| HA automations/alerts | Get data in first; threshold logic is a separate HA concern |
| File-change triggers | Filesystem watching adds complexity; nightly schedule is sufficient |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| SCHED-01 | Phase 1 | Complete (01-01) |
| FILE-01 | Phase 1 | Complete (01-01) |
| FILE-02 | Phase 1 | Complete (01-01) |
| PARSE-01 | Phase 1 | Complete (01-01) |
| PARSE-02 | Phase 1 | Complete (01-01) |
| PARSE-03 | Phase 1 | Complete (01-01) |
| PARSE-04 | Phase 1 | Complete (01-01) |
| HA-01 | Phase 1 | Complete (01-01) |
| HA-02 | Phase 1 | Complete (01-01) |
| HA-03 | Phase 1 | Complete (01-01) |
| HA-04 | Phase 1 | Complete (01-01) |
| HA-05 | Phase 1 | Complete (01-01) |
| HA-06 | Phase 1 | Complete (01-01) |
| HA-07 | Phase 1 | Complete (01-01) |
| HA-08 | Phase 1 | Complete (01-01) |
| HA-09 | Phase 1 | Complete (01-01) |
| IMPL-01 | Phase 1 | Complete (01-01) |
| IMPL-02 | Phase 1 | Complete (01-01) |

**Coverage:**
- v1 requirements: 18 total
- Mapped to phases: 18
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-01*
*Last updated: 2026-03-01 after plan 01-01 completion*
