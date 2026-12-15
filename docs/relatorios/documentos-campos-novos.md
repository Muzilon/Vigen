# Documento — campos novos (Processo, Descrição, Responsável, Unidade)

Repositório: `/home/user/vigen-novo` (sem commit, como pedido).

## O que foi feito
- **Migração** `prisma/migrations/20261216120000_documento_campos_novos`: aditiva; 4 colunas opcionais em `Documento` (`processo`, `descricao`, `responsavelId`, `unidadeId`), 2 índices e 2 FKs compostas `(id, empresaId)` para `Usuario` e `Unidade`. Documentos existentes ficam com NULL.
- **Processo**: não existe entidade de processo no schema; ficou **texto curto opcional (120 caracteres)**. Vira FK quando o Mapa de Processos existir (nota na tela do Novo).
- **Descrição**: texto opcional, até 1000 (mesmo limite dos outros textos do módulo).
- **Responsável**: FK composta para `Usuario`; o servidor exige usuário da mesma empresa e **ativo** (ao criar e ao trocar). Manter um responsável que foi inativado depois não trava a edição de outros campos. Na lista mestra a coluna "Responsável" usa o campo; vazio, cai na regra anterior (elaborador da revisão aberta, publicador da vigente, criador).
- **Unidade**: FK composta para `Unidade` (mesma empresa, ativa).
- Servidor: novo `src/servidor/documentos-campos.ts` (`validarCampos`, `editarCamposDocumento`, `opcoesCamposDocumento`). `criarDocumento` aceita os campos. Edição só para Gestor em Documentos na unidade do documento, com trava otimista (`versao`), proibida em obsoleto/cancelado.
- **Historico** (insert-only): ação `campos-alterados` com os NOMES dos campos e `de/para` (ids) de responsável e unidade; nunca grava o texto livre. Sem alteração real, nada é gravado (versão não sobe).
- **Telas**: Novo (Processo, Responsável, Unidade, Descrição); Detalhe (linhas no Resumo, responsável no cabeçalho, formulário "Editar processo, descrição, responsável e unidade" para quem gere); Lista mestra (nota "Unidade: X" sob o título, pílulas de filtro Unidade e Responsável, opções só do que a pessoa já vê).
- **CSV**: exportação da lista (`/documentos/exportar`) ganhou colunas Unidade, Processo, Descrição (Responsável já existia); a lista completa (`lista-mestra/exportar`) ganhou Unidade, Responsável, Processo, Descrição. Mesma neutralização de fórmula (`celula`). Auditoria da exportação inclui os novos filtros (ids).

## Como Unidade convive com a visibilidade (opção mais restritiva)
A visibilidade (`visibilidade-documento.ts`, `filtroDeEscopoDocumento`) continua derivando a unidade **só da área**; o campo novo **não é lido por nenhuma regra de acesso**. Para nunca divergirem:
- Com área: a unidade tem de ser a da área (omitida, assume a da área; diferente, é recusada).
- Sem área (empresa toda): só a Corporativa ou nenhuma.
- Na lista, a unidade mostrada é a gravada; para documentos antigos, a da área. Os filtros Unidade/Responsável da URL só estreitam a lista já visível (id fora do formato vira "sem filtro").
- Consequência: o seletor Unidade do Novo hoje é praticamente derivado da área (padrão "Automática"). Fica pronto para o dia em que a regra de acesso passar a usar a unidade do documento (decisão futura, não tomada aqui). Na edição, o campo só aparece para documento sem área.

## Divergências / decisões para o Eric
- No design o Responsável tem asterisco (obrigatório); mantive **opcional** (documentos antigos e solicitações aceitas não têm). Se quiser obrigatório só no Novo, é uma linha.
- O design não tem coluna Unidade nem pílulas Unidade/Responsável na lista; coloquei a unidade como nota sob o título e as duas pílulas (decisão minha, fácil de remover).
- Documento criado por aceite de solicitação e externo: sem processo/descrição/responsável; a unidade é gravada a partir da área no aceite.
- Responsável pode ser qualquer usuário ativo da empresa (não exige acesso ao módulo Documentos).

