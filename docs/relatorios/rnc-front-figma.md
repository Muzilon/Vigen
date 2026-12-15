# Front do módulo Não conformidades fiel ao Figma

Repositório de trabalho: `/home/user/vigen-novo` (sem commit nem push). A estrutura real do repositório é `src/app/...` e `src/servidor/...` (não existe `src/paginas/`), então os arquivos seguem o padrão atual (`estilo.module.css` único, componentes em `src/app/componentes/`).

## Arquivos alterados

- `src/servidor/rnc-fila.ts` (novo): contadores do menu, leitura/validação dos filtros da URL, lista filtrada, CSV, fila de eficácia e fila de cancelamentos.
- `src/servidor/navegacao.ts`: itens do menu RNC em duas seções, com contador e ponto de pendência; `ItemNav` ganhou `secao` e `contador`.
- `src/app/componentes/casca-menu.tsx`: renderiza grupos com título, contador (texto para leitor de tela, ex.: "12 abertas") e o botão do topo mostra "RNC".
- `src/app/componentes/icones.tsx`: LayoutGrid no Painel, SearchCheck, Ban, CirclePlus, Lock, Download, Search.
- `src/app/componentes/estilo.module.css`: menu (seções, contador, rótulo que quebra só quando aberto), seção 9 (lista, busca, pílulas, tabela) e `.selo` com `white-space: nowrap`.
- `src/app/componentes/tabela-rnc.tsx` (novo): tabela reutilizada pela lista, eficácia e cancelamentos.
- `src/app/componentes/filtros-rnc.tsx` (novo): busca e pílulas (cliente; envia ao escolher; sem JS usa GET com botão Aplicar).
- `src/app/(logado)/rnc/(lista)/page.tsx`: nova lista.
- `src/app/(logado)/rnc/eficacia/` e `cancelamentos/` (novos, com `loading.tsx`).
- `src/app/(logado)/rnc/exportar/route.ts` (novo): CSV no servidor.
- Testes: `tests/navegacao.db.test.ts` (rótulos novos, contadores/filas, CSV), `e2e/rnc.spec.ts` (novo teste da lista), `e2e/mobile.spec.ts` (duas rotas novas). Nenhum e2e dependia do select "Filtrar" antigo de RNC (o "Filtrar" do `documentos.spec.ts` é de Documentos).

## Contadores e visibilidade

- Abertas: `db.rnc.count` com `filtroVisibilidadeRnc` + status em aberto (sem rascunho) + `filtroDeEscopoRnc` (seletores da barra) + `empresaId`.
- Ações das NC: `filtroVisibilidade` (ação) + origem NC + status aberta + a RNC dentro do `filtroDeEscopoRnc` + `empresaId`.
- Verificação de eficácia: igual às abertas, status `AGUARDANDO_EFICACIA`.
- As filas usam os mesmos filtros; a lista usa `listarRncs` (visibilidade) + escopo; o CSV reaproveita exatamente `listaDoModulo`. Administrador puro retorna filtro que nunca casa (0 e nem entra no módulo). Teste prova que RNC confidencial alheia e RNC de outra empresa não entram em contador nem fila.
- Se a contagem falhar, o menu mostra 0 e registra o erro (contagem acessória, como o ponto que já existia). O ponto do menu encolhido: Não conformidades = tenho RNC sob meu tratamento (regra anterior); Ações das NC = tenho ação de NC aberta sob minha responsabilidade; Verificação = há RNC aguardando eficácia.

## Fiel ao design

Menu recolhido só com ícones, ponto indicador e linha separadora; expandido por hover, foco de teclado ou botão "RNC" (comportamento já existente), seções "NÃO CONFORMIDADES" e "ATALHOS", contadores em pílula, ícones lucide pedidos, sem "Relatórios". Lista com título, subtítulo "N registros · M em aberto", Exportar, "+ Nova RNC", busca, pílulas Status/Tipo/Gravidade/Unidade (na URL), colunas pedidas, Título em negrito + "Origem: …" cinza, badge de gravidade com ponto, badges sem quebra de linha, rolagem interna da tabela no celular (verificado a 390, 768 e 1440 px).

## Divergências e motivos

1. **Cancelamentos não é fila de pedidos pendentes.** O sistema não tem "pedido de cancelamento": `cancelarRnc` é direto, só pelo Gestor do SGI, com justificativa (`Rnc.justificativaCancelamento`). Não inventei schema. A tela lista as RNCs canceladas (histórico, com justificativa) e o item do menu fica sem contador. Se o Eric quiser fluxo de pedido e aprovação, é preciso um modelo novo (decisão para o agente-arquitetura-dados).
2. Status padrão da lista é "todos", não "em aberto" como no desenho, para não esconder encerradas de quem já usa a aba Minhas/Todas. O subtítulo traz as duas contagens.
3. Contador da lista no menu = abertas visíveis na empresa/escopo; o subtítulo da aba "Minhas" conta só as minhas.
4. Alvos de toque de 44 px (design usa botões menores de ~32 px), por acessibilidade em campo.
5. Filtro "Tipo" junta Tipo (Qualidade/Segurança/Meio ambiente) e Categoria (NC/Observação/Oportunidade) num seletor com dois grupos; `?categoria=` antigo continua valendo. Fora de NC a linha cinza ganha "· Observação" etc.
6. Cores dos badges de status seguem `tomDoStatus` existente (ex.: "Registrada" âmbar), não as do mock; "Reaberta"/"Em verificação" não existem como status neste sistema.
7. RNC restrita/confidencial mostra cadeado + texto para leitor de tela antes do título.
8. Botão Exportar vira download ao clicar; funciona com os filtros e a aba ativos. CSV: BOM UTF-8, separador `;`, aspas escapadas e prefixo `'` em células que começam com `= + - @` (proteção contra fórmula em planilha). A data "Criada em" usa o dia UTC.
9. Rótulos do menu mudaram: "Lista de RNCs" para "Não conformidades" e "Registrar" para "Nova RNC" (testes ajustados).

## Acessibilidade

`aria-current` no item do menu e nas abas, `role="search"`, rótulo na busca, listas do menu nomeadas pelo título da seção, contador lido como "12 abertas", região de rolagem da tabela focável por teclado com `caption`, foco visível em busca, pílulas e tabela, títulos de seção com contraste `--texto-mudo` sobre branco (4,76:1). Somente tokens existentes.

## Resultados

- `npm run lint`: 0 erros (32 avisos já existentes, nenhum novo além do `MODULOS` não usado que já existia em `navegacao.ts`).
- `npx tsc --noEmit`: limpo.
- Vitest (banco `rncui_teste`, `postgresql://postgres@localhost:5433/rncui_teste`; a URL com `host=/tmp&port=5433` do enunciado não funcionou com o Prisma, usei TCP na 5433): 399/399 passaram. Uma execução anterior rodando em paralelo com o lint teve 1 falha não identificada; repetida isoladamente, passou 2 vezes (provável lentidão sob carga).
- Playwright: 23/23 passaram (inclui o novo teste da lista, exportação e filas, e as duas rotas novas no teste de 390 px).
