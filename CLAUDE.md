# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

n8n workflow that reads KPI scores from an Obsidian markdown scorecard and pushes them to Home Assistant via REST API. Runs on a nightly schedule (20:30).

## Architecture

This project is a single n8n workflow exported as JSON. No build step, no package manager.

**Key files:**
- `workflow.json` — the importable n8n workflow
- Any helper scripts (if added) live alongside the workflow

## Workflow Design

The workflow has three stages:

1. **Schedule trigger** — cron at 20:30 daily
2. **Read file** — reads the Obsidian scorecard markdown from disk (path configured via n8n credential or environment variable)
3. **Code node** — parses the markdown table, extracts the last row (current week) and computes cumulative averages across all rows, then POSTs 8 values to HA

**Parsed values pushed to HA `input_number` helpers:**
- `execution_this_week`, `execution_cumulative`
- `g1_this_week`, `g1_cumulative`
- `g2_this_week`, `g2_cumulative`
- `g3_this_week`, `g3_cumulative`

## Markdown Table Format

```
| Week | Execution | G1 Score | G2 Score | G3 Score | Notes |
| ---- | --------- | -------- | -------- | -------- | ----- |
| 7    | 86%       | 95%      | 62%      | 100%     | ...   |
```

Percentages are stored as `"86%"` strings — parse by stripping `%` and converting to number.

## HA REST API

```
POST http://<HA_IP>:8123/api/states/input_number.<helper_name>
Authorization: Bearer <long-lived token>
Content-Type: application/json
Body: { "state": 86 }
```

## Configuration

Sensitive values (HA IP, token, vault path) are stored as n8n credentials or environment variables — never hardcoded in `workflow.json`.

## n8n Conventions

- Use a single **Code node** for all parsing and HTTP calls (no 8 separate HTTP nodes)
- Log pushed values to execution output via `console.log` or return them as node output
- Validate the file path exists before parsing; throw a descriptive error if missing
