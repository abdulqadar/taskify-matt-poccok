## Parent

#4 (Task CRUD + inline editing + quick complete)

## What to build

AI-powered features: natural language task creation, board summaries, and an in-app AI chat sidebar. All AI calls go through the server (OpenAI GPT-4o), never exposing API keys to the client.

## Acceptance criteria

- [ ] AI task parsing: POST /api/ai/parse-task → natural language → { title, description, priority, assigneeId, labelIds, dueDate }
- [ ] AI board summary: POST /api/ai/summarize-board → { summary: "3 tasks blocked, 2 overdue, 1 due today" }
- [ ] AI chat: POST /api/ai/chat → { boardId, message } → { reply, actions[] }
- [ ] In-app AI chat sidebar: toggle with `/` or button, streaming response
- [ ] AI task input: "Create a task" button → text input → AI parses → preview → confirm creates task
- [ ] Rate limiting: 10 req/min per user for AI endpoints (@upstash/ratelimit or equivalent)
- [ ] Graceful degradation: if OpenAI is down, show "AI unavailable" toast, core board works
- [ ] OpenAI API key server-side only, never exposed to client
- [ ] E2E test: natural language input → task created with correct fields → AI summary returns meaningful text

## Blocked by

- #4
