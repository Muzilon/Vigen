# Indicadores, fatia 1 (núcleo manual): relatório

Repo `/home/user/vigen-novo` (base 73348ae). Nada commitado; stash@{0} intacto.

## O que foi feito
- **Schema e migrações** (aditivas): `20261220090000_indicadores` (enums `DirecaoIndicador`/`PeriodicidadeIndicador`, `ModuloAcesso.INDICADORES`, `TipoAviso.INDICADOR_SEM_LANCAMENTO`, tabelas `Indicador` e `ResultadoIndicador`, FKs compostas `(id, empresaId)`, CHECKs, índices únicos parciais, gatilhos, `criar_perfis_prontos` com Indicadores para Diretoria e Qualidade Corporativo) e `20261220090100_indicadores_perfis_existentes` (concede Gestor às empresas existentes, idempotente, como a de Auditorias).
- **Regras no banco**: lançamento é só inclusão (UPDATE/DELETE/TRUNCATE recusados); um original por período e uma correção por lançamento (concorrência: o segundo recebe conflito); `atingido` confere com valor/meta/direção; correção exige motivo e é do mesmo indicador e período; indicador nunca é apagado (DELETE/TRUNCATE recusados).
- **Núcleo puro e testado**: `src/servidor/indicadores-calculo.ts` (períodos M/B/T/S/A, estado futuro/em curso/fechado, último fechado, prazo = fim + 15 dias, devido só se o indicador existia, meta/direção, leitura de número pt-BR). Mantido em `src/servidor/` como os demais módulos (o repo não tem `lib/`).
- **Serviço** `indicadores.ts`: cadastrar, editar (versão otimista), inativar/reativar, lançar/corrigir, lista com filtros na URL, A lançar, contadores, detalhe com gráfico, CSV auditado em Historico sem texto livre, opções de formulário. `indicadores-visibilidade.ts` (filtro e `podeVerIndicador`).
- **Alerta**: `indicadores-avisos.ts` (chamado em `rodarAvisosDiarios`): um aviso por período e responsável, chave `indicador:<id>:<período>:<pessoa>`, só depois do prazo, só indicador manual ativo; e-mail sem nome do indicador e sino (`sino.ts`, `avisos.ts`).
- **Telas** (mesma casca, menu com contadores, selos, tabela com link esticado, filtros em pílula, Próximo passo): `/indicadores`, `/a-lancar`, `/novo`, `/[id]`, `/[id]/lancar`, `/[id]/editar`, `/contadores` (401/403), `/exportar`. Gráfico SVG simples (`grafico-indicador.tsx`). Item "Indicadores" (IND) no menu principal e o ponto azul quando o responsável tem pendência.
- **Seed demo** (`demo.ts`): 5 indicadores fictícios (2 corporativos), lançamentos dos últimos períodos e um período sem lançamento.
- **Testes**: `tests/indicadores-calculo.test.ts` (12), `tests/indicadores.db.test.ts` (23: isolamento entre empresas e FKs, permissões, append-only, versão otimista, concorrência, CHECKs, visibilidade, filtros, A lançar, alerta idempotente, CSV, perfis e migração), `e2e/indicadores.spec.ts` (5) e rota do módulo no teste de largura mobile. Ajustados: `acessos.db.test.ts`, `perfis.db.test.ts`, `demo.db.test.ts` (módulo novo).

## Decisões aplicadas (as 5 aprovadas) e escolhas minhas
1. Unidade opcional: sem unidade = corporativo. Visível a quem tem Usuário em ao menos uma unidade do módulo; só o Gestor de TODAS as unidades gerencia corporativo. Com o seletor de unidade da barra, os corporativos continuam aparecendo.
2. Lança: Gestor do escopo ou o responsável (que precisa ver o indicador).
3. Automático/parcial: fatia 2 (a coluna `origem` e o CHECK já existem; hoje só `MANUAL` é criado e valor digitado em automático é recusado).
4. Ação/RNC por indicador fora da meta: fatia 3.
5. Processo: o repo não tem entidade Processo; ficou texto livre `processo` + `areaId` opcional (a unidade vem da área) + norma como etiqueta (9001, 14001, 45001, TODAS).
- Escolha minha: lançamento manual só em período FECHADO (futuro e em curso são negados), para a situação e o alerta usarem sempre o último fechado. Se o Eric quiser lançar o mês corrente, é uma regra a mudar.
- Escolha minha: escopo (unidade/área) não muda depois do cadastro; periodicidade só muda enquanto não há lançamentos.
- Tolerância do alerta fixa em 15 dias (`TOLERANCIA_PADRAO_DIAS`); a configuração por empresa ficou como pendência.

