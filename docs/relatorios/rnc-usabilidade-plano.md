# RNC: Pacote 1 de usabilidade — tela de hoje e plano

Base: `/home/user/vigen-novo` (main, HEAD 9155e37), só leitura. Nada de código foi alterado.
Arquivo principal: `src/app/(logado)/rnc/[id]/page.tsx` (702 linhas). Actions: `src/app/(logado)/rnc/acoes.ts`. Permissões e dados: `obterRnc` em `src/servidor/rnc.ts` (~l.1010-1065). Faixa "Feito." e `?ok=`: `executarEVoltar` em `src/app/componentes/erros.ts`.
Capturas: app copiado para a pasta de trabalho, banco `rncux_teste` com o seed de demonstração (dados fictícios), 1440 px e 390 px, escala 2. O banco foi apagado e o servidor parado. Nenhum acesso à produção. As RNCs do seed fazem o papel da RNC-0020/AC-0049. Para o estado "todas concluídas" concluí as ações abertas da RNC-0011 do seed (só no banco de teste).

Legenda: [Certo] = confirmado no código/captura; [Provável] = inferido; [Chutando] = estimativa.

## 1. Tela de hoje

Estrutura (todas [Certo], page.tsx): cabeçalho (título, linha de dados, selo de status, botões em `acoesTopo` l.393), trilha `EtapasRnc`, erro (l.396), faixa "Feito." (l.397), aviso de cancelamento pendente (l.398), abas Resumo / Causa raiz / Plano de ação / Eficácia / Histórico (l.409), cartão "Próximo passo" à direita (l.695-698; no celular o CSS o sobe para baixo do cabeçalho). A aba padrão depende do status (l.360-365): em tratamento abre Causa raiz (ou Plano, sem eficácia), ações em andamento abre Plano, aguardando eficácia abre Eficácia, o resto abre Resumo.

### O que aparece em cada status (usuário com Qualidade + Gestor do SGI)

| Status | Botões no cabeçalho (l.393) | Texto do "Próximo passo" (l.316-357) | Outros formulários |
|---|---|---|---|
| Registrada | "Assumir o tratamento" (l.129, só sem tratador) + "Iniciar análise crítica" (l.165) | "Ainda sem tratador." / "Tratador: X" + formulário "Definir tratador" com botão próprio (l.133-143) | nenhum |
| Em análise crítica | nenhum | o formulário de decisão inteiro (l.169-184): Decisão, Justificativa e Descrição da correção sempre visíveis, "Registrar decisão" | nenhum |
| Em tratamento | "Cobrar responsáveis" se houver ação aberta (l.151) | "Registre a causa raiz e crie as ações no plano de ação." (l.330-333), sempre o mesmo | Causa raiz na aba, Nova ação na aba Plano |
| Ações em andamento | "Cobrar responsáveis" (com abertas) ou "Enviar para verificação" (desabilitado com abertas, link para a aba Eficácia sem abertas) (l.154-160) | "Acompanhe as ações ... (N em aberto). Quando todas terminarem, programe a avaliação na aba Eficácia." (l.338-343), sempre igual | Programar eficácia na aba Eficácia |
| Aguardando eficácia | nenhum | "Registre a avaliação na aba Eficácia." (l.345-346) | Avaliar / Remarcar / Antecipar na aba Eficácia |
| Finais | nenhum | status + justificativa ou "Sem pendências." (l.350-356) | |

Capturas (1440 / 390):

