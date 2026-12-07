Estado: em andamento

# Ferramental do monorepo (ticket #12)

Pesquisa feita em 06/12/2026 para o mapa #2. Pergunta: como organizar e operar um monorepo com um backend Python e um frontend Next.js?

Convenções deste arquivo:

- Cada afirmação traz a fonte ao lado. Fonte é documentação oficial, repositório ou nota de versão da própria ferramenta.
- "Medido na máquina" quer dizer comando rodado na máquina do dono em 06/12/2026.
- "Leitura" marca interpretação desta pesquisa, separada dos fatos.
- O que o dono já usa em outros repositórios aparece como **hipótese a validar**, nunca como base.
- Fatos primeiro; a única sugestão está no fim, marcada como "Sugestão". A decisão é do dono, em outro ticket.

## Ponto de partida: o que o dono já usa (hipótese a validar)

Lido em 06/12/2026 nos repositórios locais `~/workspaces/minimal-me` e `~/workspaces/wt-216` (travelmanager):

- `apps/web` (Next.js) e `apps/api` (Python, FastAPI) lado a lado; nenhuma pasta `packages/`.
- pnpm workspace na raiz (`pnpm-workspace.yaml` com `apps/*`), `packageManager` fixado no `package.json` da raiz.
- O projeto uv mora isolado em `apps/api` (`pyproject.toml` e `uv.lock` dentro da pasta); não há workspace uv na raiz.
- Sem orquestrador: os comandos são scripts do `package.json` da raiz (`pnpm check`, `pnpm verify`) que chamam `pnpm --filter`.
- Biome, lefthook e commitlint na raiz; um `Dockerfile` por app, com a raiz do repositório como contexto de build.

Versões na máquina (medido): Node 24.18.0, pnpm 11.17.0, uv 0.11.7, Docker 29.1.3.

## 1. Workspaces: uv e pnpm na mesma raiz

### 1.1 Versões em 06/12/2026

