# QA — Indicadores fatia 2 (diff sobre 8b8c9c6)

Veredito: aprovado com ressalvas; não publicar sem tratar Médio 1 e Médio 2.

Provas: migrate deploy (24 migrações); tsc limpo; lint 0 erros; vitest 595/595 com DATABASE_URL_TESTE (sem a variável, 35 arquivos são pulados).

## OK
- Isolamento das 6 fórmulas e do fechamento (empresaId + escopo; 2 empresas x 2 unidades nos testes).
- Corrida botão x tarefa: FOR UPDATE + índice único + vigenteVisto.
- Trava de fórmula/origem/escopo no serviço e no banco.
- Migração: DROP NOT NULL é só metadado; CHECK `calculado OR registradoPorId IS NOT NULL`; triggers append-only intactos.
- Import tardio em avisos.ts sem ciclo.

## Defeitos
| Grav. | Defeito | Situação |
|---|---|---|
| Médio 1 | Fórmulas de RNC contam confidenciais/restritas, mas o indicador é visível a quem tem só Usuário em RNC (que não vê essas RNCs) → inferência por contagem pequena. Mesmo risco em Documentos/Plano. | Decisão do Eric |
| Médio 2 | Fechamento diário: 1 transação por indicador x 3 períodos mesmo já fechado; sem try/catch; sem orçamento; pode zerar o envio de e-mails | Em correção |
| Médio 3 | Painel recalcula até 8 parciais em série a cada visita, sem cache/limite | Em correção |
| Baixo | Conferir `origem <> 'MANUAL'` em produção antes do CHECK; demo fecha todas as empresas; campo travado deve ser somente leitura; aproximação de fórmulas de estado; admin puro na visibilidade; registro em 06-desenho-modulos | 2 e 3 em correção; demais registrados |
