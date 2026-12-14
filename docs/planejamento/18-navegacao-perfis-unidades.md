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

## 6. Perguntas abertas

1. O Corporativo é uma unidade com áreas próprias (por exemplo, «Qualidade Corporativa»), ou fica acima das unidades, sem áreas?
2. Um documento do Corporativo vale para todas as unidades por padrão, enquanto o documento de uma unidade vale só para ela?
3. Uma RNC pertence a uma unidade só, ou pode envolver mais de uma?
4. A mesma pessoa pode ter níveis diferentes conforme a unidade? Exemplo: Gestor de RNC na unidade A e Usuário na unidade B. O modelo permite; a pergunta é se é desejado.
