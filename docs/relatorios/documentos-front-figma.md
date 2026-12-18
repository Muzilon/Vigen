# Front do módulo Documentos fiel ao Figma

Repositório: `/home/user/vigen-novo` (sem commit nem push; sem migração). Padrão seguido: o do RNC (menu com seções e contadores via rota, filtros em pílula na URL, CSV com proteção e auditoria).

## Divergências encontradas (antes)
- Lista: título "Documentos", abas (Lista mestra / Em elaboração / Solicitações / Obsoletos), filtros em formulário com botão "Filtrar", colunas Código (com revisão no rótulo), Título, Tipo, Área, Situação em texto; sem aviso de revisões vencidas, sem Exportar na tela, sem tramitação expansível.
- Menu: itens soltos sem seções nem contadores.
- Meus documentos: não existia (só "Leituras pendentes" no Início e bloco no detalhe).
- Detalhe: cabeçalho simples, tudo em `details`; sem etapas, tabela de revisões, cartões de publicação/cópia controlada/assinaturas/histórico, sem trilha.
- Novo: dois passos separados, sem motivo da Rev. 00 nem periodicidade, sem cartão de arquivo.

## O que foi feito
- **Menu** (`navegacao.ts`, `casca-menu.tsx`): seção DOCUMENTOS (Lista mestra, Meus documentos, Solicitações, com contadores "controlados", "leituras pendentes", "aguardando análise") e ATALHOS (Novo documento, Solicitar documento, Cadastrar externo, Lista completa; os de gestão só para Gestor). Contadores só dentro do módulo, pela rota `/documentos/contadores` (401 sem sessão, 403 sem acesso de leitura). O menu agora serve RNC e Documentos.
- **Serviço novo** `src/servidor/documentos-front.ts`: lista, filtros validados da URL, contadores, CSV, auditoria, passos da tramitação, publicação da vigente, Meus documentos. Usa `filtroVisibilidadeDocumento/Revisao/Solicitacao`, `filtroDeEscopoDocumento`, `empresaId`; filtros inválidos viram "sem filtro" e nunca ampliam visibilidade.
- **Lista mestra** (`/documentos`): "Lista mestra de documentos", subtítulo "ISO 9001 7.5 · N documentos controlados", Exportar, "+ Novo documento" (para quem não gere: "+ Solicitar documento"), faixa "N documentos com revisão vencida · Ver documentos →", busca e pílulas Tipo/Status/Área na URL, colunas Código, Título (+Origem), Tipo (badge), Revisão ("Rev. 03"), Status (badge), Próx. revisão (data + ponto e texto "vencida"), Responsável; tramitação expansível por documento (etapas + assinantes, via `?abrir=`). Abas antigas (`?aba=`) redirecionam.
- **Meus documentos** (`/documentos/meus`), **Solicitações** (`/documentos/solicitacoes`, antes era aba), **Detalhe** (trilha, cabeçalho, etapas, tabela de revisões, Publicação, Cópia controlada, Assinaturas, Histórico; formulários de ação e blocos antigos preservados), **Novo** (um formulário: Título, Tipo, Área com prévia do código ao escolher, Periodicidade, Código manual, Motivo da Rev. 00).
- **CSV**: `/documentos/exportar` (mesmos filtros e visibilidade da tela, BOM, `;`, neutralização de fórmula inclusive com espaços/quebras, fuso da empresa no nome do arquivo) e auditoria em `Historico` (`DocumentoExportacao`/`exportou_csv`, sem texto da busca, só tamanho). A exportação antiga da lista completa (`/documentos/lista-mestra/exportar`) ganhou a mesma neutralização (`csv.ts` agora cobre espaços/quebras para todos) e auditoria (`exportou_csv_completa`).
- Serviço: `criarDocumento` aceita `motivo` e `periodicidadeMeses` (colunas já existentes, validadas); `pessoaDoPublico`/`revisaoDoPublicoDe` exportadas.

## Divergências que permanecem (e proposta)
1. **Menu de Documentos não existe no export do Figma** (só o do RNC; o Sidebar é instância sem filhos). Itens/contadores foram derivados das telas e das funções existentes. Pedir ao Eric o desenho do menu.
2. **Responsável** não existe no schema. Mostrado: quem elabora a revisão em andamento (se a pessoa a vê), senão quem publicou a vigente, senão quem criou. Proposta: `Documento.responsavelId`.
3. **Novo**: sem campos Processo, Descrição, Responsável (sem schema), sem Unidade separada (a unidade vem da Área; "Empresa toda" = sem área), Periodicidade opcional e sem "padrão do tipo" (tipos não têm padrão), sem upload (arquivo "em breve", `arquivoNome` reservado). Proposta: modelo de Processo, campo de descrição/responsável e armazenamento de arquivo.
4. **"Verificar cópia impressa"** (lista expandida) omitido: função desconhecida; a validação pública só existe via QR.
5. **Botões do cabeçalho do Detalhe** (3, sem rótulo no export): usei "Solicitar revisão" e "Cópia não controlada"; cópia controlada fica no cartão próprio (folha imprimível, não PDF com carimbo).
6. **Cartão Publicação**: "Notificar" é sempre "Sim" (a publicação sempre avisa; não há opção); só para quem gere.
7. Status padrão da lista é "em vigor" (vigentes e externos), não "todos", para manter o conceito de lista mestra; "todos" na pílula. Status exibido "Em aprovação" para revisão em tramitação.
8. Contador de Solicitações não usa os seletores da barra (a lista de solicitações também não usa).
9. Alvos de toque de 44 px; tabelas rolam por dentro do cartão no celular (página sem rolagem horizontal).

## Resultados
- `tsc --noEmit`: limpo. `npm run lint`: 0 erros (32 avisos já existentes).
- Vitest (banco `docui_teste`, 5433): 431/431 (inclui `tests/documentos-front.db.test.ts`, 13 testes: contadores sem documento de unidade alheia, rascunho nem outra empresa; leituras e solicitações; filtros da URL; CSV; rotas 401/403; auditoria sem texto livre; menu por papel; Meus documentos; tramitação). Depois dos ajustes finais, reexecutados só os testes de documentos e navegação (29/29).
- Playwright (banco `docui_e2e_teste`; o nome precisa terminar em `_teste`): 24/24, incluindo `mobile.spec` a 390 px com as rotas novas. e2e de documentos/ciência ajustados ao novo formulário. Conferido visualmente a 390, 768 e 1440 px.
- WCAG: `aria-current`, regiões de rolagem focáveis com caption, selo sempre com texto, ponto de vencida com texto para leitor, foco visível, prévia do código em `aria-live`, campos do Novo não controlados (escolha antes da hidratação não se perde).
