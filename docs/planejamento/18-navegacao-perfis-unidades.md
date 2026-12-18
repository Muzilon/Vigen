# 18 — Navegação, perfis de acesso e unidades (RASCUNHO para aprovação)

Situação: em debate com o Eric (14/12/2026). Nenhum código foi alterado por este documento.
Ele substituirá partes do doc 11 (papéis fixos) quando for aprovado.

## 1. Navegação

| Nível | Onde | O que mostra |
|---|---|---|
| Global | Barra superior fixa | Empresa atual (e troca de empresa), seletor de módulo, sino, perfil |
| Início | Centro | Indicadores dos módulos contratados; abaixo deles, os módulos em quadrados |
| Início | Lateral | Pendências de todos os módulos. Cada uma leva direto ao item, dentro do módulo, pronto para agir |
| Módulo | Lateral | Navegação interna do módulo |

Exemplo do módulo RNC na lateral:
- **Painel**: indicadores de RNC e de ações, mais as pendências do usuário. Quem é Gestor de RNC vê os números gerais.
- **Não conformidades**: a tabela. Um clique abre o detalhe.
- **Ações**: indicadores básicos e a tabela de ações. Um clique abre o detalhe da ação, com evidência e justificativa.

O conteúdo dos indicadores segue o nível da pessoa no módulo (gerencial ou pessoal).

Bloqueio conhecido: anexar evidência depende do armazenamento de arquivos (Cloudflare R2), que ainda não foi contratado.

## 2. Estrutura da empresa

Empresa → Unidades → Áreas.

- O **Corporativo** dita as regras da empresa e enxerga todas as unidades.
- Pergunta aberta: o Corporativo é também uma unidade com as próprias áreas (ver §6)?
- Os dados que já existem hoje irão para uma unidade padrão, por uma migração só aditiva.

## 3. Modelo de acesso em camadas

O acesso de uma pessoa é um conjunto de **concessões**. Cada concessão tem três partes:

- **módulo** — RNC, Documentos, Perigos e Riscos, Treinamentos…
- **nível** — Nenhum, Usuário ou Gestor.
- **escopo** — Corporativo (todas as unidades) ou uma lista de unidades.

Além das concessões, existem **atribuições avulsas**: tarefas específicas que não fazem da pessoa Gestor do módulo. Exemplo: «Controlar vencimento de documentos».

**Perfis prontos** vêm com o Vigen: Administrador, Analista da Qualidade corporativo, Analista de SST, Usuário… O administrador da empresa pode alterar qualquer perfil em detalhe.

**Exceções por pessoa** (decisão do Eric): o administrador ajusta uma pessoa específica além do perfil dela. A tela sempre mostra «Perfil X + exceções», para que a exceção fique visível na auditoria.

Exemplos:

| Pessoa | Concessões |
|---|---|
| Analista da Qualidade corporativo | Gestor em RNC e em Documentos, escopo Corporativo |
| Analista de SST da unidade A | Gestor em Perigos e Riscos e em Treinamentos, escopo unidade A; Usuário em RNC, escopo unidade A |
| Estagiário | Usuário em Documentos, mais a atribuição «Controlar vencimento de documentos» |

## 4. Regras que a configuração NÃO pode quebrar (ficam no código)

- **Separação de funções.** Quem pede não aprova, e quem trata não verifica a própria eficácia, salvo a exceção «sem segregação» do doc 11 §11.9, que fica registrada.
- **Confidencialidade.** Conteúdo restrito ou confidencial segue as regras de visibilidade, seja qual for o nível.
- **Configuração de acesso.** Só o Administrador altera perfis e concessões, e toda alteração vai para o histórico.
- **Evidência para a ISO 9001 5.3.** Os perfis e as exceções podem ser exportados como evidência de responsabilidades e autoridades.

## 5. Impacto

- Reescreve o controle de acesso de RNC, Plano de Ação e Documentos, que hoje usa papéis fixos.
- Precisa entrar antes dos próximos módulos.
- Estimativa: uma a duas semanas, com revisão de segurança pesada.
- Exige uma migração de dados: cada papel atual vira um perfil pronto equivalente, com escopo Corporativo.

