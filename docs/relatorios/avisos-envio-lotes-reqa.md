# Re-QA — correções pós-QA do envio de avisos

Veredito: aprovado com ressalvas. Alto (429 consome tentativa) e Médios anteriores (aviso preso, catch zerando contadores) resolvidos e testados. Migração `20261219090000_aviso_reserva` segura (ADD COLUMN nulável, lock de milissegundos).

Provas: tsc limpo; lint 0 erros; vitest avisos-lotes/avisos/convites/resumo-diario 50/50.

## Novos achados
| Grav. | Achado | Decisão |
|---|---|---|
| Médio | Timeout/5xx como transitório não tem teto: reenvio sem limite e risco de duplicar se o Resend aceitou mas respondeu devagar | Idempotency-Key estável por aviso + teto de 10 transitórias por aviso |
| Médio | Throttle (2/s) dentro da requisição web: N destinatários ≈ N/2 s de espera para o usuário; throttle é por instância | Envio imediato não espera; o que excede fica para o cron |
| Baixo | Desfazer reserva não checa se a reserva ainda é sua | Comparar reservadoEm |
| Baixo | Seleção por reservadoEm sem índice | Sem impacto hoje |

Leitores de enviadoEm (convites, usuarios, demo, resumo diário) verificados: corretos. Isolamento entre empresas: sem vazamento.
