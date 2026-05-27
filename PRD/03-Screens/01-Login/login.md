# Screen: Login

[← Back to PRD Index](../../README.md)

---

## Purpose

The secure entry point to the app. Authenticates the user, detects their role, and routes them to the correct dashboard.

---

## Layout

### Page structure
- Full-screen centered card layout (web).
- IMS / Masjid Mutharik logo at top.
- Tagline: "مساجد متحرک — Mobilising Mosques."
- Login form in a white card.
- Footer: language selector (English / Urdu).

### Form fields

| Field | Type | Validation |
|-------|------|------------|
| Phone number or email | Text input | Required. Trimmed. Case-insensitive. Phone is the primary identifier; email accepted as alternative. |
| Password | Password input (masked) | Required. Min 8 characters. |
| Remember me | Checkbox | Optional. Persists session for 30 days if checked. |

### Actions
- **Login button** — primary action. Disabled until both fields have input.
- **Forgot password?** — text link below the form. Opens the password recovery flow.

---

## Interactions

### Happy path
1. User enters username and password.
2. Taps **Login**.
3. System validates credentials.
4. System detects role (Admin / Zone Head / Dae).
5. User is redirected to their role-specific dashboard.

### Role routing on successful login

| Role | Destination |
|------|------------|
| Admin | Admin Dashboard |
| Zone Head | Zone Head Dashboard |
| Dae | Dae Dashboard |

### Loading state
- Login button shows a spinner and is disabled while the request is in flight.
- No skeleton screens — the login page itself is lightweight.

---

## Error states

| Scenario | Message shown | Behaviour |
|----------|---------------|-----------|
| Wrong username or password | "Incorrect username or password. Please try again." | Form stays populated. Password field is cleared. Focus returns to password field. |
| Account deactivated | "Your account has been deactivated. Contact your Zone Head or Admin." | No password hint given. |
| Too many failed attempts (5 in 10 min) | "Too many failed attempts. Please wait 10 minutes before trying again." | Login button disabled for 10 minutes. Countdown shown. |
| Network error | "Could not connect. Please check your internet connection." | Retry button shown. |
| Server error | "Something went wrong on our end. Please try again." | Retry button shown. |

---

## Forgot password flow

### Step 1 — Enter email
- User taps "Forgot password?"
- Modal or separate page: "Enter your registered email address."
- Email input + **Send reset link** button.

### Step 2 — Confirmation
- "If an account exists for that email, a reset link has been sent."
- Note: the message is intentionally non-specific to prevent email enumeration.

### Step 3 — Reset link (email)
- User receives email with a reset link valid for 1 hour.
- Link opens a reset-password page: new password + confirm password fields.
- On success: session created automatically → user redirected to their dashboard. No need to log in again.

### First-time login
- When Admin creates a new account, a temporary password is set.
- On first login with a temporary password, the user is shown a "Set your password" screen before reaching their dashboard.
- They cannot proceed until a new password is set.
- This screen cannot be skipped or dismissed.

### Error states in forgot password

| Scenario | Message |
|----------|---------|
| Invalid email format | "Please enter a valid email address." |
| Link expired | "This reset link has expired. Request a new one." |
| Passwords don't match | "Passwords do not match." |
| Password too short | "Password must be at least 8 characters." |

---

## Security requirements

- Passwords are never stored in plain text (bcrypt or equivalent hashing).
- HTTPS enforced on all login requests.
- Rate limiting: max 5 failed attempts per IP per 10 minutes.
- Session tokens expire after 24 hours (or 30 days if "Remember me" is checked).
- No sensitive data in URL query parameters.
- CSRF token on the login form.

---

## Accessibility

- All form fields have visible labels (not just placeholders).
- Error messages are linked to their fields via `aria-describedby`.
- Login button is keyboard-focusable and submittable via Enter key.
- Password field has a show/hide toggle with accessible label.

---

## Out of scope for v1

- Social login (Google, Apple).
- Two-factor authentication (SMS or app).
- SSO / SAML integration.
- Biometric login (mobile v2).

---

**Related:** [Authentication Feature](../../04-Features/01-Authentication/authentication.md) · [Dae Dashboard](../02-Dae-Dashboard/dae-dashboard.md) · [Zone Head Dashboard](../03-Zone-Head-Dashboard/zone-head-dashboard.md)
