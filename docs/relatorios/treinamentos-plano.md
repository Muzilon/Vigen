# Módulo Treinamentos e Competências (ISO 9001 7.2/7.3, ISO 45001 7.2, NR-1/PGR): plano e mockups

Mockup: `docs/mockups/treinamentos.html` (estático, 1440px, dados fictícios "Empresa Demonstração"). Reaproveita o CSS do mockup de Indicadores (tokens, menu escuro com contadores, selos, pílulas de filtro, tabela com linha clicável, "Próximo passo"). Padrão novo: nenhum. A matriz usa as classes `.mat`/`.cel` que já existiam no CSS de Auditorias.

## Situação encontrada (código `vigen-novo`)
- O schema **não tem** Treinamento, Pessoa, Função/Cargo nem Anexo/storage. `ModuloAcesso` hoje: RNC, PLANO_ACAO, DOCUMENTOS, AUDITORIAS, INDICADORES (falta `TREINAMENTOS`). `Evidencia` existe só para Ação, é texto, sem arquivo.
- `Usuario` tem só `areaId` (Area pertence a Unidade opcional). Não há cargo nem função. Todo participante possível é `Usuario`.
- Reaproveitável: `DocumentoCiencia` e `DocumentoQuizTentativa` (ciência por revisão, 7.3), `Acao` (origem do Plano; hoje sem `TREINAMENTO`), `Aviso`/`TipoAviso` (padrão `DOC_*`, `INDICADOR_*`), `RncAvaliacaoEficacia`/`AcaoAvaliacaoEficacia` (modelo de eficácia), cron de reavaliação e `/modulo/contadores`.
- `docs/06-desenho-modulos.md` registra um P7 Treinamentos "entregue" no sistema antigo (Treinamento, Sessão, Participação, matriz, aptidão, gatilho de reciclagem, função, conscientização = ciência de documento, alertas escalados) e o dossiê `docs/ideias/06-pesquisa-treinamentos.md` (ASO, bloqueio, QR, ILUO, eSocial = backlog). Este plano porta essas regras para o padrão atual, sem implementar o backlog.

## Telas do mockup
1. Painel (aptidão, vencimentos, em dia por treinamento, atenção agora). 2. Catálogo (lista com filtros na URL, CSV). 3. Detalhe do treinamento (Próximo passo, turmas, pendentes, eficácia, exigências NR-1). 4. Matriz de competências (pessoa x requisito, aptidão). 5. Turma com presença em lote. 6. Avaliação de eficácia (decisão abre ação). 7. Modo auditoria (apto em uma data). 8. Pessoas (colaboradores, com ou sem login).

## Menu (casca de RNC/Documentos/Auditorias/Indicadores)
Painel · Catálogo (contador) · Matriz de competências · Turmas e sessões (contador) · Pendências (contador âmbar: vencidos + eficácia a avaliar) · Modo auditoria · Pessoas (contador, só gestor) · atalho Novo treinamento. Rota `/treinamentos/contadores` (dinâmica, 401/403, `no-store`), registrada em `casca-menu.tsx` e `navegacao.ts` (`ModuloMenu` `TREINAMENTOS`).

