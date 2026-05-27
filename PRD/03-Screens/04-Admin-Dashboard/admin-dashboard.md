# Screen: Admin Dashboard

[← Back to PRD Index](../../README.md)

---

## Purpose

The national-level command center for Admins. Provides a real-time overview of the entire IMS mosque engagement programme across all zones, provinces, and districts — giving leadership the ground-level visibility that previously never existed.

---

## Layout

### Page structure
- Top navigation bar: app logo (left), notification bell, Admin name and "Admin" role badge (right).
- Page title: "National Overview" with today's date.
- Five-section layout (scrollable):
  1. National Metrics Summary
  2. Zone Health Map
  3. User Management Panel
  4. System Activity Feed
  5. Quick Actions

---

## Section 1: National Metrics Summary

### Purpose
A single-screen snapshot of IMS mosque engagement across Pakistan.

### Layout
Six metric cards in a 3×2 grid:

| Card | Metric |
|------|--------|
| Total Mosques | Count of all registered mosques in the system |
| Active Daes | Count of Daes with at least 1 activity this week |
| Visits This Month | Total visits logged across all zones |
| Tasks Completed | Tasks marked Done this week |
| Zones Active | Count of zones with at least 1 activity this week |
| Pending Tasks | Count of overdue tasks system-wide |

Below the grid:
- **Programme health score** — a composite national score (visits + tasks + active zones), shown as a large percentage with trend arrow.
- **Week-over-week comparison** bar chart: visits and tasks for the past 4 weeks.

---

## Section 2: Zone Health Map

### Purpose
A visual representation of engagement health across the six-level zone hierarchy, letting leadership spot neglected areas instantly.

### Layout
- Interactive tree or map (two toggleable views):
  - **Tree view:** expandable hierarchy — National → Province → District → Tehsil → Union Council → Town/Village.
  - **Map view:** Pakistan map with zone overlays, color-coded by health score.
- Color coding:
  - Green: Active (health score ≥ 70%).
  - Amber: At Risk (40–69%).
  - Red: Inactive (< 40% or no activity in 30+ days).
- Tapping any zone node opens the Zone Detail view with metrics, Dae list, and recent activity.

### Behaviour
- Admin can drill down from National → Province → District without losing context (breadcrumb trail shown).
- Each zone node shows: health score, active Daes count, last visit date.

---

## Section 3: User Management Panel

### Purpose
The Admin's interface for managing all user accounts across the platform.

### Layout
- Section header: "Users" with **+ Add User** button and a search/filter bar.
- Filter options: by role, by zone, by status (Active / Inactive).
- User list table with columns:
  - Name
  - Role (badge)
  - Zone
  - Last active
  - Status (Active / Inactive)
  - Actions (Edit / Deactivate / Reset password)

### Add user flow
Tapping **+ Add User** opens a form:

| Field | Type | Required |
|-------|------|----------|
| Full name | Text | Yes |
| Email | Email | Yes |
| Phone | Phone | No |
| Role | Dropdown: Admin / Zone Head / Dae | Yes |
| Assigned zone | Zone picker | Yes (for Zone Head and Dae) |
| Gender | Dropdown | Yes |
| Send invite email | Toggle | Yes |

- On save, the system sends the user an email with a set-password link.

### Edit user
- All fields editable except email (requires Admin override flow).
- Role changes take effect immediately on next login.
- Deactivating a user revokes all sessions within 60 seconds.

---

## Section 4: System Activity Feed

### Purpose
A real-time log of significant system-wide events, available to Admins only.

### Layout
- Filter bar: by zone, by event type, by date range.
- Chronological list (newest first):
  - User created / deactivated.
  - Zone added / renamed.
  - Bulk data import completed.
  - New mosque registered.
  - Overdue visit alert (Dae not checked in for 72h+).
  - Anonymous report submitted.
  - System error / warning.
- Each event is tappable and links to the relevant record or audit log entry.

---

## Section 5: Quick Actions

### Purpose
One-tap shortcuts to the most common Admin tasks.

### Actions (displayed as a button row or icon grid)

| Action | Destination |
|--------|------------|
| Import data | CSV/Excel upload flow |
| Export report | Report generation modal |
| View audit log | Full audit log screen |
| Add zone | Zone hierarchy editor |
| Send national announcement | Announcement composer (all users) |
| System health | System monitoring screen |

---

## Bulk data import

Accessible from Quick Actions or the User Management panel.

### Supported import types
- Users (Daes and Zone Heads).
- Mosques.
- Zone structure.

### Flow
1. Admin selects import type.
2. Downloads a template CSV/Excel.
3. Fills in data and uploads the file.
4. System validates rows and shows a preview with error highlighting.
5. Admin confirms. System processes the import.
6. Summary shown: X rows imported, Y rows skipped (with reasons).

### Validation rules
- Duplicate email addresses rejected.
- Missing required fields flagged per row.
- Zone references must match existing zones.
- Invalid phone number formats flagged (not blocking — just warned).

---

## Audit log screen

Accessible from Quick Actions.

### Layout
- Filter bar: by user, by action type, by date range.
- Table columns:
  - Timestamp
  - User (who performed the action)
  - Action (what they did)
  - Record affected (link to the record)
  - IP address

### Logged events (non-exhaustive)
- User login / logout.
- Profile created, edited, deactivated.
- Mosque created, edited, deleted.
- Visit logged, edited.
- Task created, status changed, deleted.
- Zone created, renamed, restructured.
- Announcement sent.
- Bulk import performed.
- Role changed.
- Password reset.

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton cards and table rows. |
| No data | "No data available yet. Start by adding users and zones." |
| Network error | "Couldn't load national overview. Pull to refresh." |
| Import error | Error summary shown with row-level detail. Import not committed. |

---

## Out of scope for v1

- Custom report builder (drag-and-drop).
- API access management for third-party integrations.
- Multi-admin role differentiation (e.g., read-only Admin).

---

**Related:** [Users & Roles](../../02-Users-and-Roles/users-and-roles.md) · [Zone Hierarchy](../../06-Zone-Hierarchy/zone-hierarchy.md) · [Analytics & Reporting](../../04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md) · [Admin Control Panel](../../04-Features/11-Admin-Control-Panel/admin-control-panel.md)
