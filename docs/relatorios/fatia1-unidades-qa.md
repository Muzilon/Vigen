# QA — Fatia 1 (Unidades), commit 872bb51

**Veredito:** APROVADO COM RESSALVAS. Nenhum bloqueante. A migração é segura em produção.

## Simulação de produção
- Banco `qa1_prod` com migrações anteriores e 3 empresas (uma sem áreas). Depois aplicada a migração nova.
- Resultado: exatamente 1 Corporativo por empresa. Todas as áreas foram ao Corporativo da própria empresa.
- Backfill idempotente. CHECK NOT NULL aplicado por último, tudo numa transação.
- Nada destrutivo. `prisma migrate diff` sem diferença.

## Achados
| Sev. | Onde | Cenário |
|---|---|---|
| Importante | `src/servidor/areas.ts:111-125` (`definirAreaAtiva`) | Permite reativar área de unidade inativa. |
| Importante | `unidades.ts` (`definirUnidadeAtiva`) × `areas.ts` (`criarArea`/`editarArea`) | Corrida sem trava de linha: unidade inativada enquanto outra área é criada nela. |
| Menor | `areas.ts` (`editarArea`) | `undefined` não volta ao padrão (Corporativo). |
| Menor | `acoes.ts` (`editarUnidade`) | `id`/`versao` inválido gera mensagem genérica de conflito. |
| Menor | lint | `npm run lint` não existe; eslint sem configuração válida. |

## Pontos a confirmar
- Postgres de produção ≥ 13 (`gen_random_uuid`).
- Corporativo pode ser renomeado.

## Validação manual
1. Abrir `/configuracoes/estrutura` como Administrador e conferir as unidades e áreas.
2. Inativar unidade com área ativa (deve recusar) e inativar o Corporativo (deve recusar).
3. Ligar grupo, criar empresa do grupo, vincular unidade, tentar desligar grupo (deve recusar).
4. Usuário não administrador não acessa a tela nem as ações.
5. Criar área sem unidade em `/configuracoes/areas`: deve cair no Corporativo.
6. Empresa de demonstração mostra Norte, Sul e Corporativo.
