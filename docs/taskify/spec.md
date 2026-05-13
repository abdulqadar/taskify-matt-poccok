# Taskify — Production-Grade Kanban Board

## What

Taskify is a production-grade Kanban board application built for small teams (< 25 people). It combines Trello's simplicity with Linear's speed and adds AI agent integration as the core differentiator. Users can create boards, manage tasks via drag-and-drop or keyboard, collaborate in real-time, and leverage AI for task creation, auto-triage, and agent-driven workflows.

**Target user**: Small teams who want powerful automation without enterprise complexity.

---

## ASSUMPTIONS

1. Greenfield project — no existing codebase constraints
2. Auth via Auth.js (NextAuth) with Google + GitHub OAuth only
3. PostgreSQL via Prisma ORM, hosted on Supabase/Neon
4. Deployed on Vercel (serverless functions + edge runtime)
5. File storage via Cloudflare R2 (S3-compatible)
6. AI via OpenAI GPT-4o
7. Real-time via Server-Sent Events (SSE)
8. PWA support for mobile

→ Correct me now or I'll proceed with these.

---

## Requirements

### Functional

**Authentication & Authorization**
- Users sign in via Google OAuth or GitHub OAuth only
- On first login, auto-create a "Personal Team" for the user
- Users can create additional teams, invite members via email
- Team roles: `owner`, `admin`, `member`, `viewer`
- Board-level permissions inherited from team role, with explicit overrides
- Invite flow: email link → account creation or login → join team/board
- Session management: cookie-based, 30-day expiry, refresh on activity

**Team Management**
- Create, rename, delete teams (owner/admin only)
- Invite users by email with role assignment
- Accept/reject invites
- Remove members (admin+)
- Leave team (self-service)

**Board Management**
- Create, rename, archive, delete boards within a team
- Board columns: create, rename, reorder, delete (min 1 column)
- Default columns on board creation: Backlog → Todo → In Progress → Review → Done
- Board sharing: team members see all team boards; explicit sharing for external users
- Board duplication: copy board structure (columns, labels) without tasks

**Task Management**
- Create tasks via: inline input, AI natural language, API/agent
- Task fields: title (required), description (Markdown), status (column), priority (none/low/medium/high/urgent), assignee, labels, due date, subtasks (one level), attachments, comments
- Drag-and-drop tasks within columns (reorder) and between columns (change status)
- Drag tasks onto board name in sidebar → board expands → drop onto column
- Keyboard navigation: Tab between cards, Space to pick up, Arrow keys to move, Space to drop, Esc to cancel
- Keyboard shortcuts: `C` create task, `Cmd/Ctrl+Shift+M` move to column, `Cmd/Ctrl+Shift+B` move to board, `/` search
- Quick complete: checkbox on card → marks done, moves to Done column
- Inline editing: click title → edit in place, Enter to save, Esc to cancel
- Full edit modal: double-click or Enter on card → popup with all fields
- Task search: full-text search across title, description, comments (within team scope)
- Task filtering: by assignee, label, priority, due date range, status

**Subtasks**
- One level only (no nesting)
- Subtasks inherit parent's board/column
- Subtask completion shown as progress bar on parent card
- Subtasks have: title, completed (boolean), assignee

**Comments**
- Threaded comments on tasks
- Markdown support
- `@mention` users (autocomplete)
- Edit/delete own comments
- Comment count badge on task card

**Labels**
- Board-scoped labels with color picker
- Free-form creation (type to create)
- Multiple labels per task
- Filter by label

**Attachments**
- Upload files to task (max 10MB/file)
- Image thumbnails generated
- Supported: images, PDFs, text files
- Stored in Cloudflare R2
- Delete attachment (soft delete with task)

**AI Features**
- AI task creation: natural language input → parse into task fields (title, description, priority, assignee, labels, due date)
- AI auto-triage: incoming tasks auto-categorized based on patterns (configurable)
- AI board summary: "3 tasks blocked, 2 overdue, 1 due today"
- AI agent API: REST endpoints for external agents to create/update/query tasks via API key
- In-app AI chat: sidebar panel for natural language task management
- Rate limiting: 10 req/min per user for AI endpoints