- Registrada (RNC-0001): [1440](../mockups/rnc-usabilidade/01-registrada-1440.png) · [390](../mockups/rnc-usabilidade/01-registrada-390.png). Resumo da RNC-0002: [1440](../mockups/rnc-usabilidade/11-registrada-aba-resumo-gestor-1440.png) · [390](../mockups/rnc-usabilidade/11-registrada-aba-resumo-gestor-390.png)
- Em análise crítica (RNC-0004): [1440](../mockups/rnc-usabilidade/02-analise-critica-1440.png) · [390](../mockups/rnc-usabilidade/02-analise-critica-390.png)
- Em tratamento sem causa raiz (RNC-0009): [1440](../mockups/rnc-usabilidade/03-tratamento-sem-causa-raiz-1440.png) · [390](../mockups/rnc-usabilidade/03-tratamento-sem-causa-raiz-390.png)
- Em tratamento, causa raiz salva, 0 ações (RNC-0008): [1440](../mockups/rnc-usabilidade/04-tratamento-causa-raiz-salva-0-acoes-1440.png) · [390](../mockups/rnc-usabilidade/04-tratamento-causa-raiz-salva-0-acoes-390.png); resumo: [1440](../mockups/rnc-usabilidade/05-tratamento-causa-raiz-salva-aba-resumo-1440.png) · [390](../mockups/rnc-usabilidade/05-tratamento-causa-raiz-salva-aba-resumo-390.png); aba Causa raiz: [1440](../mockups/rnc-usabilidade/12-aba-causa-formulario-1440.png) · [390](../mockups/rnc-usabilidade/12-aba-causa-formulario-390.png)
- Faixa "Feito." (RNC-0008, `?ok=1`): [1440](../mockups/rnc-usabilidade/10-faixa-feito-1440.png) · [390](../mockups/rnc-usabilidade/10-faixa-feito-390.png)
- Com ação aberta (RNC-0010): [1440](../mockups/rnc-usabilidade/06-acoes-com-acao-aberta-1440.png) · [390](../mockups/rnc-usabilidade/06-acoes-com-acao-aberta-390.png); Resumo com todos os formulários: [1440](../mockups/rnc-usabilidade/09-aba-resumo-mais-formularios-1440.png) · [390](../mockups/rnc-usabilidade/09-aba-resumo-mais-formularios-390.png)
- Todas as ações concluídas (RNC-0011): [1440](../mockups/rnc-usabilidade/07-acoes-todas-concluidas-1440.png) · [390](../mockups/rnc-usabilidade/07-acoes-todas-concluidas-390.png). A captura mostra "(0 em aberto). Quando todas terminarem..." com o botão "Enviar para verificação" já habilitado no topo.
- Aguardando eficácia (RNC-0013): [1440](../mockups/rnc-usabilidade/08-aguardando-eficacia-1440.png) · [390](../mockups/rnc-usabilidade/08-aguardando-eficacia-390.png)

### Problemas confirmados (itens 1 a 6)

1. **Próximo passo ignora o estado real.** [Certo]
   - O ramo `EM_TRATAMENTO` (l.329-336) só testa se existem os formulários (`formCausa || formAcao`) e mostra sempre "Registre a causa raiz e crie as ações". Nunca lê `r.causaRaiz` nem `acoes.length`. Prova na captura 04.
   - O ramo `ACOES_EM_ANDAMENTO` (l.337-343) imprime `abertas` mas o texto "Quando todas terminarem" é fixo, mesmo com `abertas === 0`. Prova na captura 07.
   - O código também usa `abertas` (l.120, conta só PENDENTE/EM_ANDAMENTO) e `acoesAbertas` do serviço (mesma conta). Há duplicação, e a lógica está embutida no JSX, sem teste possível.
2. **Vários botões principais.** [Certo]
   - O cabeçalho agrupa `formAssumir`, `formIniciar`, `formCobrar` e `botaoVerificar` (l.393).
   - "Definir tratador" fica no quadro com botão próprio (l.142). Em Registrada há três ações concorrentes: "Assumir", "Iniciar análise" e "Definir tratador".
   - O botão desativado "Enviar para verificação" só tem `title` (l.156), invisível no celular e para leitor de tela. Não há motivo escrito ao lado.
3. **Análise crítica mostra tudo.** [Certo]
   - O formulário (l.169-184) exibe sempre Justificativa e Descrição da correção. Os rótulos explicam "obrigatória se...", mas os dois campos ficam visíveis.
   - O servidor (`decidirAnaliseCritica`, rnc.ts l.454-457) já exige Justificativa só para IMPROCEDENTE e Descrição só para ENCERRADA_COM_CORRECAO. A regra de negócio já existe, falta só mostrar/esconder campos.
4. **Faixa "Feito." genérica.** [Certo]
   - `executarEVoltar` redireciona com `?ok=1` (erros.ts, parâmetro `ok` padrão "1").
   - A página mostra `<p role="status">Feito.</p>` (l.87 e l.397) e a faixa fica até a próxima navegação, sem sumir.
   - Já existe um mecanismo para `ok` personalizado (`ok` aceita string ou função do resultado). Quase nenhuma action o usa.
   - Testes existentes dependem de `?ok=1` e do texto "Feito." (e2e/auditorias.spec.ts l.130 e l.151; treinamentos, usuarios etc., módulos diferentes). Em RNC o `rnc.spec.ts` não usa "Feito.". Isso é um risco de regressão.
