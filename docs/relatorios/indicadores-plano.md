# Módulo Indicadores (ISO 9001/14001/45001, cláusula 9.1): plano e mockups

Mockup: `docs/mockups/indicadores.html` (estático, 1440px, dados fictícios "Empresa Demonstração"). Reaproveita o CSS do mockup de Auditorias (tokens, menu lateral escuro com contadores, selos com ponto, pílulas de filtro, tabela com linha clicável por link esticado, cartão "Próximo passo"). Nada de padrão novo, só o gráfico SVG de linha/barras (já previsto no P7 antigo).

## Situação encontrada
- O schema do `vigen-novo` **não tem** `Indicador` nem `ResultadoIndicador`. Só existem a origem `INDICADOR` do Plano de Ação (`OrigemAcao`, padrão da empresa) e a de Interação/Notificação. O módulo `INDICADORES` não está em `ModuloAcesso` (hoje: RNC, PLANO_ACAO, DOCUMENTOS, AUDITORIAS).
- `docs/06-desenho-modulos.md` (seção "P7 — Indicadores entregue") descreve uma versão antiga: períodos em texto (`2026-T1`), meta e direção copiadas no lançamento, append-only por trigger, correção com observação obrigatória, 2 automáticos (RNC, Plano), gráfico SVG, alerta `INDICADOR_SEM_LANCAMENTO`, permissão `INDICADOR_GERENCIAR`. Este plano reaproveita essas regras, mas no padrão atual (módulo com nível por unidade como Auditorias, `/indicadores/contadores`).

## Telas do mockup
1. Painel (KPIs, atendimento por mês, por norma, fora da meta, sem lançamento). 2. Lista (filtros na URL, chips dos 4 últimos períodos, CSV). 3. A lançar. 4. Detalhe (Próximo passo, gráfico resultado × meta, lançamentos com correção). 5. Lançar valor (manual e automático). 6. Cadastro. 7. Análise crítica com abertura de ação/RNC.

## Menu do módulo (casca como RNC/Documentos/Auditorias)
Painel · Indicadores (contador: ativos) · A lançar (contador, âmbar) · Análises críticas (contador) · atalho Novo indicador (só gestor). Rota `/indicadores/contadores` (força dinâmico, 401/403, `no-store`), registrada em `casca-menu.tsx` e `navegacao.ts` (`ModuloMenu` id `INDICADORES`, sigla IND, ícone existente de `icones.tsx`).

## Regras
- Cálculo de período, situação (atingido / não atingido / sem lançamento) e direção em `lib/indicadores/` puro e testado; período futuro negado.
- Resultado append-only (trigger no banco), guarda cópia de meta, direção e unidade de medida; correção = novo lançamento do mesmo período com motivo obrigatório (como `AuditoriaCorrecao`); o mais recente vale. Indicador só é inativado.
- Automáticos: sem digitação; botão "Registrar valor calculado". Fontes: RNC (% eficazes na 1ª verificação), Plano (% atrasados), Auditorias (% realizadas no prazo), Documentos (% revisões em dia).
- Permissão: leitura = Usuário no módulo; cadastrar/editar/inativar e lançar = Gestor (`INDICADOR_GERENCIAR`); responsável do indicador também lança o seu. Visibilidade por `unidadesVisiveis`; escrita por `podeNoModulo`. Multi-tenant: `criarDbTenant`, FK compostas `(id, empresaId)`.
- CSV de exportação respeita filtros e permissões e grava auditoria, como as outras listas.
- Alerta: indicador ativo sem lançamento no último período fechado notifica o responsável (um por período, tolerância configurável); alimenta o contador "A lançar" e o painel.
- LGPD: só nome do responsável; sem dado de terceiros.

## Fatias
1. **Núcleo manual**: migração (Indicador, ResultadoIndicador, enums de direção/periodicidade), permissão e módulo no `acessos.ts`, cadastro, lista, detalhe com gráfico, lançar/corrigir, A lançar, alerta, contadores, CSV, seed e testes.
2. **Automáticos e painel**: cálculos RNC/Plano/Auditorias/Documentos, painel, cartão no Mapa de Processos, `resumoIndicadores` no Dashboard (contrato estável).
3. **Análise crítica**: pendência quando fora da meta (e recorrência), decisão "só registrar / abrir ação (origem Indicador) / abrir RNC", vínculo no detalhe, saída para a análise crítica pela direção (9.3).

Mudança de schema/permissão/rota passa pelo `agente-arquitetura-dados`; telas pelo `agente-ux-ui`; revisão pelo `agente-qa-revisao` (isolamento entre empresas).

## Decisões em aberto (com recomendação)
1. **Escopo por unidade ou corporativo?** Antes o indicador era corporativo (sem obra). Recomendo unidade opcional: "Todas" = corporativo, uma unidade = restrito a quem tem acesso a ela (cobre o pedido de unidade/área sem perder indicadores globais).
2. **Quem lança?** Recomendo Gestor ou o responsável do indicador (regra do agente), sem nível separado.
3. **Período em curso para automáticos?** Recomendo permitir registrar calculado no mês corrente marcado como "parcial", mas só o período fechado conta para situação e alerta.
4. **Abertura de RNC pela análise crítica**: recomendo só ação do Plano por padrão, RNC opcional, e nunca automática; RNC só se for não conformidade real.
5. **Metas por norma ou por processo?** Recomendo ligar ao processo (Mapa) com a norma como etiqueta filtrável, em vez de duplicar indicador por norma.

## Como validar
Abrir `docs/mockups/indicadores.html` no navegador (só gerado e conferido por parser, não aberto em navegador). Ícones são caracteres simples, a trocar pelos de `icones.tsx`.
