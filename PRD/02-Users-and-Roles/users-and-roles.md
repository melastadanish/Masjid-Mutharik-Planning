# Users & Roles

[← Back to PRD Index](../README.md)

---

## The four user types

| Role | Description | Primary access |
|------|-------------|----------------|
| **Admin** | Full system access; manages everything | All screens + system settings |
| **Zone Head** | Manages a geographic zone and its Daes | Zone dashboard, task assignment, visit scheduling, announcements |
| **Dae** | Ground worker — visits mosques, logs outcomes, earns XP | Personal dashboard, mosque profiles, visit and task logs |
| **Imam** | Mosque point of contact | Passive in v1 — Dae manages data on their behalf |

On login, the system detects the user's role and routes them to the correct dashboard automatically.

---

## Role: Admin

### Who they are
The system administrator with full access to all data, settings, and user management across the entire platform.

### Responsibilities
- Create, edit, deactivate user accounts across all roles.
- Manage the zone hierarchy (add, rename, merge zones).
- View the national overview dashboard.
- Access all audit logs.
- Import bulk data via CSV/Excel.
- Monitor system health.
- Override or escalate any task, visit, or flag.

### Permissions
- Read and write all data across all zones.
- Assign and change roles for any user.
- Access all reports and exports.
- Configure system-wide settings.

### What they see on login
Admin Dashboard → national overview with aggregated metrics, zone health summary, and user management panel.

---

## Role: Zone Head

### Who they are
A regional coordinator who manages one or more geographic zones and the Daes operating within them. They are the link between field workers and national leadership.

### Responsibilities
- Assign tasks to Daes within their zone.
- Schedule mosque visits and monitor completion.
- View zone performance metrics (tasks completed, visits logged, active Daes).
- Manage sessions (bayaans, darses, progress reviews).
- Broadcast announcements to all Daes in their zone.
- Escalate issues to Admin.

### Permissions
- Read and write data for their own zone only.
- Assign and monitor Daes in their zone.
- Create and send zone-wide announcements.
- View aggregated zone reports.
- Cannot access other zones' data without Admin override.

### What they see on login
Zone Head Dashboard → zone metrics overview, active task assignments, upcoming visits, and announcements panel.

---

## Role: Dae

### Who they are
The ground-level field worker. Daes physically visit mosques, build relationships with Imams, log outcomes, and complete assigned tasks. They are the core operational user of the app.

### Responsibilities
- Visit assigned mosques on schedule.
- Log visit outcomes — what happened, who was present, and what follow-ups are needed.
- Complete daily tasks assigned by their Zone Head.
- Build and maintain relationships with Imams.
- Earn XP and maintain a scoreboard ranking.
- Participate in training sessions and programmes.

### Permissions
- Read and write their own visits, task logs, and profile.
- View profiles of mosques assigned to them.
- Cannot view other Daes' private data or performance details (configurable — see open questions).
- Cannot assign tasks to others.
- Cannot create zone-wide announcements.

### What they see on login
Dae Dashboard → today's tasks, upcoming visits, XP progress, and announcements from their Zone Head.

### Female Daes — special design considerations
Female participation is a deliberate, designed-for part of the platform, not an afterthought.

- **Target:** 30–40% female participation across all zones.
- **Visit constraints:** Online-only sessions or same-gender settings accepted in lieu of in-person mosque visits. These are logged using the "Online Session" visit type — no GPS check-in required, full XP awarded.
- **Separate programme types:** Female-specific task templates and session types must be available.
- **Modesty in design:** Profile fields and visit forms accommodate different engagement contexts.
- **Leaderboard sensitivity:** Female Daes may require a configurable option to appear separately or anonymously on zone-wide boards.

---

## Role: Imam (v1 — passive)

### Who they are
The Imam is the primary point of contact at each mosque. In v1, they do not have a login — the Dae manages all data on their behalf.

### Current state (v1)
- No login credentials.
- The Dae records the Imam's name, phone, and relationship notes on the mosque profile.
- All visit logs, session records, and feedback are entered by the Dae.
- The Imam receives no direct notifications or access to the app.

### Future state (v2+ — open question)
> Should Imams get their own login?

Giving Imams a login would transform the app from a top-down monitoring tool into a two-way community platform — letting Imams log their own sessions, request Dae visits, and engage directly. The trade-off is added complexity and a larger, harder-to-manage user base.

This is one of the project's most consequential open design decisions. See [Limitations & Open Questions](../07-Roadmap-and-Phases/open-questions.md).

---

## Permissions matrix

| Action | Admin | Zone Head | Dae | Imam (v1) |
|--------|-------|-----------|-----|-----------|
| View own profile | ✅ | ✅ | ✅ | — |
| Edit own profile | ✅ | ✅ | ✅ | — |
| View other users' profiles | ✅ | Zone only | ❌ | — |
| Create/deactivate users | ✅ | ❌ | ❌ | — |
| View mosque profiles | ✅ | Zone only | Assigned only | — |
| Create mosque profile | ✅ | ✅ | ✅ pending approval | — |
| Edit mosque profile | ✅ | Zone only | Assigned only | — |
| Schedule visits | ✅ | Suggest only (Dae confirms) | ✅ | — |
| Log visit outcomes | ✅ | ✅ | ✅ | — |
| Create tasks | ✅ | ✅ | ❌ | — |
| Assign tasks to Daes | ✅ | Zone only | ❌ | — |
| View task board | ✅ | Zone only | Own only | — |
| Send announcements | ✅ | Zone only | ❌ | — |
| View leaderboard | ✅ | ✅ | Configurable | — |
| Export reports | ✅ | Zone only | ❌ | — |
| Access audit logs | ✅ | ❌ | ❌ | — |
| Manage zone hierarchy | ✅ | ❌ | ❌ | — |
| Bulk data import | ✅ | ❌ | ❌ | — |

---

**Related:** [Zone Hierarchy](../06-Zone-Hierarchy/zone-hierarchy.md) · [Authentication](../04-Features/01-Authentication/authentication.md) · [Open Questions](../07-Roadmap-and-Phases/open-questions.md)
