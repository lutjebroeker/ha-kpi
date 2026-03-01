# Roadmap: HA KPI Sync

## Overview

One phase delivers the complete n8n workflow: read the Obsidian scorecard, parse the markdown table, compute cumulative averages, and push all 8 values to Home Assistant input_number helpers on a nightly schedule. Every requirement is part of one tightly coupled automation — no meaningful intermediate state exists between the parser and the HA push, so nothing is split artificially.

## Phases

- [x] **Phase 1: Complete Workflow** - End-to-end n8n automation that reads, parses, and pushes KPI scores to Home Assistant nightly (completed 2026-03-01)

## Phase Details

### Phase 1: Complete Workflow
**Goal**: The n8n workflow runs nightly, reads the Obsidian scorecard, and Home Assistant always reflects current KPI scores without manual entry
**Depends on**: Nothing (first phase)
**Requirements**: SCHED-01, FILE-01, FILE-02, PARSE-01, PARSE-02, PARSE-03, PARSE-04, HA-01, HA-02, HA-03, HA-04, HA-05, HA-06, HA-07, HA-08, HA-09, IMPL-01, IMPL-02
**Success Criteria** (what must be TRUE):
  1. Workflow triggers automatically at 20:30 each evening without manual intervention
  2. After the workflow runs, all 8 HA input_number helpers show values matching the scorecard (current week + cumulative averages)
  3. If the scorecard file is missing, the workflow execution shows a descriptive error — not a silent failure
  4. The n8n execution log shows all 8 pushed values, and no HA IP, token, or vault path appears hardcoded in the workflow JSON
**Plans**: 2 plans

Plans:
- [x] 01-01-PLAN.md — Write workflow.json (schedule trigger + code node with parse + HA push)
- [ ] 01-02-PLAN.md — Human verification: import, test run, confirm HA helper values

## Progress

**Execution Order:**
Phases execute in numeric order: 1

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Complete Workflow | 1/2 | Complete    | 2026-03-01 |
