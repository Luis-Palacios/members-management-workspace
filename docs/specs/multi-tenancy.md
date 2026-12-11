# Multi-tenancy: ministries, churches and Row Level Security (cross-repo spec)

Today everything belongs to one church, Petra Managua, and one person has one role. This spec
makes **the church the tenant**: every record belongs to one church, a person holds roles **per
church**, and a **ministry** groups churches (Ministerio Cristiano Petra: Petra Managua, Petra
Carretera Sur). Postgres **Row Level Security** in membership-management keeps one church's data
out of another's, under the application's own checks. Petra Carretera Sur and a second ministry
are onboarded after it ships. Products (the future Guests product) are kept in mind: a product is
a set of permissions a church turns on.

**Status:** drafted Dec 10, 2026. Not started. No rush: getting it right comes first.

- **Depends on:** `remove-legacy-db.md` (done first, so there is no second database to make
  tenant-aware), `roles-and-permissions.md` (its *Multi-tenant later* section is this spec).
- **Repo handoffs (the work, stage by stage):**
  - `auth-server/docs/MULTI-TENANCY-HANDOFF.md`
  - `membership-management/docs/MULTI-TENANCY-API-HANDOFF.md`
  - `staff-app/docs/design/MULTI-TENANCY.md`
  - `management-infra`: the database role and the deploy, in `DEPLOYMENT-ROADMAP.md`.
- **Branch name in every repo:** `feature/multi-tenancy`.
- **Permissions:** `invites` is replaced by better-auth's own `invitation` (create, cancel), and
  `member` (update, delete) is added for church user management (rules 13, 14). `adminAccounts`
  stays, now per church. No new app resource.
- **Design:** new boards on the Staff App canvas before the staff-app stage (step 1 below): the
  Users page as the church's people with access (roles, remove), the remove dialog, the no-church
  page, accepting an invite with an existing account, and the church switcher for someone in two
  ministries. The switcher itself already exists (`components/brand/church-context.tsx`).

## Implementation order

1. **Design** (`design-canvas/`): the boards above, approved on the canvas.
2. **auth-server:** ministries, churches as organizations, roles per church, platform role,
   invitations, the session and JWT contract, church-aware internal routes, the data migration,
   the platform scripts.
3. **membership-management, part 1:** the `churches` table and its settings, `church_id` on every
   table with the backfill, composite keys, the tenant context from the JWT, church-aware workers
   and internal routes.
4. **membership-management, part 2:** Row Level Security, the application database role, and the
   test that every table is covered. With `management-infra`: the role in RDS and its SSM
   parameter.
5. **staff-app:** the church context from the session, the switcher on real churches, the Users
   page, invitations, the no-church page, `?church=` links, settings from `GET /me`.
6. **Deploy** all of it in one window (see *Deploy*), then onboard Petra Carretera Sur with the
   scripts (see *Onboarding*).

Steps 2 and 3 **can run in parallel**: this spec fixes the JWT claims, the internal routes and the
church ids they share. Step 4 waits for step 3's review (it builds on its columns and keys). Step 5
waits for step 2's review: it builds on the organization plugin's real client API and session
shape. Learning mode for steps 3 and 4 (RLS and composite keys are new here).

## Rules (decided, don't reopen)

### Tenants

1. **The church is the tenant.** Members, guests, small groups, reports, care, prayer, notifications:
   every row belongs to exactly one church. A **ministry** has a name, a slug, a logo and its
   churches, and no data of its own. Moving a member between churches is not in this spec.
2. **One shared database per service, isolated by `church_id`.** No database or schema per tenant.
3. **Ids.** A church id is a better-auth organization id (text). Petra Managua's is fixed:
   **`petra-managua`**, the id staff-app already uses (`config/site.ts`, the `ekk_church` cookie).
   Ministerio Cristiano Petra's ministry id is **`petra`**. Churches created later get generated
   ids. Row ids stay global integer sequences.
4. **Nothing crosses churches.** No cross-church list, dashboard or search. Someone with roles in
   two churches switches between them (rule 9). Ministry-wide views are *Later*.

