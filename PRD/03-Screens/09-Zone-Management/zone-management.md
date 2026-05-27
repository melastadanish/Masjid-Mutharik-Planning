# Screen: Zone Management

[← Back to PRD Index](../../README.md)

---

## Purpose

The coordination cockpit for Zone Heads and Admins. Presents the full six-level geographic hierarchy as an interactive tree, and provides tools for managing every aspect of a zone — tasks, visits, sessions, announcements, metrics, and Dae assignments.

---

## Access

| Role | Can do |
|------|--------|
| Admin | View and manage all zones; restructure hierarchy |
| Zone Head | View and manage their assigned zone(s) only |
| Dae | No access to Zone Management |

---

## Layout

### Page structure
- Top bar: "Zone Management" title, **+ Add Zone** button (Admin only).
- Two-panel layout (desktop) or tabbed layout (mobile):
  - Left panel / Tab 1: **Zone Hierarchy Tree**.
  - Right panel / Tab 2: **Zone Detail** (shown when a zone is selected).

---

## Zone Hierarchy Tree

### Structure
Six nested geographic levels:

```
National (Pakistan)
  └── Province (Punjab, Sindh, KPK, Balochistan, ...)
        └── District (Lahore, Karachi, Peshawar, ...)
              └── Tehsil
                    └── Union Council
                          └── Town / Village / Mohalla
```

### Visual design
- Each level is an expandable / collapsible node.
- Node displays: zone name, health score badge (color-coded), active Daes count.
- Color coding:
  - 🟢 Green: Active (health ≥ 70%).
  - 🟡 Amber: At Risk (40–69%).
  - 🔴 Red: Inactive (< 40% or no activity in 30+ days).
- Level icons distinguish each tier visually (National flag, Province pin, District building, etc.).
- Clicking a node selects it and loads Zone Detail in the right panel.
- Expand/collapse via chevron icon or by clicking the node row.
- **Expand all** / **Collapse all** buttons at the top of the tree.

### Search
- Search bar above the tree.
- Filters tree in real time to show only matching zone names.
- Matching nodes are highlighted; parent nodes auto-expand to show matches.

---

## Zone Detail Panel

Shown when a zone node is selected. Contains five sub-tabs.

---

### Sub-tab 1: Summary

**Zone overview card:**
- Zone name, level, parent zone.
- Health score (large, color-coded ring).
- Last activity date.
- Zone Head name(s) assigned.

**Key stats (4 cards):**
- Active Daes this week.
- Visits completed this month.
- Tasks completed this week.
- Mosques registered.

**Trend chart:**
- 4-week bar chart: visits and tasks side by side.

---

### Sub-tab 2: Daes

**Purpose:** Manage Dae assignments within the selected zone.

**Layout:**
- List of all Daes in the zone, each showing:
  - Name, gender, XP rank, last active, status (Active / Inactive).
  - Mosque assignment count.
  - Quick actions: View Profile / Reassign / Deactivate.
- **+ Assign Dae** button: opens a picker to search and add an existing Dae to this zone.
- **Bulk assign mosques** button: select multiple mosques → assign to a Dae in one action.

**Filter/sort:** by name, gender, XP (ascending/descending), last active.

---

### Sub-tab 3: Mosques

**Purpose:** All mosques within the selected zone (includes child zones unless filtered).

**Layout:**
- Mosque list, each row showing:
  - Mosque name, town, Firqa.
  - Assigned Dae.
  - Health score badge.
  - Last visit date.
  - Status: Active / At Risk / Inactive.
- Tapping a mosque opens its Mosque Profile.
- **+ Add Mosque** button: opens mosque creation form pre-filled with zone.
- Filter: by health score, by Dae, by Firqa, by status.

---

### Sub-tab 4: Activity Feed

**Purpose:** A chronological feed of all events within the zone.

**Layout:**
- Filter bar: by Dae, by event type, by date range.
- Chronological list (newest first):
  - Visit logged.
  - Task completed / created.
  - Mosque added.
  - Overdue alerts.
  - XP milestones.
  - Announcements sent.
- Each event is tappable and links to the relevant record.

---

### Sub-tab 5: Announcements

**Purpose:** Manage communications within the zone.

**Layout:**
- Announcement list (newest first):
  - Title, date, audience (All Daes / selected names), priority badge.
  - Read count: "Seen by X of Y Daes."
  - Tapping expands the full announcement text.
- **+ New Announcement** button: opens announcement composer.

**Announcement composer fields:**

| Field | Type | Required |
|-------|------|----------|
| Title | Text | Yes |
| Body | Textarea | Yes |
| Audience | All Daes / Specific Daes (multi-select) | Yes |
| Priority | Normal / Urgent | Yes |

- Urgent: sends push notification immediately.
- Normal: appears in feed on next app open.

---

## Add / Edit Zone (Admin only)

Tapping **+ Add Zone** or the edit icon on a node opens a form.

### Fields

| Field | Type | Required |
|-------|------|----------|
| Zone name | Text | Yes |
| Level | Dropdown: Province / District / Tehsil / Union Council / Town | Yes |
| Parent zone | Zone picker (filtered to one level up) | Yes |
| Assign Zone Head | User picker (filtered to Zone Head role) | No |
| Notes | Textarea | No |

### Delete zone
- Admin only.
- Confirmation required: "Deleting this zone will unassign all Daes and mosques within it. This cannot be undone."
- Daes and mosques are not deleted — they become unassigned and appear in an "Unassigned" pool.

### Rename zone
- Admin only.
- Inline edit: click zone name in tree → edit field → save.
- Audit log records the rename.

---

## Performance charts (Sub-tab 1 detail)

Available by clicking **View full charts** in the Summary sub-tab.

### Charts available

| Chart | Type | Data |
|-------|------|------|
| Visit frequency | Bar (weekly, last 12 weeks) | Visits per week in zone |
| Task completion rate | Line (monthly, last 6 months) | % tasks done vs. assigned |
| Active Daes trend | Bar (monthly, last 6 months) | Count of active Daes |
| Mosque health distribution | Pie | % Active / At Risk / Inactive |
| Zone health over time | Line (monthly) | Composite score trend |

All charts can be exported as PNG or included in a PDF report.

---

## States

| State | Behaviour |
|-------|-----------|
| No zones | "No zones exist. Add the first zone to get started." (Admin only) |
| Zone with no Daes | Warning banner in Daes sub-tab: "No Daes assigned to this zone." |
| Zone with no mosques | Warning banner in Mosques sub-tab. |
| Loading | Skeleton tree and skeleton detail panel. |
| Network error | "Couldn't load zone data. Pull to refresh." |

---

## Out of scope for v1

- Zone merging tool (Admin).
- Boundary map drawing (custom zone shapes on a map).
- Zone vs. zone competition view (v2 gamification).
- Bulk zone import.

---

**Related:** [Zone Hierarchy](../../06-Zone-Hierarchy/zone-hierarchy.md) · [Zone Head Dashboard](../03-Zone-Head-Dashboard/zone-head-dashboard.md) · [Admin Dashboard](../04-Admin-Dashboard/admin-dashboard.md) · [Mosque Profile](../05-Mosque-Profile/mosque-profile.md)
