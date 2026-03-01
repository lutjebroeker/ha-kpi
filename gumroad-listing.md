# Gumroad Listing Copy

---

## Product Title

**HA KPI Sync — Push your 12 Week Year scores to Home Assistant automatically**

---

## Tagline

Your scorecard updates itself. No copy-pasting. No manual entry. Ever.

---

## Description

If you track your 12 Week Year goals in Obsidian and use Home Assistant — this automation connects the two.

Every evening at 20:30, it reads your current scorecard, parses the Weekly Scorecard table, and pushes 8 values straight into Home Assistant:

- Current week score for Execution, G1, G2, and G3
- Cumulative average for all four

Your HA dashboard shows live numbers. No manual data entry. No switching apps. Your scores are just... there.

**Built with n8n** — an open-source automation tool you self-host. Everything runs on your own infrastructure. No subscriptions, no cloud dependency.

---

## What's included

- `workflow.json` — Import directly into n8n. One Config node to fill in. Done.
- `ha-helpers.yaml` — Copy-paste snippet to create all 8 Home Assistant helpers
- `dashboard.yaml` — 4 Mushroom Cards that turn green (≥85%) or red (<85%) automatically
- `SETUP.md` — Step-by-step setup guide with troubleshooting table

---

## Requirements

- **Obsidian** with the [Local REST API plugin](https://github.com/coddingtonbear/obsidian-local-rest-api)
- **n8n** self-hosted (any recent version)
- **Home Assistant** (local or Nabu Casa)
- Your Obsidian vault has a `# Weekly Scorecard` section in your cycle file

**Scorecard format expected:**

```
| Week | Execution | G1 Score | G2 Score | G3 Score |
| 1    | 90%       | 85%      | 70%      | 95%      |
```

Strikethrough past weeks (`~~85~~%`) are handled automatically.

---

## What this is NOT

- Not a SaaS product — everything runs on your own hardware
- Not a plug-and-play app — you need n8n running (setup takes ~30 min if you're starting fresh)
- Not for everyone — this is for people who already live in Obsidian + Home Assistant and want them to talk to each other

---

## Price suggestion

**€9 – €15** (one-time, no subscription)

Positioning: "Worth it after the first week you don't have to manually update your dashboard."

---

## CTA

**Download and have it running before tonight's 20:30 run.**

---

## Tags (Gumroad)

home-assistant, obsidian, n8n, 12-week-year, automation, productivity, kpi, dashboard, self-hosted