## Regras
- Status por pessoa x requisito **calculado** em `lib/treinamentos/regras.ts` (puro, vitest): Em dia / A vencer (<= 30 dias) / Vencido / Não realizado / Reciclagem pendente. Aptidão: Inapto se algum treinamento **crítico e obrigatório** estiver pendente.
- Validade = data da sessão (não futura) + meses; mudar a validade recalcula as participações. Última presença vale; ausência não conta.
- Obrigatoriedade = união de todos, área e função. Ciência da revisão vigente de um documento conta como realização (7.3); nova revisão publicada gera "Reciclagem pendente" (reaproveita `DocumentoCiencia`, sem registro novo).
- NR/Reciclagem: a turma mostra "Conforme NR-1" ou as pendências (conteúdo programático, instrutor qualificado, carga horária).
- Eficácia por turma com prazo configurável; "não eficaz" exige decisão (só registrar / ação do Plano com origem `TREINAMENTO` / RNC), nada automático.
- Alertas (cron, um por pessoa/treinamento/validade): 60 dias colaborador, 30 dias gestores, vencido ambos ("INAPTA" se crítico). Novos `TipoAviso` `TREINAMENTO_*`.
- Modo auditoria: situação numa data passada a partir das participações gravadas (append-only, só leitura); exportação grava auditoria.
- Multi-tenant: `criarDbTenant`, FKs compostas `(id, empresaId)`; visibilidade por `unidadesVisiveis`. Leitura = Usuário no módulo; escrita e matriz completa = Gestor. Cada pessoa com login vê a própria situação.
- LGPD: só nome, matrícula, função, área, vínculo. Sem CPF e sem ASO no MVP. Pessoas nunca apagadas, só inativadas. Visão ampla só agregada.
- Fora do escopo (backlog sem ordem): ASO, bloqueio de alocação, crachá QR, matriz ILUO, eSocial.

## Fatias
1. **Núcleo**: migração (Pessoa, Funcao, Treinamento, TurmaTreinamento, ParticipacaoTreinamento; enums), módulo `TREINAMENTOS` em `acessos.ts`, cadastro, catálogo, detalhe, turmas, presença em lote, matriz, regras puras, contadores, CSV auditado, seed e testes.
2. **Alertas e auditoria**: avisos 60/30/vencido, painel, modo auditoria, ciência de documento como conscientização com reciclagem pendente, `resumoTreinamentos` no Dashboard.
3. **Eficácia e evidências**: avaliação com prazo e ação do Plano (origem `TREINAMENTO`), certificados/anexos (**dependência: storage R2 ainda inexistente**; até lá, só o registro de "certificado conferido" sem arquivo), fórmulas de treinamento no catálogo de Indicadores automáticos (% em dia, % eficazes).

Mudança de schema/permissão/rota passa pelo `agente-arquitetura-dados`; telas pelo `agente-ux-ui`; revisão pelo `agente-qa-revisao` (isolamento entre empresas e LGPD).

## Decisões em aberto (com recomendação)
1. **Colaborador sem login**: cadastro de pessoas separado de usuários? Recomendo `Pessoa` separada (nome, matrícula, vínculo próprio/terceiro, área, função), com `usuarioId` opcional e único. Quem tem login aponta para a mesma pessoa. Evita criar usuário falso e permite treinar quem nunca acessa o sistema. Custo: presença de quem não tem login é lançada pelo gestor.
2. **De onde vêm cargos/funções**: hoje não existem. Recomendo `Funcao` nova, cadastrada em Configurações (nome único por empresa, ativa), uma função por pessoa, e não "cargo" em texto livre. Funções (Montador, Eletricista) definem obrigatoriedade de NR melhor que cargo de RH.
3. **Ciência de documento como conscientização**: recomendo reaproveitar `DocumentoCiencia` (sem tabela nova) e só mostrar o treinamento vinculado a um documento como realizado quando houver ciência da revisão vigente. Só vale para quem tem login; os demais ficam por presença.
4. **Anexos de certificado sem R2**: recomendo entregar a fatia 1 e 2 sem arquivo (campo "certificado conferido por/em") e deixar upload para depois do storage R2, em vez de improvisar armazenamento local.
5. **Eficácia: quando é obrigatória?** Recomendo opcional por treinamento (`diasAvaliacaoEficacia`), obrigatória para os marcados como críticos, com prazo padrão de 30 dias.
6. **Escopo por unidade**: recomendo pessoa ligada à área (e por ela à unidade), catálogo corporativo (visto por todas) e matriz filtrada por `unidadesVisiveis`. Treinamento específico de uma unidade fica opcional (como Indicadores).

## Como validar
Abrir `docs/mockups/treinamentos.html` no navegador (gerado e conferido só por parser de HTML: tags balanceadas; não aberto em navegador). Ícones são caracteres simples, a trocar pelos de `icones.tsx`.