**Real-time Collaboration**
- Optimistic updates: UI updates immediately, server confirms async
- SSE for live board updates (task created/moved/deleted, column changes)
- Presence: avatars of users currently viewing board (heartbeat every 30s, timeout 60s)
- Task editing presence: "✏️ Alice is editing" badge on card
- Last-write-wins conflict resolution for simple fields
- Toast notification for concurrent edits: "Bob edited this task" with undo

**Activity Log**
- Per-task history: who did what, when
- Events: created, moved, edited, completed, commented, attached
- Visible in task detail modal

**Data Export**
- Export board as CSV and JSON
- Includes tasks, subtasks, comments, labels
- Downloadable file

**PWA**
- Installable on home screen
- Offline cache for static assets
- Splash screen
- Service worker for background sync (queue actions when offline, sync when online — best effort only)

### Non-functional

- **Performance**: Board loads within 2s on 3G. DnD operations feel instant (< 100ms visual feedback).
- **Accessibility**: WCAG 2.1 AA. All interactions keyboard-accessible. Screen reader compatible.
- **Responsive**: Full functionality on mobile (320px+) to desktop (2560px+).
- **Scalability**: Support 100 concurrent users per board, 10K tasks per board.
- **Security**: OWASP Top 10 mitigations. CSP headers. Rate limiting on all API endpoints. API keys for agent access rotated via dashboard.
- **Reliability**: 99.9% uptime target. Graceful degradation on AI provider failure (AI features disabled, core board functional).

---

## Design

### Architecture

```mermaid
graph TB
    subgraph Client
        UI[Next.js App Router<br/>React + TypeScript]
        DnD[@dnd-kit<br/>Drag & Drop]
        PWA[Service Worker<br/>PWA]
    end

    subgraph Vercel
        API[API Routes<br/>Serverless Functions]
        SSE[SSE Endpoint<br/>Real-time]
        AI[AI Proxy<br/>OpenAI GPT-4o]
    end

    subgraph External
        Auth[Auth.js<br/>Google/GitHub OAuth]
        DB[(PostgreSQL<br/>Supabase/Neon)]
        S3[Cloudflare R2<br/>File Storage]
        Agent[External Agents<br/>CI/CD, Slack, GitHub]
    end

    UI --> API
    UI --> SSE
    UI --> Auth
    DnD --> UI
    API --> DB
    API --> S3
    API --> AI
    AI --> OpenAI[OpenAI API]
    Agent --> API
    SSE --> UI
```

### Components

**Frontend (Next.js App Router)**
```
app/
├── (auth)/
│   ├── login/page.tsx              # OAuth sign-in
│   └── callback/route.ts           # Auth.js callback
├── (app)/
│   ├── layout.tsx                  # App shell: sidebar, top bar
│   ├── page.tsx                    # Dashboard: recent boards
│   ├── team/[teamId]/
│   │   ├── layout.tsx              # Team layout
│   │   ├── page.tsx                # Team dashboard
│   │   ├── board/[boardId]/
│   │   │   ├── page.tsx            # Board view (Kanban)
│   │   │   └── task/[taskId]/      # Task detail (optional route)
│   │   ├── settings/
│   │   │   ├── page.tsx            # Team settings
│   │   │   └── members/page.tsx    # Member management
│   │   └── invite/[token]/page.tsx # Accept invite
│   └── search/page.tsx             # Global search
├── api/
│   ├── auth/[...nextauth]/route.ts # Auth.js handler
│   ├── boards/                     # CRUD
│   ├── tasks/                      # CRUD + DnD moves
│   ├── teams/                      # CRUD + invites
│   ├── ai/                         # AI endpoints
│   ├── agents/                     # Agent API (API key auth)
│   ├── sse/                        # SSE endpoint
│   └── upload/                     # File upload (R2 presigned URLs)
└── pwa/
    ├── manifest.ts                 # Web app manifest
    └── sw.ts                       # Service worker
```

