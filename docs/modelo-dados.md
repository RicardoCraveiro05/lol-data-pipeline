# Modelo de dados (camada Gold)

Modelo estrela construído com dbt a partir da Silver. Atualizado em dezembro de 2026.

## Fatos

| Tabela | Grão | Chave |
|---|---|---|
| `fact_match_participant` | 1 linha por jogador por partida | `participant_key` (`match_id` + `puuid`) |
| `fact_match` | 1 linha por partida | `match_id` |

`fact_timeline_minute` e `fact_rank_snapshot` ficam para a fase 2.

## Dimensões

| Tabela | Grão | Chave | Observação |
|---|---|---|---|
| `dim_player` | 1 por jogador | `puuid` | Riot ID (nome e tag) é atributo, porque muda |
| `dim_champion` | 1 por campeão | `champion_id` | Inclui `icon_url` do Data Dragon |
| `dim_item` | 1 por item | `item_id` | Tem uma linha "Sem item" (id 0) para o slot vazio |
| `dim_rune` | 1 por runa | `rune_id` | `is_keystone` indica a runa principal |
| `dim_queue` | 1 por fila | `queue_id` | Vem de um seed (CSV) do dbt |
| `dim_patch` | 1 por patch | `patch` (ex.: 26.21) | Derivada de `gameVersion` |
| `dim_date` | 1 por dia | `date_key` (AAAAMMDD) | Gerada pelo dbt, no fuso America/Sao_Paulo |

## Colunas principais

**`fact_match`:** `match_id`, `date_key`, `patch`, `queue_id`, `game_mode`, `game_start_ts`, `game_duration_sec`, `winning_team_id`.

**`fact_match_participant`:**
- Chaves: `participant_key`, `match_id`, `puuid`, `champion_id`, `queue_id`, `patch`, `date_key`, `keystone_rune_id`, `primary_style_id`, `sub_style_id`
- Contexto: `team_id`, `team_position`, `win`
- Medidas: `kills`, `deaths`, `assists`, `cs_total`, `gold_earned`, `damage_to_champions`, `vision_score`
- Itens: `item_0` a `item_6`
- Derivadas por linha: `kda` e `cs_per_min`

Razões agregadas (win rate, KDA médio) ficam como medidas DAX no Power BI, para não agregar médias de razões.

## Origem das dimensões

- `dim_player`, `dim_champion`, `dim_item`, `dim_rune`: JSON das partidas e Data Dragon.
- `dim_queue`: seed do dbt.
- `dim_date`: gerada pelo dbt a partir do intervalo de datas das partidas.
- `dim_patch`: derivada de `gameVersion` (por exemplo, `15.21.623` vira `15.21`).

## Qualidade dos dados (testes do dbt)

- `unique` e `not_null` nas chaves de todos os models.
- `relationships` de `fact_match_participant` e `fact_match` para campeão, fila, data, patch, jogador e partida (nível de erro).
- `relationships` para itens e para a runa principal em nível de aviso, porque partidas antigas podem usar itens e runas que saíram do catálogo atual.

## Escopo e decisões em aberto

- A Gold guarda os 10 jogadores de cada partida. O painel filtra pelo jogador acompanhado.
- Os itens (`item_0` a `item_6`) ficam como colunas na fato. Uma tabela ponte pode vir depois, para analisar builds.
- Histórico de campeões e itens: a fase 1 mantém só a versão mais recente do catálogo.
- Participação em abates (KP%) e % do dano da equipe exigem totais por equipe e partida, que ainda não estão na fato.
