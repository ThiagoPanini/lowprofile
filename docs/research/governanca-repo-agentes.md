Estado: em andamento

# Governança do repo para agentes autônomos

Pesquisa do ticket [#14](https://github.com/ThiagoPanini/lowprofile/issues/14) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta.** Que configuração do GitHub deixa agentes entregarem sozinhos, sem revisão humana, e ainda protege o repo?

**Como ler.** Cada afirmação traz a fonte ao lado. "Medido no repo" quer dizer que o fato foi lido com `gh api` em modo leitura em 06/12/2026, sem alterar nada. O que não teve fonte primária está listado em "Sem fonte" no fim.

## 0. Estado do repo hoje (medido)

Lido com `gh api` em 06/12/2026:

| Item | Valor | Chamada |
| --- | --- | --- |
| Visibilidade e dono | público, conta pessoal (`owner.type = User`) | `repos/ThiagoPanini/lowprofile` |
| Rulesets | nenhum (`[]`) | `repos/.../rulesets` |
| Branch protection clássica na `main` | nenhuma (404 "Branch not protected") | `repos/.../branches/main/protection` |
| Métodos de merge | merge commit, squash e rebase, os três ligados | `repos/...` |
| Auto-merge | desligado (`allow_auto_merge: false`) | `repos/...` |
| Apagar branch após merge | desligado (`delete_branch_on_merge: false`) | `repos/...` |
| Secret scanning | ligado | `security_and_analysis` |
| Push protection | ligada | `security_and_analysis` |
| Dependabot security updates | desligado | `security_and_analysis`, `automated-security-fixes` |
| Dependabot alerts | desligado (404) | `repos/.../vulnerability-alerts` |
| Code scanning (default setup) | não configurado | `repos/.../code-scanning/default-setup` |
| Private vulnerability reporting | desligado | `repos/.../private-vulnerability-reporting` |
| Actions permitidas | todas (`allowed_actions: all`), sem exigência de SHA (`sha_pinning_required: false`) | `repos/.../actions/permissions` |
| Permissão padrão do `GITHUB_TOKEN` | leitura (`default_workflow_permissions: read`); Actions não pode aprovar PR (`can_approve_pull_request_reviews: false`) | `repos/.../actions/permissions/workflow` |
| Aprovação para workflows de fork | só para contribuidor de primeira viagem (`first_time_contributors`) | `repos/.../actions/permissions/fork-pr-contributor-approval` |
| Limite de interação | nenhum (`{}`) | `repos/.../interaction-limits` |
| Colaboradores | só o dono, como admin | `repos/.../collaborators` |
| Workflows | zero | `repos/.../actions/workflows` |
| Assinatura de commits | commit local do dono assinado por SSH, `verified: true`; os squashes feitos pela interface/API saem assinados pela chave do GitHub (`committer: web-flow`, assinatura PGP), também `verified: true` | `repos/.../commits` |
| Token do `gh` na máquina do dono | token clássico com os escopos `repo`, `workflow`, `admin:org`, `admin:ssh_signing_key`, `delete:packages`, `write:packages`, `gist`, `project` | `gh auth status` |

Leitura desse estado: a `main` aceita hoje push direto, force push e exclusão; e o token que os agentes usam alcança todos os repos da conta do dono, não só este.

## 1. Rulesets: o que vale num repo público de conta pessoal

### 1.1 Disponibilidade por plano

- **Rulesets de branch e de tag: disponíveis sem custo.** "Rulesets are available in public repositories with GitHub Free and GitHub Free for organizations, and in public and private repositories with GitHub Pro, GitHub Team, and GitHub Enterprise Cloud." Quem cria, edita e apaga: "People with admin access to a repository" ([About rulesets, quadro "Who can use this feature?"](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)).
- **Push rulesets (restrição por caminho, extensão e tamanho de arquivo): não disponíveis neste repo.** "Push rulesets are available for the GitHub Team plan in internal and private repositories, and forks of repositories that have push rulesets enabled" (mesmo quadro). A página de criação repete: "You can create a push ruleset for private or internal repositories" ([Creating rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository#creating-a-push-ruleset)). Consequência: a regra "Restrict file paths" não serve para travar `.github/workflows/` num repo público pessoal. As alternativas estão em 4.6.
- **Modo "Evaluate" (testar sem aplicar): só Enterprise.** O schema REST diz "evaluate is only available with GitHub Enterprise" ([REST, rules](https://docs.github.com/en/rest/repos/rules#create-a-repository-ruleset)). Aqui há só "Active" e "Disabled" ([About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets#using-ruleset-enforcement-statuses)).
- **Três regras só existem na doc do Enterprise Cloud**, não na doc Free/Pro/Team: "Require merge queue", "Require workflows to pass before merging" (esta, "at the organization or enterprise level") e "Metadata restrictions" (padrão de mensagem de commit, de e-mail de autor, de nome de branch). Comparação entre a [versão Free/Pro/Team](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) e a [versão Enterprise Cloud](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) da mesma página.
- Limite: 75 rulesets por repo; rulesets se somam entre si e com branch protection clássica, e vale a versão mais restritiva de cada regra ([About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets#about-rule-layering)).

### 1.2 Regra por regra, contra a lista do ticket

Fonte de todas as linhas, salvo indicação: [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets). Nome técnico da regra na API: [REST, rules](https://docs.github.com/en/rest/repos/rules#create-a-repository-ruleset).

| Item do ticket | Regra (`type` na API) | Vale aqui? | O que a fonte diz |
| --- | --- | --- | --- |
| PR obrigatório, sem aprovação | Require a pull request before merging (`pull_request`) | Sim | "The pull request doesn't necessarily have to be approved, but it must be opened." `required_approving_review_count` aceita de 0 a 10. |
| Só squash | Allowed merge methods, dentro da regra de PR (`allowed_merge_methods`) | Sim | "you can require a merge type of merge, squash, or rebase". Se o método exigido estiver desligado nas configurações do repo, "the merge will be blocked". |
| Checks obrigatórios | Require status checks to pass (`required_status_checks`) | Sim | "all required status checks must pass before collaborators can merge". Modo estrito ("Require branches to be up to date") é o padrão. |
| Check só de fonte confiável | "expected source" do check (`integration_id`) | Sim | "Any person or integration with write permissions to a repository can set the state of any status check"; ao escolher um app como fonte, "If the status is set by any other person or integration, merging won't be allowed." |
| Histórico linear | Require linear history (`required_linear_history`) | Sim | "prevents collaborators from pushing merge commits"; exige squash ou rebase ligados no repo. |
| Commits assinados | Require signed commits (`required_signatures`) | Sim, com uma pegadinha | Ver 1.3. |
| Bloqueio de force push | Block force pushes (`non_fast_forward`) | Sim | "This rule is enabled by default." |
| Bloqueio de exclusão | Restrict deletions (`deletion`) | Sim | "only users with bypass permissions can delete"; "selected by default". |
| Bloqueio de push direto | consequência da regra de PR; ou Restrict updates (`update`) | Sim | Com a regra de PR, toda mudança precisa estar associada a um PR. |
| Bloquear merge com alerta de code scanning | Require code scanning results (`code_scanning`) | Sim (repo público) | Bloqueia se a ferramenta exigida acha alerta na severidade definida, ainda está analisando ou não está configurada. Code scanning é gratuito em repo público (ver 4.4). |
| Bloquear merge com segredo detectado | Require secret scanning alerts are resolved | **Sem fonte conclusiva** para conta pessoal | Em public preview. A página de configuração restringe o recurso a "GitHub Team plan users" e organizações Enterprise ([Block merges with secrets](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/prevent-future-leaks/block-merges-with-secrets)). |
| Code quality, code coverage, license compliance | `code_quality`, `code_coverage`, `license_compliance_scanning` | Não | GitHub Code Quality é "GitHub Team or GitHub Enterprise Cloud" ([Code Quality](https://docs.github.com/en/code-security/concepts/code-quality/code-quality)). |
| Revisão por time em caminhos específicos | Required reviewers | Não | "This rule is not available on user-owned repositories as they do not contain teams." |
| Travar caminhos de arquivo | Restrict file paths (`file_path_restriction`) | Não | Push ruleset: só Team, repo privado ou interno (1.1). |
| Merge queue | `merge_queue` | Não | Só repo de organização (ver 2.2). |

### 1.3 Commits assinados e squash: o detalhe que quebra agente

- O squash feito pelo GitHub sai assinado pela chave do próprio GitHub: "GitHub will automatically use GPG to sign commits you make using the web interface. Commits signed by GitHub will have a verified status" ([About commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)). Medido no repo: os dois squashes na `main` têm `committer: web-flow`, assinatura PGP e `verified: true`.
- Mesmo assim, **os commits do branch de origem também precisam estar assinados**: "GitHub checks the commits introduced by this test merge, including commits from the head branch. As a result, unsigned commits on the head branch can block a squash merge, even though GitHub would sign the final squash commit. This restriction can also apply to the author of the pull request" ([Available rules, Require signed commits](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-signed-commits)).
- Na máquina do dono isso já está resolvido: o git local tem `commit.gpgsign=true` com `gpg.format=ssh` (medido), então todo commit de agente local sai assinado pela chave SSH dele.
- Para um agente fora da máquina dele (nuvem, Actions), a assinatura depende de como o commit é criado: "Signature verification for bots will only work if the request is verified and authenticated as the GitHub App or bot and contains no custom author information, custom committer information, and no custom signature information, such as Commits API" ([mesma página, "Signature verification for bots"](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#signature-verification-for-bots)). Ou seja: commit criado pela API como o app sai verificado; commit feito com `git commit` dentro de um runner e empurrado com token não sai assinado, a menos que o runner tenha uma chave de assinatura própria.
- "Rebase and merge" é incompatível com a regra: "the commits in the head branch are added to the base branch without commit signature verification" ([About merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github#rebasing-and-merging-your-commits)). Com squash como único método, não há conflito.

### 1.4 Bypass: quem escapa das regras

- Quem pode entrar na bypass list: "Repository admins, organization owners, and enterprise owners", "The maintain or write role", times, "GitHub Apps" e "Dependabot" ([Creating rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository#granting-bypass-permissions-for-your-branch-or-tag-ruleset)). O schema REST lista os tipos `Integration`, `OrganizationAdmin`, `RepositoryRole`, `Team`, `DeployKey` e `User`, e avisa: "OrganizationAdmin is not applicable for personal repositories" ([REST, rules](https://docs.github.com/en/rest/repos/rules#create-a-repository-ruleset)).
- A lista começa vazia: sem ninguém nela, nem o admin fura as regras. Há três modos: `always`, `pull_request` ("an actor can only bypass rules on pull requests") e `exempt` (as regras nem rodam e não fica registro de bypass) (mesma fonte REST).
- O `gh pr merge --admin` ("Use administrator privileges to merge a pull request that does not meet requirements", [manual do gh](https://cli.github.com/manual/gh_pr_merge)) só fura um ruleset se o admin estiver na bypass list.
- **Limite estrutural:** quem tem acesso de admin pode editar, desligar ou apagar o próprio ruleset (1.1). Na API, criar, alterar e apagar ruleset de repo exige a permissão de repositório "Administration: write" ([Permissions required for fine-grained PATs, seção Administration](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens#repository-permissions-for-administration)). O token que os agentes usam hoje é um token clássico do dono com escopo `repo` (medido), que dá "Full control of private repositories" incluindo administração do repo. **Hoje, portanto, um ruleset protege contra erro do agente, não contra um agente sequestrado**: ele tem credencial para apagar a regra. Isso só muda com uma identidade sem permissão de Administration (seção 3).

## 2. Merge sem humano

### 2.1 Auto-merge

- **Disponível sem custo aqui:** "Auto-merge for pull requests is available in public repositories with GitHub Free" ([Automatically merging a pull request, quadro de disponibilidade](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request)).
- **Precisa ser ligado no repo** (Settings > General > "Allow auto-merge"); hoje está desligado (medido: `allow_auto_merge: false`) ([Managing auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository)).
- **O que faz:** "Auto-merge merges a pull request automatically after all required reviews and status checks pass." Quem liga: "People with write permissions to a repository can enable auto-merge for a pull request."
- **Só aparece quando há requisito pendente:** "The option to enable auto-merge is shown only on pull requests that cannot be merged immediately." Sem check obrigatório não há o que esperar: o PR é mesclável na hora e o auto-merge não se aplica. O auto-merge só passa a fazer sentido depois que existir ao menos um check obrigatório no ruleset (esteira do ticket #15).
- **Proteção embutida:** "Auto-merge is disabled if someone without write permissions pushes new changes to the head branch or switches the base branch."
- **Pela CLI:** `gh pr merge --auto --squash`; `--auto` é "Automatically merge only after necessary requirements are met", e `--match-head-commit <SHA>` trava o merge no commit que o agente de fato validou ([manual do gh](https://cli.github.com/manual/gh_pr_merge)).

### 2.2 Merge queue

- **Não disponível neste repo:** "Pull request merge queues are available in any public repository owned by an organization, or in private repositories owned by organizations using GitHub Enterprise Cloud" ([Managing a merge queue, quadro de disponibilidade](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)). O repo é de conta pessoal.
- **Como passaria a valer:** transferir o repo para uma organização. Repo público de organização no plano GitHub Free tem merge queue (mesma frase). Custo do plano Free de organização: US$ 0 (ver 7).
- **O que a fila resolve e o auto-merge não:** ela testa cada PR já combinado com a `main` mais recente e com os PRs à frente dele ("The merge queue will ensure the pull request's changes pass all required status checks when applied to the latest version of the target branch and any pull requests already in the queue"). Exige que os workflows respondam ao evento `merge_group`: "You **must** use the `merge_group` event to trigger your GitHub Actions workflow" (mesma página).
- **Sem fila, o equivalente parcial** é o modo estrito dos checks ("Require branches to be up to date before merging"): cada PR precisa estar atualizado com a `main` antes de mesclar, o que serializa os merges e custa uma rodada de CI a mais por PR concorrente ([Available rules, tabela Strict/Loose](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#require-status-checks-to-pass-before-merging)). Hoje `allow_update_branch` está desligado no repo (medido); o agente atualiza o branch por conta própria (`gh pr update-branch` ou rebase local).

### 2.3 Como o agente local fecha o ciclo

Fluxo de hoje (dito pelo dono, coerente com o histórico medido): a sessão do Claude Code cria o branch, abre o PR com `gh pr create` e faz `gh pr merge --squash` em seguida. Sem ruleset, nada segura esse merge.

Com ruleset de PR obrigatório, checks obrigatórios e auto-merge ligado, o mesmo fluxo vira: `gh pr create`, depois `gh pr merge --auto --squash`. O GitHub mescla quando os checks passam, e a sessão não precisa ficar aberta esperando. Fontes: 2.1.

### 2.4 Como um agente em nuvem fecha o ciclo: o que muda com o token usado

- **Evento disparado com `GITHUB_TOKEN` não gera novo workflow**, com duas exceções: "`workflow_dispatch` and `repository_dispatch` events always create workflow runs" e, novidade em relação ao comportamento histórico, PR criado ou atualizado com `GITHUB_TOKEN` gera execuções "in an **approval-required** state", que "a user with write access to the repository can start [...] by selecting **Approve workflows to run**" ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs)).
- A própria doc aponta a saída: "If you need workflow runs from workflow-created pull requests to execute without requiring approval, use a GitHub App installation access token or a personal access token instead of `GITHUB_TOKEN`" (mesma página).
- Consequência para um agente que roda dentro do Actions: se ele abrir o PR com o `GITHUB_TOKEN`, o CI do PR fica parado esperando um clique humano, o que quebra a autonomia. Para fechar o ciclo sem humano, o agente em Actions precisa de um token de GitHub App ou de um PAT.
- "For all other events", o exemplo da doc é o push: "if a workflow run pushes code using the repository's `GITHUB_TOKEN`, a new workflow will not run even when the repository contains a workflow configured to run when `push` events occur" (mesma página). **Hipótese** (não há frase da doc específica para auto-merge): um merge efetuado sob o `GITHUB_TOKEN` não dispara o workflow de `push` na `main`, e um deploy acoplado a esse evento não rodaria. Vale testar antes de depender disso; afeta o ticket da esteira (#15) e o de deploy.
- O GitHub tem um produto próprio para o trecho "consertar até ficar verde": o Agent Merge do Copilot, que "fixes the blockers you select, while auto-merge waits for all merge requirements to be met" ([Automatically merging a pull request](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request)). Depende de assinatura do Copilot; o equivalente do Claude Code está em 3.5.

## 3. Identidade do agente

### 3.1 Comparação

| | Conta do dono, token atual | Token de escopo fino do dono | GitHub App |
| --- | --- | --- | --- |
| Quem aparece como autor do PR e do merge | o dono | o dono | o app, independente de usuário |
| Alcance | todos os repos que o dono acessa | um dono de recurso, repos escolhidos | repos escolhidos na instalação |
| Permissões | escopos largos (`repo`, `workflow`, ...) | permissão por recurso, leitura ou escrita | permissão por recurso, fixada no registro do app |
| Validade do token | sem rotação automática | a que o dono definir; sem uso por um ano, é removido | 1 hora |
| Consegue editar ou apagar o ruleset | sim (1.4) | só se receber "Administration: write" | só se o app tiver "Administration: write" |
| Custo | US$ 0 | US$ 0 | sem preço na doc consultada (ver "Sem fonte") |

Fontes das linhas nos itens abaixo.

### 3.2 Conta do dono com o token atual (situação de hoje)

- Alcance: "Your personal access token (classic) can access every repository that you can access" ([Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)).
- Identidade: o token é "tied to the user who generated them" (mesma página). Tudo o que o agente faz aparece como feito pelo dono; o histórico não distingue os dois.
- O que permite: tudo o que o dono pode, inclusive administrar o repo e editar workflows (escopos medidos em 0). É o que mantém a autonomia de hoje sem nenhum ajuste.
- O que arrisca: um agente desviado alcança os outros repos da conta e pode desfazer o ruleset (1.4).

### 3.3 Token de escopo fino (fine-grained PAT) do dono

- O que restringe: "Each token is limited to access resources owned by a single user or organization", "can be further limited to only access specific repositories" e recebe "specific, fine-grained permissions, which offer more control than the scopes" (mesma página).
- Recomendação do GitHub: "GitHub recommends that you use fine-grained personal access tokens instead of personal access tokens (classic)" (mesma página).
- Validade: "we highly recommend adding an expiration to your personal access tokens"; "GitHub automatically removes personal access tokens that haven't been used in a year" (mesma página).
- O que não faz: a página lista como não suportado, entre outros, "call the Checks API", "access Packages", "access Projects owned by a user account" e contribuir em repo público de terceiros (mesma página). Para o fluxo de PR e merge neste repo nenhum desses pesa; pesa se o agente precisar de GitHub Projects da conta pessoal.
- A identidade continua sendo a do dono ("tied to the user who generated them"). O ganho é de alcance, não de autoria: sem a permissão "Administration: write" o token não cria, altera nem apaga ruleset (fonte em 1.4), e a edição de arquivos de workflow depende da permissão `workflows` do token, que a página descreve como a que "Includes permission to edit workflow files for Actions".
- O que arrisca: é um segredo estático em disco. A doc da action do Claude, falando de tokens em workflows, resume o problema: "a static token does not rotate between runs and could be partially or fully recovered over time via prompt injection" ([claude-code-action, security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)).

### 3.4 GitHub App

- O que é, frente a um token pessoal: "GitHub Apps use fine-grained permissions"; "the user or organization owner who installed the app can decide what repositories the app can access"; "GitHub Apps use short-lived installation access tokens"; "GitHub Apps can act independently of a user"; "GitHub Apps are not tied to a user account and do not consume a seat" ([Deciding when to build a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/deciding-when-to-build-a-github-app)).
- Token: "The installation access token will expire after 1 hour"; pode ser estreitado na emissão por repositório (`repositories`, `repository_ids`) e por permissão (`permissions`), mas nunca alargado: "cannot be granted permissions that the app was not granted" ([Generating an installation access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)).
- O que permite além dos tokens pessoais: uma identidade separada da do dono. Isso habilita três coisas já descritas: o app pode entrar sozinho na bypass list de um ruleset, ou ficar fora dela (1.4); um check pode ser aceito só quando vem de um app específico (1.2, "expected source"); e PR aberto com token de app dispara o CI sem aprovação manual (2.4).
- O que arrisca: a chave privada do app passa a ser o segredo a guardar (com ela se emite token a qualquer momento), e alguém precisa manter o app. A página de emissão do token só diz "You should keep your installation access token secure"; não traz orientação de guarda da chave.
- Commits: os feitos pela API como o app saem verificados; os feitos com `git` num runner não (1.3).

### 3.5 Claude Code: que identidade cada superfície usa

**Sessão local (o fluxo de hoje).** Usa o `git` e o `gh` da máquina, com a credencial que estiver configurada neles. Hoje é o token do dono (medido em 0).

**Claude Code GitHub Actions (`anthropics/claude-code-action@v1`).** Fonte de todo o bloco, salvo indicação: [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions).

- Identidade padrão: "When omitted, the Claude Code GitHub Action authenticates as the Claude GitHub App" (parâmetro `github_token`). O token é "a short-lived token scoped specifically to the repository it's operating in" ([security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)).
- Permissões do Claude GitHub App: a action usa três (Contents, Issues e Pull requests, leitura e escrita), mas a instalação concede o conjunto inteiro, que inclui "Workflows: Read and write", "Actions: Read and write", "Repository hooks: Read and write" e "Administration: Read". "When you install the app, you accept its full permission set. GitHub doesn't let you accept a subset." Como Administration é só leitura, o app oficial não edita ruleset; como Workflows é escrita, ele pode editar arquivos de workflow. As duas fontes divergem num detalhe: o `security.md` da action lista Actions e Checks como leitura; a tabela da doc do Claude Code, mais completa, lista ambas como leitura e escrita.
- App próprio, com menos permissões: "create a custom GitHub App with Contents, Issues, and Pull requests instead". Limite: "A custom app covers only the Claude Code GitHub Action. Code Review and web auto-fix still require the official app."
- Quem dispara: "the triggering user must have write access to the repository", e "the Claude Code GitHub Action rejects a bot actor unless you list it in `allowed_bots`". Num repo de um colaborador só, isso quer dizer: só o dono dispara.
- PR: no modo interativo, "Claude does not create pull requests automatically when responding to `@claude` mentions" e "The user must click the link and create the PR themselves" (security.md). No modo de automação (workflow com `prompt`), Claude age sem menção e pode abrir o PR se o prompt mandar e as ferramentas forem liberadas.
- Assinatura: "By default, commits made by Claude are unsigned." Duas saídas: `use_commit_signing: true`, que "uses GitHub's API to create commits, which automatically signs them as verified from the GitHub App", mas "cannot perform complex git operations like rebasing"; ou `ssh_signing_key`, em que os commits ficam "verified and attributed to the GitHub account that owns the signing key" (security.md). Com a regra "Require signed commits" (1.3), uma das duas é obrigatória.
- Credencial do modelo: segredo do repo `ANTHROPIC_API_KEY` (cobrança por token da API) ou `CLAUDE_CODE_OAUTH_TOKEN`, "an OAuth token that authenticates with your Claude subscription, available on Pro, Max, Ultra, Team, and Enterprise plans". Há um terceiro caminho sem segredo de longa duração: "workload identity federation", que troca o token OIDC do workflow por acesso à API.
- Custo: "GitHub Actions minutes" mais "API tokens"; "If you authenticate with an OAuth token, runs use your Claude subscription instead of API billing."

**Sessão em nuvem (Claude Code on the web).** Fonte: [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web).

- Duas formas de conectar o GitHub: o Claude GitHub App, que alcança "Any public repository, and private repositories that the Claude GitHub App is installed on"; ou `/web-setup`, que envia "your local `gh` CLI token to your Claude account" e alcança "Any repository your `gh` token can access". A segunda leva para a nuvem o mesmo token largo de 3.2.
- A credencial não entra na máquina do agente: "your GitHub credentials stay encrypted on Anthropic's servers and never enter a session's VM. GitHub operations from the VM go through the GitHub proxy, which attaches the credential on the server side"; "git credentials and signing keys stay outside the sandbox, and a proxy authenticates on the session's behalf with scoped credentials".
- Fecha o ciclo até o CI verde: o Auto-fix faz Claude receber "new review comments and CI check failures" do PR e reagir. Exige o app oficial: "Auto-fix requires the Claude GitHub App to be installed on your repository." O merge em si fica com o auto-merge do GitHub (2.1). Um aviso da própria doc: "Claude can reply on your behalf, which can trigger those workflows", o que pesa se algum workflow reagir a comentário de PR.
- Custo: incluída nos planos "Pro, Max, Ultra, and Team"; "counts toward your plan's usage limits" e "there's no separate charge for the cloud VM".

<!-- seções seguintes em construção -->
