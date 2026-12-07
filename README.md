# LoL Data Pipeline

Pipeline de dados de League of Legends, de ponta a ponta: da API da Riot a um painel no Power BI, com camadas Bronze, Silver e Gold e modelo estrela.

> **EN:** End-to-end League of Legends data pipeline (Riot API → Python → Supabase/PostgreSQL → dbt → Power BI), built with a medallion architecture and a star schema.

![Painel de desempenho do jogador](docs/painel.png)

## Visão geral

```mermaid
flowchart LR
    A[Riot API<br/>partidas] --> C[Python<br/>ingestão]
    B[Data Dragon<br/>campeões, itens, runas] --> C
    C --> D[(Supabase / PostgreSQL<br/>bronze)]
    D --> E[dbt<br/>silver]
    E --> F[dbt<br/>gold, modelo estrela]
    F --> G[Power BI]
```

| Camada | Schema | O que guarda |
|---|---|---|
| Bronze | `bronze` | JSON bruto das partidas e do catálogo (Data Dragon), sem tratamento |
| Silver | `silver` | Dados limpos e tipados, um model de staging por entidade |
| Gold | `gold` | Modelo estrela: 7 dimensões e 2 fatos |

## Stack

Python (`requests`, `psycopg2`) · Supabase (PostgreSQL) · dbt Core · Power BI (DAX)

## Estrutura

```
ingestion/   Python: Riot API e Data Dragon para a Bronze
dbt/         Models da Silver e da Gold, seed, macro e testes
powerbi/     Capturas e notas do painel
docs/        Arquitetura, modelo de dados e decisões
.env.example Nomes das variáveis de ambiente (sem valores)
```

## Como rodar

Requisitos: Python 3.13 (o dbt ainda não funcionou no 3.15), um projeto no Supabase e uma chave da Riot API.

1. Crie o ambiente e instale as dependências:
   ```powershell
   python -m venv .venv313
   .\.venv313\Scripts\Activate.ps1
   python -m pip install -r ingestion/requirements.txt -r dbt/requirements.txt
   ```
2. Copie `.env.example` para `.env` e preencha os valores. O `.env` não vai para o Git.
3. No SQL Editor do Supabase, crie os schemas `bronze`, `silver` e `gold`, e as tabelas `bronze.matches_raw` (`match_id` text PK, `payload` jsonb, `ingested_at`) e `bronze.ddragon_raw` (`resource`, `version`, `payload` jsonb, `ingested_at`, PK em `resource` + `version`).
4. Ingestão:
   ```powershell
   python ingestion/ingest_matches.py
   python ingestion/ingest_ddragon.py
   ```
5. Transformação (o dbt não lê o `.env` sozinho: carregue as variáveis na sessão antes):
   ```powershell
   cd dbt
   dbt build --profiles-dir .
   ```

## Modelo de dados

- **Fatos:** `fact_match` (1 por partida) e `fact_match_participant` (1 por jogador por partida, com `kda` e `cs_per_min`).
- **Dimensões:** `dim_player`, `dim_champion`, `dim_item`, `dim_rune`, `dim_queue`, `dim_patch` e `dim_date`.
- Testes de unicidade e de integridade referencial entre fatos e dimensões.

Detalhes em [docs/modelo-dados.md](docs/modelo-dados.md).

## Decisões de arquitetura

Por que Supabase em vez de BigQuery, por que a API oficial em vez de scraping, ingestão idempotente e os limites do plano gratuito: [docs/decisoes.md](docs/decisoes.md).

## Roadmap

- [x] Ingestão de partidas e do Data Dragon (Bronze)
- [x] dbt: Silver e Gold com testes
- [x] Modelo semântico no Power BI e desenho do painel (tema escuro e claro)
- [ ] Automação diária com GitHub Actions
- [ ] Fase 2: timeline das partidas, eventos e mapa interativo
- [ ] Rank (`fact_rank_snapshot`)

## Aviso

Este projeto não é endossado pela Riot Games e não reflete as opiniões de ninguém envolvido oficialmente na produção ou gestão de propriedades da Riot Games. Riot Games e todas as propriedades associadas são marcas registradas da Riot Games, Inc.

## Licença

MIT
