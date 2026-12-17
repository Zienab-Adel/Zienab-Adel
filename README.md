## Automated Financial Market Data Pipeline

An end-to-end automated data pipeline built by a 6-member team under the **Digital Egypt Pioneers Initiative (DEPI) — Data Engineering Track**. It collects, validates, transforms, loads, and analyzes daily stock market data (`OHLCV`) for **AAPL, MSFT, GOOGL, NVDA, and AMZN** from the **Twelve Data REST API**.

### My Role: API Ingestion & Extraction
I owned and engineered the ingestion layer (`ingestion/`) to reliably fetch raw market data before downstream transformation and loading:
* **Modular Architecture:** Built `config.py` (`.env` API key loading with fail-fast validation), `api_client.py` (HTTP requests, validation, retries), `extract.py` (multi-symbol extraction & logging), `data_storage.py` (raw JSON merging without duplicates), and `checkpoint.py` (per-symbol state tracking).
* **Validation & Retry Logic:** Validated JSON structure, HTTP `200`, API status, required keys (`meta`, `values`), non-empty payloads, and all 6 required fields—failing immediately on bad payloads while retrying transient errors (`429`, `500`, `502`, `503`, `504`, timeouts, connection errors) up to 4 attempts with exponential backoff (`60s` → `120s` → `240s`).
* **Incremental Extraction & Raw Layer Separation:** Read the last loaded date per symbol from checkpoints to request only new days, merged results into raw JSON files keyed by `datetime` to prevent duplicates, updated checkpoints only after a successful save, and kept raw JSON strictly separate from transformed data.

### Architecture & Tech Stack
* **Orchestration:** Apache Airflow `2.10.5` (`market_pipeline` DAG scheduled weekdays at `22:00 UTC` with 3 retries, exponential backoff, failure callbacks, and `pipeline_runs` logging).
* **Database:** PostgreSQL `16` with 3 schemas — `raw` (`raw_prices`), `staging` (`staging_prices`), and `analytics` (`dim_symbol`, `fact_daily_prices`, `fact_metrics`, `pipeline_runs`) using idempotent upserts.
* **Transformation & Testing:** Python, Pandas, NumPy (cleaning, deduplication, daily/cumulative returns, MA 7/30/90, 30-day rolling stats & z-score, annualized volatility, volume ratios) verified with `7/7` passing `pytest` unit tests.
* **Quality, Analytics & Viz:** 11 automated data-quality checks (`dq_checks.py`), 10 analytical SQL queries using CTEs & window functions (`analytics_queries.sql`), and interactive Plotly time-series charts (`visualize.py`).
* **Deployment & Collaboration:** Docker Compose (`airflow` on port `8080`, `postgres` on port `5433`), Git & GitHub (feature branches & pull requests).

### Links
* [Project Repository](https://github.com/Zienab-Adel/Automated-Financial-Market-Data-Pipeline)

---

#### 2. [MedPal — Medical Appointment Booking Web App](https://github.com/Zienab-Adel/MedPal)
A full-stack medical appointment booking web application built as the **DEPI Backend .NET Web Developer** graduation project.
* **My Role (Patient Module & Team Coordination):** Developed the complete patient module end-to-end and helped coordinate project progress across the team.
* **Tech Stack:** C#, ASP.NET MVC, Entity Framework (EF Core), SQL Server, HTML, CSS, JavaScript, Git/GitHub.
