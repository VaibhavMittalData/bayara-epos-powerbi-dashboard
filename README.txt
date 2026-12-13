Bayara EPOS demo - Power BI data (star schema), exported from Snowflake BAYARA_AGENT_DEMO.BI
Sample data for a demo: Lulu and Carrefour UAE, weekly EPOS, November 2026. Amounts in AED.

Tables
  FACT_SALES (391 rows)  one row per retailer x store x week x product: units, gross/discount/net sales,
                       volume (kg or L), unit prices, discount %, price per kg/L, promo status
  DIM_PRODUCT (14 rows)  products with the AI agents' enriched attributes (brand, category, pack size,
                       validation status); includes an 'UNMAPPED' row for sales not yet matched
  DIM_STORE (10 rows)    stores per retailer
  DIM_DATE (28 rows)     one row per day; IS_REPORTING_WEEK_END marks the weekly EPOS dates
  FACT_DQ (17 rows)       data-quality issues found in the retailer files (rule, severity, detail)
  FACT_AGENT_DECISIONS (41 rows)  each AI agent decision: confidence, auto-applied or reviewed, reasoning

Relationships (many-to-one, single direction)
  FACT_SALES[PRODUCT_KEY] -> DIM_PRODUCT[PRODUCT_KEY]
  FACT_SALES[STORE_KEY]   -> DIM_STORE[STORE_KEY]
  FACT_SALES[DATE_KEY]    -> DIM_DATE[DATE_KEY]
  FACT_DQ[STORE_KEY] -> DIM_STORE[STORE_KEY],  FACT_DQ[DATE_KEY] -> DIM_DATE[DATE_KEY]  (blank when an issue has no store/date)

Files are UTF-8 CSV with a header row; dates are YYYY-MM-DD.
