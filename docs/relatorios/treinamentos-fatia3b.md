# Treinamentos e Competências, Fatia 3b (eficácia por pessoa)

Repo `/home/user/vigen-novo` (main, base 4349f8f). Nada commitado, nenhum stash. Banco de teste na porta 5433.

## O que mudou (ISO 9001 7.2 d)
- **Avaliação por pessoa, em lote.** A avaliação da 3a virou um *lote*: um resultado (método, evidência, reciclagem, ação) aplicado a uma ou mais pessoas presentes. Nova tabela só de inclusão `AvaliacaoEficaciaPessoa` diz a quem o lote vale. A avaliação vigente de uma pessoa na turma é a linha que nenhuma correção substituiu.
- **Três jeitos de avaliar** (tela da turma, seção "Eficácia do treinamento"): pessoa por pessoa, marcar pessoas (checkbox, reaproveitando o padrão da presença em lote, com "Marcar os pendentes") e aplicar um resultado às marcadas, ou botão "Avaliar a turma inteira (todos os pendentes)" (funciona sem JavaScript; o servidor escolhe só quem ainda está pendente, com a turma travada). Não marcados seguem pendentes e podem ser avaliados depois.
- **Status da turma**: Pendente / Parcial (x de y) / Concluída. Só fica Concluída quando todos os presentes têm avaliação vigente; presença nova depois reabre como parcial. Regra pura em `estadoDaEficacia` (presentes, avaliados) e `eficaciaPendente`.
- **Pendências, sino, painel, resumo, menu e CSV** passaram a contar turmas pendentes + parciais e pessoas pendentes. Painel: turmas a avaliar (parciais à parte), pessoas pendentes, resultados e % eficazes por pessoa. Resumo de 3 dias: "N turma(s) com avaliação de eficácia pendente (M pessoa(s) sem avaliação)", sem nomes. Sino continua uma vez por turma e pessoa. CSV `?tipo=eficacia`: presentes, avaliados, pendentes, contagem por resultado, pessoas com reciclagem (sem evidência, sem nomes). CSV da auditoria e modo auditoria mostram a eficácia DA PESSOA.
- **Reciclagem** agora só para quem foi "Não eficaz" com reciclagem exigida no lote dele (`exigemPorPessoa` na matriz; regra pura `reciclagemPorEficacia` inalterada). Eficazes e pendentes da mesma turma seguem em dia.
- **Ação do Plano**: uma por lote aplicado (opcional), mesma transação, `origem TREINAMENTO`. Reenvio do mesmo formulário dá conflito de versão (não duplica). Corrigir pessoas sem pedir ação não abre ação.
- **Correção por pessoa** com motivo obrigatório, conflito de versão por pessoa (`s:<pessoa>` + `v:<pessoa>` no formulário), trava da turma (`FOR UPDATE`), tudo ou nada. Não se mistura pessoa já avaliada (correção) com pendente no mesmo lote.
- **Tipo Palestra** (`ADD VALUE IF NOT EXISTS`, não usado na mesma migração). No cadastro, ao escolher o tipo, sugere o padrão: NR e Técnico com 30 dias; Conscientização, Palestra, Integração e Outro sem. Só sugestão (componente `campos-tipo-eficacia.tsx`); continua configurável; na edição o valor gravado é respeitado.

## Quem pode avaliar quem (decisão minha, confirmar)
Como na presença: o Gestor da unidade da turma avalia as pessoas das unidades que administra; o líder indicado (≥ Usuário na unidade) avalia as pessoas da unidade da turma. Pessoa presente de outra unidade que ninguém ali pode avaliar aparece como contagem ("N são de outra unidade") e impede "Concluída" até o Gestor dela avaliar. Nomes e evidência só para quem avalia (e só das pessoas que pode avaliar); quem só vê a turma enxerga contagens. Pessoa não presente ou de outra empresa é recusada, nunca ignorada.

