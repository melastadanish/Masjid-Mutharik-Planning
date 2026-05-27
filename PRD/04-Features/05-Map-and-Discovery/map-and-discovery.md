# Feature: Map & Discovery

[← Back to PRD Index](../../README.md)

---

## Purpose

Give Daes and Zone Heads a spatial view of mosque engagement — surfacing neglected mosques, showing health at a glance, and helping Daes plan their field routes. Secondary purpose: let anyone flag unregistered mosques they encounter.

---

## Interactive mosque locator map

### Access
- Available from the Zone Management screen (map toggle) and the Mosque list view.
- Daes see only their assigned mosques and nearby unregistered flags.
- Zone Heads see all mosques in their zone.
- Admins see all mosques across all zones.

### Map pins — color coding

| Color | Meaning |
|-------|---------|
| Green | Active mosque (health score ≥ 70%) |
| Amber | At Risk mosque (health score 40–69%) |
| Red | Inactive mosque (health score < 40%) |
| Grey | Unregistered mosque (flagged, not yet profiled) |
| Blue | Mosque with a visit scheduled today |

### Pin interactions
- Tapping a pin opens a small summary card:
  - Mosque name.
  - Health score badge.
  - Last visit date.
  - Assigned Dae name.
  - **View Profile** button → navigates to Mosque Profile.
  - **Schedule Visit** button → opens visit scheduling form pre-filled with this mosque.

### Map controls
- Zoom in/out.
- Current location button (centers map on device location).
- Layer toggle: show/hide health color overlays, show/hide zone boundaries.
- Search bar: search mosques by name or area — flies to pin on match.
- Filter panel: filter pins by health status, by Firqa, by assigned Dae.

### Clustering
- At low zoom levels, nearby pins are clustered into a numbered circle.
- Tapping a cluster zooms in to reveal individual pins.

---

## Nearby events feed

### Purpose
Surface upcoming programmes, sessions, and bayaans happening near the Dae's current location.

### How it works
- Shown as a side panel on the map (toggleable) or as a list view tab.
- Pulls all sessions scheduled in mosques within a configurable radius (default 10 km).
- Sorted by date (soonest first).
- Each event card shows: mosque name, session type, date/time, distance.
- Tapping a card navigates to the mosque's programme log.

---

## Flag unregistered mosque

### Purpose
Allows Daes and anyone in the field to flag a mosque they discovered that is not yet in the system — enabling Zone Heads to prioritise outreach to new mosques.

### Flow
1. User taps **+ Flag Mosque** (floating button on map, or from Mosque list).
2. Form opens:

| Field | Type | Required |
|-------|------|----------|
| Mosque name (if known) | Text | No |
| Location | Map pin drop or "Use my location" | Yes |
| Notes | Textarea (observations, estimated size, Imam name if known) | No |
| Photo | Camera / file picker | No |

3. On submit, a grey pin appears on the map at the flagged location.
4. The Zone Head for that area receives a notification: "A new mosque has been flagged in [location]. Review and add to the system."
5. Zone Head can either: convert the flag to a full mosque profile (pre-filled from flag data), or dismiss the flag (with a reason).

### Flag states
- Pending: newly submitted, not yet reviewed.
- Converted: Zone Head created a full mosque profile from this flag.
- Dismissed: Zone Head dismissed with reason.

---

## Color-coded zone map (Admin view)

### Purpose
National-level geographic overview of zone health, used by Admins and leadership.

### How it works
- Pakistan base map with zone boundary overlays.
- Each zone is colored by health score (same green/amber/red scale).
- Hovering/tapping a zone shows the zone name, health score, active Daes, and last activity.
- Clicking navigates to that zone's Zone Management detail.
- Toggle between Province, District, and Tehsil level overlays.

---

## Out of scope for v1

- Turn-by-turn route planner to a mosque.
- Offline map caching.
- Navigation integration (Google Maps / Apple Maps handoff).
- Heat map of Dae travel patterns.
- Congregation density estimation.

---

**Related:** [Mosque Profile](../../03-Screens/05-Mosque-Profile/mosque-profile.md) · [Zone Management](../../03-Screens/09-Zone-Management/zone-management.md) · [Visit Management](../../03-Screens/07-Visit-Management/visit-management.md) · [Analytics & Reporting](../04-Analytics-and-Reporting/analytics-and-reporting.md)
