# QA pós doc 18

## 4bd27cf — encerramento da RNC e escopo (APROVADO COM RESSALVAS)
- Migração `20261216090000_rnc_encerrada_em` aditiva, idempotente (testada 2x sobre 168 RNCs), backfill pelo marcador de encerramento; só lê o Histórico.
- `encerradaEm` correta em encerramento, novo ciclo, cancelamento e encerramento automático.
- Escopo em Plano e Documentos sempre por AND com a visibilidade; escopo forjado descartado; unidades do seletor por módulo.
- Baixos: JSDoc deslocado em rnc.ts; ação de área sem unidade some com filtro; seletor de Documentos pode ficar vazio para quem lê por outro caminho.
- Decisão pendente do Eric: documentos da empresa inteira com unidade selecionada (líder recomenda mostrar; QA recomenda esconder).

## 7321a1a — melhorias da tela de perfis (APROVADO COM RESSALVAS)
- Matriz envia o mesmo payload; servidor revalida tudo; lock da empresa serializa inativar perfil × reativar pessoa; reativação dá perfil pronto do papel.
- M1: reativação sem perfil pronto mantinha perfil inativo sem aviso. M2: inativar perfil deixava inativa sem perfil sem registro. Enviados para correção.
- Baixos: ordem USUARIO antes de ADMINISTRADOR na escolha do perfil pronto; alternarPerfil sem revalidatePath; aviso "Nada foi alterado" só na rota nova.
