Estado: em andamento

# Persistência e jobs do backend

Pesquisa do ticket [#8](https://github.com/ThiagoPanini/lowprofile/issues/8) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta:** com que o backend guarda dados e roda trabalho em segundo plano?

Este arquivo informa e, no máximo, sugere. A decisão é do dono e acontece em outro ticket.

## Como ler

- Cada afirmação traz o link da fonte primária ao lado.
- "Não verificado" marca o que ficou sem fonte primária.
- Seções: 1. Banco, 2. Acesso a dados, 3. Jobs, 4. Cache e tempo real, 5. Proporcional ao MVP e o que só se paga em escala, 6. Sugestão, 7. Sem fonte.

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

_(achados entram abaixo, bloco a bloco)_
