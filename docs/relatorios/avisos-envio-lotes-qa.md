# QA — envio de avisos em lotes (diff sobre efcca43)

Veredito: aprovado com ressalvas — 1 Alto bloqueia produção.

Verificações: tsc 0 erros; lint 0 erros; vitest avisos-lotes/avisos/resumo-diario 21/21.

## OK
- Reserva atômica: `UPDATE ... WHERE id=? AND enviadoEm IS NULL AND descartadoEm IS NULL RETURNING id` — sem envio duplo; dois crons só desperdiçam trabalho.
- Isolamento entre empresas mantido (empresaId e checagens podeVer* preservadas).
- Orçamento 36 s vs maxDuration 60 s (`api/tarefas/avisos-diarios/route.ts:6`) fecha (~42 s no pior caso).
- Justiça round-robin provada (3 avisos vs 3000).

## Defeitos
| Grav. | Defeito | Onde |
|---|---|---|
| Alto | 429/5xx do Resend consome tentativa de todos os avisos em segundos; após 5 dias (MAX_TENTATIVAS) o aviso some da fila para sempre | `email.ts` enviarPeloResend; `avisos.ts` UPDATE com `tentativas+1` e catch de processarAviso |
| Médio | Aviso preso: reserva grava `enviadoEm` antes do envio; se a função morre ou o undo falha, nunca é reenviado | processarAviso |
| Médio | Vazão: ~2 req/s → ~70 e-mails por rodada; cron 1x/dia | ORCAMENTO_PADRAO_MS, vercel.json |
| Médio | Catch externo de enviarAvisosPendentes devolve zeros e `pendentes: 0`, escondendo a fila | enviarAvisosPendentes |
| Baixo | Lista `tentados` cresce por rodada (limitada pelo orçamento) | proximoLote |
| Baixo | Faltam testes de falha, 429 e reserva presa | tests/avisos-lotes.db.test.ts |

## Correções sugeridas
Disjuntor após falhas consecutivas; 429/5xx não contam tentativa e respeitam Retry-After; throttle entre envios; coluna de reserva separada com recuperação de reservas antigas; catch externo preserva parcial.

## Decisões do Eric
Limite do plano Resend; frequência do cron (diário vs horário).
