# Mockups do módulo Auditorias internas

Arquivo: `docs/mockups/auditorias-internas.html` (estático, HTML+CSS inline, sem JS, 1440px; dados fictícios "Empresa Demonstração", Unidade Norte/Sul). Sem código de produto e sem migração. Visual copiado dos tokens de `estilo.module.css`/`globals.css` (barra #0f2b34, selos com ponto, pílulas, linha expansível da lista de RNC, menu lateral recolhido e expandido).

## Telas
1. Painel: KPIs, índice por processo/unidade, NCs de auditoria abertas (com situação da RNC), próximas auditorias.
2. Programa anual: matriz processo × mês (planejada, em execução, realizada, atrasada).
3. Lista de auditorias: código AUD-NNN-AA, escopo, unidade, auditor (interno/externo), datas, índice, NC/O/OM, status; linha expansível.
4. Detalhe: cabeçalho, resumo C/O/NC/OM, abas por processo com índice, resumo por capítulo e constatações.
5. Execução do checklist: desktop (itens por capítulo, C/O/NC/OM, evidência, índice ao vivo, aviso "vai gerar constatação") e celular (um item por vez, índice fixo no rodapé).
6. Constatações: lista de NC/O/OM com "Abrir RNC" e vínculo para a RNC existente com status; confirmação pré-preenchida.
7. Importar checklist do auditor externo: arquivo, prévia por aba, mapeamento ao processo, conferência do índice, confirmação (RNCs opcionais).
8. Modelos de checklist: por norma, linha expansível com questões por cláusula e requisito interno.

## Regras mostradas
Índice = soma ÷ (10 × itens pontuados); C=10, O=5, NC=0, OM não pontua.

## Fluxo constatação → RNC
Item NC/O/OM no checklist gera constatação ao finalizar → NC aparece em Constatações "sem RNC" → "Abrir RNC" cria a RNC com origem "Auditoria interna", cláusula, processo/unidade e evidência pré-preenchidos → a constatação passa a mostrar o vínculo e o status da RNC. Na importação, marcar a opção cria as RNCs de todas as NCs de uma vez.

## Decisões em aberto
- OM (e O) geram RNC ou só registro? (proposta: só NC gera RNC)
- Observação gera ação do plano de ação?
- Auditor externo tem login ou só importação?
- Quem edita depois de concluída; reabertura com histórico?
- Divergência de índice na importação: vale o calculado (assumido) ou o da planilha?
- Importação cria as RNCs na hora ou depois, pelo botão?
- Processo em várias unidades: uma auditoria por unidade ou uma com vários escopos?

## Como validar
Abrir o HTML no navegador (não foi aberto em navegador nesta sessão; só gerado e checado por script). Ícones são caracteres simples, a trocar pelos de `icones.tsx` na implementação.
