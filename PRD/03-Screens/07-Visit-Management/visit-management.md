# Screen: Visit Management

[← Back to PRD Index](../../README.md)

---

## Purpose

The planning and recording hub for all mosque visits. Allows Daes to schedule upcoming visits, log what happened after each visit, and review history. Allows Zone Heads to monitor visit progress across their zone.

---

## Access

| Role | Can do |
|------|--------|
| Admin | View and manage all visits across all zones |
| Zone Head | View and schedule visits for all Daes in their zone |
| Dae | View, schedule, and log their own visits only |

---

## Layout

### Page structure
- Top bar: "Visit Management" title, **+ Schedule Visit** button.
- Two view modes (toggle): **Calendar View** | **List View**.
- Filter bar: by date range, mosque, status, Dae (Zone Head/Admin only).

---

## Calendar View

### Purpose
Visual overview of scheduled and completed visits by date.

### Layout
- Monthly calendar as default view. Toggle to weekly or daily.
- Each visit appears as a color-coded dot or block on its scheduled date:
  - Blue: Scheduled (future).
  - Green: Completed.
  - Amber: In Progress (today, not yet logged).
  - Red: Overdue (past due date, not logged).
- Tapping a date opens a day-detail panel showing all visits for that day.
- Tapping a visit in the panel opens the Visit Detail view.

### Navigation
- Left/right arrows to move between months/weeks/days.
- "Today" button returns to current date.

---

## List View

### Purpose
Flat list for quick scanning, sorting, and filtering.

### Layout
- Sortable by: date (default), mosque name, status, Dae.
- Visit rows showing:
  - Date and time.
  - Mosque name.
  - Assigned Dae (Zone Head/Admin view).
  - Purpose.
  - Status badge.
  - GPS verified indicator.
- Tapping a row opens Visit Detail.

---

## Schedule Visit — Form

Accessed via **+ Schedule Visit** button from the dashboard or visit management screen.

### Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Mosque | Search + select | Yes | From assigned mosques (Dae) or all zone mosques (Zone Head) |
| Date | Date picker | Yes | Cannot schedule in the past |
| Time | Time picker | Yes | |
| Purpose | Dropdown | Yes | Routine check-in / Bayaan / Dars / Programme / First visit / Follow-up |
| Expected participants | Number | No | |
| Assigned Dae | Dae picker | Yes (Zone Head only) | Dae sees own name pre-filled, cannot change |
| Recurring | Toggle | No | If on: frequency picker (weekly / fortnightly / monthly) + end date |
| Notes / agenda | Textarea | No | |
| Reminder | Toggle + offset picker | No | Default: 2 hours before |

### Validation
- Mosque: required.
- Date + time: required, must be future.
- If recurring, end date must be after start date.

### Recurring visit behaviour
- Creates individual visit entries for each occurrence.
- Editing a recurring visit asks: "Edit this visit only" or "Edit all future visits."
- Deleting follows same pattern.

### On save
- Visit entry created with status "Scheduled."
- Dae receives a push notification: "New visit scheduled: [Mosque], [Date] at [Time]."
- If reminder is set, a reminder notification is queued.

---

## Visit Detail View

Shown when a scheduled visit is tapped.

### Layout
- Mosque name and link to Mosque Profile.
- Scheduled date/time.
- Assigned Dae name and link to Dae Profile.
- Purpose.
- Status badge.
- GPS check-in status (Verified / Not yet / Failed).
- **Log Visit** button (appears when date = today or past; becomes **Edit Log** if already logged).
- **Cancel Visit** button (with confirmation dialog).

---

## Log Visit — Form

Appears when the Dae taps **Log Visit** on a scheduled visit, or when logging a spontaneous (unscheduled) visit.

### Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Mosque | Pre-filled from schedule | Yes | Editable if logging spontaneous visit |
| Date | Pre-filled with today | Yes | |
| Time arrived | Time picker | Yes | |
| Time departed | Time picker | Yes | Must be after arrived |
| Who was present | Multi-select | No | Imam / Committee / Congregation / Youth / Women's group |
| Purpose | Pre-filled or Dropdown | Yes | |
| What happened | Textarea | Yes | Min 20 characters — outcome summary |
| Imam response | Dropdown | No | Very receptive / Receptive / Neutral / Reluctant / Not available |
| Follow-up needed | Toggle | No | If on: shows follow-up description field |
| Follow-up due date | Date picker | No (Yes if toggle on) | |
| Programme conducted | Toggle | No | If on: shows programme type and attendee count |
| Attachments | File/photo picker | No | Max 3 files, 10 MB each, JPG/PNG/PDF |
| GPS check-in | Auto / Manual fallback | Required | See GPS check-in rules below |

### GPS check-in rules
1. On form open, the system attempts to read the device's GPS location.
2. If the Dae is within 500m of the mosque's stored coordinates: automatically marks GPS check-in as **Verified**.
3. If outside 500m or GPS fails: shows a warning — "You appear to be outside the mosque's location. Please attach a photo of the mosque as confirmation."
4. If no GPS and no photo: visit log is saved but flagged as **Unverified** and surfaced to the Zone Head.
5. GPS coordinate and timestamp are stored with every log entry (not shown to the Dae, available to Zone Head/Admin).

### Automatic follow-up task creation
If **Follow-up needed** is toggled on:
- A task is automatically created after saving:
  - Title: "Follow up: [Mosque Name] — [Follow-up description]"
  - Assigned to: the same Dae.
  - Due date: the follow-up date entered in the form.
  - Linked to: this mosque profile.
- The Dae sees a confirmation: "A follow-up task has been created for [Date]."

### XP awarded on save
- Logging a verified visit: +100 XP.
- Logging with photo (unverified GPS fallback): +80 XP.
- Unverified log (no GPS, no photo): +30 XP (flagged).
- Conducting a programme: additional +50 XP.

---

## Spontaneous visit

Daes can log a visit that was not pre-scheduled by tapping **+ Log Unscheduled Visit**.

- Opens the Log Visit form with mosque field empty.
- Same form and rules as scheduled visits.
- Saved as a spontaneous visit (marked differently in history).

---

## Visit history

Accessible from the Mosque Profile (Tab: Visits) and from this screen (list view, filtered to a mosque).

Each visit record in history shows:
- Date / time.
- Dae name.
- Purpose.
- GPS verified status.
- Outcome summary (first 100 characters).
- Attachments (thumbnail grid).
- Full log available on tap.

Editing a past log is allowed within 24 hours. After 24 hours, only Admins can edit. All edits are logged in the audit trail.

---

## Reminders

- Default reminder: 2 hours before the scheduled visit.
- Configurable by the Dae when scheduling: 15 min / 1 hour / 2 hours / 1 day before.
- Delivered as push notification.
- If a visit is overdue (date passed, not logged): reminder sent at +24h and +48h to the Dae; at +72h the Zone Head is also notified.

---

## States

| State | Behaviour |
|-------|-----------|
| No visits scheduled | Calendar is empty. "No visits scheduled. Tap + to schedule your first." |
| All visits completed | Congratulatory note at top of list. |
| Network error | "Couldn't load visits. Pull to refresh." |
| GPS unavailable | Warning shown in log form; fallback to photo. |
| Log saving | Submit button disabled + spinner while request in flight. |

---

## Out of scope for v1

- QR code check-in at mosque entrance.
- Route planner / turn-by-turn navigation.
- Offline logging with auto-sync (v2).
- AI-generated visit summary from voice note (v3).

---

**Related:** [Dae Dashboard](../02-Dae-Dashboard/dae-dashboard.md) · [Mosque Profile](../05-Mosque-Profile/mosque-profile.md) · [Task Management](../08-Task-Management/task-management.md) · [Attendance & Check-in](../../04-Features/06-Attendance-and-Check-in/attendance-and-check-in.md) · [Data & Trust](../../05-Data-and-Trust/data-and-trust.md)