### People and roles

5. **One account per person, roles per church.** A user is a member (better-auth organization
   `member`) of any number of churches, in any ministries, with **one or more roles** in each
   (`member.role` holds a comma-separated list; permissions are the union). The roles and what they
   grant don't change (`roles-and-permissions.md`, rule 5); `statements.ts` stays the only map.
6. **Platform role vs church roles.** `user.role` (admin plugin) becomes the **platform** role:
   `user` (everyone, the default) or `platformAdmin` (the people running ekklesiaio: create
   ministries and churches, ban accounts, impersonate for support). **A platform role grants no
   church data**: a platform admin sees a church only if they hold a role in it. `pending` stops
   being a role: a user with no church is the "no church yet" state (rule 11).
7. **The existing data becomes Petra Managua.** Every current user with a role other than `pending`
   becomes a member of `petra-managua` with that role. Every user's `user.role` becomes `user`; the
   migration script makes the people named on its command line `platformAdmin` (no emails in the
   repo).
8. **A member link is per church.** `members.user_id` is unique within a church, not globally: the
   same person can be a member in Petra Managua and a leader in Carretera Sur. "Your member" is the
   member linked to you **in the current church**.

### The current church

9. **The current church is the session's active church** (`session.activeOrganizationId`).
   Switching changes it for every tab of that browser. After a switch a list page stays put and
   reloads for the new church; a detail page (a record of the old church) goes back to its
   section's list, as `pathAfterChurchSwitch` already does, now for every section with detail pages.
   The `ekk_church` cookie goes away.
10. **Signing in picks the church you used last** (`user.lastChurchId`, kept when you switch), if
    you still hold a role there; otherwise your first church by ministry name, then church name.
11. **No church, no app.** A signed-in user with no church sees the no-church page (today's
    `/needs-role`, new copy below) and nothing else. Losing your last church while signed in sends
    you there on the next request; losing the active one switches you to another (rule 10).
12. **Links name their church.** Every link in an email or push notification carries
    `?church=<id>`. staff-app switches to that church first if you hold a role there, then drops
    the parameter. If you don't, the page shows its usual not found.

### Managing people in a church

13. **The Users page is the current church's people.** It lists the church's members (better-auth
    organization members) and its open invitations. With `member: update` you change someone's
    roles (several at once); with `member: delete` you remove them from the church (their account
    and their other churches stay). Admin and elder have both, as they could change roles before.
14. **`adminAccounts: manage` is per church.** Only a church `admin` can give, change or take away
    the `admin` role in that church, or remove a church admin (`user-admin-actions.md`, rules 5–7,
    now within a church). Nobody changes or removes their own roles.
15. **Banning is a platform action.** A ban locks the account everywhere, so only `platformAdmin`
    can ban or unban. Elders, who could ban before, remove from the church instead.
16. **Invitations are per church**, with better-auth's organization invitations: an email, a church
    and one or more roles. `better-invite` is removed. Accepting needs an account with that email:
    a new person signs up (email pre-filled) and verifies it, someone with an account signs in, then
    the invitation is accepted. The member link (member-user-linking spec, D1) now matches by email
    **within the invitation's church**. Who may invite to which role follows rule 14.
17. **Open `better-invite` invitations are not migrated.** The migration lists them; the admin
    sends them again. There are only a few.

### Products

18. **A product is a set of resources; a church turns products on.** `statements.ts` tags each
    resource with its product. Today every app resource is `members`. A church has
    `products` (default `["members"]`); permissions for resources of a product the church doesn't
    have are dropped when they are computed. The Guests product adds its own resources and roles
    later, with no change to this shape.
19. **One auth-server and one account for every product.** Single sign-on across subdomains and the
    product switcher are decided in the Guests product spec; nothing here prevents them (the session
    cookie can move to `.ekklesiaio.com` later).

### Settings per church