5. **Resumo cheio de edição.** [Certo]
   - A aba Resumo (l.415-577) mistura leitura com: "Incluir apontamento" (l.461-482), formulário de Reincidência (l.483-494), "Incluir participante" (l.501-512), "Subir confidencialidade" (l.516-529), decidir/retirar cancelamento (l.532-559) e "Pedir o cancelamento" (l.561-575).
   - Não existe menu "Mais ações" hoje.
6. **Causa raiz.** [Certo]
   - O formulário já vem aberto, mesmo com causa salva, mostrando: banner verde "Causa raiz definida" (l.582-587), análise registrada (l.588-593) e depois o formulário com um segundo título "Causa raiz" (`<h3>` l.190, abaixo do `<h2>` l.581). Isso gera três repetições do mesmo conteúdo (captura 04).
   - Os porquês já têm `rows={2}` (l.201), mas o CSS global dos textareas dá altura maior (visível na captura, cerca de 3-4 linhas) e não cresce ao digitar. Preciso confirmar no CSS de `estilo.module.css` [Provável].
   - Há um teste e2e dedicado ("5 porquês", `e2e/rnc.spec.ts` l.122) que preenche os campos. Vai quebrar se o formulário passar a abrir só após clicar em "Editar".

Pontos de reuso: `bannerCausa` em `src/app/componentes/estilo.module.css`; `EtapasRnc` e `Selo` na própria pasta de componentes. Já existem `<details className={e.secao}>` na página para seções recolhíveis, que podem ser base do "Mais ações".

## 2. Plano por item

### Função pura nova: `proximoPassoRnc` (item 1)

Arquivo novo sugerido: `src/app/(logado)/rnc/[id]/proximo-passo.ts` (ou `src/servidor/rnc-proximo-passo.ts`; ver dúvida 9). Sem I/O, sem React. Entrada:

`{ status, comEficacia, temCausaRaiz, totalAcoes, acoesAbertas, podeTratar, podeProgramarEficacia, ... }`

Saída: `{ mensagem, botao?: { rotulo, alvo: "acao" | "aba"|..., aba? }, desativado?: { motivo } }`.

| Status | Causa raiz salva? | Ações (total/abertas) | Mensagem | Botão principal |
|---|---|---|---|---|
| Registrada | n/a | n/a, sem tratador | "Defina quem vai tratar esta RNC." | "Definir tratador" (com opção "Eu mesmo") |
| Registrada | n/a | n/a, com tratador | "O tratador ainda não iniciou a análise crítica." | "Iniciar análise crítica" (se pode tratar); senão só a mensagem |
| Em análise crítica | n/a | n/a | "Decida: seguir para tratamento, improcedente ou encerrar com correção." | "Registrar decisão" (formulário do item 3) |
| Em tratamento (com eficácia) | não | 0 | "Registre a causa raiz." | "Registrar causa raiz" |
| Em tratamento (com eficácia) | sim | 0 | "Crie a primeira ação." | "Criar ação" |
| Em tratamento (com eficácia) | não | >=1 | "Registre a causa raiz." (ação sem causa só é possível se Correção/Preventiva) | "Registrar causa raiz" |
| Em tratamento (com eficácia) | sim | >=1 aberta | "Acompanhe as N ações abertas." | "Cobrar responsáveis" |
| Em tratamento (sem eficácia: Observação/Oportunidade) | n/a | 0 | "Crie a primeira ação." | "Criar ação" |
| Em tratamento (sem eficácia) | n/a | >=1 aberta | "Acompanhe as N ações abertas." | "Cobrar responsáveis" |
| Ações em andamento | não | >=1 aberta | "Registre a causa raiz e acompanhe as N ações abertas." (ver dúvida 6) | "Cobrar responsáveis" |
| Ações em andamento | sim | >=1 aberta | "Acompanhe as N ações abertas." | "Cobrar responsáveis"; e "Programar eficácia" desativada com o motivo "Conclua ou cancele as N ações abertas." |
| Ações em andamento | sim | 0 abertas (todas encerradas) | "Todas as ações foram concluídas. Programe a eficácia." | "Programar eficácia" |
| Ações em andamento (sem eficácia) | n/a | 0 abertas | "Todas as ações foram encerradas; o registro encerra sozinho." | nenhum |
| Aguardando eficácia | n/a | n/a | "Avalie a eficácia (programada para DD/MM)." | "Avaliar eficácia" (ou, se não pode, só a mensagem; antes da data: "Pedir antecipação") |
| Finais | n/a | n/a | "<status>. <justificativa>" | nenhum |

