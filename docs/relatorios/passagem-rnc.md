# Passagem: módulo RNC e Plano de Ação (para sessão nova)

Leia junto com `CLAUDE.md` e `AGENTS.md`. Responder sempre em português.

## 1. Estado no ar (repo `Muzilon/Vigen-novo`, branch `main`)
Push na `main` publica na Vercel (projeto `prj_sqGpWrUHmrGUKWpoALSc5jqnt9mj`, team `team_3vAL3pwrkmsdcMUf9XtZ6MWs`) e roda `prisma migrate deploy` no Neon de produção.

| Entrega | Commit |
|---|---|
| A: quadro "Próximo passo" | `60bd933` |
| B: análise crítica, editar causa raiz, contador do menu | `0696a85` |
| C: toasts por chave `?ok=`, estado de formulário sem cookie | `7c62f27` |
| D: Resumo, "Mais ações", trocar tratador (Gestor do SGI e Qualidade) | `ce51ced` |
| Pacote 2: tela única da ação, aviso de troca de tratador | `2b2d0aa` |
| Pacote 3: listas e busca, teto de 100 linhas | `bda22a7` |
| Pacote 4: título da RNC, Sistema, barra inferior no celular | `299f067` |
| Correções da conferência (toast, erro por campo, menu, aviso ao tratador anterior, remoção do gatilho do título, código morto) | `cf29ea8` |
| Aviso de troca de tratador só informativo, sem link, para quem perdeu o acesso | `91e11f9` |
| Lista de RNC: nota em 1 linha a partir de 1440 px (e2e do CI: linha ≤ 80 px) | `06f52df` |
| Conferência no navegador 2: barra inferior em todas as telas logadas no celular, validade dos avisos, /avisos agrupada com filtro, sino atualiza ao abrir, próximo passo da eficácia ("Aguarde"/"Remarcar"), "Ver todas" no Plano vazio, filtros e busca da lista RNC no celular | `da4cbbf` |
| e2e de Treinamentos: espera a gravação antes de navegar (falha intermitente do CI) | `ee35aaf` |
| Avisos "Ação vencida" (até 30 dias, teto 200/execução) e resumo de vencidas há mais de 30 dias; migração `20261231130000_aviso_acao_atrasada` | `ac875e6` |

Migrações da rodada: `20261231090000_aviso_tratador_substituido`, `20261231100000_aviso_detalhe`, `20261231110000_rnc_titulo`, `20261231120000_rnc_remove_gatilho_titulo` (CHECK de título mantido, gatilho removido).

## 2. Decisões do Eric que valem daqui em diante
- Trocar tratador: Gestor do SGI e Qualidade, em qualquer etapa aberta.
- Plano de Ação é a casa única das ações; `/rnc/acoes` redireciona. Aba padrão "Minhas ações".
- Título da RNC obrigatório, até 120 caracteres; "Tipo" virou "Sistema"; anexo de evidência fica para um pacote futuro de anexos.
- Barra inferior no celular: Início, RNCs, Nova, Ações, Mais.
- Título fora do e-mail em RNC restrita/confidencial. Tratador anterior em RNC confidencial recebe aviso só com código (ver a regra abaixo sobre o link).
- Aviso de troca de tratador para quem perdeu o acesso (RNC confidencial): só informativo, SEM link, só código (sino, /avisos, Início e e-mail). Quem ainda vê mantém o link. Decisão do Eric de 18/12.
- "1 ano" = 365 dias; coluna Descrição no CSV.
- Texto digitado nunca vai para cookie nem URL (`useActionState` + `comEstado`).
- Telas iguais às dos outros módulos; o código vence o mockup.
- Nada de dado, nome ou logo reais da Monto: só nomes fictícios.

- Aviso "Ação vencida" (decisão do Eric 18/12): tipo interno `ACAO_ATRASADA` (não confundir com `ACAO_VENCIDA` = "Ação vence hoje"), só sino, para o responsável, ações vencidas há até 30 dias; deixa de valer ao concluir, cancelar ou reprogramar para hoje/futuro. Acima de 30 dias: um resumo por responsável (`ACOES_VENCIDAS_RESUMO`, entidade Usuario), X calculado ao exibir, vale com X>0 e sendo o mais recente, volta como Novo a cada 30 dias enquanto X>0. Teto de 200 avisos e 15 s por execução do cron (constantes em `avisos.ts`).

## 3. Sem verificação em navegador
390 px (barra inferior, folha "Mais", cartões, toast), barra fixa de Emitir, fallback sem `:has()`, Início, aba Eficácia, tela de empresa do login. O Eric conferiu o pacote 1 em 1440 e 500 px.

## 4. Pendências abertas
- Regras de validade dos avisos (`src/servidor/aviso-vigencia.ts`) foram CONFIRMADAS pelo Eric em 18/12 (e o botão "Avaliar" sai do quadro Próximo passo antes da data da eficácia): ação atribuída/cobrada deixa de valer ao concluir/cancelar; "Ação vence hoje" e "Prazo se aproximando" deixam de valer após o prazo; avisos de eficácia só em Aguardando eficácia. O aviso nunca é apagado, só aparece como lido.
- Baixo (QA): texto do resumo no sino fica "Resumo de ações vencidas — Você tem X…" (redundante); faltam testes de reabertura de ação atrasada e de pressão dos 15 s do cron.
- Contador do sino roda em toda página logada, com teto de 500 não lidos (os mais recentes).
- Barra inferior mobile: `aria-label` mudou para "Navegação principal"; layouts a 390/500 px ainda não vistos no navegador pelo Eric.
- Sem teste de interface para o ramo sem link no Início e em `/avisos` (a lógica tem teste db).
- Baixo: `abrirAviso` não mostra mensagem a quem perdeu o acesso (só marca lido); `marcarAvisoLido` sem `revalidatePath` (confirmar contador no navegador).
- Validação do Eric nas telas de Treinamentos em produção; anonimização de Pessoa (LGPD); Resend `avisos.vigen.com.br`; B5 marcador Demo; ICP-Brasil; rate limit na validação do certificado; revisão geral de UI/UX; Deployment Retention e Spend Management na Vercel; registrar entregas em `docs/06-desenho-modulos.md`.
- Testes de Treinamentos falham entre 00:00 e 03:00 UTC (suspeita de fuso UTC vs São Paulo).
- Não existe `npm run test:isolamento`; o isolamento entre empresas está nos testes db.

## 5. Onde estão os relatórios
`docs/relatorios/`: `rnc-usabilidade-plano.md`, `rnc-pacote2-plano.md` e `-relatorio.md`, `rnc-pacote3-plano.md`, `rnc-pacote4-plano.md` e `-relatorio.md`. Prints em `docs/mockups/rnc-usabilidade/`.

## 6. Processo de trabalho
1. Planejar; delegar a um subagente (`model: sonnet`) a implementação, um por tarefa.
2. `agente-qa-revisao` revisa e devolve texto (não escreve arquivos).
3. Alto/Médio volta ao agente; só publica sem Alto nem Médio aberto.
4. Commit com o trailer da sessão; push na `main`; conferir deploy READY e `get_runtime_errors`.
5. Docs: `git add -A docs && git commit && git push origin claude/youthful-dirac-su9dh8`.

## 7. Segurança
Nunca pedir nem repetir segredos (Neon, RESEND_API_KEY, AUTH_SEGREDO, CRON_*, CPF_CHAVE, R2_*). Nunca `migrate dev` nem reset em produção. Nunca usar `git stash pop/drop`: `stash@{0}` deve permanecer. Perguntar antes de ações externas ou irreversíveis.
