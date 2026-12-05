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

**Status:** done (December 5, 2026), every part merged:

| Part | Merged |
| --- | --- |
| 1, people to check on (Dec 4) | design-canvas #10, membership-management #87, staff-app #125 |
| 2, leader activity and my activity (Dec 5) | design-canvas #11, membership-management #88 and #89, staff-app #126 |

The details live in code and in the two handoffs: `membership-management/docs/INSIGHTS-API-HANDOFF.md`
and `staff-app/docs/design/INSIGHTS.md` (with the browser checks). This file keeps the decisions;
decisions taken while building are folded into the rules, marked *(build)*. auth-server is untouched,
and there are no migrations: everything is computed on read (rule 34), so nothing has a deploy order.
The design review (Dec 5, 2026) added solid segment tokens and the not-found tab title (staff-app
`fix/insights-design-review`); its other answers are folded into the rules.

- **Depends on:** `small-group-reports.md` (*reports rule N*: 9 observations, 10 not filed, 11
  missed streak, 12 church Sunday, 13 no meeting), `groups-dashboard.md`, `report-tags.md`,
  `report-conversations.md` (*conversations rule N*), `care.md` (*care rule N*: 3 and 8 visibility,
  18 who opens a care, 23 check-ins, 34 start care, 56 an entry's page), `for-you.md` (*For you rule
  N*: 6 shared blocks, 8 empty state, 9 settled loading), `guest-small-groups.md`,
  `inactive-members.md`, `inactive-guests.md`.
- **Design:** Staff App canvas (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1), page **Insights**,
  one row per part, each with a blue rules note matching this spec. Part 1: the page (leader and
  elder, phone, dark, Spanish), the block on *My groups* and *For you*, the sidebar. Part 2: *Leader
  activity* (elder) and *My activity* (leader, with the unlinked and no-group states), the sidebar.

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
   - a **comment** in a report conversation thread about them, not deleted (date: the comment's
     church date);
   - **activity on a care** they are one of the people of (date: the care's `last_activity_at`, as
     a church date). *(build)* So a care counts once, on its latest activity, not on each update.
2. **Each viewer counts only the touches they can see**: observations per reports rule 9, care log
   entries per care rules 8 and 3, conversations per conversations rule 23, cares per care rule 18,
   report items per the reports scope; follow-up tags only in the viewer's observation audience
   *(build)*. Nothing hints that a touch the viewer can't see exists (care rule 19). So a leader may
   see someone as *New · nothing noted yet* after an elder's *Elders only* visit; that is accepted.

### Part 1: People to check on

#### Who is considered

3. **The people of a group** are the members and guests with an active membership period today in
   an **open** group, whose own status is active (inactive members and guests are left out). The
   group's **leaders and co-leaders** are never listed for that group, and the **viewer's own
   member** is never listed anywhere (care rule 8: staff are people too). *(build)* A role change
   inside a group (member to co-leader and back, even the same day) is not a new join.
4. **Scope:**
   - `smallGroups: all` (admin, elder): every open group.
   - Scoped (leader, deacon): the groups they lead or co-lead today (`small_group_scope_for`).
   - No small group access: 403.
   - A person in more than one open group the viewer reaches shows **once**, with each group's
     reasons.

#### Reasons

Thresholds are constants in membership-management (`MISSED_MEETINGS_MIN = 3`, `NO_CHURCH_SUNDAYS =
4`, `NEW_IN_GROUP_DAYS = 30`, `NEW_GRACE_DAYS = 7`, `QUIET_DAYS = 60`).

