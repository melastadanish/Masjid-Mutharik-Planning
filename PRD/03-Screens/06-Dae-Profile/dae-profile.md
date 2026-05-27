# Screen: Dae Profile

[← Back to PRD Index](../../README.md)

---

## Purpose

The Dae's personal record. Serves two audiences: the Dae themselves (tracking their own performance, XP, badges, and tasks) and their Zone Head (monitoring performance and managing assignment). The design must feel like a personal achievement space, not a surveillance file.

---

## Access

| Role | Can view | Can edit |
|------|----------|----------|
| Admin | All Dae profiles | All fields |
| Zone Head | Daes in their zone | Limited (see below) |
| Dae | Own profile only | Own editable fields only |

---

## Layout

### Page structure
- Header: profile photo (avatar), Dae full name, zone, current rank badge.
- XP progress bar below header.
- Five tabs:
  1. **Personal Info**
  2. **Assigned Mosques**
  3. **Performance**
  4. **Tasks**
  5. **Badges**

---

## Tab 1: Personal Info

### Fields — Dae-editable

| Field | Type | Notes |
|-------|------|-------|
| Profile photo | Image upload | Max 5 MB, JPG/PNG |
| Full name | Text | |
| Phone | Phone | Pakistan format |
| WhatsApp | Phone | Optional |
| Email | Email | Used for login and notifications |
| Gender | Dropdown: Male / Female | Affects visit type options |
| Education | Text | e.g. Hafiz, Alim, BA, etc. |
| City / Town | Text | Personal location |
| Bio / About | Textarea | Optional, max 300 characters |

### Fields — Admin/Zone Head only (read-only for Dae)

| Field | Notes |
|-------|-------|
| Assigned zone | Zone name; editable by Admin only |
| Join date | Set on account creation |
| Role | Dae; editable by Admin only |
| Status | Active / Inactive; editable by Admin only |
| Zone Head | Name of assigned Zone Head |

### Password change
- Dae can change their own password via a separate "Change Password" link.
- Requires current password + new password (confirmed).

---

## Tab 2: Assigned Mosques

### Purpose
A list of all mosques currently assigned to this Dae.

### Layout
- Mosque list, each row showing:
  - Mosque name.
  - Location (town/district).
  - Health score badge.
  - Last visit date.
  - Status: Active / Overdue (if last visit > scheduled frequency).
- Tapping a mosque navigates to its Mosque Profile.

### Assignment management
- Assigning and removing mosques is done by the Zone Head or Admin only.
- The Dae sees the list but cannot self-assign.

### Empty state
"No mosques assigned yet. Contact your Zone Head."

---

## Tab 3: Performance

### Purpose
A transparent view of the Dae's work output over time. Framed as a personal achievement record, not a surveillance report.

### Layout

**Current period summary (this month):**
- Visits completed / visits scheduled.
- Tasks completed / tasks assigned.
- Sessions attended.
- XP earned this month.

**Trend charts (last 3 months):**
- Bar chart: visits per week.
- Bar chart: tasks completed per week.
- Line chart: XP earned per month.

**Zone rank:**
- "You are ranked #X in [Zone Name] this month."
- Rank only shown if leaderboard visibility is set to "visible to Daes" (configurable by Zone Head).

### Visibility rules
- A Dae sees only their own performance.
- Zone Head sees performance for all Daes in their zone.
- Admin sees all.

---

## Tab 4: Tasks

### Purpose
A personal task list for the Dae — their filtered view of the full Task Management board.

### Layout
- Three sub-tabs: **Pending** | **In Progress** | **Done**.
- Task rows showing: title, linked mosque, due date, priority badge.
- Tapping a task opens the task detail view.
- **No** ability for the Dae to create tasks — tasks are assigned by Zone Heads only.

### Empty states
- Pending: "No pending tasks."
- In Progress: "No tasks in progress."
- Done: "No completed tasks yet. Keep going!"

---

## Tab 5: Badges

### Purpose
The gamification showcase. Celebrates the Dae's milestones and motivates continued engagement.

### Layout
- Badge grid (3 columns).
- Earned badges are shown in full color with name and date earned.
- Unearned badges are shown as greyed-out outlines with the unlock condition shown on tap.
- Tapping an earned badge shows a detail card: badge name, description, date earned, XP awarded.

### Badge list (v1 set)

| Badge | Unlock condition | XP awarded |
|-------|-----------------|------------|
| First Visit | Log your first mosque visit | 50 XP |
| 10 Mosques | Visit 10 unique mosques | 200 XP |
| 30-Day Streak | Log activity on 30 consecutive days | 500 XP |
| Task Master | Complete 50 tasks | 300 XP |
| Top Dae | Rank #1 in zone for the month | 400 XP |
| Mentor | Mentor a new Dae for 30 days | 350 XP |
| Consistent | Complete all scheduled visits in a month | 250 XP |
| Pioneer | First Dae active in a new zone | 150 XP |

See [XP & Gamification](../../04-Features/02-XP-and-Gamification/xp-and-gamification.md) for full XP rules.

---

## Edit profile flow

Tapping the **Edit** button (top right) puts the Personal Info tab into edit mode.

- Fields become editable inline.
- **Save** and **Cancel** buttons appear at the top.
- Save triggers validation; errors shown inline below each field.
- Successful save shows a brief "Profile updated" toast notification.

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton layout for header and first tab. |
| No assigned mosques | Empty state in Assigned Mosques tab. |
| No tasks | Empty state in Tasks tab. |
| No badges earned | "No badges earned yet. Complete visits and tasks to earn your first badge." |
| Profile not found | "This profile does not exist or you don't have access." |

---

## Out of scope for v1

- Public Dae profile visible to Imams.
- Direct messaging from profile.
- Dae-to-Dae mentorship dashboard (planned for v2).
- CV/certificate export.

---

**Related:** [Dae Dashboard](../02-Dae-Dashboard/dae-dashboard.md) · [XP & Gamification](../../04-Features/02-XP-and-Gamification/xp-and-gamification.md) · [Task Management](../08-Task-Management/task-management.md) · [Users & Roles](../../02-Users-and-Roles/users-and-roles.md)
