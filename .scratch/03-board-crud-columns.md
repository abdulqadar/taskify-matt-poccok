## Parent

#2 (Team creation + personal team on signup)

## What to build

Users can create boards within a team, manage columns, and see a Kanban board view. A new board starts with default columns (Backlog → Todo → In Progress → Review → Done).

## Acceptance criteria

- [ ] Board model: id, name, teamId, position, archivedAt, deletedAt, createdAt, updatedAt
- [ ] Column model: id, name, boardId, position, createdAt, updatedAt
- [ ] Board CRUD: create, rename, archive, delete (soft delete)
- [ ] Column CRUD: create, rename, reorder, delete
- [ ] Default columns on board creation: Backlog, Todo, In Progress, Review, Done
- [ ] Board list page: shows all team boards, create new board button
- [ ] Board view page: columns displayed horizontally, scrollable
- [ ] Column header: rename inline, delete with confirmation
- [ ] API: POST /api/teams/:teamId/boards, GET /api/boards/:id, PATCH /api/boards/:id, POST /api/boards/:id/columns, PATCH /api/columns/:id, DELETE /api/columns/:id
- [ ] Permission: team members can view/create boards, only admin+ can delete
- [ ] E2E test: create board → see default columns → add column → rename column → archive board

## Blocked by

- #2
