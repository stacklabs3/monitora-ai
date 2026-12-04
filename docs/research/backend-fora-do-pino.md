# O que o backend do Excurfly registra fora do pino

Pesquisa do ticket [Pesquisar o que o backend do Excurfly registra fora do pino](https://github.com/stacklabs3/monitora-ai/issues/145), do mapa [#141](https://github.com/stacklabs3/monitora-ai/issues/141). Alimenta o grilling [#153](https://github.com/stacklabs3/monitora-ai/issues/153), que decide. Esta pesquisa **não decide**.

**Base lida:** repositório `stacklabs3/excurfly`, pasta `backend/`, commit `89c9bee1f213af14cb3aad2dc37b0ea4887948b7` (branch `dev`, 03/12/2026). Versões instaladas: Fastify 5.12.1 e pino 10.3.1 (dependência indireta, pelo Fastify; o `package.json` não lista o pino). Só código foi lido: nenhum `.env`, log real ou dado pessoal.

Nas referências abaixo, `E:` é um atalho para `backend/` nesse commit (links completos em [Fontes](#fontes)).

## Resposta curta

- **O que já passa pelo pino:** as duas linhas do Fastify por requisição (`incoming request` e `request completed`, com `reqId`, método, URL, status e tempo), o erro inesperado da rota (`unhandled error`, pelo `request.log`), as falhas das rotinas periódicas e quase todos os avisos de domínio (pelo `app.log`).
- **O que fica fora do pino hoje:** exceção não tratada e promessa rejeitada sem dono (o Node escreve no stderr e encerra), a falha ao subir o servidor e o ambiente inválido (`console.error`), o erro de consulta do TypeORM (escrito direto no `process.stderr`) e os caminhos de reserva que caem no `console` quando o log da aplicação não existe ou falha.
- **O que chega ao pino, mas solto:** os avisos de domínio vão pelo `app.log`, o logger raiz, **sem `reqId`**. No exemplo do ticket, o aviso do pagamento leva Agência e reserva, a linha de fim leva rota e status, e nada liga as duas, a não ser a **ocorrência** do ADR 0001.
- **A captura do ADR 0001** (destino extra no `pino.multistream`) alcança tudo o que passa pelo pino, inclusive o `app.log`, e nada do que vai ao `console` ou ao `process.stderr`.

## O que o Fastify registra sozinho por requisição

O logger é criado em `E:src/app.ts:700-722`: nível `info` (ou `LOG_LEVEL`) em produção, `pino-pretty` em dev, um `stream` próprio nos testes, os serializadores `requestLogSerializers` e o `LogControllerWithSecretsHidden`.

| Linha | Nível | Campos | Fonte |
|---|---|---|---|
| `incoming request` | info | `reqId`, `req` (método, URL com o token escondido, host, IP, porta) | `node_modules/fastify/lib/log-controller.js:47-50`; serializador em `E:src/shared/request-log.ts:73-85` |
| `request completed` | info | `reqId`, `res.statusCode`, `responseTime` (ms) | `log-controller.js:62-68`; o `res` só leva `statusCode` (`fastify/lib/logger-pino.js:60`) |
| `request errored` | error | o mesmo, mais `err` | `log-controller.js:65-66`; só quando o socket da resposta dá erro (`fastify/lib/reply.js:1006-1012`) |
| `Route <método>:<url> not found` | info | `reqId` | `E:src/shared/request-log.ts:93-98` (a versão com o segredo da URL escondido) |
| `unhandled error` | error | `reqId`, `err` (ou só código e local do erro de consulta) | `E:src/plugins/error-handler.ts:117-122` |

- **O erro tratado não gera linha de erro.** O tratador central (`E:src/plugins/error-handler.ts:54-134`) responde `AppError` e 4xx sem registrar nada; só o que vira 500 sai como `unhandled error`. O 5xx de domínio (por exemplo, o 502 `payment_no_answer`) aparece apenas como `request completed` com `statusCode: 502`, em nível info.
- **A rota sai como URL, não como padrão.** A linha de fim não traz `routeOptions.url` (`/reservas/:id`), só a URL crua com o token escondido, e só na linha de entrada.
- **Nada corta a requisição lenta.** `app.ts` não define `handlerTimeout`, `requestTimeout` nem `connectionTimeout` (padrão `0`, sem limite, pela documentação do Fastify). A linha de fim só sai quando a resposta termina.
- **`/health` não está excluída:** nenhum `disableRequestLogging` no código. A exclusão de rotas que o ADR 0001 prevê teria de ser feita na captura ou no `LogController`.

## Cada tipo de falha

### 1. Exceção não tratada

- **Hoje chega ao pino?** Não. O código não registra `process.on('uncaughtException')` nem `'unhandledRejection'` (`E:src/server.ts:221-222` só trata `SIGINT` e `SIGTERM`). O Node escreve a pilha no stderr e encerra com código 1.
- **Dentro de uma rota:** o Fastify pega o erro lançado em handler síncrono ou `async` e o manda ao tratador de erros, que registra `unhandled error` pelo pino. Esse caso chega.
- **A captura do ADR 0001 alcança?** Só o caso dentro da rota. O que escapa da requisição (um `setTimeout`, um evento de socket, um callback) mata o processo sem passar pelo pino, e os eventos da fila da biblioteca morrem junto (ADR 0007).
- **O que a adaptação precisaria:** um `process.on('uncaughtException')` que registre `fatal` pelo logger e espere a biblioteca esvaziar a fila antes de sair, dentro do prazo de 3 s do ADR 0001. Sem isso, a queda só se vê pela numeração (o último número que não chegou) e pela situação da execução sem encerramento.

### 2. Promessa rejeitada sem dono

- **Hoje chega ao pino?** Não. No modo padrão (`throw`), o Node transforma a rejeição sem dono numa exceção não tratada: mesmo destino do item 1.
- **O código já se protege:** as gravações soltas têm `.catch` ou `try` próprio: Registro de acesso (`E:src/modules/access-record/access-record.ts:83-100`), falhas do Registro do Asaas (`E:src/modules/payment/payment-gateway.asaas.registry-failures.ts:84-96`) e rotinas periódicas (`E:src/modules/payment/payment.reconciliation-worker.ts:29-40`, que mandam o erro ao `onError` e ao `app.log.error` em `E:src/server.ts:117-189`). Não há rejeição solta conhecida: o risco é a próxima que alguém escrever.
- **A captura do ADR 0001 alcança?** Não, pelo mesmo motivo do item 1.
- **O que a adaptação precisaria:** o mesmo gancho do item 1 (com o modo `throw`, ele também recebe a rejeição, com `origin` igual a `unhandledRejection`), ou um `process.on('unhandledRejection')` próprio.

### 3. Tempo esgotado no pagamento (o exemplo do ticket)

- **Como é hoje:** toda chamada ao Asaas tem limite de 10 s (`ASAAS_DEFAULT_REQUEST_TIMEOUT_MS`, `E:src/modules/payment/payment-gateway.asaas.ts:123`), pelo `AbortController` com `Promise.race` (`:302-322`). Esgotado o limite, sai `AsaasNoAnswerError`.
- **Na compra** (`E:src/modules/payment/payment.charging.ts:365-396`): a tentativa é desfeita, a falha da Agência é gravada no banco, e sai um `warn` *"the PSP did not answer the creation of the Cobrança"* com `origem`, `agencyId`, `reservationId` e o tipo do erro (nunca a mensagem). Depois vem `PaymentNoAnswerError`, 502 (`E:src/shared/errors.ts:522-525`).
- **Hoje chega ao pino?** Sim, em duas linhas soltas:
  1. o `warn` vai pelo `app.log`, o logger raiz (`E:src/app.ts:938-939`), **sem `reqId`** e sem rota;
  2. a linha `request completed` traz `reqId`, `statusCode: 502` e `responseTime` perto de 10.000, **sem a reserva**, e em nível info.
- **Resposta ao exemplo:** com o gateway demorando 30 s, a chamada estoura aos 10 s e vira um aviso com a Agência e a reserva, mais uma linha de fim com a rota e o 502. Não some, mas as duas linhas não se ligam por campo nenhum.
- **A captura do ADR 0001 alcança?** Sim, as duas linhas. Elas só saem ligadas se a rota de compra rodar dentro de `transacao.executar(...)`: aí as duas herdam o código da ocorrência, pelo `AsyncLocalStorage`.
- **O que a adaptação precisaria:** abrir a ocorrência na rota de compra (ou num gancho `onRequest` para todas). Opcionalmente, passar o `request.log` em vez do `app.log` aos módulos, para o `reqId` ir junto.
- **Outros serviços:** a conta da Excurfly no Asaas (`E:src/modules/payment/service-fee-pix-gateway.asaas.ts:240-316`) e o WhatsApp (`E:src/modules/messenger/messenger.whatsapp-cloud.ts:49,112`) seguem o mesmo molde, com `requestTimeoutMs`.

### 4. Falha ao salvar imagem (armazenamento R2/S3)

- **Sem limite de tempo:** o cliente S3 do R2 é criado sem `requestHandler` (`E:src/modules/file-storage/file-storage.s3.ts:34-40`). O `@smithy/node-http-handler` 4.14.2 instalado usa `requestTimeout` padrão `0`, sem limite (`dist-cjs/index.js:232`). Um R2 que não responde segura a requisição, e nenhuma linha sai até a resposta terminar.
- **Hoje chega ao pino?** Depende do arquivo:

| Arquivo | O que acontece na falha | Pelo pino? |
|---|---|---|
| Marca da Agência (`E:src/modules/file-storage/brand-file.ts:156-165`) e capa da vitrine (`storefront-cover-file.ts:133-140`) | `logger.error` com Agência, id do arquivo e `err`, depois `AppError` | Sim, pelo `app.log` (`E:src/app.ts:1035`), sem `reqId` |
| Modelo de autorização (`authorization-template.ts:96-125`) | `logger.error` ou `warn`, depois o erro | Sim, sem `reqId` |
| Foto de capa (`cover-photo.ts:100`) e comprovante da Relação (`E:src/modules/passenger-list/passenger-list.proof.ts:172`) | o erro sobe ao tratador central, que responde 500 | Sim: `unhandled error` pelo `request.log`, com `reqId` |

- **A captura do ADR 0001 alcança?** Sim, nos três casos. A falta de limite de tempo é a lacuna: a captura não vê o que não terminou.
- **O que a adaptação precisaria:** um `requestHandler` com `requestTimeout` e `throwOnRequestTimeout: true` no `makeR2Client`, para o tempo esgotado virar erro registrado. Ou o `handlerTimeout` do Fastify, que devolve 503 a qualquer rota lenta.

### 5. Uso de `console` e escrita direta no stderr

Nenhum destes passa pelo pino, e a captura do ADR 0001 não alcança nenhum:

| Onde | Quando | Fonte |
|---|---|---|
| Falha ao subir o servidor | `bootstrap()` rejeita: banco, textos legais, PSP | `E:src/server.ts:227-230` |
| Ambiente inválido | variável de ambiente fora do esquema, ao carregar | `E:src/config/env.ts:807-813` |
| Erro de consulta do TypeORM | toda consulta que falha (nível `error` em produção) | `E:src/database/query-error-log.ts:103-105,112-131` e `E:src/database/connection-options.ts:512` |
| Log do PSP antes de a app existir | falha da conta da Excurfly durante a montagem | `E:src/server.ts:56-64` |
| Reserva quando o próprio log falha | falha do Registro do Asaas que não foi gravada | `E:src/modules/payment/payment-gateway.asaas.registry-failures.ts:50-66`; `payment-gateway.asaas.registry.ts:372` |
| Logger padrão quando ninguém passa um | `CONSOLE_WARNING_LOGGER` e `CONSOLE_FAILURE_LEVEL_LOGGER` | `E:src/modules/payment/payment.charging.ts:122-160`; `E:src/modules/payment/index.ts:424,460,474`. No servidor, `app.ts` passa o `app.log` (`:938-939`), e o `console` fica para os scripts e testes. |

- **O erro de consulta é o caso que pesa.** Ele sai também pelo pino, mas só quando sobe até o 500 da rota (`unhandled error`, só com o código e o local). O que é tratado no meio do caminho (consulta que falha e o código segue) existe só no stderr.
- **O que a adaptação precisaria, por item:**
  - erro de consulta: dar ao `createQueryLogger` um `write` que escreva pelo logger (o parâmetro já existe, `query-error-log.ts:101,114`);
  - falha ao subir e ambiente inválido: aceitar a perda (o processo nem chegou a ter logger) ou registrar e esvaziar antes do `process.exit(1)`;
  - montagem do PSP: criar o logger antes do PSP.

## Resumo para o grilling

| Falha | Chega ao pino hoje? | A captura do ADR 0001 alcança? | O que a adaptação precisaria |
|---|---|---|---|
| Exceção dentro da rota | Sim (`unhandled error`, com `reqId`) | Sim | Nada |
| Exceção fora da rota | Não (stderr do Node, processo cai) | Não | Gancho `uncaughtException` com `fatal` e esvaziamento em até 3 s |
| Promessa rejeitada sem dono | Não (vira exceção não tratada) | Não | O mesmo gancho, ou `unhandledRejection` |
| Tempo esgotado no Asaas | Sim, em duas linhas sem ligação | Sim | Ocorrência na rota (`transacao.executar`), ou `request.log` nos módulos |
| R2 que não responde | Não (sem limite de tempo, nada termina) | Não | `requestTimeout` no cliente S3 ou `handlerTimeout` no Fastify |
| R2 que falha | Sim (`app.log` sem `reqId`, ou `unhandled error`) | Sim | Ocorrência, como no Asaas |
| Erro de consulta do TypeORM | Não (direto no stderr); sim só se virar 500 | Não | `write` do `createQueryLogger` pelo logger |
| `console` na subida e nas reservas | Não | Não | Logger antes do PSP; a subida que falha talvez fique fora |

## Ainda sem prova

- Nenhuma linha foi gerada nem medida: tudo aqui vem da leitura do código e das documentações. A comprovação da integração pedida na rodada 3 (Q20) continua por fazer.
- O commit lido está 3 commits atrás do `origin/dev`.
- Não foi conferido se algum módulo fora de `payment` e `file-storage` chama outro serviço sem limite de tempo.

## Fontes

**Projeto**

- [ADR 0001: formato próprio de envio e bibliotecas leves](../adr/0001-formato-proprio-de-envio-e-bibliotecas-leves.md): captura pelo `pino.multistream`, ocorrência, desligamento em até 3 s.
- [ADR 0007: bibliotecas leves sem servidor local](../adr/0007-bibliotecas-leves-sem-servidor-local.md): fila só em memória, perda quando o processo cai.
- [Escolher o protocolo de envio e as bibliotecas Node e Java](https://github.com/stacklabs3/monitora-ai/issues/27) e [spec da fase 1](https://github.com/stacklabs3/monitora-ai/issues/100).

**Excurfly** (commit [`89c9bee1`](https://github.com/stacklabs3/excurfly/tree/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend))

- [`src/app.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/app.ts): logger (700-722), tratador (770), `app.log` aos módulos (938-939, 1035).
- [`src/server.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/server.ts): reserva no `console` (56-64), rotinas (117-189), sinais (221-222), falha ao subir (227-230).
- [`src/plugins/error-handler.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/plugins/error-handler.ts) (54-134).
- [`src/shared/request-log.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/shared/request-log.ts) (73-98).
- [`src/database/query-error-log.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/database/query-error-log.ts) (101-131) e [`connection-options.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/database/connection-options.ts) (512).
- [`src/config/env.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/config/env.ts) (807-813).
- [`payment-gateway.asaas.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/payment-gateway.asaas.ts) (123, 302-322), [`payment.charging.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/payment.charging.ts) (122-160, 365-396), [`payment/index.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/index.ts) (424-474), [`payment.reconciliation-worker.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/payment.reconciliation-worker.ts) (29-40), [`payment-gateway.asaas.registry-failures.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/payment-gateway.asaas.registry-failures.ts) (50-96), [`service-fee-pix-gateway.asaas.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/payment/service-fee-pix-gateway.asaas.ts) (240-316).
- [`shared/errors.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/shared/errors.ts) (522-525).
- [`file-storage.s3.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/file-storage/file-storage.s3.ts) (34-40), [`brand-file.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/file-storage/brand-file.ts) (156-165), [`cover-photo.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/file-storage/cover-photo.ts) (100), [`passenger-list.proof.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/passenger-list/passenger-list.proof.ts) (172), [`access-record.ts`](https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/backend/src/modules/access-record/access-record.ts) (83-100).

**Dependências instaladas no Excurfly** (lidas em `node_modules`)

- Fastify 5.12.1: [`lib/log-controller.js`](https://github.com/fastify/fastify/blob/v5.12.1/lib/log-controller.js) (47-68), [`lib/logger-pino.js`](https://github.com/fastify/fastify/blob/v5.12.1/lib/logger-pino.js) (60), [`lib/reply.js`](https://github.com/fastify/fastify/blob/v5.12.1/lib/reply.js) (1006-1012).
- `@smithy/node-http-handler` 4.14.2: `dist-cjs/index.js` (84-100, 232), `requestTimeout` padrão `0`.

**Documentação primária**

- [Fastify: Logging](https://github.com/fastify/fastify/blob/main/docs/Reference/Logging.md): `reqId`, serializadores `req`, `res` e `err`, `stream` e `loggerInstance`.
- [Fastify: Server](https://github.com/fastify/fastify/blob/main/docs/Reference/Server.md): `connectionTimeout`, `requestTimeout` e `handlerTimeout` com padrão `0`; `disableRequestLogging` e `logController`.
- [Fastify: Errors](https://github.com/fastify/fastify/blob/main/docs/Reference/Errors.md): o Fastify pega o erro de handler síncrono e `async` e de gancho, e recomenda deixar o processo cair na exceção não tratada.
- [Node 24: `process`](https://nodejs.org/docs/latest-v24.x/api/process.html#event-uncaughtexception): sem gancho, a pilha vai ao stderr e o processo sai com código 1; a rejeição sem dono vira exceção não tratada no modo padrão `throw` ([`unhandledRejection`](https://nodejs.org/docs/latest-v24.x/api/process.html#event-unhandledrejection)).
- [Pino: API, `pino.multistream`](https://github.com/pinojs/pino/blob/main/docs/api.md) e [Pino: help](https://github.com/pinojs/pino/blob/main/docs/help.md): vários destinos por `multistream`.
