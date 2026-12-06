Estado: concluída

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

## 4. Segredos e cadeia de suprimentos

Fonte de disponibilidade de todo o bloco, salvo indicação: [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features). Fonte das práticas de Actions: [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use). Fonte das configurações de Actions do repo: [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository).

### 4.1 Secret scanning e push protection

- Gratuitos em repo público: secret scanning e push protection são "Available for public repositories by default". Medido: os dois ligados (0).
- Há também a proteção na conta de quem empurra: "Push protection for users is on by default".
- O que fica de fora: padrões customizados e "delegated bypass" fazem parte do GitHub Secret Protection, vendido "For accounts on GitHub Team and GitHub Enterprise Cloud". Conta pessoal não compra (preço em 7).
- A regra de ruleset que bloqueia merge com segredo detectado segue sem fonte conclusiva para conta pessoal (1.2).

### 4.2 Dependabot

- Gratuito em qualquer plano: alerts, security updates e version updates estão entre os recursos "available for you to use, regardless of the GitHub plan you are on". Medido: alerts e security updates desligados (0).
- O que cada um faz: alerts, "View alerts about dependencies that are known to contain security vulnerabilities"; security updates, "pull requests generated automatically to update these dependencies"; version updates, "automatically raise pull requests to keep your dependencies up-to-date".
- Vale para as próprias actions: "Dependabot version updates open pull requests to update actions to the latest version when a new version is released" (Secure use). É o par da fixação por SHA: o SHA congela, o Dependabot propõe o SHA novo.
- Pacote malicioso: "you can view alerts for malicious dependencies in your repository".
- O Dependabot pode entrar na bypass list de um ruleset (1.4). Como os PRs dele passam pelo CI e pelo auto-merge sem humano, e com que token e segredos os workflows disparados por ele rodam, não foi conferido: sem fonte primária nesta pesquisa.

### 4.3 Dependency review e code scanning (CodeQL)

- Dependency review, code scanning com CodeQL e Copilot Autofix: os três "Available for public repositories by default"; em repo privado dependem do produto pago GitHub Code Security. Medido: default setup do code scanning não configurado (0).
- O resultado do code scanning pode virar bloqueio de merge pela regra `code_scanning` do ruleset (1.2).
- A lista de linguagens cobertas pelo default setup (Python, TypeScript, arquivos de workflow) não foi conferida: sem fonte primária nesta pesquisa.

### 4.4 Actions: fixação por SHA e lista de actions permitidas

- A prática: "Pin references to actions to a commit SHA in your workflow files." O motivo: para forjar um SHA seria preciso "generate a SHA-1 collision for a valid Git object payload", enquanto "a tag can be moved or deleted if a bad actor gains access to the repository storing the action" (Secure use).
- Dá para exigir, na configuração do repo: a opção "Require actions to be pinned to a full-length commit SHA" faz com que "all actions must be pinned to a full-length commit SHA to be used"; workflows reutilizáveis seguem aceitando tag (Managing Actions settings). Medido: desligada (`sha_pinning_required: false`).
- Lista de permitidas: "Allow *OWNER*, and select non-*OWNER*, actions and reusable workflows", com as opções "Allow actions created by GitHub", "Allow actions by Marketplace verified creators" e "Allow or block specified actions and reusable workflows"; "Use the `!` prefix to block patterns" (mesma página). Sem restrição de plano na página. Medido: hoje todas são permitidas.
- A página de segurança cita ainda lockfiles de actions: "This is the strongest protection available, and supersedes SHA pinning for repositories that adopt it" (Secure use). Disponibilidade e formato não foram apurados.

### 4.5 Actions: permissões do `GITHUB_TOKEN`, forks e gatilhos privilegiados