## Provas (bancos novos `ind1_*_teste`, porta 5433)
- `prisma migrate deploy` em banco novo e `migrate diff` vazio (schema = migrações).
- vitest completo: 572 testes, todos passando (um teste de perfis foi atualizado para 5 módulos).
- `tsc --noEmit`: ok. `npm run lint`: 0 erros (33 avisos que já existiam). `npm run build`: ok.
- Playwright: 48 passando, incluindo os 5 de indicadores e a largura a 390px.

## Pendente / fora desta fatia
- Fatia 2: automáticos (RNC, Plano, Auditorias, Documentos), "Registrar valor calculado", parcial, painel, cartão no Mapa de Processos, `resumoIndicadores` no Dashboard (contrato ainda não existe), tolerância configurável.
- Fatia 3: análise crítica (ação origem Indicador e RNC opcional).
- Telas "Painel" e "Análises críticas" do mockup não entram no menu ainda (fatias 2 e 3).
- Registro em `docs/06-desenho-modulos.md` e a revisão pelo `agente-qa-revisao` (isolamento entre empresas) ficam para o agente principal. Não houve captura de tela no navegador além do Playwright.

## Como validar
`DATABASE_URL=...ind1_teste npx prisma migrate deploy`; `env -u DATABASE_URL DATABASE_URL_TESTE=... npx vitest run tests/indicadores*.test.ts`; Playwright com `DATABASE_URL_E2E=...ind1_e2e_teste`; abrir `/indicadores` com o Gestor do SGI da demonstração.

## Correções pós-QA
- **M1 (CSV truncado):** `listarIndicadores` ganhou o parâmetro `limite` (tela = `LIMITE_LISTA` 500; exportação = `LIMITE_VARREDURA` 20.000, teto de segurança explícito) e devolve `total` e `cortada`. A tela mostra "Mostrando N de M; refine os filtros...". Se a exportação bater no teto, o CSV ganha uma linha final "ATENÇÃO: exportação truncada..." e o Histórico grava `truncada: true`.
- **M2 (situação depois do corte):** o `take` de 1000 foi para o teto de 20.000 (+1 para detectar corte); a situação filtra o conjunto completo e o corte em `limite` vem por último.
- **M3 (alerta só ao responsável):** `avisosDeIndicadoresSemLancamento` confere se o responsável está ativo e ainda vê o indicador; se não, avisa os Gestores ativos do escopo (unidade do indicador; corporativo = Gestor em todas as unidades). Idempotente pela chave `indicador:<id>:<período>:<pessoa>`; responsável ativo não dispara Gestor.
- **B5:** `[id]/page.tsx` usa o fuso da empresa (`diaDaEmpresa`) em `dataHora`.
- **Testes novos** (`tests/indicadores.db.test.ts`): lista com 520 indicadores (corte, situação além da posição 500, exportação completa e auditoria `truncada: false`, limite menor declara truncamento) e alerta com fallback para Gestor. O teto de 20.000 em si não é exercitado (custo), só o mecanismo via `limite` menor.
- **Prova:** vitest 44 arquivos/574 testes verdes, tsc limpo, lint 0 erros, build ok, Playwright 48 verdes (bancos novos `ind1pq_*`).

## Publicação
- Commit 8b8c9c6 em main; deploy de produção dpl_EhCf6TwJoZu8y2KtLsn8RdqtKNEr READY (migrações aplicadas). Eric aprovou conceder Gestor em INDICADORES aos perfis prontos.
