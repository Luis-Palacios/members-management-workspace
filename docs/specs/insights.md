# Insights: people to check on, and leader activity (cross-repo spec)

Reports, care logs and conversations record a lot, but nothing looks across them to say **who is
slipping away** or **how our leaders are shepherding**. Someone can miss four meetings, or come
every week for months without anyone noting anything about them, and nobody notices. This spec adds
two read-only pages built from data we already store:

- **Part 1: People to check on** (*Personas para contactar*). People who have missed meetings, stopped
  coming to church, are new and not yet contacted, or are quiet (coming, but nothing noted about them
  for a while). Leaders see their own groups; elders see everyone. Logging care is how a row is
  answered.
- **Part 2: Leader activity** (*Actividad de líderes*). Per group and per leader over a period:
  reports filed and how soon, how much they write, care logged, conversation replies, cares owned,
  and the share of each group's people who got a pastoral touch. Elders see every leader; leaders see
  only their own (*My activity*). No ranking: this is for encouragement, and a base for gamification
  later.

**Status:** drafted Dec 4, 2026. Not started.

- **Depends on:** `small-group-reports.md` (*reports rule N*: 9 observations, 10 not filed, 11
  missed streak, 12 church Sunday, 13 no meeting), `groups-dashboard.md` (*dashboard rule N*: 6
  week status, 9 follow-up), `report-tags.md` (tags on report items), `report-conversations.md`
  (*conversations rule N*), `care.md` (*care rule N*: 8 and 18 visibility, 39 Care page), `for-you.md`
  (*For you rule N*: 6 shared blocks, 8 empty state, 9 settled loading), `guest-small-groups.md`,
  `inactive-members.md`, `inactive-guests.md`. All done and on `main`.
- **Repo handoffs (the work, stage by stage):**
  - `membership-management/docs/INSIGHTS-API-HANDOFF.md`
  - `staff-app/docs/design/INSIGHTS.md`
- **auth-server: no change.** No new permission (rule 32).
- **Branch name in every repo:** `feature/insights`.
- **Migrations: none.** Everything is computed when asked (rule 34).
- **Design:** Staff App canvas (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1), a new page
  **Insights**, one row per part, each with a blue rules note matching this spec. Part 1: the page
  (leader and elder, phone, dark, Spanish), the *People to check on* block on *My groups* and *For
  you*, the sidebar. Part 2: *Leader activity* (elder) and *My activity* (leader). Edited in
  `design-canvas/` on `feature/insights` and pushed with `/canvas-push`.

## Implementation order

Part 1 ships first, end to end, then Part 2.

1. **design-canvas**: Part 1 boards.
2. **membership-management**: Part 1 endpoint (`GET /insights/people-to-check-on`).
3. **staff-app**: Part 1 page, block and menu. Waits for steps 1 and 2 (it builds on the real
   endpoint and regenerated types).
4. **design-canvas**: Part 2 boards.
5. **membership-management**: Part 2 endpoints (`GET /insights/leader-activity`, `GET
   /insights/my-activity`).
6. **staff-app**: Part 2 pages and menu. Waits for steps 4 and 5.

Steps 1 and 2 (and 4 and 5) **can run in parallel**: this spec fixes the routes and response shapes,
and the boards don't change them. If a board needs a field the contract lacks, the spec changes
first. One repo per session or subagent, as usual.

## Words

| Concept | English | Spanish | Code |
| --- | --- | --- | --- |
| The Part 1 page and block | People to check on | Personas para contactar | `people-to-check-on` |
| Why someone is listed | Reason | Motivo | `reason` |
| A row answered by a care log entry | Checked on | Contactado | `checkedOn` |
| Anything showing someone paid attention to a person | Pastoral touch (never shown as words) | | `touch` |
| The Part 2 page for elders | Leader activity | Actividad de líderes | `leader-activity` |
| The Part 2 page for leaders | My activity | Mi actividad | `my-activity` |
| Share of a group's people touched in the period | People reached | Personas alcanzadas | `peopleReached` |

