# RNC: pedido e aprovação de cancelamento, auditoria do CSV e lista "em aberto"

Repositório: `/home/user/vigen-novo` (sem commit nem push; trabalho em cima das mudanças do front Figma). Nomes fictícios nos testes.

## 1. Pedido e aprovação de cancelamento

**Schema (migração `20261216110000_rnc_pedido_cancelamento`, aditiva)**: tabela `RncPedidoCancelamento` (enum `StatusPedidoCancelamento`: PENDENTE, APROVADO, RECUSADO, ENCERRADO), com FK composta `(id, empresaId)` para Rnc e Usuario (solicitante e decisor), `@@unique([id, empresaId])`, `versao` otimista, justificativa, comentário e data da decisão. No banco:
- índice único parcial: um PENDENTE por RNC;
- CHECK: quem decide nunca é quem pediu (segregação também no banco);
- CHECK: justificativa não vazia; recusa exige comentário.
Três tipos de aviso novos: `RNC_CANCELAMENTO_PEDIDO`, `_APROVADO`, `_RECUSADO`.

**Regras (`src/servidor/rnc-cancelamento.ts`, novo)**
- `pedirCancelamentoRnc`: transação com `travarEmpresa` e `buscarVisivel` (trava a RNC; outra empresa ou RNC invisível vira "não encontrada"). Pode pedir quem trata a RNC (`podeTratar`: Gestor do SGI ou tratador com nível Gestor) ou o Gestor do módulo na unidade da RNC. Justificativa obrigatória; RNC precisa estar aberta; pedido pendente duplicado é barrado (inclusive em corrida, pelo índice único). Avisa os Gestores do SGI ativos que enxergam a RNC, menos quem pediu. Histórico: `cancelamento_solicitado`.
- `decidirCancelamentoRnc(ctx, pedidoId, versaoDoPedido, aprovar, comentario)`: só Gestor do SGI que enxerga a RNC e que não pediu. Recusar exige comentário. A decisão usa `updateMany` com `status PENDENTE` e `versao`: se outra pessoa decidiu antes, dá conflito de versão. Aprovar chama `aplicarCancelamento` (a lógica que estava dentro de `cancelarRnc`, extraída sem mudar o comportamento: status CANCELADA, `justificativaCancelamento` = justificativa do pedido, ações abertas canceladas com aviso, pedidos de antecipação encerrados). Recusar deixa a RNC como estava e permite novo pedido. Histórico: `cancelamento_aprovado` / `cancelamento_recusado`, e o `cancelada` de sempre. O solicitante recebe aviso da decisão.
- B3 (QA): aviso e e-mail usam `avisarRnc`/`montarEmailRnc`, que levam só tipo, código da RNC e link. A justificativa e o comentário nunca saem do sistema (teste confere assunto e corpo de todos os e-mails).
- `cancelarRnc` (direto) continua exportado só para o seed e para os testes antigos; **nenhuma tela o chama mais** (a ação `cancelar` do formulário foi removida e substituída por `pedirCancelamento` e `decidirCancelamento`).

**Único Gestor do SGI (decisão documentada)**: se não existir outra pessoa ativa, Gestor do SGI e com acesso à RNC, o pedido **não é aberto**. A pessoa recebe a mensagem "Não há outra pessoa com poder de aprovar o cancelamento... Cadastre outro Gestor do SGI". Motivo: o solicitante nunca aprova o próprio pedido, e um pedido sem aprovador possível ficaria parado para sempre e ainda bloquearia novos pedidos. Alternativa não adotada: deixar o pedido pendente e criar "retirar pedido" (escopo maior). Se o Eric preferir outra saída (ex.: exceção com `semSegregacao` como na antecipação de eficácia), é mudança pequena.

