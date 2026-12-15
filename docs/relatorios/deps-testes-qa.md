# QA — dependências e testes instáveis (sobre 143073a)

Veredito: aprovado com ressalvas. Nenhum Alto. 2 Médios, 3 Baixos.

| Verificação | Resultado |
|---|---|
| tsc | ok |
| lint | 0 erros |
| npm audit --omit=dev | 0 |
| vitest (convites, avisos, resumo-diario, documentos-ciencia, auditorias-planilha) | 75/75 |

## Médios
- **M1** — janela de 2 min do reenvio de convite sem teste próprio. *Ação:* dois testes pedidos (bloqueia dentro da janela; libera após 3 min).
- **M2** — pré-leitura da ciência depende do formato da chave. *Verificado:* `avisos.ts:69` grava `${chaveBase}:${usuarioId}`, igual à pré-leitura. Resolvido.
- **Build de produção não testado** — `next build` roda no agente de correção; `migrar-producao.mjs` só roda `migrate deploy` (sem migração nova neste diff), e Prisma 7.10.1 é patch.

## Baixos
- B1 mensagem "sendo enviado agora" também cobre falha antes da reserva (até 2 min).
- B2 `limparFilaDeAvisos` limpa a fila do banco `_teste` inteiro (guard já restringe a `_teste`).
- B3 tipagem frouxa do helper — corrigida.
- Overrides com `^` (lockfile segura).

## Decisão de produto pendente
O envio diário pega os 500 avisos mais antigos por rodada; com fila acumulada, avisos novos atrasam.
