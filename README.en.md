# LoL Data Pipeline

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-Core-FF694B?logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

[Português](README.md) | **English**

End-to-end League of Legends data pipeline, from the Riot API to a Power BI dashboard.

![Player performance dashboard](docs/painel.png)

## What it is

A data engineering project built from scratch. It collects matches from the official Riot API, organizes the data into Bronze, Silver and Gold layers, and delivers a star schema for analysis. The dashboard answers questions such as which champions perform best, how win rate changes with each patch, and how KDA, farm and vision evolve.

## Highlights

- **Idempotent ingestion:** re-running it never duplicates matches.
- **Medallion architecture** on PostgreSQL (Supabase, free tier).
- **dbt with tests:** uniqueness and referential integrity between facts and dimensions.
- **Star schema:** 7 dimensions and 2 fact tables.
- **Secrets kept out of the repository:** `.env` is not tracked, and `.env.example` lists variable names only.
- **Decisions and problems documented** in [docs/decisoes.md](docs/decisoes.md) (in Portuguese).

## How it works

```mermaid
flowchart LR
    A[Riot API<br/>matches] -->|raw JSON| C[Python<br/>ingestion]
    B[Data Dragon<br/>champions, items, runes] -->|raw JSON| C
    C --> D[(Supabase / PostgreSQL<br/>bronze)]
    D -->|cleaning and typing| E[dbt<br/>silver]
    E -->|star schema| F[dbt<br/>gold]
    F --> G[Power BI]
```

| Layer | Schema | What it holds |
|---|---|---|
| Bronze | `bronze` | Raw JSON of matches and of the catalog (Data Dragon), untouched |
| Silver | `silver` | Clean, typed data, one staging model per entity |
| Gold | `gold` | Star schema: 7 dimensions and 2 fact tables |

## Query example

Win rate and KDA by champion for one player, straight from Gold:

```sql
select c.champion_name,
       count(*)                          as games,
       round(100.0 * avg(f.win::int), 1) as win_rate_pct,
       round(avg(f.kda), 2)              as avg_kda
from gold.fact_match_participant f
join gold.dim_champion c using (champion_id)
join gold.dim_player p using (puuid)
where p.riot_id_name = 'YourName'
group by c.champion_name
order by games desc
limit 10;
```

## Stack

| Tool | Role |
|---|---|
| Python (`requests`, `psycopg2`) | Ingestion from the Riot API and Data Dragon |
| Supabase (PostgreSQL) | Storage for the three layers |
| dbt Core | Transformation and data quality tests |
| Power BI (DAX) | Semantic model and dashboard |

## Repository structure

```
ingestion/   Python: Riot API and Data Dragon into Bronze
dbt/         Silver and Gold models, seed, macro and tests
powerbi/     Dashboard screenshots and notes
docs/        Architecture, data model and decisions (in Portuguese)
.env.example Environment variable names (no values)
```

## Getting started

Requirements: Python 3.13 (the version the project was tested on), a Supabase project and a Riot API key.

1. Create the environment and install dependencies:
   ```powershell
   python -m venv .venv313
   .\.venv313\Scripts\Activate.ps1
   python -m pip install -r ingestion/requirements.txt -r dbt/requirements.txt
   ```
2. Copy `.env.example` to `.env` and fill in the values. `.env` is never committed.
3. In the Supabase SQL Editor, create the `bronze`, `silver` and `gold` schemas, and the tables `bronze.matches_raw` (`match_id` text PK, `payload` jsonb, `ingested_at`) and `bronze.ddragon_raw` (`resource`, `version`, `payload` jsonb, `ingested_at`, PK on `resource` + `version`).
4. Ingestion:
   ```powershell
   python ingestion/ingest_matches.py
   python ingestion/ingest_ddragon.py
   ```
5. Transformation (dbt does not read `.env` by itself: load the variables into the session first):
   ```powershell
   cd dbt
   dbt build --profiles-dir .
   ```

## Data model

- **Facts:** `fact_match` (one row per match) and `fact_match_participant` (one row per player per match, with `kda` and `cs_per_min`).
- **Dimensions:** `dim_player`, `dim_champion`, `dim_item`, `dim_rune`, `dim_queue`, `dim_patch` and `dim_date`.
- Gold keeps all 10 players of every match, so the dashboard filters by the tracked player.

Details in [docs/modelo-dados.md](docs/modelo-dados.md) (in Portuguese).

## Challenges and lessons

- **BigQuery to Supabase:** permanent BigQuery use required a credit card. I moved to PostgreSQL and kept the layers and dbt.
- **Secrets:** a `git grep` check before pushing found values in `.env.example`. The commit was rewritten before anything was sent.
- **Generic error messages** hid the real cause. The ingestion script now prints the URL, status and Riot's response.
- **dbt and Python version:** dbt would not run on Python 3.15, so the environment was rebuilt with 3.13.

The reasoning behind each decision is in [docs/decisoes.md](docs/decisoes.md) (in Portuguese).

## Known limitations

- The Supabase free tier has 500 MB, so data volume is controlled by the number of matches stored.
- The Riot development key expires every 24 hours.
- Power BI refresh is manual, from Desktop.

## Roadmap

- [x] Match and Data Dragon ingestion (Bronze)
- [x] dbt: Silver and Gold with tests
- [x] Power BI semantic model and dashboard design (dark and light themes)
- [ ] Daily automation with GitHub Actions
- [ ] Phase 2: match timeline, events and interactive map
- [ ] Rank (`fact_rank_snapshot`)

## Disclaimer

This project isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties, are trademarks or registered trademarks of Riot Games, Inc.

## License

MIT
