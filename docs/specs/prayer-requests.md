# Prayer requests (cross-repo spec)

Today a prayer request is a line in a small group report: it's read that week and then lost. Nobody
records what happened, so the church can't look back and see how God answered. This spec makes a
**prayer request** a record of its own. It has a status and dated updates, and once it's answered,
the answer. Reports still feed it: every prayer item of a submitted report becomes a request. A
request can also be added with no report. The next report's form lists the group's open requests
to update. A new **Prayer** page shows what we're praying for and, under *Answered*, what God has
done.

**Status:** drafted December 9, 2026. Not started.

- **Depends on:** `small-group-reports.md` (reports rule N; scope, church week), `report-tags.md`
  (*tags rule N*: items, segments, tags, the person timeline), `report-autosave.md` (Draft /
  Submitted), `prayer-follow-up.md` (the weekly page, WhatsApp copy rules 12–13),
  `care.md` (visibility and *Others* patterns this reuses), `roles-and-permissions.md`. All on `main`.
- **Repo handoffs (the work, stage by stage):**
  - `auth-server/docs/PRAYER-REQUESTS-HANDOFF.md`
  - `membership-management/docs/PRAYER-REQUESTS-API-HANDOFF.md`
  - `staff-app/docs/design/PRAYER-REQUESTS.md`