## Migração (aditiva, idempotente, nada apagado)
`20261227090000_treinamentos_eficacia_pessoa`: PALESTRA; remove só o índice único "uma avaliação original por turma" (agora a unicidade é por pessoa+turma na tabela nova); tabela nova com FKs compostas (empresa), CHECK de motivo, índices únicos parciais (original por pessoa/turma, cada linha corrigida uma vez), gatilhos de somente inclusão (UPDATE/DELETE/TRUNCATE), coerência (lote da mesma turma, correção da mesma pessoa e turma, pessoa presente). **Backfill**: função `eficacia_backfill_pessoas()` (chamada na migração e reexecutável) converte cada avaliação por turma SEM linhas por pessoa em uma linha por presente atual, id determinístico (md5 lote+pessoa), cadeia de correção preservada (a correção aponta para a linha da mesma pessoa). Reaplicada 2x à mão no `psql` sobre um banco "legado" (2 empresas, original + correção, ausente excluído): sem erro, 5 linhas, segunda execução 0 linhas. `prisma migrate diff` vazio. Um bug meu foi achado pelo teste: a primeira versão completava lotes novos parciais; agora só converte lotes sem nenhuma linha por pessoa.
Observação de implantação: entre o deploy da migração e o do código novo, o código 3a ainda grava avaliação por turma sem linhas por pessoa; basta chamar `SELECT eficacia_backfill_pessoas();` de novo (seguro).

## Arquivos
- Novos: migração acima; `src/app/(logado)/treinamentos/campos-tipo-eficacia.tsx`; `.../turmas/[id]/marcar-pendentes.tsx`.
- Alterados: `prisma/schema.prisma`; `src/servidor/` `treinamentos-eficacia.ts` (reescrito), `treinamentos-eficacia-base.ts`, `treinamentos-regras.ts`, `treinamentos-matriz.ts`, `treinamentos-avisos.ts`, `treinamentos-auditoria.ts`, `treinamentos.ts` (lista de tipos), `avisos.ts`, `demo.ts`; telas `turmas/[id]/page.tsx`, `eficacia/page.tsx`, `painel/page.tsx`, `formulario.tsx`, `acoes.ts`, `rotulos.ts`, `selo.tsx`; testes `treinamentos-eficacia.db.test.ts`, `treinamentos-regras.test.ts`, `e2e/treinamentos.spec.ts`.
- Seed demo: integração Norte parcial (4 de 6: 3 eficazes e 1 parcialmente eficaz); integração Sul inteira "Não eficaz" com reciclagem e ação do Plano.

## Provas
- `npx tsc --noEmit -p .` limpo; `npm run lint`: 0 erros, 33 avisos (os preexistentes); `npm run build` OK.
- vitest completo (PG 5433, banco novo `fat3b_teste`, `migrate deploy`): 53 arquivos, **710 testes** passando (era 704).
- Playwright completo (banco novo migrado): **59 passaram**, com o fluxo novo: Marcos vira presente, avalia só a Tereza (Parcial 1 de 2, ação, reciclagem), "turma inteira" conclui, correção exige motivo, CSV sem evidência, Usuário vê só contagens e nenhum nome; mobile 390px de `/treinamentos/eficacia` sem rolagem horizontal.
- Testes novos/ajustados: seleção parcial, conclusão só com todos, reaplicar no restante, presença nova reabre, correção por pessoa e conflito, reciclagem só de não eficazes, backfill idempotente (cadeia e ausente), isolamento (FK de pessoa de outra empresa), permissão (líder só da unidade da turma, Gestor, ausente), gatilhos, ação por lote sem duplicar, resumo parcial sem nomes, tipo Palestra e padrão por tipo, regras puras.
- Não abri captura de imagem em navegador interativo (só Playwright).

