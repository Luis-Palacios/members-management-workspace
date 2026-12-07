# Group member order (cross-repo spec)

Leaders want their group's people in their own order, usually by family, and fill their reports in
that order. There are no families in the app, so a leader sets the order by hand on the group page,
and the report form and saved reports follow it.

**Status:** done (Dec 6, 2026), merged: `design-canvas` PR #14 (`a3f8e00`), `membership-management` PR #92 (`393c182`), `staff-app` PR #132 (`e83701f`). `auth-server`: no change. The details live in code and in `membership-management/docs/GROUP-MEMBER-ORDER-API-HANDOFF.md` and `staff-app/docs/design/GROUP-MEMBER-ORDER.md`; this file keeps the decisions.

- **Depends on:** `small-group-reports.md` (rule 3, the roster), `guest-small-groups.md`,
  `small-group-leader-access.md`.
- **No new permission.** Reordering uses `smallGroups: update`, with the usual group scope.
- **Design:** Staff App canvas, next to `GroupDetail`: `GroupDetail-Reorder` (desktop) and
  `GroupDetail-Reorder-Phone-Dark-ES` (390 px).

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
   **A guest group's report form is one list too** (follow-up, Dec 7, 2026): guests and members
   together in the group's order, a *Guest* / *Invitado* tag on each guest, *Someone new came*
   below the list. It replaces the *Guests* and *Leaders and members* blocks, which split families.
   The group page keeps its two cards (rule 10).
8. **Past reports show in the current order,** not the order when they were filed. Nothing is
   copied onto reports. People in a past report who have since left have no position and go after
   the rest (rule 3).

### Who and how

9. **Anyone with `smallGroups: update` on the group** can reorder: leaders and co-leaders of the
   group, and staff whose scope is every group. Not on a closed group.
10. **A reorder mode on the group page.** *Order* / *Ordenar* opens it; each row gets a drag handle
    and up/down buttons (keyboard and small phones). *Done* / *Listo* saves the whole order in one
    request; *Cancel* / *Cancelar* drops the changes. No save per drag. The button is on the
    members card. A guest group shows guests and members in two cards, **and both cards have the
    *Order* button** (follow-up, Dec 7, 2026: the guests card comes first and the button was easy to
    miss); either one opens the same reorder mode, which lists everyone in one list in the members
    card's place. Out of it each card shows its own people in the group's order.
11. **The save sends the full list.** If someone joined or left in the meantime, the save is refused
    and the page reloads the roster with a message; the leader reorders again.

### Copy (en / es)

12. Button *Order* / *Ordenar*. Hint in reorder mode: *"Drag people into the order you fill your
    reports in."* / *"Arrastra a las personas en el orden en que llenas tus reportes."* Buttons
    *Done* / *Listo*, *Cancel* / *Cancelar*. Up/down labels *Move {name} up* / *Subir a {name}*,
    *Move {name} down* / *Bajar a {name}*. Saved toast *"Order saved."* / *"Orden guardado."* Roster
    changed: *"Someone joined or left this group while you were ordering. Here's the current list."*
    / *"Alguien entró o salió de este grupo mientras ordenabas. Esta es la lista actual."*

## Later (not in this spec)

- Families or households as data, with dividers between families on the group page and reports.
- Using the group's order in other lists (insights, care, prayer).
