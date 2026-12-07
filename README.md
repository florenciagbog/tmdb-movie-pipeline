# TMDB Movie Trending Data Pipeline

## Live Dashboard

**[Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzgxZjBmNDEtYWE1Ni00YmE4LTgwYzYtNjcwN2E4MzhlNTJlIiwidCI6IjMyYjI3ZjU0LTA5ZmItNDhhZi05YzE3LTBmOThhNWQ1OThiZiIsImMiOjh9)**

## Overview

This project is an end-to-end Data Engineering and Business Intelligence solution that ingests daily trending movie data from the TMDB API, stores raw JSON payloads in **Google BigQuery**, transforms them into an analytics-ready star schema, and delivers an interactive Power BI dashboard.

The pipeline runs fully automated on **Google Cloud**: a Cloud Run Job triggered every morning by Cloud Scheduler. It follows a layered architecture, separating raw ingestion, SQL transformations, and analytical reporting.

The project started on a local PostgreSQL database and was later migrated to Google Cloud. The original version is kept in `scripts/` and `sql/` for reference.

---

## Architecture

```mermaid
flowchart TD
    S[Cloud Scheduler<br/>daily 07:00 Europe/Rome] --> J[Cloud Run Job<br/>Python ETL]
    K[Secret Manager<br/>TMDB API key] --> J
    A[TMDB API] --> J

    subgraph BQ[BigQuery Data Warehouse]
        D[Raw Layer]
        E[Staging Layer]
        F[Analytics Layer]
    end

    J --> D
    D --> E
    E --> F

    F --> G[Power BI Semantic Model]
    G --> H[Interactive Dashboard]
```

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Programming | Python |
| Data warehouse | Google BigQuery |
| Transformations | SQL (GoogleSQL) |
| Orchestration | Cloud Scheduler + Cloud Run Jobs |
| Containerization | Docker |
| Secrets | Google Secret Manager |
| API | TMDB API |
| Visualization | Power BI |
| Version Control | Git & GitHub |

---

## Repository Structure

```
tmdb-movie-pipeline/
├── gcp/                      # Current version: BigQuery + Cloud Run
│   ├── pipeline/             # Python ingestion steps and orchestrator
│   ├── sql/ddl/              # Table definitions (created if missing on every run)
│   ├── sql/transforms/       # Transformations 20–26
│   ├── Dockerfile            # Image for the Cloud Run Job
│   ├── deploy.sh             # One-shot deployment: secret, job and daily schedule
│   └── migrate_postgres_to_bigquery.py   # One-off history migration
├── scripts/                  # Original version (PostgreSQL)
└── sql/                      # Original version (PostgreSQL)
```

Deployment and operations are documented in [`gcp/README.md`](gcp/README.md).

---

## Database Structure

### Raw Layer

| Table | Description |
|--------|-------------|
| `raw.tmdb_api_responses` | Raw JSON payloads retrieved from the TMDB trending API (one row per page, per snapshot). |
| `raw.tmdb_movie_videos` | Raw JSON payloads from the TMDB videos API (one row per movie). |

### Staging Layer

| Table | Description |
|--------|-------------|
| `staging.tmdb_movie_entries` | Flattened movie records with the original JSON payload. |
| `staging.tmdb_daily_metrics` | Cleaned daily rankings and extracted numeric metrics. |
| `staging.tmdb_movie_trailers` | Best YouTube trailer per movie (official trailers first). |

### Analytics Layer

| Table | Description |
|--------|-------------|
| `analytics.fact_daily_movie` | Daily fact table containing rankings, popularity, vote metrics, and rank movement. |
| `analytics.dim_movie` | Movie metadata (title, overview, release date, language, trailer, etc.). |
| `analytics.dim_genre` | Genre reference dimension. |
| `analytics.dim_language` | Language reference dimension. |
| `analytics.bridge_movie_genre` | Bridge table supporting the many-to-many relationship between movies and genres. |
| `analytics.dim_calendar` | Calendar dimension used for reporting and time intelligence. |
| `analytics.dim_snapshot` | Snapshot dimension used to select the reporting date in Power BI while remaining disconnected from the fact table. |

---

## ETL Pipeline

Each daily run executes these steps in order:

| Step | What it does |
|-----:|--------------|
| 1 | Fetch genres and languages from TMDB |
| 2 | Fetch the 5 pages of today's trending movies into the raw layer |
| 3 | `20_load_staging_tables.sql`, `21_load_dim_calendar.sql`, `22_load_dim_movie.sql` |
| 4 | Fetch videos for movies that don't have them yet |
| 5 | `26_load_staging_movie_trailers.sql`, `22_load_dim_movie.sql`, `23_load_bridge_movie_genre.sql`, `24_load_fact_table.sql`, `25_load_dim_snapshot.sql` |

---

## Pipeline Features

- Fully automated daily run on Google Cloud (no local machine needed)
- Serverless and pay-per-use: runs within the Google Cloud free tier
- Raw JSON storage for full traceability
- Layered warehouse architecture (Raw → Staging → Analytics)
- Idempotent loading using `MERGE`: safe to re-run on the same day
- Rank change tracking (previous rank, rank delta, new entry detection)
- Analytics-ready star schema
- Snapshot-based reporting for historical analysis
- API key stored in Secret Manager, never in code

---

## Power BI Dashboard

The dashboard is built using **Import Mode** on top of the BigQuery analytics layer and includes:

### Overview

- Daily KPIs
- Top Trending Movies
- Popularity analysis
- Rank movement insights
- Snapshot selector (defaults to the latest available snapshot)

### Movie Deep Dive

- Drillthrough page
- Historical ranking evolution
- Popularity trends over time
- Movie-level performance analysis

---

## Future Improvements

- **CI using GitHub Actions**  
  Automatically validate and redeploy the pipeline whenever new code is pushed.

- **Automated data quality checks**  
  Validate the loaded data to detect missing, duplicate, or inconsistent records.

- **Alerting on failed runs**  
  Send a notification when a daily Cloud Run execution fails.

- **Expand the warehouse**  
  Add additional TMDB entities such as cast, crew, and production companies.
