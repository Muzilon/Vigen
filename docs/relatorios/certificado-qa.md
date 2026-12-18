# QA — Certificado de treinamento

Veredito: **aprovado com ressalvas**, sem Alto. tsc limpo, lint 0 erros, vitest 780/780 em banco novo; PDF conferido com pdftotext/pdffonts (fontes embutidas, acentos). npm audit não rodou (400); build não rodado pelo QA.
OK: validação pública (256 bits, sem enumeração, só nome reduzido/treinamento/data/status, noindex), isolamento e permissões no serviço, chaves R2 por empresa, imutabilidade (triggers, FKs compostas, hash, advisory lock), campos da NR-1 e bloqueio por dados faltando.

## Médios
- M1 upload do assinado sem limite em stream (usa req.formData direto) — reaproveitar `lerCorpoLimitado` da logo.
- M2 texto cortado nas folhas de continuação (quebra a 9 pt, desenho a 10 pt).
- M3 truncamento silencioso de qualificação do instrutor/responsável e local (campos exigidos pela NR-1).
- M4 QR pode usar host da requisição se APP_URL faltar; exigir APP_URL em produção.

## Baixos
Aviso de truncamento; nome muito longo a 20 pt; lote serializado por empresa; download registrado fora de transação; Origin/CSRF na rota de anexo; Cache-Control da validação pública a confirmar.

## Decisões do Eric
- Segunda via cancela a anterior automaticamente? (pergunta aberta)
- Rate-limit da validação pública (WAF Vercel) — risco baixo.
- Anexo 4 MB (limite de corpo da Vercel).

## Correções e publicação
M1–M4 corrigidos (stream limitado + Origin, fonte única nas continuações, campos da NR-1 sem truncar, APP_URL obrigatória em produção, no-store). vitest 784, build OK, Playwright 63, npm audit 0.
Publicado: commit bd1e5fc, deploy dpl_AaCwzhPZjKoLLQnV9qcXsrmNqeLW READY. Pendente: regra da segunda via (Eric), rate-limit público, anexo 4 MB.

Segunda via cancela a anterior (decisão do Eric): commit 9155e37, deploy dpl_968KLDUk3krT51vEdPDgrmHfvXpS READY. Gatilho de restrição adiado garante 1 vigente por pessoa/turma; migração 20261230090000 idempotente. vitest 789, Playwright 63.
