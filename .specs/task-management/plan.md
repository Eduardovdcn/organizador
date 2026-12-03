# Technical Implementation Plan: Task Management (`task-management`)

> **Referências canônicas:** `CONSTITUTION.md`, `system-architecture.md` e `.specs/task-management/spec.md`.

## Impacted Files Matrix

| Ação | Arquivo | Responsabilidade |
| :--- | :--- | :--- |
| **Criar** | `supabase/migrations/0001_create_tasks.sql` | Tabela `tasks`, enums (`task_category`, `priority_level`, `task_status`), índices e políticas RLS por `user_id`. |
| **Criar** | `supabase/migrations/0002_create_task_subtasks.sql` | Tabela `task_subtasks`, limite de 20 itens por tarefa, índice, trigger de limite e políticas RLS herdadas da tarefa-pai. |
| **Criar** | `src/domain/task.ts` | Tipos de domínio (`Task`, `TaskSubtask`, enums) e helpers puros de ordenação, filtragem e cálculo de progresso. |
| **Criar** | `src/lib/validation/task-schema.ts` | Schemas Zod com validação condicional por categoria (`superRefine`) para criação e edição. |
| **Criar** | `src/lib/supabase/server.ts` | Cliente Supabase server-side (`@supabase/ssr`) com leitura de cookies HTTP-only. |
| **Criar** | `src/lib/supabase/browser.ts` | Cliente Supabase client-side para sessões no navegador. |
| **Criar** | `src/lib/action-result.ts` | Tipo e helpers do envelope padrão `{ ok: true, data } \| { ok: false, error }`. |
| **Criar** | `src/features/task-management/actions.ts` | Server Actions para tarefas e subtarefas (`listTasks`, CRUD de tarefas/subtarefas e `toggleTaskStatus`). |
| **Criar** | `src/features/task-management/components/TaskListView.tsx` | Container client da visão `Listas` (estado de abas, filtros, busca, gaveta e otimismo). |
| **Criar** | `src/features/task-management/components/TaskRow.tsx` | Item individual da lista com checkbox, metadados em `tabular-nums`, badge de prioridade, indicador *"Sem duração"* e progresso de subtarefas. |
| **Criar** | `src/features/task-management/components/TaskFiltersBar.tsx` | Abas das 4 categorias, busca por título, filtro por prioridade/rótulo e botão recolhível no mobile. |
| **Criar** | `src/features/task-management/components/TaskDrawer.tsx` | Gaveta lateral / *bottom sheet* com formulário por categoria, checklist de subtarefas, progresso e confirmação de conclusão/exclusão. |
| **Criar** | `src/components/ui/AppShell.tsx` | Layout responsivo com barra lateral estreita (desktop) e barra inferior fixa (mobile). |
| **Criar** | `src/app/(app)/lists/page.tsx` | Server Component que carrega as tarefas iniciais do usuário autenticado e renderiza `TaskListView`. |
| **Criar** | `src/features/task-management/__tests__/task-schema.test.ts` | Testes unitários de validação Zod e regras por categoria (Vitest). |
| **Criar** | `src/features/task-management/__tests__/task-domain.test.ts` | Testes unitários de filtragem, ordenação e cálculo do progresso de subtarefas (Vitest). |
| **Criar** | `src/features/task-management/__tests__/action-result.test.ts` | Testes unitários do envelope de sucesso/erro das Server Actions. |
| **Criar** | `src/features/task-management/__tests__/actions.test.ts` | Testes dos contratos das Server Actions, validação, sessão e isolamento por usuário, incluindo subtarefas. |
| **Criar** | `src/features/task-management/__tests__/task-list-view.test.tsx` | Testes de componente para filtros, estados vazios, conclusão, progresso de checklist e abertura de gaveta. |
| **Criar** | `src/features/task-management/__tests__/task-drawer.test.tsx` | Testes de fluxo da gaveta para validação, CRUD de subtarefas e confirmação de conclusão/exclusão. |
| **Criar** | `src/components/ui/__tests__/app-shell.test.tsx` | Testes de acessibilidade dos landmarks e links de navegação do shell. |
| **Atualizar** | `system-architecture.md` | Promover os campos específicos por categoria aprovados na spec (`recurrenceDays`, `startTime`, `endTime`, `scheduledDate`, `dueDate`) para a entidade global `Task`. |

## Component Architecture

```text
src/app/(app)/lists/page.tsx (Server Component — busca inicial via Supabase)
 └── AppShell (Layout global: sidebar desktop / bottom nav mobile)
      └── TaskListView (Client Component — estado de filtros, lista otimista e gaveta)
           ├── TaskFiltersBar (Abas de categoria, busca, prioridade, rótulo)
           ├── TaskRow[] (Itens `todo` da categoria ativa, com progresso de checklist)
           ├── Seção recolhível "Concluídas" -> TaskRow[] (Itens `done`)
           └── TaskDrawer (Criação/edição com campos condicionais, checklist + confirmação de conclusão/exclusão)
```

- **Fronteira Server / Client:** `page.tsx` e `actions.ts` rodam exclusivamente no servidor com `@supabase/ssr`. Apenas interações de filtro, busca, abertura da gaveta e toggle otimista ficam no cliente.
- **Estado:** `useOptimistic` / estado local em `TaskListView` para resposta imediata ao concluir/reabrir ou editar, sincronizado com `revalidatePath('/lists')` após cada Server Action.

## Data Flow

