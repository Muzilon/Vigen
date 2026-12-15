# Auditorias internas — Fatia 1 de 3

Repositório: `/home/user/vigen-novo` (branch main, **sem commit/push**, como pedido).

## O que foi feito

Módulo novo `AUDITORIAS` (valor novo do enum `ModuloAcesso`, registrado em `MODULOS`/`ROTULO_MODULO`, no menu, nos seletores de unidade e nos contadores).

Telas (`src/app/(logado)/auditorias/`):

| Rota | O que é |
|---|---|
| `/auditorias/painel` | KPIs, índice por unidade e por processo, próximas auditorias, NC sem RNC |
| `/auditorias/programa` | Matriz processo/área × mês (Atrasada calculada), lista com ações, formulário para incluir (Gestor) |
| `/auditorias` | Lista expansível (abas Todas/Minhas, busca e pílulas Status/Unidade na URL, exportar CSV) |
| `/auditorias/nova` | Planejar (aceita `?programa=<id>` para pré-preencher) |
| `/auditorias/[id]` | Detalhe: resumo C/O/NC/OM + índice, abas por processo, resumo por capítulo, itens, constatações, correções; iniciar, enviar para relatório, concluir, excluir (planejada) |
| `/auditorias/[id]/executar` | Checklist: botões C/O/NC/OM (44 px), evidência, índice ao vivo, grava item a item |
| `/auditorias/checklists`, `/novo`, `/[id]` | Modelos de checklist (CRUD de modelo e de itens) + botão "Criar modelo de exemplo" |
| `/auditorias/constatacoes`, `/importar` | Páginas "Em breve" (fatias 2 e 3) |
| `/auditorias/contadores`, `/exportar` | Rotas: 401 sem sessão, 403 sem permissão; CSV neutralizado, exportação gravada no Historico |

Serviços (`src/servidor/`): `auditorias.ts` (planejar, iniciar, responder, relatório, concluir, corrigir, lista, detalhe, painel, contadores, exportação), `auditorias-calculo.ts` (índice puro, usado também no navegador), `auditorias-modelos.ts`, `auditorias-programa.ts`, `auditorias-semente.ts` (modelo ISO 9001/14001/45001 genérico, 34 itens, textos próprios).

Seed demo (`demo.ts`): uma auditoria "Auditoria interna de Produção e Manutenção" (Unidade Norte, modelo de exemplo, 2 processos, 68 itens, iniciada, 8 respondidos com NC, O e OM); o gestor de Produção ganhou exceção Usuário em Auditorias na Norte.

## Schema (migração `20261217090000_auditorias_internas`, aditiva)

- `ALTER TYPE "ModuloAcesso" ADD VALUE 'AUDITORIAS'`.
- Tabelas: `ModeloChecklist`, `ModeloChecklistItem` (capítulo, cláusula, referência interna, questão, ordem), `ProgramaAuditoria` (ano, mês, unidade, área ou descrição, modelo, status), `Auditoria` (código `AUD-NNN-AA`, unidade, auditor interno OU externo texto, acompanhante texto, datas, status, origem, conclusão), `AuditoriaProcesso` (área do Vigen ou nome, auditados texto), `AuditoriaItem` (cláusula/questão copiadas, resultado, evidência, versao), `AuditoriaConstatacao` (tipo NC/O/OM, `rncId` opcional por FK composta), `AuditoriaCorrecao` (motivo obrigatório).
- Todas com `empresaId`, `@@unique([id, empresaId])` e FKs compostas `(id, empresaId)`; `versao` otimista em modelo, programa, auditoria e item.
- CHECKs: resultado (C/O/NC/OM ou nulo), status da auditoria e do programa, origem, exatamente um auditor (interno XOR externo), fim >= início, concluída <=> data e autor da conclusão, mês 1–12, tipo da constatação, motivo e textos não vazios.
- `criar_perfis_prontos` redefinida: perfis de nível Gestor (Diretoria, Qualidade Corporativo) das empresas NOVAS já nascem com Auditorias/Gestor.
- Numeração: contador por ano (`auditoria-AAAA`), por empresa, sob `travarEmpresa`.

## Decisões de implementação (dentro das 5 do Eric)

1. OM e Observação só viram constatação; NC também (a abertura de RNC é da fatia 2). Constatações são gravadas **ao concluir** a auditoria.
2. Auditor externo = texto; só Gestor lança respostas dele.
3. Concluída trava tudo (resposta, edição, exclusão). Correção só por `corrigirItem` (Gestor, motivo obrigatório): grava `AuditoriaCorrecao` + Historico `item_corrigido` e acerta a constatação; recusa mudar o resultado de item cuja constatação já virou RNC.
4. Índice só calculado pelo sistema (`calcularIndice`: C=10, O=5, NC=0, OM fora; zero pontuados = `null`, exibido "—").
5. Permissões: Usuário vê as unidades dele e executa só as auditorias em que é o auditor interno; Gestor planeja, edita, exclui (planejada), executa qualquer uma, corrige. Gestor do SGI = Gestor em tudo. O auditor interno precisa ter acesso ao módulo na unidade da auditoria. Concluir exige todos os itens respondidos (ou confirmação explícita) e evidência em toda NC.
6. Filtros da URL são validados (`lerFiltrosAuditoria`) e sempre combinados por AND com a visibilidade: só estreitam.

