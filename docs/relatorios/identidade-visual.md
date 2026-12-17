# Identidade visual da empresa (17/12/2026)

Repositório: /home/user/vigen-novo (main, HEAD 651823c). Nada commitado nem enviado. Decisão do Eric: logo, cores e fonte valem só em exportações e no certificado; telas inalteradas.

## O que foi feito

1. **Armazenamento (R2).** Não havia abstração. Criei `src/servidor/armazenamento.ts` (interface `gravar/ler/urlTemporaria/apagar`; funções por empresa; implementação em memória) e `src/servidor/infra/armazenamento-r2.ts` (único lugar com `@aws-sdk/*`, exigido por `tests/portabilidade.test.ts`). Dependências novas: `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`.
   - Chaves sempre `empresas/<empresaId>/...`, conferidas no serviço (`exigirChaveDaEmpresa`: prefixo exato, sem `..`) e por CHECK no banco.
   - URL temporária limitada a 300 s (máximo imposto no código). Nunca público.
   - Sem as quatro variáveis `R2_*`: só as operações de arquivo lançam `ArmazenamentoIndisponivel` (mensagem clara, sem valores de configuração); o resto funciona. Falhas do fornecedor são logadas só pelo nome do erro, nunca endpoint ou chaves.
   - `.env.example` e `docs/portabilidade.md` atualizados (variáveis, regra, checklist de troca).
2. **Modelo** `IdentidadeVisual` (1:1 com Empresa, PK `empresaId`, `versao`, logo: chave/tipo/tamanho/largura/altura, cores, fonte, `atualizadoEm/Por`). Migração `20261228090000_identidade_visual`, aditiva e idempotente (rodei duas vezes e reexecutei o SQL à mão sem erro). CHECKs: cor `#RRGGBB`, fonte na lista, logo tudo-ou-nada, só png/jpeg, 1 B a 1 MB, 16 a 4096 px, chave dentro de `empresas/<própria empresa>/`. Nota: como a tabela é 1:1 com a Empresa (PK = empresaId, igual a `ConfiguracaoDocumento`), a FK é simples e não composta; não há outra entidade para compor.
3. **Serviço** `src/servidor/identidade-visual.ts` (Administrador, papel relido do banco): `obterIdentidade`, `salvarCoresEFonte`, `trocarLogo`, `removerLogo`, `urlPreviaDoLogo`. Trava otimista por `versao` (0 = cria). Histórico (insert-only) registra `identidade-cores-alteradas`, `identidade-logo-trocado`, `identidade-logo-removido` com metadados, nunca conteúdo nem chave. A troca valida pelos bytes antes de tocar no armazenamento, apaga o arquivo novo se o banco falhar (sem órfão) e o antigo depois de trocar. Remover apaga o arquivo; o histórico fica.
4. **Regras puras** `src/servidor/identidade-regras.ts`:
   - Logo: assinatura PNG/JPEG e leitura de dimensões do IHDR/SOF; tipo e nome enviados pelo navegador são ignorados; SVG recusado (inclusive disfarçado); ≤ 1 MB; 16 a 4096 px e ≤ 12 MP.
   - Contraste WCAG AA (4,5:1). Decisão de regra: como "texto branco ou preto" sempre passa para alguma das duas, a regra ficou **cor principal = fundo de cabeçalho com texto branco** e **cor de apoio = faixas com texto preto**; cada cor é recusada com mensagem clara se o texto previsto ficar ilegível (ex.: amarelo como principal).
   - Fontes (OFL): Inter (padrão), Open Sans, Lato, Source Sans 3, Merriweather. Só o identificador é guardado. Padrões de cor: `#1F3A5F` / `#E6ECF3`.
