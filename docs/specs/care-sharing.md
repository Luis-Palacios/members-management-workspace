# Sharing care with the elders, and conversations on care log entries (cross-repo spec)

A leader logs how a meeting went, and sometimes something came up that the elders should know about.
Today the entry is saved and nobody is told: elders see it only if they happen to open the
calendar or the person's timeline, and the leader can't tell whether they did. This spec adds
**Share with the elders** (*Compartir con los ancianos*): a notification (in-app, email, push) that
links to the entry, and **Seen by** on the entry so the sharer knows who has read it. Part 2 adds
**one conversation per entry**, so the elders can answer, and the reply lands in the same
Conversations inbox and *Needs my reply* queue as report conversations.

**Status:** drafted December 5, 2026. **Part 1 done** (December 5, 2026: `design-canvas` PR #12,
`auth-server` PR #44, `membership-management` PR #90, `staff-app` PR #130, all merged to `main`
behind `CARE_LOG_SHARE_NOTIFICATIONS_ENABLED`); Part 2 not started.

- **Depends on:** `care.md` (*care rule N*: the entry, its audience rule 8, participants rule 3,
  completing a plan rule 6, the report editor queue rules 64–68, entries inside a care rule 9),
  `notifications.md` (*notifications rule N*: one record, several channels; the lock-screen rule),
  `report-conversations.md` (*conversations rule N*: sides, unread, *Needs my reply*, the throttle,
  the inbox), `report-submitted-emails.md` (the outbox, consumer and preferences pattern),
  `roles-and-permissions.md`. All are on `main` and deployed behind their flags.
- **Repo handoffs (the work, stage by stage):**
  - `auth-server/docs/CARE-SHARING-HANDOFF.md`
  - `membership-management/docs/CARE-SHARING-API-HANDOFF.md`
  - `staff-app/docs/design/CARE-SHARING.md`
- **Branch name in every repo:** `feature/care-sharing`. Part 2 uses the same name on a new branch
  from `main` once Part 1 is merged; fixes to a merged part go on `fix/care-sharing-<what>`.
- **No new permission.** Who receives a share is `careLog: all` (elders and admins, care rule 20);
  who may share or comment comes from the entry (rules 3 and 22).
- **Design:** Staff App canvas, page **Care**, a new row **Sharing** (Part 1) and **Entry
  conversation** (Part 2), each with a blue rules note matching this spec. Boards: the entry page
  with *Share with the elders*, the share dialog, the shared state as the sharer, as an elder and as
  anyone else (rule 11); the *Let the elders know* checkbox on the log form, *Record how it went*
  and the report editor's queued entry; the notification row and the My profile grid row. Part 2:
  the thread on the entry page, the timeline row's comment count, a care thread in the Conversations
  inbox. Drawn in `design-canvas/` on the feature branch first (`/canvas-pull`, `/canvas-push`).

## Implementation order

Each part ships on its own; Part 2 starts after Part 1 is merged.

**Part 1: share and seen**

