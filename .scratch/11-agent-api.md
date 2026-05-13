## Parent

#4 (Task CRUD + inline editing + quick complete)

## What to build

External agents (CI/CD, Slack bots, custom scripts) can create, update, and query tasks via a REST API authenticated with API keys.

## Acceptance criteria

- [ ] ApiKey model: id, userId, name, keyHash, lastUsedAt, createdAt, revokedAt
- [ ] API key generation: user creates key in settings → shown once → stored as bcrypt hash
- [ ] API key revocation: user can revoke keys in settings
- [ ] Agent auth middleware: `Authorization: Bearer <api-key>` → validate hash → authenticate
- [ ] Agent endpoints:
  - POST /api/agents/tasks → create task { title, boardId, columnId?, priority?, labels?, assigneeEmail? }
  - PATCH /api/agents/tasks/:id → update task
  - GET /api/agents/tasks → query tasks { boardId?, status?, assignee?, label? }
  - POST /api/agents/tasks/:id/comments → add comment
- [ ] Rate limiting: 100 req/min per API key
- [ ] API key dashboard: list keys, create, revoke, show last used
- [ ] E2E test: create API key → create task via agent API → verify in UI → revoke key → verify 401

## Blocked by

- #4