| Ferramenta | Última estável | Na máquina do dono | Fonte |
| --- | --- | --- | --- |
| uv | 0.13.13 (04/12/2026) | 0.11.7 | [releases](https://github.com/astral-sh/uv/releases) |
| pnpm | 12.26.0 (02/12/2026), tag `latest` do npm; a linha 11 segue em 11.29.0 (`latest-11`) | 11.17.0 | [releases](https://github.com/pnpm/pnpm/releases), `npm view pnpm dist-tags` (medido) |
| Next.js | 16.5.0 (02/12/2026) | n/a | [releases](https://github.com/vercel/next.js/releases) |

- O pnpm 12 saiu em 26/08/2026 e é uma reescrita: "pnpm 12 is stable. It is a rewrite of pnpm in Rust." ([post da 12.0](https://pnpm.io/blog/releases/12.0), [nota da v12.0.0](https://github.com/pnpm/pnpm/releases/tag/v12.0.0)). A documentação em pnpm.io já descreve o 12 por padrão (mesmo post).
- O pnpm 12 recusa chave desconhecida no `pnpm-workspace.yaml` (`ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS`) quando o projeto fixa uma versão que o pnpm em uso satisfaz ([nota da v12.0.0](https://github.com/pnpm/pnpm/releases/tag/v12.0.0)). Para um agente isso é bom: erro de digitação em configuração vira falha, não silêncio.
- O pnpm 12 baixa e usa o Node.js fixado em `devEngines.runtime` / `engines.runtime` no primeiro uso, conferindo a assinatura do time de release do Node ([nota da v12.0.0](https://github.com/pnpm/pnpm/releases/tag/v12.0.0)). O uv já instala e fixa o Python (`uv python install`, `uv python pin`; [CLI](https://docs.astral.sh/uv/reference/cli/)). Consequência: as duas linguagens têm a versão do runtime fixada pelo próprio gerenciador de pacotes, sem um gerenciador de versões à parte.
- Dentro de sandbox de agente que só dá escrita na pasta do projeto, o pnpm 12 cria a store em `<project>/node_modules/.pnpm-store`, em vez de copiar cada pacote de uma store em outro volume ([nota da v12.0.0](https://github.com/pnpm/pnpm/releases/tag/v12.0.0)).

### 1.2 Workspace do uv (fatos)

Fonte de todos os itens: [Using workspaces](https://docs.astral.sh/uv/concepts/projects/workspaces/) (texto conferido na tag 0.13.13), salvo indicação.

- Um workspace é "a collection of one or more packages, called workspace members, that are managed together"; cada membro tem o próprio `pyproject.toml`, mas "the workspace shares a single lockfile".
- Declara-se com `[tool.uv.workspace]` (`members` obrigatório, `exclude` opcional, ambos listas de globs). "Every directory included by the `members` globs (and not excluded by the `exclude` globs) must contain a `pyproject.toml` file."
- Dependência entre membros: `[tool.uv.sources] nome = { workspace = true }`; "Dependencies between workspace members are editable."
- `uv lock` opera no workspace inteiro; `uv run` e `uv sync` operam na raiz por padrão e aceitam `--package`. `--all-packages` existe em `uv sync`, `uv run` e `uv check` ([CLI](https://docs.astral.sh/uv/reference/cli/)).
- Limites declarados pela própria documentação:
  - "Workspaces are _not_ suited for cases in which members have conflicting requirements, or desire a separate virtual environment for each member. In this case, path dependencies are often preferable."
  - Um único `requires-python` para o workspace inteiro (a interseção dos membros).
  - "uv can't ensure that packages don't import dependencies declared by another workspace member."
- Para que serve, nas palavras da documentação: "Workspaces are intended to facilitate the development of multiple interconnected packages within a single repository."
- A alternativa sem workspace (projetos independentes ligados por `{ path = "..." }`) perde o `uv run --package`: "commands must be run from the relevant package directory".
- Comandos que a documentação da 0.13 lista: `uv format` (formata com Ruff), `uv check` ("Currently, this type checks Python code using ty"), `uv audit` (vulnerabilidades e pacotes em quarentena ou descontinuados) e `uv workspace metadata|dir|list` (inspeção do workspace) ([CLI](https://docs.astral.sh/uv/reference/cli/)). **Não existe `uv task`**: o uv não tem executor de tarefas na lista de comandos ([CLI](https://docs.astral.sh/uv/reference/cli/)).

### 1.3 Workspace do pnpm (fatos)

- "A workspace must have a `pnpm-workspace.yaml` file in its root." ([Workspaces](https://pnpm.io/workspaces)).
- Protocolo `workspace:`: "pnpm will refuse to resolve to anything other than a local workspace package" ([Workspaces](https://pnpm.io/workspaces)).
- Um `pnpm-lock.yaml` só na raiz por padrão (`sharedWorkspaceLockfile: true`) ([Workspaces](https://pnpm.io/workspaces)).
- Catálogos: versões como constantes no `pnpm-workspace.yaml`, usadas com `catalog:` nos `package.json` ([Catalogs](https://pnpm.io/catalogs)). Leitura: só rende quando vários pacotes repetem a mesma dependência.
- Seleção: `pnpm --filter <nome>`, `--filter "./packages/**"` e `--filter "...[origin/main]"` (pacotes alterados desde um commit, mais os dependentes) ([Filtering](https://pnpm.io/filtering)).
- A concorrência padrão dos comandos recursivos é o menor entre 4 e o número de núcleos (`workspaceConcurrency`) ([Workspaces](https://pnpm.io/workspaces)).

### 1.4 Convivência dos dois na mesma raiz

Medido na máquina (uv 0.11.7 e pnpm 11.17.0), numa raiz de teste com `pnpm-workspace.yaml`, `package.json`, `pyproject.toml`, `apps/api` (Python), `apps/web` (Node) e `packages/pylib` (Python):

- Os dois arquivos de workspace convivem na raiz sem conflito: cada ferramenta lê só o seu, e a raiz fica com `pnpm-lock.yaml` e `uv.lock` lado a lado.
- **Armadilha do glob:** com `members = ["apps/*"]`, o `uv lock` falha: ``Workspace member `.../apps/web` is missing a `pyproject.toml` (matches: `apps/*`)``. O pnpm, ao contrário, ignora em silêncio a pasta sem `package.json`. Saídas: listar os membros Python por nome (`members = ["apps/api", ...]`) ou usar `exclude = ["apps/web"]`. Com o `exclude`, `uv lock` e `uv sync --package api` rodaram.
- A raiz do workspace uv pode ser um `pyproject.toml` só com `[tool.uv.workspace]`, sem tabela `[project]` (rodou no teste). A documentação diz que "Every workspace needs a root, which is _also_ a workspace member" e só mostra exemplos com raiz que é projeto: o comportamento sem `[project]` foi medido, não lido na página de workspaces.

Duas formas de pôr o Python no monorepo, ambas suportadas:

| | Projeto uv isolado em `apps/api` (hábito do dono) | Workspace uv na raiz |
| --- | --- | --- |
| Arquivos | `apps/api/pyproject.toml` e `apps/api/uv.lock` | `pyproject.toml` e `uv.lock` na raiz, `pyproject.toml` por membro |
| Rodar da raiz | `uv run --project apps/api ...` | `uv run --package api ...` de qualquer pasta |
| Ambiente virtual | `apps/api/.venv` | um `.venv` na raiz |
| Contexto de build Docker da API | pode ser só `apps/api` | precisa da raiz (o `uv.lock` mora nela) |
| Quando paga | um só pacote Python | dois ou mais pacotes Python que dependem um do outro |
| Orquestrador que lê o grafo do uv | não enxerga o projeto | Turborepo (experimental) e mise leem `[tool.uv.workspace]` da raiz (seção 2) |

### 1.5 Alternativas aos dois (registro curto)

- **Bun** (1.4.5, 19/11/2026; [releases](https://github.com/oven-sh/bun/releases)), **npm** e **Yarn** também têm workspaces; o Turborepo documenta os quatro lado a lado ([Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository)). Não há, nesta pesquisa, comparação de velocidade com fonte primária: sem fonte primária.
- **Poetry** (2.5.2, 21/11/2026; [releases](https://github.com/python-poetry/poetry/releases)) segue mantido. Se ele tem ou não workspace com lockfile único não foi conferido: sem fonte primária.

## 2. Orquestração: o que paga o custo e o que é excesso

### 2.1 O que cada ferramenta é, em dezembro de 2026

| Ferramenta | Versão (data) | Lê o workspace pnpm | Lê o workspace uv | Cache de tarefa | Só o afetado | Fonte da versão |
| --- | --- | --- | --- | --- | --- | --- |
| Scripts na raiz (`package.json`) + `pnpm --filter` + `uv run` | n/a | sim (é o pnpm) | não | não | só no lado JS: `pnpm --filter "...[origin/main]"` | [Filtering](https://pnpm.io/filtering) |
| just | 1.59.0 (15/10/2026) | não | não | `[cache]` existe, mas instável | não | [releases](https://github.com/casey/just/releases) |
| mise | 2026.12.4 (06/12/2026) | sim | sim | por data de modificação (estável); cache de artefatos experimental | `mise run --affected` | [releases](https://github.com/jdx/mise/releases) |
| Turborepo | 2.11.14 (06/12/2026) | sim | sim, experimental | sim, local e remoto | `--affected` e `turbo query affected` | [releases](https://github.com/vercel/turborepo/releases) |
| Nx | 24.1.1 (03/12/2026) | sim | sem plugin oficial | sim | `nx affected` | [releases](https://github.com/nrwl/nx/releases) |
| moon | 2.6.8 (30/11/2026) | sim (`pnpm` é toolchain) | toolchains `unstable_python` e `unstable_uv` | não conferido nesta pesquisa | não conferido nesta pesquisa | [releases](https://github.com/moonrepo/moon/releases) |
| Task (go-task) | 3.55.0 (01/12/2026) | não conferido | não conferido | não conferido | não conferido | [releases](https://github.com/go-task/task/releases) |

### 2.2 Turborepo

- Posicionamento atual: "Turborepo is the build system for coding agents. It provides incremental task running, local and remote caching, and parallel execution." ([llms.txt](https://turborepo.dev/llms.txt)).
- Cada pacote precisa de `package.json`: "In the directory of the package, there must be a `package.json` to make the package discoverable to your package manager and `turbo`." ([Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository)).
- Outras linguagens, caminho estável: "Turborepo can run other language toolchains through scripts in `package.json`. Add a package for each independently cacheable project and declare its dependencies so Turborepo can order tasks and invalidate cached results." ([Multi-language support](https://turborepo.dev/docs/guides/multi-language)). Na prática: um `package.json` dentro de `apps/api` só para dar nome aos scripts que chamam `uv run`.
- Outras linguagens, caminho novo: suporte nativo a workspace do uv, atrás de `futureFlags.experimentalPythonWorkspaces`. O aviso do próprio guia: "uv support is experimental and can change at any time. We encourage you to try it out in side projects, proof-of-concepts, and other environments where stability is not essential." ([Python (Experimental)](https://turborepo.dev/docs/guides/tools/python)). A descoberta de workspaces uv entrou na 2.10.8 (31/07/2026) e o conjunto (tarefas nativas, hash do `uv.lock`, prune) na 2.11.0 (18/09/2026) ([releases](https://github.com/vercel/turborepo/releases)).
  - Exige: `uv` no `PATH`, `pyproject.toml` na raiz com workspace uv, `[tool.turbo].name` e `uv.lock` na raiz ("Turborepo never creates or updates it") (mesmo guia).
  - Mapeia tarefas sem configuração: `turbo check` vira `uv check --frozen --package=<name>`; com Ruff, ty, Pyright, mypy ou pytest declarados, `turbo lint`, `turbo check` e `turbo test` chamam `uv run --active --frozen --package <name> <ferramenta> <dir>` (mesmo guia).
  - O hash de cache inclui os fontes do membro, os arquivos de configuração das ferramentas, o fecho de dependências do `uv.lock` por membro e a identidade do uv e do interpretador (mesmo guia).
  - Tarefa própria (fora das embutidas) pede uma segunda flag experimental, `experimentalTaskCommand` (mesmo guia).
- Só o afetado: `turbo run ... --affected` equivale a `--filter=...[main...HEAD]`; "If the checkout is too shallow, then all packages will be considered changed", e com `actions/checkout` o guia manda usar `filter: blob:none` e `fetch-depth: 0` ([run](https://turborepo.dev/docs/reference/run)). `turbo query affected` devolve JSON com os pacotes afetados e o motivo, para pular trabalho antes de instalar dependências ([Skipping tasks](https://turborepo.dev/docs/guides/skipping-tasks)).
- Cache remoto: "Vercel Remote Cache is free to use on all plans, even if you do not host your applications on Vercel"; também dá para hospedar o próprio, e os artefatos podem ser assinados com HMAC-SHA256 ([Remote Caching](https://turborepo.dev/docs/core-concepts/remote-caching)).
- O cache local é compartilhado entre git worktrees: "Turborepo automatically shares the local cache across worktrees, so agents benefit from each other's cached task results" ([Using AI with Turborepo](https://turborepo.dev/docs/guides/ai)).

### 2.3 Nx

- "Nx is a build system for JavaScript and TypeScript monorepos, with plugins extending it to any language." ([Intro](https://nx.dev/docs/getting-started/intro)).
- Os plugins oficiais fora do mundo JS, pela lista de pacotes do repositório na 24.1.1, são `docker`, `dotnet`, `gradle` e `maven`. Não há pacote oficial de Python nem de uv ([nrwl/nx, pasta `packages`](https://github.com/nrwl/nx/tree/master/packages)).
- Python no Nx depende de plugin de comunidade: `@nxlv/python` 23.6.0, publicado em 23/11/2026 ([npm](https://www.npmjs.com/package/@nxlv/python), [repositório](https://github.com/lucasvieirasilva/nx-plugins)).
- Para agentes: `nx mcp` (servidor MCP com o grafo de projetos) e `nx configure-ai-agents` (grava regras, skills e configuração de MCP no workspace) ([llms.txt](https://nx.dev/llms.txt)).

### 2.4 moon

- A documentação é da linha v2. As toolchains de Python levam o prefixo de instável: `unstable_python`, `unstable_pip`, `unstable_poetry`, `unstable_uv` (as de JavaScript, Go e Rust não levam) ([config de toolchain](https://moonrepo.dev/docs/config/toolchain)).
- O restante (cache, afetados, formato das tarefas) não foi conferido nesta pesquisa.

### 2.5 mise

- Modo monorepo: liga com `monorepo_root = true` no `mise.toml` da raiz e a lista `[monorepo].config_roots`; tarefas são endereçadas por `//caminho:tarefa`; "A project's tasks use the tools and environment variables of every config above them" ([Monorepo tasks](https://mise.jdx.dev/tasks/monorepo.html)). A página não marca o modo como experimental.
- Grafo do workspace: o mise lê `[tool.uv.workspace]` do `pyproject.toml` da raiz e `pnpm-workspace.yaml` (além de Cargo, Go e Gradle), e "a project does not need its own `mise.toml` to appear in it" ([Workspace project graph](https://mise.jdx.dev/tasks/workspace-graph.html)).
- Só o afetado: `mise run --affected <task>` "runs a task only in the projects that changed, and in the projects that depend on them", com `--affected-base` e `--affected-head`; "Both revisions must exist in the clone, so fetch enough history in CI" (mesma página).
- Cache: por padrão compara data de modificação de `sources` e `outputs`; o cache de artefatos (que restaura saídas) "requires `experimental = true`" ([Task caching](https://mise.jdx.dev/tasks/caching.html)).
- O mise também é gerenciador de versões de ferramentas. Leitura: essa parte é redundante aqui, porque pnpm 12 e uv já fixam Node e Python (seção 1.1).

### 2.6 just

- "`just` is a command runner, not a build system" ([README](https://github.com/casey/just/blob/1.59.0/README.md)).
- Módulos (`mod`, estáveis desde a 1.31.0) permitem um `justfile` por pasta, chamado como `just api test`; `[parallel]` roda dependências em paralelo (mesmo README).
- Cache: o atributo `[cache]` (1.54.0) só vale para receitas de script e "is currently unstable"; o README avisa que "cached recipes are inherently fragile" (mesmo README).
- Não lê workspaces, não calcula afetados (mesmo README: não há esse recurso documentado).

### 2.7 O que paga e o que é excesso (leitura)

O que um orquestrador entrega além de um arquivo de scripts são três coisas: ordenar tarefas pelo grafo de pacotes, pular o que não mudou (cache e afetados) e dar um vocabulário único de comandos.

- **Ordenação por grafo:** o repo terá dois apps e poucos pacotes. O grafo previsto cabe numa linha: `web` depende do cliente de API gerado, dos tokens e das configurações; `api` não depende de nada do lado JS. Não há cadeia de builds a ordenar se os pacotes TypeScript forem consumidos sem build próprio (seção 3.2).
- **Pular o que não mudou:** é o ganho real, e o tamanho dele depende do tempo de verificação, que só existe depois de haver código. Não medido.
- **Vocabulário único:** scripts na raiz já dão.

Com isso:

- **Nx é excesso aqui.** É um sistema de build centrado em JS, sem plugin oficial de Python; metade do repo ficaria na mão de um plugin de comunidade.
- **moon é excesso aqui.** O lado Python está marcado como instável pela própria ferramenta.
- **Turborepo paga pouco hoje e pode pagar depois.** O caminho estável obriga a pôr um `package.json` de fachada no app Python; o caminho nativo é experimental e o guia o recomenda para ambientes "where stability is not essential". Num repo em que a esteira é o único portão de qualidade e ninguém revisa PR, uma flag que "can change at any time" dentro do portão é risco direto. O que ele traz de mais valioso para agentes (cache compartilhado entre worktrees, `--affected`) só rende quando a verificação ficar lenta.
- **mise é o degrau intermediário mais barato**, se a dor aparecer: lê os dois workspaces sem flag experimental e tem afetados; o cache que restaura saídas ainda é experimental.
- **just resolve só o vocabulário único.** Não entende workspace nem afetado; troca os scripts do `package.json` por outro arquivo de scripts, com sintaxe melhor para comandos longos.
- **Bazel e Pants** (Pants 2.32.2, 01/11/2026; [releases](https://github.com/pantsbuild/pants/releases)) não foram pesquisados: são sistemas de build herméticos para repositórios grandes. Sem fonte primária nesta pesquisa.

## 3. Estrutura: apps e pacotes compartilhados

### 3.1 Disposição

- A convenção do ecossistema JS é `apps/` para aplicações e `packages/` para bibliotecas, com `apps/*` e `packages/*` no workspace; o Turborepo não aceita pacote aninhado em outro ("Turborepo does not support nested packages like `apps/**` or `packages/**`") ([Structuring a repository](https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository)).
- O exemplo de layout da documentação do uv também usa `packages/` para bibliotecas ao lado do projeto raiz ([Using workspaces](https://docs.astral.sh/uv/concepts/projects/workspaces/)).
- Fato já medido (seção 1.4): se `apps/` e `packages/` misturarem pastas Python e Node, o glob do uv precisa de `exclude` ou de membros nomeados.

### 3.2 Pacotes TypeScript internos sem build

- Estratégia "Just-in-Time": "A Just-in-Time package is compiled by the application that uses it. This means you can use your TypeScript (or uncompiled JavaScript) files directly, requiring much less configuration". O `package.json` do pacote aponta `exports` direto para os `.ts`/`.tsx`, sem script de `build` ([Internal Packages](https://turborepo.dev/docs/core-concepts/internal-packages)).
- Custos declarados na mesma página: não dá para usar `compilerOptions.paths` dentro do pacote, o build do pacote não é cacheável à parte, e erro de tipo no pacote aparece na checagem de quem o consome.
- Vale sem o Turborepo: é uma convenção de `package.json` e de bundler, não um recurso da ferramenta.

### 3.3 Cliente de API gerado, tokens e configurações

- Cliente de API: ver a pesquisa irmã da fronteira (seção 6, item c). O que importa para a estrutura: o `openapi.json` e o cliente gerado ficam versionados, e regenerar o cliente é a única tarefa que cruza Python e TypeScript.
- Tokens de design e configurações compartilhadas: _(lacuna em preenchimento)_

## 4. Builds: imagens por app, cache e execução seletiva

### 4.1 Imagem da API (uv)

Fonte: [Using uv in Docker](https://docs.astral.sh/uv/guides/integration/docker/).

- Instalar o uv copiando o binário de uma imagem com versão fixada: `COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/`; fixar também o digest "is considered best practice in environments that require reproducible builds".
- Camadas: primeiro `uv sync --frozen --no-install-project` só com `uv.lock` e `pyproject.toml` montados; depois copiar o código e rodar `uv sync --locked`. Em workspace, o primeiro passo usa `--no-install-workspace`, e é `--frozen` porque "uv cannot assert that the `uv.lock` file is up-to-date without the project and workspace member".
- Cache: `RUN --mount=type=cache,target=/root/.cache/uv` com `ENV UV_LINK_MODE=copy`; `UV_COMPILE_BYTECODE=1` "tends to improve startup time".
- Multi-stage com `--no-editable`: o estágio final copia só o `.venv`.
- "It is best practice to add `.venv` to a `.dockerignore` file".

### 4.2 Imagem da web (pnpm e Next.js)

- [pnpm no Docker](https://pnpm.io/docker): usar "BuildKit cache mounts" para a store; onde não há cache mount, `pnpm fetch` (só com o lockfile) seguido de `pnpm install --offline --frozen-lockfile`. Há imagem oficial `ghcr.io/pnpm/pnpm:12` com o binário autônomo ("Node.js is **not** bundled").
- Vários apps num monorepo, pelo exemplo da mesma página: um estágio comum instala e constrói, e `pnpm deploy --filter=<app> --prod /prod/<app>` separa cada app com o seu `node_modules`; o exemplo liga `injectWorkspacePackages: true` no `pnpm-workspace.yaml`.
- `turbo prune <app> --docker` gera um monorepo parcial com lockfile podado: a pasta `json/` (só os `package.json`, para a camada de instalação) e a `full/` (o código). A diferença para o `pnpm deploy`, pela própria documentação: "Where `turbo prune` generates a partial monorepo, `pnpm deploy` generates a directory that only contains the contents of the target package." ([prune](https://turborepo.dev/docs/reference/prune)). O problema que o prune resolve: com lockfile global, instalar um pacote num app invalida a camada de instalação de todos ([Docker](https://turborepo.dev/docs/guides/tools/docker)).
- Saída `standalone` do Next.js em monorepo: _(lacuna em preenchimento)_
- Contexto de build e `.dockerignore` por Dockerfile: _(lacuna em preenchimento)_

Leitura: com um app Node só, o problema que o `turbo prune` resolve (um app invalidar a camada do outro) não existe. O `pnpm install --frozen-lockfile --filter web` do Dockerfile atual do dono instala só o que a web usa.

### 4.3 Execução seletiva no CI por caminho alterado

- O que as ferramentas oferecem: `pnpm --filter "...[origin/main]"` (lado JS) ([Filtering](https://pnpm.io/filtering)); `turbo run --affected` e `turbo query affected` ([run](https://turborepo.dev/docs/reference/run)); `mise run --affected` ([Workspace project graph](https://mise.jdx.dev/tasks/workspace-graph.html)); `nx affected` ([llms.txt do Nx](https://nx.dev/llms.txt)). Todas precisam de histórico suficiente no clone.
- No GitHub Actions, o filtro `paths` do workflow tem uma armadilha com checks obrigatórios: ver a pesquisa irmã de CI (seção 6, item b).
- Leitura: com dois apps, a seleção cabe em duas regras de caminho (`apps/api/**` e o resto do lado Node, mais os arquivos da raiz que afetam os dois). Um grafo de pacotes só passa a decidir melhor que duas regras quando houver pacotes compartilhados entre vários apps.

## 5. Ergonomia para agentes

- Turborepo, o que oferece a agentes ([Using AI with Turborepo](https://turborepo.dev/docs/guides/ai)): mantém um bloco no `AGENTS.md` da raiz apontando para a documentação empacotada na versão instalada (`"agentGuidance": true`); campo `description` por tarefa no `turbo.json`; `turbo docs "<busca>"`; documentação em Markdown (`.md` no fim da URL).
- Nx: `nx mcp` e `nx configure-ai-agents` ([llms.txt](https://nx.dev/llms.txt)).
- pnpm 12: configuração desconhecida vira erro, e a store se ajusta a sandbox de agente (seção 1.1).
- uv 0.13: `uv check`, `uv format` e `uv audit` dão ao lado Python três comandos sem configuração (seção 1.2).
- Documentação de entrada (`AGENTS.md`, `CLAUDE.md`): _(lacuna em preenchimento)_

## 6. Fatos de pesquisas irmãs já concluídas (registrados sem reabrir)

- **(a) Deploy no Coolify** ([deploy-coolify.md](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md)): uma aplicação por serviço, com Dockerfile, é o caminho indicado (Nixpacks está em manutenção, Railpack é Beta); Base Directory e Watch Paths dependem da estrutura de pastas.
- **(b) CI** ([ci-regua-de-qualidade.md](https://github.com/ThiagoPanini/lowprofile/blob/research/ci-regua-de-qualidade/docs/research/ci-regua-de-qualidade.md)): workflow pulado por filtro `paths` deixa o check obrigatório pendente e trava o merge; a execução seletiva acontece dentro de um workflow que sempre dispara, com um job agregador; o cache que acelera os PRs é o gravado na `main`; `uv sync --locked`, não `--frozen`, confere o lock.
- **(c) Fronteira Next e Python** ([fronteira-next-python.md](https://github.com/ThiagoPanini/lowprofile/blob/research/fronteira-next-python/docs/research/fronteira-next-python.md)): o `openapi.json` e o cliente TypeScript gerado ficam versionados no repo; o gerador ativo é o Orval (Node 22.18 ou mais novo) ou o Kubb (22.22 ou mais novo); regenerar o cliente é uma tarefa que cruza os dois lados.
- **(d) Frontend e CI:** TypeScript 7 ainda precisa do 6 instalado ao lado para o typescript-eslint, e Vitest 5 pede Node 24.15 ou mais novo.

_(seções finais em preenchimento: onde o hábito do dono se sustenta e onde perde, Sugestão, Sem fonte primária)_
