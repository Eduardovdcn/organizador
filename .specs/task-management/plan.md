# Technical Implementation Plan: Task Management (`task-management`)

> **Referências canônicas:** `CONSTITUTION.md`, `system-architecture.md` e `.specs/task-management/spec.md`.

## Impacted Files Matrix

| Ação | Arquivo | Responsabilidade |
| :--- | :--- | :--- |
| **Criar** | `supabase/migrations/0001_create_tasks.sql` | Tabela `tasks`, enums (`task_category`, `priority_level`, `task_status`), índices e políticas RLS por `user_id`. |
| **Criar** | `src/domain/task.ts` | Tipos de domínio (`Task`, `TaskCategory`, `PriorityLevel`, `TaskStatus`) e helpers puros de ordenação/filtragem. |
| **Criar** | `src/lib/validation/task-schema.ts` | Schemas Zod com validação condicional por categoria (`superRefine`) para criação e edição. |
| **Criar** | `src/lib/supabase/server.ts` | Cliente Supabase server-side (`@supabase/ssr`) com leitura de cookies HTTP-only. |
| **Criar** | `src/lib/supabase/browser.ts` | Cliente Supabase client-side para sessões no navegador. |
| **Criar** | `src/lib/action-result.ts` | Tipo e helpers do envelope padrão `{ ok: true, data } \| { ok: false, error }`. |
| **Criar** | `src/features/task-management/actions.ts` | Server Actions (`listTasks`, `createTask`, `updateTask`, `toggleTaskStatus`, `deleteTask`). |
| **Criar** | `src/features/task-management/components/TaskListView.tsx` | Container client da visão `Listas` (estado de abas, filtros, busca, gaveta e otimismo). |
| **Criar** | `src/features/task-management/components/TaskRow.tsx` | Item individual da lista com checkbox, metadados em `tabular-nums`, badge de prioridade e indicador *"Sem duração"*. |
| **Criar** | `src/features/task-management/components/TaskFiltersBar.tsx` | Abas das 4 categorias, busca por título, filtro por prioridade/rótulo e botão recolhível no mobile. |
| **Criar** | `src/features/task-management/components/TaskDrawer.tsx` | Gaveta lateral (desktop) / *bottom sheet* (mobile) com formulário dinâmico por categoria e confirmação de exclusão. |
| **Criar** | `src/components/ui/AppShell.tsx` | Layout responsivo com barra lateral estreita (desktop) e barra inferior fixa (mobile). |
| **Criar** | `src/app/(app)/lists/page.tsx` | Server Component que carrega as tarefas iniciais do usuário autenticado e renderiza `TaskListView`. |
| **Criar** | `src/features/task-management/__tests__/task-schema.test.ts` | Testes unitários de validação Zod e regras por categoria (Vitest). |
| **Criar** | `src/features/task-management/__tests__/task-list-view.test.tsx` | Testes de componente para filtros, estados vazios, conclusão e abertura de gaveta (Vitest + Testing Library). |
| **Atualizar** | `system-architecture.md` | Promover os campos específicos por categoria aprovados na spec (`recurrenceDays`, `startTime`, `endTime`, `scheduledDate`, `dueDate`) para a entidade global `Task`. |

## Component Architecture

```text
src/app/(app)/lists/page.tsx (Server Component — busca inicial via Supabase)
 └── AppShell (Layout global: sidebar desktop / bottom nav mobile)
      └── TaskListView (Client Component — estado de filtros, lista otimista e gaveta)
           ├── TaskFiltersBar (Abas de categoria, busca, prioridade, rótulo)
           ├── TaskRow[] (Itens `todo` da categoria ativa)
           ├── Seção recolhível "Concluídas" -> TaskRow[] (Itens `done`)
           └── TaskDrawer (Criação/edição com campos condicionais + confirmação de exclusão)
```

