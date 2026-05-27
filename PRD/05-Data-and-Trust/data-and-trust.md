# Data & Trust

[← Back to PRD Index](../README.md)

---

## The central tension

Every trust and integrity feature in this platform prevents gaming the system — but risks making the app feel like surveillance. The design resolves this tension through four principles:

1. **Measurement as reward:** integrity data (GPS check-in, task completion) feeds a reward system (XP, badges), not a punishment system.
2. **Worker protection:** anonymous reporting and role-based data isolation protect Daes from misuse of data.
3. **Rural reality:** GPS fallbacks acknowledge that perfect location data is impossible in rural Pakistan.
4. **Data ownership:** each person's data is their own. Daes cannot see each other's private records; Zone Heads cannot see outside their zone.

---

## Data integrity mechanisms

### GPS verification
- Dae must be within 500m of the mosque to earn full GPS-verified check-in.
- If GPS fails or is out of range: photo fallback accepted (mosque photo with timestamp).
- If neither: visit logged as Unverified, flagged to Zone Head, reduced XP awarded.
- GPS coordinates stored with visit log — read once at log time, not continuously tracked.
- Radius is configurable per zone (Admin): 200m urban, 500m default, 1km rural.

See [Attendance & Check-in](../04-Features/06-Attendance-and-Check-in/attendance-and-check-in.md) for full rules.

### Anonymous reporting
- Any logged-in user can submit an anonymous report (misconduct, false data, safety issue).
- Reports go to Admin inbox only.
- Submission is server-side anonymized — no user ID attached to the stored report.
- Reporters are informed clearly that their identity is not stored.
- Admins cannot identify the reporter even if they want to.

See [Feedback & Surveys](../04-Features/09-Feedback-and-Surveys/feedback-and-surveys.md) for form details.

### Audit logs
- Every create, update, delete, and status-change event is logged with: timestamp, actor, action, affected record, old value, new value, IP address.
- Audit logs are read-only and cannot be edited or deleted by anyone, including Admins.
- Retention minimum: 2 years.
- Admin can filter and export audit logs.
- Zone Heads do not have access to audit logs.

See [Admin Control Panel](../04-Features/11-Admin-Control-Panel/admin-control-panel.md) for audit log UI.

### Role permissions
- Daes cannot read or write other Daes' private records.
- Zone Heads can only access data within their assigned zone.
- Data isolation is enforced server-side — not just hidden in the UI.
- Any attempt to access data outside one's permission scope returns a 403 Forbidden.

See [Users & Roles](../02-Users-and-Roles/users-and-roles.md) for the full permissions matrix.

### Edit windows
- Visit logs: editable by the author within 24 hours. After 24 hours, Admin-only edits.
- Notes on mosque profiles: editable by the author within 24 hours.
- All edits are recorded in the audit log (before/after values stored).
- Task status: Daes can move tasks to Done. Only Zone Heads and Admins can move a task from Done back to Pending (prevents retroactive gaming).

---

## Data model — core entities

### User
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| full_name | Text | |
| email | Text | Unique, used for login |
| phone | Text | |
| whatsapp | Text | Optional |
| gender | Enum | male / female |
| role | Enum | admin / zone_head / dae |
| zone_id | FK → Zone | Assigned zone |
| xp_total | Integer | Cumulative XP |
| status | Enum | active / inactive / invited |
| created_at | Timestamp | |
| last_active_at | Timestamp | Updated on login |

### Zone
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| name | Text | |
| level | Enum | national / province / district / tehsil / union_council / town |
| parent_id | FK → Zone | Null for National |
| zone_head_id | FK → User | Optional |
| health_score | Float | Calculated, cached |
| health_score_updated_at | Timestamp | |

