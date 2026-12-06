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

(continua)
