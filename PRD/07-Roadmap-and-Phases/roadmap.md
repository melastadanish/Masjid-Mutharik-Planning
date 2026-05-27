# Roadmap & Phases

[← Back to PRD Index](../README.md)

---

## Two clocks

The project runs on two separate clocks that must not be conflated:

- **Build clock:** 2–3 months, $1,500–$2,000 — ships the v1 web prototype.
- **Adoption clock:** 18+ months — turns the tool into a running organization.

"Built" does not mean "done." The build clock ends with a working product. The adoption clock ends when the platform has 500+ consistent users and IMS recognizes it as an official initiative.

---

## v1 — Core (Must Have)

**Scope:** Web-first prototype for 500 users. Proves the core workflow.

**Timeline:** 2–3 months from build start.
**Budget:** $1,500–$2,000.

### v1 features

| Feature | Screen / spec |
|---------|--------------|
| Login with role-based routing | [Login](../03-Screens/01-Login/login.md) |
| Dae dashboard | [Dae Dashboard](../03-Screens/02-Dae-Dashboard/dae-dashboard.md) |
| Zone Head dashboard | [Zone Head Dashboard](../03-Screens/03-Zone-Head-Dashboard/zone-head-dashboard.md) |
| Admin dashboard (national overview) | [Admin Dashboard](../03-Screens/04-Admin-Dashboard/admin-dashboard.md) |
| Mosque profile — CRUD | [Mosque Profile](../03-Screens/05-Mosque-Profile/mosque-profile.md) |
| Dae profile — CRUD | [Dae Profile](../03-Screens/06-Dae-Profile/dae-profile.md) |
| Visit scheduling and visit log form | [Visit Management](../03-Screens/07-Visit-Management/visit-management.md) |
| Task Kanban board | [Task Management](../03-Screens/08-Task-Management/task-management.md) |
| Zone hierarchy tree view | [Zone Management](../03-Screens/09-Zone-Management/zone-management.md) |
| XP scoring and basic leaderboard | [XP & Gamification](../04-Features/02-XP-and-Gamification/xp-and-gamification.md) |
| Push notifications | [Announcements & Notifications](../04-Features/03-Announcements-and-Notifications/announcements-and-notifications.md) |
| Announcements broadcast | [Announcements & Notifications](../04-Features/03-Announcements-and-Notifications/announcements-and-notifications.md) |
| GPS check-in with photo fallback | [Attendance & Check-in](../04-Features/06-Attendance-and-Check-in/attendance-and-check-in.md) |
| Basic reporting (visits, tasks) | [Analytics & Reporting](../04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md) |
| Role-based permissions | [Users & Roles](../02-Users-and-Roles/users-and-roles.md) |
| Audit logs | [Admin Control Panel](../04-Features/11-Admin-Control-Panel/admin-control-panel.md) |
| Bulk data import | [Admin Control Panel](../04-Features/11-Admin-Control-Panel/admin-control-panel.md) |
| Onboarding checklist | [Onboarding](../04-Features/10-Onboarding/onboarding.md) |
| Anonymous reporting | [Feedback & Surveys](../04-Features/09-Feedback-and-Surveys/feedback-and-surveys.md) |

---

## v2 — Planned next

**Scope:** Scale from 500 to 2,000+ users. Add offline capability, community features, and multi-language support.

**Estimated timeline:** M4–M12 after v1 launch.

### Offline mode
- Visit logs saved locally without internet.
- Auto-sync on reconnect (conflict resolution: last-write-wins with timestamp).
- Cached mosque profiles available offline.
- Designed for low-signal rural areas of Pakistan.

### Community features
- Congregation directory (opt-in member list per mosque).
- Volunteer management board.
- Welfare request listings.
- Local Muslim directory.

### Finance tracking
- Mosque chanda (donation) log.
- Expense recording per mosque.
- Monthly budget report.
- Zakat disbursement tracking.

### Multi-language
- Full Urdu interface with RTL layout.
- Arabic interface option.
- Regional language packs.
- Urdu voice input for visit logs.

### Imam login (open question — may be v2 or v3)
- Imam creates an account linked to their mosque.
- Imam can log their own bayaans and darses.
- Imam can request a Dae visit.
- Imam can view the mosque's IMS programme history.
- Transforms the app from top-down monitoring to two-way community platform.

### Zone vs. zone competition
- Zone Heads opt their zone into monthly competitions.
- Ranked by composite activity metrics.
- Leaderboard shown to Zone Heads (not Daes by default).

### QR code check-in
- Unique printable QR code per mosque.
- Dae scans QR to auto-fill mosque field and confirm presence.

### WhatsApp-shareable mosque ID card
- Auto-generated PNG with mosque name, IMS branding, Dae details, QR code.
- Share button opens WhatsApp with image attached.

---

## v3 — AI features (future)

**Scope:** Intelligence layer on top of accumulated data.

**Estimated timeline:** M13+ after v1 launch.

### Features planned

| Feature | Description |
|---------|-------------|
| AI visit summary | Speak after a visit; AI fills in the log form from voice note |
| AI coaching tips | Personalised suggestions for each Dae based on their patterns |
| Risk-mosque detection | Auto-flag mosques not visited in 60+ days; suggest re-engagement |
| Smart schedule optimization | AI suggests optimal visit schedule based on travel distance and mosque health |
| Sentiment analysis | Analyse free-text feedback to surface themes and mood across zones |

---

## Implementation plan (adoption clock)

| Phase | Months | Activities |
|-------|--------|-----------|
| Foundation | M1–3 | Team formation, stakeholder engagement, v1 build, training content creation, pilot area selection |
| Recruitment & Training | M4–6 | Recruit and train Zone Heads, recruit Daes (30–40% female target), 3-day workshops, online training with XP |
| Pilot Deployment | M7–12 | Soft launch → full activation, regular visits, female programmes, monitoring, data collection |
| Evaluation & Refinement | M13–15 | Metrics analysis, feedback synthesis, product improvements, scale preparation |
| Expansion & Scaling | M16–18+ | 2–3 new zones every 2–3 months, experienced users become mentors, continuous improvement, 500+ active users |

---

**Related:** [Open Questions](open-questions.md) · [Overview](../01-Overview/overview.md)
