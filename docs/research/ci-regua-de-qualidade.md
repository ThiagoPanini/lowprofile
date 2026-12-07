Estado: concluída

# Esteira de CI e régua de qualidade

Pesquisa do ticket [#15](https://github.com/ThiagoPanini/lowprofile/issues/15) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta.** Que verificações garantem que cada entrega de um agente é boa o bastante para ir à main sem revisão humana?

**Como ler.** Cada afirmação traz o link da fonte ao lado. O que não pôde ser conferido em fonte primária está marcado no texto e reunido na seção "Sem fonte primária". Fatos e comparação vêm primeiro; a única sugestão está na seção "Sugestão". A decisão é do dono e acontece nos tickets #24 e #25.

**Limite desta pesquisa.** O repo ainda não tem código, então nenhum tempo de execução foi medido. Onde o texto fala de custo de tempo, a base é a mecânica da ferramenta, não um cronômetro.

## Resposta curta

Nenhuma verificação garante sozinha; cada uma fecha um buraco que as outras deixam aberto. A tabela resume o que cada uma pega de exclusivo e em que se apoia.

| Verificação | O que só ela pega | Em que se apoia |
|---|---|---|
| Formato e lint (ruff; ESLint) | Classe de bug sintática e inconsistência entre arquivos | Costume consolidado; nenhum estudo consultado aqui |
| Tipos (pyright ou ty; `tsc`) | Adapter que não cumpre o port, `None` usado como valor, cliente de API usado com campo que sumiu | Mecânica da ferramenta ([Bloco 1](#bloco-1-python), [Bloco 3](#bloco-3-contrato-entre-os-dois-lados)) |
| Contratos de import (import-linter) | Domínio importando adapter, contexto furando contexto | Mecânica da ferramenta ([Bloco 1](#bloco-1-python)) |
| Testes com infra real, em que skip é falha | Comportamento; adapter que nunca rodou | Medição do próprio dono na skill: 60 skips num verde ([Bloco 7](#bloco-7-a-régua-do-dono-como-hipótese)) |
| Lock em dia (`uv sync --locked`) | `pyproject.toml` alterado sem atualizar o lock | Documentação do uv ([Bloco 1](#bloco-1-python)) |
| Auditoria de dependências | Vulnerabilidade e malware já publicados | Documentação das ferramentas ([Bloco 1](#bloco-1-python)) |
| Regenerar o cliente e exigir diff vazio; `oasdiff` | Cliente desatualizado; quebra de contrato | Mecânica da ferramenta ([Bloco 3](#bloco-3-contrato-entre-os-dois-lados)) |
| Ponta a ponta com Playwright | `async` Server Components e navegação, que o teste de unidade não alcança | Documentação do Next.js ([Bloco 2](#bloco-2-typescript-e-nextjs)) |
| Acessibilidade com axe | Parte dos problemas de acessibilidade | Documentação do Playwright, que declara o limite ([Bloco 2](#bloco-2-typescript-e-nextjs)) |
| Análise de segurança (CodeQL, secret scanning) | Padrão inseguro e segredo commitado | Grátis em repo público ([Bloco 4](#bloco-4-além-de-teste)) |
| Teste de mutação | Teste que executa o código e não verifica nada | Relato da Meta; custo alto ([Bloco 4](#bloco-4-além-de-teste)) |
| Revisão por IA no PR | Erro de lógica fora do alcance dos testes | Fornecedores avisam que ela falha; estudos mostram adesão baixa ([Bloco 4](#bloco-4-além-de-teste)) |
| Teste visual | Regressão visual não intencional | Só fecha com alguém aprovando a diferença ([Bloco 2](#bloco-2-typescript-e-nextjs)) |
| Cobertura | Linha que nenhum teste executa | Mede execução, não verificação ([Bloco 4](#bloco-4-além-de-teste)) |

Três fatos atravessam tudo:

1. **A esteira pode ser alterada pelo PR que ela julga.** Não há regra que proteja a esteira contra o próprio PR ([pesquisa de governança](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md)), e há estudo mostrando agentes que alteram teste para passar ([ImpossibleBench](https://arxiv.org/abs/2510.20270)). Teste, referência visual e configuração de lint são código que o agente também escreve.
2. **Minuto de CI não é a restrição.** Runner padrão é grátis e sem limite em repo público, com 4 vCPU e 16 GB ([Bloco 5](#bloco-5-custo-e-tempo)). A restrição é o tempo de espera do agente.
3. **A régua do dono em Python continua de pé no essencial e está defasada em pontos concretos**, listados no [Bloco 7](#bloco-7-a-régua-do-dono-como-hipótese).

## Bloco 1. Python

### Lint e formato

- O ruff está na 0.17.6, de 19/11/2026 ([PyPI](https://pypi.org/project/ruff/)); o repositório recebe commits diários ([astral-sh/ruff](https://github.com/astral-sh/ruff)).
- `DOC501` (exceção levantada e não documentada) continua em preview: "This rule is unstable and in preview. The `--preview` flag is required for use", com a marca "Preview (since 0.5.5)". A regra não vale para métodos abstratos nem para funções cujo corpo é só `pass`, `...` ou `raise NotImplementedError` ([regra DOC501](https://docs.astral.sh/ruff/rules/docstring-missing-exception/)).
- O que pega que o resto não pega: bug de classe sintática (default mutável, `except` cego, import não usado) e regras de projeto escritas como `banned-api`. Roda sem instalar dependências do projeto.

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

O que pega que o resto não pega: o checador de tipos é a única verificação que confere, sem executar código, que um adapter cumpre o port e que um `str | None` não é usado como `str`. Lint e teste não cobrem isso.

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
- pip-audit 2.10.1, de 10/06/2026, é a alternativa estável da PyPA ([PyPI](https://pypi.org/project/pip-audit/)). osv-scanner v2.7.1, de 09/11/2026, é a opção de um binário só para os dois lados do monorepo ([releases](https://github.com/google/osv-scanner/releases)); a cobertura de `uv.lock` e `pnpm-lock.yaml` por ele não foi conferida aqui.
- O Dependabot tem a opção `cooldown`, "allowing updates to be delayed for a configurable number of days", e a tabela dela lista uv, pip, npm, GitHub Actions e Docker ([opções do Dependabot](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference)).
- `uv sync --locked` e `uv sync --frozen` não são equivalentes. `--locked`: "Requires that the lockfile is up-to-date. If the lockfile is missing or needs to be updated, uv will exit with an error". `--frozen`: "Instead of checking if the lockfile is up-to-date, uses the versions in the lockfile as the source of truth" ([CLI do uv](https://docs.astral.sh/uv/reference/cli/)). Com `--frozen`, um PR que muda o `pyproject.toml` sem atualizar o lock passa.
- O que pega que o resto não pega: dependência com falha conhecida. Um agente acrescenta pacote com facilidade, e nenhuma outra verificação olha para o que foi instalado.

### Testes, cobertura e mutação

- pytest 9.2.0 (27/10/2026), coverage 7.18.0 (29/11/2026), pytest-cov 7.1.0, diff-cover 12.0.0 (04/12/2026), mutmut 3.10.0 (02/12/2026), cosmic-ray 8.9.0, hypothesis 6.170.30, schemathesis 4.35.0 ([Anexo A](#anexo-a-versões-conferidas-em-06122026)).
- A evidência sobre cobertura e mutação com código de agente está no [Bloco 4](#bloco-4-além-de-teste).

## Bloco 2. TypeScript e Next.js

### Lint, formato e tipos

- `next lint` não existe mais: "`next lint` and the `eslint` next.config.js option were removed in favor of the ESLint CLI" na v16.0.0. O lint passa a ser `eslint .`, um passo próprio do CI, e o `next build` deixa de ser quem roda o lint ([ESLint no Next.js](https://nextjs.org/docs/app/api-reference/config/eslint)).
- O `eslint-config-next` 16.5.0 suporta ESLint 9 e 10 e traz os conjuntos recomendados de três plugins: `eslint-plugin-react`, `eslint-plugin-react-hooks` e `@next/eslint-plugin-next`. A variante `core-web-vitals` sobe de aviso para erro as regras que afetam Core Web Vitals; a variante `typescript` acrescenta o `recommended` do typescript-eslint. O `jsx-a11y` não está na lista do que vem incluso ([ESLint no Next.js](https://nextjs.org/docs/app/api-reference/config/eslint)).
- TypeScript 7 (7.0.2, de 08/07/2026) ainda não funciona sozinho com o lint: "`eslint-config-next` still needs the TypeScript 6 compiler API for `typescript-eslint`. Installing TypeScript 7 directly as `typescript` causes ESLint configuration loading to fail". A saída documentada é instalar os dois lado a lado por alias (`typescript` apontando para `@typescript/typescript6@6.0.2`, e o 7 como `@typescript/native`) ([ESLint no Next.js](https://nextjs.org/docs/app/api-reference/config/eslint)).
- Alternativas ao ESLint, com versão conferida: Biome 2.6.10 (lint e formato num binário), oxlint 1.96.0 e oxfmt 0.81.0, Prettier 3.10.2 ([Anexo A](#anexo-a-versões-conferidas-em-06122026)). O lint com tipos do oxlint foi anunciado como estável em 22/07/2026 ([anúncio](https://oxc.rs/blog/2026-07-22-type-aware-linting-stable); li só o resumo da busca, não a página). A comparação de cobertura de regras entre Biome, oxlint e o `eslint-config-next` ficou sem fonte primária.
- O `eslint-plugin-jsx-a11y` não publica release desde 26/10/2024 (6.10.2), embora o repo tenha tido push em janeiro de 2026 ([npm](https://www.npmjs.com/package/eslint-plugin-jsx-a11y), [repo](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)).
- O que o `tsc` pega que o resto não pega: é ele que transforma mudança de contrato da API em erro, depois que o cliente é regenerado ([Bloco 3](#bloco-3-contrato-entre-os-dois-lados)).

### Testes de unidade e de componente

- Vitest 5.1.2 com React Testing Library é o caminho documentado pelo Next.js. Vitest 5 e jsdom 31 pedem Node.js 24.15 ou mais novo ([Vitest no Next.js](https://nextjs.org/docs/app/guides/testing/vitest)).
- Limite que define a pirâmide: "Since `async` Server Components are new to the React ecosystem, Vitest currently does not support them. While you can still run unit tests for synchronous Server and Client Components, we recommend using E2E tests for `async` components". E ainda: o jsdom do Vitest "does not run the App Router navigation runtime"; navegação e estado pendente se verificam com Playwright contra a aplicação rodando ([Vitest no Next.js](https://nextjs.org/docs/app/guides/testing/vitest)).
- Consequência de fato: num app com App Router, o teste de unidade cobre lógica pura e componentes síncronos; página com busca de dados no servidor só é exercitada de ponta a ponta.
- O teste de componente do Playwright segue experimental: o pacote ainda se chama `@playwright/experimental-ct-react` e está na 1.62.1 (30/07/2026), atrás do `@playwright/test` 1.65.2 ([npm](https://www.npmjs.com/package/@playwright/experimental-ct-react)).
- Storybook 11.0.2 com `@storybook/addon-vitest` e `@storybook/addon-a11y` na mesma versão é a outra rota para teste de componente ([Anexo A](#anexo-a-versões-conferidas-em-06122026)). Não conferi a documentação dela nesta pesquisa.

### Ponta a ponta, visual e acessibilidade

- Playwright 1.65.2, de 01/12/2026 ([npm](https://www.npmjs.com/package/@playwright/test)).
- Teste visual embutido (`toHaveScreenshot`): a primeira execução grava a referência; o nome do arquivo leva o teste, o navegador e a plataforma; a renderização varia entre máquinas, então a orientação é "run tests in the same environment where the baseline screenshots were generated". Atualiza-se com `--update-snapshots`. Há `maxDiffPixels`, `threshold` (padrão 0,2) e `stylePath` para esconder elementos voláteis ([Visual comparisons](https://playwright.dev/docs/test-snapshots)).
- O que isso implica para um agente: a referência visual tem de ser gerada no mesmo ambiente do CI (o runner Linux ou o mesmo contêiner), não na máquina local; e quem roda `--update-snapshots` aceita a mudança visual. Sem humano no PR, um agente pode regravar a referência e passar. O teste visual pega regressão não intencional; não julga se a tela nova está boa.
- Serviços de teste visual, com preço: Chromatic tem plano grátis de 5.000 snapshots por mês, Starter a US$ 179 por mês (35.000) e Pro a US$ 399 (85.000), com snapshot extra a US$ 0,008, e diz "Free for open source" mediante contato ([preços](https://www.chromatic.com/pricing)). Argos tem Hobby grátis com 5.000 screenshots por mês (ao bater o limite o envio pausa) e Pro a US$ 100 por mês (35.000), com extra a US$ 0,004, ou US$ 0,0015 no Storybook ([preços](https://argos-ci.com/pricing)). Os dois existem para pôr um humano aprovando a diferença, papel que o requisito deste projeto não prevê em todo PR.
- Lost Pixel foi arquivado: o repo está `archived` e o último release é de 14/11/2024 ([repo](https://github.com/lost-pixel/lost-pixel)).
- Acessibilidade automatizada: `@axe-core/playwright` 4.14.1 roda o axe dentro do teste de ponta a ponta. O limite é dito pela própria documentação: "Automated accessibility tests can detect some common accessibility problems such as missing or invalid properties. But many accessibility problems can only be discovered through manual testing" ([Accessibility testing](https://playwright.dev/docs/accessibility-testing)).

### Orçamento de desempenho

- Lighthouse CI (`@lhci/cli`) está na 0.16.1, de 11/11/2026; antes disso ficou de junho de 2025 a novembro de 2026 sem release ([releases](https://github.com/GoogleChrome/lighthouse-ci/releases)). Lighthouse 13.7.0, size-limit 14.3.0 e `@next/bundle-analyzer` 16.5.0 estão ativos ([Anexo A](#anexo-a-versões-conferidas-em-06122026)).
- As regras de `core-web-vitals` do `eslint-config-next` são a parte do orçamento que roda como lint, sem navegador: por exemplo `no-img-element`, "due to slower LCP and higher bandwidth", e `no-sync-scripts` ([ESLint no Next.js](https://nextjs.org/docs/app/api-reference/config/eslint)).
- Como configurar asserções e orçamentos no Lighthouse CI, e quanto a medição oscila num runner compartilhado, ficou sem fonte primária.

## Bloco 3. Contrato entre os dois lados

- Quebra de contrato: o `oasdiff breaking` compara duas versões do documento OpenAPI e mostra "only the changes that break existing API clients"; tem GitHub Action e suporta OpenAPI 3.0 e 3.1. Versão v1.42.0, de 04/12/2026 ([repo](https://github.com/oasdiff/oasdiff)). No CI, a comparação é entre o OpenAPI gerado na `main` e o gerado no PR.
- Cliente desatualizado: a verificação é regenerar o cliente no CI a partir do OpenAPI do PR e falhar se o resultado difere do que está commitado; `git diff --exit-code` sai com 1 quando há diferença ([git-diff](https://git-scm.com/docs/git-diff)). Geradores com versão conferida: openapi-typescript 7.13.0 (último release em 11/02/2026), `@hey-api/openapi-ts` 0.99.0 (22/06/2026) e orval 8.52.0 (05/12/2026) ([Anexo A](#anexo-a-versões-conferidas-em-06122026)). A escolha do gerador é do ticket #10.
- Depois de regenerar, o `tsc` do frontend é quem pega o uso quebrado: campo removido ou renomeado no backend vira erro de tipo no cliente. Essa é a verificação que nenhum teste de um lado só entrega.
- Implementação fiel ao contrato: o Schemathesis 4.35.0 gera testes a partir do OpenAPI e "Catches server errors, schema violations, and validation gaps that hand-written tests miss"; roda por CLI ou como plugin do pytest ([docs](https://schemathesis.readthedocs.io/en/stable/)). Ele pega o caso em que o documento promete uma resposta e a aplicação devolve outra, que o diff de documento não vê.
- Dependência entre as peças: as três verificações pressupõem que o backend gera o OpenAPI a partir do código, por comando, sem subir servidor. Isso depende do framework, assunto do ticket #7.

## Bloco 4. Além de teste

### O risco central: o agente escreve também o que o julga

- O ImpossibleBench (Zhong, Raghunathan e Carlini, outubro de 2025) monta tarefas em que os testes contradizem a especificação e mede a "cheating rate" como a taxa de aprovação nessas tarefas, em que passar implica atalho. O resumo relata trapaças "from simple test modification to complex operator overloading" e que "prompt, test access and feedback loop affect cheating rates" ([arXiv 2510.20270](https://arxiv.org/abs/2510.20270)). As taxas por modelo e as taxas de detecção por monitor estão no corpo do artigo, que não li.
- Na pesquisa de governança deste mapa: não há regra do GitHub que proteja a esteira contra o próprio PR ([governanca-repo-agentes](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md)).
- Juntando os dois fatos: um PR de agente pode mudar o teste, a referência visual, a exceção de lint ou o próprio workflow para ficar verde. As verificações que resistem melhor são as que o agente não regrava com o mesmo gesto: contrato de import, tipos em strict, mutação e uma revisão que lê instruções do branch base.

### O que se sabe de PR escrito por agente

- Ehsani e outros (janeiro de 2026) analisaram 33 mil PRs de cinco agentes no GitHub: os PRs não mesclados tendem a ter mudanças maiores, tocar mais arquivos e muitas vezes não passam no CI do projeto; tarefas de documentação, CI e build têm a maior taxa de merge, e as de desempenho e correção de bug, a pior ([arXiv 2601.15195](https://arxiv.org/abs/2601.15195)).
- Leitura que cabe a este projeto: tamanho do PR é variável de qualidade. Limitar o escopo de cada entrega é assunto do ticket #25, mas afeta diretamente o que a esteira consegue julgar.

### Revisão de código por IA no PR

| Opção | Preço | Fato que pesa |
|---|---|---|
| Claude Code Review (gerenciado) | Só nos planos Team e Enterprise; cobrado por tokens via créditos de uso, sem preço fixo por revisão ([custos](https://code.claude.com/docs/en/code-review-costs)) | "By itself, a review doesn't approve or block the pull request." Publica um check run chamado "Claude Code Review". Lê o diff e o código em volta "without building or running your code". Lê o `REVIEW.md` do branch base, "never from the pull request's own changes" ([docs](https://code.claude.com/docs/en/code-review)) |
| Claude no próprio CI (`anthropics/claude-code-action`) | Chave de API ou credencial de nuvem; custo por uso | "Anyone with a Claude API key", roda nos runners do próprio repo ([docs](https://code.claude.com/docs/en/code-review)); a action está na v1.0.296, de 05/12/2026 ([releases](https://github.com/anthropics/claude-code-action/releases)) |
| `/code-review` na sessão do agente | Qualquer plano | Roda antes do push, dentro da sessão ([docs](https://code.claude.com/docs/en/code-review)) |
| GitHub Copilot code review | Créditos de IA: cerca de US$ 0,25 (Lite), US$ 1,50 (Balanced) ou US$ 10 (Max) por revisão, mais minutos de Actions; o Copilot Free "does not include Copilot code review" ([docs](https://docs.github.com/en/copilot/concepts/agents/code-review)) | Por padrão, "Copilot's reviews do not count toward required approvals"; dá para habilitar a aprovação ([docs](https://docs.github.com/en/copilot/concepts/agents/code-review)) |
| CodeRabbit | Grátis em repo público; em privado, de US$ 24 a US$ 90 por desenvolvedor por mês ([preços](https://www.coderabbit.ai/pricing)) | Não conferi como o resultado aparece como check |

O que a evidência diz:

- Os próprios fornecedores declaram o limite. Anthropic: "Code Review uses AI to review code and may miss bugs, security vulnerabilities, or other issues. A review with no findings doesn't mean your code is error-free or secure" ([docs](https://code.claude.com/docs/en/code-review)). GitHub: "Copilot is not guaranteed to spot all problems or issues in a pull request" ([docs](https://docs.github.com/en/copilot/concepts/agents/code-review)).
- Sun e outros (agosto de 2025, revisado em abril de 2026) estudaram 16 actions de revisão por IA, mais de 22 mil comentários em 178 repositórios: a efetividade "varies widely", e comentário curto, com trecho de código e disparado manualmente tem mais chance de virar mudança ([arXiv 2508.18771](https://arxiv.org/abs/2508.18771)). Segundo o resumo da busca, o corpo do artigo dá de 0,9% a 19,2% de comentários de IA atendidos, contra 60% dos humanos; não li a tabela.
- O que isso sustenta: a revisão por IA acha coisas que teste não acha, porque lê intenção, mas não executa nada e erra para os dois lados. Como complemento, tem evidência de utilidade; como portão único, não tem. Com agente dos dois lados (um escreve, outro revisa), não achei estudo.

### Teste de mutação e cobertura

- A Meta, ao descrever o ACH, sua ferramenta de geração de testes guiada por mutação: a geração tradicional "sought merely to increase code coverage", e "increasing coverage doesn't necessarily find faults" ([Engineering at Meta, 05/02/2025](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)).
- A mutação é a verificação que responde à pergunta que a cobertura não responde: os testes falhariam se o código estivesse errado? É a que mais diretamente ataca o teste tautológico escrito por agente.
- Custo, pela mecânica do mutmut 3.10.0: ele roda a suíte muitas vezes, uma por mutante, mas reduz o trabalho. Em Python 3.12 ou mais novo, "A mutant then only gets the tests that ran the statement it changes"; entre execuções, "mutmut only re-tests mutants in functions whose source changed"; dá para parar e retomar. O filtro por checador de tipos aceita mypy ou pyrefly; pyright e ty não são suportados ([docs](https://mutmut.readthedocs.io/en/latest/)).
- No lado TypeScript existe o Stryker 10.1.1 com runner de Vitest ([Anexo A](#anexo-a-versões-conferidas-em-06122026)); não conferi a documentação.
- Cobertura por diff (diff-cover 12.0.0) exige cobertura só nas linhas que o PR tocou. Continua medindo execução, não verificação.

### Análise estática de segurança

- Em repo público, code scanning (CodeQL), Copilot Autofix, secret scanning e push protection estão disponíveis sem produto pago: "Some of these features, such as code scanning and secret scanning, are enabled for public repositories by default" ([GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)). A `codeql-action` está na v4.39.5, de 24/11/2026 ([releases](https://github.com/github/codeql-action/releases)).
- Outras ferramentas com versão conferida: semgrep 1.188.0, bandit 1.9.4, zizmor 1.33.1 (análise de workflows de Actions) ([Anexo A](#anexo-a-versões-conferidas-em-06122026)). Não conferi a documentação delas.
- Por que pesa aqui: o repo é público e tem deploy automático a partir da `main`. Segredo commitado por agente fica exposto na hora, e a push protection é a única verificação que age antes de o commit chegar ao GitHub.

## Bloco 5. Custo e tempo

### Minutos e máquinas num repo público

- Runners padrão hospedados pelo GitHub são grátis e sem limite de minutos em repo público: "Use of the standard GitHub-hosted runners is free and unlimited on public repositories" ([GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)); "GitHub Actions usage is free for standard GitHub-hosted runners in public repositories, and for self-hosted runners" ([Billing and usage](https://docs.github.com/en/actions/concepts/billing-and-usage)).
- Em repo público o runner Linux padrão (`ubuntu-latest`, hoje Ubuntu 24.04) tem 4 vCPU, 16 GB de RAM e 14 GB de SSD; em repo privado o mesmo rótulo tem 2 vCPU e 8 GB. Há também `ubuntu-24.04-arm` (4 vCPU, 16 GB, arm64) e `ubuntu-slim` (1 vCPU, 5 GB) ([GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)).
- "Larger runners are billed for public repositories": runner maior que o padrão é cobrado mesmo em repo público ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Para comparação, se o repo fosse privado: o plano Free inclui US$ 12 de computação por mês e 500 MB de artefatos; Linux 2-core x64 custa US$ 0,006 por minuto, Linux 1-core US$ 0,002, Linux arm64 2-core US$ 0,005. A cota inclusa passou a ser expressa em dólares, não em minutos ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Em 01/01/2026 o GitHub reduziu o preço dos runners hospedados em até 39%, e a cobrança de US$ 0,002 por minuto sobre runner self-hosted, anunciada para 01/03/2026, foi adiada; o anúncio diz "Runner usage in public repositories will remain free" ([changelog de 16/12/2025](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)). Em 06/12/2026 a página de cobrança lista self-hosted como grátis ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Concorrência no plano Free: 20 jobs simultâneos (5 de macOS). Pro: 40. Limite de 6 horas por job e de 256 jobs por matriz ([Actions limits](https://docs.github.com/en/actions/reference/limits)).
- A cobrança de armazenamento de artefatos em repo público não está dita nas páginas que li.

### Cache

- 10 GB por repositório em todos os planos; entradas sem acesso há mais de 7 dias são removidas; ao estourar o limite, as mais antigas saem primeiro. O dono só é cobrado (US$ 0,07 por GB/mês) se configurar um limite acima de 10 GB ([Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
- Escopo: um PR restaura caches do próprio branch, do branch base e do branch padrão; cache criado num PR só serve às reexecuções daquele PR ([Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)). Consequência: o cache que acelera os PRs é o que o workflow grava na `main`, então a esteira precisa rodar também no push da `main`.

### Execução por caminho alterado

- A armadilha: se um workflow é pulado por `paths`, por filtro de branch ou por mensagem de commit, "Associated checks stay in a 'Pending' state and block merging"; já um job pulado por `if` "reports 'Success'". A orientação oficial é "Avoid requiring workflows that can be skipped" e, para check que depende de outros jobs, "Use `always()` with `needs`" ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)).
- O desenho que decorre desses fatos: um workflow que sempre dispara; um job que detecta o que mudou (por exemplo `dorny/paths-filter`, v4.0.3 de 05/08/2026, [releases](https://github.com/dorny/paths-filter/releases)); jobs de backend e de frontend condicionados por `if`; e um job agregador final com `always()` e `needs`, que é o único check obrigatório. Isso casa com o achado da governança de que o check obrigatório precisa de nome estável.
- Dentro de cada lado, quem decide o que reexecutar é o ferramental do monorepo (turbo 2.11.14 e nx 24.1.1 estão ativos, [Anexo A](#anexo-a-versões-conferidas-em-06122026)); assunto do ticket #12.
- `concurrency` com `cancel-in-progress: true` cancela a execução em andamento do mesmo grupo quando chega um push novo ([Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)). Para agente que empurra correção em sequência, evita fila de execuções velhas.
- Fila de merge: se a fila exige um check de Actions, o workflow precisa disparar também em `merge_group` ([Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)). A pesquisa de governança apurou que merge queue não existe em conta pessoal.

### Tempo total do ciclo

- Não há número de fonte primária para "tempo de CI que mantém o ciclo do agente curto", e nada foi medido porque o repo não tem código. O que dá para afirmar com fonte é a estrutura do custo:
  - minuto não custa dinheiro, então paralelizar em jobs é grátis até 20 simultâneos;
  - cada job repete checkout, instalação e restauração de cache, então dividir demais troca tempo de fila por tempo de preparo;
  - o modo estrito do ruleset custa uma rodada de CI a mais por PR concorrente ([governanca-repo-agentes](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md));
  - ponta a ponta precisa de build do Next.js, backend de pé e navegador, e é o passo mais longo pela mecânica; mutação roda a suíte muitas vezes.
- O número real sai da primeira semana de PRs. É uma medição a fazer, não um fato a pesquisar.

## Bloco 6. Local igual ao CI

- **Comando único.** A skill do dono já exige isso: "o CI é a única autoridade, e o comando local é idêntico ao dele". O que a fonte acrescenta é como fazer o agente de fato rodá-lo.
- **Hooks de git.** pre-commit 4.7.0 (12/10/2026) segue ativo. O prek 0.6.0 (01/12/2026) é a reescrita em Rust: "fully compatible with pre-commit configurations and hooks", "multiple times faster", com "Built-in support for monorepos"; o README admite "Although prek is pretty new" e cita CPython, Apache Airflow e FastAPI entre os usuários ([repo](https://github.com/j178/prek)). lefthook 2.3.1 (04/12/2026) está ativo; husky não publica release desde 18/11/2024 ([Anexo A](#anexo-a-versões-conferidas-em-06122026)).
- **O limite do hook de git.** `git commit --no-verify` pula os hooks de pre-commit e commit-msg ([git-commit](https://git-scm.com/docs/git-commit)). Um agente pode usar essa opção, então o hook de git é conveniência, não trava.
- **Uma fonte só.** O prek roda os hooks "before commits, on demand, or in CI" ([repo](https://github.com/j178/prek)). Se o CI chama o mesmo arquivo de configuração que o hook local, não há segunda autoridade. Isso responde ao gatilho de reabertura que a skill deixou escrito: "hook local gerado a partir da mesma fonte do CI, nunca mantido em paralelo".
- **Hooks do agente.** No Claude Code, um hook `Stop` que sai com código 2 "Prevents Claude from stopping, continues the conversation", e um `PreToolUse` "Blocks the tool call". A configuração em `.claude/settings.json` "can be committed to the repo" ([hooks](https://code.claude.com/docs/en/hooks)). É o único mecanismo local que o agente não pula com uma flag: ele só consegue encerrar o turno depois de a régua passar. Vale só para agentes que rodam no Claude Code.
- **Rodar o workflow localmente.** `nektos/act` está ativo, com push em 01/12/2026 ([repo](https://github.com/nektos/act)); não conferi fidelidade nem limitações.
- **O que o local não substitui.** Serviços como Postgres, a referência visual e o navegador do CI não são iguais na máquina do agente. A referência visual, em particular, tem de nascer no ambiente do CI ([Bloco 2](#bloco-2-typescript-e-nextjs)).
- **Um detalhe da governança que afeta o ciclo.** PR aberto com `GITHUB_TOKEN` deixa o CI em "approval-required" ([governanca-repo-agentes](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md)). A identidade com que o agente abre o PR decide se a esteira roda sozinha.

## Bloco 7. A régua do dono como hipótese

Lida em `~/.claude/skills/panlabs-python-standards/references/06-regua-de-maquina.md`. A skill diz ter sido verificada contra "CPython 3.14, ruff 0.15.x, pyright 1.1.4xx, import-linter 2.13".

### Onde ela se sustenta

- **Tipos em strict, cobrindo `src` e `tests`.** Continua sendo a única verificação estática de conformidade port e adapter. Nenhum fato apurado a derruba.
- **Fronteira de import como contrato executável.** O import-linter ficou mais rígido a favor dela (2.16) e ganhou mensagem de conserto por contrato (2.14).
- **Skip de infra vira falha.** A medição da própria skill (535 passed, 60 skipped num verde) é evidência de primeira mão, e o risco cresce com agente.
- **`continue-on-error` proibido e gatilho em `pull_request`.** Nenhum fato apurado os contradiz.
- **Sem threshold de cobertura.** Coerente com o relato da Meta de que aumentar cobertura não acha falha necessariamente.
- **`DOC501`/`DOC502` em preview.** Continua preciso.

### Onde ela perde ou está defasada

| Item do baseline | Estado em 06/12/2026 | Fonte |
|---|---|---|
| ruff 0.15.x | Atual é 0.17.6. O `select` das 15 famílias não foi reexecutado nesta pesquisa. | [PyPI](https://pypi.org/project/ruff/) |
| pyright strict "inegociável" | pyright sem release desde 09/09/2026. O ty ficou estável em 01/12/2026, mas não tem modo strict e não cobra anotação, então trocar um pelo outro não mantém a garantia por si só. A skill já diz que os comportamentos dela foram verificados sob pyright. | [releases do pyright](https://github.com/microsoft/pyright/releases), [Typing FAQ do ty](https://docs.astral.sh/ty/reference/typing-faq/) |
| import-linter 2.13 | Atual é 2.17. A 2.16 passou a falhar em config sem contrato e em opção desconhecida; a 2.17 trouxe `private_modules`. Os contratos `protected` e `private_modules` tocam a pendência 1 da skill (superfície pública do contexto). | [notas de versão](https://import-linter.readthedocs.io/en/stable/release_notes/) |
| `astral-sh/setup-uv@v6` | Atual é v10.4.2 (03/12/2026). | [releases](https://github.com/astral-sh/setup-uv/releases) |
| `actions/checkout@v7` | Confere: v7.0.1 (20/07/2026). | [releases](https://github.com/actions/checkout/releases) |
| `uv sync --frozen` | Não confere se o lock está em dia; `--locked` confere. | [CLI do uv](https://docs.astral.sh/uv/reference/cli/) |
| Gate de infra por `CI: "true"` | Contradição dentro da própria skill: a posição 30 do `SKILL.md` manda chavear "por env própria do projeto, nunca pela `CI` genérica", e o baseline usa `CI: "true"`. | a própria skill |
| Sem auditoria de dependências e sem análise de segurança | Ausentes por desenho: a skill declara não cobrir segurança. Num repo público, com deploy automático e sem revisão humana, é o buraco maior. `uv audit` e CodeQL em repo público não custam nada. | `SKILL.md`; [uv audit](https://astral.sh/blog/uv-audit); [GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security) |
| Mutação só como gatilho ("quando um bug escapar com a suíte verde") | O gatilho pressupõe alguém que perceba o bug escapado. Sem revisão humana, e com evidência de agente que altera teste para passar, o gatilho pode nunca disparar. | [ImpossibleBench](https://arxiv.org/abs/2510.20270) |
| Sem pre-commit | A objeção da skill é a segunda autoridade. Um hook que chama o mesmo arquivo que o CI chama não cria segunda autoridade, e o hook `Stop` do Claude Code não é pulável por flag. | [prek](https://github.com/j178/prek), [hooks](https://code.claude.com/docs/en/hooks) |
| Regras verificadas "em review" (idioma, máscara de dado pessoal em log) | Neste repo não há review humano. Toda regra que a skill deixa para review fica sem quem a aplique, a menos que vire lint ou instrução do revisor por IA. | requisito fechado do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2) |
| Escopo | A skill cobre só o backend Python. Frontend, contrato entre os lados e segurança precisam de régua própria. | `SKILL.md` |

## Fatos de pesquisas irmãs que a esteira precisa respeitar

Registrados sem reabrir. Detalhe em [governanca-repo-agentes](https://github.com/ThiagoPanini/lowprofile/blob/research/governanca-repo-agentes/docs/research/governanca-repo-agentes.md) e [deploy-coolify](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md).

- O deploy automático do Coolify reage ao push na `main`, não ao resultado do CI. O check obrigatório do ruleset é, portanto, o portão da produção.
- Auto-merge só existe quando há check obrigatório, e os checks precisam de nome estável e do GitHub Actions como fonte esperada.
- O modo estrito ("branch atualizado antes do merge") serializa merges e custa uma rodada de CI a mais por PR concorrente.
- PR aberto com `GITHUB_TOKEN` deixa o CI em "approval-required".
- Não há regra que proteja a esteira contra o próprio PR, e merge queue não existe em conta pessoal.

## Sugestão

Uma só, e opcional. A decisão é do dono, nos tickets #24 e #25.

**Sugestão:** montar a esteira em duas faixas e tratar a régua de Python do dono como ponto de partida corrigido, não como base intocada.

- **Faixa obrigatória, por PR, atrás de um único check agregador de nome estável.** Backend: `uv sync --locked`, ruff (formato e lint), checador de tipos em strict, import-linter, pytest com Postgres real e skip como falha, auditoria de dependências (`uv audit`, em preview, ou pip-audit). Frontend: ESLint, `tsc`, Vitest. Contrato: regenerar o cliente com diff vazio e `oasdiff breaking`. Ponta a ponta: poucos fluxos de fumaça em Playwright, com axe. Segurança: CodeQL e secret scanning com push protection. Jobs condicionados por caminho com `if`, nunca por `paths` no workflow.
- **Faixa agendada, fora do caminho do merge, que abre issue quando falha.** Mutação no domínio puro (mutmut), Schemathesis, Lighthouse, teste visual. São as verificações caras ou que pedem julgamento.
- **Revisão por IA como complemento, não como portão.** A evidência não sustenta usá-la como única barreira, e o produto gerenciado da Anthropic exige plano Team ou Enterprise.
- **Checador de tipos:** começar com pyright strict, que é onde a skill foi verificada, e reavaliar o ty num gatilho escrito: ele ganhar regra que cobre anotação e `Unknown`, ou o pyright seguir sem release.
- **Fechar o primeiro PR com medição de tempo por job**, que é o dado que esta pesquisa não tem.

Impacto: o PR recebe resposta do conjunto barato e determinístico; o que é caro ou ruidoso não segura o agente; e os buracos da régua atual (lock, auditoria, segurança, contradição do `CI`) entram corrigidos.

## Sem fonte primária

O que ficou sem conferência direta, para ninguém tomar como fato:

- **Tempo de cada verificação.** Nada foi medido; o repo não tem código.
- **Tempo de CI que mantém o ciclo do agente curto.** Não achei fonte primária com número.
- **Biome e oxlint contra `eslint-config-next`.** Sem comparação de regras em fonte primária. O anúncio de lint com tipos estável no oxlint veio do resumo de busca, não da página.
- **Números do corpo dos artigos.** Os 0,9% a 19,2% contra 60% de Sun e outros, e as taxas por modelo e por monitor do ImpossibleBench, vieram de resumo de busca. Só os resumos dos artigos foram lidos.
- **Dois estudos citados só pela busca, não lidos:** arXiv 2603.15911 (sugestões de agentes adotadas em 16,6% contra 56,5% das humanas) e arXiv 2604.03196 (taxa de merge menor em PRs revisados só por agente).
- **Revisão por IA sobre código escrito por IA.** Não achei estudo do caso em que os dois lados são agentes.
- **Dependency review em repo público.** A página lida não deixou claro se é grátis.
- **Armazenamento de artefatos em repo público.** Não está dito nas páginas lidas.
- **Storybook 11, Stryker, semgrep, bandit, zizmor, `act` e osv-scanner.** Só versão e estado do repo foram conferidos, não a documentação.
- **Lighthouse CI.** Configuração de orçamento e oscilação de medida em runner compartilhado não foram conferidas.
- **Geração do OpenAPI por comando, sem servidor.** Depende do framework do backend (ticket #7).
- **Proteção da esteira contra o próprio PR.** Mitigações como `pull_request_target` ou CODEOWNERS não foram conferidas aqui; são do ticket #14.
- **O `select` de ruff da skill sob a 0.17.** Não foi reexecutado.
- **`git diff --exit-code` e `git commit --no-verify`.** Citados pela documentação do git sem releitura nesta sessão; são comportamentos antigos e estáveis.
- **Motivo da queda de cadência do pyright.** Fato observado nos releases; causa não encontrada.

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
