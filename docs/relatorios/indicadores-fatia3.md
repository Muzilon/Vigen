# Indicadores, fatia 3 (análise crítica): relatório

Repo `/home/user/vigen-novo` (base c6f3a2d). Nada commitado; stash@{0} intacto.

## O que foi feito
- **Migração** `20261222090000_indicadores_analise_critica` (só aditiva): `TipoAviso.INDICADOR_SEM_ANALISE` e tabela `AnaliseIndicador` (FKs compostas `(id, empresaId)` para indicador, lançamento, análise corrigida, ação, RNC e autor). Só inclusão (UPDATE/DELETE/TRUNCATE recusados). Índices únicos parciais: uma análise original por indicador e período, uma correção por análise, uma ação e uma RNC por análise. CHECKs (texto 1..2000, motivo obrigatório na correção). Gatilho: a análise é de lançamento do mesmo indicador e período e FORA da meta.
- **Serviço** `indicadores-analise.ts` (+ `indicadores-analise-base.ts`, leve, para o aviso diário importar sem ciclo): lista de análises (pendentes e feitas, recorrência "N períodos seguidos"), contador do menu, `registrarAnalise`, `analisesDoIndicador`, `origemIndicadorDe`, `dadosParaAnalisar`. `sequenciaForaDaMeta` (puro) em `indicadores-calculo.ts`.
- **Fluxo**: a análise (causa) e a decisão (só registrar / ação / RNC / ação e RNC) gravam na MESMA transação. A ação nasce com origem `INDICADOR` (reaproveita `criarAcaoNaTransacao`, estendido para aceitar a origem; extraí `exigirPodeCriarAcaoNaArea` de `criarAcao` e uso a mesma regra). A RNC usa `criarRncNaTransacao` (origem `INDICADOR`, categoria Não conformidade, tipo pela norma, gravidade escolhida), com `podeRegistrarRnc` e checagem de unidade. Sem permissão no destino: nada é gravado, nem a análise.
- **Telas** (mesma casca): `/indicadores/analises` (filtros na URL, padrão Pendentes), `/indicadores/[id]/analisar` (formulário; vira correção com motivo se já há análise), seção "Análises críticas" no detalhe do indicador (pendências com botão e histórico com link da ação/RNC), item "Análises críticas" no menu com contador, selo "Sem análise crítica / Analisado" no painel, "Origem: Indicador IND-001 · Nov/2026" no detalhe da ação e da RNC. Contadores ganharam a chave `analises`.
- **Aviso**: `avisosDeAnaliseCriticaPendente` na tarefa diária (15 dias após o registro do resultado fora da meta, janela de 6 períodos, uma vez por período e pessoa, chave `indicador-analise:<id>:<período>:<pessoa>`, responsável ou Gestores do escopo). Orçamento próprio de 6 s, try/catch por indicador e em `rodarAvisosDiarios`; consulta prévia evita abrir transação em dia seguinte. Fallback de destinatários extraído para função comum com o aviso de falta de lançamento.
- **Seed demo**: OTIF com análise que abriu ação (mês seguinte pendente); Satisfação com análise só registrada.

## Decisões minhas
1. Chave da análise = indicador + período (não o id do lançamento): corrigir o lançamento para outro valor fora da meta não reabre a pendência; corrigir para dentro da meta a tira.
2. Pendência = resultado vigente fora da meta nos últimos 6 períodos fechados, de indicadores ativos. Os mais antigos saem da fila mas podem ser analisados pelo detalhe (`?periodo=`).
3. Quem analisa = responsável ou Gestor do escopo (mesma regra de lançar, `podeLancar`); indicador inativo não recebe análise. Menu conta só as pendências que a pessoa pode analisar; a lista mostra todas as visíveis.
4. Área de destino: a do indicador; senão a da unidade (escolha, se houver mais de uma); corporativo: áreas da unidade Corporativa (a escolha precisa ser dessas). Ação e RNC criadas juntas não se ligam entre si (a ação é do Plano, origem Indicador).
5. Origem na ação/RNC: código do indicador e período aparecem sempre (como a origem de auditoria na RNC); o link só para quem vê o indicador. Na direção inversa, o código da ação/RNC só aparece a quem vê a ação/RNC (senão "Ação aberta").
6. Correção de análise pode abrir nova ação/RNC (cada análise tem a sua); duplo clique/corrida: o indicador é travado, a tela informa a análise vista e o índice parcial barra o resto (segunda requisição = conflito, nada extra criado).
7. CSV da tela de análises (botão do mockup) não foi feito.
8. Mudança em teste antigo: `TRUNCATE "ResultadoIndicador"` agora também é barrado pela FK da análise (mensagem do Postgres em vez do gatilho); o teste aceita as duas.

## Provas (bancos novos `f3p_*` na porta 5433, 25 migrações)
`migrate deploy` e `migrate diff` vazio; vitest completo 47 arquivos / 626 testes (21 novos de banco em `tests/indicadores-analise.db.test.ts`, 4 puros de recorrência); `tsc` limpo; `npm run lint` 0 erros (33 avisos antigos); build via Playwright; Playwright completo 51 verdes (1 novo de fluxo + telas novas na largura de 390 px).
Testes novos cobrem: pendência e contador, recorrência, só registrar, append-only no banco, ação e RNC com vínculo nos dois lados, permissões do Plano/RNC (nada gravado), isolamento entre empresas e FKs compostas, corporativo (áreas da Corporativa), duplo clique e corrida (1 análise, 1 ação, 1 RNC), correção e corrida de correção, decisão A (automático invisível sem Gestor da origem), filtros que só estreitam, painel, aviso (prazo, idempotência, orçamento, fallback para Gestor, sem vazar entre empresas, sino).

## Arquivos
Novos: migração acima, `src/servidor/indicadores-analise.ts`, `indicadores-analise-base.ts`, `src/app/(logado)/indicadores/analises/page.tsx`, `[id]/analisar/page.tsx`, `tests/indicadores-analise.db.test.ts`.
Alterados: `prisma/schema.prisma`, `plano-de-acao.ts`, `indicadores-avisos.ts`, `indicadores-calculo.ts`, `indicadores-painel.ts`, `avisos.ts`, `navegacao.ts`, `demo.ts`, `contadores/route.ts`, `acoes.ts`, páginas do detalhe/painel, `detalhe-acao.tsx`, `rnc/[id]/page.tsx`, testes e e2e (`global-setup`, `estado`, `mobile`, `indicadores.spec`).

## Pendente
CSV de análises; registro em `docs/06-desenho-modulos.md`; revisão do `agente-qa-revisao` (isolamento, permissões cruzadas Plano/RNC); "saída para a análise crítica pela direção (9.3)" do plano não foi feita (fora do pedido); janela de 6 períodos e prazo de 15 dias são constantes (não configuráveis por empresa).

## QA e publicação
- Médio do QA (selo revelava RNC confidencial) e Baixo (origem com código de indicador invisível) corrigidos; teste ajustado.
- vitest 626/626, Playwright 51/51, tsc limpo, lint 0 erros.
- Commit 7031101 em main; deploy dpl_AmQGcdzHAmmq2XUzy2pVDQWFoBcY READY.
- Fora da entrega: CSV das análises, saída para análise pela direção (9.3).
