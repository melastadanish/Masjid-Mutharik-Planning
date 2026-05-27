# Feature: Feedback & Surveys

[← Back to PRD Index](../../README.md)

---

## Purpose

Create a structured feedback loop at every level — Dae self-assessment, Imam satisfaction, mosque needs, and anonymous misconduct reporting. This turns the app into a two-way channel and gives leadership ground-level insight they previously couldn't access. All feedback must be handled carefully to maintain trust.

---

## Post-visit Imam satisfaction rating

### When it appears
Automatically prompted after the Dae saves a visit log. Shows as a brief modal or inline section at the bottom of the log form.

### Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Imam response to visit | Dropdown | Yes | Very receptive / Receptive / Neutral / Reluctant / Not available |
| Relationship quality | Dropdown | Yes | Strong / Good / Neutral / Needs Work |
| Would Imam welcome another visit? | Yes / No / Unsure | Yes | |
| What went well | Textarea | No | Max 300 characters |
| What could be improved | Textarea | No | Max 300 characters |
| Overall visit rating | 1–5 stars | No | |

### Who sees this
- Zone Head sees aggregate Imam response trends per mosque (not per individual log).
- Admin sees aggregated zone-level data.
- The individual Dae's free-text notes are visible to the Zone Head in the visit log detail.

### XP
- Submitting the feedback form: +20 XP.
- Skipping is allowed (no penalty) — the prompt will not repeat for the same visit.

---

## Mosque needs survey

### Purpose
Structured form for the Dae to capture what the mosque needs — resources, support, events — so Zone Heads can prioritize.

### When submitted
- Available anytime from the Mosque Profile → Notes tab.
- Zone Head can also assign a "Needs Assessment" task to prompt the Dae to complete it.

### Fields

| Field | Type |
|-------|------|
| Date of assessment | Date (pre-filled) |
| Mosque attendance trend | Dropdown: Growing / Stable / Declining |
| Key needs (select all that apply) | Multi-select: Training resources / Event support / Financial assistance / Imam support / Youth programme / Women's programme / Infrastructure |
| Description of primary need | Textarea |
| Imam's specific requests | Textarea |
| Recommended next action | Dropdown: Schedule bayaan / Provide resources / Connect with Zone Head / No action needed |
| Priority level | High / Medium / Low |

### Who sees this
- Zone Head sees all mosque needs surveys in their zone, filterable by need type and priority.
- Admin sees national aggregate of needs.
- Exported in zone progress reports.

---

## Dae self-assessment

### Purpose
A monthly self-reflection form that helps Daes track their own growth and surfaces concerns to Zone Heads early.

### Frequency
- Once per calendar month per Dae.
- Zone Head can configure whether it is mandatory or optional in their zone.
- A reminder notification is sent on the 25th of each month if not yet completed.

### Fields

| Field | Type |
|-------|------|
| How would you rate your performance this month? | 1–5 stars |
| Number of visits you felt went well | Number |
| Number of visits you felt were difficult | Number |
| What support do you need from your Zone Head? | Textarea |
| Any concerns or challenges? | Textarea |
| What are you most proud of this month? | Textarea |

### Privacy
- Dae self-assessments are visible to the Zone Head (not other Daes).
- Daes are informed that their Zone Head can read their responses — this is not anonymous.

### XP
- Completing a self-assessment: +30 XP.

---

## Zone Head feedback on Daes

### Purpose
Zone Heads provide structured performance feedback on each Dae (monthly or per event).

### When submitted
- Monthly cadence (tied to the review session).
- Or triggered by a specific event (e.g., after a difficult situation with an Imam).

### Fields

| Field | Type |
|-------|------|
| Review period | Month/Year |
| Overall performance | 1–5 stars |
| Visit consistency | Excellent / Good / Needs improvement |
| Task completion | Excellent / Good / Needs improvement |
| Communication | Excellent / Good / Needs improvement |
| Positive observations | Textarea |
| Areas for development | Textarea |
| Recommended action | None / Additional support / Warning / Commendation |

### Privacy
- Feedback is visible to the Zone Head who submitted it, the Dae it concerns, and Admins.
- Daes are notified when feedback is submitted: "Your Zone Head has submitted your monthly review. View it in your profile."

---

## Anonymous reporting

### Purpose
Allow anyone (Dae, Zone Head, or even an Imam contacted outside the app) to flag concerns — misconduct, false data, safety issues — without revealing their identity. This is the safety valve that makes the whole trust system credible.

### Access
- Available from the main navigation menu under "Report a concern."
- No login required if the reporter is not a registered user (open web form linked from the IMS website — v2).
- For logged-in users: form is accessible but submission is fully anonymous.

### Fields

| Field | Type | Required |
|-------|------|----------|
| Type of concern | Dropdown | Yes |
| Description | Textarea | Yes |
| Zone (if known) | Zone picker | No |
| Mosque (if relevant) | Mosque search | No |
| Supporting evidence | File upload (photo/document) | No |
| Contact me back (optional) | Email | No |

### Concern types
- False visit data.
- Harassment or inappropriate behaviour.
- Misuse of resources.
- Safety concern.
- Data manipulation.
- Other.

### Handling
- Anonymous reports go to the Admin inbox only (not Zone Heads, who may be the subject).
- Admin receives a push notification and email: "A new anonymous report has been submitted."
- Admin can view the report, investigate, and mark it as: Under review / Resolved / Dismissed.
- If a contact email was provided (optional), Admin can respond to it without knowing the identity.
- All reports are logged in the audit trail as "Anonymous report received" (report content is not in the audit trail — it is in a separate, restricted inbox).

### Trust message shown to reporter
> "Your report is completely anonymous. Your name and account details are not attached to this submission. Reports go directly to IMS Admin."

---

## Out of scope for v1

- Imam feedback submission (no Imam login in v1).
- Programme attendee feedback.
- Sentiment analysis on text responses (v3).
- Public mosque rating (community-facing).

---

**Related:** [Visit Management](../../03-Screens/07-Visit-Management/visit-management.md) · [Data & Trust](../../05-Data-and-Trust/data-and-trust.md) · [Admin Control Panel](../11-Admin-Control-Panel/admin-control-panel.md) · [XP & Gamification](../02-XP-and-Gamification/xp-and-gamification.md)
