Estado: concluída

# Framework e arquitetura do backend Python (ticket #7)

Pesquisa do ticket [#7](https://github.com/ThiagoPanini/lowprofile/issues/7) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Como ler.** Cada afirmação traz a fonte ao lado. Versões e datas vêm da API do PyPI e da API do GitHub, consultadas em 06/12/2026 (Anexo A). O que é inferência minha está marcado como "Leitura". O que não consegui conferir em fonte primária está na seção 7. Persistência e jobs são do ticket #8 e só aparecem onde tocam o framework.

## Resposta curta

1. **Framework.** O FastAPI é o mais mantido e o de maior ecossistema, e continua em `0.x` com quebra de compatibilidade em versão MINOR: 19 releases com seção "Breaking Changes" em 12 meses. O Litestar está parado no v2, com o v3 atrasado por falta de mantenedores. O Django 6.1 é o mais estável, e a própria documentação diz que transação não funciona em modo async.
2. **Arquitetura.** A forma que a skill do dono descreve (ports em `Protocol`, DI manual, casos de uso como função, contratos de import) continua sustentada pelas fontes e pelas ferramentas de hoje. O que impede a erosão é o par verificador de tipos mais `import-linter`, e os dois seguem vivos. O `import-linter` ganhou dois tipos de contrato que a skill ainda não conhece.
3. **Ferramental.** `uv` e `ruff` seguem como padrão; a OpenAI anunciou a compra da Astral, que mantém os dois. O que mudou em 2026 foi o verificador de tipos: o `ty` chegou à 1.0 em 01/12/2026 e o `pyright` caiu para 7 releases em 12 meses.
4. **Skill.** Das 44 posições, a doutrina segue válida. Está defasado o baseline copiável (versões, action do uv, alvo de Python, pytest). Falta o que o lowprofile tem de diferente dos projetos em que a skill nasceu: nenhum humano revisa PR, o repo é monorepo, o deploy é rolling e há um contrato OpenAPI consumido pelo Next.js.

## 1. Framework

### 1.1 Quadro comparativo

| | FastAPI | Litestar | Django + Ninja | Django + DRF |
|---|---|---|---|---|
| Última versão | 0.165.2, 05/12/2026 | 2.25.0, 18/10/2026 | Django 6.1.4 (02/12/2026) + Ninja 1.8.0 (08/11/2026) | Django 6.1.4 + DRF 3.18.3 (06/10/2026) |
| Releases em 12 meses | 117 | 8 | Django 33 (três séries), Ninja 18 | DRF 7 |
| Commits em 52 semanas | 1.804 | 367 | Ninja 103 | não conferido |
| Estrelas no GitHub | 105.302 | 8.581 | Django 91.302, Ninja 9.262 | DRF 30.338 |
| Política de versão | `0.x`, quebra em MINOR | série 2.x desde 2023; v3 sem data | avisos `RemovedInDjangoXXWarning`; calendário a partir do "Django 2028" | idem Django |
| Python mínimo | 3.11 | 3.8 no v2, 3.11 no `main` | 3.12 | 3.12 (pelo Django) |
| Base | Starlette 1.x + Pydantic 2 | ASGI próprio + msgspec, Pydantic opcional | Django + Pydantic | não aprofundado |
| Async | ASGI; função `def` vai para threadpool | ASGI | views async, ORM com métodos de prefixo `a`; transação não funciona em async | não conferido |
| Tipagem | Pydantic na borda; `Depends -> Any` | DI por nome no v2, por tipo só no v3 | Pydantic na borda | não conferido |
| OpenAPI | gera; `operationId` configurável | gera; Swagger, Redoc e Stoplight embutidos | gera 3.1, com webhooks na 1.8.0 | não conferido |
| Erro em `problem+json` | à mão | plugin oficial | não conferido | não conferido |

Fontes: [PyPI](https://pypi.org/) e API do GitHub (Anexo A); [pyproject do Litestar no `main`](https://github.com/litestar-org/litestar/blob/main/pyproject.toml); [notas do Django 6.1](https://docs.djangoproject.com/en/6.1/releases/6.1/); [Async no Django](https://docs.djangoproject.com/en/6.1/topics/async/); [Async no FastAPI](https://fastapi.tiangolo.com/async/); [release 1.8.0 do Ninja](https://github.com/vitalik/django-ninja/releases/tag/v1.8.0); [plugin do Litestar](https://docs.litestar.dev/2/usage/plugins/problem_details.html); [anúncio do v3](https://litestar.dev/blog/v3-announcement); [commits do Litestar](https://github.com/litestar-org/litestar/commits/main), onde o commit de 03/12/2026 atualiza Redoc, Swagger UI e Stoplight Elements.

### 1.2 FastAPI: o que é fato hoje

- **Versão e ritmo.** 0.165.2 em 05/12/2026; 117 releases e 1.804 commits em 52 semanas ([PyPI](https://pypi.org/project/fastapi/), [repo](https://github.com/fastapi/fastapi)).
- **Segue em `0.x` por escolha declarada.** A documentação diz: "any version below 1.0.0 could potentially add breaking changes" e "Breaking changes and new features are added in MINOR versions". A recomendação oficial é fixar a versão exata ou a faixa de PATCH e subir de versão rodando os testes ([Versions](https://fastapi.tiangolo.com/deployment/versions/)). A página não fala de plano para a 1.0.
- **Requisitos.** Python >=3.11 desde a 0.162.6 (13/11/2026); `pydantic.v1` removido na 0.128.0 (27/12/2025); Starlette 1.x aceito desde a 0.133.0 (24/02/2026); Python 3.15 desde a 0.162.3 (10/11/2026); Python 3.14 free-threaded desde a 0.136.0 (16/04/2026) ([releases](https://github.com/fastapi/fastapi/releases)).
- **A base estabilizou.** O Starlette chegou à 1.0.0 em 22/03/2026, "after nearly eight years" ([release](https://github.com/Kludex/starlette/releases/tag/1.0.0)). O repositório saiu de `encode/` e hoje é `Kludex/starlette`; o mesmo vale para o `uvicorn` (API do GitHub).
- **O que entrou em 2026** ([releases](https://github.com/fastapi/fastapi/releases)):
  - 0.130.0: serialização JSON pelo Pydantic em Rust "when there's a Pydantic return type or response model" ("2x (or more) performance increase", número do próprio projeto);
  - 0.131.0: `ORJSONResponse` e `UJSONResponse` depreciados;
  - 0.132.0: `strict_content_type` ligado por padrão. Requisição JSON sem `Content-Type` válido passa a ser rejeitada;
  - 0.134.0: streaming de JSON Lines; 0.135.0: Server-Sent Events;
  - 0.137.0: `router.routes` deixa de ser lista plana e vira árvore;
  - 0.138.0 a 0.141.0: `app.frontend()` para servir o build de um frontend;
  - 0.142.0: suporte nativo a OpenTelemetry; a 0.143.0 tornou o exporter automático opt-in;
  - 0.163.0: `Depends(max_concurrency=...)`; 0.164.0: limite de tamanho do corpo; 0.165.0: limites de parsing de formulário.
- **`Depends` continua sem tipo.** A função é declarada como `def Depends(...) -> Any` no código de hoje ([param_functions.py](https://github.com/fastapi/fastapi/blob/master/fastapi/param_functions.py)). Desde a 0.121.0 há `scope="function" | "request"` para dependências com `yield`.
- **`def` e `async def`.** "When you declare a path operation function with normal `def` instead of `async def`, it is run in an external threadpool that is then awaited"; o mesmo vale para dependências ([Async](https://fastapi.tiangolo.com/async/)).
- **Erro padrão.** O corpo de erro padrão é `{"detail": ...}`, não `application/problem+json`, segundo a [pesquisa da fronteira com o Next.js](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md). Nenhuma nota de release do FastAPI entre 09/2025 e 12/2026 menciona "problem" ou "9457" (busca minha nas [notas de release](https://github.com/fastapi/fastapi/releases)).

### 1.3 Onde o FastAPI perde

1. **Estabilidade de versão.** Em 12 meses, 19 releases trouxeram seção "Breaking Changes". Dez delas saíram em seis dias, de 18 a 23/10/2026 (0.145.0 a 0.162.0), mexendo em valores padrão de parâmetros, formulários e corpo JSON nulo. A 0.162.6, uma versão PATCH, removeu o suporte ao Python 3.10 ([releases](https://github.com/fastapi/fastapi/releases)). **Leitura:** num repo em que agentes entregam sem revisão humana, a versão tem de ficar fixada exata e a atualização vira tarefa própria, com a suíte como juiz.
2. **Concentração num autor.** `tiangolo` tem 2.354 commits; as quatro posições seguintes no ranking de contribuidores são bots ([contributors](https://github.com/fastapi/fastapi/graphs/contributors)). As features e as quebras de 2026 listadas acima são quase todas PRs dele.
3. **Injeção de dependência sem verificação estática.** `Depends -> Any` quer dizer que o tipo do provider nunca é cruzado com a anotação do parâmetro. É o argumento da posição 7 da skill do dono, e a premissa segue verdadeira no código de 06/12/2026.
4. **Erro fora do RFC 9457.** O formato `problem+json` precisa ser escrito à mão. O Litestar traz o `ProblemDetailsPlugin`, que converte todas as `HTTPException` com `enable_for_all_http_exceptions=True` ([docs](https://docs.litestar.dev/2/usage/plugins/problem_details.html)).
5. **Superfície que cresce em direção ao produto do autor.** 2026 trouxe `app.frontend()`, um exporter OpenTelemetry automático que virou opt-in por quebra na 0.143.0, e um CLI de nuvem com 32 releases em 12 meses ([fastapi-cloud-cli](https://pypi.org/project/fastapi-cloud-cli/)). **Leitura:** nada disso é obrigatório, mas é superfície que muda e que o lowprofile não usa, porque o deploy é no Coolify.
6. **Recomendação de cliente desatualizada.** A documentação ainda recomenda o gerador Hey API, que está parado ([pesquisa da fronteira](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md)).

O que pesa a favor: tem cerca de cinco vezes mais commits em 52 semanas que o Litestar, ganhou suporte a Python 3.15 um mês depois do lançamento, tem SSE, OpenTelemetry e limites de corpo nativos, e o Pydantic roda os testes do FastAPI junto dos seus ("Pydantic includes the tests for FastAPI with its own tests", [Versions](https://fastapi.tiangolo.com/deployment/versions/)).

### 1.4 Litestar

- **Estado.** Última versão 2.25.0 (18/10/2026), 8 releases em 12 meses. O `main` está em `3.0.0b0` e não há nenhuma versão 3.x no PyPI ([PyPI](https://pypi.org/project/litestar/), [pyproject](https://github.com/litestar-org/litestar/blob/main/pyproject.toml)).
- **O v3 está atrasado por falta de gente.** O anúncio de 26/07/2026, de um dos mantenedores, diz: "Litestar 3.0 will probably release some time within 2026", "I currently expect the beta to land by the end of this summer" e que o que falta para o beta é um "DI overhaul" que está "currently blocked by a lack of maintainer resources" ([v3 announcement](https://litestar.dev/blog/v3-announcement)). Em 06/12/2026 o beta não foi publicado.
- **O v2 está recebendo depreciações** que preparam o v3: `MiddlewareProtocol` (02/12/2026), `DTOConfig.experimental_codegen_backend` (26/11/2026) ([branch v2](https://github.com/litestar-org/litestar/commits/v2)).
- **O que o v3 promete:** DI por tipo ao lado da DI por nome, logging reduzido a stdlib ou structlog, roteamento reescrito ([v3 announcement](https://litestar.dev/blog/v3-announcement)).
- **Leitura:** adotar o Litestar hoje é começar no v2 e migrar para o v3 em data incerta. Das duas vantagens técnicas sobre o FastAPI, uma já existe (`problem+json` por plugin) e a outra ainda não saiu (DI por tipo).

### 1.5 Django com Ninja ou DRF

- **Django 6.1** saiu em 05/08/2026, suporta Python 3.12 a 3.15 e muda para versionamento por calendário: o que seria 7.0 vira "Django 2028" ([notas](https://docs.djangoproject.com/en/6.1/releases/6.1/)).
- **Async tem limite declarado.** "Transactions do not yet work in async mode. If you have a piece of code that needs transactions behavior, we recommend you write that piece as a single synchronous function and call it using `sync_to_async()`". Conexões persistentes (`CONN_MAX_AGE`) devem ser desligadas em modo async ([Async](https://docs.djangoproject.com/en/6.1/topics/async/)).
- **django-ninja 1.8.0** (08/11/2026) documenta webhooks no OpenAPI 3.1 e publica `llms.txt` ([release](https://github.com/vitalik/django-ninja/releases/tag/v1.8.0)). O autor tem 949 commits; o segundo colaborador, 55 ([repo](https://github.com/vitalik/django-ninja)).
- **DRF 3.18.3** (06/10/2026), 7 releases em 12 meses ([PyPI](https://pypi.org/project/djangorestframework/)).
- **Leitura:** o Django ganha em estabilidade e perde no encaixe com o requisito fechado de clean architecture. O ORM é o centro do framework, e a própria skill do dono diz que a posição das três camadas "não é pra ti" quando o projeto tem "domínio fino e ORM no centro". A falta de transação em async bate de frente com a posição 10 da skill (port `async` quando o adapter faz I/O).

### 1.6 Outras alternativas vivas

Fatos do PyPI (Anexo A), sem avaliação de mérito:

- **Starlette puro:** 1.10.0, 20 releases em 12 meses. É a base do FastAPI.
- **django-bolt** 0.13.0 e **django-modern-rest** 0.17.0: os dois nasceram em 10/2025, estão em `0.x` e lançam muito (50 e 19 releases em 12 meses).
- **Robyn** 0.88.0 (última em 25/06/2026), **Sanic** 25.12.1 (3 releases em 12 meses), **Quart** 0.23.1 (exige Python >=3.13), **BlackSheep** 2.6.4, **Falcon** 4.4.0, **Flask** 3.1.3 (1 release em 12 meses).
- **Esmerald** não lança desde 30/09/2025. **Ravyn** 0.4.3 teve a primeira release em 06/10/2025 e exige Python <3.15.

### 1.7 O que as pesquisas irmãs pedem do framework

Registrado sem reabrir:

- **Fronteira com o Next.js** ([pesquisa](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md)): `operationId` estável (no FastAPI, `generate_unique_id_function`) e `problem+json` (RFC 9457) declarado como resposta de erro. O FastAPI tem SSE nativo desde a 0.135.0.
- **Autenticação:** o Python não tem biblioteca completa de login (FastAPI Users está em modo de manutenção). O backend valida sessão por tabela compartilhada ou por JWT em JWKS e guarda cifrados os tokens das Integrações. **Leitura:** isso tira do Django a vantagem do `django.contrib.auth`, porque o login mora fora do Python.
- **Deploy no Coolify:** duas versões do código convivem durante o rolling update, o que exige migrações compatíveis com a versão anterior.

## 2. Arquitetura

### 2.1 Como clean architecture se expressa em Python hoje

- **Port como `typing.Protocol`.** A especificação de tipos permite declarar a implementação de forma explícita, herdando do protocolo ([typing spec, Protocols](https://typing.python.org/en/latest/spec/protocol.html#explicitly-declaring-implementation)). É a base da posição 1 da skill.
- **Caso de uso como função que recebe o repositório.** O livro de referência de arquitetura em Python escreve o caso de uso assim: `def allocate(line: OrderLine, repo: AbstractRepository, session) -> str:` ([Cosmic Python, cap. 4](https://www.cosmicpython.com/book/chapter_04_service_layer.html)). O dublê do livro herda o contrato: `class FakeRepository(repository.AbstractRepository)`.
- **Camadas.** O mesmo capítulo termina com as pastas `domain`, `service_layer`, `adapters`, `entrypoints` e `tests` (com `unit`, `integration` e `e2e`): camada primeiro, num pacote só.
- **Borda com Pydantic, núcleo com tipos próprios.** A serialização rápida do FastAPI 0.130.0 só vale com tipo de retorno ou `response_model` Pydantic ([release](https://github.com/fastapi/fastapi/releases/tag/0.130.0)). **Leitura:** isso reforça a posição 11 da skill, que põe Pydantic na borda e `dataclass` no núcleo.
- **Domínio síncrono, `async` só onde há I/O.** O FastAPI roda `def` em threadpool ([Async](https://fastapi.tiangolo.com/async/)); a posição 10 da skill se apoia nesse comportamento.

### 2.2 Injeção de dependência

| Opção | Estado em 06/12/2026 | Verificação estática do encaixe |
|---|---|---|
| DI manual com factory tipada (posição 7 da skill) | não depende de biblioteca | sim, pelo tipo de retorno da factory |
| `Depends` do FastAPI | nativo | não: `-> Any` ([fonte](https://github.com/fastapi/fastapi/blob/master/fastapi/param_functions.py)) |
| DI do Litestar | por nome no v2; por tipo anunciada para o v3 ([anúncio](https://litestar.dev/blog/v3-announcement)) | não conferido |
| [wireup](https://pypi.org/project/wireup/) | 2.13.1, 21 releases em 12 meses, 443 estrelas | não conferido |
| [dishka](https://pypi.org/project/dishka/) | 1.10.1 (25/04/2026), 1.319 estrelas | não conferido |
| [svcs](https://pypi.org/project/svcs/) | 26.2.0 (24/08/2026), 422 estrelas | não conferido |
| [dependency-injector](https://pypi.org/project/dependency-injector/) | 4.49.1 (18/06/2026), 4.924 estrelas, 2 releases em 12 meses | não conferido |
| [that-depends](https://pypi.org/project/that-depends/) | 4.3.2 (05/12/2026) | não conferido |

Os dois gatilhos de reabertura da posição 7 citam `svcs` e `wireup`; os dois seguem mantidos.

### 2.3 Modelo de erro

- **Formato.** O RFC 9457, "Problem Details for HTTP APIs", de julho de 2023, obsoleta o RFC 7807 e define `application/problem+json`; tipos de problema podem acrescentar membros de extensão, e o cliente ignora os que não conhece ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)).
- **No framework.** No FastAPI o formato é montado por handlers de exceção; no Litestar há o `ProblemDetailsPlugin` (1.3).
- **Contrato de exceção.** Python não tem exceções verificadas. A skill trava a seção `Raises:` com as regras `DOC501` e `DOC502` do ruff. A `DOC501` continua em preview: "This rule is unstable and in preview. The --preview flag is required for use", desde a 0.5.5, e cobre "explicitly raised exceptions" ([regra](https://docs.astral.sh/ruff/rules/docstring-missing-exception/)).

### 2.4 Por funcionalidade ou por camada

- **Camada primeiro:** Cosmic Python (`domain`, `service_layer`, `adapters`, `entrypoints`) ([cap. 4](https://www.cosmicpython.com/book/chapter_04_service_layer.html)).
- **Tipo de arquivo primeiro, sem camada de domínio:** o template oficial do FastAPI tem `backend/app/` com `api/routes/{items,login,users,...}.py`, `models.py`, `crud.py` e `core/` ([repo](https://github.com/fastapi/full-stack-fastapi-template/tree/master/backend/app)).
- **Contexto primeiro, camadas dentro:** é a forma da skill (posições 13 a 15). Ela mesma registra que 0 de 6 backends de produção estudados têm camadas hexagonais dentro do pacote de funcionalidade, e por isso condiciona as camadas a existir lógica que vale testar sem infra e a fronteira ser executada por máquina.
- **Leitura:** no lowprofile as duas condições estão dadas pelos requisitos fechados (clean architecture e CI como portão). Quais são os contextos é decisão de modelagem que não cabe aqui.

### 2.5 Como se impede a erosão por máquina

| Ferramenta | Estado em 06/12/2026 | O que trava |
|---|---|---|
| [import-linter](https://pypi.org/project/import-linter/) | 2.17 (18/11/2026), 10 releases em 12 meses | contratos `layers`, `forbidden`, `independence`, `acyclic_siblings`, `protected` e `private_modules` ([docs](https://github.com/import-linter/import-linter/tree/main/docs/contract_types)) |
| [grimp](https://pypi.org/project/grimp/) | 3.20 (13/11/2026) | grafo de imports que o import-linter usa |
| [tach](https://pypi.org/project/tach/) | 0.35.3 (06/10/2026), 12 releases em 12 meses, 2.885 estrelas | "enforce dependencies and interfaces", em Rust ([README](https://github.com/tach-org/tach)) |
| [pytestarch](https://pypi.org/project/pytestarch/) | 5.1.1 (08/11/2026), 180 estrelas | regras de arquitetura como teste pytest |
| [pytest-archon](https://pypi.org/project/pytest-archon/) | 0.0.7 (19/09/2025), nenhuma release em 12 meses | idem |
| ruff `TID251` (banned-api) | família presente no ruff 0.17 | leitura de relógio e de ambiente fora do módulo dono |
| verificador de tipos | ver 3.3 | conformidade de adapter e fake com o port |

O que mudou no import-linter desde a 2.13, a versão que a skill mediu ([release notes](https://github.com/import-linter/import-linter/blob/main/docs/release_notes.md)):

- **2.17:** novo contrato `private_modules`: "scopes 'private' modules (ones named with a leading underscore) to their parent package. Nothing outside that scope is allowed to import them or their descendants".
- **`protected`:** "prevent modules from being directly imported, except by modules in an allow-list" (`protected_modules` e `allowed_importers`).
- **2.16:** "Fail if the configuration defines no contracts, rather than reporting success"; erro para opção desconhecida num contrato e para módulo inexistente em `forbidden_modules`; suporte oficial a Python 3.15; fim do suporte a Python 3.10.
- **2.14:** opção `broken_contract_guidance`, um texto que explica como consertar o contrato quebrado. **Leitura:** útil quando quem lê a falha do CI é um agente.

## 3. Ferramental

### 3.1 Gerenciador de pacotes

- **uv** 0.13.13 (04/12/2026), 101 releases em 12 meses, 93.104 estrelas ([PyPI](https://pypi.org/project/uv/), [repo](https://github.com/astral-sh/uv)). Segue em `0.x`.
- **A Astral está sendo comprada.** A OpenAI anunciou a aquisição em 19/03/2026: "after closing OpenAI plans to support Astral's open source products" e "the Astral team will join the Codex team" ([OpenAI](https://openai.com/index/openai-to-acquire-astral), [Astral](https://astral.sh/blog/openai)). O rodapé do site da Astral hoje traz "Copyright (c) 2026 OpenAI"; não achei anúncio de fechamento.
- **`--locked` e `--frozen` não são a mesma coisa.** Com `--locked`, "If the lockfile is not up-to-date, uv will raise an error instead of updating the lockfile". Com `--frozen`, o uv usa o lockfile "without checking if it is up-to-date" ([Locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)).
- **Workspace.** Um workspace tem um `uv.lock` só e um `requires-python` só para todos os membros; a doc diz que ele não serve quando os membros têm requisitos conflitantes e aponta dependência por caminho como alternativa ([Workspaces](https://docs.astral.sh/uv/concepts/projects/workspaces/)).
- **Segurança.** `uv audit` "scans your dependencies for known vulnerabilities and 'adverse' project statuses"; a checagem de malware no sync é ligada por `UV_MALWARE_CHECK=1`. Os dois são preview: "considered unstable and there may be breaking changes" ([post de 08/06/2026](https://astral.sh/blog/uv-audit)).
- **Action.** `astral-sh/setup-uv` está na v10.4.2 (03/12/2026); `actions/checkout` na v7.0.1 (20/07/2026) (API do GitHub).
- **Alternativas vivas:** Poetry 2.5.2, PDM 2.29.8, Hatch 1.18.2 (Anexo A).

### 3.2 Linter e formatador

- **ruff** 0.17.6 (19/11/2026), 47 releases em 12 meses ([PyPI](https://pypi.org/project/ruff/)). Segue em `0.x`, e as versões MINOR trazem quebras.
- **0.16.0 (23/07/2026):** "Ruff now enables 413 rules by default, up from 59 in previous versions". Quem fixa `select` não é afetado; para voltar ao conjunto antigo, `select = ["E4", "E7", "E9", "F"]`. Nenhuma regra `DOC` foi estabilizada ([post](https://astral.sh/blog/ruff-v0.16.0)).
- **0.17.0 (09/10/2026):** Python 3.11 vira o padrão quando não há versão configurada; conjunto padrão de regras atualizado de novo; `TID254` e `TID255` (regras `lazy-import-*`) estabilizadas; `ruff-lsp` removido ([release](https://github.com/astral-sh/ruff/releases/tag/0.17.0)).
- **Black** 26.12.0 e **Pylint** 4.1.5 seguem lançando (Anexo A). O próprio FastAPI usa ruff, mypy e ty no seu repositório ([releases 0.135.2, 0.135.3 e 0.136.1](https://github.com/fastapi/fastapi/releases)).

### 3.3 Verificador de tipos

| Ferramenta | Versão | Releases em 12 meses | Marco de 2026 |
|---|---|---|---|
| [pyright](https://github.com/microsoft/pyright) | 1.1.414, 09/09/2026 | 7 | cadência caiu |
| [basedpyright](https://pypi.org/project/basedpyright/) | 1.40.2, 04/10/2026 | 27 | fork do pyright |
| [mypy](https://pypi.org/project/mypy/) | 2.4.1, 28/10/2026 | 11 | 2.0.0 em 06/05/2026 |
| [ty](https://github.com/astral-sh/ty) | 1.2.0, 05/12/2026 | 121 | 1.0.0 em 01/12/2026 |
| [pyrefly](https://github.com/pyrefly-org/pyrefly) | 1.5.2, 03/12/2026 | 66 | 1.0.0 em 12/05/2026 |
| [zuban](https://pypi.org/project/zuban/) | 0.11.1, 27/11/2026 | 23 | |

- **pyright.** No segundo semestre de 2025 saía cerca de uma release por mês (1.1.403 a 1.1.407, de 08/07 a 24/10/2025). Em 2026: 1.1.408 (08/01), 1.1.409 (16/04), 1.1.410 (23/05), 1.1.411 (25/06), 1.1.412 (12/08), 1.1.413 e 1.1.414 (09/09). O `main` marca 1.1.415 desde 18/11/2026, sem release ([releases](https://github.com/microsoft/pyright/releases), [commits](https://github.com/microsoft/pyright/commits/main)). Os commits recentes são de outros mantenedores; Eric Traut, o autor histórico, soma 7.698 commits contra 180 do seguinte ([contributors](https://github.com/microsoft/pyright/graphs/contributors)). A última release é um mês anterior ao Python 3.15.0.
- **Regra em que a skill se apoia.** `reportIncompatibleMethodOverride` é `"none"` em Off e Basic e `"error"` em Standard e Strict; `reportMissingParameterType` e `reportUnknownMemberType` só viram `"error"` em Strict ([configuration.md](https://github.com/microsoft/pyright/blob/main/docs/configuration.md)).
- **ty 1.0** ([release](https://github.com/astral-sh/ty/releases/tag/1.0.0), [anúncio](https://astral.sh/blog/ty-1.0)):
  - "This is the first stable release of ty [...] We're now ready to recommend ty for production use to all users."
  - passa em 95% dos arquivos da suíte de conformidade de tipos do Python, contra 29% no beta e 57% do mypy; 14 falsos positivos e 13 falsos negativos, contra 190 e 109 do mypy (números da Astral);
  - suporte embutido a Pydantic, Django, attrs e pytest; o anúncio não fala de plugins;
  - tem as regras equivalentes às que a skill usa, ligadas como erro por padrão: `incompatible-method-override` e `abstract-class-instantiation` ([rules](https://docs.astral.sh/ty/reference/rules/));
  - não tem preset `strict`. A severidade é por regra em `[tool.ty.rules]`, com a chave `all` para o padrão de todas; a página de configuração não traz nada equivalente a `reportUnknown*` ou a `reportMissingParameterType` ([configuration](https://docs.astral.sh/ty/reference/configuration/));
  - sai com código 1 em qualquer warning por padrão (`terminal.error-on-warning`);
  - política de versão: "Patch releases will be limited to bug fixes. Minor releases may include changes to type-checking behavior that introduce new type errors";
  - é binário, sem Node. A posição 38 da skill tem "pyright arrasta Node" como condição.
- **mypy 2.0** (06/05/2026): `--local-partial-types` e `--strict-bytes` por padrão, checagem paralela experimental (`--num-workers`), fim do alvo Python 3.9 ([changelog](https://mypy.readthedocs.io/en/stable/changelog.html)).

### 3.4 Testes

- **pytest** 9.2.0 (27/10/2026). A 9.0.0 (05/11/2025) trouxe subtests, configuração TOML nativa em `[tool.pytest]` e uma opção `strict`; a 9.1.0 trouxe `--max-warnings`; a 9.2.0 tornou `indirect`, `ids` e `scope` de `parametrize()` somente nomeados ([changelog](https://docs.pytest.org/en/stable/changelog.html)).
- **pytest-asyncio** 1.5.0 (12/11/2026); a 1.4.1 declarou suporte a Python 3.15 ([changelog](https://pytest-asyncio.readthedocs.io/en/latest/reference/changelog.html)). `asyncio_mode` segue aceitando `auto` e `strict`, com `strict` como padrão ([configuration](https://pytest-asyncio.readthedocs.io/en/stable/reference/configuration.html)). Há uma 2.0.0a1 no PyPI desde 13/11/2026.
- **hypothesis** 6.170.30 e **schemathesis** 4.35.0 seguem com mais de 100 releases em 12 meses (Anexo A).
- **time-machine** 3.6.0 lança; **freezegun** não lança desde 09/08/2025 (Anexo A).
- **testcontainers** 4.15.0 (24/07/2026), **mutmut** 3.10.0 (02/12/2026), **coverage** 7.18.0 (Anexo A).

### 3.5 Python

- **Python 3.15.0** saiu em 09/10/2026 e já está na 3.15.2. Traz imports lazy explícitos (PEP 810), `frozendict` (PEP 814), `sentinel` (PEP 661), UTF-8 como codificação padrão (PEP 686) e `TypeForm` (PEP 747) ([python.org](https://www.python.org/downloads/release/python-3150/)).
- **Quem já declara suporte:** FastAPI 0.162.3, Django 6.1.3, import-linter 2.16, pytest-asyncio 1.4.1, ruff 0.17.0 (fontes nas seções acima).

### 3.6 O que ficou para trás

- `pydantic.v1` no FastAPI (removido na 0.128.0), `fastapi-slim` (encerrado na 0.129.2), `ORJSONResponse` (depreciado na 0.131.0) ([releases](https://github.com/fastapi/fastapi/releases)).
- Python 3.10 e anteriores para FastAPI, Starlette, uvicorn e import-linter, que exigem >=3.11 (Anexo A).
- `encode/starlette` e `encode/uvicorn` como endereço: os repositórios estão em `Kludex/`.
- `ruff-lsp`, removido no ruff 0.17.0.
- `astral-sh/setup-uv@v6`: a action está na v10.
- `[tool.pytest.ini_options]` como única forma de configurar o pytest: existe `[tool.pytest]` nativo desde a 9.0.
- freezegun, pytest-archon, Esmerald, Hypercorn (0.18.0 em 08/11/2025, nenhuma release desde então) e Flask (uma release em 12 meses), pelo ritmo de lançamento (Anexo A).
- Hey API como gerador de cliente e FastAPI Users como biblioteca de login, segundo as pesquisas irmãs.

## 4. Validação da skill `panlabs-python-standards`

**Como li.** A skill tem 44 posições em seis eixos e um baseline copiável, medido contra CPython 3.14, ruff 0.15.x, pyright 1.1.4xx, import-linter 2.13, pytest 8 e pytest-asyncio 1.4.0. A régua dela exige experimento para alegação de comportamento de ferramenta. Não refiz nenhum experimento: "segue válida" abaixo quer dizer que a fonte-dona e a documentação da versão atual ainda sustentam a posição.

### 4.1 Contratos e conformidade

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 1 | Port é `Protocol`; adapter e fake herdam | Segue válida, com um detalhe a corrigir | A herança explícita está na [typing spec](https://typing.python.org/en/latest/spec/protocol.html#explicitly-declaring-implementation). A skill diz que `reportIncompatibleMethodOverride` só vira erro em strict; a doc mostra `"error"` também em Standard ([configuration.md](https://github.com/microsoft/pyright/blob/main/docs/configuration.md)). O ty tem a regra equivalente como erro por padrão |
| 2 | Trava de runtime só com implementador aberto | Segue válida | Doutrina, sem dependência de versão. No lowprofile, o Pilar Música "nasce preparado para várias fontes": se a fonte for escolhida por configuração, a condição da própria posição manda para o ramo B |
| 3 | Contract test obrigatório quando há fake | Segue válida | Doutrina |
| 4 | Fake em `tests/`, `Fake<Port>`, sem `unittest.mock` | Falta algo | A posição diz que o banimento é "grep-ável no CI", mas o `banned-api` do baseline só lista relógio e ambiente. Sem revisão humana, a regra precisa da trava |
| 5 | Port coeso com liveness de método | Falta algo | A liveness é descrita como busca de referências, sem comando no baseline. Não achei ferramenta padrão para isso (seção 7) |
| 6 | Ports em `application/ports/` | Segue válida | O contrato `layers` segue no import-linter 2.17 |

### 4.2 Composição e forma

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 7 | DI manual, `provide_*` tipada, sem container | Segue válida | `Depends -> Any` em 06/12/2026 ([fonte](https://github.com/fastapi/fastapi/blob/master/fastapi/param_functions.py)); `svcs` e `wireup`, citados nos gatilhos, seguem mantidos |
| 8 | Use-case é função module-level | Segue válida | Preferência nomeável, coerente com [Cosmic Python](https://www.cosmicpython.com/book/chapter_04_service_layer.html) |
| 9 | Transação não cruza o port; sem Unit of Work | Não avaliada | Assunto do ticket #8 |
| 10 | `async` é propriedade do I/O | Segue válida | `def` em threadpool confirmado na [doc](https://fastapi.tiangolo.com/async/). No Django a posição não se sustenta: transação não funciona em async |
| 11 | Núcleo em `dataclass(frozen=True)`; Pydantic só na borda | Segue válida | A 0.130.0 do FastAPI premia `response_model` Pydantic na borda |
| 12 | Config num ponto, fail-closed, `os.environ` banido por lint | Segue válida | `flake8-tidy-imports` segue no ruff 0.17 |

### 4.3 Topologia e kernel

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 13 | Primeiro nível é o contexto delimitado | Segue válida | Doutrina. Os contextos do lowprofile são decisão pendente |
| 14 | `application/` corta em `ports/`, `use_cases/`, `projections/` | Segue válida | Doutrina |
| 15 | Três camadas sob condição | Segue válida | As duas condições são requisito fechado no lowprofile (2.4) |
| 16 | Router dentro do contexto | Segue válida, com atenção | Desde a 0.137.0 `router.routes` é árvore, não lista; código que itera rotas quebra |
| 17 | Kernel admite por natureza | Segue válida | Doutrina |
| 18 | Contextos em DAG declarado | Segue válida | Existe o contrato `acyclic_siblings`, que a skill não usa ([docs](https://github.com/import-linter/import-linter/tree/main/docs/contract_types)) |
| 19 | Tabela mora no contexto dono | Não avaliada | Ticket #8 |
| 20 | Dono único do DDL; migração liga no arranque com lock | Falta algo | Com rolling update no Coolify, duas versões convivem: falta a regra de migração compatível com a versão anterior. Ticket #8 |
| 21 | Superfície pública do contexto (colisão aberta) | Defasada | A medição foi no import-linter 2.13. A 2.17 trouxe `private_modules` e existe `protected` com lista de importadores permitidos: dois mecanismos novos para "só pela porta pública" (2.5). Pede experimento novo |
| 22 | Raiz do pacote é só composição | Segue válida | Doutrina |

### 4.4 Modelo de erro

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 23 | Forma do erro segue a relação com o chamador | Segue válida | Doutrina |
| 24 | Escada `X \| None`, união, exceção | Segue válida | Medida sob pyright; trocar de verificador pede nova medição |
| 25 | Dispositivo de 4 peças, com `Raises:` travado | Segue válida | `DOC501` continua em preview no ruff 0.17 ([regra](https://docs.astral.sh/ruff/rules/docstring-missing-exception/)); as linhas `preview = true` e `explicit-preview-rules` continuam necessárias |
| 26 | Traduz erro de infra só onde há chamador | Segue válida | Doutrina |
| 27 | Status HTTP acoplado ao erro se a borda única é HTTP | Segue válida | No lowprofile depende do ticket #8: um job de sincronização das Integrações seria segunda borda |
| 28 | Erro mora com o contrato; registro único; `problem+json` | Falta algo | O RFC 9457 confirma o formato. A skill não diz que as respostas de erro têm de estar declaradas no OpenAPI, e a fronteira com o Next.js pede isso |

### 4.5 Doutrina de testes

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 29 | Domínio sem dublê; use-case com fake; infra real no adapter | Segue válida | Doutrina |
| 30 | Infra real fora do processo; skip no CI é falha; env própria | Incoerente com o baseline | A posição diz "nunca pela `CI` genérica"; o baseline do eixo 6 usa `CI: "true"` no passo de teste e no marker |
| 31 | Contract test como fixture parametrizada | Segue válida, com atenção | No pytest 9.2.0 `ids` e `indirect` são somente nomeados ([changelog](https://docs.pytest.org/en/stable/changelog.html)) |
| 32 | Obrigação do contract test pelo papel do dublê | Segue válida | Spotify e GitHub caem na cláusula de "port de terceiro não executável no gate": o Development Mode do Spotify tem 5 usuários (nota do mapa) |
| 33 | `tests/` espelha `src/` | Segue válida | Doutrina |
| 34 | Nome `test_<cenário>_<esperado>`, AAA | Falta algo no lowprofile | A skill a declara convenção de revisão; no lowprofile não há revisor |
| 35 | Sem threshold de cobertura; mutation testing como gatilho | Segue válida, com cenário novo | mutmut 3.10.0 e coverage 7.18.0 seguem mantidos. **Leitura:** sem revisão humana, nada confere que o agente escreveu teste; é um cenário que a régua da skill manda nomear |
| 36 | Tempo por port; relógio banido por lint | Segue válida, com detalhe defasado | A exceção local cita `freezegun`, parado desde 08/2025; o `time-machine` 3.6.0 está ativo |

As versões fixadas deste eixo estão defasadas: pytest 8 contra 9.2.0, pytest-asyncio 1.4.0 contra 1.5.0.

### 4.6 Régua de máquina

| # | Posição | Veredito | Fonte e observação |
|---|---|---|---|
| 37 | Baseline literal copiável | Defasada | ruff 0.15.x contra 0.17.6; import-linter 2.13 contra 2.17; `astral-sh/setup-uv@v6` contra v10.4.2; `py314` contra Python 3.15.2; `[tool.pytest.ini_options]` contra `[tool.pytest]` nativo. `actions/checkout@v7` está atual. `postgres:16-alpine` fica para o ticket #8 |
| 38 | Verificador de tipos strict em `src` e `tests` (pyright) | Segue válida, com o cenário mudado | pyright com 7 releases em 12 meses e sem release depois do Python 3.15; ty 1.0 estável e sem Node, mas sem preset strict e sem equivalente a `reportUnknown*` na configuração (3.3). A skill exige experimento antes de trocar |
| 39 | Lint em três camadas, 15 famílias, `select` fixo | Segue válida | O `select` fixo protege o baseline do salto de 59 para 413 regras padrão do ruff 0.16.0 |
| 40 | Fronteira de import é contrato executável | Segue válida e reforçada | A 2.16 passou a falhar quando não há contrato definido e quando o módulo proibido não existe ([release notes](https://github.com/import-linter/import-linter/blob/main/docs/release_notes.md)) |
| 41 | Gate que pode pular não é gate; sem pre-commit | Falta algo | O baseline usa `uv sync --frozen`, que não confere se o lockfile está em dia; `--locked` falha nesse caso ([doc](https://docs.astral.sh/uv/concepts/projects/sync/)). É um gate que pula em silêncio, pela definição da própria posição |
| 42 | Docstring obrigatório com isenção no adapter | Segue válida | Mesma dependência de preview da posição 25 |
| 43 | Um idioma por codebase | Segue válida; falta algo no lowprofile | Coincide com a preferência do dono. A garantia é revisão humana, que o lowprofile não tem |
| 44 | Log não é port; evento é | Segue válida; falta algo | A skill não tem posição sobre tracing. O FastAPI tem OpenTelemetry nativo desde a 0.142.0 |

### 4.7 O que falta na skill como um todo, para o lowprofile

1. **Regra para repo sem revisão humana.** As posições 4, 10, 34 e 43 e a máscara de dado pessoal em log se apoiam em revisão. Com agentes entregando direto, cada uma precisa virar trava ou ser aceita como não garantida.
2. **Monorepo.** A skill assume um pacote `src/myapp`. Não diz se o backend é membro de um workspace uv (um lockfile e um `requires-python` para tudo) ou projeto independente.
3. **Contrato OpenAPI como artefato do portão.** `operationId` estável, erro declarado, e alguma checagem de que o schema publicado não mudou sem querer.
4. **Migração compatível com a versão anterior** (posição 20).
5. **Política de pin e atualização.** FastAPI, uv e ruff estão em `0.x`; no ty e no FastAPI uma MINOR pode quebrar o build. A skill não tem posição sobre como fixar nem sobre quando subir.
6. **Segurança de borda e cadeia de suprimentos.** A skill declara as duas fora de escopo. Hoje existem limite de corpo no FastAPI (0.164.0) e `uv audit` em preview.
7. **`-W error`.** A skill o exclui por falta de cenário e deixa o gatilho: a primeira depreciação de dependência que quebrar um bump. **Leitura:** com 19 releases com quebra por ano e um `FastAPIDeprecationWarning` próprio desde a 0.127.1, o cenário deixou de ser hipotético. O pytest 9.1.0 trouxe `--max-warnings` como meio-termo.

## 5. Requisito confirmado, hipótese e decisão pendente

**Requisitos confirmados** (do mapa, não reabertos): backend em Python com clean architecture; monorepo; frontend em Next.js; Coolify; agentes entregam sem revisão humana e o CI é o portão; Pilar Música preparado para várias fontes.

**Hipóteses do dono e o que a pesquisa achou:**

| Hipótese | O que os fatos dizem |
|---|---|
| FastAPI é o framework | Sustentada na manutenção e no ecossistema; perde em estabilidade de versão, DI tipada e `problem+json` (1.3) |
| A skill é o padrão de arquitetura | Doutrina sustentada; baseline defasado; faltam sete pontos (4.7) |
| pyright strict é o verificador | Sustentada hoje; o cenário mudou com o ty 1.0 e a cadência do pyright (3.3) |
| uv e ruff | Sustentadas; os dois em `0.x`, e a OpenAI anunciou a compra da Astral (3.1, 3.2) |

**Decisões pendentes para o ticket de conversa (#22):**

1. Framework: FastAPI, Litestar v2 ou Django com Ninja.
2. Como fixar e como subir a versão do framework e das ferramentas em `0.x`.
3. Verificador de tipos: pyright, ty ou os dois por um período.
4. Alvo de Python: 3.14 ou 3.15. O pyright não lança desde antes do 3.15.0.
5. Forma da porta pública do contexto: façade, `private_modules` ou `protected`.
6. O que substitui a revisão humana nas posições que dependem dela, e se cobertura ou mutação entram no portão.
7. Backend como membro de workspace uv ou como projeto independente no monorepo.
8. Quais são os contextos delimitados e se as fontes do Pilar Música são conjunto fechado (ramo A) ou aberto (ramo B).

## 6. Sugestão

**Sugestão:** ficar com o FastAPI e com a forma de arquitetura da skill, e pôr três correções como condição de entrada: versão do FastAPI fixada exata, com atualização por PR automático que o CI julga; baseline da skill atualizado (ruff 0.17, import-linter 2.17, `setup-uv` v10, `uv sync --locked`, pytest 9); e pyright strict mantido no portão até um experimento medir o ty contra as posições 1, 24 e 38.

**Impacto:** mantém o que o dono já sabe operar e o único framework com manutenção folgada; aceita o custo de acompanhar cerca de cem releases por ano de uma dependência em `0.x`; escreve o `problem+json` à mão; e adia a troca de verificador de tipos até existir medição, em vez de trocar por uma versão 1.0 de cinco dias.

## 7. O que ficou sem fonte primária

- **Fechamento da compra da Astral.** Só há o anúncio de 19/03/2026 e o rodapé do site.
- **Motivo da queda de cadência do pyright.** Não achei comunicado.
- **Suporte do pyright 1.1.414 à sintaxe do Python 3.15.** Não conferido.
- **Desempenho comparado dos frameworks.** O único número é o do próprio FastAPI.
- **DRF:** async, tipagem e geração de OpenAPI não foram conferidos.
- **Bibliotecas de DI:** não conferi se wireup, dishka, svcs e as demais dão verificação estática do encaixe.
- **pytest-asyncio 2.0.0a1:** o changelog consultado não cobre.
- **Liveness de método de port:** não achei ferramenta padrão.
- **tach:** só o ritmo de releases; não conferi roadmap nem quem mantém.
- **`uv audit`:** não conferi em qual versão do uv entrou.
- **Herança explícita de `Protocol` na typing spec:** citei o link sem reabrir a página nesta pesquisa.
- **Experimentos da skill:** nenhum foi refeito em ruff 0.17, import-linter 2.17, pytest 9 ou ty 1.x.
- **Pesquisas de uso** (Python Developers Survey e afins): não consultadas.
- **Fatos das pesquisas de autenticação e de deploy:** registrados como me foram passados, sem link e sem reconferir.

## Anexo A. Versões conferidas no PyPI e no GitHub em 06/12/2026

Fonte de cada linha: a API JSON do PyPI (`https://pypi.org/pypi/<pacote>/json`), consultada em 06/12/2026. "Releases 12m" conta os uploads entre 06/12/2025 e 06/12/2026, incluindo pré-lançamentos. Estrelas e contagem de commits vêm da API do GitHub na mesma data.

| Pacote | Última versão | Data | `requires-python` | Releases 12m |
|---|---|---|---|---|
| [fastapi](https://pypi.org/project/fastapi/) | 0.165.2 | 05/12/2026 | >=3.11 | 117 |
| [starlette](https://pypi.org/project/starlette/) | 1.10.0 | 24/10/2026 | >=3.11 | 20 |
| [pydantic](https://pypi.org/project/pydantic/) | 2.14.4 | 19/11/2026 | >=3.10 | 20 |
| [litestar](https://pypi.org/project/litestar/) | 2.25.0 | 18/10/2026 | >=3.8,<4.0 | 8 |
| [django](https://pypi.org/project/Django/) | 6.1.4 | 02/12/2026 | >=3.12 | 33 |
| [django-ninja](https://pypi.org/project/django-ninja/) | 1.8.0 | 08/11/2026 | >=3.7 | 18 |
| [djangorestframework](https://pypi.org/project/djangorestframework/) | 3.18.3 | 06/10/2026 | >=3.10 | 7 |
| [msgspec](https://pypi.org/project/msgspec/) | 0.23.0 | 28/11/2026 | >=3.10 | 4 |
| [uvicorn](https://pypi.org/project/uvicorn/) | 0.55.0 | 28/11/2026 | >=3.11 | 23 |
| [granian](https://pypi.org/project/granian/) | 2.8.10 | 03/12/2026 | >=3.10 | 22 |
| [hypercorn](https://pypi.org/project/hypercorn/) | 0.18.0 | 08/11/2025 | >=3.10 | 0 |
| [import-linter](https://pypi.org/project/import-linter/) | 2.17 | 18/11/2026 | >=3.11 | 10 |
| [grimp](https://pypi.org/project/grimp/) | 3.20 | 13/11/2026 | >=3.11 | 7 |
| [tach](https://pypi.org/project/tach/) | 0.35.3 | 06/10/2026 | >=3.10 | 12 |
| [pytestarch](https://pypi.org/project/pytestarch/) | 5.1.1 | 08/11/2026 | >=3.11 | 3 |
| [pytest-archon](https://pypi.org/project/pytest-archon/) | 0.0.7 | 19/09/2025 | >=3.8 | 0 |
| [uv](https://pypi.org/project/uv/) | 0.13.13 | 04/12/2026 | >=3.8 | 101 |
| [ruff](https://pypi.org/project/ruff/) | 0.17.6 | 19/11/2026 | >=3.7 | 47 |
| [ty](https://pypi.org/project/ty/) | 1.2.0 | 05/12/2026 | >=3.8 | 121 |
| [pyrefly](https://pypi.org/project/pyrefly/) | 1.5.2 | 03/12/2026 | >=3.8 | 66 |
| [pyright](https://pypi.org/project/pyright/) | 1.1.414 | 10/09/2026 | >=3.7 | 7 |
| [basedpyright](https://pypi.org/project/basedpyright/) | 1.40.2 | 04/10/2026 | >=3.10 | 27 |
| [mypy](https://pypi.org/project/mypy/) | 2.4.1 | 28/10/2026 | >=3.10 | 11 |
| [zuban](https://pypi.org/project/zuban/) | 0.11.1 | 27/11/2026 | >=3.7 | 23 |
| [pytest](https://pypi.org/project/pytest/) | 9.2.0 | 27/10/2026 | >=3.10 | 5 |
| [pytest-asyncio](https://pypi.org/project/pytest-asyncio/) | 1.5.0 (2.0.0a1 em 13/11/2026) | 12/11/2026 | >=3.10 | 8 |
| [anyio](https://pypi.org/project/anyio/) | 4.16.0 | 01/11/2026 | >=3.10 | 8 |
| [hypothesis](https://pypi.org/project/hypothesis/) | 6.170.30 | 06/12/2026 | >=3.11 | 144 |
| [schemathesis](https://pypi.org/project/schemathesis/) | 4.35.0 | 04/12/2026 | >=3.11 | 110 |
| [mutmut](https://pypi.org/project/mutmut/) | 3.10.0 | 02/12/2026 | >=3.10 | 7 |
| [time-machine](https://pypi.org/project/time-machine/) | 3.6.0 | 25/10/2026 | >=3.11 | 7 |
| [freezegun](https://pypi.org/project/freezegun/) | 1.5.5 | 09/08/2025 | >=3.8 | 0 |
| [testcontainers](https://pypi.org/project/testcontainers/) | 4.15.0 | 24/07/2026 | >=3.10 | 8 |
| [coverage](https://pypi.org/project/coverage/) | 7.18.0 | 29/11/2026 | >=3.11 | 25 |
| [pytest-xdist](https://pypi.org/project/pytest-xdist/) | 3.8.0 | 01/07/2025 | >=3.9 | 0 |
| [pydantic-settings](https://pypi.org/project/pydantic-settings/) | 2.16.4 | 03/12/2026 | >=3.11 | 11 |
| [httpx](https://pypi.org/project/httpx/) | 0.29.0 | 26/11/2026 | >=3.10 | 4 |
| [dishka](https://pypi.org/project/dishka/) | 1.10.1 | 25/04/2026 | >=3.10 | 5 |
| [dependency-injector](https://pypi.org/project/dependency-injector/) | 4.49.1 | 18/06/2026 | >=3.8 | 2 |
| [svcs](https://pypi.org/project/svcs/) | 26.2.0 | 24/08/2026 | >=3.10 | 2 |
| [wireup](https://pypi.org/project/wireup/) | 2.13.1 | 03/11/2026 | >=3.10 | 21 |
| [that-depends](https://pypi.org/project/that-depends/) | 4.3.2 | 05/12/2026 | >=3.11 | 14 |
| [poetry](https://pypi.org/project/poetry/) | 2.5.2 | 21/11/2026 | >=3.10 | 12 |
| [pdm](https://pypi.org/project/pdm/) | 2.29.8 | 30/11/2026 | >=3.10 | 20 |
| [hatch](https://pypi.org/project/hatch/) | 1.18.2 | 28/10/2026 | >=3.10 | 9 |
| [black](https://pypi.org/project/black/) | 26.12.0 | 06/12/2026 | >=3.11 | 10 |
| [pylint](https://pypi.org/project/pylint/) | 4.1.5 | 29/11/2026 | >=3.10 | 12 |
| [robyn](https://pypi.org/project/robyn/) | 0.88.0 | 25/06/2026 | n/d | 16 |
| [sanic](https://pypi.org/project/sanic/) | 25.12.1 | 31/05/2026 | >=3.10 | 3 |
| [quart](https://pypi.org/project/Quart/) | 0.23.1 | 29/08/2026 | >=3.13 | 4 |
| [blacksheep](https://pypi.org/project/blacksheep/) | 2.6.4 | 11/10/2026 | >=3.10 | 11 |
| [falcon](https://pypi.org/project/falcon/) | 4.4.0 | 30/09/2026 | >=3.9 | 7 |
| [flask](https://pypi.org/project/Flask/) | 3.1.3 | 19/02/2026 | >=3.9 | 1 |
| [esmerald](https://pypi.org/project/esmerald/) | 3.9.4 | 30/09/2025 | >=3.10 | 0 |
| [ravyn](https://pypi.org/project/ravyn/) | 0.4.3 | 28/09/2026 | >=3.10,<3.15 | 12 |
| [django-bolt](https://pypi.org/project/django-bolt/) | 0.13.0 | 24/10/2026 | >=3.12 | 50 |
| [django-modern-rest](https://pypi.org/project/django-modern-rest/) | 0.17.0 | 01/11/2026 | >=3.11 | 19 |
| [fastapi-cloud-cli](https://pypi.org/project/fastapi-cloud-cli/) | 0.29.0 | 04/12/2026 | >=3.11 | 32 |
