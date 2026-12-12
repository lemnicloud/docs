# Captcha on sign-in

Cloudflare Turnstile guards the console's account requests against automated
sign-ups, password guessing and email flooding. It is off until an operator sets
the keys.

## What is checked

The backend checks a Turnstile token on these requests to the `users` collection,
by name or by id:

| Request | Widget action | Not checked when |
|---|---|---|
| `POST /api/collections/users/records` (sign-up) | `signup` | A superuser creates the user, for example at `/_/` |
| `POST /api/collections/users/auth-with-password` | `login` | |
| `POST /api/collections/users/request-password-reset` | `password-reset` | |
| `POST /api/collections/users/request-verification` | `verification` | The request is signed in (the console's resend button) |

Everything else is unchanged. In particular:

- `_superusers` and `runners` sign in without a captcha. The PocketBase dashboard
  can't show a widget, and runners and `runtime.py` are scripts. Protect
  superusers with PocketBase's MFA and `*:auth` rate limits instead.
- OTP and OAuth2 stay off for `users` (see [collections.md](collections.md)), so
  they need no check.
- Auth refresh needs a valid session already.
- The batch API (`/api/batch`) must stay off. It can create records without
  passing through the check.

The check is router middleware, not a record hook. PocketBase calls the
password reset and verification hooks only when the address belongs to an
account, so a hook would refuse only real accounts and reveal which addresses
have signed up. The middleware answers the same for every address. It runs after
PocketBase's rate limiter and auth loading.

## The token

The console sends the token in the `X-Turnstile-Token` header. The backend posts
it to Cloudflare's siteverify endpoint with the secret key and the visitor's IP
(`RealIP`, so the trusted proxy headers must be set), then requires:

- `success` true, and
- `action` equal to the request's action, so a sign-up token can't sign in. A
  missing action passes, since Cloudflare's test keys return none.

Tokens are single use and last five minutes. Sign-up creates the account and
then signs in, so the console uses a `signup` token and then a `login` token.
The widget is always visible above the button and checks the visitor as soon as
the page opens, so a token is usually ready when the form is sent. After each
token is used, the widget fetches the next one. For the sign-in that follows
sign-up, it is shown again for the `login` action.

| Outcome | Status | Message |
|---|---|---|
| No token | 400 | Complete the security check, then try again. |
| Cloudflare refuses the token | 400 | The security check didn't pass. Try again. |
| Cloudflare unreachable or erroring | 503 | The security check is unavailable right now. Try again in a moment. |

The check fails closed. Refusals are logged with the action and Cloudflare's
error codes, never the token.

## Configuration

Global `platform_config` key `auth.turnstile`:

```json
{"site_key": "0x4AAAA…", "secret_key": "0x4AAAA…"}
```

- Create a Managed widget in the Cloudflare dashboard (Turnstile) with the
  console's hostname. Cloudflare enforces the hostname list, so the backend
  doesn't check the hostname itself.
- Both keys are required, and the key is global only; anything else is refused
  on save.
- Removing the record turns the captcha off. Changes apply on the next request.
- Keys starting with `auth.` are never sent to runners.
- For development, Cloudflare's test keys always pass:
  `{"site_key": "1x00000000000000000000AA", "secret_key": "1x0000000000000000000000000000000AA"}`.

`GET /api/auth/captcha` needs no auth and returns `{"site_key": "…"}`, or an empty
string when the captcha is off. It never returns the secret.

## Privacy

The privacy policy names Cloudflare Turnstile on the sign-in page and that it
receives the visitor's IP address.
