Estado: em andamento

# Mídia dos Momentos

Pesquisa do ticket [#6](https://github.com/ThiagoPanini/lowprofile/issues/6) do mapa [#2](https://github.com/ThiagoPanini/lowprofile/issues/2). Data de apuração: 06/12/2026.

**Pergunta:** como receber, processar, guardar e entregar as fotos e os vídeos dos Momentos?

Esta pesquisa informa e, no máximo, sugere. A decisão é do dono e acontece em outro ticket.

## Como ler

- Cada número traz o link da página de onde saiu, lida em 06/12/2026.
- "Fato" é o que a fonte primária diz. "Conta" é aritmética feita aqui sobre fatos e premissas declaradas. "Sem fonte" marca o que não foi possível confirmar.
- Preços em dólar americano, sem imposto, salvo indicação.

## Sumário

(em construção)

## Notas brutas (rascunho, serão reorganizadas)

### Cloudflare: preços e limites (lidos em 06/12/2026)

**R2** ([preço](https://developers.cloudflare.com/r2/pricing/)):
- Armazenamento Standard: US$ 0,015 por GB-mês. Infrequent Access: US$ 0,01 por GB-mês, com retirada a US$ 0,01/GB e mínimo de 30 dias.
- Operações Classe A (escrita, listagem): US$ 4,50 por milhão. Classe B (leitura): US$ 0,36 por milhão. DeleteObject é grátis.
- Saída para a internet (egress): grátis.
- Cota gratuita mensal (só Standard): 10 GB-mês, 1 milhão de Classe A, 10 milhões de Classe B.
- Arredonda para cima a unidade de cobrança (1,1 GB-mês vira 2).

**Images** ([preço](https://developers.cloudflare.com/images/pricing/), [limites](https://developers.cloudflare.com/images/get-started/limits/)):
- Plano Free: só transformação de imagens guardadas fora do Images (R2, por exemplo). 5.000 transformações únicas por mês; passou disso, transformação nova devolve erro `9422` e não há cobrança.
- Plano Paid: 5.000 transformações únicas incluídas + US$ 0,50 por 1.000; US$ 5 por 100.000 imagens guardadas por mês; US$ 1 por 100.000 imagens entregues por mês.
- Transformação única é contada por mês-calendário.
- Entrada aceita: PNG, JPEG, GIF, WebP, SVG, HEIC, TIFF (primeira página); AVIF de entrada só no Enterprise. Saída: PNG, JPEG, GIF, WebP, SVG, AVIF. HEIC entra, não sai.
- Imagem hospedada no Images: até 10 MB, 100 MP, 12.000 px de lado. Imagem remota (transformação): até 100 MB.
- Direct Creator Upload: o backend pede uma URL de upload de uso único (expira em 30 min por padrão; de 2 min a 6 h), o navegador envia o arquivo direto ([doc](https://developers.cloudflare.com/images/storage/upload-images/direct-creator-upload/)).
- Imagem privada: URL assinada com HMAC-SHA256 e `exp` ([doc](https://developers.cloudflare.com/images/optimization/hosted-images/serve-private-images/)). Imagem com ID personalizado não pode ser privada.

**Stream** ([preço](https://developers.cloudflare.com/stream/pricing/), [FAQ](https://developers.cloudflare.com/stream/faq/)):
- US$ 5 por mês a cada 1.000 minutos guardados (pré-pago, em blocos). US$ 1 por 1.000 minutos entregues.
- Ingestão e codificação grátis; banda incluída nos minutos entregues. Não há cota gratuita na página.
- Conta a duração, não o tamanho do arquivo. As várias qualidades geradas não contam.
- Upload de até 30 GB por arquivo. Até 120 vídeos em fila ou em codificação ao mesmo tempo.
- Direct Creator Upload: POST simples até 200 MB; acima disso, protocolo tus ([doc](https://developers.cloudflare.com/stream/uploading-videos/direct-creator-uploads/)). `maxDurationSeconds` reserva minutos até o vídeo chegar.
- Vídeo privado: `requireSignedURLs` + token assinado (RS256), validade máxima de 24 h ([doc](https://developers.cloudflare.com/stream/viewing-videos/securing-your-stream/)).

**Media Transformations** ([doc](https://developers.cloudflare.com/stream/transform-videos/)): transforma vídeo guardado em qualquer origem (R2 incluso) por URL `/cdn-cgi/media/`. Entrada até 100 MB e 10 min; saída MP4 H.264/AAC de até 60 s, ou frame, ou spritesheet. Não gera HLS. US$ 0,50 por 1.000 operações únicas, 5.000 grátis por mês (cota compartilhada com transformações de imagem); vídeo conta 1 operação por segundo de saída.

**Termos do CDN** ([Service-Specific Terms](https://www.cloudflare.com/service-specific-terms-application-services/), [doc](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)): fora do Enterprise, servir vídeo ou "uma porcentagem desproporcional de imagens, áudio ou outros arquivos grandes" pelo CDN exige um serviço pago da Cloudflare (Developer Platform, Images, Stream). Quem viola pode ter o conteúdo redirecionado; a saída indicada é servir de um subdomínio sem proxy (DNS only).

### Outros serviços: preços (lidos em 06/12/2026)

**Mux** ([preço](https://www.mux.com/pricing), [tabela completa](https://www.mux.com/docs/pricing/video), [plano Free](https://www.mux.com/docs/changelog/video-free-plan)):
- Free: até 10 vídeos guardados e 100.000 minutos entregues por mês.
- Pay as you go: crédito de uso de US$ 20 por mês. Launch: US$ 20/mês por US$ 100 de crédito. Scale: US$ 500/mês por US$ 1.000 de crédito.
- Qualidade `basic` (padrão): codificação grátis. Guardar 1080p: US$ 0,003 por minuto-mês (até 720p: US$ 0,0024). Entregar 1080p: US$ 0,001 por minuto, depois de 100.000 minutos grátis por mês (até 720p: US$ 0,0008).
- Qualidade `plus`: codificação a US$ 0,03125 por minuto em 1080p.
- Armazenamento frio automático: 40% de desconto após 30 dias sem reprodução, 60% após 90 dias.
- `basic` cobra no mínimo um mês de armazenamento por vídeo.
- Incluídos: Mux Player, Mux Data, legendas automáticas, URLs assinadas.

**Bunny** ([CDN](https://bunny.net/pricing/), [Stream](https://bunny.net/docs/stream-pricing), [Storage](https://bunny.net/pricing/storage/), [Optimizer](https://bunny.net/pricing/optimizer/)):
- Mínimo de US$ 1 por mês. Teste de 14 dias sem cartão.
- CDN rede Standard (119 PoPs), por GB: Europa e América do Norte US$ 0,01; Ásia e Oceania US$ 0,03; **América do Sul US$ 0,045**; Oriente Médio e África US$ 0,06. Rede Volume (10 PoPs): US$ 0,005 por GB até 500 TB.
- Stream: codificação padrão grátis; armazenamento US$ 0,01 por GB (Frankfurt), +US$ 0,01 pela segunda região, +US$ 0,005 por região a mais. O armazenamento conta todas as resoluções geradas, o MP4 de fallback, o original (se mantido), miniaturas e legendas. Premium Encoding: US$ 0,05 por minuto de saída em 720p/1080p. Transcrição: US$ 0,10 por minuto por idioma.
- Storage (arquivos): US$ 0,01 por GB numa região (HDD), US$ 0,02 em SSD; São Paulo está na lista de regiões. Tráfego para a CDN da Bunny é grátis.
- Optimizer (transformação de imagem por URL): US$ 9,50 por site por mês, com requisições e transformações ilimitadas.

**ImageKit** ([planos](https://imagekit.io/plans/), [como a cobrança funciona](https://imagekit.io/docs/how-pricing-works)):
- Free: 20 GB de banda por mês, 3 GB de armazenamento, 500 unidades de vídeo por mês, sem domínio próprio.
- Lite: US$ 9/mês; 40 GB de banda (depois US$ 0,50/GB), 10 GB de armazenamento (depois US$ 0,10/GB), 500 unidades de vídeo.
- Pro: US$ 89/mês; 225 GB de banda (depois US$ 0,45/GB), 225 GB de armazenamento (depois US$ 0,09/GB), 5.000 unidades de vídeo (depois US$ 9 por 10.000), 1 domínio próprio.
- Unidade de vídeo (VPU) = duração em segundos × resolução (SD 1, HD 2, 4K 4) × codec (H.264 e VP9 1, AV1 10). Um vídeo HD de 30 s em H.264 gasta 60 unidades por variante.

**Cloudinary** ([preço](https://cloudinary.com/pricing)):
- Free: 25 créditos por mês. Plus: US$ 99/mês (US$ 89 no anual), 225 créditos. Advanced: US$ 249/mês (US$ 224 no anual), 600 créditos.
- 1 crédito = 1.000 transformações, ou 1 GB guardado, ou 1 GB de banda de imagem (2 GB de banda de vídeo nos planos pagos).

**Hostinger VPS** ([planos](https://www.hostinger.com/vps-hosting), [banda excedida](https://www.hostinger.com/support/8789965-what-happens-if-your-vps-bandwidth-resource-limits-are-exceeded/), [créditos de CPU](https://www.hostinger.com/support/6899741-what-is-the-cpu-use-limit-for-vps)):

| Plano | vCPU | RAM | Disco NVMe | Banda/mês | Preço promocional (24 meses) | Renovação |
|---|---|---|---|---|---|---|
| KVM 1 | 1 | 4 GB | 50 GB | 4 TB | US$ 6,49/mês | US$ 11,99/mês |
| KVM 2 | 2 | 8 GB | 100 GB | 8 TB | US$ 8,79/mês | US$ 14,99/mês |
| KVM 4 | 4 | 16 GB | 200 GB | 16 TB | US$ 12,99/mês | US$ 28,99/mês |
| KVM 8 | 8 | 32 GB | 400 GB | 32 TB | US$ 25,99/mês | US$ 49,99/mês |

- Rede de 1 Gbps. Banda estourada: a velocidade cai para 10 Mbps até o mês virar.
- CPU por créditos: o saldo cheio dá "cerca de três horas a 100% em todos os vCPUs"; zerado, a VPS fica limitada a 5% a 20% da capacidade, conforme o plano, até o saldo voltar a 20%.
- Qual plano o dono tem: **sem fonte** (não apurado nesta pesquisa).

### Foto: formatos, HEIC e bibliotecas (lido em 06/12/2026)

- HEIC no navegador: só Safari 17+ (macOS e iOS) exibe; Chrome, Edge e Firefox não. Uso global de 15,2% ([caniuse](https://caniuse.com/heif)). Logo, HEIC não serve como formato de entrega.
- AVIF: Chrome 85, Firefox 93, Safari 16.1, Edge 121. WebP: todos os navegadores atuais ([MDN](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types)).
- Safari no iOS converte HEIC para JPEG no `<input type="file">` conforme o atributo `accept`: "Safari will transcode the image to the first item in the list" ([WebKit bug 292350](https://bugs.webkit.org/show_bug.cgi?id=292350), corrigido em 18/02/2026). Com `accept="image/*,image/heic"` o Safari chegou a converter PNG e JPEG para HEIC ([WebKit bug 303803](https://bugs.webkit.org/show_bug.cgi?id=303803), corrigido em 08/01/2026). Não há documentação oficial da Apple sobre esse comportamento; as fontes são os relatos no bug tracker do WebKit.
- Pillow 13.0.0 lê e grava AVIF e WebP, não lê HEIC ([formatos](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html)). `pillow-heif` 1.9.0 (24/11/2026, BSD-3) acrescenta HEIC ao Pillow, com wheels para Linux x86-64 e aarch64 ([PyPI](https://pypi.org/project/pillow-heif/)).
- libvips: `heifload` lê HEIF com limite padrão de 16384×16384 ([doc](https://www.libvips.org/API/current/ctor.Image.heifload.html)); `thumbnail` reduz na carga e gira pela orientação EXIF ([doc](https://www.libvips.org/API/current/ctor.Image.thumbnail.html)); `keep` escolhe o metadado preservado (`none`, `exif`, `xmp`, `iptc`, `icc`) ([doc](https://www.libvips.org/API/current/flags.ForeignKeep.html)).
- `pyvips-binary` 8.18.8 (28/11/2026) traz libvips pré-compilado ([PyPI](https://pypi.org/project/pyvips-binary/)). A lista de bibliotecas embutidas tem `libheif` e `aom` (AV1), mas não `libde265` nem `x265` ([THIRD-PARTY-NOTICES](https://github.com/kleisauke/libvips-packaging/blob/main/THIRD-PARTY-NOTICES.md)): indício de que o wheel lê AVIF e não lê HEIC. Não foi testado.
- imgproxy (servidor de transformação, auto-hospedado): HEIC, AVIF, WebP, JPEG e PNG como entrada e saída na edição OSS; miniatura de vídeo só na Pro ([doc](https://docs.imgproxy.net/image_formats_support)).

### Vídeo: ffmpeg, HLS e player

- ffmpeg, muxer `hls`: `hls_time` (padrão 2 s), `hls_playlist_type vod`, segmentos `mpegts` ou `fmp4`, `master_pl_name` e `var_stream_map` para a playlist mestre com várias qualidades ([doc](https://ffmpeg.org/ffmpeg-formats.html#hls-2)). `-movflags faststart` move o índice para o começo do MP4.
- hls.js (Apache 2.0) toca HLS em navegadores com MediaSource Extensions; Safari toca HLS nativamente na tag `<video>` ([README](https://github.com/video-dev/hls.js/blob/master/README.md)).
- Stream aceita MP4, MKV, MOV, AVI, FLV, MPEG-2 TS, WebM e outros; recomenda H.264 + AAC; HDR é recodificado para SDR ([doc](https://developers.cloudflare.com/stream/uploading-videos/), [FAQ](https://developers.cloudflare.com/stream/faq/)).

### Segurança

- OWASP File Upload Cheat Sheet ([link](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)): lista de extensões permitidas; não confiar no `Content-Type`; nome gerado pela aplicação; limite de tamanho; só usuário autorizado; guardar em outro servidor; para imagem, "decode and re-encode to an allowed image format, explicitly removing unnecessary metadata".
- Pillow: `DecompressionBombWarning` acima de `MAX_IMAGE_PIXELS` e `DecompressionBombError` acima do dobro; `Image.open(formats=[...])` restringe os formatos tentados ([doc](https://pillow.readthedocs.io/en/stable/reference/Image.html)).

### R2: upload direto e mídia privada

- URL pré-assinada: GET, HEAD, PUT e DELETE; POST de formulário não é suportado. Validade de 1 s a 7 dias. Só funciona no domínio da API S3 (`<ACCOUNT_ID>.r2.cloudflarestorage.com`), **não em domínio próprio** ([doc](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)). O `Content-Type` pode entrar na assinatura. Upload pelo navegador pede regra de CORS no bucket.
- Limites: 5 GiB por upload simples; multipart até 4,995 TiB em 10.000 partes ([doc](https://developers.cloudflare.com/r2/platform/limits/)).
- Bucket público por domínio próprio usa o cache da Cloudflare; `r2.dev` é limitado e só para desenvolvimento ([doc](https://developers.cloudflare.com/r2/buckets/public-buckets/)). Para proteger arquivo em domínio próprio: WAF Token Authentication (HMAC), que exige plano Pro ou superior, ou um Worker.
- Cache padrão da Cloudflare: por extensão; inclui JPG, PNG, WEBP, AVIF, MP4 e MKV; não inclui TS nem M3U8 (pede Cache Rule). Limite de 512 MB por arquivo em Free, Pro e Business ([doc](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)).
- Termos da Developer Platform: "Unlike most Cloudflare products, the Developer Platform can be used to host content"; sem restrição por tipo de arquivo ([termos](https://www.cloudflare.com/service-specific-terms-developer-platform/)). "Videos hosted or encoded by Cloudflare Stream must be served using Cloudflare Stream."
