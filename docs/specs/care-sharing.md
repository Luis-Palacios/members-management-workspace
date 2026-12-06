# Sharing care with the elders, and conversations on care log entries (cross-repo spec)

A leader logs how a meeting went, and sometimes something came up that the elders should know about.
Today the entry is saved and nobody is told: elders see it only if they happen to open the
calendar or the person's timeline, and the leader can't tell whether they did. This spec adds
**Share with the elders** (*Compartir con los ancianos*): a notification (in-app, email, push) that
links to the entry, and **Seen by** on the entry so the sharer knows who has read it. Part 2 adds
**one conversation per entry**, so the elders can answer, and the reply lands in the same
Conversations inbox and *Needs my reply* queue as report conversations.

**Status:** done (December 5, 2026), merged in every repo.
- **Part 1 (share and seen):** `design-canvas` #12, `auth-server` #44, `membership-management` #90,
  `staff-app` #130. Behind `CARE_LOG_SHARE_NOTIFICATIONS_ENABLED` (default `false`).
- **Part 2 (conversations on care log entries):** `design-canvas` #13, `auth-server` #45,
  `membership-management` #91, `staff-app` #131. Comment notifications behind
  `CARE_LOG_CONVERSATION_NOTIFICATIONS_ENABLED` (default `false`); threads work with it off.

Deploy order: `auth-server` (templates `care-log.shared`, `care-log-conversation.new`, `.reply`),
then `membership-management` (run Alembic migrations first), then `staff-app`. Turn on
`CARE_LOG_SHARE_NOTIFICATIONS_ENABLED` and `CARE_LOG_CONVERSATION_NOTIFICATIONS_ENABLED` in
`membership-management` once deployed (both follow notifications rule 3 for in-app and push).

Only the decisions are kept here; the code and the repo handoffs hold the rest:

- **Depends on:** `care.md`, `notifications.md`, `report-conversations.md`,
  `report-submitted-emails.md`, `roles-and-permissions.md`.
- **Repo handoffs:**
  - `auth-server/docs/CARE-SHARING-HANDOFF.md`
  - `membership-management/docs/CARE-SHARING-API-HANDOFF.md`
  - `staff-app/docs/design/CARE-SHARING.md`
- **No new permission.** Who receives a share is `careLog: all` (elders and admins, care rule 20);
  who may share or comment comes from the entry (rules 2 and 20).
- **Design:** Staff App canvas, page **Care**, rows **Sharing** (Part 1) and **Entry conversation**
  (Part 2), mirrored in `design-canvas/`.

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
22. **The share's message.** In Part 2 the share dialog (`message`) and the *Let the elders know*
    checkbox (`shareMessage` on create, complete and report drafts; refused with 422 `share_message`
    if sent unchecked, and 409 `inside_care` inside a care) gain an optional **message to the
    elders** ("What would you like them to know or answer?" / "¿Qué quieres que sepan o
    respondan?"), ≤ 4000. With a message, it becomes the thread's first comment (leaders' side
    unless the sharer is an elder), so the elders get *Needs my reply*; the comment event carries
    `fromShare: true` so share recipients aren't notified twice (they already receive
    `care-log.shared`). Without a message, the share is "for your information" and no thread
    starts.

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

## Later (not in this spec)

- Sharing a **plan** (e.g. "please pray, we visit them tomorrow"), and telling recipients when a
  shared plan is completed.
- **Remind** the recipients who haven't seen it; re-sharing after an edit.
- Choosing **which elders**, or sharing with people other than elders (a leader of another group).
- @mentions in conversations; threads on entries inside a care.
- Renaming the inbox routes from `/report-conversations` to `/conversations` once a third kind of
  thread exists.
