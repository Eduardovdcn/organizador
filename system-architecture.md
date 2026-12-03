# system-architecture.md

## Product Context
- **Problema:** Organizar a rotina pessoal equilibrando obrigações fixas, compromissos pontuais e tarefas com ou sem prazo, de forma simples no desktop e no celular.
- **Usuários:** Multi-usuário — cada pessoa cria sua conta e gerencia sua própria rotina e agenda.
- **Objetivo:** Centralizar 4 categorias de itens, priorizar visualmente via quadro drag-and-drop e simular/salvar agendas semanais respeitando a disponibilidade de cada dia.
- **Fronteiras atuais:** Organização individual por conta; colaboração em tempo real e integração com calendários externos estão fora do escopo inicial.

## Domain Models (Compartilhado)

### TaskCategory (Enum)
- `fixed` — Coisas fixas (rotina recorrente)
- `appointment` — Compromissos (data e horário específicos)
- `deadline` — Tarefas com prazo
- `indefinite` — Tarefas em tempo indeterminado

### PriorityLevel (Enum)
- `urgent` — Urgente (prioridade máxima)
- `important` — Importante
- `when_possible` — Fazer quando der
- `zero` — Zero (sem prioridade; alocada na simulação apenas se não houver mais nada para encaixar)

### Task (Entidade Base)
- `id`: `string`
- `userId`: `string`
- `title`: `string`
- `description?`: `string`
- `category`: `TaskCategory`
- `priority`: `PriorityLevel`
- `label?`: `string` *(rótulo livre definido pelo usuário)*
- `durationMinutes?`: `number` *(opcional ao criar/listar; obrigatório apenas para alocação na agenda semanal)*
- `status`: `'todo' | 'done'`
- `orderIndex`: `number`
- `recurrenceDays?`: `number[]` *(dias da semana `0`–`6`; obrigatório para `fixed`)*
- `startTime?`: `string` *(horário `HH:mm`; obrigatório para `fixed` e `appointment`)*
- `endTime?`: `string` *(horário `HH:mm`; obrigatório para `fixed` e opcional para `appointment`)*
- `scheduledDate?`: `string` *(data `YYYY-MM-DD`; obrigatório para `appointment`)*
- `dueDate?`: `string` *(data `YYYY-MM-DD`; obrigatório para `deadline`)*
- *A validação dos campos temporais condicionais por categoria é definida em `.specs/task-management/spec.md`.*

### DayAvailability
- Configuração independente por dia da semana (0–6), definindo janelas de horários livres disponíveis para simulação.

### WeeklySchedule
- Agenda semanal gerada pelo simulador, persistida por usuário e editável manualmente após gerada.

## API Contracts
- Mutações via **Next.js Server Actions** validadas com Zod.
- Envelope padrão de resposta:
  - Sucesso: `{ ok: true, data: T }`
  - Erro: `{ ok: false, error: { code: string, message: string } }`

## UI Architecture
- **Navegação principal:** 3 visões (`Listas`, `Quadro`, `Semana`) + configuração de disponibilidade por dia.
  - *Mobile:* barra de navegação inferior fixa.
  - *Desktop:* barra lateral estreita fixa à esquerda.
- **Estado:** Dados iniciais carregados via Server Components; atualizações otimistas no cliente para interações de drag-and-drop e ajustes na simulação.

## System Architecture
- **Autenticação e Isolamento:** Supabase Auth com cookies HTTP-only (`@supabase/ssr`) e isolamento estrito por usuário via **RLS (Row Level Security)** no PostgreSQL.
- **Fronteira do Simulador:** O algoritmo de geração da semana vive em `src/domain/` como função pura, 100% testável via Vitest sem dependência de banco ou interface.