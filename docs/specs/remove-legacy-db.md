# Remove the legacy SQL Server DB (cross-repo spec)

membership-management reads a second, read-only database: the legacy SQL Server DB (`assimilation`,
on Azure SQL) behind the old .NET church app. Only the Applications page and two `/people` routes
use it, and nobody uses those anymore. This spec removes every trace of that connection. It runs
**before** `multi-tenancy.md`, so there is one less database to make tenant-aware, and so the
container no longer needs Microsoft's ODBC driver.

**Status:** drafted Dec 10, 2026. Not started.

- **Depends on:** nothing.
- **Repo handoffs (the work, stage by stage):**
  - `staff-app/docs/design/REMOVE-LEGACY-DB.md`
  - `membership-management/docs/REMOVE-LEGACY-DB-API-HANDOFF.md`
  - `auth-server/docs/REMOVE-LEGACY-DB-HANDOFF.md`
  - `management-infra`: a runbook entry in `DEPLOYMENT-ROADMAP.md`, no handoff.
- **Branch name in every repo:** `feature/remove-legacy-db`.
- **Permissions:** `membershipApplications` (view, approve, reject) is **removed**.
- **Design:** none. A page and a nav item go away; the canvas boards `Applications*` and
  `ApplicationDetail*` are deleted from `design-canvas/` in the same change.

## Implementation order

1. `staff-app`: remove the Applications pages, the nav item, breadcrumbs, the `membershipApplications`
   resource from `lib/auth/permissions.ts`, `/applications` in `lib/path-after-church-switch.ts`,
   and anything else that calls `/applications` or `/people`.
2. `membership-management`: remove the `applications` and `people` routers, `data/assimilation/`,
   the CLI commands that use it, the `ASSIMILATION_*` settings, `pyodbc`, the ODBC driver in the
   `Dockerfile`, and the docs that describe them.
3. `auth-server`: remove `membershipApplications` from `statements.ts` and every role's grants.
4. `management-infra`: remove `ASSIMILATION_DATABASE_URL` from the task definition, `compose.yaml`,
   `.env.example` and the execution role's SSM policy; delete the SSM parameter after the new task
   definition is running.

Steps 1 to 3 can run in parallel: the contract is "these routes and this permission stop
existing", and nothing new is added. **Deploy in the order above**: staff-app stops calling first,
then the API drops the routes, then auth-server stops granting the permission. A token that still
carries `membershipApplications` is harmless (nothing checks it any more).

## Rules (decided, don't reopen)

1. **Our services stop reading the legacy DB; the DB itself is not ours to delete.** The .NET app
   may still run on it until the Guests product replaces it. Nothing here touches Azure SQL itself;
   shutting it down is a decision for the Guests product spec.
2. **Membership applications are removed, not moved.** The page only listed applications from the
   legacy DB, and approve/reject were stubs that changed nothing. If applications come back, they
   come back as a native feature with their own spec.
3. **`members.legacy_id` and `guests.legacy_id` stay** (nullable, no code reads them). They are the
   `Persona.Id_Persona` link the Guests product will need when it migrates Petra Managua's data from
   the legacy DB. `multi-tenancy.md` makes their unique constraints per church.
4. **No data migration.** Nothing in Postgres came from these routes.
5. **Tests and docs go with the code:** tests for the removed routes, the legacy DB sections of
   `ARCHITECTURE.md`, `README.md`, `CLAUDE.md`, `AGENTS.md`, `ROADMAP.md` and
   `.github/copilot-instructions.md`, and the role × route table.

## Contracts

- **membership-management:** `GET /applications`, `GET /applications/{id}`, `POST /applications/approve`,
  `POST /applications/reject`, `GET /people/{person_id}/events` and
  `GET /people/{person_id}/first-assistance` return **404** (removed). The health check drops its
  `assimilation` entry (`api/main.py`) and reports only the Postgres DB. `get_assimilation_db` /
  `SessionDep` in `api/dependencies.py` go. No migration.
- **auth-server:** `permissionsFor` no longer returns `membershipApplications` for any role. No
  migration.
- **staff-app:** `/applications` and `/applications/[id]` are gone (404 by Next.js). Regenerate the
  API types if they are generated from the OpenAPI schema.
- **management-infra:** a new task definition revision without `ASSIMILATION_DATABASE_URL`; the SSM
  parameter `/ekklesiaio/prod/membership-management/ASSIMILATION_DATABASE_URL` is deleted afterwards.

## Later (not in this spec)

- Shutting down the Azure SQL database (Guests product spec).
- Migrating Petra Managua's guest data from the legacy DB (Guests product spec).
- Native membership applications, if wanted.
