# Feature: XP & Gamification

[← Back to PRD Index](../../README.md)

---

## Purpose

Drive consistent engagement by rewarding Daes for real work — visits, tasks, feedback, training — with a transparent XP system, badges, streaks, and a leaderboard. The system must feel like recognition, not surveillance. Every XP event is tied to a genuine action, not manufactured busywork.

---

## XP system

### What earns XP

| Action | XP awarded | Notes |
|--------|-----------|-------|
| Log a verified visit (GPS confirmed) | +100 XP | |
| Log a visit (photo fallback, GPS failed) | +80 XP | |
| Log a visit (unverified — no GPS, no photo) | +30 XP | Flagged to Zone Head |
| Conduct a programme during a visit (bayaan/dars) | +50 XP | Additional on top of visit XP |
| Complete a task — High priority | +80 XP | |
| Complete a task — Medium priority | +50 XP | |
| Complete a task — Low priority | +30 XP | |
| Complete a task before due date | +10 XP bonus | Stacks with task XP |
| Submit post-visit feedback form | +20 XP | |
| Complete a training module | +40 XP | |
| Attend a zone session (bayaan/dars/review) | +30 XP | Attendance must be confirmed |
| Mentor a new Dae (30-day period) | +350 XP | Awarded at 30-day mark |
| First mosque visit ever | +50 XP one-time bonus | |

### What does not earn XP
- Creating a visit schedule without logging the outcome.
- Opening the app without completing an action.
- Editing an already-logged visit.

### XP decay
- No XP decay in v1. XP is cumulative and never decreases.
- Ranks are based on total XP, not recent XP. (Reconsider for v2 if leaderboard becomes stale.)

---

## Ranks

Ranks are awarded based on total XP thresholds.

| Rank | XP required | Badge colour |
|------|------------|-------------|
| New Dae | 0 | Grey |
| Active Dae | 500 | Bronze |
| Committed Dae | 1,500 | Silver |
| Senior Dae | 3,500 | Gold |
| Elite Dae | 7,000 | Platinum |
| Top Performer | 12,000 | Diamond |

- Rank up events trigger an in-app celebration animation and a push notification: "Congratulations! You've reached [Rank Name]."
- Rank badge is displayed on the Dae Profile header.

---

## Badges

Badges are one-time achievements awarded for reaching specific milestones.

| Badge name | Unlock condition | XP awarded on unlock |
|-----------|-----------------|---------------------|
| First Visit | Log first mosque visit | 50 XP |
| 10 Mosques | Visit 10 unique mosques | 200 XP |
| 25 Mosques | Visit 25 unique mosques | 400 XP |
| 30-Day Streak | Log activity on 30 consecutive days | 500 XP |
| Task Master | Complete 50 tasks | 300 XP |
| Programme Pro | Conduct 10 programmes | 250 XP |
| Top Dae | Rank #1 in zone for a calendar month | 400 XP |
| Consistent | Complete all scheduled visits in a month | 250 XP |
| Mentor | Successfully mentor a new Dae for 30 days | 350 XP |
| Pioneer | First Dae active in a newly created zone | 150 XP |
| Feedback Champion | Submit 20 post-visit feedback forms | 150 XP |
| Training Complete | Finish all available training modules | 200 XP |

- Badges are displayed in the Badges tab of the Dae Profile.
- Unearned badges are shown greyed-out with the unlock condition visible on tap.
- Earning a badge triggers a push notification and an in-app modal celebration.

---

## Streaks

### Definition
A streak counts consecutive days on which the Dae completes at least one qualifying action (visit logged, task completed, feedback submitted, session attended).

### Streak rules
- Streak resets to 0 if a day passes with no qualifying action.
- A "day" is defined by the Dae's local timezone.
- Streaks are tracked separately from XP — breaking a streak does not remove XP.
- Streak count is shown on the Dae Dashboard (XP section) and Dae Profile.

### Streak milestones
| Streak | Bonus XP |
|--------|---------|
| 7 days | +75 XP |
| 14 days | +150 XP |
| 30 days | +500 XP + 30-Day Streak badge |
| 60 days | +750 XP |
| 90 days | +1,000 XP |

---

## Leaderboard

### What it shows
- Zone leaderboard: ranked list of Daes within the Zone Head's zone, ordered by XP this month.
- Each row shows: rank, Dae name (or alias — see visibility), XP this month, rank badge.

### Leaderboard visibility — configurable by Zone Head

| Setting | Effect |
|---------|--------|
| Visible to all Daes in zone | Daes see their own rank and all other Daes' names and XP |
| Zone Head only | Only the Zone Head and Admin see the ranked list; Daes see only their own rank ("You are #X") |
| Anonymous | Daes see a leaderboard but names are replaced with aliases (e.g., "Dae #3") |

Default: **Zone Head only** (the safest default to prevent unhealthy competition before trust is established).

Zone Heads configure visibility in their Zone Management settings. Admins can override.

### Female Dae leaderboard
- If any female Daes are in the zone, the Zone Head can enable a separate female-only leaderboard.
- This ensures female Daes are recognised within their own group without being compared directly to male Daes in contexts with different visit constraints.

### Reset cadence
- Monthly: XP accumulated in the current calendar month is used for rankings.
- Historical rank history is preserved (viewable in the Dae Profile).

---

## Zone vs. zone competition (v2)

Planned for v2 — not in scope for v1. Zone Heads will be able to opt their zone into a monthly competition with another zone, ranked by composite activity metrics.

---

## Mentor system

### How it works
1. A Zone Head assigns a senior Dae (Active rank or above) as a mentor to a new Dae.
2. The mentor-mentee relationship is shown on both profiles.
3. Mentor earns XP for each week the mentee completes at least 3 qualifying actions.
4. At 30 days of active mentorship: the mentor receives the **Mentor** badge (+350 XP) and the mentee receives the **Supported Start** badge (+100 XP).

### Visibility
- The Zone Head sees mentor assignments in the Daes sub-tab of Zone Management.
- Mentees see their mentor's name on their Dae Profile.

---

## Anti-gaming rules

The XP system must reward genuine work. The following rules prevent gaming:

| Rule | Reason |
|------|--------|
| GPS / photo required for full visit XP | Prevents logging fake visits |
| Unverified visits earn reduced XP and are flagged | Maintains integrity without blocking rural Daes |
| Task XP only on completion (Done status) | Prevents inflating "in progress" count |
| Duplicate visit within 24h to same mosque = 0 XP | Prevents double-counting same visit |
| XP awards are server-computed, not client-submitted | Client cannot fabricate XP events |
| All XP events logged with timestamp, action, and record ID | Full audit trail |

---

## Notifications triggered by gamification

| Event | Notification |
|-------|-------------|
| Rank up | "You've reached [Rank Name]! 🎉" |
| Badge earned | "[Badge Name] badge earned!" |
| Streak milestone | "You've hit a [N]-day streak!" |
| XP awarded | Silent (no notification per action — would become noise) |
| Monthly rank update | "Zone rankings updated — you're #X this month." |

---

**Related:** [Dae Dashboard](../../03-Screens/02-Dae-Dashboard/dae-dashboard.md) · [Dae Profile](../../03-Screens/06-Dae-Profile/dae-profile.md) · [Visit Management](../../03-Screens/07-Visit-Management/visit-management.md) · [Task Management](../../03-Screens/08-Task-Management/task-management.md)
