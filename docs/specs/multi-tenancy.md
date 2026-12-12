# Multi-tenancy: ministries, churches and Row Level Security (cross-repo spec)

Everything used to belong to one church, Petra Managua, and one person had one role. This spec made
**the church the tenant**: every record belongs to one church, a person holds roles **per church**,
and a **ministry** groups churches (Ministerio Cristiano Petra: Petra Managua, Petra Carretera Sur).
Postgres **Row Level Security** in membership-management keeps one church's data out of another's,
under the application's own checks. Products (the future Guests product) are kept in mind: a product
is a set of permissions a church turns on.

**Status:** done (Dec 11, 2026), merged:
- `design-canvas` PR #17 (`1d9363b`): the "Multi-tenancy" page on the Staff App canvas
- `auth-server` PR #48 (`e45809b`)
- `membership-management` PR #95 (`40a64c1`)
- `staff-app` PR #137 (`cb4a85c`)
- `management-infra` PR #35 (`d00a3ad`): church settings out of config, the deploy runbook and its record

**Deployed** (Dec 11, 2026): auth-server `ekklesiaio-auth-server:18`, membership-management
`ekklesiaio-membership-management:28`, staff-app `ekklesiaio-staff-app:33` (steps 1–8 of the runbook
"Next: deploy multi-tenancy" in `management-infra/DEPLOYMENT-ROADMAP.md`, which records the deploy).
The details live in code and in the repo handoffs; this file keeps the decisions.

- **Repo handoffs:**
  - `auth-server/docs/MULTI-TENANCY-HANDOFF.md`
  - `membership-management/docs/MULTI-TENANCY-API-HANDOFF.md` (includes *Local setup*: the
    `members_app` role and `.env` lines)
  - `staff-app/docs/design/MULTI-TENANCY.md` (includes the browser checks)
  - `management-infra`: "Next: deploy multi-tenancy" in `DEPLOYMENT-ROADMAP.md` (PR #35).
- **Depends on:** `remove-legacy-db.md`, `roles-and-permissions.md` (its *Multi-tenant later*
  section is this spec).
- **Permissions:** `invites` was replaced by better-auth's own `invitation` (create, cancel), and
  `member` (update, delete) was added, both for admin and elder. `adminAccounts: manage` (admin only)
  is per church. `user:*` and `session:*` are no longer granted to church roles (ban is platform
  only). No new app resource.

## Rules (decided, don't reopen)

### Tenants

1. **The church is the tenant.** Members, guests, small groups, reports, care, prayer, notifications:
   every row belongs to exactly one church. A **ministry** has a name, a slug, an initial, a logo
   and its churches, and no data of its own. Moving a member between churches is not in this spec.
2. **One shared database per service, isolated by `church_id`.** No database or schema per tenant.
3. **Ids.** A church id is a better-auth organization id (text). Petra Managua's is fixed:
   **`petra-managua`**; Ministerio Cristiano Petra's ministry id is **`petra`**. Churches created
   later get generated ids. Row ids stay global integer sequences.
4. **Nothing crosses churches.** No cross-church list, dashboard or search. Someone with roles in
   two churches switches between them (rule 9). Ministry-wide views are *Later*.

### People and roles

5. **One account per person, roles per church.** A user is a member (better-auth organization
   `member`) of any number of churches, with **one or more roles** in each (`member.role` is a
   comma-separated list; permissions are the union). `statements.ts` stays the only map from roles
   to permissions; `user` is a church role too.
6. **Platform role vs church roles.** `user.role` is the **platform** role: `user` (default) or
   `platformAdmin` (create ministries and churches, ban, impersonate for support). **A platform role
   grants no church data.** `pending` is gone: a user with no church is the no-church state (rule 11).
7. **The existing data became Petra Managua.** Every user with a role other than `pending` became a
   member of `petra-managua` with that role; every `user.role` became `user`; the migration script
   makes the people named with `--platform-admin <email>` (verified emails only) `platformAdmin`.
8. **A member link is per church.** `members.user_id` is unique within a church. "Your member" is the
   member linked to you **in the current church**; the JWT carries no member id.

### The current church

9. **The current church is the session's active church** (`session.activeOrganizationId`), for
   every tab of that browser. After a switch a list page stays and reloads for the new church; a
   detail page goes to its section's list with a full page load (a soft navigation kept the old
   church in the cached layout). No `ekk_church` cookie.
10. **Signing in picks the church you used last** (`user.lastChurchId`, not updated while
    impersonating), if you still hold a role there; otherwise your first church by ministry name,
    then church name.
11. **No church, no app.** A signed-in user with no church sees only the no-church page
    (`/needs-role`), which lists the invitations waiting for them.
12. **Links name their church.** Every email and push link carries `?church=<id>`. staff-app's proxy
    switches on a real `GET` page load only (never a prefetch or a server action) if you hold a role
    there, shows *"Now in {church}"*, and drops the parameter; an unknown id is dropped silently.

### Managing people in a church

13. **The Users page is the current church's people** and its open invitations. With
    `member: update` you change someone's roles; with `member: delete` you remove them from the
    church (their account and other churches stay).
14. **Only a church `admin` manages admins** (`adminAccounts: manage`): gives, changes or takes away
    the `admin` role, or removes an admin. Nobody changes or removes their own roles.
15. **Banning is a platform action** (it locks the account everywhere): only `platformAdmin` bans or
    unbans.
