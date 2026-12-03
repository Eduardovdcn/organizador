# Feature Specification: Task Management (`task-management`)

> **Referências canônicas:** `CONSTITUTION.md` (tokens visuais, acessibilidade e padrões) e `system-architecture.md` (entidades `Task`, `TaskSubtask`, `TaskCategory`, `PriorityLevel` e envelope de resposta).

## Context & Goal
Permitir que cada usuário autenticado cadastre, visualize, filtre, edite, conclua e exclua os itens da sua rotina dentro das 4 categorias do produto (`fixed`, `appointment`, `deadline`, `indefinite`), organize checklists opcionais de subtarefas e forme a base de dados que alimentará o Quadro de Prioridades e o Simulador Semanal.

## Non-Goals
- Reordenação por arrastar e soltar entre prioridades (pertence a `priority-board`).
- Alocação automática na agenda semanal ou configuração de horários livres por dia (pertence a `weekly-simulator`).
- Anexos, comentários ou compartilhamento entre usuários.
- Notificações push ou lembretes por e-mail.

## User Scenarios
1. **Cadastro rápido:** O usuário quer registrar uma tarefa sem prazo (ex.: *"Ler capítulo 3"*) apenas com título e categoria, sem ser obrigado a informar duração agora.
2. **Registro de rotina fixa:** O usuário cadastra um hábito recorrente (ex.: *"Academia"*, Seg/Qua/Sex, 07:00–08:00) para que ele apareça na categoria de coisas fixas.
3. **Compromisso pontual:** O usuário registra uma consulta ou reunião com data e horário definidos.
4. **Tarefa com prazo:** O usuário cria uma entrega com data limite para acompanhar o que vence antes.
5. **Organização e limpeza:** O usuário filtra itens por rótulo livre ou prioridade, marca itens concluídos e edita ou remove o que mudou.
6. **Acompanhamento por checklist:** Ao criar ou editar uma tarefa, o usuário adiciona até 20 subtarefas, acompanha o progresso (ex.: `2/5`) na lista e na gaveta e escolhe explicitamente se conclui a tarefa ao marcar a última subtarefa.

## Functional Requirements

### Campos por Categoria
- **Comuns a todas as categorias** `[Confirmed]`:
  - `title` (obrigatório, 1–120 caracteres)
  - `description` (opcional, até 500 caracteres)
  - `category` (obrigatório: `fixed` | `appointment` | `deadline` | `indefinite`)
  - `priority` (obrigatório; padrão: `when_possible` `[Confirmed]`)
  - `label` (opcional, texto livre de até 30 caracteres)
  - `durationMinutes` (opcional ao criar e listar; inteiro positivo múltiplo de 5, mínimo 5 min `[Confirmed]`)
- **Específicos de `fixed` (Coisas fixas)** `[Confirmed]`:
  - `recurrenceDays`: lista obrigatória de dias da semana (`0`–`6`, ao menos 1 dia)
  - `startTime`: horário de início obrigatório (`HH:mm`)
  - `endTime`: horário de término obrigatório (`HH:mm`, maior que `startTime`)
- **Específicos de `appointment` (Compromissos)** `[Confirmed]`:
  - `scheduledDate`: data obrigatória (`YYYY-MM-DD`)
  - `startTime`: horário de início obrigatório (`HH:mm`)
  - `endTime`: horário de término opcional (`HH:mm`, maior que `startTime` se informado)
- **Específicos de `deadline` (Tarefas com prazo)** `[Confirmed]`:
  - `dueDate`: data limite obrigatória (`YYYY-MM-DD`)
- **Específicos de `indefinite` (Tempo indeterminado)** `[Confirmed]`:
  - Nenhum campo temporal obrigatório.
