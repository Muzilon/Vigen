# Fatia 5 — Navegação (repo /home/user/vigen-novo)

## Entregue
- `lucide-react@1.84.0` (publicada em 29/11/2026, mais de 2 semanas); ícones com traço 1,75, pontas arredondadas, grade 24 (`src/app/componentes/icones.tsx`).
- Barra superior #0f2b34: «Vigen / módulo», seletor de Empresa do grupo (só se a empresa é grupo) e de Unidade, grade de módulos (só dentro de módulo), sino (com contagem), engrenagem (admin/config. de documentos) e avatar (nome, empresa, trocar de empresa, sair).
- Menu do módulo flutuante: 64px recolhido / 248px expandido por cima do conteúdo, `position: fixed`, centralizado (top 50%), cantos direitos 16px, ponto azul sem número, abre com hover (mouse), Tab (focus-visible) e botão-sigla (toque); fecha ao clicar num item e com Esc; rolagem interna em tela baixa (max-height 100vh-144px). No celular (<720px) vira gaveta pelo botão «Menu».
- Itens e módulos por permissão (`src/servidor/navegacao.ts`): RNC (exige Usuário no módulo, nunca admin puro), Plano de Ação (pessoa ativa), Documentos (`veAlguma`), Configurações (admin/config. de tipos). Itens: Registrar só com `podeRegistrarRnc`, Reprogramações só Gestor do SGI, Novo documento só `gereAlguma`.
- Rotas novas no módulo RNC: `/rnc/painel` e `/rnc/acoes` (ações com origem NC, mesmas regras de visibilidade do Plano de Ação). Início ganhou os módulos em quadrados.
- Painel RNC (`src/servidor/rnc-painel.ts`): KPIs (Em aberto, Sem análise de causa, Ações vencidas, Eficácia a verificar, Reincidentes, Tempo para encerrar), abertas×encerradas por mês (6 meses, com tabela de texto), status, empresa do grupo (só grupo), unidade, área, mais antigas em aberto, minhas pendências. Tudo parte de `filtroVisibilidadeRnc`/`filtroVisibilidade` dentro do tenant.
- Seletores: cookie `vigen_escopo` (httpOnly), revalidado a cada leitura contra as unidades que a pessoa vê; aplicados ao painel e à lista de RNC.
- Removidos: barra lateral antiga e `nav-link.tsx`.

## Verificação
- `npx tsc --noEmit` limpo; `npm run build` ok.
- Vitest em banco novo: 26 arquivos / 332 testes passando antes; mais `tests/navegacao.db.test.ts` (6 testes: permissões do menu, ponto de pendência, painel sem somar entre empresas, visibilidade confidencial, filtro de unidade) — todos passam.
- Sem rolagem horizontal em 1440 e 390 em /inicio, /rnc, /rnc/painel, /rnc/acoes, /plano-de-acao, /documentos, /configuracoes/usuarios.
- Screenshots: /tmp/claude-0/s/354076366291/scratchpad/fatia5/ (desktop-* e celular-*: inicio, rnc-painel-recolhido, rnc-painel-expandido, rnc-lista, plano; desktop-grade-modulos, desktop-avatar, desktop-tela-baixa-expandido). Dados fictícios.
- Achado fora do escopo: `e2e/global-setup.ts` já estava quebrado no HEAD (criarAcao exige concessão; as pessoas do setup não têm perfil). Não corrigi; os e2e não rodam.

## Autorrevisão
- Responsivo: gaveta no celular, barra quebra em 2–3 linhas sem estourar, alvos 44px, grade do painel 1/2 colunas, tabelas empilhadas. Na gaveta o botão «Menu» fica coberto; fecha pelo cabeçalho do menu, fundo ou Esc.
- Feedback/acessibilidade: aria-expanded/aria-controls, aria-current, foco visível (branco na barra), Esc devolve o foco, ponto com texto «Há pendências», gráficos com tabela equivalente, prefers-reduced-motion já global. Contraste: ponto #1d4ed8 e sigla #475569 sobre branco passam; não medi com ferramenta automática.
- Minimalista: seletores só aparecem no módulo RNC (único que os usa); engrenagem e grade somem sem permissão/sem 2 módulos.

