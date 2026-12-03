# For you: splitting the elder dashboard (cross-repo spec)

Admins and elders land on Dashboard ▸ **Report status**, which has grown past its name: besides the
week's reports and *Needs follow-up*, it holds *Waiting for your reply* (conversations), *Coming
up* (care log plans) and *My groups*, and care Part 2 would add *Care needing attention* on top.
Two questions share one page: **what needs me?** (checked daily) and **how are the groups doing?**
(checked weekly). This spec splits them: a personal **For you** page becomes the landing page, and
**Report status** moves to its own route with only the reports.

**Status:** drafted December 3, 2026. Not started. To be built **before care Part 2**, so care rules
11 and 39 point at For you from the start.

- **Depends on:** `groups-dashboard.md` (*groups rule N*: the week, *Needs follow-up*, rules 3, 4,
  9), `prayer-follow-up.md` (the Dashboard menu, rule 1), `church-wide-no-meeting.md` (next week on
  Report status, rule 11), `report-conversations.md` (*Waiting for your reply*), `care.md` (*Coming
  up*, rule 11; *Care needing attention*, rule 39). All on `main`.
- **Repo handoffs (the work, stage by stage):**
  - `staff-app/docs/design/FOR-YOU.md`
  - auth-server and membership-management: **nothing to do** (no API change; no email or push link
    points at `/`, auth-server's allowed paths are all under `/groups/reports`).
- **Branch name in every repo:** `feature/for-you` (staff-app and design-canvas).
- **No new permission.** For you and Report status both need `smallGroups: all`, as today's page.
- **Design:** Staff App canvas (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1), page
  **"Dashboard & applications"**, new row *Dashboard ▸ For you · admin and elder*, its blue rules
  note matching this spec. Boards (to draw, then approve):
  - `LeaderDashboard` gains `page`: `forYou` | `reportStatus` (used with `user: elder`; default
    `reportStatus`, so the existing `LeaderDashboard-Elder*` boards keep drawing Report status, now
    without the personal blocks) and `forYou`: `items` | `empty` | `noMeetingWeek`.
  - Variants: `ForYou-Elder`, `ForYou-Elder-Empty`, `ForYou-Elder-NoMeetingWeek`,
    `ForYou-Elder-Leads` (with *My groups*), `ForYou-Elder-Phone-Dark-ES`, `Sidebar-ForYou`
    (`Sidebar` `active` gains `dashForYou`).
  - `LeaderDashboard-Elder-Care` and `LeaderDashboard-Elder-CareFull` (care Part 1 and Part 2
    boards, today titled "Report status · elder, …") become For you boards: `page: forYou`.

## Implementation order

1. `design-canvas`: the For you row (see *Design*), approved before the code.
2. `staff-app`, two stages on `feature/for-you`:
   1. **Report status moves** to `/dashboard/reports` (rules 1–4, 10–12): the route, the menu, the
      links and revalidations that pointed at `/`, the `/?week=` redirect. `/` keeps rendering the
      old page for full roles until stage 2, so nothing is lost in between.
   2. **For you** at `/` (rules 5–9): the page, the week line, the empty state.

Nothing runs in parallel: staff-app builds from the approved boards. One repo per session, as
usual. If care Part 1d's staff-app work is in flight, start after it merges (both touch
`messages/*.json`; nothing else overlaps).

## Rules (decided, don't reopen)

### Menu and routes

1. **Full roles** (`smallGroups: all`: admin, elder) get Dashboard ▸ **For you** (`/`, where they
   land) · **Report status** (`/dashboard/reports`) · **Prayer & follow-up** · **Applications &
   access**. Labels: *For you* / *Para ti*; the others unchanged (*Estado de reportes*, *Oración y
   seguimiento*, *Solicitudes y acceso*). Replaces prayer-follow-up rule 1 and groups rule 1 for
   full roles.
2. **Leaders and deacons** (`scoped`) keep Dashboard ▸ **My groups** (`/`) · **Prayer &
   follow-up**, unchanged. `none` keeps its single Dashboard item. Their pages don't change.
3. **`/dashboard/reports`** needs `smallGroups: all` (`notFound()` otherwise, the same check as the
   menu item). It keeps `?week=` exactly as today: any past week, the current one and one week ahead
   (groups rule 4, church-wide rule 11), an invalid or out-of-range value falls back to the current
   week.
4. **Old links keep working:** `/` with a `week` parameter, for a full role, redirects to
   `/dashboard/reports?week=…` (same value). Without it, `/` is For you. Tab titles follow the menu
   labels (*For you* / *Para ti*, *Report status* / *Estado de reportes*).

### For you

