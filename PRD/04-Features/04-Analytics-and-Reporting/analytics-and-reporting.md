# Feature: Analytics & Reporting

[← Back to PRD Index](../../README.md)

---

## Purpose

Turn raw field data into insights that reach every level — from a Dae understanding their own progress, to a Zone Head monitoring their team, to national leadership seeing the full picture of IMS mosque engagement across Pakistan.

---

## Reports by role

### Dae — personal metrics
Available on the Dae Profile → Performance tab.

| Metric | Period | How displayed |
|--------|--------|--------------|
| Visits completed vs. scheduled | This month | Count + percentage |
| Tasks completed vs. assigned | This month | Count + percentage |
| XP earned | This month / all time | Number + bar chart (monthly, 3 months) |
| Visits per week | Last 12 weeks | Bar chart |
| Tasks completed per week | Last 12 weeks | Bar chart |
| Streak (current and longest) | Rolling | Number |
| Zone rank | This month | Number (if leaderboard is visible) |

### Zone Head — zone metrics
Available on the Zone Head Dashboard and Zone Management → Summary sub-tab.

| Metric | Period | How displayed |
|--------|--------|--------------|
| Active Daes | This week | Count vs. total Daes |
| Visits completed | This month | Count + trend vs. last month |
| Tasks completed | This week | Count + completion rate % |
| Overdue visits | Current | Count + list |
| Overdue tasks | Current | Count + list |
| Mosque health distribution | Current | Pie chart (Active / At Risk / Inactive) |
| Visit frequency heatmap | Last 30 days | Heatmap — mosques on Y, dates on X |
| Dae performance comparison | This month | Bar chart per Dae (visits + tasks) |
| Zone health score | Current | Composite score + trend |
| Sessions held | This month | Count |

### Admin — national overview
Available on the Admin Dashboard.

| Metric | Period | How displayed |
|--------|--------|--------------|
| Total registered mosques | All time | Count |
| Active Daes | This week | Count |
| Total visits this month | This month | Count |
| Tasks completed | This week | Count |
| Zones active | This week | Count vs. total zones |
| National health score | Current | Composite percentage |
| Week-over-week comparison | Last 4 weeks | Bar chart (visits + tasks) |
| Province-level breakdown | Current | Table: province, health score, Daes, visits |
| Mosques at risk | Current | Count + list (no visit in 60+ days) |

---

## Mosque health score

The mosque health score is the platform's primary engagement metric. It is auto-calculated and not manually editable.

### Formula

| Factor | Weight | Source |
|--------|--------|--------|
| Visit frequency | 40% | Visits in last 30 days vs. expected frequency |
| Task completion | 30% | Tasks completed vs. tasks assigned (linked to this mosque) |
| Imam engagement | 20% | Imam relationship quality field + active note count |
| Programme activity | 10% | Sessions/bayaans logged in last 30 days |

**Score = (visit_score × 0.4) + (task_score × 0.3) + (imam_score × 0.2) + (programme_score × 0.1)**

Each sub-score is 0–100 before weighting.

### Score buckets

| Score | Label | Color |
|-------|-------|-------|
| 70–100 | Active | Green |
| 40–69 | At Risk | Amber |
| 0–39 | Inactive | Red |

### Risk flag override
A mosque with **no visit in 60+ days** is automatically flagged as "Risk — no recent visit" regardless of composite score. This flag is shown on the mosque card and in the Zone Head and Admin dashboards.

### Score refresh
- Recalculated every 24 hours (not real-time, to avoid constant flickering).
- Manual refresh available to Zone Heads from the Mosque Profile.

---

## Visit frequency heatmap

Available in Zone Head and Admin views.

### What it shows
- X-axis: dates (last 30 days).
- Y-axis: mosques in the zone.
- Cell colour: visit intensity — white (0 visits) → light blue (1 visit) → dark blue (2+ visits).

### Purpose
Immediately surfaces neglected mosques (rows that are mostly white) and identifies patterns (e.g., Fridays cluster).

---

## Dae performance report

Available to Zone Heads and Admins.

### Columns per Dae

| Column | Detail |
|--------|--------|
| Name | Dae name |
| Mosques assigned | Count |
| Visits (month) | Completed vs. scheduled |
| Tasks (month) | Completed vs. assigned |
| XP (month) | Points earned |
| Streak | Current streak days |
| Last active | Date of last logged action |
| Rank | Zone rank |

Sortable by any column. Exportable as Excel or PDF.

---

## Zone progress report

Available to Zone Heads and Admins.

### Covers
- Zone name, level, parent zone.
- Period: configurable (last week / last month / custom date range).
- Total visits, tasks, sessions, active Daes.
- Mosque health distribution.
- Top 3 most active Daes.
- 3 most at-risk mosques.
- Week-over-week or month-over-month trend.

---

## Export

### Available formats
- PDF: formatted report with charts, tables, IMS branding.
- Excel/CSV: raw data for further analysis.

### Who can export

| Report | Zone Head | Admin |
|--------|-----------|-------|
| Own zone data | ✅ | ✅ |
| Other zone data | ❌ | ✅ |
| National overview | ❌ | ✅ |
| Individual Dae report | Zone's Daes only | ✅ |

### Export flow
1. User navigates to the report they want.
2. Taps **Export** button.
3. Selects format (PDF / Excel).
4. Selects date range (optional).
5. File generated server-side and downloaded immediately.

---

## Out of scope for v1

- Custom report builder (drag-and-drop columns/metrics).
- Real-time streaming dashboards.
- Scheduled email reports (auto-sent weekly/monthly).
- Comparative analysis between zones for Zone Heads (Admin only).
- Sentiment analysis on feedback (v3).

---

**Related:** [Admin Dashboard](../../03-Screens/04-Admin-Dashboard/admin-dashboard.md) · [Zone Head Dashboard](../../03-Screens/03-Zone-Head-Dashboard/zone-head-dashboard.md) · [Mosque Profile](../../03-Screens/05-Mosque-Profile/mosque-profile.md) · [Dae Profile](../../03-Screens/06-Dae-Profile/dae-profile.md)
