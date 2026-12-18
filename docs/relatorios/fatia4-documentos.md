# Fatia 4 — Documentos por concessão (relatório)

Repositório: /home/user/vigen-novo, branch main (base 5777285). Commits locais, sem push. Sem migração e sem mudança de schema: o modelo da fatia 2 bastou. Nada rodou contra produção; bancos locais: fatia4_teste, fatia4b_teste (porta 5433). Nenhuma API nova do Next foi usada (só ajustes em páginas e layout já existentes).

## O que mudou

**Regra central (novo `src/servidor/acesso-documentos.ts`)**
- A unidade de um documento é a unidade da área dele (`Documento` não tem unidade própria). Documento **sem área ou de área do Corporativo = «da empresa toda»**.
- Leitura: Usuário no módulo na unidade do documento; documento da empresa toda: Usuário em qualquer unidade. Gestão (elaborar, enviar, publicar, cancelar, revisão, baixa, periodicidade, cópia controlada, painel de ciência, impressões e pedidos pelo QR): Gestor na unidade do documento (da empresa toda: Gestor no Corporativo). Exceção da pessoa prevalece (regra da fatia 2); «Nenhum», pessoa inativa e Administrador sozinho não têm acesso.
- Perfis prontos já dão: Diretoria e Analista da Qualidade = Gestor; Gestor do SGI = Gestor; Gestor de área e Colaborador = Usuário.
- Funções: `carregarAcessoDocs`/`acessoDocsDaTela` (esta memorizada na requisição, só para telas), `veNaUnidade`, `gereNaUnidade`, `filtrosDeUnidade`, `filtroDeAreas`, `exigirGestorEmDocumentos`, `exigirGestorDoDocumento` (inexistente = «não encontrado»; existe e não gere = «sem permissão»), `podeConfigurarDocumentos`, `soQuemLeNaUnidade` (público por unidade, em poucas consultas, sem N+1). Dentro de transação sempre `tx`.

**Leitura** (`visibilidade-documento.ts`, reescrito): documento, revisão e solicitação por concessão e unidade. Gestor da unidade vê todos os estados; os demais veem Ativos/Externos (Obsoleto só se a empresa liberar); quem tem tarefa de tramitação vê o documento enquanto a tem; o gestor da área no último nível só com concessão de leitura. Solicitação: o solicitante (se ainda tem acesso ao módulo) e o Gestor da unidade da área pedida. Todo caminho por id (detalhe, cópia, ciência, impressão) passa pelo mesmo filtro.

**Escrita** (`documentos.ts`, `documentos-base.ts`, `documentos-baixa.ts`, `documentos-ciencia.ts`, `documentos-mestra.ts`, `documentos-impressao.ts`, `documentos-pedido-vigente.ts`, `documentos-codigo.ts`): `exigirQualidade` virou `exigirGestao`; a checagem fina da unidade ocorre dentro da transação (`buscarDocumento(..., acaoDeGestao)` com o `tx`). Criar/cadastrar externo: Gestor na unidade da área escolhida. Aceitar/recusar solicitação: Gestor na unidade da área pedida. Solicitar: Usuário no módulo e área dentro do escopo de leitura. Revisor/aprovador escolhido precisa ler a unidade do documento (substitui a regra «não pode ser só Administrador»). Tipos de documento e máscara: Administrador ou Gestor no Corporativo.

**Público/ciência por unidade**: `idsDoPublico` (publicação, painel, lista mestra, baixa, tarefa diária) só alcança quem lê a unidade do documento (decisão 2 do doc 18). Nova revisão publicada continua reabrindo a ciência (teste do vínculo com a «reciclagem pendente»).

**Lista mestra e CSV**: `listaMestraCompleta` (usada também pelo CSV) agora aplica a visibilidade; exige Gestor em alguma unidade. Exportação só traz o que a pessoa vê.

**Telas**: menu «Documentos» e «Tipos de documento» por concessão; formulários só listam áreas permitidas («Sem área» só para Gestor do Corporativo); lista de documentos mostra aviso quando a pessoa não tem acesso; botões do detalhe usam o nível na unidade DO documento. `/validar-doc/[token]` segue pública, só campos públicos (teste).

