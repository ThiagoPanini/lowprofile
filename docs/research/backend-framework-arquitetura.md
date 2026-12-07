Estado: em andamento

# Framework e arquitetura do backend Python (ticket #7)

Pesquisa do ticket [#7](https://github.com/ThiagoPanini/lowprofile/issues/7) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Como ler.** Cada afirmação traz a fonte ao lado. Versões e datas vêm da API do PyPI e da API do GitHub, consultadas em 06/12/2026 (Anexo A). O que é inferência minha está marcado como "Leitura". O que não consegui conferir em fonte primária está na seção 7. Persistência e jobs são do ticket #8 e só aparecem onde tocam o framework.

## Resposta curta

1. **Framework.** O FastAPI é o mais mantido e o de maior ecossistema, e continua em `0.x` com quebra de compatibilidade em versão MINOR: 19 releases com seção "Breaking Changes" em 12 meses. O Litestar está parado no v2, com o v3 atrasado por falta de mantenedores. O Django 6.1 é o mais estável, e a própria documentação diz que transação não funciona em modo async.
2. **Arquitetura.** A forma que a skill do dono descreve (ports em `Protocol`, DI manual, casos de uso como função, contratos de import) continua sustentada pelas ferramentas de hoje. O que impede a erosão é o par verificador de tipos mais `import-linter`, e os dois seguem vivos.
3. **Ferramental.** `uv` e `ruff` seguem como padrão. O que mudou em 2026 foi o verificador de tipos: o `ty` chegou à versão 1.0 em 01/12/2026 e o `pyright` caiu para 7 releases em 12 meses.
4. **Skill.** Das 44 posições, a doutrina segue válida. O que está defasado é o baseline copiável (versões, actions, alvo de Python) e o que falta é o que o lowprofile tem de diferente: nenhum humano revisa PR, o repo é monorepo, o deploy é rolling e há um contrato OpenAPI consumido pelo Next.js.

## 1. Framework

### 1.1 Quadro comparativo

| | FastAPI | Litestar | Django + Ninja | Django + DRF |
|---|---|---|---|---|
| Última versão | 0.165.2, 05/12/2026 | 2.25.0, 18/10/2026 | Django 6.1.4 (02/12/2026) + Ninja 1.8.0 (08/11/2026) | Django 6.1.4 + DRF 3.18.3 (06/10/2026) |
| Releases em 12 meses | 117 | 8 | Django 33 (três séries), Ninja 18 | DRF 7 |
| Estrelas no GitHub | 105.302 | 8.581 | Django 91.302, Ninja 9.262 | DRF 30.338 |
| Política de versão | `0.x`, quebra em MINOR | SemVer, série 2.x desde 2023 | Django com depreciação formal; calendário a partir do "Django 2028" | idem Django |
| Python mínimo | 3.11 | 3.8 no v2, 3.11 no `main` | 3.12 | 3.12 (pelo Django) |
| Base | Starlette 1.x + Pydantic 2 | ASGI próprio + msgspec | Django + Pydantic | Django + serializers próprios |

Fontes: [PyPI](https://pypi.org/) e API do GitHub (Anexo A); [pyproject do Litestar no `main`](https://github.com/litestar-org/litestar/blob/main/pyproject.toml); [notas do Django 6.1](https://docs.djangoproject.com/en/6.1/releases/6.1/).

### 1.2 FastAPI: o que é fato hoje

- **Versão e ritmo.** 0.165.2 em 05/12/2026; 117 releases e 1.804 commits em 52 semanas ([PyPI](https://pypi.org/project/fastapi/), [repo](https://github.com/fastapi/fastapi)).
- **Segue em `0.x` por escolha declarada.** A documentação diz: "any version below 1.0.0 could potentially add breaking changes" e "Breaking changes and new features are added in MINOR versions". A recomendação oficial é fixar a versão exata ou a faixa de PATCH e subir de versão rodando os testes ([Versions](https://fastapi.tiangolo.com/deployment/versions/)). A página não fala de plano para a 1.0.
- **Requisitos.** Python >=3.11 desde a 0.162.6 (13/11/2026); `pydantic.v1` removido na 0.128.0 (27/12/2025); Starlette 1.x aceito desde a 0.133.0 (24/02/2026); Python 3.15 desde a 0.162.3 (10/11/2026); Python 3.14 free-threaded desde a 0.136.0 (16/04/2026) ([releases](https://github.com/fastapi/fastapi/releases)).
- **A base estabilizou.** O Starlette chegou à 1.0.0 em 22/03/2026, "after nearly eight years" ([release](https://github.com/Kludex/starlette/releases/tag/1.0.0)). O repositório saiu de `encode/` e hoje é `Kludex/starlette`; o mesmo vale para o `uvicorn` (API do GitHub).
- **O que entrou em 2026** ([releases](https://github.com/fastapi/fastapi/releases)):
  - 0.130.0: serialização JSON pelo Pydantic em Rust quando há tipo de retorno ou `response_model` Pydantic ("2x (or more) performance increase", número do próprio projeto);
  - 0.131.0: `ORJSONResponse` e `UJSONResponse` depreciados;
  - 0.132.0: `strict_content_type` ligado por padrão;
  - 0.134.0: streaming de JSON Lines; 0.135.0: Server-Sent Events;
  - 0.138.0 a 0.141.0: `app.frontend()` para servir o build de um frontend;
  - 0.142.0: suporte nativo a OpenTelemetry; 0.143.0 tornou o exporter automático opt-in;
  - 0.163.0: `Depends(max_concurrency=...)`; 0.164.0: limite de tamanho do corpo; 0.165.0: limites de parsing de formulário.
- **`Depends` continua sem tipo.** A função é declarada como `def Depends(...) -> Any` no código de hoje ([param_functions.py](https://github.com/fastapi/fastapi/blob/master/fastapi/param_functions.py)). Desde a 0.121.0 há `scope="function" | "request"` para dependências com `yield`.
- **Erro padrão.** O corpo de erro padrão é `{"detail": ...}`, não `application/problem+json`, segundo a [pesquisa da fronteira com o Next.js](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md). Nenhuma nota de release do FastAPI entre 09/2025 e 12/2026 menciona "problem" ou "9457" (busca minha nas [notas de release](https://github.com/fastapi/fastapi/releases)).

### 1.3 Onde o FastAPI perde

1. **Estabilidade de versão.** Em 12 meses, 19 releases trouxeram seção "Breaking Changes"; 10 delas saíram em seis dias, de 18 a 23/10/2026 (0.145.0 a 0.162.0), mexendo em valores padrão de parâmetros, formulários e corpo JSON nulo. A 0.162.6, uma versão PATCH, removeu o suporte ao Python 3.10 ([releases](https://github.com/fastapi/fastapi/releases)). **Leitura:** num repo em que agentes entregam sem revisão humana, a versão tem de ser fixada exata e a atualização vira tarefa própria, com a suíte como juiz.
2. **Concentração num autor.** `tiangolo` tem 2.354 commits; as quatro posições seguintes no ranking de contribuidores são bots ([contributors](https://github.com/fastapi/fastapi/graphs/contributors)). Os PRs de feature e de quebra de 2026 listados acima são quase todos dele.
3. **Injeção de dependência sem verificação estática.** `Depends -> Any` quer dizer que o tipo do provider nunca é cruzado com a anotação do parâmetro. É o argumento da posição 7 da skill do dono, e a premissa segue verdadeira no código de 06/12/2026.
4. **Erro fora do padrão RFC 9457.** O formato `problem+json` precisa ser escrito à mão (handlers de exceção e respostas declaradas no OpenAPI). O Litestar traz plugin pronto (ver 1.4).
5. **Superfície que cresce em direção ao produto do autor.** 2026 trouxe `app.frontend()`, `@app.vibe()` (0.135.3, 01/04/2026), exporter OpenTelemetry automático que virou opt-in por quebra na 0.143.0, e um CLI de nuvem com 32 releases em 12 meses ([fastapi-cloud-cli](https://pypi.org/project/fastapi-cloud-cli/)). **Leitura:** nada disso é obrigatório, mas é superfície que muda e que o lowprofile não usa, porque o deploy é no Coolify.
6. **Recomendação de cliente desatualizada.** A documentação ainda recomenda o gerador Hey API, que está parado ([pesquisa da fronteira](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md)).

O que pesa a favor: é o único dos quatro com suporte a Python 3.15 um mês depois do lançamento, SSE e OpenTelemetry nativos, limites de corpo embutidos, e é o framework que o `ty` e o Pydantic testam contra si ("Pydantic includes the tests for FastAPI with its own tests", [Versions](https://fastapi.tiangolo.com/deployment/versions/)).

### 1.4 Litestar

- **Estado.** Última versão 2.25.0 (18/10/2026), 8 releases em 12 meses. O `main` está em `3.0.0b0` e não há nenhuma versão 3.x no PyPI ([PyPI](https://pypi.org/project/litestar/), [pyproject](https://github.com/litestar-org/litestar/blob/main/pyproject.toml)).
- **O v3 está atrasado por falta de gente.** O anúncio de 26/07/2026, de um dos mantenedores, diz: "Litestar 3.0 will probably release some time within 2026", "I currently expect the beta to land by the end of this summer" e que o que falta para o beta é um "DI overhaul" que está "currently blocked by a lack of maintainer resources" ([v3 announcement](https://litestar.dev/blog/v3-announcement)). Em 06/12/2026 o beta não foi publicado.
- **O v2 está recebendo depreciações** que preparam o v3: `MiddlewareProtocol` (02/12/2026), `DTOConfig.experimental_codegen_backend` (26/11/2026) ([branch v2](https://github.com/litestar-org/litestar/commits/v2)).
- **O que o v3 promete:** DI por tipo ao lado da DI por nome, logging reduzido a stdlib ou structlog, roteamento reescrito ([v3 announcement](https://litestar.dev/blog/v3-announcement)).
- **Leitura:** adotar o Litestar hoje é começar no v2 e migrar para o v3 em data incerta. As vantagens técnicas dele (DI tipada, `problem+json` pronto) ou ainda não saíram ou são plugin.

### 1.5 Django com Ninja ou DRF

- **Django 6.1** saiu em 05/08/2026, suporta Python 3.12 a 3.15 e muda para versionamento por calendário: o que seria 7.0 vira "Django 2028" ([notas](https://docs.djangoproject.com/en/6.1/releases/6.1/)).
- **Async tem limite declarado.** "Transactions do not yet work in async mode. If you have a piece of code that needs transactions behavior, we recommend you write that piece as a single synchronous function and call it using `sync_to_async()`". Conexões persistentes (`CONN_MAX_AGE`) devem ser desligadas em modo async ([Async](https://docs.djangoproject.com/en/6.1/topics/async/)).
- **django-ninja 1.8.0** (08/11/2026) documenta webhooks no OpenAPI 3.1 e publica `llms.txt`. O autor tem 949 commits; o segundo colaborador, 55 ([repo](https://github.com/vitalik/django-ninja)).
- **DRF 3.18.3** (06/10/2026), 7 releases em 12 meses ([PyPI](https://pypi.org/project/djangorestframework/)).
- **Leitura:** o Django ganha em estabilidade e perde no encaixe com o requisito fechado de clean architecture. O ORM é o centro do framework, e a própria skill do dono diz que a posição das três camadas "não é pra ti" quando o projeto tem "domínio fino e ORM no centro". A falta de transação em async bate de frente com a posição 10 da skill (port `async` quando o adapter faz I/O).

### 1.6 Outras alternativas vivas

Fatos do PyPI (Anexo A), sem avaliação de mérito:

- **Starlette puro:** 1.10.0, 20 releases em 12 meses. É a base do FastAPI.
- **django-bolt** 0.13.0 e **django-modern-rest** 0.17.0: os dois nasceram em 10/2025, estão em `0.x` e lançam muito (50 e 19 releases em 12 meses).
- **Robyn** 0.88.0 (última em 25/06/2026), **Sanic** 25.12.1 (3 releases em 12 meses), **Quart** 0.23.1 (exige Python >=3.13), **BlackSheep** 2.6.4, **Falcon** 4.4.0, **Flask** 3.1.3 (1 release em 12 meses).
- **Esmerald** não lança desde 30/09/2025; o sucessor publicado pelo mesmo autor é o **Ravyn** 0.4.3.

### 1.7 O que as pesquisas irmãs pedem do framework

Registrado sem reabrir:

- **Fronteira com o Next.js** ([pesquisa](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md)): `operationId` estável (no FastAPI, `generate_unique_id_function`) e `problem+json` (RFC 9457) declarado como resposta de erro. O FastAPI tem SSE nativo desde a 0.135.0.
- **Autenticação:** o Python não tem biblioteca completa de login (FastAPI Users está em modo de manutenção). O backend valida sessão por tabela compartilhada ou por JWT em JWKS e guarda cifrados os tokens das Integrações. **Leitura:** isso tira do Django a vantagem do `django.contrib.auth`, porque o login mora fora do Python.
- **Deploy no Coolify:** duas versões do código convivem durante o rolling update, o que exige migrações compatíveis com a versão anterior.

## 2. Arquitetura

### 2.1 Como clean architecture se expressa em Python hoje

- **Port como `typing.Protocol`.** A especificação de tipos permite declarar a implementação de forma explícita, herdando do protocolo ([typing spec, Protocols](https://typing.python.org/en/latest/spec/protocol.html#explicitly-declaring-implementation)). É a base da posição 1 da skill.
- **Caso de uso como função que recebe o repositório.** [a conferir: Cosmic Python]
- **Borda com Pydantic, núcleo com `dataclass`.** A serialização rápida do FastAPI 0.130.0 só vale "when there's a Pydantic return type or response model" ([releases](https://github.com/fastapi/fastapi/releases/tag/0.130.0)). **Leitura:** isso reforça a posição 11 da skill: Pydantic na borda, com `response_model` declarado, e tipos próprios no núcleo.

### 2.2 Injeção de dependência

| Opção | Estado em 06/12/2026 | Verificação estática do encaixe |
|---|---|---|
| DI manual com factory tipada (posição 7 da skill) | não depende de biblioteca | sim, pelo tipo de retorno da factory |
| `Depends` do FastAPI | nativo | não: `-> Any` ([fonte](https://github.com/fastapi/fastapi/blob/master/fastapi/param_functions.py)) |
| [wireup](https://pypi.org/project/wireup/) | 2.13.1, 21 releases em 12 meses, 443 estrelas | não conferido |
| [dishka](https://pypi.org/project/dishka/) | 1.10.1 (25/04/2026), 1.319 estrelas | não conferido |
| [svcs](https://pypi.org/project/svcs/) | 26.2.0 (24/08/2026), 422 estrelas | não conferido |
| [dependency-injector](https://pypi.org/project/dependency-injector/) | 4.49.1 (18/06/2026), 4.924 estrelas, 2 releases em 12 meses | não conferido |
| [that-depends](https://pypi.org/project/that-depends/) | 4.3.2 (05/12/2026) | não conferido |

Os dois gatilhos de reabertura da posição 7 citam `svcs` e `wireup`; os dois seguem mantidos.

### 2.3 Modelo de erro

- O formato de erro de API padronizado é o RFC 9457, `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)). [a conferir: obsoleta 7807]
- No FastAPI o formato tem de ser montado por handlers; no Litestar há plugin. [a conferir: Litestar]
- Python não tem exceções verificadas; a skill trava o contrato de `Raises:` com as regras `DOC501` e `DOC502` do ruff. [a conferir: estado das regras]

### 2.4 Por funcionalidade ou por camada

- A skill registra que 0 de 6 backends de produção estudados têm camadas hexagonais dentro do pacote de funcionalidade, e sustenta as três camadas só sob condição (posição 15).
- [a conferir: template oficial do FastAPI e Cosmic Python]

### 2.5 Como se impede a erosão por máquina

| Ferramenta | Estado em 06/12/2026 | O que trava |
|---|---|---|
| [import-linter](https://pypi.org/project/import-linter/) | 2.17 (18/11/2026), 10 releases em 12 meses; repo em `import-linter/import-linter` | contratos de import (`layers`, `forbidden`, `independence`) [a conferir: novidades 2.14 a 2.17] |
| [grimp](https://pypi.org/project/grimp/) | 3.20 (13/11/2026) | grafo de imports que o import-linter usa |
| [tach](https://pypi.org/project/tach/) | 0.35.3 (06/10/2026); repo em `tach-org/tach` | módulos e interfaces públicas [a conferir: estado] |
| [pytestarch](https://pypi.org/project/pytestarch/) | 5.1.1 (08/11/2026), 180 estrelas | regras de arquitetura como teste pytest |
| [pytest-archon](https://pypi.org/project/pytest-archon/) | 0.0.7 (19/09/2025), nenhuma release em 12 meses | idem |
| ruff `TID251` (banned-api) | no ruff 0.17.6 | leitura de relógio e de ambiente fora do módulo dono |
| verificador de tipos em modo estrito | ver 3.3 | conformidade de adapter e fake com o port |

## 3. Ferramental

### 3.1 Gerenciador de pacotes

- **uv** 0.13.13 (04/12/2026), 101 releases em 12 meses, 93.104 estrelas ([PyPI](https://pypi.org/project/uv/), [repo](https://github.com/astral-sh/uv)). Segue em `0.x`.
- **A Astral foi comprada.** A OpenAI anunciou a aquisição em 19/03/2026: "after closing OpenAI plans to support Astral's open source products" e "the Astral team will join the Codex team" ([OpenAI](https://openai.com/index/openai-to-acquire-astral), [Astral](https://astral.sh/blog/openai)). O rodapé do site da Astral hoje traz "Copyright (c) 2026 OpenAI"; não achei anúncio de fechamento do negócio.
- **Novidades de 2026:** verificação de vulnerabilidade e malware no uv ([post de 08/06/2026](https://astral.sh/blog/uv-audit)) e integração entre uv e ty ([post de 13/10/2026](https://astral.sh/blog/uv-ty-integration)). [a conferir: detalhes]
- **Alternativas vivas:** Poetry 2.5.2, PDM 2.29.8, Hatch 1.18.2 (Anexo A).

### 3.2 Linter e formatador

- **ruff** 0.17.6 (19/11/2026), 47 releases em 12 meses ([PyPI](https://pypi.org/project/ruff/)). Segue em `0.x`; a 0.16.0 saiu em 23/07/2026 ([post](https://astral.sh/blog/ruff-v0.16.0)). [a conferir: mudanças 0.16 e 0.17]
- **Black** 26.12.0 e **Pylint** 4.1.5 seguem lançando (Anexo A). O próprio FastAPI usa ruff, mypy e ty no seu CI ([releases 0.135.2, 0.135.3 e 0.136.1](https://github.com/fastapi/fastapi/releases)).

### 3.3 Verificador de tipos

| Ferramenta | Versão | Releases em 12 meses | Observação |
|---|---|---|---|
| [pyright](https://github.com/microsoft/pyright) | 1.1.414, 09/09/2026 | 7 | cadência caiu; `main` já marca 1.1.415 desde 18/11/2026 sem release |
| [basedpyright](https://pypi.org/project/basedpyright/) | 1.40.2, 04/10/2026 | 27 | fork do pyright |
| [mypy](https://pypi.org/project/mypy/) | 2.4.1, 28/10/2026 | 11 | [a conferir: 2.0] |
| [ty](https://github.com/astral-sh/ty) | 1.2.0, 05/12/2026 | 121 | 1.0.0 em 01/12/2026 |
| [pyrefly](https://github.com/pyrefly-org/pyrefly) | 1.5.2, 03/12/2026 | 66 | [a conferir: 1.0] |
| [zuban](https://pypi.org/project/zuban/) | 0.11.1, 27/11/2026 | 23 | |

- **pyright.** As releases de 2026: 1.1.408 (08/01), 1.1.409 (16/04), 1.1.410 (23/05), 1.1.411 (25/06), 1.1.412 (12/08), 1.1.413 e 1.1.414 (09/09). Em 2025 a cadência era de uma a três por mês ([releases](https://github.com/microsoft/pyright/releases)). Os commits recentes são de Bill Schnurr e Rich Chiodo; o autor histórico, Eric Traut, soma 7.698 dos commits ([commits](https://github.com/microsoft/pyright/commits/main), [contributors](https://github.com/microsoft/pyright/graphs/contributors)). Não achei comunicado oficial sobre a mudança de cadência.
- **ty 1.0** ([release](https://github.com/astral-sh/ty/releases/tag/1.0.0), [anúncio](https://astral.sh/blog/ty-1.0)):
  - "This is the first stable release of ty [...] We're now ready to recommend ty for production use to all users."
  - passa em 95% dos arquivos da suíte de conformidade de tipos do Python, contra 29% no beta e 57% do mypy; 14 falsos positivos e 13 falsos negativos, contra 190 e 109 do mypy (números da Astral);
  - suporte embutido a Pydantic, Django, attrs e pytest; não há sistema de plugins;
  - não há um modo `strict` único como o do pyright: o rigor vem de opções e regras opt-in (`strict-generic-narrowing`, `unsound-return`, `missing-type-argument`);
  - política de versão: "Patch releases will be limited to bug fixes. Minor releases may include changes to type-checking behavior that introduce new type errors."
  - é binário Rust, sem Node. A posição 38 da skill lista "pyright arrasta Node" como condição.

### 3.4 Testes

- **pytest** 9.2.0 (27/10/2026) ([PyPI](https://pypi.org/project/pytest/)). [a conferir: mudanças do 9]
- **pytest-asyncio** 1.5.0 (12/11/2026), com 2.0.0a1 publicado em 13/11/2026 ([PyPI](https://pypi.org/project/pytest-asyncio/)). [a conferir]
- **hypothesis** 6.170.30 e **schemathesis** 4.35.0 (testes gerados a partir do OpenAPI) seguem com mais de 100 releases em 12 meses (Anexo A).
- **time-machine** 3.6.0 lança; **freezegun** não lança desde 09/08/2025 (Anexo A).
- **testcontainers** 4.15.0 (24/07/2026), **mutmut** 3.10.0 (02/12/2026), **coverage** 7.18.0 (Anexo A).

### 3.5 Python

[a conferir: data do 3.15]

### 3.6 O que ficou para trás

- `pydantic.v1` no FastAPI (removido na 0.128.0), `fastapi-slim` (encerrado na 0.129.2), `ORJSONResponse` (depreciado na 0.131.0) ([releases](https://github.com/fastapi/fastapi/releases)).
- Python 3.10 e anteriores para FastAPI, Starlette e uvicorn, que exigem >=3.11 (Anexo A).
- `encode/starlette` e `encode/uvicorn` como endereço: os repositórios estão em `Kludex/`.
- freezegun, pytest-archon, Esmerald, Hypercorn (0.18.0 em 08/11/2025, nenhuma release desde então) e Flask (uma release em 12 meses) pelo ritmo de lançamento (Anexo A).
- Hey API como gerador de cliente e FastAPI Users como biblioteca de login, segundo as pesquisas irmãs.

## 4. Validação da skill `panlabs-python-standards`

[em redação]

## 5. Requisito confirmado, hipótese e decisão pendente

[em redação]

## 6. Sugestão

[em redação]

## 7. O que ficou sem fonte primária

[em redação]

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
