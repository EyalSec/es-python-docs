# Activity and account API

These endpoints read your activity log and manage your own account: profile, time zone, recovery email, password, two-factor sign-in and API key. They are the API side of the Activity and Settings pages.

## Read your activity {#activity}

`GET /api/activity/` returns your account's audit trail, the same entries the [Activity log](../70-overview/20-activity-log.md) page shows: sign-ins, machine changes, key generation and API calls. It is a read.

```
GET /api/activity/?action=&outcome=&before_ts=&before_id=
```

| Parameter | Meaning |
|---|---|
| `action` | One exact action name, such as `api.request`, `machine.create`, `auth.login` or `apikey.generate`. No wildcards. |
| `outcome` | `success` or `failure`. |
| `before_ts`, `before_id` | The next page: the `time` and `id` of the last entry you received. An unreadable `before_ts` is ignored. |

Entries come newest first, **50 per page**, and are kept for **30 days** (see [retention](../70-overview/20-activity-log.md#retention)).

```bash
curl -s "https://eyalsec.com/api/activity/?action=machine.create&outcome=success" \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000"
```

```json
{ "entries": [ { "time": "2026-07-16T06:20:00Z", "id": 4812,
                 "action": "machine.create", "description": "Created machine web-prod-01",
                 "target": "web-prod-01", "source_ip": "203.0.113.4",
                 "auth_method": "apikey", "outcome": "success" } ] }
```

`auth_method` is `session` or `apikey`, so you can tell what your scripts did from what you did in the browser.

## Your account {#account}

Everything on the [Settings](../20-account/40-settings.md) pages is also available here. Every `GET` below is a read, all but [authenticator setup](#2fa-setup); every `POST` is a write, so a read-only key is refused all of them.

### Proof the API asks for {#reauth}

These endpoints ask for the same proof the Settings pages ask for, so the API is never an easier way into your account than the browser. An API key alone can read your profile and change your time zone; anything sensitive also needs your password, and some calls need a two-factor code too.

Send the proof as form fields with the rest of the request: `password` (or `current_password` when changing it), and `totp` where noted, when your account has [two-factor sign-in](../20-account/60-two-factor.md) on. A [backup code](../20-account/60-two-factor.md#backup-codes) works anywhere a `totp` code does. A wrong password is a **403**; too many attempts are a **429** (see [lockout](10-api.md#lockout)).

**Three of these calls destroy the key you are calling with**: changing your password, generating a new key, and revoking the key. Read their warnings.

### Read your profile {#profile}

`GET /api/account/` returns your profile, limits and permissions. It needs no password.

```
GET /api/account/
```

```json
{
  "username": "alice",
  "email": "alice@example.com",
  "timezone": "Asia/Jerusalem",
  "email_verified": true,
  "totp_enabled": true,
  "email_2fa_enabled": false,
  "machine_limit": 5,
  "event_limit": 5000,
  "event_limit_monthly": true,
  "grant_raise": false
}
```

This is where a script checks what the account may do. `machine_limit` is your [machine limit](../20-account/90-plans.md#machine-limit), `event_limit` your [event quota](../20-account/90-plans.md#event-quota) (`-1` means none), and `grant_raise` whether [Raise rules](../20-account/90-plans.md#raise-gate) are enabled for you. It never returns your password, your two-factor secret or any key.

### Set your time zone {#timezone}

`POST /api/account/timezone` sets the time zone dates are shown in. It needs no password, like the [time zone](../20-account/40-settings.md#time-zone) setting.

```
POST /api/account/timezone
```

Form field `timezone`: an IANA name such as `Asia/Jerusalem`, or empty to go back to automatic (your browser's zone). An unknown zone is a **422** and changes nothing.

```bash
curl -s https://eyalsec.com/api/account/timezone \
  -H "X-API-Key: es2_EXAMPLEKEYdoNotUse0000000000000000000000" \
  -d timezone=Asia/Jerusalem
```

```json
{ "timezone": "Asia/Jerusalem" }
```

### Change your recovery email {#email}

`POST /api/account/email` changes or removes your [recovery email](../20-account/40-settings.md#recovery-email). It needs `password`, plus `totp` when two-factor sign-in is on.

```
POST /api/account/email
```

Form field `email`. A new address is **not applied straight away**: a confirmation link is sent to it, and the change happens only when that link is clicked, exactly as on the Settings pages. This stops someone holding a stolen session from pointing your recovery address at themselves.

```json
{ "status": "confirmation_sent", "email": "new@example.com",
  "note": "not applied yet: click the link sent to the new address to confirm" }
```

An empty `email` removes the address at once, which also turns off email sign-in codes and signs out every session; the answer's `status` is then `email_removed`. Sending the address you already have is a 409, an invalid address a 422, and asking again too soon after a confirmation was sent a 429.

### Change your password {#password}

`POST /api/account/password` changes your password. It needs `current_password` and `new_password`; `confirm` is optional and must match when sent. The new password must follow the [password rules](../20-account/30-forgot-password.md#password-rules) (422 otherwise). See [Change password](../20-account/50-sessions.md#change-password).

```
POST /api/account/password
```

> **This revokes your API key.** A password change signs out every session and deletes your key, so the key making this call stops working the moment it succeeds. Generate a new one afterwards.

```json
{ "status": "password_changed",
  "note": "your API key and all sessions were revoked; generate a new key" }
```

### Delete your account {#delete}

`POST /api/account/delete` deletes your account and everything in it. It needs `password` and answers **204**. There is no undo. See [Delete account](../20-account/80-delete-account.md).

```
POST /api/account/delete
```

## Two-factor sign-in {#two-factor}

These calls turn the authenticator app and email sign-in codes on and off, and replace backup codes. They mirror the [Two-factor](../20-account/60-two-factor.md) settings.

### Start authenticator setup {#2fa-setup}

`GET /api/account/2fa/setup` returns a new secret for your authenticator app. Turn `otpauth_url` into a QR code, or type `secret` into the app by hand. It replaces any setup already in progress, so a read-only key cannot call it.

```
GET /api/account/2fa/setup
```

```json
{ "secret": "JBSWY3DPEHPK3PXP",
  "otpauth_url": "otpauth://totp/EyalSec:alice?secret=...",
  "expires_in_seconds": 600,
  "note": "call /api/account/2fa/enable with a code from this secret to activate it" }
```

The secret is held for you for 10 minutes. Calling this again starts over with a new one.

### Turn on the authenticator app {#2fa-enable}

`POST /api/account/2fa/enable` finishes setup. It needs `password`, and `totp`: a code from the secret you just got, which proves the app is set up (it is not a second factor on this request).

```
POST /api/account/2fa/enable
```

The answer holds your [backup codes](../20-account/60-two-factor.md#backup-codes), shown only this once. Every session is signed out.

```json
{ "status": "2fa_enabled", "backup_codes": ["...", "..."],
  "note": "backup codes are shown once; store them now. All sessions were revoked." }
```

A wrong code is a **422** and turns nothing on. Calling this without starting setup first is a **409**.

### Turn off the authenticator app {#2fa-disable}

`POST /api/account/2fa/disable` turns off the authenticator app. It needs `password`, and signs out every session, so your other devices have to sign in again.

```
POST /api/account/2fa/disable
```

```json
{ "status": "2fa_disabled", "note": "all sessions were revoked" }
```

### New backup codes {#backup-codes}

`POST /api/account/2fa/backup/regenerate` replaces your backup codes; the old ones stop working. It needs `password`, and the new codes are shown only once. Without the authenticator app set up it is a **409**.

```
POST /api/account/2fa/backup/regenerate
```

```json
{ "status": "backup_codes_regenerated", "backup_codes": ["..."],
  "note": "shown once; these replace any previous codes" }
```

### Email sign-in codes {#email-2fa}

`POST /api/account/2fa/email/enable` and `POST /api/account/2fa/email/disable` turn [email sign-in codes](../20-account/60-two-factor.md#email-codes) on and off. Both need `password`.

```
POST /api/account/2fa/email/enable
POST /api/account/2fa/email/disable
```

They answer `{"status": "email_2fa_enabled"}` and `{"status": "email_2fa_disabled"}`. Turning codes on needs a recovery email on file, since that is where they are sent (**409** without one).

## Your API key {#apikey}

These calls show, replace and revoke your account's [API key](../20-account/70-api-keys.md). The account has one key at a time.

### Look at your key {#apikey-info}

`GET /api/account/apikey` describes the key on your account: its first characters, its scope, when it was made, when it expires, and when and from where it was last used.

```
GET /api/account/apikey
```

```json
{ "exists": true, "key_prefix": "es2_3f9a...", "scope": "full",
  "created_at": "2026-07-01T09:00:00Z", "expires_at": "2027-01-01T00:00:00Z",
  "last_used_at": "2026-07-16T06:20:00Z", "last_ip": "203.0.113.4" }
```

`scope` is `full` or `read_only`. `expires_at` and `last_used_at` are absent when there is no expiry or no use yet, and with no key the answer is just `{"exists": false}`. The key itself is never returned: only a fingerprint of it is stored.

### Generate a key {#apikey-generate}

`POST /api/account/apikey/generate` creates a new key. It needs `password`, plus `totp` when two-factor sign-in is on. See [Generate](../20-account/70-api-keys.md#generate).

```
POST /api/account/apikey/generate
```

Optional form fields: `expires`, a future date as `YYYY-MM-DD` (omit it for a key that never expires; a past date is a **422**), and `read_only`, any non-empty value for a [read-only key](../20-account/70-api-keys.md#read-only).

> **This replaces your current key.** Generating a new key ends the one you are calling with. Copy `api_key` from the answer so your script keeps working.

```json
{ "api_key": "es2_NEWKEY...",
  "note": "shown once, and it replaces any previous key for this account" }
```

### Revoke your key {#apikey-revoke}

`POST /api/account/apikey/revoke` deletes your key; it stops working at once. It needs `password` and answers **204**. If you revoke the key you are calling with, this is the last call it makes. See [Revoke](../20-account/70-api-keys.md#revoke).

```
POST /api/account/apikey/revoke
```

## Setup progress {#onboarding}

`GET /api/onboarding_state/` says how far the account is in setting up es-python, and is what the [setup checklist](../70-overview/10-dashboard.md#setup-checklist) on the dashboard reads. It is cheap, so polling it every few seconds while you set up is fine.

```
GET /api/onboarding_state/
```

```json
{ "has_plan": true, "has_python": true,
  "machines_total": 1, "machines_installed": 1, "machines_pending": 0,
  "sources_on": false, "ran": false,
  "events_total": 0, "selftest_seen": false,
  "next_step": "sources",
  "empty_reason": "There are no events yet because every source of untrusted data is off. Switch on network input and file reads to start watching." }
```

| Field | Meaning |
|-------|---------|
| `has_plan` | A plan is set up for the account. |
| `has_python` | The account has es-python. |
| `machines_total`, `machines_installed`, `machines_pending` | es-python machines in total, and how many are `installed` and `pending`. |
| `sources_on` | At least one es-python source of untrusted data is **On**, for the account or for one of its es-python machines. |
| `ran` | es-python has been started on one of the machines. |
| `events_total` | es-python events, not counting self-test events. It stops counting at 100. |
| `selftest_seen` | [`eyalsec selftest`](../80-es-python/40-on-machine.md#selftest) reached the dashboard in the last 30 days. |
| `next_step` | One of `plan`, `add_machine`, `install`, `sources`, `run`, `first_event`, `done`. |
| `empty_reason` | One sentence saying why the es-python events list is empty, or `""` when setup is not the reason. |

## What the API does not do {#not-here}

A few account actions are only available in the dashboard.

- **Signing out.** A key has no session to sign out of; revoke the key instead.
- **Session timeout.** The [idle timeout](../20-account/50-sessions.md#session-timeout) applies to browser sessions and is set on the **Settings > Sign-in & sessions** page.
- **Confirming a recovery-email change.** That happens by clicking the link sent to the new address; a key cannot prove you own an address.