20. **Church settings move from environment variables to the church.** In membership-management's
    `churches` table: `timezone` (was `CHURCH_TIMEZONE` in membership-management and staff-app),
    `guest_groups_enabled` (was `GUEST_GROUPS_ENABLED`), `report_reminder_day` and
    `report_reminder_time` (were `REPORT_REMINDER_DAY` / `_TIME`). Petra Managua's row is seeded from
    today's values. The `*_ENABLED` kill switches for emails and notifications stay global: they are
    operations switches, not church settings.
21. **Names and branding live in auth-server**: ministry name, slug, initial, logo URL; church name
    and slug. Emails get them from there. Editing settings from the app is *Later*; the scripts set
    them for now.
22. **Notification preferences are per church**, like the rest of the data. Someone in two churches
    sets them in each.

### Isolation in membership-management

23. **Every tenant table has `church_id`**, `NOT NULL`, no default, child tables included (not only
    the main ones), so every RLS policy is the same one line.
24. **Composite keys stop cross-church references.** Every tenant table gets
    `UNIQUE (church_id, id)`, and every foreign key to a tenant table becomes
    `(church_id, x_id) → (church_id, id)`. A row can't point at another church's row, even by a bug.
25. **Unique constraints become per church** (`(church_id, …)`), e.g. `members.user_id`,
    `members.legacy_id`, `guests.legacy_id`, a member's email if unique.
26. **Two layers.** The application filters by the current church (a tenant context set from the
    JWT, applied to every ORM query and filled in on every insert), and **Row Level Security** is the
    net under it: a query that forgets the church returns nothing instead of another church's rows.
    Another church's id is **404**, as out-of-scope is today (`roles-and-permissions.md`, rule 3).
27. **RLS mechanics.** The API and the worker connect as `membership_app`, a role that doesn't own
    the tables and has no `BYPASSRLS`. Each transaction sets `app.church_id` with
    `set_config('app.church_id', :id, true)` (transaction-local, safe with the connection pool).
    Every policy is `USING (church_id = current_setting('app.church_id', true))` with the same
    `WITH CHECK`. No setting means no rows (fail closed). Migrations run as the owner role, which
    bypasses RLS, so backfills still work.
28. **Tables without RLS** are listed in one place and each says why: `churches` (the worker reads
    every church; `membership_app` may only select), `outbox_events` (worker-only; each event carries
    `church_id` and is handled in a transaction with that church set), `alembic_version`. A test fails
    when any other table lacks `church_id`, RLS or its policy.
29. **Workers run church by church.** The reminder trigger walks `churches` and uses each one's
    timezone, day and time. Maintenance jobs set each church in turn. Nothing runs with RLS
    bypassed.
30. **auth-server has no RLS.** Its tables are about accounts and memberships, which span churches
    by nature; its routes check membership explicitly.

## Contracts

### auth-server

- **Plugins:** better-auth `organization` (organization = church), with
  `allowUserToCreateOrganization: false` (only the scripts create churches), roles and `ac` from
  `statements.ts`, and `organizationHooks.afterAcceptInvitation` calling the member-link notifier
  with the church id. `better-invite` is removed. The admin plugin keeps `user.role` as the
  platform role: `defaultRole: 'user'`, `adminRoles: ['platformAdmin']`.
- **Tables** (Drizzle migration): `ministry` (`id`, `name`, `slug` unique, `initial`, `logo_url`
  nullable, timestamps); the plugin's `organization` with additional fields `ministry_id`
  (not null, → `ministry.id`) and `products` (text array, default `{members}`); `member`;
  `invitation`; `session.active_organization_id`; `user.last_church_id` (nullable).
- **Data migration** (a script run once, in the deploy): insert ministry `petra` (Ministerio
  Cristiano Petra, initial `P`, logo `/ministries/petra-mark.png`) and organization `petra-managua`
  (Petra Managua); a `member` row per user whose role isn't `pending`, with that role; every
  `user.role` → `user`; `--platform-admin <email>` (repeatable) → `platformAdmin`; every existing
  session's active church → `petra-managua`; print the open `better-invite` invitations.
- **`statements.ts`:** `permissionsFor(roles: string[], products: string[])`. The app statements
  stay; `invites` is replaced by `invitation: ['create', 'cancel']`, and `member: ['update',
  'delete']` is added, both granted to `admin` and `elder`. A `productOf` map tags each resource
  (all `members` today). Unknown roles still grant nothing (fail closed).
