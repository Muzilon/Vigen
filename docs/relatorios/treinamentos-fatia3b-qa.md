# QA — Treinamentos fatia 3b (eficácia por pessoa)

Veredito: **aprovado com ressalvas**, sem Alto. tsc limpo, lint 0 erros, vitest 710/710, migração reaplicável, ADD VALUE PALESTRA seguro, simulação de produção: backfill correto (cadeia de correção, ausentes fora, sem mistura de empresas) e idempotente. O backfill é chamado pela própria migração.

## Médios
- **M1** Avaliação gravada pelo código 3a na janela de deploy fica sem linhas por pessoa (turma aparece Pendente). Só recuperação manual.
- **M2** Backfill aborta inteiro se uma correção 3a aponta para pessoa sem linha-alvo (gatilho de coerência) — derruba conversões de outras empresas.
- **M3** Gestor só da unidade da pessoa (outra unidade da turma) não consegue avaliar; turma nunca conclui, apesar da tela dizer o contrário.

## Baixos
B1 evidência única por lote visível a Gestor parcial; B2 corte de varredura; B3 ids md5; B4 registro em 06-desenho-modulos.

## Encaminhamento
M1: backfill também na rotina diária. M2: backfill tolerante (só converte correção com alvo existente; senão trata como original). M3: Gestor da unidade da pessoa avalia só as suas pessoas na turma (conforme a regra apresentada ao Eric).

## Re-QA e publicação
Re-QA (leitura de código): M1, M2, M3 e B1 corretos, sem vazamento; sem Alto/Médio. O re-QA não conseguiu rodar testes de banco; rodei eu: migrate deploy em banco novo + vitest 714/714.
Baixos abertos: código de ação de pessoas de outra unidade visível; metadados da turma visíveis ao Gestor de outra unidade; conversão preguiçosa pode dar timeout com volume (monitorar); Gestor de outra unidade sem sino/resumo próprio.
Publicado: commit 651823c, deploy dpl_4ApTBGPjhsD4ygQLnQrLpDYRkk1v READY.
