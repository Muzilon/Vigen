# Auditorias internas — Fatia 2 de 3: Constatações

Repositório: `/home/user/vigen-novo` (main, **sem commit/push**; nenhum `git stash` usado).

## O que foi feito

1. **Conclusão da auditoria abre RNC por NC, na mesma transação** (`concluirAuditoria`). As constatações já eram gravadas na conclusão (fatia 1); agora, para cada NC, `abrirRncDaConstatacao` cria a RNC:
   - categoria Não conformidade, origem `AUDITORIA_INTERNA` (valor já existente, **sem migração**), gravidade inicial Média (editável depois), tipo pela norma da auditoria (14001 = Meio ambiente, 45001 = Segurança, senão Qualidade);
   - área do processo auditado e unidade dessa área; processo só com nome usa a primeira área ativa da unidade da auditoria (sem área ativa: a conclusão inteira é recusada e desfeita);
   - descrição: "Auditoria AUD-xxx · cláusula X. Questão: … Evidência: …" (cortada em 1000 caracteres, limite da RNC);
   - vínculo constatação para RNC, Historico `registrada` (RNC) e `rnc_aberta` (auditoria), aviso idempotente ao Gestor do SGI (enviado após o commit).
   - Observação e OM ficam só registradas.
2. **Refatoração mínima em `src/servidor/rnc.ts`**: o corpo de `registrarRnc` virou `criarRncNaTransacao(tx, ctx, dados, { conferirUnidade })`; `registrarRnc` continua igual (confere permissão e abre a transação). Numeração, apontamento, Historico e avisos são os mesmos.
3. **Tela Constatações** (`/auditorias/constatacoes`): lista com busca e filtros em pílula (Tipo, RNC: sem RNC / em andamento / encerrada, Unidade, Auditoria), linha expansível (questão, evidência, processo), botão "Abrir RNC" (O, OM e NC sem RNC) e link `/rnc/[id]` com o status da RNC. Reaproveita `FiltrosRnc`, `Selo`, classes da tabela expansível (novo componente `tabela-constatacoes-expansivel.tsx`, mesmo padrão da de auditorias; nenhum CSS novo). Link "Ver na tela Constatações" no detalhe da auditoria concluída.
4. **Detalhe da RNC**: em "Origem" aparece "Auditoria interna · Auditoria AUD-xxx · cláusula X"; o código vira link para a auditoria só para quem vê a auditoria (senão, só texto).
5. **Idempotência**: `abrirRncDaConstatacao` trava a linha da constatação (`FOR UPDATE`) e confere `rncId`; a conclusão trava a auditoria. Conclusão repetida ou concorrente e segundo clique em "Abrir RNC" não duplicam (o segundo recebe "Esta constatação já tem RNC").

## Definições (documentadas no código)

- **Contador do menu = constatações pendentes**: (a) sem RNC (NC, O ou OM ainda sem tratamento) e (b) NC cuja RNC, que a pessoa **vê**, ainda não terminou (não encerrada nem cancelada). O/OM com RNC saem do contador. NC cuja RNC a pessoa não vê não entra (o contador não revela status de RNC oculta). Rótulo do menu mudou de "NC sem RNC" para "pendentes". O KPI "NC sem RNC" do painel segue igual.
- **Visibilidade em duas camadas, sempre por AND**: a constatação só aparece para quem vê a auditoria (`filtroVisibilidadeAuditoria` + escopo); código, status e link da RNC só saem para quem passa em `filtroVisibilidadeRnc`. Quem não vê a RNC lê "RNC registrada (sem acesso)"; os filtros "em andamento/encerrada" e o contador só olham RNCs visíveis. Nada de RNC confidencial vaza (testado).
- **Permissão de "Abrir RNC" manual**: `podeRegistrarRnc` (função de registrar RNC + módulo RNC), ver a auditoria, e RNC Usuário na unidade da área (checado dentro de `criarRncNaTransacao`). O botão só aparece a quem tem a função e o acesso.

## Decisão que merece a atenção do Eric

- **RNC automática na conclusão não exige a função "registrar RNC" de quem conclui** (o Gestor de Auditorias pode não ter o módulo RNC). Ela nasce da decisão do Gestor da auditoria; `registradaPorId` é o Gestor, que a vê como "nomeado". A alternativa (exigir permissão de RNC e recusar a conclusão) travaria auditorias de Gestores sem o módulo RNC. Se preferir a outra regra, é uma linha (`conferirUnidade`) mais um `podeRegistrarRnc` em `concluirAuditoria`.
- Há um import circular só de funções entre `auditorias.ts` e `auditorias-constatacoes.ts` (uso em tempo de chamada, sem efeito no carregamento).
- Seed demo (`demo.ts`) não foi alterado: a auditoria demo continua "iniciada" (sem constatações). Para a demo mostrar a tela, concluir a auditoria pela interface.
- `docs/06-desenho-modulos.md` não existe neste repositório (como na fatia 1); este relatório substitui o registro.