### Mosque
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| name | Text | |
| address | Text | |
| lat | Float | Optional (GPS coordinates) |
| lng | Float | Optional |
| zone_id | FK → Zone | Lowest-level zone (town/village) |
| firqa | Enum | barelvi / deobandi / ahle_hadith / shia / other |
| imam_name | Text | |
| imam_phone | Text | |
| imam_whatsapp | Text | Optional |
| assigned_dae_id | FK → User | |
| health_score | Float | Calculated |
| capacity | Integer | Optional |
| status | Enum | active / inactive / flagged |
| created_at | Timestamp | |

### Visit
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| mosque_id | FK → Mosque | |
| dae_id | FK → User | |
| scheduled_at | Timestamp | Null if spontaneous |
| arrived_at | Timestamp | Logged by Dae |
| departed_at | Timestamp | Logged by Dae |
| purpose | Enum | routine / bayaan / dars / programme / first_visit / follow_up |
| outcome | Text | Required on log |
| imam_response | Enum | very_receptive / receptive / neutral / reluctant / not_available |
| gps_status | Enum | verified / photo_verified / unverified |
| gps_lat | Float | Stored at log time |
| gps_lng | Float | Stored at log time |
| is_scheduled | Boolean | False if spontaneous |
| status | Enum | scheduled / completed / missed / cancelled |
| xp_awarded | Integer | XP given for this visit |
| created_at | Timestamp | |

### Task
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| title | Text | |
| description | Text | |
| mosque_id | FK → Mosque | Optional |
| assigned_to | FK → User | Dae |
| created_by | FK → User | Zone Head or Admin |
| zone_id | FK → Zone | |
| priority | Enum | high / medium / low |
| status | Enum | pending / in_progress / done |
| due_at | Timestamp | |
| xp_awarded | Integer | Set on Done |
| created_at | Timestamp | |

### XP Event
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| user_id | FK → User | |
| action_type | Text | e.g. visit_verified, task_completed_high |
| xp_amount | Integer | |
| reference_id | UUID | ID of the related visit, task, etc. |
| created_at | Timestamp | |

### Announcement
| Field | Type | Notes |
|-------|------|-------|
| id | UUID | |
| title | Text | |
| body | Text | |
| created_by | FK → User | Zone Head or Admin |
| zone_id | FK → Zone | |
| priority | Enum | normal / urgent |
| audience_type | Enum | all / specific |
| audience_ids | Array of UUIDs | Null if all |
| scheduled_at | Timestamp | Null = send now |
| created_at | Timestamp | |

---

## Data privacy

| Principle | Implementation |
|-----------|---------------|
| Minimum data collection | Only collect fields that serve a product purpose |
| GPS data | Stored per visit log only; not used for continuous tracking |
| Sensitive fields | Imam phone, Dae phone, WhatsApp — role-restricted |
| Passwords | Never stored plain-text; bcrypt hashed |
| Anonymous reports | No user ID attached server-side |
| Data retention | Audit logs: 2 years. Visit/task/user data: indefinite (operational) |

---

## Security requirements

| Requirement | Standard |
|------------|---------|
| Transport | TLS 1.2+ on all connections |
| Passwords | bcrypt, cost factor ≥ 12 |
| Authentication | HTTP-only Secure session cookies |
| Rate limiting | Login: 5 attempts / 10 min; API: 100 req / min per user |
| Role enforcement | Server-side on every request |
| CSRF | Token on all state-changing forms |
| File uploads | Scanned for malware before storage; served from CDN, not app server |
| Injection prevention | Parameterized queries only (no raw SQL string concatenation) |
| XSS prevention | Output encoding on all user-submitted content rendered in UI |

---

**Related:** [Authentication](../04-Features/01-Authentication/authentication.md) · [Attendance & Check-in](../04-Features/06-Attendance-and-Check-in/attendance-and-check-in.md) · [Feedback & Surveys](../04-Features/09-Feedback-and-Surveys/feedback-and-surveys.md) · [Admin Control Panel](../04-Features/11-Admin-Control-Panel/admin-control-panel.md)