- **Branch name in every repo:** `feature/prayer-requests`.
- **New permission:** `prayerRequest` (rule 28).
- **Design:** Staff App canvas (https://claude.ai/artifact/PLs9gdHVcigkRSAWJrsKs1), new page
  **"Prayer requests"**, to be drawn before staff-app starts: the Prayer page (each tab, phone and
  desktop, light and dark), a request's page, the add form, *Mark as answered*, the report form's
  *Still praying for* list, the item status pill on Report detail and Prayer & follow-up, the
  timeline rows, and the new praying-hands `PrayerIcon` on the `Sidebar` board. Each with a blue
  rules note matching this spec.

## Implementation order

1. `auth-server`: the `prayerRequest` resource and the roles (rule 28). Small.
2. `membership-management`: tables, the request routes, items linked to requests, syncing on
   submit / edit / delete, the timeline kind, the 8-week backfill.
3. `design-canvas`: the "Prayer requests" page (above).
4. `staff-app`: nav and `PrayerIcon`, the Prayer page, a request's page and forms, the report form's
   *Still praying for*, the pills on Report detail and Prayer & follow-up, the timeline rows, and
   WhatsApp copy.

**Parallel:** 1, 2 and 3 can run at the same time, because this spec fixes the permission names
and the API shapes. 4 waits for 2 (it regenerates the API types from the real routes) and 3.

**Deploy order:** membership-management and staff-app go out **together**. An older staff-app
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
    (heroicons has none; drawn like `CareIcon` in `components/icons.tsx`, outline at the nav's
    stroke). Prayer & follow-up keeps its place and label under Dashboard.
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

## Contracts

### auth-server

- `prayerRequest` resource and the roles of rule 28. No routes, no templates, no migration.
- Its permission tests list the new resource per role, as for `care`.

### membership-management

**Migration** (one; data backfill in a second revision on the same deploy):

- `prayer_requests`: `id`, `small_group_id` (FK, null = church), `requested_on` (date), `text`,
  `others` (≤ 200, null), `visibility` (`group` | `private` | `allLeaders`, check: `group` needs
  `small_group_id`), `status` (`praying` | `answered` | `closed`), `answer_kind` (`asAsked` |
  `differently`, null unless answered), `answer` (text, null unless answered), `answered_on`
  (date, null unless answered), `closed_note` (null), `source_report_id` (FK `small_group_reports`
  ON DELETE SET NULL, null), `unlinked_from_report` (bool), `author_user_id` (string, no FK),
  `author_member_id` (FK), `last_activity_at`, `created_at`, `updated_at`. Indexes on
  `(small_group_id, status)`, `(status, last_activity_at)`.
- `prayer_request_people`: `(prayer_request_id, member_id | guest_id)`, the same shape as
  `small_group_report_item_people` (one person per row, unique per request).
- `prayer_request_updates`: `id`, `prayer_request_id` (FK CASCADE), `kind` (`note` | `prayed` |
  `created` | `statusChanged` | `visibilityChanged` | `unlinked`), `text` (null unless `note` or a
  status note), `data` (JSONB for events: e.g. `{ "status": "answered" }`, `{ "reportId": 431,
  "meetingDate": "2026-12-03" }`), `author_member_id`, `created_at`, `edited_at`. `prayed` is
  unique per `(prayer_request_id, data->>'reportId')`.
- `small_group_report_items.prayer_request_id`: FK `prayer_requests` ON DELETE SET NULL, null. On
  `prayer` items it's the request created from it, and on `praise` items the request it answers
  (rule 10). Always null on `followUp`.

**Report shapes** (additive):

- `ReportItemSchema` gains `prayerRequest: { id, status, answerKind } | null`. The request comes
  through only if the viewer can see it (rule 21). Otherwise it's null, but `prayerRequestId` is
  still echoed (below) so a save keeps the link.
- `ReportItemSchema` gains `prayerRequestId: int | null`: the raw link, there to be sent back.
  It's returned only to callers who can edit the report.
- `ReportItemInputSchema` gains `prayerRequestId: int | null` (optional). Rules 9 and 10 validate
  it.
- The shared endpoint (`GET /small-group-reports/shared`) and the person timeline carry the same
  `prayerRequest` on their prayer items.

**Routes** (`CamelModel`, scope and rule 19 on every one):

| Route | Purpose |
| --- | --- |
| `GET /prayer-requests?tab=&groupId=&noGroup=&mine=&q=&from=&to=&cursor=` | The list (rules 23–25), cursor-paged (25) |
| `GET /prayer-requests/counts?groupId=&noGroup=&mine=&q=` | Counts per tab |
| `POST /prayer-requests` | Add one without a report (`create`) |
| `GET /prayer-requests/{id}` | The request, its source report (if the viewer can open it), and its stream |
| `PATCH /prayer-requests/{id}` | Text/tags (only with no linked report), Others, visibility, `requestedOn` |
| `DELETE /prayer-requests/{id}` | Only with no report (rule 20) |
| `POST /prayer-requests/{id}/status` | `{ "status": "answered", "answerKind": "asAsked", "answer": "…", "answeredOn": "2026-12-08" }`, `{ "status": "closed", "note": "…" }` or `{ "status": "praying", "note": "…" }` |
| `POST /prayer-requests/{id}/prayed` | `{ "reportId": 431 }`: *Still praying* (rule 16); idempotent per report |
| `POST /prayer-requests/{id}/updates` | `{ "text": "…" }` |
| `PATCH` / `DELETE /prayer-request-updates/{id}` | Own `note` updates only |
| `GET /small-groups/{id}/prayer-requests/open?reportId=` | The report form's list (rule 16): `praying`, visible, newest first, without this report's own |

```jsonc
// POST /prayer-requests
{
  "smallGroupId": 2,                 // or null for the church
  "requestedOn": "2026-12-09",
  "segments": [ { "type": "text", "text": "For " }, { "type": "person", "person": { "type": "member", "id": 198 } }, { "type": "text", "text": "'s surgery" } ],
  "others": null,
  "visibility": "group"
}

// A list row and the head of GET /prayer-requests/{id}
{
  "id": 57,
  "smallGroup": { "id": 2, "name": "Mujeres de Fe" },   // null for the church
  "requestedOn": "2026-10-13",
  "segments": [ /* SegmentSchema, as report items */ ],
  "others": null,
  "visibility": "group",
  "status": "answered",
  "answerKind": "asAsked",
  "answer": "The biopsy came back clear.",
  "answeredOn": "2026-12-08",
  "lastActivityAt": "2026-12-08T19:02:00Z",
  "needsUpdate": false,
  "source": { "reportId": 431, "meetingDate": "2026-10-13" },   // null with no report; also null when the viewer can't open it
  "unlinkedFromReport": false,
  "author": { "memberId": 198, "name": "Elena Morales" },
  "canChange": true,
  "canDelete": false
}
```

The list returns `{ "items": [...], "nextCursor": "…" | null }`. The page's stream is
`"stream": [ { "id", "kind", "text", "data", "author", "createdAt", "editedAt", "canEdit" } ]`.

**Timeline:** kind `prayerRequest` with `{ "event": "requested" | "answered", "prayerRequest": {…row} }`.

**Errors** the staff app tells apart (status + a phrase from `detail`): 422 `prayer_request`
(rule 9/10 link), 422 `answer` (answered without kind or text), 422 `answered_on` (future or
before `requested_on`), 422 `visibility` (`group` with no group), 422 `tag` and 422 `items` as
report tags, 409 `linked member`, 409 `report` (PATCH text on a request that is still linked),
404 for anything outside rule 19.

### staff-app

- **Routes:** `/prayer` (`?tab=praying|answered|needsUpdate|all&group=&mine=&q=&range=&from=&to=`),
  `/prayer/new`, `/prayer/{id}`. `/prayer*` needs `prayerRequest: view`, else redirect to `/`.
- **Nav:** the Prayer item and `PrayerIcon` (rule 22), its key `prayer`.
- **Report form:** sends `prayerRequestId` back on every prayer and praise item it read; the
  *Still praying for* list (rule 16), and the praise item it adds after *Answered*.
- **Report detail, Prayer & follow-up, Timeline:** the status pill and link (rules 21, 28).
- **Types and client:** regenerate from membership-management's OpenAPI; `prayerRequest` in
  `lib/auth/permissions.ts`.
- **Copy** (en / es): *Prayer* / *Oración*; *Add a prayer request* / *Agregar petición de
  oración*; *Still praying for* / *Seguimos orando por*; *Still praying* / *Seguimos orando*;
  *Mark as answered* / *Marcar como contestada*; *How did God answer?* / *¿Cómo respondió Dios?*;
  *No longer needed* / *Ya no se necesita*; *Pray again* / *Volver a orar*; *Needs an update* /
  *Necesita actualización*; *Edit in the report* / *Editar en el reporte*; *From a report item that
  was removed* / *De un punto de un reporte que se quitó*; empty *Answered*: *Answered prayers will
  show here, a record of God's faithfulness.* / *Aquí aparecerán las oraciones contestadas, un
  registro de la fidelidad de Dios.*

## Later (not in this spec)

- Everything in rule 29, especially the **yearly *Answered* view** for a year-end testimony time,
  and a **personal prayer diary** once members get features of their own.
- Prayer summaries from cares on the Prayer page (care rule 45).
