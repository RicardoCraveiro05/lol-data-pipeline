# LoL Data Pipeline

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-Core-FF694B?logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

**Português** | [English](README.en.md)

Pipeline de dados de League of Legends, da API da Riot a um painel no Power BI.

> **EN:** End-to-end League of Legends data pipeline (Riot API → Python → Supabase/PostgreSQL → dbt → Power BI), built with a medallion architecture and a star schema.

![Painel de desempenho do jogador](docs/painel.png)

## O que é

Projeto de engenharia de dados feito do zero. Ele coleta partidas pela API oficial da Riot, organiza os dados em camadas Bronze, Silver e Gold e entrega um modelo estrela para análise. O painel responde perguntas como: quais campeões rendem mais, como o win rate muda a cada patch e como evoluem KDA, farm e visão.

## Destaques

- **Ingestão idempotente:** rodar de novo não duplica partidas.
- **Arquitetura em medalhão** no PostgreSQL (Supabase, plano gratuito).
- **dbt com testes** de unicidade e de integridade referencial entre fatos e dimensões.
- **Modelo estrela:** 7 dimensões e 2 fatos.
- **Segredos fora do repositório:** o `.env` não vai para o Git, e o `.env.example` traz só os nomes.
- **Decisões e problemas documentados** em [docs/decisoes.md](docs/decisoes.md).

## Como funciona

```mermaid
flowchart LR
    A[Riot API<br/>partidas] -->|JSON bruto| C[Python<br/>ingestão]
    B[Data Dragon<br/>campeões, itens, runas] -->|JSON bruto| C
    C --> D[(Supabase / PostgreSQL<br/>bronze)]
    D -->|limpeza e tipagem| E[dbt<br/>silver]
    E -->|modelo estrela| F[dbt<br/>gold]
    F --> G[Power BI]
```

| Camada | Schema | O que guarda |
|---|---|---|
| Bronze | `bronze` | JSON bruto das partidas e do catálogo (Data Dragon), sem tratamento |
| Silver | `silver` | Dados limpos e tipados, um model de staging por entidade |
| Gold | `gold` | Modelo estrela: 7 dimensões e 2 fatos |

## Exemplo de consulta

Win rate e KDA por campeão para um jogador, direto na Gold:

```sql
select c.champion_name,
       count(*)                          as jogos,
       round(100.0 * avg(f.win::int), 1) as win_rate_pct,
       round(avg(f.kda), 2)              as kda_medio
from gold.fact_match_participant f
join gold.dim_champion c using (champion_id)
join gold.dim_player p using (puuid)
where p.riot_id_name = 'SeuNome'
group by c.champion_name
order by jogos desc
limit 10;
```

## Stack

| Ferramenta | Papel |
|---|---|
| Python (`requests`, `psycopg2`) | Ingestão da Riot API e do Data Dragon |
| Supabase (PostgreSQL) | Armazenamento das três camadas |
| dbt Core | Transformação e testes de qualidade |
| Power BI (DAX) | Modelo semântico e painel |

## Estrutura

```
ingestion/   Python: Riot API e Data Dragon para a Bronze
dbt/         Models da Silver e da Gold, seed, macro e testes
powerbi/     Capturas e notas do painel
docs/        Arquitetura, modelo de dados e decisões
.env.example Nomes das variáveis de ambiente (sem valores)
```

## Como rodar

Requisitos: Python 3.13 (versão em que o projeto foi testado), um projeto no Supabase e uma chave da Riot API.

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
- A Gold guarda os 10 jogadores de cada partida, então o painel filtra pelo jogador acompanhado.

Detalhes em [docs/modelo-dados.md](docs/modelo-dados.md).

## Desafios e aprendizados

- **BigQuery para Supabase:** o uso permanente do BigQuery exigia cartão. Migrei para PostgreSQL mantendo as camadas e o dbt.
- **Segredos:** uma checagem com `git grep` antes do push mostrou valores no `.env.example`. O commit foi reescrito antes de qualquer envio.
- **Mensagens de erro genéricas** escondiam a causa real. O script de ingestão passou a mostrar endereço, status e resposta da Riot.
- **dbt e versão do Python:** o dbt não rodava no Python 3.15, e o ambiente foi recriado com o 3.13.

Os motivos de cada decisão estão em [docs/decisoes.md](docs/decisoes.md).

## Limitações conhecidas

- O plano gratuito do Supabase tem 500 MB, então o volume de dados é controlado pelo número de partidas guardadas.
- A chave de desenvolvimento da Riot expira a cada 24 horas.
- A atualização do Power BI é manual, pelo Desktop.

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