[Provável] Para as linhas com ação sem causa raiz: a regra do servidor impede "Corretiva" sem causa (page.tsx l.219), mas permite Correção. Preciso do Eric para a prioridade (dúvida 6).
O estado "Em tratamento + causa + >=1 ação" na realidade já vira "Ações em andamento" no servidor (rnc.ts l.588, ao criar a primeira ação), então essa combinação só existe por pouco tempo. [Certo]

Os testes de unidade cobrem as combinações acima (status x causa x abertas, com e sem eficácia, com e sem permissão).

### Item 1 — Próximo passo do estado real
- O que muda: l.316-357 de page.tsx passam a chamar `proximoPassoRnc`. O quadro mostra a mensagem, e o botão correspondente (item 2).
- Arquivos: `page.tsx`, a função pura nova, teste vitest novo (`tests/rnc-proximo-passo.test.ts`; os testes de `tests/` hoje são `.db.test.ts` com banco; este seria puro, rápido).
- Risco: `e2e/rnc.spec.ts` l.3 ("Próximo passo muda conforme quem olha") e l.243 usam o texto/região; revisar [Provável].

### Item 2 — Um botão principal por etapa, no quadro
- O que muda: remover `acoesTopo` do cabeçalho (l.393); o quadro "Próximo passo" recebe o botão principal. "Assumir" some como botão e vira a opção "Eu mesmo" no select do formulário "Definir tratador", que chama `assumir` quando escolhida (ou envia o próprio id; ver dúvida 1, pois a regra de permissão de `assumirTratamento` é diferente: Gestor do SGI, Qualidade ou Diretoria, e só sem tratador; `definirTratador` exige Gestor do SGI, rnc.ts l.420 e `pode.definirTratador`). O botão desativado ganha texto visível ao lado, não só `title`.
- Arquivos: `page.tsx` (blocos l.124-167), `acoes.ts` (talvez uma action que aceite "eu mesmo" e chame `assumirTratamento`; sem mudar o serviço), CSS do quadro.
- Risco: quem tem permissão de `assumir` mas não de `definirTratador` (Qualidade/Diretoria) hoje vê só "Assumir" e deixaria de ter a opção se o formulário continuar condicionado a `pode.definirTratador`. É preciso um formulário "Definir tratador" para quem só pode assumir, com a única opção "Eu mesmo". [Certo]

### Item 3 — Análise crítica
- O que muda: "Seguir para tratamento" sem campo extra; "Improcedente" mostra só Justificativa (required); "Encerrar com correção" mostra só Descrição da correção (required). Sem JS, usando radio buttons com `:has(:checked)` no CSS, ou um pequeno componente cliente. Preferir a opção sem JS por causa das regras de acessibilidade e do teste de hidratação (`e2e/hidratacao.spec.ts`). [Provável]
- Arquivos: `page.tsx` (l.169-184), CSS. A action `decidirAnalise` continua igual: o servidor já valida.
- Risco: com campos escondidos por CSS, o navegador não valida `required` de campo oculto (display:none) mas valida o visível; o servidor ainda é a barreira final. Teste e2e para as três decisões.

