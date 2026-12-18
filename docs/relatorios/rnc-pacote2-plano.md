# RNC pacote 2 - Tela da ação: retrato e plano

## Retrato atual
- `/rnc/acoes/[id]` e `/plano-de-acao/[id]` são a MESMA tela: ambas renderizam `src/app/componentes/detalhe-acao.tsx` (`DetalheDaAcao`), só muda `contexto` (link voltar e destino dos formulários). Ação de RNC aberta pelo Plano redireciona para `/rnc/acoes/[id]` (se a pessoa entra no módulo RNC).
- Cartão "Executar": botão Iniciar (opcional, concluir funciona sem ele), "Evidência (o que comprova)" + "Registrar evidência", e outro formulário com "Evidência objetiva" + checkbox sem evidência + "Concluir ação".
- Cartões "Prazo" (pedir reprogramação) e "Gestão" (trocar responsável, cancelar ação) sempre abertos.
- Erros via cookie (`executarEVoltar`), aviso "Feito." fixo.
- Card da ação na aba Plano de ação da RNC (`rnc/[id]/page.tsx`): campo "Motivo" + botão de exigir eficácia sempre abertos.
- Servidor (`servidor/plano-de-acao.ts`): `pode.{executar,reprogramar,trocarResponsavel,cancelar}` já calculado; as funções do servidor já checam permissão (cancelar = Gestor do SGI; trocar = gestor da ação).

## Plano
- 2A Evidência única: um campo "Evidência", botão "Concluir ação", link "Salvar evidência sem concluir"; Iniciar sai da tela e vira automático ao salvar a 1ª evidência (servidor). Formulário com estado (useActionState), sem cookie. Checkbox "sem evidência" só com campo vazio e sem evidências anteriores.
- 2B Gestão recolhida: aberto só "Executar"; "Pedir mais prazo" botão secundário (details); "Mais ações" com Trocar responsável e Cancelar ação (vermelho, checkbox de confirmação validada no servidor), só com permissão. Toast no lugar do "Feito.".
- 2C Card da ação na RNC: motivo + exigir/deixar de exigir eficácia vão para "Mais ações" do card.
- Fora: anexos (mantém "anexo de arquivo em breve"), regras de reprogramação e eficácia.
- Testes: unit/db (auto-iniciar, confirmação do cancelamento, servidor continua recusando), Playwright (responsável sem Qualidade).
