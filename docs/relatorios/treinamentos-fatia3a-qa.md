# QA — Treinamentos fatia 3a (eficácia)

Veredito: **aprovado com ressalvas**, sem Alto nem Médio.
Provas do QA: migrate deploy em banco novo (45 migrações), reaplicação idempotente, migrate diff vazio, tsc limpo, lint 0 erros, vitest 704/704.

Aprovados: isolamento (FKs compostas, ação com origem TREINAMENTO na mesma transação), permissões no serviço (Gestor da unidade ou líder indicado; evidência só para quem avalia), append-only com correção/motivo/trava/conflito, migrações seguras no Neon (090100 não sobrescreve subconjuntos e é idempotente), sem regressão no Plano/RNC, resumo de 3 dias sem dados pessoais, regra de reciclagem por não eficaz.

## Baixos (registrados)
- B1 avaliação possível em turma anterior ao início da exigência (via POST).
- B2 consulta de chaves `treino-eficacia:` sem limite.
- B3 `cortada` ignorado na varredura de eficácia.
- B4 nome do líder visível a quem vê a turma.

## Decisões do Eric
- Empresa com exatamente as 7 origens ganha a 8ª (Treinamento); Administrador pode desmarcar.
- Avaliação por turma (pergunta aberta ao Eric).

## Publicação
Publicado: commit 4349f8f, deploy dpl_GfY8MUUB5dKjSJ5TPKExMGjqFci7 READY. Eric pediu em seguida avaliação por pessoa (seleção parcial) — fatia 3b.
