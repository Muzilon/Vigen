# Dívida técnica: ESLint, e2e e testes lentos (2026-12-15)

Repositório: /home/user/vigen-novo (main, base ef82e84). Sem push.

## 1. ESLint
- Instalados: eslint 10.16.0 (a 10.17.0 tem só 4 dias) e eslint-config-next 16.4.5 (mesma versão do Next).
- `eslint.config.mjs` (flat config): core-web-vitals + typescript, conforme `node_modules/next/dist/docs/01-app/03-api-reference/05-config/03-eslint.md`. Script `npm run lint`.
- Problema: o projeto usa TypeScript 7 (sem API em JS) e o typescript-eslint 8 recusa TS 7. Solução: devDependency `@typescript/typescript6` + `scripts/lint-ts6.cjs`, pré-carregado só pelo script de lint, que entrega o TS 6 quando o lint pede "typescript". tsc e build continuam no TS 7. Tentei `overrides` do npm: não funcionou (peer deps). Remover a ponte quando o typescript-eslint suportar TS 7.1.
- Resultado: 0 erros, 32 avisos.
- Corrigido: `prefer-const` em tests/feriados.db.test.ts; link de download CSV em configuracoes/perfis/page.tsx (`<a>` intencional, com eslint-disable justificado).
- Rebaixado a aviso: `react-hooks/static-components` só em `src/app/(logado)/rnc/[id]/page.tsx` (20 ocorrências: componentes pequenos declarados dentro da página; refatorar mudaria tela). Regra `no-require-imports` desligada só para scripts/*.cjs.
- Avisos que restam (não alterados): 12 `no-unused-vars` (variaveis.js na raiz, ABAS, db, ROTULO_VALIDADE, MODULOS) e os 20 do RNC acima.

## 2. e2e
- global-setup: cada pessoa agora recebe perfil via `darPerfilInicial` (serviço existente), como o cadastro de usuários faz.
- Specs ajustados a mudanças legítimas de UI (fatias 3-6), sem mascarar nada:
  - permissoes/usuarios: o menu "Principal" não existe mais; agora é a marca "Vigen, ir para o Início" e o menu do módulo ("Menu do módulo Configurações").
  - plano-de-acao: status agora é um selo em `Status` (dt/dd), não "Status: Concluída".
  - rnc: select Gravidade por `select[name=gravidade]` (rótulo ambíguo com "Classificação"); área vira "PRD — Produção (Corporativo)"; ação da OM é criada na aba Plano de ação com "Descrição da ação" e "Tipo de ação" (sem "Por quê").
  - rnc (OM): `waitForLoadState("networkidle")` antes de marcar "concluir sem evidência". Sem isso a caixa era desmarcada pela hidratação e a ação não concluía. Observação: é uma corrida de hidratação no formulário (usuário muito rápido pode perder a marcação); não é bug de dados, mas vale ficar de olho.
- Resultado: 16/16 passam (banco dt_e2e_teste, porta 5433).

## 3. Testes lentos
- Causa: as tarefas diárias varrem todas as empresas do banco de teste reaproveitado.
- Opção escolhida (sem tocar o cron): `vitest.config.ts` com `testTimeout: 30000` e `hookTimeout: 60000`. Filtro por empresa exigiria mexer em 5+ funções de produção (eficácia RNC, resumos, e-mails pendentes, documentos).
- Validado: suíte passou em banco novo e também reexecutada em banco "sujo" (391 empresas).

## Verificação
tsc OK; build OK; lint 0 erros/32 avisos; vitest 30 arquivos/376 testes (banco novo _teste); e2e 16/16.

## Commits
- 60e7a22 ESLint + lint script
- (segundo commit) e2e e timeout de testes — ver git log

## Correção da caixa sem evidência (vigen-novo)
- **Diagnóstico:** a caixa «Confirmo a conclusão sem evidência» (`plano-de-acao/[id]/page.tsx`) já é não controlada e de Server Component; a hidratação NÃO a desmarca. Provado com e2e que segura os scripts, marca a caixa e libera a hidratação: continua marcada, sem mudar o código da página.
- **Causa real do e2e do rnc:** corrida do teste. O texto «Melhoria» aparece também na página da RNC, e lá existe outra caixa (`apontamentoIds`). O `getByRole("checkbox").check()` marcava a caixa da página antiga antes da navegação; a ação era concluída sem a confirmação (erro «A ação não tem evidência»). O `networkidle` só atrasava o suficiente. Correção: `waitForURL(/plano-de-acao/)` e caixa localizada pelo nome «sem evidência»; `networkidle` removido.
- **Risco real de hidratação encontrado:** `configuracoes/acessos/matriz-editor.tsx`. Antes do JS mostra a lista simples; ao hidratar troca pela matriz com estado vindo de `atuais`, perdendo cliques feitos nesse intervalo (reproduzido). Correção: a lista simples copia as marcações do DOM para o estado ao sair de cena (ref com função de limpeza + `key` distinta nas duas raízes).
- **Revisados, sem mudança:** demais checkboxes/radios/selects usam `defaultChecked`/`defaultValue` (não controlados). Controlados restantes: seletores Empresa/Unidade em `componentes/casca-menu.tsx` (risco baixo: só quem escolhe e aplica exatamente durante a hidratação; não corrigido, fora da fatia) e as caixas do diálogo da matriz (só existem após hidratar).
- **e2e novo:** `e2e/hidratacao.spec.ts` (2 testes, scripts presos via `route`): caixa sem evidência e matriz de acessos.
- **Verificação:** lint 0 erros/32 avisos; tsc OK; build OK; vitest 31 arquivos/397 testes (banco novo _teste); e2e 21/22. A falha é `convite.spec.ts:13` (reenvio «menos de 60 minutos»), que existia antes: o HEAD passou a contar só envio efetivo e o sandbox não tem RESEND_API_KEY, então nada é enviado. Não tem relação com esta correção.
