## Parent

#4 (Task CRUD + inline editing + quick complete)

## What to build

Users can drag and drop tasks to reorder within columns and move between columns. Full keyboard navigation is supported as an alternative to mouse interaction.

## Acceptance criteria

- [ ] @dnd-kit/core + @dnd-kit/sortable integrated
- [ ] Drag task within column → reorder, position updated in DB
- [ ] Drag task between columns → status changed, position updated
- [ ] Drag overlay: visual preview follows cursor
- [ ] Keyboard: Tab moves focus between cards, Space picks up, Arrow keys move, Space drops, Esc cancels
- [ ] Keyboard shortcut: `C` creates task in focused column
- [ ] Touch support: long-press to pick up, drag to target, release to drop
- [ ] Optimistic UI: position updates immediately, confirmed by server
- [ ] Collision detection: drop zones highlight on hover
- [ ] E2E test: drag task between columns → verify position updated → keyboard move task → verify

## Blocked by

- #4
