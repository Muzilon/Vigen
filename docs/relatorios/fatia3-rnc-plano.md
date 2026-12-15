# Fatia 3 — RNC + Plano de Ação por concessão (relatório)

Repositório: /home/user/vigen-novo, branch main. Commits locais (sem push): `b3f4f0c` (fatia) e `9cc7177` (pool seguro, demo, testes).
Migração: `20261215180000_rnc_apontamentos_acoes_nc` (aditiva). Nada rodou contra produção; bancos locais: fatia3_teste, fatia3_limpo_teste, fatia3_final_teste (porta 5433).

## O que mudou

0. **Unidades afetadas.** O campo **não existe** no schema (a RNC só tem `areaId`; a unidade vem da área), logo não há dado a converter nem coluna a remover. Para não perder informação e já materializar o novo modelo, a migração cria **1 apontamento por RNC já emitida** (área, unidade da área, descrição original; Maior se gravidade Alta/Crítica, senão Menor), liga as ações já existentes da RNC a esse apontamento e grava `apontamento_migrado` no Histórico. É idempotente (repetir não duplica). Decisão: classificação derivada da gravidade; o Eric pode ajustar a regra.
1. **Permissões** (`podeNoModulo`/`unidadesVisiveis`/`carregarAcesso`, sempre com `tx` dentro de transação):
   - `filtroVisibilidadeRnc` e `filtroVisibilidade` (ação) reescritos. RNC Interna: configuração da empresa `rncVisibilidade` = «todos do escopo» (Usuário no módulo na unidade da RNC) ou «só envolvidos» (nomeados + Gestor do módulo). Restrita: envolvidos, gestor da área e Gestor do módulo na unidade. Confidencial: envolvidos e Gestor do SGI. Restrita/Confidencial nunca abertas ao escopo. Rascunho: só o autor. Administrador puro continua sem ver RNC.
   - Ação de NC segue o módulo RNC e a unidade da RNC; ação do plano segue o módulo Plano de Ação e a unidade da área.
   - Escrita: registrar RNC exige função atual E nível Usuário no módulo na unidade de cada apontamento; tratar = Gestor do SGI ou tratador com nível Gestor na unidade; tratador escolhido precisa ter Gestor na unidade; criar/trocar responsável/executar no plano = Gestor do módulo na unidade (ou o responsável). Formulários só listam áreas do escopo.
   - `papeisDeAgora`/`areasGeridasAgora` agora aceitam `exec` (tx): removido o risco de usar o pool global dentro de transação nas rotas tocadas.
2. **Apontamentos** (`ApontamentoRnc`, FKs compostas, gatilho: área pertence à unidade): código exibido `RNC-0001.n`, unidade, área, empresa do grupo (via unidade), Maior/Menor, descrição. `Rnc.unidadeId` = unidade dos apontamentos; mais de uma unidade → Corporativo. `registrarRnc` aceita `apontamentosExtras`; `adicionarApontamento` inclui depois (recalcula a unidade dona).
3. **Ações da NC**: `Acao.tipoAcao` (Correção/Corretiva/Preventiva), `observacao`, `exigeEficacia`, `porQue` opcional, vínculo `AcaoApontamento` (gatilho: só apontamentos da própria RNC). Corretiva exige causa raiz definida. Prazo = `prazoOriginal`; prazo reprogramado = `prazoAtual` quando difere (fluxo de aprovação existente); data de conclusão = `concluidaEm`; evidência objetiva = texto (`concluirAcao` aceita `evidenciaObjetiva`; anexo é só aviso «em breve», sem armazenamento).
4. **Eficácia por ação** (`rnc-acoes.ts`): `alterarExigeEficaciaDaAcao` (motivo obrigatório; Histórico na ação e na RNC; quem: Gestor do módulo NC na unidade, Gestor do SGI, ou tratador só se `tratadorDispensaEficaciaAcao`); ligar após concluída gera aviso `ACAO_EFICACIA_PENDENTE` e entra em `pendenciasDeEficaciaDeAcoes`; desligar após avaliada mantém a avaliação (`AcaoAvaliacaoEficacia`, só inclusão por gatilho, uma por ação); `avaliarEficaciaDaAcao`; `avaliarEficacia` da RNC como **Eficaz** só libera com as avaliações exigidas feitas (Não eficaz não é bloqueado).
5. **Reincidência**: `Rnc.repeteRncId` (FK composta, CHECK ≠ si mesma), `definirReincidencia`, `repeteRncId` no registro, `contarReincidentes` (base do KPI).
6. **Causa raiz**: banner verde «Causa raiz definida» na aba Causa raiz, acima do 5 Porquês.
7. **Botões**: «Enviar para verificação» desabilitado enquanto há ação aberta; nesse estado o primário é «Cobrar responsáveis» (`cobrarResponsaveis`: aviso `ACAO_COBRADA` por ação aberta, um por dia).
8. **Plano de Ação**: filtro por origem na aba Todas; padrão configurável pelo administrador (`origensPlanoPadrao`, pode excluir NC) em Configurações > Acessos; quadro com 5 colunas (Pendente, Em andamento, Atrasada, Concluída, Cancelada). Regras puras em `quadro-plano.ts`: «Atrasada» calculada pelo prazo vigente e não arrastável; reprogramada em Em andamento com etiqueta «Reprogramada para dd/mm».
9. **Aviso de perfil personalizado**: `editarUsuario` devolve aviso (`AVISO_PERFIL_PERSONALIZADO`, combinável com `AVISO_EXCECOES` via `juntarAvisos`) quando a troca de papéis substitui perfil sem `chavePronto`; Histórico ganha `perfilPersonalizadoSubstituido`; tela mostra os dois avisos.
- Telas (estilo atual, sem menu novo): detalhe da RNC (apontamentos, reincidência, ações em cartões de grade de colunas, formulários de eficácia), detalhe da ação em grade, lista/quadro do plano, Configurações > Acessos (visibilidade e origens).
- Seed: demonstração com apontamentos, ações com eficácia avaliada e uma reincidência.

