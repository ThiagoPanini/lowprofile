Estado: concluída

# Spotify para o Pilar Música

Pesquisa do ticket [#4](https://github.com/ThiagoPanini/lowprofile/issues/4). Data de referência: 06/12/2026.

Pergunta: o que a Web API do Spotify entrega hoje, em Development Mode, para o Pilar Música, e o que existe além dela?

## Como ler

- Cada afirmação traz o link da fonte primária ao lado.
- "Sem fonte" marca o que não foi achado em fonte primária; "Ambíguo" marca o que a fonte diz de modo que admite mais de uma leitura; "Observado" marca resposta medida numa chamada real, sem promessa da documentação.
- Fatos e comparação vêm primeiro. Há no máximo uma sugestão, no fim, marcada como "Sugestão". A decisão é do dono e acontece em outro ticket.

## Resposta em resumo

As fontes de cada linha estão na seção indicada.

- **Dados por pessoa (seção 1):** tocando agora, tocadas recentes, mais ouvidos e playlists seguem disponíveis para app novo em Development Mode, sempre com o token da própria pessoa. Saíram o perfil e as playlists de terceiros, as faixas de playlists que a pessoa só segue, a busca em lote e campos como `popularity`. Cada chamada devolve até 50 itens; a busca, até 10. O rate limit e a cota não têm número público, e o refresh token vence em 6 meses.
- **Guardar (seção 2.1):** só cache temporário, sem prazo em números. Desconectar a conta apaga os dados da pessoa. Métrica derivada do histórico é proibida.
- **Exibir (seções 2.2 e 2.3):** logo e link do Spotify, capa intacta, no máximo 20 itens por conjunto, nada de conteúdo de serviço similar ao lado. Mostrar o que alguém ouve a terceiros pede consentimento explícito, e os termos exigem política de privacidade e acordo de usuário desde a primeira pessoa conectada.
- **Música num Momento (seção 3):** o Embed e o oEmbed funcionam sem login de quem visita, sem token e fora do teto de 5. O visitante anônimo recebeu a prévia num teste; não há contrato sobre isso. A prévia pela Web API acabou para apps novos. Sincronizar a faixa com foto ou vídeo e misturar áudio são proibidos.
- **Teto (seção 4):** 5 pessoas por app. A sexta consegue logar e recebe 403 em toda chamada. O limite de Client IDs subiu para 25 por conta em julho de 2026, mas os termos exigem um só por produto. O Extended quota mode só aceita empresa com 250 mil usuários ativos por mês, e não existe opção paga.
- **Outras fontes (seção 5):** Last.fm e ListenBrainz entregam tocando agora, recentes e mais ouvidos sem teto de pessoas declarado; os dois têm ligação própria com o Spotify, e a do ListenBrainz ficou sem confirmação para 2026. O Last.fm exige conta Pro do desenvolvedor (US$ 4,99 por mês) e limita a 50 mil requisições por mês; o ListenBrainz custa US$ 0 no uso pessoal. Apple Music (US$ 99 por ano), Deezer (acesso por candidatura) e Tidal são fontes paralelas, não substitutas.

## 1. Dados por pessoa conectada

### 1.1 Em que pé está o Development Mode em dezembro de 2026

Linha do tempo, toda de fonte primária:

| Data | O que mudou | Fonte |
| --- | --- | --- |
| 27/11/2024 | Apps novos, e apps existentes em Development Mode sem pedido de extensão pendente, perdem Related Artists, Recommendations, Audio Features, Audio Analysis, Featured Playlists, Category's Playlists, as prévias de 30 segundos ("30-second preview URLs, in multi-get responses (SimpleTrack object)") e as playlists algorítmicas e editoriais do Spotify. | [blog 27/11/2024](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) |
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
| **Prévia de 30 s pela Web API** (`preview_url`) | Não | Sim | O blog de 27/11/2024 tira de apps novos as "30-second preview URLs, in multi-get responses (SimpleTrack object)"; na referência de faixa, `preview_url` consta como "Deprecated". | [blog 27/11/2024](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api), [Get Track](https://developer.spotify.com/documentation/web-api/reference/get-track) |
| **Web Playback SDK** | Sim, e com Premium | Sim, escopo `streaming` | Faixa inteira no navegador de quem ouve. Exige Premium de quem ouve e "must not be used in commercial projects without Spotify's prior written approval". Cada ouvinte contaria no teto de 5. | [Web Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk) |

Tamanhos do Embed: largura mínima de 280 px; alturas de 152 px (compacto) e 352 px (completo); 80 e 232 px são leiautes legados. Para mostrar vídeo, pelo menos 250 x 150 px ([Creating an Embed](https://developer.spotify.com/documentation/embeds/tutorials/creating-an-embed#choosing-an-embed-size)).

O oEmbed foi chamado sem credencial em 06/12/2026, para uma faixa e para uma playlist, e respondeu 200 com título, miniatura e iframe nos dois casos. A referência lista "show, episode, artist, album or track" e não cita playlist ([oEmbed API](https://developer.spotify.com/documentation/embeds/reference/oembed)); a playlist funcionar é observação, não promessa da documentação.

### 3.2 O que funciona sem login de quem visita

- **Aparecer:** o Embed e o oEmbed não pedem conta nem token. Não entram no teto de 5 usuários, que é da Web API ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).
- **Tocar:** a documentação admite que "in some situations the Embed will only stream a preview clip of less than 30 seconds", e que fora dos navegadores suportados pode não dar para ouvir faixas inteiras ([Troubleshooting](https://developer.spotify.com/documentation/embeds/tutorials/troubleshooting)). A política diz que Widgets e prévias podem ser oferecidos a quem não é Premium ([Developer Policy, seção IV](https://developer.spotify.com/policy#iv-streaming-and-commercial-use)).
- **Sem fonte primária:** nenhuma página oficial diz qual é a regra exata (visitante sem login ouve prévia; logado ouve a faixa inteira). É o que relatam usuários no fórum da comunidade, sem resposta da equipe do Spotify ([tópico](https://community.spotify.com/t5/Spotify-for-Developers/Clarification-on-Spotify-playback-what-s-allowed-for-my-app-or/td-p/7550652)).
- **Observado em 06/12/2026:** a página do Embed de uma faixa, pedida sem sessão, veio com `session.isAnonymous: true`, um `audioPreview` em MP3 e um `videoPreview` de 29,5 segundos. Bate com o relato: visitante anônimo recebe a prévia. É comportamento medido num único teste, não contrato.
- **No iframe, o atributo `allow` importa:** remover `allow="encrypted-media"` do iframe faz o Embed tocar só prévias ([Troubleshooting](https://developer.spotify.com/documentation/embeds/tutorials/troubleshooting)).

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
| **Uma fonte intermediária que já recebe as tocadas do Spotify** | Last.fm e ListenBrainz recebem as tocadas da conta do Spotify da pessoa e expõem API própria (seção 5). | Disponível sem o teto de 5, sob as regras da outra fonte: no Last.fm, conta Pro do desenvolvedor (US$ 4,99 por mês) e 50 mil requisições por mês; no ListenBrainz, sem confirmação de que a ligação com o Spotify funciona em 2026 (seção 5). A pessoa precisa ter ou criar conta lá. |
| **Arquivo de dados que a própria pessoa baixa do Spotify** | O pacote padrão traz o histórico do último ano; o "extended streaming history" traz o da vida inteira da conta, com URI da faixa e milissegundos tocados ([Understanding your data](https://support.spotify.com/us/article/understanding-your-data/)). | Disponível para qualquer pessoa, fora da Web API. É uma foto estática, pedida à mão; o prazo de entrega não consta na página lida. |

**Leitura do conjunto:** para a Web API, o teto de 5 por app é firme e não há saída para pessoa física, paga ou gratuita. O que existe além do teto vem de fora da Web API: o Embed, uma fonte intermediária, ou o arquivo exportado.

## 5. Outras fontes

Cada fonte foi lida na própria documentação e nos próprios termos em 06/12/2026. Onde a página oficial exige login ou não diz, a linha traz "sem fonte primária". "Observado" marca resposta medida numa chamada real, sem credencial, e não promessa de documentação.

### 5.1 Last.fm

**Como as tocadas do Spotify chegam lá.** A pessoa liga o Spotify ao Last.fm na página de aplicativos da própria conta do Last.fm ("Spotify Scrobbling"); a partir daí o Last.fm registra o que ela ouve em qualquer cliente do Spotify, inclusive web player e aparelhos Spotify Connect. O recurso "uses the Spotify api" ([LAST.HQ, "Spotify Scrobbling"](https://support.last.fm/t/spotify-scrobbling/189), publicação da equipe do Last.fm, editada em 21/08/2025). A autorização é dada ao app do Last.fm, e não ao do lowprofile; como o teto de 5 é por app ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)), essas pessoas não ocupam vaga na allowlist do lowprofile.

| Dado | Método | Detalhe | Fonte |
| --- | --- | --- | --- |
| O que está tocando | `user.getRecentTracks` | A primeira faixa vem com `nowplaying="true"` "if the user is currently listening". | [user.getRecentTracks](https://www.last.fm/api/show/user.getRecentTracks) |
| Tocadas recentes | `user.getRecentTracks` | `limit` padrão 50, máximo 200; `page`; `from` e `to` em timestamp UNIX. Pagina o histórico inteiro, e não só o trecho recente. | [user.getRecentTracks](https://www.last.fm/api/show/user.getRecentTracks) |
| Mais ouvidos | `user.getTopTracks`, `user.getTopArtists`, `user.getTopAlbums` | `period`: `overall`, `7day`, `1month`, `3month`, `6month`, `12month`; `limit` padrão 50 (períodos conferidos na página de `user.getTopTracks`). Há também as paradas semanais (`user.getWeeklyTrackChart` e irmãs). | [user.getTopTracks](https://www.last.fm/api/show/user.getTopTracks), [lista de métodos](https://www.last.fm/api) |
| Playlists | não há | A lista de métodos não tem nenhum método de playlist. | [lista de métodos](https://www.last.fm/api) |
| Faixas curtidas | `user.getLovedTracks` | Consta na lista. | [lista de métodos](https://www.last.fm/api) |

**Modelo de acesso.** Chave de API do desenvolvedor. Os métodos de leitura acima trazem "This service does not require authentication": basta o nome de usuário do Last.fm da pessoa, sem login dela e sem token por pessoa ([user.getRecentTracks](https://www.last.fm/api/show/user.getRecentTracks)).

**Termos, limites e custo** ([API Terms of Service](https://www.last.fm/api/tos); a página não mostra data nem versão, só o rodapé "© 2026"):

- **Conta Pro obrigatória para ler dados.** "If you wish to access and use the API and Last.fm Data, other than for scrobbling, then you are required to have an active Pro account. [...] Use of the API under these terms is specific to small, non-commercial, personal projects only." O Pro custa **US$ 4,99 por mês ou US$ 49,99 por ano**, e a página do plano lista "Developer API" entre os itens ([Last.fm Pro](https://www.last.fm/pro)). A exigência recai sobre quem usa a API; o texto não pede Pro das pessoas cujo perfil é lido.
- **Uso comercial ou acadêmico:** só com consentimento prévio do Last.fm, pedido a `partners@last.fm`. **Sem fonte** para o preço: a página não publica.
- **Limite de requisições:** "must not exceed an average of two requests per second over any rolling five-minute period and no more than 50,000 requests per calendar month, each aggregated across all API keys, accounts and applications owned or controlled by you". Conta de padaria: um mês de 30 dias tem 43.200 minutos, então uma consulta por minuto para uma única pessoa consome 43.200 das 50.000 do mês.
- **Armazenamento:** só cache temporário, com teto de 50 MB no total ("Reasonable Usage Cap"); "You must not keep or maintain a permanent or static copy as a substitute for continued API access"; coleta sistemática é proibida mesmo dentro do teto.
- **Capas e áudio ficam de fora:** a licença "excludes all images, artwork, audio recordings and audiovisual content, even where such materials, or links to them, are returned by or otherwise accessible through the API". Capa de álbum não pode vir do Last.fm.
- **Atribuição:** logo "powered by AudioScrobbler and Last.fm" com link de volta; página com dados de uma pessoa leva link para `https://www.last.fm/user/<username>`; artista, álbum e faixa levam link para a página do catálogo.

### 5.2 ListenBrainz

**Como as tocadas do Spotify chegam lá.** O ListenBrainz tem um leitor próprio, o "Spotify Reader", que guarda o token do Spotify da pessoa e consulta a "recent listens API" e o "currently playing endpoint" do Spotify. A documentação de manutenção registra que "Sometimes spotify's recent listens API does not show updated listens for hours while the currently playing endpoint does" ([Debugging Spotify Reader](https://listenbrainz.readthedocs.io/en/latest/maintainers/spotify-reader.html)). **Sem fonte primária** para duas coisas: o passo a passo de conexão do lado da pessoa (a página `listenbrainz.org/add-data` é montada por JavaScript e não pôde ser lida) e se o leitor segue funcionando, e para quantas pessoas, sob as regras do Spotify de 2026. Fora do Spotify, qualquer cliente pode enviar tocadas por `POST /1/submit-listens`, com token ([Core API](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html)).

| Dado | Endpoint | Detalhe | Fonte |
| --- | --- | --- | --- |
| O que está tocando | `GET /1/user/{user}/playing-now` | No máximo uma tocada, sem `listened_at`. | [Core API](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) |
| Tocadas recentes | `GET /1/user/{user}/listens` | `count` padrão 25, máximo 1.000; `min_ts` ou `max_ts`, nunca os dois. A página avisa: "Do not scrape or paginate through the user's entire history using the listens endpoint." | [Core API](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) |
| Mais ouvidos | `GET /1/stats/user/{user}/artists`, `/releases`, `/release-groups`, `/recordings` | `range`: `this_week`, `this_month`, `this_year`, `week`, `month`, `quarter`, `year`, `half_yearly`, `all_time` (padrão). Devolve 204 quando a estatística ainda não foi calculada. | [Statistics API](https://listenbrainz.readthedocs.io/en/latest/users/api/statistics.html) |
| Playlists | `GET /1/user/{user}/playlists` | Metadados em JSPF; as privadas só com o token da pessoa. | [Core API](https://listenbrainz.readthedocs.io/en/latest/users/api/core.html) |

**Modelo de acesso.** Raiz `https://api.listenbrainz.org`. O token de usuário (`Authorization: Token ...`) serve para enviar tocadas e para operações da própria conta; todo cliente precisa mandar um `User-Agent` com contato, sob pena de bloqueio ([API](https://listenbrainz.readthedocs.io/en/latest/users/api/index.html)). As leituras de dados públicos não pediram token: **observado em 06/12/2026**, `listens`, `playing-now` e `stats/user/{user}/artists?range=all_time` responderam 200 sem credencial. Na mesma hora, `range=month` respondeu 204 para o mesmo usuário: a estatística de um intervalo pode simplesmente não existir. A frequência de cálculo não consta na página.

**Limites.** "All users of the API must ensure that each of their client applications never make more than ONE call per second." Acima do limite, 429. Os cabeçalhos `X-RateLimit-Limit`, `X-RateLimit-Remaining` e `X-RateLimit-Reset-In` informam a janela; requisição com token válido "may receive higher rate limits" ([API, "Rate limiting"](https://listenbrainz.readthedocs.io/en/latest/users/api/index.html)). **Observado:** sem token, `X-RateLimit-Limit: 30` por janela.

**Custo.** A MetaBrainz, fundação que mantém o serviço, lista as faixas de apoio: uso não comercial (pessoal) a "US$ 0,00/month and up"; no comercial, "Non-profit" e "Stealth Start-Up" a US$ 0, **Bronze a US$ 100 por mês**, Silver a US$ 600, Gold a US$ 1.250 e Unicorn a US$ 2.000, sempre "and up" ([Account type](https://metabrainz.org/supporters/account-type)). **Ambíguo:** a página fala em "our datasets or the MusicBrainz Live Data Feed" e não cita a API do ListenBrainz pelo nome. **Sem fonte primária lida** para os termos de uso do ListenBrainz (armazenamento, exibição, uso comercial): a página `listenbrainz.org/terms-of-service` também é montada por JavaScript.

**Identificadores.** As respostas observadas trazem `recording_msid` e `artist_mbid`, identificadores do MusicBrainz, e não ISRC.

### 5.3 Apple Music

| Dado | Endpoint | Detalhe | Fonte |
| --- | --- | --- | --- |
| O que está tocando | não consta | O grupo "History" lista só o que já tocou: faixas, recursos e estações recentes, "heavy rotation" e adicionados recentemente. | [History](https://developer.apple.com/documentation/applemusicapi/history) |
| Tocadas recentes | `GET /v1/me/recent/played/tracks` | `limit` padrão 30, máximo 30; `offset`; `types` entre `songs`, `library-songs`, `music-videos` e `library-music-videos`. | [Get Recently Played Tracks](https://developer.apple.com/documentation/applemusicapi/get-v1-me-recent-played-tracks) |
| Álbuns, playlists e estações recentes | `GET /v1/me/recent/played` | `limit` padrão 10, máximo 10. | [Get Recently Played Resources](https://developer.apple.com/documentation/applemusicapi/get-recently-played-resources) |
| Mais ouvidos | `GET /v1/me/music-summaries` (Replay) | `views`: `top-artists`, `top-albums`, `top-songs`. `filter[year]`: "The value is always latest", isto é, só o último ano elegível; não há janelas de semanas ou meses. | [Get the user's replay data](https://developer.apple.com/documentation/applemusicapi/get-the-user's-replay-data) |
| Em alta rotação | `GET /v1/me/history/heavy-rotation` | Conteúdo que a pessoa mais repete. | [Get Heavy Rotation Content](https://developer.apple.com/documentation/applemusicapi/get-heavy-rotation-content) |
| Playlists | `GET /v1/me/library/playlists` | Playlists da biblioteca da pessoa. | [Get All Library Playlists](https://developer.apple.com/documentation/applemusicapi/get-all-library-playlists) |

**Modelo de acesso.** Duas credenciais. O *developer token* é um JWT assinado com a chave privada do MusicKit (ES256), com validade máxima de 6 meses (`exp` até 15.777.000 segundos), e exige ser "member of the Apple Developer Program" ([Generating Developer Tokens](https://developer.apple.com/documentation/applemusicapi/generating-developer-tokens)). O *Music User Token* vai em toda requisição de "data specific to an Apple Music subscriber" e é obtido por pessoa, pelo MusicKit ([User Authentication for MusicKit](https://developer.apple.com/documentation/applemusicapi/user-authentication-for-musickit)).

**Custo.** Apple Developer Program: **US$ 99 por ano** ("$99 annual membership") ([Apple Developer Program](https://developer.apple.com/programs/)).

**Limites.** Só os de página, acima. **Sem fonte primária** para rate limit em números: a página de requisições e respostas não traz ([Handling Requests and Responses](https://developer.apple.com/documentation/applemusicapi/handling-requests-and-responses)). As páginas lidas não citam teto de usuários por app. **Não lido:** o contrato do Apple Developer Program, onde ficam as regras de armazenamento e exibição.

**Para um Momento.** O player embutido da Apple funciona sem login de quem visita: "Listeners not logged in to Apple Music can play a 30-second clip of a song"; logado, "listeners can hear full tracks without ever leaving your website" ([Apple Music Marketing Tools](https://artists.apple.com/support/1117-apple-music-marketing-tools)). A faixa na API traz `isrc` e `previews` ("The preview assets for the song") ([Songs.Attributes](https://developer.apple.com/documentation/applemusicapi/songs/attributes-data.dictionary)).

### 5.4 Deezer

**Modelo de acesso** ([Terms of use](https://developers.deezer.com/termsofuse), "Last updated: 27 October 2026"):

- **Acesso seletivo, por candidatura.** "Access to the Services is granted on a selective basis": quem quer virar desenvolvedor descreve o uso pretendido, e a Deezer aprova, recusa ou aprova com condições, sem obrigação de justificar nem de responder em prazo algum (seção II).
- **Só uso privado e não comercial.** Sem acordo escrito à parte, o desenvolvedor não pode obter "any revenue, income or other consideration", por assinatura, anúncio ou outro meio (seção IV.1). **Sem fonte** para preço de acordo comercial.
- **Sem banco próprio e sem cópia local:** "not authorised to extract Content in order to make a separate database" nem "to make any local copy of any Content" (seção IV.4).
- **Áudio só pelo widget:** o acesso de usuários a gravações, "whether excerpts or full-length", "is only authorised through the Deezer Widget, to the exclusion of any other use or access" (seção IV.3).
- **Som com imagem é proibido:** "The Developer shall not combine any Content with visual or audiovisual images" (seção IV.2). Pega o Momento do mesmo jeito que a regra do Spotify (seção 3.3).
- **A documentação da API fica atrás de login:** a página responde "You have to login to accept the terms and conditions of the simple API" ([API](https://developers.deezer.com/api)). Por isso os itens abaixo são observação, e não documentação.

**Dados (observado em 06/12/2026, sem token, em `api.deezer.com`):**

| Dado | Chamada | Resultado |
| --- | --- | --- |
| Tocadas recentes | `GET /user/{id}/history` | Erro `OAuthException`: "An active access token must be used to query information about the current user". Exige token da pessoa. |
| Mais ouvidos | `GET /user/{id}/charts/tracks` | Respondeu 200 com faixas, sem token. |
| Playlists | `GET /user/{id}/playlists` | Respondeu 200 com as playlists públicas, sem token. |
| Faixa | `GET /track/{id}` | Respondeu 200 com `isrc`, `link` e `preview`, uma URL de MP3 assinada e com validade embutida (`exp=`). |
| O que está tocando | **Sem fonte primária** | A documentação está atrás de login. |

**Limites:** os termos falam em "rate limits, quotas" sem números (seção IV.10). **Sem fonte primária** para o número; a página que o traria exige login.

### 5.5 Outras

- **Tidal.** A especificação OpenAPI publicada pela organização `tidal-music` (versão 2026.12.04.1, 350 caminhos) descreve dois fluxos: Authorization Code com PKCE, por pessoa, e Client Credentials, para o catálogo. Escopos de leitura: `user.read`, `collection.read`, `playlists.read`, `recommendations.read`, `search.read`, `entitlements.read`, além de `playback`. Há playlists (`/playlists`), coleção da pessoa (`/userCollectionTracks/{id}`, `/userCollectionArtists/{id}`, `/userCollectionAlbums/{id}`, `/userCollectionPlaylists/{id}`) e mixes (`/userDailyMixes/{id}`, `/userDiscoveryMixes/{id}`). **Não há caminho de histórico de escuta nem de mais ouvidos**; os únicos caminhos com "history" são de histórico de busca. Existe `/userPlaybackStates/{id}`, com a relação `activePlayer`, descrito só como "Retrieves single userPlaybackState by id". **Ambíguo:** a especificação não diz se ele entrega a faixa em reprodução. As rotas listam 429 entre as respostas, sem número ([TIDAL API, OpenAPI](https://tidal-music.github.io/tidal-api-reference/tidal-api-oas.json)). **Sem fonte primária lida** para custo, aprovação de app e limites: o portal `developer.tidal.com` é montado por JavaScript e veio vazio.
- **YouTube e YouTube Music.** A referência do recurso `channels` da YouTube Data API documenta, em `contentDetails.relatedPlaylists`, só `likes` e `uploads`; a página não traz campo nem método de histórico ([Channels](https://developers.google.com/youtube/v3/docs/channels)). **Sem fonte primária** que afirme a existência ou a ausência de uma API oficial do YouTube Music.
- **Arquivo exportado do Spotify.** Já descrito na seção 4.3: histórico completo, estático, pedido à mão pela própria pessoa.
- **Não lidas nesta pesquisa:** SoundCloud, Amazon Music e Bandcamp.

### 5.6 Comparação

| Fonte | Tocando agora | Tocadas recentes | Mais ouvidos | Playlists | Como a pessoa entra | Limites | Custo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Spotify**, Web API em Development Mode | Sim | Sim, 50 por chamada | Sim, 3 janelas | Sim; faixas só das playlists próprias | OAuth por pessoa, mais cadastro na allowlist | 5 pessoas por app; cota sem número público; novo login a cada 6 meses | Premium do dono do app: R$ 23,90 por mês no plano Individual ([Spotify Premium](https://www.spotify.com/br-pt/premium/)) |
| **Last.fm** | Sim | Sim, 200 por página, histórico inteiro | Sim, 6 períodos | Não | Informa o nome de usuário; liga o Spotify na conta do Last.fm | 2 requisições por segundo em média e 50 mil por mês; cache de até 50 MB; sem capas | Pro do desenvolvedor: US$ 4,99 por mês ou US$ 49,99 por ano; uso comercial sob consulta |
| **ListenBrainz** | Sim | Sim, até 1.000 por chamada | Sim, 9 intervalos, quando calculados | Sim | Informa o nome de usuário; leitura pública sem token | 1 chamada por segundo por cliente | US$ 0 no uso pessoal; comercial a partir de US$ 100 por mês (ambíguo se cobre esta API) |
| **Apple Music** | Não consta | Sim, 30 faixas por chamada | Replay do último ano; alta rotação | Sim, as da biblioteca | Music User Token por pessoa, assinante | Rate limit sem número público | Apple Developer Program: US$ 99 por ano |
| **Deezer** | Sem fonte | Exige token da pessoa | Observado sem token | Públicas, observado sem token | Depende de a Deezer aprovar a candidatura do desenvolvedor | Sem número público | Sem preço; só uso não comercial |
| **Tidal** | Ambíguo | Não consta | Não consta | Sim | OAuth com PKCE por pessoa | 429 sem número | Sem fonte |

Três fatos atravessam a tabela:

- **Só Last.fm e ListenBrainz entregam tocando agora, recentes e mais ouvidos sem OAuth por pessoa no lowprofile e sem teto de pessoas declarado.** Os dois dependem de a pessoa ter conta lá e de a ligação com o Spotify, que é deles, seguir de pé. Dos dois, só o ListenBrainz tem playlists.
- **Apple Music, Deezer e Tidal são fontes paralelas**, para quem ouve nesses serviços. Nenhuma delas recebe as tocadas do Spotify.
- **ISRC é o identificador comum de gravação** entre Spotify (`external_ids`, seção 1.1), Apple Music (`isrc`) e Deezer (`isrc`, observado). O ListenBrainz usa identificadores do MusicBrainz.

## Sugestão

Opcional, e uma só. A decisão é do dono, no ticket de conversa.

Desenhar a costura do Pilar Música como **uma fonte por bloco rotulado**: cada fonte responde às mesmas quatro leituras (tocando agora, recentes, mais ouvidos, playlists) atrás de uma interface comum, e a tela nunca mistura itens de fontes diferentes na mesma lista nem calcula ranking próprio. É o desenho que as regras das seções 2.1, 2.3 e 2.4 deixam de pé sem leitura arriscada. No MVP, o bloco é o do Spotify pela Web API, que comporta as duas contas. Para depois do teto de 5, a segunda fonte com menor atrito é o ListenBrainz (US$ 0, sem teto de pessoas, com playlists) ou o Last.fm (US$ 4,99 por mês, sem playlists e sem capas).

## O que ficou sem fonte

**Spotify**

- Quantas tocadas o `recently-played` guarda para trás (seção 1.2).
- Os números do rate limit e da cota do Development Mode (seção 1.4).
- Se `genres` ainda vem preenchido para apps novos (seção 1.3).
- Qualquer prazo, em horas ou dias, para o cache (seção 2.1).
- A regra exata de prévia ou faixa inteira no Embed para quem visita sem login; há só um teste medido (seção 3.2).
- Se `GET /search` funciona só com o token do app em app novo (seção 3.4).
- O que o painel faz no sexto usuário, se o dono conta entre os 5 e se há limite para o rodízio da allowlist (seção 4.2).
- Se as contas convidadas precisam de Premium: há só relato de fórum (seção 4.1).
- O que conta como "sincronizar" som e imagem, e o caso exato de um Pilar com várias fontes: os textos são ambíguos (seções 2.4 e 3.3).

**Outras fontes**

- **Last.fm:** data e versão dos termos; preço do uso comercial; máximo de `limit` nos métodos de mais ouvidos.
- **ListenBrainz:** o fluxo de conexão do Spotify e se ele funciona sob as regras de 2026; os termos de uso; se as faixas de preço da MetaBrainz cobrem a API; a frequência de cálculo das estatísticas.
- **Apple Music:** rate limit em números; endpoint de "tocando agora"; regras de armazenamento e exibição, que ficam no contrato do Apple Developer Program, não lido.
- **Deezer:** toda a documentação da API, que fica atrás de login: limites, permissões, "tocando agora"; prazo de aprovação da candidatura; o que o widget toca para quem não tem login.
- **Tidal:** custo, aprovação de app, limites e o que `userPlaybackStates` devolve.
- **YouTube Music:** se existe API oficial.
- **SoundCloud, Amazon Music e Bandcamp:** não lidas.

**O que só um teste com o app real responde:** os três itens do Spotify marcados como "Ambíguo" que dependem de comportamento (`genres`, busca com Client Credentials, prévia no Embed) e a frequência segura de consulta sob a cota.
