# Issue tracker: GitHub

Issues e specs deste repo vivem como GitHub Issues. Use a CLI `gh` para todas as operações.

## Convenções

- **Criar uma issue**: `gh issue create --title "..." --body "..."`. Use heredoc para corpos de várias linhas.
- **Ler uma issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **Listar issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`, com os filtros `--label` e `--state` adequados.
- **Tornar uma issue sub-issue de uma pai**: `gh issue create --parent <parent> ...`, ou depois `gh issue edit <parent> --add-sub-issue <child>` (`gh` 2.94+). Em `gh` mais antigo: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (id de banco, como em **Bloqueio** abaixo). Sem sub-issues, ponha `Part of #<parent>` no topo do corpo da filha.
- **Bloqueio**: as **dependências nativas de issue** do GitHub, a representação canônica e visível na interface. Crie a aresta com `gh issue create --blocked-by <n>,<n> ...` ou `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Em `gh` mais antigo: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, em que `<blocker-db-id>` é o **id de banco** numérico do bloqueador (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _não_ o `#número` nem o `node_id`). Onde as dependências não existirem, use uma linha `Blocked by: #<n>, #<n>` no topo do corpo da filha. Um ticket está desbloqueado quando todos os bloqueadores estão fechados.
- **Contar bloqueadores abertos**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (só os abertos; 0 significa pronto para começar). `gh issue view <n> --json blockedBy` lista também os fechados, então filtre: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comentar numa issue**: `gh issue comment <number> --body "..."`
- **Aplicar / remover rótulos**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Fechar**: publique a explicação com `gh issue comment <number> --body "..."` e depois `gh issue close <number>`. Numa issue já fechada, `gh issue close --comment` descarta o comentário e ainda sai com código 0.

O repo é inferido de `git remote -v`; o `gh` faz isso sozinho dentro de um clone.

Abra issues só no repo do próprio usuário. Nunca abra em `mattpocock/skills` (o repo de onde vêm estas skills), a menos que o usuário seja o dono. Num fork, o `gh` pode usar o repo pai como padrão; por isso, antes do primeiro `gh issue create` da sessão, confira o destino com `gh repo view --json nameWithOwner` e confirme com o usuário se não for o repo dele.

## Pull requests como superfície de triagem

**PRs como superfície de pedido: não.** _(Mude para `sim` se este repo tratar PRs externos como pedidos de funcionalidade; o `/triage` lê esta flag.)_

Com `sim`, os PRs passam pelos mesmos rótulos e estados das issues, com os equivalentes de `gh pr`:

- **Ler um PR**: `gh pr view <number>`, depois `gh pr view <number> --comments` (fora de um TTY, `--comments` imprime só os comentários, sem o corpo), e `gh pr diff <number>` para o diff.
- **Listar PRs externos para triagem**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comentar / rotular / fechar**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

O GitHub usa um só espaço de numeração para issues e PRs, então um `#42` solto pode ser qualquer um dos dois: resolva com `gh pr view 42` e recorra a `gh issue view 42`.

## Quando uma skill diz "publicar no issue tracker"

Crie uma GitHub Issue.

## Quando uma skill diz "buscar o ticket relevante"

Leia como em **Ler uma issue**, acima.

## Operações do wayfinding

Usadas pelo `/wayfinder`. O **mapa** é uma única issue, com issues **filhas** como tickets.

- **Mapa**: uma única issue com o rótulo `wayfinder:map`, com o corpo de Notas / Decisões até agora / Névoa. `gh issue create --label wayfinder:map`.
- **Ticket filho**: uma issue ligada ao mapa como sub-issue do GitHub (ver **Tornar uma issue sub-issue de uma pai**). Onde sub-issues não estiverem ativas, adicione a filha a uma lista de tarefas no corpo do mapa e ponha `Part of #<map>` no topo do corpo da filha. Rótulos: `wayfinder:<tipo>` (`research`/`prototype`/`grilling`/`task`). Depois de reivindicado, o ticket é atribuído a quem o conduz.
- **Bloqueio**: ver **Bloqueio** em Convenções.
- **Consulta de fronteira**: liste as filhas abertas do mapa (`gh issue list --state open`, restrito às sub-issues / lista de tarefas do mapa), descarte as que têm bloqueador aberto (ver **Contar bloqueadores abertos**, ou uma issue aberta na linha `Blocked by`) ou responsável; vale a primeira na ordem do mapa.
- **Reivindicar**: `gh issue edit <n> --add-assignee @me`, a primeira escrita da sessão.
- **Resolver**: `gh issue comment <n> --body "<resposta>"`, depois `gh issue close <n>`, depois acrescente um ponteiro de contexto (gist + link) às Decisões até agora do mapa.
