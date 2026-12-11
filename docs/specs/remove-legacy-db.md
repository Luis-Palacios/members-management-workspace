# Remove the legacy SQL Server DB (cross-repo spec)

membership-management read a second, read-only database: the legacy SQL Server DB (`assimilation`,
on Azure SQL) behind the old .NET church app. Only the Applications page and two `/people` routes
used it, and nobody used those any more. This spec removed every trace of that connection. It ran
**before** `multi-tenancy.md`, so there is one less database to make tenant-aware, and the
container no longer needs Microsoft's ODBC driver.

**Status:** done (Dec 10, 2026), merged:
- `auth-server` PR #47 (`f1c0680`)
- `membership-management` PR #94 (`e81fb83`)
- `staff-app` PR #136 (`9f4d90a`)
- `management-infra` PR #34 (`4fd6abe`)
- `design-canvas` PR #16 (`fd2858d`)

**Deployed** (Dec 10, 2026): staff-app `ekklesiaio-staff-app:32`, membership-management
`ekklesiaio-membership-management:27`, auth-server `ekklesiaio-auth-server:16`, then the
management-infra cleanup (all steps of the runbook "Next: deploy remove-legacy-db" in
`management-infra/DEPLOYMENT-ROADMAP.md`, which records the deploy). The details live in code and
in the repo handoffs below; this file keeps the decisions.

- **Repo handoffs:**
  - `staff-app/docs/design/REMOVE-LEGACY-DB.md` (includes the browser checks)
  - `membership-management/docs/REMOVE-LEGACY-DB-API-HANDOFF.md`
  - `auth-server/docs/REMOVE-LEGACY-DB-HANDOFF.md`
  - `management-infra`: the runbook entry above (no handoff).
- **Permissions:** `membershipApplications` (view, approve, reject) was **removed**.
- **Design:** the `Applications*` and `ApplicationDetail*` boards were deleted from the Staff App
  canvas. `Dashboard` and `Sidebar` follow the rename in rule 6.

**Deploy order:**
1. staff-app stops calling the routes.
2. membership-management drops them.
3. auth-server stops granting the permission.
4. Then, in management-infra, after the new membership-management revision is running:
   - update the execution role's SSM policy;
   - delete the `ASSIMILATION_DATABASE_URL` SSM parameter;
   - revoke `membership-sg`'s 1433 egress.

Images of membership-management older than `e81fb83` need `ASSIMILATION_DATABASE_URL`, which is
gone from SSM, the execution role and `membership-sg`'s egress, so they no longer start: never roll
back to one (revision `:26` or earlier). A token that still carries `membershipApplications` is
harmless.

## Rules (decided, don't reopen)

1. **Our services stop reading the legacy DB; the DB itself is not ours to delete.** The .NET app
   may still run on it until the Guests product replaces it. Nothing here touches Azure SQL itself
   (the database, its contained users, its firewall); shutting it down is a decision for the Guests
   product spec. Our own security group's 1433 egress rule is ours and goes.
2. **Membership applications are removed, not moved.** The page only listed applications from the
   legacy DB, and approve/reject were stubs that changed nothing. If applications come back, they
   come back as a native feature with their own spec.
3. **`members.legacy_id` and `guests.legacy_id` stay** (nullable, no code reads them). They are the
   `Persona.Id_Persona` link the Guests product will need when it migrates Petra Managua's data from
   the legacy DB. `multi-tenancy.md` makes their unique constraints per church.
4. **No data migration.** Nothing in Postgres came from these routes.
5. **Tests and docs go with the code.** The legacy DB sections of each repo's docs went, and so did
   the role × route rows. Dated history in handoffs and `DEPLOYMENT-ROADMAP.md` stays.
6. **The staff dashboard tab is "Staff access" / "Acceso del personal"** (decided during the build).
   It was "Applications & access" / "Solicitudes y acceso". Plain "Access" was rejected because the
   sidebar's top-level Access group (Users, Invites) already uses the word. The route stays
   `/dashboard/staff` and the message key is `Nav.dashboardAccess`.
7. **`APPLICATIONS_MEMBERSHIP_API_URL` keeps its name.** It is staff-app's base URL for every
   membership-management client, not the removed feature. Renaming it is a separate chore.

## What changed at the boundaries

- **membership-management:**
  - These routes return 404:
    - `GET /applications`, `GET /applications/{id}`
    - `POST /applications/approve`, `POST /applications/reject`
    - `GET /people/{person_id}/events`, `GET /people/{person_id}/first-assistance`
  - `/health` reports only `databases.members`.
  - The settings no longer read `ASSIMILATION_*`.
- **auth-server:** `permissionsFor` never returns `membershipApplications`.
- **staff-app:** `/applications` and `/applications/[id]` are gone (404). The API types are
  hand-written, so there was nothing to regenerate.
- **management-infra:** `ASSIMILATION_DATABASE_URL` is out of the task definition, `compose.yaml`,
  `.env.example` and the execution role's SSM policy.

## Later (not in this spec)

- Shutting down the Azure SQL database (Guests product spec).
- Migrating Petra Managua's guest data from the legacy DB (Guests product spec).
- Native membership applications, if wanted.
- Renaming `APPLICATIONS_MEMBERSHIP_API_URL` (rule 7).
