# Auditorias internas — Fatia 3 de 3: importar a planilha do auditor externo

Repositório: `/home/user/vigen-novo` (main, sem commit/push, sem `git stash`). Não toquei em `e2e/rnc.spec.ts`, `casca-menu.tsx` nem `esqueleto.tsx` (modificados por outro agente).

## O que foi feito

- **Tela `/auditorias/importar`** (só Gestor de Auditorias; Usuário vê "sem permissão", sem módulo vai a /inicio): escolher unidade, enviar .xlsx, prévia, confirmar.
- **Leitura** (`auditorias-planilha-xlsx.ts`, exceljs): extensão .xlsx, assinatura zip `PK`, leitura do diretório central do zip ANTES de abrir (máx. 400 arquivos internos, 60 MB descompactados no total, 40 MB por arquivo, taxa de compressão > 200 em arquivo grande recusada, zip64 recusado, exige `[Content_Types].xml` e `xl/workbook.xml`). Limites: 4 MB (a Vercel corta corpo > 4,5 MB), 30 abas, 3000 linhas/aba, 40 colunas, 5000 itens. Arquivo só em memória; nunca gravado.
- **Interpretação** (`auditorias-planilha.ts`, pura): rótulos Processo/Auditados/Auditor (+Acompanhante com quebra de linha)/Data/Índice; colunas localizadas pelo cabeçalho (Cláusulas/Questões/Evidências), com fallback B–F; referência interna entre cláusula e questão; resultado c/o/nc/om normalizado (caixa e espaços); linhas vazias ignoradas; linha de capítulo = só a coluna da cláusula (aceita células mescladas); resultado desconhecido, cláusula ou questão em branco viram "erro de leitura" (linha não é importada); item sem resultado entra como não respondido. Período em texto livre (`26 a 28/10/2026`, `03/11/2026`, `30/10 a 03/11/2026`...). Todo texto vira texto puro (sem HTML, sem controle) e é cortado por campo.
- **Prévia**: por aba, processo, auditados, auditor, datas, contagem C/O/NC/OM, índice calculado vs planilha (aviso se divergir > 0,5 p.p.; vale o calculado), erros de leitura, área do Vigen (select, sugerida por semelhança de nome, só áreas ativas da unidade), NCs com "Criar RNC" marcado por padrão, aba sem itens não importável. Campos gerais editáveis (título, norma, auditor externo, acompanhante, datas; data manual obrigatória se não leu).
- **Confirmação** (`auditorias-importar.ts`): o navegador guarda o arquivo e o reenvia; o servidor RELÊ a planilha e confere o hash com o da prévia. Da tela só vêm escolhas (abas, área, chaves `aba:linha` das NCs com RNC, datas), todas validadas contra o arquivo. Uma transação: auditoria `CONCLUIDA`/origem `IMPORTADA`, auditor externo texto, processos, itens, constatações e RNCs só das NCs marcadas (reaproveita `abrirRncDaConstatacao`: área ativa e da unidade, numeração, avisos enviados após o commit). Linhas com erro exigem aceite explícito.
- **Idempotência**: hash SHA-256 do arquivo + empresa guardado no Historico (`Auditoria`/`importada`), conferido dentro da transação com a empresa travada. Repetido ou simultâneo é recusado ("já foi importado (AUD-…)"); falha desfaz tudo e não bloqueia nova tentativa. Sem mudança de schema.
- **Historico**: quem, quando, nome do arquivo (sem caminho/HTML), nº de abas/itens/constatações/RNCs/linhas ignoradas; sem texto de evidência.
- **Ajuste em fatia 2** (`auditorias-rnc.ts`): `tipoRncDaNorma` com norma combinada (ex.: "9001 / 14001 / 45001") devolve Qualidade (antes cairia em Meio ambiente). Norma única mantém a regra.
- **Config**: novo `next.config.ts` só com `serverExternalPackages: ["exceljs"]` (ver M2 abaixo: o limite global de Server Actions NÃO foi alterado).

## Dependências / npm audit

`exceljs@4.4.0` adicionado. Para não trazer vulnerabilidade alta nova, `overrides` em `package.json`: `unzipper ^0.12.5` (zip slip) e `uuid ^11.1.1`. Antes: 7 (1 moderada, 5 altas, 1 crítica); agora 12 (6 moderadas, 5 altas, 1 crítica): **nenhuma alta/crítica nova**; as 5 novas moderadas vêm de `glob` (CLI) via `archiver` do exceljs e não têm correção sem quebrar. `npm audit fix --force` sugeriria exceljs 1.7.0 (downgrade), não aplicado.

## Arquivos

Novos: `src/servidor/auditorias-planilha.ts`, `auditorias-planilha-xlsx.ts`, `auditorias-importar.ts`; `src/app/(logado)/auditorias/importar/{acoes.ts,formulario.tsx}`; `next.config.ts`; `tests/auditorias-planilha.test.ts` (17), `tests/auditorias-importar.db.test.ts` (12), `tests/apoio/planilha-auditoria.ts`, `tests/fixtures/auditoria-externa-ficticia.xlsx` (fictício, gerado por `scripts/gerar-planilha-auditoria-ficticia.ts`); `e2e/auditorias2-importar.spec.ts` (2; o "2" no nome faz rodar DEPOIS de `auditorias.spec.ts`, que depende da contagem de constatações).
Alterados: `importar/page.tsx`, `auditorias-rnc.ts`, `package.json`, `package-lock.json`.

