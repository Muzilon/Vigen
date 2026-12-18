# RNC pacote 2 - Tela da ação: relatório (working tree em /home/user/vigen-novo, sem commit)

Plano e retrato: rnc-pacote2-plano.md. `/rnc/acoes/[id]` e `/plano-de-acao/[id]` são a mesma tela (`componentes/detalhe-acao.tsx`).

## 2A Evidência única
- Um campo "Evidência"; botão "Concluir ação"; botão-link "Salvar evidência sem concluir". "Iniciar" saiu da tela; a 1ª evidência inicia a ação no servidor (`registrarEvidencia`, histórico "iniciada" uma vez). Caixa "sem evidência" só com campo vazio e sem evidências. "Anexo em breve" mantido.
- Ações com estado (useActionState, sem cookie): `plano-de-acao/estado-acao.ts` + `acoes.ts`; conflito de versão devolve a versão atual.
## 2B Gestão recolhida
- Aberto: Executar. "Pedir mais prazo" (recolhido), "Mais ações" (Trocar responsável; Cancelar ação em vermelho com checkbox de confirmação validada no servidor), só com permissão. Toast no lugar de "Feito." (novas chaves em `rnc/avisos.ts`). Componentes: `componentes/formularios-acao.tsx`.
- Servidor segue checando permissão (teste db: responsável sem papel não troca nem cancela; Qualidade não cancela).
## 2C (acréscimo) Aviso de troca de tratador
- `definirTratador` avisa NOVO (já existia) e ANTERIOR (novo tipo `RNC_TRATADOR_SUBSTITUIDO`, migração `20261231090000_aviso_tratador_substituido`), sino + e-mail, idempotente por chave com a versão. Primeiro tratador: sem anterior. E-mail e sino trazem código, "por <quem> em <data/hora>" (Histórico) e link; nada confidencial.
## Card da ação na RNC
- Motivo + exigir/deixar de exigir eficácia agora em "Mais ações" do card.

## Arquivos
src/app/componentes/{detalhe-acao,formularios-acao,estilo.module.css,rotulos.ts}, src/app/(logado)/plano-de-acao/{acoes,estado-acao}.ts, src/app/(logado)/rnc/{avisos.ts,[id]/page.tsx}, src/app/(logado)/avisos/page.tsx, src/servidor/{plano-de-acao,rnc,avisos,sino}.ts, prisma/schema.prisma + migração, tests/{plano-de-acao,rnc}.db.test.ts, e2e/plano-de-acao.spec.ts.

## Resultados
tsc limpo; eslint sem erros nos arquivos tocados; vitest 829 passou (64 arquivos); Playwright 68 passou + 3 de plano-de-acao após ajuste de seletor. Não abri a tela em navegador visual (só e2e).

## Decisões fora do texto / atenção
1. A RNC NÃO tem campo "título" (só `descricao`, possivelmente confidencial): aviso usa só o código. Se quiser título, é preciso definir qual campo.
2. "Tratador sem e-mail" não existe (banco proíbe e-mail vazio); há guarda no código, e pessoa inativa não é avisada (testado).
3. Migração nova (enum) feita sem passar pelo agente-arquitetura-dados, por pedido do acréscimo; convém revisão.
4. Cancelar ação continua só Gestor do SGI (regra do servidor); "Trocar responsável" aparece para quem já tinha permissão (Qualidade/SGI/Diretoria).
5. Teste existente ajustado: concluir após evidência agora usa versão 2.
6. A função/ação `iniciar` segue no servidor (sem uso na tela).

## Rodada pós-QA
- Médio 2: "quem trocou e quando" agora é gravado no próprio aviso (nova coluna aditiva `Aviso.detalhe`, migração `20261231100000_aviso_detalhe`) na criação, por `definirTratador`; sino e e-mail leem dali. Removidos a consulta ao Histórico (N+1 no sino), a janela de 5 s e a guarda de e-mail vazio (código morto). Avisos antigos/sem troca (ex.: assumir) ficam com `detalhe` nulo e não mostram "por X em Y". Teste db confere o texto do e-mail (código, "por Sgi em <data>", link, sem a descrição da RNC).
- Médio 1 (PERGUNTA AO ERIC, não decidida): hoje o tratador anterior que perde a visibilidade de uma RNC confidencial NÃO recebe o aviso de troca. Teste db documenta o comportamento (aviso do anterior existe só se ele ainda vê a RNC). Deve avisá-lo mesmo assim (sem abrir a RNC)?
- Baixos: aria-describedby do erro nos formulários prazo/trocar/cancelar; `.botaoLink` agora usa `--acao-primaria-hover` (mesma cor do `.link`, contraste já adotado).
- Resultados: tsc limpo; lint 0 erros; vitest 830 passou; Playwright 69 passou (inclui plano-de-acao).
