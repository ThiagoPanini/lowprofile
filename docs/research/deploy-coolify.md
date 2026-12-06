Estado: concluída

# Deploy no Coolify, atrás da Cloudflare

Pesquisa do ticket [#13](https://github.com/ThiagoPanini/lowprofile/issues/13). Data de referência: 06/12/2026.

Pergunta: como um monorepo com Next.js, backend Python e Postgres vai ao ar no Coolify, atrás da Cloudflare?

Convenções deste arquivo: toda afirmação traz o link da fonte primária ao lado. "Docs" sem outro qualificador é `coolify.io/docs`, lida em 06/12/2026. O que não tem fonte está listado no fim, em "Sem fonte".

A resposta item por item está na seção 6, a sugestão na 7, a separação entre requisito, hipótese e decisão pendente na 8 e o que ficou sem fonte na 9.

## 1. Coolify

### 1.1 Versão

- A última versão estável é a **v4.7.10**, publicada em 28/11/2026 ([release](https://github.com/coollabsio/coolify/releases/tag/v4.7.10)). Existe uma **v4.8.0-rc.1** de 29/11/2026, marcada como pré-lançamento ([release](https://github.com/coollabsio/coolify/releases/tag/v4.8.0-rc.1)).
- O Coolify saiu do beta em 27/04/2026, com a v4.0.0; a nota da versão diz que a v5 está em desenvolvimento e que a v4 continua com suporte ([release v4.0.0](https://github.com/coollabsio/coolify/releases/tag/v4.0.0)).
- O ritmo é alto: dez versões de correção entre 09/11 e 28/11/2026 (v4.7.0 a v4.7.10), e a v4.7.0 trouxe mudanças incompatíveis na API e no comportamento padrão dos deploys por webhook ([lista de releases](https://github.com/coollabsio/coolify/releases), [release v4.7.0](https://github.com/coollabsio/coolify/releases/tag/v4.7.0)). Quem automatiza contra a API precisa fixar a versão do Coolify e ler as notas antes de atualizar.
- Requisitos mínimos do servidor: 2 núcleos, 2 GB de RAM e 10 GB de disco livres só para o Coolify; arquiteturas amd64 e arm64; a doc pede para monitorar o uso quando builds e Coolify rodam na mesma máquina, porque "uso alto de recursos pode deixar o servidor sem resposta" ([instalação self-hosted](https://coolify.io/docs/start-with-self-hosted#3-minimum-hardware-requirements)).
- Licença Apache-2.0 ([repositório](https://github.com/coollabsio/coolify)).

### 1.2 Mais de um serviço a partir de um repo

O Coolify tem cinco estratégias de build para código vindo do Git: Nixpacks, Railpack (Beta), Static, Dockerfile e Docker Compose. As quatro primeiras produzem uma imagem por aplicação; o Compose pode construir ou baixar uma imagem por serviço ([visão geral de builds](https://coolify.io/docs/applications/builds/overview)).

Há dois desenhos possíveis para o monorepo do lowprofile:

| | A. Uma aplicação por serviço | B. Uma aplicação Docker Compose |
| :-- | :-- | :-- |
| Como | Dois recursos "Application" apontando para o mesmo repo, cada um com seu **Base Directory** (por exemplo `/apps/web` e `/apps/api`) e seu Dockerfile | Um recurso "Application" com a estratégia Compose; o arquivo Compose do repo descreve `web`, `api` e, se quiser, o Postgres |
| Monorepo | **Base Directory** define a raiz da aplicação e o contexto do build ([configuração geral](https://coolify.io/docs/applications/configuration/general)) | **Base Directory** + **Docker Compose Location**; o Compose roda a partir do Base Directory e um contexto de build que aponte para fora do repo interrompe o deploy ([Compose](https://coolify.io/docs/applications/builds/docker-compose)) |
| Deploy só do que mudou | **Watch Paths**: um padrão por linha (`apps/api/**`), com `*`, `**`, `?` e `!`; filtra os eventos de webhook do Git. Só existe para fonte via Git App ou deploy key, não para repo público por URL ([deploys automáticos](https://coolify.io/docs/applications/deployments/automatic-deployments#limit-deployments-by-changed-paths)) | Um push reconstrói a aplicação Compose inteira |
| Rolling update | Suportado (ver 4.2) | **Não suportado**: o Coolify roda `docker compose up` e o Compose reconcilia os serviços ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)) |
| Rollback | Por imagem, pela tela ou pela API (ver 1.5) | A lista de imagens do registro não vale para Compose ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks)) |
| Health check | Página **Healthcheck** da aplicação ou `HEALTHCHECK` no Dockerfile ([Dockerfile](https://coolify.io/docs/applications/builds/dockerfile)) | Só os definidos no Compose ou na imagem ([Compose](https://coolify.io/docs/applications/builds/docker-compose)) |
| Build server separado | Possível | Não: Compose e Docker Image sempre constroem no servidor de deploy ([visão geral de builds](https://coolify.io/docs/applications/builds/overview)) |
| Previews por PR | Um preview por aplicação | Um preview com todos os serviços, domínio por serviço ([previews](https://coolify.io/docs/applications/deployments/preview-deployments)) |

Sobre os construtores automáticos:

- **Nixpacks** está em modo de manutenção: a doc do Coolify cita a Railway dizendo que ele não está em desenvolvimento ativo e recomenda o Railpack como sucessor ([Nixpacks](https://coolify.io/docs/applications/builds/nixpacks/overview)).
- **Railpack** é o sucessor, mas o Coolify o rotula como **Beta**; a v4.5 empacota o Railpack `0.40.1` e exige Docker Buildx no servidor ([Railpack](https://coolify.io/docs/applications/builds/railpack)).
- **Dockerfile** é o caminho que a doc indica quando o repo precisa de "instruções de imagem determinísticas além de qualquer construtor automático" ([Railpack](https://coolify.io/docs/applications/builds/railpack)). O exemplo de Next.js da própria doc aponta para o Dockerfile oficial do repositório do Next.js, com `Ports Exposes` em `3000` ([exemplo Next.js](https://coolify.io/docs/applications/framework-examples/javascript/nextjs)).
- O **Smart Scan** sugere a estratégia ao criar a aplicação: Compose na base tem prioridade sobre Dockerfile; lê a primeira porta `EXPOSE` ([Smart Scan](https://coolify.io/docs/applications/builds/smart-scan)).

Há um terceiro caminho, descrito na doc como "External workflow": o CI (GitHub Actions) testa, constrói a imagem, publica num registro (o exemplo usa `ghcr.io`) e só então chama o Coolify, que faz o deploy de uma aplicação do tipo **Docker Image** ou de um Compose com `image:` no lugar de `build:` ([GitHub Actions](https://coolify.io/docs/applications/sources/github/actions)). Nesse caminho o build sai da VPS.

### 1.3 Variáveis e segredos

- Cada variável tem dois escopos independentes, **Build time** e **Runtime**; o padrão de uma variável nova é estar disponível nos dois ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#build-and-runtime-scope)).
- Argumentos de build tradicionais podem ficar visíveis nos metadados da imagem; a doc manda usar **Docker BuildKit secrets** para valores sensíveis de build e avisa que o Next.js embute `NEXT_PUBLIC_*` no JavaScript do navegador ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#build-and-runtime-scope)).
- **Lock** esconde o valor para sempre: depois de travada, ninguém vê nem copia o valor pela tela, pela API ou pelo MCP, e não há destravar; só substituir ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#lock-a-variable)).
- Valores de ambiente são redigidos dos logs por padrão ("Hide all values"), inclusive nos logs devolvidos pela API e pelo MCP; a redação é "melhor esforço" ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#environment-values-in-logs)).
- **Shared variables** em quatro níveis (time, projeto, ambiente, servidor), referenciadas como `{{environment.DATABASE_URL}}` ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#shared-variables)).
- **Gerenciadores externos**: Doppler, Infisical e HashiCorp Vault, com referência `{{vault.KEY}}` ([variáveis](https://coolify.io/docs/applications/configuration/environment-variables#external-secret-managers)).
- No Compose, `${VAR}` cria a variável editável no Coolify, `${VAR:?}` bloqueia o deploy enquanto estiver vazia, e nomes `SERVICE_PASSWORD_<ID>`, `SERVICE_URL_<ID>` etc. fazem o Coolify gerar senha, usuário ou domínio ([Compose](https://coolify.io/docs/applications/builds/docker-compose#environment-variables)).
- Produção e preview têm grupos de variáveis separados (ver 1.6).

### 1.4 Deploy disparado por merge

Três gatilhos documentados ([deploys automáticos](https://coolify.io/docs/applications/deployments/automatic-deployments)):

1. **GitHub App** (ou integração GitLab): com **Auto deploy** em "Deploy on push (webhooks)", um push no branch configurado dispara o deploy. Um merge na `main` é um push na `main`.
2. **Webhook manual do repositório**: para repo público por URL ou deploy key; exige URL e segredo (mínimo de 16 caracteres) cadastrados no provedor ([webhooks manuais](https://coolify.io/docs/applications/deployments/manual-webhooks)).
3. **Fluxo externo**: o CI chama o **Deploy webhook** com um token de API depois que testes e build passam; não depende do Auto deploy.

Fatos que pesam para um repo em que o CI é o portão de qualidade:

- O gatilho 1 reage ao push, não ao resultado do CI. A doc do caminho 3 avisa: "mantenha a chamada ao Coolify depois de testes, checagens de segurança, build da imagem e push no registro" ([GitHub Actions](https://coolify.io/docs/applications/sources/github/actions)). Com proteção de branch exigindo CI verde antes do merge, o push na `main` já passou pelo portão; sem ela, o gatilho 1 publica código não validado.
- Desde a v4.7.0, um push mais novo cancela os deploys por webhook mais antigos que ainda estão na fila, de modo que só o último commit é construído ([release v4.7.0](https://github.com/coollabsio/coolify/releases/tag/v4.7.0)).
- Um build de código que falha não substitui a aplicação em execução ([visão geral de deploys](https://coolify.io/docs/applications/deployments/overview)).
- O GitHub precisa alcançar o endpoint de webhook da instância do Coolify; se não alcançar, o acesso ao repo funciona mas deploys automáticos e previews falham ([GitHub App](https://coolify.io/docs/applications/sources/github/app)).
- **Pre-deployment** roda dentro do contêiner atual antes da troca e, se falhar, interrompe o deploy; **Post-deployment** roda no contêiner novo depois que o deploy já foi marcado como concluído, e sua falha não muda o status ([configuração geral](https://coolify.io/docs/applications/configuration/general#pre-deployment-command)). É onde cabem as migrações de banco.

### 1.5 Rollback

- O rollback faz o deploy de uma imagem antiga retida no servidor. "Não reverte migrações de banco, não restaura armazenamento persistente nem altera serviços externos" ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks)).
- A disponibilidade depende da retenção de imagens (**Images to keep**); se a aplicação não publica num registro, uma imagem removida pela limpeza deixa de ser alvo de rollback ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks#image-retention)).
- Se a aplicação publica as imagens num registro Docker, a lista passa a incluir as imagens de commit dos últimos 10 deploys de produção bem-sucedidos. Isso vale para builds a partir do Git e não vale para as estratégias Docker Image e Docker Compose ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks#images-in-a-docker-registry)).
- Pela API: `GET /applications/{uuid}/rollback-images` lista e `POST /applications/{uuid}/rollback` executa, com um token de permissão `deploy` ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks#images-in-a-docker-registry)).
- O rollback usa a configuração de runtime atual com a imagem antiga; variáveis e volumes alterados depois daquela imagem não voltam ([rollbacks](https://coolify.io/docs/applications/deployments/rollbacks)).

### 1.6 Deploys de preview por PR

- Abrir, reabrir ou atualizar um PR enfileira um preview num contêiner separado (`<uuid>-pr-<id>`), sem tocar a produção; ao fechar ou mesclar o PR, o Coolify remove os contêineres, redes e volumes que criou. Com GitHub App, ele comenta o status e o link no PR ([previews](https://coolify.io/docs/applications/deployments/preview-deployments)).
- O domínio vem de um modelo, por padrão `{{pr_id}}.{{domain}}`, e exige um registro DNS curinga apontando para o servidor ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#configure-preview-domains)).
- **Segurança**: "um pull request pode executar código no servidor de deploy". O padrão é **Repository members only**, que bloqueia PRs de forks ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#before-enabling-previews)).
- **Variáveis**: produção e preview têm grupos separados, mas criar uma variável de produção pode criar a cópia de preview com o mesmo valor; e, em "Repository members only", um preview com ao menos uma variável de runtime própria herda os valores de produção das chaves que não têm entrada de preview ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#separate-preview-variables-from-production)). Sem cuidado, o preview recebe a `DATABASE_URL` de produção.
- **Compose**: o preview roda num projeto e rede próprios; se a aplicação usa a rede predefinida ou uma rede com `name:`/`external: true`, o nome `db` dentro do preview resolve para o contêiner de produção, e a doc manda usar `${SERVICE_NAME_DB}` ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#docker-compose-preview-names)).
- Previews não usam rolling update ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates#settings-that-prevent-a-rolling-update)).
- A doc pede confirmar que o servidor tem capacidade para rodar produção e previews ao mesmo tempo ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#before-enabling-previews)).
- Pela API: `POST /applications/{uuid}/previews` abre ou refaz um preview; abrir um novo exige `write` além de `deploy` ([previews](https://coolify.io/docs/applications/deployments/preview-deployments#manage-previews-through-the-api)).

## 2. Banco

### 2.1 Postgres gerenciado pelo Coolify

- O Coolify cria o Postgres como **um contêiner avulso** no servidor e na rede escolhidos, com senha gerada, volume persistente, URL interna de conexão e health check ([PostgreSQL](https://coolify.io/docs/databases/postgresql)).
- Imagens oferecidas: PostgreSQL 18 (padrão, `postgres:18-alpine`), 17 e 16, mais Supabase PostgreSQL, PostGIS e PGVector ([PostgreSQL](https://coolify.io/docs/databases/postgresql#default-configuration)).
- "Um contêiner, não um cluster": replicação, failover e topologias de vários nós não fazem parte do recurso; para isso a doc aponta um Service em Compose ou um banco externo ([Databases](https://coolify.io/docs/databases#what-you-still-own)).
- O banco novo não tem endpoint público. Aplicações na mesma rede de destino usam a **Internal URL** (`postgres://<user>:<senha>@<contêiner>:5432/<db>`); expor para fora exige port mapping ou o "Public through TCP proxy" ([Databases](https://coolify.io/docs/databases#network-access)).
- A doc recomenda manter banco e aplicação como recursos separados, "para que contêineres e deploys tenham ciclos de vida separados" ([escolher um banco](https://coolify.io/docs/databases/choose-a-database)). Isso pesa contra pôr o Postgres dentro do Compose da aplicação.
- Trocar a imagem para outra versão maior em produção exige o procedimento de upgrade do motor e um backup verificado ([escolher um banco](https://coolify.io/docs/databases/choose-a-database#choose-a-version-and-image)).

### 2.2 Backup

- Backup agendado por cron (ou `hourly`, `daily`, `weekly`...) roda `pg_dump` (formato custom, por banco) ou `pg_dumpall` (gzip, todos os bancos) dentro do contêiner e grava em `/data/coolify/backups` no próprio servidor ([backups](https://coolify.io/docs/databases/backups)).
- Cópia fora do servidor: armazenamento compatível com S3 (guias para Amazon S3, Cloudflare R2, Neon e Supabase; a lista inclui Backblaze B2, Hetzner, Wasabi e outros) ou SFTP/FTPS/WebDAV; um agendamento pode ter vários destinos ([S3](https://coolify.io/docs/core/s3-storage/overview)). Para o R2: bucket criado antes, token "Object Read & Write" ([R2](https://coolify.io/docs/core/s3-storage/r2)).
- Retenção local e remota independentes: **Backups to keep**, **Days to keep**, **Maximum storage (GB)**; `0` significa sem limite ([backups](https://coolify.io/docs/databases/backups#store-backups-locally)).
- **Não é point-in-time recovery**: "restaurar devolve aquela cópia, não um momento arbitrário entre execuções" ([Databases, FAQ](https://coolify.io/docs/databases#faq)). A perda máxima de dados é o intervalo do cron.
- O backup só roda com o banco em execução; se estiver parado, a execução é pulada. Falha notifica o time na primeira vez e depois no máximo uma vez por dia ([backups](https://coolify.io/docs/databases/backups#scheduling-and-failed-executions)).
- "Um backup bem-sucedido só prova que o Coolify criou um arquivo": a doc manda restaurar uma cópia num banco descartável antes de confiar ([backups](https://coolify.io/docs/databases/backups)).
- O **backup da instância** do Coolify guarda projetos, recursos, configurações e histórico de deploy; **não** guarda os dados dos bancos ([Databases, FAQ](https://coolify.io/docs/databases#faq)).

### 2.3 Restauração

- **Import backup** na página Backups, com o banco em execução; aceita arquivo enviado, caminho absoluto no servidor ou arquivo num armazenamento de backup. Para Postgres: dumps SQL, arquivos custom e tar, e dumps de todos os bancos ([restore](https://coolify.io/docs/databases/restore)).
- A restauração de Postgres roda numa transação; "Replace objects that already exist" e "Keep owners and privileges" vêm desligados ([restore](https://coolify.io/docs/databases/restore#review-restore-options)).
- A doc manda parar as escritas da aplicação e tirar um backup separado do alvo antes de importar ([restore](https://coolify.io/docs/databases/restore)).
- Pela API: `POST /databases/{uuid}/imports` (fontes `upload`, `server` ou `s3`), com `write` e, para caminho no servidor, também `deploy`; `GET /databases/{uuid}/imports/{activity_id}` acompanha ([restore](https://coolify.io/docs/databases/restore#import-through-the-api)).

### 2.4 O que o dump não cobre: recuperação a um ponto no tempo

- A doc do Postgres separa as duas coisas: "pg_dump e pg_dumpall não produzem backups em nível de sistema de arquivos e não podem fazer parte de uma solução de arquivamento contínuo"; esses dumps são lógicos ([arquivamento contínuo e PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)).
- A recuperação a um ponto no tempo (PITR) pede um backup base (o caminho mais simples é o `pg_basebackup`) e a sequência contínua de arquivos WAL desde o início desse backup, com `wal_level` em `replica` ou acima, `archive_mode = on` e um `archive_command` ou `archive_library` ([arquivamento contínuo e PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)).
- Com isso, "é possível restaurar o banco ao estado de qualquer momento desde o backup base". O método restaura o cluster inteiro, não um banco isolado ([arquivamento contínuo e PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)).
- O backup agendado do Coolify é dump e não é PITR (ver 2.2). Decorre daí que PITR na VPS seria montado à mão, fora do que o Coolify gerencia; os serviços de 2.5 o entregam prontos.
- A doc "current" do Postgres em 06/12/2026 é a da versão 19 ([arquivamento contínuo e PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)); a imagem padrão do Coolify é a 18 (ver 2.1).

### 2.5 Alternativas fora da VPS, com preço

| Opção | Preço | Backup e PITR | Região no Brasil | Fonte |
| :-- | :-- | :-- | :-- | :-- |
| **Neon** (Postgres serverless) | **Free** US$ 0: 100 CU-hora e 1 GB por projeto, com scale-to-zero após 5 min que não pode ser desligado. **Launch**: sem mínimo mensal, US$ 0,106 por CU-hora e US$ 0,35 por GB-mês. **Scale**: US$ 0,222 por CU-hora e US$ 0,35 por GB-mês | Histórico para restauração: 6 h (Free, limite de 1 GB), até 7 dias (Launch), até 30 dias (Scale); restauração instantânea a US$ 0,20 por GB-mês. SLA de uptime só no Scale | Sim: AWS São Paulo, `aws-sa-east-1` | [preço](https://neon.com/pricing), [regiões](https://neon.com/docs/introduction/regions) |
| **Supabase** (Postgres gerenciado) | **Free** US$ 0: 500 MB de banco, 2 projetos ativos, pausa após uma semana sem atividade. **Pro** a partir de US$ 25/mês: 8 GB de disco por projeto (depois US$ 0,125/GB) e US$ 10 de crédito de computação, que cobre uma instância Micro (1 GB de RAM, compartilhada); Small (2 GB) a US$ 15/mês. **Team** a partir de US$ 599/mês | Free: sem backup automático. Pro: backup diário retido por 7 dias. PITR é complemento de US$ 100/mês para cada 7 dias de retenção | Sim: São Paulo, `sa-east-1` | [preço](https://supabase.com/pricing), [regiões](https://supabase.com/docs/guides/platform/regions) |
| **Segunda VPS da Hostinger só para o banco**, gerida pelo mesmo Coolify | KVM 1: US$ 6,49/mês na promoção de 24 meses, US$ 11,99/mês na renovação; KVM 2: US$ 8,79 e US$ 14,99 (ver 4.1) | Os mesmos de 2.2 e 2.3: dump agendado, sem PITR. Continua sendo um contêiner, sem réplica nem failover (ver 2.1) | Sim: a Hostinger tem data center no Brasil | [VPS da Hostinger](https://www.hostinger.com/vps-hosting), [Databases](https://coolify.io/docs/databases#network-access) |

Fatos que acompanham a tabela:

- Conta ilustrativa do Neon, feita aqui a partir do preço unitário: a página equipara 2 CU a 8 GB de RAM; 1 CU ligado o mês inteiro (730 h) custa 730 × 0,106 = US$ 77,38 no Launch. O valor real depende do tamanho configurado e de quanto tempo o banco fica em zero ([preço](https://neon.com/pricing)).
- A Neon recomenda "a região mais próxima do servidor da aplicação"; a Supabase, a mais próxima dos usuários ([regiões da Neon](https://neon.com/docs/introduction/regions), [regiões da Supabase](https://supabase.com/docs/guides/platform/regions)). Em que data center está a VPS do dono é dado pendente.
- Os planos gratuitos dormem: o Neon Free zera a computação após 5 min de ociosidade e o Supabase Free pausa o projeto após uma semana ([Neon](https://neon.com/pricing), [Supabase](https://supabase.com/pricing)).
- Com o banco em outro servidor, a aplicação deixa de usar a Internal URL: o Postgres do Coolify não tem endpoint público por padrão e precisa de port mapping ou do "Public through TCP proxy" (ver 2.1).
- Outros Postgres gerenciados (AWS RDS, DigitalOcean, Crunchy Bridge e afins) não foram levantados nesta pesquisa.

## 3. Cloudflare

### 3.1 Proxy e TLS

Dois caminhos documentados para pôr a Cloudflare na frente do Coolify:

| | A. Proxy (nuvem laranja) com registro A | B. Cloudflare Tunnel |
| :-- | :-- | :-- |
| Como | Registros `A` para o IP da VPS com status **Proxied**; modo **Full (strict)**; portas 80/443 abertas na VPS ([guia do Coolify](https://coolify.io/docs/integrations/security/cloudflare/ddos-protection)) | `cloudflared` roda na VPS e abre uma conexão **só de saída**; nenhuma porta de entrada precisa ficar aberta ([Tunnel](https://developers.cloudflare.com/tunnel/)) |
| Certificado na origem | **Origin CA** da Cloudflare (gratuito em todos os planos, confiável só para a Cloudflare, emissível pela API) ou Let's Encrypt por **DNS challenge** ([Origin CA](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/), [DNS challenge no Traefik](https://coolify.io/docs/core/networking/proxy/traefik/dns-challenge)) | Dispensável no desenho padrão: HTTPS até a Cloudflare e HTTP entre o túnel e o proxy do Coolify (`http://localhost:80`); há guia para TLS ponta a ponta ([túnel para todos os recursos](https://coolify.io/docs/integrations/networking/cloudflare/tunnels/all-resource)) |
| Pegadinha | Com o proxy ligado, o desafio HTTP padrão do Let's Encrypt pode falhar; a doc manda usar DNS challenge ou desligar o proxy ([Let's Encrypt](https://coolify.io/docs/troubleshoot/dns-and-domains/lets-encrypt-not-working)). Modo **Flexible** gera laço de redirecionamento ([too many redirects](https://coolify.io/docs/troubleshoot/applications/too-many-redirects)) | É preciso desligar **Redirect HTTP to HTTPS** no recurso, senão dá `TOO_MANY_REDIRECTS` ([túnel para todos os recursos](https://coolify.io/docs/integrations/networking/cloudflare/tunnels/all-resource#5-configure-your-resource-domain)) |
| IP da origem | Exposto a quem descobrir; mitigação: firewall aceitando 443 só das faixas de IP da Cloudflare, ou **Authenticated Origin Pulls** (mTLS, todos os planos) ([guia do Coolify](https://coolify.io/docs/integrations/security/cloudflare/ddos-protection#5-configure-firewall), [AOP](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/)) | Oculto; a doc do Coolify avisa que o túnel "contorna todas as regras de firewall" do servidor ([túneis](https://coolify.io/docs/integrations/networking/cloudflare/tunnels)) |
| Disponibilidade | Depende só da VPS | Cada túnel mantém quatro conexões em dois data centers; dá para rodar réplicas do `cloudflared` ([Tunnel](https://developers.cloudflare.com/tunnel/)) |
| Preço | Incluído | "Disponível em todos os planos" ([Tunnel](https://developers.cloudflare.com/tunnel/)) |

Fatos comuns aos dois:

- A Cloudflare "recomenda fortemente" Full ou Full (strict); Full (strict) valida o certificado da origem, que pode ser de CA pública ou Origin CA ([modos SSL](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)).
- O certificado curinga gratuito cobre um nível de subdomínio (`*.lowprofile.dev`, não `*.preview.lowprofile.dev`); níveis mais fundos pedem o **Advanced Certificate Manager**, US$ 10/mês ([guia do Coolify](https://coolify.io/docs/integrations/security/cloudflare/ddos-protection), [planos](https://www.cloudflare.com/plans/network-cdn/)). Isso limita o modelo de domínio dos previews (ver 1.6): `{{pr_id}}.{{domain}}` em cima de `app.lowprofile.dev` daria dois níveis.
- A validação de DNS do Coolify aceita um endereço de proxy da Cloudflare como válido, e um `CNAME` de túnel também passa ([DNS](https://coolify.io/docs/core/networking/dns#configure-coolify-dns-validation)).
- O Coolify cria, troca e remove registros DNS na Cloudflare com um token de integração (**Zone > DNS > Edit** e **Zone > Zone > Read**), pela tela, pela API ou pelo MCP (`manage_dns`) ([DNS gerenciado](https://coolify.io/docs/integrations/security/cloudflare/dns-management)).
- Limites da borda que valem nos planos Free, Pro e Business: corpo de requisição de **100 MB** (Free e Pro) ou **200 MB** (Business) ([erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/)); tempo de leitura do proxy de **125 s**, configurável só em Enterprise ([limites de conexão](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)). O upload de vídeo de um Momento que passe pelo proxy esbarra no primeiro.

### 3.2 Cache de páginas públicas

- "A CDN da Cloudflare não faz cache de HTML nem de JSON por padrão"; o cache padrão é por extensão de arquivo (CSS, JS, imagens, fontes, MP4, WEBM etc.) ([comportamento padrão](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)).
- A Cloudflare respeita os cabeçalhos da origem: não guarda resposta com `private`, `no-store`, `no-cache`, `max-age=0` ou com `Set-Cookie`; guarda com `public` e `max-age` maior que zero. Em Free, Pro e Business o **Origin Cache Control** vem ligado e não pode ser desligado ([comportamento padrão](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/), [configurações de Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/)).
- Para pôr HTML de página pública (um Perfil público, por exemplo) no cache é preciso uma **Cache Rule** que o marque como elegível; a regra pode casar por hostname, caminho e **cookie**, o que permite pular o cache para quem está logado ([configurações de Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/)).
- Quantidade de Cache Rules: 10 (Free), 25 (Pro), 50 (Business), 300 (Enterprise) ([Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/)).
- Chave de cache personalizada por cabeçalho, cookie ou host é só Enterprise ([configurações de Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/)).
- **Smart Tiered Cache** está em todos os planos ([Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/)).

### 3.3 Cache e entrega de mídia

- Tamanho máximo de arquivo em cache: 512 MB em Free, Pro e Business; 5 GB em Enterprise ([comportamento padrão](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)).
- **Restrição contratual** que pesa para o Pilar Momentos. Os termos específicos de serviço (atualizados em 28/09/2026) dizem, sobre a CDN dos planos Free, Pro e Business: "Unless you are an Enterprise customer, Cloudflare offers specific Paid Services (e.g., the Developer Platform, Images, and Stream) that you must use in order to serve video and other large files via the CDN. Cloudflare reserves the right to disable or limit your access to or use of the CDN [...] if you use or are suspected of using the CDN without such Paid Services to serve video or a disproportionate percentage of pictures, audio files, or other large files" ([termos](https://www.cloudflare.com/service-specific-terms-application-services/)). Servir vídeo direto da VPS pelo proxy fica fora do que o plano permite.
- Os serviços que a Cloudflare aponta para isso, com preço:

| Serviço | Para quê | Preço | Fonte |
| :-- | :-- | :-- | :-- |
| **R2** | Objetos (fotos, vídeos, backups), API compatível com S3 | US$ 0,015/GB-mês; operações classe A US$ 4,50/milhão, classe B US$ 0,36/milhão; saída para a internet gratuita. Grátis por mês: 10 GB, 1 milhão de classe A, 10 milhões de classe B | [preço do R2](https://developers.cloudflare.com/r2/pricing/) |
| **Images** | Redimensionar e otimizar imagens | Grátis: 5.000 transformações únicas/mês. Pago: US$ 0,50 por 1.000 transformações únicas além disso; US$ 5 por 100 mil imagens guardadas; US$ 1 por 100 mil entregues | [preço do Images](https://developers.cloudflare.com/images/pricing/) |
| **Stream** | Vídeo (codificação e entrega) | US$ 5/mês por 1.000 minutos guardados; US$ 1 por 1.000 minutos entregues; ingestão e codificação gratuitas | [preço do Stream](https://developers.cloudflare.com/stream/pricing/) |

### 3.4 Regras de segurança: plano gratuito e o que os pagos acrescentam

Preços dos planos de domínio ([planos](https://www.cloudflare.com/plans/network-cdn/)): **Free** US$ 0; **Pro** US$ 25/mês (US$ 20/mês no anual); **Business** US$ 250/mês (US$ 200/mês no anual); **Enterprise** por contrato.

| Recurso | Free | Pro | Business | Fonte |
| :-- | :-- | :-- | :-- | :-- |
| DDoS L3 a L7, sem medição | Sim | Sim | Sim | [DDoS](https://developers.cloudflare.com/ddos-protection/) |
| Universal SSL e CDN | Sim | Sim | Sim | [planos](https://www.cloudflare.com/plans/network-cdn/) |
| WAF: regras customizadas | 5, sem regex | 20, sem regex | 100, com regex | [custom rules](https://developers.cloudflare.com/waf/custom-rules/) |
| WAF: Free Managed Ruleset | Sim | Sim | Sim | [managed rules](https://developers.cloudflare.com/waf/managed-rules/) |
| WAF: Cloudflare Managed Ruleset e OWASP Core Ruleset | Não | Sim | Sim | [managed rules](https://developers.cloudflare.com/waf/managed-rules/) |
| Rate limiting | 1 regra; campos Path e Verified Bot; janela de 10 s; bloqueio de 10 s | 2 regras; janela até 1 min; bloqueio até 1 h | 5 regras; janela até 10 min; bloqueio até 1 dia | [rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/) |
| Bots | Bot Fight Mode: não pode ser pulado por regra do WAF e "pode desafiar tráfego de API ou de app" | Super Bot Fight Mode, que aceita regras de Skip | Super Bot Fight Mode | [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/), [Super Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/super-bot-fight-mode/) |
| Cache Rules | 10 | 25 | 50 | [Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/) |
| Otimização de imagem sem perda | Não | Sim | Sim | [planos](https://www.cloudflare.com/plans/network-cdn/) |
| Upload máximo | 100 MB | 100 MB | 200 MB | [erro 413](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) |
| SLA de 100% de uptime | Não | Não | Sim | [planos](https://www.cloudflare.com/plans/network-cdn/) |
| Suporte | Comunidade | Tickets | Tickets e chat | [planos](https://www.cloudflare.com/plans/network-cdn/) |

Complementos pagos avulsos citados na página de planos: Argo Smart Routing a partir de US$ 5/mês, Load Balancing a partir de US$ 5/mês, Advanced Certificate Manager US$ 10/mês, Cache Reserve por uso ([planos](https://www.cloudflare.com/plans/network-cdn/)).

Ponto de atenção para a esteira: o **Bot Fight Mode** do plano Free não aceita exceção por regra e pode desafiar clientes automatizados ([Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/)). Se o painel do Coolify (API, MCP e webhooks do GitHub) ficar atrás do proxy da Cloudflare com ele ligado, as chamadas dos agentes e do GitHub podem ser desafiadas. Uma regra de IP Access que case antes evita o disparo, segundo a mesma página.

### 3.5 Automação da Cloudflare

- A Cloudflare publica um servidor MCP oficial, `https://mcp.cloudflare.com/mcp`, com "acesso à API inteira da Cloudflare, mais de 2.500 endpoints", autenticado por OAuth ou por API token no cabeçalho `Authorization` ([MCP da Cloudflare](https://developers.cloudflare.com/agents/model-context-protocol/mcp-servers-for-cloudflare/)).
- Para DNS, o próprio Coolify já cobre o caso pelo `manage_dns` (ver 5.3).

## 4. Limites de uma VPS única

### 4.1 O que a VPS aguenta

O plano da VPS que já existe não consta nas Notas do mapa; é **dado pendente**. Os planos à venda em 06/12/2026 ([VPS da Hostinger](https://www.hostinger.com/vps-hosting)):

| Plano | vCPU | RAM | Disco NVMe | Banda | Preço promocional (24 meses, pagos adiantado) | Renovação |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| KVM 1 | 1 | 4 GB | 50 GB | 4 TB | US$ 6,49/mês (US$ 155,76) | US$ 11,99/mês |
| KVM 2 | 2 | 8 GB | 100 GB | 8 TB | US$ 8,79/mês (US$ 210,96) | US$ 14,99/mês |
| KVM 4 | 4 | 16 GB | 200 GB | 16 TB | US$ 12,99/mês (US$ 311,76) | US$ 28,99/mês |
| KVM 8 | 8 | 32 GB | 400 GB | 32 TB | US$ 25,99/mês (US$ 623,76) | US$ 49,99/mês |

- Todo plano inclui rede de 1 Gbps, IP dedicado, backup semanal automático gratuito (restaurável pelo painel), filtragem de DDoS (Wanguard), firewall gerenciado e API pública; há data center no Brasil ([VPS da Hostinger](https://www.hostinger.com/vps-hosting)).
- O KVM 1 tem 1 vCPU, abaixo do mínimo de 2 núcleos que o Coolify pede só para si (ver 1.1). O piso que atende ao requisito do Coolify é o KVM 2.
- A página diz que dá para "começar pequeno e subir de plano", sem afirmar que o upgrade preserva os dados ([VPS da Hostinger](https://www.hostinger.com/vps-hosting)).
- Na mesma máquina rodam o Coolify, o proxy, o Next.js, a API Python, o Postgres, os builds e, se ligados, os previews. A doc do Coolify avisa que builds na mesma máquina podem deixar o servidor sem resposta (ver 1.1) e pede conferir a capacidade antes de ligar previews (ver 1.6).

### 4.2 Deploy sem queda

- **Rolling update** numa VPS única: o Coolify sobe o contêiner novo com o atual ainda rodando, espera o health check (se houver), espera o **drain time** (5 s por padrão, de 0 a 300) para o proxy passar a rotear para o novo, e só então para e remove o antigo. Se o novo ficar *unhealthy*, ele é removido e o atual continua ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)).
- Vale para Nixpacks, Railpack, Static, Dockerfile e Docker Image. **Não vale** para Docker Compose, nem quando há porta publicada no host, nome de contêiner fixo ("Consistent name" ou Custom Container Name), IP fixo (`--ip`/`--ip6`) ou em previews ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)).
- Fora dessas condições, o Coolify para o contêiner atual antes de subir o novo, e "isso causa uma interrupção enquanto o substituto inicia" ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)).
- Sem health check, um contêiner que apenas iniciou conta como pronto; a doc recomenda um check HTTP ou de comando que reflita prontidão real ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)).
- A própria doc limita a promessa: "Rolling updates não garantem zero downtime"; a aplicação precisa tratar o desligamento gracioso, e nem Compose nem Swarm garantem zero downtime sozinhos ([rolling updates](https://coolify.io/docs/applications/deployments/rolling-updates)).
- Durante a troca, as duas versões do código rodam ao mesmo tempo contra o mesmo banco. Migrações de banco precisam ser compatíveis com a versão anterior, e o rollback não as desfaz (ver 1.5).

### 4.3 Disponibilidade: o que se perde

- **Tudo cai junto.** Coolify, proxy, Next.js, API e Postgres estão na mesma máquina, e o Postgres do Coolify é um contêiner sem réplica nem failover (ver 2.1).
- **O que a Hostinger garante**: 99,9% de disponibilidade por mês; se falhar, o cliente pode pedir crédito de 5% da mensalidade daquele mês, usável só em produtos da Hostinger, em até 30 dias. Ficam fora a manutenção programada, interrupções causadas por scripts ou aplicações do cliente e causas fora do controle dela. O contrato foi revisto em 28/08/2026 e só exclui da garantia o serviço de GPU ([Hosting Agreement, seção 7](https://www.hostinger.com/legal/hosting-agreement)). Conta feita aqui: 0,1% de um mês de 30 dias são 43 minutos.
- **Backup é do cliente**: "você é o único responsável por gerenciar, manter, verificar e guardar os backups" ([Hosting Agreement, seção 4](https://www.hostinger.com/legal/hosting-agreement)). O backup semanal da Hostinger (ver 4.1) deixa até sete dias de distância entre a cópia e a falha.
- **Recuperar depois de perder a VPS** junta três peças que não se substituem: o backup da instância do Coolify (configuração, sem os dados dos bancos), os dumps do Postgres guardados fora do servidor e a `APP_KEY` da instância guardada à parte, sem a qual os dados cifrados não voltam (ver 2.2; [atualizar o Coolify](https://coolify.io/docs/core/instance-management/update)). A perda máxima de dados é o intervalo do cron de backup (ver 2.2).
- **Atualizar o Coolify** reinicia o Coolify: "o painel pode ficar indisponível por instantes" e "deploys durante a atualização vão falhar". A atualização não mexe nas aplicações, bancos e serviços gerenciados. A checagem de versão roda de hora em hora e, com as atualizações automáticas ligadas, a aplicação é diária, à meia-noite. O canal **Custom image** fixa a versão e pausa as automáticas. O backup antes de atualizar vem ligado, mas só roda se houver um backup recorrente da instância configurado ([atualizar o Coolify](https://coolify.io/docs/core/instance-management/update)). Somado ao ritmo de versões de 1.1, fixar a versão é o que impede uma atualização no meio de um deploy dos agentes.
- A doc de escala do Coolify não trata uma máquina só como defeito: "um único servidor bem dimensionado é mais fácil de operar do que um deploy em vários servidores", e manda acrescentar infraestrutura quando "carga, requisitos de disponibilidade ou gargalos medidos justificarem" ([escala](https://coolify.io/docs/core/infrastructure/scaling/overview)).

### 4.4 Saídas possíveis

| Saída | O que resolve | O que não resolve, ou exige | Custo | Fonte |
| :-- | :-- | :-- | :-- | :-- |
| Subir o plano da VPS | CPU, memória e disco | Disponibilidade: continua uma máquina | Diferença entre planos (ver 4.1) | [escala](https://coolify.io/docs/core/infrastructure/scaling/overview) |
| Build no CI, com imagem num registro | Tira o build da VPS | Vira estratégia Docker Image, que fica fora da lista de rollback por registro (ver 1.5) | Preço do CI e do registro não levantado | [GitHub Actions](https://coolify.io/docs/applications/sources/github/actions) |
| **Build server** do Coolify | Tira o build da VPS quando ele "usa CPU, memória ou disco demais" | Exige um registro de contêineres e a mesma arquitetura de CPU; não vale para Docker Compose nem Docker Image | Uma segunda VPS (ver 4.1) | [build servers](https://coolify.io/docs/core/infrastructure/servers/build-servers) |
| Mídia e páginas públicas na Cloudflare | Tira da VPS o tráfego de mídia (R2, Images, Stream) e de páginas em cache | Não substitui a origem para o que é dinâmico | Preços em 3.3 e 3.4 | ver 3.2 e 3.3 |
| Postgres fora da VPS | Tira o banco do ponto único; PITR pronto | Latência de rede até o banco; custo mensal | Preços em 2.5 | ver 2.5 |
| **Multi-server deployments** | A mesma aplicação rodando em mais de um servidor | "Não distribui tráfego sozinho"; exige registro Docker; é bloqueado se a aplicação tem armazenamento persistente; não vale para Docker Compose; previews não vão para os servidores extras; banco, sessões, filas e uploads precisam ser externos; "não cria um sistema completo de alta disponibilidade" | Segunda VPS mais o balanceador | [multi-server](https://coolify.io/docs/core/infrastructure/scaling/multi-server-deployments) |
| Balanceador externo | Distribui o tráfego e tira da rotação o servidor não saudável | "O Coolify não cria nem gerencia esse balanceador"; os health checks são configurados por quem opera | Cloudflare Load Balancing a partir de US$ 5/mês | [escala](https://coolify.io/docs/core/infrastructure/scaling/overview), [planos](https://www.cloudflare.com/plans/network-cdn/) |
| Docker Swarm | Nada de novo: está marcado como **Deprecated**, "só como arranjo legado temporário" | Não é caminho para projeto novo | Não se aplica | [escala](https://coolify.io/docs/core/infrastructure/scaling/overview) |

A doc de escala não cita Kubernetes ([escala](https://coolify.io/docs/core/infrastructure/scaling/overview)).

## 5. Automação: o que um agente faz sozinho

### 5.1 As três superfícies

| Superfície | O que é | Fonte |
| :-- | :-- | :-- |
| **API REST** | `https://<domínio-do-coolify>/api/v1`, token Bearer; health check público em `/api/health` | [API](https://coolify.io/docs/api/overview) |
| **MCP oficial** | Servidor MCP embutido no Coolify, em `/mcp`, Streamable HTTP, mesmo token da API; a doc traz o comando `claude mcp add --transport http coolify https://<domínio>/mcp --header "Authorization: Bearer ..."` | [MCP](https://coolify.io/docs/mcp/overview), [Claude Code](https://coolify.io/docs/mcp/clients/claude-code) |
| **CLI** | `coolify`, com comandos para app, banco, serviço, deploy, servidor, DNS e tokens | [CLI](https://coolify.io/docs/cli/what-is-the-coolify-cli) |

Em instância self-hosted, **API e MCP vêm desligados**: cada um tem seu interruptor em **Settings > Advanced > API and MCP**. Habilitar a API REST é só pela tela (`POST /api/v1/enable` foi removido); o MCP pode ser habilitado pela API por um token `write`/`root` do time raiz ([allowlist](https://coolify.io/docs/api/ip-allowlist), [setup do MCP](https://coolify.io/docs/mcp/setup)).

### 5.2 Permissões do token

Seis níveis: `read`, `read:sensitive`, `write`, `delete`, `deploy`, `root`. `write` não inclui `delete` desde a v4.6.0 ([permissões](https://coolify.io/docs/api/permissions)). O token pode ser limitado a projetos, ambientes ou recursos escolhidos, tem validade de 7 dias a "Never" e pode ser pausado, rolado ou revogado ([tokens](https://coolify.io/docs/core/security/credentials/api-tokens)).

Dois avisos da própria doc que pesam para agentes sem revisão humana:

- "Um limite não é uma fronteira de servidor. Um token com `write` pode fazer o deploy de um Compose com bind mounts do sistema de arquivos do host ou contêineres privilegiados. Ele tem, portanto, acesso root a todo servidor que roda um recurso dentro do seu escopo" ([permissões](https://coolify.io/docs/api/permissions#access)).
- "Conceder `write` também permite alterar variáveis de ambiente, comandos agendados, configurações do proxy e notificações. Conceder `delete` permite apagar recursos e seus dados" ([segurança do MCP](https://coolify.io/docs/mcp/security)).

Limites de taxa: 200 requisições por minuto na API geral; 30 requisições com falha por minuto por token antes de um bloqueio de 1, 5 e 15 minutos; o endpoint `/mcp` não entra nessa contagem ([rate limits](https://coolify.io/docs/api/rate-limits)).

### 5.3 O que o MCP cobre

Ferramentas documentadas, com a permissão exigida ([capacidades](https://coolify.io/docs/mcp/capabilities/overview)):

| Tarefa | Ferramenta MCP | Permissão |
| :-- | :-- | :-- |
| Criar projeto e ambiente | `manage_project` | `write` |
| Criar aplicação a partir do GitHub App, deploy key, Dockerfile ou imagem | `create_application` | `write` (+`deploy` para `instant_deploy`) |
| Criar o Postgres | `create_database` (`postgresql`) | `write` |
| Variáveis de ambiente | `manage_env`, `manage_shared_env`; `list_env_keys` nunca devolve valores | `write`; valores só com `read:sensitive` e dono admin |
| Deploy, cancelar, reiniciar | `deploy`, `cancel_deployment`, `control` | `deploy` |
| Rollback | `list_rollback_images`, `rollback_application` | `deploy`, com `confirm=true` |
| Previews | `manage_preview` | `deploy`/`write`/`delete` |
| Backup do banco | `manage_backup` (`create`, `backup_now`), `manage_s3_storage` | `write`, `deploy` |
| Restauração | `manage_database` `import`, `get_database_import` | `write` e `deploy`, com `confirm=true` |
| Logs e diagnóstico | `get_logs`, `get_deployment`, `list_unhealthy_resources`, prompts `troubleshoot_application` e `explain_failed_deploy` | `read:sensitive` |
| DNS na Cloudflare | `manage_dns`, `manage_integration_tokens` | `write`; só admin/owner para tokens |
| Proxy do servidor | `manage_proxy` | `write` e `deploy` |
| Métricas do servidor | `get_server_metrics` | `read` |

Fontes por linha: [aplicações](https://coolify.io/docs/mcp/capabilities/applications), [bancos](https://coolify.io/docs/mcp/capabilities/databases), [deploys](https://coolify.io/docs/mcp/capabilities/deployments), [ambiente e storage](https://coolify.io/docs/mcp/capabilities/environment-and-storage), [integrações](https://coolify.io/docs/mcp/capabilities/integrations), [logs](https://coolify.io/docs/mcp/capabilities/logs), [servidores](https://coolify.io/docs/mcp/capabilities/servers), [projetos](https://coolify.io/docs/mcp/capabilities/projects).

Limites do MCP: logs completos de deploy não são devolvidos, só um resumo de até 100 linhas; `get_logs` devolve até 500 linhas; segredos (chaves privadas, segredos de S3, tokens, senhas, URLs de webhook) nunca são devolvidos; a redação de logs é "melhor esforço" ([como o MCP funciona](https://coolify.io/docs/mcp/how-mcp-works), [logs](https://coolify.io/docs/mcp/capabilities/logs), [segurança](https://coolify.io/docs/mcp/security)).

Ações destrutivas exigem `confirm=true`, e a doc instrui o cliente a perguntar ao usuário antes de enviar. É um parâmetro, não um bloqueio: "um flag de confirmação não concede permissões que faltam ao token" ([segurança do MCP](https://coolify.io/docs/mcp/security#approve-changes-deliberately)). Um agente sem humano no laço pode enviar `confirm=true` sozinho; a barreira real é a permissão do token.

### 5.4 O que fica fora da API e do MCP do Coolify

- **Ligar a API REST** é só pela tela (ver 5.1): um passo humano, feito uma vez.
- **Atualizar o Coolify**: a doc descreve a tela e o script de upgrade por SSH, e não documenta atualização pela API nem pelo MCP ([atualizar o Coolify](https://coolify.io/docs/core/instance-management/update)).
- **A VPS em si** (reinício, firewall, backup, plano) é assunto da Hostinger, que inclui uma API pública em todo plano ([VPS da Hostinger](https://www.hostinger.com/vps-hosting)) e publica um servidor MCP: pacote `@hostinger/mcp`, versão hospedada em `https://mcp.hostinger.com`, token em `HOSTINGER_API_TOKEN`, Node.js 24 ou superior. O binário unificado lista 424 operações, 67 delas de VPS, atrás de três ferramentas (`search`, `execute`, `multi-execute`) ([README](https://github.com/hostinger/api-mcp-server)).
- O mesmo servidor da Hostinger traz operações de cobrança, como `billing_orders_create-purchase` e `billing_subscriptions_renew`, e de DNS ([README](https://github.com/hostinger/api-mcp-server)). Se o token da Hostinger aceita restrição de escopo não foi conferido; sem ela, um agente com esse token alcança operações de compra.
- **Cloudflare além do DNS** (Cache Rules, WAF, Tunnel): o `manage_dns` do Coolify não cobre; o caminho é o MCP da Cloudflare (ver 3.5).

## 6. Resposta, item por item

- **Coolify.** A estável é a v4.7.10; o produto saiu do beta em abril de 2026 e muda rápido (1.1). Um repo serve vários serviços de dois jeitos: uma aplicação por serviço, com Base Directory e Dockerfile, ou uma aplicação Docker Compose; o Compose perde rolling update, rollback por imagem e deploy só do que mudou (1.2). Nixpacks está em manutenção e Railpack é Beta (1.2). Variáveis têm escopo de build e de runtime, trava sem volta e gerenciadores externos (1.3). O deploy por merge sai do GitHub App, que reage ao push e não ao CI, ou de uma chamada do CI ao Deploy webhook (1.4). Rollback troca a imagem e não desfaz migração (1.5). Preview por PR existe, executa código do PR no servidor e pode herdar variáveis de produção (1.6).
- **Banco.** O Postgres do Coolify é um contêiner, sem réplica (2.1). Backup é dump por cron, com cópia em S3 ou R2, sem PITR (2.2, 2.4); a restauração é por importação, pela tela, API ou MCP (2.3). Fora da VPS: Neon, Supabase ou uma segunda VPS, com preços em 2.5.
- **Cloudflare.** Proxy com Full (strict) ou Tunnel, comparados em 3.1. HTML não entra no cache sem Cache Rule (3.2). Vídeo e mídia pesada pela CDN pedem R2, Images ou Stream nos planos Free, Pro e Business, e o proxy limita o upload a 100 MB (3.1, 3.3). O Free dá 5 regras de WAF e 1 de rate limiting; a tabela de 3.4 mostra o que Pro e Business acrescentam.
- **Limites.** Numa VPS só, tudo cai junto e a garantia da Hostinger é de 99,9% ao mês (4.3). Rolling update existe sob condições e "não garante zero downtime" (4.2). As saídas, com o que cada uma exige, estão em 4.4.
- **Automação.** API, MCP embutido e CLI cobrem o ciclo inteiro: criar projeto, aplicação e banco, variáveis, deploy, rollback, previews, backup, restauração, logs e DNS (5.1 a 5.3). API e MCP vêm desligados; um token `write` equivale a root no servidor; `confirm=true` não segura um agente (5.2, 5.3). O que fica de fora está em 5.4.

## 7. Sugestão

**Sugestão** (uma só; a decisão é do dono, no ticket que esta pesquisa desbloqueia, o #27): começar pelo desenho A de 1.2, com duas aplicações de Dockerfile (`web` e `api`), cada uma com Base Directory e Watch Paths, e o Postgres como recurso de banco separado do Coolify, com backup diário para o R2 e um teste de restauração.

Impacto: mantém rolling update, rollback por imagem e deploy só do que mudou, que o Compose perde (1.2, 4.2), e segue a recomendação da doc de separar o ciclo de vida do banco (2.1). O custo é o build rodar na VPS, o que pede ao menos o KVM 2 e atenção ao aviso de 1.1; as saídas estão em 4.4.

## 8. Requisito confirmado, hipótese e decisão pendente

**Requisitos confirmados** (Notas do mapa, #2): Coolify numa VPS da Hostinger que já existe; domínio `lowprofile.dev` na Cloudflare; monorepo com Next.js, backend Python e Postgres; agentes entregam sem revisão humana, com o CI como portão.

**Hipóteses** (a conferir com o dono; nada foi lido da infraestrutura dele):

- A VPS tem ao menos 2 vCPU (KVM 2 ou maior).
- A VPS está no data center do Brasil.
- A instância do Coolify está na linha v4.7.

**Decisões pendentes** (ficam para o ticket de conversa):

- Desenho do deploy: uma aplicação por serviço, Compose único ou imagem construída no CI (1.2).
- Gatilho: Auto deploy do GitHub App com proteção de branch, ou Deploy webhook chamado pelo CI (1.4).
- Previews por PR: ligar ou não, e com que variáveis (1.6).
- Onde mora o Postgres e qual a perda de dados aceitável (2.1 a 2.5).
- Cloudflare: proxy ou Tunnel (3.1), plano (3.4) e onde fica a mídia dos Momentos (3.3).
- Escopo e permissões do token dos agentes, e política de atualização do Coolify (4.3, 5.2).

## 9. Sem fonte

Itens sem fonte primária, ou que a fonte lida não responde:

- **Capacidade em números** (requisições por segundo, usuários simultâneos) de cada plano de VPS com esta stack: nenhuma fonte primária dá; só medindo.
- **Plano, data center e versão do Coolify** da VPS do dono: dado dele, não consultado.
- **Upgrade de plano da Hostinger**: a página não diz se preserva dados e IP.
- **Snapshots e backup diário da Hostinger** (existência, preço, retenção): não estão na página de planos.
- **Preços da Hostinger em reais**: só a página em dólar foi lida.
- **Atualização do Coolify**: a página não diz se as atualizações automáticas vêm ligadas, se o reinício do Coolify afeta aplicações, bancos e proxy em execução, nem como voltar a uma versão anterior.
- **Tempo de restauração** de um dump ou de uma instância inteira: sem número em fonte primária.
- **Operações de VPS do MCP da Hostinger** e o escopo do token: a lista de nomes não foi lida (o README é longo e a leitura parou antes).
- **Preço do GitHub Actions e do `ghcr.io`** para o build fora da VPS: não levantado.
- **Outros Postgres gerenciados** (AWS RDS, DigitalOcean, Crunchy Bridge): não levantados.
- **Percentual do SLA do plano Scale da Neon**: a página de preço cita o SLA sem o número.
