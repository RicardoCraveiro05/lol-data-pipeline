# Arquitetura

Pipeline de dados de League of Legends, da API da Riot a um painel no Power BI, em camadas Bronze, Silver e Gold. Atualizado em dezembro de 2026.

## Fluxo

```mermaid
flowchart LR
    A[Riot API<br/>partidas] -->|JSON bruto| C[Python<br/>ingestão]
    B[Data Dragon<br/>campeões, itens, runas] -->|JSON bruto| C
    C --> D[(Supabase / PostgreSQL<br/>bronze)]
    D -->|limpeza e tipagem| E[dbt<br/>silver]
    E -->|modelo estrela| F[dbt<br/>gold]
    F --> G[Power BI]
    H[GitHub Actions<br/>planejado] -.-> C
    H -.-> E
```

## Camadas

| Camada | Schema | Conteúdo | Quem produz |
|---|---|---|---|
| Bronze | `bronze` | JSON bruto das partidas (`matches_raw`) e do Data Dragon (`ddragon_raw`) | Scripts Python |
| Silver | `silver` | Dados limpos e tipados, um model de staging por entidade (views) | dbt |
| Gold | `gold` | Modelo estrela: 7 dimensões e 2 fatos (tabelas) | dbt |

## Componentes

- **Ingestão (`ingestion/`):** `ingest_matches.py` resolve o `puuid` pelo Riot ID, lista as últimas partidas, baixa as que ainda não estão na Bronze e grava o JSON bruto. `ingest_ddragon.py` baixa o catálogo da versão mais recente do Data Dragon.
- **Transformação (`dbt/`):** models da Silver (`stg_match`, `stg_participant`, `stg_champion`, `stg_item`, `stg_rune`) e da Gold, um seed de filas e testes de unicidade e de integridade referencial.
- **Consumo (`powerbi/`):** modelo semântico em modo Importar sobre a Gold, com medidas em DAX e um painel desenhado em tema escuro e claro.
- **Orquestração:** a execução diária (ingestão e `dbt build`) com GitHub Actions é a próxima etapa. Ela também evita a pausa do Supabase por inatividade.

## Status

| Etapa | Situação |
|---|---|
| Repositório e estrutura de pastas | Concluído |
| Projeto Supabase e schemas | Concluído |
| Ingestão de partidas (Bronze) | Concluído |
| Ingestão do Data Dragon (Bronze) | Concluído |
| dbt: configuração e conexão | Concluído |
| dbt: Silver | Concluído |
| dbt: Gold (dimensões, fatos e testes) | Concluído |
| Power BI: conexão, relacionamentos e medidas | Concluído |
| Power BI: desenho do painel (tema escuro e claro) | Concluído |
| GitHub Actions (execução diária) | Pendente |
| Fase 2: timeline, eventos e mapa interativo | Pendente |
| Rank (`fact_rank_snapshot`) | Pendente |

## Limites conhecidos

- Supabase gratuito: 500 MB de banco e pausa após 7 dias sem atividade.
- Chave de desenvolvimento da Riot: expira em 24 horas e tem limite de cerca de 100 requisições a cada 2 minutos.
- A atualização do Power BI é manual, pelo Desktop.
