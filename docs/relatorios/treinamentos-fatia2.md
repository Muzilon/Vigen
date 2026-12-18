# Treinamentos e Competências, Fatia 2 (alertas, painel, auditoria, ciência de documento)

Repo `/home/user/vigen-novo` (main, base b61489f). Nada commitado, nenhum stash.

## O que entrou
1. **Alertas de vencimento** na rotina diária (`rodarAvisosDiarios`), em `src/servidor/treinamentos-avisos.ts`.
   - 60 dias: a própria pessoa (se tem login). 30 dias: Gestores de Treinamentos da unidade da pessoa. Vencido: os dois; vira `TREINAMENTO_INAPTA` se o treinamento é crítico.
   - Novos `TipoAviso`: `TREINAMENTO_VENCE_60`, `_VENCE_30`, `_VENCIDO`, `_INAPTA`. Entidades de aviso `TreinamentoPessoa` (abre "Minha situação") e `Treinamento` (abre o treinamento). Sino, `/avisos` (abrirAviso) e e-mail tratam as duas.
   - Idempotência: chave `treino:<pessoa>:<treinamento>:<marco>:<validade>:<destinatário>` (único por empresa); renovar o treinamento muda a validade e abre ciclo novo. Pré-consulta evita abrir transação nos dias seguintes.
   - Orçamento próprio: `ORCAMENTO_TREINAMENTOS_MS = 6 s` (relógio injetável), try/catch por empresa e por alerta, e try/catch externo em `rodarAvisosDiarios`. Soma pior caso: fechamento 15 s + análise 6 s + treinamentos 6 s = 27 s, abaixo do orçamento de 36 s; o envio mantém a fatia mínima de 8 s. A ordem das empresas gira por dia.
   - E-mail e sino: só tipo, código `TRE-NNN` e link. Sem nome, matrícula ou CPF. Quem perdeu acesso ao módulo tem o aviso descartado no envio.
2. **Painel** `/treinamentos/painel` (Gestor, só agregados): KPIs (aptas, conformidade) e contadores em dia / a vencer / vencido / pendente por unidade, área e treinamento. Cache de 30 s na memória (`treinamentos-painel.ts`) com chave por empresa, versão, usuário, escopo e filtros; `treinamentos-cache.ts` guarda `versaoPainelTreinamentos`/`invalidarPainelTreinamentos`, chamado depois do commit em: criar/editar/inativar treinamento, presença em lote, criar/editar/inativar pessoa, `publicarDocumento` e `darCiencia`.
3. **Modo auditoria** `/treinamentos/auditoria` e `/treinamentos/auditoria/[id]` (Gestor, somente leitura): linha por pessoa x treinamento exigido (filtros por busca, situação, treinamento, unidade, inativas, todos só restringem); detalhe com turmas, presença, resultado, certificado, registro vigente x substituído por correção com motivo, quem registrou, "Conforme NR-1"/pendências e ciências de documento. CSV `?tipo=auditoria` (uma linha por evidência, `montarCsv`/`celula`, sem CPF, grava `TreinamentoExportacao` sem o texto da busca).
4. **Ciência de documento / Reciclagem pendente**: `Treinamento.documentoId` opcional (FK composta). A ciência (`DocumentoCiencia`) de qualquer revisão conta como realização (data no fuso da empresa), sem tabela nova e sem duplicar o fluxo de ciência. Regra pura `reciclagemPorRevisao`: há revisão vigente, a pessoa já realizou alguma vez e nenhuma realização é da revisão vigente (ciência dela, ou presença no dia da publicação ou depois) => "Reciclagem pendente"; vencido continua vencido; documento obsoleto/sem vigente não gera pendência. Formulário do catálogo ganhou "Documento ligado" (só documentos ATIVOS; o já ligado permanece na lista mesmo obsoleto), detalhe mostra o código do documento. Historico guarda só `comDocumento`/`documentoLigado` booleano.
5. Menu: itens "Painel" e "Modo auditoria" (só quem gerencia). Seed demo: treinamento "Conscientização: tratamento de não conformidades" ligado ao documento PG de tratamento de NC (Carlos = reciclagem pendente; Anderson e Camila em dia pela ciência).

