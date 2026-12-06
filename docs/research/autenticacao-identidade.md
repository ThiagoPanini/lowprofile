Estado: em andamento

# Autenticação e identidade

Pesquisa do ticket [#11](https://github.com/ThiagoPanini/lowprofile/issues/11) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência dos fatos: 06/12/2026. Toda afirmação traz a fonte ao lado; o que não pôde ser conferido em fonte primária está na seção "Sem fonte".

## Pergunta

Onde mora a autenticação do lowprofile e com que ela é feita? Itens: lugar (Next.js, backend Python ou provedor de identidade à parte), login, contas ligadas (tokens das Integrações), Perfil privado e custo em 2, 100 e 10 mil contas.

## Achados

(em preenchimento; blocos abaixo já conferidos na fonte)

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
- **Login.** Google, GitHub e Spotify são `socialProviders` de fábrica ([GitHub](https://www.better-auth.com/docs/authentication/github), [Spotify](https://www.better-auth.com/docs/authentication/spotify)). E-mail e senha usa scrypt por padrão, senha de 8 a 128 caracteres, e a verificação de e-mail é opcional; quem envia os e-mails de verificação e de reset é o próprio app (`sendVerificationEmail`, `sendResetPassword`) ([e-mail e senha](https://www.better-auth.com/docs/authentication/email-password), [segurança](https://www.better-auth.com/docs/reference/security)). Passkeys: pacote `@better-auth/passkey`, sobre SimpleWebAuthn, com `rpID`, `rpName` e `origin`; por padrão só quem já está logado registra uma passkey (`registration.requireSession` = true) ([passkey](https://www.better-auth.com/docs/plugins/passkey)). Link mágico: plugin `magicLink`, validade padrão de 300 segundos, e o app envia o e-mail em `sendMagicLink` ([link mágico](https://www.better-auth.com/docs/plugins/magic-link)).
- **Contas ligadas e tokens de provedor.** A tabela `account` guarda `accessToken`, `refreshToken`, `idToken`, `accessTokenExpiresAt`, `refreshTokenExpiresAt` e `scope` por provedor. `linkSocial` liga um provedor a quem já está logado e pode pedir `scopes` a mais; `getAccessToken` devolve o token e "If its access token is expired, Better Auth refreshes it before returning it" ([OAuth](https://www.better-auth.com/docs/concepts/oauth)). O vínculo automático por e-mail igual vem ligado (`accountLinking.enabled` = true) e pode ser travado com `disableImplicitLinking`; `allowDifferentEmails` permite ligar conta de e-mail diferente ([usuários e contas](https://www.better-auth.com/docs/concepts/users-accounts)).
- **Cifra dos tokens.** "Better Auth doesn't encrypt tokens by default and that's intentional" ([usuários e contas](https://www.better-auth.com/docs/concepts/users-accounts)); a opção `account.encryptOAuthTokens` existe e vem `false` ([opções](https://www.better-auth.com/docs/reference/options)). Ligada, a cifra usa o segredo do Better Auth, que vive no Next.js: o Python que lesse a tabela `account` direto precisaria reimplementar a decifragem (formato não conferido, ver "Sem fonte").
- **Histórico de segurança.** O repo tem 49 advisories publicados até 06/12/2026 (medido em `gh api repos/better-auth/better-auth/security-advisories`). A maioria está em plugins que este projeto não usaria (`sso`, `scim`, `oauth-provider`, `stripe`, `expo`, `electron`), mas há itens do núcleo em 2026: "OAuth state can be used as a Magic Link to sign in as another user" (crítico, 30/09/2026), "OAuth sign-in can link to an account an attacker registered in advance" (alto, 31/05/2026), "Session cookie cache can let users skip two-factor authentication" (alto, 01/04/2026), "Revoked sessions can stay valid with secondary storage or the cookie cache" (médio, 03/11/2026) e, no plugin de passkey, "Passkey verification does not enforce origin or user verification" (baixo, 03/11/2026) ([advisories](https://github.com/better-auth/better-auth/security/advisories)). Leitura: o projeto corrige e publica rápido, e exige manter a versão em dia.

### 2.2 Auth.js (NextAuth)

- **Estado.** O site abre com o aviso "The Auth.js project is now part of Better Auth" ([authjs.dev](https://authjs.dev/)). O anúncio de 22/09/2025 diz que o Auth.js "is now being maintained and overseen by Better Auth team", que seguem "addressing security patches and urgent issues", e que "we strongly recommend new projects to start with Better Auth unless there are some very specific feature gaps" ([anúncio](https://www.better-auth.com/blog/authjs-joins-better-auth)).
- **Versão.** A última estável no npm é a 4.24.15 (20/07/2026); a v5 nunca saiu de beta (`5.0.0-beta.32`, 20/07/2026) e o repo não recebe push desde 22/07/2026 ([npm](https://www.npmjs.com/package/next-auth?activeTab=versions), [repo](https://github.com/nextauthjs/next-auth)).
- **Onde o hábito perde.** Os projetos `life-under-control` e `travelmanager`, do mesmo dono, usam `next-auth` 5.0.0-beta.31 com sessão em JWT validado no FastAPI por PyJWT (ver seção 9). Em dezembro de 2026 isso é uma versão beta de um projeto em modo de correção de segurança, com recomendação oficial de não começar projeto novo nele.

### 2.3 Lucia

"Lucia was deprecated on March 2025"; o repo virou material de estudo e não tem release ([README](https://github.com/lucia-auth/lucia)). Fora da lista.

## 3. Lugar B: autenticação no backend Python

Não existe, em dezembro de 2026, um equivalente do Better Auth em Python que cubra sozinho login social, senha, passkey, link mágico e sessão. O que existe são peças:

| Peça | O que entrega | Estado em 06/12/2026 | Fonte |
|---|---|---|---|
| FastAPI Users 15.0.5 | Rotas prontas de cadastro, login, reset e verificação; login social OAuth2; transporte por cookie ou header; estratégia JWT, banco ou Redis. Sem passkey e sem link mágico. | "This project is now in maintenance mode", "no new features will be added"; os mantenedores dizem trabalhar num toolkit novo que vai substituí-lo. Última release em 27/03/2026. | [README](https://github.com/fastapi-users/fastapi-users) |
| Authlib 1.9.11 | Cliente OAuth 2.0 e OIDC (fluxo de autorização, troca de código, refresh) e primitivas JOSE. Não cuida de sessão de usuário nem de senha. | Ativo: release em 02/12/2026. | [PyPI](https://pypi.org/project/Authlib/), [repo](https://github.com/authlib/authlib) |
| PyJWT 2.15.1 | Valida JWT; `PyJWKClient` busca e guarda em cache o JWKS de um endpoint e refaz a busca quando o `kid` não está no cache. EdDSA, RS256 e ES256 exigem o pacote `cryptography`. | Ativo: release em 28/09/2026. | [uso](https://pyjwt.readthedocs.io/en/stable/usage.html) |
| py_webauthn 3.0.1 | Lado servidor do WebAuthn: gera opções e verifica registro e autenticação. Guardar desafio e credencial "is left up to the RP". | Ativo: release em 25/09/2026, Python 3.10+. | [README](https://github.com/duo-labs/py_webauthn) |
| pwdlib 0.4.2 / argon2-cffi 25.1.0 | Hash de senha (Argon2). | pwdlib: release em 15/11/2026. | [PyPI pwdlib](https://pypi.org/project/pwdlib/), [PyPI argon2-cffi](https://pypi.org/project/argon2-cffi/) |

Consequência factual: com a autenticação no Python, sessão em cookie, CSRF, vínculo de contas, fluxo de reset e telas de login são código do projeto, montado sobre essas peças; ou se adota o FastAPI Users sabendo que ele está congelado. O SuperTokens (seção 4.5) é a alternativa que põe a lógica de autenticação no processo Python por SDK, com um serviço Java ao lado.

## 4. Lugar C: provedor de identidade auto-hospedado no Coolify

Catálogo de serviços de um clique do Coolify, conferido em 06/12/2026: **Authentik, Keycloak, Logto, Pocket ID e Supertokens** estão na lista (categoria Security), além de Supabase, Appwrite e PocketBase; **Zitadel, Ory Kratos e Hanko não estão** e entrariam por Docker Compose próprio ([catálogo](https://coolify.io/docs/services/all)).

Todos falam OIDC: o lowprofile vira um cliente, o navegador é redirecionado para a tela de login do provedor (outro subdomínio, por exemplo `auth.lowprofile.dev`) e os dois runtimes validam tokens JWT pelo JWKS do provedor.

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

- **Desenho.** Um serviço central (Java) guarda usuários e sessões; a lógica de autenticação roda dentro do backend do app por SDK, e há SDK Python (`supertokens-python` 0.31.4) com exemplos para FastAPI, Flask e Django ([quickstart](https://supertokens.com/docs/quickstart/introduction), [PyPI](https://pypi.org/project/supertokens-python/)). É o único da lista em que o "lugar" da autenticação é o processo Python.
- **Preço.** "Self hosting the open source features is free without any limits!". Recursos pagos mesmo auto-hospedado: MFA a US$ 0,01 por MAU (mínimo US$ 100/mês) e **Account Linking a US$ 0,005 por MAU (mínimo US$ 100/mês)**. Cloud: sem cobrança abaixo de 5.000 MAU, depois US$ 0,02 por MAU ([preços](https://supertokens.com/pricing)).
- **Licença.** Apache-2.0, exceto o conteúdo da pasta `ee/` ([LICENSE.md](https://github.com/supertokens/supertokens-core/blob/master/LICENSE.md)).

### 4.6 Outros medidos, fora da hipótese de partida

Pocket ID v2.19.3 (BSD-2-Clause) está no catálogo do Coolify e é só passkey, sem senha e sem login social, o que não atende à hipótese de login do ticket ([repo](https://github.com/pocket-id/pocket-id), [catálogo](https://coolify.io/docs/services/all)). Ory Kratos teve a última release em 20/03/2026 e o último push em 29/07/2026 ([releases](https://github.com/ory/kratos/releases)). Hanko backend v3.2.0 é AGPL-3.0 ([repo](https://github.com/teamhanko/hanko)).

## 9. Hábito do dono, como hipótese a validar

Medido em 06/12/2026 nos repositórios locais do dono (`package.json`, `pyproject.toml` e ADRs), todos com a mesma dupla Next.js + FastAPI:

| Projeto | Autenticação | Ponte para o Python | Onde perde em dezembro de 2026 |
|---|---|---|---|
| `ethitorial` (ADR 0011, 12/06/2026) | `better-auth` ^1.6.16 no Next.js, e-mail e senha, tabelas `auth_*` no Postgres | "FastAPI valida sessões lendo o banco diretamente via SQLAlchemy" | A biblioteca segue ativa (1.7.29). O que o ADR já registra como custo: o Next.js precisa de conexão própria ao Postgres e as migrations do esquema de auth passam pelo Alembic. A leitura direta da tabela `session` acopla o Python ao esquema de uma biblioteca TypeScript. |
| `life-under-control` (ADR 0004, 26/06/2026) e `travelmanager` | `next-auth` 5.0.0-beta.31, Google com allowlist de e-mails, sessão em JWT sem tabela | FastAPI valida um JWT HS256 com PyJWT e segredo compartilhado | `next-auth` v5 nunca saiu de beta e o projeto está sob o time do Better Auth em modo de correção (seção 2.2). O próprio ADR registra que JWT sem tabela não revoga sessão antes do vencimento. |

A allowlist de e-mails do ADR 0004 (rejeitar depois do OAuth quem não está na lista, sem cadastro aberto) é um mecanismo que serve ao MVP de duas contas do lowprofile em qualquer desenho; é observação, não fato de fonte externa.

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
