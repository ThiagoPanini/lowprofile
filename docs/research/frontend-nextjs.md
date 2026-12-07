Estado: concluída

# Frontend Next.js em 2026

Pesquisa do ticket [#9](https://github.com/ThiagoPanini/lowprofile/issues/9) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de referência: 06/12/2026.

Esta nota informa e, no máximo, sugere. A decisão é do dono e acontece no ticket de conversa que esta pesquisa desbloqueia (#23).

## Pergunta

Qual é o conjunto moderno para um frontend Next.js com o nível de acabamento que o lowprofile pede, em dezembro de 2026?

## Resumo

- **Next:** 16.5.0, com React 19.3. O modelo recomendado é Cache Components (`cacheComponents` e `partialPrefetching`), padrão no Next 17, e roda inteiro num `next start` na VPS.
- **Perfil público:** conteúdo em `'use cache'` com tag por Perfil; metadados completos para robôs de preview. Três armadilhas: nickname inexistente responde 200 com `noindex` (404 real só pelo proxy), o HTML só sai guardável na CDN com `generateStaticParams` e sem cookie no servidor, e `revalidateTag` não alcança a Cloudflare.
- **Painel:** moldura na casca estática, dado da pessoa por streaming, resposta `private, no-store`, mutação por Server Action com invalidação por tag.
- **Estilo:** Tailwind 4.3.5 é o recomendado pelo Next, agora via `@tailwindcss/turbopack`; tokens em `@theme`. Primitivos: Base UI 1.9 (base padrão do shadcn/ui desde 07/2026), Radix 1.8 (o mais leve na medição) e React Aria Components 1.23.
- **Movimento:** o navegador cobre a base sem JavaScript: `<ViewTransition>` estável no React 19.3 e scroll em CSS Baseline desde 27/10/2026 (iOS 26). Motion custa de 3 a 56 kB, GSAP com ScrollTrigger 44 kB, three de 130 a 244 kB e OGL 12,5 kB, em gzip medido.
- **Qualidade:** TypeScript 7.0.2 com caminho documentado no Next; o caminho do ESLint (`eslint-config-next`) ainda não aceita o TypeScript 7, e o Biome 2.6 não depende dele; Vitest 5 para unidade; Playwright 1.65 para o resto, com teste de componente agora estável e sem pacote extra; teste visual gratuito com `toHaveScreenshot` ou pago com Chromatic e Argos.
- **`/@nick`:** não há escape para `@` em pasta. Funcionam `[handle]` na raiz, `rewrites` e `proxy.ts`, comparados na seção 5.
- **Hábito:** quase tudo segue válido. Defasado: a integração do Tailwind por PostCSS. Não se aplica: o export estático. Falta: o lado servidor, primitivos e teste de unidade.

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

### 1.6 Cloudflare na frente: o que entra no cache da CDN

O ponto de partida vem da [pesquisa de deploy](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md) (seção 3.2): a Cloudflare não guarda HTML sem uma Cache Rule (10 no plano gratuito), a regra pode casar por cookie, e a CDN respeita o cabeçalho da origem, sem guardar resposta com `private` ou `no-store`. O que decide, então, é o `Cache-Control` que o Next emite.

O que a documentação do Next diz:

- Cabeçalho por estratégia: página estática, `s-maxage=31536000`; página com revalidação por tempo, `s-maxage={revalidate}, stale-while-revalidate={expire - revalidate}`; página dinâmica, `private, no-cache, no-store, max-age=0, must-revalidate`. Fonte: [CDN Caching: Cache-Control headers](https://nextjs.org/docs/app/guides/cdn-caching#cache-control-headers).
- **Invalidação sob demanda não chega à CDN.** `revalidateTag()` e `revalidatePath()` "invalidate the Next.js server cache, but the CDN will continue serving its cached copy until the `s-maxage` TTL expires"; propagar pede purge na CDN. Fonte: [CDN Caching](https://nextjs.org/docs/app/guides/cdn-caching#cache-control-headers).
- **Navegação no cliente:** o parâmetro `_rsc` precisa entrar na chave de cache e o cabeçalho `rsc` precisa chegar à origem; se a CDN o remove, a navegação no cliente quebra e vira navegação completa. Com Cache Components, as pré-buscas por segmento já usam caminhos próprios (`/page.segments/_tree.segment.rsc`), que a CDN guarda pela chave padrão. Fonte: [CDN Caching: what you must preserve](https://nextjs.org/docs/app/guides/cdn-caching#what-you-must-preserve).
- **A casca do PPR na borda é outro desenho.** O `next start` serve a casca do próprio cache e transmite o resto ("Origin-Only", que "works on every platform that supports streaming HTTP responses"). Guardar a casca na CDN ("CDN Shell + Origin Compute") exige que a CDN dispare um pedido de retomada à origem e concatene as duas partes. Fonte: [PPR Platform Guide](https://nextjs.org/docs/app/guides/ppr-platform-guide). Uma Cache Rule guarda e devolve respostas inteiras; esse segundo desenho não sai dela (leitura desta pesquisa, não afirmação do guia).

Medição desta pesquisa, no mesmo app descartável da seção 5.3 (Next 16.5.0, `cacheComponents: true`, `next start`, cabeçalhos lidos com `curl` em 06/12/2026). As rotas de Perfil buscam o dado numa função com `'use cache'`, `cacheLife('hours')` e `cacheTag`:

| Rota | `Cache-Control` devolvido |
| --- | --- |
| Página estática, sem dado | `s-maxage=31536000` |
| Página estática com `'use cache'` de uma hora | `s-maxage=3600, stale-while-revalidate=82800` |
| `[nick]` com `generateStaticParams`, nickname listado | `s-maxage=3600, stale-while-revalidate=82800` (pronta desde o build) |
| `[nick]` com `generateStaticParams`, nickname fora da lista, primeira visita | `private, no-cache, no-store, max-age=0, must-revalidate` (casca e streaming) |
| A mesma, da segunda visita em diante | `s-maxage=3600, stale-while-revalidate=82800`, com `x-nextjs-cache: HIT` |
| `[nick]` **sem** `generateStaticParams`, todo o conteúdo em `'use cache'` | `private, no-cache, no-store, ...` em toda visita |
| `[nick]` com um trecho que lê `cookies()` dentro de `<Suspense>` | `private, no-cache, no-store, ...` em toda visita, com ou sem cookie |

O que a medição mostra:

- **`generateStaticParams` é o que torna o Perfil guardável na CDN.** A promoção descrita em 1.3 (casca na primeira visita, página completa depois) só apareceu na rota que declara a função, mesmo com uma lista que não contém o nickname pedido. Sem ela, o dado continua vindo do cache do servidor, mas o HTML sai marcado `private` para sempre.
- **Qualquer leitura de cookie no servidor torna a resposta `private` para todo mundo**, inclusive para quem não está logado. Para a Cloudflare guardar o HTML do Perfil, o que depende de quem visita (botão de editar, menu com avatar) não pode ser renderizado no servidor naquela rota: entra pelo cliente, depois da carga. Com um trecho dinâmico, quem serve tudo é a origem.
- **O cabeçalho medido não traz `public`**, só `s-maxage`. O guia de hospedagem própria diz que a página totalmente prerenderizada "will include `Cache-Control: public`" ([Usage with CDNs](https://nextjs.org/docs/app/guides/self-hosting#usage-with-cdns)); o guia de CDN e a medição mostram só `s-maxage`. Se a Cloudflare guarda essa resposta sob uma Cache Rule está em "Sem fonte".
- **Perfil privado** responde `private, no-store` porque lê a sessão, e por isso fica fora da CDN enquanto a regra respeitar o cabeçalho da origem.

Consequência para o desenho, sem decidir por ele: com a Cloudflare guardando o HTML do Perfil, uma edição no Painel só aparece para o visitante depois do `s-maxage` ou de um purge pela API da Cloudflare; sem isso, a origem atende cada visita com o cache em memória e `revalidateTag` vale na hora.

## 2. Estilo e componentes

Versões e licenças desta seção e das seguintes vêm do registro do npm (`https://registry.npmjs.org/<pacote>/latest`) e das releases do GitHub de cada projeto, lidos em 06/12/2026.

### 2.1 Tailwind CSS

- A estável é a **4.3.5**, de 06/11/2026. Fonte: [releases do Tailwind](https://github.com/tailwindlabs/tailwindcss/releases).
- É o que a documentação do Next recomenda: "**Use Tailwind CSS** for most styling needs as it covers common design patterns with utility classes", com CSS Modules "for component-specific styles when Tailwind utilities aren't sufficient" e CSS global só para o que é global de verdade. Fonte: [CSS: recommendations](https://nextjs.org/docs/app/getting-started/css#recommendations).
- **A integração mudou.** A documentação do Next passou a instalar `tailwindcss` com `@tailwindcss/turbopack` (um loader declarado em `turbopack.rules`), e é isso que o `create-next-app` gera. O `@tailwindcss/postcss`, que o app de referência usa, ficou documentado para quem compila com webpack ou Rspack. Fonte: [CSS: Tailwind CSS](https://nextjs.org/docs/app/getting-started/css#tailwind-css); o pacote [`@tailwindcss/turbopack`](https://www.npmjs.com/package/@tailwindcss/turbopack) está na 4.3.5.
- Piso de navegador: Chrome 111, Safari 16.4 e Firefox 128. Fonte: [Compatibility](https://tailwindcss.com/docs/compatibility). O piso do próprio Next é Chrome 111, Firefox 111 e Safari 16.4 (seção 1.1); só o Firefox sobe.
- Não combina com Sass, Less ou Stylus: "is not designed to be used with CSS preprocessors". Fonte: [Compatibility](https://tailwindcss.com/docs/compatibility).
- **Tokens:** "Theme variables are special CSS variables defined using the `@theme` directive that influence which utility classes exist in your project", e o Tailwind também gera variáveis CSS comuns para cada uma, usáveis em valores arbitrários e estilos em linha. Fonte: [Theme variables](https://tailwindcss.com/docs/theme). O app de referência zera a paleta padrão (`--color-*: initial`) e declara só os tokens do sistema de design.

### 2.2 Alternativas ao Tailwind

| Opção | Estado em 12/2026 | O que a fonte diz |
| --- | --- | --- |
| CSS Modules | embutido no Next | Escopo local por arquivo `.module.css`; é o complemento que a documentação indica ao Tailwind. [CSS Modules](https://nextjs.org/docs/app/getting-started/css#css-modules) |
| CSS global | embutido no Next | As folhas não são removidas ao navegar entre rotas, "which can lead to conflicts". [Global CSS](https://nextjs.org/docs/app/getting-started/css#global-css) |
| Sass | guia próprio | [Sass](https://nextjs.org/docs/app/guides/sass); não se combina com Tailwind 4 (2.1). |
| CSS-in-JS em tempo de execução | só em Client Components | "Using CSS-in-JS with newer React features like Server Components and Streaming requires library authors to support the latest version of React." [CSS-in-JS](https://nextjs.org/docs/app/guides/css-in-js) |
| vanilla-extract (`@vanilla-extract/css` 1.21.3, MIT) | ativo | "Zero-runtime Stylesheets-in-TypeScript" ([npm](https://www.npmjs.com/package/@vanilla-extract/css)). |
| Panda CSS (`@pandacss/dev` 2.6.0, MIT) | ativo | [npm](https://www.npmjs.com/package/@pandacss/dev). |
| StyleX (`@stylexjs/stylex` 0.19.2, MIT) | ainda em 0.x | [npm](https://www.npmjs.com/package/@stylexjs/stylex). |

Das três últimas só foram lidos o registro e a descrição; como cada uma se integra ao Turbopack está em "Sem fonte".

### 2.3 Primitivos acessíveis

| Biblioteca | Versão e licença | O que é, segundo quem mantém |
| --- | --- | --- |
| Base UI (`@base-ui/react`) | 1.9.0, de 09/10/2026, MIT | "From the creators of Radix, Material UI, and Floating UI, Base UI is an unstyled React component library for building accessible user interfaces." A 1.0 estável saiu em 11/12/2025, com 35 componentes e o pacote novo `@base-ui/react`. [About](https://base-ui.com/react/overview/about), [Releases](https://base-ui.com/react/overview/releases) |
| Radix UI (`radix-ui`) | 1.8.3, MIT | Primitivos sem estilo que implementam os padrões da WAI-ARIA (accordion, dialog, dropdown, select, tooltip). [Introduction](https://www.radix-ui.com/primitives/docs/overview/introduction) |
| React Aria Components (`react-aria-components`) | 1.23.0, Apache-2.0, da Adobe | "Over 50 components with built-in behavior, adaptive interactions, top-tier accessibility, and internationalization out of the box, ready for your styles." [React Aria](https://react-aria.adobe.com/) |
| Ark UI (`@ark-ui/react`) | 5.40.1, MIT | "A collection of unstyled, accessible UI components for React, utilizing state machines". [npm](https://www.npmjs.com/package/@ark-ui/react) |
| Headless UI (`@headlessui/react`) | 2.2.10, MIT | "A set of completely unstyled, fully accessible UI components for React". [npm](https://www.npmjs.com/package/@headlessui/react) |
| shadcn/ui (CLI `shadcn`) | 4.24.1, MIT | Não é dependência: a CLI copia o código dos componentes para o repositório. [npm](https://www.npmjs.com/package/shadcn) |

- **O shadcn/ui trocou de base em 2026.** O changelog lista "Base UI as the Default" e "React Aria" em julho de 2026, e os componentes novos saem "for Base UI, React Aria and Radix across all eight styles". Fonte: [changelog do shadcn/ui](https://ui.shadcn.com/docs/changelog).
- **Peso medido nesta pesquisa** (esbuild 0.28.2, `--bundle --minify`, React externo, gzip nível 9, em 06/12/2026). O empacotador do Next é o Turbopack, então o número serve para comparar as três entre si, não como previsão do bundle final:

| Importação | Radix 1.8.3 | Base UI 1.9.0 | React Aria Components 1.23.0 |
| --- | --- | --- | --- |
| Só Dialog | 14,6 kB | 23,4 kB | 28,2 kB |
| Dialog, menu, tooltip, tabs e popover | 38,0 kB | 75,0 kB | 56,6 kB |


### 2.4 Tokens de design

- O formato do Design Tokens Community Group, do W3C, tem versão estável: "First stable version 2025.10 now available". Fonte: [designtokens.org](https://www.designtokens.org/).
- O Style Dictionary (5.8.0, Apache-2.0) lê e converte tokens nesse formato. Fonte: [Style Dictionary: DTCG](https://styledictionary.com/info/dtcg/).
- No Tailwind 4 o token já é variável CSS (`@theme`, seção 2.1): um projeto com um só consumidor web não precisa de etapa de build para tokens. O formato DTCG e o Style Dictionary passam a valer quando o token precisa sair para outra plataforma ou para uma ferramenta de design.
- O que a plataforma dá a um tema escuro com tokens, pelo conjunto Baseline ([`web-features` 3.49.0](https://github.com/web-platform-dx/web-features), lido em 06/12/2026): `light-dark()`, `color-mix()`, `oklab`/`oklch`, aninhamento e `:has()` são "widely available"; `@property` (variável registrada, que pode ser animada) é "newly available" desde 07/2024, com Chrome 85, Firefox 128 e Safari 16.4.

## 3. Movimento e efeitos

### 3.1 O que o navegador faz sem biblioteca

Estado pelo conjunto Baseline ([`web-features` 3.49.0](https://github.com/web-platform-dx/web-features), o dado do grupo WebDX do W3C, lido em 06/12/2026). "Newly available" quer dizer presente na versão atual de todos os navegadores principais; aparelho que não atualizou fica de fora.

| Recurso | Baseline | Chrome | Firefox | Safari (macOS e iOS) |
| --- | --- | --- | --- | --- |
| View Transitions no mesmo documento | newly, desde 14/10/2025 | 111 | 144 | 18 |
| `view-transition-class` e tipos de transição | newly, desde 14/10/2025 | 125 | 144 | 18.2 |
| View Transitions entre documentos | não | 126 | sem suporte | 18.2 |
| Animações guiadas por scroll (`animation-timeline`) | newly, desde 27/10/2026 | 115 | 159 | 26 |
| `@starting-style` | newly, desde 06/08/2024 | 117 | 129 | 17.5 |
| `linear()` (curvas de mola em CSS) | widely, desde 11/06/2026 | 113 | 112 | 17.2 |
| `@property` (animar variável CSS) | newly, desde 09/07/2024 | 85 | 128 | 16.4 |
| `backdrop-filter` sem prefixo | newly, desde 16/09/2024 | 76 | 103 | 18 |
| `content-visibility` | newly, desde 15/09/2025 | 108 | 130 | 26 |
| `interpolate-size` (animar até `auto`) | não | 129 | sem suporte | sem suporte |
| WebGL 2 | widely, desde 20/03/2024 | 56 | 51 | 15 |
| WebGPU | não | 144 (Android 121) | sem suporte | 26 |
| `OffscreenCanvas` | widely, desde 27/09/2025 | 69 | 105 | 16.4 |

- **Animação guiada por scroll em CSS virou Baseline há seis semanas** e no iPhone pede iOS 26. Abaixo disso o efeito precisa de um estado de repouso que funcione sozinho.
- O piso do Next e do Tailwind é Safari 16.4 (seções 1.1 e 2.1): View Transitions, `@starting-style`, `backdrop-filter` sem prefixo e scroll em CSS ficam acima dele, e portanto são melhoria progressiva.

### 3.2 View Transitions no React e no Next

- Sem configuração e sem biblioteca: "View transitions work in the App Router with no configuration. React 19.3 includes the `<ViewTransition>` component and `addTransitionType` API." Fonte: [Designing view transitions](https://nextjs.org/docs/app/guides/view-transitions).
- O que dispara: Transitions, `<Suspense>` e `useDeferredValue`; `setState` comum não. No Next, `<Link>`, `router.push()` e `router.replace()` são Transitions. O `<Link>` e o roteador aceitam `transitionTypes` para dar direção à animação. Fonte: [Designing view transitions](https://nextjs.org/docs/app/guides/view-transitions).
- Quatro padrões documentados: elemento compartilhado que se transforma entre rotas (`name`), revelação de `<Suspense>`, deslize direcional e crossfade na mesma rota. Fonte: idem.
- Limites que o guia registra:
  - **Voltar e avançar do navegador não animam** (botões, gesto de deslizar, `router.back()`): o React pula a animação em `popstate` para preservar scroll e formulário.
  - **O elemento compartilhado só se transforma quando o destino renderiza no mesmo commit**, "which is the case with prefetched (cached) pages". Se o destino cai num fallback, não há par. Isso liga o efeito ao modelo de cache da seção 1.2.
  - Suporte: "available in Chromium 125+ and recent Safari and Firefox versions. Some animations may behave differently in Safari. Without browser support, your application works normally; the transitions do not animate."
  - Durante a transição a camada `::view-transition` captura os cliques; o guia traz o CSS que os libera e pede transições curtas.
  - O guia traz o bloco de `prefers-reduced-motion` e marca o deslize direcional como o padrão de maior risco para quem tem sensibilidade a movimento.
- Um `flushSync` no meio da sequência faz o React pular a transição. Fonte: [`<ViewTransition>`](https://react.dev/reference/react/ViewTransition).

### 3.3 Animação guiada por scroll

- **CSS nativo** roda fora da thread principal. O jeito clássico, ouvir eventos de scroll, sofre porque "main thread animations are subject to jank"; com a API, "you can now have silky smooth animations, driven by scroll, running off the main thread". Fonte: [Scroll-driven animations (Chrome for Developers)](https://developer.chrome.com/docs/css-ui/scroll-driven-animations).
- **Motion** usa a mesma base quando existe: "runs scroll-linked animations on the browser's native ScrollTimeline where possible", com queda para JavaScript; o disparo por entrada na tela usa um `IntersectionObserver` compartilhado. Fonte: [Motion: scroll animations](https://motion.dev/docs/react-scroll-animations).
- **Lenis** (1.3.30, MIT) suaviza o scroll sem trocar o scroll nativo: "wraps the browser's own scroll, so position: sticky, anchor links, and accessibility keep working". Precisa de um laço de `requestAnimationFrame` (`autoRaf` ou próprio). Fonte: [README do Lenis](https://github.com/darkroomengineering/lenis).
- **App de referência:** `IntersectionObserver` num script em linha e um laço de `requestAnimationFrame` próprio. O primeiro continua sendo o que o Motion faz por baixo; o segundo hoje tem equivalente em CSS, com a ressalva de suporte de 3.1.

### 3.4 Bibliotecas de animação

Tamanho medido nesta pesquisa: esbuild 0.28.2, `--bundle --minify`, React externo, gzip nível 9, em 06/12/2026. Serve para comparar; o número do app sai do empacotador do Next, que tem um analisador de bundle próprio, experimental desde a [16.1](https://nextjs.org/blog/next-16-1).

| Peça | Versão e licença | Medido (gzip) | Declarado por quem mantém |
| --- | --- | --- | --- |
| Motion, `animate` de `motion/mini` | 15.0.1, de 04/12/2026, MIT | 3,2 kB | 3,3 kb; "exclusively uses WAAPI for hardware accelerated animations" |
| Motion, `animate` + `scroll` + `inView` | idem | 31,7 kB | `useAnimate` híbrido: 23 kb |
| Motion, `motion` + `AnimatePresence` | idem | 56,1 kB | "around 33kb" |
| Motion, `m` + `LazyMotion` + `domAnimation` | idem | 42,6 kB | "just over 5kb for the initial render", com o resto carregado depois |
| Motion, `m` + `LazyMotion`, sem recursos | idem | 17,8 kB | idem |
| GSAP, núcleo | 3.15.1, de 04/11/2026, licença própria | 27,2 kB | sem número lido |
| GSAP, núcleo + ScrollTrigger | idem | 44,4 kB | sem número lido |
| Lenis | 1.3.30, MIT | 6,1 kB | "a few KB" |

Fontes do declarado: [Motion: reduce bundle size](https://motion.dev/docs/react-reduce-bundle-size), [README do Lenis](https://github.com/darkroomengineering/lenis).

- **A medição do Motion ficou acima do declarado** nos componentes React (56,1 contra 33; 17,8 contra 5). A entrada de teste exporta o namespace `m` inteiro e o empacotador é outro; a causa da diferença não foi investigada. O `animate` mini bateu (3,2 contra 3,3).
- **Motion** é MIT. Existe um plano de associação, a Motion+, que "adds premium examples, Motion UI and AI Kit"; preço e modelo de cobrança estão em "Sem fonte". Fonte: [Motion: reduce bundle size](https://motion.dev/docs/react-reduce-bundle-size).
- **GSAP é gratuito, mas não é software livre.** "GSAP is now 100% free for all users, thanks to Webflow's support", com todos os plugins antes pagos, e uso comercial coberto. A licença é da Webflow e proíbe um uso: ferramentas que deixem montar animação visual sem código e concorram com a da Webflow. Fontes: [Pricing](https://gsap.com/pricing/), [Standard License](https://gsap.com/community/standard-license/). O lowprofile não se encaixa na proibição.
- O `tw-animate-css` (1.4.0, MIT) se descreve como "TailwindCSS v4.0 compatible replacement for `tailwindcss-animate`": animações prontas em CSS. Fonte: [npm](https://www.npmjs.com/package/tw-animate-css).

### 3.5 WebGL

- WebGL 2 está em todo navegador; **WebGPU não é Baseline** (3.1). O `WebGPURenderer` do three.js "tries to use a WebGPU backend if the browser supports WebGPU. If not, WebGPURenderer falls backs to a WebGL 2 backend". Fonte: [three.js: WebGPURenderer](https://threejs.org/docs/pages/WebGPURenderer.html).
- Peso medido, nas mesmas condições de 3.4:

| Peça | Versão e licença | Medido (gzip) |
| --- | --- | --- |
| OGL: `Renderer`, `Program`, `Mesh`, `Triangle` | 1.0.11, de 27/01/2025, Unlicense | 12,5 kB |
| three: um plano com `ShaderMaterial` | 0.187.0 (r187), de 30/10/2026, MIT | 129,7 kB |
| three inteiro | idem | 186,5 kB |
| React Three Fiber: `Canvas` + three | 9.8.2, de 15/10/2026, MIT | 244,1 kB |

- **O three quase não encolhe por tree shaking:** a cena mínima carrega 70% da biblioteca inteira. Um efeito de shader em tela cheia custa dez vezes menos JavaScript com OGL.
- **O React Three Fiber prende a versão do React:** a 9.8.2 declara `react >=19 <19.4`, então cada minor do React espera uma liberação dele. Fonte: [npm](https://www.npmjs.com/package/@react-three/fiber).
- O que a documentação do React Three Fiber oferece para aparelho fraco: renderização sob demanda (`frameloop="demand"`), que "saves battery and keeps noisy fans in check", ajuste de `dpr`, e o `PerformanceMonitor` do Drei, que mede o fps e sobe ou desce a resolução. Fonte: [Scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance).
- Carregar depois: `next/dynamic` adia Client Components e bibliotecas e só os põe no bundle "when they're needed". Fonte: [Lazy loading](https://nextjs.org/docs/app/guides/lazy-loading).
- O que os fatos dizem sobre "quando faz sentido": WebGL é a única das técnicas que soma de 12 a 244 kB de JavaScript e mantém a GPU ocupada a cada quadro. Cabe como peça isolada, carregada depois da página e com renderização sob demanda; como base da interface, pesa em toda rota.

### 3.6 Custo no celular, lado a lado

- As metas: LCP em até 2,5 segundos e INP de até 200 milissegundos, medidos no percentil 75 das cargas, separadas entre celular e desktop. Fonte: [Web Vitals](https://web.dev/articles/vitals).
- A regra de base: animar `transform` e `opacity`; "avoid any property that triggers layout or paint unless it's absolutely necessary". Fonte: [web.dev: animations guide](https://web.dev/articles/animations-guide). A documentação do Motion diz o mesmo com outra palavra: os estilos que só acionam o compositor são "the safest values to animate across all devices", e aceleração por hardware é "the ability to run an animation off the main JavaScript thread". Fonte: [Motion: performance](https://motion.dev/docs/performance).

| Técnica | JavaScript a mais (gzip, medido) | Onde roda | Ressalva |
| --- | --- | --- | --- |
| CSS (`transition`, `@keyframes`, `@starting-style`, `linear()`) | zero | compositor, se ficar em `transform` e `opacity` | acima do piso só `@starting-style` (Safari 17.5) e `linear()` (Safari 17.2) |
| CSS guiado por scroll | zero | fora da thread principal | Safari 26 e Firefox 159; pede estado de repouso |
| `<ViewTransition>` | zero (já está no React) | API do navegador | voltar e avançar não animam; Safari pode diferir |
| Motion mini | 3,2 kB | WAAPI | só o que a WAAPI anima |
| Motion completo (React) | 17,8 a 56,1 kB | JavaScript, com aceleração quando o valor permite | o maior custo fixo entre as bibliotecas de DOM |
| GSAP + ScrollTrigger | 44,4 kB | sem fonte lida | licença própria |
| Lenis | 6,1 kB | laço de `requestAnimationFrame` | altera a sensação do scroll em toda a página |
| OGL | 12,5 kB | GPU | laço de render próprio |
| three, com ou sem React Three Fiber | 129,7 a 244,1 kB | GPU | prende a versão do React, no caso do Fiber |

- Fora da animação, dois pesos que o Next resolve: fonte hospedada pelo próprio app com `next/font`, "with no layout shift" e sem requisição a terceiros ([Fonts](https://nextjs.org/docs/app/getting-started/fonts)), e imagem otimizada sob demanda (seção 1.5).
- Para não regredir: Lighthouse (13.7.0) e o `instant()` do `@next/playwright` (seção 1.2), ambos em CI.

## 4. Qualidade

### 4.1 TypeScript

- O TypeScript 7.0 saiu em 08/07/2026, "a 10x faster native port of TypeScript"; a estável em 06/12/2026 é a 7.0.2 e a 7.1 ainda não saiu. Fontes: [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), [npm](https://www.npmjs.com/package/typescript).
- **A 7.0 não tem API programática:** "it does not ship with an API. We expect TypeScript 7.1 to ship with a new (and different) API". Ferramenta que embute o compilador (o anúncio cita `typescript-eslint` e Volar) roda com o TypeScript 6.0 ao lado. Fonte: idem.
- Viraram erro: `target: es5`, `downlevelIteration`, `moduleResolution: node`/`node10` e `module: amd`/`umd`/`systemjs`/`none`. O editor passa a falar com o compilador por LSP. Fonte: idem.
- **O Next tem caminho documentado para a 7:** instalar `typescript@^7`, e o `next build` usa o `tsc` do projeto ("Next.js uses the project-local `tsc` CLI by default"). O preço: o diagnóstico é o do `tsc` puro, sem os quadros de código do Next, a checagem cobre o projeto inteiro do `tsconfig`, testes inclusive, e a opção que controla isso (`experimental.useTypeScriptCli`) ainda é experimental. Fonte: [TypeScript: using TypeScript 7](https://nextjs.org/docs/app/api-reference/config/typescript#using-typescript-7).
- **O caminho do ESLint não alcança a 7:** o `eslint-config-next` 16.5.0 declara `typescript >=4.8.4 <6.1.0`. Fonte: [npm](https://www.npmjs.com/package/eslint-config-next). O Storybook 11 já aceita (`^5.9.0 || ^6.0.0 || ^7.0.0` em [`@storybook/nextjs-vite`](https://www.npmjs.com/package/@storybook/nextjs-vite)).
- `typedRoutes` é opção estável de primeiro nível, e o Next gera os tipos de rota (`PageProps`, `LayoutProps`, `RouteContext`) em `next dev`, `next build` ou `next typegen`. Fonte: [TypeScript](https://nextjs.org/docs/app/api-reference/config/typescript#route-aware-type-helpers).

### 4.2 Linter e formatador

- O `next lint` foi removido no Next 16. O `create-next-app` pergunta "Which linter would you like to use? ESLint / Biome / None", e o conjunto recomendado dele é "TypeScript, ESLint, No React Compiler, Tailwind CSS, No src/ directory, Cache Components, AGENTS.md, Agent feedback". Fontes: [ESLint](https://nextjs.org/docs/app/api-reference/config/eslint), [create-next-app](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

| Opção | Versão | O que a fonte diz |
| --- | --- | --- |
| Biome | 2.6.10, de 03/12/2026, MIT ou Apache-2.0 | Linter e formatador num binário. Regras agrupadas por domínio (Next, React, Playwright, Project, Types), e "Biome enables a domain's recommended rules automatically when your project depends on it". A 2.6, de 15/10/2026, trouxe plugins em JavaScript e "Tailwind CSS v4-aware sorting and stylesheet configuration". [Domains](https://biomejs.dev/linter/domains/), [Biome v2.6](https://biomejs.dev/blog/biome-v2-6/) |
| ESLint + `eslint-config-next` + Prettier | 10.16.0, 16.5.0 e 3.10.2 | É o padrão do `create-next-app`; a configuração `core-web-vitals` é a "recommended for most projects". As regras de TypeScript vêm do `typescript-eslint`, preso ao TypeScript 6 (4.1). [ESLint](https://nextjs.org/docs/app/api-reference/config/eslint) |
| Oxlint + Oxfmt | 1.96.0 e 0.81.0, de 30/11/2026, MIT | É "the recommended choice when you want a dedicated JavaScript and TypeScript linter with strong ESLint migration support, fast CI performance, and type-aware linting". O formatador ainda está em 0.x, e o `create-next-app` não o oferece. [Oxlint](https://oxc.rs/docs/guide/usage/linter) |

- As regras com tipos do Biome usam um motor de inferência próprio (domínio `types`). O limite: a regra que pega promessa solta, `noFloatingPromises`, existe desde a 2.0 e continua no grupo `nursery`, "experimental and the behavior can change at any time". Fonte: [noFloatingPromises](https://biomejs.dev/linter/rules/no-floating-promises/).

### 4.3 Testes de unidade e de componente

- A documentação do Next cobre Vitest e Jest para unidade e avisa: "Since `async` Server Components are new to the React ecosystem, Vitest currently does not support them", com a recomendação de "E2E tests for `async` components". Fontes: [Testing](https://nextjs.org/docs/app/guides/testing), [Vitest](https://nextjs.org/docs/app/guides/testing/vitest).
- **Vitest** está na 5.1.2, de 25/11/2026. O guia do Next pede Node 24.15 ou mais novo para Vitest 5 com jsdom 31. O Browser Mode, que roda o teste num navegador de verdade pelo Playwright, é estável desde a 4 ("we are removing the experimental tag from Browser Mode"). Fontes: [Vitest no Next](https://nextjs.org/docs/app/guides/testing/vitest), [Vitest 4](https://vitest.dev/blog/vitest-4).
- **O teste de componente do Playwright mudou.** Os pacotes `@playwright/experimental-ct-*` "have been removed and are no longer published" (o do React parou na 1.62.1). No lugar, "a component test is a regular Playwright end-to-end test that runs against a small story gallery page served by your own dev server", com o `mount` embutido no `@playwright/test`, e "it is stable". Fonte: [Playwright: components](https://playwright.dev/docs/test-components). Para um app Next, isso quer dizer testar o componente servido pelo próprio Next.
- **Storybook** está na 11.0.2, de 03/12/2026, com `@storybook/nextjs-vite`. Server Components em histórias seguem atrás de uma chave experimental (`experimentalRSC`). Fonte: [Storybook para Next.js com Vite](https://storybook.js.org/docs/get-started/frameworks/nextjs-vite).

### 4.4 Ponta a ponta

- **Playwright** está na 1.65.2, de 01/12/2026. O guia do Next recomenda rodar contra o build de produção: "We recommend running your tests against your production code". Fonte: [Playwright no Next](https://nextjs.org/docs/app/guides/testing/playwright).
- O `@next/playwright` (16.5.0) traz o `instant()`, que transforma a navegação instantânea em asserção (seção 1.2).
- Acessibilidade e desempenho entram pelo mesmo canal: `@axe-core/playwright` 4.14.1 e Lighthouse 13.7.0. Fonte: registro do npm.
- O app de referência roda três projetos (Chromium a 390 e a 1440 de largura e WebKit como iPhone 13) contra a imagem que vai ao ar. O que o lowprofile acrescenta, sessão de pessoa logada nos testes, é do ticket #11.

### 4.5 Teste visual

| Opção | Preço | Como funciona e onde aperta |
| --- | --- | --- |
| Playwright, `toHaveScreenshot()` | gratuito | Guarda a imagem de referência no repositório e compara. "Browser rendering can vary based on the host OS, version, settings, hardware, power source [...] run tests in the same environment where the baseline screenshots were generated"; cada navegador e plataforma tem a própria imagem. [Visual comparisons](https://playwright.dev/docs/test-snapshots) |
| Vitest, `toMatchScreenshot` | gratuito | O mesmo no nível do componente, pelo Browser Mode, desde a 4. A documentação lista as mesmas fontes de diferença entre ambientes e avisa que a captura "is not a substitute for proper assertions". [Visual regression testing](https://vitest.dev/guide/browser/visual-regression-testing) |
| Chromatic | Free: US$ 0, 5.000 capturas por mês, só Chrome. Starter: US$ 179 por mês, 35.000 capturas, com Safari, Firefox e Edge; captura extra a US$ 0,008. Pro: US$ 399 por mês, 85.000 | Serviço com revisão de diferenças numa interface própria. [Pricing](https://www.chromatic.com/pricing) |
| Argos | Hobby: US$ 0, até 5.000 capturas. Pro: a partir de US$ 100 por mês, com 35.000; extra a US$ 0,004 (US$ 0,0015 no Storybook) | Serviço com SDK para Playwright (`@argos-ci/playwright` 8.0.3). [Pricing](https://argos-ci.com/pricing) |

- Para a esteira sem revisão humana, a diferença entre os dois grupos é onde fica a aprovação: nas opções gratuitas a imagem de referência é um arquivo do repositório, gerado no mesmo ambiente do CI; nos serviços, a aprovação é um passo numa interface de revisão.

### 4.6 React Compiler

- É estável: "React Compiler is now stable and has been tested extensively in production". O pacote é o `babel-plugin-react-compiler` 1.0.0, e o time diz trabalhar com swc e oxc para dispensar o Babel. Fonte: [React Compiler](https://react.dev/learn/react-compiler/introduction).
- No Next liga-se com `reactCompiler: true`. O Next só aplica o plugin aos arquivos com JSX ou Hooks, e ainda assim "you may still see slightly slower builds compared to the default Rust-based compiler". Fonte: [reactCompiler](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler).
- O `create-next-app` o oferece e deixa desligado no conjunto recomendado (4.2).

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

## 6. Validação de hábito

| Peça do app de referência | Estado em 06/12/2026 | Veredito |
| --- | --- | --- |
| Next `^16.4.6` | Estável é a 16.5.0 (1.1) | **Válido**, uma minor atrás |
| React `^19.3.1` | É a atual (1.1) | **Válido** |
| `output: "export"`, `cacheComponents: false` | O lowprofile precisa de servidor; o modelo recomendado é Cache Components ligado, padrão no Next 17 (1.2) | **Não se aplica**: é a maior diferença |
| TypeScript `^7.0.2` | É a atual; o Next documenta o uso, com `tsc` do projeto e opção experimental (4.1) | **Válido**, com a ressalva do diagnóstico mais cru no build |
| Tailwind `^4.3.5` | É a atual (2.1) | **Válido** |
| `@tailwindcss/postcss` | O Next passou a documentar e a gerar `@tailwindcss/turbopack`; o PostCSS ficou para webpack e Rspack (2.1) | **Defasado** na integração, não na biblioteca |
| Tema zerado e tokens em `@theme` | É o mecanismo de tokens do Tailwind 4 (2.1, 2.4) | **Válido** |
| Biome `^2.6.8` | Atual é a 2.6.10; o `create-next-app` o oferece; usa inferência de tipos própria, sem a API que o TypeScript 7 não tem e de que o `typescript-eslint` depende (4.1, 4.2) | **Válido**, e reforçado pelo TypeScript 7 |
| React Compiler `^1.0.0`, `reactCompiler: true` | Estável; opcional e desligado no padrão do `create-next-app` (4.6) | **Válido** |
| `typedRoutes: true` | Estável (4.1); com `/@nick` por rewrite ou proxy pede `as Route` (5.3) | **Válido**, com esse atrito |
| Playwright `^1.65.1`, axe `^4.14.0`, Lighthouse `~13.6.0` | Atuais: 1.65.2, 4.14.1 e 13.7.0 (4.4) | **Válido** |
| Teste só pela borda, contra a imagem que vai ao ar | É o que o Next recomenda para Server Components assíncronos (4.3) | **Válido** como espinha |
| Comparação visual com `toHaveScreenshot` | Segue sendo a opção gratuita; exige o mesmo ambiente na geração e na comparação (4.5) | **Válido** |
| Movimento sem biblioteca: CSS, `IntersectionObserver`, laço próprio, `<ViewTransition>` | `<ViewTransition>` ficou estável no React 19.3 e scroll em CSS virou Baseline em 10/2026 (3.1, 3.2) | **Válido** como base; o laço próprio tem hoje equivalente em CSS |
| Node `24.x` | Acima do mínimo do Next (20.9); o Vitest 5 com jsdom pede 24.15 (4.3) | **Válido** |

O que falta no app de referência, porque ele não precisava e o lowprofile precisa:

- **Renderização no servidor:** Cache Components, disciplina de `<Suspense>`, `generateStaticParams` no Perfil, Server Actions, `proxy.ts` e `next/image` sob demanda (seção 1). O app de referência registra Cache Components, Server Actions, `proxy` e a otimização de imagem como fora do export.
- **Primitivos acessíveis:** o `package.json` dele tem só `next`, `react` e `react-dom` como dependências de execução. Um Painel com formulário, menu ou diálogo pede uma biblioteca dessas (2.3).
- **Teste de unidade:** não há nenhum. Entra se o frontend guardar lógica própria, como regras de nickname e formatação (4.3).
- **`instant()` do `@next/playwright`:** só faz sentido com Cache Components (1.2).
- **Sessão nos testes ponta a ponta e a conversa com o backend:** tickets #11 e #10.

## Sugestão

Uma só, e opcional. Manter a espinha do app de referência (Next 16.5, React 19.3, TypeScript 7, Tailwind 4, Biome, React Compiler, Playwright com axe, Lighthouse e comparação visual) e mudar quatro coisas:

1. Ligar Cache Components e desenhar o Perfil público como página inteira em `'use cache'`, com `generateStaticParams` e sem leitura de cookie no servidor. Assim ela já nasce guardável na CDN; o cache de HTML na Cloudflare pode ficar desligado no começo e entrar depois, junto com o purge.
2. Trocar `@tailwindcss/postcss` por `@tailwindcss/turbopack`.
3. Movimento em degraus: CSS, scroll em CSS e `<ViewTransition>` como base; Motion só onde houver gesto ou layout animado; WebGL só como peça isolada, com OGL, carregada depois da página.
4. Somar Vitest para lógica pura e o `instant()` para a navegação.

Para `/@nick`, o caminho B (`rewrites`), com o proxy entrando só se o 404 real virar requisito. A escolha entre Radix e Base UI fica melhor depois do protótipo: a medição favorece o Radix em peso e o shadcn/ui passou a partir do Base UI.

## Sem fonte

O que ficou sem fonte primária lida ou sem medição nesta pesquisa:

- **Cloudflare e `s-maxage` sem `public`:** se a Cache Rule guarda a resposta do Next como ela sai (1.6). Pede teste no ambiente.
- **Streaming pela Cloudflare e pelo proxy do Coolify:** se a casca chega antes do resto, sem buffer (1.5). Pede teste no ambiente.
- **Rota com `generateStaticParams` e um trecho que lê cookie:** a documentação diz que sai `private`; não foi medido (1.6).
- **Plugin de editor do Next com o TypeScript 7:** a 7.0 não tem API programática e a documentação do Next não diz se o plugin funciona nela (4.1).
- **Custo de View Transitions em celular:** nenhuma medição de quem mantém foi encontrada (3.2).
- **Como o ScrollTrigger do GSAP agenda o trabalho** (thread principal ou não) e o tamanho declarado do GSAP (3.4).
- **Diferença entre o tamanho declarado e o medido do Motion** (3.4), e o tamanho real de qualquer biblioteca no bundle do Turbopack: a medição usou esbuild.
- **Preço e modelo de cobrança da Motion+** (3.4).
- **Integração de Panda CSS, vanilla-extract e StyleX com o Turbopack** (2.2).
- **Comparação de qualidade de acessibilidade entre os primitivos:** só há a descrição que cada um faz de si (2.3).
- **Versão atual do pnpm:** não conferida.
