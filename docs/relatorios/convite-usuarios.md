# Fluxo de convite de usuários (doc 19)

Repositório: /home/user/vigen-novo (main, sobre 31986d6). Commit local, sem push.

## O que foi feito
- **Status**: `Usuario.primeiroAcessoEm` (nulo = Convidada; preenchido = Ativa; inativo = Inativa). Preenchido em `gravarSessao` (login.ts) por UPDATE atômico, sem mexer em `versao`; Histórico `primeiro_acesso`.
- **Migração** `20261216100000_convite_usuarios`: aditiva e idempotente (coluna só criada se não existe; dois valores de enum `IF NOT EXISTS`). Backfill roda só se a execução criou a coluna: todo usuário existente conta como "já entrou" (data da 1ª sessão; senão histórico `entrou`; senão a data de cadastro), para não disparar lembretes a contas antigas. Validado à mão com sessão, histórico e sem nada, e reaplicando (não remarca).
- **Convite**: caixa "Enviar convite por e-mail" marcada por padrão no cadastro. E-mail com empresa, quem convidou e link `/entrar?email=...` (e-mail preenchido só se válido). Sem código/token. Reaproveita a tabela `Aviso` (tipos `CONVITE_USUARIO` / `CONVITE_LEMBRETE`, entidade `Convite`, fora do sino), idempotência por chave, reserva atômica e reenvio da tarefa diária.
- **Reenviar**: só Administrador, 1 por hora por pessoa, conferido no servidor com a linha da pessoa travada (cliques simultâneos geram um só). Histórico `convite_enviado` / `convite_reenviado`. Recusa quem já entrou, inativa e outra empresa.
- **Lembrete único**: na tarefa diária existente; só ativa, sem primeiro acesso, com último convite de 7+ dias; chave fixa por pessoa (`convite-lembrete:<id>`), nunca há segundo.
- **Lista** "Convites pendentes há mais de 7 dias" (cadastro há mais de 7 dias, ainda não entrou), coluna Situação e filtro Todas/Convidadas/Ativas/Inativas na lista de Usuários.
- **Importação CSV** (`/configuracoes/usuarios/importar`): modelo baixável (BOM, `;`), aceita `,`, UTF-8 ou Windows-1252, 500 linhas e 256 KB. Pré-visualização com erros por linha (e-mail inválido/repetido/já existente, área inexistente/inativa, papel inválido, perfil inexistente/inativo, nome, gestor de área sem área). Confirmar regrava a planilha inteira numa transação (travarEmpresa, `limpar`, perfil informado ou pronto do papel, Histórico por pessoa, em lote): tudo ou nada. Convites registrados na mesma transação e enviados depois do commit (`after()`), idempotentes. Só Administrador (serviço e rota do modelo).
- `src/servidor/csv.ts`: `celula`/`montarCsv` (neutralização de fórmula) compartilhados; as exportações de acessos e perfis passam a usar.
- Demo e e2e/global-setup criam pessoas já "Ativas".

## Decisões minhas (ambíguas no doc)
1. Lembrete só para quem **recebeu convite** (conta cadastrada sem convite nunca recebe lembrete de algo que não recebeu); o relógio dos 7 dias parte do **último** convite.
2. A lista de pendentes conta 7 dias desde o **cadastro**.
3. Papéis no CSV: rótulo ou código, vários com `|`; Gestor de área gere a área da própria linha. `podeRegistrarNc` fica falso na importação.
4. O serviço `criarUsuario` só convida se `enviarConvite: true` (a tela marca por padrão); demo e testes antigos seguem sem convite.
5. Convite inicial conta para o limite de 1 por hora.
6. Modelo traz uma linha de exemplo com domínio fictício reservado (`@exemplo.com.br`, nunca enviado).
7. A tarefa diária envia até 500 avisos por rodada; importação de 500 com convite pode levar mais de um dia para esvaziar a fila se o envio imediato falhar (Resend em sandbox falha para destinatários que não são do dono da conta; o código é igual, os avisos ficam pendentes e são retentados até 5 vezes).

## Arquivos
Novos: `src/servidor/convites.ts`, `csv.ts`, `importar-usuarios.ts`, `.../usuarios/importar/{page,formulario-importar,modelo/route}`, migração, `tests/convites.db.test.ts`, `e2e/convite.spec.ts`.
Alterados: schema, `login.ts`, `usuarios.ts`, `avisos.ts`, `acessos-admin.ts`, `demo.ts`, `entrar/page.tsx`, páginas/ações/formulário de usuários, `e2e/apoio/fixtures.ts` (escala de captura), `e2e/usuarios.spec.ts` (label exato "E-mail"), `e2e/global-setup.ts`.

## Validação
- tsc limpo; `npm run lint` 0 erros; `npm run build` ok.
- Vitest completo em banco novo `_teste`: 31 arquivos, 393 testes passando (17 novos).
- Playwright completo: 20 passando. Capturas 2x em /tmp/claude-0/s/354076366291/scratchpad/convite/.

## Pendente
- Domínio do Resend (sem ele convites não chegam a pessoas reais). Nada de variáveis/segredos foi mexido; `APP_URL` precisa existir em produção (já é exigida pelos outros avisos).
- Revisão do `agente-qa-revisao` (autenticação/isolamento).
- Seção em `docs/06-desenho-modulos.md` não existe neste repositório; não registrada.

## Correções do QA

- M1 (importação): a prévia destaca as linhas com papel Administrador e mostra o aviso no topo («N pessoas serão criadas como Administrador»). A confirmação exige uma caixa específica (`confirmarAdministradores`), conferida no servidor em `confirmarImportacao`. O Histórico `usuarios_importados` grava `administradores: { quantidade, ids }`.
- M2 (`convites.ts`/`usuarios.ts`): lembrete de 7 dias e limite de 1 h do reenvio contam o ENVIO efetivo (`enviadoEm`). Convite registrado e nunca enviado não gera lembrete (o cron reenvia pendentes) e não bloqueia o reenvio manual, que descarta o pendente para não mandar dois e-mails.
- B1: o limite de 1 h considera também o lembrete enviado (`CONVITE_LEMBRETE`).
- B2: a duplicidade na importação compara também o e-mail armazenado normalizado. Sem teste de banco: a restrição `usuario_email_minusculo` já impede gravar e-mail fora do padrão (defesa em profundidade).
- Testes novos em `tests/convites.db.test.ts` (M1, M2 reenvio, M2 lembrete, B1); testes antigos ajustados para simular `enviadoEm`.
