# Eventos que chegam depois: como herdam a marca do fluxo crítico

Pesquisa do ticket [Pesquisar como ligar ao fluxo crítico os eventos que chegam depois](https://github.com/stacklabs3/monitora-ai/issues/143),
do mapa [#141](https://github.com/stacklabs3/monitora-ai/issues/141). Levanta opções; **não decide**. A decisão é do
ticket de grilling [#149](https://github.com/stacklabs3/monitora-ai/issues/149).

Exemplos sintéticos, como no resto do projeto: a Ana compra às 10h00 a reserva `R-1042`; a cobrança no provedor é
`T-900`; o aviso de pagamento (webhook) chega às 10h04 em outra requisição.

## Resumo

- **Ligar ao caso e reter por 90 dias são duas coisas diferentes.** O webhook já entra na tentativa `R-1042` hoje,
  pelo modelo decidido: o código de negócio vale como campo de correlação, e um vínculo tardio vale para trás
  (itens 9 e 14 de [Definir eventos, correlação e fronteiras do domínio](https://github.com/stacklabs3/monitora-ai/issues/5)).
  O que falta é a **marca de retenção**: sem ela, o evento do webhook vence em 15 dias e o caso `R-1042` fica com um
  buraco do dia 16 ao 90.
- **A marca precisa existir na hora em que o evento é gravado.** A pesquisa de capacidade propõe índices separados
  por classe (`criticos-*` e `demais-*`), porque apagar o vencido num índice misto exige `_delete_by_query`
  ([capacidade e custo](https://github.com/stacklabs3/monitora-ai/blob/research/capacidade-e-custo/docs/research/capacidade-e-custo.md), seção 4, opção 1).
  Marcar depois de gravado significa copiar o evento de índice ou apagar por consulta.
- **O webhook do Excurfly já traz a reserva e a cobrança.** O Asaas devolve `payment.id` (`pspTxId`) e
  `payment.externalReference`, que o Excurfly preenche com o `reservationId`. Os avisos (`logger.warn`) do webhook e
  da conciliação já levam `agencyId`, `pspTxId` e, quando há, `reservationId`. A compra que dá certo continua sem log
  com esses campos (ressalva do #5).
- **As rotinas do Excurfly não abrem contexto nenhum.** Elas rodam em `setInterval` montado no `server.ts` e escrevem
  pelo logger raiz (`app.log`). Uma varredura cuida de várias cobranças de uma vez; para herdar a marca por ocorrência,
  a ocorrência tem de abrir **por item**, dentro do laço, e não em volta da varredura.
- **Quatro opções** (A a D, abaixo). A é a única que não exige estado novo no servidor; B é a única que não exige
  mudar o backend além do que já se loga; C e D cobrem o vínculo que chega fora de ordem, a um custo de servidor.
  Elas se combinam (A + B é a combinação mais barata que cobre webhook e rotina).

## 1. O que o projeto já oferece

| Peça | O que já está decidido | Fonte |
|---|---|---|
| Ocorrência | `monitora.iniciar(...)` abre e `transacao.executar(async () => { ... })` delimita o trecho cujos logs herdam o código; fora dele, o log vai sem código | [ADR 0001](../adr/0001-formato-proprio-de-envio-e-bibliotecas-leves.md), seção Biblioteca Node |
| Herança sem contexto | "Sem contexto claro, o log vai sem código: nunca recebe o da última ocorrência aberta" | #5, item 7 |
| Ocorrência em outro lugar | Continua só se a aplicação passar o código adiante; o webhook entra por um código de negócio registrado dentro dela, como `T-900` | #5, item 9 |
| Vínculo tardio | Um vínculo que chega tarde também vale para eventos anteriores | #5, item 14 |
| Corrente de códigos | Segue a partir do valor principal sem atravessar para outro valor do campo principal | #5, item 16; risco RK27 em `docs/riscos.md` |
| Campo de correlação | Declarado pelo produto num lugar só, com apelidos por aplicação | #5, item 11; `GLOSSARY.md` |
| Contrato `/v1` | Campo novo é sempre opcional e campo desconhecido é ignorado; só quebra real abre `/v2` | ADR 0001, Contrato |
| Regras do produto | Vêm de `GET /v1/regras` ao iniciar e quando mudam | ADR 0001 |
| Retenção | Conta do horário de recebimento; o vencido sai em até 24 h | [Definir privacidade, acesso e retenção](https://github.com/stacklabs3/monitora-ai/issues/8), item 20 |
| 90 e 15 dias | "A aplicação marca o fluxo e os eventos herdam a marca"; índices por classe | pesquisa de capacidade e custo, abertura e seção 4 |

O que **não** existe ainda: um campo de marca no evento, uma regra de produto que diga quais fluxos são críticos, e
qualquer forma de o servidor mudar a classe de um evento já gravado.

## 2. O que o backend do Excurfly carrega hoje

Lido no clone local só para entender a forma; nenhum dado foi lido, nada foi alterado.

| Ponto | O que se vê | Arquivo (backend do Excurfly) |
|---|---|---|
| Gateway | Asaas, uma conta por Agência; em homologação pode ser o PSP falso | `src/server.ts`, `src/modules/payment/payment-gateway.asaas.ts` |
| Cobrança | Criada com `externalReference` = `reservationId`; o Asaas devolve o `id` da cobrança, guardado como `pspTxId` | `payment-gateway.asaas.ts` (`snapshotOf`, `scopeOfPayment`) |
| Webhook | `POST /payment/webhook/:agencyId`; o evento traduzido traz `pspTxId` e `reservationId` (dica, se for UUID) | `src/modules/payment/index.ts`, `payment.reconciliation.ts` (`applyWebhookEvent`) |
| Log do webhook | Só avisos (`logger.warn`) com `agencyId`, `pspTxId` e às vezes `reservationId`; o sucesso não gera linha própria | `payment.reconciliation.ts` |
| Logger dos módulos | O módulo recebe `app.log` na montagem, e não `request.log`: a linha não leva o `reqId` da requisição | `src/app.ts` (`buildPaymentModule(..., { logger: app.log })`) |
| Rotinas | `startReconciliationWorker` com intervalo: conciliação das cobranças abertas, Pix do Acerto, taxa na saída da viagem, calendário, conferência da fila de webhooks; o log é um resumo `{ sweep }` por rodada | `src/server.ts` |
| Fila pausada | Existe rotina própria que confere a fila de webhooks pausada pelo Asaas | `payment.webhook-queue-check.ts` |
| Node | `engines.node` = `24.x` no `package.json` do backend | `backend/package.json` |

Consequências para a pergunta:

1. **O vínculo com o caso já é possível sem mudar o Excurfly**, desde que `reservationId` e `pspTxId` sejam
   declarados como campos de correlação. Os avisos do webhook já os carregam.
2. **A marca não vem de graça.** Nada no webhook ou na rotina está dentro de uma ocorrência.
3. **Como o módulo loga por `app.log`, a herança tem de vir do contexto assíncrono, e não de um logger filho.** O
   ADR 0001 já previu isso: o destino extra do `pino.multistream` lê a linha pronta, e a biblioteca consulta o
   `AsyncLocalStorage` nesse momento. O `multistream` do pino chama `stream.write(data)` de cada destino num laço
   síncrono, no mesmo contexto da chamada de log ([`lib/multistream.js`](https://github.com/pinojs/pino/blob/main/lib/multistream.js)).
4. **A diferença de Node** (`24.x` no Excurfly, Node 20 exigido pelo ADR 0001 e por [Restrições do projeto](https://github.com/stacklabs3/monitora-ai/issues/19))
   não muda nada aqui: as opções abaixo só usam `AsyncLocalStorage.run`, estável desde o Node 13.10. Fica o registro
   de que o backend que motivou o Node 20 já declara 24.

## 3. Quando os eventos "de depois" chegam

| Evento | Atraso possível | Fonte |
|---|---|---|
| `PAYMENT_CONFIRMED` (cartão, Pix) | minutos | [Asaas, webhook para cobranças](https://docs.asaas.com/docs/webhook-para-cobrancas) |
| `PAYMENT_RECEIVED` no cartão de crédito | cerca de 32 dias depois do confirmado | idem |
| Reenvio por falha do endpoint | "pelo menos uma vez"; depois de 15 falhas seguidas a fila pode ser interrompida, e os eventos ficam guardados 14 dias | [Asaas, sobre os webhooks](https://docs.asaas.com/docs/sobre-os-webhooks) |
| Estorno, contestação | não fixado na documentação lida | Asaas, webhook para cobranças (campos `refunds`, `chargeback`) |
| Ordem | não garantida; varia "conforme o meio de pagamento e o vencimento" | idem |

Como a retenção conta do **recebimento** (#8, item 20), um evento que chega no dia 32 tem seus próprios 90 dias a
partir dali, se estiver marcado. O risco não é o atraso em si: é chegar **sem marca**, ou chegar **antes** do evento
que daria a marca (ordem não garantida; filas de bibliotecas diferentes).

## 4. Opções

### A. A aplicação abre uma ocorrência crítica em cada entrada posterior

O backend envolve o tratamento do webhook e **cada item** de rotina em `transacao.executar`, com uma família marcada
como crítica. A biblioteca põe a marca em todo evento de dentro, pelo `AsyncLocalStorage`.

```ts
// esboço, não é API decidida
const avisoDePagamento = monitora.iniciar("aviso-de-pagamento", { reservationId, pspTxId }, { critico: true });
await avisoDePagamento.executar(async () => reconciliation.receiveWebhook(entrada));
```

- **Biblioteca:** um campo opcional novo no evento (a marca), herdado como o código da ocorrência; ocorrência dentro
  de ocorrência já leva os dois códigos (#5, item 8), e a marca segue a regra "qualquer uma crítica marca".
  Cabe no `/v1` (campo novo opcional). Alternativa ao destino extra: o `mixin` do pino roda a cada chamada de log e
  devolve, de forma síncrona, campos que entram na linha; poria a marca também na saída atual do Excurfly, mas exige
  mexer na opção `logger` do Fastify, e não só acrescentar um destino.
- **Servidor:** lê a marca e grava no índice da classe. Nenhum estado novo.
- **Backend:** uma linha em volta do handler do webhook; nas rotinas, a abertura vai **dentro do laço**, por cobrança.
  Abrir em volta da varredura poria a mesma ocorrência em várias reservas, e o código ligado a duas tentativas aparece
  nas duas, com aviso (#5, item 18): ruído em toda tentativa tocada pela rodada.
- **Prós:** classe decidida na gravação, como os índices por classe pedem; segue a resposta do responsável ("a
  aplicação identifica os fluxos"); a herança por contexto já foi testada sem misturar requisições (ADR 0001, Ainda
  sem prova: 3 compras simultâneas, Node 26).
- **Contras:** cobre só o que a aplicação lembrou de envolver; entrada nova (outra rotina, outro aviso) nasce sem
  marca até alguém envolver. O `AsyncLocalStorage` pode perder o contexto em APIs de callback, emissores de evento e
  pools ("In rare situations, the current store is lost", [Node 20, async_context](https://nodejs.org/docs/latest-v20.x/api/async_context.html));
  o remédio é `AsyncResource.bind` ou `util.promisify`, e a falha é silenciosa (o log sai sem marca). As linhas de
  log de requisição do Fastify que saem **antes** do handler não entram no `executar` aberto dentro dele (ordem dos
  ganchos do Fastify não verificada nesta pesquisa).

### B. O produto declara quais campos marcam, e a marca vem do valor presente no evento

O catálogo do produto diz, por exemplo, "evento com `reservationId` ou `pspTxId` preenchido é crítico". Quem aplica
pode ser a biblioteca (a regra chega por `/v1/regras`) ou o servidor, na ingestão.

- **Biblioteca (se for ela):** lê a regra de `/v1/regras` e marca antes de numerar. Sem regras recebidas, vale o
  padrão mais protegido (ADR 0001): aqui, "mais protegido" teria de ser definido (crítico guarda mais dado pessoal
  por mais tempo; não crítico pode perder o caso).
- **Servidor (se for ele):** confere a presença do campo na ingestão; sem estado entre eventos.
- **Backend:** nada além de o log levar o campo. Os avisos do webhook e da conciliação já levam; a compra que dá
  certo, a linha de sucesso do webhook e as linhas por item das rotinas não existem e teriam de ser escritas (o
  "mínimo a registrar numa compra" do #5).
- **Prós:** pega o webhook de amanhã sem ninguém lembrar de envolver; funciona igual em Node e Java; a regra fica
  em configuração, como o #8 item 26 pede ("nenhuma regra do Excurfly fica no código").
- **Contras:** evento do mesmo fluxo **sem** o campo (o erro genérico do handler, a linha de requisição, a linha
  com só `agencyId`) fica não crítico; a marca vira função do campo e não do fluxo, o que se afasta da resposta do
  responsável e pode marcar demais (toda leitura de reserva no painel do organizador também traz `reservationId`).

### C. O servidor herda a marca pelo vínculo, na ingestão

O servidor guarda, por produto e ambiente, os valores de campo de correlação que apareceram em eventos críticos nos
últimos 90 dias. Evento novo com um desses valores (`T-900`, `R-1042`) nasce crítico.

- **Biblioteca:** nada além da A para o evento de origem.
- **Servidor:** uma tabela de valores críticos consultada a cada evento (estado novo no caminho de ingestão), com
  limpeza pela mesma retenção; a corrente não pode atravessar para outro valor do campo principal (RK27).
- **Backend:** só a ocorrência crítica na compra (A, para a origem) e os campos no log do webhook, que já existem.
- **Prós:** o webhook às 10h04 e o `PAYMENT_RECEIVED` no dia 32 herdam a marca sem o backend envolver nada; é a
  leitura mais fiel de "os eventos desses fluxos herdam a marca".
- **Contras:** se o webhook chegar **antes** do evento da compra (ordem não garantida, filas separadas), ele nasce
  não crítico e só uma reclassificação o salva, o que cai na D; a consulta por evento pesa na máquina de 2 GB
  (não medido); um valor compartilhado espalha a marca (ex.: um `agencyId` declarado como correlação marcaria tudo
  da agência), então a regra precisa de lista de campos que propagam.

### D. O servidor reclassifica na limpeza

Todo evento é gravado com a classe que tinha. Antes de apagar um evento não crítico vencido (dia 15), a limpeza
confere se ele se liga a uma tentativa com evento crítico e, se sim, o copia para o índice crítico.

- **Biblioteca:** nada.
- **Servidor:** a limpeza deixa de ser "apagar o índice do dia" e passa a consultar vínculos e copiar documentos;
  o vínculo tardio de qualquer direção dentro de 15 dias é coberto.
- **Backend:** só os campos de correlação no log.
- **Prós:** cobre ordem trocada e vínculo tardio (#5, item 14) sem estado na ingestão.
- **Contras:** é a opção mais cara de construir e de medir; a cópia no dia 15 dá ao evento 90 dias contados de quê
  (recebimento original ou cópia) precisa de regra própria para não estourar os 38 dias prometidos no #8; o
  `_delete_by_query` em carga ficou inconclusivo na prova (pesquisa de capacidade, seção 4, opção 1).

### Opção descartável: levar o código da ocorrência ao gateway

Pôr o código da ocorrência no `externalReference` do Asaas para ele voltar no webhook. O campo já é o
`reservationId` e é usado pelo Excurfly para achar a reserva (`snapshotOf` recusa cobrança sem ele); trocá-lo mexe
na integração de pagamento e mistura código técnico com dado de negócio. O #5 (item 9) já resolveu que o webhook
entra pelo código de negócio.

## 5. Comparação

| | A. Ocorrência na entrada | B. Campo declarado | C. Vínculo na ingestão | D. Reclassifica na limpeza |
|---|---|---|---|---|
| Webhook às 10h04 marcado | sim, se envolvido | sim, se o log traz o campo | sim, se a compra chegou antes | sim, até o dia 15 |
| Rotina (conciliação) marcada | sim, se aberta por item | sim, se a linha traz o campo | sim, idem | sim |
| Ordem trocada | não importa | não importa | perde | cobre |
| Estado novo no servidor | não | não | sim | sim |
| Mudança no contrato `/v1` | campo opcional | regra em `/v1/regras` (se na biblioteca) | não | não |
| Mudança no backend | envolver handler e itens | escrever linhas com o campo | só a origem | só campos |
| Fiel a "a aplicação identifica os fluxos" | sim | em parte (o produto declara campos) | sim na origem | sim na origem |

Combinações possíveis: **A + B** (A marca o que o backend envolve; B pega o que escapou com o campo); **A + C**
(A na compra; C propaga para o que chega depois). D só se a ordem trocada se mostrar frequente na medição.

## 6. Perguntas para o grilling (#149)

1. Quem decide a marca: só a aplicação (A), o catálogo do produto (B) ou o servidor pelo vínculo (C/D)?
2. Se for B, quem aplica a regra: biblioteca ou servidor? E qual é o "padrão mais protegido" antes das regras chegarem?
3. Evento do fluxo crítico sem campo de correlação (erro genérico, linha de requisição) precisa ficar 90 dias?
4. Rotinas: aceitar a exigência de abrir a ocorrência por item dentro do laço?
5. Ordem trocada (webhook antes da compra): aceitar a perda da marca ou pagar a reclassificação?

## Ressalvas

- Nada foi implementado nem medido. A herança pelo `AsyncLocalStorage` só foi provada no Node 26 (ADR 0001).
- A ordem em que o Fastify escreve a linha de requisição em relação aos ganchos e ao handler não foi verificada.
- O prazo de chegada de estorno e contestação no Asaas não foi encontrado na documentação lida.
- Os 90 dias ainda contradizem o teto de 30 dias do #8, item 19 (já apontado na pesquisa de capacidade); esta
  pesquisa não reabre isso.
- Nenhum dado pessoal ou log real do Excurfly foi lido; só nomes de campos e funções.

## Fontes

- Projeto: [ADR 0001](../adr/0001-formato-proprio-de-envio-e-bibliotecas-leves.md), [ADR 0007](../adr/0007-bibliotecas-leves-sem-servidor-local.md),
  `GLOSSARY.md` (Ocorrência, Campo de correlação, Tentativa, Campo de localização, Código de busca, Retenção),
  `docs/riscos.md` (RK23, RK27, RK28).
- Issues: [Definir eventos, correlação e fronteiras do domínio](https://github.com/stacklabs3/monitora-ai/issues/5) (itens 7, 8, 9, 11, 14, 16, 18),
  [Definir semântica de busca e campos configuráveis](https://github.com/stacklabs3/monitora-ai/issues/6),
  [Definir privacidade, acesso e retenção](https://github.com/stacklabs3/monitora-ai/issues/8) (itens 19 a 26),
  [Restrições do projeto](https://github.com/stacklabs3/monitora-ai/issues/19).
- [Pesquisa: capacidade e custo com retenção de 90 e 15 dias](https://github.com/stacklabs3/monitora-ai/blob/research/capacidade-e-custo/docs/research/capacidade-e-custo.md), seção 4.
- Backend do Excurfly, clone local conferido em 03/12/2026: `backend/src/server.ts`, `backend/src/app.ts`,
  `backend/src/modules/payment/index.ts`, `payment.reconciliation.ts`, `payment-gateway.asaas.ts`,
  `payment.webhook-queue-check.ts`, `backend/package.json`. Só nomes de campos e funções.
- [Node 20: Asynchronous context tracking](https://nodejs.org/docs/latest-v20.x/api/async_context.html): `run`, perda de contexto, `AsyncResource`, `bind`/`snapshot` experimentais no 20.
- [Pino: API](https://github.com/pinojs/pino/blob/main/docs/api.md) (`mixin`, `child`, `multistream`) e [`lib/multistream.js`](https://github.com/pinojs/pino/blob/main/lib/multistream.js) (escrita síncrona em cada destino).
- [Asaas: webhook para cobranças](https://docs.asaas.com/docs/webhook-para-cobrancas) (campos `id`, `externalReference`; `PAYMENT_CONFIRMED` e `PAYMENT_RECEIVED`; ordem não garantida).
- [Asaas: sobre os webhooks](https://docs.asaas.com/docs/sobre-os-webhooks) (pelo menos uma vez; fila interrompida após 15 falhas; 14 dias de guarda).
