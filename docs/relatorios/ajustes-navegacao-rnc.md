# Ajustes de navegação do RNC e tabelas (sobre o front de Documentos, sem commit)

Repositório: `/home/user/vigen-novo`. Sem migração, sem commit/push.

## O que foi feito
1. **Ação de NC dentro do RNC**: nova rota `/rnc/acoes/[id]` (menu do RNC, item "Ações das NC" ativo). O corpo do detalhe virou o componente `src/app/componentes/detalhe-acao.tsx` (`DetalheDaAcao`), usado também por `/plano-de-acao/[id]`. Mesmas regras (`obterAcao`: `filtroVisibilidade`, escopo, `empresaId`); 404 se não visível, de outra empresa ou avulsa (sem RNC). "← Voltar para a RNC" leva a `/rnc/<id>?aba=plano`. Os formulários da ação levam um campo `contexto` (valor fixo "rnc") e voltam para a mesma rota. Links trocados: lista "Ações das NC" e aba "Plano de ação" da RNC. A lista foi movida para o grupo `acoes/(lista)/` para o `loading.tsx` não cobrir o `[id]` (senão o 404 saía como status 200).
2. **Linha inteira clicável** (link esticado, sem onClick em `<tr>`): classes `linhaClicavel` (tr) e `linkLinha` (link) no `estilo.module.css`, seção 13, com hover/foco visível na linha e outros controles acima (z-index). Aplicado em: Início, Plano de Ação, Ações das NC, painel RNC (mais antigas), Verificação de eficácia e Cancelamentos (`TabelaRnc`), Documentos (lista, Meus, Solicitações, lista-mestra completa), Configurações (Usuários x2, Acessos, Perfis). Tabelas sem destino de navegação (apontamentos, revisões, matrizes, importar, "ver como tabela") ficaram como estavam.
3. **Lista de RNC expansível** (`tabela-rnc-expansivel.tsx`, cliente): botão com `aria-expanded`/`aria-controls` esticado sobre a linha (clique na linha alterna; o código continua link e navega). Linha: "Emissão dd/mm/aaaa · aberta há N dias" e bolinhas de etapa com a etapa em texto. Painel: Descrição completa + Emitida por/Responsável/Tipo/Unidade; Tratamento (causa raiz ou "não preenchida", etapa atual, aviso do que falta); Ações da RNC (cadastradas/vencidas/concluídas), "Abrir RNC" e "+ Nova ação" (só se `podeCriarAcao`; leva a `/rnc/<id>?aba=plano#nova-acao`). Dados em `detalhesDasRncs` (`rnc-fila.ts`): reaplica `filtroVisibilidadeRnc`/`filtroVisibilidade` e `empresaId`, poucas consultas, sem consulta por linha.
4. **Menu lateral**: altura fixa (da barra até 12px do rodapé; antes era centrado e variava), expansão só por largura sobre o conteúdo, rótulos por opacity/transform, 180ms ease, fechamento com atraso de 150ms (cancelado ao reentrar), `prefers-reduced-motion`, teclado intacto.
5. **Textarea**: `resize: vertical; max-width: 100%` global (`globals.css`) e em `.form textarea`.
6. **"Próximo passo"** virou `<aside>` discreto: coluna de 260px à direita (sticky) a partir de 960px; faixa compacta abaixo do cabeçalho no celular. Links e formulários mantidos. O papel de acessibilidade mudou de `region` para `complementary`.

## Arquivos principais
`src/app/componentes/{detalhe-acao,tabela-rnc-expansivel,tabela-rnc,casca-menu}.tsx`, `estilo.module.css`, `src/app/globals.css`, `src/servidor/rnc-fila.ts`, `src/app/(logado)/rnc/{acoes/[id],acoes/(lista),(lista),[id]}/page.tsx`, `plano-de-acao/{acoes.ts,[id]/page.tsx}` e as páginas com tabela listadas acima. Testes: `tests/rnc-navegacao-ajustes.db.test.ts` (novo), `e2e/rnc.spec.ts`, `e2e/mobile.spec.ts`, `e2e/global-setup.ts` e `e2e/apoio/estado.ts` (empresa vizinha com uma ação).

