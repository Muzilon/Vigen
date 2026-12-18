# QA — Fatia 4 (Documentos + B3)

Commits: c2a2d9c, d2ed9d6. **Veredito: APROVADO COM RESSALVAS.** Nenhum achado Alto.

## Verificação
- tsc limpo; 326/327 testes em banco novo. A falha (`rnc.db.test.ts` tarefa diária, timeout 5s) não é regressão: passa isolado; o código base também estoura com banco carregado (o cron varre todas as empresas).
- Isolamento entre empresas OK; permissões por concessão OK (URL direta, unidade fora do escopo, Nenhum, inativo); `/validar-doc` público e só com campos públicos; nenhuma outra ocorrência da armadilha `OR: []`; exceção da tarefa limitada ao documento; B3 removido corretamente; `tx` consistente.

## Achados
- **M1** — Avisos de solicitação e de pedido pelo QR vão por papel Qualidade e podem não chegar ao Gestor da unidade (`documentos.ts:77`, `documentos-pedido-vigente.ts:117`).
- **M2** — "Nenhum" por exceção não corta a visibilidade pela tarefa de tramitação (`visibilidade-documento.ts:54`).
- **B1** — N+1 no cron de ciência (`documentos-ciencia.ts:75-88`).
- **B2** — Teste `rnc.db.test.ts:663` frágil com banco carregado.
- **B3** — `exigirGestorDoDocumento` revela existência do documento (risco mínimo, ids cuid).
- **B4** — Lista de pessoas na tramitação mostra quem o servidor recusa depois (só tela).
- **B5** — Quem só tem tarefa não vê "Documentos" no menu.
- **B6** — `docs/06-desenho-modulos.md` desatualizado (fatia 5).

## Encaminhamento
M1, M2, B1, B2 e B3 enviados para correção, coerentes com a regra aprovada (concessão; exceção pessoal sobrepõe). B4–B6 ficam como pendência.
