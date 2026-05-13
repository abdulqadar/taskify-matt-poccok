## Parent

#4 (Task CRUD + inline editing + quick complete)

## What to build

Tasks can be enriched with labels, subtasks, and comments. These are managed within the task detail modal.

## Acceptance criteria

- [ ] Label model: id, name, color (hex), boardId. Unique per board+name
- [ ] TaskLabel junction: taskId, labelId
- [ ] Label management: create labels with color picker in board settings, assign to tasks via multi-select
- [ ] Subtask model: id, taskId, title, assigneeId, completed, position. One level only (no nesting)
- [ ] Subtask CRUD: add, edit, delete, toggle complete within task modal
- [ ] Subtask progress: progress bar on task card (e.g., "2/5 done")
- [ ] Comment model: id, taskId, userId, content (Markdown), editedAt, createdAt, updatedAt
- [ ] Comment thread: add, edit, delete comments in task modal
- [ ] @mentions: autocomplete team members with `@name` in comments
- [ ] Comment count badge on task card
- [ ] API: labels CRUD, subtasks CRUD, comments CRUD endpoints
- [ ] E2E test: add label to task → create subtasks → toggle complete → add comment with @mention → verify

## Blocked by

- #4