**Início**: «solicitações a analisar» passa a depender de ser Gestor em Documentos (antes: papéis Qualidade/SGI; agora a Diretoria também, por ser Gestor).

**B3 (aprovado)** — commit próprio: `visibilidade-rnc.ts` e `visibilidade-acao.ts`: gestor de área só vê RNC/ação Restrita da sua área se também tem concessão (Usuário ou mais) no módulo, na unidade correspondente. Teste novo.

**Seed**: demonstração dá aos gestores de área (Produção, Manutenção, Logística) Gestor em Documentos só na unidade deles (exceção); teste da demo ajustado.

**Bug achado e corrigido durante a fatia**: o Prisma ignora `{}` dentro de `OR` e trata `OR: []` como «tudo»; filtros «sem nenhuma regra» e «tudo» passaram a usar filtros explícitos (`id not ""` / `id in []`). Sem isso uma pessoa inativa listava todos os documentos.

## Arquivos
Novos: `src/servidor/acesso-documentos.ts`, `tests/documentos-fatia4.db.test.ts`. Alterados: `src/servidor/{visibilidade-documento,visibilidade-rnc,visibilidade-acao,documentos,documentos-base,documentos-baixa,documentos-ciencia,documentos-codigo,documentos-impressao,documentos-mestra,documentos-pedido-vigente,documentos-tela,inicio,permissoes,acessos,demo}.ts`; páginas `(logado)/layout.tsx`, `documentos/{(lista),lista-mestra,novo,externo/novo,solicitar}/page.tsx`, `configuracoes/documentos/page.tsx`; testes `documentos*.db.test.ts` (perfil para as pessoas criadas), `demo.db.test.ts`, `rnc-fatia3.db.test.ts`. Removidas as listas `EDITA_DOCUMENTOS`/`CONFIGURA_DOCUMENTOS`.

## Testes
- Suíte completa em banco limpo: **25 arquivos, 327 testes passando** (era 24/315): +11 em `documentos-fatia4.db.test.ts` (Gestor x Usuário x Nenhum x Administrador; unidade fora do escopo e Gestor só de uma unidade; URL direta por id em todos os caminhos; lista mestra e CSV filtrados; isolamento entre empresas; solicitações; público por unidade e ciência; reciclagem ao publicar nova revisão; pessoas de tramitação; exceção sobrepõe perfil e pessoa inativa; concorrência com pool 5) e +1 do B3.
- Ajustes em testes antigos: as pessoas criadas direto no banco recebem perfil; Administrador sozinho deixa de ver a lista mestra; Qualidade inativa só depois de elaborar; mensagem de «Administrador na tramitação» virou «sem acesso a Documentos».
- `npx tsc --noEmit` limpo; `npm run build` ok. ESLint não rodado (repositório sem `eslint.config`, como nas fatias 2 e 3).
- Smoke com `next start` e sessões reais (banco descartável): /documentos, detalhe por id, lista mestra, cópia controlada, tipos de documento, CSV (403 para Usuário) e /validar-doc responderam como esperado; Administrador sozinho vê o aviso de sem acesso e 404 no detalhe. Não abri navegador gráfico.

## Decisões minhas a confirmar (ambíguas)
1. **Documento sem área / do Corporativo = empresa toda**: lê quem tem Usuário em qualquer unidade; gere só Gestor no Corporativo (um Gestor só do Norte não publica documento corporativo).
2. **Quem configura tipos de documento**: Administrador ou Gestor no Corporativo (antes: Administrador, Gestor do SGI, Qualidade, Diretoria; os perfis prontos continuam podendo).
3. **Quem tem tarefa de tramitação vê o documento mesmo sem acesso ao módulo** (para não travar fluxo em andamento). O envio já exige que o escolhido leia a unidade, então só ocorre se o acesso for retirado depois.
4. Mantidos por papel (ambíguo, não é nível de módulo): último nível da tramitação e decisão de baixa (Gestor do SGI ou gestor da área do documento, tabela `GestorArea`); destinatários de avisos «Qualidade» (`destinatariosPorPapel`, com fallback ao Gestor do SGI); público por papel/área do documento; dias de aviso da revisão periódica (só Administrador). Os avisos continuam filtrados por `podeVerDocumento`, então ninguém recebe aviso sem acesso.
5. Efeito colateral: a Diretoria passa a receber a contagem «solicitações a analisar» no Início.

