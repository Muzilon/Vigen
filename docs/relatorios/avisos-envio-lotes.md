# Envio de avisos em lotes (fila inteira)

Problema: `enviarPendentes` mandava só `take: 500` por rodada, dos mais antigos do banco inteiro. Fila acumulada atrasava avisos novos, e uma empresa grande atrasava as outras.

## O que mudou (`/home/user/vigen-novo/src/servidor/avisos.ts`)
- Sem `ids` (tarefa diária): loop de lotes (padrão 100) até esvaziar a fila ou acabar o orçamento. Padrão do orçamento: 36 s, que é 60% do `maxDuration = 60` de `/api/tarefas/avisos-diarios`. `rodarAvisosDiarios` desconta o tempo já gasto no registro dos avisos.
- Justiça entre empresas: cada lote é escolhido por `row_number() OVER (PARTITION BY empresaId ORDER BY criadoEm)` e ordenado pela posição. Isso dá um round-robin: o 1º de cada empresa, depois o 2º de cada uma, e assim por diante.
- Reserva atômica mantida: o `UPDATE ... WHERE enviadoEm IS NULL` fica igual. Duas rodadas concorrentes podem escolher os mesmos ids, mas só uma reserva cada aviso. O corpo do laço virou `processarAviso`, sem mudança de lógica.
- Um aviso que falha não é repetido na mesma rodada (lista `tentados`). Ele segue pendente, com `tentativas` já incrementado, até `MAX_TENTATIVAS`.
- Retorno agora traz `pendentes` (avisos ainda por enviar ao fim da rodada). O endpoint o devolve no JSON via `rodarAvisosDiarios`.
- Com `ids` (envio logo após o evento) o comportamento é o de antes: um lote.
- Opções injetáveis: `orcamentoMs`, `tamanhoLote`, `agora` (relógio).
- Não havia throttle do Resend no código (envio sequencial, timeout de 5 s por e-mail). Nada foi alterado nem acrescentado. Se o plano do Resend tiver limite de requisições por segundo, vale decidir um intervalo mínimo entre envios (pendência).
- Sem mudança de schema.

## Testes (`tests/avisos-lotes.db.test.ts`, 4 casos)
1. Fila de 25 com lote de 10 é esvaziada, com `pendentes = 0`.
2. Duas execuções concorrentes sobre 40 avisos enviam 40 e-mails no total, sem duplicar.
3. Empresa B (3 avisos) é atendida no primeiro lote, com a empresa A tendo 3000 pendentes.
4. Parada por orçamento (relógio injetado): `pendentes = 30 - enviados`, e a rodada seguinte termina a fila.

## Validação (banco novo `lote_teste`, porta 5433)
- `prisma migrate deploy`: ok.
- Suíte completa: 42 arquivos, 526 testes passando, sem skip.
- `tsc --noEmit`: sem erros.
- `npm run lint`: 0 erros (33 avisos que já existiam).
- `npm run build`: ok.
- Nenhum arquivo de Indicadores foi tocado. Nada foi commitado.
- Não abri a tela no navegador: a mudança é só de servidor/cron, sem UI.

## Correções pós-QA

- **Falha transitória x definitiva** (`src/servidor/email.ts`): `enviarPeloResend` lança `ErroEnvioEmail` (`transitorio`, `retryAfterMs`). Transitório = 429, 5xx, rede e timeout (lê Retry-After); definitivo = demais 4xx. Em `avisos.ts` o transitório desfaz a reserva e devolve a tentativa; o definitivo consome como antes. Disjuntor: 3 transitórias seguidas, ou Retry-After maior que o orçamento restante (ou envio por `ids`, sem orçamento), encerra a rodada; Retry-After que cabe é esperado via `dormir` injetável.
- **Throttle**: `criarThrottle` (relógio/sleep injetáveis) com `RESEND_ENVIOS_POR_SEGUNDO` (padrão 2; 0 = sem limite), aplicado dentro do transporte do Resend, portanto também ao envio imediato após evento.
- **Aviso preso**: migração aditiva `20261219090000_aviso_reserva` (`Aviso.reservadoEm`). Reserva grava `reservadoEm` (+1 tentativa); sucesso grava `enviadoEm` e limpa a reserva; reserva com mais de 5 min (`RESERVA_MAX_MS`) é livre na seleção do lote e no UPDATE atômico (sem envio duplo). `usuarios.ts` (reenvio de convite): a janela "em envio" agora também considera `reservadoEm` recente; `demo.ts` limpa `reservadoEm`. Contadores/convites que leem `enviadoEm not null` seguem iguais.
- **Catch externo**: devolve os contadores parciais (e recontagem de pendentes, se o banco responder), registrando o erro.
- **Testes** (`tests/avisos-lotes.db.test.ts`, 11 no total): 429 sem consumir tentativa + disjuntor, Retry-After maior/menor que o orçamento, definitivo consome, reserva antiga retomada uma vez (com concorrência) e recente não, reserva sem `enviadoEm` durante o envio, contadores na exceção, throttle com relógio falso.
- **Provas** (bancos novos): vitest 533/533, tsc limpo, lint 0 erros, build ok, Playwright 43/43.
