Estado: em andamento

# Referências visuais para o Perfil

Pesquisa do ticket [#3](https://github.com/ThiagoPanini/lowprofile/issues/3). Fonte principal: A1 Gallery (MCP), que devolve valores medidos na página viva de cada site (paleta, tipografia, espaçamento, raio, layout). Coleta em 06/12/2026.

> Rascunho em andamento: a seção "Dados brutos" abaixo é o que já foi medido; a síntese em direções vem depois.

## Linha de base: o que um hero "normal" mede

Agregado da A1 sobre 809 seções de hero de todos os tipos de site (`analyze_design_tokens`, `sectionType=hero`), em quartis p25 / mediana / p75:

| Medida | p25 | mediana | p75 |
| --- | --- | --- | --- |
| Título (px) | 44 | 60 | 80 |
| Corpo (px) | 15,25 | 18 | 20 |
| Razão título:corpo | 2,67 | 3,53 | 4,67 |
| Padding da seção (px) | 40 | 100 | 180 |
| Largura máxima do container (px) | 996 | 1260 | 1336 |
| Raio (px) | 8 | 12 | 24 |

Fontes de título mais comuns nesses heros: Inter (37), Geist (17), Switzer (10), Manrope (8), Inter Display (6). Efeitos: borda em 29% das seções, gradiente em 22%, sombra em 20%, backdrop blur em 10%.

## Dados brutos (resumo medido por site, `compare_websites`)

Formato: fundo / superfície / texto; fonte de título e corpo; título típico e do hero; corpo; razão; container; padding de seção; raio; acento; efeitos (fração das seções medidas com o efeito).

- Linear (https://linear.app/homepage, slug `linear-2026`, 1 seção): #08090a; texto #8a8f98 / #d0d6e0 / #f7f8f8 / #62666d; Inter Variable 48 / 15 px; razão 3,2; container 1244; raio 4.
- Resend (https://resend.com/, 11 seções): #000000 / #0b0e14 / #a1a4a5, #f0f0f0; Favorit + Inter (o título do hero é serifado, Domaine Display); hero 96, típico 56, corpo 16; razão 3,6; container 1028; padding 96; raio 16; borda 0,91, gradiente 1,0, sombra 0,45, blur 0,45.
- Unkey (https://www.unkey.com/, 4 seções): #040406 / #121317 / #e3e4e9, #9194a1; Articulat CF + Inter (+ JetBrains Mono); 38 / 16; razão 2,8; container 844; padding 54; raio 6; borda 0,75, gradiente 0,5.
- Huddlekit (https://huddlekit.com, 3 seções): Inter 36 / 16; razão 2,3; container 1024; padding 64; raio 12; sombra 0,67, blur 1,0. (paleta medida veio como #ffffff: leitura não confiável para este site escuro)
- Hypra (https://hypra.studio/, 5 seções): #000000; texto #f0f0f0 / #8f8f8f / #474747; TWK Continental (Medium/Book); hero 70, típico 56, corpo 18; razão 2,8; container 1280; padding 80; raio 16; sombra 1,0, borda 0,8, gradiente 0,6, blur 0,4.
- Lando Norris (https://landonorris.com/, 3 seções): #282c20 e #111112; texto #dde1d2 / #b9bbad; acento #b2c73a; Mona Sans Variable + Brier (display, com palavras serifadas); hero 107, típico 84, corpo 15; razão 5,7; container 1204; padding 50; sem sombra, borda ou gradiente.
- basement.studio (https://basement.studio, 6 seções): #000000 / #2e2e2e; texto #e6e6e6 / #c4c4c4 / #757575; Geist (+ Geist Mono); hero 87, típico 76, corpo 20; razão 3,8; container 1310; padding 64; borda 0,17.
- Eduard Bodak (https://www.eduardbodak.com/, 1 seção): hero claro #f9f4ec sobre #000000; 89 / 24; razão 3,7; container 1352; padding 16.
- Good Fella (https://good-fella.com, 7 seções): #141314 e #eeeeee alternados; acento #fb460d; Aktiv Grotesk + Geist Mono; 59 / 16; razão 3,7; container 1336; padding 128; borda 0,43.
- Phantom Studios (https://www.phantom.land/, 5 seções): #202020 e #000000; Helvetica Now + Ballinger Mono; 42 / 12; razão 3,8; borda 0,4.
- Diegovz (https://diegovz.com/, 5 seções): #000000 / #ffffff; Helvetica Now Display + Text; 36 / 16 (típico); container 572; borda 0,6, gradiente 0,2.
- Modern Practice (https://itsmodernpractice.com/, 8 seções): #1a1a1a / #262626 / #ffffff; acento #76ff63; United Sans + PP Neue Montreal; 60 / 20; razão 3,4; container 1340; padding 110; raio 8; sombra 0,75, gradiente 0,63.
- Huge (https://www.hugeinc.com/, 13 seções): #0d0b0a e #ffffff alternados; acento #ff0090; Matter; hero 285, típico 143, corpo 25; razão 4,1; container 986; raio 8; borda 0,31.
- Eliot Besson (https://www.eliotbesson.com/, 2 seções): #0d0d0d / #fafafa; Arges (condensada) + Geist Mono; 80,5 / 15; razão 5,3; container 822; padding 210; raio 2; borda 0,5.
- United Carriers (https://unitedcarriers.com/, 9 seções): #000000 / #111111 / #ffffff; BT Steinhart + Helvetica Neue; hero 78, típico 58, corpo 13; razão 4,5; container 846; padding 130; raio 50 (pílulas).

Seções de cartões/bento em fundo escuro (`search_sections`, "dark bento grid"):

- Framer (https://www.framer.com/): #000000 / #111111; texto #ffffff / #999999 / #666666; GT Walsheim Medium 54 px, tracking -0,04em, line-height 0,8; corpo Inter 13 px peso 500; gap 25; raio 8 (máx. 50); padding 120; container 1200.
- Liveblocks (https://liveblocks.io/): #000000; texto #918d8d / #ffffff / #635f5f; Suisse 48 px peso 500, lh 1,05; corpo 16; gap 28; raio 8; container 1280.
- Torch: #101211 / #171918; texto #dbdbdb; Switzer 56 px peso 500, tracking -0,02em, lh 1,1; corpo 16 peso 300; gap 20; raio 20; padding 128; container 1240.
- Composio (https://composio.dev/): #0f0f0f / #1e1e1e; acento #3fffdd; ABC Diatype 24 / 16; gap 32; padding 96; container 1240; borda sim.
- ON.energy: #000000 / #202020; texto #afafaf / #eeeeee; Univers Next Pro 117 px peso 250, tracking -0,08em, lh 1,0; corpo 16 peso 300; gap 16; raio 54; container 1332.

Sem medição na A1 (só captura): Erick Velasco, StudioBand, Mallard & Claret, Ilja van Eck, Monolith Studio, Sofia Khegai.

### Bloco 2: detalhe por seção (`get_website_sections`) e mais sites

- Linear, seção medida: título Inter Variable 48 px, peso 510, tracking -0,022em, lh 1,0; corpo 15 px, tracking -0,011em, lh 1,6; texto por área: #8a8f98 81%, #d0d6e0 11%, #62666d 5%, #f7f8f8 4%; gap 64; raio 4.
- Raycast (https://www.raycast.com/, 6 seções): #07080a / #1b1b1f / #2f3031; texto #ffffff, #9c9c9d, #6a6b6c; Inter; títulos 52 px peso 600, lh 1,08; corpo 14 a 16; cartões: raio 12, gap 16, título 16 px peso 600, texto #9c9c9d 83% / #ffffff 17%; container 1064; sombra 0,5, gradiente 0,33, borda 0,17.
- Hypra, por seção: hero TWK 70 px peso 400, tracking -0,03em, lh 0,96; títulos 56 px peso 400, lh 1,0; corpo 18 a 20, tracking -0,02 a -0,03em; superfícies #1c1c1c e #111111 sobre #000000 / #050505; texto #f0f0f0 / #8f8f8f / #474747; raio 16 (cartões), 10 a 12 (botões); gap 16; container 1280; sombra em todas as seções.
- basement.studio, por seção: Geist peso 600 em tudo; hero 87 px, tracking -0,04em, lh 0,9; títulos 76 px, lh 0,89; corpo 20 px peso 600, tracking -0,02em, lh 1,0; texto #c4c4c4 (86 a 96% da área de texto), #e6e6e6 para destaque, #757575 para apoio; nenhum branco puro; gap 12; container 1252 a 1368; sem sombra nem gradiente.
- Huge, hero: Matter 285 px, peso 600, tracking -0,07em, lh 0,88; subtítulo 43 px, tracking -0,05em; superfície escura #0d0b0a; acento #ff0090.
- Studio Primal (https://www.studioprimal.com/, 11 seções): #000000 / #262626; texto #ffffff e #999999; acento #fefe00 (1% da área); hero Greed Narrow 107 px, peso 500, tracking -0,02em, lh 0,87; corpo 23 px peso 600; legendas da grade 12 px peso 500, tracking +0,01em; gap da grade 68; container 1372; sem sombra, borda ou gradiente.
- Diegovz, por seção: Helvetica Now Display 36 px peso 500, tracking -0,009em, lh 1,22; corpo 16 px lh 1,5; #000000 / #ffffff; container 572 a 1140; borda em 3 de 5 seções.
- Artem Astakhov (https://hiartem.com, 1 seção): #000000; Instrument Sans 120 px peso 400, tracking -0,02em, lh 0,9; corpo Inter Display 24 px; raio 12; container 900; sombra, gradiente e blur presentes.
- Sam George (https://www.samgeorge.co/, 1 seção): #222222 / #1a1a1a; texto #ffffff e #898989; rótulos 12 px; raio 20; container 932; borda.
- Christopher Koziol (hero): #16141d / #2e2c37; texto #f9f0fc / #a9a4b2; Sofia Pro 80 px peso 700, tracking -0,02em, lh 0,8; pílulas raio 99.
- Samuel Scalzo (seção): #161616; texto #6b6b6c 83% / #ffffff 17%; PP Neue Montreal 14 / 10 px.
- Echofi (https://echofi-bp.webflow.io/, 4 seções): #0e0803; Helvetica Neue 64 / 19; container 736; padding 207.

Agregados da A1 para o formato "portfolio" (o mais próximo de um Perfil):

| Recorte | Seções | Título p25/med/p75 | Corpo med. | Razão med. | Raio p25/med/p75 | Sombra | Borda | Gradiente | Blur |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hero, todos os sites | 809 | 44 / 60 / 80 | 18 | 3,53 | 8 / 12 / 24 | 20% | 29% | 22% | 10% |
| Hero, sites tipo portfolio | 84 | 25 / 46 / 80 | 18 | 3,17 | 8 / 16 / 40 | 13% | 13% | 10% | 4% |
| Seção de portfólio (grade de trabalhos), todos | 442 | 20 / 32 / 48 | 16 | 2,14 | 6 / 10 / 16 | 9% | 22% | 6% | 4% |

Templates escuros (marcados `isTemplate` na A1), para contraste: Bliex (#000000 + #ffffff, Urbanist 80 / 16, raio 100, padding 120), Mirage (#000000 / #262626, Inter 32,5 / 18, raio 29), Taskco (#080808 + #ffffff, Unbounded + Inter, raio 8, padding 120), FinSight (Be Vietnam Pro 45 / 16, raio 20, padding 100, gradiente 0,38, blur 0,38). Torch e Baseform, citados acima, também são templates.

Fontes sem serifa por número de sites na A1 (`browse_fonts`): Inter 299, Geist 95, Neue Montreal 76 (paga), Suisse 51 (paga), Diatype 42 (paga), Aeonik 41 (paga), Neue Haas Grotesk 32 (paga), Switzer 30, Helvetica Now 30 (paga), IBM Plex Sans 22, Instrument Sans 21, Manrope 20, DM Sans 19, Mona Sans 7. Gratuitas na lista: Inter, Geist, Switzer, IBM Plex Sans, Instrument Sans, Manrope, DM Sans, Bricolage Grotesque, General Sans, Aspekta, BDO Grotesk, Figtree, Mona Sans. Mono: Geist Mono 78, IBM Plex Mono 28, JetBrains Mono 24, Fragment Mono 20, DM Mono 11 (todas gratuitas); Berkeley Mono 8 (paga). Par mais comum com Geist: Geist Mono (53 sites).

### Bloco 3: mais sites, contraste calculado e fontes da web

- Frames (https://withframes.com/, 2 seções): #000000 / #1d1d1f; texto #f5f5f7 / #86868b; system-ui 30 / 18; raio 20; container 1214; padding 160; borda 0,5.
- Supercommon Systems (https://supercommon.systems/, 1 seção): #000000; Akt Variable Thin 37 / 17; gradiente 1,0.
- Sem medição: Victoria Gee (https://victoriagee.es/en/), Intercom Design (https://intercom.design/).

Contraste WCAG calculado por mim sobre os pares medidos (fórmula de luminância relativa da WCAG 2.2):

- Texto principal: Linear #f7f8f8 em #08090a = 18,7:1; Hypra #f0f0f0 em #000 = 18,4:1; Unkey #e3e4e9 em #040406 = 16,1:1; basement #c4c4c4 em #000 = 12,0:1. Branco puro em preto puro = 21:1.
- Texto secundário: Linear #8a8f98 = 6,1:1; Raycast #9c9c9d = 7,3:1; Hypra #8f8f8f = 6,5:1; Unkey #9194a1 = 6,8:1; Frames #86868b = 5,8:1; Studio Primal #999999 = 7,4:1; Resend #a1a4a5 = 8,4:1.
- Texto terciário: Linear #62666d = 3,5:1; Raycast #6a6b6c = 3,8:1; Framer #666666 = 3,7:1; basement #757575 = 4,6:1.
- Degrau fundo para superfície: Raycast #1b1b1f em #07080a = 1,17:1; Hypra #1c1c1c em #000 = 1,23:1; Frames #1d1d1f em #000 = 1,25:1; Unkey #121317 em #040406 = 1,10:1; Framer #111111 em #000 = 1,11:1; Sam George #1a1a1a em #222222 = 1,09:1.
- Acentos sobre o próprio fundo: Studio Primal #fefe00 = 19,4:1; Modern Practice #76ff63 = 13,5:1; Lando Norris #b2c73a = 7,6:1; Huge #ff0090 = 5,3:1; Good Fella #fb460d = 5,3:1.

Fontes da web já lidas:

- Baseline (repositório web-features, lido em 06/12/2026): scroll-driven animations Baseline "newly available" desde 27/10/2026 (Chrome 115, Safari 26, Firefox 159); View Transitions no mesmo documento desde 14/10/2025; View Transitions entre documentos ainda fora do Baseline (sem Firefox); backdrop-filter desde 16/09/2024; @property desde 09/07/2024; color-mix e oklab "widely available" desde 09/11/2025; text-wrap balance "widely available" desde 13/11/2026. https://github.com/web-platform-dx/web-features/tree/main/features
- Vercel Web Interface Guidelines: https://vercel.com/design/guidelines
- Emil Kowalski, "Great animations": https://emilkowal.ski/ui/great-animations
- Linear, "How we redesigned the Linear UI (part II)", 28/03/2024: https://linear.app/now/how-we-redesigned-the-linear-ui
- Anthropic, "Improving frontend design through Skills", 12/11/2025: https://claude.com/blog/improving-frontend-design-through-skills
- Anthropic, skill frontend-design: https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md
- GSAP gratuito: https://gsap.com/pricing/
- Mona Sans (OFL 1.1; eixos wght 200 a 900, wdth 75 a 125, ital, opsz): https://github.com/github/mona-sans
- Geist (OFL 1.1; Sans, Mono, Pixel; pacote npm `geist`): https://vercel.com/font
- Inter (OFL 1.1; peso 100 a 900; eixo de tamanho óptico text/display): https://rsms.me/inter/
- WCAG 2.2, 1.4.3 (4,5:1 para texto; 3:1 para texto grande) e 1.4.11 (3:1 para componentes): https://www.w3.org/TR/WCAG22/

Sondagem do CSS/JS público dos sites (script próprio, contagem de assinaturas):

- Linear (https://linear.app/): easing dominante `cubic-bezier(.32,.72,0,1)` (7 ocorrências); durações mais comuns 160 ms (39), 120 ms (11), 100 e 200 ms (7 cada); `mask-image` 119, `linear-gradient` 193, `radial-gradient` 82, `box-shadow` 82, `color-mix` 75, `@property` 54, `prefers-reduced-motion` 42, `tabular-nums` 28, `backdrop-filter` 20, view transitions 13; raio mais comum 8 px (36) e 4 px (17); `letter-spacing: -.022em`; fontes Inter Variable e Berkeley Mono.
- Raycast (https://www.raycast.com/): easing dominante `cubic-bezier(.23,1,.32,1)` (21), depois `.4,0,.22,.96` (7) e `.16,1,.3,1` (6); durações 300 ms (88), 200 ms (46), 150 ms (23); `box-shadow` 167, `linear-gradient` 171, `mask-image` 140, `radial-gradient` 89, `backdrop-filter` 63; raios 4, 6, 10 e 8 px.

### Bloco 4: movimento por site, layout de hero e leitura das fontes da web

Mesma sondagem, estendida em 06/12/2026 a mais 15 sites (HTML da home, até 15 arquivos CSS e 25 JS por site; conta assinaturas no código público, não uso em tela; utilitários de Tailwind inflam as contagens de CSS):

- Unkey (https://www.unkey.com/): Next.js; sem GSAP, Lenis ou WebGL; CSS `cubic-bezier(.4,0,.2,1)`; durações 300 e 150 ms; `box-shadow` 22, `color-mix` 17, `radial-gradient` 8, `mask-image` 6, `prefers-reduced-motion` 2; tracking -.01 e -.02em; raio .25 e .375rem.
- Resend (https://resend.com/): Next.js; sem GSAP, Lenis ou WebGL; CSS `cubic-bezier(.4,0,.2,1)` (83) e `.36,.66,.6,1` (12); durações 150 ms (68), 200 (18), 300 (12); `color-mix` 1108, `linear-gradient` 377, `box-shadow` 215, `backdrop-filter` 116, `mask-image` 114, `radial-gradient` 68, `mix-blend-mode` 30, `prefers-reduced-motion` 15, `animation-timeline` 8.
- Liveblocks (https://liveblocks.io/): Next.js; sem GSAP ou Lenis; CSS `0,0,.2,1` (17), `.4,0,.2,1` (13), `.16,1,.3,1` (11); durações 150 ms (28), 300 (10), 100 (9); `linear-gradient` 177, `box-shadow` 152, `mask-image` 142, `radial-gradient` 37, `backdrop-filter` 26, `prefers-reduced-motion` 8.
- Frames (https://withframes.com/): página estática de 19 KB de CSS; `<video>`; `linear-gradient` 6, `backdrop-filter` 1; sem transições declaradas.
- Hypra (https://hypra.studio/): nenhuma biblioteca de animação detectada (44 KB de JS); `<video>` e `<canvas>`; CSS `cubic-bezier(0.2,0.7,0.2,1)`; durações 160 e 420 ms; `box-shadow` 115, `backdrop-filter` 31, `linear-gradient` 30, `mask-image` 18, `clip-path` 14, `conic-gradient` 5, `prefers-reduced-motion` 9, `tabular-nums` 9; tracking em px (-0,16 / -0,14 / -0,1).
- basement.studio (https://basement.studio/): Next.js + three.js + React Three Fiber (contexto WebGL) + Motion; CSS `.4,0,.2,1` (14); 150 ms (13); JS com durações 0,3 / 0,4 / 0,8 s; tracking -.03em (12), -.04em (11), -.02em (6); `box-shadow` 26, `prefers-reduced-motion` 2.
- Framer (https://www.framer.com/): runtime próprio da Framer; curva `.44,0,.56,1`; durações 0,4 s (39) e 1 s (34); tracking -.04em; raio 8 px (29); `linear-gradient` 61, `mask-image` 12.
- Good Fella (https://good-fella.com/): Next.js + GSAP + SplitText + Lenis + Motion; eases `power3.out` (10), `power2.out` (10), `power3.inOut` (8); durações 0,5 s (27), 0,6 (14), 0,8 (12); CSS `.33,1,.68,1`; tracking -.05em; `backdrop-filter` 8, `prefers-reduced-motion` 1.
- Diegovz (https://diegovz.com/): Lottie + `<canvas>`; 105 `@keyframes`; CSS `0.3,0,0.7,1` (22); durações 500 ms (36), 300 (25), 700 (24); `backdrop-filter` 68, `clip-path` 36.
- Huge (https://www.hugeinc.com/): Next.js + GSAP + Lenis + `<video>`; CSS `cubic-bezier(.625,.05,0,1)` (13); durações 300 ms (8), 200 (4), 500 (3); JS `power2.out` (6), `power2.inOut` (5), `power4.inOut` (4), durações 0,8 / 0,4 / 0,6 s; tracking -.05em (8); `prefers-reduced-motion` 18; `backdrop-filter` 19.
- Studio Primal (https://www.studioprimal.com/): Webflow + GSAP + SplitText + Lenis + Barba + Lottie + `<video>`; JS `power2.out` (12); CSS `0,.6,.355,1`; `backdrop-filter` 22, `linear-gradient` 16; nenhuma ocorrência de `prefers-reduced-motion` no CSS.
- Lando Norris (https://landonorris.com/): Webflow + GSAP + SplitText + Lenis + three.js (WebGL) + Rive; 6,2 MB de JS nos 13 arquivos lidos; JS `power2.out` (144), `power2.inOut` (62), `expo.inOut` (48); durações 0,5 s (87), 2 s (75), 0,6 (56); CSS `.19,1,.22,1`; `clip-path` 36, `mask-image` 18, `mix-blend-mode` 8; nenhuma ocorrência de `prefers-reduced-motion` no CSS.
- Eliot Besson (https://www.eliotbesson.com/): Webflow + GSAP + Lenis + Lottie + `<video>`; CSS `cubic-bezier(.16,1,.3,1)` (49); durações 200 ms (7), 250 (3); JS 500 / 650 / 700 ms; `backdrop-filter` 16; nenhuma ocorrência de `prefers-reduced-motion` no CSS.
- Artem Astakhov (https://hiartem.com/): site Framer; curva `.44,0,.56,1` (9); durações 0,4 s (45); raio 8 px (17); `mix-blend-mode` 7.
- United Carriers (https://unitedcarriers.com/): Webflow + GSAP + Lenis + Barba + `<video>` + `<canvas>`; CSS `.445,.05,.55,.95` (26); durações 400 ms (114), 300 (24), 500 (15); JS `power3.inOut` (17), `circ.inOut` (6); `mask-image` 16, `clip-path` 14; nenhuma ocorrência de `prefers-reduced-motion` no CSS.

Layout de hero (`get_website_sections`, `sectionType=hero`):

- basement.studio: 1 coluna, densidade 0,78; a captura do hero é uma cena 3D navegável, com o título Geist 87 px peso 600 por cima; sem borda, sombra ou gradiente. https://www.a1.gallery/website/basement-studio
- Studio Primal: alinhamento central, 1 coluna, densidade 0,61; título Greed Narrow 107 px peso 500, lh 0,87, com metade da frase em #fefe00; corpo Neue Montreal 23 px peso 600 num bloco deslocado à direita; padding superior 139; gap 107; container 1372. https://www.a1.gallery/website/studio-primal
- Raycast (a única seção de hero medida é de uma subpágina): central, 1 coluna, densidade 0,27; Inter 40 px peso 500, lh 1,15; container 544. https://www.a1.gallery/website/raycast

### Bloco 5: Linear e Raycast, grades escuras, capturas, fontes e Baseline conferido

Bibliotecas de Linear e Raycast (mesma sondagem, só a home): as duas rodam em Next.js e não trazem GSAP, Lenis, WebGL nem Motion nos arquivos lidos (605 KB e 1.834 KB de JS). `prefers-reduced-motion` no CSS: 8 e 12 ocorrências nesta leitura; a contagem maior registrada acima (42 no Linear) veio de um conjunto de arquivos diferente.

Fonte da Hypra: os tokens da A1 devolvem o nome ofuscado (". Medium" / ". Book"). O CSS do site declara "Hypra Sans" e carrega `c-book`, `c-regular`, `c-medium`, `c-light`, `hypra-display-regular`, `dot-*`, `fragment-mono-400` e `inter-400`. O nome comercial TWK Continental, registrado no bloco 1, não aparece no CSS: fica como não confirmado.

Grades de trabalhos em sites escuros do tipo portfolio (`search_sections`, "dark", `sectionType=portfolio`, `websiteType=portfolio`):

- David Rinman (https://www.a1.gallery/website/david-rinman): #000000 / #ffffff; Monument Grotesk 22 px peso 400, lh 1,2; 3 colunas; gap 10; container 1024.
- Petar Zeman (https://www.a1.gallery/website/petar-zeman): #121110 / #f0ebe6; IBM Plex Sans 21 / 14 px, tracking -0,006em; 3 colunas.
- Debut Studio (https://www.a1.gallery/website/debut-studio): #0a0a0a / #f7f7f7; General Sans 36 / 16 px, lh 1,4; 1 coluna; gap 128; raio 10; borda.
- Samuel Scalzo (https://www.a1.gallery/website/samuel-scalzo): #161616 / #919191; PP Neue Montreal 14 px; lista em 1 coluna, densidade 0,67; raio 10; gap 10; borda; os rótulos seguem o molde "PROJECT /01 BRANDING — WEB DESIGN — ART DIRECTION", com "→" depois de cada nome.
- Primary Works (https://www.a1.gallery/website/primary-works): grade escura irregular, com imagens de tamanhos diferentes e muito vazio entre elas (captura); sem tokens medidos.

O que as capturas da A1 mostram (`compare_websites` com imagem):

- Linear (https://www.a1.gallery/website/linear-2026): título de duas linhas alinhado à esquerda, uma linha de apoio pequena, e a interface do próprio produto dentro de uma moldura com um clarão cinza suave por baixo; depois uma faixa de logos e um parágrafo grande em dois tons (branco e cinza).
- Hypra (https://www.a1.gallery/website/hypra): hero centralizado, título em cinza claro; três faixas de cartões de imagem de cantos arredondados, de borda a borda, que escurecem até sumir no preto; parágrafo grande em dois tons.
- Huge (https://www.a1.gallery/website/huge): "Hello." gigante alinhado à esquerda, sobre um "H" inflável em 3D na cor do acento; segunda frase com uma única palavra em #ff0090; coluna de links com "→".
- Eliot Besson (https://www.a1.gallery/website/eliot-besson): título centralizado em caixa alta condensada; rótulos pequenos em caixa alta monoespaçada; fileira de seis miniaturas; o menu traz "Templates".

Eixos das famílias gratuitas no Google Fonts (https://fonts.google.com/metadata/fonts, lido em 06/12/2026):

| Família | Eixos |
| --- | --- |
| Inter | opsz 14 a 32, wght 100 a 900 |
| Geist | wght 100 a 900 |
| Geist Mono | wght 100 a 900 |
| Mona Sans | wdth 75 a 125, wght 200 a 900 |
| Instrument Sans | wdth 75 a 100, wght 400 a 700 |
| Bricolage Grotesque | opsz 12 a 96, wdth 75 a 100, wght 200 a 800 |
| Archivo | wdth 62 a 125, wght 100 a 900 |
| DM Sans | opsz 9 a 40, wght 100 a 1000 |
| Manrope | wght 200 a 800 |
| Figtree | wght 300 a 900 |

Preço das pagas, como a página de cada fundição mostra em 06/12/2026:

- Neue Montreal: "Licenses start at $40". https://pangrampangram.com/products/neue-montreal
- Greed: "Buy Starting 75 €"; a família de 12 estilos aparece com os valores 360 € e 900 €. https://displaay.net/typeface/greed/
- Matter: "Buy Starting 55 €"; a família de 16 estilos aparece com os valores 352 € e 880 €. https://displaay.net/typeface/matter/
- Arges: a página só mostrou a assinatura "Font Pack, from 9€ a month". https://blazetype.eu/typefaces/arges
- Não medido: qual dos dois valores de Greed e Matter é o preço com desconto, o que cada licença cobre (web, tráfego), e os preços de TWK Continental, GT Walsheim, Suisse, Aktiv Grotesk, Helvetica Now, Favorit, Articulat CF e BT Steinhart.

Baseline conferido de novo nos arquivos `.yml.dist` do web-features (https://github.com/web-platform-dx/web-features/tree/main/features), em 06/12/2026:

| Recurso | Estado | Desde | Suporte |
| --- | --- | --- | --- |
| Scroll-driven animations | newly available | 27/10/2026 | Chrome 115, Firefox 159, Safari 26 |
| View Transitions (mesmo documento) | newly available | 14/10/2025 | Chrome 111, Firefox 144, Safari 18 |
| View Transitions entre documentos | fora do Baseline | - | Chrome 126, Safari 18.2, sem Firefox |
| `backdrop-filter` | newly available | 16/09/2024 | Chrome 76, Firefox 103, Safari 18 |
| `@property` | newly available | 09/07/2024 | Chrome 85, Firefox 128, Safari 16.4 |
| `text-wrap: balance` | widely available | 13/11/2026 | Chrome 114, Firefox 121, Safari 17.5 |
| `color-mix()` e oklab | widely available | 09/11/2025 | Chrome 111, Firefox 113, Safari 16.2 / 15.4 |

`prefers-reduced-motion` no JS dos sites de maior movimento (ocorrências; no CSS de quatro deles a contagem é zero): Huge 13, Good Fella 15, Studio Primal 9, basement.studio 6, United Carriers 3, Eliot Besson 2, Lando Norris 1. A ocorrência pode ser da própria biblioteca; o comportamento real com a preferência ligada não foi medido.

Contraste WCAG, pares adicionais (mesma fórmula):

- Texto principal: Raycast #ffffff em #07080a = 20,0:1; Huge #ffffff em #0d0b0a = 19,6:1; Eliot Besson #fafafa em #0d0d0d = 18,6:1; basement #e6e6e6 em #000 = 16,8:1; Good Fella #eeeeee em #141314 = 16,0:1; Lando Norris #dde1d2 em #282c20 = 10,7:1.
- Texto secundário e terciário: Framer #999999 = 7,4:1; Lando Norris #b9bbad = 7,3:1; Liveblocks #918d8d = 6,4:1; Samuel Scalzo #919191 em #161616 = 5,7:1; Liveblocks #635f5f = 3,3:1; Hypra #474747 = 2,3:1.
- Degrau de superfície: Hypra #111111 em #000 = 1,11:1; Studio Primal #262626 em #000 = 1,39:1; Raycast #2f3031 em #07080a = 1,52:1; basement #2e2e2e em #000 = 1,55:1.
- Acentos: Composio #3fffdd em #0f0f0f = 15,1:1.

Trechos das fontes da web que sustentam a síntese (lidos em 06/12/2026):

- Anthropic, blog: sem orientação, um modelo "will almost always conform to Inter fonts, purple gradients on white backgrounds, and minimal animations"; a causa apontada é "distributional convergence". https://claude.com/blog/improving-frontend-design-through-skills
- Anthropic, skill frontend-design: lista os agrupamentos em que o design gerado por IA cai hoje, entre eles "a near-black background with a single bright acid-green or vermilion accent", "the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow [...] and gradient washes as decoration" e o "template chrome": rótulo em caixa alta espaçada sobre cada título, pontos medianos entre metadados, travessão espaçado em rótulos, "tinted near-black (#0B0B0B, #111) standing in for black", monoespaçada para rótulos pequenos e "→" em links. Também: "fade-and-slide-up entrances on each section and hover transitions on every card are the generic default and read as AI-generated"; destacar uma palavra do título com cor ou peso é um dos sinais mais comuns; "Spend your boldness in one place". E a ressalva: "All traits are legitimate for some briefs, but they are defaults rather than choices". https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md
- Vercel, Web Interface Guidelines: "Layered shadows. Mimic ambient + direct light with at least two layers"; "Crisp borders. Combine borders & shadows; semi-transparent borders improve edge clarity"; "Nested radii. Child radius ≤ parent radius & concentric"; "Hue consistency"; "Optical alignment. Adjust ±1px when perception beats geometry"; "Deliberate alignment"; "Tabular numbers for comparisons"; "Never transition: all"; "Compositor-friendly" (animar `transform` e `opacity`); "Necessity check. Only animate when it clarifies cause & effect or when it adds deliberate delight"; "Interruptible"; "Honor prefers-reduced-motion"; "Prefer CSS > Web Animations API > JavaScript libraries"; "Minimum contrast. Prefer APCA over WCAG 2". https://vercel.com/design/guidelines
- Emil Kowalski: "The best type of easing for this purpose is ease-out"; "Your animations should also usually be shorter than 300ms"; "It's easy to start adding animations everywhere. The user then becomes overwhelmed and animations lose their impact"; animar com `transform` e `opacity`. https://emilkowal.ski/ui/great-animations
- Linear: o tema inteiro sai de três variáveis ("base color, accent color, and contrast") no espaço LCH; o redesenho reduziu "visual noise", alinhou rótulos, ícones e botões, e adotou Inter Display nos títulos "to add more expression". https://linear.app/now/how-we-redesigned-the-linear-ui
- GSAP: "GSAP is now 100% free for all users, thanks to Webflow's support", com a biblioteca inteira incluída. https://gsap.com/pricing/
