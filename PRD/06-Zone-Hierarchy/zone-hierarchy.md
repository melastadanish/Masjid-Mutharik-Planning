# Zone Hierarchy

[← Back to PRD Index](../README.md)

---

## Purpose

Define the six-level geographic structure that organizes all mosques, Daes, and Zone Heads across Pakistan. The hierarchy determines data visibility, task scope, announcement reach, and reporting rollup.

---

## The six levels

```
Level 1 — National (Pakistan)
  └── Level 2 — Province
        └── Level 3 — District
              └── Level 4 — Tehsil
                    └── Level 5 — Union Council
                          └── Level 6 — Town / Village / Mohalla
```

### Level definitions

| Level | Examples | Notes |
|-------|---------|-------|
| National | Pakistan | Single root node; Admin manages at this level |
| Province | Punjab, Sindh, KPK, Balochistan, Gilgit-Baltistan | 5–6 nodes; may correspond to IMS provincial coordinators |
| District | Lahore, Karachi, Peshawar, Multan, Hyderabad | ~120–150 districts across Pakistan |
| Tehsil | Sub-district administrative unit | Multiple per district |
| Union Council | Smallest official administrative unit in Pakistan | Multiple per Tehsil |
| Town / Village / Mohalla | Neighbourhood or settlement | Actual ground-level unit where mosques are located |

### Rules
- Every mosque must be assigned to a **Level 6** (Town/Village/Mohalla) zone.
- Every Dae must be assigned to a zone (can be any level, typically District or Tehsil).
- Every Zone Head manages one or more zones at any level.
- Zone data rolls up: metrics at the Tehsil level include all Union Councils and Towns beneath it.

---

## Zone assignment

### Mosques
- Assigned to exactly one Level 6 zone.
- Can be found by drilling down from National → Province → District → Tehsil → UC → Town.

### Daes
- Assigned to one zone (typically District or Tehsil level).
- A Dae can be reassigned to a different zone by Admin only.
- A Dae's mosque assignments are within their zone (and child zones).

### Zone Heads
- Assigned to one or more zones by Admin.
- If assigned to a District, they see all Tehsils, UCs, and Towns within it.
- If a Zone Head manages multiple zones, a zone switcher appears in their dashboard.

---

## Data visibility and rollup

### How visibility is scoped

A Zone Head assigned to District X sees:
- All Tehsils, Union Councils, and Towns within District X.
- All mosques in those zones.
- All Daes assigned to those zones.
- All visits, tasks, and sessions for those Daes and mosques.
- They do NOT see data from neighbouring districts.

An Admin sees everything (all levels, all zones, all data).

### Metric rollup
- Health scores roll up from mosque → Town → UC → Tehsil → District → Province → National.
- Each zone's health score is the weighted average of child zones' health scores.
- Visit and task counts roll up by summing all child zone activity.

---

## Zone hierarchy tree — interactive behaviour

### In the app (Zone Management screen)

- Displayed as a collapsible tree.
- Default state: top two levels (National + Provinces) expanded; all others collapsed.
- Expanding a node reveals its children.
- Each node shows:
  - Zone name.
  - Health score badge (green / amber / red).
  - Active Daes count.
  - Mosque count.
- Clicking a node selects it and loads the Zone Detail panel.

### Search within the tree
- Search bar above the tree.
- Typing filters the tree in real time.
- Matching nodes are highlighted; parent nodes auto-expand to show matches.
- Clearing search restores the default collapsed state.

### Expand/Collapse controls
- "Expand all" button: fully expands all six levels (may be slow with large datasets — confirm with a "This may take a moment" warning).
- "Collapse all" button: collapses back to National level.
- Individual expand/collapse via chevron icon per node.

---

## Adding and managing zones

### Admin only
- **Add zone:** form with name, level, parent zone, and optional Zone Head assignment.
- **Rename zone:** inline edit on the tree node.
- **Assign Zone Head:** from zone detail or user management.
- **Delete zone:** only allowed if the zone has no child zones, no mosques, and no assigned Daes. Confirmation required.

### Restructuring
- Admin can change a zone's parent (e.g., if administrative boundaries change).
- All child zones and their data move with the parent.
- Restructuring is logged in the audit trail.

---

## Color coding — health status

| Color | Meaning | Threshold |
|-------|---------|-----------|
| Green | Active | Health score ≥ 70% |
| Amber | At Risk | Health score 40–69% |
| Red | Inactive | Health score < 40% |
| Grey | No data | Zone exists but has no mosques or activity |

- Health score for a zone = weighted average of child zones' health scores.
- Leaf-level zones (Towns) inherit their health from their mosques.
- Zones with no mosques are shown in grey until mosques are added.

---

## Pakistan administrative divisions reference

### Provinces (Level 2)
1. Punjab
2. Sindh
3. Khyber Pakhtunkhwa (KPK)
4. Balochistan
5. Gilgit-Baltistan
6. Azad Jammu & Kashmir (AJK)

### Special territories
- Islamabad Capital Territory (ICT) — treated as a district-level zone under National.

### Note on zone setup
The initial zone structure must be seeded during the Admin setup phase before the first Daes are onboarded. Admin bulk-imports the zone tree using the CSV import tool, or builds it manually in the Zone Management screen.

---

## Out of scope for v1

- Automatic zone boundary detection (map-based drawing).
- Zone merging tool.
- Custom zone names beyond the six standard levels.
- Integration with Pakistan's official administrative database.

---

**Related:** [Zone Management Screen](../03-Screens/09-Zone-Management/zone-management.md) · [Admin Control Panel](../04-Features/11-Admin-Control-Panel/admin-control-panel.md) · [Users & Roles](../02-Users-and-Roles/users-and-roles.md) · [Analytics & Reporting](../04-Features/04-Analytics-and-Reporting/analytics-and-reporting.md)
