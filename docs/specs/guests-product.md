# Guests product (planning notes)

**Status:** product overview (Dec 11, 2026). Split into four specs — start with
[`guests-foundation.md`](guests-foundation.md) (drafted Dec 11, 2026), followed by
`guests-assimilation.md`, `guests-events.md` and `membership-applications.md`. Builds on
`multi-tenancy.md` (rules 19–20: a product is a set of permissions a church turns on; one
auth-server and one account for every product).

## The product (Luis's notes, Dec 11, 2026)

Members management is what exists today. Guests management is about people who come to church for
the first time, until they become members:

1. **Register first-time guests** at a worship service.
2. **Track their attendance** at worship services (normally Sunday services).
3. **Attendance reports for the assimilation team**, so they can reach guests who stopped coming:
   "guests who didn't come this Sunday", "guests who missed two Sundays in a row", and so on.
4. **Follow-up log:** the assimilation team calls or emails them, then records the outcome as
   feedback for whoever reaches them next.
5. **Events** that are part of the membership process: classes, a get-to-know-the-staff event and
   similar. Guests are invited and their attendance is tracked.
6. **Membership application:** guests answer online questions defined by the church, and are
   shown the church's faith documents (what the church believes, a member's commitments and
   benefits, and so on).

Guests who join a small group are already handled in members management (guest small groups,
`guest-small-groups.md`, `inactive-guests.md`).

## The decision: fold into members management, or a separate product

Leaning: a separate product, a **NestJS API** and its own **Next.js front-end**.

For a separate product:
- Neither front-end nor back-end grows too many features; elders don't get one huge menu, and the
  code doesn't hide many menu items per role.
- NestJS experience, and real service boundaries (guests already take part in guest groups in
  members management).

Worries:
- More AWS cost.
- Repeated layout and common components across two front-ends; an internal published library was
  painful to manage, publish and keep updated in the past.
- Elders would move between products, pages and apps (PWA for now); single sign-on helps but
  doesn't solve everything.

### Analysis (Claude, Dec 11, 2026)

**Extra AWS cost.** Today (`management-infra/DEPLOYMENT-ROADMAP.md`, *Cost estimate*): ~$65–80/mo,
three ARM Fargate tasks at 0.25 vCPU / 0.5 GB, one ALB, one RDS `db.t4g.micro`, fck-nat. ARM
Fargate in `us-east-2` is ~$0.0324/vCPU-hour and ~$0.0036/GB-hour, so one 0.25 vCPU / 0.5 GB task
running 24/7 is **~$7.20/mo**.

| Added | ~$/mo |
| --- | --- |
| guests-api (NestJS), 0.25 vCPU / 0.5 GB | 7 |
| guests front-end (Next.js), 0.25 vCPU / 0.5 GB (1 GB if it needs it: ~9) | 7–9 |
| Same ALB, one more listener rule (host or path) | 0 (+ a little LCU) |
| Same RDS instance, new `guests` database | 0 (watch memory and connections on the micro) |
| ECR, CloudWatch Logs | 1–2 |
| **Total** | **~15–18** (to ~$80–100/mo in all) |

Only if done the expensive way: a second ALB (~$16 + $7 for its two IPv4) or a second RDS (~$14)
would add ~$37 more. Neither is needed. Without a separate front-end (API only) it's ~$8–9.

**The bigger issue is data ownership, not cost.** Guests are already a kind of person in
membership-management (`guests` table, guest groups, reports, timeline, inactive status). A guests
service must **own** guests, or there are two guest records per person. So the Guests product means
moving guest records out of membership-management: the guests service owns the guest,
membership-management keeps only a reference (string id, no FK, as with `members.user_id`) for guest
groups and reports, kept in sync by events (membership-management already has an outbox). The
guest → member hand-off (an approved application creates a member) is the main cross-service flow.

**The front-end worries have a middle path: Next.js multi-zones.** Two Next.js apps served under
**one domain** by path (`/guests/*` to the guests app, the rest to staff-app; an ALB path rule).
Same origin means the same session cookie (no single sign-on work), **one installed PWA**, one
menu with a product switcher, while each app is built and deployed on its own. Moving between zones
is a full page load. For shared layout, a **pnpm workspace** (staff-app and guests-app plus a
`packages/ui` in one repo) shares code without publishing or versioning a library; HeroUI already
covers most components, so what's shared is mostly the shell, auth glue and design tokens.

