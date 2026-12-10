# Prayer requests (cross-repo spec)

Today a prayer request is a line in a small group report: it's read that week and then lost. Nobody
records what happened, so the church can't look back and see how God answered. This spec makes a
**prayer request** a record of its own. It has a status and dated updates, and once it's answered,
the answer. Reports still feed it: every prayer item of a submitted report becomes a request. A
request can also be added with no report. The next report's form lists the group's open requests
to update. A new **Prayer** page shows what we're praying for and, under *Answered*, what God has
done.

**Status:** done (Dec 9, 2026), merged: `auth-server` PR #46 (`f7d0f64`), `membership-management` PR #93 (`a974195`), `design-canvas` PR #15 (`a0f1a34`), `staff-app` PR #135 (`e21130a`). The details live in code and in the repo handoffs below; this file keeps the decisions.

- **Depends on:** `small-group-reports.md` (reports rule N; scope, church week), `report-tags.md`
  (*tags rule N*: items, segments, tags, the person timeline), `report-autosave.md` (Draft /
  Submitted), `prayer-follow-up.md` (the weekly page, WhatsApp copy rules 12–13),
  `care.md` (visibility and *Others* patterns this reuses), `roles-and-permissions.md`. All on `main`.
- **Repo handoffs (routes, shapes, errors and the work, stage by stage):**
  - `auth-server/docs/PRAYER-REQUESTS-HANDOFF.md`
  - `membership-management/docs/PRAYER-REQUESTS-API-HANDOFF.md`
  - `staff-app/docs/design/PRAYER-REQUESTS.md`
- **New permission:** `prayerRequest` (rule 28).
- **Design:** Staff App canvas (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1), page
  **"Prayer requests"** (`#page-prayer`), and `PrayerIcon` on the `Sidebar` board.

**Deploy order:** auth-server first (or with the rest). membership-management and staff-app go out **together**. An older staff-app
doesn't send `prayerRequestId` on items. Rule 9's text match keeps that from making duplicates,
but the report form's list and the pills need the new staff-app. The backfill (rule 11) runs in
the migration, on the deploy.

## Words

| Concept | English | Spanish | Code |
| --- | --- | --- | --- |
| The record | Prayer request | Petición de oración | `prayer_request` |
| The page and nav item | Prayer | Oración | `/prayer` |
| Statuses | Praying · Answered · No longer needed | Orando · Contestada · Ya no se necesita | `praying`, `answered`, `closed` |
| Kind of answer | As we asked · In another way | Como pedimos · De otra manera | `asAsked`, `differently` |
| Answer text | How God answered | Cómo respondió Dios | `answer` |
| Ongoing note | Update | Actualización | `prayer_request_update` |
| Prayed again at a meeting | Still praying | Seguimos orando | `prayed` |
| Gone quiet | Needs an update | Necesita actualización | |

## Rules (decided, don't reopen)

### What a request is

1. **A prayer request belongs to a small group or to the church** (no group). It isn't a personal
   diary: staff share it (decided: A for v1). A personal diary waits for member features.
2. **Staff only.** Members can sign in, but today they can only edit their own profile. They never
   see requests, including ones about them. Member features come later in their own spec.
3. **A request has:**
   - text (segments with tags, exactly like a report item: tags rules 2, 3 and 7; ≤ 1024
     characters, ≤ 10 tags);
   - **Others** (optional, ≤ 200): free text for people who aren't in the system (care rule 2);
   - its group or none; `requested_on` (church date, never in the future);
   - a visibility (rule 18), a status (rule 12), and an author (user id + linked member, as care
     rule 7: without a linked member, 409 "Link your account to a member to add a prayer request.");
   - a source: a report prayer item (rule 7), or none.
4. **An item with no tag is about the group as a whole** (tags rule 4). The same goes for a request.

### From reports

5. **Every prayer item of a submitted, held report becomes a request** (decided: A). Nobody has to
   click anything. Its group is the report's group, `requested_on` is the meeting date, its author is
   whoever submitted the report, and its visibility is `group`. Praise and follow-up items never
   create requests.
6. **Drafts create nothing.** Requests appear when the report becomes Submitted (both paths:
   `create_report` as submitted and `submit_report`). Auto-saves don't create them.
7. **The item and its request stay linked.** Report items are still replaced on every save, but
   each item carries its request's id (`prayer_request_id`): the server sends it on read and the
   form sends it back on save. Removing the link is the only way to lose it.
8. **A request from a report is edited in the report.** Its text and tags are the item's. Its page
   says *Edit in the report* to people who can edit that report. Everything else (status, updates,
   answer, visibility, Others) is edited on the request.