**Key UI Components**
```
components/
├── board/
│   ├── Board.tsx                   # Board container, SSE subscription
│   ├── Column.tsx                  # Column with DnD context
│   ├── TaskCard.tsx                # Task card with inline edit, quick complete
│   ├── TaskModal.tsx               # Full edit modal (bottom sheet on mobile)
│   ├── ColumnPicker.tsx            # Move task between columns
│   └── BoardPicker.tsx             # Move task between boards
├── dnd/
│   ├── DndContext.tsx              # @dnd-kit wrapper with keyboard support
│   ├── DragOverlay.tsx             # Drag preview
│   └── SortableItem.tsx            # Sortable task card
├── task/
│   ├── TaskForm.tsx                # Task create/edit form
│   ├── SubtaskList.tsx             # Subtask management
│   ├── CommentThread.tsx           # Comments with @mentions
│   ├── AttachmentList.tsx          # File attachments
│   └── ActivityLog.tsx             # Task history
├── ai/
│   ├── AIChat.tsx                  # In-app AI chat sidebar
│   ├── AISummary.tsx               # Board summary
│   └── AITaskInput.tsx             # Natural language task input
├── presence/
│   ├── PresenceBar.tsx             # User avatars in top bar
│   └── EditingBadge.tsx            # "X is editing" on task card
├── layout/
│   ├── Sidebar.tsx                 # Team/board navigation
│   ├── TopBar.tsx                  # Presence, search, profile
│   └── MobileNav.tsx               # Bottom nav for mobile
├── ui/                             # shadcn/ui primitives
└── shared/
    ├── CommandPalette.tsx          # Cmd+K search/actions
    ├── KeyboardGuide.tsx           # Keyboard shortcut guide
    └── Toast.tsx                   # Notifications
```

### Data Model (Prisma)