## Migração (aditiva e idempotente)
`prisma/migrations/20261224090000_treinamentos_fatia2`: 4 valores de enum (`ADD VALUE IF NOT EXISTS`), coluna `Treinamento.documentoId`, índice `(empresaId, documentoId)` e FK composta `(documentoId, empresaId)` -> `Documento(id, empresaId)` dentro de `DO $$ ... IF NOT EXISTS`. Reaplicada à mão pelo `psql` sobre banco já migrado: sem erro; `prisma migrate diff` contra o schema: vazio.

## Arquivos
- Novos (`src/servidor/`): `treinamentos-avisos.ts`, `treinamentos-cache.ts`, `treinamentos-painel.ts`, `treinamentos-auditoria.ts`. Novas telas: `src/app/(logado)/treinamentos/painel/page.tsx`, `auditoria/page.tsx`, `auditoria/[id]/page.tsx`.
- Alterados: `prisma/schema.prisma`, `avisos.ts`, `sino.ts`, `navegacao.ts`, `treinamentos.ts`, `treinamentos-matriz.ts`, `treinamentos-pessoas.ts`, `treinamentos-regras.ts`, `documentos.ts` (1 linha de invalidação), `documentos-ciencia.ts` (idem), `demo.ts`, `rotulos.ts`, `avisos/acoes.ts`, `treinamentos/{acoes.ts,formulario.tsx,[id]/page.tsx,[id]/editar/page.tsx,exportar/route.ts,matriz/page.tsx}`.
- Testes: `tests/treinamentos-fatia2.db.test.ts` (16), `tests/treinamentos-rodada.db.test.ts` (1), +4 em `tests/treinamentos-regras.test.ts`, ajuste de contagens em `tests/demo.db.test.ts`, e2e novo em `e2e/treinamentos.spec.ts` e rotas novas em `e2e/mobile.spec.ts`.

## Provas (banco `tre2_teste` / `tre2_e2e_teste`, porta 5433)
- `npx tsc --noEmit -p .`: limpo. `npm run lint`: 0 erros, 33 avisos (os preexistentes).
- vitest completo: 51 arquivos, 684 testes passando (era 663).
- `npm run build`: OK. Playwright completo: 58 passaram (57 + 1 novo), incluindo rolagem horizontal a 390px nas duas telas novas.
- Cobertura pedida: idempotência (3 rodadas, renovação), orçamento (zero, relógio falso, retomada sem duplicar), try/catch (empresa que falha não derruba as outras; `rodarAvisosDiarios` com gerador quebrado ainda envia), isolamento entre empresas (avisos, painel, auditoria, documento, sino), permissão por unidade (Gestor da Sul, Usuário, Administrador, filtros de URL), invalidação do cache (presença, pessoa, edição do treinamento, `darCiencia` real), reciclagem por nova revisão (login e sem login, mesmo dia, vencido, obsoleto, documento de outra empresa ou não ATIVO).
- Não abri as telas em navegador interativo; a conferência visual foi só pelo Playwright (sem captura de imagem).

## Decisões em aberto (para o Eric)
1. **Gestor recebe um e-mail por pessoa+treinamento** (30 dias e vencido), como pede a chave de idempotência; em unidade grande vira enxurrada. Opções: aviso só no sino para gestores, ou resumo diário agregado por treinamento (muda a regra de chave).
2. **Janela de "vencido"**: só alerta quem venceu há até 30 dias (`JANELA_VENCIDO_DIAS`), para não inundar no primeiro dia do módulo. Confirmar o valor. "Não realizado" e "Reciclagem pendente" não geram alerta de vencimento (reciclagem já é coberta pelos avisos de nova versão de Documentos).
3. **Ciência só vale se a revisão exige ciência e a pessoa é do público** (é a regra existente de Documentos); quem não tem login depende de presença em turma.
4. **Fora desta fatia, por não constar no escopo recebido**: `resumoTreinamentos` no Dashboard/Início, auditoria "apto em uma data passada" do mockup, filtro de área na UI do painel (só por URL), registro em `docs/06-desenho-modulos.md` e revisão do `agente-qa-revisao`.
5. Invalidação do cache ao tornar documento obsoleto/cancelado não foi ligada (vale o TTL de 30 s); só publicação e ciência.
6. Pendências herdadas da fatia 1 (B5 agregados de unidade pequena, B6 anonimização, perfil SESMT) continuam abertas; o painel só mostra números, mas unidade com poucas pessoas ainda pode identificar alguém.

