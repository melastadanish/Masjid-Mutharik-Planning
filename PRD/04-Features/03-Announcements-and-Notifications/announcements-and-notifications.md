# Feature: Announcements & Notifications

[← Back to PRD Index](../../README.md)

---

## Purpose

Keep every Dae informed without overwhelming them. Announcements are Zone Head broadcasts; notifications are system-generated alerts triggered by specific events. Both must be timely, relevant, and easy to dismiss.

---

## Announcements

### What they are
Zone Head (or Admin) composed messages broadcast to all or selected Daes in a zone. Not a chat — one-way communication only in v1.

### Who can send
- Zone Head: to Daes in their zone.
- Admin: to all users (any role, any zone).

### Who receives
- Zone Head announcement: selected Daes (all in zone, or a specific subset).
- Admin announcement: configurable audience (all users, all Zone Heads, all Daes, or specific zones).

### Announcement fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Title | Text | Yes | Max 100 characters |
| Body | Rich text / Textarea | Yes | Max 2,000 characters. Supports bold, lists, links. |
| Audience | Dropdown + multi-select | Yes | All Daes / Specific Daes |
| Priority | Normal / Urgent | Yes | |
| Schedule | Toggle + DateTime | No | Send now (default) or schedule for later |

### Priority behaviour

| Priority | Push notification | Feed placement |
|---------|------------------|---------------|
| Normal | Sent on next app open (batched, not immediate) | Appears in feed in chronological order |
| Urgent | Sent immediately as push notification | Pinned to top of feed until dismissed |

### Announcement feed (Dae view)
- Located in Section 4 of the Dae Dashboard.
- Shows up to 3 most recent announcements with a **View All** link.
- Unread announcements shown with a blue unread dot.
- Tapping opens the full announcement in a modal.
- "Mark as read" happens automatically on open.

### Announcement history (Zone Head view)
- In Zone Management → Announcements sub-tab.
- Shows all sent announcements with: title, date, audience, priority, and read receipt count ("Seen by X of Y Daes").
- Zone Head cannot edit announcements after sending (integrity).
- Admin can delete an announcement if it was sent in error.

### Read receipts
- The system records when each Dae opens an announcement.
- Zone Head sees an aggregate count: "Seen by 12 of 18 Daes."
- Zone Head cannot see which individual Dae has or hasn't read (to avoid creating pressure).
- Admin can see individual read status in the audit log.

---

## Push notifications

### Purpose
Time-sensitive alerts sent to a user's device, even when the app is not open.

### Delivery
- Web push notifications (browser-based) for v1 (web-first platform).
- Mobile push (FCM/APNs) added in the mobile app phase.
- Users must grant notification permission on first login. If denied, notifications fall back to in-app only.

### Notification types and triggers

| Type | Trigger | Recipient | Priority |
|------|---------|-----------|---------|
| New task assigned | Zone Head creates and assigns a task | Dae (assignee) | Normal |
| Task overdue (24h) | Task due date passed by 24h | Dae (assignee) | Normal |
| Task overdue (48h+) | Task due date passed by 48h | Zone Head | Urgent |
| Visit reminder | N hours before scheduled visit | Dae | Normal |
| Visit overdue (24h) | Visit not logged 24h after scheduled time | Dae | Normal |
| Visit overdue (72h+) | Visit not logged 72h after scheduled time | Zone Head | Urgent |
| New announcement (Urgent) | Zone Head sends Urgent announcement | Target Daes | Urgent |
| New announcement (Normal) | Zone Head sends Normal announcement | Target Daes | Normal (batched) |
| XP rank up | Dae reaches new rank threshold | Dae | Normal |
| Badge earned | Dae earns a badge | Dae | Normal |
| Streak milestone | Dae hits 7 / 14 / 30 / 60 / 90 day streak | Dae | Normal |
| New session scheduled | Zone Head schedules a session | Invited Daes | Normal |
| Session reminder (1h before) | 1 hour before session start | Invited Daes | Urgent |
| Monthly rank update | Start of new calendar month | All Daes in zone | Normal |
| Account created | Admin creates a new user | New user | System |
| Password reset | User requests reset | User | System |

### Notification tray (in-app)
- Accessible via the bell icon in the top nav bar on all screens.
- Badge shows count of unread notifications.
- Slide-down panel lists all notifications (newest first).
- Each notification: type icon, message, timestamp, unread dot.
- Tapping navigates to the relevant record (task, visit, announcement, profile).
- **Mark all as read** button.
- Notifications older than 30 days are hidden by default (expandable).

### Notification preferences
- Daes can configure which notification types they receive (push vs. in-app only).
- Cannot disable: urgent announcements, task assignments, visit reminders.
- Can disable: XP milestones, streak updates, monthly rank update.
- Settings accessible from profile → Notification Settings.

### Batching rules
- Normal priority notifications are batched and sent together (max once per hour during working hours 8am–10pm local time, once per day off-hours).
- Urgent notifications are sent immediately, no batching.
- XP/gamification notifications are limited to 3 per day maximum to prevent notification fatigue.

---

## In-app announcement feed vs. notification tray

| Feature | Announcement feed | Notification tray |
|---------|-----------------|------------------|
| Content | Zone Head/Admin composed messages | System-generated event alerts |
| Location | Dae Dashboard, Section 4 | Bell icon, all screens |
| Dismissal | Mark as read; stays in history | Disappears after 30 days |
| Source | Zone Head / Admin | System (automated) |
| Interactivity | Open full text | Navigate to related record |

---

## Out of scope for v1

- Dae-to-Imam direct messaging.
- Dae-to-Zone Head direct messaging.
- Group chat per zone.
- SMS fallback for users without smartphones.
- Email digest (weekly activity summary).

---

**Related:** [Dae Dashboard](../../03-Screens/02-Dae-Dashboard/dae-dashboard.md) · [Zone Head Dashboard](../../03-Screens/03-Zone-Head-Dashboard/zone-head-dashboard.md) · [Zone Management](../../03-Screens/09-Zone-Management/zone-management.md)
