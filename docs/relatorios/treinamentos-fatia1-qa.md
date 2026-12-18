# QA — Treinamentos fatia 1

Veredito: **aprovado com ressalvas**. Sem Alto.

Verificado pelo QA: migrate deploy em banco novo OK; tsc limpo; lint 0 erros; vitest 661/661.

Aprovados: isolamento entre empresas, permissões por unidade, append-only e corrida da presença, migrações (aditivas, concessão idempotente só a DIRETORIA/QUALIDADE_CORPORATIVO), regras da matriz, LGPD do CPF (AES-256-GCM, HMAC com subchave HKDF, CPF fora de CSV/Histórico/e-mail/log).

## Médios
- **M1** CPF digitado na busca vai para a URL (GET) — logs, histórico, Referer.
- **M2** Chave do CPF cai silenciosamente no AUTH_SEGREDO; rotacionar a sessão tornaria CPFs ilegíveis e quebraria a unicidade.
- **M3** CPF_CHAVE ausente do .env.example.
- **M4** Ver CPF completo é GET com efeito colateral (prefetch/recarga infla a auditoria).

## Baixos
- B1 sem AAD (empresaId:pessoaId); B2 HMAC não é por empresa; B3 falha de decifra mostra "sem permissão"; B4 `mascaraDoCifrado` morto; B5 agregados de unidade pequena; B6 sem anonimização (LGPD art. 18) — decisão do Eric; B7 área sem unidade invisível; B8 "incluir pessoa" perde marcações; filtro de área só via URL.

## Encaminhamento
M1–M4 e B1–B4 vão para correção antes de publicar. B5–B8 ficam registrados.

## Correções e publicação
M1–M4 e B1–B4 corrigidos: busca só por nome/matrícula; sem fallback para AUTH_SEGREDO (falha fechada só no CPF, formato `v2:k1`); CPF_CHAVE no .env.example; "Mostrar completo" via POST; AAD `empresaId:pessoaId`; HMAC por empresa; erro técnico distinto; código morto removido.
Provas: tsc limpo, lint 0 erros, vitest 663/663, build OK, Playwright 57/57.
Publicado: commit b61489f, deploy dpl_tkTweLGgrP6WpDTmTKBgfhybFfjo READY (CPF_CHAVE criada antes pelo Eric).
Pendentes: B5–B8; decisão de anonimização de Pessoa (LGPD).