## Como validar
`DATABASE_URL=<banco _teste> npx prisma migrate deploy`; `env -u DATABASE_URL DATABASE_URL_TESTE=<url> CPF_CHAVE=<qualquer> npx vitest run`; `env -u DATABASE_URL CI=1 DATABASE_URL_E2E=<url migrado> npx playwright test --trace off`. Na demo: `/treinamentos/painel`, `/treinamentos/auditoria`, e o treinamento "Conscientização: tratamento de não conformidades" (Carlos em Reciclagem pendente).

## Correções pós-QA

Decisão do Eric aplicada (aviso ao Gestor) e itens do QA. Repo `/home/user/vigen-novo`, nada commitado, nenhum stash.

- **Aviso ao Gestor = resumo a cada 3 dias** (substitui "um e-mail por pessoa x treinamento"). Um e-mail por Gestor por janela de 3 dias, com as contagens por treinamento (código, nome do treinamento, "N vencido(s)", "N vencem em até 30 dias", marca "crítico") nas unidades que ele gerencia, mais o link `/treinamentos/painel`. Sem nome de pessoa, matrícula ou CPF. Só existe se houver algo a reportar: a lista é refeita na hora do envio e, se esvaziou (ou o Gestor perdeu acesso), o aviso é descartado sem e-mail.
  - Idempotência: chave `treino-resumo:<usuarioId>:<floor(diaDaEmpresa/3)>`, dia calculado no fuso da empresa (`janelaDoResumo`/`chaveDoResumo` em `treinamentos-regras.ts`; `INSERT ... ON CONFLICT DO NOTHING`).
  - Exceção de segurança: vencido de treinamento **crítico** gera aviso imediato no **sino** do Gestor (tipo `TREINAMENTO_INAPTA`, sem e-mail: o aviso nasce já com `enviadoEm`, parâmetro `semEmail` em `registrarAvisos`), idempotente por pessoa+treinamento+validade (a mesma chave de antes). A pessoa com login continua recebendo os próprios alertas (60 dias e vencido) por e-mail e sino. O marco "30 dias" não gera mais aviso individual ao Gestor.
  - Schema: 1 valor novo de enum `TipoAviso.TREINAMENTO_RESUMO`, migração aditiva e idempotente `20261225090000_treinamentos_resumo` (migrate deploy em banco novo OK). Precisa do `agente-arquitetura-dados` revisar se o Eric quiser; entidade do aviso: `ResumoTreinamentos` (não aparece no sino).
- **M1**: destinatários calculados antes da transação; quem não tem destinatário nem entra na fila (sem transação, sem gastar orçamento); só quem tem é tratado. Teste: 8 pessoas sem login + 1 com login, orçamento apertado, 1 transação aberta e o aviso do login criado.
- **B2**: `console.warn` ("varredura cortada em N pessoas na empresa <id>: alertas parciais", sem dados pessoais) quando `calcularSituacoes` corta em `LIMITE_VARREDURA`. Teste novo `tests/treinamentos-corte.db.test.ts` (teto simulado = 2).
- **B4**: `decidirBaixa` (obsoleto/cancelado por pedido) chama `invalidarPainelTreinamentos` depois do commit. O cancelamento em elaboração não precisa (documento nunca vigente). Teste novo.
- **B5 (Demo): só relato, nada alterado.** Não existe marca de "empresa Demo" nas rotinas diárias. O único padrão é no transporte de e-mail: endereços `@exemplo.com.br` e a semeadura (`semEnvioDeEmail`) nunca enviam, o que já cobre as pessoas fictícias. Se o visitante da Demo usa e-mail real, ele recebe avisos de treinamento como recebe os demais; criar uma flag de Demo é decisão do Eric (mudança de schema).
- Testes ajustados/novos em `tests/treinamentos-fatia2.db.test.ts` (resumo único por janela e não duplica ao rodar 2x/dia vizinho, nova janela gera novo, conteúdo sem dados pessoais e por unidade do Gestor, não envia vazio nem se esvaziar antes do envio, INAPTA no sino sem e-mail, M1, B4) e `tests/treinamentos-corte.db.test.ts`.
- Arquivos tocados: `prisma/schema.prisma`, `prisma/migrations/20261225090000_treinamentos_resumo/`, `src/servidor/{avisos,treinamentos-avisos,treinamentos-regras,documentos-baixa}.ts`, `src/app/componentes/rotulos.ts`, testes citados.
