# Feature: Authentication

[← Back to PRD Index](../../README.md)

---

## Purpose

Secure, role-aware authentication that gets the right user to the right place without friction — while protecting the platform from unauthorized access.

---

## Login

### Credentials
- **Phone number** (primary) **or email** (alternative) + password.
- Phone number is the primary identifier — more practical for rural Pakistan field workers who may not have professional email addresses.
- Passwords stored as bcrypt hashes (minimum cost factor 12). Never stored plain-text.
- Login is case-insensitive for email; phone numbers are normalized (strip spaces, leading zeros, country code handling).

### Role detection
- On successful authentication, the system reads the user's role from their profile.
- Redirects immediately to the role-specific dashboard: Admin → Admin Dashboard; Zone Head → Zone Head Dashboard; Dae → Dae Dashboard.

### Session management

| Setting | Value |
|---------|-------|
| Default session duration | 24 hours |
| "Remember me" session | 30 days |
| Session token type | Secure HTTP-only cookie + refresh token |
| Token storage | Server-side session store (not localStorage) |
| Concurrent sessions | Allowed (desktop + mobile) |

### Brute-force protection
- Max 5 failed login attempts per account per 10-minute window.
- On 5th failure: account locked for 10 minutes. Countdown shown on the login screen.
- After lockout expires, attempt counter resets.
- All failed attempts logged to the audit trail (username attempted, IP, timestamp).

### CSRF protection
- Login form includes a CSRF token (per-session, rotated on each request).
- All state-changing endpoints require the CSRF token.

---

## Logout

- Logout link accessible from the user avatar menu (top right on all screens).
- On logout:
  - Server-side session invalidated immediately.
  - Refresh token revoked.
  - Local cookies cleared.
  - User redirected to Login screen.
- "Remember me" sessions are fully cleared on explicit logout.

---

## Password reset

### Flow
1. User taps "Forgot password?" on the Login screen.
2. Enters registered email address.
3. System sends a reset link email (if the email exists — intentionally ambiguous response to prevent email enumeration).
4. Reset link is valid for **1 hour**. Single use.
5. Link opens a reset-password page: new password + confirm password.
6. On success: session created automatically, user redirected to their dashboard. No need to log in again.

### Reset email content
- Subject: "Reset your Masjid Mutharik password."
- Body: Dae/Zone Head name, reset link, expiry notice, "if you didn't request this, ignore this email."
- Link uses a signed token (HMAC) — not guessable.

### Password requirements
- Minimum 8 characters.
- No maximum (up to 128 characters).
- Must not be the same as the current password.
- Common password list check (top 10,000 common passwords rejected).

---

## First-time login

- Admin creates user accounts with a temporary password.
- On first login, the user is intercepted before reaching their dashboard and shown a mandatory "Set your password" screen.
- The user cannot skip or dismiss this screen.
- On success, the session continues and the user is routed to their dashboard.
- First-time login flag is stored on the user record and cleared once password is set.

---

## Password change (logged-in)

- Accessible from the user's profile page → "Change Password."
- Requires: current password, new password, confirm new password.
- On success: all other sessions are invalidated (only current session survives).

---

## Account deactivation

- Only Admins can deactivate accounts.
- Deactivated accounts cannot log in.
- All active sessions for a deactivated account are invalidated within 60 seconds.
- Deactivated users are not deleted — their data (visits, task logs) is preserved for historical accuracy.
- Deactivated accounts can be reactivated by Admin.

---

## Security requirements summary

| Requirement | Implementation |
|------------|---------------|
| HTTPS enforced | All traffic over TLS 1.2+ |
| Password hashing | bcrypt, cost factor ≥ 12 |
| Rate limiting | 5 attempts / 10 min per account |
| CSRF protection | Per-session tokens on all forms |
| Session storage | HTTP-only, Secure cookies |
| Audit logging | All login, logout, failure, reset events |
| Reset token | HMAC-signed, 1-hour TTL, single-use |
| Sensitive data in URL | Never |

---

## Out of scope for v1

- Two-factor authentication (SMS or TOTP).
- Social login (Google, Apple).
- SSO / SAML / LDAP.
- Biometric login (mobile v2).
- Magic link (passwordless email login).

---

**Related:** [Login Screen](../../03-Screens/01-Login/login.md) · [Users & Roles](../../02-Users-and-Roles/users-and-roles.md) · [Data & Trust](../../05-Data-and-Trust/data-and-trust.md)