## 6. Decisões do Eric (14/12/2026)

1. **O Corporativo é uma unidade, com áreas próprias.** Ele é marcado como «corporativa». Existe exatamente uma unidade corporativa por empresa.
2. **Documento do Corporativo vale para todas as unidades, por padrão.** Documento de uma unidade vale só para ela. O público do documento (doc 5b) passa a considerar a unidade.
3. **RNC em mais de uma unidade: desvio sistêmico.**
   - Toda RNC tem **uma unidade dona** e uma lista de **unidades afetadas**.
   - Quem cadastra e marca mais de uma unidade afetada recebe um aviso: «Isto parece um desvio sistêmico. Registrar no Corporativo?».
   - Se a pessoa aceita, a dona passa a ser o Corporativo, e as unidades afetadas continuam listadas.
   - Se recusa, segue como está. É a critério da empresa.
   - A RNC é visível nas unidades afetadas, sempre respeitando a confidencialidade.
4. **A mesma pessoa pode ter níveis diferentes em unidades diferentes.**
5. **Configuração por empresa: quem vê RNC e o plano de ação geral.**
   - As opções são «todos do escopo» ou «só os envolvidos».
   - Envolvidos são o autor, o tratador, os responsáveis de ação, o Gestor do escopo e quem recebeu atribuição.
   - A configuração da empresa define o padrão. O sigilo de cada RNC (Restrita ou Confidencial) só pode **restringir mais**, nunca abrir.

6. **RNC sistêmica, tudo numa RNC só (opção A).** Cada unidade afetada lança as próprias ações dentro da RNC corporativa. A causa raiz e a eficácia são únicas. Cada ação registra a unidade onde é executada.
7. **Confirmado:** a configuração «todos do escopo» nunca abre RNC Restrita ou Confidencial.

## 7. Fatias de implantação (proposta)

1. Criar a estrutura Unidade, com o Corporativo e com áreas dentro das unidades. A migração move os dados de hoje para a unidade corporativa.
2. Criar concessões (módulo, nível, escopo), atribuições, perfis prontos e exceções. Os papéis atuais são migrados para perfis equivalentes, com escopo Corporativo.
3. Reescrever a visibilidade e as permissões de RNC e do Plano de Ação: unidade dona, unidades afetadas, aviso de desvio sistêmico e configuração «todos ou só envolvidos».
4. Reescrever a visibilidade e as permissões de Documentos, com o documento corporativo valendo para todas as unidades.
5. Navegação nova: barra superior, Início com os módulos e a fila de pendências, e lateral por módulo.
6. Tela de administração dos perfis, com «Perfil + exceções» e exportação para a ISO 5.3.

Cada fatia passa por revisão de segurança e por testes em banco novo antes de ir ao ar.

## Decisões de design aprovadas (14/12/2026)

- **Ícones:** estilo único em todo o sistema: contorno (stroke) 1,75px, pontas e junções arredondadas, grade 24×24, sem preenchimento (estilo Lucide). Vale para todo ícone novo ou existente, inclusive sino, engrenagem e troca de módulo da barra superior.
- **Menu do módulo:** flutuante, centralizado na vertical à esquerda, cantos direitos arredondados (16px).
  - Encolhido (64px): sigla do módulo, um ícone por item e um ponto azul onde há pendências.
  - Expandido (248px): abre por cima do conteúdo, sem empurrar a tela. Abre ao passar o mouse, ao receber foco pelo teclado (Tab) e ao tocar (celular/tablet). Volta a encolher ao clicar num item.