- Padrão mínimo: "It's good security practice to set the default permission for the `GITHUB_TOKEN` to read access only for repository contents" (Secure use). Em repo pessoal novo o padrão já é esse: "`GITHUB_TOKEN` only has read access for the `contents` and `packages` scopes" (Managing Actions settings). Medido: leitura (0). Cada workflow pede o que precisa a mais.
- "Allow GitHub Actions to create and approve pull requests" controla "whether `GITHUB_TOKEN` can create and approve pull requests"; em repo pessoal, por padrão, "workflows are not allowed to create or approve pull requests" (mesma página). Medido: desligado. Enquanto estiver desligado, um workflow não consegue aprovar PR, o que importa no dia em que aprovação for exigida (6).
- Workflows vindos de fork: três níveis, "Require approval for first-time contributors who are new to GitHub", "Require approval for first-time contributors" e "Require approval for all external contributors"; o padrão é o do meio (mesma página; medido em 0).
- O que a aprovação de fork não cobre: workflows com `pull_request_target` "will always run, regardless of approval settings" (mesma página). E eles são privilegiados: "may have repository write access and access to referenced secrets"; por isso "must not explicitly check out untrusted code" (Secure use).
- Entrada de terceiro em script: valor de contexto (o exemplo da página é `github.event.pull_request.title`) não entra direto em `run:`; a mitigação é "set the value of the expression to an intermediate environment variable" (Secure use).
- Runner na própria VPS: "self-hosted runners should almost never be used for public repositories", porque quem abre um PR de fork pode executar código nele (Secure use). Pesa aqui porque a VPS do Coolify já existe e seria o lugar óbvio para um runner.
- Nuvem sem segredo de longa duração: OpenID Connect "will let you stop storing these credentials as long-lived secrets" (Secure use).

### 4.6 Proteger workflows e arquivos de configuração contra edição por agente

O problema, nas palavras da doc da action do Claude: "A pull request can also change what a workflow does and what it is called" ([security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)). Se o CI é o portão e o PR pode reescrever o CI, o portão é do tamanho da proteção desses arquivos. A regra feita para isso, "Restrict file paths", não existe neste repo, e "Require workflows to pass" é só Enterprise (1.1). O que existe:

| Mecanismo | O que trava | Efeito na autonomia | Fonte |
| --- | --- | --- | --- |
| Credencial sem permissão de workflow | Só `.github/workflows/`. O escopo clássico `workflow` "Grants the ability to add and update GitHub Actions workflow files"; sem ele o push desses arquivos é recusado, salvo se "the same file (with both the same path and contents) exists on another branch in the same repository". No token fino e no GitHub App o equivalente é a permissão `workflows`. | Nenhum para código comum; o agente deixa de alterar a esteira, que passa a ser mudada pelo dono. | [Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps); 3.3 |
| `CODEOWNERS` com "Require review from Code Owners" | Qualquer caminho listado. A doc recomenda: "define a CODEOWNERS file in the `.github` directory of the repository and define the repository owner as the owner", com o exemplo `/.github/ @owner_username` para a pasta inteira; mudanças nesses arquivos "will first require approval from a designated reviewer". | Só os PRs que tocam os caminhos listados esperam o dono; os demais seguem sozinhos. Depende de o PR não ser de autoria do dono (ver 6.2). | [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners); Secure use |
| Fonte esperada do check ("expected source") | Não trava arquivo: impede que um token com escrita publique um status verde falso com o nome do check. | Nenhum. | 1.2 |
| Environment com regras de proteção | Não trava arquivo: guarda o segredo. Mesmo com o workflow reescrito, o job só lê o segredo se cumprir as regras do environment (4.7). | Depende da regra escolhida (4.7). | [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) |
| Arquivos de instrução do agente em Actions | A action "restores a fixed list of Claude configuration paths from the PR base branch before starting Claude: `.claude/`, `.mcp.json`, `.claude.json`, `.gitmodules`, `.ripgreprc`, `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, and `.husky/`". Um PR não muda as instruções da execução que o analisa. | Nenhum. Vale só dentro da action; não cobre a sessão local. | security.md |

