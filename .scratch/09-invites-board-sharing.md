## Parent

#2 (Team creation + personal team on signup)

## What to build

Team owners can invite users by email. Invited users receive a link, create an account (or log in), and join the team with the assigned role. Boards can also be shared with specific users outside the team.

## Acceptance criteria

- [ ] Invite model: id, teamId, email, role, token (unique), status (PENDING/ACCEPTED/EXPIRED), expiresAt, createdAt
- [ ] Invite flow: send invite by email → generate token → store invite
- [ ] Invite link: /invite/[token] → shows team name, role, accept button
- [ ] Accept invite: if logged in → join team; if not → redirect to login → then join
- [ ] Expire invites: 7-day expiry, cron or lazy check
- [ ] BoardShare model: boardId, userId, role (VIEWER/MEMBER)
- [ ] Board sharing: add user by email → create BoardShare → user gains access
- [ ] Member management: remove member (admin+), leave team (self-service)
- [ ] API: POST /api/teams/:id/invites, GET /api/invites/:token, POST /api/invites/:token/accept, board share endpoints
- [ ] E2E test: send invite → open link → accept → verify team access → share board with external user → verify access

## Blocked by

- #2
