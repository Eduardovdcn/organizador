# Implementation Tasks: Task Management (`task-management`)

> **Referências canônicas:** `CONSTITUTION.md`, `system-architecture.md`, `.specs/task-management/spec.md` e `.specs/task-management/plan.md`.

- [x] Task 1: Atualizar `system-architecture.md` promovendo os campos específicos por categoria (`recurrenceDays`, `startTime`, `endTime`, `scheduledDate`, `dueDate`) na entidade global `Task`.
  - **Target Scope:** `system-architecture.md`
  - **Spec Reference:** AC-02, AC-03
  - **Verification:** Revisão estrutural garantindo alinhamento com `spec.md` sem duplicação.
  - Status / Result: Passed — adicionados os cinco campos condicionais à entidade `Task`; revisados contra `spec.md`, sem duplicação. AC-02 e AC-03 apoiados pelo contrato de domínio atualizado.

- [ ] Task 2: Criar migration SQL da tabela `tasks` com enums (`task_category`, `priority_level`, `task_status`), índices e políticas RLS por `user_id`.
  - **Target Scope:** `supabase/migrations/0001_create_tasks.sql`
  - **Spec Reference:** AC-01, AC-03, AC-08
  - **Verification:** Validação da sintaxe SQL e conferência de políticas `SELECT/INSERT/UPDATE/DELETE` com `auth.uid() = user_id`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 3: Implementar tipos de domínio (`Task`, enums), helpers puros de filtragem/ordenação e o envelope padrão de resposta de Server Actions.
  - **Target Scope:** `src/domain/task.ts`, `src/lib/action-result.ts`
  - **Spec Reference:** AC-01, AC-07
  - **Verification:** `npm run typecheck` e `npm run lint`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 4: Implementar schemas Zod com validação condicional por categoria (`superRefine`) e testes unitários cobrindo duração opcional, múltiplos de 5 e validação de horários.
  - **Target Scope:** `src/lib/validation/task-schema.ts`, `src/features/task-management/__tests__/task-schema.test.ts`
  - **Spec Reference:** AC-01, AC-02, AC-03
  - **Verification:** `npm run test` e `npm run typecheck`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 5: Configurar clientes Supabase (server/browser com `@supabase/ssr`) e implementar as Server Actions (`listTasks`, `createTask`, `updateTask`, `toggleTaskStatus`, `deleteTask`) com verificação de sessão e isolamento por `user_id`.
  - **Target Scope:** `src/lib/supabase/server.ts`, `src/lib/supabase/browser.ts`, `src/features/task-management/actions.ts`
  - **Spec Reference:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-08
  - **Verification:** `npm run typecheck` e `npm run lint`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 6: Criar `AppShell` responsivo (sidebar estreita no desktop, barra inferior fixa no mobile) aplicando os tokens do tema escuro Lofi Lean definidos em `CONSTITUTION.md`.
  - **Target Scope:** `src/components/ui/AppShell.tsx`
  - **Spec Reference:** Visual Specification, Responsive Behavior (`CONSTITUTION.md`)
  - **Verification:** `npm run typecheck` e `npm run lint`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 7: Criar componentes `TaskRow` (checkbox, badge de prioridade, metadados em `tabular-nums`, indicador *"Sem duração"*) e `TaskFiltersBar` (abas das 4 categorias, busca, filtros e botão recolhível no mobile).
  - **Target Scope:** `src/features/task-management/components/TaskRow.tsx`, `src/features/task-management/components/TaskFiltersBar.tsx`
  - **Spec Reference:** AC-01, AC-05, AC-07, UI States, Responsive Behavior
  - **Verification:** `npm run typecheck` e `npm run lint`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 8: Criar `TaskDrawer` (painel lateral no desktop / *bottom sheet* no mobile) com campos condicionais por categoria, erros inline, modo edição e confirmação de exclusão.
  - **Target Scope:** `src/features/task-management/components/TaskDrawer.tsx`
  - **Spec Reference:** AC-01, AC-02, AC-03, AC-04, AC-06, UI States
  - **Verification:** `npm run typecheck` e `npm run lint`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 9: Criar `TaskListView` (estado de filtros, atualizações otimistas, seção recolhível *"Concluídas"*, estados vazios) e a página `src/app/(app)/lists/page.tsx` carregando os dados iniciais no servidor.
  - **Target Scope:** `src/features/task-management/components/TaskListView.tsx`, `src/app/(app)/lists/page.tsx`
  - **Spec Reference:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08
  - **Verification:** `npm run typecheck`, `npm run lint` e `npm run build`.
  - Status / Result: Pending — not yet executed.

- [ ] Task 10: Escrever testes de componente para `TaskListView` (filtros, estados vazios, indicador *"Sem duração"*, conclusão e exclusão) e executar a suíte