0. `design-canvas`: the Part 1 boards. Approved before staff-app starts. **Done** (PR #12): Care page,
   row *Sharing*. The components' share tweaks default to off, so every older board shows the flag-off
   look. Not drawn: the share email and push (their copy is rule 14).
1. `auth-server`: template `care-log.shared` (email en/es and push copy) and its path. **Done** (PR #44).
2. `membership-management`: the share table, routes, the outbox event and its consumer, the
   category, the flag, the entry schema's new fields, the report-draft flag. **Done** (PR #90).
3. `staff-app`: the share button and dialog, the checkbox in three forms, *Seen by*, the
   notification row, the My profile row. Needs 2's API types. **Done** (PR #130).

Steps 1 and 2 can run **in parallel**: this spec fixes the template name, `data` and path. Step 3
waits for 2 to be reviewed (it regenerates the API types).

**Part 2: conversations on care log entries**

0. `design-canvas`: the Part 2 boards.
1. `auth-server`: templates `care-log-conversation.new` and `.reply`.
2. `membership-management`: the thread tables, routes, the inbox union, the event and consumer.
3. `staff-app`: the thread on the entry page, the inbox rows, the share dialog's message.

Same parallelism as Part 1.

## Words

| Concept | English | Spanish | Code |
| --- | --- | --- | --- |
| Telling the elders about an entry | Share with the elders | Compartir con los ancianos | `care_log_share` |
| The checkbox in a form | Let the elders know | Avisar a los ancianos | `shareWithElders` |
| Who has opened it since | Seen by · Not yet | Visto por · Aún no | `seen_at` |
| The thread on an entry (Part 2) | Conversation | Conversación | `care_log_conversation` |

## Rules (decided, don't reopen)

### Part 1: what can be shared, and by whom

1. **Only done entries are shared.** The point is what happened ("how the meeting went"). A plan
   can't be shared; completing it (*Record how it went*, care rule 6) is when to share it. Cancelled
   and deleted entries can't be shared. Any kind (`call`, `message`, `meeting`, `visit`, `heard`,
   `note`) can.
2. **Who may share:** the entry's author and its participants (care rule 3), with `careLog: create`
   and a linked member (care rule 7). Elders may share too (with the other elders).
3. **Once per entry.** The first share is the only one: after it, nobody can share that entry again
   (no re-share, no *Remind*). Editing the entry after sharing notifies nobody.
4. **Existing entries count.** Any done entry, including ones logged before this ships, can be
   shared from its page (rule 6). Nothing is back-filled; nothing is shared automatically.
5. **Inside a care, too.** An entry inside a care (care rule 9) can be shared: elders and admins have
   `care: all`, so they can open it. Sharing doesn't change who sees the entry or the care.

### Part 1: where you share from

6. **The entry's page** (`/care-log/{id}`, care rule 56) gets a **Share with the elders** action for
   whoever may share (rule 2) while it hasn't been shared. It opens a short confirmation:
   "The elders will get a notification with a link to this entry. They'll see everything it says."
   with *Share* / *Cancel*. Toast: "Shared with the elders."
7. **A checkbox, *Let the elders know*,** unchecked by default, in:
   - the **log form** when the entry is saved as `done` (hidden while the status is *Planned*);
   - **Record how it went** (completing a plan, care rule 6);
   - the **report editor's** *Log care* form for a done entry (care rule 65): the queued entry
     carries the choice and is shared when it is created at submit (care rule 68), by its writer.
     The chip shows "· elders will be told" / "· se avisará a los ancianos".
   Checked, the entry is saved and shared in one request (one transaction). The form's toast adds
   "· shared with the elders" / "· compartido con los ancianos".
8. **While the flag is off** (rule 29) none of this shows: no action, no checkbox, and the API
   answers 404 `sharing_disabled`.

### Part 1: who is told

9. **Recipients: every elder and admin.** Users holding `careLog: all` (auth-server's
   `GET /internal/users/with-permission`, banned users left out), with a linked member, minus the
   sharer and minus anyone the entry is about. No picker in v1.
10. **A snapshot.** The recipients are fixed when the share is processed (seconds after it is
    saved): an elder added later isn't listed and isn't told; one who loses `careLog: all` later
    stays listed but gets nothing more and can't open the entry (care rule 8 still decides). Each
    recipient gets one in-app entry, plus email and push per their switches (notifications rules
    1–5). No throttle: one share, one notification each.

### Part 1: seen

11. **Seen = opened the entry's page after the share.** The page tells the API it was opened
    (an explicit `POST …/seen`, like conversations rule 11), which sets the recipient's `seen_at`
    once. Opening it from the notification, the calendar, a timeline or a pasted link all count.
    Opening it before the share doesn't. It also marks that recipient's in-app notification for the
    share read.
12. **Who sees what:**
    - **The sharer and the recipients:** "Shared with the elders by {name} · {date}", then
      **Seen by** {names, in the order they opened it} and **Not yet** {names}. While the recipients
      are still being worked out: "Telling the elders…" / "Avisando a los ancianos…".
    - **Everyone else who sees the entry:** only "Shared with the elders by {name} · {date}", no
      names, no counts.
    - On the timeline row and the calendar panel: a small "Shared with the elders" mark, nothing
      more. The seen list is only on the page.

### Part 1: what the notification says

13. **The lock-screen rule** (notifications rule 8): the push, the list entry and the email carry the
    sharer's name, the entry's kind and its date. Never the entry's text, notes, *Others*, *heard
    from*, the people it's about, the participants or the visibility.
14. **Copy.** In-app and push (same strings, notifications *Copy*):

    | | en | es |
    | --- | --- | --- |
    | Title | {actor} shared with the elders | {actor} compartió con los ancianos |
    | Secondary line | {Kind} · {date} | {Kind} · {date} |

    `{Kind}` is the care log kind label already in staff-app (Call, Messages, Meeting, Visit, Someone
    told us, Note / Llamada, Mensajes, Reunión, Visita, Nos contaron, Nota); `{date}` the entry's
    date in the list's short form ("Thu, Dec 4" / "jue 4 dic").

    Email: subject *"{actor} shared a care log entry with the elders"* / *"{actor} compartió un
    registro de cuidado con los ancianos"*. Body *"{actor} wants the elders to know about this
    {kind} from {date}. Open it to read it."* / *"{actor} quiere que los ancianos sepan de este
    registro ({kind}) del {date}. Ábrelo para leerlo."* (`{kind}` lower case, the existing
    lower-case labels: call, messages, meeting, visit, something heard, note / llamada, mensajes,
    reunión, visita, algo que supimos, nota). Button *Open entry* / *Abrir registro*. Why line:
    *"You're getting this because you're an elder. You can turn off these emails in My profile."* /
    *"Recibes este correo porque eres anciano. Puedes desactivar estos correos en Mi perfil."*