## Componentes novos (e por quê)

- `tabela-auditorias-expansivel.tsx`: mesma estrutura/classes de `tabela-rnc-expansivel.tsx`, mas os dados (índice, NC/O/OM, processos) são outros; o componente de RNC é tipado para `LinhaRncTabela`.
- `checklist-execucao.tsx`: não existe equivalente (estado local, gravação por item, índice ao vivo). Usa só classes existentes (`botao`/`botaoSec` com `aria-pressed`, `resumoCartao`, `painelCartao`).
- O `Barras` do painel foi copiado inline (o original é local da página de RNC e não é exportável). Nenhum CSS, cor ou token novo; reaproveitados `FiltrosRnc`, `Selo`, `Esqueleto`, `CascaMenu`, abas, cabeçalho, listaTopo, formulários, `kpis/resumoCartao`. Adicionados só: ícone `auditoria` (ClipboardCheck, mesma família Lucide), rótulos em `rotulos.ts` e tons de selo em `selo.tsx`.

## Fica para as fatias 2 e 3

- Fatia 2: página Constatações (lista/filtros), "Abrir RNC" por NC (e manual para O/OM), vínculo e status da RNC, editar auditoria pela UI (o serviço `editarAuditoria` existe; não há tela), modo "um item por vez" no celular com índice fixo no rodapé (hoje o checklist é uma lista única responsiva), linha expansível mostrando questões por cláusula na lista de modelos (hoje a lista abre o modelo).
- Fatia 3: importação da planilha do auditor externo (prévia, RNCs criadas na hora com desmarcar, aviso se o índice divergir da planilha); `origem = IMPORTADA` já existe no CHECK.
- Backfill (resolvido): segunda migração `20261217100000_auditorias_perfis_existentes` (separada porque o valor novo do enum só pode ser usado após o commit da primeira) concede Auditorias/Gestor/todas as unidades aos prontos Diretoria e Analista da Qualidade Corporativo das empresas já existentes (mesma regra das empresas novas), só INSERT, idempotente (NOT EXISTS), não toca perfis personalizados (`chavePronto` nulo) nem prontos de nível Usuário, e registra `concessao_migrada` no Historico. Teste: `Auditorias: migração dos perfis prontos de empresas existentes` (remove a concessão para simular empresa antiga, roda o SQL, confere, repete, compara com empresa nova). Também aplicada em banco novo com migrações em sequência.
- `docs/06-desenho-modulos.md` não existe no repositório `vigen-novo`, então a seção "Pxx — entregue" não foi registrada; este relatório a substitui.

## Resultados

- `npx tsc --noEmit -p .`: limpo. ESLint: 0 erros (33 avisos, a maioria antiga; os do módulo foram corrigidos).
- Vitest (banco novo `aud1_teste`): **38 arquivos, 475 testes passando**. Novos: `tests/auditorias-calculo.test.ts` (índice puro) e `tests/auditorias.db.test.ts` (22 testes: isolamento entre empresas em consultas, ações, modelos e programa, FK composta, permissões por nível/unidade, índice com OM e zero pontuados, concluída não editável, correção com motivo, versão otimista, filtros de URL, CHECKs do banco, programa anual, painel/contadores, CSV neutralizado + Historico, perfis prontos). Ajustados `acessos`, `perfis` e `demo` para o 4º módulo.
- Playwright (banco novo `aud1_e2e_teste`, `CI=1`): **38 passaram, 1 flaky** (`rnc.spec.ts` menu lateral, antigo, passou no retry). Novo `e2e/auditorias.spec.ts` (8 testes): sem módulo = redirecionado e contadores 401/403, 404 para auditoria de outra empresa, planejar pela tela, fluxo iniciar → executar (índice ao vivo, 44 px, persistência) → concluir (pendentes) → travada, correção com motivo, modelos (Usuário sem botões), lista expansível + CSV, 8 telas a 390 px sem rolagem horizontal. A tela não foi inspecionada visualmente por mim em captura; a verificação foi pelos testes no Chromium.

## Como validar

```
DATABASE_URL=postgresql://postgres@localhost:5433/aud1_teste npx prisma migrate deploy
env -u DATABASE_URL DATABASE_URL_TESTE=postgresql://postgres@localhost:5433/aud1_teste npx vitest run
env -u DATABASE_URL CI=1 DATABASE_URL_E2E=postgresql://postgres@localhost:5433/aud1_e2e_teste npx playwright test --trace off
```