## Pendências / decisões para o Eric
- Seletores Empresa/Unidade só filtram RNC (painel e lista); Plano de Ação e Documentos ainda não os usam (por isso ficam ocultos fora de RNC).
- Ponto azul é por módulo (aplicado no item principal), não por item: RNC = sou tratador de RNC aberta; Plano = ação aberta minha; Documentos = leitura pendente.
- Data de encerramento da RNC no painel = último registro do Histórico (não há coluna própria).
- Agregações em memória (RNCs visíveis); se o volume crescer, mover para groupBy.
- Pessoa só nomeada em RNC (sem concessão) não vê o módulo RNC no menu (segue o pedido de usar permissões).
- Configurações abre como módulo com menu próprio, fora da grade.
- docs/06-desenho-modulos.md não existe neste repo; não atualizado.
- Revisões dos agentes responsivo/feedback/minimalista não solicitadas por mim (não posso chamar agentes).

## Correções das revisões
Acessibilidade: A1 foco azul nos popovers (`.barra .popover :focus-visible`); A2 gaveta do celular é `role="dialog" aria-modal` com `inert` no resto, foco vai ao botão «Fechar» (ícone + texto) ao abrir e volta ao botão «Menu» ao fechar (Fechar, Esc ou fundo), sem fechar por blur; A3 Esc devolve o foco por ref (grade, avatar, sigla no desktop, «Menu» no celular) sem reabrir o menu; A4 link «Pular para o conteúdo» + `<main id="conteudo" tabIndex={-1}>` em todas as páginas logadas; A5 seletores com «A tela atualiza ao escolher.» (`aria-describedby`), valor controlado e foco mantido (o envio sai de `startTransition`, porque a «ação do formulário» do React limpava o campo para «Todas»); A6 número sobre cada barra e mês embaixo, encerradas em tom claro com borda; A7 barra `static` abaixo de 900px de largura ou 600px de altura; A8 sigla 12px; A9 KPIs em `<dl>`; A10 `aria-label` removidos onde há `<h2>`.
Responsivo: B1 grade `fixed` 12px/12px/64px no celular; B2 seletores empilhados < 480px; B3 menu usa a altura real da barra (`--altura-barra`, ResizeObserver): 768x700 e 1024x520 sem cobrir a barra; B4 KPIs em 720–1099 sem quebra feia (3 colunas até 1099).
Minimalista: C1 trilha «Módulo / Página», Início só com a marca; C2 anel de foco do menu com offset negativo; C3 tabela em `<details>Ver como tabela`; C4 item «Lista de RNCs»; C5 «Por unidade» oculto com unidade escolhida ou 1 unidade; C6 subtítulo só com filtro ativo; C7 «Voltar ao Início» removido.
Servidor: M1 `/rnc/acoes` aplica o escopo (`listarAcoes`/`listarMinhasAcoes` aceitam `rnc`); `/rnc`, `/rnc/painel`, `/rnc/acoes` redirecionam para `/inicio` sem Usuário em RNC e sem nome em RNC (`podeEntrarNoModuloRnc`; Administrador puro também); seletor de unidades só com Usuário em RNC; meses do gráfico no fuso da empresa (`mesNoFuso`); `revalidarEscopo` e `filtroDeEscopoRnc` extraídas para `src/servidor/escopo-puro.ts`.
Testes novos: `tests/escopo.test.ts` (6) e 6 em `tests/navegacao.db.test.ts` (só envolvidos, Restrita, ação vencida oculta, grupo/unidade estreitam painel e ações, fuso, entrada no módulo). Suíte completa em banco novo: 28 arquivos, 350 testes passando; tsc e build ok.
Screenshots (2x) em /tmp/claude-0/s/354076366291/scratchpad/fatia5/ (inclui celular com grade aberta, gaveta aberta, 768x700, 1024x520).
Fora: `.mesesNumeros` removido (números agora sobre as barras); sem config de ESLint no repo (não rodou); e2e ainda quebrado (`global-setup`).
