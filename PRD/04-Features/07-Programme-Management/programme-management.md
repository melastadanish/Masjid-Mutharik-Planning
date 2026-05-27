# Feature: Programme Management

[← Back to PRD Index](../../README.md)

---

## Purpose

Track the religious and educational programmes conducted at mosques — bayaans, darses, Quran circles, and other sessions. This creates a historical record of mosque engagement beyond just visits, and feeds into the mosque health score.

---

## Programme types

| Type | Description |
|------|-------------|
| Bayaan | A religious talk or lecture delivered at the mosque |
| Dars | A Quran or Hadith study circle |
| Jummah Khutbah | Friday sermon (optional to log separately from visit) |
| Training | IMS training session for Daes or community members |
| Progress Review | Zone Head-led review meeting with Daes |
| Community Event | Any other community gathering at the mosque |
| Online Session | Virtual programme (for female Daes or remote reach) |

---

## Logging a programme

Programmes can be logged in two ways:

### 1. During a visit log
In the **Log Visit** form, there is a "Programme conducted" toggle.
- If toggled on, a programme sub-form appears within the visit log:

| Field | Type | Required |
|-------|------|----------|
| Programme type | Dropdown | Yes |
| Programme title | Text | No |
| Duration | Number (minutes) | No |
| Speaker / Presenter | Text | No |
| Attendee count | Number | Yes |
| Notes | Textarea | No |
| Attachments | File picker | No |

- Programme is saved linked to the visit and to the mosque profile.
- +50 XP awarded for logging a programme during a visit.

### 2. Standalone programme entry
From the Mosque Profile → Programmes tab (or Zone Management → Sessions):
- Same fields as above, plus:

| Field | Type | Required |
|-------|------|----------|
| Date | Date picker | Yes |
| Time | Time picker | No |
| Location | Pre-filled from mosque / "Online" option | Yes |
| Linked visit | Search + select (optional) | No |

---

## Recurring programmes

Zone Heads can set up recurring programme schedules for a mosque.

### Recurrence options
- Weekly (e.g., every Friday after Jummah).
- Fortnightly.
- Monthly (e.g., first Sunday of each month).

### Behaviour
- Creates a schedule entry per occurrence visible on the mosque's programme calendar.
- Each occurrence must be individually logged by the Dae after it happens.
- The schedule creates a reminder notification for the assigned Dae before each occurrence.
- Editing recurrence: "Edit this occurrence only" or "Edit all future occurrences."

---

## Programme history per mosque

Accessible from the Mosque Profile.

### Layout
- Tab: **Programmes** (or within the Notes tab — TBD per final IA).
- Chronological list (newest first).
- Each entry shows:
  - Date.
  - Programme type badge.
  - Title (if set).
  - Attendee count.
  - Dae who logged it.
  - Notes preview (first 80 characters).
- Tapping expands to full detail.
- Filter by programme type, date range, Dae.

### Summary stats at top
- Total programmes this month.
- Average attendee count.
- Most common programme type.

---

## Reusable session templates

Zone Heads can create templates to standardize programme logging across their zone.

### Template fields
- Template name (e.g., "Weekly Dars Template").
- Default programme type.
- Default duration.
- Default notes / agenda structure.
- Suggested attachments (e.g., "Attach khutbah notes PDF").

### Using a template
- When logging a programme, a **Use Template** button appears.
- Selecting a template pre-fills the form with the template's defaults.
- All pre-filled fields remain editable before saving.

---

## Zone-level session management

Zone Heads schedule sessions for their Daes (not mosque-specific programmes — these are team coordination events).

### Session types (Zone Head managed)
- Progress review.
- Dae training.
- Bayaan attendance (Zone Head-organised).
- Online webinar.

### Scheduling flow
From Zone Head Dashboard → Session Management → **+ New Session**:

| Field | Type | Required |
|-------|------|----------|
| Session name | Text | Yes |
| Type | Dropdown | Yes |
| Date and time | DateTime picker | Yes |
| Location or link | Text | Yes |
| Invite Daes | Multi-select (zone Daes) | Yes |
| Notes / agenda | Textarea | No |
| Recurring | Toggle + frequency | No |

- Invited Daes receive a push notification immediately.
- Reminder sent 1 hour before.
- Post-session: Zone Head logs attendance (which Daes were present).

---

## Reminders

| Trigger | Recipient | Timing |
|---------|-----------|--------|
| Recurring programme due | Assigned Dae | 24h before |
| Zone Head session scheduled | Invited Daes | Immediately on creation |
| Zone Head session reminder | Invited Daes | 1 hour before |
| Programme not logged (scheduled but no log) | Dae | +24h after scheduled time |

---

## Out of scope for v1

- Video library for bayaan recordings.
- Khutbah notes library (see Resource Library).
- Attendee sign-in sheets (QR-based, v2).
- Programme rating / feedback form from attendees.

---

**Related:** [Visit Management](../../03-Screens/07-Visit-Management/visit-management.md) · [Mosque Profile](../../03-Screens/05-Mosque-Profile/mosque-profile.md) · [Zone Management](../../03-Screens/09-Zone-Management/zone-management.md) · [Attendance & Check-in](../06-Attendance-and-Check-in/attendance-and-check-in.md) · [Resource Library](../08-Resource-Library/resource-library.md)
