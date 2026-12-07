Estado: concluída

# Persistência e jobs do backend

Pesquisa do ticket [#8](https://github.com/ThiagoPanini/lowprofile/issues/8) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta:** com que o backend guarda dados e roda trabalho em segundo plano?

Este arquivo informa e, no máximo, sugere. A decisão é do dono e acontece em outro ticket.

## Resposta curta

- **Banco:** a hipótese Postgres se sustenta. A versão 19 saiu em 19/11/2026; o Coolify oferece 18 (padrão), 17 e 16. O mesmo Postgres cobre dados, fila (`SKIP LOCKED`) e aviso entre processos (`LISTEN/NOTIFY`).
- **Acesso a dados:** a SQLAlchemy 2.1 é a série atual e a 2.0 entrou em manutenção; o driver padrão virou psycopg 3. A SQLModel segue em 0.0.x, com quebras entre releases, e funde tabela, borda e entidade numa classe, o contrário do que o requisito de clean architecture pede. O Alembic é a migração de referência. Há três formas de conviver com clean architecture (2.2); só a de modelo de persistência separado aceita domínio em dataclass congelada.
- **Jobs:** o arq está em "maintenance only mode". Celery e Dramatiq pedem broker (Redis ou RabbitMQ). Existe uma família viva de filas no próprio Postgres (Procrastinate, PgQueuer, Oban, Chancy, DBOS, e os modos Postgres de Taskiq, SAQ e Huey), com agendador embutido; três delas declaram enfileirar na mesma transação dos dados.
- **Cache e tempo real:** nada no MVP de duas contas exige Redis. Ele passa a se justificar quando a biblioteca de jobs escolhida o exigir, ou em escala (3 casos listados em 4.3).

## Como ler

- Cada afirmação traz o link da fonte primária ao lado.
- "Sem fonte primária" e "n/l" (não lido) marcam o que não foi confirmado na fonte; a seção 7 reúne tudo.
- Seções: 0. Retrato das bibliotecas, 1. Banco, 2. Acesso a dados, 3. Jobs, 4. Cache e tempo real, 5. Proporção e hábito do dono, 6. Sugestão, 7. Sem fonte primária.

## 0. Retrato das bibliotecas em 06/12/2026

Versões e datas lidas na API JSON do PyPI (`https://pypi.org/pypi/<pacote>/json`); estrelas, último push e licença lidos na API do GitHub (`gh api repos/<dono>/<repo>`), ambos em 06/12/2026. Estrela mede popularidade, não qualidade: está aqui só como sinal de tamanho de comunidade.

| Pacote | Última versão estável | Data | Python mínimo | Repo (estrelas, último push, licença) |
|---|---|---|---|---|
| [SQLAlchemy](https://pypi.org/project/SQLAlchemy/) | 2.1.10 (a série 2.0 segue recebendo correções: 2.0.59 no mesmo dia) | 04/12/2026 | 3.11 | [sqlalchemy/sqlalchemy](https://github.com/sqlalchemy/sqlalchemy): 12,3 mil, 06/12/2026, MIT |
| [SQLModel](https://pypi.org/project/sqlmodel/) | 0.0.50 | 13/11/2026 | 3.11 | [fastapi/sqlmodel](https://github.com/fastapi/sqlmodel): 18,8 mil, 05/12/2026, MIT |
| [Alembic](https://pypi.org/project/alembic/) | 1.20.1 | 22/10/2026 | 3.10 | [sqlalchemy/alembic](https://github.com/sqlalchemy/alembic): 4,5 mil, 02/12/2026, MIT |
| [psycopg](https://pypi.org/project/psycopg/) (v3) | 3.3.9 | 12/11/2026 | 3.10 | [psycopg/psycopg](https://github.com/psycopg/psycopg): 2,5 mil, 05/12/2026, LGPL-3.0 |
| [asyncpg](https://pypi.org/project/asyncpg/) | 0.32.0 | 06/10/2026 | 3.9 | [MagicStack/asyncpg](https://github.com/MagicStack/asyncpg): 8,1 mil, 08/10/2026, Apache-2.0 |
| [Piccolo](https://pypi.org/project/piccolo/) | 1.40.0 | 03/12/2026 | 3.10 | [piccolo-orm/piccolo](https://github.com/piccolo-orm/piccolo): 2,0 mil, 03/12/2026, MIT |
| [Tortoise ORM](https://pypi.org/project/tortoise-orm/) | 1.1.9 | 14/10/2026 | 3.10 | [tortoise/tortoise-orm](https://github.com/tortoise/tortoise-orm): 5,6 mil, 05/12/2026, Apache-2.0 |
| [Peewee](https://pypi.org/project/peewee/) | 4.5.3 | 07/10/2026 | 3.8 | [coleifer/peewee](https://github.com/coleifer/peewee): 12,0 mil, 06/12/2026, MIT |
| [Celery](https://pypi.org/project/celery/) | 5.7.0 | 05/11/2026 | 3.10 | [celery/celery](https://github.com/celery/celery): 29,3 mil, 05/12/2026, BSD-3-Clause |
| [Dramatiq](https://pypi.org/project/dramatiq/) | 2.2.1 | 02/09/2026 | 3.10 | [Bogdanp/dramatiq](https://github.com/Bogdanp/dramatiq): 5,3 mil, 10/11/2026, LGPL-3.0 |
| [arq](https://pypi.org/project/arq/) | 0.28.0 | 16/04/2026 | 3.9 | [python-arq/arq](https://github.com/python-arq/arq): 3,0 mil, 16/04/2026, MIT |
| [Taskiq](https://pypi.org/project/taskiq/) | 0.13.0 | 26/09/2026 | 3.10 | [taskiq-python/taskiq](https://github.com/taskiq-python/taskiq): 2,4 mil, 24/11/2026, MIT |
| [Procrastinate](https://pypi.org/project/procrastinate/) | 3.12.0 | 19/11/2026 | 3.11 | [procrastinate-org/procrastinate](https://github.com/procrastinate-org/procrastinate): 1,5 mil, 30/11/2026, MIT |
| [PgQueuer](https://pypi.org/project/pgqueuer/) | 2.3.1 | 04/12/2026 | 3.11 | [janbjorge/pgqueuer](https://github.com/janbjorge/pgqueuer): 1,6 mil, 06/12/2026, MIT |
| [Oban (Python)](https://pypi.org/project/oban/) | 0.8.0 | 16/11/2026 | 3.12 | [oban-bg/oban-py](https://github.com/oban-bg/oban-py): 0,3 mil, 02/12/2026, Apache-2.0 |
| [Chancy](https://pypi.org/project/chancy/) | 0.26.0 | 14/10/2026 | 3.11 | [TkTech/chancy](https://github.com/TkTech/chancy): 0,3 mil, 05/11/2026, MIT |
| [SAQ](https://pypi.org/project/saq/) | 0.26.5 | 29/10/2026 | 3.11 | [tobymao/saq](https://github.com/tobymao/saq): 0,9 mil, 20/11/2026, MIT |
| [RQ](https://pypi.org/project/rq/) | 3.0.1 | 28/11/2026 | 3.10 | [rq/rq](https://github.com/rq/rq): 10,7 mil, 05/12/2026, BSD |
| [Huey](https://pypi.org/project/huey/) | 3.5.4 | 01/11/2026 | n/d | [coleifer/huey](https://github.com/coleifer/huey): 6,1 mil, 05/11/2026, MIT |
| [APScheduler](https://pypi.org/project/APScheduler/) | 3.11.3 (a 4.0 segue em alfa: 4.0.0a6, de 27/04/2025) | 28/06/2026 | 3.8 | [agronholm/apscheduler](https://github.com/agronholm/apscheduler): 7,7 mil, 21/11/2026, MIT |
| [DBOS Transact](https://pypi.org/project/dbos/) | 3.7.0 | 24/11/2026 | 3.10 | [dbos-inc/dbos-transact-py](https://github.com/dbos-inc/dbos-transact-py): 1,7 mil, 04/12/2026, MIT |
| [Hatchet SDK](https://pypi.org/project/hatchet-sdk/) | 2.0.2 | 03/12/2026 | 3.11 | [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet): 8,4 mil, 06/12/2026, MIT |
| [Temporal SDK](https://pypi.org/project/temporalio/) | 1.37.0 | 24/11/2026 | 3.11 | n/d |
| [redis-py](https://pypi.org/project/redis/) | 8.2.0 | 23/11/2026 | 3.11 | n/d |
| [valkey-py](https://pypi.org/project/valkey/) | 6.2.0 | 12/10/2026 | 3.11 | n/d |

## 1. Banco

**Hipótese do ticket:** Postgres. **Resultado: a hipótese se sustenta nos fatos abaixo; nenhuma fonte a contesta para este produto.** O que a pesquisa acrescenta é qual versão e o que o Postgres passa a cobrir além de guardar dados.

### 1.1 Estado do Postgres em dezembro de 2026

- A versão maior atual é a **19**, lançada em **19/11/2026** (19.0); a **18** está na 18.7 e tem suporte até 14/11/2030; a 19, até 19/11/2031. Cada versão maior recebe 5 anos de suporte. Fonte: [política de versões](https://www.postgresql.org/support/versioning/) e [notas da 19](https://www.postgresql.org/docs/19/release-19.html).
- O seletor de imagens do Coolify lista **PostgreSQL 18, 17 e 16**, além das imagens Supabase, PostGIS e PGVector; a 19 não aparece na documentação lida em 06/12/2026. Fonte: [Coolify, PostgreSQL](https://coolify.io/docs/databases/postgresql).
- O Coolify cria o Postgres como banco de um clique, com volume persistente, URL interna e **backup agendado com envio a armazenamento compatível com S3**; a própria página avisa que o backup local mora no mesmo servidor do banco. Fonte: [Coolify, Databases](https://coolify.io/docs/databases).
- Novidades da 18 que pesam aqui: `uuidv7()` nativo (UUID ordenável no tempo, bom para chave primária), I/O assíncrono, colunas geradas virtuais e `OLD`/`NEW` em `RETURNING`. Fonte: [notas da 18](https://www.postgresql.org/docs/18/release-18.html).
- Novidades da 19 que pesam aqui: `REPACK (CONCURRENTLY)`, e o `NOTIFY` passou a acordar só os backends que escutam o canal ("Previously most backends were woken by NOTIFY"), o que barateia fila e tempo real por `LISTEN/NOTIFY`. Fonte: [notas da 19](https://www.postgresql.org/docs/19/release-19.html).
- A 19 **não** traz consulta de grafo (SQL/PGQ, `GRAPH_TABLE`): as notas não citam o recurso e as páginas `sql-create-property-graph` e `ddl-property-graphs` da documentação da 19 respondem 404 (conferido em 06/12/2026).

### 1.2 O que o produto pede e o que o Postgres entrega

| Necessidade do lowprofile | Recurso do Postgres | Fonte |
|---|---|---|
| Perfis, Momentos, reações e comentários com integridade | Tabelas relacionais, chaves estrangeiras, constraints | [Constraints](https://www.postgresql.org/docs/19/ddl-constraints.html) |
| Relações entre pessoas (quem segue quem) | Tabela de arestas; travessia de vários saltos com `WITH RECURSIVE` e detecção de ciclo (`CYCLE`) | [Queries WITH](https://www.postgresql.org/docs/19/queries-with.html) |
| Carga variável das Integrações (resposta do Spotify e do GitHub) | `jsonb` com índice GIN | [JSON Types](https://www.postgresql.org/docs/19/datatype-json.html) |
| Busca por nickname ou texto | Full-text search embutido | [Full Text Search](https://www.postgresql.org/docs/19/textsearch.html) |
| Fila de jobs sem outro serviço | `SELECT ... FOR UPDATE SKIP LOCKED`: a documentação diz que serve "to avoid lock contention with multiple consumers accessing a queue-like table" | [SELECT](https://www.postgresql.org/docs/19/sql-select.html) |
| Aviso entre processos (job novo, evento de tempo real) | `LISTEN`/`NOTIFY`, entregue só no commit; payload menor que 8000 bytes | [NOTIFY](https://www.postgresql.org/docs/19/sql-notify.html) |

Os arquivos de mídia dos Momentos (foto e vídeo) não entram nessa conta: o banco guarda os metadados; onde ficam os bytes é assunto de armazenamento de objetos, fora deste ticket.

### 1.3 Alternativas e onde cada uma perde ou ganha

- **SQLite.** O próprio projeto diz que serve a "most low to medium traffic websites" e que qualquer site abaixo de 100 mil acessos por dia "should work fine"; aceita um escritor por vez por arquivo ([Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html)). Em volume, sobra para duas contas. Perde em três pontos concretos: (a) no Coolify o SQLite é banco **experimental** ([Databases](https://coolify.io/docs/databases)); (b) API e worker em contêineres separados teriam de dividir o mesmo arquivo por volume; (c) tira da mesa toda a família de filas em Postgres da seção 3, e não tem `LISTEN/NOTIFY`.
- **MySQL e MariaDB.** São bancos de um clique no Coolify, com backup agendado ([Databases](https://coolify.io/docs/databases)). Atendem ao modelo relacional. Perdem porque as filas em banco vivas em Python (Procrastinate, PgQueuer, Oban, Chancy, DBOS) são todas feitas para Postgres (seção 3). Comparação de recursos SQL entre os dois bancos não foi aprofundada.
- **MongoDB.** Também é de um clique no Coolify. O produto é relacional por natureza (pessoa segue pessoa, reação pertence a Momento, comentário pertence a Momento e a pessoa), e o `jsonb` cobre a parte de documento. Não aprofundado.
- **Banco de grafo (Neo4j e afins).** Não está na lista de bancos de um clique do Coolify ([Databases](https://coolify.io/docs/databases)); entraria como Docker Compose próprio. O caso de uso que o justifica é travessia de muitos saltos em volume (recomendação de quem seguir, por exemplo), que o MVP de duas contas não tem; até lá, `WITH RECURSIVE` cobre. Preço e limites do Neo4j não foram levantados.

### 1.4 Proporção

- **Proporcional ao MVP:** um Postgres de um clique no Coolify, na mesma VPS, com backup agendado para fora do servidor. Um banco só para dados, fila e avisos.
- **Só se paga em escala:** réplica de leitura, pooler de conexões (PgBouncer), particionamento, banco gerenciado fora da VPS e banco de grafo. Preços de Postgres gerenciado não foram levantados neste ticket.

### 1.5 Fatos de pesquisas irmãs que tocam o banco

Registrados aqui sem reabrir a apuração; a fonte é a pesquisa irmã.

- No Coolify o Postgres é um contêiner com `pg_dump` por cron, **sem PITR**; as versões oferecidas são 18 (padrão), 17 e 16. Durante o rolling update duas versões do código convivem, então **toda migração precisa ser compatível com a versão anterior do código**. Fonte: [pesquisa de deploy no Coolify](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md).
- Se o login ficar no Next.js com Better Auth, ele ganha conexão própria ao mesmo Postgres e tabelas dele: o banco passa a ter **dois donos de DDL** (ver 2.4). Fonte: pesquisa irmã de autenticação, repassada pelo coordenador do mapa.
- Os termos do Spotify só permitem cache temporário, proíbem guardar o histórico indefinidamente e calcular ranking próprio; as URLs de capa de playlist vencem em menos de um dia. Consequência para o modelo de dados: os dados do Spotify são cache com validade, não acervo. Fonte: pesquisa irmã da Integração com o Spotify, repassada pelo coordenador do mapa.

## 2. Acesso a dados

### 2.1 Estado das opções

**SQLAlchemy.**
- A série **2.1 é a "Current Release"** (2.1.10, de 04/12/2026; a primeira beta saiu em 21/01/2026). A **2.0 virou a série "Maintenance"**, que "accepts a limited set of critical bug fixes"; a 1.4 e anteriores estão em EOL. Fonte: [página de download](https://www.sqlalchemy.org/download.html).
- O que muda da 2.0 para a 2.1, pela [guia de migração](https://docs.sqlalchemy.org/en/21/changelog/migration_21.html): Python mínimo 3.11; a dependência `greenlet` (exigida pelo asyncio) deixa de ser instalada por padrão e passa a vir só em `sqlalchemy[asyncio]`; **o driver padrão do Postgres passa de psycopg2 para psycopg 3** (URL `postgresql://`); suporte a `uuidv7()` do Postgres 18 em INSERT em lote; o autoflush da Session passa a ser incondicional.
- Com asyncio: "A single instance of AsyncSession is not safe for use in multiple, concurrent tasks"; lazy loading implícito falha ("no implicit IO is allowed"); a doc recomenda `expire_on_commit=False`. Fonte: [extensão asyncio](https://docs.sqlalchemy.org/en/21/orm/extensions/asyncio.html).
- A Session já é uma unidade de trabalho: guarda os objetos num identity map, mantém a transação aberta até commit ou rollback, e o flush "is known as the unit of work pattern". Fonte: [Session Basics](https://docs.sqlalchemy.org/en/21/orm/session_basics.html).

**SQLModel.**
- Está na **0.0.50** (13/11/2026) e segue na série 0.0.x; as notas de versão não trazem plano de 0.1 ou 1.0 nem declaração de estabilidade. Fonte: [notas de versão](https://sqlmodel.tiangolo.com/release-notes/).
- Releases 0.0.x trazem quebras: a 0.0.45 (21/09/2026) mudou o padrão de `datetime` para UTC com fuso e passou a rejeitar parâmetro ingênuo; a 0.0.50 tirou o Python 3.10. O suporte à SQLAlchemy 2.1 chegou na 0.0.48 (06/10/2026). Fonte: [notas de versão](https://sqlmodel.tiangolo.com/release-notes/). A dependência declarada é `SQLAlchemy<2.2.0,>=2.0.14` e `pydantic>=2.11.0` ([PyPI](https://pypi.org/project/sqlmodel/)).
- Define-se como "a thin layer on top of Pydantic and SQLAlchemy": a mesma classe é modelo SQLAlchemy e modelo Pydantic. A página inicial não cita migrações nem async. Fonte: [sqlmodel.tiangolo.com](https://sqlmodel.tiangolo.com/).
- Consequência para clean architecture: o que a SQLModel vende é fundir numa classe a tabela, o esquema de borda e a entidade. É o oposto do requisito "sem vazar ORM para o domínio". Dá para usá-la só dentro do adapter, como modelo de persistência, mas aí ela não entrega nada que a SQLAlchemy 2.1 já não entregue. (Leitura da pesquisa a partir da autodescrição acima; não é afirmação da documentação.)

**Alembic.**
- Versão 1.20.1 (22/10/2026), exige `SQLAlchemy>=2.0` ([PyPI](https://pypi.org/project/alembic/)). É a ferramenta de migração da própria SQLAlchemy.
- O autogenerate detecta tabela e coluna criadas ou removidas, mudança de nullable, índices, uniques nomeadas e FKs; **não detecta** renomeação de tabela nem de coluna, nem constraint sem nome. "autogenerate is not intended to be perfect. It is always necessary to manually review and correct the candidate migrations that autogenerate produces." Fonte: [Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html).

**Drivers.** psycopg 3 (3.3.9, 12/11/2026) atende sync e async e tem row factories, entre elas `class_row`, que devolve cada linha como instância de uma dataclass, com efeito na tipagem estática ([Row factories](https://www.psycopg.org/psycopg3/docs/advanced/rows.html)). asyncpg está na 0.32.0 (06/10/2026) e é só async.

**Outros ORMs vivos.**

| Opção | O que é | Migração | Onde perde para este projeto |
|---|---|---|---|
| [Piccolo](https://github.com/piccolo-orm/piccolo) 1.40.0 | "a modern, async query builder and ORM", com User model, autenticação, migrações e admin embutidos; Postgres e SQLite | Própria | Active record (`await band.save()`): o modelo é a classe da biblioteca; comunidade menor (2,0 mil estrelas) |
| [Tortoise ORM](https://tortoise.github.io/) 1.1.9 | ORM asyncio com "a familiar Django-like API"; Postgres via asyncpg | Própria desde a 1.0; o Aerich virou "legacy alternative" ([Migrations](https://tortoise.github.io/migration.html)) | Mesmo desenho de active record; só async |
| [Peewee](https://github.com/coleifer/peewee) 4.5.3 | ORM pequeno, "now with asyncio" | Extensão própria (não lida) | Active record; não lido além do repositório |

**SQL na mão, sem ORM.**
- psycopg 3 com `class_row` mais uma ferramenta de migração em SQL puro: [dbmate](https://github.com/amacneil/dbmate) (v2.38.2, 19/11/2026, MIT) ou [Atlas](https://github.com/ariga/atlas) (v1.4.0, 17/11/2026). O Atlas tem plano Starter gratuito ("limited inspection and diffing, limited database support") e Pro a **US$ 9 por desenvolvedor por mês**, mais US$ 59 por mês por projeto de CI/CD; as licenças contam também agentes de IA que rodam o Atlas no CI ([preços](https://atlasgo.io/pricing)).
- [aiosql](https://github.com/nackjicholson/aiosql) (consultas em arquivos `.sql`) segue ativo (push em 22/11/2026). [sqlc-gen-python](https://github.com/sqlc-dev/sqlc-gen-python) está parado: última release v1.3.0, de 22/01/2025. [encode/databases](https://github.com/encode/databases) foi arquivado.
- [pgroll](https://github.com/xataio/pgroll) (Apache-2.0, push em 14/11/2026) se apresenta como "PostgreSQL zero-downtime migrations made easy"; interessa por causa da convivência de duas versões no rolling update (1.5). Só a descrição do repositório foi lida.

**Repositório pronto.** [Advanced Alchemy](https://github.com/litestar-org/advanced-alchemy) 1.12.0 traz classes de repositório sync e async "for CRUD, filtering, pagination, and bulk operations on SQLAlchemy models". O repositório dela é tipado pelo modelo ORM, então não é, sozinho, um port de domínio.

### 2.2 Clean architecture: três formas de conviver com a SQLAlchemy

| Forma | Como é | Domínio fica livre de ORM? | Custo | Fonte |
|---|---|---|---|---|
| **A. Modelo declarativo é a entidade** | A classe de domínio herda de `DeclarativeBase` (ou é uma `SQLModel`) | Não | O menor; é o padrão dos tutoriais | Cosmic Python: "for simple cases, a decoupled domain model is harder work than a simple ORM/ActiveRecord pattern" ([cap. 2](https://www.cosmicpython.com/book/chapter_02_repository.html)) |
| **B. Mapeamento imperativo** | Classe de domínio simples; `Table` definida à parte; `registry.map_imperatively()` liga as duas no arranque. "The ORM imports the domain model, and not the other way around" | Nos imports, sim. Em tempo de execução, não: "The Mapper applies modifications directly to the user-defined class" | Mapeamento mantido à mão; a classe precisa ser mutável para a Session rastrear | [Imperative Mapping](https://docs.sqlalchemy.org/en/21/orm/mapping_styles.html), [cap. 2](https://www.cosmicpython.com/book/chapter_02_repository.html) |
| **C. Modelo de persistência separado** | `Table` (Core) ou classe ORM mora no adapter; funções explícitas traduzem linha para objeto de domínio e de volta | Sim, inclusive com `@dataclass(frozen=True)` | Código de tradução por entidade; sem identity map nem dirty tracking para o domínio: cada escrita é um comando explícito | SQLAlchemy Core é parte da mesma biblioteca; a tradução é código do projeto |

- Sobre dataclasses: no mapeamento declarativo nativo de dataclasses, "Currently not supported are the `frozen` and `slots` features" ([ORM e dataclasses](https://docs.sqlalchemy.org/en/21/orm/dataclasses.html)). Sobre mapear imperativamente uma dataclass `frozen=True` a documentação não diz nada: **sem fonte primária**.
- Quando não vale a camada: "if your app is a simple CRUD wrapper around a database, you don't need a domain model or a repository" ([cap. 2](https://www.cosmicpython.com/book/chapter_02_repository.html)). Clean architecture é requisito fechado do mapa, então isto fica como custo conhecido, não como opção.

### 2.3 Unidade de trabalho

- Definição usada em Python: a UoW é "our abstraction over the idea of atomic operations"; "SQLAlchemy already uses a UoW in the shape of the Session object", e o livro a embrulha para expor só iniciar, confirmar e descartar. Contras listados pelo próprio livro: o ORM talvez já dê atomicidade suficiente, e "You can go a long way just passing a session around". Fonte: [Cosmic Python, cap. 6](https://www.cosmicpython.com/book/chapter_06_uow.html).
- **Hipótese do dono a validar** (skill `panlabs-python-standards`, posição 9): sem Unit of Work; o adapter é dono da transação, uma por método do repositório; o que cruza armazenamentos paga compensação explícita. O gatilho de reabertura da própria skill é "invariante tudo-ou-nada single-store atravessando dois repositórios".
- **Onde a hipótese é testada no lowprofile:**
  1. Renovar o token de uma Integração e gravar o par novo de forma atômica (os refresh tokens vencem: Spotify em 6 meses, GitHub com uso único, segundo as pesquisas irmãs). Cabe num método de um repositório: a hipótese se sustenta.
  2. Publicar um Momento **e** enfileirar o processamento da mídia. Com fila no próprio Postgres e uma biblioteca que aceite a conexão da aplicação, as duas escritas cabem na mesma transação dentro do adapter (ver 3.3): a hipótese se sustenta. Com fila em Redis vira fluxo multi-store, e a skill já prevê o remédio (compensação, `claim → send → release`).
- Conclusão factual: nenhuma fonte lida obriga a UoW injetada no caso de uso. A posição do dono depende, no caso 2, de a fila morar no mesmo banco.

### 2.4 Migrações: onde o hábito do dono precisa de complemento

A skill do dono (posição 20) pede dono único do DDL, migrações na raiz do app, um head, e migração ligada no arranque sob lock. Dois fatos de pesquisas irmãs mexem nisso:

- **Rolling update.** Com duas versões do código no ar ao mesmo tempo, migrar no arranque só é seguro se cada migração for compatível com a versão anterior (expandir antes, contrair depois). O Alembic não verifica isso: a página do autogenerate não lista tal checagem ([Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)).
- **Dois donos de DDL.** Se o Better Auth criar tabelas no mesmo banco, o autogenerate do Alembic enxerga tabelas que não estão no `MetaData` do backend. A própria skill prevê a saída ("quem não é dono adota por baseline no-op mais teste de fidelidade"); o Alembic tem os ganchos `include_name` e `include_object` para deixar objetos alheios fora do autogenerate ([Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)); pôr o Better Auth num schema separado é outra saída, não apurada.

### 2.5 Sync ou async

Depende do framework web, que é o ticket #7. Fatos que valem para os dois lados: psycopg 3 serve aos dois modos; a SQLAlchemy async exige o extra `asyncio` e proíbe lazy loading implícito (2.1); asyncpg é só async.

### 2.6 Proporção

- **Proporcional ao MVP:** SQLAlchemy 2.1 com psycopg 3 e Alembic; um `MetaData`, um head de migração. A forma C custa código de tradução, mas o MVP tem poucas entidades.
- **Só se paga em escala:** ferramenta de migração sem downtime (pgroll), plano pago do Atlas, réplicas e roteamento de leitura.

## 3. Jobs

### 3.0 Fatos de base

- **Agendador sem biblioteca.** O Coolify tem Scheduled Tasks: roda um comando dentro do contêiner em execução, por expressão cron de cinco campos, com timeout; o despacho acontece a cada minuto; execução sobreposta da mesma tarefa é descartada; se o contêiner não estiver rodando, a execução é pulada; depois de 10 falhas seguidas com a primeira há mais de 24 horas, a tarefa é desativada. Fonte: [Scheduled tasks overview](https://coolify.io/docs/core/automation/scheduled-tasks/overview).
- **Dependências declaradas** (campo `requires_dist` do PyPI, 06/12/2026):
  - arq 0.28.0 exige `redis[hiredis]<6,>=4.2.0`, enquanto o redis-py está na 8.2.0; última release e último push em 16/04/2026.
  - Dramatiq 2.2.1 tem extras `rabbitmq` e `redis`; nenhum de Postgres.
  - Celery 5.7.0 depende de `kombu>=5.7.0`; extras `redis`, `sqs`, `sqlalchemy` (via kombu), entre outros.
  - Taskiq 0.13.0 é o núcleo; os brokers vêm em pacotes à parte: `taskiq-redis` 1.2.4 (28/09/2026) e `taskiq-postgres` 0.11.0 (29/11/2026, drivers asyncpg, psycopg, psqlpy ou aiopg). O `taskiq-pg` parou na 0.2.0 (06/03/2025).
  - Procrastinate 3.12.0 depende de `psycopg[pool]` e `croniter`; extras `django`, `sqlalchemy`, `alembic`.
  - PgQueuer 2.3.1 usa asyncpg ou psycopg; extras `fastapi`, `web`, `opentelemetry`, `sentry`, `logfire`.
  - Oban (Python) 0.8.0 exige Python 3.12 e psycopg.
  - SAQ 0.26.5 tem extras `redis` (`<8.0`) e `postgres`. Huey 3.5.4 tem extras `redis`, `postgres` e SQLite. RQ 3.0.1 exige `redis>=5.0.1`.
  - DBOS 3.7.0 depende de psycopg e SQLAlchemy. Chancy 0.26.0 usa psycopg, com extras `cron`, `web`, `django`.
  - APScheduler: a 3.11.3 é a estável; a 4.0 segue em alfa desde 2023 (4.0.0a6 em 27/04/2025).
- **No Coolify:** há templates de serviço para [Hatchet](https://coolify.io/docs/services/hatchet) e [RabbitMQ](https://coolify.io/docs/services/rabbitmq); Redis, KeyDB e Dragonfly são bancos de um clique, **sem backup agendado** ([Databases](https://coolify.io/docs/databases)); o mapa do site da documentação não tem página de Valkey.

### 3.1 O que os jobs do lowprofile pedem

| Job | Disparo | Natureza | O que exige da ferramenta |
|---|---|---|---|
| Sincronização das Integrações (Spotify, GitHub) | Periódico | I/O (HTTP) | Agendador tipo cron, retry, frequência fácil de mudar, e **nunca duas execuções da mesma Integração ao mesmo tempo** |
| Renovação dos tokens das Integrações | Periódico ou antes de cada sincronização | I/O | Gravação atômica do par novo (seção 2.3) |
| Processamento de mídia de um Momento | Evento (publicação) | CPU (imagem, vídeo) | Fila, timeout, isolamento do processo da API, e de preferência enfileirar na mesma transação da publicação |

Fatos das pesquisas irmãs que moldam esses requisitos (repassados pelo coordenador do mapa, não reapurados aqui): a cota do Development Mode do Spotify não é publicada, então a frequência só se descobre medindo; no GitHub uma consulta de 1 ponto dos 5.000 por hora cobre o Pilar inteiro, então a cota não limita a frequência; os refresh tokens vencem (Spotify em 6 meses; GitHub com uso único). O uso único do refresh token do GitHub é o que torna a trava por Integração um requisito: duas sincronizações simultâneas gastariam o mesmo token (leitura desta pesquisa a partir do fato).

### 3.2 Comparação das opções vivas

"n/l" marca célula não lida em fonte primária nesta pesquisa.

| Opção (versão) | Onde a fila mora | Agendador periódico | Execução | Estado em 12/2026 |
|---|---|---|---|---|
| **Celery** 5.7.0 | RabbitMQ e Redis (estáveis), SQS; há instruções para PGMQ (Postgres), sem status na tabela; SQLAlchemy só como result backend ([brokers](https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/index.html)) | `celery beat`, processo à parte: "You have to ensure only a single scheduler is running for a schedule at a time" ([periodic tasks](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html)) | n/l | Ativo; 29,3 mil estrelas; a maior comunidade |
| **Dramatiq** 2.2.1 | RabbitMQ ou Redis ([README](https://github.com/Bogdanp/dramatiq)) | Não tem: "APScheduler is the recommended scheduler to use with Dramatiq" ([cookbook](https://dramatiq.io/cookbook.html)) | Threads por processo; `async def` só com o middleware AsyncIO | Ativo; LGPL-3.0 |
| **arq** 0.28.0 | Redis | n/l | asyncio | **"In maintenance only mode"** ([README](https://github.com/python-arq/arq), [issue #510](https://github.com/python-arq/arq/issues/510), aberta em 18/10/2025: "don't expect work on new fixes"); exige `redis<6` |
| **Taskiq** 0.13.0 | Pacotes à parte: NATS, Redis, RabbitMQ ([README](https://github.com/taskiq-python/taskiq)), Postgres via `taskiq-postgres` | `taskiq scheduler`, processo à parte: "Please always run only one instance of the scheduler!" ([scheduling](https://taskiq-python.github.io/guide/scheduling-tasks.html)) | Funções sync e async; integração com FastAPI | Ativo; série 0.x |
| **Procrastinate** 3.12.0 | Postgres 15+ | Embutido ("periodic tasks") | Worker async; tarefa sync roda em thread via `asgiref` (sem paralelismo de CPU por causa do GIL) ([discussions](https://procrastinate.readthedocs.io/en/stable/discussions.html)) | Ativo; série 3.x; "sync and async code", integração com Django, "retries, arbitrary task locks" ([README](https://github.com/procrastinate-org/procrastinate)) |
| **PgQueuer** 2.3.1 | Postgres | Embutido: "cron-style recurring tasks ... no separate scheduler process" | asyncio (asyncpg ou psycopg); API sync: n/l | Muito ativo; a 2.0.0 saiu em 09/11/2026 e houve 5 releases em 4 semanas; dashboard e métricas Prometheus ([README](https://github.com/janbjorge/pgqueuer)) |
| **Oban (Python)** 0.8.0 | Postgres | Embutido: "Periodic (CRON) Jobs" sem duplicar entre nós | n/l | Série 0.x; Python 3.12+; "Unique Jobs" ([README](https://github.com/oban-bg/oban-py)). Edição Pro paga: **US$ 150/mês** (US$ 135/mês no plano anual), com workflows duráveis, rate limiting e particionamento de fila ([preços](https://oban.pro/pricing)) |
| **Chancy** 0.26.0 | Postgres | Plugin de cron | Threads, processos, sub-interpretadores e asyncio no mesmo worker | Série 0.x; 0,3 mil estrelas; "100% open & free" ([README](https://github.com/TkTech/chancy)) |
| **SAQ** 0.26.5 | Redis ou Postgres | `CronJob` | asyncio | Ativo; UI web opcional ([README](https://github.com/tobymao/saq)) |
| **Huey** 3.5.4 | Redis/Valkey, Postgres, SQLite, arquivo ou memória | Embutido: `@huey.periodic_task(crontab(...))` | "multi-process, multi-thread or greenlet"; travas, rate limit e timeout de tarefa | Ativo; mantenedor único ([README](https://github.com/coleifer/huey)) |
| **RQ** 3.0.1 | Redis 5+ ou Valkey 7.2+ | Embutido desde a 2.5 (intervalo e cron) | Um processo por job (fork), "a sandbox that isolates crashes, memory leaks and enforce hard time-outs" | Ativo; 10,7 mil estrelas ([README](https://github.com/rq/rq)) |
| **APScheduler** 3.11.3 | Não é fila, é só agendador | É o próprio produto | n/l | A 4.0 segue em alfa desde 2023 ([PyPI](https://pypi.org/project/APScheduler/)) |
| **DBOS Transact** 3.7.0 | Postgres | Workflows agendados por cron | Workflows duráveis e filas dentro do processo da aplicação | Biblioteca gratuita (MIT). O painel Conductor é pago: Pro a **US$ 99/mês**, Teams a US$ 499/mês; Conductor auto-hospedado só no Enterprise ([README](https://github.com/dbos-inc/dbos-transact-py), [preços](https://www.dbos.dev/dbos-pricing)) |
| **Hatchet** (SDK 2.0.2) | Serviço à parte: API, engine, Postgres e RabbitMQ opcional ([self-hosting](https://docs.hatchet.run/self-hosting)) | n/l | Workers conectam ao engine | MIT; template no Coolify. Cloud: **US$ 0 com 1 milhão de execuções por mês**, depois US$ 30 por milhão ([preços](https://hatchet.run/pricing)) |
| **Temporal** (SDK 1.37.0) | Serviço à parte | n/l | Workers conectam ao servidor | Auto-hospedado gratuito. Cloud: US$ 0/mês mais uso, **US$ 50 por milhão de Actions** nos primeiros 5 milhões; plano Business a partir de US$ 500/mês ([preços](https://temporal.io/pricing)) |
| **Scheduled Tasks do Coolify** | Não há fila | Cron do próprio Coolify, despacho a cada minuto | Roda um comando no contêiner da aplicação | Sem retry: "Coolify drops the overlapping run without retrying it" ([overview](https://coolify.io/docs/core/automation/scheduled-tasks/overview)) |

Pontos que a tabela não mostra:

- **Redis como broker do Celery:** tarefa não confirmada dentro do visibility timeout é reentregue a outro worker; o padrão é 1 hora ([Celery, Redis](https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/redis.html)). Pesa em job longo de vídeo.
- **Procrastinate e worker morto:** se o worker morre no meio do job, os jobs com a mesma trava esperam até o interrompido ser marcado como "failed" ou "succeeded"; a documentação tem um guia próprio para jobs travados ("Retry stalled jobs"). Uma conexão fica reservada ao `LISTEN/NOTIFY`. Fonte: [discussions](https://procrastinate.readthedocs.io/en/stable/discussions.html).
- **Processamento de mídia é CPU.** Nas bibliotecas asyncio a tarefa pesada precisa sair do event loop (subprocesso do `ffmpeg`, por exemplo). RQ, Huey e Chancy declaram execução por processo nos READMEs lidos; o Dramatiq roda threads dentro de processos worker. Numa VPS única, o worker de mídia disputa CPU com a API e com o banco (leitura desta pesquisa).
- **Tarefas em processo do framework web** (como `BackgroundTasks`) não foram apuradas: dependem do ticket #7 e não têm fila persistente.

### 3.3 Enfileirar na mesma transação dos dados

É o que decide se a posição "sem Unit of Work" do dono se sustenta no fluxo de publicar um Momento (2.3).

- **PgQueuer:** "Transactional enqueue: commit a job in the same transaction as your data; no dual-write drift" ([README](https://github.com/janbjorge/pgqueuer)).
- **Oban:** "Enqueue a job along with other database changes, ensuring that everything is committed or rolled back atomically" ([README](https://github.com/oban-bg/oban-py)).
- **Chancy:** "Atomically enqueue jobs and the data they depend on in a single transaction" ([README](https://github.com/TkTech/chancy)).
- **Procrastinate:** o README e a página de discussões não tratam do assunto; existe um guia "Using an external database connection" que não foi lido. **Sem fonte primária.**
- **Qualquer fila em Redis ou RabbitMQ:** são dois armazenamentos, então não há transação comum; o remédio é compensação ou outbox.

### 3.4 Proporção

- **Volume do MVP (conta ilustrativa):** 2 contas × 2 Integrações × 96 execuções por dia (a cada 15 minutos) = 384 jobs por dia, mais um job por Momento publicado. Qualquer opção da tabela aguenta com folga.
- **Proporcional ao MVP:** fila e agendador no Postgres que já existe, com um processo worker; ou, no piso, as Scheduled Tasks do Coolify para a sincronização, aceitando ficar sem fila e sem retry.
- **Só se paga em escala:** broker dedicado (Redis, RabbitMQ), Celery com várias filas e workers, orquestrador à parte (Hatchet, Temporal), máquina separada para o worker de mídia, e os planos pagos (Oban Pro, DBOS Conductor, Hatchet Cloud, Temporal Cloud).

## 4. Cache e tempo real

### 4.1 Estado do Redis e dos equivalentes

- **Licença do Redis:** até a 7.2, BSD-3-Clause; a 7.4 saiu sob RSALv2 ou SSPLv1 (nenhuma das duas é open source); da 8 em diante há uma terceira opção, a AGPLv3. Fonte: [Redis, Licenses](https://redis.io/legal/licenses/). A última release é a 8.12.1, de 04/12/2026 ([redis/redis](https://github.com/redis/redis/releases)).
- **Valkey:** fork sob BSD-3-Clause, na 9.2.1 (26/11/2026) ([valkey-io/valkey](https://github.com/valkey-io/valkey/releases)). RQ e Huey já o citam como equivalente (3.2).
- **No Coolify:** Redis, KeyDB e Dragonfly são bancos de um clique, mas **sem backup agendado nem restore pelo painel**; Valkey não tem página na documentação ([Databases](https://coolify.io/docs/databases)).
- **Opção paga, fora da VPS:** Upstash Redis tem plano gratuito (500 mil comandos por mês, 250 MB), pay-as-you-go a **US$ 0,20 por 100 mil comandos** e planos fixos a partir de US$ 10/mês ([preços](https://upstash.com/pricing/redis)).

### 4.2 O que o Redis faria e o que já cobre cada papel sem ele

| Papel | Sem Redis | Fonte |
|---|---|---|
| Broker de jobs | Fila no Postgres (seção 3) | [SELECT, `SKIP LOCKED`](https://www.postgresql.org/docs/19/sql-select.html) |
| Cache dos dados das Integrações | Tabela no Postgres com validade. Os termos do Spotify só permitem cache temporário (1.5), então a validade é regra do produto, não otimização | Pesquisa irmã do Spotify |
| Aviso entre processos e tempo real | `LISTEN/NOTIFY`: entrega no commit, payload menor que 8000 bytes; na versão 19 só acorda quem escuta o canal | [NOTIFY](https://www.postgresql.org/docs/19/sql-notify.html), [notas da 19](https://www.postgresql.org/docs/19/release-19.html) |
| Cache de página e de resposta HTTP | Camada de borda (Cloudflare, Next.js): assunto de outros tickets | Não apurado aqui |

### 4.3 Quando o Redis (ou Valkey) passa a se justificar

Leitura desta pesquisa a partir dos fatos acima; nenhuma fonte primária dá um limiar numérico.

1. **A biblioteca de jobs escolhida o exige** (RQ, arq, ou Celery e Dramatiq sem RabbitMQ). É o único caso que pode valer já no MVP, e é consequência da escolha da seção 3, não uma necessidade própria.
2. **Tempo real com vários processos de API** e volume de mensagens que o `LISTEN/NOTIFY` não comporte. Se algo será em tempo real ainda é decisão aberta no mapa.
3. **Cache de leitura quente e limite de requisições** com cadastro aberto, que está fora do escopo do MVP.

Com duas contas, nenhum dos três casos de escala existe.

## 5. Proporção e hábito do dono

### 5.1 Proporcional ao MVP e o que só se paga em escala

| Tema | Proporcional a duas contas | Só se paga em escala |
|---|---|---|
| Banco | Um Postgres de um clique no Coolify, backup agendado para fora da VPS | Réplica, pooler, PITR, banco gerenciado, banco de grafo |
| Acesso a dados | SQLAlchemy 2.1, psycopg 3, Alembic, um head | pgroll, Atlas Pro (US$ 9 por desenvolvedor por mês) |
| Jobs | Fila no Postgres com agendador embutido e um worker | Broker dedicado, Celery, Hatchet, Temporal, planos pagos |
| Cache e tempo real | Tabela com validade e `LISTEN/NOTIFY` | Redis ou Valkey, pub/sub entre vários processos |

### 5.2 Hábito do dono (`panlabs-python-standards`): onde se sustenta e onde perde

- **Sem Unit of Work, transação por método do adapter (posição 9): sustenta-se**, com uma condição: a fila precisa morar no mesmo Postgres e aceitar a transação da aplicação (3.3). Com broker em Redis a posição continua válida, mas o fluxo de publicar um Momento passa a pagar compensação.
- **Núcleo em `@dataclass(frozen=True)` (posição 11): sustenta-se, e escolhe a forma C** (2.2). O mapeamento imperativo da SQLAlchemy instrumenta a classe e o suporte a `frozen` não está documentado.
- **Migração no arranque, sob lock (posição 20): precisa de complemento.** O rolling update do Coolify mantém duas versões no ar, então a regra "toda migração é compatível com a versão anterior" tem de entrar junto; o Alembic não a verifica (2.4).
- **Dono único do DDL (posição 20): fica em xeque se o Better Auth entrar** com tabelas próprias no mesmo banco (2.4).
- **Onde perde para o estado de dezembro de 2026:** quem estiver fixado na SQLAlchemy 2.0 está numa série em manutenção; a 2.1 troca o driver padrão para psycopg 3 e tira o `greenlet` da instalação padrão (2.1). A skill não tem posição sobre fila nem agendador: esse hábito não existe para validar.

## 6. Sugestão

**Sugestão (uma só; a decisão é do dono, no ticket que este desbloqueia):** Postgres 18 de um clique no Coolify como único armazenamento do MVP (é a versão padrão do Coolify; a 19 saiu há 17 dias e ainda não aparece na documentação dele); SQLAlchemy 2.1 com psycopg 3 e Alembic, na forma C (modelo de persistência no adapter, domínio em dataclass); **Procrastinate** para fila e agendador; nenhum Redis. Antes de fechar, um teste curto confirma se o Procrastinate enfileira dentro da transação da aplicação; se não enfileirar, a alternativa de mesmo desenho é o PgQueuer.

Por que esta e não outra: é a combinação que não acrescenta serviço à VPS, cobre os três jobs do 3.1 (agendador, trava por Integração, retry), serve a código sync e async (o ticket #7 ainda não decidiu) e está numa série maior estável (3.x). **Impacto:** o backup do banco passa a cobrir também os jobs; a fila fica presa ao Postgres; o processamento de vídeo vai precisar de subprocesso, porque o worker do Procrastinate não paraleliza CPU.

## 7. Sem fonte primária

- Mapear imperativamente uma dataclass `frozen=True` na SQLAlchemy: a documentação não trata.
- Procrastinate enfileirando na transação da aplicação fora do Django: guia "Using an external database connection" não lido.
- API sync do PgQueuer; modelo de execução de Celery, Oban e APScheduler; agendador do arq, do Hatchet e do Temporal (células "n/l").
- Suporte nativo a asyncio no Celery 5.7.
- Desempenho de qualquer fila: nenhum benchmark foi lido.
- SQLModel com Alembic: a documentação lida não cita migrações.
- Peewee (migração e asyncio) e pgroll: só o repositório foi lido.
- Comparação de recursos entre Postgres e MySQL/MariaDB, e MongoDB: não aprofundados.
- Preço do Neo4j e de Postgres gerenciado: não levantados.
- Se o painel do Coolify já oferece a imagem do Postgres 19: a documentação lista 18, 17 e 16.
- Tarefas em processo do framework web: ficam com o ticket #7.
- Limiar numérico a partir do qual `LISTEN/NOTIFY` ou a fila no Postgres deixam de bastar.
- Fatos das pesquisas irmãs (termos e cota do Spotify, cota do GitHub, validade dos tokens, Better Auth, rolling update e backup no Coolify): repassados pelo coordenador do mapa e não reapurados aqui.
