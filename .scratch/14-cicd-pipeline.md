## Parent

#1 (Project scaffold + auth)

## What to build

Automated CI/CD pipeline: every PR runs lint, typecheck, tests, and build checks. Merged PRs to main auto-deploy to production on Vercel.

## Acceptance criteria

- [ ] GitHub Actions workflow: `.github/workflows/ci.yml`
- [ ] CI steps: lint (ESLint, Prettier), typecheck (tsc), test (Vitest), build check
- [ ] PR preview deployments: Vercel auto-deploys each PR
- [ ] Production deploy: auto-deploy on main merge
- [ ] Environment management: `.env.local` for dev, Vercel dashboard for preview/production
- [ ] Database migrations: `prisma migrate deploy` runs on deploy
- [ ] Test coverage report: uploaded to GitHub check
- [ ] E2E tests: Playwright runs in CI (with testcontainers for Postgres)
- [ ] Verify: open PR → CI runs all checks → merge → auto-deploy succeeds

## Blocked by

- #1