1. **Leitura inicial (`listTasks`):** `page.tsx` obtém a sessão via `supabase.auth.getUser()`. Se não autenticado, redireciona para `/login`. Caso autenticado, consulta `tasks` com a relação `task_subtasks`, ambas filtradas por RLS, ordenadas por `order_index ASC, created_at DESC`.
2. **Criação (`createTask`):** `TaskDrawer` submete payload e até 20 subtarefas em rascunho → Server Action valida com Zod e verifica `auth.getUser()` → persiste tarefa e itens em uma única transação → chama `revalidatePath('/lists')` → retorna `{ ok: true, data: task }`.
3. **Edição (`updateTask`):** Valida `id` e payload com Zod → executa `update` filtrando por `.eq('id', id).eq('user_id', user.id)` → retorna `{ ok: true, data: task }`.
4. **Conclusão (`toggleTaskStatus`):** Busca status atual do item do usuário → alterna `todo` ↔ `done` → atualiza no Supabase → revalida rota.
5. **Exclusão (`deleteTask`):** Confirmação explícita na UI → Server Action executa `delete` com `.eq('id', id).eq('user_id', user.id)` → retorna `{ ok: true, data: { id } }`.
6. **Checklist:** A gaveta mantém localmente os itens rascunho até a criação transacional da tarefa; em tarefas existentes chama as Server Actions de criar/atualizar/excluir subtarefa. Cada operação valida a sessão e a propriedade da tarefa-pai. O progresso é recalculado a partir dos itens. Ao concluir o último item (ou salvar um rascunho já completo), a UI oferece *"Concluir tarefa?"* e só chama `toggleTaskStatus` após confirmação explícita.

## Edge Cases
- **Validação cruzada de horários:** `endTime <= startTime` em `fixed` ou `appointment` é rejeitado pelo Zod antes de tocar o banco, retornando erro inline no campo `endTime`.
- **Troca de categoria durante edição:** Ao mudar a categoria na gaveta, campos temporais incompatíveis da categoria anterior são limpos no payload enviado para evitar dados órfãos no banco.
- **Limite de subtarefas:** Zod/Server Action rejeitam a 21ª inclusão; um trigger serializa inclusões/trocas concorrentes de tarefa-pai e aplica o limite também no banco.
- **Conclusão sem surpresa:** Alterar subtarefas nunca muda automaticamente `tasks.status`; somente a ação explícita de confirmação pode concluir a tarefa.
- **Falha de rede ou erro no Supabase:** A Server Action captura exceções e retorna `{ ok: false, error: { code, message } }`. A gaveta mantém os dados preenchidos pelo usuário e exibe alerta discreto no topo; toggles otimistas sofrem *rollback* automático.
- **Isolamento de dados (Defesa em profundidade):** Além do RLS no PostgreSQL, as políticas de `task_subtasks` verificam a propriedade da tarefa-pai; todas as Server Actions validam a sessão e limitam as operações à tarefa do usuário.
- **Sessão expirada:** Server Actions retornam `{ ok: false, error: { code: 'UNAUTHORIZED', message: 'Sessão expirada.' } }` e o cliente redireciona para `/login`.

## Dependencies
- **Pacotes necessários:** `@supabase/supabase-js`, `@supabase/ssr`, `zod`, `lucide-react`, `vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`.
- **Banco de dados:** Execução das migrations `0001_create_tasks.sql` e `0002_create_task_subtasks.sql` no projeto Supabase; ambas ativam RLS nas tabelas criadas.
- **Variáveis de ambiente:** `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

## Verification Strategy
- **Unitário (Zod & domínio):** `npm run test` cobrindo validação condicional por categoria, duração opcional, múltiplos de 5, horários inválidos e cálculo do progresso.
- **Componentes (UI):** `npm run test` (Testing Library) cobrindo estados default/empty, filtros, indicadores *"Sem duração"* e `2/5`, confirmação explícita ao concluir o checklist e exclusão.
- **Tipos, Lint e Build:** `npm run typecheck`, `npm run lint` e `npm run build`.
- **RLS / Isolamento:** Validar estaticamente as políticas das duas tabelas com `auth.uid()` e propriedade da tarefa-pai. Esta verificação não afirma que o comportamento de RLS foi exercitado em runtime.

## Specification References

| Critério | Decisão Técnica Correspondente |
| :--- | :--- |
| **AC-01** | `durationMinutes` opcional no Zod e nullable no PostgreSQL; `TaskRow` renderiza indicador *"Sem duração"* quando `null`. |
| **AC-02** | `superRefine` em `src/lib/validation/task-schema.ts` + mapeamento de erros por campo em `TaskDrawer`. |
| **AC-03** | Tabela `tasks` com colunas específicas por categoria + Server Action `createTask` + abas em `TaskFiltersBar`. |
| **AC-04** | Reuso de `TaskDrawer` em modo edição + Server Action `updateTask` com `revalidatePath`. |
| **AC-05** | `TaskRow` com checkbox + `toggleTaskStatus` + separação de listas `todo` / seção recolhível *"Concluídas"* em `TaskListView`. |
| **AC-06** | Estado de confirmação inline em `TaskDrawer` + Server Action `deleteTask`. |
| **AC-07** | Estado de filtros (aba, prioridade, rótulo, busca) em `TaskListView` + helper puro em `src/domain/task.ts` + estado vazio com *"Limpar filtros"*. |
| **AC-08** | Políticas RLS em `0001_create_tasks.sql` e `0002_create_task_subtasks.sql` + verificação de sessão e propriedade da tarefa-pai nas Server Actions. |
| **AC-09** | `task_subtasks` em `0002_create_task_subtasks.sql` + ações de checklist + helper puro para exibir concluídas/total na linha e na gaveta. |
| **AC-10** | A conclusão da última subtarefa oferece ação explícita; `toggleTaskStatus` só é chamado após confirmação do usuário. |