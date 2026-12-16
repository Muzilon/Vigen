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
