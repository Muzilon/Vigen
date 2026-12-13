# Papéis, permissões e estados da Fase 1

**Estado:** validado pelo Eric em 05/10/2026, salvo o que estiver marcado **[Proposta]**. Base: docs 08, 09 e 10.
**Para que serve:** é a regra que o código segue. O que não estiver aqui, o agente que escrever o código não pode inventar: pergunta ao Eric.

## 1. Papéis (fixos na Fase 1)

Uma pessoa pode ter mais de um papel. O administrador atribui os papéis. Papéis personalizados ficam para depois da Fase 1.

| Papel | Para quem | Resumo |
|---|---|---|
| Administrador | TI ou responsável pelo sistema na empresa | Configura: usuários, papéis, áreas, unidades, listas, feriados, parâmetros, glossário. **Não vê conteúdo confidencial só por ser administrador** |
| Diretoria | CEO, COO, CFO e demais diretores | Vê todas as áreas; edita com as mesmas permissões da Qualidade; não configura o sistema |
| Gestor do SGI | Coordenação ou gerência do SGI | Aprova, define tratador, vê tudo do SGI, inclusive confidencial |
| Qualidade | Analistas do SGI | Elabora documentos, trata RNC, acompanha ações |
| Gestor de área | Gestores das áreas | Aprova o que é da sua área, recebe avisos da área, vê as ações da área |
| Usuário | Todos | Executa as próprias ações, consulta documentos, dá ciência e faz o micro-quiz |

**Regras dos papéis:**
- **Diretoria [Decidido]:** nas matrizes do §3, tem as permissões da coluna Qualidade e a visão de todas as áreas. **[Decidido]** Não vê o nível Confidencial, salvo se nomeada no registro: uma denúncia que envolve um diretor não pode ficar visível a ele.
- A empresa precisa ter pelo menos um Gestor do SGI. O sistema bloqueia remover o último.
- Gestor de área vale para a área (ou áreas) que o administrador indicar, não para a empresa toda.
- **Permissão extra «Pode registrar RNC»:** o administrador liga por pessoa. Vem ligada para Qualidade, Gestor do SGI e Gestor de área.

## 2. Confidencialidade

| Nível | Quem vê | Exemplo |
|---|---|---|
| Interno (padrão) | Todos da empresa | Ação de melhoria comum |
| Restrito | Envolvidos (responsável, participantes, gestor da área), Qualidade e Gestor do SGI | RNC de reclamação de cliente |
| Confidencial | Só as pessoas nomeadas no registro e o Gestor do SGI | Compliance, assédio, incidente com dado de saúde |

- Ações herdam o nível da origem. O nível só pode subir na ação, nunca baixar.
- Quem pode mudar o nível: Gestor do SGI. Fica no histórico.
- Busca, listas, contadores, notificações e exportações respeitam o nível. Um registro confidencial não aparece nem como contagem para quem não pode vê-lo.

## 3. Matriz de permissões

Legenda: ✓ pode; **área** = só da própria área; **próprio** = só o que é dele; **env.** = só se for envolvido; — não pode.

### 3.1 Plano de Ação

| Ação | Adm. | Gestor SGI | Qualidade | Gestor área | Usuário |
|---|---|---|---|---|---|
| Ver «Minhas ações» | próprio | ✓ | ✓ | ✓ | ✓ |
| Ver «Todas» (respeitando confidencialidade) | — | ✓ | ✓ | ✓ | ✓ |
| Criar ação manual | — | ✓ | ✓ | — | — |
| Trocar responsável | — | ✓ | ✓ | — | — |
| Atualizar andamento e anexar evidência | — | ✓ | ✓ | próprio | próprio |
| Pedir reprogramação | — | ✓ | ✓ | área | próprio |
| Aprovar reprogramação | — | ✓ (nunca a própria se houver outro) | — | — | — |
| Concluir (com ou sem evidência) | — | ✓ | ✓ | próprio | próprio |
| Verificar eficácia da ação | — | ✓ | ✓ | — | — |
| Cancelar (com justificativa) | — | ✓ | — | — | — |

