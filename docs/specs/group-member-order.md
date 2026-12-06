# Group member order (cross-repo spec)

Leaders want their group's people in their own order, usually by family, and fill their reports in
that order. There are no families in the app, so a leader sets the order by hand on the group page,
and the report form and saved reports follow it.

**Status:** in progress (Dec 5, 2026). `design-canvas` (PR #14, `a3f8e00`) and `membership-management` (PR #92, `393c182`) are merged on `main`. Ready for `staff-app`.

- **Depends on:** `small-group-reports.md` (rule 3, the roster), `guest-small-groups.md`,
  `small-group-leader-access.md`. All on `main`.
- **Repo handoffs (the work, stage by stage):**
  - `membership-management/docs/GROUP-MEMBER-ORDER-API-HANDOFF.md` — **done** (merged on `main`, PR #92)
  - `staff-app/docs/design/GROUP-MEMBER-ORDER.md` — **next**
- **Branch name in every repo:** `feature/group-member-order`.
- **No new permission.** Reordering uses `smallGroups: update`, with the usual group scope.
- **Design:** new boards on the Staff App canvas, next to `GroupDetail`: `GroupDetail-Reorder`
  (desktop) and `GroupDetail-Reorder-Phone-Dark-ES` (390 px). **Done & approved** (`design-canvas` PR #14, `a3f8e00`).
- **auth-server:** no change.

## Implementation order

1. ~~`membership-management`: the table, the ordering, the endpoint.~~ **Done** (PR #92, `main` at `393c182`).
2. `staff-app`: regenerate API types from `membership-management`, then implement the reorder mode on the group page (canvas boards are already approved in `design-canvas`).

## Rules (decided, don't reopen)

### The order

1. **One free order for everyone in the group**: leader, co-leaders, members and guests (in a guest
   group). The leader isn't pinned first; a family can include the leader's spouse.
2. **Default before anyone reorders: today's order.** Leader, co-leaders, members, then guests, each
   by name (`_roster_order`). A group nobody reorders sees no change.
3. **People without a position go after everyone with one,** in the default order among
   themselves. A new person therefore shows at the end; the leader drags them next to their family.
4. **Leaving drops the position.** Removing someone, moving a guest to another group, or deactivating
   a member or guest deletes their position in that group. Rejoining puts them at the end (rule 3).
5. **A role change keeps the position.** Positions belong to the person in the group, not to a
   membership period (a role change closes one period and opens another).
6. **Closing a group keeps the positions,** so its past reports keep showing in its order.

### Where it applies

7. **The group page, the report form (new reports and drafts) and the saved report view.** Every
   other list (insights, dashboards, prayer and follow-up, member pages) keeps its own order.
8. **Past reports show in the current order,** not the order when they were filed. Nothing is
   copied onto reports. People in a past report who have since left have no position and go after
   the rest (rule 3).

### Who and how

9. **Anyone with `smallGroups: update` on the group** can reorder: leaders and co-leaders of the
   group, and staff whose scope is every group. Not on a closed group.
10. **A reorder mode on the group page.** *Order* / *Ordenar* opens it; each row gets a drag handle
    and up/down buttons (keyboard and small phones). *Done* / *Listo* saves the whole order in one
    request; *Cancel* / *Cancelar* drops the changes. No save per drag. The button is on the
    members card. A guest group shows guests and members in two cards; its reorder mode lists
    everyone in one list in the members card's place, and out of it each card shows its own people
    in the group's order.
11. **The save sends the full list.** If someone joined or left in the meantime, the save is refused
    and the page reloads the roster with a message; the leader reorders again.

### Copy (en / es)

12. Button *Order* / *Ordenar*. Hint in reorder mode: *"Drag people into the order you fill your
    reports in."* / *"Arrastra a las personas en el orden en que llenas tus reportes."* Buttons
    *Done* / *Listo*, *Cancel* / *Cancelar*. Up/down labels *Move {name} up* / *Subir a {name}*,
    *Move {name} down* / *Bajar a {name}*. Saved toast *"Order saved."* / *"Orden guardado."* Roster
    changed: *"Someone joined or left this group while you were ordering. Here's the current list."*
    / *"Alguien entró o salió de este grupo mientras ordenabas. Esta es la lista actual."*

## Contracts

### membership-management

- **Migration**: new table `small_group_roster_positions`:
  - `id` identity PK; `small_group_id` FK `small_groups.id`; `member_id` FK `members.id` null;
    `guest_id` FK `guests.id` null; `position` int not null.
  - Check `num_nonnulls(member_id, guest_id) = 1`; unique `(small_group_id, member_id)` where
    `member_id IS NOT NULL`, unique `(small_group_id, guest_id)` where `guest_id IS NOT NULL`.
  - No rows at start (rule 2). Positions are 0-based and dense after each save.
- **Ordering**: `_roster_order` (in `data/small_groups/services.py`) becomes position first (people
  without one after, rule 3), then today's key. It already orders `roster_on_date` (report form) and
  the saved report view; `_detail` in `api/routers/small_groups.py` (group page) uses the same order,
  guests no longer always after members.
- **Leaving** (rule 4): one helper deletes the person's position in the group, called from every path
  that ends someone's membership without a new period in the same group: remove member, remove
  guest, move guest between groups, deactivate member, deactivate guest. Not role changes, not
  `close_small_group`.
- **New route** `PUT /small-groups/{small_group_id}/roster-order`, `require_permission("smallGroups",
  "update")`, group scope as `PATCH /small-groups/{id}` (404 outside it), rate limit `30/minute`.
  - Request: `{ "people": [{ "type": "member", "id": 12 }, { "type": "guest", "id": 4 }] }`, the
    group's active people in the new order.
  - Response 200: `SmallGroupDetailSchema`, in the new order.
  - 409 `This small group is closed.` (as `PATCH`).
  - 409, code `roster_changed`: the list isn't exactly the group's active people (someone missing,
    extra, or duplicated). `CodedHTTPError(409, "The group's people changed.", "roster_changed")`.
  - Replaces all positions of the group in one transaction.

### staff-app

- Regenerate API types from `membership-management` (`main` >= `393c182`: adds `PUT /small-groups/{small_group_id}/roster-order`, `SmallGroupRosterOrderSchema`, `RosterPersonRefSchema`).
- `SmallGroupDetailSchema.members` already carries both `member` and `guest` rows in the unified custom order from the API (`GET /small-groups/{id}` and `PUT /small-groups/{id}/roster-order`).
- `groups/[id]` page: `group-members-card.tsx` (`sortMembers`) and `group-guests-card.tsx` sort by
  role and name on the client today; both keep the API's order instead.
- The *Order* button shows only with `smallGroups: update` and an open group;
  reorder mode per rules 10–12 (matching the approved `design-canvas` boards `GroupDetail-Reorder` and `GroupDetail-Reorder-Phone-Dark-ES`). A drag-and-drop library is new to the app (dnd-kit is the expected choice; the handoff confirms).
- On `roster_changed`: leave reorder mode, refresh the group, show the message (rule 12).
- Report form and report view need no change: they already render the API's order.

## Later (not in this spec)

- Families or households as data, with dividers between families on the group page and reports.
- Using the group's order in other lists (insights, care, prayer).
