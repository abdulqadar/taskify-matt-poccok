## Parent

#1 (Project scaffold + auth)

## What to build

After a user signs in for the first time, automatically create a "Personal Team" for them. Users can then create additional teams, manage members, and navigate between teams. The sidebar shows the current team and its boards.

## Acceptance criteria

- [ ] On first login, auto-create a "Personal Team" owned by the user
- [ ] Team model: id, name, slug (unique), ownerId, createdAt, updatedAt
- [ ] TeamMember model: teamId, userId, role (OWNER, ADMIN, MEMBER, VIEWER)
- [ ] Team CRUD: create, rename, delete (owner only)
- [ ] Team settings page: rename team, view members list
- [ ] Sidebar shows current team name, team switcher dropdown
- [ ] API: POST /api/teams, GET /api/teams, PATCH /api/teams/:id, DELETE /api/teams/:id
- [ ] Permission middleware: only owner can delete team
- [ ] E2E test: sign in → personal team created → create second team → switch between teams

## Blocked by

- #1
