# Pós doc 18: data de encerramento da RNC e escopo no Plano de Ação e em Documentos

## 1. `Rnc.encerradaEm`
- Coluna nova `encerradaEm` (migração `20261216090000_rnc_encerrada_em`, aditiva: `ADD COLUMN IF NOT EXISTS`).
- Backfill idempotente (só preenche RNC encerrada com a coluna nula): usa o registro do Histórico que MARCOU o encerramento (`analise_decidida` com IMPROCEDENTE/ENCERRADA_COM_CORRECAO, `eficacia_avaliada` EFICAZ, `encerrada_automaticamente`), o mais recente deles. Sem nenhum marcador: último registro do Histórico; sem Histórico: `criadoEm`.
- Preenchimento: `alterar()` em `rnc.ts` (único caminho de mudança de status) grava `encerradaEm = agora` ao ir para IMPROCEDENTE / ENCERRADA_COM_CORRECAO / ENCERRADA_EFICAZ / ENCERRADA e limpa ao ir para qualquer outro status (reabertura/novo ciclo, cancelamento). `rnc-apoio.ts` (encerramento automático de observação) também grava. Não existe fluxo de «reabrir» a partir de status final; a limpeza vale para qualquer saída do status final.
- `rnc-painel.ts` lê a coluna (sem consulta ao Histórico): «Tempo para encerrar» e «encerradas por mês» (fuso da empresa).

## 2. Escopo (Empresa do grupo / Unidade) em Plano de Ação e Documentos
- `escopo-puro.ts`: `filtroDeEscopoAcao` (unidade da RNC para ação de NC; unidade da área para ação do Plano) e `filtroDeEscopoDocumento` (unidade da área; documento sem área só aparece sem filtro).
- Sempre combinados por AND com `filtroVisibilidade`/`filtroVisibilidadeDocumento` (só estreitam). Aplicados em: Plano (Minhas, Todas e Quadro, que usa a mesma lista), Documentos (lista) e lista mestra (tela e CSV). A rota do CSV lê o escopo no servidor.
- Unidades do seletor por módulo: `escopoDaPessoa(ctx, modulo)` lista só as com nível Usuário no módulo; a barra recebe `escopos` por módulo e mostra o do módulo atual (`usaEscopo` agora true em Plano e Documentos). A revalidação do cookie (`revalidarEscopo`) segue no servidor a cada leitura, por módulo.

## Testes
- Novos: `tests/pos-doc18.db.test.ts` (7: backfill sobre dados pré-existentes + idempotência, encerrar/reabrir/cancelar, painel usando a coluna com Histórico posterior ignorado e fuso, escopo estreitando Plano nas duas listas, visibilidade não ampliada no Plano e em Documentos, id forjado/de outra empresa = lista vazia, CSV) e 1 em `tests/escopo.test.ts`. `tests/navegacao.db.test.ts` ajustado para preencher a coluna.
- `npx tsc --noEmit` limpo; `npm run build` ok; suíte completa em banco novo: 30 arquivos, 374 testes. Na primeira corrida, 1 teste (`documentos-ciencia`, aviso diário) estourou 5 s por volume de dados acumulado no banco; em banco novo passa (19/19). Não relacionado à mudança.
- Sem configuração do ESLint no repo (não roda).

## Pendente / observações
- Documentos sem área (da empresa toda) somem quando se escolhe Unidade/Empresa do grupo (é filtro por unidade da área). Decisão do Eric se devem aparecer sempre.
- Telas não abertas no navegador nesta fatia.

## Nota (decisão do Eric): escopo em Documentos inclui a empresa toda
- `filtroDeEscopoDocumento` (`escopo-puro.ts`) agora devolve os documentos da unidade/empresa do grupo escolhida MAIS os da empresa toda (sem área, ou de área da unidade Corporativa, mesma definição de `acesso-documentos.ts`). Vale para a lista, a lista mestra e o CSV. Sem escolha continua `{}`; o `OR` nunca fica vazio.
- Continua por AND com o filtro de visibilidade: quem não vê um documento da empresa toda segue sem vê-lo. Isto resolve o ponto pendente acima sobre documentos sem área sumirem.
- Testes ajustados em `tests/pos-doc18.db.test.ts` e `tests/escopo.test.ts`.
