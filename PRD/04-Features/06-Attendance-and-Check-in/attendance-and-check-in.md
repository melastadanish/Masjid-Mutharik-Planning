# Feature: Attendance & Check-in

[← Back to PRD Index](../../README.md)

---

## Purpose

Provide lightweight, verifiable mechanisms for Daes to confirm physical presence at a mosque and for Zone Heads to track congregation attendance at key sessions. Every check-in mechanism must work reliably in areas with poor connectivity.

---

## GPS visit check-in

### How it works
1. When the Dae opens the **Log Visit** form, the system reads the device's GPS location automatically.
2. The system compares the Dae's current coordinates against the mosque's stored coordinates.
3. If the Dae is within **500 metres** of the mosque: check-in is marked **GPS Verified** automatically.
4. GPS coordinates and timestamp are recorded server-side with the visit log.

### Fallback — photo confirmation
- If GPS is unavailable (no signal, permission denied) or the Dae is outside 500m:
  - A warning is shown: "You appear to be outside the mosque's location. Please attach a photo of the mosque as confirmation."
  - Dae attaches a photo (JPG/PNG, max 10 MB).
  - Visit is saved as **Photo Verified** (slightly lower trust, but accepted).

### Fallback — unverified log
- If neither GPS nor photo is available:
  - Dae can still submit the visit log.
  - Visit is saved as **Unverified**.
  - Unverified logs earn reduced XP (+30 vs. +100).
  - The Zone Head receives a notification: "[Dae Name] logged an unverified visit to [Mosque Name]. Review recommended."
  - Unverified visits are surfaced in the Zone Head dashboard with a flag icon.

### Check-in radius
- Default: 500 metres.
- Admin can adjust the radius per zone (e.g., 200m for urban areas, 1km for rural areas where mosque coordinates may be approximate).

### GPS data handling
- GPS coordinates are stored only for the purpose of visit verification.
- Coordinates are not used for continuous tracking — the GPS is read once at log time.
- GPS data is accessible to Zone Heads and Admins only, not displayed to the Dae.

---

## QR code mosque check-in (v2)

> Not in scope for v1. Documented here for planning purposes.

In v2, each mosque will have a unique QR code (printable, mounted at the entrance). Daes scan the QR code to auto-fill the mosque field in the visit log and confirm physical presence without relying on GPS accuracy. QR scan timestamps are stored server-side.

---

## Salah attendance log

### Purpose
Allow Daes to record congregation attendance at daily prayers during a mosque visit.

### When used
- Optional during the visit log form if the visit overlaps with a prayer time.
- Or as a standalone entry from the mosque profile → Notes tab.

### Fields

| Field | Type | Required |
|-------|------|----------|
| Prayer | Dropdown: Fajr / Zuhr / Asr / Maghrib / Isha | Yes |
| Date | Date (pre-filled with visit date) | Yes |
| Approximate headcount | Number | Yes |
| Notes | Text | No |

- Data is stored per mosque and visible in the mosque profile's Notes tab and programme history.
- Not aggregated into the health score in v1 (planned for v2).

---

## Jummah headcount tracking

### Purpose
Record Friday congregation size — a key indicator of mosque engagement.

### When used
- Dedicated entry option for visits on Fridays.
- Shows "Jummah Headcount" as a prominent field in the visit log form when the visit is on a Friday.

### Fields

| Field | Type | Required |
|-------|------|----------|
| Jummah headcount | Number | Yes |
| Date | Date (auto-filled) | Yes |
| Notes | Text | No |

- Stored per mosque with visit log.
- Shown in mosque profile history.
- Zone Head can see aggregate Jummah headcounts in the mosque's analytics tab (v2).

---

## Session attendance (Zone Head managed)

### Purpose
Track which Daes attend Zone Head-organised sessions (bayaans, darses, training).

### How it works
1. Zone Head creates a session (from Zone Head Dashboard → Session Management).
2. Session invites are sent to selected Daes via push notification.
3. At the session, the Zone Head (or a designated Dae) marks attendance:
   - Manual: tick Daes off a list in the app.
   - QR code (v2): each Dae scans a session QR to mark themselves present.
4. Attendance is recorded per session per Dae.
5. Attending Daes earn +30 XP.

### Attendance record
- Shown in the session detail view: list of all invited Daes with attended / absent status.
- Accessible to Zone Head and Admin.
- Feeds into the Dae performance report (sessions attended this month).

---

## Check-in radius validation

### Rules
- Default 500m radius.
- If mosque coordinates are not set (no Google Pin stored), GPS check-in is skipped and the Dae is prompted to set the mosque location.
- If the mosque has approximate coordinates (manually typed, not map-pinned), a larger tolerance radius (1 km) is applied automatically.
- All radius comparisons use the Haversine formula (great-circle distance).

---

## Data privacy

- GPS data is used solely for visit verification — not for tracking Dae location between visits.
- GPS is only read at the moment the Log Visit form is opened, not continuously.
- GPS data is not shared with the Dae — they see only "Verified / Unverified" status.
- GPS data retention: stored with the visit log for as long as the visit log is retained.

---

**Related:** [Visit Management](../../03-Screens/07-Visit-Management/visit-management.md) · [Programme Management](../07-Programme-Management/programme-management.md) · [Data & Trust](../../05-Data-and-Trust/data-and-trust.md) · [XP & Gamification](../02-XP-and-Gamification/xp-and-gamification.md)
