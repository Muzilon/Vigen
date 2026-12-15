# QA — Fatia 2 (Concessões), commit 69be44e

**Veredito:** APROVADO COM RESSALVAS. A migração é segura em produção. Nenhum bloqueante.

## Migração
- Simulação de produção com empresa de administrador único e pessoas com papéis variados.
- O backfill deu a cada pessoa o perfil do papel mais amplo; pessoa sem papel ficou sem perfil.
- É idempotente. O gatilho de empresa nova convive com o do Corporativo.
- Nada destrutivo, locks curtos.

## Achados
| Sev. | Onde | Cenário |
|---|---|---|
| Média (M1) | `src/servidor/usuarios.ts` `editarUsuario` (~190–220) | Administrador se dá o papel Gestor do SGI pela tela de Usuários e vira Gestor em tudo, contornando a regra "não ampliar o próprio acesso" da tela Acessos. |
| Média (M2) | `usuarios.ts` `editarUsuario` | Mudar o papel de quem já tem perfil não atualiza o perfil. Hoje sem efeito; vira sobreacesso quando as fatias 3/4 lerem concessões. |
| Baixa (B1) | `usuarios.ts` | Segunda escrita em Usuario para gravar o perfil. |
| Baixa (B2) | histórico `perfil_migrado` | Sem `usuarioId`, esperado na migração. |
| Baixa (B3) | suíte | Aviso "client.query() já executando" com origem não apurada. |

## Administrador único
- Hoje nada muda: os módulos ainda decidem por papel.
- Cliente criado por `configurar`/`criar-primeiro-usuario` recebe Administrador + Gestor do SGI e funciona.
- Administrador único sem Gestor do SGI fica sem módulos quando as fatias 3/4 entrarem — decidir junto com M1.

## Isolamento, pool e regressões
- Sem falha de isolamento. CSV com fórmulas neutralizadas.
- Transações usam `tx`; 36 operações simultâneas no pool de 5 sem impasse.
- 291 testes passando, tsc ok. ESLint sem configuração no repo.
