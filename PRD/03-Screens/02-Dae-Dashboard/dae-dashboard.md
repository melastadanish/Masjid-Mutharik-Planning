# Screen: Dae Dashboard

[← Back to PRD Index](../../README.md)

---

## Purpose

The Dae's daily home screen. Gives them a clear picture of what to do today, what visits are coming up, how they're performing, and what their Zone Head has communicated — all in one distraction-free view.

---

## Layout

### Page structure
- Top navigation bar: app logo (left), notification bell with unread badge (right), profile avatar (right).
- Page title: "Assalamu Alaikum, [First Name]" with today's date.
- Four-section scrollable layout:
  1. Today's Task Summary
  2. Upcoming Visits
  3. XP Progress
  4. Announcements Feed

---

## Section 1: Today's Task Summary

### Purpose
Quick snapshot of the Dae's task workload for today.

### Layout
- Three summary cards in a row:
  - **Pending** — count of tasks not yet started.
  - **In Progress** — count of tasks actively being worked.
  - **Completed Today** — count of tasks marked done today.
- Each card is tappable and navigates to the Task Management screen filtered to that status.

### Behaviour
- Cards update in real time as the Dae changes task statuses.
- If all tasks for the day are completed, show a congratulatory message: "All done for today! ✓"
- If no tasks are assigned, show: "No tasks assigned today. Check with your Zone Head."

---

## Section 2: Upcoming Visits

### Purpose
A prioritized list of the Dae's scheduled mosque visits, sorted by date ascending.

### Layout
- Section header: "Upcoming Visits" with a **View All** link (goes to Visit Management).
- List of up to 5 upcoming visits, each showing:
  - Mosque name.
  - Scheduled date and time.
  - Visit purpose (if set).
  - Status badge: Scheduled / Overdue / Completed.
- **+ Schedule Visit** button at the bottom of the section.

### Behaviour
- Overdue visits (scheduled date has passed, not yet logged) are highlighted in amber.
- Tapping a visit card opens the Visit detail view.
- Tapping **+ Schedule Visit** opens the visit scheduling form (pre-filled with today's date).

### Empty state
"No upcoming visits. Tap + to schedule your first visit."

---

## Section 3: XP Progress

### Purpose
Motivates the Dae by surfacing their XP standing and progress toward the next milestone.

### Layout
- Current XP total displayed prominently.
- Progress bar showing XP earned toward the next badge or rank threshold.
- Current rank/badge name (e.g., "Active Dae", "Senior Dae", "Top Performer").
- Zone rank: "You are #3 in your zone this month."
- **View Leaderboard** link (navigates to leaderboard view on the Dae Profile screen).

### Behaviour
- XP updates in real time when tasks are completed or visits are logged.
- Reaching a new milestone triggers an in-app celebration animation and a push notification.

---

## Section 4: Announcements Feed

### Purpose
Surfaces broadcasts from the Zone Head so the Dae never misses important information.

### Layout
- Section header: "Announcements" with a **View All** link.
- Up to 3 most recent announcements, each showing:
  - Announcement title.
  - Date posted.
  - Short preview (first 100 characters of body).
- Unread announcements have a blue dot indicator.
- Tapping an announcement opens the full text in a modal or detail view.

### Empty state
"No announcements from your Zone Head yet."

---

## Navigation bar (bottom)

| Tab | Icon | Destination |
|-----|------|-------------|
| Home | Home icon | Dae Dashboard |
| Visits | Calendar icon | Visit Management |
| Tasks | Kanban icon | Task Management |
| Mosques | Mosque icon | My Assigned Mosques list |
| Profile | Avatar icon | Dae Profile |

---

## Notification bell

- Badge shows count of unread notifications.
- Tapping opens a notification tray (slide-down panel):
  - Each notification shows: type icon, message, timestamp, unread dot.
  - Notification types: new task assigned, visit reminder (24h before), XP milestone reached, new announcement, visit overdue.
  - **Mark all as read** button.
  - Tapping a notification navigates to the relevant screen.

---

## States

| State | Behaviour |
|-------|-----------|
| Loading | Skeleton cards shown for each section while data loads. |
| Network error | "Couldn't load your dashboard. Pull down to refresh." with retry. |
| No assigned mosques | Banner: "You have no assigned mosques. Contact your Zone Head." |
| First login / onboarding | Onboarding checklist overlay shown instead of normal dashboard. See [Onboarding](../../04-Features/10-Onboarding/onboarding.md). |

---

## Out of scope for v1

- Real-time chat with Zone Head.
- Offline mode (data cached, logging without internet).
- AI-generated daily coaching tip.

---

**Related:** [Task Management](../08-Task-Management/task-management.md) · [Visit Management](../07-Visit-Management/visit-management.md) · [Dae Profile](../06-Dae-Profile/dae-profile.md) · [XP & Gamification](../../04-Features/02-XP-and-Gamification/xp-and-gamification.md) · [Announcements & Notifications](../../04-Features/03-Announcements-and-Notifications/announcements-and-notifications.md)