5. **Tela** Configurações → Identidade visual (`/configuracoes/identidade`, item novo no menu, só Administrador), padrão das outras abas: logo (prévia por URL temporária, enviar/remover), cores e fonte, pré-visualização do cabeçalho de exportação, link para planilha de exemplo (dados fictícios). Envio do logo por rota própria (`/configuracoes/identidade/logo`), pois o limite de 1 MB das Server Actions não comporta o arquivo mais o multipart.
6. **Aplicação.**
   - **Excel:** `src/servidor/exportacao-excel.ts` (`montarXlsx`): logo e nome da empresa no cabeçalho, cor principal (com texto de maior contraste) no cabeçalho da tabela, cor de apoio nas linhas alternadas, neutralização de fórmula, logo ausente ou armazenamento fora do ar = segue só com o nome. **Hoje todas as exportações existentes do Vigen são CSV (sem mudança, como pedido); não existe export em Excel de módulo.** Por isso o helper está pronto e provado pela planilha de exemplo (`/configuracoes/identidade/exemplo`, só Administrador), mas nenhum módulo o chama ainda. A fonte não é aplicada no Excel (o Excel troca fonte não instalada no computador de quem abre); fica para o certificado.
   - **E-mails:** o envio atual é texto puro pelo Resend (sem HTML). Escolha segura: **omitir a logo e não mudar nada** (URL temporária não serve em e-mail; CID exigiria migrar para HTML/multipart e o Resend por `fetch`). Quando houver e-mail HTML, usar só o nome da empresa ou anexo CID de `identidadeDaEmpresa().lerLogo()`.
   - **Certificado:** `identidadeDaEmpresa(empresaId)` devolve nome, cores (com padrões), cor de texto sobre a principal, fonte (id, nome, família) e `lerLogo()` (bytes, tipo, dimensões; `null` se não houver). Serviço interno: empresa vem da sessão.

## Arquivos
Novos: `src/servidor/{armazenamento,identidade-regras,identidade-visual,exportacao-excel}.ts`, `src/servidor/infra/armazenamento-r2.ts`, `src/app/(logado)/configuracoes/identidade/{page.tsx,acoes.ts,formulario-logo.tsx,logo/route.ts,exemplo/route.ts}`, `prisma/migrations/20261228090000_identidade_visual/`, `tests/{identidade-regras.test.ts,identidade-visual.db.test.ts,apoio/logos.ts}`, `e2e/identidade-visual.spec.ts`.
Alterados: `prisma/schema.prisma`, `src/servidor/navegacao.ts`, `.env.example`, `docs/portabilidade.md`, `package.json`, `package-lock.json`.

## Provas
- `tsc --noEmit`: sem erros. `npm run lint`: 0 erros (33 avisos já existentes).
- Vitest completo (banco local): 55 arquivos, 738 testes passando. Cobrem magic number, tamanho (1 MB exato passa), SVG recusado, dimensões, contraste, só Administrador (Gestor do SGI e Usuário recusados), isolamento de arquivos (empresa A não lê, não pede URL, não grava na chave da B; `..` recusado), CHECKs do banco, falha fechada sem R2 (banco intocado, cores seguem), trava otimista sem arquivo órfão, histórico sem conteúdo, Excel com cor e logo da empresa que pede.
- Build: passou (Playwright faz `next build`). Playwright completo: 61 de 61, incluindo `e2e/identidade-visual.spec.ts` (Usuário comum negado em tela, exemplo e upload; Administrador: contraste recusado, cores salvas, SVG recusado, PNG sem R2 com mensagem clara, planilha de exemplo baixa).
- Bancos que criei (`idv_teste`, `idv_e2e_teste`) apagados. O Postgres local estava parado; subi com `pg_ctl` (porta 5433, `/tmp/pgdata`) e deixei rodando.

## Pendente e atenção
- **Não testado contra o R2 real** (não há credenciais aqui). Conferir em produção: enviar logo, ver a prévia (a URL assinada aponta para `R2_ENDPOINT`; o bucket privado não precisa de CORS para `<img>`) e baixar a planilha de exemplo. A migração roda no deploy de produção (`vercel-build`).
- Logo não é reprocessado (o `sharp` só existe como dependência transitiva do Next, não declarada): é validado, não recomprimido, e metadados EXIF/texto do arquivo são mantidos. Se o Eric quiser, adicionar `sharp` como dependência para reencodar e remover metadados.
- Quirk já existente do app (não corrigido): a mensagem de erro fica em cookie por 5 s e pode reaparecer após uma ação seguinte bem-sucedida (o e2e filtra pelo texto).
- Próximos passos: módulos escolherem exportar em Excel via `montarXlsx`; certificado PDF usando `identidadeDaEmpresa`; empacotar as fontes OFL (arquivos .ttf) quando o PDF for gerado.

## Correções pós-QA

Feitas no repositório vigen-novo (sem commit). Prova: tsc limpo, lint 0 erros, vitest 743/743 em banco novo, build ok, Playwright (identidade-visual + mobile, incluindo `/configuracoes/identidade` a 390 px e 390/768/1440 sem rolagem horizontal).

