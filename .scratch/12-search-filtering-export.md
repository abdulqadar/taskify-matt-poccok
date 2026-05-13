## Parent

#6 (Labels + subtasks + comments)

## What to build

Users can search across all tasks in a team, filter by various criteria, and export board data as CSV or JSON.

## Acceptance criteria

- [ ] Full-text search: GET /api/search?q=:query&teamId=:id → searches title, description, comments
- [ ] Search UI: command palette (Cmd+K) with search input, results grouped by type
- [ ] Task filtering on board: by assignee, label, priority, due date range, status
- [ ] Filter UI: filter bar above board, active filters shown as chips, clear all button
- [ ] Export: GET /api/boards/:id/export?format=csv|json → downloadable file
- [ ] CSV export: columns for title, description, status, priority, assignee, labels, due date, created at
- [ ] JSON export: full task data including subtasks, comments, attachments
- [ ] Search scoped to team (user only sees results from teams they belong to)
- [ ] E2E test: search for task by title → verify results → apply filter → verify filtered → export board → verify file content

## Blocked by

- #6
