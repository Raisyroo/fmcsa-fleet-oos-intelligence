# FMCSA Fleet & Semi-Trailer Vehicle Maintenance OOS Intelligence

Live sample dataset and copy-paste **Python, cURL, n8n/Make, and Claude/Cursor MCP Server** integration kit for the **[FMCSA Fleet & Semi-Trailer Vehicle Maintenance OOS Intelligence](https://apify.com/idyllic_throne_j72/fmcsa-fleet-oos-maintenance-intel)** Actor on Apify Store.

## Why Use This vs. Generic FMCSA Scrapers?
Generic FMCSA scrapers return static contact lists. This Actor joins official **US DOT FMCSA Motor Carrier Census** records (`az4n-8mr2`) with live **Roadside Vehicle Inspection Files** (`fx4q-ay7w`) so you can filter directly for:
- **Owned Semi-Trailer Count (`owntrail`)** & Power Units
- **Roadside Vehicle Out-of-Service (OOS) Rate %** & Total Mechanical Violations
- **Decision-Maker Contact Data:** `company_officer`, `phone`, `email`, yard `street`/`city`/`state`/`zip`, `mc_docket`, `reefer_cargo`, `hazmat`, `safety_rating`

## Included Sample Dataset (`sample_high_oos_trailer_fleets.csv`)
20 real, active Ohio & Texas commercial fleets with `>= 10` owned semi-trailers and `>= 12%` roadside Vehicle Out-of-Service (OOS) inspection rates — 100% official public US DOT FMCSA Open Data.

## Quick Start — Python (Apify REST API)
```python
import os, requests

TOKEN = os.environ["APIFY_TOKEN"]
ACTOR = "idyllic_throne_j72~fmcsa-fleet-oos-maintenance-intel"

resp = requests.post(
    f"https://api.apify.com/v2/acts/{ACTOR}/run-sync-get-dataset-items?token={TOKEN}",
    json={
        "state": "TX",
        "minPowerUnits": 20,
        "minTrailers": 15,
        "minOosRatePct": 15.0,
        "maxCarriers": 50,
    },
    timeout=120,
)
fleets = resp.json()
print(f"Found {len(fleets)} high-OOS Texas trailer fleets.")
```

## Quick Start — AI Agents (Claude Desktop / Cursor via Apify MCP Server)
Add to your MCP config (`claude_desktop_config.json` or Cursor MCP settings):
```json
{
  "mcpServers": {
    "apify-fmcsa-oos": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "idyllic_throne_j72/fmcsa-fleet-oos-maintenance-intel"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```
Then ask your AI agent: *"Find 25 active commercial trucking fleets in Illinois with at least 15 owned semi-trailers and a roadside Vehicle OOS rate above 15%."*

## Pricing
- **Pay-Per-Event:** `$0.005` per enriched carrier record (`$5.00` per 1,000 qualified fleets).
- Strictly respects customer `maxTotalChargeUsd` spending limits.

## Links
- **Live Actor on Apify Store:** https://apify.com/idyllic_throne_j72/fmcsa-fleet-oos-maintenance-intel
