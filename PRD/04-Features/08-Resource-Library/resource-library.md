# Feature: Resource Library

[← Back to PRD Index](../../README.md)

---

## Purpose

A central, searchable repository of materials that Daes need in the field — khutbah notes, training content, Islamic resources, and IMS publications. Makes the app a daily utility, not just a logging tool.

---

## Resource categories

| Category | Contents |
|----------|---------|
| Khutbah Notes | Weekly sermon notes, thematic khutbahs, seasonal content (Ramadan, Eid, etc.) |
| Training Materials | IMS Dae training guides, field manuals, onboarding modules |
| Dua & Quran Resources | Dua collections, Tafseer excerpts, Hadith references |
| Video Library | Bayaan recordings, training videos |
| IMS Publications | Official IMS literature, reports, newsletters |

---

## Access

| Role | Can view | Can upload |
|------|----------|-----------|
| Admin | All categories | All categories |
| Zone Head | All categories | Khutbah Notes, Zone-specific resources |
| Dae | All categories | Cannot upload |

---

## Library layout

### Page structure
- Top bar: "Resource Library" title, **+ Upload** button (Zone Head and Admin only), search bar.
- Category tabs across the top (or left sidebar on desktop):
  - Khutbah Notes
  - Training Materials
  - Dua & Quran
  - Videos
  - IMS Publications
- Content grid or list view within each category.

### Content card

Each resource card shows:
- Thumbnail (document icon, video thumbnail, or cover image).
- Title.
- Category badge.
- Uploaded by + date.
- File format and size badge (e.g., "PDF · 1.2 MB").
- Download count.
- **Download** button.
- **Bookmark** icon (save to personal collection).

---

## Search

- Global search bar at the top of the library.
- Searches across: title, description, tags.
- Results ranked by relevance.
- Filters: category, file type (PDF / Video / Word), language (English / Urdu).
- Search is instant (debounced, 300ms delay).

---

## Upload (Zone Head / Admin)

Tapping **+ Upload** opens the upload form.

### Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Title | Text | Yes | Max 150 characters |
| Category | Dropdown | Yes | |
| Description | Textarea | No | Max 500 characters |
| Tags | Tag input | No | For discoverability |
| Language | Dropdown: English / Urdu / Both | Yes | |
| File | File picker | Yes | Accepted formats below |
| Audience | All Daes / Zone only | Yes | Zone-only restricts visibility to the Zone Head's zone |
| Thumbnail | Image picker | No | Auto-generated for PDFs |

### Accepted file formats
- Documents: PDF, DOCX, PPTX.
- Images: JPG, PNG.
- Video: MP4 (max 500 MB).
- Audio: MP3 (max 100 MB).

### File size limits
- Documents: max 50 MB.
- Videos: max 500 MB.
- Audio: max 100 MB.
- Images: max 10 MB.

### On upload
- File stored in secure cloud storage.
- Resource appears in the library immediately after upload.
- Zone Heads can edit or delete their own uploads. Admins can edit or delete any resource.

---

## Bookmarks (personal collection)

- Any Dae or Zone Head can bookmark any resource.
- Bookmarks accessible from a **My Bookmarks** tab at the top of the Library screen.
- Bookmarks are private — not visible to Zone Heads or Admins.
- Remove bookmark by tapping the bookmark icon again.

---

## Recently viewed

- "Recently Viewed" section at the top of the Library (before category tabs).
- Shows up to 6 most recently opened or downloaded resources.
- Cleared after 30 days of inactivity.

---

## Featured resources (Admin pinned)

- Admin can pin up to 3 resources as "Featured" at the top of the library.
- Featured resources appear in a highlighted banner row above the category tabs.
- Use case: pin Ramadan content in Ramadan, pin new training material for all Daes.

---

## Notifications

- When Admin uploads a resource and marks it as "Notify all users," all users receive a push notification: "New resource available in the Library: [Title]."
- Notification links directly to the resource.
- Zone Head can notify their zone only.

---

## Out of scope for v1

- In-app video player (videos open in device default player).
- Quran recitation audio with verse highlighting.
- Collaborative note-taking on resources.
- Resource rating or comments.
- Offline download with sync (v2).

---

**Related:** [Programme Management](../07-Programme-Management/programme-management.md) · [Onboarding](../10-Onboarding/onboarding.md) · [Dae Profile](../../03-Screens/06-Dae-Profile/dae-profile.md)
