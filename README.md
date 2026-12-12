# ekklesiaio (workspace)

Umbrella repo for the EkklesiaIO workspace. It tracks only the files shared across services
(`CLAUDE.md`, `docs/`, agent config); every service below is its own git repo in the
[`ekklesiaio`](https://github.com/ekklesiaio) organization, cloned inside this folder and ignored
by this repo's `.gitignore`.

| Folder | What it is | Repo |
| --- | --- | --- |
| `web/` | Next.js 16 + HeroUI v3 staff app (the only front-end) | `git@github.com:ekklesiaio/web.git` |
| `members-api/` | FastAPI microservice: members, small groups, reports, care, prayer | `git@github.com:ekklesiaio/members-api.git` |
| `auth-server/` | Node better-auth service: users, sessions, roles, invites | `git@github.com:ekklesiaio/auth-server.git` |
| `infra/` | Deployment roadmap and infra | `git@github.com:ekklesiaio/infra.git` |
| `landing/` | Public landing page and waitlist | `git@github.com:ekklesiaio/landing.git` |
| `design-canvas/` | Git mirror of the Staff App design canvas (`/canvas-pull`, `/canvas-push`) | `git@github.com:ekklesiaio/design-canvas.git` |

Until Dec 11, 2026 these were `staff-app`, `membership-management`, `management-infra`,
`ekklesiaio-landing` and `members-management-workspace` under `Luis-Palacios`; older docs use those
names and the old URLs redirect. The running services keep their old names for now (see
`CLAUDE.md`).

## Setting up a new computer

```bash
git clone git@github.com:ekklesiaio/ekklesiaio.git ekklesiaio
cd ekklesiaio
git clone git@github.com:ekklesiaio/web.git
git clone git@github.com:ekklesiaio/members-api.git
git clone git@github.com:ekklesiaio/auth-server.git
git clone git@github.com:ekklesiaio/infra.git
git clone git@github.com:ekklesiaio/landing.git
git clone git@github.com:ekklesiaio/design-canvas.git
```

Then follow each repo's own README / `CLAUDE.md` for installing and running it.

## Cross-repo specs

Features that span services live in `docs/specs/`. Each one has a cross-repo overview plus a
handoff doc inside every repo it touches (see `CLAUDE.md`). Each spec's **Status** line at the top
is the one place its status is kept, so it isn't repeated here.

| Spec | What it covers |
| --- | --- |
| [Roles and permissions](docs/specs/roles-and-permissions.md) | Permissions computed in auth-server, checked everywhere else |
| [Member ↔ user linking](docs/specs/member-user-linking.md) | Linking a user to their member record |
| [User admin actions](docs/specs/user-admin-actions.md) | Change role, ban, unban |
| [Edit own profile](docs/specs/edit-own-profile.md) | My profile edits of one's own member |
| [Member sex](docs/specs/member-sex.md) | The `sex` field on members |
| [Inactive members](docs/specs/inactive-members.md) | Marking members inactive and reactivating them |
| [Small group leader access](docs/specs/small-group-leader-access.md) | What leaders see of their own groups |
| [Small group reports](docs/specs/small-group-reports.md) | Weekly reports: attendance, no meeting |
| [Report items, person tags and the person timeline](docs/specs/report-tags.md) | Report sections as items, `@` tags, timelines |
| [Report auto-save](docs/specs/report-autosave.md) | Drafts on the server, Draft / Submitted |
| [Church-wide no meeting](docs/specs/church-wide-no-meeting.md) | One no meeting for every group in a week |
| [Groups dashboard](docs/specs/groups-dashboard.md) | The groups overview |
| [Guest small groups](docs/specs/guest-small-groups.md) | Groups for guests who aren't members |
| [Inactive guests](docs/specs/inactive-guests.md) | Guest status and the timeline |
| [Report conversations](docs/specs/report-conversations.md) | Elder–leader threads on reports, inbox, conversation emails |
| [Prayer & follow-up](docs/specs/prayer-follow-up.md) | Threads on report sections, prayer pages |
| [Report submitted emails](docs/specs/report-submitted-emails.md) | Emails to watchers when a report is submitted |
| [Report reminder emails](docs/specs/report-reminder-emails.md) | Weekly reminder emails to small group leaders and co-leaders |
| [Care and the care log](docs/specs/care.md) | Care follow-up and its log |
| [For you](docs/specs/for-you.md) | The elder landing page split: For you, and Report status on its own route |
| [Notifications](docs/specs/notifications.md) | In-app notification list, bell and Web Push for the three email kinds |
| [Insights](docs/specs/insights.md) | People to check on, and leader activity |
| [Sharing care with the elders](docs/specs/care-sharing.md) | Share a care log entry with the elders, *Seen by*, conversations on entries |
| [Group member order](docs/specs/group-member-order.md) | Leaders set their group's order; reports follow it |
| [Prayer requests](docs/specs/prayer-requests.md) | Prayer requests as records: from reports or on their own, status, answers, the Prayer page |
| [Remove the legacy SQL Server DB](docs/specs/remove-legacy-db.md) | Drop the `assimilation` DB, the Applications page and `membershipApplications` |
| [Multi-tenancy](docs/specs/multi-tenancy.md) | Ministries and churches, roles per church, Row Level Security, products |
| [Guests product — Foundation](docs/specs/guests-foundation.md) | `guests-api` (NestJS, UUIDs, RLS), `members-api` guest projection, `web` pnpm multi-zone shell & product switcher |

New specs start with `/new-spec`. Claude Code's `/build-spec` builds one from this workspace, with
a subagent per repo that writes its own handoff, an Opus `spec-reviewer` checks each one, and UI
checks run with `/browser-check`. The `spec-progress` mod (`.claude/skills/spec-progress/`) shows
the build: a row above the prompt and a *Spec agents* pane (`/spec-agents`). Copilot's
`/copilot-build-spec` skill uses the cross-repo spec and handoff rules with available Copilot
session tools; it does not depend on the Claude progress mod or Antigravity swarm.
