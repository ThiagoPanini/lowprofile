Estado: concluída

# Mídia dos Momentos

Pesquisa do ticket [#6](https://github.com/ThiagoPanini/lowprofile/issues/6) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Páginas lidas em 06/12/2026.

**Pergunta:** como receber, processar, guardar e entregar as fotos e os vídeos dos Momentos?

Esta pesquisa informa e, no máximo, sugere. A decisão é do dono e acontece no ticket que este desbloqueia (#20).

## Como ler

- **Fato** é o que a fonte primária diz; o link fica ao lado do número.
- **Conta** é aritmética feita aqui sobre fatos e premissas declaradas. Trocar a premissa troca o resultado.
- **Hipótese** é número sem fonte, usado só para dar ordem de grandeza.
- **Sem fonte primária** marca o que não foi confirmado; a lista completa está no fim.
- Preços em dólar americano, sem imposto.

## Resposta curta

1. **Receber.** O navegador pode enviar o arquivo direto ao destino, sem passar pelo backend: URL pré-assinada no R2, Direct Creator Upload no Images e no Stream, Direct Upload no Mux. Enviar pela VPS atrás do proxy da Cloudflare esbarra no teto de 100 MB por requisição.
2. **Foto.** HEIC só é exibido pelo Safari, então entra como formato de entrada e sai como AVIF, WebP ou JPEG. Um serviço (Cloudflare Images, imgproxy, Bunny Optimizer) faz isso por URL; na VPS, libvips ou Pillow com `pillow-heif` fazem o mesmo em código.
3. **Vídeo.** Streaming adaptativo é HLS: várias qualidades em segmentos, tocadas nativamente no Safari e com hls.js nos demais. Na VPS isso é ffmpeg, fila, disco e CPU, e a CPU da Hostinger funciona por créditos. Stream, Mux e Bunny Stream entregam codificação, miniatura, HLS e player prontos.
4. **Servir vídeo direto da VPS pela CDN da Cloudflare não é permitido** nos planos Free, Pro e Business. Vídeo na VPS sai por um subdomínio sem proxy, ou a mídia fica em R2, Images ou Stream.
5. **Preço** (premissas na seção de cenários), por mês, para 2, 100 e 10 mil contas: R2 com processamento próprio US$ 0,05 / 9,44 / 968; Cloudflare Images e Stream US$ 10,18 / 29 / 2.550; Bunny completo US$ 9,79 / 23,97 / 1.455,50; Mux para vídeo com Cloudflare Images para foto US$ 5,24 / 17 / 1.815. Tudo na VPS custa US$ 0 a mais com 2 contas e não cabe no disco de nenhum plano a partir de 100 contas.
6. **Segurança.** Validar pelo conteúdo e recodificar a imagem; remover EXIF na geração das variantes; tratar o original como privado, porque ele guarda a localização. Mídia de Perfil privado pede URL assinada, e cada cenário tem a sua forma e os seus limites.

## Fatos que decidem cenário

**Termos da CDN da Cloudflare.** Confirmado na fonte:

- "Unless you are an Enterprise customer, Cloudflare offers specific Paid Services (e.g., the Developer Platform, Images, and Stream) that you must use in order to serve video and other large files via the CDN." A Cloudflare pode desativar ou limitar a CDN de quem a usa sem esses serviços para servir vídeo "or a disproportionate percentage of pictures, audio files, or other large files" ([Service-Specific Terms, Application Services](https://www.cloudflare.com/service-specific-terms-application-services/)).
- R2 faz parte da Developer Platform, que "can be used to host content", sem restrição por tipo de arquivo ([Service-Specific Terms, Developer Platform](https://www.cloudflare.com/service-specific-terms-developer-platform/)).
- Quem viola pode ter o conteúdo redirecionado; uma das saídas listadas é "Serve redirected content from a grey-clouded sub-domain" ([Delivering videos with Cloudflare](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)).
- O proxy limita o corpo da requisição a 100 MB nos planos Free e Pro e a 200 MB no Business ([erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/)). As saídas listadas: dividir o envio em partes ou usar um registro DNS-only.
- Vídeo guardado no Stream só pode ser servido pelo Stream: "Videos hosted or encoded by Cloudflare Stream must be served using Cloudflare Stream" ([Developer Platform](https://www.cloudflare.com/service-specific-terms-developer-platform/)).

**VPS da Hostinger.** Planos e limites ([planos](https://www.hostinger.com/vps-hosting)):

| Plano | vCPU | RAM | Disco NVMe | Banda por mês | Preço promocional (24 meses) | Renovação |
|---|---|---|---|---|---|---|
| KVM 1 | 1 | 4 GB | 50 GB | 4 TB | US$ 6,49/mês | US$ 11,99/mês |
| KVM 2 | 2 | 8 GB | 100 GB | 8 TB | US$ 8,79/mês | US$ 14,99/mês |
| KVM 4 | 4 | 16 GB | 200 GB | 16 TB | US$ 12,99/mês | US$ 28,99/mês |
| KVM 8 | 8 | 32 GB | 400 GB | 32 TB | US$ 25,99/mês | US$ 49,99/mês |

- CPU por créditos: o saldo cheio cobre "about three hours at 100% on all vCPUs"; zerado, a VPS cai para 5% a 20% da capacidade, conforme o plano, até o saldo voltar a 20% ([limite de CPU](https://www.hostinger.com/support/6899741-what-is-the-cpu-use-limit-for-vps)). Transcodificar vídeo é o tipo de carga que gasta esse saldo.
- Banda estourada: a conexão cai para 10 Mbps até o mês virar ([banda excedida](https://www.hostinger.com/support/8789965-what-happens-if-your-vps-bandwidth-resource-limits-are-exceeded/)).
- Rede de 1 Gbps e backup semanal automático em todos os planos ([planos](https://www.hostinger.com/vps-hosting)).

## Foto

### Upload direto do navegador

| Destino | Como funciona | Limites | Fonte |
|---|---|---|---|
| R2 | O backend assina uma URL de PUT; o navegador envia para `<ACCOUNT_ID>.r2.cloudflarestorage.com`. O `Content-Type` pode entrar na assinatura. Pede regra de CORS no bucket. | Validade de 1 s a 7 dias. POST de formulário não é suportado. 5 GiB por envio simples. | [URLs pré-assinadas](https://developers.cloudflare.com/r2/api/s3/presigned-urls/), [limites](https://developers.cloudflare.com/r2/platform/limits/) |
| Cloudflare Images | O backend pede uma `uploadURL` de uso único e devolve ao navegador, que envia o arquivo sem credencial. `requireSignedURLs` e `metadata` são definidos nesse pedido. | A URL expira em 30 min por padrão (de 2 min a 6 h). 10 MB por imagem. | [Direct Creator Upload](https://developers.cloudflare.com/images/storage/upload-images/direct-creator-upload/), [limites](https://developers.cloudflare.com/images/get-started/limits/) |
| VPS (backend) | O navegador envia para a API. | 100 MB por requisição atrás do proxy da Cloudflare (Free e Pro). | [erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) |

Com upload direto, o arquivo chega ao armazenamento antes de o backend vê-lo. A validação de conteúdo acontece depois, e o Momento só é publicado quando ela passa.

### Formatos e HEIC

- HEIC só é exibido por Safari 17 ou superior, no macOS e no iOS; Chrome, Edge e Firefox não exibem. Uso global de 15,2% ([caniuse](https://caniuse.com/heif)).
- AVIF: Chrome 85, Firefox 93, Safari 16.1, Edge 121. WebP: todos os navegadores atuais ([MDN](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types)).
- O Safari converte a foto conforme o atributo `accept` do `<input type="file">`: "Safari will transcode the image to the first item in the list" ([WebKit bug 292350](https://bugs.webkit.org/show_bug.cgi?id=292350), corrigido em 18/02/2026). Com `accept="image/*,image/heic"`, o Safari converteu PNG e JPEG para HEIC antes do envio ([WebKit bug 303803](https://bugs.webkit.org/show_bug.cgi?id=303803), corrigido em 08/01/2026). Não há documentação oficial da Apple; a fonte é o bug tracker do WebKit. Consequência: o backend precisa aceitar HEIC de qualquer forma, e o que chega depende do `accept` e da versão do Safari.

Quem lê HEIC:

| Ferramenta | HEIC de entrada | Saída | Fonte |
|---|---|---|---|
| Cloudflare Images | Sim | PNG, JPEG, GIF, WebP, SVG, AVIF | [limites](https://developers.cloudflare.com/images/get-started/limits/) |
| imgproxy OSS (auto-hospedado) | Sim | JPEG, PNG, WebP, AVIF, HEIC | [formatos](https://docs.imgproxy.net/image_formats_support) |
| Pillow 13.0.0 | Não; com `pillow-heif` 1.9.0 (24/11/2026, BSD-3), sim | JPEG, WebP, AVIF (8 bits) | [Pillow](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html), [pillow-heif](https://pypi.org/project/pillow-heif/) |
| libvips (pyvips) | `heifload` lê HEIF; depende de como o libvips foi compilado | JPEG, WebP, AVIF | [heifload](https://www.libvips.org/API/current/ctor.Image.heifload.html) |
| ImageKit | Sem fonte primária | WebP por padrão; AVIF citado como transformação cara | [transformação](https://imagekit.io/docs/image-transformation) |

- O wheel `pyvips-binary` 8.18.8 (28/11/2026) embute `libheif` e `aom` (AV1), e a lista de bibliotecas não traz `libde265` nem `x265` ([PyPI](https://pypi.org/project/pyvips-binary/), [THIRD-PARTY-NOTICES](https://github.com/kleisauke/libvips-packaging/blob/main/THIRD-PARTY-NOTICES.md)). É indício de que o wheel lê AVIF e não lê HEIC; não foi testado. Com o libvips do sistema operacional o resultado pode ser outro.
- A página do `pillow-heif` avisa que o pacote irmão `pi-heif` foi descontinuado e embute um libheif com vulnerabilidade conhecida, e recomenda o `pillow-heif` atual para ler HEIC de origem não confiável ([PyPI](https://pypi.org/project/pillow-heif/)).

### Redimensionamento e variantes

- **Na hora, por URL.** Cloudflare Images gera a variante no primeiro pedido e a guarda em cache; `format=auto` "automatically serves the most efficient format that the requesting browser supports" e é o padrão para imagem hospedada ([recursos](https://developers.cloudflare.com/images/optimization/features/)). imgproxy e Bunny Optimizer seguem o mesmo modelo.
- **Antes, em código.** libvips `thumbnail` reduz já na leitura do arquivo e gira a imagem pela orientação do EXIF ([thumbnail](https://www.libvips.org/API/current/ctor.Image.thumbnail.html)). As variantes são gravadas no armazenamento ao lado do original.
- **Limites do Cloudflare Images que tocam o visual:** imagem hospedada de até 10 MB, 100 MP e 12.000 px de lado; a tabela de limites dá 1.200 px como dimensão máxima para AVIF, e a página diz que imagem grande demais para codificar rápido em AVIF sai em WebP ou JPEG ([limites](https://developers.cloudflare.com/images/get-started/limits/)).

### Entrega

- Bucket R2 em domínio próprio usa o cache da Cloudflare; `r2.dev` tem limite de taxa e é só para desenvolvimento ([buckets públicos](https://developers.cloudflare.com/r2/buckets/public-buckets/)).
- O cache padrão da Cloudflare decide pela extensão: inclui JPG, PNG, WEBP, AVIF, MP4 e MKV; não inclui TS nem M3U8, que pedem uma Cache Rule. Limite de 512 MB por arquivo em Free, Pro e Business ([cache padrão](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)).
- Saída do R2 para a internet é gratuita ([preço do R2](https://developers.cloudflare.com/r2/pricing/)).
- O componente de imagem do Next.js e o seu loader não foram apurados aqui; pertencem à pesquisa do frontend.

## Vídeo

### O que a VPS precisa fazer e o que um serviço resolve

| Etapa | Na VPS (ffmpeg) | Cloudflare Stream | Mux | Bunny Stream |
|---|---|---|---|---|
| Transcodificação | ffmpeg com fila própria; gasta créditos de CPU | Grátis ("Ingress and encoding are always free") | Grátis na qualidade `basic`; US$ 0,03125 por minuto em 1080p na `plus` | Grátis no padrão; Premium Encoding a US$ 0,05 por minuto em 720p e 1080p |
| Streaming adaptativo | Muxer `hls` do ffmpeg, com `var_stream_map` e `master_pl_name` para a playlist mestre | HLS e DASH | HLS | Várias resoluções com MP4 de fallback; formato de streaming sem fonte primária |
| Miniatura | `-ss` e `-frames:v 1` no ffmpeg | URL `/thumbnails/thumbnail.jpg` com `time`, `width`, `height`, `fit`; GIF animado | Miniatura, GIF e storyboard por URL | Miniaturas e prévia animada |
| Player | hls.js e `<video>` | Stream Player ou player próprio | Mux Player | Player em iframe |
| HDR do celular | A cargo do pipeline | "re-encoded and delivered in SDR format" | Sem fonte primária | Sem fonte primária |
| Fontes | [ffmpeg formats](https://ffmpeg.org/ffmpeg-formats.html#hls-2), [ffmpeg](https://ffmpeg.org/ffmpeg.html) | [preço](https://developers.cloudflare.com/stream/pricing/), [miniaturas](https://developers.cloudflare.com/stream/viewing-videos/displaying-thumbnails/), [FAQ](https://developers.cloudflare.com/stream/faq/) | [preço](https://www.mux.com/docs/pricing/video), [playback seguro](https://www.mux.com/docs/guides/secure-video-playback) | [preço](https://bunny.net/docs/stream-pricing) |

- hls.js (Apache 2.0) toca HLS onde há MediaSource Extensions; Safari toca HLS direto na tag `<video>` ([README](https://github.com/video-dev/hls.js/blob/master/README.md)).
- A especificação da Apple recomenda segmentos de 6 s e dá como exemplo de escada H.264: 360p a 365 kbps, 432p a 730 e 1.100, 540p a 2.000, 720p a 3.000 e 4.500, 1080p a 6.000 e 7.800 ([HLS Authoring Specification](https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices)). O padrão do ffmpeg para `hls_time` é 2 s ([ffmpeg formats](https://ffmpeg.org/ffmpeg-formats.html#hls-2)).
- Cloudflare Media Transformations transforma vídeo guardado no R2 por URL (`/cdn-cgi/media/`), mas não gera HLS: entrada de até 100 MB e 10 min, saída MP4 H.264/AAC de até 60 s, frame ou spritesheet. US$ 0,50 por 1.000 operações únicas por mês, com 5.000 grátis na cota compartilhada com imagem; vídeo conta uma operação por segundo de saída ([doc](https://developers.cloudflare.com/stream/transform-videos/)). Serve para miniatura e para clipe curto sem escada de qualidades.
- Quanto tempo a VPS leva para transcodificar um minuto de vídeo: sem medição. O teste local desta pesquisa não rodou, e o número certo é o medido na própria VPS.

### Limites de duração e tamanho

| Onde | Limite | Fonte |
|---|---|---|
| Proxy da Cloudflare (upload para a VPS) | 100 MB por requisição em Free e Pro | [erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) |
| R2 | 5 GiB por envio simples; multipart até 4,995 TiB em 10.000 partes | [limites](https://developers.cloudflare.com/r2/platform/limits/) |
| Stream | 30 GB por arquivo; POST simples até 200 MB, acima disso protocolo tus; 120 vídeos em fila ou codificação ao mesmo tempo; sem teto de duração além dos minutos comprados | [FAQ](https://developers.cloudflare.com/stream/faq/), [Direct Creator Uploads](https://developers.cloudflare.com/stream/uploading-videos/direct-creator-uploads/) |
| Stream, por envio | `maxDurationSeconds` é obrigatório no pedido da URL e reserva minutos até o vídeo chegar | [Direct Creator Uploads](https://developers.cloudflare.com/stream/uploading-videos/direct-creator-uploads/) |
| Mux | Envio por PUT, retomável em partes múltiplas de 256 KB; a página não cita teto de tamanho nem de duração | [Direct Uploads](https://www.mux.com/docs/guides/upload-files-directly) |
| Media Transformations | Entrada de 100 MB e 10 min; saída de 60 s | [doc](https://developers.cloudflare.com/stream/transform-videos/) |

- A Apple informa de 70 a 105 MB por minuto em 1080p e de 19 a 27 MB em 720p, e que 1080p HD é a resolução padrão da câmera ([Compress a video on iPhone](https://support.apple.com/en-us/127765), 29/07/2026; os números são de vídeo exportado).
- **Conta:** um vídeo de 60 s em 1080p fica entre 70 e 105 MB. Fica abaixo do POST simples de 200 MB do Stream e na beira dos 100 MB do proxy. Limite de duração do produto é decisão pendente; este é o dado para ela.
- O Stream aceita MP4, MKV, MOV, AVI, FLV, MPEG-2 TS, WebM e outros contêineres e recomenda H.264 com AAC ([upload](https://developers.cloudflare.com/stream/uploading-videos/)). A página não lista codecs de entrada; HEVC do iPhone fica sem fonte primária.

## Cenários e preços

### Premissas

Todas trocáveis. As três primeiras são de uso; as demais, de tamanho.

| # | Premissa | Valor | Origem |
|---|---|---|---|
| P1 | Fotos guardadas por conta | 300 | Hipótese |
| P2 | Vídeo guardado por conta | 30 min (60 vídeos de 30 s) | Hipótese |
| P3 | Entrega por conta, por mês | 3.000 imagens e 60 min de vídeo | Hipótese |
| P4 | Foto original | 4 MB | Hipótese |
| P5 | Variantes de uma foto, somadas | 1 MB (3 larguras × 2 formatos) | Hipótese |
| P6 | Imagem entregue, em média | 150 KB | Hipótese |
| P7 | Vídeo original | 90 MB por minuto | Meio da faixa da [Apple](https://support.apple.com/en-us/127765) |
| P8 | Escada HLS própria | 1080p a 6.000 kbps, 720p a 3.000, 360p a 365, mais áudio de 128 kbps em cada: 73 MB por minuto | Conta sobre a [escada da Apple](https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices) |
| P9 | Vídeo entregue, em média | 720p: 23,5 MB por minuto | Conta sobre P8 |
| P10 | Originais são mantidos | Sim | Hipótese |
| P11 | Quem assiste está no Brasil | Sim | Hipótese |

Volumes que saem das premissas (conta):

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Fotos guardadas | 600 | 30.000 | 3.000.000 |
| Minutos de vídeo guardados | 60 | 3.000 | 300.000 |
| Imagens entregues por mês | 6.000 | 300.000 | 30.000.000 |
| Minutos de vídeo entregues por mês | 120 | 6.000 | 600.000 |
| Disco de fotos (P4 + P5) | 3 GB | 150 GB | 15.000 GB |
| Disco de vídeo (P7 + P8) | 9,8 GB | 489 GB | 48.900 GB |
| Disco total | 12,8 GB | 639 GB | 63.900 GB |
| Banda por mês (P6 + P9) | 3,7 GB | 186 GB | 18.600 GB |

### Cenário 1: tudo na VPS

Arquivos num volume do Coolify, libvips ou Pillow para foto, ffmpeg para vídeo, o backend ou um servidor de arquivos entregando.

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Custo além da VPS | US$ 0 | Não cabe | Não cabe |
| Disco necessário | 12,8 GB | 639 GB | 63.900 GB |
| Banda necessária por mês | 3,7 GB | 186 GB | 18,6 TB |

- O maior plano da tabela tem 400 GB de disco ([planos](https://www.hostinger.com/vps-hosting)). Com 100 contas o cenário só cabe guardando menos: sem os originais de vídeo seriam 369 GB (conta), no limite do KVM 8, a US$ 25,99 por mês na promoção e US$ 49,99 na renovação.
- O vídeo não pode sair pela CDN da Cloudflare (ver "Fatos que decidem cenário"). O subdomínio de mídia fica DNS-only: sem cache, com o IP da VPS exposto e com a VPS entregando cada byte.
- Upload de vídeo pelo domínio com proxy bate em 100 MB; pelo subdomínio DNS-only, não.
- A transcodificação disputa CPU com a aplicação e gasta os créditos de CPU.
- O backup semanal da Hostinger é o único backup da mídia, salvo outro arranjo.

### Cenário 2: Cloudflare R2 com processamento próprio

O navegador envia o original ao R2 por URL pré-assinada; um worker na VPS baixa, valida, gera variantes e HLS e grava de volta; a entrega sai do R2 por domínio próprio com cache.

Preço do R2 ([fonte](https://developers.cloudflare.com/r2/pricing/)): US$ 0,015 por GB-mês; Classe A (escrita) a US$ 4,50 por milhão; Classe B (leitura) a US$ 0,36 por milhão; saída grátis. Cota gratuita mensal: 10 GB, 1 milhão de Classe A, 10 milhões de Classe B. A cobrança arredonda para cima.

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Armazenamento | US$ 0,05 | US$ 9,44 | US$ 958,35 |
| Leituras (pior caso, sem cache) | US$ 0 | US$ 0 | US$ 9,36 |
| Saída | US$ 0 | US$ 0 | US$ 0 |
| **Total por mês** | **US$ 0,05** | **US$ 9,44** | **US$ 967,71** |

- Conta das leituras: imagens entregues mais 10 segmentos por minuto de vídeo. São 7.200, 360.000 e 36 milhões por mês; só o último passa da cota.
- Escritas são gasto único: cerca de 30,6 milhões para montar o acervo de 10 mil contas, ou US$ 133 no total, diluídos no tempo (conta).
- O processamento roda na VPS e herda os créditos de CPU. Com 10 mil contas são 300.000 minutos de vídeo para codificar ao longo do tempo; a máquina que faz isso não está precificada, por falta de medição.
- Variante sem código de imagem: guardar só o original no R2 e usar as transformações do Cloudflare Images. O plano Free dá 5.000 transformações únicas por mês e devolve erro `9422` nas novas quando a cota acaba; o plano pago cobra US$ 0,50 por 1.000 depois das 5.000 ([preço do Images](https://developers.cloudflare.com/images/pricing/)). **Conta**, com 3 variantes por foto pedidas todo mês, só para foto: US$ 0 / 44,15 / 4.677,35. Em volume, sai mais caro que guardar no Images.

### Cenário 3: Cloudflare Images e Stream

Preço do Images ([fonte](https://developers.cloudflare.com/images/pricing/)): US$ 5 por mês a cada 100.000 imagens guardadas, em blocos; US$ 1 por 100.000 imagens entregues; variantes não contam como imagem guardada. Guardar no Images exige o plano pago.

Preço do Stream ([fonte](https://developers.cloudflare.com/stream/pricing/)): US$ 5 por mês a cada 1.000 minutos guardados, em blocos pré-pagos; US$ 1 por 1.000 minutos entregues. Conta a duração, não o tamanho; as qualidades geradas não contam; a banda está incluída. A página não traz cota gratuita.

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Images: guardar | US$ 5 | US$ 5 | US$ 150 |
| Images: entregar | US$ 0,06 | US$ 3 | US$ 300 |
| Stream: guardar | US$ 5 | US$ 15 | US$ 1.500 |
| Stream: entregar | US$ 0,12 | US$ 6 | US$ 600 |
| **Total por mês** | **US$ 10,18** | **US$ 29** | **US$ 2.550** |

- O piso é de US$ 10 por mês, um bloco de cada produto.
- No Stream paga-se por minuto entregue ao player, inclusive o que foi pré-carregado e não assistido ([preço](https://developers.cloudflare.com/stream/pricing/)).
- Foto acima de 10 MB não entra no Images ([limites](https://developers.cloudflare.com/images/get-started/limits/)).

### Cenário 4: outros serviços

**Mux, só vídeo** ([preço](https://www.mux.com/pricing), [tabela](https://www.mux.com/docs/pricing/video), [plano Free](https://www.mux.com/docs/changelog/video-free-plan)):

- Free: até 10 vídeos guardados e 100.000 minutos entregues por mês. Não comporta as premissas nem com 2 contas (120 vídeos).
- Pay as you go: sem taxa de plataforma, com US$ 20 de crédito de uso por mês. Launch: US$ 20 por mês por US$ 100 de crédito. Scale: US$ 500 por mês por US$ 1.000 de crédito.
- Qualidade `basic` em 1080p: codificação grátis; guardar a US$ 0,003 por minuto-mês, com faixas decrescentes; entregar a US$ 0,001 por minuto depois dos 100.000 gratuitos. Armazenamento frio automático dá 40% de desconto após 30 dias sem reprodução e 60% após 90 dias.

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Guardar | US$ 0,18 | US$ 9 | US$ 865 |
| Entregar | US$ 0 | US$ 0 | US$ 500 |
| Total antes do crédito | US$ 0,18 | US$ 9 | US$ 1.365 |
| Com o crédito do Pay as you go | US$ 0 | US$ 0 | US$ 1.345 |
| No plano Scale | | | US$ 865 |

O desconto de armazenamento frio não foi aplicado. Somado ao Cloudflare Images para foto, antes do crédito: US$ 5,24 / 17 / 1.815.

**Bunny, foto e vídeo** ([CDN](https://bunny.net/pricing/), [Stream](https://bunny.net/docs/stream-pricing), [Storage](https://bunny.net/pricing/storage/), [Optimizer](https://bunny.net/pricing/optimizer/)):

- Mínimo de US$ 1 por mês; teste de 14 dias sem cartão.
- CDN na rede Standard (119 PoPs): América do Sul a US$ 0,045 por GB, Europa e América do Norte a US$ 0,01. Rede Volume (10 PoPs): US$ 0,005 por GB.
- Stream: codificação padrão grátis; armazenamento a US$ 0,01 por GB em Frankfurt, contando todas as resoluções, o MP4 de fallback, o original (se mantido), miniaturas e legendas.
- Storage: US$ 0,01 por GB numa região; São Paulo está na lista. Optimizer: US$ 9,50 por site por mês, com transformações ilimitadas.

| | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Stream: guardar | US$ 0,10 | US$ 4,89 | US$ 489 |
| Stream: entregar | US$ 0,13 | US$ 6,35 | US$ 634,50 |
| Fotos: Storage | US$ 0,02 | US$ 1,20 | US$ 120 |
| Fotos: CDN | US$ 0,04 | US$ 2,03 | US$ 202,50 |
| Optimizer | US$ 9,50 | US$ 9,50 | US$ 9,50 |
| **Total por mês** | **US$ 9,79** | **US$ 23,97** | **US$ 1.455,50** |

Na rede Volume o total de 10 mil contas cai para US$ 711,50 (conta); se ela tem ponto de presença no Brasil ficou sem fonte primária. O preço da entrega depende de P11.

**ImageKit, só foto** ([planos](https://imagekit.io/plans/), [cobrança](https://imagekit.io/docs/how-pricing-works)):

- Free: 20 GB de banda e 3 GB de armazenamento, sem domínio próprio. Lite: US$ 9 por mês, 40 GB de banda (depois US$ 0,50 por GB) e 10 GB de armazenamento (depois US$ 0,10 por GB). Pro: US$ 89 por mês, 225 GB de cada (depois US$ 0,45 e US$ 0,09 por GB), um domínio próprio.
- **Conta:** US$ 0 (Free) / US$ 22,50 (Lite) / US$ 3.072,50 (Pro).
- Vídeo: Free e Lite dão 500 unidades de vídeo por mês, e um vídeo HD de 30 s em H.264 gasta 60 unidades por variante. São 8 vídeos por mês, abaixo das premissas já com 2 contas.

**Cloudinary** ([preço](https://cloudinary.com/pricing)): Free com 25 créditos por mês; Plus a US$ 99 por mês com 225; Advanced a US$ 249 por mês com 600. Um crédito vale 1.000 transformações, 1 GB guardado ou 1 GB de banda de imagem (2 GB de banda de vídeo nos planos pagos). **Conta aproximada:** 2 contas cabem no Free; 100 contas ficam perto de 600 créditos, no teto do Advanced; 10 mil contas pedem plano sob consulta. Como o crédito conta a transformação de vídeo ficou sem fonte primária.

### Resumo dos preços

Por mês, com as premissas acima.

| Cenário | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| 1. Tudo na VPS | US$ 0 além da VPS | Não cabe no disco | Não cabe no disco |
| 2. R2 com processamento próprio | US$ 0,05 | US$ 9,44 | US$ 967,71, mais a máquina de processamento |
| 3. Cloudflare Images e Stream | US$ 10,18 | US$ 29 | US$ 2.550 |
| 4a. Mux (vídeo) e Cloudflare Images (foto) | US$ 5,24 | US$ 17 | US$ 1.815 |
| 4b. Bunny completo | US$ 9,79 | US$ 23,97 | US$ 1.455,50 |
| 4c. ImageKit, só foto | US$ 0 | US$ 22,50 | US$ 3.072,50 |
| 4d. Cloudinary | Free | Cerca de US$ 249 | Sob consulta |

Os componentes combinam entre si. Por tipo de mídia, antes de cotas gratuitas e créditos:

| Componente | 2 contas | 100 contas | 10 mil contas |
|---|---|---|---|
| Foto no Cloudflare Images | US$ 5,06 | US$ 8 | US$ 450 |
| Foto no R2 com libvips na VPS (só armazenamento) | US$ 0,05 | US$ 2,25 | US$ 225 |
| Foto no Bunny (Storage, CDN, Optimizer) | US$ 9,56 | US$ 12,73 | US$ 332 |
| Vídeo no Cloudflare Stream | US$ 5,12 | US$ 21 | US$ 2.100 |
| Vídeo no R2 com ffmpeg na VPS (só armazenamento) | US$ 0,15 | US$ 7,34 | US$ 733,50 |
| Vídeo no Mux | US$ 0,18 | US$ 9 | US$ 1.365 |
| Vídeo no Bunny Stream | US$ 0,23 | US$ 11,24 | US$ 1.123,50 |

## Segurança

### Validação de arquivo

- OWASP File Upload Cheat Sheet ([fonte](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)): lista de extensões permitidas; "Validate the file type, don't trust the Content-Type header as it can be spoofed"; nome de arquivo gerado pela aplicação; limite de tamanho; só usuário autorizado envia; "Store the files on a different server"; para imagem, "decode and re-encode to an allowed image format, explicitly removing unnecessary metadata". A checagem de assinatura do arquivo ajuda, mas não basta sozinha.
- Pillow emite `DecompressionBombWarning` acima de `MAX_IMAGE_PIXELS` e `DecompressionBombError` acima do dobro; `Image.open(formats=[...])` restringe os formatos tentados ([doc](https://pillow.readthedocs.io/en/stable/reference/Image.html)). O `heifload` do libvips limita a entrada a 16384×16384 por padrão ([doc](https://www.libvips.org/API/current/ctor.Image.heifload.html)).
- No R2, a URL pré-assinada fixa o `Content-Type`, mas o POST com política não é suportado ([doc](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)). Limitar o tamanho na própria assinatura ficou sem fonte primária; a checagem acontece depois do envio.
- Images e Stream entregam versões recodificadas do que recebem, e o Images higieniza SVG ([limites](https://developers.cloudflare.com/images/get-started/limits/)). Nos cenários de serviço, a validação de conteúdo passa a ser do serviço; a de autorização e de tamanho continua no backend, que é quem emite a URL de upload.

### Remoção de metadados (EXIF e localização)

- **Cloudflare Images:** a opção `metadata` tem padrão `copyright`, que "discards all other EXIF, XMP, and IPTC-IIM metadata"; `none` descarta tudo ([recursos](https://developers.cloudflare.com/images/optimization/features/)). A página não cita GPS pelo nome; a localização fica no EXIF.
- **libvips:** o parâmetro `keep` escolhe o que sobrevive: `none`, `exif`, `xmp`, `iptc`, `icc` ([doc](https://www.libvips.org/API/current/flags.ForeignKeep.html)). A rotação pela orientação do EXIF precisa acontecer antes de o EXIF ser removido; `thumbnail` já gira a imagem ([doc](https://www.libvips.org/API/current/ctor.Image.thumbnail.html)).
- **ffmpeg:** `-map_metadata -1` desliga a cópia automática de metadados: "A negative file index can be used to create a dummy mapping that just disables automatic copying" ([doc](https://ffmpeg.org/ffmpeg.html)).
- **O original guarda a localização.** As variantes saem limpas, mas o arquivo original continua com EXIF. Se ele é mantido (P10), precisa ficar fora de alcance público ou ser limpo antes de ser guardado.
- Se Stream, Mux e Bunny Stream removem a localização do vídeo entregue: sem fonte primária.

### Mídia de Perfil privado

A regra de acesso do Perfil tem de valer também na URL do arquivo (ver "Fatos de pesquisas irmãs"). Como cada cenário faz isso:

| Onde | Mecanismo | Limites | Fonte |
|---|---|---|---|
| VPS | O backend confere a sessão e entrega o arquivo | Sem cache de CDN | |
| R2 | URL pré-assinada de GET, de 1 s a 7 dias | Só no domínio da API S3, **não em domínio próprio**; portanto sem o cache do domínio próprio | [URLs pré-assinadas](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) |
| R2 em domínio próprio | WAF Token Authentication (HMAC) ou um Worker na frente | O WAF exige plano Pro ou superior: US$ 20 por mês no anual, US$ 25 no mensal. Workers: 100.000 requisições por dia no Free; US$ 5 por mês no pago, com 10 milhões incluídas | [URLs pré-assinadas](https://developers.cloudflare.com/r2/api/s3/presigned-urls/), [planos](https://www.cloudflare.com/plans/network-cdn/), [Workers](https://developers.cloudflare.com/workers/platform/pricing/) |
| Cloudflare Images | Imagem privada com URL assinada: HMAC-SHA256 sobre caminho e `exp`, gerada no servidor | Imagem com ID personalizado não pode ser privada; "Private images do not currently support custom paths" | [imagens privadas](https://developers.cloudflare.com/images/optimization/hosted-images/serve-private-images/), [Direct Creator Upload](https://developers.cloudflare.com/images/storage/upload-images/direct-creator-upload/) |
| Cloudflare Stream | `requireSignedURLs` e token RS256 assinado pelo backend com chave própria, sem chamada à API | Validade máxima de 24 h; `allowedOrigins` restringe o domínio que toca | [Securing your Stream](https://developers.cloudflare.com/stream/viewing-videos/securing-your-stream/) |
| Mux | Política de playback `signed` e JWT RS256 com `exp`; um token por uso (vídeo, miniatura, GIF, storyboard) | Restrição por `Referer` disponível | [Secure video playback](https://www.mux.com/docs/guides/secure-video-playback) |
| Bunny Stream | Token e `expires` na URL do iframe; restrição por `Referer` | Detalhes do token sem fonte primária | [embedding](https://bunny.net/docs/stream-embedding-videos) |

- Um Perfil que passa de público para privado deixa URLs públicas já distribuídas e em cache. Quanto tempo cada serviço leva para fazê-las parar de responder ficou sem fonte primária.
- Miniatura também é mídia privada: no Mux ela tem token próprio; no Stream, o `poster` de vídeo com URL assinada exige URL assinada ([miniaturas](https://developers.cloudflare.com/stream/viewing-videos/displaying-thumbnails/)).

## Fatos de pesquisas irmãs

Registrados sem reabrir, salvo o primeiro, que foi conferido na fonte.

- **Deploy** ([pesquisa](https://github.com/ThiagoPanini/lowprofile/blob/research/deploy-coolify/docs/research/deploy-coolify.md)): servir vídeo pela CDN nos planos Free, Pro e Business exige R2, Images ou Stream, e o proxy limita o upload a 100 MB (200 MB no Business). **Confirmado** nas páginas citadas em "Fatos que decidem cenário".
- **Spotify:** os termos proíbem sincronizar uma faixa com foto ou vídeo e misturar áudio. A música de um Momento é só o Embed, que toca quando a pessoa aperta. O pipeline de vídeo não mistura trilha.
- **Autenticação:** mídia de Perfil privado precisa da mesma regra de acesso na URL do arquivo.
- **Referências visuais:** os Momentos são o único conteúdo que aceita recorte, máscara e animação, então resolução e proporções da mídia sustentam o visual. Tocam nisso: o teto de 10 MB e a nota de 1.200 px para AVIF no Cloudflare Images, e a decisão de manter o original (P10).

## Sugestão

Uma só, e opcional. A decisão é do dono.

**Sugestão:** no MVP, Cloudflare Images para foto e Stream para vídeo, com o armazenamento e o processamento de mídia atrás de uma interface própria do backend.

**Impacto:** cerca de US$ 10 por mês com 2 contas e US$ 29 com 100. O projeto não escreve pipeline de ffmpeg, fila de transcodificação, conversão de HEIC nem assinatura de URL de arquivo, e não depende dos créditos de CPU da VPS. O que se perde: fica mais caro que o R2 com processamento próprio em qualquer volume (US$ 2.550 contra US$ 968 com 10 mil contas), foto acima de 10 MB é recusada e o vídeo fica preso ao player e à entrega do Stream. A interface própria é o que permite trocar para R2 quando o volume justificar.

## Sem fonte primária

- Qual plano de VPS o dono tem hoje.
- Tempo de transcodificação na VPS. Não foi medido; o teste local desta pesquisa não rodou.
- Se o wheel `pyvips-binary` lê HEIC. Há indício de que não; não foi testado.
- Comportamento oficial do Safari ao converter HEIC no upload. A fonte é o bug tracker do WebKit.
- Tamanho médio de foto de celular (P4), das variantes (P5) e da imagem entregue (P6).
- Conversão de HDR para SDR no ffmpeg.
- Codecs de entrada aceitos pelo Stream, HEVC do iPhone em particular.
- Remoção de metadados de vídeo em Stream, Mux e Bunny Stream.
- Mux: teto de tamanho e de duração no upload, e se o Pay as you go exige cartão.
- Bunny: detalhes do token de autenticação e do upload por tus (a página de tus devolveu 404), e presença da rede Volume no Brasil.
- ImageKit: HEIC como entrada e mídia privada.
- Cloudinary: contagem de crédito para vídeo e limites do plano Free.
- Tempo de propagação quando uma mídia pública passa a privada, em qualquer serviço.
- Servidor tus auto-hospedado para upload retomável na VPS e loader de imagem do Next.js: não pesquisados.
