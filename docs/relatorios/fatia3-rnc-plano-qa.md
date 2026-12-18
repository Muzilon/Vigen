# QA — Fatia 3 (RNC + Plano de Ação)

Commits revisados: b3f4f0c, 9cc7177 (Vigen-novo, local, sem push).
**Veredito: APROVADO COM RESSALVAS.** Nenhum achado Alto.

## Verificação
- Banco limpo: migrate deploy ok; 24 arquivos / 310 testes passando; tsc limpo; sem drift de schema.
- Migração `20261215180000_rnc_apontamentos_acoes_nc` testada sobre dados pré-existentes (2 empresas, 4 RNCs): 1 apontamento por RNC emitida (Crítica→MAIOR; Baixa/Média→MENOR), unidade vinda da área, ação ligada ao apontamento, Histórico `apontamento_migrado` por empresa, idempotente, sem conflito com triggers append-only.

## Achados
- **M1 (Médio)** — Ação de NC vaza dados da RNC quando a empresa usa "só envolvidos": `visibilidade-acao.ts:38-41` não consulta `Empresa.rncVisibilidade`; `obterAcao` (`plano-de-acao.ts:514-515`) devolve causa raiz e apontamentos. Corrigir antes de publicar.
- **B1** — `adicionarApontamento` (`rnc-acoes.ts:33-36`) não confere o escopo de unidade do tratador. Decisão do Eric.
- **B2** — Reincidência sem proteção contra ciclo (A repete B, B repete A). Sem vazamento entre empresas.
- **B3** — Gestor de área vê RNC/ação Restrita da sua área sem concessão no módulo (regra herdada).
- **B4** — Usuário sem nenhum papel ficou sem perfil no backfill da fatia 2 e deixa de ver RNC. Conferir contagem em produção antes do deploy.
- **B5** — N+1 em `pendenciasDeEficaciaDeAcoes`; eficácia ligável em ação cancelada; botão de avaliar eficácia na tela ignora o tratador.

## Por foco
Isolamento entre empresas OK; permissões OK salvo M1; regras de eficácia corretas com Histórico; `tx` consistente e concorrência testada (16 ops, pool 5); aviso de perfil personalizado coberto por teste.

## Decisões pendentes do Eric
1. Classificação dos apontamentos migrados (Alta/Crítica → Maior).
2. M1: ação de NC segue "só envolvidos" da RNC (recomendado: sim).
3. B1: exigir nível Usuário na unidade para o tratador incluir apontamento (recomendado: sim).