- **Barra superior:** dentro de um módulo, mostra o botão de troca de módulo (grade). No Início, não mostra.
- Referência no Figma: página "Telas desktop", nó 147:3599 (tela RNC — Lista com menu encolhido, menu encolhido e menu expandido).
- **Menu encolhido:** ponto azul indica pendências, sem número (aprovado).
- **Ações:** "Ações das NC" fica dentro do módulo de Não conformidades. O Plano de Ação geral continua, com filtro de origem. Em Configurações, o administrador define quais origens o Plano de Ação mostra por padrão (ex.: gestão de mudanças, perigos e riscos, ameaças e oportunidades), podendo deixar as de NC fora. Uma ação vencida sempre aparece em "Minhas pendências" do Início, qualquer que seja a origem.
- **Grupo de empresas (aprovado):** nível opcional dentro da mesma empresa (mesmo tenant): Grupo → Empresas do grupo → Unidades → Áreas. Empresa sem grupo não vê o nível. Nunca se somam dados entre tenants diferentes.
- **Painel do módulo NC (aprovado):** indicadores Em aberto, Sem análise de causa, Ações vencidas, Eficácia a verificar, Reincidentes, Tempo médio para encerrar; gráficos Abertas × encerradas por mês, Status geral, Status por empresa (só em grupos), por unidade e por área; tabela Mais antigas em aberto (com reincidência); coluna Minhas pendências no módulo. Figma: nó do painel v3 na página Telas desktop.
- **Menu do módulo fixo na tela (aprovado):** `position: fixed`, centralizado na vertical (top 50%), acompanha a rolagem e fica sempre no meio da lateral esquerda. Em telas baixas (ex.: notebook 768px), se os itens não couberem, o menu rola por dentro (max-height com margem de 16px), sem sair da tela. O conteúdo da página reserva 64px à esquerda para não ficar por baixo do menu encolhido.
- **Ações da NC (aprovado, substitui 5W2H):** campos Descrição da ação, Responsável, Prazo, Prazo reprogramado, Data de conclusão, Evidência objetiva (texto + anexo opcional), Observação, Tipo de ação (Correção / Corretiva — exige a causa que trata / Preventiva) e Apontamentos tratados.
- **Apontamentos (aprovado):** pertencem à RNC consolidada, não à ação. Cada apontamento tem código, unidade, área, empresa (só em grupos), classificação Maior/Menor e descrição. A ação apenas aponta quais apontamentos trata.
- **Detalhe da ação:** campos em grade de várias colunas (não uma coluna só), com linha do tempo e a RNC de origem no rodapé.
- **Causa raiz:** acima do Ishikawa / 5 Porquês, quadro verde "Causa raiz definida" quando houver.
- **Eficácia por ação (aprovado):** opcional, por ação. Campo "Exige avaliação de eficácia" definido no cadastro da ação e alterável depois, somente pelo gestor da NC. Toda mudança vai para o Histórico com motivo. Regras (aprovadas):
  - ligar depois da ação concluída cria a pendência de avaliação para o gestor;
  - desligar depois de avaliada não apaga a avaliação feita;
  - a verificação de eficácia da RNC só libera quando as ações que exigem avaliação estiverem avaliadas;
- **Quem altera "Exige avaliação de eficácia":** quem tem concessão de nível Gestor no módulo NC (definido no perfil do usuário, dentro do escopo de unidades dele) e o Gestor do SGI. O tratador da NC também pode, se o administrador permitir: configuração da empresa "Tratador pode dispensar avaliação de eficácia da ação" (sim/não).
- **Unidades afetadas (removido):** o campo sai da RNC. NC de uma unidade fica nessa unidade; NC de mais de uma unidade vai para o Corporativo com um apontamento por unidade. As unidades afetadas passam a ser as unidades dos apontamentos.
- **Ação reprogramada:** no quadro, fica na coluna Em andamento com a etiqueta "Reprogramada" e a nova data. "Atrasada" é calculada pelo prazo vigente; não dá para arrastar para lá nem tirar de lá.
- **Mockups do módulo NC encerrados (14/12/2026).** Verificação de eficácia e Cancelamentos serão feitos direto na implementação.
- **Fatia 5 (Navegação) — responsável:** `agente-ux-ui` é dono do resultado. `agente-responsivo`, `agente-feedback-acessibilidade` e `agente-visao-minimalista` entram só como revisores.