```prisma
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  image         String?
  provider      String    // "google" | "github"
  providerId    String    @unique
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  teams         TeamMember[]
  ownedTeams    Team[]    @relation("TeamOwner")
  assignedTasks Task[]    @relation("TaskAssignee")
  comments      Comment[]
  activities    Activity[]
  apiKeys       ApiKey[]
}

model Team {
  id          String   @id @default(cuid())
  name        String
  slug        String   @unique
  ownerId     String
  owner       User     @relation("TeamOwner", fields: [ownerId], references: [id])
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  members     TeamMember[]
  boards      Board[]
  invites     Invite[]
}

model TeamMember {
  id        String   @id @default(cuid())
  teamId    String
  userId    String
  role      Role     @default(MEMBER) // OWNER, ADMIN, MEMBER, VIEWER
  createdAt DateTime @default(now())

  team      Team     @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([teamId, userId])
}

model Board {
  id          String   @id @default(cuid())
  name        String
  teamId      String
  position    Int      @default(0)
  archivedAt  DateTime?
  deletedAt   DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  team        Team     @relation(fields: [teamId], references: [id])
  columns     Column[]
  labels      Label[]
  tasks       Task[]
  sharedWith  BoardShare[]

  @@index([teamId])
}

model BoardShare {
  id      String @id @default(cuid())
  boardId String
  userId  String
  role    Role   @default(VIEWER)

  board   Board  @relation(fields: [boardId], references: [id], onDelete: Cascade)
  user    User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([boardId, userId])
}

model Column {
  id        String   @id @default(cuid())
  name      String
  boardId   String
  position  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  board     Board    @relation(fields: [boardId], references: [id], onDelete: Cascade)
  tasks     Task[]

  @@index([boardId])
}

model Task {
  id          String   @id @default(cuid())
  title       String
  description String?  // Markdown
  boardId     String
  columnId    String
  position    Float    // Lexorank-style ordering
  priority    Priority @default(NONE) // NONE, LOW, MEDIUM, HIGH, URGENT
  assigneeId  String?
  dueDate     DateTime?
  completedAt DateTime?
  deletedAt   DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  board       Board    @relation(fields: [boardId], references: [id])
  column      Column   @relation(fields: [columnId], references: [id])
  assignee    User?    @relation("TaskAssignee", fields: [assigneeId], references: [id])
  labels      TaskLabel[]
  subtasks    Subtask[]
  comments    Comment[]
  attachments Attachment[]
  activities  Activity[]

  @@index([boardId])
  @@index([columnId])
  @@index([assigneeId])
}

model Subtask {
  id        String   @id @default(cuid())
  taskId    String
  title     String
  assigneeId String?
  completed Boolean  @default(false)
  position  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  task      Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)

  @@index([taskId])
}

model Label {
  id      String @id @default(cuid())
  name    String
  color   String  // Hex color
  boardId String

  board   Board  @relation(fields: [boardId], references: [id], onDelete: Cascade)
  tasks   TaskLabel[]

  @@unique([boardId, name])
}

model TaskLabel {
  taskId  String
  labelId String

  task    Task   @relation(fields: [taskId], references: [id], onDelete: Cascade)
  label   Label  @relation(fields: [labelId], references: [id], onDelete: Cascade)

  @@unique([taskId, labelId])
}

model Comment {
  id        String   @id @default(cuid())
  taskId    String
  userId    String
  content   String   // Markdown
  editedAt  DateTime?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  task      Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id])

  @@index([taskId])
}

model Attachment {
  id        String   @id @default(cuid())
  taskId    String
  fileName  String
  fileKey   String   // R2 object key
  fileSize  Int
  mimeType  String
  thumbnailUrl String?
  deletedAt DateTime?
  createdAt DateTime @default(now())

  task      Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)

  @@index([taskId])
}

model Activity {
  id        String   @id @default(cuid())
  taskId    String
  userId    String
  action    String   // "created", "moved", "edited", "completed", "commented", "attached"
  details   Json?    // { from: "...", to: "..." }
  createdAt DateTime @default(now())

  task      Task     @relation(fields: [taskId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id])

  @@index([taskId])
}

model Invite {
  id        String   @id @default(cuid())
  teamId    String
  email     String
  role      Role     @default(MEMBER)
  token     String   @unique
  status    InviteStatus @default(PENDING) // PENDING, ACCEPTED, EXPIRED
  expiresAt DateTime
  createdAt DateTime @default(now())

  team      Team     @relation(fields: [teamId], references: [id], onDelete: Cascade)

  @@index([teamId])
  @@index([token])
}

model ApiKey {
  id          String   @id @default(cuid())
  userId      String
  name        String
  keyHash     String   // bcrypt hash
  lastUsedAt  DateTime?
  createdAt   DateTime @default(now())
  revokedAt   DateTime?

  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}

model Presence {
  id        String   @id @default(cuid())
  userId    String
  boardId   String
  editingTaskId String?
  lastSeen  DateTime @default(now())

  @@unique([userId, boardId])
  @@index([boardId])
}

enum Role {
  OWNER
  ADMIN
  MEMBER
  VIEWER
}

enum Priority {
  NONE
  LOW
  MEDIUM
  HIGH
  URGENT
}

enum InviteStatus {
  PENDING
  ACCEPTED
  EXPIRED
}
```

### API Contracts

**Authentication**
- `GET /api/auth/signin` → Auth.js sign-in page
- `GET /api/auth/callback/:provider` → OAuth callback
- `GET /api/auth/session` → Current session

**Teams**
- `POST /api/teams` → Create team `{ name }` → `{ id, name, slug }`
- `GET /api/teams` → List user's teams → `[{ id, name, slug, role }]`
- `GET /api/teams/:id` → Team details + members
- `PATCH /api/teams/:id` → Update team `{ name }`
- `DELETE /api/teams/:id` → Delete team (owner only)
- `POST /api/teams/:id/invites` → Send invite `{ email, role }` → `{ token }`
- `GET /api/invites/:token` → Validate invite → `{ teamName, role, email }`
- `POST /api/invites/:token/accept` → Accept invite → redirects to team