### Item 4 — Toast
- O que muda: no sucesso, cada action passa uma mensagem específica no parâmetro `ok` (hoje `executarEVoltar(destino, op, ok)` já aceita), por exemplo `?ok=causa-raiz-salva` ou texto codificado. O toast (componente cliente pequeno, `role="status"`, some em ~5 s, não rouba foco) lê isso e remove `ok` da URL. Para "Ação AC-0049 criada" a função precisa devolver o código: `criarAcaoDaRnc` já retorna a ação criada [Provável; confirmar], e `ok` aceita função do resultado.
- Arquivos: `erros.ts` (o formato do `ok` passa de "1" para um texto), `page.tsx` l.87 e l.397, `acoes.ts` (uma mensagem por action), componente novo `Toast`, CSS (`prefers-reduced-motion`).
- Risco: o texto vai na URL (`?ok=...`). Para evitar que um link forjado exiba mensagem arbitrária (o projeto trata erro assim por cookie, erros.ts), usar chaves fixas (`ok=causa_raiz`) mapeadas para textos no servidor, e o código da ação em campo separado ou cookie curto. Isso mantém o princípio do projeto. Os testes e2e de outros módulos que esperam "Feito." e `?ok=1` não podem quebrar: só RNC muda; `auditorias.spec.ts` l.130 e l.151 esperam `/rnc/<id>?ok=1` e "Feito." após uma ação ligada a RNC, então precisam ser revistos. [Certo]

### Item 5 — Resumo somente leitura e "Mais ações"
- O que muda: a aba Resumo fica só com dados. Os formulários de Incluir apontamento, Reincidência, Participante, Subir confidencialidade e Pedir cancelamento vão para um menu/seção "Mais ações" (por exemplo `<details>` ou menu de botão, com os formulários dentro), com "Pedir cancelamento" por último e em vermelho (texto + ícone, não só cor). Decidir/retirar cancelamento: continuam visíveis enquanto houver pedido pendente (precisam de atenção; ver dúvida 5).
- Arquivos: `page.tsx` (l.461-575), CSS, possivelmente componente `MaisAcoes` novo.
- Risco: o ponto de menor impacto em regra de negócio; maior em teste, pois `rnc.spec.ts` e `auditorias.spec.ts` clicam nesses formulários. Verificar `e2e/rnc.spec.ts` e `tests/rnc-navegacao-ajustes.db.test.ts`. O vermelho precisa de contraste 4,5:1 (token de perigo do `base.css` [Provável]).

### Item 6 — Causa raiz
- O que muda: com causa salva, mostrar só o resultado (método, porquês, conclusão) e um botão "Editar" que abre o formulário (`<details>` sem JS ou `?editar=1`). Um título só (remover o `<h3>` l.190 e o banner redundante l.582-587). Porquês com 2 linhas que crescem ao digitar (`field-sizing: content` no CSS com `min-height` de 2 linhas; navegadores sem suporte caem para 2 linhas fixas com rolagem [Provável]).
- Arquivos: `page.tsx` (l.186-207 e l.579-603), CSS (`estilo.module.css`).
- Risco: o e2e "5 porquês" (rnc.spec.ts l.122) precisa clicar em "Editar" quando já houver causa; em RNC nova (sem causa) o formulário abre direto. Mantém a regra de que `formCausa` só aparece com `pode.registrarCausaRaiz`.

## 3. Testes

**Unidade (vitest, sem banco):** `tests/rnc-proximo-passo.test.ts`, uma linha por combinação da tabela (status x causa x abertas x com/sem eficácia x pode tratar). Pode usar `it.each`.

**Playwright, percurso completo** (novo arquivo `e2e/rnc-fluxo.spec.ts` ou dentro de `rnc.spec.ts`): Registrada -> definir tratador (Eu mesmo) -> iniciar análise -> decidir (Seguir para tratamento) -> causa raiz -> criar ação -> concluir ação -> programar eficácia -> Aguardando eficácia. Em cada etapa conferir:

1. há exatamente um botão principal no quadro "Próximo passo" (`getByRole("region", { name: /Próximo passo/ }).getByRole("button")`);
2. a mensagem do quadro é a da tabela;
3. o toast específico ("Causa raiz salva", "Ação AC-NNNN criada" etc.) aparece com `role="status"` e some em cerca de 6 s.

Também: testes para as três decisões da análise crítica (campo certo visível e obrigatório) e para "Mais ações" (Pedir cancelamento por último). Os e2e existentes que citam "Feito." em RNC, ou clicam em formulários do Resumo, devem ser ajustados no mesmo commit. O e2e só roda com `DATABASE_URL_E2E` em banco `_teste` (e2e/apoio/banco.ts) e precisa de `next build` (cerca de 5 min de timeout no config); [Certo].

## 4. Ordem e esforço