## Atenção

- Acidente de processo: um `git stash pop` meu aplicou por engano um stash antigo e alheio (`stash@{0}`, "WIP on main: e9c37fc Documentos 5b", com arquivos de documentos/validar-doc). Desfiz: restaurei do HEAD todos os arquivos que ele tocou (exceto o schema, onde ele só trazia uma linha que já está no HEAD). A árvore contém só o meu trabalho; o stash antigo continua guardado e intacto na lista (`git stash list`). Convém conferir `git status`/`git diff --stat` antes de commitar.
- Nada foi commitado nem enviado.

## Conferência dos arquivos modificados (diff contra HEAD, sem resíduo do stash Documentos 5b)

- `prisma/schema.prisma`: +214 linhas (enum `AUDITORIAS`, 8 modelos novos, relações inversas em Unidade/Area/Usuario/Rnc); o resto do diff é só realinhamento de espaços do `prisma format` (`git diff -w` sem nenhuma linha removida). Nenhuma linha do stash (`tokenValidacao` já estava no HEAD).
- `src/servidor/acesso-documentos.ts` (2 linhas): tipo do `modulo` em `conv` passou de união de 3 módulos para `ModuloAcesso`, senão o 4º valor do enum não compilava; mais o import do tipo.
- `src/servidor/acessos.ts` (2 linhas): `AUDITORIAS` em `MODULOS` e em `ROTULO_MODULO`.
- `src/servidor/navegacao.ts`: módulo no menu (itens, contadores `auditorias`/`constatacoes`), escopo por módulo, pendência do auditor e `podeEntrarNoModuloAuditorias`.
- `src/app/componentes/casca-menu.tsx` (2 linhas): tipo dos escopos com `AUDITORIAS` e URL `/auditorias/contadores`.
- `src/app/componentes/icones.tsx`: ícone `auditoria` (ClipboardCheck).
- `src/app/componentes/selo.tsx`: tons dos status EM_EXECUCAO, EM_RELATORIO, REALIZADA, ATRASADA.
- `src/app/componentes/rotulos.ts`: rótulos de status, resultado, origem, programa e meses.
- `src/servidor/demo.ts`: exceção Auditorias do gestor de Produção, import e `trilhaAuditorias`.
- `tests/acessos.db.test.ts`, `tests/perfis.db.test.ts`, `tests/demo.db.test.ts`: contagens esperadas com o 4º módulo (perfis Gestor trazem 4 concessões; matriz com 4 linhas; +1 concessão na Norte; auditoria demo).
- `e2e/global-setup.ts`, `e2e/apoio/estado.ts`: auditora, auditoria planejada e auditoria de outra empresa para os testes novos.
- Demais itens do `git status` são arquivos novos (`??`) desta fatia.

## Rodada final (bancos novos `aud2_*`/`aud3_teste`)

tsc limpo; ESLint 0 erros; Playwright (`aud2_e2e_teste`, CI=1): 39 passaram, 0 falhas; Vitest: 475/476 em cada rodada completa, com UMA falha diferente a cada vez e em arquivos alheios ao módulo (`avisos`, `demo`, `convites`: concorrência/estado compartilhado do banco de teste); todos passam quando rodados sozinhos, e uma rodada anterior fechou 475/475. Os 23 testes de auditorias passam sempre.

## Correções do QA

- **M1**: `concluirAuditoria` agora exige Gestor da unidade da auditoria no servidor (Gestor do SGI incluído). O auditor Usuário continua iniciando, respondendo e enviando para relatório (`enviarParaRelatorio` não trava nada nem gera constatações, então ficou como estava). O botão/formulário «Concluir auditoria» só aparece para quem `podeGerir`. Testes: auditor recebe «sem permissão» ao concluir, Gestor de outra unidade recebe «não encontrada», status segue EM_RELATORIO; os testes que concluíam como auditor passaram a concluir como Gestor; no e2e a auditora responde, não vê o botão e o Gestor conclui.
- **B3**: `criarLinhaPrograma` só aceita área ATIVA e da MESMA unidade da linha (antes: qualquer área da empresa). Testado (área de outra unidade e área inativa).
- **B4**: `criarAuditoria` recusa `programaId` de linha REALIZADA ou CANCELADA e de linha que já tem auditoria vinculada. Testado (cancelada, vinculada, e a linha livre aceita uma única vez).
- Rodada (bancos novos `aud4_teste`, `aud4_e2e_teste`): tsc limpo; ESLint 0 erros; Vitest 38 arquivos, 477/477; Playwright resultado abaixo.
- Playwright: 38 passaram e 1 falhou, o mesmo teste antigo de RNC (`rnc.spec.ts:254`, menu lateral; dois `#conteudo` durante a troca do esqueleto de carregamento, problema de tempo, não de Auditorias). Rodado sozinho, passou (flaky, na retry). Todos os 8 testes de Auditorias passaram.
