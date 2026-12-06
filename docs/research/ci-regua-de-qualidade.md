Estado: em andamento

# Esteira de CI e régua de qualidade

Pesquisa do ticket [#15](https://github.com/ThiagoPanini/lowprofile/issues/15) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta.** Que verificações garantem que cada entrega de um agente é boa o bastante para ir à main sem revisão humana?

**Como ler.** Cada afirmação traz o link da fonte ao lado. O que não pôde ser conferido em fonte primária está marcado como "sem fonte" e listado no fim. Fatos e comparação vêm primeiro; a única sugestão está na última seção, marcada como "Sugestão". A decisão é do dono e acontece em outro ticket.

_(arquivo em construção: os blocos abaixo entram à medida que a pesquisa avança)_

## Bloco 2. Python (apurado até aqui)

### Lint e formato

- O ruff está na 0.17.6, de 19/11/2026 ([PyPI](https://pypi.org/project/ruff/)); o repositório recebe commits diários ([astral-sh/ruff](https://github.com/astral-sh/ruff)).
- `DOC501` (exceção levantada e não documentada) continua em preview: "This rule is unstable and in preview. The `--preview` flag is required for use", com a marca "Preview (since 0.5.5)". A regra não vale para métodos abstratos nem para funções cujo corpo é só `pass`, `...` ou `raise NotImplementedError` ([regra DOC501](https://docs.astral.sh/ruff/rules/docstring-missing-exception/)).

### Checador de tipos

| Ferramenta | Versão e data | Fato que pesa |
|---|---|---|
| pyright | 1.1.414, 09/09/2026 | Cadência caiu: 1.1.411 em 25/06, 1.1.412 em 12/08, 1.1.413 e 1.1.414 em 09/09, e nenhum release nos três meses seguintes. O repo não está arquivado e teve push em 04/12/2026 ([releases](https://github.com/microsoft/pyright/releases)). Não achei aviso de mudança de manutenção. |
| ty (Astral) | 1.2.0, 05/12/2026 | A 1.0.0 saiu em 01/12/2026, cinco dias antes desta pesquisa: "the first stable release of ty", "We're now ready to recommend ty for production use to all users" ([releases](https://github.com/astral-sh/ty/releases), [anúncio](https://astral.sh/blog/ty-1.0)). |
| mypy | 2.4.1, 28/10/2026 | Ativo ([PyPI](https://pypi.org/project/mypy/)). |
| pyrefly (Meta) | 1.5.2, 03/12/2026 | Ativo; o repo mudou para `pyrefly-org/pyrefly` ([PyPI](https://pypi.org/project/pyrefly/)). |
| basedpyright | 1.40.2, 04/10/2026 | Fork do pyright, ativo ([PyPI](https://pypi.org/project/basedpyright/)). |

O que a fonte diz do ty, que é o candidato novo:

- Política de versão: "Patch releases will be limited to bug fixes. Minor releases may include changes to type-checking behavior that introduce new type errors" ([release 1.0.0](https://github.com/astral-sh/ty/releases)). Um bump de minor pode, portanto, quebrar o CI.
- Velocidade: "10x - 100x faster than mypy and Pyright" ([docs](https://docs.astral.sh/ty/)); no anúncio, mediana de 24x na migração da OpenAI e o mais rápido em 16 de 18 projetos medidos ([anúncio](https://astral.sh/blog/ty-1.0)). São números do próprio fabricante.
- Conformidade com a spec de tipagem: 14 falsos positivos e 13 falsos negativos na suíte oficial, contra 190 e 109 do mypy; o anúncio não dá o número do pyright e chama a suíte de "an imperfect proxy for real-world correctness" ([anúncio](https://astral.sh/blog/ty-1.0)).
- Suporte embutido a Pydantic, Django, attrs e pytest ([release 1.0.0](https://github.com/astral-sh/ty/releases)).
- **Não há modo strict.** O que existe é pôr todas as regras em erro (`[tool.ty.rules] all = "error"`) e opções avulsas de rigor ([regras](https://docs.astral.sh/ty/rules/)).
- **O ty não cobra anotação:** "ty does not report an error for unannotated function parameters, return types, or variables"; onde não infere, o tipo vira `Unknown`, que "behaves the same way as `Any`". Para cobrar anotação, a própria documentação aponta as regras `ANN` do ruff ([Typing FAQ](https://docs.astral.sh/ty/reference/typing-faq/)).

O que isso pega que o resto não pega: o checador de tipos é a única verificação que confere, sem executar código, que um adapter cumpre o port e que um `str | None` não é usado como `str`. Lint e teste não cobrem isso. Tempo: sem medição própria; ver "Sem fonte primária".

### Contratos de arquitetura

- import-linter 2.17, de 18/11/2026, agora na organização `import-linter` ([notas de versão](https://import-linter.readthedocs.io/en/stable/release_notes/)).
- Tipos de contrato hoje: `forbidden`, `protected`, `layers`, `independence`, `private_modules` (novo na 2.17), `acyclic_siblings` (novo na 2.6) e contratos customizados ([docs](https://import-linter.readthedocs.io/en/stable/)).
- A 2.16 (06/11/2026) fechou três jeitos de passar em silêncio: falha quando a configuração não define contrato nenhum ("instead of reporting success"), acusa módulo inexistente em `forbidden_modules` e acusa opção desconhecida no contrato, como um `exhaustive` digitado errado. Também passou a suportar Python 3.15 e largou o 3.10 ([notas de versão](https://import-linter.readthedocs.io/en/stable/release_notes/)).
- A 2.14 trouxe `broken_contract_guidance`, um texto por contrato que explica como consertar a quebra ([notas de versão](https://import-linter.readthedocs.io/en/stable/release_notes/)). Para um agente, é a mensagem de erro que diz o que fazer.
- Alternativa: tach 0.35.3, de 06/10/2026, repo em `tach-org/tach`, ativo ([PyPI](https://pypi.org/project/tach/)).
- O que pega que o resto não pega: a direção das dependências entre camadas e entre contextos. Num backend em clean architecture escrito por agente, é a única trava que impede o domínio de importar o adapter; tipo e teste passam verdes com a fronteira furada.

### Auditoria de dependências

- `uv audit` existe desde junho de 2026 e está em preview: "scans your dependencies for known vulnerabilities and 'adverse' project statuses (such as being deprecated)"; "They're considered unstable and there may be breaking changes". O fabricante diz que é de 4 a 10 vezes mais rápido que o pip-audit. Só lê `uv.lock` ([anúncio de 08/06/2026](https://astral.sh/blog/uv-audit)).
- No mesmo anúncio: checagem de malware opcional (`UV_MALWARE_CHECK=1`), que consulta os avisos MAL do OSV a cada sync e aborta antes de o código rodar; depende de aviso público, então malware recente escapa. O texto recomenda "dependency cooldowns" ([anúncio](https://astral.sh/blog/uv-audit)).
- pip-audit 2.10.1, de 10/06/2026, é a alternativa estável da PyPA ([PyPI](https://pypi.org/project/pip-audit/)). osv-scanner v2.7.1, de 09/11/2026, cobre Python e JavaScript no mesmo binário ([releases](https://github.com/google/osv-scanner/releases)).
- `uv sync --locked` e `uv sync --frozen` não são equivalentes. `--locked`: "Requires that the lockfile is up-to-date. If the lockfile is missing or needs to be updated, uv will exit with an error". `--frozen`: "Instead of checking if the lockfile is up-to-date, uses the versions in the lockfile as the source of truth" ([CLI do uv](https://docs.astral.sh/uv/reference/cli/)). Com `--frozen`, um PR que muda o `pyproject.toml` sem atualizar o lock passa.

### Testes, cobertura e mutação

- pytest 9.2.0 (27/10/2026), coverage 7.18.0 (29/11/2026), pytest-cov 7.1.0, diff-cover 12.0.0 (04/12/2026), mutmut 3.10.0 (02/12/2026), cosmic-ray 8.9.0, hypothesis 6.170.30, schemathesis 4.35.0 ([Anexo A](#anexo-a-versões-conferidas-em-06122026)).
- A evidência sobre cobertura e mutação com código de agente está no Bloco 5.

## Bloco 8. A régua do dono como hipótese (apurado até aqui)

Lida em `~/.claude/skills/panlabs-python-standards/references/06-regua-de-maquina.md`. A skill diz ter sido verificada contra "CPython 3.14, ruff 0.15.x, pyright 1.1.4xx, import-linter 2.13".

| Item do baseline | Estado em 06/12/2026 | Fonte |
|---|---|---|
| ruff 0.15.x | Atual é 0.17.6. O `select` das 15 famílias não foi reexecutado nesta pesquisa. | [PyPI](https://pypi.org/project/ruff/) |
| `preview = true` por causa de `DOC501`/`DOC502` | Continua necessário: a regra segue em preview. O gatilho "DOC501 estabilizar" não disparou. | [regra DOC501](https://docs.astral.sh/ruff/rules/docstring-missing-exception/) |
| pyright strict "inegociável" | pyright sem release desde 09/09/2026. O ty ficou estável em 01/12/2026, mas não tem modo strict e não cobra anotação, então trocar um pelo outro não mantém a garantia por si só. A skill já diz que os comportamentos dela foram verificados sob pyright. | [releases do pyright](https://github.com/microsoft/pyright/releases), [Typing FAQ do ty](https://docs.astral.sh/ty/reference/typing-faq/) |
| import-linter 2.13 | Atual é 2.17. A 2.16 passou a falhar em config sem contrato e em opção desconhecida; a 2.17 trouxe `private_modules`. Os contratos `protected` e `private_modules` tocam a pendência 1 da skill (superfície pública do contexto). | [notas de versão](https://import-linter.readthedocs.io/en/stable/release_notes/) |
| `astral-sh/setup-uv@v6` | Atual é v10.4.2 (03/12/2026). | [releases](https://github.com/astral-sh/setup-uv/releases) |
| `actions/checkout@v7` | Confere: v7.0.1 (20/07/2026). | [releases](https://github.com/actions/checkout/releases) |
| `uv sync --frozen` | Não confere se o lock está em dia; `--locked` confere. | [CLI do uv](https://docs.astral.sh/uv/reference/cli/) |
| Gate de infra por `CI: "true"` | Contradição dentro da própria skill: a posição 30 do `SKILL.md` manda chavear "por env própria do projeto, nunca pela `CI` genérica", e o baseline usa `CI: "true"`. | a própria skill |
| Sem auditoria de dependências, sem análise de segurança | Ausentes por desenho (a skill declara não cobrir segurança). Num repo público sem revisão humana, esse é o buraco maior; ver Bloco 5. | `SKILL.md`, seção "O que esta referência não é" |
| Sem gate de cobertura; mutação como gatilho | Ver Bloco 5. | |
| Sem pre-commit; comando local idêntico ao CI | Ver Bloco 7. | |

## Fatos de pesquisas irmãs que a esteira precisa respeitar

Registrados sem reabrir. Detalhe em [governanca-repo-agentes](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md) e [deploy-coolify](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md).

- O deploy automático do Coolify reage ao push na `main`, não ao resultado do CI. O check obrigatório do ruleset é, portanto, o portão da produção.
- Auto-merge só existe quando há check obrigatório, e os checks precisam de nome estável e do GitHub Actions como fonte esperada.
- O modo estrito ("branch atualizado antes do merge") serializa merges e custa uma rodada de CI a mais por PR concorrente.
- PR aberto com `GITHUB_TOKEN` deixa o CI em "approval-required".
- Não há regra que proteja a esteira contra o próprio PR, e merge queue não existe em conta pessoal.

## Anexo A. Versões conferidas em 06/12/2026

Lidas direto dos registros (`https://pypi.org/pypi/<pacote>/json` e `https://registry.npmjs.org/<pacote>`), no dia da pesquisa. A data é a do último release publicado.

### Python (PyPI)

| Pacote | Versão | Último release |
|---|---|---|
| ruff | 0.17.6 | 2026-11-19 |
| ty | 1.2.0 | 2026-12-05 |
| pyright | 1.1.414 | 2026-09-10 |
| basedpyright | 1.40.2 | 2026-10-04 |
| mypy | 2.4.1 | 2026-10-28 |
| pyrefly | 1.5.2 | 2026-12-03 |
| zuban | 0.11.1 | 2026-11-27 |
| pytest | 9.2.0 | 2026-10-27 |
| pytest-cov | 7.1.0 | 2026-03-21 |
| coverage | 7.18.0 | 2026-11-29 |
| pytest-xdist | 3.8.0 | 2025-07-01 |
| pytest-randomly | 5.1.0 | 2026-11-08 |
| import-linter | 2.17 | 2026-11-18 |
| tach | 0.35.3 | 2026-10-06 |
| pytestarch | 5.1.1 | 2026-11-08 |
| pip-audit | 2.10.1 | 2026-06-10 |
| uv | 0.13.13 | 2026-12-04 |
| deptry | 0.25.1 | 2026-03-18 |
| bandit | 1.9.4 | 2026-02-25 |
| semgrep | 1.188.0 | 2026-12-02 |
| zizmor | 1.33.1 | 2026-11-22 |
| mutmut | 3.10.0 | 2026-12-02 |
| cosmic-ray | 8.9.0 | 2026-11-10 |
| schemathesis | 4.35.0 | 2026-12-04 |
| hypothesis | 6.170.30 | 2026-12-06 |
| diff-cover | 12.0.0 | 2026-12-04 |
| pre-commit | 4.7.0 | 2026-10-12 |
| prek | 0.6.0 | 2026-12-01 |

### JavaScript e TypeScript (npm)

| Pacote | Versão | Último release |
|---|---|---|
| next | 16.5.0 | 2026-12-02 |
| typescript | 7.0.2 | 2026-07-08 |
| eslint | 10.16.0 | 2026-11-27 |
| typescript-eslint | 8.74.0 | 2026-11-23 |
| eslint-config-next | 16.5.0 | 2026-12-02 |
| eslint-plugin-jsx-a11y | 6.10.2 | 2024-10-26 |
| @biomejs/biome | 2.6.10 | 2026-12-03 |
| oxlint | 1.96.0 | 2026-11-30 |
| oxfmt | 0.81.0 | 2026-11-30 |
| prettier | 3.10.2 | 2026-12-03 |
| vitest | 5.1.2 | 2026-11-25 |
| @testing-library/react | 16.3.3 | 2026-08-27 |
| @playwright/test | 1.65.2 | 2026-12-01 |
| @playwright/experimental-ct-react | 1.62.1 | 2026-07-30 |
| storybook | 11.0.2 | 2026-12-03 |
| @storybook/addon-vitest | 11.0.2 | 2026-12-03 |
| @storybook/addon-a11y | 11.0.2 | 2026-12-03 |
| axe-core | 4.14.1 | 2026-11-16 |
| @axe-core/playwright | 4.14.1 | 2026-11-24 |
| @lhci/cli | 0.16.1 | 2026-11-11 |
| lighthouse | 13.7.0 | 2026-12-02 |
| size-limit | 14.3.0 | 2026-10-22 |
| @next/bundle-analyzer | 16.5.0 | 2026-12-02 |
| openapi-typescript | 7.13.0 | 2026-02-11 |
| @hey-api/openapi-ts | 0.99.0 | 2026-06-22 |
| orval | 8.52.0 | 2026-12-05 |
| @stryker-mutator/core | 10.1.1 | 2026-10-23 |
| @stryker-mutator/vitest-runner | 10.1.1 | 2026-10-23 |
| knip | 6.53.0 | 2026-12-06 |
| msw | 3.0.9 | 2026-12-05 |
| lefthook | 2.3.1 | 2026-12-04 |
| husky | 9.1.7 | 2024-11-18 |
| turbo | 2.11.14 | 2026-12-06 |
| nx | 24.1.1 | 2026-12-03 |
| chromatic | 18.17.0 | 2026-12-04 |
| @argos-ci/cli | 7.2.0 | 2026-12-06 |
| lost-pixel | 3.22.0 | 2024-11-14 |
| pa11y-ci | 5.0.0 | 2026-10-05 |
| dependency-cruiser | 18.9.0 | 2026-11-22 |
| eslint-plugin-boundaries | 7.4.5 | 2026-11-25 |

## Bloco 1. GitHub Actions num repo público (apurado)

- Runners padrão hospedados pelo GitHub são grátis e sem limite de minutos em repo público: "Use of the standard GitHub-hosted runners is free and unlimited on public repositories" ([GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)); "GitHub Actions usage is free for standard GitHub-hosted runners in public repositories, and for self-hosted runners" ([Billing and usage](https://docs.github.com/en/actions/concepts/billing-and-usage)).
- Em repo público o runner Linux padrão (`ubuntu-latest`, hoje Ubuntu 24.04) tem 4 vCPU, 16 GB de RAM e 14 GB de SSD; em repo privado o mesmo rótulo tem 2 vCPU e 8 GB. Há também `ubuntu-24.04-arm` (4 vCPU, 16 GB, arm64) e `ubuntu-slim` (1 vCPU, 5 GB) ([GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)).
- "Larger runners are billed for public repositories": runner maior que o padrão é cobrado mesmo em repo público ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Para comparação, se o repo fosse privado: o plano Free inclui US$ 12 de computação por mês e 500 MB de artefatos; Linux 2-core x64 custa US$ 0,006 por minuto, Linux 1-core US$ 0,002, Linux arm64 2-core US$ 0,005 ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)). A cota inclusa passou a ser expressa em dólares, não em minutos (mesma página).
- Em 01/01/2026 o GitHub reduziu o preço dos runners hospedados, e a cobrança de US$ 0,002 por minuto sobre runner self-hosted, anunciada para 01/03/2026, foi adiada ([changelog de 16/12/2025](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)). Em 06/12/2026 a página de cobrança lista self-hosted como grátis ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Concorrência no plano Free: 20 jobs simultâneos (5 de macOS). Pro: 40. Limite de 6 horas por job e de 256 jobs por matriz ([Actions limits](https://docs.github.com/en/actions/reference/limits)).
- Cache: 10 GB por repositório em todos os planos; entradas sem acesso há mais de 7 dias são removidas; ao estourar o limite, as mais antigas saem primeiro. O dono só é cobrado (US$ 0,07 por GB/mês) se configurar um limite acima de 10 GB ([Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Escopo do cache: um PR restaura caches do próprio branch, do branch base e do branch padrão; cache criado num PR só serve às reexecuções daquele PR ([Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)). Consequência: o cache que acelera os PRs é o que o workflow grava na `main`.
- Filtro de caminho e check obrigatório: se um workflow é pulado por `paths`, por filtro de branch ou por mensagem de commit, "Associated checks stay in a 'Pending' state and block merging"; já um job pulado por `if` "reports 'Success'". A orientação oficial é "Avoid requiring workflows that can be skipped" e, para check que depende de outros jobs, "Use `always()` with `needs`" ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
- `concurrency` com `cancel-in-progress: true` cancela a execução em andamento do mesmo grupo quando chega um push novo ([Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)).
- Fila de merge: se a fila exige um check de Actions, o workflow precisa disparar também em `merge_group` ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
