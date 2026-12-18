# Doc 18 — consolidação das 6 fatias

Todas publicadas em produção (vigen-novo.vercel.app).

| Fatia | Conteúdo | Commit final | Revisão |
|---|---|---|---|
| 1 | Unidades e estrutura | 6f187a1 | QA aprovado |
| 2 | Concessões de acesso e 7 perfis | 3edb2d3 | QA aprovado |
| 3 | RNC + Plano de Ação (apontamentos, ações da NC, eficácia por ação) | 5777285 | QA com ressalvas; M1 (vazamento por ação) corrigido |
| 4 | Documentos por concessão; exceção do gestor de área removida | 15326d2 | QA com ressalvas; M1/M2 corrigidos |
| 5 | Navegação, menu flutuante, painel RNC | 5292d92 | QA + acessibilidade; altos e médios corrigidos |
| 6 | Tela de perfis | 4934d9d | QA aprovado (3 baixos) |

Testes: 360 passando em banco novo.

## Pendências
- Perfis: contar só pessoas ativas e mover inativas ao inativar perfil (aguarda Eric).
- Perfis: editor de concessões muito longo; trocar por matriz módulo × nível.
- Perfis: aviso de "nada mudou"; perfil sem concessões aceito.
- "Acessos" e "Perfis" separados no menu de Configurações.
- Seletores de Empresa/Unidade só em RNC (Plano e Documentos sem).
- Data de encerramento da RNC vem do Histórico; criar campo próprio.
- e2e/global-setup.ts quebrado; ESLint sem configuração.
- Storage R2 (anexos/evidência), fluxo de convite, risco sistêmico de pool, apagar SEMEAR_DEMO_PERMITIDO.
