# QA — front RNC fiel ao Figma

Veredito: aprovado com ressalvas. Alto: 0. Médio: 3. Baixo: 5. tsc limpo, lint 0 erros, vitest 399/399.

## Médio
- M1: rota /rnc/exportar sem teste (401, 403, CSV sem confidencial alheia) e lerFiltros sem teste de valores inválidos.
- M2: exportação sem trilha de auditoria (LGPD). Decisão do Eric.
- M3: contadores do menu (4 consultas) rodam em toda página logada, mesmo fora de RNC.

## Baixo
- B1: CSV não neutraliza célula iniciada por \n ou espaço+=.
- B2: data do CSV em UTC, não no fuso da empresa.
- B3: justificativa de cancelamento (texto livre) não deve ir a aviso/e-mail.
- B4: falta teste de contador com unidade válida e empresaDoGrupo.
- B5: menu expande por hover/foco; validar Tab manualmente.

## Decisões pendentes do Eric
Auditoria do CSV; fluxo de pedido de cancelamento; status padrão "todos" vs "em aberto".
