# Treinamentos e Competências, Fatia 1 (núcleo)

Repo `/home/user/vigen-novo` (main, HEAD 7031101). Nada commitado; stash@{0} intacto.

## O que foi feito
- Schema: enums, `ModuloAcesso += TREINAMENTOS`, modelos Funcao, Pessoa, Treinamento, RequisitoTreinamento, TurmaTreinamento, ParticipacaoTreinamento (FKs compostas `(id, empresaId)`).
- Migrations `20261223090000_treinamentos` (CHECKs, índices únicos parciais, triggers de somente-inclusão na participação, triggers que recusam DELETE em Pessoa/Treinamento/Turma/Funcao, `criar_perfis_prontos` com TREINAMENTOS Gestor) e `20261223090100_treinamentos_perfis_existentes` (Gestor para DIRETORIA e QUALIDADE_CORPORATIVO já existentes, idempotente, Historico `concessao_migrada`).
- Configurações → Funções; Pessoas (lista, detalhe, cria, edita, inativa); Catálogo (com requisitos: todos, função, área = união); Turmas com presença em lote; Matriz de competências; "Minha situação"; contadores do menu (`/treinamentos/contadores`, 401/403); CSV auditado (`/treinamentos/exportar?tipo=catalogo|matriz|pessoas`); item no menu principal.
- Regras puras testadas em `src/servidor/treinamentos-regras.ts`.
- Seed demo: 4 funções, 9 pessoas (2 com login), 5 treinamentos, 7 turmas, 15 presenças.

## Decisões minhas
- Regras em `src/servidor/treinamentos-regras.ts` (o repo não tem `lib/`, mesmo desvio dos Indicadores).
- CPF: opcional; AES-256-GCM em `cpfCifrado`, HMAC em `cpfBusca` (busca e unicidade), máscara gravada em `cpfMascara`. Chave: env `CPF_CHAVE`, com fallback em `AUTH_SEGREDO` (trocar a chave sem recifrar quebra a leitura). Leitura completa só pelo Gestor via `?cpf=1`, e cada leitura grava Historico `cpf_visualizado` sem o número. CPF nunca vai em CSV (nem mascarado), nem em Historico, nem em e-mail. Mensagem de CPF duplicado não revela a pessoa.
- Usuário comum vê só catálogo, contagens das turmas da sua unidade e a própria situação. Matriz e Pessoas: Gestor da unidade. Catálogo e requisitos: Gestor de todas as unidades. Funções: ADMINISTRADOR.
- Validade calculada na leitura (turma válida mais recente + meses), sem coluna: mudar os meses recalcula. A vencer ≤ 30 dias, validade inclusiva.
- "Conforme NR-1" vale para tipo NR ou natureza RECICLAGEM.
- Pessoa exige área; a unidade vem da área. Data da turma não muda depois de haver presença; presença só na data da turma ou depois.
- Presença em lote: trava a turma, tudo ou nada, conflito por linha se mudou (`vigenteVisto`), linha igual é ignorada, correção exige motivo e cria novo registro, Historico só com contagens.
- `reciclagemPendente` existe na função pura, mas não é alimentada na fatia 1 (depende de Documentos, fatia 2).
- CSV: Historico `TreinamentoExportacao` sem o texto da busca.

## Provas (bancos novos na porta 5433)
- `migrate deploy` em banco vazio OK; `migrate diff` contra o schema vazio.
- vitest completo: 49 arquivos, 661 testes passando (novos: 16 de regras + 19 de banco).
- `npx tsc --noEmit`: limpo. `npm run lint`: 0 erros, 33 avisos (preexistentes).
- `npm run build`: OK.
- Playwright completo: 57 passaram (6 novos em `e2e/treinamentos.spec.ts` e rotas na checagem mobile 390px).
- Ajuste visual pós-captura: a tabela de presença estava espremida pelo `max-width` do form e transbordava a 390px (rótulos absolutos); corrigido na página da turma.

## Arquivos
- `prisma/schema.prisma`, 2 migrations.
- `src/servidor/`: `treinamentos-regras.ts`, `-cpf.ts`, `-base.ts`, `-funcoes.ts`, `-matriz.ts`, `-pessoas.ts`, `treinamentos.ts`; alterados `acessos.ts`, `navegacao.ts`, `demo.ts`.
- `src/app/componentes/`: `casca-menu.tsx`, `rotulos.ts`, `selo.tsx`.
- `src/app/(logado)/treinamentos/**` e `configuracoes/funcoes/**`.
- Testes: `tests/treinamentos-regras.test.ts`, `tests/treinamentos.db.test.ts`; ajustados `acessos`, `perfis`, `demo`; e2e: `treinamentos.spec.ts`, `mobile.spec.ts`, `global-setup.ts`, `apoio/estado.ts`.

## Pendente / fora da fatia
- LGPD: política de anonimização/encerramento de pessoa após o prazo legal de guarda (hoje só inativa, nunca apaga).
- Fatia 2: alertas 60/30/vencido, painel, modo auditoria, ciência de documento e Reciclagem pendente, `resumoTreinamentos` no Dashboard. Fatia 3: eficácia, Plano origem TREINAMENTO, certificado com R2.
- Perfil SESMT: não existe perfil pronto (só ANALISTA_SST em nível Usuário); nada concedido, só reportado.
- Pequenos: filtro por área na matriz só por URL; "incluir pessoa" na turma recarrega via GET e perde marcações não salvas; edição da pessoa não lista área atual se inativada; agregados de unidade pequena podem identificar pessoas.
- Registro em `docs/06-desenho-modulos.md` e revisão do `agente-qa-revisao` (isolamento e LGPD) ficam com o agente principal.

## Como validar
Banco novo, `DATABASE_URL=... npx prisma migrate deploy`; `env -u DATABASE_URL DATABASE_URL_TESTE=... npx vitest run`; `DATABASE_URL_E2E=... npx playwright test`; abrir `/treinamentos`, `/treinamentos/matriz`, uma turma e `/treinamentos/pessoas`.
