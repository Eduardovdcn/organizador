# CONSTITUTION.md

## Tech Stack
- **Runtime:** Node.js 20+
- **Framework:** Next.js 15 (App Router) + React 19 + TypeScript 5+ (`strict: true`)
- **Estilização:** Tailwind CSS 4
- **Banco e Autenticação:** Supabase (`@supabase/supabase-js`, `@supabase/ssr`) — PostgreSQL + Auth + RLS
- **Drag-and-Drop:** `@dnd-kit/core` + `@dnd-kit/sortable`
- **Validação:** Zod
- **Ícones:** Lucide React
- **Testes:** Vitest + Testing Library

## Directory Structure
- `src/app/` — Rotas, layouts e Server Actions (App Router)
- `src/components/ui/` — Primitivos reutilizáveis de interface
- `src/features/<feature>/` — Componentes, hooks e lógica por domínio (`task-management`, `priority-board`, `weekly-simulator`)
- `src/domain/` — Entidades compartilhadas e motor puro do simulador (sem dependência de React/Next/Supabase)
- `src/lib/` — Clientes Supabase (server/browser), validação e utilitários
- `.specs/<feature>/` — Especificações SDD (`spec.md`, `plan.md`, `tasks.md`)

**Convenções:**
- `PascalCase` para componentes, `camelCase` para hooks/utilitários, `kebab-case` para pastas de rota e features.
- **Named exports** obrigatórios (exceto arquivos especiais do Next.js como `page.tsx` e `layout.tsx`).

## Engineering Standards
- TypeScript com `strict: true`.
- Validação obrigatória com Zod nas fronteiras (formulários e Server Actions).
- Separação estrita entre lógica pura de negócio (ex.: motor do simulador em `src/domain/`) e camada de UI/persistência.
- **Padrões proibidos:** uso de `any`, `@ts-ignore`, mutação direta de estado e lógica de agendamento dentro de componentes React.

## Design Tokens (Minimalista Escuro — Lofi Lean)
- **Cores Base:**
  - `--bg-canvas`: `#171513` (Umber Ink — fundo principal)
  - `--bg-surface`: `#211E1B` (Slate Paper — colunas, painéis e gavetas)
  - `--border-subtle`: `#2E2A26` (Warm Ash — divisores finos e bordas estruturais)
  - `--text-primary`: `#E6DFD3` (Linen — texto principal)
  - `--text-secondary`: `#9A9287` (Dust — metadados e texto secundário)
- **Sinais de Prioridade (baixa saturação):**
  - `--prio-urgent`: `#B85D52` (Ferrugem — Urgente)
  - `--prio-important`: `#C89B54` (Ocre — Importante)
  - `--prio-when-possible`: `#6E8C84` (Sálvia — Fazer quando der)
  - `--prio-zero`: `#66605A` (Pedra — Zero)
- **Tipografia:**
  - Títulos e cabeçalhos de dia: `Newsreader` (serifa editorial)
  - Interface, corpo e horários: `IBM Plex Sans` (com `tabular-nums` para horários e durações)
- **Espaçamento e Geometria:**
  - Escala base de `4px` (`gap-2`, `p-4`, `p-6`)
  - Bordas discretas: `rounded-lg` (`8px`) em superfícies arrastáveis e blocos de agenda; `rounded-md` (`6px`) em botões e inputs
  - Sem sombras pesadas; hierarquia guiada por contraste de superfície e divisores finos
- **Movimento:**
  - Transições sutis (`150ms ease-out`) apenas em resposta a ações do usuário, respeitando `prefers-reduced-motion`.

## Visual Conventions
- Conteúdo alinhado à esquerda; **sem ALL-CAPS** em labels (usar *sentence case*).
- Evitar "sopa de cards": usar listas com divisores finos e reservar superfícies destacadas para itens arrastáveis e blocos de horário.
- Microcopy em voz ativa e direta (ex.: *"Salvar semana"*, *"Adicionar tarefa"*); estados vazios devem convidar à ação.

## Accessibility Standards
- HTML semântico e contraste mínimo WCAG AA.
- Mobile-first (navegação confortável com uma mão no celular) com adaptação fluida para desktop.
- Indicadores de foco visíveis (`focus-visible`) e suporte completo a teclado no drag-and-drop (`@dnd-kit`).

## Verification Commands
- `npm run typecheck` — Verificação de tipos TypeScript
- `npm run lint` — ESLint
- `npm run test` — Testes unitários e de componentes (Vitest)
- `npm run build` — Build de produção Next.js