**Boards**
- `POST /api/teams/:teamId/boards` → Create board `{ name }` → `{ id, name, columns }`
- `GET /api/teams/:teamId/boards` → List boards → `[{ id, name, position }]`
- `GET /api/boards/:id` → Board with columns, tasks, labels
- `PATCH /api/boards/:id` → Update board `{ name, position }`
- `POST /api/boards/:id/archive` → Archive board
- `DELETE /api/boards/:id` → Delete board (soft delete)
- `POST /api/boards/:id/duplicate` → Duplicate board structure

**Columns**
- `POST /api/boards/:boardId/columns` → Create column `{ name, position }`
- `PATCH /api/columns/:id` → Update column `{ name, position }`
- `DELETE /api/columns/:id` → Delete column (moves tasks to first column)

**Tasks**
- `POST /api/boards/:boardId/tasks` → Create task `{ title, columnId, ... }` → `{ id, ... }`
- `GET /api/tasks/:id` → Task detail with subtasks, comments, attachments, activity
- `PATCH /api/tasks/:id` → Update task fields
- `DELETE /api/tasks/:id` → Soft delete task
- `POST /api/tasks/:id/move` → Move task `{ columnId, position }` → `{ columnId, position }`
- `POST /api/tasks/:id/complete` → Toggle complete
- `GET /api/boards/:boardId/tasks` → List tasks (with filters: assignee, label, priority, status)

**Subtasks**
- `POST /api/tasks/:taskId/subtasks` → Create subtask `{ title, assigneeId }`
- `PATCH /api/subtasks/:id` → Update subtask `{ title, completed }`
- `DELETE /api/subtasks/:id` → Delete subtask

**Comments**
- `POST /api/tasks/:taskId/comments` → Create comment `{ content }`
- `PATCH /api/comments/:id` → Update comment
- `DELETE /api/comments/:id` → Delete comment

**Labels**
- `POST /api/boards/:boardId/labels` → Create label `{ name, color }`
- `PATCH /api/labels/:id` → Update label
- `DELETE /api/labels/:id` → Delete label

**Attachments**
- `POST /api/tasks/:taskId/attachments/presign` → Get R2 presigned URL `{ fileName, mimeType }` → `{ uploadUrl, fileKey }`
- `POST /api/tasks/:taskId/attachments/confirm` → Confirm upload `{ fileKey, fileSize }` → `{ id, thumbnailUrl? }`
- `DELETE /api/attachments/:id` → Soft delete

**AI**
- `POST /api/ai/parse-task` → Parse natural language `{ text, boardId }` → `{ title, description, priority, assigneeId, labelIds, dueDate }`
- `POST /api/ai/summarize-board` → Summarize board `{ boardId }` → `{ summary: string }`
- `POST /api/ai/chat` → AI chat `{ boardId, message }` → `{ reply: string, actions: [...] }`

**Agent API (API key auth via `Authorization: Bearer <api-key>`)**
- `POST /api/agents/tasks` → Create task `{ title, boardId, columnId?, priority?, labels?, assigneeEmail? }`
- `PATCH /api/agents/tasks/:id` → Update task
- `GET /api/agents/tasks` → Query tasks `{ boardId?, status?, assignee?, label? }`
- `POST /api/agents/tasks/:id/comments` → Add comment

**SSE**
- `GET /api/sse?boardId=:id` → SSE stream for board events
- Events: `task:created`, `task:moved`, `task:updated`, `task:deleted`, `column:updated`, `presence:update`

**Upload**
- `POST /api/upload/presign` → Get R2 presigned URL (generic)

**Export**
- `GET /api/boards/:id/export?format=csv|json` → Download export file

**Search**
- `GET /api/search?q=:query&teamId=:id` → Full-text search → `[{ type, id, title, highlight }]`

### Key Technical Decisions

