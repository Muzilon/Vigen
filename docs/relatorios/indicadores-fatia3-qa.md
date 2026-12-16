# QA — Indicadores fatia 3 (análise crítica)

Aprovado com ressalvas; nenhum Alto. vitest 626/626, tsc, lint 0 erros.

- OK: isolamento (6 FKs compostas); refactor exigirPodeCriarAcaoNaArea idêntico ao original; área validada; append-only + índices parciais; corrida/duplo clique; migração aditiva; TRUNCATE ... CASCADE barrado pelo trigger (testado à mão); aviso idempotente; orçamento do cron 15+6+≥8 s.
- Médio: selo "Ação aberta"/"RNC aberta" revelava existência de RNC confidencial a quem vê só o indicador → corrigido: só aparece se a pessoa vê a ação/RNC; senão "Decisão registrada".
- Baixo: origem na ação/RNC mostrava o código do indicador a quem não o vê (desvio da decisão A) → corrigido: mostra "Indicador".
- Baixos registrados: teste de TRUNCATE aceita FK ou trigger; descrição da RNC grava código/nome/valor do indicador; bloco sem-lançamento e convites sem orçamento próprio (pré-existente).
