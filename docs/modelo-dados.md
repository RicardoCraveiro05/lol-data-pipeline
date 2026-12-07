# Decisões de arquitetura

Registro das decisões do projeto, com o contexto e o motivo de cada uma, e dos problemas encontrados no caminho. Atualizado em dezembro de 2026.

## 1. Supabase (PostgreSQL) no lugar do BigQuery

- **Contexto:** o desenho inicial previa BigQuery no plano gratuito.
- **Problema:** o uso permanente do BigQuery exige conta de faturamento com cartão. O modo sandbox dispensa o cartão, mas expira as tabelas em 60 dias e restringe recursos como DML, que o dbt usa em models incrementais.
- **Decisão:** usar o Supabase (PostgreSQL) no plano gratuito, que não exige cartão. A conexão usa o pooler em modo session, que funciona em IPv4.
- **Consequências:** limite de 500 MB por projeto (o volume é controlado pelo número de partidas guardadas) e pausa do projeto após 7 dias sem atividade (a execução diária planejada com GitHub Actions evita isso). A arquitetura em camadas e o dbt não mudaram: os datasets viraram schemas.

## 2. Arquitetura em medalhão (Bronze, Silver, Gold)

- **Bronze:** JSON bruto, sem tratamento, com data de ingestão. É o histórico imutável.
- **Silver:** dados limpos e tipados, um model de staging por entidade, materializado como view.
- **Gold:** modelo estrela, materializado como tabela, para consumo no Power BI.
- **Motivo:** separar ingestão, limpeza e modelagem permite reprocessar tudo a partir da Bronze sem nova chamada à API.

## 3. API oficial da Riot em vez de web scraping

- **Decisão:** buscar as partidas pela API oficial (account-v1 e match-v5) e o catálogo de campeões, itens e runas pelo Data Dragon, em pt_BR.
- **Motivo:** a API entrega o JSON completo de cada partida de forma estável. Scraping seria frágil e mais lento.
- **Cuidados:** a chave de desenvolvimento expira a cada 24 horas e tem limite de requisições (cerca de 100 a cada 2 minutos), então o script espera entre as chamadas. Uma automação diária exige uma chave pessoal registrada no portal da Riot.

## 4. Ingestão idempotente

- `bronze.matches_raw` usa `match_id` como chave primária, e o script só baixa as partidas que ainda não estão lá. Rodar a ingestão várias vezes não duplica dados.
- `bronze.ddragon_raw` usa `(resource, version)` como chave, então uma nova linha só entra quando sai um patch novo.

## 5. Escopo da Gold: os 10 jogadores de cada partida

- **Decisão:** a Gold guarda os 10 participantes de cada partida, e não só os jogadores acompanhados.
- **Motivo:** os 10 já vêm dentro do mesmo JSON, então guardá-los não aumenta o volume da Bronze. Isso permite análises de meta (win rate por campeão, por patch) além do desempenho individual.
- **Consequência:** sem filtro de jogador, o win rate fica perto de 50%, porque toda partida tem um time vencedor e um perdedor. O painel precisa de uma segmentação de jogador de seleção única.

## 6. Datas no fuso de São Paulo

- O horário das partidas vem em UTC. Uma partida às 22h no Brasil cairia no dia seguinte, e por isso as chaves de data (`date_key`) são calculadas em `America/Sao_Paulo`.

## 7. Convenções do dbt

- **Macro `generate_schema_name`:** faz os models caírem exatamente em `silver` e `gold`. Sem ela, o dbt junta o schema padrão com o do model e cria `silver_silver` e `silver_gold`.
- **`profiles.yml` sem segredos:** lê host, usuário e senha de variáveis de ambiente (`env_var`), então pode ir para o repositório.
- **Execução:** sempre de dentro da pasta `dbt`, com `--profiles-dir .`. O dbt não lê o `.env`, então as variáveis são carregadas na sessão antes.
- **Testes:** `unique` e `not_null` nas chaves, e `relationships` entre fatos e dimensões. Para itens e runas a severidade é de aviso, porque partidas antigas podem usar itens e runas que saíram do catálogo atual.

## 8. Power BI

- **Modo Importar**, com as 9 tabelas do schema `gold`. Bronze e Silver ficam fora do modelo.
- **Relacionamentos** todos muitos para um, com filtro em direção única. Data, patch e fila chegam aos participantes pelo `fact_match`, evitando caminhos duplicados. Os itens (`item_0` a `item_6`) ficam sem relacionamento nesta fase, porque são sete chaves para a mesma dimensão.
- **Medidas:** o KDA agregado usa a razão das somas, e não a média das razões por linha. As métricas por minuto usam os minutos jogados, calculados a partir dos participantes com `RELATED`, para respeitar os filtros.
- **Atualização manual pelo Desktop:** o serviço do Power BI não confia na autoridade certificadora do Supabase, e a atualização agendada exigiria um gateway local. Para este projeto, a atualização é feita no Desktop.

## 9. Segredos fora do repositório

- O repositório é público. Chaves e senhas ficam em um `.env` local, ignorado pelo Git, e o `.env.example` traz só os nomes das variáveis. Arquivos do Power BI com dados importados (`.pbix`) também ficam fora do Git.

## 10. Fase 2

- `fact_timeline_minute` e `fact_rank_snapshot` ficam para a segunda fase, junto com o mapa interativo. A timeline é muito maior por partida e vai exigir extrair só o necessário para caber nos 500 MB.

## Problemas encontrados e lições

| Problema | Causa | Solução e lição |
|---|---|---|
| BigQuery exigia cartão | Uso permanente exige faturamento | Migração para Supabase mantendo camadas e dbt |
| Riot API "recusava a chave" | O script usava a mesma mensagem para 401, 403 e 404, e o Riot ID no `.env` estava com texto de comando colado | O script passou a mostrar endereço, status e resposta. Mensagens de erro genéricas escondem a causa |
| `KeyError` ao ler a chave | O script lê o `.env`, e não o `.env.example` | Criar o `.env` a partir do exemplo e usar `load_dotenv(override=True, encoding="utf-8-sig")` |
| Valores reais no `.env.example` | O arquivo foi commitado com valores | Uma checagem com `git grep` antes do push pegou o erro, e o commit foi reescrito com `--amend` antes de qualquer envio |
| dbt não rodava | O Python 3.15 era novo demais para uma dependência do dbt | Ambiente virtual com Python 3.13 |
| `value of 'models' is not a list` | Arquivos de configuração dentro de `models/gold`, que o dbt lê como schema | Manter `dbt_project.yml` e `profiles.yml` na raiz da pasta `dbt` |
| Power BI: host desconhecido | O campo Servidor tinha texto de exemplo | Copiar o host direto do `.env` |
| Power BI: certificado inválido | O Windows não confia na CA do Supabase | Instalar o certificado nas autoridades raiz confiáveis |
| Power BI: relacionamentos ambíguos | Fatos em muitos para muitos e dimensões com dois caminhos | Fato de participantes ligado ao `fact_match` em muitos para um, e remoção das ligações duplicadas |
