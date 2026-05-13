## What to build

Initialize the Taskify project with a working Next.js app, database connection, and OAuth authentication. A user should be able to sign in with Google or GitHub and see a basic dashboard.

## Acceptance criteria

- [ ] Next.js 15+ app with App Router, TypeScript, Tailwind CSS, shadcn/ui
- [ ] Prisma ORM configured with PostgreSQL (Supabase/Neon compatible)
- [ ] Auth.js v5 with Google and GitHub OAuth providers
- [ ] Session management: cookie-based, 30-day expiry
- [ ] Protected routes: unauthenticated users redirected to login
- [ ] Basic app shell: sidebar (empty), top bar (user avatar, sign out)
- [ ] `.env.example` with all required env vars documented
- [ ] Database schema includes User model (id, email, name, image, provider, providerId, createdAt, updatedAt)
- [ ] `npm run dev` starts the app, `npm run build` succeeds
- [ ] E2E test: sign in with mocked OAuth → see dashboard

## Blocked by

None - can start immediately
