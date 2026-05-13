## Parent

#5 (Drag & drop within/between columns + keyboard nav)

## What to build

Multiple users viewing the same board see real-time updates. Presence indicators show who is viewing the board and who is editing which task.

## Acceptance criteria

- [ ] SSE endpoint: GET /api/sse?boardId=:id streams board events
- [ ] Events: task:created, task:moved, task:updated, task:deleted, column:updated, presence:update
- [ ] Optimistic updates: UI updates immediately, server confirms via SSE
- [ ] Presence model: userId, boardId, editingTaskId?, lastSeen
- [ ] Presence bar: avatars of users currently viewing board (top-right)
- [ ] Editing badge: "✏️ Alice is editing" on task card when someone has it open
- [ ] Heartbeat: every 30s while viewing board, timeout after 60s
- [ ] Conflict handling: last-write-wins, toast notification "Bob edited this task" with undo
- [ ] Board subscribes to SSE on mount, unsubscribes on unmount
- [ ] E2E test: open board in two tabs → create task in one → verify appears in other → edit same task → verify conflict toast

## Blocked by

- #5