16. **Invitations are per church** (better-auth organization invitations: an email, a church, one
    or more roles; `better-invite` is gone). Accepting needs an account with that email, verified.
    The member link matches by email **within the invitation's church**. Invite dialogs default to
    the `user` role.
17. **Old `better-invite` invitations are not migrated.** The migration lists them; the admin sends
    them again.
18. **Marking a linked member inactive removes their user from the church** (decided in the build;
    it used to ban). Reactivating doesn't bring access back: the Account card offers *Invite
    again…*, and shows the pending invitation once sent.

### Products

19. **A product is a set of resources; a church turns products on.** `statements.ts` tags each
    resource with its product (all `members` today); a church has `products` (default
    `["members"]`), and permissions for products it doesn't have are dropped.
20. **One auth-server and one account for every product.** Single sign-on and the product switcher
    are for the Guests product spec.

### Settings per church

21. **Church settings live on the church**, in membership-management's `churches` table: `timezone`,
    `guest_groups_enabled`, `report_reminder_day` (**ISO weekday 1–7**, 6 = Saturday) and
    `report_reminder_time` (no offset). `CHURCH_TIMEZONE`, `GUEST_GROUPS_ENABLED` and
    `REPORT_REMINDER_*` are gone. Petra Managua's row is seeded with America/Managua, guest groups on,
    6, 08:00. The email and push kill switches stay global.
22. **Names and branding live in auth-server** (ministry name, slug, initial, logo; church name,
    slug). Emails get them from there. Editing from the app is *Later*; the `pnpm cli` scripts
    (`create-ministry`, `create-church`, `invite-church-admin`, `set-platform-admin`) set them.
23. **Notification preferences are per church.**

### Isolation in membership-management

24. **Every tenant table has `church_id`**, `NOT NULL`, child tables included.
25. **Composite keys stop cross-church references:** `UNIQUE (church_id, id)` on every tenant table,
    and foreign keys `(x_id, church_id) → (id, church_id)`. Unique constraints are per church.
26. **Two layers.** The application filters by the current church (a tenant context from the JWT,
    on every ORM query and insert), and **RLS** is the net under it. Another church's id is 404. No
    `church` claim is 403 `no_active_church`; a church with no `churches` row is 409
    `church_not_set_up`.
27. **RLS mechanics.** The API and the worker connect as **`members_app`** (the existing app role:
    doesn't own the tables, no `BYPASSRLS`). Each transaction sets `app.church_id`
    (transaction-local); every policy is `church_id = current_setting('app.church_id', true)` with
    the same `WITH CHECK`. No setting means no rows. RLS is `ENABLE`d, not `FORCE`d: migrations run
    as the owner (`MEMBERS_MIGRATION_DATABASE_URL`), which bypasses it.
28. **Tables without RLS** (`NO_RLS_TABLES`): `churches` (the worker reads every church; the app role
    writes it through `PUT /internal/churches/{id}`), `outbox_events` (each event carries
    `church_id`), `alembic_version`. A test fails when any other table lacks `church_id`, RLS or
    exactly one policy.
29. **Workers run church by church**, with each church's settings; nothing runs with RLS bypassed.
30. **auth-server has no RLS.** Its routes check membership explicitly.

## Contracts (as built)

- **Session:** `{ user, session, platformRole, church | null, churches, roles, permissions }`;
  `church` and each of `churches` carry `{ id, name, slug, ministry: { id, name, slug, initial,
  logoUrl } }`.
- **JWT:** `{ sub, church?, roles, perms }`. No `role` claim. No active church: no `church`, `perms`
  is `{}`.
- **Internal routes** take the church: `with-permission?church=` (required), `permissions`
  `{ churchId, userIds }`, email and push payloads `churchId` (auth-server adds the names and
  `?church=`), `PUT /internal/churches/{id}`, `accepted-invite` `churchId`.
- **`GET /me`:** `{ user_id, roles, member, leads, church: { id, timezone }, features }`.

## Deploy (done Dec 11, 2026)

One window: RDS snapshot (`ekklesiaio-prod-pre-multi-tenancy-2026-12-11`), membership-management
scaled to 0, auth-server migrate and data migration (16 members into `petra-managua`; no open
better-invite invitations), auth-server, membership-management migrate (as the owner) and service (as
`members_app`), staff-app, then management-infra #35 merged. The runbook and what the window taught
(register a revision before a one-off task on it; set a stopped service's revision and its count in
separate calls) are in `management-infra/DEPLOYMENT-ROADMAP.md`.

**Never roll back** to auth-server `:16` or older, membership-management `:27` or older, or
staff-app `:32` or older: they don't know churches, and an old membership-management sees no rows
under RLS and fails every insert. Fix forward, or restore the snapshot above (losing everything
written since).

## Onboarding (after the deploy, not code)

1. `create-church --ministry petra --name "Petra Carretera Sur" --slug petra-carretera-sur
   --timezone America/Managua`.
2. `invite-church-admin` for their admin, who invites the rest from the Users page.
3. Ministry B: `create-ministry`, then the same two steps.

## Later (not in this spec)

- Ministry-wide views and ministry-level roles.
- Moving a member between churches.
- Editing church and ministry settings, and logos, from the app; a platform admin page.
- The Guests product: its service, front end, subdomain, single sign-on and product switcher.
- Notifications from your other churches in the bell.
- Per-church URLs (`/c/<slug>/…`) so two tabs can be in two churches.