### 3.2 RNC

| Ação | Adm. | Gestor SGI | Qualidade | Gestor área | Usuário |
|---|---|---|---|---|---|
| Registrar | — | ✓ | ✓ | ✓ | se tiver a permissão extra |
| Ver | — | ✓ | ✓ | env. ou área | env. |
| Definir tratador | — | ✓ | — | — | — |
| Assumir tratamento (sem tratador definido) | — | ✓ | ✓ | — | — |
| Análise crítica (elaborar e decidir) | — | ✓ | tratador | — | — |
| Incluir participantes da análise | — | ✓ | tratador | — | — |
| Causa raiz e plano de ações | — | ✓ | tratador | — | — |
| Programar avaliação de eficácia | — | ✓ | tratador | — | — |
| Avaliar eficácia da RNC | — | ✓ | ✓ (com permissão de tratar) | — | — |
| Cancelar (com justificativa) | — | ✓ | — | — | — |

### 3.3 Documentos

| Ação | Adm. | Gestor SGI | Qualidade | Gestor área | Usuário |
|---|---|---|---|---|---|
| Ver lista mestra (só ativos e externos) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ver «Em elaboração» e «Em tramitação» | — | ✓ | ✓ | — | — |
| Solicitar documento novo ou revisão | — | ✓ | ✓ | ✓ | ✓ |
| Analisar a solicitação (aceitar, definindo o código, ou recusar com motivo) | — | ✓ | ✓ | — | — |
| Criar documento e iniciar revisão | — | ✓ | ✓ | — | — |
| Escolher revisores e aprovadores (até 4 níveis) | — | ✓ | ✓ | — | — |
| Aprovar (nível escolhido) | — | se escolhido | se escolhido | se escolhido | se escolhido |
| Aprovar último nível (fixo) | — | ✓ | — | ✓ (da área do documento) | — |
| Publicar | — | ✓ | ✓ | — | — |
| Escrever perguntas do micro-quiz | — | ✓ | ✓ | — | — |
| Dar ciência e responder o quiz | — | ✓ | ✓ | ✓ | ✓ (se do público) |
| Pedir obsolescência ou cancelamento | — | ✓ | ✓ | — | — |
| Cadastrar documento externo | — | ✓ | ✓ | — | — |
| Imprimir (marca «cópia não controlada», registrado) | ✓ | ✓ | ✓ | ✓ | ✓ |

## 4. Estados

### 4.1 Plano de Ação

| Estado | Quem vê | Sai para |
|---|---|---|
| Pendente | conforme §3.1 | Em andamento, Cancelada |
| Em andamento | conforme §3.1 | Concluída, Cancelada |
| Concluída | conforme §3.1 | (fim; ou Em andamento, se a eficácia da ação reprovar) |
| Cancelada | conforme §3.1 | (fim) |

Marcadores que não são estado: «Vencida» (calculado), «Reprogramação em aprovação», «Concluída sem evidência», «Eficácia pendente».

### 4.2 RNC

| Estado | Sai para |
|---|---|
| Registrada | Em análise crítica, Cancelada |
| Em análise crítica | Improcedente; Encerrada com correção; Em tratamento |
| Em tratamento (causa raiz e plano) | Ações em andamento |
| Ações em andamento | Aguardando eficácia (quando a última ação conclui e a data é programada) |
| Aguardando eficácia | Encerrada eficaz; Em tratamento (não eficaz: novo ciclo, histórico guarda o anterior) |
| Improcedente, Encerrada com correção, Encerrada eficaz, Cancelada | (fim) |

### 4.3 Documentos

