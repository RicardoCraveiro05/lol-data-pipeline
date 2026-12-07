Architecture Decisions

A record of the project's architectural decisions, including the context and reasoning behind each choice, as well as the issues encountered along the way. Last updated: December 2026.

1. Supabase (PostgreSQL) Instead of BigQuery

Context: The initial design planned to use BigQuery's free tier.

Problem: Permanent BigQuery usage requires a billing account with a credit card. Sandbox mode does not require a card, but tables expire after 60 days and features such as DML, used by dbt incremental models, are restricted.

Decision: Use Supabase (PostgreSQL) on the free tier, which does not require a credit card. The connection uses the session-mode pooler, which supports IPv4.

Consequences: A 500 MB storage limit per project (volume is controlled by the number of stored matches) and automatic project pausing after 7 days of inactivity. The planned daily execution with GitHub Actions will prevent this. The layered architecture and dbt remained unchanged: datasets were replaced with schemas.

2. Medallion Architecture (Bronze, Silver, Gold)

Bronze: Raw JSON, without transformations, including the ingestion timestamp. This is the immutable history.

Silver: Cleaned and typed data, with one staging model per entity, materialized as views.

Gold: Star schema, materialized as tables, for Power BI consumption.

Reason: Separating ingestion, cleaning, and modeling makes it possible to reprocess everything from Bronze without making new API calls.

3. Official Riot API Instead of Web Scraping

Decision: Retrieve matches through the official API (account-v1 and match-v5) and the champions, items, and runes catalog through Data Dragon, using the pt_BR locale.

Reason: The API provides complete match JSON consistently. Web scraping would be more fragile and slower.

Considerations: The development API key expires every 24 hours and has a rate limit of approximately 100 requests every 2 minutes, so the script waits between requests. Daily automation requires a personal API key registered through the Riot Developer Portal.

4. Idempotent Ingestion

bronze.matches_raw uses match_id as its primary key, and the script only downloads matches that are not already stored. Running ingestion multiple times does not create duplicates.

bronze.ddragon_raw uses (resource, version) as its primary key, so a new row is inserted only when a new patch version is released.

5. Gold Layer Scope: All 10 Players per Match

Decision: Gold stores all 10 participants in each match, rather than only the tracked players.

Reason: All 10 participants are already included in the same JSON payload, so storing them does not increase Bronze storage volume. This enables meta-level analysis (win rate by champion and patch) in addition to individual performance analysis.

Consequence: Without a player filter, the overall win rate stays close to 50%, since every match has one winning team and one losing team. The dashboard therefore requires a single-select player slicer.

6. Dates in the São Paulo Time Zone

Match timestamps are provided in UTC. A match played at 10 PM in Brazil would otherwise fall on the following day. Therefore, date keys (date_key) are calculated using the America/Sao_Paulo time zone.

7. dbt Conventions

generate_schema_name macro: Ensures models are created directly in the silver and gold schemas. Without it, dbt combines the default schema with the model schema, creating silver_silver and silver_gold.

profiles.yml without secrets: Reads the host, username, and password from environment variables (env_var), allowing the file to be safely committed to the repository.

Execution: Always run dbt from inside the dbt directory, using --profiles-dir .. dbt does not read .env automatically, so environment variables must be loaded into the session beforehand.

Tests: unique and not_null tests on keys, and relationships tests between fact and dimension tables. For items and runes, test severity is set to warning because older matches may contain items and runes that are no longer part of the current catalog.

8. Power BI

Import mode, using the 9 tables from the gold schema. Bronze and Silver are excluded from the semantic model.

Relationships: All relationships are many-to-one, with single-direction filtering. Date, patch, and queue dimensions reach participants through fact_match, avoiding duplicate filter paths. Items (item_0 through item_6) remain disconnected at this stage because seven separate keys reference the same dimension.

Measures: Aggregated KDA uses the ratio of sums rather than the average of row-level ratios. Per-minute metrics use played minutes, calculated from participants with RELATED, to respect the applied filters.

Manual refresh through Power BI Desktop: Power BI Service does not trust the Supabase certificate authority by default, and scheduled refresh would require a local gateway. For this project, data refresh is performed through Desktop.

9. Secrets Outside the Repository

The repository is public. API keys and passwords are stored in a local .env file, which is ignored by Git. The .env.example file contains variable names only. Power BI files containing imported data (.pbix) are also excluded from Git.

10. Phase 2

fact_timeline_minute and fact_rank_snapshot are planned for the second phase, together with the interactive map. Timeline data is significantly larger per match and will require extracting only the necessary information to stay within the 500 MB storage limit.

Issues Encountered and Lessons Learned

Issue

Cause

Solution and Lesson

BigQuery required a credit card

Permanent usage requires billing

Migrated to Supabase while keeping the Medallion architecture and dbt

Riot API rejected the API key

The script used the same error message for 401, 403, and 404 responses, and the Riot ID in .env contained accidentally pasted command text

Updated the script to display the URL, status code, and response. Generic error messages can hide the real cause

KeyError when reading the API key

The script reads .env, not .env.example

Create .env from the example and use load_dotenv(override=True, encoding="utf-8-sig")

Actual values in .env.example

The file was committed with real credentials

A git grep check before pushing caught the issue, and the commit was rewritten using --amend before anything was pushed

dbt would not run

Python 3.15 was too new for one of dbt's dependencies

Recreated the virtual environment using Python 3.13

value of 'models' is not a list

Configuration files inside models/gold were being interpreted by dbt as schema configuration

Keep dbt_project.yml and profiles.yml at the root of the dbt directory

Power BI: unknown host

The Server field contained placeholder text

Copy the host directly from .env

Power BI: invalid certificate

Windows did not trust the Supabase CA

Install the certificate under Trusted Root Certification Authorities

Power BI: ambiguous relationships

Many-to-many fact relationships and dimensions with duplicate filter paths

Connect the participant fact table to fact_match using a many-to-one relationship and remove duplicate connections
