Estado: concluída

# GitHub para o Pilar Software

Pesquisa do ticket [#5](https://github.com/ThiagoPanini/lowprofile/issues/5) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

**Pergunta:** o que a API do GitHub entrega para o Pilar Software de uma pessoa conectada?

## Resposta curta

- **Dados.** Tudo o que o ticket lista existe na API. O calendário de contribuições, os totais por tipo e os itens fixados só vêm de GraphQL. A linha do tempo de eventos só vem de REST. O resto vem das duas, e o GraphQL traz o Pilar inteiro numa chamada de 1 ponto.
- **Público e privado.** Atividade privada aparece de dois jeitos: como contagem anônima por dia no calendário, se a pessoa ligou "Private contributions" no GitHub, ou com detalhe, se o app tiver leitura dos repositórios privados. Em OAuth App, essa leitura só existe junto com escrita (escopo `repo`).
- **Modelo de acesso.** O GitHub recomenda GitHub App. Um token sem escopo de OAuth App, ou um user access token de GitHub App sem instalação, já lê tudo o que é público. O limite é de 5.000 requisições por hora em REST e 5.000 pontos por hora em GraphQL, por pessoa e compartilhado com os outros apps dela.
- **Regras de uso.** Os termos proíbem spam, venda de dado pessoal e compartilhar tokens para furar limite. Nos trechos lidos não há prazo de guarda nem regra de exibição.
- **Data que pesa.** App registrado a partir de 5 de janeiro de 2027 só terá tokens de usuário que expiram em oito horas, com refresh token.

**Como ler as fontes.** Três fontes primárias sustentam o texto:

- **Documentação oficial.** Ela é gerada do repositório público [`github/docs`](https://github.com/github/docs). As citações foram conferidas no texto-fonte desse repositório (último commit da `main` em 04/12/2026, `6507841`) e levam o link da página publicada.
- **Schema de GraphQL em produção.** Campos e descrições vieram de introspecção (`gh api graphql`, 06/12/2026) e levam o link da [referência de objetos](https://docs.github.com/en/graphql/reference/objects).
- **Descrição OpenAPI do REST.** Arquivo `api.github.com.json` do repositório oficial [`github/rest-api-description`](https://github.com/github/rest-api-description) (versão 1.1.4, 845 caminhos, baixado em 06/12/2026). As descrições de endpoint citadas são as desse arquivo, que é o que a referência de REST publica.

Onde o texto diz "verificado ao vivo", houve uma chamada real de leitura com o `gh` autenticado; o que voltou está no bloco 5, sem dado privado. No texto, "perfil do GitHub" é a página da pessoa no GitHub; "Perfil", com maiúscula, é o do lowprofile.

## 1. Dados: o que vem de REST e o que só vem de GraphQL

| Dado | GraphQL | REST | Observação |
| --- | --- | --- | --- |
| Calendário de contribuições | `User.contributionsCollection(from, to, organizationID).contributionCalendar` | **Não existe** | Só GraphQL |
| Totais de contribuição por tipo | `totalCommitContributions`, `totalIssueContributions`, `totalPullRequestContributions`, `totalPullRequestReviewContributions`, `totalRepositoryContributions` | Não existe | Só GraphQL |
| Commits | `commitContributionsByRepository` (contagem por repositório e por dia) | `GET /repos/{owner}/{repo}/commits?author=`, `GET /search/commits` | Lista de commits individuais é mais direta em REST |
| Pull requests | `User.pullRequests`, `contributionsCollection.pullRequestContributions` | `GET /search/issues` com `is:pull-request author:` | |
| Issues | `User.issues`, `contributionsCollection.issueContributions` | `GET /search/issues` com `is:issue author:` | `GET /user/issues` lista as issues *atribuídas* à pessoa, não as abertas por ela |
| Revisões de PR | `contributionsCollection.pullRequestReviewContributions` | Só por repositório e PR | |
| Repositórios | `User.repositories`, `repositoriesContributedTo`, `topRepositories` | `GET /users/{username}/repos` (públicos), `GET /user/repos` (inclui privados) | |
| Itens fixados (pinned) | `User.pinnedItems`, `User.itemShowcase` | **Não existe** | Só GraphQL |
| Linguagens | `Repository.languages` (bytes por linguagem, cor), `primaryLanguage` | `GET /repos/{owner}/{repo}/languages`; campo `language` no repositório | Por repositório nas duas; não há agregado por pessoa |
| Estrelas recebidas | `Repository.stargazerCount` | `stargazers_count` no repositório | A soma é feita por quem consome |
| Estrelas dadas | `User.starredRepositories` | `GET /users/{username}/starred` | |
| Organizações | `User.organizations` | `GET /users/{username}/orgs` (só públicas), `GET /user/orgs` | |
| Dados básicos do perfil | `User.name`, `bio`, `company`, `location`, `websiteUrl`, `avatarUrl`, `pronouns`, `socialAccounts`, `status`, `followers`, `following`, `createdAt` | `GET /users/{username}`, `GET /user`, `GET /users/{username}/social_accounts` | |
| Linha do tempo de eventos | Não há equivalente | `GET /users/{username}/events`, `/events/public` | Só REST |
| Conquistas (achievements) | Não há campo em `User` | Não existe | Fora das duas APIs |

### 1.1 Contribuições e calendário (só GraphQL)

- O calendário vem de `ContributionCalendar`: `totalContributions`, `colors` (lista de hex), `isHalloween`, `months[] { name, year, firstDay, totalWeeks }` e `weeks[] { firstDay, contributionDays[] }`. Cada `ContributionCalendarDay` traz `date`, `weekday`, `contributionCount`, `contributionLevel` e `color`. `contributionLevel` é um enum de cinco níveis: `NONE`, `FIRST_QUARTILE`, `SECOND_QUARTILE`, `THIRD_QUARTILE`, `FOURTH_QUARTILE`. Fonte: introspecção; referência em [ContributionCalendar](https://docs.github.com/en/graphql/reference/objects#contributioncalendar) e [ContributionCalendarDay](https://docs.github.com/en/graphql/reference/objects#contributioncalendarday).
- `contributionsCollection` aceita `from`, `to` e `organizationID`. O intervalo não pode passar de um ano: a API responde `The total time spanned by 'from' and 'to' must not exceed 1 year` (verificado ao vivo). Sem argumentos, devolve o último ano até hoje (53 semanas e 365 dias na chamada de teste).
- `contributionYears` lista os anos com contribuição, do mais recente ao mais antigo. Anos antigos são consultáveis, e vários anos cabem na mesma chamada com aliases: três anos mais os dados de repositório custaram 1 ponto (verificado ao vivo).
- O que conta como contribuição: criar repositório e criar fork contam sempre; abrir issue, propor PR, enviar revisão de PR, abrir ou responder discussion e fazer commit contam sob critérios. Commit só conta se o e-mail está associado à conta, se foi feito em repositório que não é fork e no branch padrão ou `gh-pages`. Fonte: [Profile contributions reference](https://docs.github.com/en/account-and-profile/reference/profile-contributions-reference#what-counts-as-a-contribution).
- A documentação diz que as contribuições são carimbadas em UTC, não no fuso da pessoa ([Contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile#about-your-contribution-graph)).
- `commitContributionsByRepository(maxRepositories)` agrega commits por repositório, e cada contribuição dentro dele "representa um dia". Não é uma lista de commits com mensagem e SHA. Fonte: introspecção; [CommitContributionsByRepository](https://docs.github.com/en/graphql/reference/objects#commitcontributionsbyrepository).
- No REST não há caminho de contribuições por pessoa. Na descrição OpenAPI, os únicos caminhos de dados com "contribut" são `/repos/{owner}/{repo}/contributors` e `/repos/{owner}/{repo}/stats/contributors`, ambos por repositório ([`github/rest-api-description`](https://github.com/github/rest-api-description)).

### 1.2 Commits, PRs e issues

- `GET /repos/{owner}/{repo}/commits` aceita os filtros `author`, `committer`, `since` e `until` ([List commits](https://docs.github.com/rest/commits/commits#list-commits)). É uma chamada por repositório.
- `GET /search/commits` busca commits "no branch padrão" e devolve até 100 resultados por página ([Search commits](https://docs.github.com/rest/search/search#search-commits)).
- `GET /search/issues` cobre issues e PRs. Com user access token de GitHub App, a consulta precisa do qualificador `is:issue` ou `is:pull-request`; sem ele a resposta é `422` ([Search issues and pull requests](https://docs.github.com/rest/search/search#search-issues-and-pull-requests)).
- A busca tem limite próprio: 30 requisições por minuto autenticado, 10 sem autenticação, e no máximo 1.000 resultados por busca ([Search, "Rate limit"](https://docs.github.com/en/rest/search/search#rate-limit)). Verificado ao vivo: `search.limit` igual a 30.
- `GET /repos/{owner}/{repo}/stats/contributors` devolve, por pessoa, o total de commits e uma série semanal de adições, remoções e commits. Em repositórios com 10.000 commits ou mais, adições e remoções voltam zeradas ([Get all contributor commit activity](https://docs.github.com/rest/metrics/statistics#get-all-contributor-commit-activity)).
- Em GraphQL, `User.pullRequests` e `User.issues` são conexões paginadas com filtro de estado e ordenação. `contributionsCollection` traz as mesmas coisas recortadas pela janela de tempo, mais `popularPullRequestContribution` e `popularIssueContribution` (o item com mais comentários no período). Fonte: introspecção; [User](https://docs.github.com/en/graphql/reference/objects#user) e [ContributionsCollection](https://docs.github.com/en/graphql/reference/objects#contributionscollection).

### 1.3 Repositórios, linguagens e estrelas

- `GET /users/{username}/repos` lista só repositórios públicos ([fonte](https://docs.github.com/rest/repos/repos#list-repositories-for-a-user)). `GET /user/repos` lista os repositórios a que a pessoa autenticada tem permissão explícita: os dela, os em que é colaboradora e os que alcança por organização ([fonte](https://docs.github.com/rest/repos/repos#list-repositories-for-the-authenticated-user)).
- Em GraphQL, `User.repositories` filtra por `privacy`, `visibility`, `ownerAffiliations`, `isFork`, `isArchived` e ordena. `repositoriesContributedTo` lista repositórios em que a pessoa "contribuiu recentemente", com filtro por tipo de contribuição. `topRepositories` ordena por ranking de contribuição. Fonte: introspecção; [User](https://docs.github.com/en/graphql/reference/objects#user).
- Linguagens são por repositório nas duas APIs. `GET /repos/{owner}/{repo}/languages` devolve bytes de código por linguagem ([fonte](https://docs.github.com/rest/repos/repos#list-repository-languages)). Em GraphQL, `Repository.languages` devolve `edges { size, node { name, color } }` e `totalSize`, e `primaryLanguage` dá a principal. O GraphQL traz as linguagens de até 100 repositórios numa chamada; no REST é uma chamada por repositório. O tipo `User` não tem campo de linguagens: o "top linguagens" de uma pessoa é uma soma feita por quem consome. Fonte: introspecção; [Repository](https://docs.github.com/en/graphql/reference/objects#repository).
- Estrelas recebidas: `Repository.stargazerCount`, por repositório. Estrelas dadas: `User.starredRepositories` ou `GET /users/{username}/starred`, que com o media type `application/vnd.github.star+json` inclui a data de cada estrela ([fonte](https://docs.github.com/rest/activity/starring#list-repositories-starred-by-a-user)).
- Itens fixados: `User.pinnedItems` ("repositórios e gists que a pessoa fixou no perfil") e `User.itemShowcase` (a seleção fixada ou, na falta dela, a escolhida por popularidade). A documentação do perfil do GitHub fala em até seis itens ([Contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile#pinned)). Na descrição OpenAPI não há caminho de REST para itens fixados.

### 1.4 Organizações

- `GET /users/{username}/orgs` lista só as participações **públicas**, "independentemente da autenticação" ([fonte](https://docs.github.com/rest/orgs/orgs#list-organizations-for-a-user)).
- `GET /user/orgs` exige ao menos o escopo `user` ou `read:org` em token de OAuth App; sem ele a resposta é `403`. Com token fine-grained a resposta é `200` com lista vazia ([fonte](https://docs.github.com/rest/orgs/orgs#list-organizations-for-the-authenticated-user)).
- Em GraphQL, `User.organizations` é "a lista de organizações a que a pessoa pertence" (introspecção).

### 1.5 Eventos (só REST)

- `GET /users/{username}/events` mostra eventos privados quando a chamada é autenticada como a própria pessoa; caso contrário, só os públicos. `GET /users/{username}/events/public` mostra só os públicos ([fonte](https://docs.github.com/rest/activity/events#list-events-for-the-authenticated-user)).
- A linha do tempo tem no máximo 300 eventos e só inclui os dos últimos 30 dias ([Events](https://docs.github.com/en/rest/activity/events)).
- A própria descrição avisa: "This API is not built to serve real-time use cases. Depending on the time of day, event latency can be anywhere from 30s to 6h."

## 2. Público e privado

**O que o GitHub mostra por padrão.** O gráfico de contribuições e as conquistas mostram só atividade de repositórios públicos. A pessoa pode ligar a exibição de atividade privada, e aí os detalhes ficam anonimizados ([Contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile#public-and-private-repository-activity)). Com a opção ligada, quem não tem acesso aos repositórios privados vê "o número de contribuições feitas em cada dia" e não vê detalhes ([Profile contributions reference](https://docs.github.com/en/account-and-profile/reference/profile-contributions-reference#who-can-see-your-contributions-and-achievements)). A opção fica em "Contribution settings > Private contributions", no perfil do GitHub ([fonte](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements)).

**O que a API devolve.**

- A descrição do tipo `ContributionsCollection` no schema diz: "Contributions in private and internal repositories are only included with the optional read:user scope." ([referência](https://docs.github.com/en/graphql/reference/objects#contributionscollection)).
- `restrictedContributionsCount` é "a contagem de contribuições que quem consulta não pode acessar", e "só é diferente de zero quando a pessoa escolheu compartilhar a contagem de contribuições privadas". `hasAnyRestrictedContributions`, `earliestRestrictedContributionDate` e `latestRestrictedContributionDate` seguem a mesma regra (introspecção).
- Verificado ao vivo, com token de escopo `repo` e **sem** `read:user`: o total do calendário é igual à soma dos dias; o total do calendário menos `restrictedContributionsCount` é igual à soma dos totais por tipo; e `commitContributionsByRepository` não trouxe nenhum repositório privado, embora o mesmo token enxergue repositórios privados em `User.repositories`. Ou seja: sem `read:user`, a atividade privada entra no calendário só como contagem por dia, e só se a pessoa ligou a opção no GitHub. O escopo `repo` sozinho não muda isso.
- Não foi testado um token **com** `read:user` (o `gh` desta máquina não tem esse escopo). O que vale para esse caso é a frase do schema acima.

**Dois caminhos para mostrar atividade privada, portanto.**

1. *Contagem anônima.* A pessoa liga "Private contributions" no próprio GitHub. O calendário passa a incluir a contagem diária das contribuições privadas, sem repositório, sem título e sem linguagem. Não exige acesso a repositórios.
2. *Detalhe de repositório privado.* Nome, linguagens e commits de repositórios privados exigem leitura deles. Em OAuth App isso é o escopo `repo`, que dá "acesso total a repositórios públicos e privados, incluindo leitura e escrita de código" ([Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes)); a tabela de escopos não tem um que seja só leitura de repositório privado. Em GitHub App, a permissão é granular e pode ser só leitura, mas exige que o app seja instalado na conta dona dos repositórios (bloco 3.1).

**Outros limites de visibilidade.**

- *Perfil privado no GitHub.* Quem marca o perfil do GitHub como privado esconde da página, entre outras coisas, o gráfico de contribuições, as conquistas, o feed de atividade, as contagens de seguidores, as participações em organizações e a aba de estrelas ([Private profiles](https://docs.github.com/en/account-and-profile/concepts/personal-profile#private-profiles)). Na API, `GET /users/{username}` devolve `followers` e `following` zerados e `GET /users/{username}/starred` devolve lista vazia, a menos que a chamada seja autenticada como a própria pessoa ([Get a user](https://docs.github.com/rest/users/users#get-a-user), [starred](https://docs.github.com/rest/activity/starring#list-repositories-starred-by-a-user)). Como o lowprofile chama com o token da própria pessoa, ele recebe o que ela escondeu dos outros no GitHub.
- *Organizações com restrição de OAuth App.* Organização nova nasce com a restrição ligada. Com ela, um OAuth App não aprovado pelo dono da organização não lê recursos privados da organização pela API ([About OAuth app access restrictions](https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions)).
- *Organizações com SAML SSO.* Quem vê o perfil do GitHub de fora da organização vê a atividade daquela organização anonimizada ([Contributions on your profile](https://docs.github.com/en/account-and-profile/concepts/contributions-on-your-profile#about-your-contribution-graph)).
- *Participação em organização.* Só as participações que a pessoa tornou públicas aparecem em `GET /users/{username}/orgs` (bloco 1.4).

**Consentimento.** O consentimento do GitHub é a tela de autorização do app. Em OAuth App, ela lista os escopos pedidos; a pessoa pode conceder menos do que foi pedido e editar os escopos depois ([Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps#requested-scopes-and-granted-scopes)), e pode revogar o app a qualquer momento ([Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps#who-can-install-github-apps-and-authorize-oauth-apps)). Em GitHub App, ela concede na autorização as permissões de conta que o app pediu, e na instalação as de repositório ([Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)).

## 3. Modelo de acesso

### 3.1 OAuth App e GitHub App

O GitHub recomenda GitHub App: "In general, GitHub Apps are preferred over OAuth apps", por usarem permissões granulares, darem controle sobre quais repositórios o app alcança e usarem tokens de vida curta ([Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps)). A mesma página dá as diferenças abaixo.

| | OAuth App | GitHub App |
| --- | --- | --- |
| Como a pessoa conecta | Autoriza o app; o app passa a agir como ela | Autoriza o app (mesmo fluxo OAuth, gera um user access token) e, para dar acesso a repositórios, **instala** o app na conta |
| O que o app alcança | "Todos os recursos acessíveis" à pessoa, limitados pelos escopos | Só os repositórios escolhidos na instalação, com as permissões definidas pelo app |
| Granularidade | Escopos; issues, PRs e conteúdo de repositório privado exigem `repo` | Permissões separadas (por exemplo, issues sem conteúdo), com nível `read` ou `write` |
| Organizações | Se a organização tem política de apps, só um dono autoriza o OAuth App nela | Não está sujeito a essa política; só alcança o que um dono da organização concedeu |
| Perda de acesso | O app não é avisado | O app recebe webhook quando a instalação muda |
| Webhooks | Um por repositório ou organização, com escopo próprio | Um webhook central, embutido |

O que a documentação de GitHub App acrescenta sobre agir em nome da pessoa:

- A pessoa pode autorizar o app sem instalá-lo: "An app does not need to be installed in order for a user to authorize the app" ([Authenticating on behalf of a user](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user)).
- Só com a autorização, o app já lê o que é público, em REST e em GraphQL: GitHub Apps "têm permissão implícita para ler recursos públicos quando agem em nome de um usuário" ([Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)).
- GitHub App não usa escopos: o user access token só tem as permissões que a pessoa **e** o app têm, e só alcança recursos de contas em que o app está instalado ([Generating a user access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app), [Authenticating on behalf of a user](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user)).
- Permissões de GitHub App que cobrem os endpoints de leitura do Pilar, segundo os dados que geram a página [Permissions required for GitHub Apps](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps): `Metadata` (leitura) para `GET /user/repos`, `GET /users/{username}/repos`, linguagens e `stats/contributors`; `Contents` (leitura) para `GET /repos/{owner}/{repo}/commits`; `Starring` (leitura) para as estrelas dadas; `Email addresses` (leitura) para `GET /user/emails`.
- Para GraphQL, a documentação não dá tabela de permissões: manda testar, e avisa que permissão insuficiente devolve `401` ([Choosing permissions, "GraphQL API access"](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app#choosing-permissions-for-graphql-api-access)).

### 3.2 Escopos de OAuth App relevantes

Fonte: [Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes).

| Escopo | O que dá |
| --- | --- |
| *(sem escopo)* | Leitura de informação pública: perfil, repositórios e gists |
| `read:user` | Leitura dos dados de perfil da pessoa; é o escopo que a descrição de `ContributionsCollection` cita para incluir contribuições privadas |
| `user:email` | Leitura dos endereços de e-mail |
| `read:org` | Leitura de participação em organizações, projetos de organização e times |
| `public_repo` | Acesso a repositórios públicos, **com escrita** |
| `repo` | Acesso total a repositórios públicos e privados, **com escrita** |

Para o que o Pilar Software mostra de público, um token **sem escopo** já lê tudo e sobe o limite de 60 para 5.000 requisições por hora (bloco 3.4). `read:user` é o escopo que o schema cita para a atividade privada no calendário. `read:org` acrescenta as participações privadas em organizações. Nenhum desses três dá escrita.

### 3.3 Validade dos tokens

- Em OAuth App, o access token expirável dura oito horas e o refresh token expira após seis meses sem uso. Usar o refresh token gera um par novo e invalida o anterior ([Authorizing OAuth apps, "Expiring access tokens"](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#expiring-access-tokens)).
- Em GitHub App, o user access token expira em oito horas e o refresh token em seis meses; a expiração vem ligada por padrão ([Refreshing user access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/refreshing-user-access-tokens)).
- **A partir de 5 de janeiro de 2027**, GitHub Apps e OAuth Apps recém-registrados no GitHub.com só terão user access tokens que expiram: "Starting January 5, 2027, newly registered GitHub Apps and OAuth apps on GitHub.com will only support expiring user access tokens" (nas duas páginas acima).
- Se o refresh token expirar sem uso, a pessoa precisa passar pelo fluxo de autorização de novo ([mesma página](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#refreshing-an-access-token-with-a-refresh-token)).

### 3.4 Limites de requisição

| Limite | Valor | Fonte |
| --- | --- | --- |
| REST, sem autenticação | 60 requisições/hora, por IP de origem | [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#primary-rate-limit-for-unauthenticated-users) |
| REST, token de usuário (PAT, OAuth App ou user access token de GitHub App) | 5.000 requisições/hora **por pessoa**, somando todos os apps e PATs dela | [idem, "authenticated users"](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#primary-rate-limit-for-authenticated-users) |
| REST, OAuth App com client ID + client secret (só dado público) | 5.000 requisições/hora **por app** | [idem, "OAuth apps"](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#primary-rate-limit-for-oauth-apps) |
| REST, installation token de GitHub App | 5.000/hora por instalação; +50/hora por repositório acima de 20 e por usuário da organização acima de 20; teto de 12.500 | [idem, "GitHub App installations"](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#primary-rate-limit-for-github-app-installations) |
| REST, busca | 30 requisições/minuto autenticado; 10 sem autenticação; 1.000 resultados por busca | [Search, "Rate limit"](https://docs.github.com/en/rest/search/search#rate-limit) |
| GraphQL, token de usuário | 5.000 pontos/hora por pessoa | [Rate limits and query limits for the GraphQL API](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#primary-rate-limit) |
| GraphQL, OAuth App com client ID + secret (só dado público) | 5.000 pontos/hora por app | idem |
| GraphQL, installation token | 5.000 pontos/hora por instalação, com a mesma escada até 12.500 | idem |
| GraphQL, custo de uma consulta | soma das requisições internas por conexão, dividida por 100; mínimo 1 ponto | [idem, "Predicting the point value"](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#predicting-the-point-value-of-a-query) |
| GraphQL, nós | `first`/`last` entre 1 e 100; no máximo 500.000 nós por chamada | [idem, "Node limit"](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#node-limit) |
| GraphQL, timeout | 10 segundos por requisição; timeout desconta pontos extras da hora seguinte | [idem, "Timeouts"](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#timeouts) |
| Secundário: concorrência | 100 requisições simultâneas, somando REST e GraphQL | [idem, "Secondary rate limits"](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#secondary-rate-limits) |
| Secundário: por minuto | 900 pontos/minuto em REST (GET = 1 ponto); 2.000 pontos/minuto em GraphQL (consulta sem mutation = 1 ponto) | idem |
| Secundário: CPU | 90 s de CPU por 60 s de relógio, dos quais no máximo 60 s em GraphQL | idem |
| Secundário: troca de token OAuth | 2.000 pedidos de access token por hora, por app | idem |

- REST e GraphQL têm baldes primários separados ([fonte](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api#primary-rate-limit)).
- O limite por pessoa é **compartilhado**: ele "é combinado com as requisições que outro GitHub App ou OAuth App faz em nome dela e com as que ela faz com um personal access token" ([fonte](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#primary-rate-limit-for-oauth-apps)). O que o lowprofile gasta sai da cota que a pessoa usa em outras ferramentas.
- Nas duas páginas de limites não aparece teto primário por app para chamadas com token de usuário: cada pessoa conectada traz a própria cota. Os tetos por app que elas citam são o das chamadas com client ID e secret e o da troca de tokens.
- Os limites secundários "podem mudar sem aviso", e continuar chamando depois de limitado "pode resultar no banimento da integração" ([fonte](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api#exceeding-the-rate-limit)).
- Verificado ao vivo: uma consulta com três anos de calendário, os itens fixados, 47 repositórios públicos com linguagens e estrelas e as contagens de PRs, issues, organizações e estrelas dadas custou **1 ponto** de 5.000.

### 3.5 Versão da API REST

`GET /versions` devolve `["2026-03-10","2022-11-28"]`, e uma requisição sem o cabeçalho `X-GitHub-Api-Version` foi atendida na `2022-11-28` (verificado ao vivo). Cada versão tem suporte por 24 meses depois que sai uma mais nova ([API versions](https://docs.github.com/en/rest/about-the-rest-api/api-versions)).

## 4. Regras de uso

Os Termos de Serviço e a Declaração de Privacidade em vigor são de 27 de abril de 2026.

**O que a seção de API dos termos diz** ([Terms of Service, H. API Terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#h-api-terms)):

- A seção vale para qualquer uso da API, "inclusive por um produto de terceiro que acessa o GitHub".
- Abuso ou requisições excessivas podem suspender o acesso da conta à API, temporária ou permanentemente; quem decide o que é abuso é o GitHub.
- "You may not share API tokens to exceed GitHub's rate limitations."
- É proibido usar a API para baixar dados com fim de spam, inclusive para vender dados pessoais de usuários "a recrutadores, headhunters e sites de vagas".
- Todo uso da API está sujeito aos termos e à Declaração de Privacidade.
- O GitHub "pode oferecer acesso por assinatura" para quem precisa de alto volume ou cujo acesso resulte em revenda do serviço.

**O que a política de uso aceitável diz** ([Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies#7-information-usage-restrictions)):

- Seção 7: informação do serviço, "coletada pela API ou de outro modo", não pode ser usada para spam, envio de e-mail não solicitado ou venda de dado pessoal. O uso precisa respeitar a Declaração de Privacidade.
- Seção 7: "scraping" é extração automática por bot ou crawler e **não** inclui a coleta pela API. Ler a página do perfil do GitHub em vez de chamar a API cai na regra de scraping; chamar a API, não.
- Seção 6: é proibido "reproduzir, duplicar, copiar, vender, revender ou explorar qualquer parte do Serviço" sem permissão escrita.
- Seção 9: uso "significativamente excessivo" em relação a outros usuários pode levar a suspensão ou limitação.

**O que a Declaração de Privacidade diz** ([GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)): a pessoa controla o que é público pelas configurações da conta, e é responsável pelos dados que manda compartilhar com aplicações de terceiros.

**Marca.** O logo do GitHub pode aparecer em site ou aplicação de terceiro "em alguns cenários", seguindo a página de logos; o Octocat não pode ser usado para uma empresa ou produto ([GitHub Logo Policy](https://docs.github.com/en/site-policy/other-site-policies/github-logo-policy); [Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service), seção G, item 2, "GitHub Trademarks and Logos").

**Guardar e exibir.** Nos trechos lidos (seção H dos termos; seções 6, 7 e 9 da política de uso aceitável; menções a terceiros na Declaração de Privacidade) não há prazo máximo de guarda, exigência de atualização periódica, exigência de apagar ao desconectar nem regra de atribuição para dado obtido pela API. As restrições encontradas são de finalidade (spam, venda de dado pessoal) e de volume.

## 5. Verificações feitas com chamadas reais

Todas em 06/12/2026, com o `gh` autenticado na conta do dono. O token tem `repo` e não tem `read:user`. Só leitura.

| Chamada | O que voltou |
| --- | --- |
| `GET /rate_limit` | `core: 5000`, `graphql: 5000`, `search: 30`, `code_search: 10`; versão selecionada `2022-11-28` |
| `GET /versions` | `["2026-03-10","2022-11-28"]` |
| Introspecção de `ContributionsCollection`, `ContributionCalendar`, `ContributionCalendarDay`, `ContributionLevel`, `User`, `Repository`, `LanguageConnection`, `LanguageEdge`, `Language`, `CommitContributionsByRepository`, `RestrictedContribution` | Campos e descrições citados nos blocos 1 e 2 |
| `viewer.contributionsCollection` sem argumentos | 53 semanas, 365 dias, 13 meses; quatro cores (`#9be9a8`, `#40c463`, `#30a14e`, `#216e39`); os cinco níveis de `contributionLevel`; soma dos dias igual a `totalContributions`; custo de 1 ponto |
| Mesma consulta, olhando o privado | `hasAnyRestrictedContributions: true`; total menos restritas igual à soma dos totais por tipo; nenhum repositório privado em `commitContributionsByRepository` (valores omitidos) |
| `contributionsCollection(from: 2024-01-01, to: 2026-01-01)` | Erro `The total time spanned by 'from' and 'to' must not exceed 1 year` |
| `contributionsCollection` de 2019 | 53 semanas; custo de 1 ponto |
| Consulta em formato de Pilar: três anos com aliases, `pinnedItems`, `repositories(first: 100)` com `languages(first: 10)` e `stargazerCount`, e `totalCount` de `organizations`, `pullRequests`, `issues`, `starredRepositories`, `repositoriesContributedTo` | Tudo voltou numa resposta; 47 repositórios públicos, 24 linguagens distintas; custo de 1 ponto |
| Descrição OpenAPI, caminhos com "contribut" e com "pin" | Nenhum caminho de contribuições ou de itens fixados por pessoa |

## 6. Sem fonte primária ou em aberto

- **GitHub App e contribuições privadas.** A descrição do schema fala em "escopo `read:user`", e GitHub App não usa escopos. Não encontrei na documentação se um user access token de GitHub App recebe as contribuições privadas no calendário, nem testei. Sem fonte primária.
- **Token com `read:user`.** Não testado. Não sei se ele traz os repositórios privados em `commitContributionsByRepository` ou só a contagem.
- **Perfil privado do GitHub e `contributionsCollection`.** A documentação diz o que some da página; o comportamento do GraphQL para quem tem perfil privado não foi testado.
- **Fuso do calendário.** A documentação fala em UTC, mas a janela padrão voltou com limites às 03:00Z, o que sugere o fuso da conta. Não investigado.
- **Limite de itens no gráfico.** A documentação diz que o GitHub "limita o número" de issues, PRs e discussions no gráfico, sem dar o número.
- **Prazo de guarda e atribuição.** Sem fonte primária: não li os termos inteiros, só os trechos listados no bloco 4. A página [github.com/logos](https://github.com/logos), que detalha o uso da marca, não foi lida.
- **Aprovação do app e teto de usuários.** Nas páginas lidas não aparece revisão do GitHub nem teto de pessoas autorizadas para OAuth App ou GitHub App, como o Development Mode do Spotify. Não procurei uma página que afirme isso.
- **Anúncio da mudança de 5 de janeiro de 2027.** A data está na documentação; não localizei o post do changelog nem a regra para apps registrados antes dela.
- **Fim do suporte da versão `2022-11-28`.** A tabela de datas da página de versões é gerada e não foi lida; pela regra dos 24 meses, a referência é março de 2028.
- **Changelog de 2026.** Não foi varrido. Mudança anunciada lá e ainda não refletida na documentação não está neste arquivo.
- **Payload dos eventos.** Os campos de cada tipo de evento não foram conferidos.

## Sugestão

Uma só, e opcional; a decisão fica no ticket de conversa.

Começar a Integração pelo que não pede acesso a repositório: GraphQL como API principal, com leitura do que é público mais a contagem anônima de atividade privada, e sem o escopo `repo`. Antes de escolher entre OAuth App e GitHub App, rodar o teste que falta: se um user access token de GitHub App traz a contagem privada no calendário. Se trouxer, o GitHub App atende com a recomendação do GitHub e sem escopo de escrita. Se não trouxer, o caminho documentado para a contagem privada é OAuth App com `read:user`.
