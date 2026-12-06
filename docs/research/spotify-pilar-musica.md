Estado: em andamento

# Spotify para o Pilar Música

Pesquisa do ticket [#4](https://github.com/ThiagoPanini/lowprofile/issues/4). Data de referência: 06/12/2026.

Pergunta: o que a Web API do Spotify entrega hoje, em Development Mode, para o Pilar Música, e o que existe além dela?

Este arquivo é gravado em blocos, à medida que as fontes são lidas. Seções ainda vazias estão marcadas como "a apurar".

## Como ler

- Cada afirmação traz o link da fonte primária ao lado.
- "Sem fonte" marca o que não foi achado em fonte primária; "Ambíguo" marca o que a fonte diz de modo que admite mais de uma leitura.
- Fatos e comparação vêm primeiro. Há no máximo uma sugestão, no fim, marcada como "Sugestão". A decisão é do dono e acontece em outro ticket.

## 1. Dados por pessoa conectada

### 1.1 Em que pé está o Development Mode em dezembro de 2026

Linha do tempo, toda de fonte primária:

| Data | O que mudou | Fonte |
| --- | --- | --- |
| 27/11/2024 | Apps novos perdem Related Artists, Recommendations, Audio Features, Audio Analysis, Featured Playlists, Category's Playlists, as prévias de 30 segundos (`preview_url`) e as playlists algorítmicas e editoriais do Spotify. | [blog 27/11/2024](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) (a conferir na seção 3) |
| 15/05/2025 | Extended quota mode passa a aceitar só organizações, com 250 mil usuários ativos por mês. | [Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes) |
| 11/02/2026 | Client IDs novos em Development Mode: Premium do dono, 1 Client ID por desenvolvedor, 5 usuários autorizados, conjunto reduzido de endpoints. | [anúncio 06/02/2026](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security) |
| 09/03/2026 | Premium, teto de 5 e limite de Client ID passam a valer para apps existentes. O corte de endpoints para apps **existentes** foi adiado, sem nova data. | [anúncio, seção "Update"](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security) |
| 03/2026 | `external_ids` (ISRC, EAN, UPC) de faixa e álbum volta a existir. | [changelog março/2026](https://developer.spotify.com/documentation/web-api/references/changes/march-2026) |
| 05/2026 | `GET /me` ganha `account_id`, identificador imutável; o Spotify manda usá-lo, e não o `id`, para vincular contas. | [changelog maio/2026](https://developer.spotify.com/documentation/web-api/references/changes/may-2026) |
| 18/06/2026 | Refresh token expira 6 meses depois da autorização original; renovar o access token não estende o prazo. Vale para apps novos desde 18/06 e para os existentes desde 20/07/2026. | [blog 18/06/2026](https://developer.spotify.com/blog/2026-06-18-refresh-token-expiration) |
| 23/07/2026 | Limite de Client IDs sobe de 1 para 25 por conta de desenvolvedor. A cota do Development Mode passa a ser contada por conta de desenvolvedor, e não por Client ID. O 429 de cota ganha `"reason": "QUOTA_EXCEEDED"`. | [blog 23/07/2026](https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates), [changelog julho/2026](https://developer.spotify.com/documentation/web-api/references/changes/july-2026) |

Consequência direta para o lowprofile: o app ainda não existe, então nasce como app **novo**, já com o conjunto reduzido de endpoints. O adiamento de março só protege apps criados antes de 11/02/2026.

**Fato que corrige as Notas do mapa:** "um Client ID por desenvolvedor" deixou de valer em julho de 2026. O limite hoje é 25 Client IDs por conta ([guia de migração, "App Limits"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide), [changelog julho/2026](https://developer.spotify.com/documentation/web-api/references/changes/july-2026)). O teto de 5 usuários por app continua ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).

### 1.2 Endpoints que o Pilar usaria e que seguem disponíveis

Os cinco abaixo estão na lista "Endpoints still available" do [changelog de fevereiro/2026](https://developer.spotify.com/documentation/web-api/references/changes/february-2026#endpoints-still-available).

| Dado | Endpoint | Escopo | Limites documentados | Fonte |
| --- | --- | --- | --- | --- |
| O que está tocando | `GET /me/player/currently-playing` | `user-read-currently-playing` | Devolve `item`, `is_playing`, `progress_ms`, `timestamp`, `context`. Episódio de podcast só vem se pedir `additional_types=episode`. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-the-users-currently-playing-track) |
| Estado completo do player (aparelho, shuffle, repeat) | `GET /me/player` | `user-read-playback-state` | Mesmo dado, mais o aparelho ativo. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-information-about-the-users-current-playback) |
| Tocadas recentes | `GET /me/player/recently-played` | `user-read-recently-played` | `limit` máximo 50 por chamada; cursores `after` e `before` em milissegundos; não cobre podcast. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-recently-played) |
| Artistas e faixas mais ouvidos | `GET /me/top/{type}`, com `type` = `artists` ou `tracks` | `user-top-read` | `limit` máximo 50, com `offset`; três janelas: `short_term` (cerca de 4 semanas), `medium_term` (cerca de 6 meses, padrão) e `long_term` (cerca de 1 ano). | [referência](https://developer.spotify.com/documentation/web-api/reference/get-users-top-artists-and-tracks) |
| Playlists da pessoa | `GET /me/playlists` | `playlist-read-private` (e `playlist-read-collaborative` para incluir as colaborativas) | `limit` máximo 50; `offset` máximo 100.000. Traz as próprias e as seguidas. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-a-list-of-current-users-playlists), [escopos](https://developer.spotify.com/documentation/web-api/concepts/scopes) |
| Uma playlist | `GET /playlists/{id}` | nenhum para pública | Para playlist que a pessoa não possui nem colabora, só metadados: o campo `items` não vem. | [guia de migração, "Playlist"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide) |
| Faixas de uma playlist | `GET /playlists/{id}/items` (substitui `/tracks`) | `playlist-read-private` | Só para playlist de que a pessoa é dona ou colaboradora; nas outras devolve 403. `limit` máximo 50. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-playlists-items) |
| Perfil de quem conectou | `GET /me` | `user-read-private` | Devolve `account_id`, `id`, `display_name`, `images`, `external_urls`. | [referência](https://developer.spotify.com/documentation/web-api/reference/get-current-users-profile) |
| Faixas curtidas | `GET /me/tracks` | `user-library-read` | Segue disponível. | [changelog fevereiro/2026](https://developer.spotify.com/documentation/web-api/references/changes/february-2026#endpoints-still-available) |

Sobre o histórico: a referência de "recently played" fala em `limit` de até 50 por chamada e em cursores, mas não diz quantas tocadas o Spotify guarda para trás. **Sem fonte primária** para a afirmação, comum em fóruns, de que só as 50 últimas ficam acessíveis. O que a fonte sustenta: quem quiser histórico longo precisa coletar de tempos em tempos e guardar do próprio lado, e isso esbarra na regra de armazenamento (seção 2).

### 1.3 O que saiu e pesa para o Pilar

- **Perfil e playlists de outra pessoa:** `GET /users/{id}` e `GET /users/{id}/playlists` foram removidos, sem substituto. Só se lê o que o dono do token é ([guia de migração, "Other User Data"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). Cada Perfil do lowprofile depende, portanto, do token da própria pessoa.
- **Conteúdo de playlist alheia:** playlist que a pessoa só segue aparece em `GET /me/playlists` com nome, capa e link, mas sem as faixas ([guia de migração](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)).
- **Busca em lote:** `GET /tracks`, `GET /albums` e `GET /artists` com vários IDs foram removidos; busca-se um item por chamada ([guia de migração, "Batch/Bulk"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). A página de rate limits ainda recomenda os endpoints em lote, o que está desatualizado para Development Mode ([Rate limits](https://developer.spotify.com/documentation/web-api/concepts/rate-limits)).
- **Campos removidos:** `popularity` (faixa, álbum, artista), `followers` (artista e usuário), `available_markets`, `label`, `linked_from`; em `GET /me`, `country`, `email`, `explicit_content`, `followers` e `product` ([changelog fevereiro/2026](https://developer.spotify.com/documentation/web-api/references/changes/february-2026)). Não dá para saber pela API se quem conectou é Free ou Premium.
- **Gêneros do artista:** `genres` aparece marcado como "Deprecated" na referência do objeto artista ([Get User's Top Items](https://developer.spotify.com/documentation/web-api/reference/get-users-top-artists-and-tracks)), embora não conste na lista de remoções de fevereiro. **Ambíguo:** a documentação não diz se o campo ainda vem preenchido para apps novos. Só um teste com o app real responde.
- **Busca no catálogo:** `GET /search` segue, com `limit` máximo 10 e padrão 5 ([guia de migração, "Search"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). É o que o seletor de faixa de um Momento usaria.
- **Prévia de áudio:** `preview_url` está marcado como "Deprecated" na referência da faixa ([Get Track](https://developer.spotify.com/documentation/web-api/reference/get-track)). Detalhe na seção 3.

### 1.4 Limites de volume

- **Rate limit:** janela móvel de 30 segundos, por app; o número não é publicado. O 429 normalmente traz o cabeçalho `Retry-After`, em segundos ([Rate limits](https://developer.spotify.com/documentation/web-api/concepts/rate-limits)).
- **Cota do Development Mode:** mecanismo separado do rate limit. Os endpoints são agrupados em "quota buckets" e o limite é contado por conta de desenvolvedor, somando todos os Client IDs. A documentação diz que "the specific groupings and limits are subject to change" e **não publica os números** ([Quota modes, "Quota counting"](https://developer.spotify.com/documentation/web-api/concepts/quota-modes), [blog 23/07/2026](https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates)).
- **Como distinguir os dois:** cota estourada devolve 429 com `"reason": "QUOTA_EXCEEDED"` no corpo ([changelog julho/2026](https://developer.spotify.com/documentation/web-api/references/changes/july-2026)).
- **Sem fonte:** não há número oficial de requisições por janela nem por dia. Consultar "o que está tocando" de tempos em tempos para cada pessoa conectada consome essa cota desconhecida; a frequência segura só se descobre medindo.

### 1.5 Autorização

- **Refresh token dura 6 meses** a partir da autorização original. Depois disso o endpoint de token devolve `400` com `invalid_grant` e a pessoa precisa passar de novo pelo login do Spotify. O Spotify recomenda guardar a data da autorização, porque o token não a expõe ([blog 18/06/2026](https://developer.spotify.com/blog/2026-06-18-refresh-token-expiration)).
- **Identificador da conta:** usar `account_id`, e não `id`, para ligar o Perfil à conta do Spotify ([changelog maio/2026](https://developer.spotify.com/documentation/web-api/references/changes/may-2026)).
- **Allowlist:** cada pessoa precisa ser cadastrada, com nome e e-mail do Spotify, em "Users Management" no painel do desenvolvedor antes de usar o app. Quem não está na lista consegue fazer login, mas toda chamada com o token dela devolve 403 ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).

## 2. Regras de uso

Documentos que valem: [Developer Terms](https://developer.spotify.com/terms), versão 10, de 15/05/2025; [Developer Policy](https://developer.spotify.com/policy), de 15/05/2025; [Design & Branding Guidelines](https://developer.spotify.com/documentation/design); e, para o player embutido, os [Widget Terms](https://developer.spotify.com/documentation/embeds/terms), versão 2.0, de 27/05/2014. Nenhum dos quatro mudou de versão em 2026, segundo as próprias páginas lidas em 06/12/2026.

### 2.1 O que pode ser guardado, e por quanto tempo

- **Regra geral:** não se pode "store, aggregate or create compilations or databases of Spotify Content, other than as strictly necessary to operate your SDA". É preciso esforço razoável para exibir o dado mais atual e apagar o antigo. "Do not store Spotify Content indefinitely" ([Developer Terms, seção IV.3](https://developer.spotify.com/terms#section-iv-restrictions)).
- **Cache:** só o estritamente necessário para desempenho, limitado a cache temporário de metadados e capas ([Developer Terms, seção IV.3, "Local caching"](https://developer.spotify.com/terms#section-iv-restrictions)).
- **Prazo em números: não existe.** Os termos não dizem horas nem dias. "Temporário" e "não indefinidamente" são os únicos parâmetros. **Sem fonte** para qualquer prazo específico que circule em fóruns.
- **"Spotify Content" inclui dado do usuário:** a definição cobre "metadata, playlists, and user data including Spotify Personal Data" ([Developer Terms, seção II](https://developer.spotify.com/terms#section-ii-definitions)). Tocadas recentes e mais ouvidos de uma pessoa caem nessa regra.
- **Dado pessoal:** pode ser tratado "for as long as is necessary to provide your SDA to the applicable user" ([Developer Terms, seção V.7](https://developer.spotify.com/terms#section-v-users--data)).
- **Desconectar é obrigatório e apaga tudo:** o app precisa oferecer um jeito fácil de desconectar a conta do Spotify, com instruções; ao desconectar, apaga-se o dado pessoal daquela pessoa e para-se de pedir mais ([Developer Terms, seção V.8](https://developer.spotify.com/terms#section-v-users--data), [Developer Policy, seção I](https://developer.spotify.com/policy)).
- **URLs de imagem de playlist vencem:** "the source URL for the image (url) is temporary and will expire in less than a day" ([Get Current User's Playlists](https://developer.spotify.com/documentation/web-api/reference/get-a-list-of-current-users-playlists)). Guardar a URL não basta; é preciso buscar de novo.
- **Histórico longo do lado do lowprofile:** os termos não proíbem com todas as letras acumular as tocadas recentes de alguém, mas três regras apertam: não guardar indefinidamente; apagar dado antigo; e a proibição, na Developer Policy, de "analyze the Spotify Content [...] creating new or derived listenership metrics, [...] usage statistics, user metrics, or building profiles of users" ([Developer Policy, seção III](https://developer.spotify.com/policy)). **Ambíguo:** um ranking próprio calculado a partir do histórico coletado ("seus mais ouvidos do mês, pelas contas do lowprofile") é, pela letra, uma métrica derivada. Exibir o `GET /me/top` como o Spotify devolve não é.

### 2.2 Mostrar o dado de uma pessoa para outras

- Para qualquer uso do dado pessoal que não seja "displaying it back to the user on your SDA", é preciso consentimento explícito da pessoa ([Developer Terms, seção V.4](https://developer.spotify.com/terms#section-v-users--data)). Um Perfil público mostra o que a pessoa ouve para terceiros, então o consentimento explícito para isso é requisito do Spotify, não só boa prática.
- O app precisa exibir política de privacidade antes do cadastro e um acordo de usuário com cláusulas mínimas, entre elas a de que o Spotify é terceiro beneficiário ([Developer Terms, seção V.11 e V.12](https://developer.spotify.com/terms#section-v-users--data)). Isso vale desde a primeira pessoa conectada; o mapa deixou "termos de uso" fora do escopo do MVP.
- Não transferir dado do Spotify para rede de anúncios, corretor de dados ou ferramenta de monetização, mesmo com consentimento. Provedor de servidor, como processador, pode ([Developer Terms, seção IV.2, "Transfer to third parties"](https://developer.spotify.com/terms#section-iv-restrictions)).
- Não usar conteúdo do Spotify para treinar modelo de IA nem "ingerir" o conteúdo num modelo ([Developer Terms, seção IV.2.a](https://developer.spotify.com/terms#section-iv-restrictions)).

### 2.3 Como exibir

| Regra | O que diz | Fonte |
| --- | --- | --- |
| Logo | Todo metadado do Spotify (nomes de artista, álbum e faixa, capa, reprodução) vem acompanhado da marca. Usa-se o logo completo; o ícone sozinho só quando falta espaço. Tamanho mínimo: logo 70 px, ícone 21 px. | [Design, "Attribution" e "Using our logo"](https://developer.spotify.com/documentation/design#attribution) |
| Cor do logo | Logo verde só sobre preto ou branco; em outros fundos, monocromático. Em fundo escuro, o branco. | [Design, "Which color logo to use"](https://developer.spotify.com/documentation/design#using-our-logo) |
| Link de volta | Metadado, capa e prévia de áudio levam link para o item no Spotify. Textos aceitos: "OPEN SPOTIFY", "PLAY ON SPOTIFY", "LISTEN ON SPOTIFY"; sem o app instalado, "GET SPOTIFY FREE". | [Developer Policy, seção II](https://developer.spotify.com/policy), [Design, "Linking to Spotify"](https://developer.spotify.com/documentation/design#linking-to-spotify) |
| Capa | Na forma original: sem recorte, sem sobreposição de imagem ou texto, sem controles por cima, sem blur, sem animação, sem a marca do app em cima. Cantos arredondados: 4 px em tela pequena e média, 8 px em tela grande. Redimensionar pode. | [Design, "Using our content"](https://developer.spotify.com/documentation/design#using-our-content), [Developer Terms, seção IV.2.a](https://developer.spotify.com/terms#section-iv-restrictions) |
| Metadado | Sempre o texto que o Spotify fornece, legível; truncar pode, desde que o texto inteiro seja acessível. | [Design, "For metadata"](https://developer.spotify.com/documentation/design#using-our-content) |
| Quantidade | "Never show more than 20 items in a content set", com link para continuar no Spotify ao fim. | [Design, "Browsing Spotify content"](https://developer.spotify.com/documentation/design#browsing-spotify-content) |
| Vizinhança | "Spotify content should never be seated next to content from similar services"; a fileira inteira é do Spotify. | [Design, "Browsing Spotify content"](https://developer.spotify.com/documentation/design#browsing-spotify-content) |
| Marcas juntas | "Don't use the Spotify brand together with any other brand". | [Design, "Don't pair brands"](https://developer.spotify.com/documentation/design#logo-and-naming-restrictions) |
| Nome do app | Não inclui "Spotify" nem começa com "Spot". | [Developer Policy, seção VI](https://developer.spotify.com/policy), [Design, "Naming your application"](https://developer.spotify.com/documentation/design#logo-and-naming-restrictions) |

Peso para a direção visual do lowprofile: a capa não aceita blur, recorte nem texto por cima, e o limite de 20 itens por conjunto e a regra de vizinhança atingem o desenho do Pilar. A seção "Browsing Spotify content" diz valer quando "your app links to a user's Spotify account and there's a dedicated space to display Spotify content", que é o caso do Pilar Música.

### 2.4 Regras que tocam o desenho de um Pilar com várias fontes

- "Do not create any product or service which is integrated with streams or content from another service" ([Developer Policy, seção III](https://developer.spotify.com/policy)).
- "Platforms that aggregate content from multiple audio providers must give Spotify fair treatment" e a regra de não pôr conteúdo do Spotify ao lado de conteúdo de serviço similar ([Design, "Browsing Spotify content"](https://developer.spotify.com/documentation/design#browsing-spotify-content)).
- "Do not build an SDA that enables the transfer of data to another service", salvo para a pessoa levar os próprios dados ou os metadados das próprias playlists ([Developer Policy, seção III](https://developer.spotify.com/policy)).
- **Ambíguo:** as próprias diretrizes admitem plataformas que agregam vários provedores, e ao mesmo tempo a política proíbe produto "integrado com conteúdo de outro serviço". A leitura que as duas fontes sustentam juntas: fontes lado a lado em blocos separados e rotulados é o desenho previsto; misturar itens do Spotify e de outra fonte numa mesma lista ou num mesmo cálculo é o que as regras miram. Não há resposta oficial para o caso exato de um Pilar com várias fontes.

### 2.5 Uso comercial

- O Development Mode é descrito como espaço para "learning, experimentation, and personal projects for non-commercial use by individual developers" e que "should not be relied on as a foundation for building or scaling a business" ([anúncio 06/02/2026](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security)).
- A política, mais antiga, permite uso comercial limitado (anúncio, venda de acesso) em app que não faz streaming, e proíbe em app que faz ([Developer Policy, seção IV](https://developer.spotify.com/policy)). O lowprofile, lendo dados e usando embed, seria "Non-Streaming SDA": o embed é Widget, e Widget fica fora da definição de "Streaming" ([Developer Terms, seção II](https://developer.spotify.com/terms#section-ii-definitions)).
- **Ambíguo:** o anúncio de 2026 fala em uso não comercial para o Development Mode; a política de 2025 permite comércio limitado para apps sem streaming. O texto contratual é o da política; o anúncio declara a intenção.

## 3. Música num Momento

### 3.1 Os caminhos que existem

| Caminho | Precisa de login de quem visita? | Precisa de app e token? | O que toca | Fonte |
| --- | --- | --- | --- | --- |
| **Embed** (`<iframe src="https://open.spotify.com/embed/track/{id}">`) | Não para aparecer; ver 3.2 para o áudio | Não | O player do Spotify, com capa, título, artista, botão de tocar e link para o Spotify. Faixa com clipe elegível mostra o vídeo. | [Embeds](https://developer.spotify.com/documentation/embeds), [Creating an Embed](https://developer.spotify.com/documentation/embeds/tutorials/creating-an-embed) |
| **oEmbed** (`GET https://open.spotify.com/oembed?url=...`) | Não | Não | Não toca: devolve `title`, `thumbnail_url` e o `html` do iframe. Serve para transformar um link colado em cartão. | [oEmbed API](https://developer.spotify.com/documentation/embeds/reference/oembed) |
| **iFrame API** (script `https://open.spotify.com/embed/iframe-api/v1`) | Igual ao Embed | Não | O mesmo Embed, com controle por código: `play`, `pause`, `togglePlay`, `seek`, `loadEntity`, e eventos `ready`, `playback_started`, `playback_update`. | [iFrame API](https://developer.spotify.com/documentation/embeds/references/iframe-api) |
| **Prévia de 30 s pela Web API** (`preview_url`) | Não | Sim | Não está mais disponível para apps novos desde 27/11/2024; o campo consta como "Deprecated". | [blog 27/11/2024](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api), [Get Track](https://developer.spotify.com/documentation/web-api/reference/get-track) |
| **Web Playback SDK** | Sim, e com Premium | Sim, escopo `streaming` | Faixa inteira no navegador de quem ouve. Exige Premium de quem ouve e "must not be used in commercial projects without Spotify's prior written approval". Cada ouvinte contaria no teto de 5. | [Web Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk) |

Tamanhos do Embed: largura mínima de 280 px; alturas de 152 px (compacto) e 352 px (completo); 80 e 232 px são leiautes legados. Para mostrar vídeo, pelo menos 250 x 150 px ([Creating an Embed](https://developer.spotify.com/documentation/embeds/tutorials/creating-an-embed#choosing-an-embed-size)).

O oEmbed foi chamado sem credencial em 06/12/2026, para uma faixa e para uma playlist, e respondeu 200 com título, miniatura e iframe nos dois casos. A referência lista "show, episode, artist, album or track" e não cita playlist ([oEmbed API](https://developer.spotify.com/documentation/embeds/reference/oembed)); a playlist funcionar é observação, não promessa da documentação.

### 3.2 O que funciona sem login de quem visita

- **Aparecer:** o Embed e o oEmbed não pedem conta nem token. Não entram no teto de 5 usuários, que é da Web API ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).
- **Tocar:** a documentação admite que "in some situations the Embed will only stream a preview clip of less than 30 seconds", e que fora dos navegadores suportados pode não dar para ouvir faixas inteiras ([Troubleshooting](https://developer.spotify.com/documentation/embeds/tutorials/troubleshooting)). A política diz que Widgets e prévias podem ser oferecidos a quem não é Premium ([Developer Policy, seção IV](https://developer.spotify.com/policy#iv-streaming-and-commercial-use)).
- **Sem fonte primária:** nenhuma página oficial diz qual é a regra exata (visitante sem login ouve prévia; logado ouve a faixa inteira). É o que relatam usuários no fórum da comunidade, sem resposta da equipe do Spotify ([tópico](https://community.spotify.com/t5/Spotify-for-Developers/Clarification-on-Spotify-playback-what-s-allowed-for-my-app-or/td-p/7550652)).
- **Observado em 06/12/2026:** a página do Embed de uma faixa, pedida sem sessão, veio com `session.isAnonymous: true`, um `audioPreview` em MP3 e um `videoPreview` de 29,5 segundos. Bate com o relato: visitante anônimo recebe a prévia. É comportamento medido num único teste, não contrato.
- **Sem iframe o atributo importa:** remover `allow="encrypted-media"` do iframe faz o Embed tocar só prévias ([Troubleshooting](https://developer.spotify.com/documentation/embeds/tutorials/troubleshooting)).

### 3.3 Regras que pegam o Momento de frente

- **Sincronizar som com imagem é proibido.** "Do not synchronize any sound recordings with any visual media, including any advertising, film, television program, slideshow, video, or similar content" ([Developer Policy, seção III](https://developer.spotify.com/policy#iii-some-prohibited-applications)). Os Widget Terms repetem a regra para o Embed ([Widget Terms, seção IV.2.g](https://developer.spotify.com/documentation/embeds/terms)). A própria referência de "currently playing" exibe o aviso "Do not synchronize Spotify content" ([referência](https://developer.spotify.com/documentation/web-api/reference/get-the-users-currently-playing-track)).
- **Misturar áudio é proibido.** "Do not permit any device or system to segue, mix, re-mix, or overlap any Spotify Content with any other audio content" ([Developer Policy, seção III](https://developer.spotify.com/policy#iii-some-prohibited-applications)). Um Momento em vídeo, com som próprio, tocando junto com a faixa cai aqui.
- **O Embed não pode ser alterado nem encoberto.** Exibe-se "in the form made available by Spotify, without alteration", sem nada por cima ([Widget Terms, seção IV.3](https://developer.spotify.com/documentation/embeds/terms)). O visual do player é o do Spotify; cor e tamanho mudam só pelas opções que ele oferece.
- **Só em site controlado por quem embute**, e "the Spotify Play Button may not be used for commercial purposes", o que não impede site com anúncios ([Widget Terms, seções III.1.a e IV.3.e](https://developer.spotify.com/documentation/embeds/terms)).
- **O Embed grava cookies** do Spotify e de terceiros no navegador de quem visita, e quem embute precisa avisar isso na política de privacidade ([Widget Terms, seções III.4 e V](https://developer.spotify.com/documentation/embeds/terms)).
- **Ambíguo:** os termos não definem "sincronizar". Um Momento com a foto e, abaixo dela, o Embed parado, que só toca quando a pessoa aperta o botão do próprio player, é o uso que a página de Embeds descreve ("highlight your favorite album or playlist"). Um Momento que dispara a faixa junto com a foto ou o vídeo, no estilo de story com trilha, é o que a letra da regra descreve como proibido. Entre os dois não há orientação oficial.

### 3.4 Escolher a faixa ao publicar

- **Colar o link:** a pessoa cola a URL do Spotify e o oEmbed devolve título, capa e iframe, sem token ([Using the oEmbed API](https://developer.spotify.com/documentation/embeds/tutorials/using-the-oembed-api)).
- **Buscar por nome:** `GET /search` segue disponível, com no máximo 10 resultados por chamada ([guia de migração](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). O fluxo Client Credentials acessa endpoints que não envolvem dado de usuário ([Authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization)), mas a página de escopos lista `user-read-private` entre os escopos de "Search for an Item" ([Scopes](https://developer.spotify.com/documentation/web-api/concepts/scopes#user-read-private)). **Ambíguo:** a documentação não diz, para apps novos, se a busca funciona só com o token do app. Só um teste responde.
- **Partir do que está tocando ou das tocadas recentes** da própria pessoa, com os endpoints da seção 1.

## 4. Teto de 5 usuários e Client IDs por desenvolvedor

### 4.1 O que as regras dizem hoje

- **5 usuários autorizados por app**, cadastrados um a um na allowlist ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).
- **25 Client IDs por conta de desenvolvedor**, e não mais 1, desde julho de 2026 ([changelog julho/2026](https://developer.spotify.com/documentation/web-api/references/changes/july-2026)).
- **O dono do app precisa de Premium ativo.** Se a assinatura cair, o app para de funcionar e volta quando ela for retomada ([guia de migração, "Premium Requirement"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). As contas convidadas não precisam de Premium, segundo resposta no tópico oficial da mudança; a página não mostra o cargo de quem respondeu, então fica como relato ([tópico](https://community.spotify.com/t5/Community-Prep/February-2026-Spotify-for-Developers-update-thread/m-p/7330564)).
- **Apps antigos mantêm o que tinham:** quem já tinha mais de 5 usuários ou vários Client IDs conserva; o limite vale para o que for criado ou adicionado depois ([guia de migração, "App Limits"](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)).

### 4.2 O que acontece ao bater no teto

- Quem não está na allowlist consegue passar pela tela de login do Spotify, mas toda chamada à API com o token dela devolve **403** ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)). Para a sexta pessoa, a Integração "conecta" e não traz dado nenhum.
- **Sem fonte:** a documentação não descreve o que o painel faz ao tentar cadastrar o sexto usuário, não diz se o dono do app conta entre os 5, e não diz se há limite para remover uma pessoa e pôr outra no lugar. O tópico oficial da mudança não respondeu a nenhuma das três perguntas ([tópico](https://community.spotify.com/t5/Community-Prep/February-2026-Spotify-for-Developers-update-thread/m-p/7330564)).

### 4.3 Caminhos para um desenvolvedor individual

| Caminho | O que diz a fonte | Situação |
| --- | --- | --- |
| **Extended quota mode** | Desde 15/05/2025 só aceita organização: empresa legalmente registrada, serviço lançado e ativo, pelo menos 250 mil usuários ativos por mês, presença em mercados-chave do Spotify e viabilidade comercial. Pedido por e-mail corporativo; revisão de até seis semanas. Sem preço: não é plano pago. ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes), [blog 15/04/2025](https://developer.spotify.com/blog/2025-04-15-updating-the-criteria-for-web-api-extended-access)) | Fechado para pessoa física. Não há opção paga que compre a saída. |
| **Vários Client IDs para o mesmo produto** (25 x 5 = 125 pessoas) | "You must use a separate Security Code for each SDA. You may not use more than one Security Code for each SDA" ([Developer Terms, seção VI.1](https://developer.spotify.com/terms#section-vi-access-usage-and-quotas), [Developer Policy, seção VII](https://developer.spotify.com/policy#vii-access-usage-and-quotas)). E a cota passou a ser somada por conta de desenvolvedor ([blog 23/07/2026](https://developer.spotify.com/blog/2026-07-23-web-api-quota-updates)). | Proibido pelos termos; além disso, não multiplica a cota. |
| **Cada pessoa cria o próprio app e entrega as credenciais** | "You may not sell, transfer, sublicense or otherwise disclose your account or Security Codes to any other party" ([Developer Terms, seção VI.1](https://developer.spotify.com/terms#section-vi-access-usage-and-quotas)). Cada pessoa também precisaria de Premium, por ser dona de um app ([guia de migração](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)). | Vai contra a letra dos termos. Nenhuma página oficial trata desse arranjo pelo nome. |
| **Rodízio na allowlist** | Nada na documentação. | Sem fonte. Não escala: cada troca é manual no painel. |
| **Embed e oEmbed, sem Web API** | Sem login, sem token, sem teto (seção 3). | Disponível para qualquer número de pessoas. Entrega só o que a pessoa escolher mostrar (faixa, álbum, playlist, artista); não entrega "tocando agora", tocadas recentes nem mais ouvidos. |
| **Uma fonte intermediária que já recebe as tocadas do Spotify** | Last.fm e ListenBrainz recebem as tocadas da conta do Spotify da pessoa e expõem API própria (seção 5). | Disponível para qualquer número de pessoas, sob as regras da outra fonte. A pessoa precisa ter ou criar conta lá. |
| **Arquivo de dados que a própria pessoa baixa do Spotify** | O pacote padrão traz o histórico do último ano; o "extended streaming history" traz o da vida inteira da conta, com URI da faixa e milissegundos tocados ([Understanding your data](https://support.spotify.com/us/article/understanding-your-data/)). | Disponível para qualquer pessoa, fora da Web API. É uma foto estática, pedida à mão; o prazo de entrega não consta na página lida. |

**Leitura do conjunto:** para a Web API, o teto de 5 por app é firme e não há saída para pessoa física, paga ou gratuita. O que existe além do teto vem de fora da Web API: o Embed, uma fonte intermediária, ou o arquivo exportado.

## 5. Outras fontes

A apurar.

## O que ficou sem fonte

A apurar.
