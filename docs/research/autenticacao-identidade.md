Estado: concluída

# Autenticação e identidade

Pesquisa do ticket [#11](https://github.com/ThiagoPanini/lowprofile/issues/11) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência dos fatos: 06/12/2026. Toda afirmação traz a fonte ao lado; o que não pôde ser conferido em fonte primária está na seção "Sem fonte".

## Pergunta

Onde mora a autenticação do lowprofile e com que ela é feita? Itens: lugar (Next.js, backend Python ou provedor de identidade à parte), login, contas ligadas (tokens das Integrações), Perfil privado e custo em 2, 100 e 10 mil contas.

## 1. Resposta curta

- **Lugar.** Há quatro lugares possíveis. No **Next.js**, o Better Auth (1.7.29, MIT) é a opção viva: o Auth.js passou ao time do Better Auth em 2025, a v5 nunca saiu de beta e o próprio time recomenda começar projeto novo no Better Auth; o Lucia foi descontinuado (seção 2). No **Python** não há biblioteca que cubra tudo: o FastAPI Users está em modo de manutenção e o resto são peças (seção 3). **Provedor auto-hospedado** existe e cabe no Coolify (Keycloak, Logto, Authentik e SuperTokens têm serviço de um clique; Zitadel não), ao custo de 0,5 a 2 GB ou mais de memória e de uma tela de login fora do app (seção 4). **Serviço** (Clerk, WorkOS, Auth0) é gratuito na faixa do ticket (seção 5).
- **Sessão nos dois runtimes.** Cinco desenhos, com o caminho da requisição de cada um, na seção 6. Em resumo: ou o Python lê a sessão no banco compartilhado (revogação imediata, acoplado ao esquema da biblioteca), ou recebe um JWT curto e o valida por JWKS (sem acoplamento de banco, com janela de revogação), ou é ele mesmo o dono da sessão.
- **Login.** Google, GitHub e e-mail com senha existem em todas as famílias. Passkeys: plugin no Better Auth, de fábrica no Keycloak, pagas no Clerk. Link mágico e e-mail com senha exigem envio de e-mail pelo app (seção 7).
- **Contas ligadas.** Spotify e GitHub obrigam a guardar refresh token, renovar sozinho e pedir reconexão periódica: o refresh token do Spotify vence em 6 meses, e apps do GitHub registrados a partir de 05/01/2027 só recebem token de usuário que expira. Os tokens podem morar na biblioteca de login, no backend Python ou no cofre de um provedor (seção 8).
- **Perfil privado.** A rota do Perfil tem sessão opcional; quem decide é o Python, que precisa receber a identidade de quem olha também nas chamadas feitas pelo servidor do Next.js; o `proxy.ts` não serve de barreira; a Cloudflare não guarda HTML em cache por padrão (seção 10).
- **Custo.** Zero em 2 e em 100 contas para todas as opções; em 10 mil contas, de zero a US$ 200 por mês, salvo planos pagos escolhidos por recurso (seção 11).

**Requisitos confirmados** (do mapa): frontend Next.js, backend Python em clean architecture, Coolify numa VPS única atrás da Cloudflare; MVP com duas contas do dono; cada pessoa conecta o próprio Spotify; o Pilar Música nasce preparado para várias fontes.

**Hipóteses** (do ticket e do briefing): login por Google, GitHub e e-mail com senha; passkeys e link mágico como opções; GitHub como Integração do Pilar Software.

**Decisões pendentes** (ficam para o ticket [#21](https://github.com/ThiagoPanini/lowprofile/issues/21)): o lugar da autenticação; a topologia BFF ou direta; a ponte de sessão para o Python; os métodos de login do MVP e se há cadastro; onde moram os tokens das Integrações; quem vê um Perfil privado além do dono.

## 2. Lugar A: autenticação no Next.js

### 2.1 Better Auth

- **Estado.** Versão 1.7.29, de 28/11/2026, licença MIT, repo com push no dia da medição; a linha 1.8 está em beta ([npm](https://www.npmjs.com/package/better-auth?activeTab=versions), [repo](https://github.com/better-auth/better-auth)). O framework é gratuito; a empresa vende à parte o "Better Auth Infrastructure" (painel, audit logs, detecção): Starter US$ 0, Pro US$ 20/mês, Enterprise sob consulta ([preços](https://www.better-auth.com/pricing)). Nada do que este ticket pede depende do produto pago.
- **Sessão.** Por padrão a sessão é uma linha na tabela `session` (`id`, `token`, `userId`, `expiresAt`, `ipAddress`, `userAgent`) e o cookie `better-auth.session_token` leva o token, "an opaque, secret-signed session identifier" ([sessão](https://www.better-auth.com/docs/concepts/session-management), [cookies](https://www.better-auth.com/docs/concepts/cookies)). Expira em 7 dias (`expiresIn` = 604800) e renova a cada 1 dia de uso (`updateAge` = 86400) ([opções](https://www.better-auth.com/docs/reference/options)). Cookies são `httpOnly`, `secure` em produção e `SameSite=Lax` por padrão ([segurança](https://www.better-auth.com/docs/reference/security)).
- **Cache em cookie e modo sem banco.** `session.cookieCache` (desligado por padrão) grava os dados da sessão num segundo cookie assinado, `session_data`, com três formatos: `compact` (base64url + HMAC-SHA256), `jwt` (HS256 com o segredo do Better Auth) e `jwe` (cifrado). Sem banco configurado, o Better Auth entra sozinho em modo stateless. Com cache ligado, "revoked sessions may remain active on other devices until the cookie cache expires" ([sessão](https://www.better-auth.com/docs/concepts/session-management)).
- **Ponte para outro serviço (o Python).** Há três mecanismos documentados:
  1. Plugin **JWT**: expõe `/api/auth/token` (emite um JWT para quem tem sessão) e `/api/auth/jwks` (chaves públicas). Algoritmo padrão EdDSA (Ed25519), validade padrão de 15 minutos, chave privada guardada no banco cifrada com AES-256-GCM, `issuer` e `audience` iguais ao `baseURL` por padrão, payload configurável com `definePayload`. A própria página diz: "This plugin is not meant as a replacement for the session" e descreve o uso como "Authenticate users with JWT tokens in services that can't use the session" ([plugin JWT](https://www.better-auth.com/docs/plugins/jwt)).
  2. Plugin **Bearer**: aceita o token de sessão em `Authorization: Bearer`; a doc avisa "Use this cautiously; it is intended only for APIs that don't support cookies or require Bearer tokens for authentication" ([plugin Bearer](https://www.better-auth.com/docs/plugins/bearer)).
  3. **Banco compartilhado**: como a sessão é uma linha no Postgres, o outro serviço pode ler a tabela `session` direto. Isto não é um recurso documentado para Python; é consequência do esquema público das tabelas ([sessão](https://www.better-auth.com/docs/concepts/session-management)). É o que o ADR 0011 do projeto `ethitorial`, do mesmo dono, adotou em junho de 2026 (hábito, ver seção 9).
- **Cookie entre subdomínios.** `advanced.crossSubDomainCookies` com `domain` faz o cookie valer em `lowprofile.dev` e `api.lowprofile.dev`; a doc pede o escopo mais estreito possível e alerta para subdomínios não confiáveis. Para Safari, API em outro domínio registrável perde o cookie (ITP); as saídas documentadas são proxy reverso no domínio do frontend ou domínio pai compartilhado ([cookies](https://www.better-auth.com/docs/concepts/cookies)).
- **Next.js.** O handler monta em `app/api/auth/[...all]/route.ts`; em Server Components a sessão sai de `auth.api.getSession({ headers: await headers() })`; no Next.js 16 o `middleware.ts` virou `proxy.ts` e roda em Node, o que permite validar a sessão inteira ali. A doc avisa que `getSessionCookie` "only checks for the existence of a session cookie; it does **not** validate it" e que cada página ou rota deve refazer a checagem ([integração Next.js](https://www.better-auth.com/docs/integrations/next)).
- **Login.** Google, GitHub e Spotify são `socialProviders` de fábrica ([GitHub](https://www.better-auth.com/docs/authentication/github), [Spotify](https://www.better-auth.com/docs/authentication/spotify); o Google aparece na [página de OAuth](https://www.better-auth.com/docs/concepts/oauth)). E-mail e senha usa scrypt por padrão, senha de 8 a 128 caracteres, e a verificação de e-mail é opcional; quem envia os e-mails de verificação e de reset é o próprio app (`sendVerificationEmail`, `sendResetPassword`) ([e-mail e senha](https://www.better-auth.com/docs/authentication/email-password), [segurança](https://www.better-auth.com/docs/reference/security)). Passkeys: pacote `@better-auth/passkey`, sobre SimpleWebAuthn, com `rpID`, `rpName` e `origin`; por padrão só quem já está logado registra uma passkey (`registration.requireSession` = true) ([passkey](https://www.better-auth.com/docs/plugins/passkey)). Link mágico: plugin `magicLink`, validade padrão de 300 segundos, e o app envia o e-mail em `sendMagicLink` ([link mágico](https://www.better-auth.com/docs/plugins/magic-link)).
- **Contas ligadas e tokens de provedor.** A tabela `account` guarda `accessToken`, `refreshToken`, `idToken`, `accessTokenExpiresAt`, `refreshTokenExpiresAt` e `scope` por provedor. `linkSocial` liga um provedor a quem já está logado e pode pedir `scopes` a mais; `getAccessToken` devolve o token e "If its access token is expired, Better Auth refreshes it before returning it" ([OAuth](https://www.better-auth.com/docs/concepts/oauth)). O vínculo automático por e-mail igual vem ligado (`accountLinking.enabled` = true) e pode ser travado com `disableImplicitLinking`; `allowDifferentEmails` permite ligar conta de e-mail diferente ([usuários e contas](https://www.better-auth.com/docs/concepts/users-accounts)).
- **Cifra dos tokens.** "Better Auth doesn't encrypt tokens by default and that's intentional" ([usuários e contas](https://www.better-auth.com/docs/concepts/users-accounts)); a opção `account.encryptOAuthTokens` existe e vem `false` ([opções](https://www.better-auth.com/docs/reference/options)). Ligada, a cifra é feita pelo Better Auth dentro do Next.js: o Python que lesse a tabela `account` direto precisaria reimplementar a decifragem (chave e formato não conferidos, seção 13).
- **Histórico de segurança.** O repo tem 49 advisories publicados até 06/12/2026 (medido em `gh api repos/better-auth/better-auth/security-advisories`). A maioria está em plugins que este projeto não usaria (`sso`, `scim`, `oauth-provider`, `stripe`, `expo`, `electron`), mas há itens do núcleo em 2026: "OAuth state can be used as a Magic Link to sign in as another user" (crítico, 30/09/2026), "OAuth sign-in can link to an account an attacker registered in advance" (alto, 31/05/2026), "Session cookie cache can let users skip two-factor authentication" (alto, 01/04/2026), "Revoked sessions can stay valid with secondary storage or the cookie cache" (médio, 03/11/2026) e, no plugin de passkey, "Passkey verification does not enforce origin or user verification" (baixo, 03/11/2026) ([advisories](https://github.com/better-auth/better-auth/security/advisories)). Leitura: o projeto corrige e publica rápido, e exige manter a versão em dia.

### 2.2 Auth.js (NextAuth)

- **Estado.** O site abre com o aviso "The Auth.js project is now part of Better Auth" ([authjs.dev](https://authjs.dev/)). O anúncio de 22/09/2025 diz que o Auth.js "is now being maintained and overseen by Better Auth team", que seguem "addressing security patches and urgent issues", e que "we strongly recommend new projects to start with Better Auth unless there are some very specific feature gaps" ([anúncio](https://www.better-auth.com/blog/authjs-joins-better-auth)).
- **Versão.** A última estável no npm é a 4.24.15 (20/07/2026); a v5 nunca saiu de beta (`5.0.0-beta.32`, 20/07/2026) e o repo não recebe push desde 22/07/2026 ([npm](https://www.npmjs.com/package/next-auth?activeTab=versions), [repo](https://github.com/nextauthjs/next-auth)).
- **Onde o hábito perde.** Os projetos `life-under-control` e `travelmanager`, do mesmo dono, usam `next-auth` 5.0.0-beta.31 com sessão em JWT validado no FastAPI por PyJWT (ver seção 9). Em dezembro de 2026 isso é uma versão beta de um projeto em modo de correção de segurança, com recomendação oficial de não começar projeto novo nele.

### 2.3 Lucia

"Lucia was deprecated on March 2025"; o repo virou material de estudo e não tem release ([README](https://github.com/lucia-auth/lucia)). Fora da lista.

## 3. Lugar B: autenticação no backend Python

Entre as bibliotecas conferidas em dezembro de 2026, nenhuma cobre sozinha login social, senha, passkey, link mágico e sessão em Python, como o Better Auth cobre em TypeScript. O que há são peças:

| Peça | O que entrega | Estado em 06/12/2026 | Fonte |
|---|---|---|---|
| FastAPI Users 15.0.5 | Rotas prontas de cadastro, login, reset e verificação; login social OAuth2; transporte por cookie ou header; estratégia JWT, banco ou Redis. Sem passkey e sem link mágico. | "This project is now in maintenance mode", "no new features will be added"; os mantenedores dizem trabalhar num toolkit novo que vai substituí-lo. Última release em 27/03/2026. | [README](https://github.com/fastapi-users/fastapi-users) |
| Authlib 1.9.11 | Cliente OAuth 2.0 e OIDC (fluxo de autorização, troca de código, refresh) e primitivas JOSE. Não cuida de sessão de usuário nem de senha. Descrição sem fonte primária (seção 13); só a versão foi medida. | Ativo: release em 02/12/2026. | [PyPI](https://pypi.org/project/Authlib/), [repo](https://github.com/authlib/authlib) |
| PyJWT 2.15.1 | Valida JWT; `PyJWKClient` busca e guarda em cache o JWKS de um endpoint e refaz a busca quando o `kid` não está no cache. EdDSA, RS256 e ES256 exigem o pacote `cryptography`. | Ativo: release em 28/09/2026. | [uso](https://pyjwt.readthedocs.io/en/stable/usage.html) |
| py_webauthn 3.0.1 | Lado servidor do WebAuthn: gera opções e verifica registro e autenticação. Guardar desafio e credencial "is left up to the RP". | Ativo: release em 25/09/2026, Python 3.10+. | [README](https://github.com/duo-labs/py_webauthn) |
| pwdlib 0.4.2 / argon2-cffi 25.1.0 | Hash de senha (Argon2). Descrição sem fonte primária (seção 13). | pwdlib: release em 15/11/2026. | [PyPI pwdlib](https://pypi.org/project/pwdlib/), [PyPI argon2-cffi](https://pypi.org/project/argon2-cffi/) |

Consequência factual: com a autenticação no Python, sessão em cookie, CSRF, vínculo de contas, fluxo de reset e telas de login são código do projeto, montado sobre essas peças; ou se adota o FastAPI Users sabendo que ele está congelado. O SuperTokens (seção 4.5) é a alternativa que põe a lógica de autenticação no processo Python por SDK, com um serviço central ao lado.

## 4. Lugar C: provedor de identidade auto-hospedado no Coolify

Catálogo de serviços de um clique do Coolify, conferido em 06/12/2026: **Authentik, Keycloak, Logto, Pocket ID e Supertokens** estão na lista (categoria Security), além de Supabase, Appwrite e PocketBase; **Zitadel, Ory Kratos e Hanko não estão** e entrariam por Docker Compose próprio ([catálogo](https://coolify.io/docs/services/all)).

Keycloak, Zitadel, Logto e Authentik são provedores OIDC (afirmação sem citação por produto, seção 13): o lowprofile vira um cliente, o navegador é redirecionado para a tela de login do provedor (outro subdomínio, por exemplo `auth.lowprofile.dev`) e os dois runtimes validam tokens JWT pelo JWKS do provedor.

### 4.1 Keycloak 26.8.2 (Apache-2.0)

- **Peso.** "The base memory usage for a Pod including caches of Realm data and 10,000 cached sessions is 1250 MB of RAM"; em contêiner, o Keycloak reserva 70% do limite de memória para heap e usa cerca de 300 MB fora do heap ([dimensionamento](https://www.keycloak.org/high-availability/multi-cluster/concepts-memory-and-cpu-sizing)). Exige HTTPS, hostname definido e banco de produção ([configuração de produção](https://www.keycloak.org/server/configuration-production)).
- **Login.** Google e GitHub são provedores sociais de fábrica; Spotify não está na lista (entraria como OAuth2/OIDC genérico) ([guia de administração](https://www.keycloak.org/docs/latest/server_admin/index.html)). Passkeys são suportadas, com UI condicional (autofill) nos formulários padrão ([fonte da doc de passkeys](https://github.com/keycloak/keycloak/blob/main/docs/documentation/server_admin/topics/authentication/passkeys.adoc)).
- **Tokens de provedor externo.** A opção `Store Token` guarda os tokens do provedor externo e a aplicação os busca por um endpoint do broker; "This endpoint is the only supported way for an application to obtain the tokens of an external IDP" ([fonte da doc](https://github.com/keycloak/keycloak/blob/main/docs/documentation/server_admin/topics/identity-broker/tokens.adoc)).

### 4.2 Zitadel v4.21.0 (AGPL-3.0)

- **Licença.** O repositório é AGPL-3.0-only; `apps/login`, o cliente e o proto são MIT ou Apache-2.0. O próprio arquivo diz que verificar a conformidade com a AGPL é responsabilidade de quem usa ([LICENSING.md](https://github.com/zitadel/zitadel/blob/main/LICENSING.md)).
- **Peso.** "ZITADEL itself requires approximately 512MB of RAM and can operate with less than one CPU core"; para o hash de senha recomendam 4 núcleos disponíveis ([checklist de produção](https://zitadel.com/docs/self-hosting/manage/production)). A pilha de Compose tem Traefik, a API (Go), a tela de login (um app Next.js à parte) e PostgreSQL; a doc diz que "Docker Compose is ideal for getting started and homelab deployments" e manda produção para o checklist e o Helm ([Compose](https://zitadel.com/docs/self-hosting/deploy/compose)). Exige HTTP/2 no proxy da frente ([checklist de produção](https://zitadel.com/docs/self-hosting/manage/production)).
- **Coolify.** Não está no catálogo de um clique ([catálogo](https://coolify.io/docs/services/all)).

### 4.3 Logto v1.46.0 (MPL-2.0)

- **Peso.** Requisito mínimo recomendado para hospedar: 2 vCPU, 8 GiB de memória, 256 GiB de disco; Node.js `^26.0.0` e PostgreSQL `^14.0`; portas 3001 (core) e 3002 (console de administração). "Do not use our docker compose command for production!" ([Logto OSS](https://docs.logto.io/logto-oss/get-started-with-oss)).
- **Diferença do OSS.** Vários administradores exigem licença de auto-hospedagem; suporte só no Cloud ([Logto OSS](https://docs.logto.io/logto-oss/get-started-with-oss)).
- **Tokens de provedor externo.** O Secret Vault guarda access e refresh tokens de conectores sociais, cifrados, e os devolve por `GET /my-account/identities/:target/access-token`, renovando quando há refresh token. Conectores suportados: "GitHub, Google, Facebook, Standard OAuth 2.0, and Standard OIDC". Disponível no Cloud e no OSS "since v1.31" ([Secret Vault](https://docs.logto.io/secret-vault/federated-token-set)). O Spotify entraria como "Standard OAuth 2.0".

### 4.4 Authentik 2026.11.0 (núcleo MIT, pasta `enterprise/` com licença própria)

- **Peso.** "A host with at least 2 CPU cores and 2 GB of RAM"; contêineres de servidor e worker mais PostgreSQL ([instalação por Compose](https://docs.goauthentik.io/install-config/install/docker-compose/)).
- **Licença e preço.** Núcleo MIT ([LICENSE](https://github.com/goauthentik/authentik/blob/main/LICENSE)). Plano Open Source gratuito; Enterprise a US$ 5 por usuário interno por mês e US$ 0,02 por usuário externo por mês, cobrado por ano; Enterprise Plus a partir de US$ 20 mil por ano ([preços](https://goauthentik.io/pricing/)). Nada do que este ticket pede está na lista de recursos só do Enterprise.

### 4.5 SuperTokens core v12.5.1 (Apache-2.0 fora da pasta `ee/`)

- **Desenho.** Um serviço central guarda usuários e sessões; a lógica de autenticação roda dentro do backend do app por SDK, e há SDK Python (`supertokens-python` 0.31.4) com exemplos para FastAPI, Flask e Django ([quickstart](https://supertokens.com/docs/quickstart/introduction), [PyPI](https://pypi.org/project/supertokens-python/)). É o único da lista em que o "lugar" da autenticação é o processo Python.
- **Preço.** "Self hosting the open source features is free without any limits!". Recursos pagos mesmo auto-hospedado: MFA a US$ 0,01 por MAU (mínimo US$ 100/mês) e **Account Linking a US$ 0,005 por MAU (mínimo US$ 100/mês)**. Cloud: sem cobrança abaixo de 5.000 MAU, depois US$ 0,02 por MAU ([preços](https://supertokens.com/pricing)).
- **Licença.** Apache-2.0, exceto o conteúdo da pasta `ee/` ([LICENSE.md](https://github.com/supertokens/supertokens-core/blob/master/LICENSE.md)).

### 4.6 Outros medidos, fora da hipótese de partida

Pocket ID v2.19.3 (BSD-2-Clause) está no catálogo do Coolify e é só passkey, sem senha e sem login social, o que não atende à hipótese de login do ticket ([repo](https://github.com/pocket-id/pocket-id), [catálogo](https://coolify.io/docs/services/all)). Ory Kratos teve a última release em 20/03/2026 e o último push em 29/07/2026 ([releases](https://github.com/ory/kratos/releases)). Hanko backend v3.2.0 é AGPL-3.0 ([repo](https://github.com/teamhanko/hanko)).

## 5. Lugar D: provedor de identidade como serviço

| Serviço | Como a sessão chega ao Python | Tokens de contas externas | Fonte |
|---|---|---|---|
| **Clerk** | O token de sessão é um JWT RS256 que chega "either via a cookie named `__session` or via the Authorization header": cookie em requisição same-origin, header em cross-origin. O backend valida pela chave pública do JWKS (`<Frontend API>/.well-known/jwks.json`), sem chamada de rede se a chave for passada (`jwtKey`), e confere `exp`, `nbf` e `azp`. Há SDK Python oficial (`clerk-backend-api` 7.2.0). | `getUserOauthAccessToken(userId, provider)` devolve o access token de um provedor com que a pessoa se autenticou. | [verificação manual do JWT](https://clerk.com/docs/guides/sessions/manual-jwt-verification), [getUserOauthAccessToken](https://clerk.com/docs/reference/backend/user/get-user-oauth-access-token), [PyPI](https://pypi.org/project/clerk-backend-api/) |
| **WorkOS AuthKit** | A autenticação devolve "an access token and refresh token"; o access token é um JWT "which should be validated on each request" pelas chaves do `jwks_uri`, conferindo `iss` e `client_id` (não há `aud` por padrão). A duração do access token é configurada no painel. No SDK de Next.js, validar e renovar "is handled for you". Há SDK Python (`workos` 10.9.0). | **Pipes**: "WorkOS runs the OAuth flows, stores the credentials, and refreshes tokens"; o backend pede o token com `pipes.getAccessToken`. GitHub está na lista; provedor fora da lista entra como "custom provider". | [sessões](https://workos.com/docs/authkit/sessions), [Pipes](https://workos.com/docs/pipes), [PyPI](https://pypi.org/project/workos/) |
| **Auth0** | Não conferido em fonte primária nesta pesquisa (ver seção 13). | Token Vault: 2 incluídos no plano Free, 3 no Essentials e no Professional. | [preços](https://auth0.com/pricing) |

Nos três, usuários e credenciais ficam fora da VPS, e a tela de login ou os componentes de login vêm do serviço. Preços na seção 11.

## 6. Caminho de uma requisição autenticada, do navegador ao Python

Há duas topologias possíveis para qualquer desenho, e a escolha entre elas pesa tanto quanto a escolha da ferramenta:

- **BFF:** o navegador só fala com o Next.js (`lowprofile.dev`). Server Components, Route Handlers e Server Actions chamam o Python pela rede interna da VPS. O Python não precisa de cookie nem de CORS.
- **Direto:** o navegador também chama o Python (`api.lowprofile.dev`). O cookie precisa valer no domínio pai, ou o cliente manda um token em `Authorization`. O roteamento por caminho no mesmo domínio (`lowprofile.dev/api` indo para o Python) eliminaria o problema de cookie, mas não foi conferido no Coolify (ver seção 13).

Em todos os desenhos o trecho inicial é o mesmo: navegador → Cloudflare → proxy do Coolify → contêiner.

| Desenho | Caminho | Como o Python sabe quem é | Revogação | O que acopla |
|---|---|---|---|---|
| **A1. Better Auth, sessão lida no banco** (hábito do `ethitorial`) | Navegador envia o cookie `better-auth.session_token` → Next.js valida com `auth.api.getSession` → Next.js chama o Python repassando o token (BFF), ou o navegador manda o cookie direto ao Python (`crossSubDomainCookies`). | Consulta a tabela `session` no Postgres compartilhado: token válido e `expiresAt` no futuro devolvem o `userId`. | Imediata: apagou a linha, acabou a sessão. | O Python depende do esquema de tabelas de uma biblioteca TypeScript e do formato do cookie assinado (formato não conferido, seção 13). |
| **A2. Better Auth, JWT pelo plugin** | Navegador envia o cookie ao Next.js → o Next.js pede um JWT (`/api/auth/token`, 15 min, EdDSA) → chama o Python com `Authorization: Bearer`. No modo direto, o cliente chama `authClient.token()` e manda o JWT ele mesmo. | Valida assinatura pelo JWKS (`/api/auth/jwks`) com `PyJWKClient`, mais `iss`, `aud` e `exp`. Sem consulta ao banco de sessão. | Janela de até 15 minutos (o padrão do plugin) depois de a sessão cair. | Só o contrato do JWT (claims e URL do JWKS). É o mecanismo que a doc descreve para "services that can't use the session". |
| **B. Autenticação no Python** | Navegador faz login em rotas do Python, que grava o cookie. Em páginas renderizadas no servidor, o Next.js lê o cookie da requisição e o repassa ao Python em cada chamada. | Ele mesmo emitiu a sessão: valida no próprio banco. | Imediata. | O Next.js não tem lógica de auth, só repassa o cookie. O custo é montar login, sessão, CSRF e vínculo de contas com as peças da seção 3. |
| **C. Provedor auto-hospedado (OIDC)** | Navegador é redirecionado para a tela do provedor (`auth.lowprofile.dev`) → volta com um código → o Next.js troca por tokens e guarda a sessão → chama o Python com o access token em `Authorization`. | Valida o JWT pelo JWKS do provedor com `PyJWKClient`, mais `iss` e `aud`. | Depende da validade do access token configurada no provedor. | Um terceiro serviço na VPS (seção 4, memória) e a tela de login fora do app. |
| **D. Serviço (Clerk, WorkOS)** | Clerk: cookie `__session` em same-origin, `Authorization` em cross-origin. WorkOS: o SDK de Next.js guarda e renova os tokens, e o Next.js repassa o access token. | Valida o JWT pelo JWKS do serviço (Clerk: RS256, `exp`, `nbf`, `azp`; WorkOS: `iss`, `client_id`). | Tokens de vida curta; a duração é do serviço. | Dependência de rede e de contrato com o serviço; usuários ficam fora da VPS. |

Fontes do quadro: [sessão](https://www.better-auth.com/docs/concepts/session-management), [cookies](https://www.better-auth.com/docs/concepts/cookies), [plugin JWT](https://www.better-auth.com/docs/plugins/jwt), [PyJWT](https://pyjwt.readthedocs.io/en/stable/usage.html), [Clerk](https://clerk.com/docs/guides/sessions/manual-jwt-verification), [WorkOS](https://workos.com/docs/authkit/sessions). Os caminhos A1 no modo BFF, B e C são montagem desta pesquisa sobre os fatos das seções 2 a 4; nenhuma fonte os descreve prontos para Next.js + Python.

## 7. Login

| Método | Better Auth | Python (peças) | Provedores auto-hospedados | Serviços |
|---|---|---|---|---|
| Google, GitHub | De fábrica ([GitHub](https://www.better-auth.com/docs/authentication/github), [OAuth](https://www.better-auth.com/docs/concepts/oauth)) | FastAPI Users tem fluxo OAuth2 social; Authlib faz o cliente ([README](https://github.com/fastapi-users/fastapi-users)) | Keycloak: de fábrica ([guia](https://www.keycloak.org/docs/latest/server_admin/index.html)); Logto: conectores GitHub e Google ([Secret Vault](https://docs.logto.io/secret-vault/federated-token-set)) | Clerk Hobby: até 3 conexões sociais ([preços](https://clerk.com/pricing)); Auth0 Free: ilimitadas ([preços](https://auth0.com/pricing)) |
| E-mail e senha | scrypt, 8 a 128 caracteres; o app envia os e-mails ([doc](https://www.better-auth.com/docs/authentication/email-password)) | FastAPI Users: rotas de cadastro, login, reset e verificação ([README](https://github.com/fastapi-users/fastapi-users)) | Keycloak: formulário padrão ([passkeys](https://github.com/keycloak/keycloak/blob/main/docs/documentation/server_admin/topics/authentication/passkeys.adoc)) | não conferido |
| Passkeys | Plugin `@better-auth/passkey` ([doc](https://www.better-auth.com/docs/plugins/passkey)) | py_webauthn verifica; guardar desafio e credencial é do app ([README](https://github.com/duo-labs/py_webauthn)) | Keycloak: sim, com autofill ([doc](https://github.com/keycloak/keycloak/blob/main/docs/documentation/server_admin/topics/authentication/passkeys.adoc)); Pocket ID: só passkey | **Clerk: não entra no Hobby, exige Pro**; Auth0 Free: incluído ([Clerk](https://clerk.com/pricing), [Auth0](https://auth0.com/pricing)) |
| Link mágico | Plugin `magicLink`, 5 minutos; o app envia o e-mail ([doc](https://www.better-auth.com/docs/plugins/magic-link)) | sem peça pronta entre as conferidas | não conferido | não conferido |

Fatos que cortam por todos os métodos:

- **E-mail com senha e link mágico exigem envio de e-mail.** No Better Auth o envio é função do app. Com duas contas do dono, verificação de e-mail e reset podem não existir no MVP, mas a decisão é de produto.
- **Google em modo "Testing".** O app OAuth do Google nesse estado aceita "up to 100 test users" e as autorizações vencem em sete dias, **exceto** quando o pedido se limita a nome, e-mail e perfil (`openid`, `userinfo.email`, `userinfo.profile`), que é o que um login pede ([Google](https://support.google.com/cloud/answer/15549945)).
- **Passkeys prendem o domínio.** O `rpID` é "a unique identifier for your website based on your auth server origin" ([doc](https://www.better-auth.com/docs/plugins/passkey)): trocar o domínio de autenticação depois invalida as passkeys registradas. Num provedor à parte, o domínio é o do provedor.
- **Cadastro fechado.** O MVP tem duas contas. O Better Auth tem `disableSignUp` e `disableImplicitSignUp` ([OAuth](https://www.better-auth.com/docs/concepts/oauth)); a allowlist de e-mails da seção 9 é a alternativa já usada pelo dono.

## 8. Contas ligadas: os tokens das Integrações

Entrar no lowprofile e conectar uma Integração são fluxos OAuth diferentes, com escopos diferentes e donos diferentes: o login prova quem a pessoa é; a Integração dá ao lowprofile um token para ler dados dela no Spotify ou no GitHub, inclusive com ela offline.

### 8.1 O que os dois provedores impõem

- **Spotify.** O access token dura 1 hora. "Refresh tokens issued to apps registered in the Developer Dashboard have a lifetime of 6 months" e "Refreshing an access token does not extend the refresh token's lifetime": **a cada seis meses a pessoa precisa reautorizar**, e a doc pede que o app prepare a reautorização antes do vencimento. Na renovação "a refresh token might not be included in each response"; quando vem um novo, guarda-se o novo. Token vencido ou revogado devolve `invalid_grant` ([Spotify](https://developer.spotify.com/documentation/web-api/tutorials/refreshing-tokens)). Redirect URI: HTTPS em produção e `127.0.0.1` em vez de `localhost` em desenvolvimento, segundo a doc do Better Auth ([doc](https://www.better-auth.com/docs/authentication/spotify)).
- **GitHub.** Em GitHub App, "The user access token expires after eight hours, and the refresh token expires after six months". A partir de **5 de janeiro de 2027**, "newly registered GitHub Apps and OAuth apps on GitHub.com will only support expiring user access tokens" ([GitHub](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/refreshing-user-access-tokens)). Um app registrado depois dessa data não tem mais o token sem vencimento que a doc do Better Auth ainda descreve para OAuth apps ([doc](https://www.better-auth.com/docs/authentication/github)).

Fatos trazidos das pesquisas irmãs do mapa, não reapurados aqui:

- **Spotify** ([pesquisa do Pilar Música](https://github.com/ThiagoPanini/lowprofile/blob/research/spotify-pilar-musica/docs/research/spotify-pilar-musica.md)): o prazo de 6 meses conta da autorização original, e o Spotify recomenda guardar a data da autorização, porque o token não a expõe. O vínculo entre o Perfil e a conta do Spotify deve usar o campo `account_id` de `GET /me`, imutável, e não o `id`.
- **GitHub** (pesquisa do Pilar Software, branch `research/github-pilar-software`): app registrado a partir de 05/01/2027 só recebe token de usuário que expira em oito horas, com refresh token de uso único. Refresh token de uso único exige gravar o novo a cada renovação, de forma atômica: duas renovações em paralelo invalidam uma delas.

Consequência para o desenho: nas duas Integrações o lowprofile guarda um refresh token de longa duração, renova o access token sozinho, grava o refresh token novo quando ele vem, registra a data da autorização e o identificador imutável da conta externa, e precisa de um estado "Integração vencida, reconecte" no Painel.

### 8.2 Onde o fluxo e os tokens podem morar

| Lugar | Como funciona | Cifra em repouso | Quem renova | Fonte |
|---|---|---|---|---|
| **Na biblioteca de login (Better Auth)** | `linkSocial` com `scopes` liga o provedor a quem já está logado; os tokens vão para a tabela `account`. | Desligada por padrão; `account.encryptOAuthTokens` liga. | `getAccessToken` renova quando o token venceu. O sincronizador em Python teria de pedir o token ao Next.js ou ler e decifrar a tabela. | [OAuth](https://www.better-auth.com/docs/concepts/oauth), [opções](https://www.better-auth.com/docs/reference/options) |
| **No backend Python** | O Python é o cliente OAuth da Integração (Authlib), com rotas próprias de conectar e de callback, e tabela própria de credenciais. Independe de onde mora o login. | Do projeto. A `cryptography` traz Fernet: "a message encrypted using it cannot be manipulated or read without the key" (AES-128-CBC com HMAC-SHA256), e `MultiFernet.rotate` recifra sob a chave nova na rotação. A chave ficaria fora do banco, como segredo do ambiente (observação desta pesquisa). | O próprio Python, que é quem sincroniza. | [Fernet](https://cryptography.io/en/latest/fernet/), [Authlib](https://pypi.org/project/Authlib/) |
| **No provedor de identidade** | Logto Secret Vault (GitHub, Google, OAuth 2.0 padrão; cifrado; renova ao pedir); Keycloak `Store Token` (busca pelo endpoint do broker); WorkOS Pipes (guarda e renova; GitHub e provedor customizado); Auth0 Token Vault; Clerk `getUserOauthAccessToken`. | Logto: sim. Os demais: não conferido. | Logto e WorkOS: o provedor. | [Logto](https://docs.logto.io/secret-vault/federated-token-set), [Keycloak](https://github.com/keycloak/keycloak/blob/main/docs/documentation/server_admin/topics/identity-broker/tokens.adoc), [WorkOS](https://workos.com/docs/pipes), [Auth0](https://auth0.com/pricing), [Clerk](https://clerk.com/docs/reference/backend/user/get-user-oauth-access-token) |

Observações desta pesquisa, sem fonte externa: (1) nos lugares 1 e 3 a Integração nasce como "conexão social" do sistema de login, então um Spotify conectado tende a virar também um jeito de entrar, o que o ticket quer manter separado; (2) o requisito fechado "o Pilar Música nasce preparado para várias fontes" pede um modelo de credencial por Integração que não dependa da lista de provedores de uma ferramenta de login; (3) vínculo automático por e-mail igual (`accountLinking`, ligado por padrão no Better Auth) é assunto de login, não de Integração, e teve advisory em 2026 (seção 2.1).

## 9. Hábito do dono, como hipótese a validar

Medido em 06/12/2026 nos repositórios locais do dono (`package.json`, `pyproject.toml` e ADRs), todos com a mesma dupla Next.js + FastAPI:

| Projeto | Autenticação | Ponte para o Python | Onde perde em dezembro de 2026 |
|---|---|---|---|
| `ethitorial` (ADR 0011, 12/06/2026) | `better-auth` ^1.6.16 no Next.js, e-mail e senha, tabelas `auth_*` no Postgres | "FastAPI valida sessões lendo o banco diretamente via SQLAlchemy" | A biblioteca segue ativa (1.7.29). O que o ADR já registra como custo: o Next.js precisa de conexão própria ao Postgres e as migrations do esquema de auth passam pelo Alembic. A leitura direta da tabela `session` acopla o Python ao esquema de uma biblioteca TypeScript. |
| `life-under-control` (ADR 0004, 26/06/2026) e `travelmanager` | `next-auth` 5.0.0-beta.31, Google com allowlist de e-mails, sessão em JWT sem tabela | FastAPI valida um JWT HS256 com PyJWT e segredo compartilhado | `next-auth` v5 nunca saiu de beta e o projeto está sob o time do Better Auth em modo de correção (seção 2.2). O próprio ADR registra que JWT sem tabela não revoga sessão antes do vencimento. |

A allowlist de e-mails do ADR 0004 (rejeitar depois do OAuth quem não está na lista, sem cadastro aberto) é um mecanismo que serve ao MVP de duas contas do lowprofile em qualquer desenho; é observação, não fato de fonte externa.

## 10. Perfil privado: o que o desenho de sessão precisa entregar

O glossário define o Perfil como "público ou privado", em `/@nick`. Quem, além do dono, vê um Perfil privado não está especificado (decisão pendente, seção 1). Do lado da sessão, os fatos são:

1. **A sessão é opcional na rota do Perfil.** `/@nick` atende três visitantes: anônimo, logado que não é o dono, e o dono. Isso exclui proteger a rota por redirecionamento no `proxy.ts`. O guia do Next.js reserva o Proxy para "optimistic checks" e diz que ele "should not be your only line of defense in protecting your data. The majority of security checks should be performed as close as possible to your data source" ([guia do Next.js, atualizado em 03/12/2026](https://nextjs.org/docs/app/guides/authentication)).
2. **A decisão mora onde o dado mora, que é o Python.** Toda leitura de Perfil, Pilar ou Momento precisa chegar ao Python com a identidade de quem olha, ou explicitamente sem identidade. Qualquer desenho da seção 6 tem de entregar ao Python um identificador de usuário estável e verificável **também nas chamadas que o servidor do Next.js faz durante a renderização**, não só nas do navegador. Nos desenhos A2, C e D esse identificador é um claim do JWT; em A1 e B é o `userId` da linha de sessão.
3. **O Next.js reflete, não decide.** O guia recomenda um Data Access Layer que verifica a sessão junto do dado e DTOs que devolvem só o que o visitante pode ver. Avisa que layouts "don't re-render on navigation, meaning the user session won't be checked on every route change" e que devolver `null` num layout para esconder conteúdo "is **not recommended**" ([guia](https://nextjs.org/docs/app/guides/authentication)). No lowprofile, o papel de DAL é a chamada ao Python: ele devolve o Perfil já filtrado, ou "não encontrado" para quem não pode ver.
4. **Cache.** "The Cloudflare CDN does not cache HTML or JSON by default", e não guarda resposta com `Set-Cookie` nem com `Cache-Control` `private`, `no-store`, `no-cache` ou `max-age=0` ([Cloudflare](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)). O risco só aparece se uma regra de cache for criada para páginas de Perfil: aí a resposta de Perfil privado precisa sair com `Cache-Control: private` ou `no-store`. No Next.js, com Cache Components ligado, "reading the session and caching per-user data follow specific rules" ([guia](https://nextjs.org/docs/app/guides/authentication)).
5. **Revogação.** Tornar um Perfil privado é mudança de dado e vale na leitura seguinte em qualquer desenho. O que varia é a revogação de sessão: imediata com sessão em banco (A1, B); com janela igual à validade do token nos desenhos com JWT, 15 minutos no padrão do plugin do Better Auth ([plugin JWT](https://www.better-auth.com/docs/plugins/jwt)).
6. **Mídia.** Fotos e vídeos de Momentos de um Perfil privado precisam da mesma regra no endereço do arquivo, senão a URL direta mostra o que a página esconde. Observação desta pesquisa, sem fonte externa; pertence à decisão de armazenamento de mídia.

## 11. Custo em 2, 100 e 10 mil contas

Valores em US$ por mês, das páginas de preço lidas em 06/12/2026. Os serviços cobram por usuário ativo (MAU, MRU ou DAU), não por conta cadastrada; a tabela trata o número de contas como teto de ativos.

| Opção | 2 contas | 100 contas | 10 mil contas | Observações | Fonte |
|---|---|---|---|---|---|
| Better Auth (biblioteca, no Next.js) | 0 | 0 | 0 | MIT. O "Infrastructure" é opcional: Starter 0, Pro 20/mês. | [preços](https://www.better-auth.com/pricing) |
| Peças em Python | 0 | 0 | 0 | Licenças MIT e BSD. | Anexo A |
| Keycloak, Zitadel, Logto OSS, Authentik OSS (auto-hospedados) | 0 | 0 | 0 | O custo é memória na VPS: Keycloak 1.250 MB de base; Zitadel cerca de 512 MB; Authentik mínimo de 2 GB; Logto recomenda 8 GiB. | seção 4 |
| SuperTokens auto-hospedado | 0 | 0 | 0 | Account Linking e MFA são pagos mesmo auto-hospedado: mínimo de 100/mês cada. | [preços](https://supertokens.com/pricing) |
| SuperTokens Cloud | 0 | 0 | 200 | Sem cobrança abaixo de 5.000 MAU; acima, 0,02 por MAU sobre todos (a página dá 7.000 MAU = 140). O valor de 10 mil é conta desta pesquisa: 10.000 × 0,02. | [preços](https://supertokens.com/pricing) |
| Clerk | 0 | 0 | 0 | Hobby cobre 50.000 MRU, com até 3 conexões sociais e **sem passkeys**. Pro: 25/mês (20 no anual), necessário para passkeys. | [preços](https://clerk.com/pricing) |
| WorkOS AuthKit | 0 | 0 | 0 | Grátis até 1 milhão de MAU. Domínio próprio: 99/mês. Preço do Pipes não listado. | [preços](https://workos.com/pricing) |
| Auth0 | 0 | 0 | 0 no Free; 700 no Essentials; 1.600 no Professional | Free até 25.000 MAU, com passkeys e 1 domínio próprio. Essentials parte de 35/mês e Professional de 240/mês, ambos no degrau de 500 MAU. | [preços](https://auth0.com/pricing) |
| Zitadel Cloud | 0 | 0 se até 100 ativos por dia | 100 | Free: 100 DAU e 3 provedores externos. Pro: 100/mês com 25.000 DAU incluídos. | [preços](https://zitadel.com/pricing), [detalhe](https://zitadel.com/pricing/detail) |
| Logto Cloud | 0 | 0 | 0 | Free até 50 mil MAU, com 3 conectores sociais. Pro a partir de 24/mês. | [preços](https://logto.io/pricing) |
| Authentik Enterprise | 0,04 | 2 | 200 | 0,02 por usuário externo por mês, cobrança anual; contas desta pesquisa. Nada do que o ticket pede exige o Enterprise. | [preços](https://goauthentik.io/pricing/) |

Leitura: até 10 mil contas, nenhuma opção custa mais que US$ 200 por mês e quase todas custam zero. O preço não separa as opções nessa faixa; o que separa é memória na VPS (provedores auto-hospedados), onde ficam os dados de usuário (serviços) e quanto código o projeto mantém (Python). O custo de envio de e-mail, exigido por senha e por link mágico, não foi levantado (seção 13).

## 12. Sugestão

Uma só, e a decisão é do dono, no ticket [#21](https://github.com/ThiagoPanini/lowprofile/issues/21):

**Sugestão:** autenticação no Next.js com Better Auth (sessão em banco, no mesmo Postgres), topologia BFF, ponte para o Python pelo plugin JWT validado por JWKS (desenho A2), e o OAuth das Integrações inteiro no backend Python, com tabela própria de credenciais cifradas.

Por quê, pelos fatos acima: (1) é a biblioteca ativa do lado Next.js entre as conferidas (Auth.js em modo de correção, Lucia descontinuado), e nenhuma biblioteca Python conferida cobre o mesmo; (2) o login fica dentro do app, sem terceiro serviço na VPS e sem tela de login fora da direção visual; (3) o plugin JWT é a ponte que a própria biblioteca documenta para outro serviço, e deixa o Python dependente só de um contrato de token, não das tabelas de uma biblioteca TypeScript; (4) Spotify e GitHub exigem renovação e reconexão periódica, quem sincroniza é o Python, e o Pilar Música precisa aceitar outras fontes. Onde a sugestão perde: a revogação de sessão no Python tem janela de até 15 minutos (o desenho A1, hábito do `ethitorial`, não tem); o Next.js ganha conexão própria ao Postgres; e o histórico de 49 advisories pede atualização frequente da biblioteca.

## 13. Sem fonte primária

Itens afirmados sem conferência em fonte primária, ou que ficaram sem resposta:

- **Better Auth:** o formato do cookie assinado `session_token` (como o Python separaria e verificaria a assinatura no desenho A1) e a chave e o formato usados por `encryptOAuthTokens` não foram lidos no código. Não foi verificado se um provedor ligado por `linkSocial` pode ser impedido de servir como login.
- **Authlib, pwdlib, argon2-cffi:** as páginas de documentação do Authlib para Starlette e FastAPI devolveram 404; a descrição do que essas bibliotecas fazem vem do conhecimento do pesquisador, e só as versões foram medidas. O mesmo vale para `django-allauth` (65.23.1, 04/12/2026), `authx` e `fastapi-sso`, medidos só em versão.
- **SuperTokens:** como o SDK Python verifica a sessão (a página de arquitetura devolveu 404) e se há passkeys.
- **Zitadel, Logto, Authentik:** que são provedores OIDC foi afirmado sem citação por produto (a página de preços do Authentik lista OIDC). Não foram conferidos: passkeys e login social em Zitadel e Authentik; acesso a tokens de provedores externos em Zitadel e Authentik; preço por DAU adicional e definição de DAU no Zitadel Cloud.
- **Clerk:** validade do token de sessão, se renova os tokens OAuth de conexões sociais, se o Spotify é provedor suportado, e o nome do helper de verificação no SDK Python.
- **WorkOS:** preço do Pipes, se o Spotify está entre os provedores do Pipes, e o cookie usado pelo SDK de Next.js.
- **Auth0:** a página de validação de access token só remete à validação padrão de JWT e exige conferir o `aud`; o funcionamento do Token Vault não foi lido.
- **Google:** se um app que pede só escopos de login precisa de verificação para sair de "Testing" (a página veio cortada).
- **Spotify:** a regra de redirect URI (HTTPS, `127.0.0.1`) foi lida na doc do Better Auth, não na do Spotify.
- **Coolify:** roteamento por caminho no mesmo domínio (`/api` para o Python) e a rede interna entre os dois serviços não foram conferidos; pertencem à pesquisa de deploy.
- **E-mail transacional:** provedor e custo do envio para verificação, reset de senha e link mágico não foram levantados.
- **RAM da VPS:** não medida aqui; sem ela, o peso dos provedores auto-hospedados não vira veredito.

## Anexo A: versões e estado de manutenção, medidos em 06/12/2026

Medição direta na API do GitHub (`gh api repos/<repo>` e `/releases/latest`), no registro do npm (`registry.npmjs.org/<pacote>`) e no PyPI (`pypi.org/pypi/<pacote>/json`), em 06/12/2026.

| Opção | Última versão estável | Publicada em | Último push no repo | Licença (SPDX do GitHub) | Fonte |
|---|---|---|---|---|---|
| Better Auth (`better-auth`) | 1.7.29 (beta 1.8.0-beta.12) | 28/11/2026 | 06/12/2026 | MIT | [repo](https://github.com/better-auth/better-auth), [npm](https://www.npmjs.com/package/better-auth) |
| Auth.js (`next-auth`) | 4.24.15; a v5 segue em beta (5.0.0-beta.32) | 20/07/2026 | 22/07/2026 | ISC | [repo](https://github.com/nextauthjs/next-auth), [npm](https://www.npmjs.com/package/next-auth?activeTab=versions) |
| Lucia | sem release; repo parado | n/a | 08/08/2026 | MIT | [repo](https://github.com/lucia-auth/lucia) |
| Keycloak | 26.8.2 | 05/11/2026 | 06/12/2026 | Apache-2.0 | [repo](https://github.com/keycloak/keycloak/releases) |
| Zitadel | v4.21.0 | 01/12/2026 | 05/12/2026 | AGPL-3.0 | [repo](https://github.com/zitadel/zitadel/releases) |
| Logto | v1.46.0 | 05/11/2026 | 06/12/2026 | MPL-2.0 | [repo](https://github.com/logto-io/logto/releases) |
| Authentik | 2026.11.0 | 03/12/2026 | 06/12/2026 | mista (ver seção) | [repo](https://github.com/goauthentik/authentik/releases) |
| SuperTokens core | v12.5.1 | 27/11/2026 | 03/12/2026 | mista (ver seção) | [repo](https://github.com/supertokens/supertokens-core/releases) |
| SuperTokens Python SDK | 0.31.4 | 21/10/2026 | 21/10/2026 | mista | [PyPI](https://pypi.org/project/supertokens-python/) |
| Ory Kratos | v26.2.0 | 20/03/2026 | 29/07/2026 | Apache-2.0 | [repo](https://github.com/ory/kratos/releases) |
| Pocket ID | v2.19.3 | 15/11/2026 | 06/12/2026 | BSD-2-Clause | [repo](https://github.com/pocket-id/pocket-id/releases) |
| Hanko | backend/v3.2.0 | 20/11/2026 | 05/12/2026 | AGPL-3.0 | [repo](https://github.com/teamhanko/hanko/releases) |
| FastAPI Users | 15.0.5 | 27/03/2026 | 18/11/2026 | MIT | [repo](https://github.com/fastapi-users/fastapi-users), [PyPI](https://pypi.org/project/fastapi-users/) |
| Authlib | 1.9.11 | 02/12/2026 | 03/12/2026 | BSD-3-Clause | [repo](https://github.com/authlib/authlib), [PyPI](https://pypi.org/project/Authlib/) |
| PyJWT | 2.15.1 | 28/09/2026 | 30/11/2026 | MIT | [PyPI](https://pypi.org/project/PyJWT/) |
| joserfc | 1.8.0 | 03/11/2026 | n/m | n/m | [PyPI](https://pypi.org/project/joserfc/) |
| py_webauthn (`webauthn`) | 3.0.1 | 25/09/2026 | 08/10/2026 | BSD-3-Clause | [repo](https://github.com/duo-labs/py_webauthn), [PyPI](https://pypi.org/project/webauthn/) |
| pwdlib | 0.4.2 | 15/11/2026 | n/m | n/m | [PyPI](https://pypi.org/project/pwdlib/) |
| `cryptography` | 51.0.1 | 04/12/2026 | n/m | n/m | [PyPI](https://pypi.org/project/cryptography/) |
| Clerk Next.js SDK (`@clerk/nextjs`) | 7.12.2 | 06/12/2026 | n/m | n/m | [npm](https://www.npmjs.com/package/@clerk/nextjs) |
| Clerk Python SDK (`clerk-backend-api`) | 7.2.0 | 30/11/2026 | 06/12/2026 | MIT | [repo](https://github.com/clerk/clerk-sdk-python), [PyPI](https://pypi.org/project/clerk-backend-api/) |
| WorkOS Next.js SDK (`@workos-inc/authkit-nextjs`) | 4.6.4 | 30/11/2026 | n/m | n/m | [npm](https://www.npmjs.com/package/@workos-inc/authkit-nextjs) |
| WorkOS Python SDK (`workos`) | 10.9.0 | 13/11/2026 | 05/12/2026 | MIT | [repo](https://github.com/workos/workos-python), [PyPI](https://pypi.org/project/workos/) |
| Logto Next.js SDK (`@logto/next`) | 5.0.2 | 26/10/2026 | n/m | n/m | [npm](https://www.npmjs.com/package/@logto/next) |
| SimpleWebAuthn (`@simplewebauthn/server`) | 14.1.0 | 06/11/2026 | n/m | n/m | [npm](https://www.npmjs.com/package/@simplewebauthn/server) |

"n/m" = não medido.
