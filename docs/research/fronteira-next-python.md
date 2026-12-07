Estado: concluída

# Fronteira entre Next.js e o backend Python

Pesquisa do ticket [#10](https://github.com/ThiagoPanini/lowprofile/issues/10) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

Pergunta: como o frontend Next.js conversa com o backend Python? Quatro itens: contrato, quem chama quem, mutação e erro, upload e tempo real.

Este documento informa e, no máximo, sugere. A decisão acontece no ticket de conversa que esta pesquisa desbloqueia ([#23](https://github.com/ThiagoPanini/lowprofile/issues/23)).

## Como ler

- **Fato**: afirmação conferida na fonte primária, com o link ao lado. Os textos do Next.js foram lidos na tag `v16.5.0` do repositório `vercel/next.js` (pasta `docs/`), que é a origem das páginas de `nextjs.org/docs`; os links apontam para a página publicada.
- **Hipótese**: inferência minha a partir dos fatos, marcada como tal.
- **Sem fonte primária**: o que não foi conferido está listado na seção 7. A pesquisa foi fechada com orçamento curto, e essa lista é longa de propósito.
- Números de repositório (issues abertas, PRs mesclados, último commit) foram medidos pela API do GitHub em 06/12/2026; versões e datas de publicação, pelo registro do npm no mesmo dia.
- Nada aqui foi executado: o projeto não tem código, então não há medição de latência nem teste de gerador contra um schema real.

## Resposta curta

1. **Contrato.** O OpenAPI gerado pelo backend continua sendo o caminho natural, mas o mercado de geradores mudou em 2026: `openapi-typescript`/`openapi-fetch` foi encerrado em setembro, e o Hey API, que a documentação do FastAPI ainda recomenda, está parado desde junho e quebra com TypeScript 7. Com manutenção comprovada sobram Orval e Kubb. O CI acusa contrato quebrado com quatro checagens que se completam: schema versionado sem divergência, cliente regenerado mais `tsc`, `oasdiff breaking` e Schemathesis.
2. **Quem chama quem.** A documentação do Next manda o Server Component buscar direto na origem (aqui, o Python pela rede interna), sem Route Handler no meio. O navegador pode chegar ao Python na mesma origem, porque o Coolify roteia por caminho (`lowprofile.dev/api`), o que elimina o CORS. Só o desenho em que tudo passa pelo servidor do Next mantém o Python fora da internet, e ele não comporta upload nem tempo real.
3. **Mutação e erro.** Server Action entrega dado e tela atualizada numa única ida e volta e já traz proteção de CSRF, mas é sequencial por cliente, limita o corpo a 1 MB, exige uma função escrita à mão por mutação e obriga a converter o erro em valor de retorno. Na chamada direta, o `problem+json` do backend chega inteiro e tipado pelo cliente gerado. Em qualquer desenho, exceção lançada no servidor do Next chega ao navegador com mensagem genérica em produção.
4. **Upload e tempo real.** Os bytes do upload não devem passar pelo Next: 1 MB em Server Action, truncamento silencioso em 10 MB quando existe `proxy.ts`, e leitura em memória no Route Handler. Pela Cloudflare, o teto é 100 MB por requisição nos planos Free e Pro. Para eventos ao vivo, o FastAPI tem SSE nativo desde a 0.135.0, com ping a cada 15 s.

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
| oasdiff | 1.42.0 | 04/12/2026 | [releases](https://github.com/oasdiff/oasdiff/releases) |
| Schemathesis | 4.35.0 | 04/12/2026 | [releases](https://github.com/schemathesis/schemathesis/releases) |

O app de referência do dono (`~/workspaces/minimal-me/apps/web`) está em `next ^16.4.6`, `react ^19.3.1` e `typescript ^7.0.2`, com `output: "export"` e sem backend. Ele não traz hábito para a fronteira; o que ele traz é o TypeScript 7, que pesa na escolha do gerador (seção 1.1).

## 1. Contrato

### 1.1 Geradores de cliente TypeScript a partir do OpenAPI: quem está vivo

Este é o achado que mais muda o quadro: dos geradores mais usados, dois perderam manutenção em 2026.

| Ferramenta | Estado em 06/12/2026 | Evidência |
|---|---|---|
| **openapi-typescript + openapi-fetch + openapi-react-query** | **Encerrado.** Em modo de manutenção desde 19/09/2026, sem atualização alguma, nem de segurança. O autor pede migração para outro projeto e recusa passar o projeto adiante. Última versão em 11/02/2026. | "openapi-typescript is in maintenance mode and won't be getting any more updates. Please migrate to another project" ([issue #2874](https://github.com/openapi-ts/openapi-typescript/issues/2874)); aviso no README desde 29/11/2026 ([PR #2888](https://github.com/openapi-ts/openapi-typescript/pull/2888)) |
| **Hey API (`@hey-api/openapi-ts`)** | **Parado, sem anúncio de fim.** Última versão estável em 22/06/2026, ainda 0.x. Desde 01/09/2026: 1 commit na `main` (um bump de dependência em 30/09) e 1 PR mesclado. Há 571 issues e 113 PRs abertos, e o PR de release está aberto desde 23/06/2026. O mantenedor declara ser o único em tempo integral e que o limite é financiamento. A pergunta "Is the project abandoned?", de 17/11/2026, segue sem resposta dele. **Quebra com TypeScript 7** (`TypeError: Cannot read properties of undefined (reading 'AnyKeyword')`), em issue aberta e fixada desde 09/07/2026; o `peerDependencies` declara `typescript >=5.5.3 \|\| >=6.0.0`. | [Repositório](https://github.com/hey-api/hey-api) (renomeado de `hey-api/openapi-ts`), [issue #4379](https://github.com/hey-api/hey-api/issues/4379), [discussão #4505](https://github.com/hey-api/hey-api/discussions/4505), [issue #4235](https://github.com/hey-api/hey-api/issues/4235), [PR #4149](https://github.com/hey-api/hey-api/pull/4149), [npm](https://www.npmjs.com/package/@hey-api/openapi-ts) |
| **Orval** | **Ativo.** 8.52.0 em 05/12/2026, quatro versões entre 22/11 e 05/12. Desde 01/09/2026, 469 PRs mesclados; 15 issues e 3 PRs abertos. Quatro contribuidores humanos com mais de 100 commits. Não declara o pacote `typescript` em `dependencies` nem em `peerDependencies`. Exige Node >= 22.18. | [Repositório](https://github.com/orval-labs/orval), [releases](https://github.com/orval-labs/orval/releases), [npm](https://www.npmjs.com/package/orval) |
| **Kubb** | **Ativo.** 5.33.1 em 05/12/2026, várias versões por semana. Desde 01/09/2026, 758 PRs mesclados; 5 issues e 2 PRs abertos. Concentrado num mantenedor (5.880 commits; os seguintes na lista de contribuidores são contas de agentes e bots). Exige Node >= 22.22. | [Repositório](https://github.com/kubb-labs/kubb), [npm](https://www.npmjs.com/package/@kubb/core) |
| **OpenAPI Generator (`typescript-fetch`)** | Ativo (7.28.0 em 26/11/2026). É ferramenta Java, com 5.919 issues e PRs abertos. | [Repositório](https://github.com/OpenAPITools/openapi-generator) |

Dois contrastes que valem registro:

- A documentação do FastAPI ainda aponta para a ferramenta parada: "For TypeScript clients, Hey API is a purpose-built solution", e o exemplo usa `npx @hey-api/openapi-ts`. O Orval não é citado ([FastAPI, Generating SDKs](https://fastapi.tiangolo.com/advanced/generate-clients/)).
- **Hipótese:** em dezembro de 2026, quem começa do zero com TypeScript 7 tem duas opções com manutenção comprovada, Orval e Kubb. Adotar o Hey API agora é apostar na volta de um mantenedor único; adotar o `openapi-typescript` é aceitar um pacote congelado.

### 1.2 Qualidade dos tipos

Só a documentação do Orval foi lida; o site do Kubb não devolveu conteúdo à ferramenta de leitura (seção 7).

- **Saídas.** A opção `client` aceita, entre outros, `fetch`, `react-query`, `swr`, `zod`, `axios`, `hono` e `mcp`; nos clientes de query, `httpClient` tem `fetch` como padrão ([referência de saída](https://orval.dev/docs/reference/configuration/output)).
- **Status na resposta.** A função gerada devolve um objeto com `data` e `status` (e `headers` no modo de runtime compartilhado). `includeHttpResponseReturnType` vem `true` ("Include HTTP status in return type"). `forceSuccessResponse` vem `false` e, ligado, faz "Throw on error responses instead of returning them" ([referência de saída](https://orval.dev/docs/reference/configuration/output), [guia de fetch](https://orval.dev/docs/guides/fetch)).
- **Erro tipado por status.** O guia mostra o tipo de resposta como mapa de status para corpo, `ResponseOf<{ 200: Pets; default: Error }>`, e o acesso a um status específico com `StatusOf<listPetsResponse, 404>['data']` ([guia de fetch](https://orval.dev/docs/guides/fetch)). O corpo de erro declarado no OpenAPI chega ao TypeScript.
- **Validação em runtime.** `runtimeValidation` vem `false`: "Enable runtime validation for fetch client responses, through Zod by default". Os schemas Zod saem com `schemas: { type: 'zod' }` ou com o cliente `zod` ([referência de saída](https://orval.dev/docs/reference/configuration/output)).
- **Dois endereços, um build.** `baseUrl: { runtime: 'process.env.API_BASE_URL' }` embute a expressão na URL, de modo que o mesmo código chame hosts diferentes em runtime. Um `mutator` troca a função de `fetch` por uma do projeto ([guia de fetch](https://orval.dev/docs/guides/fetch)). **Hipótese:** é no `mutator` que entram o repasse do cookie nas chamadas de servidor e as opções de cache do Next.
- **Mocks.** `mock` com `type: 'msw'` gera handlers do MSW, com a opção `generateEachHttpStatus` ([referência de saída](https://orval.dev/docs/reference/configuration/output)).

### 1.3 Fluxo no monorepo e no CI

O que cada peça faz, conforme a própria documentação:

- **`operationId` decide o nome das funções geradas.** O FastAPI monta o ID padrão com nome da função, caminho e método, o que gera nomes longos; `generate_unique_id_function` troca a regra (o exemplo usa `f"{route.tags[0]}-{route.name}"`), e os clientes costumam separar o código por tag. O gerador lê o schema de uma URL (`/openapi.json` do app rodando) ou de um arquivo ([FastAPI, Generating SDKs](https://fastapi.tiangolo.com/advanced/generate-clients/)).
- **oasdiff compara dois schemas e reprova mudança que quebra cliente.** `oasdiff breaking <base> <revisão>` lista "only the changes that break existing API clients"; "`--fail-on ERR` exits with return code 1 when there is an error". `ERR` é quebra certa, `WARN` é a que "cannot be confirmed from the spec". Aceita revisão do Git como entrada e tem GitHub Action própria ([README](https://github.com/oasdiff/oasdiff), [breaking changes](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md)).
- **Schemathesis testa o backend contra o próprio schema.** Ele "automatically generates property-based tests from OpenAPI and GraphQL schemas" e pega "server errors, schema violations, and validation gaps that hand-written tests miss". Roda por CLI ou `pytest` e cobre OpenAPI 2.0, 3.0, 3.1 e 3.2 ([documentação](https://schemathesis.readthedocs.io/en/stable/)).
- **Duas versões convivem no deploy.** No Coolify, durante o rolling update, a versão antiga e a nova do código rodam ao mesmo tempo ([pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md)). O Next tem o mesmo problema do lado dele e oferece `deploymentId` para a divergência de versão ([Self-hosting](https://nextjs.org/docs/app/guides/self-hosting#deployment-identifier)).

**Hipótese (composição das peças).** Quatro checagens, cada uma cobrindo um buraco que a anterior deixa:

| # | Checagem no CI | O que acusa |
|---|---|---|
| 1 | Exportar o `openapi.json` do backend e falhar se ele difere do arquivo versionado no repo | Backend mudou a API e não atualizou o contrato |
| 2 | Regenerar o cliente a partir do arquivo versionado, falhar se difere do que está no repo e rodar `tsc` no frontend | Frontend usa campo ou operação que deixou de existir: o erro aparece no ponto de uso, que é o que um agente precisa para corrigir |
| 3 | `oasdiff breaking --fail-on ERR` entre o schema da `main` e o do PR | Mudança que compila nos dois lados mas quebra o cliente da versão anterior, ainda no ar durante o rolling update |
| 4 | Schemathesis contra o backend | Resposta real que não bate com o schema declarado, inclusive corpo de erro |

Com o schema e o cliente gerado versionados, o diff do contrato aparece no PR e o build do `web` não depende de subir o backend. O custo é o arquivo gerado no repo.

### 1.4 Alternativas ao cliente gerado

- **Tipos escritos à mão.** Sem dependência de gerador, mas o CI só acusa divergência se houver teste de contrato escrito para isso (hipótese).
- **Gerador congelado.** O autor do `openapi-typescript` afirma que "Published versions will continue to work indefinitely" ([PR #2888](https://github.com/openapi-ts/openapi-typescript/pull/2888)); não haverá correção para TypeScript 7 nem de segurança.
- **GraphQL, gRPC/Connect e tRPC** não foram investigados nesta pesquisa (seção 7).

## 2. Quem chama quem

### 2.1 O que a documentação do Next.js 16.5 afirma

1. **O Next.js não substitui um backend.** "Next.js backend capabilities are not a full backend replacement. They serve as an API layer" ([Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend)).
2. **API HTTP externa é um dos três modos previstos.** O guia de segurança lista três abordagens de dado e indica "External HTTP APIs" quando "Separate backend teams use other languages or manage APIs independently", com modelo Zero Trust; o exemplo lê o cookie com `cookies()` e o repassa no `fetch` ao backend ([Data Security](https://nextjs.org/docs/app/guides/data-security#external-http-apis)).
3. **Server Component busca na origem.** "Fetch data in Server Components directly from its source, not via Route Handlers"; passar por Route Handler do próprio Next "is slower due to the extra HTTP round trip" e quebra o build em página pré-renderizada ([BFF, Caveats](https://nextjs.org/docs/app/guides/backend-for-frontend#caveats)). Para o lowprofile, a origem é o Python.
4. **`fetch` no servidor não guarda nada por padrão.** O padrão é `auto no cache`. O cache é opt-in (`cache: 'force-cache'`, `next.revalidate`, `next.tags`) e vale inclusive para requisições com `authorization` ou `cookie`; a chave inclui URL, método, cabeçalhos e corpo. `GET` iguais são memoizados dentro de um mesmo render ([fetch](https://nextjs.org/docs/app/api-reference/functions/fetch)).
5. **Cache Components é o modelo atual.** Apps novos do `create-next-app` vêm com `cacheComponents` e `partialPrefetching` ligados; `use cache` guarda o retorno de uma função assíncrona, com `cacheLife` e `cacheTag` ([Caching](https://nextjs.org/docs/app/getting-started/caching)).
6. **Numa instância única, o cache funciona sem configuração.** "This works automatically for a single self-hosted `next start` instance with persistent local disk"; várias instâncias pedem `cacheHandler` compartilhado e coordenação de tags ([Self-hosting](https://nextjs.org/docs/app/guides/self-hosting#caching-and-isr), [How revalidation works](https://nextjs.org/docs/app/guides/how-revalidation-works)). Os caches são por deploy: "A new deploy starts fresh" ([Caching](https://nextjs.org/docs/app/getting-started/caching#where-cached-content-is-stored)).
7. **Invalidar por tag pode partir de fora.** `revalidateTag` roda em Server Functions e em Route Handlers; `revalidateTag(tag, { expire: 0 })` é o caso em que "A webhook or external system requires immediate expiration". Chamado de Route Handler, invalida o cache do servidor "without immediately refreshing an open page's client cache" ([revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag), [Client-side data fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching#coordinate-mutations)).
8. **Busca no cliente é caso previsto, com biblioteca.** Para dado que depende de API do navegador ou de polling, "use community libraries like swr or react-query". O Next tem guia de TanStack Query com dado inicial vindo do Server Component e descreve três camadas de cache a coordenar: servidor do Next, rotas no cliente e a biblioteca ([BFF, Caveats](https://nextjs.org/docs/app/guides/backend-for-frontend#caveats), [Client-side data fetching](https://nextjs.org/docs/app/guides/client-side-data-fetching), [TanStack Query](https://nextjs.org/docs/app/guides/client-side-data-fetching/tanstack-query)).
9. **Encaminhar o navegador ao backend pelo Next.** O guia indica `rewrites` ou `proxy`; Route Handler só quando há validação, credencial ou transformação. O exemplo de Route Handler lê tudo em memória: "For large payloads or streaming responses, use rewrites instead" ([BFF, Proxying to a backend](https://nextjs.org/docs/app/guides/backend-for-frontend#proxying-to-a-backend), [rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites#rewriting-to-an-external-url)).
10. **Limites do rewrite, no código.** O rewrite para URL externa usa `httpxy` com `proxyTimeout` de 30 s por padrão (ajustável em `experimental.proxyTimeout`), `ws: true`, e injeta `x-forwarded-host` ([`proxy-request.ts` na v16.5.0](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/lib/router-utils/proxy-request.ts)). A opção não tem página de documentação.
11. **`proxy.ts` (o antigo middleware) bufferiza o corpo.** Com `proxy` no projeto, o Next guarda o corpo da requisição em memória até 10 MB; acima disso o corpo é truncado, com aviso no log e **sem erro para o cliente** ([proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize)).
12. **Página dinâmica sai com `Cache-Control: private`**; página totalmente pré-renderizada sai `public` ([Self-hosting](https://nextjs.org/docs/app/guides/self-hosting#usage-with-cdns)).
13. **Robôs limitados a HTML renderizam na hora.** Com Cache Components, esses crawlers pulam a casca pré-renderizada e a página é renderizada dinamicamente; se o dado não estiver disponível em tempo de requisição, o robô recebe erro 500 ([Caching](https://nextjs.org/docs/app/getting-started/caching#bots-and-crawlers)). Para o Perfil público: o Python precisa responder ao servidor do Next sempre que um robô pedir a página.

### 2.2 Fatos fora do Next que pesam

- **Coolify roteia por caminho.** "Path-based routes let several resources share one hostname"; "More specific paths take priority over the root route". Por padrão o prefixo é removido antes do repasse ("By default, Coolify strips the configured prefix"); a opção "Keep paths as-is" o mantém ([Coolify, Domains](https://coolify.io/docs/core/networking/domains)). Dá para servir o Next em `lowprofile.dev` e o Python em `lowprofile.dev/api`, na mesma origem.
- **CORS só existe entre origens diferentes.** Com o Python em `api.lowprofile.dev`: `Content-Type: application/json` fica fora da lista de tipos de requisição simples, logo cada chamada JSON passa por preflight; com cookie, o servidor "must not specify the `*` wildcard" e precisa de `Access-Control-Allow-Credentials: true`; o cache do preflight é de 5 s por padrão e cada navegador impõe um teto próprio ([MDN, CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)).
- **Cloudflare.** HTML e JSON não entram no cache sem Cache Rule; upload pelo proxy limitado a 100 MB (Free e Pro) ou 200 MB (Business); leitura do proxy com timeout de 125 s e escrita com 30 s ([pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md), [erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/), [limites de conexão](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)).
- **Autenticação (#11).** A pesquisa de autenticação aponta dois caminhos para a sessão chegar ao Python, tabela de sessão compartilhada ou JWT validado por JWKS, e nota que a identidade de quem olha precisa chegar ao Python também nas chamadas feitas pelo servidor do Next.js ([pesquisa de autenticação](https://github.com/ThiagoPanini/lowprofile/blob/research/autenticacao-identidade/docs/research/autenticacao-identidade.md)).

### 2.3 Os três desenhos, lado a lado

As células combinam os fatos de 2.1 e 2.2; o que é inferência está marcado com (H).

| | **A. Só o servidor do Next chama o Python** | **B. Navegador chama o Python direto** | **C. Os dois** |
|---|---|---|---|
| Como funciona | Leitura por Server Component; mutação por Server Action; Python sem rota pública | Server Component só para a primeira renderização; o resto é o cliente gerado no navegador | Leitura para renderizar pelo servidor do Next, na rede interna; o que nasce de interação no navegador vai direto ao Python |
| Cache | Toda leitura passa pelo cache do Next (`use cache`, tags). `updateTag` na Server Action dá leitura da própria escrita numa ida e volta | Cache do navegador pela biblioteca. Mutação direta não invalida o cache do servidor do Next: alguém precisa chamar um Route Handler com `revalidateTag` | Igual a B para o que o navegador muda; igual a A para o que o servidor lê |
| Latência | Toda interação faz navegador, Next e Python. O salto Next→Python fica na mesma VPS (H: pequeno perto do salto pela internet). Server Actions entram em fila por cliente | Um salto a menos e requisições em paralelo | Como B nas interações, como A na renderização |
| CORS | Não existe | Não existe em `lowprofile.dev/api`; existe, com preflight e credenciais, em `api.lowprofile.dev` | Igual a B |
| Exposição do backend | Python só na rede interna (H: mesma rede de destino do Coolify). O Next continua sendo entrada pública e toda Server Action é um POST aberto | Python público atrás da Cloudflare: autenticação, CSRF e limite de taxa por conta dele (H) | Igual a B |
| Identidade | O Next repassa a identidade em toda chamada | O navegador manda o cookie; o Next repassa nas chamadas de servidor | Igual a B |
| Upload e tempo real | Não cabem (1 MB, 10 MB, memória): exigem uma exceção ao desenho | Cabem, dentro dos limites da Cloudflare | Cabem |
| Código escrito à mão | Uma Server Action por mutação, mais a conversão de erro | Nenhuma camada entre a tela e o cliente gerado | Como B |

Uma consequência que vale para os três (hipótese): os Pilares são alimentados por Integrações que o backend sincroniza. Dado que muda no Python sem passar por tela nenhuma só chega a uma página em cache se o Python avisar o Next (Route Handler com `revalidateTag`) ou se a página tiver validade curta (`cacheLife`). A invalidação que parte do backend é necessária mesmo no desenho A.

## 3. Mutação e erro

### 3.1 Server Actions: o que a documentação afirma

1. **São POST públicos.** "the route is reachable to anyone who can send the same POST. Treat every action as an untrusted entry point"; autenticação e autorização são refeitas dentro de cada ação ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#security)).
2. **Uma ida e volta carrega dado e UI.** Quando a ação chama `updateTag`, `revalidatePath` ou `refresh`, a mesma resposta traz o retorno e a rota re-renderizada: "Your application code does not need a follow-up fetch". `updateTag` só existe em Server Action ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#a-single-response-carries-data-and-ui)).
3. **Despacho sequencial por cliente.** "Next.js dispatches Server Actions one at a time per client". Por isso não servem para leitura: "Using them for data fetching introduces sequential execution" ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#sequential-dispatch-on-the-client), [BFF](https://nextjs.org/docs/app/guides/backend-for-frontend#server-actions)).
4. **Corpo limitado a 1 MB**, ajustável em `experimental.serverActions.bodySizeLimit`, opção que segue experimental ([serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions#bodysizelimit)).
5. **Proteção de CSRF embutida.** Só POST, e o `Origin` é comparado com `Host` ou `X-Forwarded-Host`; atrás de proxy reverso nada precisa ser configurado "as long as the proxy forwards the public host in `x-forwarded-host`" ([serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions#allowedorigins)).
6. **IDs de ação mudam a cada deploy.** Cliente com o build anterior pode receber "Failed to find Server Action"; a documentação pede deploy gradual e tratar o erro como caminho de nova tentativa ([Server Actions](https://nextjs.org/docs/app/guides/server-actions#deployment-considerations)).
7. **O retorno é serializado para o cliente**: "Only return what the UI needs, not raw database records" ([Data Security](https://nextjs.org/docs/app/guides/data-security#controlling-return-values)).

### 3.2 Server Action contra chamada direta

| | Server Action chamando o Python | Chamada direta com o cliente gerado |
|---|---|---|
| Onde roda o cliente gerado | No servidor do Next | No navegador |
| Tela depois da mutação | Retorno e rota re-renderizada na mesma resposta | A biblioteca invalida o próprio cache; cache do servidor do Next pede `revalidateTag` à parte |
| Concorrência | Uma por vez por cliente | Paralela |
| CSRF | Checagem de `Origin` pelo Next | Por conta do backend (H) |
| Tamanho do corpo | 1 MB por padrão | Limite do backend e da Cloudflare |
| Erro esperado | Precisa virar valor de retorno, lido com `useActionState` | Corpo do erro chega como dado tipado |
| Deploy | IDs trocam; cliente antigo falha até recarregar | Contrato HTTP continua válido se o `oasdiff` não acusar quebra (H) |
| Código à mão | Uma função por mutação | Nenhum além do uso do cliente |

### 3.3 Como o modelo de erro do backend chega à interface

- **O padrão.** A RFC 9457, "Problem Details for HTTP APIs" (julho de 2023), "obsoletes RFC 7807" e usa o tipo de mídia `application/problem+json`. Os membros são `type`, `status`, `title`, `detail` e `instance`; extensões são permitidas, e "Clients consuming problem details MUST ignore any such extensions that they don't recognize". O exemplo da própria RFC traz um array `errors` com `detail` e `pointer` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)).
- **O hábito do dono** (hipótese a validar, conforme o mapa): a skill `panlabs-python-standards` fixa `problem+json` em toda resposta de erro, com a lista na extensão `errors` como `FieldError(field, code)`, `field` em camelCase, `code` de vocabulário fechado, `detail` em inglês para o consumidor da API e a copy de produto escrita pela borda de interface (`references/04-modelo-de-erro.md`). **Segue válido**: é uso conforme do mecanismo de extensão da RFC. A diferença para o exemplo da RFC é de forma (`field` e `code` no lugar de `pointer` e `detail`), não de conformidade.
- **O FastAPI não faz isso sozinho.** O corpo padrão é `{"detail": "..."}` para `HTTPException` e `{"detail": [{"loc": ..., "msg": ..., "type": ...}]}` para erro de validação; a página de tratamento de erros não cita RFC 9457. Os dois handlers são substituíveis com `@app.exception_handler(...)` ([FastAPI, Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)). Para o erro chegar tipado ao frontend, o schema do `problem+json` precisa estar declarado no OpenAPI, e é a checagem 4 da seção 1.3 que garante que o corpo real bate com o declarado (hipótese).
- **No cliente gerado.** O Orval devolve `status` junto do `data` por padrão e tipa o corpo por status (seção 1.2). Quem chama ramifica pelo `status` e lê `errors` com tipo.
- **No servidor do Next, exceção não carrega o erro do backend.** Em produção, "Errors forwarded from Server Components show a generic message with an identifier", o `error.digest`, para não vazar detalhe ([error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)). A orientação é tratar o esperado como dado: "model expected errors as return values" em Server Function, e renderização condicional sobre a resposta em Server Component; só o inesperado vai para o `error.tsx` ([Error Handling](https://nextjs.org/docs/app/getting-started/error-handling#handling-expected-errors)).
- **A copy.** Com `code` declarado como enum no OpenAPI, o tipo gerado vira uma união, e um mapa `code → mensagem` em pt-BR no frontend deixa de compilar quando o backend cria um código novo (hipótese; depende de o gerador emitir a união).

## 4. Upload e tempo real

### 4.1 Caminhos do upload de mídia

| Caminho | Limite ou comportamento | Fonte |
|---|---|---|
| Server Action | 1 MB por padrão; o corpo passa pelo processo do Next | [serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions#bodysizelimit) |
| Route Handler do Next repassando ao Python | O exemplo oficial lê requisição e resposta inteiras em memória; para payload grande, "use rewrites instead" | [BFF](https://nextjs.org/docs/app/guides/backend-for-frontend#proxying-to-a-backend) |
| Qualquer rota do Next com `proxy.ts` no projeto | Corpo truncado em 10 MB, sem erro | [proxyClientMaxBodySize](https://nextjs.org/docs/app/api-reference/config/next-config-js/proxyClientMaxBodySize) |
| Rewrite do Next para o Python | `proxyTimeout` de 30 s por padrão | [código](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/lib/router-utils/proxy-request.ts) |
| Navegador direto no Python, pela Cloudflare | 100 MB por requisição (Free e Pro), 200 MB (Business); acima disso, erro 413. A Cloudflare sugere dividir o upload em partes ou tirar o registro do proxy | [erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) |
| Navegador direto no armazenamento de objetos, com URL pré-assinada emitida pelo Python | Não conferido nesta pesquisa; é assunto do ticket #6 | seção 7 |

Leitura (hipótese): os caminhos que passam pelo Next são os mais apertados e um deles falha em silêncio. Para foto, o caminho direto ao Python cabe nos 100 MB. Para vídeo, só o envio em partes ou o envio direto ao armazenamento escapa do teto da Cloudflare. Em qualquer dos casos, o que entra no contrato OpenAPI são as chamadas JSON em volta do upload (pedir destino, confirmar), e não o transporte dos bytes.

### 4.2 Eventos ao vivo, se forem necessários

O mapa ainda não decidiu se algo é em tempo real ("Sincronização das Integrações", em "Not yet specified").

- **SSE nativo no FastAPI.** "Added in FastAPI 0.135.0": `EventSourceResponse` e `ServerSentEvent`, de `fastapi.sse`. Sem configuração, ele envia um comentário de `ping` a cada 15 s quando não há mensagem, define `Cache-Control: no-cache` e `X-Accel-Buffering: no`. O `Last-Event-ID` é lido como cabeçalho para retomar o fluxo ([FastAPI, Server-Sent Events](https://fastapi.tiangolo.com/tutorial/server-sent-events/)).
- **Cloudflare.** "WebSockets are supported on all Cloudflare plans"; conexão WebSocket sem tráfego é fechada depois de um tempo que a página não informa, e ela recomenda heartbeat ([WebSockets](https://developers.cloudflare.com/network/websockets/)). O tempo de leitura do proxy é de 125 s ([limites de conexão](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)). **Hipótese:** o ping de 15 s do FastAPI mantém o SSE abaixo desse limite; a página da Cloudflare não fala de SSE.
- **Com o Next no meio.** O rewrite repassa WebSocket (`ws: true`) e tem `proxyTimeout` de 30 s ([código](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/server/lib/router-utils/proxy-request.ts)). A ressalva de que "WebSockets won't work" vale para hospedagem que roda Route Handler como função ([BFF](https://nextjs.org/docs/app/guides/backend-for-frontend#deployment-environment)), o que não é o caso de `next start` em contêiner.
- **No gerador.** O Orval tem trabalho recente de SSE no cliente `fetch` ([PR #4696](https://github.com/orval-labs/orval/pull/4696), de 06/12/2026); a documentação do recurso não foi lida.

## 5. Sugestão

Uma só, e a decisão é do dono, no #23.

**Desenho C com uma regra única de roteamento:** o que é lido para renderizar página vai do servidor do Next ao Python pela rede interna; o que nasce de interação no navegador (mutações do Painel, upload, eventos) vai direto ao Python em `lowprofile.dev/api`, roteado por caminho no Coolify, na mesma origem. Contrato por OpenAPI com schema e cliente versionados no repo, cliente gerado pelo Orval, e as quatro checagens da seção 1.3 no CI. Server Actions ficam fora do caminho padrão.

- **Por que reduz o custo:** um cliente gerado serve os dois ambientes; não há função escrita à mão entre a tela e o backend; o erro do backend chega tipado por um caminho só; não há CORS; upload e tempo real não viram exceção ao desenho.
- **O que ela custa:** o Python fica público e passa a responder por CSRF e limite de taxa; perde-se a ida e volta única do `updateTag`, e a invalidação do cache do Next vira uma chamada do Python a um Route Handler; entra uma biblioteca de dados no navegador (assunto do #9).
- **O que a derruba:** o dono preferir o Python fora da internet (desenho A, aceitando as funções à mão e um caminho à parte para upload); o Orval falhar num teste com o schema real e TypeScript 7, que esta pesquisa não fez; a decisão de autenticação (#21) pedir um desenho de cookie que não funcione em mesma origem.

## 6. O que muda outros tickets

- **#9 e #23 (frontend).** TypeScript 7 exclui o Hey API hoje. Se a chamada direta entrar, entra uma biblioteca de dados no navegador (o Next documenta SWR e TanStack Query). Cache Components já é o padrão de app novo.
- **#7 e #22 (backend).** O framework precisa emitir OpenAPI com `operationId` estável (no FastAPI, `generate_unique_id_function`) e declarar o `problem+json` como resposta de erro, porque o padrão do FastAPI é outro. A documentação do FastAPI recomenda um gerador que está parado. O FastAPI tem SSE nativo desde a 0.135.0.
- **#11 e #21 (autenticação).** Em mesma origem (`/api` por caminho), um cookie só serve Next e Python, sem CORS. Em subdomínio, entram preflight, credenciais explícitas e o domínio do cookie. A proteção de CSRF das Server Actions não cobre chamada direta ao Python.
- **#12, #15 e #24 (monorepo e CI).** As quatro checagens da seção 1.3; schema e cliente gerado versionados; Node >= 22.18 para o Orval (>= 22.22 para o Kubb).
- **#13 e #27 (deploy).** Roteamento por caminho no Coolify, com a escolha entre remover ou manter o prefixo `/api`. Duas versões convivendo no rolling update tornam o `oasdiff` um portão obrigatório. Se houver Server Actions, o proxy precisa repassar `X-Forwarded-Host`.
- **#6 e #20 (mídia).** Os bytes não devem passar pelo Next. O teto de 100 MB da Cloudflare decide entre upload simples ao Python e envio em partes ou direto ao armazenamento.
- **Mapa, "Sincronização das Integrações".** Dado sincronizado pelo backend exige invalidação que parte do Python (Route Handler com `revalidateTag`) ou validade curta nas páginas.

## 7. Sem fonte primária

Itens que esta pesquisa não conferiu na fonte, ou conferiu só em parte:

- **Kubb:** plugins, versões de OpenAPI suportadas e comportamento com TypeScript 7. O site não devolveu conteúdo à ferramenta de leitura; só há as métricas de repositório e npm.
- **Orval:** a forma exata do tipo gerado para respostas de erro no cliente `fetch` (a união por status está descrita para o cliente Axios; para `fetch`, só os utilitários `ResponseOf` e `StatusOf`); o funcionamento com TypeScript 7 (o fato apurado é só a ausência de dependência do pacote `typescript`); o suporte a SSE; como passar `next: { tags }` pelo `mutator`.
- **Hey API:** o motivo da pausa e qualquer plano de retomada. Não há declaração do mantenedor.
- **oasdiff:** a cobertura das checagens em OpenAPI 3.1 (o documento específico não foi lido).
- **Schemathesis:** teste em processo contra app ASGI e existência de GitHub Action própria; se a checagem de conformidade cobre corpo de erro declarado.
- **FastAPI:** como exportar o `openapi.json` sem subir o servidor; a versão de OpenAPI emitida; se trocar o handler de validação muda o schema de erro documentado.
- **Outros frameworks Python** (Litestar e afins): geração de OpenAPI não conferida.
- **Next.js:** a semântica do `proxyTimeout` do rewrite (ociosidade ou tempo total) e se o buffer de 10 MB do `proxy.ts` vale para requisição reescrita; as restrições de `use cache` com `cookies()` (só a existência da seção foi vista). A documentação do React (`react.dev`) sobre Server Functions não foi lida; as afirmações vêm da documentação do Next.
- **Cloudflare:** comportamento com SSE e o tempo de ociosidade de WebSocket.
- **Coolify:** o nome interno pelo qual uma aplicação alcança outra na mesma rede (a pesquisa de deploy documenta a URL interna para bancos).
- **Upload direto ao armazenamento:** URL pré-assinada, envio em partes e protocolo tus não foram lidos aqui (ticket #6).
- **Navegador:** limites da API `EventSource` (cabeçalhos, credenciais).
- **Latência:** nenhum número medido; não há código nem ambiente.
- **Alternativas ao OpenAPI:** GraphQL, gRPC/Connect e tRPC não foram investigados.
