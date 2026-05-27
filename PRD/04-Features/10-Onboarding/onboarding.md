# Feature: Onboarding

[← Back to PRD Index](../../README.md)

---

## Purpose

Get new Daes and Zone Heads to their first meaningful action as quickly as possible. Onboarding must feel welcoming, not bureaucratic. A Dae who completes their first visit log in their first session is far more likely to become a consistent user than one who spends 30 minutes reading instructions.

---

## New Dae onboarding

### Trigger
Shown on first login for any account that has never completed the welcome checklist.

### Flow overview
1. Welcome screen.
2. Profile completion.
3. Guided tour (optional, skippable).
4. Welcome checklist (7 actions).

---

### Step 1: Welcome screen

- Full-screen welcome card with IMS branding.
- Headline: "Welcome to Masjid Mutharik, [First Name]."
- Subtext: "This app is your daily companion for mosque outreach. Let's get you set up in a few steps."
- **Get started** button (primary).
- **Skip setup** link (secondary) — skips to dashboard with checklist accessible from a banner.

---

### Step 2: Profile completion

- Shown inline as a short form (not a separate page).
- Pre-filled with any data Admin entered when creating the account.
- Editable fields:
  - Profile photo (encouraged, not required).
  - Phone number.
  - WhatsApp number.
  - City/Town.
  - Gender (required if not set).
- **Save and continue** button.
- Progress indicator: "Step 1 of 3."

---

### Step 3: Guided tour (optional)

- Shown after profile completion.
- Headline: "A quick look around" (3-screen carousel):
  - Screen 1: Dashboard — "Your daily hub. See your tasks, upcoming visits, and XP progress here."
  - Screen 2: Visit log — "After every mosque visit, log what happened here. It takes 2 minutes."
  - Screen 3: Tasks — "Your Zone Head assigns tasks here. Keep them moving to earn XP."
- Skip link on each screen.
- **Done** on last screen → proceeds to welcome checklist.

---

### Step 4: Welcome checklist (7 actions)

Shown as a persistent banner on the Dae Dashboard until all 7 actions are completed.

| # | Action | XP reward |
|---|--------|----------|
| 1 | Complete your profile (photo + phone) | +30 XP |
| 2 | View your assigned mosques | +10 XP |
| 3 | Schedule your first visit | +20 XP |
| 4 | Log your first visit | +100 XP (standard visit XP) |
| 5 | Complete your first task | +50 XP (standard task XP) |
| 6 | Read an announcement from your Zone Head | +10 XP |
| 7 | Explore the Resource Library | +10 XP |

- Each action is checked off automatically when completed (no manual tick required).
- Progress shown as a progress bar: "5 of 7 complete."
- On completing all 7: celebration animation + "Welcome checklist complete! You've earned your first badge: **Pioneer Start**." (+50 XP one-time bonus).
- Checklist collapses into the dashboard after completion; accessible from profile if the user wants to revisit.

---

## New Zone Head onboarding

### Flow
Similar structure to Dae onboarding, but with a different checklist.

### Zone Head welcome checklist (6 actions)

| # | Action | Notes |
|---|--------|-------|
| 1 | Complete your profile | |
| 2 | View your zone in Zone Management | |
| 3 | Assign your first task to a Dae | |
| 4 | Schedule your first visit for a Dae | |
| 5 | Send your first announcement | |
| 6 | Review the zone health score | |

No XP for Zone Heads in v1 (gamification is Dae-only in v1; Zone Head incentives TBD).

---

## Role-based tutorials

### Dae tutorials
- Accessible from Profile → Help & Tutorials at any time.
- Short (under 2 minutes each):
  - "How to log a visit."
  - "How to complete a task."
  - "How XP and badges work."
  - "How to use the Resource Library."
- Format: illustrated card carousel or short GIF walkthrough.

### Zone Head tutorials
- "How to assign tasks."
- "How to schedule visits for your Daes."
- "How to read zone performance charts."
- "How to send an announcement."

---

## Notification permission prompt

- Shown once, on first login, after the welcome screen.
- Headline: "Stay on top of your visits and tasks."
- Body: "Allow notifications to get reminders for upcoming visits, new tasks, and announcements from your Zone Head."
- Two buttons: **Allow notifications** (primary) | **Not now** (secondary).
- If denied: Daes can re-enable from device settings. A reminder is shown on the dashboard once after 7 days if notifications are still off.

---

## Imam invite flow (Zone Head)

### Purpose
Zone Heads can invite Imams to create a profile for their mosque — a lightweight step toward a future Imam login (v2).

### v1 scope (lightweight)
- Zone Head fills in the Imam's details (name, phone, email) on the Mosque Profile.
- An optional "Send introduction message" button generates a WhatsApp-formatted message (pre-written, in Urdu):
  > "Assalamu Alaikum, I am [Zone Head Name] from IMS. We are building a mosque engagement platform and have registered [Mosque Name] in the system. Your mosque's Dae, [Dae Name], will be in touch for regular visits. JazakAllah Khair."
- Tapping opens the Dae's WhatsApp app with the message pre-filled and the Imam's WhatsApp number pre-filled.
- No app account is created for the Imam in v1.

---

## Digital mosque ID card (Zone Head / Dae)

### Purpose
A shareable summary card for a mosque — useful for introductions and community awareness.

### Content
- Mosque name.
- IMS branding.
- Assigned Dae name and photo.
- Zone Head name.
- QR code linking to the mosque's profile (app login required to view full profile).

### Generation
- Available from Mosque Profile → Share button.
- Generated as a PNG image.
- **Share via WhatsApp** button (opens WhatsApp with the image attached).
- **Download** button (saves to device).

---

## Out of scope for v1

- Video tutorial library (plain card/GIF tutorials only).
- In-app chatbot guide.
- A/B testing of onboarding flows.
- External Imam onboarding page (no login, web form — v2).

---

**Related:** [Dae Dashboard](../../03-Screens/02-Dae-Dashboard/dae-dashboard.md) · [Dae Profile](../../03-Screens/06-Dae-Profile/dae-profile.md) · [XP & Gamification](../02-XP-and-Gamification/xp-and-gamification.md) · [Users & Roles](../../02-Users-and-Roles/users-and-roles.md)