## Arquivos

Novos: `src/servidor/auditorias-rnc.ts`, `src/servidor/auditorias-constatacoes.ts`, `src/app/componentes/tabela-constatacoes-expansivel.tsx`, `tests/auditorias-constatacoes.db.test.ts`.
Alterados: `src/servidor/rnc.ts`, `src/servidor/auditorias.ts`, `src/servidor/navegacao.ts` (rótulo do contador), `src/app/(logado)/auditorias/constatacoes/page.tsx`, `.../auditorias/acoes.ts` (ação `abrirRnc`), `.../auditorias/[id]/page.tsx`, `src/app/(logado)/rnc/[id]/page.tsx`, `tests/auditorias.db.test.ts` (3 asserções ajustadas: NC agora já nasce com RNC, então o contador passa a 3, o KPI "NC sem RNC" a 0, e o teste de correção usa uma Observação, pois item de NC com RNC não muda de resultado), `e2e/auditorias.spec.ts` (+1 teste).

## Resultados

- `npx tsc --noEmit -p .`: limpo. ESLint (`node --require ./scripts/lint-ts6.cjs …`, o `npx eslint` direto quebra com TS 7): 0 erros (19 avisos antigos).
- Vitest, banco novo `aud5_teste`: 39 arquivos, 487 testes; 486 passaram e 1 falhou em `avisos.db.test.ts` na rodada completa; esse arquivo passa isolado (10/10), parece oscilação por carga. Novos (`tests/auditorias-constatacoes.db.test.ts`, 10 testes): regras puras, uma RNC por NC com todos os campos e aviso único, conclusão repetida/concorrente, falha desfaz tudo, Abrir RNC uma vez só (repetido e concorrente), permissões (sem função, sem módulo, outra empresa, sem ver a auditoria), isolamento entre empresas, visibilidade da RNC confidencial (lista, filtro, contador, origem), contador e filtros.
- Playwright, banco novo `aud5_e2e_teste` (`CI=1`): 39 passaram, 1 flaky antigo (`rnc.spec.ts` menu lateral, passa no retry). Novo teste: NC com link da RNC, "Origem" na RNC com link de volta, OM com "Abrir RNC" (uma vez só), usuário sem módulo redirecionado; a tela de Constatações também entra na verificação de 390 px sem rolagem horizontal.
- Não inspecionei a tela em captura de imagem; a verificação foi pelos testes no Chromium.

## Como validar

```
DATABASE_URL=postgresql://postgres@localhost:5433/aud5_teste npx prisma migrate deploy
env -u DATABASE_URL DATABASE_URL_TESTE=postgresql://postgres@localhost:5433/aud5_teste npx vitest run
env -u DATABASE_URL CI=1 DATABASE_URL_E2E=postgresql://postgres@localhost:5433/aud5_e2e_teste npx playwright test --trace off
```

## Correções do QA

- **M1 (área inativa)**: `abrirRncDaConstatacao` valida a área do processo antes de criar qualquer coisa e recusa com "A área X do processo Y está inativa; reative ou troque a área do processo antes de concluir". Vale na conclusão (transação desfeita, status continua "em execução") e no "Abrir RNC" manual. Teste: `área do processo inativa ou de outra unidade…`.
- **M2 (RNC única)**: migração aditiva `20261218090000_constatacao_rnc_unica` com índice único parcial `("rncId","empresaId") WHERE "rncId" IS NOT NULL` em `AuditoriaConstatacao` (o Prisma não representa índice parcial no schema; fica só no SQL). Teste: duas constatações não apontam para a mesma RNC; várias sem RNC continuam permitidas.
- **M3 (área da unidade)**: `criarAuditoria` agora exige que a área de cada processo seja da unidade da auditoria (antes aceitava também áreas da Corporativa; erro "A área X pertence a outra unidade"). Na conclusão e no "Abrir RNC", área que mudou para outra unidade é recusada com mensagem clara ("não pertence à unidade da auditoria"). A RNC automática sempre cai na unidade da auditoria (asserção no teste). Mudança de comportamento da fatia 1: áreas da Corporativa não podem mais ser auditadas em unidade não corporativa.
- **Baixo (circular)**: `filtroVisibilidadeAuditoria` foi para `src/servidor/auditorias-visibilidade.ts` (reexportada por `auditorias.ts`); `auditorias-constatacoes.ts` importa de lá, sem ciclo.
- **Resultados** (bancos novos `aud6_teste` e `aud6_e2e_teste`): tsc limpo; ESLint 0 erros (33 avisos antigos); Vitest 39 arquivos, 489 testes, todos passando; Playwright 39 passaram e 1 falhou nas duas tentativas da rodada completa, o de sempre `rnc.spec.ts` "menu lateral" (antigo, de timing; passa isolado).
