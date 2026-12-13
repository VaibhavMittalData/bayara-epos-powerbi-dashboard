# Bayara EPOS Analytics & AI Ops — Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20(.pbix)-F2C811?logo=powerbi&logoColor=black)
![Data Model](https://img.shields.io/badge/Schema-Star%20Schema-0A66C2)
![Source](https://img.shields.io/badge/Source-Snowflake%20Export-29B5E8?logo=snowflake&logoColor=white)
![Market](https://img.shields.io/badge/Market-UAE%20Retail%20(AED)-00732F)

An executive **Power BI EPOS Stakeholder Dashboard** and star-schema dataset exported from Snowflake (`BAYARA_AGENT_DEMO.BI`), tracking weekly retail sell-out performance, promotional impact, data quality checks, and AI agent enrichment decisions across **Carrefour** and **Lulu** stores in the UAE.

---

## Key Snapshot (Nov 2026 Demo Dataset)

| Metric | Value |
| --- | --- |
| **Reporting Period** | `2026-11-02` to `2026-11-29` (4 weekly EPOS periods) |
| **Retailers & Footprint** | Carrefour & Lulu across 10 stores in 5 UAE regions *(Dubai, Abu Dhabi, Sharjah, Ajman, Al Ain)* |
| **Net Sales / Gross Sales** | **120,225.24 AED** net / **121,005.04 AED** gross |
| **Total Units Sold** | **6,087** units across 391 weekly store-SKU rows |
| **Product Coverage** | 14 product rows *(Nuts, Pulses, Spices, plus an `UNMAPPED` bucket)* |
| **Data Quality Flags** | **17** issues logged (`6 HIGH`, `3 MEDIUM`, `7 LOW`, `1 INFO`) |
| **AI Agent Decisions** | **41** decisions across `matching`, `enrichment`, and `validation` (`34 Auto-applied`, `7 Sent to review`) |

---

## Dashboard Pages (`Bayara_EPOS_Stakeholder_Dashboard.pbix`)

The Power BI report uses a custom executive theme (`BayaraExecutiveTheme.json`) and is organized into four pages:

1. **Commercial Overview** — Top-line sales KPIs, weekly revenue trends, retailer share, and overall EPOS performance.
2. **Category & Product** — Performance by category (`NUTS`, `PULSES`, `SPICES`), brand, pack size, and unmapped SKU visibility.
3. **Store & Promo** — Store-level and regional UAE breakdown alongside promotional vs. non-promotional pricing, discount depth, and AED/kg(L) realization.
4. **Data Quality & AI Ops** — Operational monitoring of retailer feed DQ rules (`FACT_DQ`) and AI agent decision routing, confidence, and human-review queues (`FACT_AGENT_DECISIONS`).

---

## Star Schema Data Model

```mermaid
erDiagram
    FACT_SALES }o--|| DIM_PRODUCT : "PRODUCT_KEY"
    FACT_SALES }o--|| DIM_STORE : "STORE_KEY"
    FACT_SALES }o--|| DIM_DATE : "DATE_KEY"
    FACT_DQ }o--o| DIM_STORE : "STORE_KEY (optional)"
    FACT_DQ }o--o| DIM_DATE : "DATE_KEY (optional)"

    FACT_SALES {
        string PRODUCT_KEY
        string STORE_KEY
        date DATE_KEY
        string RETAILER
        int UNITS
        decimal GROSS_SALES_AED
        decimal DISCOUNT_AED
        decimal NET_SALES_AED
        decimal VOLUME_KG_OR_L
        decimal DISCOUNT_PCT
        string PROMO_STATUS
    }

    DIM_PRODUCT {
        string PRODUCT_KEY
        string PRODUCT_DESCRIPTION
        string BRAND
        string CATEGORY
        string SUBCATEGORY
        decimal PACK_SIZE
        string UOM
        string BARCODE
        string VALIDATION_STATUS
    }

    DIM_STORE {
        string STORE_KEY
        string RETAILER
        string STORE_CODE
        string STORE_NAME
        string REGION
        string COUNTRY
    }

    DIM_DATE {
        date DATE_KEY
        int YEAR
        int QUARTER
        int MONTH_NUMBER
        string MONTH_NAME
        int ISO_WEEK
        boolean IS_REPORTING_WEEK_END
    }

    FACT_DQ {
        string RULE
        string SEVERITY
        string RETAILER
        string STORE_KEY
        date DATE_KEY
        string RETAILER_ITEM_CODE
        string DETAIL
    }

    FACT_AGENT_DECISIONS {
        int DECISION_ID
        string RUN_ID
        string AGENT
        string SUBJECT_KEY
        decimal CONFIDENCE
        string DECISION_STATUS
        string ROUTE
        string DECIDED_BY
        string REASONING
    }
```

---

## Repository Contents

| File | Rows | Description |
| --- | --- | --- |
| `Bayara_EPOS_Stakeholder_Dashboard.pbix` | — | Power BI Desktop report with 4 stakeholder pages and embedded model |
| `FACT_SALES.csv` | 391 | Weekly EPOS sales per retailer × store × product (units, gross/discount/net AED, volume, unit prices, promo status) |
| `DIM_PRODUCT.csv` | 14 | Enriched product catalog (`BAYARA`, `AL RIFAI`, `BEST`, `FANCY NUTS`, plus `UNMAPPED` items) |
| `DIM_STORE.csv` | 10 | Store directory across Carrefour and Lulu UAE |
| `DIM_DATE.csv` | 28 | Daily calendar (`2026-11-02` to `2026-11-29`) with `IS_REPORTING_WEEK_END` flags |
| `FACT_DQ.csv` | 17 | Data quality audit log (`ITEM_WITHOUT_BARCODE`, etc.) with severity levels |
| `FACT_AGENT_DECISIONS.csv` | 41 | AI agent decisions (`matching`, `enrichment`, `validation`) with confidence scores and routing |
| `README.txt` | — | Original Snowflake export notes and schema summary |
| `.gitignore` | — | Excludes Power BI local user settings and cache files (`localSettings.json`, `cache.abf`) |

---

## Getting Started

1. **Clone this repository**:
   ```bash
   git clone https://github.com/VaibhavMittalData/bayara-epos-powerbi-dashboard.git
   ```
2. **Open the dashboard**:
   - Launch **Power BI Desktop** (Windows).
   - Open `Bayara_EPOS_Stakeholder_Dashboard.pbix`.
3. **Refresh data (optional)**:
   - All CSV files use UTF-8 encoding with header rows and `YYYY-MM-DD` date formatting.
   - If rebinding data sources locally, point Power Query parameters/sources to your local clone folder.
