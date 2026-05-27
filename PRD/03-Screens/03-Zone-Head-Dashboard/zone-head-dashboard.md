# Screen: Zone Head Dashboard

[← Back to PRD Index](../../README.md)

---

## Purpose

The Zone Head's command center. Gives a real-time overview of zone health, Dae activity, visit progress, and pending tasks — enabling a Zone Head to coordinate their team without needing to contact each Dae individually.

---

## Layout

### Page structure
- Top navigation bar: app logo (left), notification bell with unread badge, Zone Head name and zone label (right).
- Page title: "Zone Dashboard — [Zone Name]" with today's date.
- Five-section layout (scrollable):
  1. Zone Metrics Overview
  2. Task Assignment Panel
  3. Visit Monitoring
  4. Session Management
  5. Activity Feed

---

## Section 1: Zone Metrics Overview

### Purpose
A high-level health summary of the zone at a glance.

### Layout
Four metric cards in a 2×2 grid:

| Card | Metric | Detail |
|------|--------|--------|
| Active Daes | Count of Daes with at least 1 activity this week | Tap → Dae list filtered to active |
| Tasks | X completed / Y total this week | Tap → Task board for the zone |
| Visits | X completed / Y scheduled this month | Tap → Visit calendar for the zone |
| Mosques | X active / Y total in zone | Tap → Mosque list for the zone |

Below the cards:
- **Zone health score** — a composite percentage (visits + tasks + active Daes) shown as a circular progress ring.
- **Trend indicator** — up/down arrow vs. last week.

### Behaviour
- All cards are live-updated.
- Tapping each card navigates to the relevant filtered list view.

---

## Section 2: Task Assignment Panel

### Purpose
The primary workflow for creating and assigning tasks to Daes in the zone.

### Layout
- Section header: "Tasks" with **+ New Task** button (primary).
- Sub-tabs: **All Tasks** | **Unassigned** | **Overdue**.
- Task list rows, each showing:
  - Task title.
  - Assigned Dae (or "Unassigned").
  - Priority badge (High / Medium / Low).
  - Due date.
  - Status badge (Pending / In Progress / Done).
- **Bulk assign** button: select multiple tasks → assign to a Dae in one action.

### Creating a new task
Tapping **+ New Task** opens a slide-up form:

| Field | Type | Required |
|-------|------|----------|
| Task title | Text | Yes |
| Description | Textarea | No |
| Linked mosque | Mosque picker (search/select) | No |
| Assign to | Dae picker (filtered to zone) | Yes |
| Priority | Dropdown: High / Medium / Low | Yes |
| Due date | Date picker | Yes |
| Reminder | Toggle + time picker | No |

- **Save** creates the task and assigns it. The Dae receives a push notification.

### Behaviour
- Overdue tasks surface at the top of the list with a red indicator.
- Unassigned tasks show a yellow warning indicator.
- Zone Heads can reassign any task in their zone by tapping the assignee field.

---

## Section 3: Visit Monitoring

### Purpose
Shows the Zone Head which visits are happening, which are overdue, and which need follow-up.

### Layout
- Section header: "Visits" with **+ Schedule Visit** button and **View Calendar** link.
- Three sub-tabs: **Upcoming** | **Overdue** | **Completed (this week)**.
- Visit list rows, each showing:
  - Mosque name.
  - Assigned Dae name.
  - Scheduled date/time.
  - Status: Scheduled / In Progress / Completed / Overdue.
  - GPS verified indicator (✓ if check-in logged).

### Behaviour
- Zone Head can schedule a visit on behalf of a Dae using the **+ Schedule Visit** form.
- Overdue visits send an automatic reminder to the Dae at +24h and +48h past the scheduled time; after +72h the Zone Head is also notified.
- Tapping a visit row opens the full visit detail, including the Dae's log (if completed).

---

## Section 4: Session Management

### Purpose
Allows the Zone Head to schedule and track zone-level sessions (bayaans, darses, progress reviews).

### Layout
- Section header: "Sessions" with **+ New Session** button.
- Session list showing:
  - Session name.
  - Type (Bayaan / Dars / Progress Review / Training).
  - Date and time.
  - Location or "Online."
  - Attendance count vs. expected.
  - Status: Upcoming / Completed / Cancelled.

### Creating a session
Tapping **+ New Session** opens a form:

| Field | Type | Required |
|-------|------|----------|
| Session name | Text | Yes |
| Type | Dropdown | Yes |
| Date and time | DateTime picker | Yes |
| Location / link | Text | Yes |
| Invite Daes | Multi-select (zone Daes) | Yes |
| Notes | Textarea | No |
| Recurring | Toggle + frequency picker | No |

- Invited Daes receive a push notification on session creation and a reminder 1 hour before.

---

## Section 5: Activity Feed

### Purpose
A live feed of everything happening in the zone — giving the Zone Head situational awareness without needing to drill into each Dae's records.

### Layout
- Section header: "Activity" with a **Filter** button.
- Chronological list of events (newest first):
  - Visit logged: "[Dae Name] completed a visit to [Mosque Name]."
  - Task completed: "[Dae Name] marked [Task Title] as done."
  - New mosque added: "[Dae Name] added [Mosque Name]."
  - Overdue alert: "[Dae Name]'s visit to [Mosque Name] is now overdue."
  - XP milestone: "[Dae Name] reached [Badge Name]."
- Each event is tappable and navigates to the relevant record.
- Filter options: by Dae, by mosque, by event type, by date range.

### Empty state
"No activity in your zone yet. Assign tasks and schedule visits to get started."

---

## Top navigation — Zone switcher

If the Zone Head manages more than one zone, a zone selector dropdown appears in the navigation bar. Switching zones reloads all sections for the selected zone.

---

## Announcement broadcast

A floating **Announce** button (bottom right) opens the announcement composer:

| Field | Type | Required |
|-------|------|----------|
| Title | Text | Yes |
| Body | Textarea | Yes |
| Audience | All Daes / Specific Daes (multi-select) | Yes |
| Priority | Normal / Urgent | Yes |

- Urgent announcements send a push notification immediately.
- Normal announcements appear in the Dae's announcement feed on next open.

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton cards per section. |
| No Daes in zone | Banner: "No Daes are assigned to this zone. Contact Admin to add team members." |
| Empty task list | "No tasks yet. Create your first task." |
| Network error | "Couldn't load zone data. Pull to refresh." |

---

## Out of scope for v1

- Side-by-side zone comparison view.
- Predictive visit scheduling (AI).
- Zone Head to Zone Head messaging.

---

**Related:** [Zone Management Screen](../09-Zone-Management/zone-management.md) · [Task Management](../08-Task-Management/task-management.md) · [Visit Management](../07-Visit-Management/visit-management.md) · [Announcements & Notifications](../../04-Features/03-Announcements-and-Notifications/announcements-and-notifications.md)