- **Session** (`customSession`, `GET /api/auth/get-session`):

  ```ts
  {
    user, session,                     // session.activeOrganizationId = current church id
    platformRole: 'user' | 'platformAdmin',
    church: { id, name, slug, products: string[],
              ministry: { id, name, slug, initial, logoUrl: string | null } } | null,
    churches: Array<{ id, name, slug,
                      ministry: { id, name, slug, initial, logoUrl: string | null } }>,
    roles: string[],                   // in the current church; [] with no church
    permissions: Record<string, string[]>,  // for the current church; {} with no church
  }
  ```

- **JWT** (`/api/auth/token`): `{ sub, church, roles, perms }`. `church` is the active church id,
  `roles` display only, `perms` for that church. `role` is removed. With no active church there is
  no `church` claim and `perms` is `{}`.
- **Switching:** better-auth's `POST /api/auth/organization/set-active` (`{ organizationId }`); an
  after-hook stores `user.last_church_id`. Session creation picks the church as rule 10 says.
- **Internal routes** (membership-management only, `X-Internal-Token`):
  - `GET /internal/users/with-permission?church=<id>&permission=<resource:action>…`: `church` is
    **required** (400 `church_required` without it); users with every permission **in that
    church**, banned left out.
  - `POST /internal/users/permissions` body `{ churchId, userIds }`: each user's permissions in that
    church (`{}` if not a member there).
  - Email and push payloads from membership-management gain `churchId`. auth-server fills in the
    church and ministry names and adds `?church=<id>` to every link (rule 12). Unknown `churchId` is
    400 `unknown_church`.
- **Invite email:** church and ministry from the invitation's organization, replacing the
  hard-coded names in `src/lib/auth.ts`.
- **Scripts** (`pnpm cli …`, platform only, logged):
  - `create-ministry --id --name --slug --initial [--logo-url]`
  - `create-church --ministry --name --slug --timezone [--reminder-day --reminder-time
    --guest-groups]`: creates the organization, then calls membership-management
    `PUT /internal/churches/{id}` with the settings. Fails as a whole if that call fails.
  - `invite-church-admin --church --email`: sends an invitation with role `admin`.
  - `set-platform-admin --email [--remove]`.

### membership-management

