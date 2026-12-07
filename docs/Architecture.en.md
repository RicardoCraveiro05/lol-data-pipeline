Architecture

League of Legends data pipeline, from the Riot API to a Power BI dashboard, organized into Bronze, Silver, and Gold layers. Last updated: December 2026.

Data Flow

flowchart LR
    A[Riot API<br/>matches] -->|Raw JSON| C[Python<br/>ingestion]
    B[Data Dragon<br/>champions, items, runes] -->|Raw JSON| C
    C --> D[(Supabase / PostgreSQL<br/>bronze)]
    D -->|Cleaning and typing| E[dbt<br/>silver]
    E -->|Star schema| F[dbt<br/>gold]
    F --> G[Power BI]
    H[GitHub Actions<br/>planned] -.-> C
    H -.-> E

Layers

Layer

Schema

Content

Produced by

Bronze

bronze

Raw JSON from matches (matches_raw) and Data Dragon (ddragon_raw)

Python scripts

Silver

silver

Cleaned and typed data, with one staging model per entity (views)

dbt

Gold

gold

Star schema: 7 dimensions and 2 fact tables

dbt

Components

Ingestion (ingestion/): ingest_matches.py resolves the puuid from the Riot ID, retrieves recent matches, downloads those not yet stored in Bronze, and saves the raw JSON. ingest_ddragon.py downloads the catalog from the latest Data Dragon version.

Transformation (dbt/): Silver models (stg_match, stg_participant, stg_champion, stg_item, stg_rune) and Gold models, including a queue seed and uniqueness and referential integrity tests.

Consumption (powerbi/): Semantic model using Import mode over the Gold layer, with DAX measures and a dashboard designed in both dark and light themes.

Orchestration: Daily execution (ingestion and dbt build) using GitHub Actions is the next step. It will also prevent Supabase from pausing due to inactivity.

Status

Stage

Status

Repository and folder structure

Completed

Supabase project and schemas

Completed

Match ingestion (Bronze)

Completed

Data Dragon ingestion (Bronze)

Completed

dbt: configuration and connection

Completed

dbt: Silver

Completed

dbt: Gold (dimensions, facts, and tests)

Completed

Power BI: connection, relationships, and measures

Completed

Power BI: dashboard design (dark and light themes)

Completed

GitHub Actions (daily execution)

Pending

Phase 2: timeline, events, and interactive map

Pending

Rank (fact_rank_snapshot)

Pending

Known Limitations

Supabase Free Tier: 500 MB database storage and automatic pausing after 7 days of inactivity.

Riot Development API Key: Expires every 24 hours and has a rate limit of approximately 100 requests every 2 minutes.

Power BI refresh: Currently manual, performed through Power BI Desktop.