**Telas**
- Detalhe da RNC: aviso no topo enquanto há pedido pendente (quem pediu, quando); o formulário "Cancelar RNC" virou "Pedir o cancelamento" (justificativa obrigatória); quem pode decidir vê o bloco "Decidir o pedido de cancelamento" com justificativa, efeito sobre as ações abertas, comentário e botões Aprovar/Recusar. Flags `pode.solicitarCancelamento` / `pode.decidirCancelamento` e `pedidoCancelamento` em `obterRnc`.
- `/rnc/cancelamentos`: duas abas por `?aba=`: "Pendentes (n)" (padrão; fila de aprovação com solicitante, data e justificativa; a decisão é feita no detalhe) e "Canceladas (n)" (histórico anterior).
- Menu: "Cancelamentos" agora tem contador ("n pendentes", lido por inteiro por leitor de tela) e ponto quando há pedido. O número vem de `/rnc/contadores` (campo novo `cancelamentos`).
- Visibilidade da fila e do contador (`rnc-fila.ts`: `pedidosAprovaveis`): só Gestor do SGI; exclui os próprios pedidos; RNC dentro de `filtroVisibilidadeRnc` + `filtroDeEscopoRnc` + `empresaId` e ainda em aberto (RNC que terminou por outro caminho sai da fila).
- Histórico e rótulos: `cancelamento_solicitado/aprovado/recusado` e os três tipos de aviso em `rotulos.ts` e `avisos.ts`.
- Seed: na empresa demo, uma RNC em "ações em andamento" já tem um pedido pendente do tratador (a Helena, Gestor do SGI, pode aprovar); `tests/demo.db.test.ts` confere.

## 2. Auditoria da exportação CSV (LGPD)

Sem tabela nova: cada download em `/rnc/exportar` grava uma linha na tabela `Historico` (insert-only por trigger do banco): `entidade = "RncExportacao"`, `acao = "exportou_csv"`, `usuarioId`, `empresaId`, `criadoEm`, e em `dados`: filtros usados (aba, busca, status, tipo, categoria, gravidade, unidade), recorte da barra (empresa do grupo e unidade) e nº de linhas. Não guarda o conteúdo. O registro é gravado **antes** de entregar o arquivo: se falhar, não há download. Teste: grava, confere os campos e prova que o banco recusa alterar e apagar.

## 3. Lista abre "em aberto"

`lerFiltros`: sem `status` na URL o padrão é `aberto`; `status=todos` mostra tudo; valor desconhecido cai em `aberto`; na aba Rascunhos o padrão não filtra (rascunho nunca é "em aberto"). A pílula Status passou a ter a opção "todos" com valor `todos` e as abas e o link Exportar mantêm a escolha explícita. Mensagem de lista vazia agora diz "Nenhuma RNC com esses filtros" quando há status ativo.

## Testes e verificação

- Novo `tests/rnc-cancelamento.db.test.ts` (11 testes): fluxo completo com e-mail sem justificativa; justificativa obrigatória e quem não trata não pede; **segregação** (solicitante, inclusive Gestor do SGI, não decide; CHECK do banco barra); único Gestor / aprovador inativo; **outra empresa** não vê, não pede, não aprova; **pedido duplicado** (sequencial, direto no banco e em corrida); **concorrência por versão** (versão velha e dois Gestores ao mesmo tempo resultam em uma só decisão); **recusa mantém o status** e libera novo pedido; permissões no detalhe; **contador/fila respeitam visibilidade** (só Gestor do SGI, recorte de unidade, Administrador puro 0, papel somado vê, RNC encerrada sai, menu aponta o contador); auditoria do CSV.
- Ajustados: `tests/navegacao.db.test.ts` (padrão "aberto", `todos`, rascunhos), `tests/rnc.db.test.ts` (flags novas), `tests/demo.db.test.ts`, `e2e/rnc.spec.ts` (novo teste "em aberto"/"todos" e abas de Cancelamentos).
- `npx tsc --noEmit`: limpo. `npm run lint`: 0 erros, 31 avisos (todos antigos; dois a menos que antes). Use `npm run lint`: `npx eslint` direto não roda neste repositório (TS 7 x typescript-eslint).
- Vitest (banco novo `cancel_teste`): 414/415 em duas execuções completas; a falha foi **uma diferente em cada rodada** (`avisos.db`, depois `resumo-diario.db`), ambas passam isoladas (64/64 junto com `rnc.db`). É a disputa já conhecida entre arquivos que rodam o envio diário global de avisos; não tem relação com esta mudança, mas vale uma ação própria para isolar essas suítes.
- Playwright (banco novo `cancel_e2e_teste`; o config exige sufixo `_teste`): 24/24.
- Não verifiquei no navegador o bloco "Decidir o pedido" do detalhe (o e2e usa uma só pessoa Gestor do SGI e não há segundo Gestor no seed e2e); fica coberto por tsc, pelas flags testadas no db e pela demo.

