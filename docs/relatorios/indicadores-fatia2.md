# Indicadores, fatia 2 (automáticos, painel, folga): relatório

Repo `/home/user/vigen-novo` (base 8b8c9c6). Nada commitado; stash@{0} intacto.

## O que foi feito
- **Migração** `20261221090000_indicadores_automaticos` (aditiva): `Indicador.formulaAuto` com CHECK fórmula x origem; `ResultadoIndicador.calculado/numerador/denominador`; `registradoPorId` aceita nulo só quando `calculado` (fechamento automático); gatilho (valor calculado só em automático, digitado só em manual); gatilho que trava origem, fórmula, texto da fórmula e escopo (unidade/área) depois do primeiro lançamento (QA B7), também no serviço.
- **Catálogo fechado** (`indicadores-formulas.ts`, puro): RNCs abertas no período; % RNCs eficazes na 1ª verificação; % ações do plano no prazo; índice médio das auditorias; % documentos com revisão em dia; % ciência de documentos.
- **Cálculo** (`indicadores-automaticos.ts`): sempre por `empresaId` + unidade/área do indicador (corporativo = empresa toda), devolve só números. Período em curso = parcial (prévia na tela, nunca gravado, fora da situação). `registrarValorCalculado` (botão), correção de período fechado só com motivo e valor diferente; `fecharPeriodosAutomaticos` (na tarefa diária, 3 últimos períodos, idempotente, sem pessoa, trava empresa e indicador).
- **Visibilidade**: indicador automático só aparece a quem tem Usuário no módulo de origem em todo o escopo (unidade, ou todas se corporativo); cadastrar exige o mesmo. Vale para lista, detalhe, painel, sino e resumo.
- **Painel** `/indicadores/painel` (KPIs, atendimento por mês, por norma, fora da meta, sem lançamento, parciais), filtros na URL que só estreitam, item "Painel" no menu. **`resumoIndicadores(ctx)`** (contrato estável, sem nome/código) consumido pelo Início (cartão "Indicadores na meta").
- **Folga** por periodicidade: mensal 15, bimestral 20, trimestral 30, semestral/anual 45 (`prazoDoLancamento`, A lançar e alerta).
- Telas: formulário com "Origem do valor", detalhe com parcial e valor calculado, `/indicadores/[id]/calcular`. Seed demo: 4 automáticos (9 indicadores no total).
- **Mapa de Processos**: não existe entidade; mantido o texto `processo` (nada criado).

## Decisões minhas
1. Parcial só é exibido, nunca gravado (muda a recomendação 3 do plano: "registrar parcial"); só o fechado grava.
2. Sem base de cálculo (denominador 0) não grava nada: fica "sem lançamento", sem 0% falso.
3. Agregados incluem RNC confidencial/restrita da unidade (só contagem); em troca, ver o automático exige acesso ao módulo de origem no escopo todo.
4. Plano: só ações sem RNC, prazo vigente, canceladas fora. Eficácia: ciclo 1. Documentos/ciência: foto na data de referência (fim do período), usando a revisão vigente de hoje (aproximação se o fechamento atrasar).
5. Registro sem pessoa no fechamento exigiu relaxar `registradoPorId` para nulo (único não-aditivo; protegido por CHECK).
6. Bimestral = 20 dias (não especificado). Fórmula de manual também trava após lançamento.
7. `avisos.ts` importa o fechamento de forma tardia (evita ciclo de módulos).

## Provas (bancos novos `f2_*`)
`migrate deploy` e `migrate diff` vazio; vitest 46 arquivos/595 testes; tsc ok; lint 0 erros (33 avisos antigos); build ok; Playwright 50 verdes (2 novos + painel/calcular na largura de 390px). Novos: `tests/indicadores-automaticos.db.test.ts` (16: cada fórmula com 2 empresas e 2 unidades/área, parcial x fechado, idempotência com concorrência, correção, bloqueio de fórmula, visibilidade, painel/resumo, folga), `tests/indicadores-formulas.test.ts`.

## Pendente
Fatia 3 (análise crítica); tolerância configurável por empresa; registro em `docs/06-desenho-modulos.md` e revisão do `agente-qa-revisao` (isolamento); Mapa de Processos quando existir a entidade.

## Correções pós-QA (M2, M3, B2, B3)

- **M2 fechamento diário** (`indicadores-automaticos.ts`): uma consulta lista os períodos já lançados (escopada pelas empresas lidas) e só abre transação para o que falta; try/catch com log por indicador/período; orçamento próprio do laço (`ORCAMENTO_FECHAMENTO_MS` = 15 s, injetável com `orcamentoMs` e `relogio`), para e retoma no dia seguinte (idempotente). Em `avisos.ts` o fechamento fica em try/catch e o envio sempre recebe ao menos `ENVIO_MINIMO_MS` = 8 s.
- **M3 painel** (`indicadores-painel.ts`): parciais em paralelo (concorrência 3); fórmulas que varrem em memória têm limite de linhas (`limites.linhas` = 20000, lê limite+1 e lança `LimiteDeLinhas`; o painel omite o parcial e o fechamento pula, sem gravar número errado); cache curto (30 s) em memória, chave = empresa + usuário + escopo + filtros + dia. Não usa `use cache`/`unstable_cache` do Next porque são compartilhados e o painel depende da sessão; por pessoa, nada vaza entre visibilidades.
- **B2** `demo.ts`: `fecharPeriodosAutomaticos(new Date(), { empresaId })`.
- **B3** formulário de edição: origem/fórmula travadas viram texto somente leitura com explicação (o valor vai oculto); escopo já era texto.
- Testes novos (`tests/indicadores-automaticos.db.test.ts`): falha de um indicador não impede os demais nem `rodarAvisosDiarios`; parada por orçamento e retomada; nenhum período reaberto; fechamento só da empresa pedida; limite de linhas no painel; cache do painel não vaza entre usuários/empresas. Os testes antigos de painel rodam com `cachePainel.ttlMs = 0`.
- Provas (banco novo, 24 migrações): vitest 600/600 com DATABASE_URL_TESTE, tsc limpo, lint 0 erros, build ok, Playwright indicadores + mobile 8/8.
- Médio 1 (visibilidade dos automáticos) intocado, aguarda decisão do Eric.
