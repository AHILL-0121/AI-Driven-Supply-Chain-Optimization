# AI-Driven Supply Chain Optimization

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-2.5%20Flash-4285F4?logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-data%20layer-34A853?logo=googlesheets&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-dashboard-4285F4?logo=looker&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-self--hosted-2496ED?logo=docker&logoColor=white)

An [n8n](https://n8n.io) workflow that reads sales, supplier and transport data from Google Sheets once a day and computes supply-chain KPIs in code. **Google Gemini** then turns those KPIs into a short narrative and a list of prioritized actions. The workflow also:

- 📧 emails **low-stock** and **supplier-reliability** alerts, but only when a threshold is actually breached
- 📰 emails a daily **executive summary**
- 📊 appends every run's results to Google Sheets tabs, which feed a **Looker Studio** dashboard
- 🚨 emails the ops team if a run fails, through a companion error workflow

---

## Table of contents

- [How it works](#how-it-works)
- [Architecture](#architecture)
- [KPI definitions](#kpi-definitions)
- [AI output contract](#ai-output-contract)
- [Data schema](#data-schema)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Dashboard (Looker Studio)](#dashboard-looker-studio)
- [Repository contents](#repository-contents)
- [Limitations](#limitations)

---

## How it works

1. **Fetch.** A schedule trigger runs daily at **07:00 (Asia/Kolkata)** and reads the `SalesData`, `SupplierData` and `TransportData` sheets in parallel.
2. **Compute.** The three datasets are tagged, merged into a single item, and reduced to KPIs by a deterministic Code node. The KPIs cover reorder points, days of cover, supplier reliability, and transport delay and cost.
3. **Analyze.** A **single** Gemini call per run writes a narrative summary and up to five prioritized `critical_actions`. A JSON Schema output parser enforces the response shape. The model only interprets the numbers; it never produces them.
4. **Validate.** A post-processing step drops any AI action that names a product or supplier not present in the source data.
5. **Act.**
   - Alerts are triggered by **deterministic thresholds** from `.env`, not by AI output.
   - The executive summary email goes out on every run.
   - Four Sheets tabs are appended on **every run**, whether or not an alert fires or an email succeeds.
6. **Report.** Looker Studio reads the Sheets tabs directly, so there is no refresh API, no extra credential, and no licence.

## Architecture

```mermaid
flowchart LR
    T[Daily Workflow Trigger<br/>07:00 Asia/Kolkata] --> S1[Fetch Sales Data]
    T --> S2[Fetch Supplier Data]
    T --> S3[Fetch Transport Data]
    S1 --> G1[Tag Sales Rows]
    S2 --> G2[Tag Supplier Rows]
    S3 --> G3[Tag Transport Rows]
    G1 --> M[Merge Tagged Datasets]
    G2 --> M
    G3 --> M
    M --> K[Compute KPIs &<br/>Build Analysis Payload]
    K --> A[AI Supply Chain Analyzer]
    Gm[Gemini 2.5 Flash] -.model.-> A
    P[Structured Output Parser] -.parser.-> A
    A --> N[Normalize & Validate<br/>AI Narrative]
    N --> I1{Low stock?}
    N --> I2{Low supplier<br/>reliability?}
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
    W -.-> LS[/Looker Studio/]
```

### Design decisions

- **One LLM call per run, not one per row.** The data is reduced to KPIs before the model sees it, which keeps cost and latency flat as the sheets grow.
- **The numbers come from code, the words from the model.** Every stock level, score, delay and cost is computed deterministically. Gemini writes only the summaries and recommendations.
- **Alerts and dashboards are independent.** Dashboards update on every run, and a failed email never blocks a sheet write.
- **Every output row carries `run_day` and `execution_id`.** Runs can be told apart, de-duplicated and charted over time. Every row also carries the full set of keys, so Looker Studio's field list stays stable between runs.

## KPI definitions

All tunables come from `.env` (see [Configuration](#configuration)).

| KPI | Formula |
|---|---|
| Average daily sales | units sold ÷ active sales days, over the last `LOOKBACK_DAYS` |
| Forecasted demand | avg daily sales × `LEAD_TIME_DAYS` |
| Safety stock | avg daily sales × `SAFETY_STOCK_DAYS` |
| Reorder point | forecasted demand + safety stock |
| Days of cover | current stock ÷ avg daily sales |
| **Low stock** | days of cover < `LOW_STOCK_DAYS_OF_COVER` |
| On-time delivery rate | deliveries with actual ≤ expected date ÷ total deliveries |
| Defect rate | deliveries with a `quality_issue` other than `none` ÷ total deliveries |
| Reliability score | 0.6 × on-time rate + 0.4 × (1 − defect rate) |
| **Low reliability** | reliability score < `LOW_RELIABILITY_THRESHOLD` |
| Average delay (per mode) | mean of (actual − scheduled date), in days |
| Cost per km (per mode) | total cost ÷ total distance |

## AI output contract

The Structured Output Parser enforces this JSON Schema, including `enum` and `maxItems` constraints:

| Key | Contents |
|---|---|
| `stock_level_summary` | string, 1–2 sentences |
| `supplier_summary` | string, 1–2 sentences |
| `route_recommendations` | string, 1–2 sentences |
| `recommendations` | up to 5 strings |
| `critical_actions` | up to 5 of `{ type: INVENTORY \| SUPPLIER \| TRANSPORT, product?, supplier?, action, urgency: HIGH \| MEDIUM \| LOW }` |

## Data schema

The Google Sheets nodes use **Auto-map input data to columns**, so each tab's header row must match these names exactly. If your source sheets use different headers, adjust the column names in the `Compute KPIs & Build Analysis Payload` node.

### Input tabs (you provide)

| Tab | Columns |
|---|---|
| `SalesData` | `date`, `product`, `units_sold`, `current_stock` |
| `SupplierData` | `supplier`, `order_date`, `expected_delivery_date`, `actual_delivery_date`, `quality_issue` (text, or `none`) |
| `TransportData` | `mode`, `route`, `distance_km`, `cost`, `scheduled_date`, `actual_date` |

### Output tabs (written by the workflow, append-only)

| Tab | Columns |
|---|---|
| `ForecastOutput` | `run_date`, `run_day`, `execution_id`, `product`, `current_stock`, `avg_daily_sales`, `forecasted_demand`, `safety_stock`, `reorder_point`, `days_of_cover`, `reorder_recommendation`, `note` |
| `SupplierReliability` | `run_date`, `run_day`, `execution_id`, `supplier`, `reliability_score`, `on_time_delivery_rate`, `defect_rate`, `total_deliveries`, `note` |
| `TransportAnalysis` | `run_date`, `run_day`, `execution_id`, `mode`, `average_delay_days`, `cost_per_km`, `shipment_count`, `currency`, `note` |
| `ExecutiveSummary` | `run_date`, `run_day`, `execution_id`, `currency`, `products_tracked`, `products_low_stock`, `suppliers_tracked`, `suppliers_low_reliability`, `transport_modes`, `stock_level_summary`, `supplier_summary`, `route_recommendations`, `recommendations`, `critical_actions` |

Each run appends one row per product, supplier or mode. Create the `ExecutiveSummary` tab empty; the workflow writes its header on the first run.

## Getting started

### Prerequisites

- **n8n** with the LangChain nodes (`@n8n/n8n-nodes-langchain`). You can self-host it with the included Docker Compose file or use n8n Cloud.
- A **Google Sheets OAuth2** credential with access to the spreadsheet
- A **Google Gemini API key**
- An **SMTP** account for alert email (a dedicated sender, not a personal inbox)
- A **Looker Studio** account (free), for the dashboard

### Setup

1. **Clone the repository and configure the environment:**
   ```sh
   git clone https://github.com/AHILL-0121/AI-Driven-Supply-Chain-Optimization.git
   cd AI-Driven-Supply-Chain-Optimization
   cp .env.example .env   # then fill in real values
   ```
2. **Start n8n:**
   ```sh
   docker compose up -d
   ```
   Then open <http://localhost:5678>.
3. **Import both workflows:** `SUPPLYCHAIN_OPTIMIZATION.json` and `Error-Notification-Workflow.json`.
4. **Create the credentials** in n8n (Google Sheets OAuth2, Google Gemini, SMTP) and assign them on every node that uses them. The exported JSON contains placeholders only.
5. **Connect error handling:** in the main workflow's **Settings → Error Workflow**, select *AI Supply Chain Optimization - Error Notifications*. Workflow IDs are assigned per instance, so this step has to be done after import.
6. **Prepare the spreadsheet:** create the input and output tabs listed under [Data schema](#data-schema).
7. **Test run:** execute the workflow manually once. Check the output tabs and your inbox, then activate the workflow.

## Configuration

Set in `.env` (see [`.env.example`](.env.example)):

| Variable | Default | Purpose |
|---|---|---|
| `SUPPLYCHAIN_SHEET_ID` | n/a | Google Sheet ID containing all tabs |
| `ALERT_FROM_EMAIL` / `ALERT_TO_EMAIL` | n/a | Sender and recipient for alerts and summaries |
| `GEMINI_MODEL` | `models/gemini-2.5-flash` | Model used by the analyzer |
| `LOW_STOCK_DAYS_OF_COVER` | `7` | Low-stock alert threshold (days) |
| `LOW_RELIABILITY_THRESHOLD` | `0.8` | Supplier alert threshold (0–1) |
| `LEAD_TIME_DAYS` | `7` | Days of demand covered by the forecast |
| `SAFETY_STOCK_DAYS` | `3` | Days of demand held as safety stock |
| `LOOKBACK_DAYS` | `90` | Sales history window for averages |
| `CURRENCY_SYMBOL` | `INR` | Currency label on transport costs |
| `GENERIC_TIMEZONE` / `TZ` | `Asia/Kolkata` | Schedule and timestamp timezone |
| `N8N_ENCRYPTION_KEY` | n/a | n8n credential encryption key |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | `false` | Must be `false` so nodes can read `$env` |

> ⚠️ **Never commit `.env`.** It is git-ignored. Anyone who can edit workflows on the instance can read these variables, so keep API keys and OAuth secrets in **n8n Credentials**, not in `.env`.

## Dashboard (Looker Studio)

The output tabs are **append-only logs**, which is what makes trend charts possible. For "current state" charts, add four **snapshot tabs** that use formulas to filter each log down to its latest run:

| Layer | Tabs | Used for |
|---|---|---|
| Log (written by n8n) | `ForecastOutput`, `SupplierReliability`, `TransportAnalysis`, `ExecutiveSummary` | Time-series and trend charts |
| Snapshot (formulas) | `LatestInventory`, `LatestSuppliers`, `LatestTransport`, `LatestSummary` | KPI cards and "what's wrong today" tables |

<details>
<summary><b>Snapshot tab formulas</b></summary>

Type the headers in row 1 and put the formula in `A2`. "Latest run" means the last `execution_id` in the log, so the formulas don't depend on date parsing.

**`LatestInventory`**: `product`, `current_stock`, `avg_daily_sales`, `forecasted_demand`, `safety_stock`, `reorder_point`, `days_of_cover`, `reorder_recommendation`
```
=IFERROR(FILTER(
   {ForecastOutput!D2:D, ForecastOutput!E2:E, ForecastOutput!F2:F, ForecastOutput!G2:G,
    ForecastOutput!H2:H, ForecastOutput!I2:I, ForecastOutput!J2:J, ForecastOutput!K2:K},
   ForecastOutput!C2:C = INDEX(ForecastOutput!C:C, COUNTA(ForecastOutput!C:C)),
   ForecastOutput!D2:D <> ""
 ), "")
```

**`LatestSuppliers`**: `supplier`, `reliability_score`, `on_time_delivery_rate`, `defect_rate`, `total_deliveries`
```
=IFERROR(FILTER(
   {SupplierReliability!D2:D, SupplierReliability!E2:E, SupplierReliability!F2:F,
    SupplierReliability!G2:G, SupplierReliability!H2:H},
   SupplierReliability!C2:C = INDEX(SupplierReliability!C:C, COUNTA(SupplierReliability!C:C)),
   SupplierReliability!D2:D <> ""
 ), "")
```

**`LatestTransport`**: `mode`, `average_delay_days`, `cost_per_km`, `shipment_count`, `currency`
```
=IFERROR(FILTER(
   {TransportAnalysis!D2:D, TransportAnalysis!E2:E, TransportAnalysis!F2:F,
    TransportAnalysis!G2:G, TransportAnalysis!H2:H},
   TransportAnalysis!C2:C = INDEX(TransportAnalysis!C:C, COUNTA(TransportAnalysis!C:C)),
   TransportAnalysis!D2:D <> ""
 ), "")
```

**`LatestSummary`**: the `ExecutiveSummary` columns from `run_day` onwards
```
=IFERROR(FILTER(ExecutiveSummary!B2:N,
   ExecutiveSummary!C2:C = INDEX(ExecutiveSummary!C:C, COUNTA(ExecutiveSummary!C:C))
 ), "")
```

The `<> ""` condition drops the placeholder rows written on runs with no breaches, and `IFERROR` keeps `#N/A` out of Looker Studio.

</details>

### Report layout

| Page | Contents |
|---|---|
| **Overview** | KPI cards (out of stock, low stock, units to order, suppliers below threshold, average reliability, best transport mode), the AI narrative, and a critical-actions table |
| **Inventory** | Reorder table sorted by days of cover, stock vs reorder point, and sales trend by product |
| **Suppliers** | Reliability vs the 80% target, on-time vs defect-rate scatter, and monthly on-time trend |
| **Transport** | Delay vs cost by mode, cost/speed trade-off, and a route-level table |
| **Run history** | Trend lines built from the log tabs, with a date-range control on `run_day` |

### Data source settings

- **Data freshness:** 12 hours. The workflow runs daily, so shorter intervals only re-query unchanged data.
- **Data credentials:** Owner's. Viewers can then see the report without access to the sheet.
- **Field types:** set `run_day` to **Date**, `execution_id` to **Text**, and `reliability_score`, `on_time_delivery_rate` and `defect_rate` to **Percent**.
- **Date controls:** keep them off pages that read the snapshot tabs. Otherwise a date range that misses the latest run blanks those charts.

## Repository contents

| File | Description |
|---|---|
| `SUPPLYCHAIN_OPTIMIZATION.json` | Main n8n workflow |
| `Error-Notification-Workflow.json` | Error Trigger workflow that emails on any failed run |
| `docker-compose.yml` | Self-hosted n8n, loading `.env` |
| `.env.example` | Environment variable template |

## Limitations

- **Sheets row growth.** Every run appends rows. At a daily cadence this stays far below Google Sheets' 10-million-cell limit for years. At higher frequencies, archive old rows or move the log layer to BigQuery.
- **No push refresh.** Looker Studio shows new data when its cache expires or a viewer refreshes; n8n cannot force a refresh.
- **Append-only assumption.** The snapshot formulas treat the last row as the latest run, so don't sort or reorder the log tabs.
- **AI node versions.** n8n's LangChain node parameters change between releases. After importing, open each AI node once to confirm it loaded correctly.