9. **Editing a submitted report syncs its requests:**
   - an item with a `prayerRequestId` from this report → the request takes the item's text and
     tags;
   - an item without one → first matched by exact text against this report's linked requests not
     already matched (so an older client can't make duplicates), else a new request;
   - a request whose item is gone, or whose report is deleted → **deleted** if nobody has touched it
     (no update, no *Still praying*, still `praying`, and visibility and Others unchanged). Otherwise
     it's **unlinked** and kept. It then becomes a request of its own, with *From a report item that
     was removed* on its page, and its text is editable there.
   - A `prayerRequestId` that isn't this report's prayer request → 422 `prayer_request`.
10. **Praise items can point to the request they answer** (`prayerRequestId` on a praise item;
    rule 16). The request must belong to the report's group, else 422 `prayer_request`. This only
    links the two; neither changes the other's text.
11. **Backfill:** a migration turns each prayer item of every **submitted, held** report with a
    meeting date in the **8 church weeks** before the deploy into a `praying` request (rule 5),
    `created_at` = the report's `submitted_at`. Older reports are left alone. Running it twice
    creates nothing new (items already linked are skipped).

### Status and updates

12. **Status:** `praying` → `answered` or `closed`. Any of them can go back to `praying`
    (*Pray again*), with an optional note.
    - **Answered** needs the kind (`asAsked`, *As we asked*; `differently`, *In another way*), the
      **answer** text (1–2000), and `answered_on` (church date, default today, not in the future
      and not before `requested_on`).
    - **No longer needed** takes an optional note (≤ 2000).
13. **Updates:** dated plain-text notes (1–2000), newest first: "Surgery moved to the 15th". The
    author can edit and delete their own (edit sets `edited_at`; delete removes it). It's not a
    conversation thread and there are no replies.
14. **The stream on a request's page** mixes updates and events the server writes: created (and
    from which report), *Still praying* at a meeting (rule 16), status changed (with its note or
    answer), visibility changed, unlinked from its report. Events are never edited.
15. **Needs an update:** a `praying` request with no activity for **8 weeks** (56 days by church
    date). Activity means created, an update, *Still praying*, or a status change. It is never closed
    automatically. Requests of closed groups are left out.

### On the report form

16. **Still praying for** sits above the new prayer items in the report form (held reports only,
    draft or submitted). It lists the group's `praying` requests the viewer can see, from other
    reports or with no report, newest first, and shows each one's text, chips, date and last update.
    Each request has three actions, which act on the request **right away** (not when the report is
    saved):
    - **Still praying** records a `prayed` event with this report's meeting date. Pressing it again
      on the same report does nothing.
    - **Answered** opens the answered dialog (rule 12). After saving, the form **adds a praise item**
      with the answer text and the request's tags, linked to the request (rule 10). The leader can
      edit or remove that item before saving the report.
    - **No longer needed** asks for an optional note.
    The list is collapsed after 5 (*Show all N*). Nothing is required: a leader can ignore it.
17. **Who can act on the form's list:** whoever can change the request (rule 20). Others see it
    read-only, or not at all if they can't see the request.

### Who sees and changes what

18. **Visibility**, chosen when adding and changed later by whoever can change the request:
    - `group`: *{Group}'s leaders and the elders*. The group's leaders and co-leaders, holders of
      `prayerRequest: all`, and the author. The default for requests with a group. Not offered
      without a group.
    - `private`: *Elders only*. Holders of `prayerRequest: all`, and the author.
    - `allLeaders`: *All leaders*. Everyone with `prayerRequest: view`.
    A request with no group has no default: the author picks `private` or `allLeaders`. The form
    carries one line of guidance: *Write only what's needed to pray well. Choose carefully who can
    see it.* / *Escribe solo lo necesario para orar bien. Elige con cuidado quién puede verla.*
19. **One access function** decides who sees a request. Every route, list, count, timeline row and
    pill uses it (as care rule 18). Outside the audience a request is 404, and it appears nowhere.
    A leader who steps down loses the group's `group` requests on the next request. People tagged in
    a request aren't hidden from it the way care hides a care from its own people (care rule 43):
    report items never were (tags rule 23).