## Resultados
- `tsc`: limpo. `npm run lint`: 0 erros (33 avisos, todos preexistentes).
- Vitest (banco novo `ajustes_teste`): 435/435 (1 falha intermitente em uma execução, passou na seguinte, sem relação com estes arquivos). 4 testes novos: painel (emissor, contagens, vencidas, `podeCriarAcao`), isolamento (outra empresa e unidade sem acesso), `obterAcao` de ação de NC dá "não encontrada" para outra empresa e para quem não vê, textos de "falta".
- Playwright (banco `ajustes_e2e_teste`): 30/30. Novos: expandir/recolher (botão e clique na linha), linha clicável, `/rnc/acoes/[id]` com status 404 (outra empresa, avulsa, inexistente), aviso lateral com resumo na 1ª tela, menu (altura igual, conteúdo parado, fecha com atraso), textarea vertical. `mobile.spec` a 390px sem rolagem horizontal (incluindo `/rnc/acoes`). Conferido visualmente a 390 e 1440 px.

## Pendências e decisões
- Links de ação em **avisos por e-mail e no sino** (`src/servidor/avisos.ts`, `sino.ts`) e no **Início** ainda apontam para `/plano-de-acao/<id>` (não são contexto RNC e o detalhe continua funcionando lá). Se o Eric quiser, trocar para `/rnc/acoes/<id>` quando a ação tiver RNC; exige o dado `rncId` nesses serviços.
- "Falta" no painel é derivado do status e das contagens (regra simples do desenho; pode ser refinada).
- Clique do `<td>` em teste automatizado precisa de `force: true` (o link esticado intercepta, comportamento esperado do padrão).
- Se um `.next/dev/types` antigo quebrar o build do e2e depois de mover rotas, apagar `.next/dev/types`.

## Ajuste final: redirecionamento do Plano de Ação
- `/plano-de-acao/[id]`: depois de `obterAcao` (que já dá 404 para ação invisível ou de outra empresa, então nada vaza), se a ação tem RNC e a pessoa entra no módulo RNC, redireciona no servidor para `/rnc/acoes/[id]` (mantém `?ok=`). Ação avulsa fica; quem não entra no módulo RNC continua vendo o detalhe no Plano de Ação (evita ser mandada ao Início). E-mails, sino e Início passam a levar ao RNC sem mudar esses serviços.
- Testes: vitest novo (ação de NC tem `rncId`, avulsa não); e2e: avulsa permanece, ação de outra empresa dá 404 nas duas rotas. Não há ação de NC semeada no e2e, então o redirecionamento em si não tem e2e (coberto só pela regra no código).
- Resultados: tsc limpo, lint 0 erros, Vitest 436/436, Playwright 30/30 (o teste do menu foi "flaky", passou no retry; depende de tempo de transição).

## Correções do QA (M1, M2, B5)
- **M2**: `<aside>` virou `<section aria-labelledby="proximo-passo">` (papel `region`); e2e voltou a usar `region`.
- **M1**: no código o "Próximo passo" agora vem DEPOIS do conteúdo principal (Tab = ordem visual no computador). No computador fica na coluna direita (grid), sticky com `max-height: calc(100vh - topo)` e `overflow-y: auto`. No celular, para ficar logo abaixo do cabeçalho, usa `order: -1` (única inversão entre DOM e visual, em coluna única; não dá para ter ao mesmo tempo "depois no DOM" e "faixa no topo" sem `order`).
- **B5 não aplicado (conflito)**: criei `rnc/acoes/[id]/loading.tsx`, mas com ele o 404 sai com status HTTP 200 (a tela de "não encontrado" aparece, porém o status muda), quebrando os e2e de 404; é o mesmo motivo de a lista estar em `(lista)`. Removi o arquivo; `plano-de-acao/[id]` e `rnc/[id]` também não têm loading. Se o Eric preferir o esqueleto, aceitar o status 200 nos 404.
- Resultados: tsc limpo, lint 0 erros, Playwright completo em banco novo 31/31. Vitest: 435/436; a única falha é um timeout de 30 s em `documentos-ciencia` («Ciência pendente há 7 dias»), que reproduz isolada com o banco `ajustes_teste` já bem cheio (lentidão do banco; em rodadas anteriores o mesmo arquivo passou e o teste que estourava variava). Não toca nos arquivos deste trabalho.
