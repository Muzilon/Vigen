# E2E "menu lateral" instável

**Causa raiz (app):** `src/app/componentes/esqueleto.tsx` (usado por todos os `loading.tsx`) renderizava `<main id="conteudo">`, igual à página real. No streaming do Next, esqueleto e página coexistem no HTML até a troca, então havia `#conteudo` duplicado (bug de acessibilidade: quebra o link "Pular para o conteúdo"). O teste medindo `#conteudo` nesse instante pegava dois elementos/elemento errado.

**Correção:**
- `esqueleto.tsx`: o esqueleto perde `id="conteudo"` e `tabIndex` (mantém `aria-busy`/`aria-label`).
- `e2e/rnc.spec.ts` (menu lateral): espera `#conteudo` e `#menu-modulo` visíveis antes de medir. As esperas de largura já eram por estado (`expect.poll`); nenhum timeout foi aumentado.

**Validação:** `tsc --noEmit` limpo. O ESLint não roda neste ambiente (typescript-eslint não suporta TS 7.0, erro anterior à mudança). E2E completo em banco novo `flaky_e2e_teste`: 3 rodadas seguidas, 40/40 passaram em todas (sem retry).