## Riscos / pendências
- Regra da fatia 2 mantida: se uma exceção da pessoa não cobre uma unidade, vale o perfil nela (uma exceção «Usuário só no Sul» sobre um perfil Colaborador NÃO tira a leitura do Norte; para tirar é preciso «Nenhum» no Norte ou pessoa sem perfil).
- Pessoa sem perfil (ex.: backfill sem papéis; B4 da fatia 3) fica sem acesso a Documentos: conferir em produção antes de publicar.
- Documentos publicados cujo público era «TODOS» agora só alcançam quem lê a unidade; por serem hoje todos do Corporativo-tudo (perfis migrados), nada muda até alguém restringir unidades.
- Revisão pelo `agente-qa-revisao` recomendada (isolamento e filtros), principalmente `visibilidade-documento.ts` e `acesso-documentos.ts`.
- Fora do escopo: menu/painel da fatia 5; `docs/06-desenho-modulos.md` não foi atualizado (a entrega está registrada aqui).

## Correções do QA

Regra mantida (aprovada na fatia 2): acesso por concessão; a exceção pessoal sobrepõe nos dois sentidos; «Nenhum» é exceção pessoal.

- **M1 (destino dos avisos):** a solicitação de documento e o pedido de versão vigente pelo QR agora avisam os **Gestores de Documentos na unidade da área do documento/solicitação** (sem área ou Corporativo: Gestores no Corporativo), em vez da Qualidade toda. Sem nenhum, cai para os Gestores do SGI. Função nova `gestoresDeDocumentosDaArea` (`acesso-documentos.ts`), chamada com o `tx` dentro da transação. Testes antigos que esperavam «só a Qualidade» foram atualizados (agora Gestor do SGI, Qualidade e Diretoria do cenário).
- **M2 («Nenhum» x tarefa):** `visibilidade-documento.ts` só dá a visão pela tarefa de tramitação a quem tem Usuário em alguma unidade (`veAlguma`); «Nenhum» corta tudo. `definirAcessoDaPessoa` passou a devolver `{ aviso }`: «A pessoa tem etapas de tramitação pendentes; reatribua em Documentos.» quando a pessoa fica sem acesso a Documentos e tem etapa PENDENTE em revisão em tramitação. Não reatribui sozinho. A tela da pessoa mostra o aviso (`?ok=etapas`).
- **B1 (N+1):** `carregarBaseDeLeitura` lê unidades, áreas e acessos uma vez por empresa; `idsDoPublico` aceita essa base (tarefa diária e lista mestra) e não consulta mais por documento.
- **B2:** teste «tarefa diária» de `tests/rnc.db.test.ts` com limite de 60 s. A tarefa percorre todas as empresas do banco de teste (que cresce com as execuções); só o tempo foi ampliado, as asserções seguem iguais. Em banco novo passa dentro dos 5 s padrão.
- **B3:** `exigirGestorDoDocumento` devolve «não encontrado» quando a pessoa nem lê o documento (ex.: Administrador sozinho, Nenhum, unidade fora do escopo) e «sem permissão» só para quem lê e não gere. Teste de impressão ajustado para o Administrador sozinho.
- **Testes novos:** `tests/documentos-qa4.db.test.ts` (5 casos: M1 por unidade e sem área, M1 pedido pelo QR e fallback, M2 aviso e corte de visão, B3).
- **Validação:** banco novo (PG16, porta 5433), 26 arquivos / 332 testes passando; `tsc --noEmit` limpo; `npm run build` ok. O ESLint não roda neste checkout (não há `eslint.config.*`).
