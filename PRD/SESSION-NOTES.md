# Session Notes — Masjid Mutharik PRD

This file tracks what has been discussed, decided, and is pending across all working sessions on this PRD.

---

## How to use this file

- **Before each session:** read the "Last session" and "Up next" sections to resume quickly.
- **After each session:** update "Last session", move completed items to "Decisions log", and update "Up next".
- **Open questions resolved:** move them from [open-questions.md](./07-Roadmap-and-Phases/open-questions.md) to the "Decisions log" here with the rationale.

---

## Current status

| Item | Status |
|------|--------|
| PRD folder structure | ✅ Complete |
| Overview | ✅ Written |
| Users & Roles | ✅ Written |
| Login screen | ✅ Written |
| Dae Dashboard | ✅ Written |
| Zone Head Dashboard | ✅ Written |
| Admin Dashboard | ✅ Written |
| Mosque Profile | ✅ Written |
| Dae Profile | ✅ Written |
| Visit Management | ✅ Written |
| Task Management | ✅ Written |
| Zone Management | ✅ Written |
| Authentication feature | ✅ Written |
| XP & Gamification | ✅ Written |
| Announcements & Notifications | ✅ Written |
| Analytics & Reporting | ✅ Written |
| Map & Discovery | ✅ Written |
| Attendance & Check-in | ✅ Written |
| Programme Management | ✅ Written |
| Resource Library | ✅ Written |
| Feedback & Surveys | ✅ Written |
| Onboarding | ✅ Written |
| Admin Control Panel | ✅ Written |
| Data & Trust | ✅ Written |
| Zone Hierarchy | ✅ Written |
| Roadmap & Phases | ✅ Written |
| Open Questions | ✅ Written |
| Review & refinement | 🔲 Not started |

---

## Last session

**Date:** 2026-05-27
**What we did:**
- Set up the full PRD folder structure (7 folders, 20 files).
- Wrote detailed specs for all 9 screens and all 11 features.
- Wrote Data & Trust, Zone Hierarchy, Roadmap, and Open Questions docs.
- Every file cross-links to related specs.

**Where we stopped:**
- PRD is a first draft — not yet reviewed or refined.
- No decisions have been made on the 8 open questions yet.

---

## Up next

Suggested order for review sessions (one topic per session):

| # | Topic | File | Priority |
|---|-------|------|----------|
| 1 | Overview & goals — confirm scope and success metrics | [overview.md](./01-Overview/overview.md) | High |
| 2 | Users & Roles — confirm permissions matrix, decide on female Dae specifics | [users-and-roles.md](./02-Users-and-Roles/users-and-roles.md) | High |
| 3 | Login & Authentication — confirm security requirements | [login.md](./03-Screens/01-Login/login.md) + [authentication.md](./04-Features/01-Authentication/authentication.md) | High |
| 4 | Dae Dashboard — review layout and section priorities | [dae-dashboard.md](./03-Screens/02-Dae-Dashboard/dae-dashboard.md) | High |
| 5 | Visit Management — confirm GPS rules and fallback policy | [visit-management.md](./03-Screens/07-Visit-Management/visit-management.md) | High |
| 6 | Task Management — confirm Kanban rules and Zone Head/Dae boundaries | [task-management.md](./03-Screens/08-Task-Management/task-management.md) | High |
| 7 | Mosque Profile — confirm health score formula and fields | [mosque-profile.md](./03-Screens/05-Mosque-Profile/mosque-profile.md) | High |
| 8 | Zone Head Dashboard + Zone Management | [zone-head-dashboard.md](./03-Screens/03-Zone-Head-Dashboard/zone-head-dashboard.md) + [zone-management.md](./03-Screens/09-Zone-Management/zone-management.md) | High |
| 9 | XP & Gamification — confirm XP table, badge set, leaderboard visibility | [xp-and-gamification.md](./04-Features/02-XP-and-Gamification/xp-and-gamification.md) | Medium |
| 10 | Open Questions — work through the 8 unresolved decisions | [open-questions.md](./07-Roadmap-and-Phases/open-questions.md) | High |
| 11 | Admin Dashboard + Control Panel | [admin-dashboard.md](./03-Screens/04-Admin-Dashboard/admin-dashboard.md) + [admin-control-panel.md](./04-Features/11-Admin-Control-Panel/admin-control-panel.md) | Medium |
| 12 | Dae Profile + Onboarding | [dae-profile.md](./03-Screens/06-Dae-Profile/dae-profile.md) + [onboarding.md](./04-Features/10-Onboarding/onboarding.md) | Medium |
| 13 | Announcements & Notifications | [announcements-and-notifications.md](./04-Features/03-Announcements-and-Notifications/announcements-and-notifications.md) | Medium |
| 14 | Analytics & Reporting | [analytics-and-reporting.md](./04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md) | Medium |
| 15 | Feedback & Surveys | [feedback-and-surveys.md](./04-Features/09-Feedback-and-Surveys/feedback-and-surveys.md) | Medium |
| 16 | Programme Management | [programme-management.md](./04-Features/07-Programme-Management/programme-management.md) | Low |
| 17 | Map & Discovery | [map-and-discovery.md](./04-Features/05-Map-and-Discovery/map-and-discovery.md) | Low |
| 18 | Resource Library | [resource-library.md](./04-Features/08-Resource-Library/resource-library.md) | Low |
| 19 | Data & Trust — confirm data model and security rules | [data-and-trust.md](./05-Data-and-Trust/data-and-trust.md) | Medium |
| 20 | Zone Hierarchy — confirm 6-level structure and rollup rules | [zone-hierarchy.md](./06-Zone-Hierarchy/zone-hierarchy.md) | Medium |
| 21 | Roadmap — confirm v1 scope cut and v2 priorities | [roadmap.md](./07-Roadmap-and-Phases/roadmap.md) | High |

