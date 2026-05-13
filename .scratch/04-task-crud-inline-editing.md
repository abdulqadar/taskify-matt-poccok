## Parent

#3 (Board CRUD + column management)

## What to build

Users can create tasks on a board, edit them inline, mark them complete, and view full task details in a modal. This is the core task management flow.

## Acceptance criteria

- [ ] Task model: id, title, description (Markdown), boardId, columnId, position (Float), priority, assigneeId, dueDate, completedAt, deletedAt, createdAt, updatedAt
- [ ] Create tasks: inline input at bottom of each column
- [ ] Inline editing: click task title → edit in place, Enter to save, Esc to cancel
- [ ] Quick complete: checkbox on card → marks done, moves to Done column
- [ ] Task detail modal: double-click card → modal with all fields (title, description, priority, assignee, due date, labels placeholder)
- [ ] Description field: Markdown editor with preview
- [ ] Priority selector: none/low/medium/high/urgent with color indicators
- [ ] Assignee dropdown: team members only
- [ ] Due date picker: calendar input
- [ ] API: POST /api/boards/:boardId/tasks, GET /api/tasks/:id, PATCH /api/tasks/:id, DELETE /api/tasks/:id, POST /api/tasks/:id/complete
- [ ] Position management: float-based ordering within column
- [ ] E2E test: create task → inline edit → quick complete → open modal → edit all fields → save → verify

## Blocked by

- #3
