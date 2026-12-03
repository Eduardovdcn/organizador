# Implementation Tasks: Task Management (`task-management`)

> **Referências canônicas:** `CONSTITUTION.md` (incluindo *Testing & TDD Standards*), `system-architecture.md`, `.specs/task-management/spec.md` e `.specs/task-management/plan.md`.

## Fase 0 / Contratos e Infraestrutura de Dados

- [x] Task 1: Atualizar `system-architecture.md` promovendo os campos específicos por categoria (`recurrenceDays`, `startTime`, `endTime`, `scheduledDate`, `dueDate`) na entidade global `Task`.
  - **Target Scope:** `system-architecture.md`
  - **Spec Reference:** AC-02, AC-03
  - **Verification:** Revisão estrutural garantindo alinhamento com `spec.md` sem duplicação de contratos.
  - Status / Result: Passed — campos adicionados e revisados contra `spec.md`, sem duplicação. AC-02 e AC-03 apoiados pelo contrato de domínio atualizado.

- [x] Task 2: Criar migration SQL da tabela `tasks` com enums (`task_category`, `priority_level`, `task_status`), índices e políticas RLS por `user_id` (validação estática, sem pgTAP local).
  - **Target Scope:** `supabase/migrations/0001_create_tasks.sql`
  - **Spec Reference:** AC-01, AC-03, AC-08
  - **Verification:** Parser PostgreSQL para sintaxe DDL, revisão das constraints (`check` de horários/duração) e políticas `SELECT`, `INSERT`, `UPDATE` e `DELETE` com `auth.uid() = user_id`.
  - Status / Result: Passed — `pglast` validou as 13 instruções SQL; revisadas constraints por categoria e políticas RLS das quatro operações, limitadas a `auth.uid() = user_id`. AC-01, AC-03 e AC-08 apoiados; verificação estrutural, sem teste de runtime do RLS.

- [x] Task 3: Atualizar a spec, arquitetura e plano para incluir checklists de até 20 subtarefas, progresso `concluídas/total` e conclusão explícita sem status `in_progress`.
  - **Target Scope:** `.specs/task-management/spec.md`, `system-architecture.md`, `.specs/task-management/plan.md`, `.specs/task-management/tasks.md`
  - **Spec Reference:** AC-08, AC-09, AC-10
  - **Verification:** Revisão cruzada confirmando limite de 20, indicador na lista e gaveta, status `todo | done` independente e confirmação antes de concluir.
  - Status / Result: Passed — contratos e fluxos atualizados de forma consistente: até 20 itens, rascunho inicial salvo atomicamente, progresso na lista/gaveta e confirmação explícita sem novo status; migration e implementação permanecem em tasks seguintes.

- [ ] Task 4: Criar migration `0002_create_task_subtasks.sql` com tabela de subtarefas, limite de 20 por tarefa, índice, trigger concorrente para inclusão/troca de tarefa-pai e políticas RLS herdadas da propriedade da tarefa-pai.
  - **Target Scope:** `supabase/migrations/0002_create_task_subtasks.sql`
  - **Spec Reference:** AC-08, AC-09
  - **Verification:** Parser PostgreSQL para sintaxe DDL/trigger; revisão de cascade, limite 20 e políticas `SELECT`, `INSERT`, `UPDATE` e `DELETE` vinculadas a tarefa de `auth.uid()`.
  - Status / Result: Pending — not yet executed.

## Ciclo 1 — Domínio, Progresso e Validação (TDD)

- [ ] Task 5 [RED]: Escrever testes unitários para validação condicional (Zod), helpers de filtragem/ordenação, cálculo do progresso de subtarefas e envelope de ações.
  - **Target Scope:** `src/features/task-management/__tests__/task-schema.test.ts`, `src/features/task-management/__tests__/task-domain.test.ts`, `src/features/task-management/__tests__/action-result.test.ts`
  - **Spec Reference:** AC-01, AC-02, AC-03, AC-07, AC-09
  - **Verification:** Executar `npm run test` antes da implementação e confirmar falha das regras/API esperadas, não de dependências ou configuração. Cobrir `durationMinutes` opcional, múltiplos de 5, `endTime <= startTime`, campos obrigatórios por categoria, filtros e progresso vazio/parcial/completo.
  - Status / Result: Pending — not yet executed.

- [ ] Task 6 [GREEN]: Implementar tipos `Task`/`TaskSubtask`, helpers puros de filtragem e cálculo do progresso, envelope padrão e schemas Zod (`superRefine`) até passar nos testes da Task 5.
  - **Target Scope:** `src/domain/task.ts`, `src/lib/action-result.ts`, `src/lib/validation/task-schema.ts`
  - **Spec Reference:** AC-01, AC-02, AC-03, AC-07, AC-09
  - **Verification:** `npm run test`, `npm run typecheck` e `npm run lint`; revisar no conjunto de mudanças que os testes RED e suas expectativas foram preservados.
  - Status / Result: Pending — not yet executed.

## Ciclo 2 — Server Actions e Isolamento por Usuário (TDD)

