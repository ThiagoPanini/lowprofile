Estado: em andamento

# Frontend Next.js em 2026

Pesquisa do ticket [#9](https://github.com/ThiagoPanini/lowprofile/issues/9) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

Esta nota informa e, no máximo, sugere. A decisão é do dono e acontece no ticket de conversa que esta pesquisa desbloqueia (#23).

## Pergunta

Qual é o conjunto moderno para um frontend Next.js com o nível de acabamento que o lowprofile pede, em dezembro de 2026?

## Como ler

- Cada afirmação traz a fonte ao lado. Fonte primária é a documentação, a nota de versão ou o repositório de quem mantém a peça.
- "Verificado em" é a data em que a página foi lida nesta pesquisa.
- O que não teve fonte primária está na seção "Sem fonte", no fim.

## App de referência (hábito a validar)

Lido em `~/workspaces/minimal-me/apps/web` em 06/12/2026, sem alteração:

| Peça | Versão declarada | Onde |
| --- | --- | --- |
| Next.js | `^16.4.6` | `apps/web/package.json` |
| React e React DOM | `^19.3.1` | `apps/web/package.json` |
| TypeScript | `^7.0.2` | `apps/web/package.json` |
| Tailwind CSS (`@tailwindcss/postcss`) | `^4.3.5` | `apps/web/package.json` |
| React Compiler (`babel-plugin-react-compiler`) | `^1.0.0` | `apps/web/package.json` |
| Playwright (`@playwright/test`) | `^1.65.1` | `apps/web/package.json` |
| `@axe-core/playwright` | `^4.14.0` | `apps/web/package.json` |
| Lighthouse | `~13.6.0` | `apps/web/package.json` |
| Biome | `^2.6.8` | `package.json` da raiz |
| pnpm | `12.21.0` | `packageManager` da raiz |
| Node | `24.x` | `engines` da raiz |

Decisões e armadilhas que o app guarda:

- `output: "export"` com nginx; `cacheComponents: false` porque "o Cache Components não funciona com export estático" (`next.config.ts`).
- `reactCompiler: true` e `typedRoutes: true` (`next.config.ts`).
- Fora do export ficam Cache Components, Server Actions, `after()`, `proxy` e a otimização de imagem sob demanda (`CODING_STANDARDS.md`).
- Movimento sem biblioteca: CSS (`@keyframes`, `@custom-variant` de movimento), um script em linha com `IntersectionObserver` e um laço de `requestAnimationFrame` próprio; `<ViewTransition>` do React para o aviso (`app/globals.css`, `motion/`).
- Tema do Tailwind zerado (`--color-*: initial`) e preenchido só com tokens do sistema de design (`app/globals.css`).
- Testes só pela borda: Playwright contra a imagem que vai ao ar, com axe, Lighthouse e comparação visual; nenhum teste de unidade (`CODING_STANDARDS.md`, `playwright.config.ts`).

A diferença de fundo: o app de referência é export estático; o lowprofile precisa de renderização dinâmica, login e dados por pessoa.

## 1. Next.js: versão, renderização e cache

### 1.1 Versão estável e ritmo

- A estável atual é a **16.5.0**, publicada em 02/12/2026; a `canary` está em `16.6.0-canary.5`. Fonte: registro do npm (`npm view next dist-tags time`, lido em 06/12/2026) e [Next.js 16.5](https://nextjs.org/blog/next-16-5).
- Linha do tempo da 16, pelo registro do npm: 16.0 em 22/10/2025, 16.1 em 18/12/2025, 16.2 em 18/03/2026, 16.3 em 03/08/2026, 16.4 em 06/10/2026, 16.5 em 02/12/2026.
- O React que acompanha é o **19.3** (19.3.1 no npm, de 14/10/2026). "Next.js 16.4 ships with React 19.3, bringing stable View Transitions and Fragment Refs, the new `browser()` API, and more." Fonte: [Next.js 16.4](https://nextjs.org/blog/next-16-4#react-193).
- Mínimos: Node.js 20.9 e TypeScript 5.1; navegadores Chrome 111+, Firefox 111+ e Safari 16.4+. Fonte: [Installation](https://nextjs.org/docs/app/getting-started/installation).
- Há um programa formal de correções de segurança, com liberações mensais agendadas; a próxima está marcada para 15/12/2026. Fonte: [Upcoming Next.js December Security Release](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026) e [Next.js Security Release and Our Next Patch Release](https://nextjs.org/blog/next-security-release-program).
- Turbopack é o empacotador padrão de `dev` e de `build`, com cache em disco ligado por padrão nos dois desde a 16.3. Fonte: [Next.js 16.3](https://nextjs.org/blog/next-16-3#faster-builds).

### 1.2 O modelo recomendado: Cache Components

- Desde a 16.4, a recomendação oficial é uma só: "Starting with Next.js 16.4, we're excited to recommend Cache Components as the best choice for every Next.js app." O modelo "will become the default in Next.js 17". Fonte: [Next.js 16.4](https://nextjs.org/blog/next-16-4).
- Liga-se com duas chaves no `next.config.ts`: `cacheComponents: true` e `partialPrefetching: true`. O `create-next-app` já cria projetos novos com as duas. "Both features will be enabled everywhere in the next major release, and the options will be removed." Fonte: [Caching](https://nextjs.org/docs/app/getting-started/caching#enabling-cache-components).
- Como funciona, em quatro regras ([Caching: Prerendering](https://nextjs.org/docs/app/getting-started/caching#prerendering)):
  1. Tudo é dinâmico por padrão; nada é guardado em cache sem pedido explícito.
  2. `'use cache'` (com `cacheLife` e `cacheTag`) marca uma função ou um componente como guardável; o resultado entra na casca estática da rota.
  3. O que lê dado de requisição (`cookies()`, `headers()`, `params`, `searchParams`) ou busca dado sem cache precisa ficar dentro de `<Suspense>`; o fallback vai na casca e o conteúdo chega por streaming.
  4. A casca estática mais o streaming é o Partial Prerendering (PPR), "the default behavior with Cache Components".
- O build valida: um componente que não consegue terminar no prerender e não está em `<Suspense>` nem em `'use cache'` vira erro com a correção sugerida. Fonte: [Caching: Prerendering](https://nextjs.org/docs/app/getting-started/caching#prerendering).
- Três diretivas de cache ([use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache), [use cache: private](https://nextjs.org/docs/app/api-reference/directives/use-cache-private), [use cache: remote](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote)):

| Diretiva | Onde guarda | Pode ler `cookies()` | Serve para |
| --- | --- | --- | --- |
| `'use cache'` | memória do servidor (LRU) e casca estática | não; o valor entra por argumento | dado igual para todos, ou por chave explícita |
| `'use cache: private'` | só no navegador, pelo `stale` do `cacheLife` | sim | dado por pessoa, fora de qualquer cache de servidor |
| `'use cache: remote'` | handler externo (Redis, KV) | não | cache durável e compartilhado entre instâncias e deploys |

- Em servidor próprio, o cache em memória persiste entre requisições: "Self-hosted: Cache entries persist across requests. Control cache size with `cacheMaxMemorySize`." Fonte: [use cache: runtime caching considerations](https://nextjs.org/docs/app/api-reference/directives/use-cache#runtime-caching-considerations).
- Navegação: com Partial Prefetching, o roteador pré-busca a casca de cada rota; `<Link prefetch>` traz também o conteúdo em cache. A 16.4 trouxe `navigation()` e `prefetch()` para adiar partes, e a 16.5, `<Link prefetch="navigation">`. Fontes: [Next.js 16.4](https://nextjs.org/blog/next-16-4#excluding-content-from-a-prefetch), [Next.js 16.5](https://nextjs.org/blog/next-16-5#per-link-navigation-prefetching).
- Há ferramenta para não regredir: o painel Instant Insights no DevTools e o helper `instant()` de `@next/playwright`, que falha o teste quando a interface que deveria aparecer na hora deixa de aparecer. Fonte: [Next.js 16.3](https://nextjs.org/blog/next-16-3#playwright-test-helper).

### 1.3 Perfil público: SEO e preview de link

O que os documentos dizem para uma rota como `/@nick`, pública, com dado por Perfil e sem depender de quem visita:

- **Conteúdo do Perfil em `'use cache'`**, com `cacheTag` por Perfil, para invalidar quando a pessoa edita o Perfil ou quando uma Integração traz dado novo. `params` desconhecidos no build recebem uma casca reutilizável ("App Shell") e a página concreta é gerada na primeira visita e guardada: "A page you don't prerender serves an instant loading shell on its first visit, then upgrades to the fully prerendered page in the background." Fontes: [Next.js 16.3: Better ISR](https://nextjs.org/blog/next-16-3#better-incremental-static-regeneration-isr), [ISR with Cache Components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components).
- **Metadados e Open Graph** saem de `generateMetadata` e dos arquivos `opengraph-image.tsx` (imagem gerada com `ImageResponse`). Fontes: [Metadata and OG images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images), [opengraph-image](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image).
- **Robôs de preview recebem o `<head>` completo.** Os metadados podem chegar por streaming para navegadores, mas, para robôs que não executam JavaScript, "Next.js waits for `generateMetadata` before starting the response. The resulting metadata is available in the `<head>` tag." A lista padrão, lida no código da 16.5.0, inclui `facebookexternalhit`, `Twitterbot`, `LinkedInBot`, `Slackbot`, `Discordbot`, `WhatsApp`, `applebot`, `Bingbot` e os robôs do Google. Fontes: [generateMetadata: streaming metadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#streaming-metadata), [`html-bots.ts` na v16.5.0](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/shared/lib/router/utils/html-bots.ts). O Telegram (`TelegramBot`) não está na lista; `htmlLimitedBots` aceita uma expressão própria, que substitui a padrão. Fonte: [htmlLimitedBots](https://nextjs.org/docs/app/api-reference/config/next-config-js/htmlLimitedBots).
- **Com Cache Components, esses robôs pulam a casca**: "HTML-limited bots skip the prerendered shell and render the page dynamically so metadata can be placed in the `<head>`." Consequência documentada: todo dado de que a casca depende precisa existir também em tempo de requisição. Fonte: [Streaming: bots and crawlers](https://nextjs.org/docs/app/guides/streaming#cache-components).
- **Armadilha do 404.** Com streaming, o status `200` sai antes de a página saber se o Perfil existe. "If a `notFound()` fires mid-stream, Next.js cannot go back and change the status to `404`. Instead, it injects `<meta name="robots" content="noindex">`." E, com Cache Components: "To return a request-time `404`, use Proxy before the page renders." Fonte: [Streaming: the HTTP contract](https://nextjs.org/docs/app/guides/streaming#the-http-contract). Medido nesta pesquisa (seção 5.3): um nickname inexistente respondeu `200` com `noindex`, inclusive para `facebookexternalhit`.
- **Perfil privado** depende de quem visita, então não cabe em `'use cache'` compartilhado: a checagem de acesso lê a sessão e fica em `<Suspense>` ou em `'use cache: private'`. O desenho disso é do ticket de autenticação (#11); o guia oficial é [Authentication with Cache Components](https://nextjs.org/docs/app/guides/authentication-with-cache-components).

### 1.4 Painel logado

- Uma página que lê a sessão é dinâmica por natureza. No modelo novo isso não derruba a rota inteira: "Reading `cookies()` here doesn't opt-in the whole route into dynamic rendering, the way the previous rendering model did." A moldura do Painel (navegação, layout, esqueletos) vai na casca estática e o dado da pessoa chega por streaming. Fonte: [Caching: static, cached, and streaming](https://nextjs.org/docs/app/getting-started/caching#static-cached-and-streaming).
- Dado por pessoa pode ganhar tempo de vida de dois jeitos: extrair o identificador da sessão fora do cache e passá-lo como argumento a uma função com `'use cache'` (a chave passa a incluir a pessoa), ou usar `'use cache: private'`, que guarda só no navegador. Fonte: [Caching: working with runtime APIs](https://nextjs.org/docs/app/getting-started/caching#working-with-runtime-apis).
- Respostas dinâmicas saem com `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate`, o que impede CDN e proxy de guardarem dado de uma pessoa. Fonte: [Self-Hosting: automatic caching](https://nextjs.org/docs/app/guides/self-hosting#automatic-caching).
- Mutações do Painel (salvar Perfil, publicar Momento) usam Server Actions e invalidam por tag (`revalidateTag`/`updateTag`), o que renova o Perfil público. Fonte: [Server Actions](https://nextjs.org/docs/app/guides/server-actions), [How Revalidation Works](https://nextjs.org/docs/app/guides/how-revalidation-works). A divisão de trabalho entre Server Actions e o backend Python é do ticket #10.

### 1.5 Servidor próprio (Coolify na VPS)

- Nada do modelo exige a Vercel: "A single `next start` process handles every Next.js feature correctly: Server Components, ISR, PPR, Cache Components, Server Actions, Proxy, and `after()`." Fonte: [Deploying to Platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms#minimum-requirements). E: "Cache Components works by default with Next.js and is not a CDN-only feature. This includes deployment as a Node.js server (through `next start`) and when used with a Docker container." Fonte: [Self-Hosting: Cache Components](https://nextjs.org/docs/app/guides/self-hosting#cache-components).
- **Streaming precisa passar inteiro.** Proxy reverso com buffer anula o ganho do PPR; o guia manda desligar o buffer (`X-Accel-Buffering: no`) e conferir CDN e compressão. Fonte: [Self-Hosting: streaming and Suspense](https://nextjs.org/docs/app/guides/self-hosting#streaming-and-suspense), [Streaming: what can affect streaming](https://nextjs.org/docs/app/guides/streaming#what-can-affect-streaming). No lowprofile há duas camadas a conferir: o proxy do Coolify e a Cloudflare.
- **Uma instância basta para o cache.** Cache e ISR ficam em memória e no disco local: "This works automatically for a single self-hosted `next start` instance with persistent local disk." Com mais de uma instância entram `cacheHandlers` com armazenamento compartilhado, `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` e `deploymentId`. Fonte: [Self-Hosting](https://nextjs.org/docs/app/guides/self-hosting#caching-and-isr).
- **Imagens:** `next/image` otimiza sob demanda com `next start`, sem configuração; em Linux com glibc o guia pede atenção ao alocador de memória do `sharp`. A 16.5 traz um modo experimental mais seguro para imagem de origem não confiável (`experimental.imgOptSafeMode`), relevante para Momentos, em que a foto vem da pessoa. Fontes: [Self-Hosting: image optimization](https://nextjs.org/docs/app/guides/self-hosting#image-optimization), [Next.js 16.5](https://nextjs.org/blog/next-16-5#safe-mode-for-image-optimization).
- **Variáveis de ambiente:** `NEXT_PUBLIC_*` é embutida no build; variável de servidor lida em renderização dinâmica vale em tempo de execução, o que permite uma imagem Docker só para todos os ambientes. Fonte: [Self-Hosting: environment variables](https://nextjs.org/docs/app/guides/self-hosting#environment-variables).
- **Recomendação do guia:** proxy reverso na frente do servidor Next, em vez de expô-lo direto. Fonte: [Self-Hosting: reverse proxy](https://nextjs.org/docs/app/guides/self-hosting#reverse-proxy).

## 5. Endereços com `@`

### 5.1 O que o App Router faz com `@`

- Pasta que começa com `@` é slot de rota paralela e não entra no endereço: "slots are **not** route segments and do not affect the URL structure." Fonte: [Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes#slots).
- No código da 16.5.0, `normalizeAppPath` descarta todo segmento cujo primeiro caractere é `@`; só o `_` tem escape (`%5F`). Fonte: [`app-paths.ts` na v16.5.0](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/shared/lib/router/utils/app-paths.ts), [Project structure: private folders](https://nextjs.org/docs/app/getting-started/project-structure#private-folders).
- Não há escape para `@`. A issue [vercel/next.js#52391](https://github.com/vercel/next.js/issues/52391), "%40 for escaping @ in route name doesn't work in the app router", está aberta desde 07/2023, com último comentário em 15/01/2026: a pasta `app/%40test` atende `/%40test`, mas não `/@test`. O PR que tentou o escape ([#52530](https://github.com/vercel/next.js/pull/52530)) foi fechado sem merge.
- Segmento dinâmico com prefixo (`@[nick]`) não existe: o teste de rota dinâmica em modo estrito só aceita o segmento inteiro entre colchetes. Fonte: [`is-dynamic.ts` na v16.5.0](https://github.com/vercel/next.js/blob/v16.5.0/packages/next/src/shared/lib/router/utils/is-dynamic.ts).

### 5.2 Os três caminhos que funcionam

A própria issue lista os dois primeiros como os que funcionam; o terceiro é o que o guia de streaming indica para devolver 404 de verdade.

| Caminho | Como | Onde mora a página |
| --- | --- | --- |
| A. Segmento dinâmico na raiz | `app/[handle]/page.tsx` valida que o valor começa com `@` e chama `notFound()` no resto | `app/[handle]/...` |
| B. `rewrites` no `next.config.ts` | `{ source: '/@:nick', destination: '/u/:nick' }` e `{ source: '/@:nick/:path*', ... }` | `app/u/[nick]/...` |
| C. `proxy.ts` | `NextResponse.rewrite()` de `/@nick` para `/u/nick` | `app/u/[nick]/...` |

### 5.3 Medição (Next 16.5.0, React 19.3.1, `cacheComponents: true`, `next start`)

Um app descartável com as três variantes foi construído e consultado com `curl` nesta pesquisa, em 06/12/2026. Resultado:

| Requisição | A. `[handle]` | B. `rewrites` | C. `proxy.ts` |
| --- | --- | --- | --- |
| `/@ana` | 200; `params.handle` chega como **`%40ana`** | 200; `params.nick` = `ana` | 200; `params.nick` = `ana` |
| `/%40ana` | 200, mesma rota | **não casa** com `/@:nick` | 200 (a expressão do proxy cobria as duas formas) |
| `/@ana/musica` | 200 em `[handle]/musica` | 200 em `u/[nick]/musica` | 200 em `u/[nick]/musica` |
| `usePathname()` | `/@ana` | `/@ana` | `/@ana` |
| `/painel` (rota estática) | vence o segmento dinâmico | vence | vence |
| `/u/ana` (rota interna) | não se aplica | **também responde** | **também responde** |
| Nickname inexistente, `notFound()` dentro de `<Suspense>` | **200** com `<meta name="robots" content="noindex">` | igual | igual, se a checagem ficar na página |

O que a medição mostra:

- **O parâmetro chega codificado.** No caminho A, mesmo com `/@ana` literal na requisição, `params.handle` é `%40ana`; a página precisa de `decodeURIComponent` antes de comparar.
- **A forma `%40` é um segundo endereço.** Nos caminhos A e C, `/%40ana` responde igual a `/@ana`, e `usePathname()` devolve o que veio. Sem redirecionamento ou `canonical`, o Perfil tem dois endereços.
- **Nos caminhos B e C, a rota interna fica pública** (`/u/ana`): pede redirecionamento ou bloqueio para não duplicar o Perfil.
- **`rewrites` devolvido como lista roda antes das rotas dinâmicas** e depois dos arquivos; por isso `/painel` vence e `/@ana` não cai no `[handle]`. Fonte da ordem: [rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites).
- **`typedRoutes`** só conhece rotas do sistema de arquivos. No caminho A, `<Link href="/@ana">` passa (casa com `/${string}`); nos caminhos B e C, `/@ana` não é rota conhecida e o `href` precisa de `as Route`. Fonte: [Statically typed links](https://nextjs.org/docs/app/api-reference/config/typescript#statically-typed-links) e os tipos gerados em `.next/types/link.d.ts` do app de medição.
- **O 404 real só sai do Proxy** (ver 1.3). Nos três caminhos, a checagem de existência feita dentro da página devolve `200` com `noindex`.

### 5.4 Comparação

| Critério | A. `[handle]` na raiz | B. `rewrites` | C. `proxy.ts` |
| --- | --- | --- | --- |
| Peças | uma pasta | config + pasta interna | arquivo de proxy + pasta interna |
| Custo por requisição | nenhum além da rota | nenhum (tabela de rotas) | uma função antes de toda requisição casada |
| `typedRoutes` | funciona | pede `as Route` | pede `as Route` |
| Nome reservado (`/painel`, `/login`) | rota estática vence; o `[handle]` pega todo o resto da raiz e precisa recusar o que não começa com `@` | só `/@...` é desviado | só `/@...` é desviado |
| Endereço duplicado | `/%40nick` | `/u/nick` (e `/%40nick` dá 404) | `/u/nick` e `/%40nick` |
| 404 real para nickname inexistente | não (200 + `noindex`) | não | possível, com consulta de existência no proxy |
| Normalizar caixa e `%40` com redirecionamento | na página (redirect no cliente, por causa do streaming) ou no proxy | `redirects` do config | no próprio proxy |

Regras do nickname e nomes reservados são da decisão "Nickname e endereços" do mapa; esta seção só diz o que o roteador permite.

<!-- As seções 2, 3, 4 e 6 entram à medida que a pesquisa avança. -->