5. **Top to bottom:** the greeting header (today's date as eyebrow, as now), the **week line**
   (rule 7), then **Waiting for your reply**, **Coming up**, **My groups** (only groups the user
   leads or co-leads, hidden when none: today's `ledOnly`). Care Part 2 adds *Care needing
   attention* above *Waiting for your reply* (care rule 39). Header description: *"What needs you,
   and how the groups are doing this week."* / *"Lo que necesita tu atención y cómo van los grupos
   esta semana."*
6. **Same blocks as the leader's My groups page**, the same components, order and hide rules
   (`WaitingForReplyCard`, `ComingUpCard`, `MyGroupsSection`). Nothing in them changes. A block
   added to one page later goes on both.
7. **The week line** is one line (a card from `md` up, full width below) about the **current** week
   only, linking to Report status (*Report status →* / *Estado de reportes →*, to
   `/dashboard/reports`). It's information, not a task: it never triggers or hides the empty state.
   - Normal week: *"This week: **{reported}** of **{total}** groups reported · **{due}** due ·
     **{followUp}** need follow-up"* / *"Esta semana: **{reported}** de **{total}** grupos
     reportaron · **{due}** pendientes · **{followUp}** necesitan seguimiento"* (ICU plurals).
     `reported` = groups whose status is `submitted` or `notHeld`; `total` = the week's groups
     minus `noMeetingDay`; `due` = `notFiled`; `followUp` = the items *Needs follow-up* would show
     (groups rule 9, the same `FOLLOW_UP_MIN_NOT_FILED` and the same function). A part whose count
     is 0 is left out, except *reported of total*.
   - Church-wide no meeting this week (`noMeetingWeek` set): *"No meeting this week for any group."*
     / *"Esta semana no hay reunión en ningún grupo."* plus the link.
   - No open groups: the line is hidden (Report status shows the "No groups yet" card, groups
     rule 3).
   - The week or summary call failed: the counts are left out and the line reads *"See how the
     groups are doing this week."* / *"Mira cómo van los grupos esta semana."* plus the link.
   - Data: the same `GET /small-group-reports/week` (no date) and `GET /small-group-reports/summary`
     Report status already calls; no new endpoint.
8. **Empty state** when *Waiting for your reply* and *Coming up* have nothing and the user leads no
   open group (from care Part 2: and no *Care needing attention*): `EmptyState` below the week line,
   *"Nothing needs you right now"* / *"Nada necesita tu atención ahora"*, body *"Replies waiting for
   you, your upcoming care plans and your groups show up here."* / *"Aquí aparecen las respuestas
   que esperan por ti, tus próximos planes de cuidado y tus grupos."*, and a *Report status* /
   *Estado de reportes* button to `/dashboard/reports`.
9. **A failure is never shown as "nothing".** The page starts the blocks' calls itself and hands
   each block its settled result (`settle()`, as the week and summary are today); the empty state
   shows only when every source answered and all are empty. A block whose call failed behaves as
   today (renders nothing), and then the empty state doesn't show.

### Report status

10. **Report status at `/dashboard/reports`** = today's page minus *Waiting for your reply*,
    *Coming up* and *My groups*: header, **Needs follow-up**, **the week** (with the church-wide no
    meeting controls), and the "No groups yet" card when there are no open groups (groups rule 3).
    Header: breadcrumbs *Dashboard ▸ Report status*, title *Report status* / *Estado de reportes*
    (no greeting: it's no longer the landing page), description unchanged (*"How every small group
    is doing this week."*).
11. **Everything that pointed at Report status moves** to `/dashboard/reports`: the week stepper's
    links, Prayer & follow-up's *still to report* note (today `/` or `/?week=`), and the week
    line. Server actions that revalidate `/` after a report, a conversation or a church-wide no
    meeting change revalidate `/dashboard/reports` too (For you shows the week line and *Waiting for
    your reply*, so `/` stays). Links to `/` keep `prefetch={false}` (the session read in its
    metadata, `app/(app)/page.tsx`); links to `/dashboard/reports` prefetch normally.
12. **My groups moves to For you only** for full roles: it's the user's own groups, not the
    church's reports.

### Other specs

13. **Care:** rule 11's *Coming up* and rule 39's *Care needing attention* go on the leader
    dashboard and **For you** (not "the elder Report status page"). The care spec's Part 2 design
    boards `LeaderDashboard-Elder-Care` / `-CareFull` are For you boards (see *Design*).
14. **groups-dashboard.md** rules 1 and 3 and **prayer-follow-up.md** rule 1 are superseded for full
    roles by rules 1, 10 and 12 here; each gets a one-line pointer.

## Contracts

### auth-server, membership-management

No change. No migration, no new route, no new field.

### staff-app

- **Routes:** `app/(app)/page.tsx` renders For you for `full` (redirecting `?week=` per rule 4);
  new `app/(app)/dashboard/reports/page.tsx` with `requirePermission({ smallGroups: ["all"] })`
  renders Report status (today's `GroupsDashboard`, renamed for what it is, minus the personal
  blocks).
- **Menu** (`config/site.ts`): the full-role Dashboard group lists `dashboardForYou` (`/`), then
  `dashboardReportStatus` (`/dashboard/reports`), then Prayer & follow-up and Applications &
  access, all `requires: { smallGroups: ["all"] }`.
- **Messages:** `Nav.dashboardForYou` (*For you* / *Para ti*); a `ForYouDashboard` namespace for
  the header description, the week line (ICU, `t.rich` for the bold counts) and the empty state;
  `GroupsDashboard` keeps the week's strings.
- **Week stepper:** its `basePath` for Report status becomes `/dashboard/reports`; the
  `basePath === "/"` prefetch special case goes away with it.
- **Revalidation:** `revalidatePath("/dashboard/reports")` next to every `revalidatePath("/")` in
  `groups/reports/_actions/report-actions.ts`, `groups/reports/_actions/conversation-actions.ts`
  and `_actions/no-meeting-week-actions.ts`.

## Later (not in this spec)

- **Leaders' page renamed to For you** too, with *My groups* as a block on it, if one name for every
  role's landing page turns out clearer. Not now: the leader page works as it is.
- **Choosing the landing page** (For you or Report status) per user, if some elders mostly chase
  reports.
- **Care Part 2** adds *Care needing attention* to For you (care rule 39), and later care emails
  (care rule 41) link to cares, not to For you.
