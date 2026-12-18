# Fatia 2 — Concessões (relatório)

Repositório: /home/user/vigen-novo, branch main, commit local (sem push). Migração: `20261215120000_concessoes_acesso`.

## O que foi feito
- **Modelo (aditivo):** enums `ModuloAcesso` (RNC, PLANO_ACAO, DOCUMENTOS), `NivelAcesso` (NENHUM/USUARIO/GESTOR), `AtribuicaoAvulsa`; tabelas `PerfilAcesso`, `ConcessaoAcesso` (do perfil OU da pessoa, CHECK de um só dono; «Nenhum» só como exceção), `ConcessaoUnidade` (lista de unidades), `AtribuicaoUsuario`; `Usuario.perfilAcessoId`; `Empresa.tratadorDispensaEficaciaAcao` (padrão sim). FKs compostas (id, empresaId) em tudo, `versao` em perfil/pessoa/empresa. Nada removido; os papéis antigos seguem como estão.
- **Perfis prontos** (função SQL `criar_perfis_prontos`, também disparada por gatilho em Empresa nova): Administrador e Gestor do SGI (papéis especiais, sem concessões), Diretoria e Analista da Qualidade Corporativo (Gestor nos 3 módulos), Analista de SST, Gestor de área e Colaborador (Usuário nos 3 módulos). Todos em Corporativo-tudo. Idempotente e sem sobrescrever perfil editado.
- **Backfill:** cada pessoa sem perfil recebe o perfil do papel mais amplo (Diretoria > Qualidade > Gestor de área > Usuário > Gestor do SGI > Administrador); registro `perfil_migrado` no Histórico. Repetir não muda nada.
- **Autorização** (`src/servidor/acessos.ts`): `podeNoModulo(ctx, modulo, nivelMinimo, unidadeId?, exec)`, `unidadesVisiveis(ctx, modulo, nivelMinimo, exec)`, `temAtribuicao`. Leem o banco a cada chamada; o último parâmetro `exec` recebe o `tx` dentro de transação. Regras: exceção prevalece sobre o perfil (se alguma exceção cobre módulo+unidade, vale o maior nível das exceções; senão o do perfil); Gestor do SGI = Gestor em tudo; Administrador sozinho não ganha módulos; pessoa inativa nada; unidade de outra empresa nunca dá acesso; sem `unidadeId` = basta ter o nível em alguma unidade.
- **Administração** (`src/servidor/acessos-admin.ts`): listar, criar/editar/inativar perfil, `definirAcessoDaPessoa` (perfil + exceções + atribuições), configuração da empresa, CSV. Tudo em transação só com `tx`, travando a empresa (`FOR NO KEY UPDATE`, igual a usuarios.ts), admin relido dentro da transação, trava por `versao`, Historico (entidades PerfilAcesso, Acesso, Empresa).
- **Segregação:** só Administrador ativo escreve (não-admin é recusado, inclusive para si). **Decisão do Eric (substitui a trava inicial):** o Administrador pode ampliar o próprio acesso nas telas Acessos e Usuários; o Histórico registra quem alterou, o alvo, antes/depois e `autoAlteracao: true` (Acesso, PerfilAcesso usado por ele e Usuario editado).
- **CSV (ISO 5.3):** `/configuracoes/acessos/exportar` (admin), uma linha por perfil/exceção/papel especial/atribuição, `;` + BOM, neutraliza fórmulas; a exportação fica no Histórico.
- **Tela** Configurações → Acessos (`/configuracoes/acessos`, link «Acessos» no menu): pessoas com «Perfil X» / «Perfil X + exceções», edição por pessoa (`pessoa/[id]`), perfis (`perfis/[id]`, `perfis/novo`), editor módulo × nível × unidades (sem JavaScript no cliente), configuração do tratador, exportar. Sem ícones (lucide não está instalado, como na fatia 1).
- **Integração mínima:** `criarUsuario` e `editarUsuario` (se sem perfil), `configurar.ts`, `demo.ts` e `scripts/criar-primeiro-usuario.ts` dão à pessoa nova o perfil equivalente aos papéis (`darPerfilInicial`).
- **Demonstração:** exceções Gestor RNC/Plano em Unidade Norte (Produção, Manutenção) e Unidade Sul (Logística), atribuição «Controlar vencimento» em Compras, perfil próprio «Auditor interno».