Como dar à sessão local uma credencial diferente da do dono sem trocar o login dele: o `gh` lê `GH_TOKEN`, "an authentication token that will be used when a command targets either `github.com` or a subdomain of `ghe.com`", que "takes precedence over previously stored credentials" (`gh help environment`, [manual](https://cli.github.com/manual/gh_help_environment)). **Hipótese** a testar: o `git push` da sessão usa o mesmo token quando o `gh` é o credential helper do git.

O que nenhum mecanismo desta lista cobre: arquivos fora de `.github/` que também mudam o que roda (Dockerfile, lockfile de dependências, scripts chamados pelo CI) só ficam protegidos se entrarem no `CODEOWNERS`, e aí cada mudança neles espera o dono.

### 4.7 Onde mora o token do Coolify

Dois fatos vêm da [pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md) (seções 1.4 e 5.2), e não são reabertos aqui: o Auto deploy do GitHub App do Coolify "reage ao push, não ao resultado do CI"; e um token `write` da API do Coolify dá "acesso root a todo servidor que roda um recurso dentro do seu escopo".

Consequência do primeiro: se o deploy for pelo GitHub App do Coolify, o que protege a produção é o ruleset. Sem a regra de checks obrigatórios (1.2), todo merge vira deploy, com CI vermelho ou sem CI. E quem consegue furar ou apagar o ruleset (1.4) consegue publicar código não verificado.

Consequência do segundo: o lugar do token decide quem alcança a VPS.

| Onde fica | Quem alcança | Fonte |
| --- | --- | --- |
| Em lugar nenhum do GitHub (deploy pelo GitHub App do Coolify, disparado por push) | Ninguém pelo GitHub. O repo não guarda credencial do Coolify. | Pesquisa de deploy, 1.4 |
| Segredo do repo | "Any user with write access to your repository has read access to all secrets configured in your repository". Vale para qualquer credencial de agente com escrita: basta um workflow num branch. Runs de PR de fork não recebem segredos. | Secure use; [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions) |
| Segredo de environment, restrito a branch | "Secrets stored in an environment are only available to workflow jobs that reference the environment"; com "Selected branches and tags", "Only branches and tags that match your specified name patterns can deploy to the environment". Restrito à `main`, só código já mesclado (logo, já aprovado pelo CI) chega ao token, sem clique humano. | Deployments and environments |
| Segredo de environment com revisor obrigatório | "a job cannot access environment secrets until one of the required reviewers approves it". Gratuito em repo público. Cada deploy espera o dono. Atenção: "By default, administrators can bypass the protection rules", e isso pode ser desligado. | Deployments and environments |
| Fora do GitHub, na máquina do dono (API ou MCP do Coolify usados pela sessão local) | Toda sessão de agente na máquina. | Pesquisa de deploy, 5.2 |

Environments, com segredos, revisores e restrição de branch, estão disponíveis em repo público no plano Free: "required reviewers are only available for public repositories", "environment secrets are only available in public repositories" e "Deployment branches and tags are available for all public repositories" (Deployments and environments).

## 5. Riscos próprios de agente

### 5.1 O risco neste repo

- Definição: "Prompt injection is a technique where an attacker attempts to override or manipulate an AI assistant's instructions by inserting malicious text" ([Claude Code, Security](https://code.claude.com/docs/en/security)).
- A porta de entrada: o repo é público e sem limite de interação (medido em 0), então qualquer conta do GitHub abre issue, comenta e abre PR. E os tickets que os agentes leem como instrução de trabalho são issues deste mesmo repo (`CLAUDE.md` do projeto).
- Como o texto chega escondido: "External contributors may include hidden instructions through HTML comments, invisible characters, hidden attributes, or other techniques" ([claude-code-action, security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)).
- O que o agente tem na mão se for desviado: hoje, o token do dono, com alcance a todos os repos dele e poder de administrar este (3.2); amanhã, talvez um token do Coolify que equivale a root na VPS (4.7).
- Não há defesa completa: "no system is completely immune to all attacks" (Claude Code, Security). O modo automático de permissões, em que "A separate classifier model reviews actions instead of you and blocks the ones it judges unsafe" (mesma página), é descrito pela doc da action como "a review, not a boundary" (security.md).
- A referência de segurança do GitHub Actions não trata de agentes de IA nem de injeção de prompt (conferido na [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)). As defesas abaixo vêm da doc da Anthropic e de mecanismos gerais do GitHub.

### 5.2 Defesas conhecidas

| Camada | Defesa | Fonte |
| --- | --- | --- |
| Quem dispara o agente em Actions | Por padrão, só quem tem escrita: "The action can only be triggered by users with write access to the repository"; bots ficam de fora. Abrir exceção com `allowed_non_write_users` "is a significant security risk", e `allowed_bots: '*'` num repo público deixa "GitHub Apps created by anyone" invocarem a action "with a prompt it controls". | security.md |
| O que o agente lê | A action remove comentários HTML, caracteres invisíveis, alt text de imagem, atributos ocultos e entidades HTML, "but new bypass techniques may emerge". Em repo público, `include_comments_by_actor` limita "which users' comments are passed to Claude". Recomendação: "reviewing the raw content of all input coming from external contributors before allowing Claude to process it". | security.md |
| PR de fork | "By default, the action skips pull requests from forks"; ela também "denies commands that commonly run repository code (package managers, test runners, interpreters and shells)". Do lado do GitHub: aprovação para rodar workflows de fork e segredos fora dos runs de fork (4.5, 4.7). | security.md |
| Quem pode escrever no repo | Limite de interação: "restricts certain users from commenting, opening issues, creating pull requests". Três níveis: contas com menos de 24 horas, quem nunca contribuiu na branch padrão, e quem não tem escrita ("Limit to repository collaborators"). É temporário: "24 hours, 3 days, 1 week, 1 month, or 6 months", e depois "users can resume normal activity". A página cita ainda um teto de PRs abertos ao mesmo tempo por quem não tem escrita. | [Limiting interactions in your repository](https://docs.github.com/en/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository) |
| Rótulo como filtro de ticket | Gerir rótulos é ação de colaborador ("Manage labels for issues and pull requests in the repository"). Um rótulo como o `ready-for-agent`, que o projeto já usa, marca o que o dono liberou. Não cobre comentários de terceiros dentro de um ticket liberado. | [Permission levels for a personal account repository](https://docs.github.com/en/account-and-profile/reference/permission-levels-for-a-personal-account-repository) |
| O que um agente desviado consegue fazer | Credencial sem "Administration" e sem `workflows` (3.3, 3.4), ruleset com bypass list vazia (1.4) e segredo de deploy fora do alcance de branches (4.7). É a camada que continua valendo quando as outras falham. | 1, 3, 4 |
| Token | "Do not use a personal access token — a static token does not rotate between runs and could be partially or fully recovered over time via prompt injection" (dito para workflows que aceitam usuários sem escrita). | security.md |
| Sessão local | "Sandbox Bash commands with filesystem and network isolation"; regras `permissions.deny`; e as práticas "Avoid piping untrusted content directly to Claude", "Verify proposed changes to critical files" e "Use virtual machines (VMs) to run scripts and make tool calls". Atenção: uma sessão `-p` não mostra o diálogo de confiança da pasta. | Claude Code, Security |
| Sessão em nuvem | Credencial fora da máquina e rede limitada por padrão (3.5). O proxy "rejects branch deletions and pushes of anything other than a branch", e o resto fica com o ruleset: "GitHub decides which branches a session can update by applying your repository's branch protection rules and rulesets to the GitHub access you connected. A rule that access can bypass doesn't block a session's push". | Claude Code, Security |
| Automação disparada por comentário | Com Auto-fix, "Claude can reply on your behalf, which can trigger those workflows"; a doc sugere desligar o Auto-fix onde "a PR comment can deploy infrastructure". | [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) |

## 6. Saída: o que muda quando o projeto ganhar público

Fonte das regras de revisão: [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets). Fonte dos papéis em repo pessoal: [Permission levels for a personal account repository](https://docs.github.com/en/account-and-profile/reference/permission-levels-for-a-personal-account-repository).

### 6.1 A mudança em si

É um número na regra de PR que já existiria: `required_approving_review_count` passa de 0 para 1 ou mais (1.2). Quem pode aprovar: "people with write permissions in the repository or from a designated code owner". Ajustes que acompanham:

- "Dismiss stale pull request approvals when new commits are pushed": commit novo derruba a aprovação antiga.
- "Require approval of the most recent reviewable push": exige "an approval from someone other than the last person to push to a branch".
- "Require review from Code Owners": "any pull request that modifies content with a code owner must be approved by that code owner".
- "Require conversation resolution before merging": todo comentário resolvido antes do merge.

### 6.2 O que trava num repo de uma pessoa só

- Repo pessoal tem dois níveis, "the repository owner and collaborators", e "a single owner who has full control". Um colaborador pode "Create, merge, and close pull requests", "Submit a review on a pull request that affects the mergeability of the pull request" e "Act as a code owner"; não existe colaborador só de leitura ("Collaborators can't have read-only access").
- Se o agente continuar abrindo PR com a identidade do dono, o dono é o autor de tudo, e quem aprova precisa ser outra pessoa com escrita. Que o autor não aprova o próprio PR é comportamento conhecido do GitHub, mas não está nas duas páginas consultadas: sem fonte primária nesta pesquisa.
- Por isso a identidade separada (3.4) é o que prepara a saída: com o agente como GitHub App, o autor do PR é o app e o dono fica livre para aprovar. A doc tem um precedente: "Copilot opens a pull request under its own app identity instead of on behalf of a person", e para esses PRs "the ruleset requires one more approval than the number you configured" (public preview). Para outros apps a página não diz nada.
- Para que um workflow não aprove no lugar de gente, "Allow GitHub Actions to create and approve pull requests" precisa continuar desligado (4.5).

### 6.3 Caminho intermediário

Exigir o dono só nos caminhos sensíveis, por `CODEOWNERS` (4.6), e deixar o resto sem aprovação. Dá para ligar antes de o projeto ter público e alargar a lista de caminhos depois.

### 6.4 O que só uma organização dá

- A própria doc aponta o caminho: "If you require more granular access to a repository owned by your personal account, consider transferring the repository to an organization."
- Com a transferência vêm merge queue em repo público (2.2), times ("Team access controls for managing groups", [GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans)) e a regra "Required reviewers", que exige "review or approval from specific teams when a pull request changes certain files or directories" e "is not available on user-owned repositories as they do not contain teams".
- Não vem: push ruleset (travar caminho de arquivo), que continua restrito a repo privado ou interno no plano Team (1.1).

### 6.5 O que muda fora da regra de PR

- Workflows de fork: subir de "first-time contributors" para "Require approval for all external contributors" (4.5).
- Segredo de deploy: revisor obrigatório no environment de produção, com "Prevent self-reviews" ("users who initiate a deployment cannot approve the deployment job") ([Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)).
- Entrada de terceiros lida por agente: as defesas de 5.2 deixam de ser precaução e passam a ser o caso comum.

## 7. Custos

| Item | Preço | O que acrescenta aqui | Fonte |
| --- | --- | --- | --- |
| GitHub Free, conta pessoal, repo público | US$ 0 | Rulesets de branch, auto-merge, environments com revisor e segredo, secret scanning, push protection, Dependabot, code scanning. Actions: "free for standard GitHub-hosted runners in public repositories". | 1 a 4; [GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) |
| GitHub Free para organização | US$ 0 | Merge queue em repo público, times, "Required reviewers". | [Pricing](https://github.com/pricing); 2.2; 6.4 |
| GitHub Pro | não consta nas páginas consultadas | Nada para repo público: o que ele acrescenta é "in private repositories". | GitHub's plans |
| GitHub Team | US$ 4 por usuário por mês | Push rulesets, mas só em repo privado ou interno (1.1); direito de comprar Secret Protection e Code Security. | Pricing |
| GitHub Enterprise | US$ 21 por usuário por mês | As três regras que só existem na doc do Enterprise Cloud, entre elas "Require workflows to pass", e o modo "Evaluate" (1.1). | Pricing; 1.1 |
| GitHub Secret Protection e Code Security | a página mostra "See pricing", sem valor | Padrões customizados e delegated bypass; só para contas Team ou Enterprise. Em repo público o essencial já é gratuito (4.1, 4.3). | Pricing; 4.1 |
| GitHub App próprio | sem preço nas páginas consultadas | Identidade separada (3.4). | Sem fonte |
| Claude Code GitHub Actions | minutos de Actions (US$ 0 em repo público) mais tokens da API, ou a assinatura do Claude no lugar da API | Agente dentro do Actions (3.5). | [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions) |
| Claude Code em nuvem | incluído nos planos Pro, Max, Ultra e Team, sem cobrança separada pela VM; consome o limite do plano. Preço dos planos não conferido. | Sessão que segue sem a máquina do dono, e Auto-fix (3.5). | [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) |
| Copilot (Agent Merge) | preço não consta na página consultada | Conserta bloqueios do PR (2.4). | Pricing |

## 8. Resposta, item por item

- **Rulesets.** Tudo o que o ticket lista vale num repo público de conta pessoal, sem custo: PR obrigatório com zero aprovações, checks obrigatórios com fonte esperada, histórico linear, só squash, commits assinados, bloqueio de force push e de exclusão (1.2). Não valem: travar caminhos de arquivo, merge queue, "Require workflows to pass" e o modo "Evaluate" (1.1). Commits assinados exigem assinatura também no branch de origem (1.3). A bypass list começa vazia, mas quem é admin apaga a regra, e o token de hoje é de admin (1.4).
- **Merge sem humano.** Auto-merge é gratuito, está desligado e só passa a existir quando houver check obrigatório; o fluxo vira `gh pr merge --auto --squash` (2.1, 2.3). Merge queue exige organização (2.2). Agente dentro do Actions precisa de token de app ou PAT, porque PR aberto com `GITHUB_TOKEN` deixa o CI esperando aprovação (2.4). Em nuvem, o Auto-fix leva o PR até o verde e o auto-merge fecha (3.5).
- **Identidade.** Conta do dono: autonomia total e alcance total, inclusive para desfazer as regras (3.2). Token de escopo fino: mesma autoria, alcance reduzido a este repo e sem administração (3.3). GitHub App: identidade própria, token de 1 hora, e é o que permite ao dono aprovar PR de agente no futuro (3.4, 6.2). O Claude GitHub App oficial vem com escrita em workflows e leitura em administração (3.5).
- **Segredos e cadeia de suprimentos.** Secret scanning e push protection já estão ligados; Dependabot e CodeQL são gratuitos e estão desligados (4.1 a 4.3). Fixação por SHA pode ser exigida por configuração do repo, e está desligada (4.4). O `GITHUB_TOKEN` já nasce em leitura (4.5). Não há regra que trave arquivos de workflow neste repo; o que existe é credencial sem permissão de workflow, `CODEOWNERS` e environment (4.6). Segredo de repo é legível por qualquer credencial com escrita; segredo de environment restrito à `main` não é (4.7).
- **Riscos de agente.** Issue, comentário e PR de qualquer conta chegam ao agente, e os tickets do projeto são issues do próprio repo (5.1). As defesas reduzem, não eliminam; a que continua de pé quando as outras falham é limitar o que a credencial do agente alcança (5.2).
- **Saída.** Subir as aprovações de 0 para 1 na mesma regra, com os ajustes de 6.1. Num repo de uma pessoa só isso depende de o agente ter identidade separada (6.2). `CODEOWNERS` dá um meio-termo (6.3); organização dá merge queue e revisão por time (6.4).

## 9. Sugestão

Uma só, para o ticket de decisão: tratar a credencial do agente como a fronteira, e o ruleset como o que essa fronteira protege.

1. Um ruleset ativo na `main`, com bypass list vazia: PR obrigatório com zero aprovações, só squash, histórico linear, commits assinados, bloqueio de force push e de exclusão; e, quando a esteira existir, checks obrigatórios com o GitHub Actions como fonte esperada. Auto-merge ligado.
2. Agentes deixam de usar o token do dono e passam a usar uma credencial restrita a este repo, sem "Administration" e sem `workflows`. O token de escopo fino resolve já; o GitHub App é o passo que prepara a saída.
3. Deploy pelo GitHub App do Coolify, sem token do Coolify no GitHub. Se um token for preciso, em environment restrito à `main`.
4. Ligar Dependabot e CodeQL, e exigir actions fixadas por SHA.

Impacto: os agentes seguem abrindo PR e mesclando sozinhos. O que deixa de ser autônomo é mudar a esteira e as regras, que voltam para o dono. É a única perda, e é ela que faz o CI valer como portão.

## 10. Requisito confirmado, hipótese e decisão pendente

**Requisito confirmado**

- Agentes entregam sem revisão humana de PR; a esteira de CI é o portão (mapa #2).
- Repo público, de conta pessoal; hospedagem no Coolify (mapa #2; medido em 0).

**Hipótese (testar antes de depender)**

- Merge efetuado sob `GITHUB_TOKEN` não dispara workflow de `push` na `main` (2.4). O webhook do GitHub App do Coolify não é workflow, e a regra da doc fala de workflow runs; não há frase sobre webhooks de apps.
- O `git push` da sessão local usa o `GH_TOKEN` quando o `gh` é o credential helper (4.6).
- Commit assinado localmente pela chave SSH do dono continua verificado quando o push é feito com outra credencial (1.3, 3.4).
- Uma sessão local consegue operar com token de instalação de um GitHub App emitido na máquina (3.4). É composição de fatos, não um fluxo documentado pelo Claude Code.
- O autor não aprova o próprio PR (6.2).

**Decisão pendente (ticket #25)**

- Identidade do agente: token do dono, token de escopo fino ou GitHub App.
- Se agente pode alterar workflows e, se não, por qual mecanismo de 4.6.
- Modo estrito dos checks (2.2), com o custo de CI que ele traz.
- Gatilho do deploy e lugar do token do Coolify (4.7), em conjunto com a decisão de deploy.
- Defesa para tickets e comentários de terceiros (5.2).
- Transferir ou não o repo para uma organização (6.4), e quando ligar aprovação humana (6.1).

## 11. Sem fonte

Itens sem fonte primária nesta pesquisa:

- Regra "Require secret scanning alerts are resolved" em conta pessoal: a página restringe a Team e Enterprise, sem frase conclusiva (1.2).
- Efeito de um merge sob `GITHUB_TOKEN` sobre workflows de `push` e sobre o webhook do Coolify (2.4).
- Se o autor pode aprovar o próprio PR: não consta nas páginas de rulesets nem de code owners (6.2).
- Registro de GitHub App em conta pessoal e custo de um app próprio: a página consultada fala de instalação, não de registro nem de preço (3.4).
- Workflows disparados pelo Dependabot (token, segredos) e auto-merge dos PRs dele (4.2).
- Linguagens do default setup do CodeQL (4.3).
- Disponibilidade e formato dos lockfiles de actions (4.4).
- Preços de GitHub Pro, Secret Protection, Code Security, Copilot e dos planos do Claude (7).
- Orientação do GitHub sobre injeção de prompt em agentes: a referência de segurança do Actions não trata do tema (5.1).
- Private vulnerability reporting: medido como desligado; disponibilidade não conferida.
- Níveis de rede das sessões em nuvem: só o padrão ("Limited") foi lido; o detalhe da página de ambientes não foi conferido (3.5).