| # | Fatia | Esforço |
|---|---|---|
| 1 | Função pura `proximoPassoRnc` + teste unitário + trocar o texto do quadro (item 1) | 0,5 dia [Provável] |
| 2 | Toast (item 4) | 0,5 a 1 dia [Provável] |
| 3 | Análise crítica (item 3) | 0,25 dia [Provável] |
| 4 | Causa raiz (item 6) | 0,5 dia [Provável] |
| 5 | Botão principal único e "Eu mesmo" (item 2), depende da fatia 1 | 1 dia [Chutando] |
| 6 | Resumo somente leitura e "Mais ações" (item 5) | 0,5 a 1 dia [Provável] |
| 7 | Playwright do percurso + ajustes dos e2e antigos | 1 dia [Chutando] |

Sugestão de entrega: 1 -> 3 -> 4 -> 2 -> 5 -> 6 -> 7, cada fatia com seus testes e relatório. Sem mudança de schema, serviços ou permissões (só ajustes de UI e actions). Rodar `npx tsc --noEmit`, `npx eslint`, `npm test` e e2e antes de cada entrega.

## 5. Dúvidas de produto/UX para o Eric

1. **"Eu mesmo" em "Definir tratador".** Hoje "Assumir" é permitido a Qualidade/Diretoria/Gestor do SGI e "Definir tratador" só ao Gestor do SGI. Quem só pode assumir (Qualidade, Diretoria) deve ver "Definir tratador" com a única opção "Eu mesmo"? [Provável que seja isso]
2. **Já existe tratador.** Em Registrada com tratador definido, o que mostrar? Opções: esconder "Definir tratador" e deixar um link "Trocar tratador" em Mais ações (só Gestor do SGI), ou manter o formulário. [Chutando: link em Mais ações]
3. **Pessoa que não pode assumir** (ex.: Usuário comum ou Gestor de área): quadro só com mensagem "Aguardando o tratador..." sem botão? Ou mostrar o botão desativado com o motivo ("Só Qualidade, Diretoria ou Gestor do SGI podem assumir")? [Provável: só mensagem, mais o motivo para quem tem o botão desativado por regra, não por papel]
4. **Toast no celular:** parte superior (abaixo da barra) ou inferior (sobre a barra de navegação do navegador)? No celular a faixa de alvo de toque de 44 px e o teclado aberto podem cobrir o rodapé. [Chutando: parte superior, largura total]
5. **Decidir ou retirar cancelamento** (quando há pedido): continua visível no Resumo (decisão pendente) ou também vai para "Mais ações"? E o aviso amarelo do cabeçalho segue? [Provável: manter o aviso e um botão no quadro Próximo passo para o Gestor do SGI]
6. **Em tratamento com ação criada, mas sem causa raiz** (ação do tipo Correção): o próximo passo prioriza "Registre a causa raiz" mesmo havendo ações abertas? [Provável: sim, mensagem "Registre a causa raiz" e o botão de cobrança vira secundário]
7. **Programar eficácia com ações todas canceladas:** a mensagem "Todas as ações foram concluídas" não serve; usar "Todas as ações foram encerradas"? (o formulário já exige justificativa nesse caso, page.tsx l.251). [Provável]
8. **Toast com "Ação AC-0049 criada":** aceitável levar o código na mensagem via cookie curto (como o erro), em vez da URL? [Provável]
9. **Onde fica a função pura:** `src/servidor/` (testável junto com `obterRnc`, que poderia até devolver o passo pronto) ou ao lado da página? Mexer em `obterRnc` é mudança de serviço e passaria pelo `agente-arquitetura-dados`. [Chutando: ao lado da página]
10. **"Editar" da causa raiz:** `<details>` (sem JS) ou `?editar=1` na URL? O segundo permite link direto e testa melhor; o primeiro perde o rascunho ao navegar. [Chutando: `?editar=1`]

## Observações de método

- A cópia do repositório com `.next` e `node_modules` ficou em área temporária, fora de `/home/user/vigen-novo`. `git status` do repositório original ficou limpo.
- O seed de demonstração usa o e-mail fictício `visitante@teste.invalid` e a sessão foi criada direto no banco de teste (mesma regra do e2e). Nenhum e-mail saiu.
- As capturas ficam em `/home/user/Vigen/docs/mockups/rnc-usabilidade/` (24 arquivos).