## Testes e verificação
- `tests/acessos.db.test.ts` (20 casos): perfis prontos = definição em código, idempotência sem perder edição, backfill por papel (rodado duas vezes), isolamento (serviço e FKs), só admin, auto-elevação, escopo (Corporativo vê tudo, lista vê só as suas, níveis diferentes por unidade), exceção prevalece, histórico insert-only, `versao`, CSV, config, validações, CHECKs do banco, concorrência (36 operações simultâneas, pool de 5, incluindo leituras com `tx`) e corrida de mesma versão (só 1 vence). `tests/demo.db.test.ts` ganhou asserções.
- Banco limpo (`migrate deploy` do zero): vitest 23 arquivos, 291 testes passando; `tsc --noEmit` sem erros; `next build` ok.
- Simulação de produção (banco fatia2_prodsim, migrações até a fatia 1 + 2 empresas, papéis variados incluindo pessoa multi-papel e pessoa sem papel): migração aplicada; 7 perfis por empresa, 30 concessões, cada pessoa no perfil esperado; telas e CSV respondem 200 com sessão de administrador.
- Bancos locais: fatia2_teste, fatia2_prodsim, fatia2_limpo_teste, fatia2_final (porta 5433).

## Decisões para o Eric confirmar
1. Módulos nesta fatia: só RNC, Plano de Ação e Documentos (os de SST/Treinamentos entram com `ALTER TYPE ... ADD VALUE` quando existirem). Atribuição avulsa existente: só «Controlar vencimento de documentos».
2. Mapeamento dos papéis: Diretoria e Qualidade = Gestor nos 3 módulos; Gestor de área e Usuário = Usuário nos 3 (a gestão da área continua vindo de `GestorArea`). «Analista de SST» hoje equivale a Usuário.
3. Exceção prevalece **inclusive para baixo** (exceção Usuário rebaixa Gestor do perfil; «Nenhum» tira o acesso).
4. (Resolvido pelo Eric) O Administrador pode ampliar o próprio acesso, com Histórico marcado como auto-alteração.
5. Perfil não pode ter «Nenhum»; perfil em uso não se inativa; unidade inativa não entra em concessão nova.
6. Gestor do SGI é tratado como Gestor em tudo dentro de `podeNoModulo` (sem concessões gravadas).

## Riscos / pendente
- RNC, Plano de Ação e Documentos ainda decidem por papéis; as concessões só valem para a tela e testes (fatias 3 e 4). Até lá, mudar papel em Usuários não atualiza o perfil de quem já tem um.
- Editar acesso incrementa `Usuario.versao`: quem está com o formulário de usuário aberto verá conflito de versão (esperado).
- Quem usa só o `db` global em transações próprias futuras deve passar `tx` (comentado em acessos.ts).
- ESLint: o repositório não tem `eslint.config`, então não foi rodado. Sem ícones Lucide. Sem MFA/SSO (fora do escopo).
- Banco de teste compartilhado e grande (milhares de empresas) deixa `rnc.db.test` (tarefa diária global) lento até estourar 5 s: não é regressão; em banco limpo passa.

## Correção M2 (QA)
`editarUsuario` agora devolve `{ aviso }`. Se os papéis mudaram, o perfil passa para o pronto equivalente ao papel mais amplo (mesma regra do backfill), na mesma transação, com Histórico `perfil_trocado_por_papeis` (de/para). Exceções individuais são mantidas; havendo exceções, o aviso «A pessoa tem exceções de acesso; revise em Acessos.» aparece na tela da pessoa (`?ok=excecoes`). Editar sem mudar papéis não mexe no perfil. M1 (auto-ampliação pelo Administrador) intocado. B3: o aviso `client.query()` aparece ao rodar só os casos «sem impasse» e «isolamento» de acessos.db.test (consultas que falham/rollback no adaptador pg do Prisma); origem exata não apurada, não aparece em usuarios.db.test.

## Atualização: auto-alteração liberada ao Administrador
Trava «Você não pode ampliar o seu próprio acesso» removida (M1 resolvido por decisão do Eric). Teste novo cobre Acessos (exceção, atribuição, troca de perfil, edição do perfil que usa) e Usuários (se dar Gestor do SGI), com Histórico `autoAlteracao`; não-admin segue recusado. `editarUsuario` também marca `autoAlteracao` no Histórico `editado`.
