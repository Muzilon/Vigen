# QA — Indicadores fatia 1 (diff sobre 73348ae)

Veredito: aprovado com ressalvas. Nenhum Alto.

Provas: migrate deploy em banco novo; migrate diff sem diferença; tsc limpo; lint 0 erros; vitest 572/572 (isolamento incluso).

## OK
- Isolamento: todas as consultas por empresaId; FKs compostas; id de outra empresa → 404; contadores 401/403.
- Permissões: Gestor do escopo cadastra; corporativo exige Gestor em todas; lança Gestor ou responsável; `OR: []` evitado; filtros da URL só estreitam.
- Append-only: triggers recusam UPDATE/DELETE/TRUNCATE; índices únicos parciais; FOR UPDATE + vigenteVisto; teste de concorrência.
- Migrações só aditivas; ADD VALUE separado do uso; perfis personalizados intocados.
- Alerta idempotente por chave e por empresa; e-mail sem nome do indicador.
- CSV neutraliza fórmulas; Historico sem texto livre. Visual com tokens existentes.

## Defeitos
| Grav. | Defeito | Ação |
|---|---|---|
| Médio | CSV cortado em 500 linhas sem aviso | Corrigir |
| Médio | Filtro de situação aplicado após take 1000 | Corrigir |
| Médio | Responsável sem acesso → ninguém recebe alerta | Fallback para Gestores do escopo |
| Médio | Migração concede Gestor a perfis prontos já editados | Mesma regra aceita em Auditorias; mantida |
| Baixo | dataHora com fuso fixo | Corrigir |
| Baixo | Transação por indicador atrasado/dia; editar origem ≠ MANUAL; sem script test:isolamento; RESTRICT dificulta encerrar empresa (LGPD) | Registrado |
