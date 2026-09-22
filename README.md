# AI-Driven Supply Chain Optimization

An [n8n](https://n8n.io) workflow that pulls sales, supplier, and transport data from Google Sheets once a day, computes supply-chain KPIs deterministically, has **Google Gemini** turn those KPIs into a short narrative and prioritized recommendations, and then:

- emails **low-stock** and **supplier-reliability** alerts (only when a threshold is actually breached),
- emails a daily **executive summary**,
- appends results to Google Sheets "dashboard" tabs (every run, regardless of whether anything is wrong),
- appends the AI executive summary to its own sheet tab, so the narrative is queryable rather than email-only.

Reporting sits on top of those tabs in **Looker Studio**, which reads Google Sheets natively — see **[DASHBOARD.md](DASHBOARD.md)**.

> ## Project status: rebuilt per audit
>
> A full audit (2026-09-15, see **[Checklist.md](Checklist.md)**) found 33 issues (6 Critical, 9 High, 13 Medium, 5 Low) in the original export. The workflow has since been rebuilt to close all of them — see the **Change log** at the bottom of Checklist.md for what changed and why.
> **This rebuild has not been executed on a live n8n instance.** Before activating it: import it, assign credentials, replace the sheet/email placeholders, and run it once manually end-to-end. n8n's AI (LangChain) node parameter shapes change between versions, so open each AI node once in the editor to confirm it loaded correctly.

---

## Repository contents

| File / folder | Description |
|------|-------------|
| `SUPPLYCHAIN_OPTIMIZATION.json` | Main n8n workflow (rebuilt) |
| `Error-Notification-Workflow.json` | Companion workflow: an Error Trigger that emails on any failed execution of the main workflow |
| `Checklist.md` | Audit findings, fixes, and status tracker |
| `sample-data/*.csv` | Anonymized example rows showing the expected column layout for each source sheet (see **Data schema** below) |
| `.env.example` | Template for the `.env` file used by Docker Compose / n8n `$env` expressions |
| `docker-compose.yml` | Self-hosted n8n via Docker, loading `.env` |
| `LICENSE.md` | MIT license (update the copyright holder) |
| `README.md` | This file |

## Architecture

```mermaid
flowchart LR
    T[Daily Workflow Trigger<br/>Schedule, 07:00 Asia/Kolkata] --> S1[Fetch Sales Data]
    T --> S2[Fetch Supplier Data]
    T --> S3[Fetch Transport Data]
    S1 --> G1[Tag Sales Rows]
    S2 --> G2[Tag Supplier Rows]
    S3 --> G3[Tag Transport Rows]
    G1 --> M[Merge Tagged Datasets]
    G2 --> M
    G3 --> M
    M --> K[Compute KPIs and Build Analysis Payload<br/>deterministic Code node]
    K --> A[AI Supply Chain Analyzer<br/>Basic LLM Chain]
    Gm[Gemini 2.5 Flash] -.model.-> A
    P[Structured Output Parser<br/>JSON Schema] -.parser.-> A
    A --> N[Normalize and Validate AI Narrative]
    N --> I1{Low stock?}
    N --> I2{Low supplier reliability?}
    N --> E3[Send Executive Summary]
    N --> F1[Flatten Inventory Rows]
    N --> F2[Flatten Supplier Rows]
    N --> F3[Flatten Transport Rows]
    N --> F4[Flatten Summary Rows]
    I1 -- yes --> E1[Send Low Stock Alert]
    I2 -- yes --> E2[Send Supplier Alert]
    F1 --> D1[Update Forecast Dashboard]
    F2 --> D2[Update Supplier Dashboard]
    F3 --> D3[Update Transport Dashboard]
    F4 --> D4[Update Executive Summary Sheet]
    D1 --> W[Wait for Dashboard Writes]
    D2 --> W
    D3 --> W
    D4 --> W
    W --> LS[/Looker Studio reads the tabs<br/>no refresh call needed/]
```

Key design choices from the audit:

- **One LLM call per run**, not one per row (was C3). The three sheets are fetched, tagged with their source, merged into a single item, and reduced to KPIs before the AI ever runs.
- **KPIs are computed deterministically** in `Compute KPIs & Build Analysis Payload` (average daily sales, forecasted demand, safety stock, reorder point, days of cover, supplier on-time %/defect rate/reliability score, transport delay and cost per km). The AI only writes narrative summaries and `recommendations`/`critical_actions` on top of numbers it did not invent (was H8), and any `critical_actions` entry naming a product/supplier that isn't in the source data is dropped (was part of H8's fix).
- **Alerts and dashboards branch off deterministic thresholds** (`LOW_STOCK_DAYS_OF_COVER`, `LOW_RELIABILITY_THRESHOLD` from `.env`), not off AI output or a broken `isNotEmpty` check (was C5). Dashboards update **every run**, independent of whether an alert fires and independent of whether an email send succeeds (was H1, H2, M12).
- **Reporting is Looker Studio, not Power BI.** The original workflow ended with an HTTP node POSTing to the Power BI refresh API; it returned a bare `403` because that path targets "My Workspace" (which service principals cannot use) and depends on tenant-level Fabric API settings, an exact `Dataset.ReadWrite.All` scope, and a Contributor-or-higher workspace role. Since every output already lands in Google Sheets, Looker Studio reads it directly — no OAuth app, no licence, and no refresh call to fail. `Wait for Dashboard Writes` is now the terminal node (it still joins all four writes, so a post-write step can be attached later).
- **Every flattened row carries `run_day`** (a `YYYY-MM-DD` slice of the ISO `run_date`) and **the full key set on every row**, including the no-breach placeholder rows. Looker Studio imports a raw ISO timestamp as Text — which cannot drive a date-range control or a time-series chart — and it drops fields whose columns appear only on some runs.

