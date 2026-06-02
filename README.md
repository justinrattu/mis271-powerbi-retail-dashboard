# Business Intelligence & Data Warehousing — Power BI, Data Quality & Dimensional Design Case Studies

Three end-to-end Business Intelligence case studies completed for **MIS271 — Business Intelligence and Data Warehousing** (Deakin University), covering the full BI lifecycle: data quality remediation, Power BI dashboard design, and enterprise data warehouse architecture. Each case study uses a distinct (fictional) organisation as its brief.

| # | Case Study | Organisation | Focus |
|---|------------|--------------|-------|
| AT1 | Sales Data Integrity & Regional Performance Analysis | **AGS** (retail distributor) | Data cleaning (Power Query/Excel), outlier handling, yield analysis |
| A2 | Executive Power BI Dashboard Suite | **Altano Bank** (fictitious financial institution) | Power BI data modelling, multi-audience dashboard design |
| A3 | Enterprise Data Warehouse Architecture & Dimensional Model | **MediMart Health Retail** (fictitious retail/health company) | ELT architecture, star-schema dimensional modelling, governance |

## Case Study 1 — AGS: Sales Data Integrity & Regional Performance Analysis

**Scenario:** Following AGS's System Consolidation Initiative, leadership identified systemic data-quality issues in sales reporting. The brief: audit and remediate a raw sales extract (211 records, 23 variables) to establish a trustworthy "source of truth", then analyse regional and segment performance to support a 2026 Strategic Expansion Framework.

**What this covers:**
- **Data cleaning in Excel/Power Query** — removing empty and duplicate records, correcting invalid order/ship date sequences, standardising dates to a consistent format, splitting customer name/location fields, fixing malformed phone numbers and postcodes, resolving missing category/subcategory values with `IFS()` logic, and recalculating sales/quantity figures that didn't reconcile with unit price × quantity × discount. The raw dataset of 211 records was reduced to 198 validated, analysis-ready records.
- **Yield-based performance analysis** — shifting from gross revenue to *revenue per unit* to detect "markdown creep" and identify genuinely high-yield segments/regions rather than ones propped up by discounting.
- **A companion Power BI dashboard** (`AT1_MIS271.pbix`) summarising total sales, category mix, and regional proportions.

**Key findings:** the verified grand total revenue was confirmed at $305,245.75, with the **North** region the top performer ($105,760.98) and **Technology** the lowest-yield category ($86,704.63). The Northern region's Consumer and Corporate segments were identified as high-yield outliers, Binders dominate Consumer demand (33.4%), Envelopes lead Corporate demand (28.7%), and Bookcases/Tables lead Home Office demand — informing region-specific inventory and marketing recommendations.

### Visuals

**Revenue per unit by customer segment and region**
![Total revenue per unit by customer segment](assets/at1-revenue-by-customer-segment.png)

**Product subcategory demand mix by segment**
![5 high-demand subcategories by segment](assets/at1-subcategory-demand-by-segment.png)

**Regional sales revenue heatmap**
![Heatmap of sales revenue by region and state](assets/at1-regional-sales-heatmap.png)

## Case Study 2 — Altano Bank: Executive Power BI Dashboard Suite

**Scenario:** Altano Bank's Executive Board suspects data-quality discrepancies in recent reporting and wants to refine its long-term strategic direction. As a team of Graduate BI Analysts, the brief was to audit and clean three linked datasets (Transactions, Customers, Cards) and design a single, multi-page interactive Power BI report serving three distinct audiences:

- **The Executive Board** — high-level strategic direction (market share, customer profitability, growth forecasting)
- **Middle-Level Managers** — operational performance and regional trends
- **Business Users** — day-to-day productivity and tactical decision-making

**What this covers:** data auditing and cleansing of the transaction/customer/card extracts, construction of the Power BI data model (relationships across Transactions, Customers and Cards), and report pages designed around slicers, drill-throughs and page navigation so each audience can self-serve the detail relevant to them, within a professional "corporate" aesthetic (earthy palette inspired by Australian First Nations and Indigenous design as the bank plans to expand its network across Australia).

