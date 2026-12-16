# QA — Treinamentos fatia 2

Veredito: **aprovado com ressalvas**. Sem Alto. Migrate deploy em banco novo OK, tsc limpo, lint 0 erros, vitest 684/684.

Aprovados: isolamento (documentoId com FK composta, ciência só da própria empresa), permissões do painel/auditoria/CSV no serviço, migração aditiva segura no Neon, invalidação do cache (inclui publicarDocumento e darCiencia, sem regressão em Documentos), regra de reciclagem por revisão, orçamento da rotina (15+6+6 s, envio ≥ 8 s).

## Médio
- **M1** Candidatos sem destinatário (pessoa sem login no marco de 60 dias, unidade sem Gestor) abrem transação vazia todo dia e podem esgotar os 6 s antes dos que têm destinatário. Correção: pular sem transação e priorizar quem tem destinatário.

## Baixo
- B1 Gestor novo não recebe alerta de ciclo já avisado.
- B2 Pessoas além de LIMITE_VARREDURA não recebem alerta, sem registro (falta aviso no log).
- B3 Cache em memória por instância: até 30 s de defasagem.
- B4 Documento obsoleto/cancelado não invalida o painel (só TTL).
- B5 Empresa Demo também gera avisos.

## Decisões do Eric
1. Enxurrada de e-mail ao Gestor (1 por pessoa×treinamento): resumo diário agregado ou só sino.
2. Janela de vencido de 30 dias.