- **Subtarefas (opcionais por tarefa)** `[Confirmed]`:
  - Cada subtarefa tem `id`, `taskId`, `title` (obrigatório, 1–120 caracteres), `isDone` (padrão `false`) e `orderIndex`.
  - Cada tarefa aceita no máximo 20 subtarefas; a 21ª inclusão é rejeitada com mensagem clara.
  - Subtarefas são exibidas e editadas dentro da gaveta da tarefa; o progresso concluído/total é calculado a partir dos itens e mostrado na linha da lista e na gaveta. Durante a criação, a gaveta calcula o rascunho localmente; após salvar, a linha também mostra o progresso. Tarefas sem subtarefas não exibem contador.
  - Na criação, a lista opcional pode ser preparada em rascunho antes do primeiro salvamento e deve ser persistida atomicamente com a tarefa-pai.
  - O status da tarefa permanece `todo | done`; não existe estado `in_progress`.

### Regras de Negócio
- **RN-01 (Isolamento):** O usuário só visualiza, cria, edita e exclui itens vinculados ao seu próprio `userId`. `[Confirmed]`
- **RN-02 (Duração opcional):** É permitido salvar e listar qualquer tarefa sem `durationMinutes`. Itens sem duração exibem um indicador discreto (ex.: *"Sem duração"*) informando que precisam de duração para entrar na simulação semanal. `[Confirmed]`
- **RN-03 (Conclusão):** Alternar o status entre `todo` e `done` atualiza o item imediatamente. Itens `done` ficam visualmente recolhidos ou esmaecidos em seção própria *"Concluídas"* ao final da categoria. `[Confirmed]`
- **RN-04 (Exclusão):** Excluir um item exige confirmação simples e remove o registro permanentemente. `[Confirmed]`
- **RN-05 (Filtros):** Na visão `Listas`, o usuário pode filtrar por categoria (abas), prioridade, rótulo livre ou busca por título. `[Confirmed]`
- **RN-06 (Subtarefas):** Uma tarefa pode ter zero a 20 subtarefas ordenadas; marcar/desmarcar um item atualiza o progresso visual sem alterar automaticamente o status da tarefa. `[Confirmed]`
- **RN-07 (Conclusão explícita):** Quando a ação do usuário marca a última subtarefa pendente, ou salva uma nova tarefa cujo checklist em rascunho já está completo, a interface oferece a ação rápida *"Concluir tarefa?"*. O status só muda para `done` se o usuário confirmar; dispensar a ação mantém o status atual. Alterações posteriores no checklist também não reabrem ou concluem a tarefa implicitamente. `[Confirmed]`

## User Flows
1. **Criar item:** Usuário toca em *"Adicionar tarefa"* → abre gaveta/modal → escolhe categoria → preenche título e campos condicionais da categoria → opcionalmente prepara subtarefas em rascunho → clica em *"Salvar"* → tarefa e checklist são persistidos juntos e aparecem na lista.
2. **Editar item:** Usuário toca no item da lista → abre a mesma gaveta preenchida → altera dados → salva → lista atualiza.
3. **Concluir item:** Usuário toca no checkbox à esquerda do item → item recebe estado concluído e move para a seção *"Concluídas"*.
4. **Excluir item:** Dentro da gaveta de edição, usuário clica em *"Excluir"* → confirma ação → item é removido da lista.
5. **Gerenciar checklist:** Antes do primeiro salvamento, ou na gaveta de edição, o usuário adiciona, renomeia, remove ou marca/desmarca subtarefas → contador `concluídas/total` atualiza na gaveta; após persistência, também atualiza na linha da lista.
6. **Concluir após checklist:** Ao marcar a última subtarefa pendente, aparece a ação *"Concluir tarefa?"* → confirmar marca a tarefa como `done`; dispensar mantém o status atual.

## Visual Specification

Seguir integralmente os tokens de cor, tipografia, bordas e convenções de `CONSTITUTION.md` (tema escuro Lofi Lean, sem ALL-CAPS, listas com divisores finos em vez de sopa de cards).

