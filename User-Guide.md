# User Guide

## Roles

| Role | Description |
|------|-------------|
| `admin` | Full system administration |
| `analyst` | Test execution and result entry |
| `reviewer` | Result review step |
| `approver` | Final approval step |
| `customer` | Self-service client portal |

## Two-Factor Authentication

After logging in with username and password, users are prompted for a TOTP code.

**Setup:** if 2FA is not yet enabled, a setup page shows a QR code (scan with Google Authenticator / Authy). Save the recovery codes shown — they are needed if you lose your device. Administrators can enable/disable 2FA per user.

## Sample Workflow

1. **Login sample** — register the sample with customer and product details
2. **Assign tests** — attach required tests to the sample
3. **Enter results** — analyst enters results with spec limits and optional measurement uncertainty
4. **Review** — reviewer verifies results (reject or approve)
5. **Final approval** — approver signs off
6. **COA** — Certificate of Analysis is generated (HTML or PDF, with watermark/QR per template)

Out-of-spec results auto-create an OOS investigation. Approved results feed the SPC module.

## QC Control Workflow

1. **Create control lot** (`/qc/create`) — name, lot number, mean, SD, expiry
2. **Record results** — open the lot detail page and record control results (instrument, test, parameter, value)
3. **Assess** — the system applies Westgard rules and flags violations on the Levey-Jennings chart

## Chain of Custody Workflow

1. Open a sample (`/samples/{id}`)
2. Use the **Record Transfer** modal — set transfer from/to, location, reason, condition, and seal if required
3. The receiving party confirms via **Receive**
4. Full timeline shown on the sample page; summary in `/coc`

## Client Portal

Customers log in at **/client/login** (register at /client/register). Customer-role accounts land on `/client/dashboard` automatically after sign-in; a "Customer Portal" link is shown on the staff login page.

## Notifications

Email notifications with per-user preference settings (`/notifications/settings`). SMTP is configured via `MAIL_*` environment variables; passwords are stored encrypted.

## Backup

See [[Backup & Restore]].
