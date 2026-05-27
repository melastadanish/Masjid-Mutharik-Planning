# Screen: Mosque Profile

[← Back to PRD Index](../../README.md)

---

## Purpose

The detailed record for each mosque. Acts as the single source of truth for everything the app knows about a mosque — its location, Imam, committee, Dae assignment, visit history, and engagement health.

---

## Access

| Role | Can view | Can edit |
|------|----------|----------|
| Admin | All mosques | All mosques |
| Zone Head | Mosques in their zone | Mosques in their zone |
| Dae | Assigned mosques only | Assigned mosques only |

---

## Layout

### Page structure
- Back button and breadcrumb: Zone → Mosque name.
- Header section: Mosque name (large), health score badge, status badge (Active / Inactive / New).
- Four tabs below header:
  1. **Info** — core details.
  2. **Visits** — visit history.
  3. **Tasks** — linked tasks.
  4. **Notes** — free-form notes and documents.
- Floating **+ Log Visit** action button (Dae and Zone Head only).

---

## Tab 1: Info

### Mosque details

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Mosque name | Text | Yes | Arabic/Urdu accepted. |
| Address | Textarea | Yes | Full street address. |
| Town / Village | Text | Yes | Smallest zone level. |
| Union Council | Text | Yes | Auto-filled from zone picker if available. |
| District | Text | Yes | Auto-filled. |
| Province | Text | Yes | Auto-filled. |
| Google Pin / coordinates | Map picker | Recommended | Lat/lng stored. Map shown inline. |
| Firqa (sect) | Dropdown | Yes | Barelvi / Deobandi / Ahle Hadith / Shia / Other |
| Capacity | Number | No | Approximate Jummah congregation size. |
| Year established | Year | No | |

### Imam details

| Field | Type | Required |
|-------|------|----------|
| Imam full name | Text | Yes |
| Imam phone | Phone | Yes |
| Imam WhatsApp | Phone | No |
| Imam email | Email | No |
| Imam education | Text | No |
| Relationship quality | Dropdown: Strong / Neutral / Needs Work | No |

### Committee members
- Repeatable list: each entry has Name + Role (Chairman / Secretary / Treasurer / Member) + Phone.
- Up to 10 committee members.
- Add / remove rows dynamically.

### Assigned Dae
- Shows current assigned Dae name, phone, and link to their profile.
- Zone Head and Admin can reassign via a Dae picker dropdown.

### Health score
- Displayed as a percentage with color ring (green / amber / red).
- Tooltip / info icon explains the composite formula: visit frequency (40%) + task completion (30%) + Imam engagement (20%) + programme activity (10%).
- Not editable directly — calculated automatically. See [Analytics & Reporting](../../04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md).

---

## Tab 2: Visits

### Purpose
Full visit history for the mosque, newest first.

### Layout
- Filter bar: date range, Dae (if Admin/Zone Head view).
- Visit list rows, each showing:
  - Date and time.
  - Dae who visited.
  - Purpose.
  - GPS verified indicator.
  - Status: Completed / Missed / Cancelled.
  - Quick preview of outcome (first 80 characters).
- Tapping a visit row opens the full visit log detail view.

### Summary at top
- Last visit date.
- Visit frequency: average visits per month (rolling 3 months).
- Total visits ever recorded.

### Empty state
"No visits logged for this mosque yet."

---

## Tab 3: Tasks

### Purpose
Shows all tasks linked to this mosque, regardless of who they're assigned to.

### Layout
- Three-column mini-Kanban or a flat list with status badges: Pending / In Progress / Done.
- Each task row shows: title, assigned Dae, due date, priority, status.
- **+ Add Task** button (Zone Head and Admin only) — opens task creation form pre-linked to this mosque.
- Tapping a task navigates to the full task detail in Task Management.

---

## Tab 4: Notes

### Purpose
A free-form scratchpad for observations, context, and attachments that don't fit structured fields.

### Layout
- Note list, newest first.
- Each note shows: author, date, note body (up to 1,000 characters), optional attachment.
- **+ Add Note** button — opens a text area with optional file/photo attachment.
- Notes are not editable after 24 hours (to maintain integrity); only Admins can edit or delete notes.

### Attachments
- Accepted formats: JPG, PNG, PDF.
- Max size: 10 MB per file.
- Stored securely and accessible to authorized roles only.

---

## Add / Edit mosque form

Accessible via **+ Add Mosque** (from zone or mosque list) or the **Edit** button on an existing profile.

### Validation
- Mosque name: required, min 3 characters.
- Address: required.
- Zone fields: at least District is required.
- Imam phone: must be a valid Pakistan phone number format (+92 or 0XXX).
- Firqa: required.

### Duplicate detection
Before saving a new mosque, the system checks for mosques with:
- The same name within a 500m radius, OR
- The same Imam phone number.

If a potential duplicate is found, a warning is shown: "A mosque with a similar name or Imam contact already exists nearby. Are you sure you want to add a new one?" The user can proceed or cancel.

---

## Mosque health score — calculation

| Factor | Weight | How measured |
|--------|--------|-------------|
| Visit frequency | 40% | Visits in the last 30 days vs. expected schedule |
| Task completion | 30% | Completed tasks linked to mosque vs. total assigned |
| Imam engagement | 20% | Relationship quality field + note activity |
| Programme activity | 10% | Sessions/bayaans logged in the last 30 days |

Score buckets:
- 70–100%: Active (green).
- 40–69%: At Risk (amber).
- 0–39%: Inactive (red).

A mosque with no visits in 60+ days is automatically flagged as "Risk — no recent visit" regardless of composite score.

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton layout for header and tabs. |
| Mosque not found | "This mosque no longer exists or you don't have access." |
| No visits | Empty state in Visits tab. |
| No tasks | Empty state in Tasks tab. |
| Saving edits | Inline spinner on Save button; form inputs disabled. |
| Save error | Error message below affected field(s). |

---

## Out of scope for v1

- Imam login / Imam-facing view.
- WhatsApp-shareable mosque ID card (planned for v2).
- Route planner to mosque.
- Merge duplicate mosques (Admin tool — v2).

---

**Related:** [Visit Management](../07-Visit-Management/visit-management.md) · [Task Management](../08-Task-Management/task-management.md) · [Analytics & Reporting](../../04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md) · [Map & Discovery](../../04-Features/05-Map-and-Discovery/map-and-discovery.md)
