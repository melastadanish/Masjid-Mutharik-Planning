# Feature: Admin Control Panel

[← Back to PRD Index](../../README.md)

---

## Purpose

The administrative backbone of the platform. Gives Admins complete control over users, zones, data, and system health — without needing to touch a database or contact a developer.

---

## Access

Admin role only. No partial access for Zone Heads.

---

## User role management

### User list
- Searchable, filterable table of all users in the system.
- Filter by: role, zone, status (Active / Inactive), gender, join date range.
- Sort by: name, role, zone, last active, join date.
- Columns: Name, Role, Zone, Status, Last active, Actions.

### Create user
- Form fields: Full name, Email, Phone, Role, Assigned zone, Gender, Send invite email toggle.
- On save: system sends the user a set-password email with a 72-hour link.
- The user appears in the list immediately with status "Invited."

### Edit user
- Editable: Full name, Phone, Role, Assigned zone, Gender, Status.
- Email: editable by Admin only (requires re-verification email sent to new address).
- Role changes take effect on the user's next login.
- Changing a Dae's zone: their existing mosque assignments remain; Zone Head is notified.

### Deactivate / reactivate user
- Deactivate: account locked, all sessions invalidated within 60 seconds, user cannot log in.
- Reactivate: account restored, user can log in again.
- Deactivated users are NOT deleted — their data is preserved.
- Confirmation dialog required before deactivating.

### Reset password
- Admin can trigger a password reset email for any user.
- The user receives an email with a reset link (same as forgot-password flow).

### Bulk operations
- Select multiple users via checkboxes.
- Bulk actions: Deactivate / Reactivate / Assign zone / Send announcement.

---

## Audit logs

### What is logged

Every significant action in the system is logged with:
- Timestamp.
- Actor (user who performed the action).
- Action type.
- Affected record (with a link).
- Old value → New value (for edits).
- IP address.

### Logged action types (non-exhaustive)
- User login / logout.
- Failed login attempts.
- User created, edited, deactivated, reactivated.
- Password reset requested and completed.
- Role changed.
- Zone created, renamed, restructured.
- Mosque created, edited.
- Visit logged, edited.
- Task created, status changed, deleted.
- Announcement sent.
- Bulk import performed.
- Resource uploaded, deleted.
- Anonymous report submitted (content stored separately, only "received" is in the audit log).
- System error events.

### Audit log UI
- Filter by: user, action type, affected record type, date range.
- Table with columns: Timestamp, Actor, Action, Affected record, IP.
- Export as CSV.
- Logs are read-only — cannot be edited or deleted (even by Admin).
- Retention: 2 years minimum (configurable).

---

## National overview dashboard

See [Admin Dashboard screen spec](../../03-Screens/04-Admin-Dashboard/admin-dashboard.md) for full layout.

Summary of what Admin sees:
- Total mosques, active Daes, visits, tasks, zones.
- National health score.
- Zone health map (tree and geographic views).
- Province-level breakdown table.
- At-risk mosques list.
- Week-over-week trend charts.

---

## Bulk data import

### Supported entity types
- Users (Daes and Zone Heads).
- Mosques.
- Zone structure.

### Import flow
1. Admin selects entity type.
2. Downloads the template (CSV or Excel) for that type.
3. Fills in the template offline.
4. Uploads the completed file.
5. System validates all rows and displays a preview:
   - Valid rows shown in green.
   - Error rows shown in red with the specific error per row.
6. Admin can fix errors by uploading a corrected file, or proceed with only valid rows.
7. Admin confirms import.
8. System processes and commits valid rows.
9. Summary shown: "X records imported successfully. Y records skipped. Download error report."

### Validation rules

**Users**

| Field | Validation |
|-------|-----------|
| Email | Required, valid email format, not already in system |
| Role | Must be: admin / zone_head / dae |
| Zone | Must match an existing zone name |
| Gender | Must be: male / female |
| Phone | Valid Pakistan format (+92 or 0XXX) — warning if invalid, not blocking |

**Mosques**

| Field | Validation |
|-------|-----------|
| Mosque name | Required |
| District | Required, must match existing district zone |
| Firqa | Must be: barelvi / deobandi / ahle_hadith / shia / other |
| Imam phone | Valid Pakistan format — warning only |

**Zones**

| Field | Validation |
|-------|-----------|
| Zone name | Required |
| Level | Must be: province / district / tehsil / union_council / town |
| Parent zone | Must match an existing parent zone name at the correct level |

### Error report
- Downloadable CSV listing all skipped rows with error reason per row.

---

## System health monitoring

### Purpose
Give Admins visibility into platform health without needing server access.

### Metrics shown

| Metric | Detail |
|--------|--------|
| API response time | Average over last 24h (ms) |
| Error rate | % of requests returning 5xx in last 24h |
| Active sessions | Count of active user sessions right now |
| Storage used | Total file storage consumed vs. limit |
| Notification delivery rate | % of push notifications delivered successfully |
| Last backup | Timestamp of most recent database backup |
| Pending imports | Any import jobs queued or in progress |

### Alerts
- Email alert to Admin if: API error rate > 5%, storage > 80% of limit, backup has not run in 24h.

---

## Zone hierarchy management

### What Admin can do
- Add new zones at any level.
- Rename zones.
- Assign or change the Zone Head for a zone.
- Restructure: move a zone to a different parent (e.g., if administrative boundaries change).
- Delete empty zones (with confirmation).
- View the full hierarchy tree with health scores.

### What Admin cannot do in v1
- Merge two zones (planned for v2).
- Bulk zone import (planned for v2).

---

## Anonymous report inbox

### Access
Admin-only. Not visible to Zone Heads.

### Layout
- List of all submitted anonymous reports, newest first.
- Each row: type of concern, date, zone (if provided), status (New / Under review / Resolved / Dismissed).
- Tapping opens full report detail: description, evidence (if uploaded), optional contact email.
- Status actions: Mark as under review / Mark as resolved (with resolution notes) / Dismiss (with reason).
- Resolved and dismissed reports are archived but not deleted.

---

## Out of scope for v1

- Admin role differentiation (e.g., read-only Admin).
- API key management for third-party integrations.
- Custom data retention policy UI.
- Automated compliance report generation.

---

**Related:** [Admin Dashboard](../../03-Screens/04-Admin-Dashboard/admin-dashboard.md) · [Users & Roles](../../02-Users-and-Roles/users-and-roles.md) · [Data & Trust](../../05-Data-and-Trust/data-and-trust.md) · [Zone Hierarchy](../../06-Zone-Hierarchy/zone-hierarchy.md)