**1. Task Ordering: Float Position (Lexorank-style)**
- Tasks use a `position` float for ordering within columns
- Insert between: `(before.position + after.position) / 2`
- Rebalance when positions get too close (< 0.0001 gap)
- Simpler than string-based lexorank, sufficient for < 10K tasks/column

**2. Optimistic Updates + SSE**
- UI updates immediately on DnD/mutations
- SSE broadcasts changes to other clients
- On conflict: server state wins, UI syncs via SSE event
- No complex CRDT — last-write-wins is acceptable for Kanban

**3. AI as Proxy, Not Direct**
- Frontend calls `/api/ai/*`, server proxies to OpenAI
- Server handles rate limiting, caching, error handling
- API keys never exposed to client
- Graceful degradation: if OpenAI is down, AI features show "unavailable" toast, core board works

**4. File Upload via Presigned URLs**
- Client requests presigned URL from API
- Client uploads directly to R2 (bypasses server)
- Client confirms upload → server creates Attachment record
- Reduces server load, faster uploads

**5. PWA Service Worker**
- Cache static assets (app shell, CSS, JS)
- Queue mutations when offline (IndexedDB)
- Sync when online (best effort — conflicts resolved by server)
- No full offline mode — read-only cached board view

---

## Testing Strategy

### Unit Tests (Vitest)
- **Task ordering logic**: position calculation, rebalancing
- **AI parsing**: natural language → task field extraction (mock OpenAI)
- **Permission checks**: role-based access to boards, tasks, teams
- **Validation schemas**: Zod schemas for all API inputs
- **Utility functions**: date formatting, markdown parsing, file type validation

### Integration Tests (Vitest + testcontainers)
- **API routes**: CRUD for boards, tasks, columns, labels, comments
- **Auth flow**: OAuth callback, session creation, API key auth
- **Invite flow**: create invite → validate token → accept → join team
- **File upload**: presign → confirm → attachment record
- **AI endpoints**: mock OpenAI responses, verify rate limiting

### E2E Tests (Playwright)
- **Login flow**: Google OAuth → dashboard → personal team created
- **Board lifecycle**: create board → add columns → create tasks → reorder → delete
- **Drag & drop**: drag task between columns, verify position updated
- **Keyboard navigation**: Tab through cards, Space to pick up, move, drop
- **Inline editing**: click title → edit → save → verify
- **Quick complete**: checkbox → task moves to Done
- **Task modal**: open → edit all fields → save → verify
- **Team invites**: send invite → accept → verify access
- **AI task creation**: natural language input → task created with correct fields
- **Agent API**: create task via API key → verify in UI
- **Mobile**: responsive layout, bottom sheet, touch DnD
- **PWA**: install prompt, offline cache, service worker

### What to Mock
- OpenAI API responses
- OAuth providers (Google, GitHub)
- Cloudflare R2 (use local MinIO or mock presign)

### What NOT to Test
- shadcn/ui component internals
- @dnd-kit library behavior
- Next.js framework behavior
- Prisma query generation
- Trivial getters/setters

### Coverage Target
- 70%+ on business logic (permissions, ordering, AI parsing)
- 50%+ on API routes
- E2E coverage of critical user journeys (login → board → task → complete)

---

## Out of Scope

- **Swimlanes** (horizontal grouping by assignee/label)
- **Full offline mode** (read-only cache only)
- **Native mobile apps** (PWA only)
- **Custom fields** (fixed task schema)
- **Time tracking**
- **Gantt/timeline views**
- **Recurring tasks**
- **Task dependencies/blocking**
- **Webhooks** (agent API is pull-based, not push)
- **SSO/SAML** (Google + GitHub OAuth only)
- **Two-factor authentication**
- **Audit log export**
- **Board templates marketplace**
- **Email notifications** (in-app only via presence/toasts)
- **Slack/Discord integration** (agent API enables this externally)
- **Git integration** (agent API enables this externally)
- **Billing/payment processing** (free tier only for v1)
- **Admin dashboard** (beyond team settings)
- **Analytics/metrics dashboard**
- **Multi-language/i18n** (English only for v1)