- **`churches` table** (not RLS'd): `id` text PK, `timezone`, `guest_groups_enabled` bool,
  `report_reminder_day` int, `report_reminder_time` time, timestamps. Seeded with
  `petra-managua` from the current settings, which are then removed from `api/config.py` and
  `notifications/config.py`.
- **Migrations, in order:** (1) `churches` + seed; (2) `church_id` on every tenant table, backfilled
  with `petra-managua`, then `NOT NULL`, indexed; (3) per-church unique constraints and the composite
  keys of rules 24–25; (4) grants to `membership_app` and RLS with one policy per table (part 2).
- **Claims:** `AuthClaims` = `{ sub, church: str | None, roles: list[str] = [], perms = {} }`. A
  request to any tenant route with no `church` is **403** `no_active_church`; a `church` with no
  `churches` row is **409** `church_not_set_up`. `has_permission` and `require_permission` don't
  change.
- **Tenant context:** a dependency sets the current church from the claim for the request's
  session (a context variable read by an ORM criteria on every tenant model and by a `before_insert`
  hook that fills `church_id`), and, from part 2, runs `set_config('app.church_id', …, true)` at the
  start of the transaction. Raw SQL names `church_id` explicitly.
- **Current member:** resolved from `(church, sub)` (rule 8).
- **`GET /me`:** `{ user_id, roles, member, leads, church: { id, timezone }, features: { guestGroups
  } }`. `role` is replaced by `roles`; `features` now come from the church row.
- **Internal routes:**
  - `PUT /internal/churches/{id}` body `{ timezone, reportReminderDay, reportReminderTime,
    guestGroupsEnabled }`: creates or updates the row. Validates the timezone (400
    `invalid_timezone`).
  - `POST /internal/member-links/accepted-invite` body gains `churchId` (required); it matches the
    email among that church's members only.
- **Calls to auth-server** send `church` / `churchId` as above; email and push payloads carry
  `churchId`.
- **Outbox:** `outbox_events.church_id` (not null); consumers handle each event with its church
  set.
- **Database roles** (part 2): the owner role (migrations, as today) and `membership_app` (API and
  worker). `MEMBERS_DATABASE_URL` for the app uses `membership_app`; a separate
  `MEMBERS_MIGRATION_DATABASE_URL` uses the owner (Alembic and the migrate task). Local dev creates both in the Postgres init script; tests
  run as `membership_app` so RLS is tested for real.

### staff-app

- **`getChurchContext()`** (`lib/workspace.ts`) reads `church` and `churches` from the session
  instead of `siteConfig`; `siteConfig.ministry` / `.churches` and the `ekk_church` cookie go away.
  The switcher groups churches by ministry when they span more than one.
- **`switchChurch`** calls `organization.setActive` through the existing `/api/auth/*` proxy, then
  goes where `pathAfterChurchSwitch` says. Its `sectionsWithDetailPages` lists every section with
  `[id]` pages (members, guests, groups, reports, care, care log, prayer, conversations, users).
- **`?church=<id>`:** handled once, in the proxy (middleware) or the `(app)` layout: switch if the
  id is in `churches`, then redirect to the same URL without it.
- **Timezone:** from `GET /me` (`church.timezone`), through one cached helper; the
  `CHURCH_TIMEZONE` env variable goes away.
- **Users page:** organization members and invitations of the current church; change roles
  (multi-select, rule 14 limits); remove from church; ban and unban only for `platformRole ===
  'platformAdmin'`. Inviting uses `organization.inviteMember` with one or more roles.
- **Accept invite** (`app/(auth)/accept-invite`): sign up or sign in as rule 16 says, then
  `organization.acceptInvitation`.
- **Permissions:** `lib/auth/permissions.ts` drops `invites`, adds `invitation` and `member`.
  `lib/auth/roles.ts` keeps the role labels; `pending` goes.

### Copy (en / es)

- No-church page: title *"You don't have access to a church yet"* / *"Todavía no tienes acceso a
  ninguna iglesia"*; body *"Ask someone at your church to invite you. When they do, you'll get an
  email."* / *"Pídele a alguien de tu iglesia que te invite. Cuando lo haga, te llegará un
  correo."*
- Remove from church: button *Remove from church* / *Quitar de la iglesia*; dialog *"Remove
  {name} from {church}? They keep their account and any other churches."* / *"¿Quitar a {name} de
  {church}? Conserva su cuenta y sus otras iglesias."*; confirm *Remove* / *Quitar*.
- Roles field: *Roles* / *Roles*, help *"Choose one or more."* / *"Elige uno o más."*
- Switched by a link: toast *"Now in {church}"* / *"Ahora estás en {church}"*.

## Deploy

One window, in this order: auth-server (then its data migration script), the membership-management
migrations (as the owner), membership-management, staff-app. Invitations are unavailable between
the auth-server and staff-app deploys (a few minutes). Tokens minted before the window have no
`church` claim and get 403 until staff-app mints new ones (one request). RLS (part 2) may ship in
the same window or a later one, but **before any second church is created**.

## Onboarding (after the deploy, not code)

1. `create-church --ministry petra --name "Petra Carretera Sur" --slug petra-carretera-sur
   --timezone America/Managua`.
2. `invite-church-admin` for their admin, who invites the rest from the Users page.
3. Ministry B: `create-ministry`, then the same two steps.

## Later (not in this spec)

- Ministry-wide views (a pastor across a ministry's churches), ministry-level roles.
- Moving a member between churches.
- Editing church and ministry settings, and uploading a logo, from the app; a platform admin page.
- The Guests product: its service, front end, subdomain, single sign-on and product switcher.
- Notifications from your other churches in the bell (today it shows the current church only).
- Per-church URLs (`/c/<slug>/…`) so two tabs can be in two churches.
