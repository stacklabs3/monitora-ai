# Pesquisa: como a homologação alcança o Monitora AI no computador local

Consulta em **03/12/2026**, só a documentação e páginas de preço oficiais (lista em [Fontes](#fontes)).
Responde o ticket [Pesquisar como a homologação alcança o Monitora AI rodando no computador local](https://github.com/stacklabs3/monitora-ai/issues/144),
do [Mapa: uso real no Excurfly antes dos alertas](https://github.com/stacklabs3/monitora-ai/issues/141).
A decisão é do grilling [Definir a integração do Excurfly em homologação](https://github.com/stacklabs3/monitora-ai/issues/150):
aqui só há opções, fatos e o que falta confirmar. **Nenhuma conta foi criada, nada foi instalado e
nenhum túnel foi aberto.** O que não tem fonte primária está marcado **[confirmar]**.

Cenário: a compra de teste falha na homologação do Excurfly às 15h e o erro aparece no painel aberto
no notebook, com o Monitora AI em Docker local, sem nada na AWS.

## Resumo

- **A homologação do Excurfly roda em nuvem, não em servidor próprio:** uma máquina Lightsail de
  2 GB em `sa-east-1`, com Docker Compose, Caddy na frente e banco Lightsail gerenciado; o deploy sai
  do GitHub Actions por SSH a cada push na `dev` que muda `backend/` [E1][E2]. Ainda não há domínio:
  a API responde num nome `sslip.io` do IP fixo [E1].
- **O sentido do tráfego é da nuvem para o notebook.** O notebook não tem endereço público; a saída da
  máquina Lightsail é toda liberada pelo firewall dela [P1]. Por isso todas as opções são "túnel de
  saída" a partir do notebook (ou da máquina da homologação), nunca porta aberta no roteador de casa.
- **A biblioteca só fala HTTPS** [P2]. Ou o túnel entrega um certificado público válido (Cloudflare,
  ngrok, Tailscale), ou a homologação precisa confiar numa autoridade nossa por
  `NODE_EXTRA_CA_CERTS`, lida só na partida do processo [N1]. Desligar a verificação
  (`NODE_TLS_REJECT_UNAUTHORIZED=0`) é declarado inseguro pela própria documentação do Node [N1] e
  não aparece aqui como opção.
- **Seis caminhos** (tabela abaixo): Cloudflare Tunnel com nome fixo, Cloudflare Quick Tunnel,
  ngrok, Tailscale Funnel, Tailscale Serve (só dentro da rede privada) e túnel SSH reverso até a
  própria máquina da homologação. Os três que publicam na internet deixam **o endereço de envio
  e o painel abertos a qualquer um**; só Cloudflare (Access) e ngrok (política de tráfego) põem uma
  porta na frente sem mudar o Monitora AI. Tailscale Serve e SSH reverso não publicam nada na internet.
- **A cadência da situação da execução pesa no ngrok grátis:** `/v1/situacao` vai a cada 30 s por
  processo [P2]; isso dá 2.880 chamadas por dia, e o plano grátis do ngrok tem 20.000 requisições
  HTTP por mês [G2]: cerca de 7 dias de uma API ligada, sem contar os lotes de eventos (conta nossa).
- **Emulador de AWS não cobre a máquina planejada:** nem o LocalStack nem o Moto emulam o Lightsail
  [L3][L5]. Os dois emulam a API do S3 [L4][L5], o que só serve para ensaiar a rotina de enviar e
  apagar as cópias no bucket (o bucket do Lightsail fala a API do S3, [P5]). E o plano grátis do
  LocalStack proíbe uso comercial e exige conta desde 23/03/2026 [L1][L2]. Nada disso substitui
  [Validar o banco na AWS](https://github.com/stacklabs3/monitora-ai/issues/60).

## 1. Onde roda a homologação do Excurfly

Lido no clone local de `stacklabs3/excurfly` (branch atual, último commit de 03/12/2026), sem
alterar nada:

| Peça | O que o repositório diz | Fonte |
| --- | --- | --- |
| Máquina | Lightsail Linux 2 GB, 2 vCPU, 60 GB, IPv4, `sa-east-1`, uma por ambiente | [E1] §1 e §4.3 |
| Banco | Lightsail Managed Database PostgreSQL de US$ 15, sem modo público | [E1] §1 e §4.2 |
| HTTPS | Caddy 2 com Let's Encrypt na própria máquina, portas 80 e 443 abertas; a API não fica exposta | [E1] §4.3, [E3] |
| Endereço | ainda sem domínio: `https://<ip-com-hífens>.sslip.io` (decisão 8 do ADR-0062 do Excurfly) | [E1] §4.1 |
| Deploy | workflow "Deploy backend (homologação)": push na `dev` com mudança em `backend/`, SSH para a máquina, `publicar.sh`, depois espera `/health` | [E2] |
| Rede dos contêineres | `api` e `caddy` numa rede Docker interna; a `api` tem `mem_limit` de 1.280 MB | [E3] |
| Ambiente | `NODE_ENV=staging`, PSP falso; produção é outra máquina e outro banco | [E1] §3 |

Consequências para este ensaio:

- A homologação é **um processo Node 24 num contêiner na AWS** [E1]; quem manda o log é ela, e o
  destino é o notebook. A máquina tem toda a saída liberada [P1], então alcançar um serviço público
  na 443 não pede mudança de firewall.
- A `api` está num contêiner: um `127.0.0.1` dentro dele **não é** o `127.0.0.1` da máquina.
  Qualquer opção que ponha o Monitora AI na loopback da máquina (SSH reverso, Tailscale no host)
  precisa de mais um passo de rede no Compose do Excurfly [confirmar o passo; não testado].
- A variável `NODE_EXTRA_CA_CERTS` entraria no `.env` da homologação e exigiria reiniciar a `api`
  [N1].

## 2. Ponto de partida do Monitora AI local

- O Compose da máquina simulada liga as portas só em `127.0.0.1` (`127.0.0.1:18080`, `:19200` etc.)
  [P3]. Nada do notebook fica acessível de fora sem um túnel.
- O servidor entrega o painel e a ingestão no mesmo programa e na mesma porta ([ADR 0003](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0003-modulos-e-seams-do-servidor.md)); por isso
  **publicar o envio publica também o painel**, a não ser que o túnel filtre por caminho.
- O painel já tem entrada com senha e código do aplicativo (TOTP), trava após 5 erros e cookie
  `__Host-` ([ADR 0010](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0010-login-proprio-com-senha-e-codigo-do-aplicativo.md), citado no [Spec da fase 1](https://github.com/stacklabs3/monitora-ai/issues/100)).
  O endereço `/v1/*` só aceita a chave de envio de 32 bytes, conferida a cada lote [P4]. Isso é a
  proteção da aplicação; o túnel pode somar uma segunda porta.
- O cookie `__Host-` só é aceito pelo navegador em HTTPS; num túnel que termina o HTTPS na borda o
  navegador vê HTTPS, mas o servidor local recebe HTTP [confirmar no servidor quando existir].

## 3. As opções

### Tabela comparativa

| | A. Cloudflare Tunnel (nome fixo) | B. Cloudflare Quick Tunnel | C. ngrok | D. Tailscale Funnel | E. Tailscale Serve | F. SSH reverso até a máquina da homologação |
| --- | --- | --- | --- | --- | --- | --- |
| Custo | US$ 0 no plano Zero Trust Free [C6]; o domínio é pago à parte [confirmar preço] | US$ 0 [C1] | Free: US$ 0 com cotas; Hobbyist US$ 10/mês [G1] | US$ 0 no plano Personal [T3] | US$ 0 no plano Personal [T3] | US$ 0, nenhum serviço novo |
| Conta | Cloudflare, **com um domínio na Cloudflare** ("add a website") [C2]; configuração parcial só no Business [C4] | **nenhuma** [C1] | ngrok, com token do agente [G1][G2] | Tailscale; MagicDNS e HTTPS ligados na rede [T1] | Tailscale [T2] | nenhuma; a chave SSH da máquina [E2] |
| Endereço | fixo, no nosso domínio [C2] | **muda a cada túnel** em `trycloudflare.com` [C1] | domínio de desenvolvimento **fixo por conta**, escolhido pela ngrok [G3] | `<máquina>.<rede>.ts.net` [T1][T4]; estabilidade entre sessões não escrita [confirmar] | `<máquina>.<rede>.ts.net`, só dentro da rede [T2] | `127.0.0.1:<porta>` na máquina da homologação [S1] |
| Certificado | da Cloudflare na borda, grátis e automático (Universal SSL, até o 1º nível de subdomínio) [C5] | da Cloudflare [C1] | da ngrok; sem certificado próprio no Free [G1] | Let's Encrypt **no notebook**; o relay não decifra [T1][T4] | Let's Encrypt no notebook [T2][T4] | nenhum público: precisa de autoridade nossa e `NODE_EXTRA_CA_CERTS` [N1] |
| O que fica na internet | o nome publicado, com o que a política Access deixar passar [C7][C8] | **tudo**, para quem tiver o endereço; `--allowed-mail` só serve a navegador [C1] | o endpoint, com o que a política de tráfego deixar passar [G4] | **tudo** o que se publicar na porta; Funnel não tem autenticação própria [T1] | nada: só aparelhos da rede [T2] | nada: só a loopback da máquina [S1] |
| Nome em registro público | o subdomínio, no Certificate Transparency [confirmar] | o nome aleatório [confirmar] | o domínio de desenvolvimento [confirmar] | o nome da máquina vai para o registro CT [T4] | o nome da máquina vai para o registro CT [T4] | nada |
| Muda a máquina da homologação | não | não | não | não | **sim**: instalar Tailscale nela | **sim**: passo de rede no Compose e confiar numa autoridade nossa |
| Limites escritos | multinível de subdomínio pede certificado avançado [C2] | 200 requisições simultâneas, sem SSE, sem garantia de uptime [C1] | 1 GB de saída, 20.000 HTTP/mês, 4.000/min, 1 domínio [G2] | só portas 443, 8443 e 10000; banda limitada, sem número [T1] | regras de acesso da rede [T2] | fim do túnel quando cai o SSH [S1] |

### A. Cloudflare Tunnel com nome fixo

- **Como funciona:** o `cloudflared` no notebook abre conexões **só de saída** para a Cloudflare; não
  há porta de entrada [C3]. Publica-se uma rota `nome.dominio` → `http://localhost:<porta>` [C2].
- **Pró:** endereço fixo, certificado automático [C5], e o Cloudflare Access na frente: o painel ganha
  uma política *Allow* por e-mail, e o caminho `/v1/*` pode ter política própria [C8].
- **Contra:** exige um domínio na Cloudflare, e o Excurfly ainda não tem domínio [E1]. Para a chave de
  envio passar pelo Access sem login, há duas saídas, cada uma com custo:
  - política **Service Auth** com *service token*: a homologação manda `CF-Access-Client-Id` e
    `CF-Access-Client-Secret` em cada chamada [C7]. A biblioteca do ADR 0001 não manda cabeçalho
    extra [P2]: seria mudança na biblioteca e mais um segredo na homologação.
  - política **Bypass** em `/v1/*`: o Access deixa passar sem registro [C8], e a única porta é a
    chave de envio do Monitora AI.
- **Proteção da chave de envio:** o HTTPS termina na Cloudflare, que vê a chave em claro na borda
  [C3][C5] [confirmar o texto oficial que diz isso].

### B. Cloudflare Quick Tunnel

- Um comando, sem conta nem domínio, num `*.trycloudflare.com` que muda a cada túnel [C1].
- **Pró:** o ensaio mais rápido de montar. **Contra:** endereço novo a cada vez obriga trocar a variável
  da homologação e reiniciar a `api`; sem garantia de uptime; a página manda usar túnel com nome para
  algo estável [C1]. Sem `--allowed-mail`, **qualquer um com o endereço chega ao painel e ao envio**;
  com ele, só pessoas num navegador, o que barra a biblioteca [C1].

### C. ngrok

- Agente com token da conta; domínio de desenvolvimento fixo por conta, que não muda ao reiniciar
  [G3].
- **Pró:** endereço fixo sem domínio próprio; política de tráfego com `basic-auth`, `oauth`,
  `openid-connect`, `jwt-validation` e `restrict-ips` [G4]. `restrict-ips` com o IP fixo da máquina da
  homologação em `/v1/*` e OAuth no painel seriam duas portas sem mudar a biblioteca [G4]
  [confirmar se as ações cabem nas 15 regras e nas 3 identidades do Free, G2].
- **Contra:** as cotas do Free (20.000 requisições HTTP e 1 GB de saída por mês, [G2]) acabam em
  cerca de uma semana só com `/v1/situacao` de um processo (conta da seção Resumo). Ao acabar o
  crédito, o uso para, não cobra excedente [G1]. Página de aviso na frente do tráfego HTML de
  navegador no Free, que some com um cookie de 7 dias ou com o cabeçalho `ngrok-skip-browser-warning`;
  chamadas fora do navegador não a veem [G2]. O HTTPS termina na ngrok [G1].
- O Hobbyist (US$ 10/mês, 100.000 requisições, 5 GB) [G1] seria gasto novo: o teto de US$ 15 é da
  hospedagem e o de R$ 30 é dos alertas ([Restrições do projeto](https://github.com/stacklabs3/monitora-ai/issues/19)).

### D. Tailscale Funnel

- O notebook entra numa rede Tailscale e publica uma porta local em `https://<máquina>.<rede>.ts.net`
  [T1].
- **Pró:** o HTTPS termina **no notebook**; os relays não decifram, e o IP do notebook fica escondido
  [T1]. A chave de envio só é lida pelo Monitora AI.
- **Contra:** Funnel não tem autenticação: tudo o que estiver na porta fica aberto a qualquer um [T1];
  o painel fica protegido só pelo login próprio do ADR 0010. O nome da máquina vai para o registro
  público de certificados [T4]. A banda é limitada sem número publicado [T1]. No macOS, o app da App
  Store só compartilha portas, o que basta aqui [T1].

### E. Tailscale Serve (sem internet)

- O mesmo nome `ts.net` e o certificado Let's Encrypt, mas só para aparelhos da rede Tailscale [T2].
- **Pró:** nada exposto na internet; HTTPS de verdade sem autoridade nossa [T2][T4].
- **Contra:** a máquina da homologação do Excurfly precisaria entrar na rede Tailscale (instalar o
  cliente nela), e a `api`, num contêiner, precisaria alcançar o nome `ts.net` [confirmar o passo de
  rede]. É mudança na infra do Excurfly, fora do repositório do Monitora AI.

### F. Túnel SSH reverso até a máquina da homologação

- `ssh -R` do notebook para a máquina da homologação: por padrão a porta remota fica **só na loopback**
  da máquina; ligar em outro endereço exige `GatewayPorts` no `sshd` [S1].
- **Pró:** nenhuma conta, nenhum serviço novo, nada na internet; a chave de envio nunca sai do caminho
  cifrado do SSH.
- **Contra:** precisa da chave SSH da máquina (hoje é segredo do deploy, [E2]); a `api` está num
  contêiner e não vê a loopback do host sem mudança no Compose [E3]; o certificado não é público, então
  entra uma autoridade nossa e `NODE_EXTRA_CA_CERTS` no `.env` da homologação [N1]; o túnel cai com a
  sessão SSH [S1].

### Outras que existem e não foram lidas a fundo

Serviços como zrok, Pinggy e localhost.run fazem o mesmo papel de B e C; não foram conferidos nas
fontes primárias desta pesquisa [confirmar se o grilling quiser mais candidatos].

## 4. Proteger o painel e a chave de envio

| Risco | O que já protege | O que cada túnel soma |
| --- | --- | --- |
| Alguém de fora abre o painel | login com senha + TOTP, trava em 5 erros (ADR 0010) | A: Access *Allow*; C: `oauth`/`basic-auth`; D: nada; B: nada (ou e-mail, que barra a biblioteca); E e F: não está na internet |
| Alguém de fora manda evento falso | chave de envio conferida a cada lote [P4] | A: Service Auth (muda a biblioteca) ou Bypass; C: `restrict-ips` com o IP da homologação; D e B: nada; E e F: não está na internet |
| A chave de envio é lida no caminho | HTTPS de ponta a ponta exigido pela biblioteca [P2] | A, B e C terminam o HTTPS no provedor; D e E terminam no notebook [T1][T2]; F vai cifrada no SSH |
| Dados reais da homologação no notebook | regra do mapa: proteção de produção, prints só com dados fictícios ([#141](https://github.com/stacklabs3/monitora-ai/issues/141)) | igual em todas: o banco local passa a guardar dados reais mascarados; cópia e descarte do disco do notebook são decisão do [grilling](https://github.com/stacklabs3/monitora-ai/issues/150) |
| O endereço vaza | — | B muda sozinho; A, C e D são fixos e o nome fica em registro público de certificados [T4] |

## 5. Emulador de AWS: o que cobre e o que não prova

### O que existe

| Ferramenta | Lightsail | S3 (bucket) | Conta e licença |
| --- | --- | --- | --- |
| LocalStack for AWS | **não** está na lista de cobertura nem no plano de preços [L3][L2] | sim: 100 de 116 operações; SSE-C validado mas o objeto não é cifrado; assinatura não conferida por padrão [L4] | desde 23/03/2026 exige conta e token para rodar [L1]; Hobby grátis **só para uso não comercial** [L1][L2]; Base a US$ 39/mês (anual) ou US$ 45 (mensal) [L2] |
| Moto | **não** está na lista de serviços [L5] | sim (`s3`) [L5] | biblioteca Python de código aberto [confirmar licença] |

O Monitora AI é ferramenta interna de uma empresa para um produto pago: o Hobby do LocalStack não
serve pelos próprios termos [L1][L2].

### O que um emulador cobriria da máquina planejada

| Peça planejada | Emulador cobre? |
| --- | --- |
| Máquina Lightsail de 2 GB, IP fixo, firewall | não [L3][L5]. A máquina simulada em Docker (2 GB, sem swap, 0,4 CPU) já é o ensaio local [P3] |
| Snapshot da máquina do Lightsail | não [L3][L5] |
| Bucket do Lightsail (cópia cifrada diária, apagar as de mais de 7 dias) | **só a API de objetos**: o bucket do Lightsail aceita a API do S3 [P5], então LocalStack ou Moto poderiam ensaiar o script de enviar e apagar pela data. A cifra é nossa (`age`), não do bucket [P5] |
| Rede da homologação até o Monitora AI | não: é o túnel da seção 3 |

### O que só a AWS real prova (#60)

Nenhum emulador mede o que o [Validar o banco na AWS](https://github.com/stacklabs3/monitora-ai/issues/60)
lista: disco real do Lightsail e `fsync`, saldo de CPU (o Docker simula só o mínimo de 0,4), parada
forçada pela AWS, CPU da biblioteca, custo medido com as 7 cópias e a rede da conta. Um emulador de
S3 também não prova a compatibilidade e o desempenho do bucket do Lightsail, nem a cobrança por GB
[L4][P5]. As quatro condições do ADR 0002 (memória, restauração em 4 h, degraus, apagar com carga)
continuam só na AWS.

## 6. O que ficou em [confirmar]

- Preço de um domínio para a opção A e se o Excurfly ou a StackLabs já têm um utilizável.
- Texto oficial da Cloudflare e da ngrok sobre o provedor ver a requisição decifrada na borda.
- Se o nome `ts.net` da máquina se mantém entre sessões do Funnel.
- Se as ações de política do ngrok Free (15 regras, 3 identidades) bastam para IP + OAuth.
- O passo de rede no Compose do Excurfly para a `api` alcançar a loopback do host (F) ou o nome `ts.net` (E).
- Licença do Moto; candidatos zrok, Pinggy e localhost.run.

## Fontes

Projeto Monitora AI

- [P1] [Pesquisa: infra disponível para a stack](https://github.com/stacklabs3/monitora-ai/blob/research/infra-disponivel/docs/research/infra-disponivel.md), seção 3: firewall do Lightsail só filtra entrada, saída liberada.
- [P2] [ADR 0001: formato próprio de envio e bibliotecas leves](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0001-formato-proprio-de-envio-e-bibliotecas-leves.md): JSON com gzip por HTTPS, `/v1/situacao` a cada 30 s, biblioteca sem dependência.
- [P3] [Compose da máquina simulada](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/compose.simulacao.yml) e [compose.yml](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/compose.yml): portas só em `127.0.0.1`.
- [P4] [Spec: fase 1, primeiro erro no painel](https://github.com/stacklabs3/monitora-ai/issues/100) e [ADR 0010](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0010-login-proprio-com-senha-e-codigo-do-aplicativo.md): chave de envio de 32 bytes, TOTP, cookie `__Host-`.
- [P5] [Pesquisar as ferramentas do passo de ir ao ar](https://github.com/stacklabs3/monitora-ai/issues/93) e [ferramentas-ir-ao-ar.md](https://github.com/stacklabs3/monitora-ai/blob/research/ferramentas-ir-ao-ar/docs/research/ferramentas-ir-ao-ar.md): bucket do Lightsail com API do S3, sem expiração, cópia cifrada com `age`.
- [ADR 0002](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0002-opensearch-como-banco-de-logs.md), [ADR 0003](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0003-modulos-e-seams-do-servidor.md), [Restrições do projeto](https://github.com/stacklabs3/monitora-ai/issues/19), [Validar o banco na AWS](https://github.com/stacklabs3/monitora-ai/issues/60).

Repositório do Excurfly (clone local, só leitura, commit `89c9bee1f` de 03/12/2026)

- [E1] `docs/deploy-backend-aws.md`: Lightsail 2 GB em `sa-east-1`, banco gerenciado, Caddy, `sslip.io`, `NODE_ENV=staging`.
- [E2] `.github/workflows/deploy-backend.yml`: "Deploy backend (homologação)" por SSH a cada push na `dev`.
- [E3] `backend/deploy/compose.yml` e `backend/deploy/Caddyfile`: `caddy` nas portas 80 e 443, `api` em rede interna, `mem_limit` 1.280 MB.

Cloudflare

- [C1] [Quick Tunnels (TryCloudflare)](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/)
- [C2] [Criar um túnel pelo painel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/)
- [C3] [Cloudflare Tunnel: visão geral](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [C4] [Configurações de zona de DNS](https://developers.cloudflare.com/dns/zone-setups/)
- [C5] [Universal SSL](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/)
- [C6] [Planos SASE / Zero Trust](https://www.cloudflare.com/plans/sase-zero-trust.md): Free a US$ 0, até 50 usuários, ZTNA e conectores incluídos.
- [C7] [Service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)
- [C8] [Políticas do Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

ngrok

- [G1] [Preços](https://ngrok.com/pricing)
- [G2] [Limites do plano grátis](https://ngrok.com/docs/pricing-limits/free-plan-limits/)
- [G3] [Domínios](https://ngrok.com/docs/universal-gateway/domains/)
- [G4] [Ações da política de tráfego](https://ngrok.com/docs/traffic-policy/actions/)

Tailscale

- [T1] [Tailscale Funnel](https://tailscale.com/kb/1223/funnel)
- [T2] [Tailscale Serve](https://tailscale.com/kb/1312/serve)
- [T3] [Preços](https://tailscale.com/pricing)
- [T4] [Ativar HTTPS](https://tailscale.com/kb/1153/enabling-https)

Node e OpenSSH

- [N1] [Node 20, CLI: `NODE_EXTRA_CA_CERTS` e `NODE_TLS_REJECT_UNAUTHORIZED`](https://nodejs.org/docs/latest-v20.x/api/cli.html)
- [S1] [Manual do `ssh`, opção `-R`](https://man.openbsd.org/ssh#R)

Emuladores

- [L1] [LocalStack: mudanças de preço e pacote de 2026](https://blog.localstack.cloud/2026-upcoming-pricing-changes/)
- [L2] [LocalStack: preços](https://localstack.cloud/pricing)
- [L3] [LocalStack: cobertura de serviços](https://docs.localstack.cloud/references/coverage)
- [L4] [LocalStack: S3](https://docs.localstack.cloud/aws/services/s3/)
- [L5] [Moto: serviços implementados](https://docs.getmoto.org/en/latest/docs/services/index.html)
