# CLAUDE.md (workspace)

Loaded when Claude Code runs from this folder or any service folder under it. Keep it short: it is
a map. Each service's own `CLAUDE.md` has its commands and conventions and wins on detail.

## Layout

`members-management/` is a git repo that tracks only this file, `README.md` and `docs/`. The
services below it are separate repos (see `README.md`):

- `staff-app/`: Next.js 16 staff app, the only front-end. Browser talks only to staff-app.
  Server actions call the two APIs below server-to-server.
- `membership-management/`: FastAPI. Members, small groups, reports, care, prayer. Own Postgres DB
  (`members`); the legacy SQL Server DB was dropped (`docs/specs/remove-legacy-db.md`).
- `auth-server/`: Node + better-auth (Hono, Drizzle, Postgres). Users, sessions, roles, invites.
  Own DB, separate from membership-management's.
- `design-canvas/`: git mirror of the design canvas below (boards as `.dc.html`, `canvas.json`).
  Not a service; any agent may edit it per its `AGENTS.md`, only Claude Code pulls and pushes.
- Planned: Flask and NestJS services; they will be added here as sibling repos.

## How the services talk

- staff-app → auth-server: session cookie (admin/invite endpoints) or a short-lived JWT minted from
  the session (`/api/auth/token`).
- staff-app → membership-management: `Authorization: Bearer <JWT>`. The JWT carries `sub` (user
  id), `role` (display only) and `perms`; membership-management verifies it against auth-server's
  JWKS.
- Databases are separate, so anything that points across services (e.g. `members.user_id`) is a
  string reference with **no foreign key**. The application keeps it consistent.
- What a role can do is defined only in `auth-server/src/permissions/statements.ts`. auth-server
  ships the computed permissions in the session (`permissions`) and the JWT (`perms`); staff-app
  and membership-management check permissions, never role names
  (`docs/specs/roles-and-permissions.md`, which also lists what else to touch when adding a
  resource, action or role).
- The link from a user to their member lives only in membership-management (`members.user_id`).
  The JWT doesn't carry a member id; membership-management resolves it from `sub`.

## Specs and handoffs

- Cross-repo specs: `docs/specs/<feature>.md` (here). They hold the rules, the contracts between
  services and the implementation order.
- Per-repo handoffs follow each repo's existing convention: `staff-app/docs/design/<FEATURE>.md`
  (from `HANDOFF-TEMPLATE.md`), `membership-management/docs/<FEATURE>-API-HANDOFF.md`,
  `auth-server/docs/<FEATURE>-HANDOFF.md`. Stage by stage, one reviewable commit per stage, on a
  feature branch, progress log at the top.
- Design source of truth for the staff app: Claude Design canvas "ekklesiaio Staff App"
  (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1). It is viewed and approved there, and
  changed and kept in history in `design-canvas/`: `/canvas-pull` before editing, edit on a branch,
  `/canvas-push` to show it on the canvas, merge the PR once approved.
- A spec is done when its stages are ticked in each repo's progress log. Then trim the detail that
  now lives in code, and keep only decisions in `docs/specs/`.

## Working across repos

- Implement a feature **one repo per session (or subagent), in the order the spec lists**, and
  commit in that repo. Do not make one commit that spans repos.
- **Subagents when it makes sense.** The main session may run a repo's stage as a subagent instead
  of handing over a prompt: one subagent per repo, working only there, committing on the feature
  branch without pushing; the main session reviews against the spec before any PR. Repos may run
  in parallel **only when the spec already fixes the contract between them** (e.g. an email
  template's name and fields). When a repo builds on another's output that doesn't exist yet
  (generated API types, a new endpoint's real shape), wait for that repo to finish and be reviewed.
  Claude Code sometimes refuses a subagent's new `.md` file as a "report file" (no setting turns it
  off); the subagent then returns the text and the main session writes the file during its review.
- If a stage needs something from another repo that isn't there yet, say so and stop; don't stub it
  in committed code.
- **Branch names** (every repo): `feature/`, `fix/` or `chore/` + lowercase kebab-case. A spec's
  branch is `feature/<slug>` from `docs/specs/<slug>.md`, the same name in every repo it touches;
  `chore/` covers docs, roadmap, deps, Docker, CI and Claude config. One branch per feature per repo:
  follow-ups go on it before the merge, or on `fix/<slug>-<what>` after. A hook blocks other names.
- **Merging**: PRs merge by fast-forward from the terminal (`/sync-main merge`), not GitHub's button, so
  the hashes in handoff progress logs stay the ones on `main`. Squash and rebase are off on GitHub.
- Change files with Edit/Write, not shell scripts (`python3 -c`, `sed -i`, heredocs): the lint hooks
  that run after an edit, and `/rewind`, only see Edit/Write.
- Browser checks go through the `browser-verifier` agent, not Chrome tools in the main session.
- Mention in your final message anything another repo must change (token re-sync, new permission names,
  API type regeneration).
