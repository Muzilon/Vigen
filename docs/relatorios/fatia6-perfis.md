# Fatia 6 — Tela de perfis (repo /home/user/vigen-novo, commit local, sem push)

## Entregue
- Configurações → Perfis (`/configuracoes/perfis`, item «Perfis» no menu, ícone escudo): lista dos 7 prontos + personalizados com tipo, pessoas e situação; Novo perfil; Exportar CSV.
- Perfil (`/configuracoes/perfis/[id]`): matriz módulo × nível (Nenhum/Usuário/Gestor) com o escopo de unidade em cada célula (`src/servidor/perfis-matriz.ts`), quem usa (links), Duplicar, e, só em personalizado, Editar e Inativar/Reativar. Perfil pronto: somente leitura (duplicar é o caminho).
- Servidor (`acessos-admin.ts`): `duplicarPerfil` (copia concessões; unidade já inativa fica fora), `editarPerfil` recusa pronto (`MSG_PRONTO_IMUTAVEL`) e, com pessoas no perfil, exige `confirmaPessoas` == contagem relida na transação (a tela tem aviso + caixa de confirmação com o número); Histórico `editado` ganhou `pessoasAfetadas` e descrição de/para; `definirPerfilAtivo` recusa pronto e, em uso, diz os nomes (até 5); `exportarPerfisCsv` (`/configuracoes/perfis/exportar`, `;` + BOM, neutraliza `= + - @`, Histórico `perfis_exportados`).
- Tudo em transação só com `tx`, trava da empresa, administrador relido, `versao` otimista, Histórico append-only, filtro por empresaId.
- Administrador: o papel ADMINISTRADOR não é perfil de módulo (é `UsuarioPapel`; o perfil «Administrador» é pronto, sem concessões e imutável), então nenhuma edição de perfil tira a capacidade de administrar. Pode ampliar o perfil que usa; Histórico marca `autoAlteracao`.
- Tela antiga: seção Perfis saiu de Acessos (fica um link); `/configuracoes/acessos/perfis/*` redireciona para a nova. `executarEVoltar` ganhou `destinoOk` (abrir o perfil recém-criado/duplicado). CSS: rádios do editor com o mesmo tamanho das caixas (estavam enormes) e espaço acima de `h2`.
- Sem migração.

## Testes
- `tests/perfis.db.test.ts` (10): lista/contagem e isolamento entre empresas, não-admin e admin inativo recusados (incl. CSV), pronto imutável (editar/inativar) e duplicação, unidade inativa na cópia e nome repetido, confirmação da contagem (inclusive contagem velha) com histórico antes/depois, edição concorrente (só uma vence), inativar em uso (nomes) / reativar / atribuir inativo, auto-ampliação com `autoAlteracao` sem perder o papel, matriz, CSV (fórmula, só da empresa, Histórico).
- `tests/acessos.db.test.ts` adaptado (edições de perfil pronto passaram a usar perfil personalizado).
- Banco novo `vigen_f6_teste` (migrate deploy do zero): 29 arquivos, 360 testes passando (antes da última alteração visual, apenas CSS/estilo inline); `tsc` limpo; `next build` ok. ESLint: repositório sem `eslint.config` (não roda).
- Screenshots 2x (1440 e 390, dados fictícios) em /tmp/claude-0/s/354076366291/scratchpad/fatia6/ (lista, detalhe personalizado, detalhe pronto, novo). Sem rolagem horizontal. Não-admin: mensagem de recusa e CSV 403.

## Decisões / pendências
- Decisão minha: perfil pronto não se inativa (o backfill/`darPerfilInicial` depende deles). Reverter é trivial se o Eric quiser.
- Decisão minha: a confirmação ao editar perfil em uso é uma caixa obrigatória com a contagem; o servidor reconfere (a UI sozinha não vale).
- Contagem de «pessoas» inclui pessoas inativas com o perfil (também impedem inativar).
- Matriz de perfil não mostra «Nenhum» (não existe em perfil); a coluna diz «Sem acesso» quando o módulo não tem concessão.
- A tela «Acessos» (pessoas + exceções + CSV de pessoas) foi mantida; o CSV de perfis é separado.
- Menu mostra «Perfis» ao lado de «Acessos»; um agrupamento único fica para decisão de UX.

## Melhorias pós-publicação
- Editor de concessões em MATRIZ (módulo × Nenhum/Usuário/Gestor): componente cliente `acessos/matriz-editor.tsx` (+ CSS módulo). Cada nível marcado mostra o resumo do escopo e «Escolher unidades» abre um `<dialog>` nativo (foco preso, Esc fecha, foco volta ao botão; «Só estas» sem unidade não aplica). Mesmo payload (`c_/e_/u_`), servidor e `lerConcessoes` intactos. Sem JS/antes de hidratar cai na lista antiga. Celular: linhas viram cartões. Vale também para o editor de exceções da pessoa. Em perfil, «Nenhum» é só indicação (nenhum nível marcado).
- Pessoas inativas: contagem, confirmação de edição e bloqueio de inativar usam só ATIVAS. Inativar perfil move as inativas, na mesma transação, ao perfil pronto do papel mais amplo (`perfilProntoParaPapeis`), com Histórico `perfil_trocado_por_inativacao` por pessoa. Reativação (`reativarUsuario`) NÃO tratava perfil: agora, sem perfil ou com perfil inativo, recebe o pronto do papel (Histórico `perfil_trocado_na_reativacao`).
- «Nada foi alterado» (editar sem mudança) e «Este perfil não dá acesso a nenhum módulo» (criar/duplicar/editar vazio; aviso persistente no detalhe). Códigos `?ok=nada|vazio` traduzidos na tela (sem texto livre na URL). `editarPerfil` agora devolve `{alterado, aviso}`; criar/duplicar `{id, aviso}`.
- Item 5: feito como ABAS «Acessos | Perfis» (`configuracoes/abas-acesso.tsx`) nas telas de lista, novo perfil e Acessos; URLs iguais. O menu lateral (`src/servidor/navegacao.ts`, fora do meu escopo) continua com dois itens; se o Eric quiser um único «Acessos e perfis», é trocar lá.
- Testes: +6 em `tests/perfis.db.test.ts` (ativas, mover inativas, reativação, nada alterado, perfil vazio, payload da matriz). Banco novo `vigen_f6c_teste`: 372 passam; 2 falhas só em `rnc-painel` (trabalho do outro agente). tsc limpo, `next build` ok. Screenshots em /tmp/claude-0/s/354076366291/scratchpad/perfis2/. Verificado no navegador: Esc devolve o foco, salvar a matriz sem mexer devolve «Nada foi alterado» (payload equivalente).
