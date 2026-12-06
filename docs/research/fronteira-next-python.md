Estado: em andamento

# Fronteira entre Next.js e o backend Python

Pesquisa do ticket [#10](https://github.com/ThiagoPanini/lowprofile/issues/10) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

Pergunta: como o frontend Next.js conversa com o backend Python? Quatro itens: contrato, quem chama quem, mutação e erro, upload e tempo real.

Este documento informa e, no máximo, sugere. A decisão acontece no ticket de conversa que esta pesquisa desbloqueia ([#23](https://github.com/ThiagoPanini/lowprofile/issues/23)).

## Como ler

- **Fato**: afirmação conferida na fonte primária, com o link ao lado. Os textos do Next.js foram lidos na tag `v16.5.0` do repositório `vercel/next.js` (pasta `docs/`), que é a origem das páginas de `nextjs.org/docs`; os links apontam para a página publicada.
- **Hipótese**: inferência minha a partir dos fatos, marcada como tal.
- **Sem fonte primária**: o que não foi conferido fica listado na última seção.
- Números de repositório (issues abertas, PRs mesclados, último commit) foram medidos pela API do GitHub em 06/12/2026; versões e datas de publicação, pelo registro do npm no mesmo dia.

## 0. Versões e estado medidos em 06/12/2026

| Pacote | Última versão estável | Publicada em | Fonte |
|---|---|---|---|
| `next` | 16.5.0 | 02/12/2026 | [npm](https://www.npmjs.com/package/next) |
| `react` | 19.3.1 | 14/10/2026 | [npm](https://www.npmjs.com/package/react) |
| `@tanstack/react-query` | 5.108.6 | 06/12/2026 | [npm](https://www.npmjs.com/package/@tanstack/react-query) |
| `swr` | 2.5.1 | 12/08/2026 | [npm](https://www.npmjs.com/package/swr) |
| `zod` | 4.6.7 | 12/10/2026 | [npm](https://www.npmjs.com/package/zod) |
| `orval` | 8.52.0 | 05/12/2026 | [npm](https://www.npmjs.com/package/orval) |
| `@kubb/core` | 5.33.1 | 05/12/2026 | [npm](https://www.npmjs.com/package/@kubb/core) |
| `@hey-api/openapi-ts` | 0.99.0 | 22/06/2026 | [npm](https://www.npmjs.com/package/@hey-api/openapi-ts) |
| `openapi-typescript` | 7.13.0 | 11/02/2026 | [npm](https://www.npmjs.com/package/openapi-typescript) |
| `openapi-fetch` | 0.17.0 | 11/02/2026 | [npm](https://www.npmjs.com/package/openapi-fetch) |
| `@openapitools/openapi-generator-cli` | 2.44.0 (gerador 7.28.0) | 26/11/2026 | [npm](https://www.npmjs.com/package/@openapitools/openapi-generator-cli), [releases](https://github.com/OpenAPITools/openapi-generator/releases) |
| `msw` | 3.0.9 | 05/12/2026 | [npm](https://www.npmjs.com/package/msw) |
| FastAPI | 0.165.2 | 05/12/2026 | [releases](https://github.com/fastapi/fastapi/releases) |
| Litestar | 2.25.0 | 18/10/2026 | [releases](https://github.com/litestar-org/litestar/releases) |
| oasdiff | 1.42.0 | 04/12/2026 | [releases](https://github.com/oasdiff/oasdiff/releases) |
| Schemathesis | 4.35.0 | 04/12/2026 | [releases](https://github.com/schemathesis/schemathesis/releases) |

O app de referência do dono (`~/workspaces/minimal-me/apps/web`) está em `next ^16.4.6`, `react ^19.3.1` e `typescript ^7.0.2`. O TypeScript 7 pesa na escolha do gerador (seção 1.1).

## 1. Contrato

### 1.1 Geradores de cliente TypeScript a partir do OpenAPI: quem está vivo

O achado que mais muda o quadro: dos quatro geradores mais usados, dois perderam manutenção em 2026.

| Ferramenta | Estado em 06/12/2026 | Evidência |
|---|---|---|
| **openapi-typescript + openapi-fetch + openapi-react-query** | **Encerrado.** Em modo de manutenção desde 19/09/2026, sem atualização alguma, nem de segurança; o autor pede migração para outro projeto e recusa passar o projeto adiante. Última versão em 11/02/2026. | Anúncio do autor: "openapi-typescript is in maintenance mode and won't be getting any more updates. Please migrate to another project" ([issue #2874](https://github.com/openapi-ts/openapi-typescript/issues/2874)); aviso no README desde 29/11/2026 ([PR #2888](https://github.com/openapi-ts/openapi-typescript/pull/2888)) |
| **Hey API (`@hey-api/openapi-ts`)** | **Parado, sem anúncio de fim.** Última versão estável em 22/06/2026 (ainda 0.x); 1 commit na `main` desde 01/09/2026 (um bump de dependência em 30/09); 1 PR mesclado desde 01/09; 571 issues e 113 PRs abertos; o PR de release está aberto desde 23/06/2026. O mantenedor declara ser o único em tempo integral e que o limite é financiamento. A pergunta "Is the project abandoned?" (17/11/2026) segue sem resposta dele. **Quebra com TypeScript 7**: `TypeError: Cannot read properties of undefined (reading 'AnyKeyword')`, issue aberta e fixada desde 09/07/2026; o `peerDependencies` declara `typescript >=5.5.3 \|\| >=6.0.0`. | [Repositório](https://github.com/hey-api/hey-api) (renomeado de `hey-api/openapi-ts`), [issue #4379](https://github.com/hey-api/hey-api/issues/4379), [discussão #4505](https://github.com/hey-api/hey-api/discussions/4505), [issue #4235](https://github.com/hey-api/hey-api/issues/4235), [PR #4149](https://github.com/hey-api/hey-api/pull/4149), [npm](https://www.npmjs.com/package/@hey-api/openapi-ts) |
| **Orval** | **Ativo.** 8.52.0 em 05/12/2026, quatro versões nas duas últimas semanas; 469 PRs mesclados desde 01/09/2026; 15 issues e 3 PRs abertos; vários mantenedores com centenas de commits cada. Não depende do pacote `typescript` (nem em `dependencies`, nem em `peerDependencies`). Pacotes próprios para `fetch`, TanStack Query, SWR, Zod, mocks (MSW) e outros. Exige Node >= 22.18. | [Repositório](https://github.com/orval-labs/orval), [releases](https://github.com/orval-labs/orval/releases), [npm](https://www.npmjs.com/package/orval) |
| **Kubb** | **Ativo.** 5.33.1 em 05/12/2026, várias versões por semana; 758 PRs mesclados desde 01/09/2026; 5 issues e 2 PRs abertos. Concentrado num mantenedor (5.880 commits; os seguintes na lista de contribuidores são contas de agentes e bots). Exige Node >= 22.22. | [Repositório](https://github.com/kubb-labs/kubb), [npm](https://www.npmjs.com/package/@kubb/core) |
| **OpenAPI Generator (`typescript-fetch`)** | Ativo (7.28.0 em 26/11/2026), mas é ferramenta Java com 5.919 issues e PRs abertos. | [Repositório](https://github.com/OpenAPITools/openapi-generator) |

Leitura dos fatos (hipótese): em dezembro de 2026, quem começa do zero com TypeScript 7 tem duas opções com manutenção comprovada, Orval e Kubb. Hey API ainda gera código que funciona com TypeScript 6, mas adotá-lo agora é apostar na volta de um mantenedor único.

### 1.2 Qualidade dos tipos e fluxo no monorepo e no CI

(a preencher: tipos de erro por status no Orval, exportação do OpenAPI sem subir o servidor, `operationId`, oasdiff, Schemathesis)

### 1.3 Alternativas ao cliente gerado

(a preencher)

## 2. Quem chama quem

### 2.1 O que a documentação do Next.js 16.5 afirma

1. **O Next.js não substitui um backend.** "Next.js backend capabilities are not a full backend replacement. They serve as an API layer" ([Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)).
2. **API HTTP externa é um dos três modos previstos.** O guia de segurança lista três abordagens de dado e indica "External HTTP APIs" quando "Separate backend teams use other languages or manage APIs independently", com modelo Zero Trust; o exemplo lê o cookie com `cookies()` e o repassa no `fetch` ao backend ([Data Security](https://nextjs.org/docs/app/guides/data-security#external-http-apis)). O mesmo guia recomenda "choosing one data fetching approach and avoiding mixing them".
3. **Server Component busca na origem.** "Fetch data in Server Components directly from its source, not via Route Handlers"; passar por Route Handler do próprio Next "is slower due to the extra HTTP round trip" e quebra o build em página pré-renderizada ([BFF, Caveats](https://nextjs.org/docs/app/guides/backend-for-frontend#caveats)). Para o lowprofile, a "origem" é o Python: o Server Component chama o Python direto, sem Route Handler no meio.
4. **`fetch` no servidor não guarda nada por padrão.** O padrão é `auto no cache`; o cache é opt-in com `cache: 'force-cache'`, `next.revalidate` e `next.tags`, e vale inclusive para requisições com `authorization` ou `cookie` se alguém pedir. `GET` iguais são memoizados dentro de um mesmo render ([fetch](https://nextjs.org/docs/app/api-reference/functions/fetch)).
5. **Cache Components é o modelo atual.** Apps novos criados pelo `create-next-app` já vêm com `cacheComponents` e `partialPrefetching` ligados; a diretiva `use cache` guarda o retorno de uma função assíncrona (por exemplo, a que chama o cliente gerado) com `cacheLife` e `cacheTag` ([Caching](https://nextjs.org/docs/app/getting-started/caching)).
6. **Numa instância única, o cache funciona sem configuração.** "This works automatically for a single self-hosted `next start` instance with persistent local disk"; com várias instâncias é preciso `cacheHandler` compartilhado e coordenação de tags ([Self-hosting](https://nextjs.org/docs/app/guides/self-hosting#caching-and-isr), [How revalidation works](https://nextjs.org/docs/app/guides/how-revalidation-works)). Os caches são por deploy: "A new deploy starts fresh" ([Caching, onde o conteúdo fica](https://nextjs.org/docs/app/getting-started/caching#where-cached-content-is-stored)).
7. **Invalidar por tag pode partir de fora.** `revalidateTag` pode ser chamado em Server Functions e em Route Handlers; `revalidateTag(tag, { expire: 0 })` serve quando "A webhook or external system requires immediate expiration". Chamado de Route Handler, invalida o cache do servidor "without immediately refreshing an open page's client cache" ([revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag), [Client-side data fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching#coordinate-mutations)).
8. **Busca no cliente é caso previsto, com biblioteca.** Para dado que depende de API do navegador ou de polling frequente, "use community libraries like swr or react-query"; o Next tem guia próprio para TanStack Query com dado inicial vindo do Server Component (`HydrationBoundary`) e descreve três camadas de cache que precisam ser invalidadas em conjunto: cache do servidor do Next, cache de rotas do cliente e cache da biblioteca ([BFF, Caveats](https://nextjs.org/docs/app/guides/backend-for-frontend#caveats), [Client-side data fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching), [TanStack Query](https://nextjs.org/docs/app/guides/client-side-data-fetching/tanstack-query)).
9. **Encaminhar o navegador ao backend pelo Next.** Para repassar requisições a outro backend, o guia indica `rewrites` no `next.config` ou no `proxy`; Route Handler só quando há validação, credencial ou transformação. O exemplo de Route Handler lê tudo em memória: "For large payloads or streaming responses, use rewrites instead" ([BFF, Proxying to a backend](https://nextjs.org/docs/app/guides/backend-for-frontend#proxying-to-a-backend), [rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites#rewriting-to-an-external-url)).
10. **Limites do rewrite, no código.** O rewrite para URL externa usa `httpxy` com `proxyTimeout` de 30 s por padrão (configurável em `experimental.proxyTimeout`), `ws: true` e injeta `x-forwarded-host` ([`proxy-request.ts` na v16.5.0](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/lib/router-utils/proxy-request.ts)). A opção não tem página de documentação: só existe no código.
11. **`proxy.ts` (o antigo middleware) bufferiza o corpo.** Com `proxy` no projeto, o Next clona e guarda o corpo da requisição em memória até 10 MB; acima disso o corpo é truncado, com aviso no log e **sem erro para o cliente** ([proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize)).
12. **Proxy reverso na frente é o recomendado.** "it's recommended to use a reverse proxy (like nginx) in front of your Next.js server rather than exposing it directly to the internet"; streaming exige que nada no caminho bufferize a resposta ([Self-hosting](https://nextjs.org/docs/app/guides/self-hosting#reverse-proxy)).
13. **Página dinâmica sai com `Cache-Control: private`.** Página que usa API dinâmica recebe `private, no-cache, no-store, max-age=0, must-revalidate`; página totalmente pré-renderizada sai `public` ([Self-hosting, CDNs](https://nextjs.org/docs/app/guides/self-hosting#usage-with-cdns)).
14. **Robôs sem JavaScript renderizam na hora.** Com Cache Components, crawlers limitados a HTML pulam a casca pré-renderizada e a página é renderizada dinamicamente; o dado precisa estar disponível em tempo de requisição, senão o robô recebe erro 500 ([Caching, Bots and crawlers](https://nextjs.org/docs/app/getting-started/caching#bots-and-crawlers)). Para o Perfil público: o Python precisa responder à chamada de servidor do Next sempre que um robô pedir a página.

### 2.2 Comparação dos desenhos

(a preencher com a tabela cache, latência, CORS e exposição)

### 2.3 Fatos de pesquisas irmãs que pesam aqui

- **Autenticação (#11).** A pesquisa de autenticação aponta dois caminhos para a sessão chegar ao Python: tabela de sessão compartilhada ou JWT validado por JWKS. Ela nota que a identidade de quem olha precisa chegar ao Python também nas chamadas feitas pelo servidor do Next.js ([pesquisa](https://github.com/ThiagoPanini/lowprofile/blob/research/autenticacao-identidade/docs/research/autenticacao-identidade.md)).
- **Cloudflare.** A Cloudflare não põe HTML nem JSON em cache sem Cache Rule e limita o upload pelo proxy a 100 MB ([pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md)).
- **Coolify (#13).** Uma aplicação por serviço mantém rolling update e deploy seletivo, e durante a troca duas versões do código convivem ([pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md)). Consequência para o contrato na seção 1.2.

## 3. Mutação e erro

### 3.1 Server Actions: o que a documentação afirma

1. **São POST públicos.** "A Server Action runs as a POST request against the page that invokes it [...] the route is reachable to anyone who can send the same POST. Treat every action as an untrusted entry point". Autenticação e autorização precisam ser refeitas dentro de cada ação ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#security)).
2. **Uma ida e volta carrega dado e UI.** Quando a ação chama `updateTag`, `revalidatePath` ou `refresh`, a mesma resposta traz o retorno da ação e a rota já re-renderizada: "Your application code does not need a follow-up fetch" ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#a-single-response-carries-data-and-ui)). `updateTag` só existe em Server Action e dá leitura da própria escrita.
3. **Despacho sequencial por cliente.** "Next.js dispatches Server Actions one at a time per client"; não dá para paralelizar com `Promise.all`. Por isso não servem para leitura: "Using them for data fetching introduces sequential execution" ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#sequential-dispatch-on-the-client), [BFF](https://nextjs.org/docs/app/guides/backend-for-frontend#server-actions)).
4. **Corpo limitado a 1 MB.** Padrão de 1 MB, ajustável em `experimental.serverActions.bodySizeLimit`; a opção segue experimental ([serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions#bodysizelimit)).
5. **Proteção de CSRF embutida.** Só POST, e o `Origin` é comparado com `Host` ou `X-Forwarded-Host`; atrás de proxy reverso não é preciso configurar nada "as long as the proxy forwards the public host in `x-forwarded-host`" ([serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions#allowedorigins)).
6. **IDs de ação mudam a cada deploy.** Um cliente com o build anterior pode chamar um ID que não existe mais e recebe "Failed to find Server Action"; a documentação pede deploy gradual e tratar o erro como caminho de nova tentativa ([Server Actions, Deployment](https://nextjs.org/docs/app/guides/server-actions#deployment-considerations)).
7. **O retorno é serializado para o cliente.** "Only return what the UI needs, not raw database records" ([Data Security](https://nextjs.org/docs/app/guides/data-security#controlling-return-values)).

### 3.2 Erro esperado contra exceção

- **Erro esperado vira valor de retorno.** "avoid using try/catch blocks and throw errors. Instead, model expected errors as return values", lido com `useActionState`; em Server Component, o resultado do `fetch` decide entre renderizar mensagem ou redirecionar ([Error Handling](https://nextjs.org/docs/app/getting-started/error-handling#handling-expected-errors)).
- **Exceção não capturada vai para o error boundary** (`error.tsx`) ([Error Handling](https://nextjs.org/docs/app/getting-started/error-handling#handling-uncaught-exceptions)).

### 3.3 Como o modelo de erro do backend chega à interface

Hábito do dono (hipótese a validar): a skill `panlabs-python-standards` fixa que toda resposta de erro é `application/problem+json` (RFC 9457), com a lista estruturada na extensão `errors` como `FieldError(field, code)`, `field` em camelCase, `code` de vocabulário fechado, `detail` em inglês voltado ao consumidor da API e a copy de produto escrita pela borda de interface (arquivo `references/04-modelo-de-erro.md` da skill).

(a preencher: RFC 9457, formato padrão de erro do FastAPI, como o gerador tipa o erro)

## 4. Upload e tempo real

Fatos já apurados:

- Server Action: corpo de 1 MB por padrão (seção 3.1, item 4).
- `proxy.ts`: corpo truncado em 10 MB sem erro (seção 2.1, item 11).
- Route Handler que repassa ao backend lê tudo em memória; para payload grande ou streaming a documentação manda usar rewrite (seção 2.1, item 9).
- Rewrite: `proxyTimeout` de 30 s por padrão e suporte a WebSocket (seção 2.1, item 10).
- Cloudflare: 100 MB por requisição de upload pelo proxy (seção 2.3).
- Em hospedagens que rodam Route Handler como função, "WebSockets won't work" ([BFF, Deployment environment](https://nextjs.org/docs/app/guides/backend-for-frontend#deployment-environment)); o lowprofile roda `next start` em contêiner, caso que essa ressalva não cobre.

(a preencher: URL pré-assinada, SSE no FastAPI, SSE e WebSocket na Cloudflare)

## 5. Sugestão

(a preencher)

## 6. O que muda outros tickets

(a preencher)

## 7. Sem fonte primária

(a preencher)