| Estado | Quem vê | Sai para |
|---|---|---|
| Solicitado | Quem pediu, Qualidade e Gestor do SGI | Em elaboração (aceito, com código); Recusado (com motivo, quem pediu é avisado) |
| Em elaboração (documento novo) | Qualidade e Gestor do SGI | Em tramitação, Cancelado |
| Em tramitação | Qualidade e Gestor do SGI | Ativo (aprovado e publicado); Em elaboração (reprovado, volta com motivo) |
| Ativo | Todos | Obsoleto (pela tramitação) |
| Ativo + revisão em tramitação | Todos veem «Ativo» e a versão vigente; Qualidade vê também a revisão | A revisão aprovada vira a nova versão ativa; a anterior vira Obsoleta |
| Obsoleto | Qualidade (padrão); a empresa pode liberar a consulta para todos | (fim) |
| Cancelado (nunca publicado) | Qualidade | (fim) |
| Externo | Todos | Externo com verificação vencida (marcador), Obsoleto |

Regra: a versão em revisão nunca substitui a vigente antes da aprovação final.

## 5. Casos de borda

1. **Pessoa que sai da empresa [Decidido]:**
   - Ao inativar, o sistema avisa se ela tem ações pendentes e mostra um link para a lista dessas ações, já filtrada.
   - Na confirmação, o sistema avisa que as ações pendentes passam para o gestor da área dela.
   - Se a pessoa é o próprio gestor da área, o sistema não reatribui: só inativa o login, e a Qualidade é avisada para redistribuir.
   - As aprovações pendentes dela vão para outro Gestor do SGI (ou o administrador reatribui, se não houver).
   - **[Decidido] Usuário nunca é apagado do banco:** «excluir» na tela significa inativar. Apagar quebraria o histórico, que é só de inclusão e é evidência de auditoria. Pedido de exclusão pela LGPD é atendido anonimizando nome e e-mail, sem apagar os registros.
2. **Gestor do SGI único pede reprogramação [Decidido]:** aprova o próprio pedido; o sistema registra «sem segregação».
3. **Gestor de área do documento não existe** (área sem gestor): o último nível fica só com o Gestor do SGI, e o histórico registra o motivo.
4. **Mudança de área de uma pessoa:** as ações abertas continuam com ela; a visão «área» do novo gestor passa a incluí-las.
5. **Administrador também é Gestor do SGI:** vale a soma dos papéis; o bloqueio de confidencial do §1 é só para quem é apenas administrador.

## 6. Respostas do Eric (05/10/2026) [Decidido]

1. O administrador não vê conteúdo confidencial.
2. Só a Qualidade cria ação manual (e a Diretoria, que edita como a Qualidade).
3. Documentos obsoletos: só a Qualidade consulta por padrão; a empresa pode liberar.

## 7. Decisões de 20/10/2026 [Decidido]

1. **Diretoria vê todas as ações e NCs Restritas** (não as Confidenciais, salvo se nomeada).
2. **Transparência do SGI: todos veem a aba «Todas»**, com tudo o que é Interno, de todas as áreas — as NCs e ações ajudam outras áreas a resolver casos parecidos. Restrito continua só para envolvidos, gestor da área, Qualidade, Gestor do SGI e Diretoria; Confidencial só para envolvidos e Gestor do SGI. O padrão de cada registro é Interno.

## 8. Decisões de 18/11/2026 sobre a RNC [Decidido]

1. «Registrada → Em análise crítica»: Gestor do SGI ou o tratador; não exige tratador definido antes.
2. Causa raiz não é obrigatória antes de criar ações (contenção imediata pode vir antes).
3. Cancelar a RNC vale em qualquer estado aberto, sempre com justificativa (prevalece sobre o §4.2).
4. «Encerrada com correção» exige descrever a correção feita.
5. A Diretoria pode assumir o tratamento (edita como a Qualidade).
6. O responsável de uma ação ligada a uma RNC vira participante dela automaticamente (senão executaria sem saber o porquê, sobretudo em Confidencial).
7. O Gestor de área registra RNC de qualquer área.
8. O Administrador puro não vê RNC, nem de nível Interno (prevalece sobre o §2 para a RNC); ele configura, não trata.

## 9. Decisões de 18/11/2026 sobre a eficácia [Decidido]

