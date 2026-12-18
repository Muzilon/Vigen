# Fatia 1 — Unidades (relatório)

Repositório: /home/user/vigen-novo, branch main, commit local (sem push).

## O que foi feito
- Modelo: Empresa (tenant; novos `ehGrupo`, `versao`) -> EmpresaDoGrupo (opcional) -> Unidade -> Area (nova `unidadeId`). FKs compostas (id, empresaId), `@@unique([id, empresaId])`, `versao` em tudo, inativar (nunca apagar).
- Migração `20261214230000_estrutura_unidades` (aditiva; roda com `migrate deploy`): tabelas, CHECKs, índice único parcial (uma corporativa por empresa), gatilhos e backfill idempotente.
  - Gatilho AFTER INSERT em Empresa cria a unidade "Corporativo" (e o registro "criada" no Historico).
  - Gatilho BEFORE INSERT em Area: sem unidade informada, usa o Corporativo da empresa (compatibilidade com código/testes antigos).
  - Gatilho protege `corporativa` (não muda, não apaga); CHECK: corporativa sempre ativa e sem empresa do grupo.
  - Backfill: cria Corporativo para empresas sem ele, registra no Historico, move toda Area sem unidade; só depois `CHECK ("unidadeId" IS NOT NULL)` (no Prisma o campo é opcional para permitir o padrão do gatilho; o banco recusa nulo).
- Histórico: usa a tabela `Historico` existente (entidades Unidade, EmpresaDoGrupo, Empresa), que já tem gatilhos `historico_somente_inclusao()` para UPDATE/DELETE e TRUNCATE. Não foi criada tabela nova.
- Serviço `src/servidor/unidades.ts` (listarEstrutura, definirEhGrupo, CRUD/inativar de EmpresaDoGrupo e Unidade); `areas.ts` aceita `unidadeId` (criar/editar/mover) e lista `unidadeId`. Todas as escritas: `papeisDeAgora` (só ADMINISTRADOR), `$transaction` com histórico, trava por `versao`.
- Tela `/configuracoes/estrutura` (+ `acoes.ts`) e link "Estrutura" no menu. A tela antiga `/configuracoes/areas` continua funcionando.
- Demo: Unidade Norte (PRD, MAN), Unidade Sul (LOG, SUP) e Corporativo (QUA).
- Testes: `tests/unidades.db.test.ts` (12 casos: Corporativo único/não inativável/imutável, só admin e papel relido, isolamento (serviço e FK), versao, inativação, grupo, histórico insert-only incl. TRUNCATE, backfill idempotente, CHECK) + asserção de unidades em `tests/demo.db.test.ts`.

## Regras de negócio escolhidas (confirmar)
- Inativar unidade exige zero áreas ativas; inativar empresa do grupo exige zero unidades ativas; desligar "é grupo" exige nenhuma empresa do grupo ativa e nenhuma unidade vinculada.
- Corporativo pode ser renomeado, mas não vinculado a empresa do grupo. Nomes únicos por empresa.

## Resultados
- `npx vitest run` em banco novo (migrate deploy do zero): 22 arquivos, 269 testes passando.
- `npx tsc --noEmit`: sem erros. `npx next build`: ok (rota /configuracoes/estrutura gerada).
- Backfill também validado à mão num banco com 3 empresas e 3 áreas legadas antes da migração: todas as áreas foram para o Corporativo da própria empresa.
- Bancos locais usados: fatia1_teste, fatia1b_teste (porta 5433).

## Riscos / pendente
- `Area.unidadeId` é opcional no Prisma (NOT NULL garantido por CHECK): `migrate diff` futuro não acusa drift por CHECK, mas os tipos aceitam nulo.
- Em produção, a migração faz ALTER TABLE em Empresa/Area (locks curtos).
- Ícones Lucide não foram adicionados (tela sem ícones; não instalei lucide-react).
- Fora da fatia: concessões/perfis, RNC/documentos por unidade, navegação nova; telas das listas de RNC/ações ainda não filtram por unidade.
- Sem push, como pedido.