> **Note:** `MIS271_A2_v2.pbix` (the final, most recent iteration of the group's file) is included as submitted. It captures the team's data connections and model; it does not currently contain rendered dashboard screenshots, so none are reproduced here — see the [Limitations](#limitations--notes) section below.

## Case Study 3 — MediMart Health Retail: Enterprise Data Warehouse Architecture & Dimensional Model

**Scenario:** MediMart operates six disconnected source systems (Point of Sale, Dispensary Management, Shopify, Salesforce, SAP, and MYOB) across its retail and dispensary business. The brief: design a data warehouse architecture and star-schema dimensional model for a Retail Analytics Initiative, addressed to IT leads, data engineers and BI analysts.

**What this covers:**
- **Hybrid ELT/ETL architecture** — ingestion cadence tuned per source (15–30 min micro-batches for POS/Shopify, nightly for SAP/Salesforce/DMS, monthly for MYOB/Finance), staging (deduplication, validation, integrity checks), raw storage with full audit history, and a transformation layer handling SKU/ICD-10 reconciliation, slowly changing dimensions (SCDs) and health-data de-identification.
- **Commercial vs. Health & Compliance data marts**, separated for privacy (Privacy Act/APP compliance) with their own audit trails and role-based access.
- **Star-schema dimensional model** — a single `FACT_SALES` grain (one row per line item per transaction per channel) surrounded by eleven dimensions: `DIM_PRODUCT`, `DIM_CUSTOMER`, `DIM_STORE`, `DIM_STAFF`, `DIM_PHARMACIST`, `DIM_DISPENSARY`, `DIM_SUPPLIER`, `DIM_CAMPAIGN`, `DIM_OFFER`, `DIM_CHANNEL` and `DIM_DATE`.
- **Governance layer** covering privacy & consent, role-based access, audit & compliance (e.g. S8 drug real-time auditing), and data quality/master-data reconciliation across POS, SAP and Shopify SKUs.

### Visuals

**Data warehouse architecture (source systems → governance)**
![MediMart data warehouse architecture](assets/a3-data-warehouse-architecture.png)

**Star-schema dimensional model**
![MediMart dimensional model](assets/a3-dimensional-model.png)

## Tech Stack

- **Power BI Desktop** — data modelling, DAX measures, report/dashboard design
- **Power Query (M)** — data ingestion and transformation
- **Microsoft Excel** — data profiling, cleaning and exploratory charting (AT1)
- **draw.io** — data warehouse architecture and dimensional model diagrams (A3)

## Repository Structure

```
README.md
LICENSE
dashboards/
  AT1/   AGS data cleaning workbook + Power BI companion file
  A2/    Altano Bank Power BI data model/report file
  A3/    MediMart data warehouse report (.docx) and presentation (.pptx)
assets/  Dashboard and diagram screenshots used in this README
```

> `.pbix` files require [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (free) to open and explore interactively — GitHub will only show them as downloadable binaries.

## Limitations & Notes

- The AT1 docx (`dashboards/AT1/Rafael_Rattu_MIS271_AT1.docx`) is the final submitted report; its embedded figures are the source of the AT1 screenshots above.
- For A2 (Altano Bank), only the Power BI file as submitted by the group is available in this workspace — a standalone written report with dashboard screenshots could not be located, so no Altano Bank dashboard screenshots are included. The `.pbix` file itself is included for transparency.
- Large supporting raw/cleaned transactional datasets for A2 (several MB–tens of MB) were excluded to keep the repository lightweight; the Power BI file retains its own embedded data model.
- Draft iterations of the AT1 workbook (V1–V6), lecture slides, practical workshop files and assessment rubrics were excluded as they are coursework scaffolding rather than final deliverables.

## Author

**Rafael Justin Rattu** — Business Analytics, Deakin University