5. **`missedMeetings`**: the person's missed streak in that group as of today (reports rule 11,
   today's report counts) is **3 or more**. No-meeting reports are skipped. The row says how many and
   the date they last attended a meeting of that group (or that they haven't come since joining).
6. **`noChurch`**: their attendance rows in that group's held, submitted reports, deduplicated by
   church Sunday (reports rule 12, newest first), show `attended_church = false` for the **last 4
   Sundays** in a row, and they are **not** on a `missedMeetings` streak. Rows with
   `attended_church` null don't break or extend the run.
7. **`new`**: their current membership period in that group started **7 to 30 days** ago, and they
   have **no touch** the viewer can see dated on or after `joined_at`. Before day 7 it isn't a gap
   yet; after day 30 `quiet` takes over. *(build)* The row's *Last noted* line shows the latest touch
   of any date, so a `new` person can read "Last noted" from before they joined; kept at the design
   review (Dec 5, 2026).
8. **`quiet`**: in that group for more than 30 days, attended at least one of the group's last 4
   held reports, not listed for `missedMeetings`, and **no touch** the viewer can see in the last
   **60 days**.
9. **Order of reasons** when a person has several: `missedMeetings`, `noChurch`, `new`, `quiet`.
   The first is the row's main reason; the others show as smaller text.

#### Checked on

10. **A row is *Checked on*** when the viewer can see either:
    - a **done care log entry** about the person, dated on or after the **latest** missed meeting
      (`missedMeetings`) or the latest missed Sunday (`noChurch`); or
    - an **observation** on the person's row of that latest missed meeting.

    `new` and `quiet` never become *Checked on*: any touch removes them. Missing another meeting
    after the check moves the person back to the open list. *(build)* On the same date, a care log
    entry is shown over an observation.
11. **No dismiss, snooze or new table.** Logging care (or writing the observation) is how you say
    "we know why". *Checked on* rows show the entry's date, kind and author, linking to the entry's
    page (care rule 56) or the report.

#### The page

12. **Route** `/dashboard/people`, menu item **People to check on** under Dashboard for everyone with
    small group access: full roles after *Report status*, leaders and deacons after *My groups*. No
    sidebar badge. *(build)* The full-roles item requires `smallGroups: all`, so leaders never get a
    second Dashboard group.
13. **Layout:** header, a **group** filter (`?groupId=`; a group outside reach falls back to all), a
    **reason** filter (chips, `?reason=`, repeatable), the open rows, then a collapsed **Checked on ·
    N** section.
14. **A row** shows the person (a link only if the viewer may open them), the group, a *Guest* label,
    the main reason and the others smaller, the last touch the viewer can see, and **Log care**,
    **Start care** (care rule 34) and **Timeline**, each only when the viewer may use it.
15. **Order:** `missedMeetings` by streak (most first), then `noChurch`, `new` (oldest join first),
    `quiet` (longest since a touch first), then name. *(build)* Names compare without accents (rule
    35).
16. **Empty:** "No one to check on right now." / "No hay nadie por contactar ahora." With a filter:
    "No one matches these filters." / "Nadie coincide con estos filtros."

#### The block

17. **People to check on block** on the leader's **My groups** and the elder's **For you** (same
    component): the first **3 open rows** in the viewer's scope and "See all {n}", hidden when there
    are none. *Checked on* rows never show in the block.
18. **Position:** below *Care needing attention* and *Waiting for your reply*, above *Coming up*.
19. **For you's empty state:** the block joins the check, loaded as a settled block
    (`loadPeopleToCheckOn()`); a failure is never shown as "nothing".

#### Copy (en / es)

20. Reasons:
    - `missedMeetings`: "Missed the last {n} meetings · last came {date}" / "Faltó a las últimas {n}
      reuniones · vino por última vez el {date}"; never came: "… · hasn't come since joining" / "… ·
      no ha venido desde que se unió".
    - `noChurch`: "Hasn't been at church the last {n} Sundays" / "No ha venido a la iglesia los
      últimos {n} domingos".
    - `new`: "New in the group since {date} · nothing noted yet" / "Nuevo en el grupo desde el {date}
      · nada registrado aún". Any touch clears it, so the copy says "noted", as `quiet` does.
    - `quiet`: "Comes to the group · nothing noted in {n} days" / "Viene al grupo · nada registrado en
      {n} días"; no touch ever: "… · nothing noted yet" / "… · nada registrado aún".
    - Checked on: "Checked on · {date}, {kind} by {name}" / "Contactado · {date}, {kind} de {name}";
      by observation: "Checked on · noted in the report of {date}" / "Contactado · anotado en el
      reporte del {date}".
21. Page description: "People who may need a call or a visit. Logging care marks them as checked
    on." / "Personas que quizás necesitan una llamada o una visita. Registrar cuidado las marca como
    contactadas."

### Part 2: Leader activity

#### Period and who is counted

22. **Period:** the last **4, 8 (default), 12 or 26 weeks**, ending yesterday (church dates), in the
    URL as `?weeks=`. Anything else falls back to 8 in the page (the API answers 422).
23. **Leaders counted** are members with an active `leader` or `co_leader` period today in an open
    group (elders who lead included). Former leaders aren't listed.

#### Per group

24. **Reports**, over the period's meeting dates (reports rule 10's window, over the period):
    `expected`, `filed`, `notHeld` (church-wide no-meeting weeks are left out of `expected`),
    `notFiled`; **days to submit** for filed and not-held reports (median, and the share within 2
    days); **notes per report** for held reports (observations, and prayer, praise and follow-up
    items together). Group-level only: an observation doesn't record who wrote it.
25. **Conversations:** the median time from an elder-side comment to the next leaders-side comment in
    the same thread, and how many elder comments are still unanswered.
26. **People reached:** of the group's people today (rule 3), how many have at least one touch the
    viewer can see dated in the period, as `reached` of `roster`.

#### Per leader

