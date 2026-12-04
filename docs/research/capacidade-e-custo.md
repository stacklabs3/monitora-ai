# Capacidade e custo com retenção de 90 e 15 dias

Pesquisa de 03/12/2026. Pergunta: quanto espaço e quanto custa por mês, na AWS, o Monitora AI recebendo os
logs do backend do Excurfly (Node, Fastify, pino; depois os sites Next.js) com **90 dias para eventos de
fluxos críticos** (compras, vendas, viagens, pagamentos; a aplicação marca o fluxo e os eventos herdam a
marca) e **até 15 dias para os demais**, com o backup diário fora da máquina vivendo 7 dias (item 21 de
[Definir privacidade, acesso e retenção](https://github.com/stacklabs3/monitora-ai/issues/8)). Os prazos não
se reduzem sozinhos: onde não couber, há opções com custo.

**Rótulos.** **MEDIDO**: medido na AWS ou no Excurfly real (nenhum número desta pesquisa é). **SIMULADO**:
medido na máquina simulada da prova ([prova-banco-de-logs](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md),
OpenSearch 3.9.0, 2 GB, 0,4 CPU). **ESTIMADO**: conta ou premissa nossa. Preços são de tabela, lidos em
03/12/2026 nas fontes da AWS listadas em [Fontes](#fontes); todo total de custo é **ESTIMADO**, porque aplica
o preço de tabela a um volume estimado. Nada aqui foi criado na AWS.

## Resposta curta

- **No volume provável do Excurfly, cabe com folga no Lightsail de 2 GB / 60 GB:** cerca de 21 mil
  eventos/dia, 0,4 a 1 GB de índices com as duas retenções e US$ 13 a 15 por mês (ESTIMADO). O compras/dia do
  Excurfly não está em nenhum documento: é premissa em faixas e precisa vir do responsável ou da homologação.
- **O disco só aperta perto do teto da prova (1 milhão de eventos/dia) com quase tudo crítico:** com 100%
  crítico, 35 GB de índices (ESTIMADO sobre SIMULADO) mais o repositório local do backup não cabem em 60 GB.
- **O risco novo dos 90 dias não é disco, é número de índices:** um índice por dia e por classe dá cerca de
  107 shards abertos, contra a orientação da AWS de até 25 por GiB de heap (cerca de 17 com o heap de 700 MB
  do [ADR 0002](../adr/0002-opensearch-como-banco-de-logs.md)). A prova só passou com cerca de 31. Isso não está
  medido e precisa entrar na homologação.
- **Os 90 dias contradizem decisões fechadas** do #8 (teto de 30 dias, item 19; "a máquina não cresce";
  "38 dias em todas as cópias", item 22). Ver [Contradições a registrar](#contradições-a-registrar).

## 1. Volume esperado de logs do Excurfly

### De onde saiu a estimativa do #9

O [#9](https://github.com/stacklabs3/monitora-ai/issues/9) diz "pelo código, uma compra do Excurfly gera
cerca de 50 eventos (13 KB), e as rotinas automáticas, cerca de 456 por dia". A conta não ficou registrada
em comentário nem na branch `research/prova-de-conceito` (busca por "50 eventos", "13 KB" e "rotinas
automáticas" nas branches `research/*` e em `main`, sem resultado além do próprio #9). Refiz a parte que dá
para refazer no código do backend do Excurfly (commit `89c9bee1f`, 03/12/2026):

| Item | Valor | Rótulo | Fonte |
|---|---|---|---|
| Linhas por requisição HTTP | 2 (`incoming request` e `request completed`), porque `disableRequestLogging` não está ligado | ESTIMADO pelo código | `backend/src/app.ts` (Fastify com `logger`, sem `disableRequestLogging`); [Fastify Server, `disableRequestLogging`](https://github.com/fastify/fastify/blob/main/docs/Reference/Server.md) (padrão `false`, as duas linhas saem em `info`) |
| `/health` | fora da conta: a biblioteca não envia `/health` | — | [#9](https://github.com/stacklabs3/monitora-ai/issues/9) e [prova-banco-de-logs](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md) (`/health` enviado = 0) |
| Eventos por compra | ~50 (13 KB, ~0,26 KB por evento) | ESTIMADO pelo código (#9, conta não registrada) | [#9](https://github.com/stacklabs3/monitora-ai/issues/9) |
| Rotinas automáticas, hoje | **792 por dia** com o PSP Asaas, 768 com o PSP falso | ESTIMADO pelo código | `backend/src/server.ts` e `backend/src/config/env.ts`: conciliação a cada 5 min (288), Pix do Acerto a cada 5 min (288), taxa na saída da Viagem a cada 15 min (96), e a cada 60 min o Calendário, a varredura de comprovantes, as falhas de Agência, o Registro de acesso e a fila de webhooks do Asaas (5 × 24). Cada varredura escreve uma linha (`onSweep`) |
| Rotinas no #9 | 456 = 288 + 96 + 3 × 24 | ESTIMADO | Bate com as rotinas que existiam antes do Pix do Acerto, do Registro de acesso e da fila de webhooks: o número do #9 está **defasado** |
| Rotinas de fluxo crítico | 672 de 792 (conciliação, Pix do Acerto e taxa na saída são pagamento) | ESTIMADO | idem |
| Sites Next.js | só `console.warn` e `console.error` são capturados | ESTIMADO (volume pequeno, sem número) | [prova-banco-de-logs, Site Next sintético](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md) |

**O que o código não diz:** compras por dia e o tráfego fora da compra (busca de viagens, painel do
organizador, app do passageiro, sites). Nenhum documento do Excurfly nem do Monitora AI traz compras por dia
(busca por "compras por dia", "vendas por dia", "reservas por dia" e "passageiros por mês" nos `docs/` do
Excurfly, sem resultado). O próprio #9 avisa: "O tráfego real não está no código."

### Faixas (todas ESTIMADO)

Conta: `eventos/dia = compras × 50 + compras × 50 × k + 792`, em que `k` é quantas vezes o tráfego fora da
compra pesa em relação ao da compra. Crítico: os 50 eventos de cada compra, as 672 linhas de rotina de
pagamento e 20% do tráfego fora da compra (viagens e vendas criadas pelo organizador).

| Faixa | Compras/dia | k | Eventos/dia | Fração crítica | Bytes por evento enviado |
|---|---|---|---|---|---|
| Baixo | 10 | 1 | ~1,8 mil | ~71% | 0,26 KB (Excurfly) a 0,63 KB (mistura do #9) |
| **Provável** | **100** (o exemplo do #9) | 3 | **~21 mil** | **~42%** | idem |
| Alto | 1.000 | 10 | ~551 mil | ~27% | idem |
| Teto da prova | — | — | 1 milhão (meta do #9) | 30% ou 100% | 0,63 KB |

As premissas `compras`, `k` e os 20% não têm fonte: são o primeiro item a medir. A fração crítica cai quando o
tráfego fora da compra cresce; o caso pior para o disco é **100% crítico**, e ele aparece em toda conta abaixo.
A mistura de 0,63 KB vem do #9 (0,75 × 450 B + 0,20 × 800 B + 0,05 × 2.500 B + 1 MB a cada 100 mil), conta
feita na [prova-banco-de-logs](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md#custo-mensal-estimado).

## 2. Espaço necessário

### Bytes por evento no disco do OpenSearch (SIMULADO)

A prova já usou o que costuma ser proposto para economizar: `index.codec: best_compression`, réplica zero,
um shard por índice, `corpo` como `match_only_text` e `campos` guardado sem índice
([`opensearch.rs`](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/bancada/src/bancos/opensearch.rs)).
**Não há ganho a mais de compressão a tirar daí**: esses números já são o caso comprimido.

| Medida | Disco | Eventos | Bytes por evento | Fonte |
|---|---|---|---|---|
| Histórico de 30 dias | 11.192.344.576 B | 30 milhões | **373 B** | [`disco.csv`](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/resultados-simulacao/opensearch/disco.csv) |
| Aumento na rodada de 24 h | 478.576.640 B | 1.231.198 | **388 B** | idem e relatório da rodada |
| Um dia carregado isolado | 973.910.016 B | 1 milhão | **974 B** (segmentos ainda sem junção) | idem e [`disco-valores-1`](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/resultados-simulacao/opensearch/disco-valores-1/disco-valores-1-1795327992.log) |
| Cópia cifrada (tar + cifra) | 10.817.177.616 B | ~31 milhões | 0,93 do disco | [prova-banco-de-logs, Restauração](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md) |

Uso **388 B** como provável e **974 B** como alto. O evento do Excurfly (0,26 KB enviados, ESTIMADO) é menor
que o sintético (0,63 KB), então 388 B tende a ser conservador; isso só se confirma medindo.

### Conta do disco (ESTIMADO)

`índices = eventos/dia × bytes/evento × (f × 91 + (1 − f) × 16)`. O dia a mais em cada classe é o de hoje mais
a folga de 24 h para apagar o vencido (item 20 do #8). Com índices separados por classe, apagar é apagar o
índice do dia.

| Faixa | Índices (388 B) | Índices (974 B) |
|---|---|---|
| Baixo | 0,05 GB | 0,12 GB |
| **Provável** | **0,38 GB** | **0,96 GB** |
| Alto | 7,8 GB | 19,6 GB |
| Teto, 30% crítico | 14,9 GB | 37,5 GB |
| Teto, 100% crítico | 35,3 GB | 88,6 GB |

### O resto do disco

| Item | Espaço | Rótulo | Fonte |
|---|---|---|---|
| Limite útil do disco | **85% (51 GB de 60)**: acima de 85% o OpenSearch não aloca réplicas; acima de 90% tenta mover shards; acima de 95% põe todo índice em só-leitura | regra do banco | [OpenSearch, cluster settings](https://github.com/opensearch-project/documentation-website/blob/main/_install-and-configure/configuring-opensearch/cluster-settings.md) |
| Sistema, OpenSearch com JDK, servidor e logs da máquina | 8 GB | ESTIMADO, sem fonte; medir com `df` na máquina instalada | — |
| Cadastro SQLite (pessoas, chaves, catálogo, auditoria de 6 meses, saúde do envio) | até 1 GB | ESTIMADO, sem medida; o ADR diz "nada foi medido" | [ADR 0009](../adr/0009-cadastro-em-sqlite-embutido.md) |
| Repositório `fs` do backup (opção A) | **igual aos índices**: o snapshot fica no disco local antes do `tar` cifrado | SIMULADO na ordem de 10,8 GB para 11,7 GB | [ferramentas-ir-ao-ar](https://github.com/stacklabs3/monitora-ai/blob/research/ferramentas-ir-ao-ar/docs/research/ferramentas-ir-ao-ar.md) ("o repositório `fs` ocupa disco local") |
| Reserva do servidor (503 com `Retry-After`) | dentro dos 51 GB | — | [prova-banco-de-logs, Disco cheio](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md) |

Sobram **42 GB** para índices e repositório (51 − 8 − 1). Com o repositório no mesmo disco, **21 GB de
índices**; com o repositório em outro disco, 42 GB.

**Quanto cabe nos 60 GB (ESTIMADO):**

| Fração crítica | 388 B, repositório local | 974 B, repositório local | 388 B, repositório fora | 974 B, repositório fora |
|---|---|---|---|---|
| 100% | ~595 mil eventos/dia | ~237 mil | ~1,19 milhão | ~474 mil |
| 42% | ~1,14 milhão | ~454 mil | ~2,28 milhões | ~908 mil |
| 30% | ~1,41 milhão | ~560 mil | ~2,81 milhões | ~1,12 milhão |

O Excurfly provável (21 mil/dia) usa menos de 5% disso. O alto cabe nos dois tamanhos de evento (até 39 GB de
índices + repositório, contra 42 GB), mas no limite com 974 B. O teto com 100% crítico não cabe.

### Número de índices: o limite que aparece antes do disco

- Um índice por dia ([ADR 0002](../adr/0002-opensearch-como-banco-de-logs.md);
  [#62](https://github.com/stacklabs3/monitora-ai/issues/62)) e duas classes dão **91 + 16 = 107 índices**
  abertos, cada um com 1 shard (ESTIMADO). Com 30 dias e uma classe, eram cerca de 31.
- A AWS orienta "no more than 25 shards per GiB of Java heap"
  ([OpenSearch Service, número de shards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html)).
  Com heap de 700 MB (0,68 GiB), são cerca de 17. A prova passou com cerca de 31 (SIMULADO), já acima. **107
  não foi testado.** O limite duro (`cluster.max_shards_per_node`, 1.000) está longe
  ([cluster settings](https://github.com/opensearch-project/documentation-website/blob/main/_install-and-configure/configuring-opensearch/cluster-settings.md)).
- No volume provável, cada índice crítico do dia tem cerca de 3 MB (ESTIMADO): são muitos shards minúsculos, o
  caso que a mesma página da AWS liga a "performance issues and out of memory errors".

### Backup de 7 dias (opção A do #93: `tar` cifrado por dia)

Cada dia sobe a cópia inteira, e as 7 ficam no bucket
([#93](https://github.com/stacklabs3/monitora-ai/issues/93)). Com 90 dias, cada cópia passa a carregar os 90
dias dos críticos. 7 cópias = `índices × 0,93 × 7` (ESTIMADO sobre SIMULADO):

| Faixa | 7 cópias (388 B) | 7 cópias (974 B) |
|---|---|---|
| Baixo | 0,3 GB | 0,8 GB |
| **Provável** | **2,5 GB** | **6,2 GB** |
| Alto | 51 GB | 127 GB |
| Teto, 30% crítico | 97 GB | 243 GB |
| Teto, 100% crítico | 229 GB | 575 GB |

## 3. Custo mensal

### Preços de tabela (sa-east-1, lidos em 03/12/2026)

| Item | Preço | Fonte |
|---|---|---|
| Lightsail 2 GB, 2 vCPU, 60 GB, 3 TB (1,5 TB em São Paulo) | US$ 12/mês (US$ 0,01612/h) | [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/); Price List Lightsail sa-east-1, publicação 2026-11-13 |
| Lightsail 4 GB, 2 vCPU, 80 GB, 4 TB | US$ 24/mês (US$ 0,03225/h) | idem |
| Lightsail 8 GB, 2 vCPU, 160 GB, 5 TB | US$ 44/mês (US$ 0,05913/h) | idem |
| Disco anexado do Lightsail | US$ 0,10/GB-mês, a partir de 8 GB | idem |
| Snapshot do Lightsail | US$ 0,05/GB-mês; o automático guarda os 7 mais recentes | idem; [FAQ de snapshots](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-snapshots.html) |
| Bucket do Lightsail | US$ 1 (5 GB), US$ 3 (100 GB), US$ 5 (250 GB); excedente US$ 0,023/GB-mês | idem |
| S3 Standard | US$ 0,0405/GB-mês (primeiros 50 TB); PUT US$ 0,007/1.000; GET US$ 0,0056/10.000 | Price List S3 sa-east-1, publicação 2026-11-29 |
| Rede do Lightsail | entrada e saída contam na franquia; excedente só na saída, US$ 0,15/GB; entrada nunca cobra | [Franquia de transferência](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-data-transfer-allowance.html); Price List Lightsail |
| EC2 t4g.small (2 GiB) / t4g.medium (4 GiB) / t3.small | US$ 0,0268/h / US$ 0,0536/h / US$ 0,0336/h | Price List EC2 sa-east-1, publicação 2026-12-03 |
| EBS gp3 | US$ 0,152/GB-mês; snapshot EBS US$ 0,068/GB-mês | idem |
| IPv4 público no EC2 | US$ 0,005/h (US$ 3,65/mês) | Price List VPC sa-east-1, publicação 2026-11-30 |
| Saída de rede do EC2 | US$ 0,15/GB até 10 TB | Price List AWSDataTransfer sa-east-1, publicação 2026-11-19 |

### Totais por mês (ESTIMADO, sem impostos nem câmbio)

Rede no Lightsail: ingestão (eventos × 0,63 KB × 30) mais o envio diário da cópia (cópia × 30). Provável: cerca
de 11 a 27 GB/mês; teto com 100% crítico: cerca de 1.000 GB/mês, ainda abaixo de 1,5 TB. **Excedente de rede:
US$ 0 em todas as faixas com 388 B.** Com 974 B e 100% crítico, a cópia diária sozinha passaria de 2,4 TB/mês.

| Faixa | Cabe em 2 GB / 60 GB? | Máquina | Backup: bucket / S3 / snapshot | Total com bucket |
|---|---|---|---|---|
| Baixo | sim | US$ 12 | US$ 1 / 0,01–0,03 / 0,02–0,04 | **US$ 13** |
| **Provável** | **sim** | US$ 12 | US$ 1–3 / 0,10–0,25 / 0,12–0,31 | **US$ 13 a 15** |
| Alto | sim (no limite com 974 B) | US$ 12 | US$ 3–5 / 2,05–5,15 / 2,53–6,35 | **US$ 15 a 17** |
| Teto, 30% crítico, 388 B | sim (30 GB de 42) | US$ 12 | US$ 3 / 3,93 / 4,85 | **US$ 15** |
| Teto, 100% crítico, 388 B | **não** (71 GB) | ver opções | US$ 5 / 9,28 / 11,45 | ver opções |

S3 e snapshot ficam mais baratos que o bucket nas faixas pequenas, mas: o snapshot do Lightsail é do disco
inteiro (sistema incluso), cifrado com chave da Lightsail, e não cumpre a chave fora da máquina (item 11 do #8),
como o [#93](https://github.com/stacklabs3/monitora-ai/issues/93) já registrou. No S3 Standard-IA e Glacier há
cobrança mínima de dias acima de 7 (não levantada aqui), por isso fica fora.

## 4. Impacto dos 90 dias e opções se não couber

**Sem reduzir prazo.** Os custos são ESTIMADO, para o caso que não cabe (teto, 100% crítico, 388 B: 35,3 GB de
índices + 35,3 GB de repositório local).

| Opção | O que resolve | Custo mensal | Fonte do preço e do efeito |
|---|---|---|---|
| **1. Índices separados por classe** (`criticos-AAAA.MM.DD` e `demais-AAAA.MM.DD`) | Apagar vencido continua sendo apagar índice. Num índice misto, os 15 dias exigem `_delete_by_query` diário: o documento é só "marked to be deleted" e o espaço só volta na junção | US$ 0 | [OpenSearch force merge](https://github.com/opensearch-project/documentation-website/blob/main/_api-reference/index-apis/force-merge.md); exclusão com carga ficou **inconclusiva** na prova (erro 500, 6.361 sem confirmação, SIMULADO) |
| 2. Repositório do backup num disco anexado | Tira o repositório (35 GB) do disco de dados | 48 GB × US$ 0,10 = **US$ 4,80** → total US$ 12 + 4,80 + 5 (bucket 250 GB) = **US$ 21,80** | Lightsail pricing |
| 3. Disco anexado para os dados também | Quando os índices passam de 42 GB (ex.: 974 B, 100% crítico: 88,6 GB) | ~110 GB × US$ 0,10 = US$ 11 a mais; o bucket passa de 250 GB (575 GB: US$ 12,48) | idem |
| 4. Plano de 4 GB (80 GB) | Mais heap para 107 shards e 20 GB de disco; sozinho não cabe o caso de 71 GB com repositório local | US$ 24 + backup → **US$ 29 a 34** | idem |
| 5. Plano de 8 GB (160 GB) | Cabe o caso de 71 GB inteiro no disco do plano e dá heap folgado | US$ 44 + US$ 5 → **US$ 49** | idem |
| 6. EC2 t4g.small + EBS gp3 100 GB + IPv4 + S3 | Disco sob medida | 19,56 + 15,20 + 3,65 + 9,28 = **~US$ 47,70**, mais saída de rede sem franquia | Price List EC2, VPC, S3 |
| 7. Índice semanal ou mensal só para os críticos | Corta os 91 shards críticos para 13 ou 4 | US$ 0, mas o vencido dentro do índice ainda tem de sair em 24 h (item 20 do #8): `_delete_by_query` do dia vencido, com o custo de apagar da opção 1 | force merge (acima); [#62](https://github.com/stacklabs3/monitora-ai/issues/62) fixa o índice diário: mudar isso reabre o ticket |
| 8. Menos campos guardados | Menos bytes por evento | não estimável: depende do que o Excurfly manda | — |

`best_compression` e réplica zero **já estão** nos números (seção 2) e não somam ganho.

**Outros efeitos dos 90 dias (ESTIMADO):**

- **Exclusão por pedido** (item 23 do #8): o `_delete_by_query` da pessoa passa a varrer 91 índices críticos em
  vez de 30, a operação que ficou sem medida válida na prova.
- **Restauração:** a cópia carrega 90 dias dos críticos. No teto com 100% crítico, 33 GB contra os 10,8 GB
  medidos (SIMULADO, 20 min para gerar); a meta de 4 h do #9 continua sem medida.
- **Busca de linha do tempo em 90 dias:** a mais lenta da prova foi a de 30 dias (p95 4,5 s nas 24 h, 6,1 s
  fria, SIMULADO). Com 90 dias de críticos, não medido.

### Contradições a registrar

Pela regra 18 do `AGENTS.md`, aponto por escrito, sem decidir:

1. [#8](https://github.com/stacklabs3/monitora-ai/issues/8), item 19: "30 dias foi confirmada como teto" e,
   se não couber, "a retenção baixa por produto até 14 dias" e "a máquina não cresce". O pedido atual fixa 90
   dias e proíbe reduzir.
2. #8, item 22: "um evento deixa de existir em todas as cópias em no máximo 38 dias". Com 90 dias, passa a
   **98** (90 + 1 + 7) para os críticos e 23 para os demais.
3. #8, item 21: backup "dentro de US$ 3 por mês". No provável cabe; do alto para cima, não.
4. [#19](https://github.com/stacklabs3/monitora-ai/issues/19): teto de US$ 15/mês. Cabe até o alto com 388 B;
   o caso que não cabe vai de US$ 21,80 a US$ 49.
5. O glossário define **Retenção** por produto, não por fluxo: duas retenções no mesmo produto pedem termo
   ou decisão novos no `GLOSSARY.md`. A #8 também pede validação jurídica dos prazos.

## 5. O que medir na homologação

1. **Compras por dia** do Excurfly (do responsável ou dos dados de homologação), com pico diário.
2. **Eventos por compra** no backend já com a biblioteca, ponta a ponta (confirma ou troca os 50 do #9).
3. **Tráfego fora da compra** (`k`): eventos por dia de busca de viagens, painel do organizador, app do
   passageiro e sites Next.js.
4. **Fração crítica real:** quantos eventos chegam com a marca de fluxo crítico, por fluxo.
5. **Bytes por evento** enviados (antes e depois do gzip) e **no disco** do OpenSearch, por classe, depois da
   junção dos segmentos.
6. **Rotinas por dia** na configuração de produção (Asaas ou falso, intervalos do `.env`).
7. **Memória e busca com 107 índices** abertos e heap de 700 MB (condição 1 do ADR 0002 passa a valer com 107,
   não 31).
8. **Espaço do sistema** (`df` com sistema, OpenSearch, servidor e logs instalados) e do arquivo SQLite.
9. **Tamanho do repositório `fs` e da cópia cifrada** com as duas classes, e o tempo de gerar e de restaurar.
10. **Custo de apagar:** apagar índice vencido e `_delete_by_query` de uma pessoa em 91 índices, com carga.
11. **Rede da conta:** ingestão mais o envio diário da cópia, contra 1,5 TB.

Os itens 7, 9 e 10 cabem em [Validar o banco na AWS](https://github.com/stacklabs3/monitora-ai/issues/60).

## Fontes

- [#9 Definir prova de conceito e critérios de avaliação](https://github.com/stacklabs3/monitora-ai/issues/9): 50 eventos por compra, 13 KB, 456 rotinas, mistura de bytes, 1 milhão/dia
- [#8 Definir privacidade, acesso e retenção](https://github.com/stacklabs3/monitora-ai/issues/8): itens 19 a 24
- [#19 Restrições do projeto](https://github.com/stacklabs3/monitora-ai/issues/19): US$ 15, US$ 12, backup até US$ 3, 1,5 TB
- [#21](https://github.com/stacklabs3/monitora-ai/issues/21) e [prova-banco-de-logs.md](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs.md) (commit `d5e977fd`): disco, cópia cifrada, rodada de 24 h, configuração do índice
- [`disco.csv`](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/resultados-simulacao/opensearch/disco.csv) e [`opensearch.rs`](https://github.com/stacklabs3/monitora-ai/blob/research/prova-banco-de-logs/docs/research/prova-banco-de-logs/bancada/src/bancos/opensearch.rs)
- [prova-de-conceito.md](https://github.com/stacklabs3/monitora-ai/blob/research/prova-de-conceito/docs/research/prova-de-conceito.md) (commit `4b4e72ba`): preços e limites do Lightsail de novembro
- [#89 custos da infra](https://github.com/stacklabs3/monitora-ai/issues/89), [#93](https://github.com/stacklabs3/monitora-ai/issues/93) e [ferramentas-ir-ao-ar.md](https://github.com/stacklabs3/monitora-ai/blob/research/ferramentas-ir-ao-ar/docs/research/ferramentas-ir-ao-ar.md) (commit `88547b94`): opção A de backup, repositório `fs` no disco local
- [#62](https://github.com/stacklabs3/monitora-ai/issues/62): índice diário de desenho fixo; [#60](https://github.com/stacklabs3/monitora-ai/issues/60): validação na AWS
- [ADR 0002](../adr/0002-opensearch-como-banco-de-logs.md) (heap de 700 MB, um índice por dia) e [ADR 0009](../adr/0009-cadastro-em-sqlite-embutido.md) (SQLite sem medida)
- Código do backend do Excurfly, commit `89c9bee1f` (03/12/2026): `backend/src/app.ts` (logger do Fastify), `backend/src/server.ts` (rotinas), `backend/src/config/env.ts` (intervalos padrão)
- [Fastify, Server, `disableRequestLogging`](https://github.com/fastify/fastify/blob/main/docs/Reference/Server.md)
- [OpenSearch, cluster settings](https://github.com/opensearch-project/documentation-website/blob/main/_install-and-configure/configuring-opensearch/cluster-settings.md): marcas de disco de 85%, 90% e 95%; `max_shards_per_node`
- [OpenSearch, force merge](https://github.com/opensearch-project/documentation-website/blob/main/_api-reference/index-apis/force-merge.md): documento apagado só marcado; espaço volta na junção
- [Amazon OpenSearch Service, escolher o número de shards](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/bp-sharding.html): 25 shards por GiB de heap
- [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/), consultado em 03/12/2026
- [Lightsail, franquia de transferência](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-data-transfer-allowance.html) e [snapshots](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-snapshots.html), consultados em 03/12/2026
- AWS Price List, baixada em 03/12/2026: [Lightsail sa-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonLightsail/current/sa-east-1/index.json) (publicação 2026-11-13), [S3 sa-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/sa-east-1/index.json) (2026-11-29), [EC2 sa-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/sa-east-1/index.csv) (2026-12-03), [VPC sa-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/sa-east-1/index.json) (2026-11-30), [AWSDataTransfer sa-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/sa-east-1/index.json) (2026-11-19)