---

## Decisions log

*Decisions made during review sessions are recorded here with the date and rationale.*

| Date | Topic | Decision | Rationale |
|------|-------|----------|-----------|
| 2026-05-27 | Core Goals | Removed goals 5 & 6 (budget, scale) — moved to Constraints | They are constraints, not outcomes |
| 2026-05-27 | Success Metrics | Visit logging rate → "80% of assigned mosques receive at least 1 logged visit per month" | Measures mosque coverage, the real goal |
| 2026-05-27 | Success Metrics | Dae performance visibility → "Every active Dae logs minimum 4 visits and 2 tasks per month" | Makes every Dae's footprint measurable |
| 2026-05-27 | Success Metrics | Mosque-level data flow → "80% of active mosques have updated profile and 1 visit log per month" | Measurable without relying on leadership behaviour |
| 2026-05-27 | Success Metrics | IMS recognition → "Formal approval from IMS leadership by Month 12 of launch" | Hard deadline for organizational adoption |

---

## Changes log

*Significant changes made to PRD files after initial draft are recorded here.*

| Date | File changed | What changed | Requested by |
|------|-------------|-------------|-------------|
| 2026-05-27 | All files | Initial PRD draft written | AW Danish |
| 2026-05-27 | 01-Overview/overview.md | Removed goals 5 & 6 from Core Goals; sharpened all 4 vague success metrics | Session 1 review |
| 2026-05-27 | 02-Users-and-Roles/users-and-roles.md | Dae mosque creation requires Zone Head approval before going live | Prevents fake mosque inflation |
| 2026-05-27 | 02-Users-and-Roles/users-and-roles.md | "Online Session" added as a visit type — no GPS required, full XP awarded | Female Dae inclusion |
| 2026-05-27 | 02-Users-and-Roles/users-and-roles.md | Zone Head visit scheduling changed to "suggest only" — Dae must confirm | Dae owns their own schedule |
| 2026-05-27 | Login + Authentication | Phone number is primary login identifier; email is alternative | Rural Daes may not have professional email |
| 2026-05-27 | Login + Authentication | After password reset, user is auto-logged in and routed to dashboard | Better UX; contradition between two specs resolved |
| 2026-05-27 | Login + Authentication | First-time login forces mandatory password change before reaching dashboard | Standard security practice |

---

## Notes & open threads

*Anything that came up in discussion but doesn't fit elsewhere.*

- (Empty — add notes here during sessions)