### Wireframe — Visão `Listas` (Desktop)
```text
+------------+---------------------------------------------------------------+
| Nav        | Listas                                      [+ Adicionar]     |
|            |                                                               |
| > Listas   | [Fixas]  [Compromissos]  [Com prazo]  [Indeterminado]         |
|   Quadro   | Busca: [_______________]   Prioridade: [Todas v]  Rótulo: [v] |
|   Semana   | ------------------------------------------------------------- |
|            | [ ] Estudar TypeScript        [Importante]  45m   2/5 #estudos |
|            |     Prazo: 05/12                                              |
|            | ------------------------------------------------------------- |
|            | [ ] Organizar documentos      [Fazer q/ der] Sem duração      |
|            | ------------------------------------------------------------- |
|            | v Concluídas (2)                                              |
+------------+---------------------------------------------------------------+
```

### Wireframe — Gaveta de Criação/Edição
```text
+-----------------------------------+
| Nova tarefa                   [X] |
| --------------------------------- |
| Título *                          |
| [_______________________________] |
|                                   |
| Categoria *                       |
| [Fixa][Compromisso][Prazo][Indef] |
|                                   |
| (Campos condicionais da categoria)|
|                                   |
| Prioridade         Duração (min)  |
| [Fazer quando der v]  [____] opc. |
|                                   |
| Rótulo (opcional)                 |
| [_______________________________] |
|                                   |
| Checklist (2/5)                   |
| [x] Pesquisar referências      [x]|
| [ ] Escrever rascunho         [x] |
| [+ Adicionar subtarefa]           |
|                                   |
| Descrição (opcional)              |
| [_______________________________] |
|                                   |
| [Excluir]              [Salvar]   |
+-----------------------------------+
```

## UI States
- **Default:** Lista paginada/completa da categoria ativa com divisores sutis (`--border-subtle`), badge de prioridade com cor semântica e metadados em `tabular-nums`.
- **Empty (sem itens na categoria):** Mensagem curta em voz ativa (*"Nenhuma tarefa aqui ainda."*) com botão direto *"Adicionar tarefa"*.
- **Empty (filtro sem resultado):** Mensagem *"Nenhum item encontrado para os filtros atuais."* com botão *"Limpar filtros"*.
- **Loading:** Linhas skeleton sutis mantendo a altura dos itens da lista; botão *"Salvar"* desabilitado com indicador de carregamento durante envio.
- **Error:** Mensagem inline junto ao campo inválido (validação) ou alerta discreto no topo da gaveta em caso de falha de rede/servidor, mantendo os dados digitados e as subtarefas em rascunho.
- **Checklist:** Indicador `concluídas/total` aparece na gaveta e na linha quando houver subtarefas; ao atingir o limite de 20, a inclusão fica desabilitada e explica o limite. Completar o último item oferece *"Concluir tarefa?"* sem alterar o status até confirmação.
- **Focus / Hover:** Realce sutil de fundo (`--bg-surface`) no item e anel de foco visível (`focus-visible`).

## Responsive Behavior
- **Mobile (< 768px):** Navegação fixa na barra inferior; abas de categoria com rolagem horizontal suave; filtros recolhíveis em botão *"Filtros"*; gaveta de criação/edição abre como *bottom sheet* ocupando até 90% da altura da tela.
- **Desktop (>= 768px):** Barra lateral estreita fixa à esquerda; filtros visíveis em linha única acima da lista; gaveta abre como painel lateral direito (`420px` de largura).

## Interface Contracts

Todas as operações retornam o envelope padrão definido em `system-architecture.md`:
`{ ok: true, data: T } | { ok: false, error: { code: string, message: string } }`.

- **`listTasks(filters?)`**
  - Entrada opcional: `{ category?, priority?, label?, search?, includeDone? }`
  - Saída: `Task[]` ordenados por `orderIndex` (e `dueDate`/`scheduledDate` quando aplicável).
- **`createTask(input)`**
  - Entrada: campos comuns + campos condicionais validados conforme `category` + `subtasks?` (até 20 itens).
  - Saída: `Task` e subtarefas de rascunho persistidas atomicamente.
- **`updateTask(id, input)`**
  - Entrada: `id` + campos atualizáveis.
  - Saída: `Task` atualizada.
- **`toggleTaskStatus(id)`**
  - Alterna entre `todo` e `done`.
  - Saída: `Task` atualizada.
