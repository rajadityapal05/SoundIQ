# SoundIQ — Music Store Analytics

SoundIQ is a PostgreSQL-based business intelligence project that analyzes music-store data using the Chinook sample database. It turns transactional data into practical insights about revenue, customers, tracks, albums, genres, and artists.

## Project Objectives

- Check the quality and consistency of the source data.
- Understand overall revenue and monthly performance.
- Identify high-value, loyal, and at-risk customers.
- Evaluate track, album, genre, and artist performance.
- Highlight business opportunities using SQL-based analysis.

## Repository Structure

```text
SoundIQ/
├── data/
│   └── raw/
│       └── chinook_postgresql.sql
├── sql/
│   ├── 01_data_quality.sql
│   ├── 02_revenue_intelligence.sql
│   ├── 03_customer_intelligence.sql
│   ├── 04_product_intelligence.sql
│   ├── 05_artist_intelligence.sql
│   └── 06_business_insights.sql
├── .gitignore
└── README.md
```

## Analysis Modules

| File | What it covers |
|---|---|
| `01_data_quality.sql` | Row counts, NULLs, duplicates, referential integrity, business rules, and invoice-total checks |
| `02_revenue_intelligence.sql` | Revenue KPIs, country and monthly revenue, month-over-month growth, customer contribution, genre and media-type revenue |
| `03_customer_intelligence.sql` | Purchase behaviour, recency/frequency/monetary scoring, and customer segmentation |
| `04_product_intelligence.sql` | Best-selling and never-purchased tracks, album/genre performance, catalog efficiency, and revenue concentration |
| `05_artist_intelligence.sql` | Artist revenue, catalog efficiency, customer reach, genre diversity, and catalog penetration |
| `06_business_insights.sql` | Business KPI summary, customer value tiers, at-risk customers, genre opportunities, and country-level insights |

## Tools and SQL Concepts

- **Database:** PostgreSQL
- **Dataset:** Chinook sample music-store database
- **SQL concepts:** joins, aggregate functions, subqueries, CTEs, CASE expressions, date functions, and window functions
- **Window functions:** `LAG()`, `NTILE()`, and `ROW_NUMBER()`
- **Other techniques:** conditional aggregation and string aggregation

## Getting Started

### 1. Create the database

Install PostgreSQL, then open a terminal where `psql` is available. From the repository root, run:

```bash
psql -U postgres -f data/raw/chinook_postgresql.sql
```

The supplied dump drops and recreates the `chinook` database, then connects to it. Back up any existing database with that name before running this command, because its contents will be replaced.

### 2. Run the analysis

Run each script against the `chinook` database:

```bash
psql -U postgres -d chinook -f sql/01_data_quality.sql
psql -U postgres -d chinook -f sql/02_revenue_intelligence.sql
psql -U postgres -d chinook -f sql/03_customer_intelligence.sql
psql -U postgres -d chinook -f sql/04_product_intelligence.sql
psql -U postgres -d chinook -f sql/05_artist_intelligence.sql
psql -U postgres -d chinook -f sql/06_business_insights.sql
```

You can also open the scripts in pgAdmin or another PostgreSQL client and execute them individually.

## Example Business Questions

- How much revenue does the store generate, and how does it change month to month?
- Which countries and genres contribute the most revenue?
- Who are the most valuable customers?
- Which customers may be at risk of becoming inactive?
- Which tracks and artists perform best?
- Are there tracks in the catalog that have never been purchased?
- How concentrated is revenue among the top customers or tracks?

## Dataset

This project uses the **Chinook** sample database, which models a digital music store. It includes customers, invoices, invoice lines, tracks, albums, artists, genres, employees, and related entities. The dataset is provided for learning and analytical demonstration.

## Notes

- This repository contains SQL analysis scripts and the database seed file; it is not a web application.
- Customer segments and business categories are analytical rules used in the queries and can be adjusted for other business contexts.
- Results depend on the supplied Chinook dataset and should not be interpreted as live commercial music-store data.

## Future Improvements

- Add a dashboard using Power BI, Tableau, or Python.
- Add automated data-quality tests.
- Create reusable views for commonly used KPIs.
- Document query outputs with charts and business recommendations.

## Author

**Raj Aditya Pal**
