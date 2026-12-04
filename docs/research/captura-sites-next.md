# Captura dos logs dos sites Next.js do Excurfly

Pesquisa do ticket [Pesquisar a captura dos logs dos sites Next.js do Excurfly](https://github.com/stacklabs3/monitora-ai/issues/146), do mapa [#141](https://github.com/stacklabs3/monitora-ai/issues/141). Levanta fatos; a decisão é do grilling [#153](https://github.com/stacklabs3/monitora-ai/issues/153).

**Pergunta:** o que os sites Next.js do Excurfly registram hoje, o que a captura do ADR 0001 (`instrumentation.ts`, só no servidor Node, `console.warn` e `console.error`) alcança, o que fica de fora e o que o deploy perde ao encerrar sem esperar a biblioteca?

**Base lida:** clone local do repositório `stacklabs3/excurfly`, branch `dev`, commit `89c9bee1f213af14cb3aad2dc37b0ea4887948b7` (03/12/2026). Links abaixo usam esse commit, abreviado como `@89c9bee1`. Nada foi alterado no clone e nenhum conteúdo de log foi copiado: só contagens e posições.

## Resumo

1. **Os sites não rodam em servidor próprio: rodam no Vercel, em funções.** São três apps Next (`passenger-web`, `organizer-web`, `excurfly-admin`), Next **16.4.6** e React 19.2.4 pelo lockfile, publicados no Vercel na região `gru1` [E1][E2][E3]. O ADR 0001 apoiou o "desvio aceito" no `start-server.ts` do `next start` (self-hosting) [M1]; esse arquivo não é o que roda no Vercel. Lá, o trabalho depois da resposta só tem vida garantida por `after()` / `waitUntil`, e até o fim da duração máxima da função [N3][V1][V2].
2. **Os sites já registram quase tudo por `console.error` e `console.warn`,** direto ou pelo `registrador` do `shared/`, que mascara e escreve no `console` [E5]. `console.log` e `console.info` diretos: **zero** nos três apps. Então a captura por `console.warn`/`console.error` pega a maior parte do que existe — **do lado do servidor**.
3. **Uma parte grande dos logs roda no navegador,** e a captura no servidor não a vê. Pelo menos 18 chamadas no `passenger-web` e 20 no `organizer-web` estão em arquivos `'use client'`, e o módulo da compra em andamento (12 chamadas) é importado por componente de cliente [E6][E7]. O `error.tsx` de cada app, que registra "a página não carregou", também roda no navegador [E8].
4. **O exemplo da foto não chega a lugar nenhum hoje.** A foto da capa da Viagem é um `<img>` em componente de cliente; na falha, `onError` só esconde a foto, sem log algum [E9]. Nem a captura do ADR 0001 nem os logs do Vercel o veriam.
5. **O Next tem dois ganchos que o ADR 0001 não usa:** `onRequestError` em `instrumentation.ts` recebe os erros de servidor de renderização, Route Handler, Server Action e Proxy, com rota e tipo [N1]; e `instrumentation-client.ts` roda no navegador antes da hidratação, onde se pode ouvir `window.error` [N2].

## 1. Como os sites rodam

| Fato | Onde |
|---|---|
| Três apps Next: `passenger-web` (porta 3030), `organizer-web` (3020), `excurfly-admin` (3040); `next build` e `next start`, `engines.node >=20` | `*/package.json`, linhas 7–13 [E1] |
| Next **16.4.6** nos três lockfiles (`next@16.4.6:`) | `passenger-web/pnpm-lock.yaml:1439`, `organizer-web/pnpm-lock.yaml:1442`, `excurfly-admin/pnpm-lock.yaml:1433` [E1] |
| O `node_modules` local do `passenger-web` ainda tem 16.3.8 (instalação defasada; o build usa o lockfile) | `passenger-web/node_modules/next/package.json` |
| Deploy no **Vercel**, funções em `gru1`; backend e Postgres na AWS | `*/vercel.json`, ADR-0057 do Excurfly e emendas [E2][E3] |
| O upload sai da raiz com `shared/` junto; nada de `output: 'standalone'` nos `next.config.ts` | `.vercelignore:1-11`, `passenger-web/next.config.ts:6-20`, `organizer-web/next.config.ts:6-17`, `excurfly-admin/next.config.ts:6-12` [E2] |
| Todos já têm `src/instrumentation.ts` com `register()`, que só exige o `CLIENT_IP_SECRET` na subida, sem filtro por `NEXT_RUNTIME` | `passenger-web/src/instrumentation.ts:7-9`, `organizer-web/src/instrumentation.ts:7-9`, `excurfly-admin/src/instrumentation.ts:9-15` [E4] |
| `passenger-web` e `organizer-web` usam `src/proxy.ts`; o `excurfly-admin` ainda usa `src/middleware.ts` (nome obsoleto desde o 16), que já manda um registro por `evento.waitUntil(...)` sem esperar | `excurfly-admin/src/middleware.ts:26-28` [E10] |
| `logging: { serverFunctions: false }` no `passenger-web`, para o `next dev` não escrever argumentos de ação (vai a senha) | `passenger-web/next.config.ts:8-10` |

**Consequência para o ADR 0001:** o `instrumentation.ts` roda "uma vez quando uma instância nova do servidor Next é iniciada" [N1]. No Vercel isso é **uma vez por instância de função**, e há várias, que nascem e somem conforme o tráfego [V2]. A fila em memória, o lote e a situação a cada 30 s do ADR 0001 vivem dentro de cada instância.

## 2. O que os sites registram hoje

Contagem de chamadas em `src/` (fora testes e e2e), no commit lido [E5][E6]:

| App | `console.error` | `console.warn` | `console.log`/`info`/`debug` | `registrador.error` | `registrador.warn` | `registrador.info` | `registrador.debug` |
|---|---|---|---|---|---|---|---|
| `passenger-web` | 90 | 19 | 0 | 34 | 12 | 0 | 0 |
| `organizer-web` | 134 | 6 | 0 | 98 | 25 | 12 | 2 |
| `excurfly-admin` | 0 | 0 | 0 | 89 | 6 | 3 | 1 |

- O `registrador` (`shared/lib/logger.ts`) mascara e-mail, CPF, celular e onze dígitos soltos e chama `console[nivel]` com `[nivel] mensagem` e um objeto de campos com `origem` obrigatória [E5: linhas 45–58, 74–89]. O nível vem de `LOG_LEVEL` no servidor e `NEXT_PUBLIC_LOG_LEVEL` no navegador, padrão `info` [E5: linhas 98–102]. **Toda chamada do `registrador` termina num `console.*`**, então a captura do `console` a alcança.
- As chamadas diretas de `console.error` trazem texto livre com identificadores no meio (Reserva, Conta, Viagem) e o erro como segundo argumento, por exemplo `passenger-web/src/pedacos/reservas/carregar.ts:264` e `passenger-web/src/app/[endereco]/[locale]/(da-agencia)/(storefront)/trips/[tripId]/book/page.tsx:128` [E6]. O ADR 0001 já aponta que "um nome solto no texto não é reconhecível pelo formato" [M1].

### Lado em que cada chamada roda

Classificação por sinal no arquivo (`'use client'` no topo = navegador; `'use server'`, `server-only`, `next/headers`, `page.tsx`, `layout.tsx` ou `route.ts` = servidor), só `console.warn`/`console.error` diretos [E6]:

| App | Navegador | Servidor | Sem sinal no arquivo |
|---|---|---|---|
| `passenger-web` | 18 | 21 | 70 |
| `organizer-web` | 20 | 78 | 42 |

"Sem sinal" depende de quem importa. Exemplos lidos:

- `passenger-web/src/pedacos/compra/compra-em-andamento.ts` (12 chamadas, incluindo os `console.warn` de 409 e 502 da compra nas linhas 962–1030) é importado por `telas/BookingFlow.tsx`, componente de cliente: **roda no navegador** [E7].
- `organizer-web/src/pedacos/viagens/telas/enviar-foto-da-capa.ts:22` registra a falha ao preparar a foto **no navegador** e chama a Server Action `enviarFotoDaCapaAction`, cujas falhas são registradas **no servidor** (`organizer-web/src/pedacos/viagens/acoes/excursions-actions.ts:1`, `'use server'`, linhas 39 e 49) [E11]. O mesmo envio deixa um log de cada lado.
- Os arquivos em `pedacos/*/servidor/` do `organizer-web` não têm a diretiva, mas o nome da pasta indica servidor; não conferi cada importação.

### O exemplo do ticket: a foto da Viagem

`passenger-web/src/pedacos/vitrine/telas/FotoDaCapa.tsx` é `'use client'` (linha 1). A foto é um `<img>` com `onError={() => setFalhou(true)}` (linha 58), e um efeito marca falha quando a imagem já veio quebrada (linhas 42–46). Com falha, o componente devolve `null` (linha 48). **Não há log.** O mesmo vale para `FundoDoDestaque.tsx:51` e `VisualizadorDasFotos.tsx:116,155` [E9]. Resposta à pergunta do ticket: a foto que não carrega **não chega ao Monitora AI nem ao log do Vercel**; fica só na tela da Ana, como foto ausente.

Se a página **inteira** quebrar no servidor (erro na renderização), o Next mostra o `error.tsx`, que é `'use client'` e faz `console.error('... a página não carregou', { digest }, erro)` **no navegador** (`passenger-web/src/app/[endereco]/[locale]/error.tsx:1,21`; `organizer-web/.../error.tsx:21`) [E8]. Nenhum dos apps tem `global-error.tsx`. No servidor, esse erro passa por `onRequestError` (seção 3).

## 3. O que a captura do ADR 0001 alcança e o que perde

| Caso | `console.warn`/`error` no servidor Node (ADR 0001) | Fonte |
|---|---|---|
| `registrador.error`/`warn` e `console.error`/`warn` em Server Component, Server Action, Route Handler | **Alcança**, se a instância continuar viva até o envio | [N1][E5] |
| `registrador.info`/`debug` (18 chamadas no total) | Perde, salvo se o site ligar `info` | [M1][E5] |
| `console.log`/`console.info` diretos | Nada a perder hoje: zero chamadas | [E6] |
| Chamadas em componente de cliente, `error.tsx`, compra em andamento | **Perde**: rodam no navegador | [N2][E7][E8] |
| Foto que não carrega (`<img onError>`) | **Perde**: nem há log | [E9] |
| Erro não tratado na renderização, Server Action, Route Handler ou Proxy | Só se o Next o escrever no `console`; o gancho documentado é `onRequestError(error, request, context)`, com `routePath`, `routeType` (`render`, `route`, `action`, `proxy`) e `digest` | [N1] |
| Proxy (`proxy.ts`) | Roda no Node por padrão no 16 | [N4] |
| `middleware.ts` do `excurfly-admin` | Nome obsoleto; o Next 16 renomeou para Proxy, que "defaults to the Node.js runtime" [N4]. Não conferi no código do Next se o arquivo com o nome antigo também roda em Node no 16.4.6 | [N4][E10] |
| Erros de `fetch` do navegador direto ao backend | Perde no site; ficam no backend, se ele os registrar | — |

### O que o deploy perde

- **O que o ADR 0001 supôs:** o `next start` encerra o processo sem esperar a biblioteca, e um deploy pode mostrar "pode ter perdido mais" [M1][M2].
- **O que roda de fato:** funções do Vercel. A documentação lida não descreve sinal de encerramento para a instância de função; descreve que o trabalho depois da resposta se estende com `waitUntil`, que "Promises passed to `waitUntil()` will have the same timeout as the function itself", e que no Next 15.1+ o caminho é `after()` [V1]. O `after` é "best-effort": roda no mesmo processo, não se repete e para na `maxDuration` ou quando o servidor para [N3]. No Fluid compute, padrão de projeto novo desde 23/04/2025, instâncias atendem várias chamadas ao mesmo tempo e são reaproveitadas [V2]. **Não verifiquei** se os projetos do Excurfly estão com Fluid ligado.
- **Daí o risco maior que o do deploy:** um timer de 30 s ou um lote que espera encher, soltos fora de `after`/`waitUntil`, não têm garantia de rodar entre uma chamada e outra; a perda pode ocorrer em **toda** chamada, não só no deploy. É hipótese a provar (RP1: falha comprovada e controle negativo), não fato observado.

## 4. O que a adaptação dos sites precisaria fazer

Opções levantadas, sem escolher (a escolha é do [#153](https://github.com/stacklabs3/monitora-ai/issues/153)):

1. **Servidor, `console`:** a biblioteca envolve `console.warn`/`console.error` no `register()` de cada `instrumentation.ts`, filtrando `process.env.NEXT_RUNTIME === 'nodejs'` [N1]. O `register()` atual já existe e teria de ganhar essa linha [E4].
2. **Servidor, erros não tratados:** exportar `onRequestError` no mesmo arquivo e mandar `routePath`, `routeType` e `digest` [N1]. O `digest` liga o erro do servidor ao `error.tsx` do navegador, que já o registra [E8].
3. **Servidor, entrega:** amarrar o envio à chamada, por `after()` em Server Component, Server Action, Route Handler e Proxy, ou `waitUntil` no Proxy [N3][N4][V1]. Isso empurra o desenho da biblioteca Node para "enviar ao fim de cada chamada" nos sites, diferente da fila com timer da API.
4. **Navegador:** `instrumentation-client.ts` roda antes da hidratação e pode ouvir `window.addEventListener('error', ...)` [N2]. Mandar do navegador ao Monitora AI exporia a chave de envio no cliente, ou exigiria uma Route Handler do próprio site que repassa ao servidor. Nenhum dos apps ouve `error`/`unhandledrejection` hoje (busca vazia em `src/`).
5. **Foto e falhas silenciosas:** os `onError` de imagem precisariam chamar o `registrador` para existir log [E9]. Isso é mudança no Excurfly, não na biblioteca.
6. **`excurfly-admin`:** renomear `middleware.ts` para `proxy.ts` (codemod `middleware-to-proxy`) tira a dúvida de runtime [N4].
7. **Ocorrência:** o `transacao.executar(...)` do ADR 0001 usa `AsyncLocalStorage`; no Fluid compute várias chamadas dividem a instância [V2], o que torna a delimitação por chamada obrigatória para não misturar códigos.

## Ainda sem prova

- Se uma mensagem escrita fora de `after`/`waitUntil` chega a sair numa função do Vercel em `gru1`; precisa de ensaio com falha comprovada e controle negativo (RP1).
- Se o Next 16.4.6 escreve no `console.error` do servidor os erros que entrega ao `onRequestError`.
- Runtime efetivo do `middleware.ts` no 16.4.6, e se Fluid compute está ligado nos três projetos.
- Versão do Node configurada nos projetos do Vercel (`engines` diz só `>=20`).

## Fontes

Excurfly, commit `89c9bee1f213af14cb3aad2dc37b0ea4887948b7` (`https://github.com/stacklabs3/excurfly/blob/89c9bee1f213af14cb3aad2dc37b0ea4887948b7/<caminho>`):

- [E1] `passenger-web/package.json`, `organizer-web/package.json`, `excurfly-admin/package.json` (linhas 7–30) e os `pnpm-lock.yaml` de cada app.
- [E2] `.vercelignore` e `*/next.config.ts` dos três apps.
- [E3] `*/vercel.json` e `docs/adr/0057-os-dois-next-no-vercel-o-backend-na-aws.md` (com as emendas de 09/11, 14/11 e 19/11/2026).
- [E4] `*/src/instrumentation.ts` dos três apps.
- [E5] `shared/lib/logger.ts`, linhas 45–102.
- [E6] Busca por `console.(log|info|warn|error|debug)(` e `registrador.(…)(` em `*/src`, fora `__tests__`, `.test.` e `e2e`.
- [E7] `passenger-web/src/pedacos/compra/compra-em-andamento.ts` (linhas 962–1041) e `passenger-web/src/pedacos/compra/telas/BookingFlow.tsx`.
- [E8] `passenger-web/src/app/[endereco]/[locale]/error.tsx` e `organizer-web/src/app/[endereco]/[locale]/error.tsx`, linhas 1 e 21.
- [E9] `passenger-web/src/pedacos/vitrine/telas/FotoDaCapa.tsx` (linhas 1, 42–58), `FundoDoDestaque.tsx:51`, `VisualizadorDasFotos.tsx:116,155`.
- [E10] `excurfly-admin/src/middleware.ts`, linhas 26–28.
- [E11] `organizer-web/src/pedacos/viagens/telas/enviar-foto-da-capa.ts:17-26` e `organizer-web/src/pedacos/viagens/acoes/excursions-actions.ts` (linhas 1, 36–49).

Monitora AI:

- [M1] [ADR 0001: formato próprio de envio e bibliotecas leves](https://github.com/stacklabs3/monitora-ai/blob/main/docs/adr/0001-formato-proprio-de-envio-e-bibliotecas-leves.md), seções *Biblioteca Node* e *Consequências*.
- [M2] [Escolher o protocolo de envio e as bibliotecas Node e Java](https://github.com/stacklabs3/monitora-ai/issues/27), apontamento sobre o Next 16.3.8; [Pesquisa: protocolo de envio](https://github.com/stacklabs3/monitora-ai/blob/research/protocolo-de-envio/docs/research/protocolo-de-envio.md) (não trata do Next).

Next.js (documentação atual, que cobre a linha 16):

- [N1] [`instrumentation.js`](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation): `register`, `onRequestError` e `NEXT_RUNTIME`.
- [N2] [`instrumentation-client.js`](https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client): execução antes da hidratação; introduzido no 15.3.
- [N3] [`after`](https://nextjs.org/docs/app/api-reference/functions/after): duração, *Durability* e suporte por plataforma.
- [N4] [`proxy.js`](https://nextjs.org/docs/app/api-reference/file-conventions/proxy): runtime Node por padrão, `waitUntil`, migração de `middleware`.

Vercel:

- [V1] [`@vercel/functions`: `waitUntil` e uso com Next.js](https://vercel.com/docs/functions/functions-api-reference/vercel-functions-package).
- [V2] [Fluid compute](https://vercel.com/docs/fluid-compute): padrão desde 23/04/2025, concorrência na instância, isolamento.