- **`deleteTask(id)`**
  - Remove o registro do usuário.
  - Saída: `{ id: string }`.
- **`createSubtask(taskId, input)`**
  - Entrada: `{ title }`, validado com Zod e rejeitado se a tarefa já tiver 20 subtarefas.
  - Saída: `TaskSubtask` criada.
- **`updateSubtask(id, input)`**
  - Atualiza o título ou a conclusão (`isDone`) da subtarefa pertencente ao usuário.
  - Saída: `TaskSubtask` atualizada.
- **`deleteSubtask(id)`**
  - Remove a subtarefa pertencente a uma tarefa do usuário.
  - Saída: `{ id: string }`.

## Acceptance Criteria

**AC-01 — Criar tarefa sem duração**
Given o usuário autenticado está na visão `Listas`
When preenche título, seleciona categoria `indefinite` e salva sem informar `durationMinutes`
Then a tarefa é persistida, aparece na lista de `indefinite` e exibe o indicador *"Sem duração"*.

**AC-02 — Validação de campos condicionais por categoria**
Given o usuário está criando um item
When seleciona `fixed` sem dias/horário, `appointment` sem data/horário ou `deadline` sem data limite e tenta salvar
Then o formulário bloqueia o envio e exibe mensagens de validação inline nos campos obrigatórios ausentes.

**AC-03 — Criar item nas 4 categorias**
Given o usuário preenche dados válidos para qualquer uma das categorias (`fixed`, `appointment`, `deadline`, `indefinite`)
When clica em *"Salvar"*
Then o item é salvo no banco vinculado ao usuário e exibido na aba correspondente.

**AC-04 — Editar item existente**
Given existe uma tarefa cadastrada na lista
When o usuário abre a tarefa, altera título, prioridade, rótulo ou duração e salva
Then as alterações são persistidas e refletidas imediatamente na lista.

**AC-05 — Concluir e reabrir tarefa**
Given existe uma tarefa com status `todo`
When o usuário marca o checkbox de conclusão
Then o status muda para `done` e o item passa a ser exibido na seção *"Concluídas"* (podendo ser desmarcado para voltar a `todo`).

**AC-06 — Excluir tarefa com confirmação**
Given o usuário abre uma tarefa existente para edição
When aciona *"Excluir"* e confirma a ação
Then o registro é removido permanentemente e deixa de aparecer na lista.

**AC-07 — Filtrar e buscar tarefas**
Given o usuário possui tarefas com diferentes categorias, prioridades e rótulos
When alterna entre abas de categoria ou aplica filtro por prioridade, rótulo ou texto de busca
Then apenas os itens correspondentes são exibidos, ou o estado vazio de filtro com botão *"Limpar filtros"*.

**AC-08 — Isolamento entre usuários**
Given existem dois usuários autenticados distintos
When o Usuário A acessa `Listas` ou tenta listar, criar, alterar ou excluir uma tarefa/subtarefa pertencente ao Usuário B
Then o Usuário A só vê seus próprios itens e qualquer tentativa sobre itens do Usuário B é rejeitada.

**AC-09 — Checklist e progresso de subtarefas**
Given o usuário cria ou abre uma tarefa na gaveta
When prepara subtarefas em rascunho ou adiciona, renomeia, remove ou marca/desmarca itens (até o limite de 20)
Then na criação a tarefa e os itens em rascunho são persistidos atomicamente; na edição, as alterações são persistidas e o progresso `concluídas/total` atualiza na gaveta e na linha da lista, sem alterar automaticamente o status da tarefa; a 21ª subtarefa é rejeitada com mensagem clara.

**AC-10 — Confirmação explícita ao concluir checklist**
Given a tarefa está com status `todo` e possui subtarefas
When o usuário marca a última subtarefa pendente como concluída, ou salva um rascunho de criação com todas as subtarefas concluídas
Then a interface oferece *"Concluir tarefa?"*; somente a confirmação muda o status para `done`, enquanto dispensar a ação mantém o status `todo`.