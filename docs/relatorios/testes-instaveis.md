# Testes instáveis: causa raiz e correção

Observação: `vitest.config.ts` já usa `fileParallelism: false`, então arquivos de teste NÃO rodam em paralelo; a hipótese de disputa entre arquivos não se confirmou. As causas foram outras.

## 1. convites.db.test.ts, "cliques simultâneos em «Reenviar»" — BUG REAL DO APP
- Reproduzido sozinho (1 falha em 6 execuções).
- Causa: `reenviarConvite` registra o aviso dentro da transação e só envia depois do commit. Entre o commit e a reserva do envio (`enviadoEm`), um segundo clique pega o lock, vê "nada enviado ainda", DESCARTA o aviso do primeiro e registra outro: os dois cliques "dão certo" (e o e-mail do primeiro é perdido).
- Correção (`src/servidor/usuarios.ts`, constante em `src/servidor/convites.ts`): convite registrado há menos de 2 min, sem nenhuma tentativa de envio (`tentativas = 0`), conta como "em envio" e o novo clique é recusado ("O convite está sendo enviado agora"). Falha de envio incrementa `tentativas`, então o reenvio manual após falha continua liberado.
- Teste: o teste de concorrência já existente passou a ser determinístico (12/12 execuções); o teste "M2" (convite registrado que nunca saiu) agora simula a falha com `tentativas: 1`, que é o estado real após falha.

## 2. avisos.db.test.ts, "falha de e-mail ... a tarefa diária reenvia" — TESTE
- Causa: `enviarAvisosPendentes()` pega os 500 avisos pendentes mais antigos do banco inteiro. Avisos pendentes deixados por outros testes/execuções ocupavam as vagas e o aviso do teste não saía (reproduzido: falhou na 1ª de 8 execuções isoladas, `[]` em vez do e-mail). O comportamento do app (lote de 500, reserva atômica por UPDATE) está correto.
- Correção: helper `limparFilaDeAvisos` (`tests/apoio/banco.ts`) chamado no `beforeEach`.

## 3. resumo-diario.db.test.ts (~linha 68) — TESTE (mesma causa do item 2)
- Mesmo limite global de 500 + fila pendente de outros testes. Não reproduzi falha em 8 execuções isoladas; aplicado o mesmo `limparFilaDeAvisos` no `beforeEach`. A parte "rodar em paralelo gera 1 e-mail" confirma que a reserva atômica do app funciona.

## 4. documentos-ciencia, "Ciência pendente há 7 dias" lento — DESEMPENHO DO APP
- Medição: `avisosDiariosDeDocumentos` levava ~3 s de ~3,3 s por rodada (banco com 1029 empresas, 182 documentos); o teste roda 4 vezes (11 s).
- Causa: a cada dia, para cada documento vigente, abria uma transação e recalculava o público mesmo quando todos já tinham o aviso.
- Correção (`src/servidor/documentos-ciencia.ts`): lê público/ciências/avisos existentes fora da transação e só abre transação se houver destinatário sem o aviso (ciência e revisão periódica). A gravação continua idempotente pela chave `(empresaId, chave)`; semântica igual (quem entra no público depois ainda é avisado).

## Prova
Banco novo `flaky2_teste`, `env -u DATABASE_URL DATABASE_URL_TESTE=... npx vitest run`, 5 rodadas seguidas: 41/41 arquivos e 521/521 testes passaram em todas (rodadas 1 a 5). `npx tsc --noEmit -p .` limpo; `npm run lint`: 0 erros (33 avisos já existentes). Durações cresceram de 164 s para 304 s ao longo das rodadas porque o banco acumula dados e outro agente rodava a suíte em paralelo na mesma máquina.
(Nota: o tempo do teste de ciência após a otimização não foi remedido ao final, pois o comando foi movido para segundo plano.)

## Arquivos alterados
`src/servidor/usuarios.ts`, `src/servidor/convites.ts`, `src/servidor/documentos-ciencia.ts`, `tests/apoio/banco.ts`, `tests/avisos.db.test.ts`, `tests/resumo-diario.db.test.ts`, `tests/convites.db.test.ts`. Sem commit; package.json/lock intocados.