## Arquivos principais
Migração `prisma/migrations/20261215180000_rnc_apontamentos_acoes_nc/`; `prisma/schema.prisma`; `src/servidor/{visibilidade-rnc,visibilidade-acao,rnc,rnc-acoes,rnc-apoio,plano-de-acao,quadro-plano,acessos-admin,usuarios,permissoes,avisos,demo}.ts`; telas em `src/app/(logado)/{rnc,plano-de-acao,configuracoes/acessos,configuracoes/usuarios}`; `tests/rnc-fatia3.db.test.ts` (novo), `tests/apoio/perfil.ts`.

## Testes
- `tests/rnc-fatia3.db.test.ts`: 17 casos — migração (campo inexistente, 1 apontamento por RNC, ações ligadas, idempotência, Histórico), apontamentos/multiunidade, **isolamento entre empresas** (serviço, FKs, gatilhos), permissões por concessão (escopo por unidade, Interna escopo×envolvidos, Restrita/Confidencial, plano×NC), regras de eficácia (quem altera, config do tratador, motivo, Histórico, pendência, manutenção da avaliação, liberação da verificação, gatilho só-inclusão), cobrança, reincidência, origens do plano, quadro (puro e com dados), aviso de perfil personalizado, concorrência (16 operações, pool 5).
- Suíte completa em banco limpo: **24 arquivos, 310 testes passando** (era 23/293). `npx tsc --noEmit` sem erros; `npm run build` ok. Smoke com sessão real no `next start`: /rnc, detalhe (abas), quadro, detalhe da ação, acessos, início e /rnc/nova respondem 200 e mostram os elementos novos.
- Ajuste nos testes antigos: pessoas criadas direto no banco agora recebem perfil (`tests/apoio/perfil.ts`), pois sem perfil não há acesso a módulo; `criarAcaoDaRnc` passou a exigir `tipoAcao`.

## Riscos e pendências
- **Comportamento novo (esperado)**: pessoa sem perfil (ou só Administrador) não vê RNC/ação nenhuma; as contas atuais já têm perfil pelo backfill da fatia 2. Antes, toda RNC/ação Interna era visível a toda a empresa.
- Operações só do Gestor do SGI (definir tratador, cancelar, subir confidencialidade, decidir reprogramação) seguem por papel; avisos de papel (`destinatariosPorPapel`) e Documentos continuam por papel (fatia 4).
- Fora desta fatia: remover/editar apontamento; editar tipo/descrição de ação depois de criada; arrastar cartões no quadro (só as regras puras e a visão); anexos (R2); painel do módulo NC e menu flutuante (fatia 5). `Acao.verificarEficacia` virou legado (a UI de NC usa `exigeEficacia`).
- Ação manual do Plano exige Gestor do módulo Plano de Ação na unidade da área (antes: Qualidade/SGI/Diretoria) — equivalente nos perfis prontos.
- ESLint não rodado (repositório sem `eslint.config`, como na fatia 2). Em banco de teste compartilhado e grande, os testes de tarefa diária global estouram 5 s (conhecido; em banco limpo passam).
- Pedir ao `agente-qa-revisao` revisão de isolamento antes de publicar (a migração toca RNC/Ação e regras de visibilidade).

## Correções do QA

Achados de `fatia3-rnc-plano-qa.md` corrigidos (decisões do Eric aplicadas):
- **Migração:** regra mantida (Alta/Crítica -> MAIOR; demais -> MENOR), sem mudança.
- **M1:** `filtroVisibilidade` (ação) agora lê `Empresa.rncVisibilidade`. Com "só envolvidos", a ação de NC exige Gestor do módulo na unidade, ou ser nomeado na RNC (registrou, tratador, participante), ou responsável/criador da ação. Vale para a lista "Todas" e para `obterAcao`, que só devolve causa raiz e apontamentos se a pessoa vê a RNC (`filtroVisibilidadeRnc`).
- **B1:** `adicionarApontamento` exige nível Usuário em RNC na unidade da área escolhida.
- **B2:** `definirReincidencia` percorre a cadeia e recusa ciclo (direto ou em cadeia); trava por empresa com `pg_advisory_xact_lock` contra trocas simultâneas em cruz.
- **B5:** não se liga eficácia em ação cancelada; `pode.avaliarEficacia` do detalhe da ação inclui o tratador; N+1 de `pendenciasDeEficaciaDeAcoes` removido (unidades de Gestor lidas uma vez).
- **Testes novos (5):** M1 (2), B1, B2, B5 em `tests/rnc-fatia3.db.test.ts`. Total: 315 passando; `tsc` e `npm run build` ok.

**Pendências para o Eric:**
- **B3:** gestor de área ainda vê RNC/ação Restrita da sua área sem concessão no módulo (regra herdada; não alterado).
- **B4:** conferir em produção quantos usuários sem nenhum papel ficaram sem perfil no backfill da fatia 2, antes do deploy.