## Pendente / para o Eric
1. Confirmar a regra "quem pode avaliar quem" acima.
2. A evidência é uma só por lote (aplicada a todas as marcadas); para evidências diferentes, aplicar lotes separados.
3. Card do painel "Treinamentos eficazes" agora é % de PESSOAS eficazes sobre as avaliadas.
4. Registro em `docs/06-desenho-modulos.md` (Pxx) e revisão do `agente-qa-revisao` (isolamento, LGPD e migração em Neon) ainda não feitos. Baixos da 3a (B1 a B4) seguem registrados.

## Como validar
`DATABASE_URL=<banco _teste> npx prisma migrate deploy`; `env -u DATABASE_URL DATABASE_URL_TESTE=<url> CPF_CHAVE=<fictícia> npx vitest run`; `env -u DATABASE_URL CI=1 DATABASE_URL_E2E=<url migrado> npx playwright test --trace off`. Na demo: `/treinamentos/eficacia` (Norte parcial, Sul não eficaz) e a turma de integração Norte.

## Correções pós-QA (M1, M2, M3, B1)
Editadas a migração `20261227090000_treinamentos_eficacia_pessoa` (ainda não aplicada em produção) e o código; nada commitado.
- **M2 (backfill tolerante).** `eficacia_backfill_pessoas()` reescrita como laço por (avaliação, pessoa), cada um num bloco com `EXCEPTION`: um caso ruim é pulado e nunca aborta outras turmas ou empresas. Correção 3a só vira correção se a linha-alvo DA MESMA PESSOA existe; senão vira a original da pessoa (e é pulada se ela já tem original vigente). Trava consultiva (`pg_try_advisory_xact_lock`) evita duas execuções simultâneas. Idempotente.
- **M1 (janela de deploy).** `converterEficaciaLegada()` (em `treinamentos-eficacia-base.ts`): chama a função SQL com `statement_timeout` de 1 s, nunca lança (erro vai ao log). Chamada na rotina diária (`avisos.ts`, antes dos alertas de treinamento) e, de forma preguiçosa (no máximo 1 vez por minuto por processo), ao abrir a turma e a lista de eficácia.
- **M3 (Gestor da unidade da pessoa).** Novo `filtroTurmasVisiveisOuComPessoasDoGestor` (`treinamentos-base.ts`): vê a turma quem já a via OU é Gestor da unidade de um presente. `filtroTurmasAvaliaveis` inclui essas turmas; `filtroPessoasAvaliaveis` passa a valer para o Gestor mesmo sem administrar a unidade da turma (só as pessoas das unidades dele); `podeAvaliar` = papel na turma OU ter ao menos uma pessoa avaliável; `registrarEficacia` aceita esse Gestor (a conferência por pessoa recusa as de fora). `detalheTurma` ganhou o parâmetro `paraAvaliar` (só a tela da turma o usa; a lista geral de turmas não muda). Nome, evidência e histórico só das pessoas que ele avalia.
- **B1.** A evidência vem do lote; só é mostrada a quem pode avaliar TODAS as pessoas do lote. Senão a tela mostra "Evidência registrada por outro avaliador" (campo `evidencia` agora pode ser nulo e o texto nem sai do servidor).
- **Testes novos** (`tests/treinamentos-eficacia.db.test.ts`, 4): M2 (correção 3a para pessoa sem linha-alvo + original duplicada + outra empresa: não aborta, converte o resto, idempotente), M1 (lazy e rotina diária), M3 (Gestores de UMA unidade cada: turma conclui; cada um só avalia os seus; turma sem presente da unidade não aparece), B1.
- **Provas.** tsc limpo; lint 0 erros (33 avisos preexistentes); vitest completo 53 arquivos, 714 testes passando (banco novo `fat3bfix_teste`, `migrate deploy`); build OK; Playwright 59 passaram (banco `fat3bfix_e2e_teste`).
- **Limites.** Alertas (sino/resumo) continuam só para Gestor da unidade da turma e líder: Gestor só da unidade da pessoa vê a pendência na lista "Eficácia", contador e painel de turma, mas não recebe aviso próprio (B2 a B4 do QA seguem abertos; registro em `06-desenho-modulos.md` pendente).
