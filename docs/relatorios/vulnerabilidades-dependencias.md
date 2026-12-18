# Vulnerabilidades de dependências (`npm audit --omit=dev`)

Repositório: /home/user/vigen-novo. Antes: 12 (1 crítica, 5 altas, 6 moderadas). Depois: **0**.
Alterados apenas `package.json` (2 overrides) e `package-lock.json`. Sem commit.

## Tabela antes/depois

| Pacote | Sev. | Cadeia / por que existe | Uso | Correção | Depois |
|---|---|---|---|---|---|
| cross-spawn 7.0.6 | crítica | prisma → @prisma/dev → foreground-child (também eslint) | só CLI/dev (prisma, eslint) | `npm audit fix` (lock): 7.1.2 | ok |
| deepmerge-ts 7.1.5 | alta | prisma → @prisma/config | só CLI prisma (generate/migrate) | prisma 7.10.0 → 7.10.1 (patch) puxa 8.0.2 | ok |
| @prisma/config, prisma (alta, via deepmerge-ts/effect/mysql2) | alta | devDependency direta; @prisma/client a referencia como peer | CLI, não roda em produção | prisma/client em 7.10.1 + correções abaixo | ok |
| mysql2 3.15.3 | alta | prisma → @prisma/dev (servidor dev; **projeto é Postgres**, mysql2 nunca é usado) | nenhum | lock atualizado para 3.24.4 (fora da faixa <=3.23.0) | ok |
| fast-uri 3.1.8 | moderada | prisma → @prisma/dev → @prisma/streams-local → ajv | só CLI | lock: 3.1.9 | ok |
| effect 3.20.0 | alta | prisma → @prisma/config (pinado exato) | só CLI | **override** `effect: ^3.22.1` (resolveu 3.22.6, mesma linha 3.x) | ok |
| glob 7.2.3, archiver-utils, zip-stream, archiver (moderadas) | moderada | exceljs 4.4.0 (última versão) → archiver 5 → archiver-utils → glob 7 | runtime: importação/geração xlsx (`src/servidor/auditorias-planilha-xlsx.ts`) | **override** `glob: ^15.0.5` | ok |

## O que foi feito
1. `npm audit fix --omit=dev` (sem `--force`): atualizou só o lock (prisma 7.10.1 patch, cross-spawn, deepmerge-ts, fast-uri, mysql2...). Restaram 8.
2. Overrides em `package.json`: `effect ^3.22.1` e `glob ^15.0.5`, depois `npm install`. Resultado: 0 vulnerabilidades.
3. Nenhum upgrade maior de Next/React/Prisma/TS. Nenhuma dependência removida (mysql2 é transitiva de dev do Prisma, não declarada).

## Risco do override de glob (a decisão que merece atenção)
- archiver 5 / archiver-utils 2 e 3 foram escritos para glob 7; o override força glob 15 (API diferente). A falha do advisory (opção `ignore` absoluta com chaves no cwd) só vale para `archiver.glob()`/`file.expand`, que o exceljs não chama: ele só usa `append`/`finalize`. O archiver 5 usa `readdir-glob` no `.glob()`, e o `glob` de archiver-utils só atua em `file.expand`, também não usado.
- Verificado: `require('exceljs')`, escrita e leitura de xlsx em memória, `WorkbookWriter` em streaming e `archiver('zip')` com append/finalize funcionam. Testes de importação xlsx passam.
- Alternativa descartada: `archiver@8` é ESM-only e de API diferente; o exceljs 4.4.0 (último) pede `^5`, então exigiria fork ou troca de biblioteca. Se o exceljs lançar versão com archiver novo, remover os overrides.
- O override de `effect` só afeta o CLI do Prisma; se `prisma generate`/`migrate deploy` falhar após um upgrade do Prisma, remova-o.

## Prova
- `npm audit --omit=dev`: found 0 vulnerabilities.
- `npx tsc --noEmit -p .`: limpo.
- `npm run lint`: 0 erros (33 avisos já existentes).
- `npm run build` (next build): passou.
- vitest completo em banco novo `deps_teste` (inclui `auditorias-planilha*`): 41 arquivos, 521 testes, todos passando.
- Playwright em banco novo `deps_e2e_teste`: 43/43 passando.
- `prisma migrate deploy` e `prisma generate` (7.10.1) OK nos bancos novos.

## Observações
- Se o dev server estiver aberto, reinicie (o `prisma generate` regravou `src/generated/prisma`).
- Bancos `deps_teste` e `deps_e2e_teste` ficaram no Postgres da porta 5433 (descartáveis).
- Prisma 8 (rc) e effect 4 não foram adotados: são upgrades maiores, não necessários agora.