**The menu problem is solved by products, not by repos.** Elders who use both products need a
switch either way; within each product the menu stays small. The permission model already drops
what a church hasn't turned on.

**Also to plan for:**
- **Public, unauthenticated pages:** guest self-registration (QR card at the service) and the
  membership application. A different security posture from the staff app (rate limits, spam,
  no session).
- **Sunday check-in:** fast attendance entry by ushers on phones or a tablet, maybe offline.
- **Contact channels:** calls and email today; WhatsApp is likely what people answer.
- **Cross-product views:** the For you page, the bell and the person timeline may want guest
  events.
- **Emails and push:** reuse auth-server's sending or give guests-api its own.

## Answers (Luis, Dec 11, 2026)

1. **The assimilation team is its own group of people** (not the elders). Attendance is recorded
   differently in each church. At Petra, volunteers keep track by spotting people themselves, and
   Petra wants a better way.
2. **Registration is at a welcome table in the lobby.** First-time visitors are invited to go
   there if they want to; a volunteer writes down their name and phone number.
3. **A guest in a guest small group is the same person** the assimilation team follows. The
   welcome volunteers and the guest group leader work together on attendance. Some guests skip the
   table and go straight to a guest small group, so a guest can first appear in either place.
4. **Selling each product on its own** would be great.
5. **Contact is by phone calls and email**, mostly.
6. Repo layout: not familiar with pnpm workspaces; wants to know what it means for CI/CD (see
   below).

### What the answers imply (Claude, Dec 11, 2026)

- **guests-api owns the guest for every church**, whichever products the church has. The *Guests
  product* is the set of features sold (Sunday attendance, follow-up, events, the application).
  A church with only Members still creates guests in guest groups; membership-management creates
  them through guests-api and keeps the id. Selling separately works because the product is
  permissions, not where the data lives.
- **Attendance has a source:** a welcome-table volunteer, an usher spotting people, a guest group
  report, later a self check-in. Reports count all of them. Guest group attendance reaches
  guests-api as events from membership-management.
- **Events between services:** membership-management's outbox already exists; publishing to
  SNS/SQS costs pennies at this volume and is the natural NestJS microservices exercise.
- **Phone number is the key for duplicates** (stored as E.164, `+505…`): a returning guest who goes
  to the table again is matched, not created twice. Phone screens open `tel:` links.
- **The first screens are for volunteers on phones:** a fast welcome-table form, and a spotting
  list ("who did I see today") of recent guests. Public pages wait for the membership application.
- **Follow-up log** per guest: call or email, outcome, note for the next person.

### Repo layout: a pnpm workspace (monorepo) for the two front-ends

A pnpm workspace is one git repo with several packages, one `pnpm install` and one lockfile:

```
staff-app/                (the repo; could be renamed, GitHub keeps a redirect)
  apps/members/           today's staff-app
  apps/guests/            the guests front-end
  packages/ui/            shell, sidebar, tokens, shared components
  pnpm-workspace.yaml     packages: ['apps/*', 'packages/*']
```

The apps import `@ekklesiaio/ui` as `"workspace:*"`: it's the folder next to them, never published,
never versioned. A change to it is seen by both apps in the same commit.

**CI/CD does not have to build and deploy both.** CI/CD isn't built yet
(`management-infra` Phase 10), so this goes into it from the start:
- One workflow per app, with **path filters**: the guests workflow runs on `apps/guests/**`,
  `packages/**`, `pnpm-lock.yaml` and its Dockerfile; the members one likewise. A change in one app
  builds and deploys only that app.
- A change to `packages/ui` or the lockfile builds and deploys **both**. That is wanted: both zones
  must look the same, so they ship the shared shell together.
- Each app keeps its own Dockerfile, ECR repo, task definition and ECS service, and deploys on its
  own with `deploy.sh`. The Docker build runs from the repo root and copies only that app and its
  packages (`pnpm deploy --filter` or `turbo prune`).
- Turborepo or Nx can work out what changed and cache builds; with two apps, path filters are
  enough. Add Turborepo later if builds get slow.

