# 19 — Fluxo de convite de usuários (proposta para análise)

## Situação atual
- O Administrador cadastra a pessoa em Configurações → Usuários (nome, e-mail, área, papéis). Ela nasce com o perfil pronto do papel.
- O login é por código enviado ao e-mail (sem senha). Quem está cadastrado e ativo já consegue entrar.
- **O que falta:** ninguém avisa a pessoa de que ela foi cadastrada, e cadastrar 50 pessoas exige 50 formulários.

Ou seja: o "convite" não precisa criar senha. O trabalho real é **avisar** e **cadastrar em lote**.

## Proposta

### 1. Convite por e-mail ao cadastrar
- Ao criar a pessoa, caixa "Enviar convite por e-mail" (marcada por padrão).
- E-mail: nome da empresa, quem convidou, link para `/entrar` com o e-mail preenchido. Sem token de login no link (o acesso continua pelo código, que expira em minutos).
- Status da pessoa: **Convidada** (nunca entrou) → **Ativa** (primeiro login). Coluna e filtro na lista de usuários.
- Botão "Reenviar convite", com limite (ex.: 1 por hora por pessoa) e registro no Histórico.

### 2. Cadastro em lote por planilha
- Modelo CSV: nome; e-mail; área; papel; perfil (opcional).
- Pré-visualização antes de gravar: linhas válidas, erros por linha (e-mail repetido, área inexistente, papel inválido).
- Grava tudo numa transação ou nada; Histórico por pessoa; convites enviados em segundo plano.
- Limite por arquivo (ex.: 500 linhas).

### 3. Convites pendentes
- Lista "Convidadas há mais de 7 dias" para o Administrador cobrar ou reenviar.
- Opcional: lembrete automático único após 7 dias.

## Regras de segurança
- Só Administrador convida e importa.
- Convite não concede nada além do que o cadastro já concede (perfil pronto do papel).
- E-mail de convite não carrega código nem token de acesso.
- Nada de dados reais de clientes nos modelos e exemplos.

## Fora do escopo (decidir depois)
- Autocadastro por domínio de e-mail (ex.: qualquer @empresa.com entra) — risco de acesso indevido; não recomendado agora.
- Login com Google/Microsoft (SSO).

## Dependências
- Resend em produção sai do modo sandbox: hoje o sandbox só entrega para o e-mail do dono da conta. **Sem domínio verificado no Resend, nenhum convite chega a pessoas reais.**

## Decisões para o Eric
1. Convite marcado por padrão ao cadastrar?
2. Lembrete automático após 7 dias: sim ou não?
3. Importação em lote entra agora ou depois do convite simples?
4. Domínio para verificar no Resend.