15. **One switch row** in My profile's email/push grid: *Care shared with the elders* / *Cuidado
    compartido con los ancianos*, shown only to users with `careLog: all`. Defaults on (no row =
    enabled).

### Part 2: the conversation

16. **One thread per entry**, the entry's own discussion. Separate from Part 1c's notes (care rules
    59–63): a note is a participant's own account of what happened; the conversation is the
    back-and-forth after it. Both stay.
17. **Not inside a care.** An entry inside a care has no thread: the care's stream is its
    discussion (care rule 29). Moving an entry that has a thread into a care (care rules 34–35) is
    refused with 409 `has_conversation`, and the form says "Entries with a conversation can't be
    moved into a care." / "Los registros con una conversación no se pueden mover a un
    acompañamiento." Starting a care *from* it without moving it is unaffected.
18. **Any done entry** can have one, shared or not. Planned and cancelled entries can't (the plan's
    purpose isn't the place to discuss). A deleted entry hides its thread everywhere, inbox
    included.
19. **Who reads it:** exactly who sees the entry (care rule 8 with rule 3). No separate audience.
20. **Who writes:** anyone who reads it and has `careLog: create` and a linked member (409 "Link your
    account to a member to comment." otherwise, like conversations rule 5).
21. **Same rules as report conversations**, applied to this thread: plain text 1–4000 (rule 7); edit
    and soft-delete your own, revisions kept and never returned (rules 8–9); sides by
    `smallGroups: all` at writing time (rule 6); `open`/`resolved`, any reader resolves or reopens,
    a new comment reopens (rule 10); unread per person (rule 11); *Needs my reply* when open and the
    last comment is on the other side (rule 12); `last_activity_at` as in rule 17.
22. **The share's message.** In Part 2 the share dialog and the *Let the elders know* checkbox gain
    an optional **message to the elders** ("What would you like them to know or answer?" / "¿Qué
    quieres que sepan o respondan?"), ≤ 4000. With a message, it becomes the thread's first comment
    (leaders' side unless the sharer is an elder), so the elders get *Needs my reply*. Without one,
    the share is "for your information" and no thread starts.

### Part 2: where threads show

23. **The Conversations inbox** (conversations rule 15) lists care threads next to report threads,
    in every tab, counted in every count, in the sidebar badge and dot and in the dashboards' *Needs
    my reply* blocks. A care row shows the kind icon, "{Kind} · {date}", the people's names (linked
    per tags rule 12), the last comment, and opens the entry's page at the thread. The group filter
    keeps care threads whose entry is about someone currently in that group (care rule 52's group
    reach). *Mark all read* includes them.
24. **The entry's page** shows the thread under the notes (open, newest last), with the composer at
    the bottom, *Resolve* / *Reopen*, and the unread mark; opening the page marks it read. The
    timeline row and the calendar panel show "{n} comments" linking to the page, nothing more.

### Part 2: who hears about comments

25. **Recipients of a comment**, each still able to read the entry (rule 19, by the same function
    the API uses, like conversations rule 23), never the commenter:
    - the entry's author and participants;
    - everyone who has commented in the thread;
    - if the entry was shared: its share recipients (rule 10), for **leaders'-side comments only**
      (like watchers, conversations rule 19).
26. **The throttle** (conversations rule 20): one notification per thread per person until they open
    it. In-app, email and push follow it (notifications rule 5).
27. **Copy** (lock-screen rule, rule 13: never comment text or names of the people it's about):

    | | Title (en) | Title (es) | Secondary line |
    | --- | --- | --- | --- |
    | New | {actor} started a conversation on a care log entry | {actor} inició una conversación en un registro de cuidado | {Kind} · {date} |
    | Reply | {actor} replied on a care log entry | {actor} respondió en un registro de cuidado | {Kind} · {date} |

    Email: subject = title; body *"Open the entry to read and reply."* / *"Abre el registro para
    leer y responder."*; button *Open conversation* / *Abrir conversación*; why line by reason:
    author or participant *"…because you're on this entry."* / *"…porque estás en este registro."*;
    commenter *"…because you commented in it."* / *"…porque comentaste en ella."*; elder *"…because
    it was shared with the elders."* / *"…porque se compartió con los ancianos."*, each followed by
    *"You can turn off these emails in My profile."* / *"Puedes desactivar estos correos en Mi
    perfil."*
28. **One switch row:** *Care conversations* / *Conversaciones de cuidado*, for everyone with
    `careLog: view`.

### Flags

29. **`CARE_LOG_SHARE_NOTIFICATIONS_ENABLED`** (default
    `false`) gates sharing as a whole: with it off there is no share UI and no share route (rule 8),
    since a share that tells nobody would mislead. **`CARE_LOG_CONVERSATION_NOTIFICATIONS_ENABLED`**
    (default `false`) gates only the comment notifications: threads work with it off, as report
    conversations do without their emails. Both follow notifications rule 3 for the in-app and push
    channels. They use the new `*_NOTIFICATIONS_ENABLED` naming the notifications spec plans
    (*Later*); the older flags keep their names.

## Contracts

### auth-server

- **Part 1: template `care-log.shared`** in `notificationTemplates`. `data` (strict):
  `actorName` (1–200), `kind` (`call | message | meeting | visit | heard | note`), `occurredOn`
  (ISO date), `reason` (`elder`, the only value). Path: `/^\/care-log\/[1-9]\d*$/`. Push copy in
  `push-copy.ts` from the table in rule 14 (the kind labels and the short date helper are copied
  from staff-app, as for the other kinds; change them together).
- **Part 2: templates `care-log-conversation.new` and `care-log-conversation.reply`.** `data`:
  `actorName`, `kind`, `occurredOn`, `reason` (`onEntry | commented | elder`, rule 25's three
  groups; a person in several gets the first), `startedBy` (`elders | leaders`). Same path shape.
- Everything else (envelope, idempotency, push channel, status codes) unchanged. No migration.

### membership-management

**Part 1**

- **Migration:** `care_log_entry_shares` (`id`, `care_log_entry_id` unique FK, `shared_by_user_id`,
  `shared_by_member_id` FK members, `created_at`, `recipients_resolved_at` null until processed) and
  `care_log_entry_share_recipients` (`share_id` FK cascade, `user_id`, `member_id` FK members,
  `seen_at` null, PK `(share_id, user_id)`). `report_care_drafts` gains `share_with_elders boolean
  not null default false`.
- **`POST /care-log/{id}/share`** (`careLog: create`) → 201 `CareLogShareSchema`. Errors: 404
  outside the audience or deleted (care rule 57), 404 `sharing_disabled`, 403 `not_on_entry` (not
  author or participant), 409 `already_shared`, 409 `link_member`, 422 `not_done`. Body: none in
  Part 1; Part 2 adds `{ "message"?: string }`.
- **`POST /care-log`** and **`POST /care-log/{id}/complete`** accept `shareWithElders: boolean`
  (default false). True with a planned status → 422 `not_done`; with the flag off → 404
  `sharing_disabled`. Same transaction as the save.
- **Report care drafts:** create/update accept `shareWithElders`; true on a planned draft → 422
  `not_done`. At submit (care rule 68) the created entry is shared by its writer in the same
  transaction.
- **`POST /care-log/{id}/seen`** (`careLog: view`) → 204. Sets `seen_at` for the caller if they are a
  recipient with none yet; otherwise a no-op 204 (never reveals whether the caller is one). Also
  sets `read_at` on the caller's `user_notifications` with `subject_key = care_log_share:{id}`.
- **`CareLogEntrySchema`** gains (additive):
  - `share`: `null`, or `{ sharedBy: { memberId, name }, sharedAt, recipientsPending: bool,
    recipients: [{ memberId, name, seenAt | null }] | null }`; `recipients` is null for anyone but
    the sharer and the recipients (rule 12), and ordered seen first (by `seenAt`), then by name.
  - `canShare: bool` (flag on, done, not shared, caller author or participant with `careLog:
    create` and a linked member).
- **Event** `care_log_entry.shared`, `schema_version` 1, aggregate `care_log_entry`, payload
  `shareId`, `careLogEntryId`, `sharedByUserId`, `occurredAt`. Written in the share's transaction
  while the flag is on; `next_attempt_at = now()`, `expires_at = created_at + 24 h`, plus the
  fast-path background task.
- **Consumer:** entry gone, deleted or no longer done → `processed`, no deliveries, share left with
  no recipients. Otherwise candidates = `with-permission careLog:all`, keep those linked to a member,
  drop the sharer and the entry's people (rule 9), write the recipient rows and
  `recipients_resolved_at`, then hand them to `notifications/` with category `care_log_share`,
  template `care-log.shared`, path `/care-log/{id}`, subject key `care_log_share:{entryId}`.
- **Preferences:** key `careLogShare` in `email`, `available`, `push`, `availablePush` (additive).

**Part 2**

- **Migration:** `care_log_conversations` (one per entry, unique `care_log_entry_id`; the same
  status and `last_*` columns as `report_conversations`), `care_log_conversation_comments`,
  `care_log_conversation_comment_revisions`, `care_log_conversation_reads` (`last_read_at`). Its
  own tables, not `report_conversations` (which requires a report and checks access through it).
- **Routes** (audience = the entry's, rule 19; 404 outside it):
  - `GET /care-log/{id}/conversation` → `ConversationThreadSchema` (same shape as report threads,
    anchor `{ "type": "careLog", "careLogEntryId": n }`), 404 `no_conversation` when none.
  - `POST /care-log/{id}/conversation/comments` `{ body }` → 201, creating the thread if needed;
    422 `not_done`, 409 `inside_care`, 409 `link_member`.
  - `PATCH` / `DELETE /care-log-conversation-comments/{id}`; `POST /care-log-conversations/{id}/read`,
    `/resolve`, `/reopen`, same bodies and answers as the report ones.
  - `CareLogEntrySchema` gains `conversation: null | { id, status, commentCount, unread,
    needsMyReply }` and `canComment: bool`.
  - `POST /care-log/{id}/share` accepts `message`; with one, the comment is created in the same
    transaction (rule 22).
- **Inbox** (`GET /report-conversations`, `/counts`, `/read-all` and the badge, paths unchanged):
  items gain `careLogEntry: null | { id, kind, occurredOn, people }`; `group` and `report` become
  nullable (null exactly when `careLogEntry` is set); the anchor union gains `careLog`. Care threads
  are included when the caller has `careLog: view`. membership-management may deploy before
  staff-app: no care thread exists until staff-app's UI creates one.
- **Event** `care_log_conversation.comment_added` and its consumer: recipients per rule 25, the
  throttle per rule 26, category `care_log_conversation`, subject key `care_log_conversation:{id}`
  (opening the thread marks those entries read, notifications rule 13).
- **Preferences:** key `careLogConversation` (additive).

### staff-app

- Part 1: the page action and dialog (rule 6), the checkbox in the three forms (rule 7), the shared
  block and *Seen by* (rule 12), calling `POST …/seen` once per page view when `share` is set, the
  mark on the timeline row and calendar panel, the notification copy (rule 14), the My profile row
  (rule 15). Regenerate the API types.
- Part 2: the thread on the page (rule 24), the inbox rows and filter (rule 23), the share message
  (rule 22), the copy (rule 27), the My profile row (rule 28). Regenerate the API types.
- Spanish uses *tú*.

## Later (not in this spec)

- Sharing a **plan** (e.g. "please pray, we visit them tomorrow"), and telling recipients when a
  shared plan is completed.
- **Remind** the recipients who haven't seen it; re-sharing after an edit.
- Choosing **which elders**, or sharing with people other than elders (a leader of another group).
- @mentions in conversations; threads on entries inside a care.
- Renaming the inbox routes from `/report-conversations` to `/conversations` once a third kind of
  thread exists.
