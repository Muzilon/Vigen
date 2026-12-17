# RNC pacote 3 - Listas e busca: retrato e plano (working tree /home/user/vigen-novo, sem commit)

## Retrato do estado atual
- `/plano-de-acao` (`plano-de-acao/(lista)/page.tsx`): abas Minhas/Todas + Tabela/Quadro. Dados de `listarMinhasAcoes`/`listarAcoes` (servidor/plano-de-acao.ts): todas as ações visíveis, `orderBy prazoAtual asc`, sem filtro de status. Único filtro: Origem (só na aba Todas, com botão "Filtrar"). Coluna Área sem nowrap (sigla quebra).
- `/rnc/acoes` (`rnc/acoes/(lista)/page.tsx`): outra tabela das mesmas ações, só origem NC. `/rnc/acoes/[id]` e `/plano-de-acao/[id]` usam `DetalheDaAcao`; hoje o Plano REDIRECIONA para `/rnc/acoes/[id]` quando a ação é de NC (sentido contrário ao decidido).
- Links para `/rnc/acoes`: menu (`navegacao.ts`), painel RNC, card de ações da RNC, `acoes.ts` (`contexto==="rnc"`). E-mails/sino já usam `/plano-de-acao/[id]`.
- `/rnc` (`rnc/(lista)/page.tsx`): `listaDoModulo` (rnc-fila.ts) busca TODAS as RNCs visíveis e filtra em memória (aba, status, tipo/categoria, gravidade, unidade, busca por código+descrição). Abre em Minhas + status "aberto"; a busca fica presa à aba e ao status. Componentes: `FiltrosRnc` (pílulas), `TabelaRncExpansivel` (linha com título + nota + bolinhas + selo de status; status aparece duas vezes; `tabelaLista` min-width 820 -> corta no celular).
- Filtro "Tipo" mistura TIPO_RNC (Qualidade/Segurança/Meio ambiente) e CATEGORIA_RNC (NC/OBS/OM); Status tem 11 opções.
- Reincidência (`rnc/[id]/page.tsx`): `<select>` com `outrasRncs` só com código.

## Plano em entregas
- 3A: Plano de Ação abre em "Abertas", ordem vencidas > vence em 7 dias > resto, filtros Status/Responsável/Área/Origem que aplicam ao mudar, contador clicável, sigla sem quebra. Casa única: `/rnc/acoes/[id]` -> `/plano-de-acao/[id]`, `/rnc/acoes` -> `/plano-de-acao?aba=todas&origem=NC`, menu aponta para o plano filtrado, redirect invertido.
- 3B: lista de RNC compacta (título 2 linhas, sem status repetido, metadados em 1 linha); busca em todas as RNCs visíveis (qualquer status/aba) com aviso; filtros Categoria e Sistema separados; Status agrupado + "Ver status detalhado"; reincidência com busca (código + título, código decrescente).
- 3C: celular (<= 640 px) em cartões na lista de RNC e no Plano de Ação.
- Testes: unitários das funções puras (ordem/filtros/busca), db (visibilidade, confidencial, isolamento por empresa), Playwright (3 pedidos).