## Testes e verificação
- `tsc --noEmit`: limpo. Lint (`node --require ./scripts/lint-ts6.cjs ... eslint`) nos arquivos tocados: 0 erros (3 avisos já existentes). Observação: `npx eslint` direto quebra neste ambiente (TS 7); use `npm run lint`/o script do projeto.
- Novo `tests/documentos-campos.db.test.ts` (9 testes): gravação e exibição; documento sem campos; outra empresa (usuário e unidade, no servidor e no banco por FK); responsável inativo; regra unidade x área, limites e unidade inativa; visibilidade não amplia (responsável/unidade não dão acesso, filtros só estreitam, gestor do Norte não usa Sul); edição (permissão, versão, histórico sem texto livre, sem alteração, obsoleto); CSV neutralizado nas duas exportações; documento "antigo" com colunas nulas.
- Vitest completo (banco `doccampos_teste`): 445 testes. Numa execução um teste de `resumo-diario` falhou uma vez e passou isolado e na repetição completa (instabilidade já existente, não relacionada); `documentos-front` teve 2 literais ajustados aos campos novos.
- Playwright (banco `doccampos_e2e_teste`): 31/31; `documentos.spec` agora preenche os campos novos e edita o processo; `mobile.spec` passa (sem rolagem horizontal).
- **Migração com documentos existentes**: banco `doccampos_mig_teste` migrado até a anterior (via psql), documento inserido, nova migração aplicada: documento intacto com os 4 campos NULL. Migrações aplicadas também com `prisma migrate deploy` nos bancos de teste e e2e (sem reset).
- Ambiente: o Postgres da porta 5433 estava parado (pid velho); reiniciei com `pg_ctl -D /tmp/pgdata -o '-p 5433 -k /tmp'`.

## Arquivos
Novos: `prisma/migrations/20261216120000_documento_campos_novos/migration.sql`, `src/servidor/documentos-campos.ts`, `tests/documentos-campos.db.test.ts`.
Alterados: `prisma/schema.prisma`, `src/servidor/{documentos,documentos-front,documentos-mestra,documentos-tela}.ts`, `src/app/(logado)/documentos/{acoes.ts,novo/page.tsx,[id]/page.tsx,(lista)/page.tsx}`, `src/app/componentes/rotulos.ts`, `tests/documentos-front.db.test.ts`, `e2e/documentos.spec.ts`.

## Pendente
- Registro em `docs/06-desenho-modulos.md` ("Pxx entregue"): o arquivo não existe em `vigen-novo/docs` e não foi tocado; o agente principal registra se quiser.
- Revisão pelo `agente-qa-revisao` (mudança de schema e de isolamento entre empresas).
- Responsável como FK de processo e Unidade como regra de acesso: decisões futuras.

## Correção pós-QA (Médio 2): unidade sempre da área atual
- Com área, a unidade exibida, filtrada (pílula e opções) e exportada (os dois CSVs) é SEMPRE `area.unidadeId` atual; `Documento.unidadeId` é ignorado. O valor gravado só vale para documento sem área (Corporativa). Ajustados `documentos-front.ts` (lista/filtro/CSV), `documentos-mestra.ts` (CSV completo) e `documentos-tela.ts` (detalhe). O formulário de edição já mostrava a unidade só como texto quando há área (não editável).
- Novo teste: mudar a unidade da área reflete na lista, no filtro, nas opções, nos dois CSVs e no detalhe (`unidadeEditavel: false`).
- Verificação: tsc limpo; lint 0 erros; Vitest 446/446; Playwright em banco novo `doccampos_e2e2_teste` (migrado): ver resultado abaixo.
- Playwright: 31/31 passaram.

## Responsável obrigatório em documento novo (aprovado pelo Eric)
- Obrigatório nos três caminhos que criam documento: formulário **Novo**, **aceite de solicitação NOVO** e **cadastro de documento externo** (`exigirResponsavel` + `validarCampos`: pessoa ativa da mesma empresa). Aceite de solicitação de REVISÃO não cria documento e não exige. Documentos antigos podem ficar sem; a **edição não exige** (pode limpar). Sem migração nova.
- Servidor: `criarDocumento` e `cadastrarDocumentoExterno` exigem `responsavelId` no tipo (o compilador aponta chamadas esquecidas); `aceitarSolicitacao` recebe `responsavelId` opcional no tipo mas o exige ao criar documento. Recusa acontece antes de gastar número de código e sem consumir a solicitação. No documento externo a unidade também passa a ser gravada a partir da área.
- Telas: select "Responsável *" obrigatório no Novo, no cadastro de externo e na análise da solicitação (só quando é pedido de documento novo). `src/servidor/demo.ts` e os testes/e2e existentes passaram a informar o responsável.
- Testes (`tests/documentos-campos.db.test.ts`, 11 testes): recusa sem responsável nos três caminhos, outra empresa recusada, inativo recusado, solicitação continua pendente após recusa, revisão aceita sem responsável. e2e: `documentos.spec` e `ciencia.spec` escolhem o responsável.
- Verificação: tsc limpo; lint 0 erros; Vitest 447/447 em banco novo `doccampos_v2_teste` (no banco antigo, inchado por muitas execuções, o teste "Ciência pendente há 7 dias" estoura os 30 s por varrer todas as empresas; passa no banco novo); Playwright 31/31 em banco novo `doccampos_e2e3_teste`. O Postgres da 5433 caiu de novo e foi reiniciado.
