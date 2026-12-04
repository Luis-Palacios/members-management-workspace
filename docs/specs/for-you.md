# For you: splitting the elder dashboard (cross-repo spec)

Admins and elders landed on Dashboard ▸ **Report status**, which had grown to answer two questions:
**what needs me?** (checked daily) and **how are the groups doing?** (checked weekly). This spec
split them: a personal **For you** page is the landing page, and **Report status** moved to its own
route with only the reports.

**Status:** done (Dec 3, 2026), merged: design-canvas PR #8, staff-app PR #122. auth-server and
membership-management: no change. The details live in code and in
`staff-app/docs/design/FOR-YOU.md`; this file keeps the decisions.

- **Depends on:** `groups-dashboard.md`, `prayer-follow-up.md`, `church-wide-no-meeting.md`,
  `report-conversations.md`, `care.md`.
- **No new permission.** For you and Report status both need `smallGroups: all`.
- **Design:** Staff App canvas, page *Dashboard & applications*, row *Dashboard ▸ For you · admin
  and elder* (`ForYou-Elder*`, `Sidebar-ForYou`; `LeaderDashboard` tweaks `page`, `forYou`,
  `leads`). `LeaderDashboard-Elder-Care` / `-CareFull` on the care page are For you boards.

## Rules (decided, don't reopen)

### Menu and routes

1. **Full roles** (admin, elder) get Dashboard ▸ **For you** (`/`, where they land) · **Report
   status** (`/dashboard/reports`) · **Prayer & follow-up** · **Applications & access**. *For you* /
   *Para ti*. Supersedes prayer-follow-up rule 1 and groups rule 1 for full roles.
2. **Leaders and deacons** keep Dashboard ▸ **My groups** (`/`) · **Prayer & follow-up**; `none`
   keeps its single Dashboard item. Their pages don't change.
3. **`/dashboard/reports`** needs `smallGroups: all` (`notFound()` otherwise) and keeps `?week=`
   as before: any past week, the current one and one ahead; an invalid value falls back to the
   current week.
4. **Old links keep working:** `/?week=…` for a full role redirects to `/dashboard/reports?week=…`
   (same value). Tab titles follow the menu labels.

### For you

5. **Top to bottom:** greeting header (date eyebrow), the **week line**, then **Waiting for your
   reply**, **Coming up**, **My groups** (only groups the user leads or co-leads, hidden when none).
   Care Part 2 adds *Care needing attention* above *Waiting for your reply* (care rule 39).
   `insights.md` (rules 17–19) adds *People to check on* between *Waiting for your reply* and
   *Coming up*, on both pages.
6. **Same blocks as the leader's My groups page**: same components, order and hide rules. A block
   added to one page later goes on both.
7. **The week line:** one line about the **current** week, a card from `md`, full width below,
   linking to Report status. Information, never a task: it never triggers or hides the empty state.
   Counts: `reported` = `submitted` + `notHeld`; `total` = the week's groups minus `noMeetingDay`;
   `due` = `notFiled`; `followUp` = what *Needs follow-up* shows (the same `followUpItems`). A part
   whose count is 0 is left out, except *reported of total*. A church-wide no meeting week reads
   *"No meeting this week for any group."*; with no open groups the line is hidden; if the week or
   summary call fails it reads *"See how the groups are doing this week."* Data: the same week and
   summary calls Report status makes.
8. **Empty state** when *Waiting for your reply* and *Coming up* are empty and the user leads no
   open group (from care Part 2: and no *Care needing attention*): `EmptyState` *"Nothing needs you
   right now"*, with a *Report status* button.
9. **A failure is never shown as "nothing".** The page starts the blocks' calls itself and hands
   each block its settled result; the empty state shows only when every source answered and all
   are empty. In code: each block has a `loadX(): Promise<Settled<T | null>>` (`null` when the
   permission is missing) and takes an optional `data` promise that defaults to it, so the leader
   page is unchanged. A new block on For you follows the same pattern and joins the empty-state
   check.

### Report status

10. **Report status at `/dashboard/reports`** = the old page minus the personal blocks: header
    (breadcrumbs *Dashboard ▸ Report status*, title, no greeting, description unchanged), **Needs
    follow-up**, **the week** (with the church-wide no meeting controls), or the "No groups yet"
    card when there are no open groups.
11. **Links and revalidation:** everything that pointed at Report status (the week stepper, Prayer
    & follow-up's links) goes to `/dashboard/reports`. Server actions that revalidate `/` also
    revalidate `/dashboard/reports`. Links to `/` keep `prefetch={false}` (its metadata reads the
    session); links to `/dashboard/reports` prefetch normally.
12. **My groups is on For you only** for full roles.

### Other specs

13. **Care:** rule 11's *Coming up* and rule 39's *Care needing attention* go on the leader
    dashboard and **For you**.
14. **groups-dashboard.md** rules 1 and 3 and **prayer-follow-up.md** rule 1 are superseded for full
    roles by rules 1, 10 and 12 here.

## Later (not in this spec)

- **Leaders' page renamed to For you** too, with *My groups* as a block on it, if one name for every
  role's landing page turns out clearer.
- **Choosing the landing page** (For you or Report status) per user, if some elders mostly chase
  reports.
- **Spanish week line:** *reportaron* agrees with the total ("1 de 5 grupos reportaron"); agreeing
  with `reported` would need a nested plural. Kept as drawn.