20. **Who changes a request** (status, updates, visibility, Others, text when rule 8 allows):
    the author, the leaders and co-leaders of its group, and holders of `prayerRequest: all`. Delete:
    only requests with no report (a report's are removed through the report, rule 9), by the author
    or `prayerRequest: all`. Deleting removes its updates.
21. **Report detail and Prayer & follow-up** show the prayer item as today, plus the request's
    status pill and a link to it, **only to viewers who can see the request**. Others see the item
    with no pill, as now.

### The Prayer page

22. **Nav:** a top-level **Prayer** / *Oración* item (`/prayer`) for anyone with
    `prayerRequest: view`, placed after Care. Its icon is a new **praying-hands** `PrayerIcon`
    (heroicons has none; `components/icons.tsx`). It's **solid**, with the fingers cut out and a small
    gap between the palms: an outline version didn't read as hands at nav size. Prayer & follow-up
    keeps its place and label under Dashboard.
23. **Tabs** with counts: **Praying** (default) · **Answered** · **Needs an update** · **All**.
    *Needs an update* lists only the requests the viewer can change (rule 20).
24. **Filters:** group (each group in scope, plus *No group*), *Mine* (I'm the author or lead its
    group) / *All*, a search over the text and tagged people's names, and on *Answered* a date range
    on `answered_on` (*Last 3 months* default, *This year*, *Custom*; at most 2 years, as tags rule
    22). Tab, group, mine and range go in the URL; search does too (`?q=`).
25. **A row** shows the text with chips, the group (or *Church* / *Iglesia*), `requested_on`, the
    last activity and the status pill. On *Answered* it also shows the answer, its kind and **how
    long we prayed** (*Prayed for 5 weeks* / *Oramos durante 5 semanas*; days under 2 weeks, months
    from 3 months). A row opens the request's page (`/prayer/{id}`). **Add a prayer request** sits at
    the top of the page; on phones it's a floating button.

### WhatsApp

26. **Copy for WhatsApp** on answered requests, on the row and the request's page; **Copy all for
    WhatsApp** on the *Answered* tab with 2 or more rows (what the filters show, at most 30). It's
    copy only, never share, as Prayer & follow-up rule 12. Format (viewer's language, tags as plain
    first names, no links, no author):
    - One: `*Answered prayer · {Group or Church}* ({answered date})`, then `We asked: {text}`, then
      `{How God answered}: {answer}`. ES: `*Oración contestada · {Grupo o Iglesia}* ({fecha})`,
      `Pedimos: {text}`, `Cómo respondió Dios: {answer}`. `differently` adds ` (in another way)` /
      ` (de otra manera)` after the title.
    - All: `*Answered prayers · {range}*` / `*Oraciones contestadas · {range}*`, a blank line, then
      one block per request separated by blank lines.
    - The toast is the same as today: *Copied for WhatsApp* · *Check names and details before you
      share it.* Praying requests have no WhatsApp copy in v1.

### Person timeline

27. **New kind `prayerRequest`** (tags rules 21–22, care rule 13), only for requests the viewer can
    see that tag the person:
    - a request **without a report** gets a row at `requested_on` (*Prayer request*). A report's
      request already shows as its item in the report row, which gains the status pill (rule 21);
    - an **answered** request gets a row at `answered_on` (*Prayer answered*, with the answer).
    The **Prayer** type chip covers both, along with the report rows' prayer items. *Recent activity*
    includes them.

### Permissions

28. **New resource** in `auth-server/src/permissions/statements.ts`:
    `prayerRequest: ['all', 'view', 'create', 'update']`. `all` sees and changes every request
    whatever its visibility. `view` is the page and requests by rule 19, `create` is adding one,
    and `update` is changing one, checked by rule 20 on top.
    - **Roles:** `admin`, `elder`: all four. `smallGroupLeader`, `deacon`: `view`, `create`,
      `update`. `user`, `pending`: nothing.
    - Creating requests from a report needs nothing extra: whoever may submit the report creates
      them (rule 5). The *Still praying for* actions need `prayerRequest: update`.
    - Also the typed unions in staff-app `lib/auth/permissions.ts` and the route table in
      membership-management `docs/ARCHITECTURE.md` (`roles-and-permissions.md`, *Changing what a
      role can do*).

### Not in v1

29. A personal prayer diary, member access to requests, email or push notifications (new
    requests, *Needs an update* reminders), an "I prayed" counter, comments on a request, unread
    state, care prayer summaries on the Prayer page (care rule 45), a yearly *Answered in 2026*
    view, WhatsApp copy for praying requests, printing and export, and LLM suggestions.

## Later (not in this spec)

- Everything in rule 29, especially the **yearly *Answered* view** for a year-end testimony time,
  and a **personal prayer diary** once members get features of their own.
- Prayer summaries from cares on the Prayer page (care rule 45).
- **Open questions from the build, not decided:** while a group is picked, the person timeline's
  group filter hides church requests (the API filters by group); and the `@` people search on the
  request form checks `smallGroupReports`, so a user with only prayer permissions gets no results.