## Resultados

- `tsc` limpo; ESLint 0 erros (33 avisos antigos).
- Vitest, banco novo `aud7_teste`: 518 testes, 516 passaram; 2 falhas (`convites` "Reenviar simultâneo" e `resumo-diario`) por oscilação sob carga, passam isoladas (28/28).
- Cobertura nova: colunas deslocadas, caixa/espaços do resultado, capítulos, resultado inválido, índice divergente, HTML, datas, arquivo vazio/grande/sem zip/zip sem xlsx, abas e linhas demais, zip bomb, prévia adulterada (NC/aba inexistente, arquivo trocado, NC de aba não escolhida), RNC só das marcadas, idempotência (repetido e simultâneo), rollback, área de outra unidade/empresa/inativa, permissão (Usuário, sem acesso, Gestor de outra unidade), isolamento entre empresas, Historico sem evidência.
- Playwright, banco novo `aud7b_e2e_teste` (`CI=1`): 42 passaram. Tela conferida em captura de imagem.

## Pontos para o Eric

- Item de NC sem evidência é aceito (aviso "sem evidência" na prévia; a constatação usa a questão como descrição), diferente da conclusão manual, que exige evidência.
- Mesmo arquivo importado em outra unidade da mesma empresa também é recusado (chave = empresa + arquivo).
- O texto de cláusula é guardado inteiro ("4.4. Sistema de Gestão…", até 300 caracteres).
- Limite de 4 MB (e não 5) por causa do teto de corpo da Vercel; `bodySizeLimit` de 5 MB é global.
- A validação do zip lê tamanhos declarados no diretório central; o JSZip do exceljs confere o tamanho real ao descompactar.
- `docs/06-desenho-modulos.md` continua inexistente; este relatório é o registro.

## Como validar

```
psql -h /tmp -p 5433 -U postgres -qc "create database aud8_teste"
DATABASE_URL=postgresql://postgres@localhost:5433/aud8_teste npx prisma migrate deploy
env -u DATABASE_URL DATABASE_URL_TESTE=postgresql://postgres@localhost:5433/aud8_teste npx vitest run tests/auditorias-planilha.test.ts tests/auditorias-importar.db.test.ts
env -u DATABASE_URL CI=1 DATABASE_URL_E2E=<outro banco _teste migrado> npx playwright test --trace off
```
Tela: `/auditorias/importar` como Gestor, enviando `tests/fixtures/auditoria-externa-ficticia.xlsx`.

## Correções do QA

- **M1 (zip bomb)**: `conferirZip` agora descompacta CADA entrada antes do exceljs, com limite REAL de bytes (`inflateRawSync` com `maxOutputLength` = tamanho declarado + 1), usando os offsets do diretório central. Declarado diferente do real (menor ou maior) é recusado; soma real > 60 MB ou entrada > 40 MB também; método de compressão diferente de armazenado/deflate é recusado. Teste: zip de 50 MB reais com tamanho declarado adulterado para 1000 bytes é recusado em < 1,5 s sem inflar os 50 MB; declarado maior que o real também é recusado.
- **M2 (limite de corpo)**: removido `serverActions.bodySizeLimit` (Server Actions voltam a 1 MB). Envio e confirmação passaram para o Route Handler `src/app/(logado)/auditorias/importar/enviar/route.ts` (lógica em `src/servidor/auditorias-importar-http.ts`): 401 sem sessão, 403 sem Gestor de Auditorias, 403 para `Origin` de outro site, 413 por `Content-Length` > 4 MB + 64 KB ANTES de ler o corpo e 413 durante a leitura (contagem real de bytes, também sem Content-Length), 400 para formato/extensão inválidos e erros de regra. `acoes.ts` foi removido; `formulario.tsx` usa `fetch` e `router.push` ao confirmar. Testes: unitários (401/403/403 origem/413 sem ler o corpo/413 chunked/200/400) e e2e (401, 403, 413 por HTTP).
- **M3 (idempotência)**: a chave agora é hash + empresa + UNIDADE (a consulta ao Historico filtra por `hash` e `unidadeId`). Teste: o mesmo arquivo entra em outra unidade (AUD-002-26) e é recusado ao repetir na mesma.
- **Resultados** (bancos novos `aud8_teste` e `aud8_e2e_teste`): `tsc` limpo; ESLint 0 erros (33 avisos antigos); Vitest 521 testes, 520 passaram, 1 oscilação antiga de carga (`resumo-diario`, passa isolado 7/7); Playwright 43/43. `npm audit --omit=dev`: 12 (6 moderadas, 5 altas, 1 crítica) contra 7 antes do exceljs; as altas e a crítica são as mesmas de antes (prisma/effect/mysql2/deepmerge-ts, cross-spawn); as 5 novas são moderadas (`glob` via archiver do exceljs).