**Also to weigh:**
- **Same dependency versions** for both apps (one lockfile): Next.js, HeroUI and React are
  upgraded together. Good for one look across zones, but an upgrade has to work in both.
- **Multi-zones details:** the guests app uses `basePath: '/guests'`; links between zones are plain
  `<a>` (a full page load), not `<Link>`. One PWA manifest and service worker, owned by the members
  app with scope `/`, serve both zones, push included.
- **Workflow:** the "one repo per subagent" rule becomes one app per subagent; two subagents in the
  same repo need separate worktrees. Branch names stay as they are.
- **Moving staff-app into `apps/members`** is one commit of `git mv` (history follows with
  `git log --follow`); the Dockerfile, compose's build context and the docs paths change with it.
- **Alternative:** a separate `guests-app` repo that copies the shell. Simpler setup, but the shell
  drifts, which is the pain this avoids.

### Navigation across products (proposal, Dec 11, 2026)

- **A product switcher, not one merged menu.** The sidebar shows only the current product's menu;
  a switcher at its top (the church switcher's place, or next to it) changes product. On phones it
  sits in the header next to the church.
- **Only people with access to more than one product see it.** An assimilation volunteer sees only
  Guests; a small group leader only Members; no switcher for either.
- **The URL says the product** (`/guests/...` is the guests zone), so a link or a notification
  opens the right product, and the switcher follows. Landing after sign-in: the last product used.
- **Shared across products:** the user menu, church switcher, the bell (notifications from both),
  and later a search over people that finds members and guests.
- **Open:** the guest detail page. Members today has a Guests page for guest groups; with the Guests
  product on, it should link to the guests zone's guest page instead of having its own.
- To draw on the canvas before the spec.

## Repo names (decided Dec 11, 2026)

Done before moving guests. The repos move to a GitHub organization **`ekklesiaio`** with short
names (GitHub redirects the old URLs after a transfer and a rename):

| Now (`Luis-Palacios/…`) | New (`ekklesiaio/…`) |
| --- | --- |
| `members-management-workspace` (folder `members-management`) | `ekklesiaio` |
| `staff-app` | `web` |
| `membership-management` | `members-api` |
| *(new)* | `guests-api` |
| `auth-server` | `auth-server` |
| `management-infra` | `infra` |
| `ekklesiaio-landing` | `landing` |
| `design-canvas` | `design-canvas` |

**Rules for the rename:**
- **Repo and folder names change; runtime names don't, yet.** Compose service names, internal
  hostnames (`membership-management:8000`), env var names, ECR repositories, ECS services and
  task definitions keep the old names until Terraform rebuilds them (`infra` Phase 11). Docs say
  "members-api" for the repo and keep the old name where they mean the running service.
- **Before CI/CD (`infra` Phase 10)**, so the GitHub OIDC trust is written for the new names.
- Moving `web` into `apps/members` + `packages/ui` is a separate, later step (the guests front-end
  work), not part of the rename.

**Steps:**
1. Luis creates the `ekklesiaio` organization on github.com (Free plan; the API can't create
   organizations).
2. Transfer and rename each repo (`gh api repos/Luis-Palacios/<old>/transfer -f new_owner=ekklesiaio
   -f new_name=<new>`). Open PRs, issues, branch protection and history move with them
   (`infra` PR #37 is open).
3. Reconnect what's tied to the account: the review bot's GitHub App on the organization; Vercel's
   GitHub app on the organization and the landing project relinked.
4. Each clone: `git remote set-url origin git@github.com:ekklesiaio/<new>.git`, folder renamed.
5. References, one `chore/rename-repos` branch and commit per repo: `CLAUDE.md`, `AGENTS.md`,
   `GEMINI.md`, READMEs, compose build contexts (`../staff-app`), workspace skills and hooks (the
   repo lists in `session-status.mjs` and `branch-name.mjs`), spec and handoff paths.
6. Last, outside a Claude session: rename the workspace folder `members-management` → `ekklesiaio`
   and move Claude Code's memory folder
   (`~/.claude/projects/-Users-luispalacios-source-repos-members-management` →
   `…-ekklesiaio`), or the memory is lost.