- **Fronteira Server / Client:** `page.tsx` e `actions.ts` rodam exclusivamente no servidor com `@supabase/ssr`. Apenas interações de filtro, busca, abertura da gaveta e toggle otimista ficam no cliente.
- **Estado:** `useOptimistic` / estado local em `TaskListView` para resposta imediata ao concluir/reabrir ou editar, sincronizado com `revalidatePath('/lists')` após cada Server Action.

## Data Flow

1. **Leitura inicial (`listTasks`):** `page.tsx` obtém a sessão via `supabase.auth.getUser()`. Se não autenticado, redireciona para `/login`. Caso autenticado, consulta `tasks` filtrando implicitamente por RLS (`auth.uid() = user_id`), ordenadas por `order_index ASC, created_at DESC`.
2. **Criação (`createTask`):** `TaskDrawer` submete payload → Server Action valida com `taskInputSchema` (Zod) → verifica `auth.getUser()` → insere em `tasks` com `user_id = user.id` → chama `revalidatePath('/lists')` → retorna `{ ok: true, data: task }`.
3. **Edição (`updateTask`):** Valida `id` e payload com Zod → executa `update` filtrando por `.eq('id', id).eq('user_id', user.id)` → retorna `{ ok: true, data: task }`.
4. **Conclusão (`toggleTaskStatus`):** Busca status atual do item do usuário → alterna `todo` ↔ `done` → atualiza no Supabase → revalida rota.
5. **Exclusão (`deleteTask`):** Confirmação explícita na UI → Server Action executa `delete` com `.eq('id', id).eq('user_id', user.id)` → retorna `{ ok: true, data: { id } }`.

## Edge Cases
- **Validação cruzada de horários:** `endTime <= startTime` em `fixed` ou `appointment` é rejeitado pelo Zod antes de tocar o banco, retornando erro inline no campo `endTime`.
- **Troca de categoria durante edição:** Ao mudar a categoria na gaveta, campos temporais incompatíveis da categoria anterior são limpos no payload enviado para evitar dados órfãos no banco.
- **Falha de rede ou erro no Supabase:** A Server Action captura exceções e retorna `{ ok: false, error: { code, message } }`. A gaveta mantém os dados preenchidos pelo usuário e exibe alerta discreto no topo; toggles otimistas sofrem *rollback* automático.
- **Isolamento de dados (Defesa em profundidade):** Além do RLS no PostgreSQL (`auth.uid() = user_id`), todas as Server Actions filtram explicitamente por `user_id` e validam existência de sessão antes de qualquer query.
- **Sessão expirada:** Server Actions retornam `{ ok: false, error: { code: 'UNAUTHORIZED', message: 'Sessão expirada.' } }` e o cliente redireciona para `/login`.

## Dependencies
- **Pacotes necessários:** `@supabase/supabase-js`, `@supabase/ssr`, `zod`, `lucide-react`, `vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`.
- **Banco de dados:** Execução da migration `0001_create_tasks.sql` no projeto Supabase (criação da tabela `tasks` + ativação de `ALTER TABLE tasks ENABLE ROW LEVEL SECURITY`).
- **Variáveis de ambiente:** `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY`.

## Verification Strategy
- **Unitário (Zod & domínio):** `npm run test` cobrindo validação condicional por categoria, duração opcional, múltiplos de 5 e rejeição de horários inválidos.
- **Componentes (UI):** `npm run test` (Testing Library) cobrindo renderização dos estados default/empty, filtros, indicador *"Sem duração"*, conclusão e confirmação de exclusão.
- **Tipos, Lint e Build:** `npm run typecheck`, `npm run lint` e `npm run build`.
- **RLS / Isolamento:** Teste de política SQL ou verificação manual com dois usuários distintos no Supabase.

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
| **AC-08** | Políticas RLS em `0001_create_tasks.sql` + verificação de `auth.getUser()` e filtro `.eq('user_id', user.id)` em todas as Server Actions. |