1. Quem é **autorizado** (Gestor do SGI, o tratador e o gestor da área da RNC) pode avaliar a eficácia antes da data programada.
2. Quem pode avaliar mas **não é autorizado** e quer avaliar antes da data precisa pedir aprovação. O pedido vai para os autorizados daquela área (gestor da área ou qualquer outro autorizado); qualquer um deles aprova ou recusa, nunca o próprio solicitante. Aprovado, a pessoa pode avaliar antes; recusado, espera a data.
3. Os demais itens propostos em 18/11 ficam como recomendado: sem tratador, o aviso de «última ação encerrada» vai aos Gestores do SGI; a data da eficácia pode ser remarcada com justificativa; limites de 30 a 365 dias fixos; aviso «RNC encerrada» a quem registrou e ao gestor da área, só no sino; no novo ciclo, a causa raiz anterior continua como ponto de partida.
4. **[Proposta do Claude]** O sistema ainda não tem «unidade»; por ora «unidade» = área da RNC. Quando o cadastro de unidades existir, a regra passa a valer por unidade.
5. **[Proposta do Claude, aplicada]** Leitura do §3.2 «Avaliar eficácia: Qualidade ✓ (com permissão de tratar)» à luz do §9.2: Qualidade e Diretoria avaliam a eficácia **a partir da data programada** mesmo sem ser o tratador; **antes** da data, só os autorizados (§9.1) ou quem tiver pedido de antecipação aprovado. Se o Eric preferir restringir ao tratador, é um ajuste pequeno.

## 10. Decisões de 10/12/2026 [Decidido]

1. Segue o Vigen-novo com a stack atual (Prisma, login por código, chave composta por empresa, CSS Modules).
2. Códigos: RNC-0001, AC-0001; os tipos novos seguem o padrão OBS-0001 e OM-0001, cada um com numeração própria.
3. Eficácia continua de 30 a 365 dias.
4. **Rascunho:** passa a existir antes de «Registrada». Fica só no perfil de quem criou: ninguém mais vê (nem Gestor do SGI), não gera aviso e não gasta número; o código nasce na emissão.
5. Confidencialidade em 3 níveis e tratador continuam como estão.
6. **Observação (OBS) e Oportunidade de melhoria (OM):** sem análise de causa e sem eficácia; podem ter ações, marcadas como «melhoria»; encerram quando as ações terminam.
7. **Causa raiz:** 5 porquês estruturados, com texto livre como alternativa.
8. **Limites de texto:** descrição até 1.000 caracteres; análise crítica até 1.000.
9. **E-mail diário por responsável:** ações vencidas e as que vencem nos próximos 3 dias, só com código, prazo e link. **[Proposta do Claude]** substitui os avisos individuais de prazo (5 dias úteis e vencida) para não duplicar; os avisos de evento continuam.
10. Ordem: rascunho → OBS/OM → 5 porquês → e-mail diário.

## 11. Decisões de 11/12/2026 sobre Documentos [Decidido]

1. Num nível de aprovação com várias pessoas, todas precisam aprovar.
2. Sem ninguém da Qualidade ativo, a solicitação de documento avisa o Gestor do SGI.
3. Quem elaborou a revisão não pode ser revisor nem aprovador dela.
4. O aprovador deixa de ver o documento em tramitação depois de decidir; volta a ver quando ele é publicado.
5. Quando a última aprovação termina, a Qualidade (ou o Gestor do SGI, se não houver Qualidade) é avisada de que falta publicar.
6. Tipos e máscara do código: Administrador, Gestor do SGI e Qualidade (e Diretoria, que edita como a Qualidade).
7. Documento externo é cadastrado só pela Qualidade, sem solicitação.
8. Obsoletos e cancelados: Qualidade, Gestor do SGI e Diretoria.
9. **Confirmado em 13/12:** no último nível de aprovação, se quem elaborou for o único elegível, ele aprova e o histórico registra «sem segregação» (mesma lógica do §5.2).
