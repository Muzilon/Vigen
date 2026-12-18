# RNC pacote 4 - Nova RNC, eficácia e navegação: retrato e plano (working tree /home/user/vigen-novo, sem commit)

## Retrato do estado atual
- Título: não existe coluna. Lista, H1 e reincidência usam a descrição cortada (`curta()` / `slice(0, 90)`). Tabela `Rnc` sem trigger de UPDATE (só trigger de INSERT `rnc_unidade_padrao`); CHECKs relevantes: `rnc_campos_obrigatorios` (descrição não vazia fora do rascunho), `rnc_descricao_limite` (<= 1000). A migração de backfill do projeto (`20261215180000`) faz UPDATE em massa sem tocar `versao` nem Historico: seguiremos o mesmo.
- `/rnc/nova`: `CamposRnc` (formulario.tsx) com ordem Categoria, Origem, Descrição, Tipo, Gravidade, Área, Classificação, Confidencialidade, Documento, Requisito legal; obrigatórios só com `required` do navegador; erro vem por cookie (`lerErro`) e perde o digitado; botões "Salvar rascunho" e "Emitir" no fim do formulário. O mesmo `CamposRnc` serve a edição do rascunho (`/rnc/[id]`).
- Aba Eficácia (`rnc/[id]/page.tsx`): "Programar" tem data em branco (regra 30 dias a 1 ano após `acoesEncerradasEm`, validada em `programarAvaliacaoEficacia`); "Avaliar eficácia" abre direto (`pode.avaliarEficacia`, que já considera a data programada); cabeçalho "Eficácia (0 avaliações)" + "Nenhuma avaliação" repetem a mesma informação.
- Menu lateral (`casca-menu.tsx` + `estilo.module.css`): trilho de 64 px só com ícones que expande por cima do conteúdo no hover/foco (>= 720 px); no celular vira gaveta pelo botão "Menu" e há o ícone "Módulos" na barra. Permissões vêm de `modulosDaPessoa` (navegacao.ts), que já filtra itens por papel/unidade.
- `/inicio`: cartões de resumo no topo, grade de ações/avisos e **Módulos só no fim**; o cartão "Aguardando minha decisão" mostra "Toque para decidir.".
- Login/empresa (`entrar/empresa/page.tsx`): `<ul>` com bolinhas e botões de larguras diferentes.

## Plano em entregas
- 4A: coluna `titulo` (migração aditiva + backfill + CHECK), "Tipo" vira "Sistema" nos textos (coluna `tipo` não muda), título em H1/lista/reincidência/avisos/e-mails/CSV/busca/plano de ação/painéis; aviso de troca de tratador inclui o título.
- 4B: formulário Nova RNC (obrigatórios, validação própria com `useActionState`, contador, barra fixa, nova ordem, "Mais detalhes").
- 4C: eficácia com botões 30/60/90 dias/6 meses/1 ano (90 padrão), "Avaliar antes da data" e remoção da repetição.
- 4D: barra inferior no celular (<= 640 px), menu lateral com texto (aberto por padrão no desktop, recolhível), módulos no topo do Início, "Ver pendências", tela de empresa no login.
- Testes: unitários (título, datas rápidas), db (migração do título em banco novo, consultas), Playwright (erros juntos, botão 90 dias, limite 120, barra em 390 px).
