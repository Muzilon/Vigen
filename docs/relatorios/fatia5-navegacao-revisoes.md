# Revisões — Fatia 5 (Navegação + painel RNC)

Commit revisado: 8409e78.

## QA (agente-qa-revisao): APROVADO COM RESSALVAS
- 338 testes passando em banco novo; tsc e build ok. Sem vazamento entre empresas; painel usa um único filtro de visibilidade; seletores por cookie httpOnly revalidado a cada leitura.
- M1: `/rnc/acoes` ignora o escopo escolhido (números não batem com o painel).
- M2: testes novos cobrem pouco (só envolvidos, Restrita, escopo forjado, estreitamento).
- Baixos: empresas do grupo sem escopo de visibilidade; unidades do seletor de qualquer módulo; painel sem bloqueio explícito por módulo; meses em UTC; encerramento = último registro do Histórico; agregação em memória.

## Acessibilidade, responsivo e visão minimalista (agente-feedback-acessibilidade)
- Altos: foco invisível nos popovers; gaveta do celular inacessível por teclado; popover da grade sai da tela no celular.
- Médios: Esc não devolve foco; falta "pular para o conteúdo"; seletores mudam a tela no onChange; séries do gráfico distinguidas só por cor; barra sticky alta no celular; seletores truncados; menu pode ficar sob a barra em 720–899px.
- Minimalista: "Vigen" duplicado na trilha; tabela sempre visível sob o gráfico; nome do módulo repetido 4 vezes; gráfico "Por unidade" redundante com uma unidade; subtítulo e link "Voltar ao Início" redundantes.

## Encaminhamento
Todos os Altos e Médios enviados para correção. Decisões adotadas por recomendação (Eric pode reverter): item "Lista de RNCs"; envio automático dos seletores com aviso; ocultar "Por unidade" com unidade única; /rnc/acoes segue o escopo; sem acesso ao módulo RNC → redireciona ao Início.