27. **Care log:** done entries they **wrote** in the period; entries they **took part in** (care rule
    3); plans in the period that are now done, cancelled, or still past due. *(build)* Plans are
    counted by `occurred_on`, which completing a plan overwrites, so a completed plan counts on the
    day it happened (see *Later*).
28. **Conversations:** leaders-side comments they wrote in the period (not deleted). *(build)* Only
    threads in the viewer's observation audience count (rule 2).
29. **Cares:** cares they own today that are open or monitoring, and how many have an overdue
    check-in (care rule 23).

#### Who sees what, and tone

30. **Leader activity** (`/dashboard/leaders`, after *People to check on*, full roles only; anyone else
    `notFound()`): every open group and every leader, with a group filter that narrows both. Above
    them, **church totals** (reports filed of expected, people reached of roster, cares owned, overdue
    check-ins), summed in staff-app from what is shown, so they follow the filter. *(build)*
    - Groups, leaders, a group's leaders and a person's groups sort by name **without accents**
      ("Álvaro" before "Douglas"; membership-management #89), not by code point or the database's
      collation.
    - An empty list says so under its heading: "There are no open groups to show." / "No hay grupos
      abiertos para mostrar."; "No one leads these groups right now." / "Nadie dirige estos grupos
      por ahora." Accepted at the design review, not drawn on the boards.
    - If the groups for the filter can't be read, the filter is hidden and `?groupId=` is ignored.
    - A group with no expected report keeps its real figures (people reached, unanswered), where the
      board blanked them; kept at the design review.
31. **My activity** (`/dashboard/activity`, the **last** item under Dashboard, leaders and deacons
    only): the same numbers for **their own** groups and **themselves**, with no filter and no
    totals. Full roles find themselves on *Leader activity*. Unlinked: "Link your account to a member
    to see your activity." / "Vincula tu cuenta a un miembro para ver tu actividad."; leading no
    group: "You don't lead a group right now." / "No diriges ningún grupo por ahora."
32. **No ranking, no comparing.** No sort by a metric, no position, no church average beside a
    leader's number, no "top leaders". Red (danger) only for not-filed reports, past-due plans and
    overdue check-ins. Every figure (segmented bar, meter, dot row) shows one group's or one leader's
    own numbers against its own whole. Kept on purpose (Dec 4, 2026); relaxing it is a spec change
    (see *Later*). *(design review)* Segments are filled with the solid tokens `success-solid`,
    `neutral-solid` and `danger-solid` (staff-app `tokens/`), each with a foreground that carries the
    count at AA in both modes; the dark values are the boards'.

#### Copy (en / es), Part 2

The approved boards (canvas page *Insights*, rules note) and `messages/*.json` (`Activity`) hold the
full wording. Numbers follow the language (2.3 and 86% / 2,3 and 86 %); counts use ICU plurals ("1
vencida" / "2 vencidas").

### Shared

33. **Permissions:** none new. Part 1 needs a small group scope; Part 2's elder endpoint needs
    `smallGroups: all`. `smallGroupReports: viewObservations` and the care permissions decide
    visibility as they already do.
34. **Computed on read.** No snapshots, no new tables, no background jobs. Queries are set-based over
    all groups in scope, reusing the reports-rule-10 window (`latest_held_reports`,
    `recent_meetings`) and the care visibility conditions. Target: under 500 ms on the full seed for
    an elder.
35. *(build)* **Names compare without accents** wherever insights sorts by name:
    `data/text_order.py` (`fold`, `name_sort_key`) in membership-management.

## Contracts

| Route | Who | Notes |
| --- | --- | --- |
| `GET /insights/people-to-check-on?groupId=` | Any small group scope | Rules 3–11. |
| `GET /insights/leader-activity?weeks=&groupId=` | `smallGroups: all` | Rules 22–30. |
| `GET /insights/my-activity?weeks=` | Scoped (leader, deacon) | Rules 22–29, 31. |

Shapes: `api/schemas/insights.py` in membership-management; hand-written types in staff-app's
`api/insights-api/types.ts` (update them by hand when the schemas change). Errors staff-app tells
apart (status + a phrase from `detail`, never shown):

| Status | `detail` contains | Meaning |
| --- | --- | --- |
| 403 | | Not allowed (rules 4, 30, 31) |
| 404 | `group` | `groupId` outside the caller's reach |
| 409 | `member` | `my-activity` without a linked member |
| 422 | `weeks` | `weeks` not one of 4, 8, 12, 26 |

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
- **Plans by planned date:** needs a planned-date column (rule 27).
- **The not-found tab title elsewhere:** the insights pages show "Page not found" in the tab when
  they refuse a role (staff-app `lib/page-title.ts`); other pages that call `notFound()` still keep
  their own title.
- **Thresholds as church settings** instead of constants.
- **Trends and charts** over time; exports.
- **Who wrote an observation**, so notes per report can be per leader.