- [ ] Task 7 [RED]: Escrever testes para as Server Actions de tarefas e subtarefas cobrindo sucesso, validação, sessão ausente, limite 20 e isolamento pela tarefa-pai.
  - **Target Scope:** `src/features/task-management/__tests__/actions.test.ts`
  - **Spec Reference:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09
  - **Verification:** Executar `npm run test` comprovando falhas funcionais esperadas; cobrir a criação atômica de tarefa com checklist inicial e rejeição da 21ª subtarefa.
  - Status / Result: Pending — not yet executed.

- [ ] Task 8 [GREEN]: Configurar clientes Supabase (`@supabase/ssr`) e implementar as Server Actions de tarefas e subtarefas até passar nos testes da Task 7.
  - **Target Scope:** `src/lib/supabase/server.ts`, `src/lib/supabase/browser.ts`, `src/features/task-management/actions.ts`
  - **Spec Reference:** AC-01, AC-03, AC-04, AC-05, AC-06, AC-08, AC-09
  - **Verification:** `npm run test`, `npm run typecheck` e `npm run lint`; revisar no conjunto de mudanças que os testes RED e suas expectativas foram preservados e criação com checklist usa uma única transação.
  - Status / Result: Pending — not yet executed.

## Ciclo 3 — Navegação Global `AppShell` (TDD)

- [ ] Task 9 [RED]: Escrever testes de componente para `AppShell` cobrindo renderização dos links principais (`Listas`, `Quadro`, `Semana`), indicação de rota ativa (`aria-current`) e estrutura acessível de navegação.
  - **Target Scope:** `src/components/ui/__tests__/app-shell.test.tsx`
  - **Spec Reference:** Visual Specification, Responsive Behavior (`CONSTITUTION.md` — Accessibility Standards)
  - **Verification:** Executar `npm run test` comprovando que os testes de `AppShell` **falham** antes da implementação.
  - Status / Result: Pending — not yet executed.

- [ ] Task 10 [GREEN]: Implementar `AppShell` responsivo (sidebar estreita no desktop, barra inferior fixa no mobile) aplicando os tokens visuais do tema escuro Lofi Lean definidos em `CONSTITUTION.md`.
  - **Target Scope:** `src/components/ui/AppShell.tsx`
  - **Spec Reference:** Visual Specification, Responsive Behavior (`CONSTITUTION.md`)
  - **Verification:** `npm run test`, `npm run typecheck` e `npm run lint`; revisar que os testes RED da Task 9 e suas expectativas foram preservados.
  - Status / Result: Pending — not yet executed.

## Ciclo 4 — Interface e Fluxos de `TaskListView` (TDD)

- [ ] Task 11 [RED]: Escrever testes de fluxo de usuário (caixa-preta via Testing Library + `userEvent`) para listagem, indicador *"Sem duração"*, filtros/busca, estados vazios, conclusão/reabertura e progresso `concluídas/total`.
  - **Target Scope:** `src/features/task-management/__tests__/task-list-view.test.tsx`
  - **Spec Reference:** AC-01, AC-05, AC-07, AC-09
  - **Verification:** Executar `npm run test` antes dos componentes e confirmar falha funcional esperada, não falha de setup.
  - Status / Result: Pending — not yet executed.

- [ ] Task 12 [GREEN]: Implementar `TaskRow`, `TaskFiltersBar` e a estrutura de listagem/filtros/conclusão de `TaskListView` até passar nos testes da Task 11.
  - **Target Scope:** `src/features/task-management/components/TaskRow.tsx`, `src/features/task-management/components/TaskFiltersBar.tsx`, `src/features/task-management/components/TaskListView.tsx`
  - **Spec Reference:** AC-01, AC-05, AC-07, AC-09, UI States, Responsive Behavior
  - **Verification:** `npm run test`, `npm run typecheck` e `npm run lint`; revisar que os testes RED da Task 11 e suas expectativas foram preservados.
  - Status / Result: Pending — not yet executed.

- [ ] Task 13 [RED]: Escrever testes de fluxo para criação com checklist em rascunho, edição, validação inline, limite 20, progresso, exclusão e confirmação explícita de conclusão na gaveta.
  - **Target Scope:** `src/features/task-management/__tests__/task-drawer.test.tsx`
  - **Spec Reference:** AC-01, AC-02, AC-03, AC-04, AC-06, AC-09, AC-10
  - **Verification:** Executar `npm run test` antes da implementação da gaveta e confirmar falhas funcionais esperadas, não falhas de setup.
  - Status / Result: Pending — not yet executed.

- [ ] Task 14 [GREEN]: Implementar `TaskDrawer` (rascunho de checklist na criação, edição, campos condicionais, checklist e confirmação de conclusão/exclusão) e a página `src/app/(app)/lists/page.tsx`, fazendo passar os testes e verificando o build completo.
  - **Target Scope:** `src/features/task-management/components/TaskDrawer.tsx`, `src/features/task-management/components/TaskListView.tsx`, `src/app/(app)/lists/page.tsx`
  - **Spec Reference:** AC-01, AC-02, AC-03, AC-04, AC-06, AC-08, AC-09, AC-10
  - **Verification:** `npm run test`, `npm run typecheck`, `npm run lint` e `npm run build`; revisar que os testes RED anteriores e suas expectativas foram preservados.
  - Status / Result: Pending — not yet executed.