- M1: `logo/route.ts` lê `req.body` em stream com contador e cancela acima de 1 MB + 64 KB (413), com ou sem Content-Length. Teste `tests/identidade-logo-rota.test.ts` (corpo de 50 MB sem Content-Length: 413 e menos de 5 MB lidos).
- M2: `armazenamento.ts` loga `diagnosticoSeguro(e)`: só nome, Code e `$metadata.httpStatusCode` (valores validados por regex; nunca mensagem, endpoint, bucket, chave). Mensagem ao usuário continua genérica. Teste unitário.
- M3: página sem estilos inline, com `identidade.module.css` (tokens de globals.css, grade `minmax(0,1fr)`, quebra de linha). Só as 3 variáveis de cor da prévia (`--previa-principal/-apoio/-texto`) ficam inline.
- B1: URL assinada com `ResponseContentType` do tipo salvo do logo e `ResponseContentDisposition: inline` (parâmetro `tipo` novo em `urlTemporaria`).
- B2: `trocarLogo` confere a versão atual antes de gravar no R2 (conflito não cria arquivo; a transação confere de novo).
- B4: inclusão do logo em `montarXlsx` em try/catch; segue só com o nome. Teste.
- B5: versão ausente, vazia ou não inteira vira "Versão ausente ou inválida..." na rota, nas actions (`versaoDe`) e no serviço (NaN). Teste.
- Não tratado: B3 (falso positivo de "<svg") e reprocessar logo com sharp (decisão do Eric).

## Limpeza de metadados do logo (sharp)

Feita em vigen-novo (sem commit). Decisão do Eric: remover EXIF/GPS/ICC/texto do logo enviado.

- `src/servidor/identidade-imagem.ts` (novo, só servidor): `limparLogo(bytes, tipo)` decodifica e reencoda com `sharp` (PNG para PNG, JPEG para JPEG qualidade 90), sem `withMetadata` (nada de EXIF/GPS/ICC/tEXt sai), com `.rotate()` antes (aplica a orientação EXIF), maior lado limitado a 1200 px sem ampliar, `limitInputPixels` = 12 MP (a decodificação real recusa cabeçalho que mente sobre as dimensões), `failOn: "error"`. Falha ao decodificar = "Não foi possível ler a imagem do logo: o arquivo está corrompido..." (resolve B4 no envio). Saída acima de 1 MB é recusada com mensagem clara (o CHECK do banco continua valendo).
- `trocarLogo` valida pelos bytes (`validarLogo`, como antes) e grava no armazenamento os bytes LIMPOS; o tipo (Content-Type) vem do formato de saída; tamanho, largura e altura no banco e no histórico são os da imagem reencodada.
- B3: removida a checagem `includes("<svg")` nos primeiros 512 bytes (falso positivo em binário); o bloqueio de SVG por início do arquivo (`<svg`, `<?xml`, `<!doctype`) permanece, e qualquer outro formato cai em "Formato não aceito" pela assinatura.
- Rota `logo/route.ts`: `export const runtime = "nodejs"`.
- `sharp` declarado em `package.json` (`^0.35.6`; era só transitiva do Next, 0.35.5). `npm audit --omit=dev`: 0 vulnerabilidades. O Next já externaliza `sharp` por padrão: `next.config.ts` não precisou de `serverExternalPackages`. Build local ok e o rastreamento (`.nft.json`) da rota inclui `sharp-linux-x64` e o `.node` correspondente; o `package-lock.json` traz os binários `@img/sharp-linux-x64` e libvips, então a Vercel (Linux x64) instala o binário certo. Não testei o deploy real na Vercel.
- Testes: `tests/identidade-imagem.test.ts` (7: JPEG com EXIF/GPS sai sem EXIF, rotação EXIF aplicada, PNG com tEXt sai sem, redução a 1200 px sem ampliar, corrompido PNG e JPEG recusados, 4000x4000 recusado por pixels, cabeçalho mentiroso recusado) e um teste de banco (arquivo guardado sem metadados, dimensões/tamanho reais, corrompido recusado sem arquivo órfão). Fixtures reais em `tests/apoio/logos.ts` (`pngReal`, `jpegReal`); testes de banco e o e2e passaram a usar imagens reais, pois o serviço agora decodifica.
- Provas: `tsc` limpo; `npm run lint` 0 erros; vitest completo 57 arquivos, 751 testes passando (banco novo, depois apagado); `npm audit --omit=dev` 0; `npm run build` ok; Playwright `identidade-visual` + `mobile` 4/4 (banco e2e novo, depois apagado). Bancos criados (`exif_teste`, `exif_e2e_teste`) apagados.
- Atenção: logos já enviados antes desta mudança continuam com os metadados originais; para limpá-los, reenviar o logo. PNG animado vira só o primeiro quadro; PNG/JPEG com perfil ICC é convertido para sRGB (as cores podem mudar levemente em imagens de gamut amplo/CMYK).