## Arquivos

Novos: `prisma/migrations/20261216110000_rnc_pedido_cancelamento/migration.sql`, `src/servidor/rnc-cancelamento.ts`, `tests/rnc-cancelamento.db.test.ts`.
Alterados: `prisma/schema.prisma` (o `prisma format` realinhou colunas), `src/servidor/rnc.ts` (extração de `aplicarCancelamento`, `exigirAberta` exportada, `obterRnc`), `src/servidor/rnc-fila.ts`, `src/servidor/navegacao.ts`, `src/servidor/avisos.ts`, `src/servidor/demo.ts`, `src/app/componentes/casca-menu.tsx`, `src/app/componentes/rotulos.ts`, `src/app/(logado)/rnc/[id]/page.tsx`, `.../rnc/acoes.ts`, `.../rnc/cancelamentos/page.tsx`, `.../rnc/exportar/route.ts`, `.../rnc/(lista)/page.tsx`, testes e e2e citados.

## Pendente / decisões para o Eric

1. Único Gestor do SGI: confirmar a escolha (pedido não abre, com mensagem) ou preferir exceção/"retirar pedido".
2. Quem pede: usei `podeTratar` ou Gestor do módulo na unidade; participante sem poder de tratar não pede.
3. Remover de vez `cancelarRnc` direto (hoje só seed e testes) exige reescrever testes antigos; deixei para não ampliar o escopo.
4. A decisão fica no detalhe (não há botão de aprovar direto na fila); se quiser aprovar pela fila, é tela nova (agente-ux-ui).
5. Revisão do `agente-qa-revisao` recomendada (autorização e concorrência).

## Correções do QA

- **M-A**: `alterar` (rnc.ts) e o encerramento automático de Observação/Oportunidade (`rnc-apoio.ts`) chamam `encerrarPedidoCancelamentoPendente` (novo `rnc-cancelamento-apoio.ts`, sem ciclo de import): ao chegar em qualquer status final (encerrada, improcedente, eficaz, cancelada), o pedido pendente vira ENCERRADO na mesma transação, com histórico `cancelamento_encerrado`. Teste: improcedente na análise crítica e cancelamento direto.
- **M-B**: `retirarCancelamentoRnc(ctx, pedidoId, versaoDoPedido)`: quem pediu ou Gestor do SGI que veja a RNC; pedido pendente vira ENCERRADO, histórico `cancelamento_retirado`, `versao` otimista; libera novo pedido. Botão "Retirar o pedido de cancelamento" no detalhe (`pode.retirarCancelamento`). Testes: retirar libera novo pedido, outra empresa e quem não é solicitante/Gestor não retiram, versão velha dá conflito.
- **B-A**: a auditoria do CSV não grava o texto de `q`: só `comBusca` e `tamanhoBusca`. Teste confere que o texto não aparece.
- **B-B**: `cancelamentos/page.tsx` formata datas no fuso da empresa.
- **B-D**: `cancelarRnc` direto saiu de `rnc.ts` e foi para `src/servidor/interno/rnc-cancelar-direto.ts` (uso exclusivo de demo e testes). Teste garante que nada em `src/app` o importa; `demo.ts` e `tests/rnc.db.test.ts` passaram a importar de lá.
- Verificação (bancos novos `cancel2_teste` e `cancel2_e2e_teste`): tsc limpo; lint 0 erros (31 avisos antigos); Playwright 24/24; Vitest 417/418, a única falha é `resumo-diario.db` (corrida conhecida do envio diário global; passa isolada).
