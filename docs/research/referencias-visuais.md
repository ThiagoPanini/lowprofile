Estado: concluída

# Referências visuais para o Perfil

Pesquisa do ticket [#3](https://github.com/ThiagoPanini/lowprofile/issues/3), coletada em 06/12/2026. Duas fontes de medida:

- **A1 Gallery** (MCP): valores medidos na página viva de cada site (paleta, tipografia, espaçamento, raio, layout, efeitos). A ficha de cada site fica em `https://www.a1.gallery/website/<slug>`.
- **Sondagem do CSS e do JS público** de 17 sites, por script próprio: conta assinaturas no código (bibliotecas, curvas, durações, propriedades). Não mede o que acontece na tela.

A síntese vem primeiro. Os dados brutos, na ordem em que foram coletados, ficam depois da linha divisória, e todo número da síntese sai de lá.

## Fechado, hipótese e pendente

- **Requisito confirmado** ([Notas do mapa, #2](https://github.com/ThiagoPanini/lowprofile/issues/2)): dark, sem fonte serifada, sem gradiente extravagante, sem cara de página feita por IA; impacto visual com acabamento impecável; minimalismo que não chama atenção também erra o alvo.
- **Restrição confirmada** ([pesquisa do Spotify](https://github.com/ThiagoPanini/lowprofile/blob/research/spotify-pilar-musica/docs/research/spotify-pilar-musica.md)): a capa de álbum aparece na forma original e o Embed não pode ser alterado nem encoberto. O detalhe está em "Restrições do Spotify", abaixo.
- **Hipótese**: tudo o que este arquivo diz sobre como uma direção ficaria no Perfil e nos Pilares. Nenhum site medido é uma rede social de perfis; a transposição é leitura minha, e só o protótipo confirma.
- **Decisão pendente**: a direção (ou a mistura), a família tipográfica, o acento e a pilha de movimento. É do dono, no ticket [#16](https://github.com/ThiagoPanini/lowprofile/issues/16).

## Resposta curta

Três direções cobrem o espectro. As três são preto ou quase-preto com cinzas e sem serifa; o que muda é o tamanho do título, o espaço que a imagem ocupa e de onde vem o movimento. A régua é o agregado da A1 para 809 heros: título de 44 / 60 / 80 px (p25 / mediana / p75) e razão título:corpo de 2,67 / 3,53 / 4,67.

| | A. Precisão (contida) | B. Vitrine (meio) | C. Cartaz (impactante) |
| --- | --- | --- | --- |
| Onde está o impacto | No detalhe visto de perto | No conteúdo em imagem | Na tipografia gigante e no scroll |
| Referências | Linear, Raycast, Unkey, Liveblocks, Resend | Hypra, basement.studio, Framer, Good Fella, Modern Practice | Huge, Studio Primal, Eliot Besson, United Carriers, Lando Norris |
| Fundo | #040406 a #08090a, ou #000000 | #000000 (até #1a1a1a) | #000000 a #111112 |
| Título | 38 a 56 px | 54 a 87 px | 78 a 285 px |
| Peso, tracking, entrelinha | 500 a 600; -0,02em; 1,0 a 1,08 | 400 a 600; -0,03 a -0,04em; 0,8 a 0,96 | 400 a 600; -0,02 a -0,07em; 0,87 a 0,9 |
| Corpo | 14 a 16 px | 18 a 20 px | 13 a 25 px |
| Razão título:corpo | 2,8 a 3,6 | 2,8 a 4,35 | 4,1 a 5,7 |
| Raio | 4 a 12 | 8 a 16 | 2 a 8, ou pílula |
| Container | 844 a 1280 | 1200 a 1368 | 822 a 1372 |
| Efeitos | Borda fina, máscara, clarão discreto, sombra | Sombra em camadas e blur, ou nenhum | Nenhum: sem sombra, sem gradiente |
| Movimento | CSS, 120 a 300 ms | CSS de 150 a 420 ms e um momento orquestrado | GSAP + Lenis, 0,4 a 0,8 s |
| Fontes gratuitas que servem | Inter (eixo óptico), Geist | Geist, Switzer, General Sans | Mona Sans, Bricolage Grotesque, Archivo |

O que separa "impecável" de "genérico feito por IA" não são os ingredientes: os templates da A1 usam o mesmo preto e as mesmas fontes das referências, e várias referências carregam os sinais que a Anthropic lista como padrão de modelo. A diferença medida está na hierarquia (de raio, de cinza, de tracking) e na contenção; a seção própria, abaixo, dá os números.

## O que os melhores sites dark fazem, em números

- **Fundo.** Preto puro (Resend, Hypra, basement.studio, Framer, Liveblocks, Studio Primal, United Carriers) ou quase-preto de #040406 a #1a1a1a (Unkey, Raycast, Linear, Huge, Eliot Besson, Good Fella, Modern Practice).
- **Superfície.** Um degrau mínimo acima do fundo: de 1,09:1 a 1,25:1 em Sam George, Unkey, Framer, Hypra, Raycast e Frames; até 1,39:1 a 1,55:1 em Studio Primal, Raycast (segunda superfície) e basement.studio. A elevação é quase invisível e quem desenha a borda do cartão é a borda, não o contraste.
- **Texto.** Três ou quatro cinzas. Principal de 12,0:1 (basement.studio, #c4c4c4) a 20,0:1 (Raycast, #ffffff); secundário de 5,7:1 a 8,4:1; terciário de 2,3:1 a 4,6:1. O cinza secundário ocupa a maior parte da área de texto: 81% no Linear, 83% nos cartões do Raycast; no basement.studio, 86 a 96% do texto é #c4c4c4 e não há branco puro.
- **Tipografia.** O tracking aperta com o tamanho: -0,022em a 48 px (Linear), -0,03 e -0,04em a 70 e 87 px (Hypra, basement.studio), -0,07em a 285 px (Huge). A entrelinha cai abaixo de 1 a partir de 70 px: 0,96 (Hypra), 0,9 (basement.studio), 0,88 (Huge), 0,87 (Studio Primal). Pesos fora do degrau padrão aparecem: 510 no Linear, 250 na ON.energy.
- **Raio.** De 2 a 16 px nas referências, com valor diferente para cartão e botão (Hypra: 16 e 10 a 12; Raycast: 12 nos cartões, 4 a 10 nos controles). A mediana da A1 para heros é 12.
- **Efeitos.** Menos do que a média, não mais. Na A1, 29% dos heros têm borda, 22% gradiente, 20% sombra e 10% blur; nos heros de portfolio, 13%, 10%, 13% e 4%. Huge, Studio Primal, Lando Norris e Eliot Besson não têm sombra nem gradiente em nenhuma seção medida.
- **Layout.** Container de 822 a 1372 px. Hero alinhado à esquerda (Linear, Huge) ou centralizado (Hypra, Studio Primal, Eliot Besson), em uma coluna nos três heros medidos. Grades escuras de trabalhos: 3 colunas com gap de 10 (David Rinman, Petar Zeman) ou lista de uma coluna (Samuel Scalzo; Debut Studio com gap de 128). Cartões: gap de 16 a 28 (Raycast, Hypra, Framer, Liveblocks).
- **Movimento.** Dois mundos. Os sites de produto (Linear, Raycast, Unkey, Resend, Liveblocks) rodam em Next.js sem GSAP, Lenis nem WebGL, com transições de 120 a 300 ms em CSS. Os sites de impacto (Huge, Studio Primal, Lando Norris, Eliot Besson, United Carriers) usam GSAP + Lenis nos cinco, com durações de 0,4 a 0,8 s.

## Direção A: Precisão (contida)

O impacto está no detalhe: cinzas, bordas e transições que só aparecem de perto.

**Referências**

1. **Linear** (https://linear.app/homepage): fundo #08090a; texto em quatro cinzas (#f7f8f8, #d0d6e0, #8a8f98, #62666d); Inter Variable 48 px, peso 510, tracking -0,022em, entrelinha 1,0; corpo 15 px, entrelinha 1,6; razão 3,2; container 1244; raio 4 (8 e 4 px são os mais comuns no CSS).
2. **Raycast** (https://www.raycast.com/): #07080a com superfícies #1b1b1f e #2f3031; texto #ffffff / #9c9c9d / #6a6b6c; Inter 52 px peso 600, entrelinha 1,08; corpo 14 a 16; cartões de raio 12 e gap 16; container 1064; sombra em 0,5 das seções, gradiente em 0,33.
3. **Unkey** (https://www.unkey.com/): #040406 / #121317; texto #e3e4e9 / #9194a1; Articulat CF + Inter + JetBrains Mono; 38 / 16 px; razão 2,8; container 844; padding 54; raio 6; borda em 0,75 das seções.
4. **Liveblocks** (https://liveblocks.io/): #000000; texto #ffffff / #918d8d / #635f5f; Suisse 48 px peso 500, entrelinha 1,05; corpo 16; gap 28; raio 8; container 1280.
5. **Resend** (https://resend.com/): #000000 / #0b0e14; texto #f0f0f0 / #a1a4a5; Favorit + Inter; títulos típicos de 56 px, corpo 16; razão 3,6; container 1028; padding 96; raio 16; borda em 0,91 das seções, blur em 0,45. Vale pelo sistema: o título do hero é serifado (Domaine Display, 96 px) e fica fora do limite do dono.

**Valores que a definem.** Título de 38 a 56 px, abaixo da mediana de 60; peso 500 a 600; tracking perto de -0,02em; entrelinha 1,0 a 1,08; corpo 14 a 16; razão 2,8 a 3,6; raio 4 a 12; superfície a 1,10:1 ou 1,17:1 do fundo (Unkey, Raycast), delimitada por borda.

**Fontes.** Medidas: Inter e Inter Variable (gratuita); Articulat CF, Suisse e Favorit (pagas); JetBrains Mono (gratuita) e Berkeley Mono (paga) nos rótulos. Caminho gratuito: Inter com o eixo óptico (opsz 14 a 32; a Linear diz usar Inter Display nos títulos) ou Geist com Geist Mono.

**Efeitos e movimento.** Borda fina, máscara (`mask-image`: 119 ocorrências no Linear, 140 no Raycast, 142 no Liveblocks, 114 no Resend), clarão radial discreto (`radial-gradient`: 82, 89, 37 e 68) e sombra. Nenhum dos cinco carrega GSAP, Lenis ou WebGL; todos rodam em Next.js. Linear: `cubic-bezier(.32,.72,0,1)` com 160 e 120 ms. Raycast: `cubic-bezier(.23,1,.32,1)` com 300, 200 e 150 ms. Unkey, Resend e Liveblocks: `.4,0,.2,1` com 150 a 300 ms.

**No Perfil (hipótese).** Nickname em 48 a 56 px; os Pilares como cartões de raio 12 e gap 16, com dado denso: faixas com números tabulares, repositórios com rótulo monoespaçado, Momentos em miniatura.

**Onde ela falha.** É a que os números põem mais perto do "minimalismo que não chama atenção": título abaixo da mediana da A1 e efeitos discretos. A Linear compensa pondo a interface do próprio produto no hero; um Perfil não tem esse recurso. É também a mais imitada: Inter é a fonte mais comum da A1 (299 sites) e a primeira que a Anthropic cita como escolha padrão de um modelo ([blog](https://claude.com/blog/improving-frontend-design-through-skills)).

## Direção B: Vitrine (intermediária)

O impacto está no conteúdo em imagem, grande, sobre preto puro; a interface recua.

**Referências**

1. **Hypra** (https://hypra.studio/): #000000 com superfícies #111111 e #1c1c1c; texto #f0f0f0 / #8f8f8f / #474747; hero de 70 px, peso 400, tracking -0,03em, entrelinha 0,96; títulos de 56; corpo 18 a 20; razão 2,8; container 1280; padding 80; raio 16 nos cartões e 10 a 12 nos botões; gap 16; sombra em todas as seções medidas, borda em 0,8, blur em 0,4.
2. **basement.studio** (https://basement.studio/): #000000 / #2e2e2e; texto #c4c4c4, com #e6e6e6 no destaque e #757575 no apoio; Geist peso 600 em tudo; hero de 87 px, tracking -0,04em, entrelinha 0,9; corpo 20 px; razão 3,8 (4,35 no hero); gap 12 a 16; container 1252 a 1368; sem sombra nem gradiente.
3. **Framer** (https://www.framer.com/): #000000 / #111111; texto #ffffff / #999999 / #666666; GT Walsheim Medium 54 px, tracking -0,04em, entrelinha 0,8; corpo Inter 13 px peso 500; gap 25; raio 8; padding 120; container 1200.
4. **Good Fella** (https://good-fella.com): #141314 alternado com #eeeeee; acento #fb460d; Aktiv Grotesk + Geist Mono; 59 / 16 px; razão 3,7; container 1336; padding 128; borda em 0,43 das seções.
5. **Modern Practice** (https://itsmodernpractice.com/): #1a1a1a / #262626; acento #76ff63; United Sans + PP Neue Montreal; 60 / 20 px; razão 3,4; container 1340; padding 110; raio 8; sombra em 0,75 das seções. Movimento não medido.

**Valores que a definem.** Preto puro; título de 54 a 87 px, da mediana até logo acima do p75; tracking -0,03 a -0,04em; entrelinha 0,8 a 0,96; corpo 18 a 20; raio 8 a 16; container 1200 a 1368; a imagem ocupa a maior parte da tela (densidade 0,78 no hero do basement.studio).

**Fontes.** Medidas: Geist (gratuita), GT Walsheim, Aktiv Grotesk e PP Neue Montreal (pagas; Neue Montreal a partir de US$ 40) e a sans da Hypra (nome comercial não confirmado); Geist Mono nos rótulos. Caminho gratuito: Geist em peso 600, que é o que o basement.studio faz, Switzer ou General Sans (gratuitas segundo a A1; General Sans medida no Debut Studio).

**Efeitos e movimento.** Dois jeitos de carregar o acabamento. A Hypra faz tudo em CSS, com 44 KB de JS e nenhuma biblioteca de animação detectada: `box-shadow` 115, `backdrop-filter` 31, `mask-image` 18, curva `cubic-bezier(0.2,0.7,0.2,1)` com 160 e 420 ms. O basement.studio não usa efeito de CSS e gasta tudo num momento só, a cena 3D do hero (three.js + React Three Fiber, em Next.js). Good Fella revela texto com GSAP + SplitText + Lenis, `power3.out`, 0,5 a 0,8 s. Framer: runtime próprio, 0,4 e 1 s.

**No Perfil (hipótese).** Nickname em 70 a 87 px; cada Pilar entra como faixa de conteúdo: fotos e vídeos dos Momentos grandes, capas intactas, repositórios em cartão. Um único momento orquestrado na carga.

**Onde ela falha.** Depende da imagem que a pessoa publica: com pouco conteúdo, sobra preto. E a imagem mais forte do Pilar Música, a capa, é a que menos aceita tratamento (ver restrições).

## Direção C: Cartaz (impactante)

O impacto está no tamanho do tipo e na coreografia de scroll; a página se comporta como peça gráfica.

**Referências**

1. **Huge** (https://www.hugeinc.com/): seções #0d0b0a alternadas com #ffffff; acento #ff0090; Matter 285 px no hero, peso 600, tracking -0,07em, entrelinha 0,88; título típico de 143; corpo 25; razão 4,1; container 986; raio 8; sem sombra nem gradiente. Next.js + GSAP + Lenis.
2. **Studio Primal** (https://www.studioprimal.com/): #000000 / #262626; texto #ffffff / #999999; acento #fefe00; Greed Narrow 107 px, peso 500, tracking -0,02em, entrelinha 0,87; corpo 23 px peso 600; legendas de 12 px; gap da grade 68; container 1372; sem sombra, borda ou gradiente. Webflow + GSAP + SplitText + Lenis + Barba.
3. **Eliot Besson** (https://www.eliotbesson.com/): #0d0d0d / #fafafa; Arges condensada em caixa alta + Geist Mono; 80,5 / 15 px; razão 5,3; container 822; padding 210; raio 2. Webflow + GSAP + Lenis; `cubic-bezier(.16,1,.3,1)`.
4. **United Carriers** (https://unitedcarriers.com/): #000000 / #111111; BT Steinhart + Helvetica Neue; hero de 78, típico de 58, corpo 13; razão 4,5; container 846; padding 130; pílulas de raio 50. Webflow + GSAP + Lenis + Barba; 400 ms.
5. **Lando Norris** (https://landonorris.com/): #282c20 e #111112; texto #dde1d2; acento #b2c73a; Mona Sans Variable no texto; hero de 107, típico de 84, corpo 15; razão 5,7; container 1204; sem sombra, borda ou gradiente. Webflow + GSAP + SplitText + Lenis + three.js + Rive. Vale pela escala e pelo movimento: o display (Brier) tem palavras serifadas e fica fora do limite do dono.

Fora da lista, Artem Astakhov (https://hiartem.com) mostra uma gratuita em tamanho de cartaz: Instrument Sans a 120 px, peso 400, tracking -0,02em, entrelinha 0,9.

**Valores que a definem.** Título de 78 a 285 px, de perto do p75 para cima; entrelinha 0,87 a 0,9; tracking -0,02 a -0,07em; razão 4,1 a 5,7, contra a mediana de 3,53; raio 2 a 8 onde há raio; nenhuma sombra, nenhum gradiente; um acento saturado ou nenhum.

**Fontes.** Medidas: Matter (a partir de 55 €), Greed Narrow (a partir de 75 €), Arges e BT Steinhart (licença não conferida), todas pagas; Mona Sans e Instrument Sans, gratuitas. Caminho gratuito: Mona Sans (largura 75 a 125, peso 200 a 900), Bricolage Grotesque (opsz 12 a 96, largura 75 a 100) ou Archivo (largura 62 a 125). O eixo de largura aproxima o condensado de Greed Narrow e Arges; o desenho não é o mesmo.

**Efeitos e movimento.** O acabamento não está em efeito de CSS; está no tipo e no scroll. GSAP + Lenis nos cinco; SplitText em dois; Barba, para transição de página, em dois; WebGL em um. Durações de 0,4 a 0,8 s no JS (até 2 s no Lando Norris); eases `power2.out`, `power3.inOut` e `expo.inOut`; curvas de CSS próprias (`.625,.05,0,1` na Huge, `.16,1,.3,1` no Eliot Besson, `.19,1,.22,1` no Lando Norris).

**No Perfil (hipótese).** O nickname ocupa a largura da tela, com 107 px ou mais; um acento só; cada Pilar vira um capítulo de altura cheia, revelado no scroll.

**Onde ela falha.**

- `prefers-reduced-motion` não aparece no CSS de Studio Primal, Lando Norris, Eliot Besson e United Carriers; no JS há de 1 a 9 ocorrências, não conferidas. Só a Huge trata nos dois (18 no CSS, 13 no JS).
- Peso: 6,2 MB de JS lidos no Lando Norris, contra 44 KB na Hypra. São bytes sem compressão, não o peso de carregamento.
- "A near-black background with a single bright acid-green or vermilion accent" é um dos agrupamentos que a Anthropic lista como padrão de design gerado por IA ([skill frontend-design](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)).
- Quatro das cinco referências são Webflow; em Next.js, só a Huge.

## O que separa "impecável" de "genérico feito por IA"

**1. Os ingredientes não separam.** Os templates escuros da A1 (Bliex, Mirage, Taskco, FinSight, Torch) usam o mesmo preto, as mesmas fontes (Inter, Switzer) e o mesmo padding (100 a 128) das referências. E as referências carregam os sinais que a [skill frontend-design](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md) lista como padrão de modelo:

- Quase-preto com um acento ácido: Studio Primal (#fefe00), Modern Practice (#76ff63), Good Fella (#fb460d), Composio (#3fffdd).
- Uma palavra ou frase do título destacada em cor: Huge e Studio Primal, nas capturas.
- Rótulo pequeno em caixa alta monoespaçada: Eliot Besson, cujo menu traz "Templates".
- Rótulo no molde "PROJECT /01 BRANDING — WEB DESIGN" e "→" em cada link: Samuel Scalzo; "→" também na Huge.
- Quase-preto tingido no lugar do preto, com Inter: Linear (#08090a), Raycast (#07080a).

A própria skill ressalva que esses traços são legítimos e que o problema é serem "defaults rather than choices". A consequência para o lowprofile é direta: dark, sem serifa, com acento vivo e cartões é a região mais imitada do gosto atual, e o pedido do dono cai dentro dela. Escolher uma paleta não resolve.

**2. O que os números separam.** A amostra de templates é pequena (cinco sites), então vale como indício.

- **Raio com hierarquia, contra raio único.** Referências: 4 a 16 px, com valor diferente para cartão e botão. Templates: 20 (FinSight, Torch), 29 (Mirage) e 100 (Bliex); só o Taskco usa 8. A Vercel pede "Nested radii. Child radius ≤ parent radius" ([guidelines](https://vercel.com/design/guidelines)).
- **Cinzas, contra preto e branco.** Referências: três ou quatro cinzas, com o secundário dominando a área. Bliex e Taskco: fundo escuro e #ffffff, só.
- **Tracking e entrelinha por tamanho.** Nas referências os dois apertam conforme o título cresce. Nos templates, só o Torch teve o tracking medido (-0,02em a 56 px), então aqui a comparação é fraca.
- **Superfície por degrau mínimo e borda.** De 1,09:1 a 1,25:1 mais borda. A skill aponta o oposto como sinal, "the same soft grey shadow" sob cada cartão; a Vercel pede sombra em pelo menos duas camadas e borda semitransparente ([guidelines](https://vercel.com/design/guidelines)). A sombra dos templates não foi medida.
- **Gradiente como máscara, não como enfeite.** Linear, Raycast, Resend e Liveblocks têm de 114 a 142 ocorrências de `mask-image`: o gradiente apaga bordas e funde conteúdo no fundo. No template FinSight, gradiente e blur aparecem em 0,38 das seções.
- **Curva própria e curta.** Linear, Raycast, Hypra, Huge e Eliot Besson têm, cada um, a sua `cubic-bezier`. A curva `.4,0,.2,1` com 150 ms se repete em Unkey, Resend, basement.studio e Liveblocks, então curva repetida, sozinha, não denuncia nada.
- **Menos efeito, não mais.** As referências de maior impacto têm zero sombra e zero gradiente.

**3. O que as fontes acrescentam e a A1 não mede.**

- Ousadia num lugar só: "Spend your boldness in one place"; entrada com fade e deslize em toda seção e hover em todo cartão "read as AI-generated" ([skill](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)). O basement.studio é o exemplo medido: nenhum efeito de CSS e uma cena 3D.
- Animação com motivo e curta: "Only animate when it clarifies cause & effect or when it adds deliberate delight" ([Vercel](https://vercel.com/design/guidelines)); `ease-out` e, em geral, menos de 300 ms ([Emil Kowalski](https://emilkowal.ski/ui/great-animations)). Bate com os 120 a 300 ms dos sites de produto.
- O piso de acabamento da Vercel: nunca `transition: all`; animar só `transform` e `opacity`; animação interrompível; `prefers-reduced-motion`; números tabulares; alinhamento óptico de ±1 px; matiz consistente em borda, sombra e texto ([guidelines](https://vercel.com/design/guidelines)). Há rastro disso no código: `tabular-nums` aparece 28 vezes no Linear, 9 na Hypra e 8 no Resend.
- Conteúdo real e específico do assunto, em vez de texto de preenchimento ([skill](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)). Para o lowprofile, o que nenhum template tem é o conteúdo dos Pilares.

**4. Onde as próprias referências tropeçam.**

- O cinza terciário reprova no contraste de texto da [WCAG 2.2](https://www.w3.org/TR/WCAG22/) (4,5:1): Hypra 2,3:1, Liveblocks 3,3:1, Linear 3,5:1, Framer 3,7:1, Raycast 3,8:1. Só o basement.studio passa, com 4,6:1.
- Quatro dos cinco sites de maior movimento não declaram `prefers-reduced-motion` no CSS.
- Resend e Lando Norris, duas das referências mais fortes, usam serifa no título.

## Restrições do Spotify que atingem as três direções

Da [pesquisa do Spotify](https://github.com/ThiagoPanini/lowprofile/blob/research/spotify-pilar-musica/docs/research/spotify-pilar-musica.md), que cita as [Design & Branding Guidelines](https://developer.spotify.com/documentation/design#using-our-content) e os [Widget Terms](https://developer.spotify.com/documentation/embeds/terms):

- **Capa** na forma original: sem recorte, sem imagem ou texto por cima, sem controles por cima, sem blur, sem animação. Cantos de 4 px em tela pequena e média, 8 px em tela grande. Redimensionar pode.
- **No máximo 20 itens** por conjunto.
- **Logo e link** acompanham todo metadado e toda capa. Logo com 70 px no mínimo (ícone, 21 px); verde só sobre preto ou branco, monocromático nos outros fundos.
- **Embed** exibido como o Spotify entrega, sem alteração e sem nada por cima; largura mínima de 280 px, alturas de 152 e 352 px.

O efeito em cada direção é leitura minha:

- **A.** Quase não é atingida. Capa pequena em lista ou grade, e o canto de 4 a 8 px cabe na faixa de raio da direção. O quase-preto tingido (#08090a) não é preto: lida ao pé da letra, a regra do logo pede ali o monocromático.
- **B.** O tratamento da Hypra (faixas de imagem que escurecem até sumir, sombra e clarão em volta) só vale para os Momentos, que são conteúdo da própria pessoa. Na capa, máscara que apaga a borda é sobreposição, e clarão tirado da capa pede blur. A capa entra inteira, com canto de 4 ou 8 px, menor que o raio 16 dos cartões.
- **C.** Título por cima de imagem, distorção, paralaxe e escala no scroll não podem tocar a capa. O Pilar Música vira o trecho parado do Perfil, ou é tratado só com tipografia (nome de faixa e de artista em display), com a capa intacta ao lado.
- **Nas três.** O Embed é um bloco com o visual do Spotify, que a direção só pode emoldurar. E um acento verde disputa com o logo do Spotify, além de cair no agrupamento do "acento ácido".

## Sugestão

Levar ao [#16](https://github.com/ThiagoPanini/lowprofile/issues/16) a **direção B como base**, com um gesto emprestado da C (o nickname em display de 87 a 107 px, tracking -0,04em, entrelinha 0,9) e o piso de acabamento da A (três cinzas, raio aninhado, transições de 120 a 300 ms em CSS). Prototipar a C pura ao lado, como contraste. Evitar Inter e acento verde.

- **Por quê.** A sozinha mede abaixo da mediana e é a mais imitada. C pura depende de coreografia que não pode tocar a capa do Spotify, deixa dívida de acessibilidade e cai no agrupamento do acento ácido. A âncora da B, a Hypra, chega ao acabamento só com CSS, e a matéria-prima da B é imagem, que o Perfil tem nos Momentos.
- **Impacto.** O visual passa a depender da qualidade da mídia dos Momentos; a pilha de movimento fica em CSS mais um momento orquestrado, sem smooth scroll; e a escolha da fonte vira a decisão que mais pesa na identidade.

## O que não foi medido

- Movimento em tela: o que de fato anima, a coreografia e a sensação. Só há assinaturas no código.
- Desempenho: Core Web Vitals e peso real de carregamento.
- Comportamento dos sites com `prefers-reduced-motion` ligado.
- Versão mobile: a A1 não informa a largura de tela das capturas.
- Estados de interação (hover, foco, pressionado).
- Contraste APCA, que a Vercel prefere; as razões aqui são da WCAG 2.
- Colunas e alinhamento: medidos só em três heros e cinco grades.
- Frações de efeito do Linear: a A1 mediu uma seção só.
- Paleta do Huddlekit (leitura não confiável) e os sites sem tokens: Erick Velasco, StudioBand, Mallard & Claret, Ilja van Eck, Monolith Studio, Sofia Khegai, Victoria Gee, Intercom Design, Primary Works.
- Link direto de ON.energy, Torch e Christopher Koziol.
- Nome comercial da fonte da Hypra; licença de BT Steinhart; preço da maioria das pagas (lista no bloco 5).
- A adequação de qualquer direção a um Perfil: nenhuma referência é rede social.

## Fatos que tocam outros tickets

- **[#16](https://github.com/ThiagoPanini/lowprofile/issues/16), Protótipo do Perfil.** Recebe as três direções e a tabela de valores. As regras da capa e do Embed limitam B e C.
- **[#18](https://github.com/ThiagoPanini/lowprofile/issues/18), Protótipo das páginas dos Pilares.** O Pilar Música tem até 20 itens por conjunto, capa intacta com canto de 4 ou 8 px, e o Embed como bloco de visual fixo.
- **[#9](https://github.com/ThiagoPanini/lowprofile/issues/9) e [#23](https://github.com/ThiagoPanini/lowprofile/issues/23), frontend.** A tem exemplos em Next.js sem GSAP, Lenis nem WebGL (Linear, Raycast, Unkey, Resend, Liveblocks); a âncora da B, a Hypra, também dispensa biblioteca de animação. C em Next.js existe, com biblioteca no cliente: Huge (GSAP + Lenis), Good Fella (GSAP + SplitText + Lenis + Motion), basement.studio (three.js + React Three Fiber). O GSAP inteiro é gratuito ([preços](https://gsap.com/pricing/)). No [Baseline](https://github.com/web-platform-dx/web-features/tree/main/features): scroll-driven animations só desde 27/10/2026 (Firefox 159), o que pede fallback; View Transitions no mesmo documento desde 14/10/2025; entre documentos, fora do Baseline por falta de Firefox, o que pesa na passagem do Perfil para a página de um Pilar.
- **[#6](https://github.com/ThiagoPanini/lowprofile/issues/6) e [#20](https://github.com/ThiagoPanini/lowprofile/issues/20), mídia dos Momentos.** Hipótese: em B e C, os Momentos são o único conteúdo que aceita recorte, máscara, blur e animação, então a resolução e as proporções da mídia passam a sustentar o visual.
- **Sistema de design** (em "Not yet specified" no mapa). A tabela da resposta curta é o ponto de partida dos tokens da direção escolhida.

---

Daqui para baixo, os dados brutos, na ordem em que foram coletados.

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