### AI output contract

The Structured Output Parser enforces this JSON Schema (with `enum` and `maxItems` constraints, not just an example — was M13):

| Key | Contents |
|-----|----------|
| `stock_level_summary` | string, 1-2 sentences |
| `supplier_summary` | string, 1-2 sentences |
| `route_recommendations` | string, 1-2 sentences |
| `recommendations` | up to 5 strings |
| `critical_actions` | up to 5 of `{ type: INVENTORY\|SUPPLIER\|TRANSPORT, product?, supplier?, action, urgency: HIGH\|MEDIUM\|LOW }` |

All other numbers (stock levels, reliability scores, delays, costs) come from the deterministic KPI step, not from the model.

## Data schema

The original repo never documented the source sheet columns (finding L4). These are the columns the KPI code assumes; anonymized examples are in `sample-data/`. **Adjust the column names in `Compute KPIs & Build Analysis Payload` if your real sheet uses different headers** — this could not be verified against the live spreadsheet during the audit.

| Sheet | Columns |
|-------|---------|
| `SalesData` | `date`, `product`, `units_sold`, `current_stock` |
| `SupplierData` | `supplier`, `order_date`, `expected_delivery_date`, `actual_delivery_date`, `quality_issue` (text, or `none`) |
| `TransportData` | `mode`, `route`, `distance_km`, `cost`, `scheduled_date`, `actual_date` |
| `ForecastOutput` (written) | `run_date`, `run_day`, `execution_id`, `product`, `current_stock`, `avg_daily_sales`, `forecasted_demand`, `safety_stock`, `reorder_point`, `days_of_cover`, `reorder_recommendation`, `note` |
| `SupplierReliability` (written) | `run_date`, `run_day`, `execution_id`, `supplier`, `reliability_score`, `on_time_delivery_rate`, `defect_rate`, `total_deliveries`, `note` |
| `TransportAnalysis` (written) | `run_date`, `run_day`, `execution_id`, `mode`, `average_delay_days`, `cost_per_km`, `shipment_count`, `currency`, `note` |
| `ExecutiveSummary` (written) | `run_date`, `run_day`, `execution_id`, `currency`, `products_tracked`, `products_low_stock`, `suppliers_tracked`, `suppliers_low_reliability`, `transport_modes`, `stock_level_summary`, `supplier_summary`, `route_recommendations`, `recommendations`, `critical_actions` |
| `LatestInventory`, `LatestSuppliers`, `LatestTransport`, `LatestSummary` (formulas, manual) | Snapshot of the most recent run, for Looker Studio — see [DASHBOARD.md](DASHBOARD.md) |

The three "written" sheets get one row per item per run (not one merged cell), tagged with `run_date` and `execution_id` so runs can be told apart and de-duplicated (was H3). Google Sheets nodes use **Auto-map input data to columns**, so the sheet's header row must match these column names exactly.

## Prerequisites

- n8n (self-hosted via Docker, see below, or n8n Cloud) with the LangChain nodes (`@n8n/n8n-nodes-langchain`)
- A Google account with access to the source spreadsheet, and a Google Sheets OAuth2 credential
- A Google Gemini API key
- An SMTP account for sending email (not a personal Gmail account for production — see Checklist finding M8)
- A [Looker Studio](https://lookerstudio.google.com) account (free) signed in as a Google identity that can read the sheet — no credential is configured in n8n for this

## Setup

1. **Configure environment.** Copy `.env.example` to `.env` and fill in real values (sheet ID, alert emails, Gemini model, thresholds). Never commit `.env` — it's git-ignored.
2. **Run n8n:**
   ```sh
   docker compose up -d
   ```
   Then open `http://localhost:5678`.
3. **Import both workflows:** `SUPPLYCHAIN_OPTIMIZATION.json` and `Error-Notification-Workflow.json`.
4. **Create credentials** in n8n: Google Sheets OAuth2, Google Gemini (PaLM) API, and SMTP. Assign them on every node that needs one — the imported JSON only has placeholder credential names.
5. **Wire up error notifications:** open `SUPPLYCHAIN_OPTIMIZATION.json`'s workflow settings and set **Error Workflow** to the imported `AI Supply Chain Optimization - Error Notifications` workflow (this has to be done after import, since workflow IDs are assigned per n8n instance and can't be hard-coded in the export).
6. **Verify the sheet schema** against `sample-data/` and the table above; adjust column names in `Compute KPIs & Build Analysis Payload` if they differ.
7. **Dry-run:** execute the workflow manually once, check the four dashboard tabs and your inbox, then set `active: true` and save.

## Known issues fixed in this rebuild

Full evidence, before/after, and rationale are in **[Checklist.md](Checklist.md)**, whose findings are now marked `✅ Fixed` unless noted otherwise. Two things could **not** be fixed from the repo alone and need action from you:

- **H5 (partial):** the *old* workflow export (git commit `8376fb2`) contains a real Google Sheet ID, two real email addresses, and credential/instance IDs, and is already on a **public** GitHub repo. The rebuilt workflow uses `$env` placeholders going forward, but those old values remain visible in git history unless it is rewritten (a destructive operation not done here — ask for it explicitly if you want it). Check the Google Sheet's sharing settings and rotate anything sensitive.
- **Everything above:** none of this has been run against a live n8n instance. Validate it there before relying on it.

## Security note

An earlier revision kept a real Azure app client secret in an untracked `PowerBI.md`. That file has been deleted along with the Power BI integration. **Delete the `n8n-supplychain-powerbi` app registration in Entra ID** — removing the app invalidates the secret permanently, which is cleaner than rotating a credential nothing uses any more.