## Rules (decided, don't reopen)

### Shared: a pastoral touch

1. **A pastoral touch** is any of these about a person (member or guest), each with a date:
   - a non-empty **observation** on their attendance row of a submitted report (date: the meeting
     date);
   - a **done care log entry** about them, not deleted (date: `occurred_on`). Planned and cancelled
     entries are not touches;
   - a **tag** of them in an item (prayer, praise, follow-up) of a submitted report (date: the
     meeting date);
   - a **comment** in a report conversation thread about them (`report_conversations.member_id` /
     `guest_id`), not deleted (date: the comment's church date);
   - **activity on a care** they are one of the people of (date: the care's `last_activity_at`, as
     a church date).
2. **Each viewer counts only the touches they can see**: observations per reports rule 9, care log
   entries per care rules 8 and 3, conversations per conversations rule 23
   (`can_read_group_conversations`), cares per care rule 18, report items per the reports scope.
   Nothing hints that a touch the viewer can't see exists (care rule 19). So a leader may see
   someone as *New · nothing noted yet* after an elder's *Elders only* visit; that is accepted.

### Part 1: People to check on

#### Who is considered

3. **The people of a group** are the members and guests with an active membership period today in
   an **open** group, whose own status is active (inactive members and guests are left out). The
   group's **leaders and co-leaders** (role `leader` / `co_leader`) are never listed for that group,
   and the **viewer's own member** is never listed anywhere (care rule 8: staff are people too).
4. **Scope:**
   - `smallGroups: all` (admin, elder): every open group.
   - Scoped (leader, deacon): the groups they lead or co-lead today, as the small group scope
     already decides (`small_group_scope_for`).
   - No small group access: 403.
   - A person in more than one open group the viewer reaches shows **once**, with each group's
     reasons.

#### Reasons

Thresholds are constants in membership-management (`MISSED_MEETINGS_MIN = 3`, `NO_CHURCH_SUNDAYS =
4`, `NEW_IN_GROUP_DAYS = 30`, `NEW_GRACE_DAYS = 7`, `QUIET_DAYS = 60`).

5. **`missedMeetings`**: the person's missed streak in that group as of today (reports rule 11,
   `missed_streaks_by_person` with `before = tomorrow`, so today's report counts) is **3 or more**.
   No-meeting reports are skipped, as rule 11 already does. The row says how many and the date they
   last attended a meeting of that group (or that they haven't come since joining).
6. **`noChurch`**: their attendance rows in that group's held, submitted reports, deduplicated by
   church Sunday (reports rule 12, newest first), show `attended_church = false` for the **last 4
   Sundays** in a row, and they are **not** on a `missedMeetings` streak (that reason says more). Rows
   with `attended_church` null don't break or extend the run.
7. **`new`**: their current membership period in that group started **7 to 30 days** ago
   (`joined_at`), and they have **no touch** (rule 1) the viewer can see dated on or after
   `joined_at`. Before day 7 it isn't a gap yet; after day 30 `quiet` takes over.
8. **`quiet`**: in that group for more than 30 days, attended at least one of the group's last 4
   held reports (they are coming), not listed for `missedMeetings`, and **no touch** the viewer can
   see in the last **60 days**. The row says how long since their last touch (or "nothing noted
   yet").
9. **Order of reasons** when a person has several: `missedMeetings`, `noChurch`, `new`, `quiet`.
   The first is the row's main reason; the others show as smaller text.

#### Checked on

10. **A row is *Checked on*** when, after the reason's start, the viewer can see either:
    - a **done care log entry** about the person, dated on or after the **latest** missed meeting
      (`missedMeetings`) or the latest missed Sunday (`noChurch`); or
    - an **observation** on the person's row of that latest missed meeting (the leader already
      wrote why: "traveling until January").

    `new` and `quiet` never become *Checked on*: any touch removes them (rules 7 and 8). Missing
    another meeting after the check moves the person back to the open list, since the check is
    dated before it.
11. **No dismiss, snooze or new table.** Logging care (or writing the observation) is how you say
    "we know why". *Checked on* rows show the entry's date, kind and author ("Checked on · Nov 30,
    call by Ana"), linking to the entry's page (care rule 56) or the report.

#### The page

12. **Route** `/dashboard/people`, menu item **People to check on** under Dashboard for everyone
    with small group access:
    - full roles: For you · Report status · **People to check on** · Prayer & follow-up ·
      Applications & access;
    - leaders and deacons: My groups · **People to check on** · Prayer & follow-up.
    No sidebar badge.
13. **Layout:** header (breadcrumbs *Dashboard ▸ People to check on*, title, one-line description),
    a **group** filter (any open group for full roles, the groups they lead otherwise; in the URL as
    `?groupId=`; a group outside reach falls back to all), and a **reason** filter (chips, in the URL
    as `?reason=`, repeatable). Then the open rows, then a collapsed **Checked on · N** section.
14. **A row** shows the person (name links only if the viewer may open that person, tags rule 12),
    the group, a *Guest* label for guests, the main reason in words and the others smaller, the last
    touch the viewer can see ("Last noted Oct 3", or "Nothing noted yet"), and actions: **Log care**
    (the usual form, *About* prefilled; care rules 1–8), **Start care** (care rule 34, prefilled
    with the person), **Timeline** (the person's page). Log care and Start care follow their own
    permission and linked-member rules; when the viewer can't, the action isn't shown.
15. **Order:** `missedMeetings` by streak (most first), then `noChurch`, `new` (oldest join first),
    `quiet` (longest since a touch first), then name.
16. **Empty:** "No one to check on right now." / "No hay nadie por contactar ahora." With a group or
    reason filter: "No one matches these filters." / "Nadie coincide con estos filtros."

#### The block

17. **People to check on block** on the leader's **My groups** and the elder's **For you** (For you
    rule 6: same component on both). It shows the first **3 open rows** (rule 15) in the viewer's
    scope (the whole church for elders) and "See all {n}" linking to the page, hidden when there are
    no open rows. *Checked on* rows never show in the block.
18. **Position:** below *Care needing attention* and *Waiting for your reply*, above *Coming up*.
19. **For you's empty state** (For you rules 8 and 9): the block joins the check. It loads with
    `loadPeopleToCheckOn(): Promise<Settled<T | null>>` and an optional `data` promise, like every
    other block. A failure is never shown as "nothing".

#### Copy (en / es)

20. Reasons:
    - `missedMeetings`: "Missed the last {n} meetings · last came {date}" / "Faltó a las últimas {n}
      reuniones · vino por última vez el {date}"; never came: "Missed the last {n} meetings · hasn't
      come since joining" / "Faltó a las últimas {n} reuniones · no ha venido desde que se unió".
    - `noChurch`: "Hasn't been at church the last {n} Sundays" / "No ha venido a la iglesia los
      últimos {n} domingos".
    - `new`: "New in the group since {date} · nothing noted yet" / "Nuevo en el grupo desde el {date}
      · nada registrado aún". Any touch (rule 1) clears it, not only contact, so the copy says
      "noted", as `quiet` does.
    - `quiet`: "Comes to the group · nothing noted in {n} days" / "Viene al grupo · nada registrado en
      {n} días"; no touch ever: "Comes to the group · nothing noted yet" / "Viene al grupo · nada
      registrado aún".
    - Checked on: "Checked on · {date}, {kind} by {name}" / "Contactado · {date}, {kind} de {name}";
      by observation: "Checked on · noted in the report of {date}" / "Contactado · anotado en el
      reporte del {date}".
21. Page description: "People who may need a call or a visit. Logging care marks them as checked
    on." / "Personas que quizás necesitan una llamada o una visita. Registrar cuidado las marca como
    contactadas."

### Part 2: Leader activity

#### Period and who is counted

22. **Period:** the last **4, 8 (default), 12 or 26 weeks**, ending yesterday (church dates), in the
    URL as `?weeks=`. Anything else falls back to 8.
23. **Leaders counted** are members with an active `leader` or `co_leader` period today in an open
    group (elders who lead included). Former leaders aren't listed.

#### Per group

24. **Reports**, over the period's meeting dates (the group's `meeting_day` dates, excluding today,
    while open and with an active leader, as reports rule 10 but over the period):
    - `expected`, `filed` (held, submitted), `notHeld` (by a leader; church-wide no-meeting weeks
      are left out of `expected` altogether), `notFiled`;
    - **days to submit**: for filed and not-held reports, the church date of `submitted_at` minus
      `meeting_date`; the median and the share submitted within 2 days;
    - **notes per report** (held reports): the average number of attendance rows with an
      observation, and the average number of report items (prayer, praise, follow-up together).
      Group-level only: an observation doesn't record who wrote it.
25. **Conversations:** the median time from an elder-side comment to the next leaders-side comment
    in the same thread (any leader of the group), over threads on the group's reports with an elder
    comment in the period; and how many elder comments are still unanswered.
26. **People reached:** of the group's people today (rule 3, leaders excluded), how many have at
    least one touch (rule 1) the viewer can see dated in the period, as `reached` of `roster`.

#### Per leader

27. **Care log:** done entries they **wrote** with `occurred_on` in the period; entries they **took
    part in** (care rule 3); plans dated in the period that are now done, cancelled, or still past
    due.
28. **Conversations:** leaders-side comments they wrote in the period (not deleted).
29. **Cares:** cares they own today that are open or monitoring, and how many of those have an
    overdue check-in (care rule 23).

#### Who sees what, and tone

30. **Leader activity** (`/dashboard/leaders`, menu item after *People to check on*, full roles
    only; anyone else `notFound()`): every open group and every leader (rule 23), with a group
    filter that narrows both the groups and the leaders (to that group's leaders). Groups sorted by
    name; leaders by name. Above the groups, a row of **church totals** for the period (reports filed
    of expected, people reached of roster, cares owned, overdue check-ins): sums of the groups and
    leaders shown, computed in staff-app, so they follow the group filter. Elders see every touch and
    entry (`careLog: all`, `care: all`, `viewObservations`).
31. **My activity** (`/dashboard/activity`, the **last** item under Dashboard, after *Prayer &
    follow-up*, leaders and deacons only): the same numbers for **their own** groups and
    **themselves** only, with no group filter and no totals row. Full roles have no *My activity*:
    they find themselves on *Leader activity*. Unlinked: "Link your account to a member to see your
    activity." / "Vincula tu cuenta a un miembro para ver tu actividad."; leading no group: "You
    don't lead a group right now." / "No diriges ningún grupo por ahora."
32. **No ranking, no comparing.** No sort by a metric, no position, no church average beside a
    leader's number, no "top leaders". Plain numbers with neutral labels. Red (danger) only for what
    is already overdue elsewhere in the app: not-filed reports, past-due plans, overdue check-ins.
    Every figure (segmented bar, meter, dot row) shows one group's or one leader's own numbers
    against its own whole, never on a scale shared with another group or leader. Kept on purpose
    (Dec 4, 2026); relaxing it is a spec change (see *Later*).

#### Copy (en / es), Part 2

The approved boards (canvas page *Insights*, rules note) hold the full wording; the main labels:
*By group* / *Por grupo*, *By leader* / *Por líder*, *Your groups* / *Tus grupos*, *You* / *Tú*;
*Reports* (*Filed* / *Enviados*, *No meeting* / *Sin reunión*, *Not filed* / *Sin reporte*), badges
*All filed* / *Todos enviados* and *{n} not filed* / *{n} sin reporte*; *Within 2 days* / *En 2 días
o menos*; *Time to submit (median)* / *Tiempo para enviar (mediana)*; *Reply time (median)* /
*Tiempo de respuesta (mediana)*, *{n} unanswered* / *{n} sin responder*; *Prayer, praise, follow-up
per report* / *Oración, alabanza y seguimiento por reporte*; *Care log · wrote* / *Registro de
cuidado · escritos*, *Care log · took part* / *Registro de cuidado · con participación*; *Planned
care* / *Cuidado programado* (*Done* / *Hechos*, *Cancelled* / *Cancelados*, *Past due* /
*Vencidos*); *Cares owned* / *Acompañamientos a cargo*, *{n} overdue* / *{n} vencidas*; *Overdue
check-ins* / *Revisiones vencidas*. Numbers follow the language (2.3 and 86% / 2,3 and 86 %).

### Shared

33. **Permissions:** none new. Part 1 needs a small group scope (`smallGroups: all`, or `view`
    scoped to the groups one leads); Part 2's elder endpoint needs `smallGroups: all` (403 otherwise). `smallGroupReports:
    viewObservations` and the care permissions decide visibility as they already do. auth-server is
    untouched.
34. **Computed on read.** No snapshots, no new tables, no background jobs. Queries are set-based over
    all groups in scope (no per-person loop), reusing `missed_streaks_by_person`, the reports-rule-10
    window logic and the care visibility conditions (`care_log_visible_condition`,
    `care_visible_condition`). Target: under 500 ms on the full seed for an elder.

## Contracts

### membership-management

| Route | Who | Notes |
| --- | --- | --- |
| `GET /insights/people-to-check-on?groupId=` | Any small group scope | Rules 3–11. `groupId` outside reach: 404. |
| `GET /insights/leader-activity?weeks=&groupId=` | `smallGroups: all` | Rules 22–30. 403 otherwise. |
| `GET /insights/my-activity?weeks=` | Scoped (leader, deacon) | Rules 22–29, 31: the caller's groups and themselves. 403 for full roles and `none`. 409 without a linked member ("Link your account to a member to see your activity."). |

`weeks` not in {4, 8, 12, 26}: 422 `weeks`. All dates are church dates (ISO); times are ISO
instants.

```jsonc
// GET /insights/people-to-check-on
{
  "today": "2026-12-04",
  "items": [                                // open first, in rule 15's order; then checked-on ones
    {
      "person": { "kind": "member", "id": 151, "name": "Óscar Aguilar", "canOpen": true },
      "groups": [ { "id": 5, "name": "Universitarios UNI" } ],
      "reasons": [                          // rule 9's order; the first is the main reason
        { "kind": "missedMeetings", "groupId": 5, "count": 4,
          "lastAttended": "2026-10-29",     // null: hasn't come since joining
          "latestMissed": "2026-11-26" },
        { "kind": "noChurch", "groupId": 5, "sundays": 4 }
        // { "kind": "new", "groupId": 5, "joinedAt": "2026-11-12" }
        // { "kind": "quiet", "groupId": 5, "daysSinceTouch": 74 }   // null: no touch ever
      ],
      "lastTouch": { "date": "2026-10-03", "kind": "observation" },
                                            // observation | careLog | tag | conversation | care; null if none
      "checkedOn": null
      // or { "via": "careLog", "entryId": 812, "date": "2026-11-30", "kind": "call",
      //      "byName": "Ana Morales" }
      // or { "via": "observation", "reportId": 455, "date": "2026-11-26" }
    }
  ],
  "openCount": 12,                          // items with checkedOn null
  "checkedCount": 3
}

// GET /insights/leader-activity?weeks=8  (my-activity: same shape, the caller's groups and self only)
{
  "from": "2026-10-09",
  "to": "2026-12-03",
  "weeks": 8,
  "groups": [
    {
      "smallGroup": { "id": 5, "name": "Universitarios UNI" },
      "leaders": [ { "memberId": 151, "name": "Marco Antonio Pérez", "role": "leader" } ],
      "reports": {
        "expected": 8, "filed": 6, "notHeld": 1, "notFiled": 1,
        "medianDaysToSubmit": 1, "submittedWithin2DaysShare": 0.71,   // null when nothing submitted
        "observationsPerReport": 2.3, "itemsPerReport": 4.1           // null when no held report
      },
      "conversations": { "medianReplyHours": 18.5, "unanswered": 1 }, // median null when none
      "peopleReached": { "reached": 9, "roster": 12 }
    }
  ],
  "leaders": [
    {
      "member": { "id": 151, "name": "Marco Antonio Pérez" },
      "groupIds": [5],
      "careLog": { "wrote": 7, "tookPart": 2,
                   "plans": { "done": 3, "cancelled": 0, "pastDue": 1 } },
      "conversationComments": 5,
      "cares": { "owned": 2, "overdue": 0 }
    }
  ]
}
```

Errors the staff app tells apart (status + a phrase from `detail`, never shown):

| Status | `detail` contains | Meaning |
| --- | --- | --- |
| 403 | | Not allowed (rules 4, 30, 31) |
| 404 | `group` | `groupId` outside the caller's reach |
| 409 | `member` | `my-activity` without a linked member |
| 422 | `weeks` | `weeks` not one of 4, 8, 12, 26 |

- **Where it lives:** a new `data/insights/` package (queries and services) and
  `api/routers/insights.py`, so neither feature's code grows into `small_groups/` or `care/`; it
  imports their conditions and helpers rather than copying them.
- **Route table** in `docs/ARCHITECTURE.md` gains the three routes.
- **Seed:** the existing seed should already produce each reason; if one has no example, add the
  minimum (a member who joined 10 days ago, a quiet member) so the boards and browser checks have
  data.

### staff-app

- **Routes:** `/dashboard/people` (Part 1), `/dashboard/leaders` (full roles), `/dashboard/activity`
  (leaders and deacons). `notFound()` for roles a route isn't for.
- **Nav** in `config/site.ts`: the items of rules 12, 30 and 31. Labels: *People to check on* /
  *Personas para contactar*, *Leader activity* / *Actividad de líderes*, *My activity* / *Mi
  actividad*.
- **Block:** `PeopleToCheckOnCard` in `app/(app)/_components/`, with `loadPeopleToCheckOn()`, used by
  `leader-dashboard.tsx` and `for-you-dashboard.tsx` (rules 17–19).
- **Revalidation:** server actions that create, complete or delete a care log entry, submit or edit a
  report, or add a comment also revalidate `/dashboard/people` (and `/` already).
- **Types:** regenerate the API types for the three routes.

## Later (not in this spec)

- **Known absence until a date** ("traveling until Jan 15"), if rule 10's re-surfacing after every
  new missed meeting turns out noisy.
- **More reasons:** members in no group (elders), attendance dropping without a streak, back after an
  absence (someone to welcome).
- **Weekly digest email** ("3 people to check on") through the outbox, with its own preference and
  kill switch.
- **Gamification:** streaks, badges or goals built on Part 2's numbers. It will need history
  (weekly snapshots) and a deliberate decision on what's shown to whom; rule 32 stays until then.
  Options weighed on Dec 4, 2026 if rule 32 is ever relaxed: comparison views for elders only (a
  sortable table, never shown to leaders); a leader against their own previous period (needs
  snapshots or a second period read); anonymous church benchmarks; milestone badges with nothing
  shown for missing them.
- **Plans by planned date:** completing a plan overwrites `occurred_on`, so Part 2 counts plans by
  the day they happened. Counting by the planned day needs a planned-date column.
- **Thresholds as church settings** instead of constants.
- **Trends and charts** over time; exports.
- **Who wrote an observation**, so notes per report can be per leader.
