# HA KPI Sync — Setup Guide

Automatically push your 12 Week Year scorecard scores from Obsidian to Home Assistant every evening.

**What you get after setup:**
- 8 HA helpers updated nightly with your current week and cumulative scores
- 4 dashboard cards that turn green (≥85%) or red (<85%) automatically

---

## Prerequisites

Before you start, make sure you have all of these:

| Tool | Requirement |
|------|-------------|
| **Obsidian** | With the [Local REST API plugin](https://github.com/coddingtonbear/obsidian-local-rest-api) installed and running |
| **n8n** | Self-hosted instance (v1.0+ recommended) |
| **Home Assistant** | Any installation — local or Nabu Casa |
| **HACS** | For the Mushroom dashboard cards (optional, but recommended) |
| **Mushroom Cards** | Installed via HACS (for the dashboard) |

---

## Step 1: Note your Obsidian REST API details

1. In Obsidian, open Settings > Local REST API
2. Note the **API key** and the **port** (default: 27123)
3. Note the IP address of the machine running Obsidian (e.g. `192.168.1.100`)

Your base URL will be: `http://YOUR_IP:27123`

---

## Step 2: Create a Home Assistant Long-Lived Access Token

1. In Home Assistant, click your profile (bottom left)
2. Scroll to **Long-Lived Access Tokens**
3. Click **Create Token**, give it a name like `n8n KPI Sync`
4. Copy the token — you only see it once

---

## Step 3: Create the 8 HA input_number helpers

**Option A — configuration.yaml (recommended)**

Add the contents of `ha-helpers.yaml` to your `configuration.yaml`, then restart Home Assistant.

**Option B — UI**

Go to Settings > Devices & Services > Helpers > Create Helper > Number.

Create all 8 helpers with these exact entity IDs:

| Entity ID | Name | Min | Max | Step |
|-----------|------|-----|-----|------|
| `input_number.execution_this_week` | Execution This Week | 0 | 100 | 0.1 |
| `input_number.execution_cumulative` | Execution Cumulative | 0 | 100 | 0.1 |
| `input_number.g1_this_week` | G1 This Week | 0 | 100 | 0.1 |
| `input_number.g1_cumulative` | G1 Cumulative | 0 | 100 | 0.1 |
| `input_number.g2_this_week` | G2 This Week | 0 | 100 | 0.1 |
| `input_number.g2_cumulative` | G2 Cumulative | 0 | 100 | 0.1 |
| `input_number.g3_this_week` | G3 This Week | 0 | 100 | 0.1 |
| `input_number.g3_cumulative` | G3 Cumulative | 0 | 100 | 0.1 |

---

## Step 4: Import the workflow into n8n

1. In n8n, click the **+** to create a new workflow
2. Click the **...** menu (top right) > **Import from File**
3. Select `workflow.json`

You should see 5 nodes appear: Schedule Trigger → Config → Read Metadata → Parse Cycle Path → Read Cycle File → Parse Scorecard and Push to HA.

---

## Step 5: Configure the Config node

Double-click the **Config** node and fill in your values:

```js
obsidianBaseUrl: 'http://YOUR_OBSIDIAN_IP:27123',
obsidianApiKey: 'YOUR_OBSIDIAN_API_KEY',
haHost: 'YOUR_HA_HOST',        // local IP or full Nabu Casa URL
haToken: 'YOUR_HA_TOKEN',

// Paths to your files in the vault (relative to vault root)
metadataFile: '02. 12 Week Year/00. Current Cycle Metadata.md',
cycleFolder: '02. 12 Week Year/',

// Optional: rename to match your actual goals
g1Label: 'Goal 1',
g2Label: 'Goal 2',
g3Label: 'Goal 3',

targetPercent: 85
```

**haHost examples:**
- Local: `192.168.1.50` (no http://, no port needed)
- Nabu Casa: `https://abc123.ui.nabu.casa/` (full URL with https)

---

## Step 6: Check your Obsidian vault structure

The workflow reads a **metadata file** to discover which cycle file to parse. Your metadata file must contain a line like:

```
cycle_file: 2024-Q1.md
```

And your cycle file must contain a `# Weekly Scorecard` section with a markdown table in this format:

```markdown
# Weekly Scorecard

| Week | Execution | G1 Score | G2 Score | G3 Score |
|------|-----------|----------|----------|----------|
| 1    | 90%       | 85%      | 70%      | 95%      |
| 2    | 80%       | 90%      | 75%      | 88%      |
```

Strikethrough past weeks (`~~80~~%`) are handled automatically.

---

## Step 7: Test the workflow

1. Click **Execute Workflow** (play button) in n8n
2. All nodes should show green checkmarks
3. Click the last node to see the output — you should see a `pushed` object with all 8 values
4. In Home Assistant, check each input_number helper — all 8 should now show numeric values

---

## Step 8: Activate the nightly schedule

Toggle the workflow to **Active** in n8n. It will run automatically at 20:30 every evening.

To change the time: double-click the **Every Evening 20:30** node and update the cron expression. Format: `minute hour * * *`

---

## Step 9: Add the dashboard cards (optional)

1. Make sure [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom) is installed via HACS
2. In Home Assistant, open your dashboard > Edit > Add Card > Manual
3. Paste the contents of `dashboard.yaml`
4. Update the icon or name fields to match your goal names

The cards show current week score (large) and cumulative average (small). Green = on target, Red = below target.

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `cycle_file not found in metadata file` | Metadata file path wrong or `cycle_file:` line missing | Check `metadataFile` in Config node and verify the file exists in Obsidian |
| `# Weekly Scorecard section not found` | Wrong cycle file path or missing section heading | Verify `cycleFolder` and that your cycle file has `# Weekly Scorecard` |
| `Cannot parse percentage` | Cell value isn't a number or percentage | Check your table for typos — values must be like `85%` or `85` |
| `401 Unauthorized` (HA) | Wrong HA token | Regenerate Long-Lived Access Token in HA profile |
| `401 Unauthorized` (Obsidian) | Wrong API key | Check Obsidian > Settings > Local REST API |
| `ECONNREFUSED` | Obsidian not reachable from n8n host | Confirm Obsidian is running and REST API plugin is enabled |

---

## Support

Questions or issues? Open an issue on GitHub: https://github.com/lutjebroeker/ha-kpi
