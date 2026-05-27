# Screen: Task Management

[← Back to PRD Index](../../README.md)

---

## Purpose

A focused, structured view for tracking work. Daes see and update their own tasks; Zone Heads create, assign, and monitor tasks across their zone.

---

## Access

| Role | Can do |
|------|--------|
| Admin | View and manage all tasks across all zones |
| Zone Head | Create, assign, and manage tasks in their zone |
| Dae | View and update status of tasks assigned to them only |

---

## Layout

### Page structure
- Top bar: "Tasks" title, **+ New Task** button (Zone Head and Admin only), filter/sort controls.
- **Kanban board** as default view.
- Toggle to **List view** for compact scanning.
- Filter bar: by priority, by mosque, by Dae (Zone Head/Admin), by due date range.

---

## Kanban View

### Three columns

| Column | Meaning |
|--------|---------|
| **Pending** | Task created and assigned but not yet started |
| **In Progress** | Dae has moved it to active work |
| **Done** | Dae has marked it as complete |

### Card layout
Each task card shows:
- Task title (bold).
- Linked mosque name (if any) — tappable, opens mosque profile.
- Assigned Dae avatar + name (Zone Head/Admin view only).
- Priority badge: 🔴 High / 🟡 Medium / 🟢 Low.
- Due date — shown in red if overdue.
- Comment count icon.
- Drag handle (for drag-to-move between columns on desktop).

### Moving cards
- **Dae:** can drag or tap-move their own cards between Pending → In Progress → Done.
- Dae cannot move cards from Done back to Pending (requires Zone Head or Admin).
- **Zone Head/Admin:** can move any card in their zone to any column.

### Column empty states
- Pending: "No pending tasks."
- In Progress: "No tasks in progress."
- Done: "No completed tasks yet."

---

## List View

### Layout
- Flat list sorted by due date (ascending) by default.
- Each row: task title, priority badge, mosque link, assignee, due date, status badge.
- Overdue rows highlighted in red background.
- Tapping a row opens Task Detail.

---

## Task Detail View

Opened by tapping any task card or row.

### Layout
- Task title (editable by Zone Head/Admin).
- Status badge (editable by Dae and above).
- Priority badge (editable by Zone Head/Admin).
- Due date (editable by Zone Head/Admin).
- Assigned to: Dae name (editable by Zone Head/Admin).
- Linked mosque: name + link (editable by Zone Head/Admin).
- Description: full text (editable by Zone Head/Admin).
- **Activity log:** chronological list of all status changes and comments.
- **Comment box:** any role can add a comment.
- **Edit** button (top right, Zone Head/Admin only): puts all fields into edit mode.
- **Mark as Done** button (Dae): moves card to Done, awards XP.

### Activity log entries
- "Task created by [Name] on [Date]."
- "[Name] moved this task to In Progress."
- "[Name] marked this task as Done."
- "[Name] commented: [text]."
- "[Name] changed due date from [old] to [new]."
- "[Name] reassigned from [old Dae] to [new Dae]."

All timestamps shown in local time.

---

## Create / Edit Task Form

Accessed via **+ New Task** or the Edit button on a task.

### Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Task title | Text | Yes | Max 100 characters |
| Description | Textarea | No | Max 1,000 characters |
| Linked mosque | Search + select | No | Filtered to zone |
| Assign to | Dae picker | Yes | Filtered to zone |
| Priority | Dropdown: High / Medium / Low | Yes | Default: Medium |
| Due date | Date picker | Yes | Cannot be in the past |
| Reminder | Toggle + offset picker | No | Options: 1 day / 2 days / 1 week before |

### Validation
- Title: required, min 3 characters.
- Assignee: required.
- Due date: required, future only.

### On save
- Task created with status "Pending."
- Assigned Dae receives a push notification: "New task assigned: [Title]. Due [Date]."
- Task appears in the Dae's Pending column.

---

## Bulk assign (Zone Head/Admin)

- Select multiple tasks via checkboxes in List View.
- **Assign selected** button appears in the action bar.
- Opens a Dae picker → select one Dae → confirm.
- All selected tasks reassigned in one action.
- Each affected Dae receives a notification.

---

## Filters and sorting

### Filters (applied to both Kanban and List view)
- Priority: High / Medium / Low / All.
- Status: Pending / In Progress / Done / Overdue / All.
- Linked mosque: search by mosque name.
- Assigned Dae (Zone Head/Admin only): search by name.
- Due date range: from / to date pickers.

### Sort options (List view)
- Due date (default, ascending).
- Priority (High first).
- Date created (newest first).
- Mosque name (alphabetical).

### Active filters indicator
- Filter bar shows a badge with the count of active filters.
- **Clear all** button resets filters.

---

## Priority rules

| Priority | Meaning | Visual treatment |
|----------|---------|-----------------|
| High | Must be done by due date — escalate if at risk | Red badge; appears at top of column |
| Medium | Standard task | Yellow badge; default |
| Low | Nice to do but not blocking | Green badge; appears at bottom of column |

Overdue tasks (any priority) always surface to the top of their column with a red background.

---

## XP on task completion

- Dae marks a task as Done: +50 XP (standard task).
- High priority task completed: +80 XP.
- Task completed before due date: +10 XP bonus.

See [XP & Gamification](../../04-Features/02-XP-and-Gamification/xp-and-gamification.md) for full rules.

---

## Overdue handling

| Time past due | Action |
|--------------|--------|
| 0–24h | Task highlighted red on Dae's board. Reminder notification sent. |
| 24–48h | Second reminder sent to Dae. |
| 48h+ | Zone Head receives an overdue alert: "[Dae Name]'s task [Title] is 48h+ overdue." |
| 7 days | Task flagged as "Severely overdue." Zone Head prompted to reassign or cancel. |

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton columns with placeholder cards. |
| No tasks | "No tasks here. Zone Head will assign tasks soon." (Dae view) |
| All tasks done | "All tasks complete!" celebration banner at top. |
| Network error | "Couldn't load tasks. Pull to refresh." |
| Drag-drop error | If move fails, card snaps back. Error toast shown. |

---

## Out of scope for v1

- Dae-created tasks (self-assigned).
- Task dependencies / blocking relationships.
- Recurring tasks (repeating on a schedule).
- Task templates (reusable task definitions).

---

**Related:** [Dae Dashboard](../02-Dae-Dashboard/dae-dashboard.md) · [Zone Head Dashboard](../03-Zone-Head-Dashboard/zone-head-dashboard.md) · [Mosque Profile](../05-Mosque-Profile/mosque-profile.md) · [XP & Gamification](../../04-Features/02-XP-and-Gamification/xp-and-gamification.md)
