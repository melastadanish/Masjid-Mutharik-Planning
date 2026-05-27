# Open Questions & Design Decisions

[← Back to PRD Index](../README.md)

---

These are the unresolved questions that will shape the product. Each one has a current default position (what's assumed for v1) and the trade-offs of going the other way.

---

## Q1: Should Imams have their own login?

**Current position (v1):** No Imam login. The Dae manages all mosque data on the Imam's behalf.

**The case for Imam login:**
- Transforms the app from a top-down monitoring tool to a two-way community platform.
- Imams can log their own sessions, request Dae visits, and see their mosque's programme history.
- Dramatically increases the value of data — mosques become active participants, not passive subjects.
- Supports the long-term mission: community engagement, not just field tracking.

**The case against (for v1):**
- Adds complexity: onboarding, support, and data management for 500+ Imams simultaneously.
- Many Imams are older and may resist app-based engagement.
- The Dae is the trust bridge — bypassing them may feel threatening to the Dae-Imam relationship.
- IMS needs to prove the platform works before expanding the user base.

**Decision trigger:** This becomes urgent if Imams start asking about the app or if Daes find it awkward to enter data "for" the Imam. Consider a lightweight v2 option: Imam views (read-only) without write access.

---

## Q2: Who sees the leaderboard?

**Current position (v1):** Zone Head only by default. Zone Head can configure to "visible to all Daes" or "anonymous."

**The case for public leaderboard:**
- Competition motivates. Daes who can see where they rank tend to push harder.
- Transparency builds culture: everyone knows the standard.
- Common in successful field engagement programmes globally.

**The case against:**
- Can feel threatening or demoralizing for lower-ranked Daes (especially new ones).
- In conservative communities, a public ranking of female Daes alongside male Daes may be inappropriate.
- If a Dae knows they're being watched and compared, the surveillance feeling intensifies.
- Gaming risk: if the board is public, the incentive to game the GPS/log system increases.

**Decision trigger:** Test with a small pilot. Measure whether public leaderboard increases or decreases logging quality (not just quantity).

---

## Q3: What is the minimum visit log — how many fields are required?

**Current position (v1):** Required fields: mosque, date/time, purpose, outcome (min 20 characters). GPS or photo. Everything else optional.

**The case for fewer fields:**
- Friction is the enemy of adoption. Every extra required field is a reason not to open the app.
- In rural Pakistan with poor connectivity, a 10-field form becomes a real barrier.
- Better to have a complete visit log from every visit than a perfect log from half of visits.

**The case for more required fields:**
- Data quality suffers if fields are optional — most Daes will skip them.
- Imam response and attendance count are key metrics that drive the health score.
- Without structured data, the analytics are meaningless.

**Decision trigger:** Instrument the form and measure which optional fields are being filled by what percentage of users. Move the top-filled fields to required in v2.

---

## Q4: What happens when GPS fails in rural areas?

**Current position (v1):** GPS fail → photo fallback → if no photo, log as Unverified (lower XP, flagged to Zone Head).

**The outstanding concern:**
- In many parts of rural Pakistan, neither GPS accuracy nor reliable camera upload is guaranteed.
- A Dae who consistently gets flagged as "Unverified" through no fault of their own will feel punished and disengage.
- The fallback needs a third option: e.g., Imam confirmation (Imam replies to a WhatsApp message saying "yes, the Dae was here").

**Questions to resolve:**
- Should unverified visits in designated "rural / low-signal zones" automatically get a higher XP rate?
- Should Zone Heads be able to manually verify an unverified visit after reviewing it?
- Is the photo fallback realistic given the data cost of uploading a photo on a 2G connection?

**Decision trigger:** Pilot testing in rural zones. Before launch, survey Zone Heads about the realism of the GPS rules.

---

## Q5: Web first — when does mobile become priority?

**Current position:** Web-first for v1. Mobile app deferred.

**The tension:**
- The primary users (Daes) are field workers using mobile phones, often on 3G/4G.
- A web app on mobile works, but feels worse than a native app — especially for camera access, GPS, notifications, and offline mode.
- The budget ($1,500–$2,000) makes building a high-quality mobile app simultaneously impossible.

**Path to mobile:**
- v1: responsive web app (mobile-optimised browser experience).
- v2: Progressive Web App (PWA) — installable on home screen, offline support, push notifications without app store.
- v3: Native mobile app (React Native or Flutter) if PWA falls short.

**Decision trigger:** After v1 launch, measure: what percentage of users access the app on mobile? If > 70%, accelerate the PWA build.

---

## Q6: Can Daes create their own tasks?

**Current position (v1):** No. Tasks are created and assigned by Zone Heads only.

**The case for Dae self-assigned tasks:**
- Daes know their mosques best. They often identify a follow-up that no Zone Head has thought to assign.
- Blocking Daes from creating tasks is paternalistic and may reduce initiative.
- The follow-up task creation (from visit log) is a partial solution, but only covers visit-linked tasks.

**The case against:**
- If Daes can create tasks, XP gaming becomes much easier — create easy tasks, complete them, harvest XP.
- It complicates the Zone Head's view: now they see tasks they didn't assign and may not know about.
- Zone Head accountability is clearer when all tasks flow through them.

**Compromise for v2:** Daes can create tasks, but they are assigned zero XP until a Zone Head approves them.

---

## Q7: Does a Dae see other Daes' performance data?

**Current position (v1):** Daes see only their own data. Zone rank shown as "You are #X" (not a full ranked list unless Zone Head enables it).

**The case for peer visibility:**
- Seeing peers' performance motivates. Knowing you're behind activates healthy competition.
- Transparency builds trust in the system — if everyone can see the scores, it's harder to hide gaming.

**The case against:**
- Can destroy team cohesion. If Dae A sees Dae B is ranked lower, Dae A may lose respect for Dae B.
- Female Daes in particular may face scrutiny and judgment if their performance is visible to male peers.
- The "support tool, not surveillance tool" principle applies here too.

---

## Q8: Should offline mode be in v1?

**Current position (v1):** No. Offline mode is v2.

**The tension:**
- A significant portion of Dae activity happens in areas with unreliable internet.
- If a Dae visits a mosque and can't log the visit because they have no signal, they lose the XP and the data is lost.
- This is the single biggest adoption risk for the field workflow.

**Why it's deferred:**
- Offline sync is technically complex (conflict resolution, queue management, storage limits).
- The $1,500–$2,000 budget cannot absorb the extra engineering time.
- A Progressive Web App (v2) naturally includes offline capability — better to do it properly then than rush it now.

**Mitigation for v1:**
- The visit log form is designed to be quick (1–2 minutes to complete).
- Encourage Daes to log immediately after the visit while still at or near the mosque (where there may be WiFi).
- GPS coordinates and form state are cached in the browser in case the user navigates away — they can return and continue.

---

## Questions 2, 3, 6, and 7 — a meta-question

These four questions are really one question in different clothes:

> **How much visibility is healthy before the tool feels like surveillance?**

The safe default is less visibility, less data, less comparison — and expand carefully based on user feedback and cultural fit in each zone. A Zone Head who knows their community will know whether to enable the leaderboard or not.

## Questions 4 and 8 — a meta-question

These two questions are both about the same gap:

> **The app makes assumptions about technology access that may not match rural Pakistan's reality.**

Every feature that assumes reliable GPS, camera upload, or internet connectivity needs a documented fallback. Before each feature ships, the team should ask: "What does this look like on a 2G connection with an old Android phone?"

---

**Related:** [Roadmap](roadmap.md) · [Users & Roles](../02-Users-and-Roles/users-and-roles.md) · [Data & Trust](../05-Data-and-Trust/data-and-trust.md) · [Attendance & Check-in](../04-Features/06-Attendance-and-Check-in/attendance-and-check-in.md)
