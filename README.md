# Lile AI

Lile AI is a single-page coding-tutor demo with a small Python/SQLite backend for
accounts, two free tutor uses, OPay payment requests, subscriptions, and admin
activation codes.

## Run locally

Requires Python 3.10 or newer; there are no third-party packages to install.
Open PowerShell in this folder and configure the first administrator:

```powershell
$env:LILE_ADMIN_EMAIL = "your-admin-email@example.com"
$env:LILE_ADMIN_PASSWORD = "choose-a-unique-password-of-at-least-14-characters"
$env:LILE_ADMIN_NAME = "Administrator"
# Optional second administrator:
# $env:LILE_ADMIN2_EMAIL = "second-admin@example.com"
# $env:LILE_ADMIN2_PASSWORD = "a-different-unique-password-of-at-least-14-characters"
# $env:LILE_ADMIN2_NAME = "Second Administrator"
$env:LILE_SMTP_HOST = "smtp.example.com"
$env:LILE_SMTP_PORT = "465"
$env:LILE_SMTP_USE_SSL = "1"
$env:LILE_SMTP_FROM = "no-reply@example.com"
$env:LILE_SMTP_USERNAME = "your-smtp-username"
$env:LILE_SMTP_PASSWORD = "your-smtp-password"
$env:ANTHROPIC_API_KEY = "your-private-anthropic-api-key"
python .\server.py
```

Open <http://127.0.0.1:8000>. Do not open the HTML file directly: the page uses
same-origin API requests to the backend. The first time the configured admin
email signs in, it has the administrator role. Keep all passwords and API keys
private; do not put them in `server.py` or the HTML.

The SQLite database is created at `data\lile-ai.sqlite3`. Set `LILE_DATABASE`
to choose a different location.
The OPay and WhatsApp destinations can be changed with `LILE_OPAY_NUMBER` and
`LILE_WHATSAPP_NUMBER` (WhatsApp format: country code followed by the number,
without a leading `+`).

Create the admin password yourself (use a password manager); there is no default
password for us to provide. Set `LILE_ADMIN_EMAIL`, `LILE_ADMIN_PASSWORD`, and
optionally `LILE_ADMIN_NAME` in the **Python backend's private environment**.
The password must be at least 14 characters. To allow a second administrator,
also set `LILE_ADMIN2_EMAIL`, `LILE_ADMIN2_PASSWORD`, and optionally
`LILE_ADMIN2_NAME`. The app supports at most two configured admins, and their
emails must be different. The configured password is applied whenever the
backend starts, so changing it in the host settings resets that admin's
password on restart.
Use **Admin sign in** with the corresponding name, email, and password.
Regular user sign-in cannot grant administrator access.
The admin console lists users and active sessions, supports direct plan
activation, and can create a single-use activation code bound to a username or
email. A code can only be redeemed by that account.
WhatsApp still requires the administrator to review and press **Send**. Never
put the admin password in HTML, JavaScript, Git, or a chat message.
`LILE_ADMIN_NAME` controls the name required by the admin sign-in form and
defaults to `Administrator`. New users may optionally provide a WhatsApp number;
the backend stores it for the admin user list. For users without a saved number,
the admin can enter one when preparing the WhatsApp draft.

### Signup email verification

New users must enter a six-digit code emailed by the backend before their
account is created. Configure SMTP on the backend; signup stays unavailable until
the mail settings are valid. Supported settings are:

- `LILE_SMTP_HOST` and `LILE_SMTP_PORT` (465 for implicit TLS, or 587 for STARTTLS)
- `LILE_SMTP_USE_SSL=1` for port 465, or `LILE_SMTP_USE_SSL=0` and
  `LILE_SMTP_USE_STARTTLS=1` for port 587
- `LILE_SMTP_FROM` as the sender email address
- `LILE_SMTP_USERNAME` and `LILE_SMTP_PASSWORD` when the SMTP provider requires
  authentication; set both or leave both empty

Use an app password or SMTP credential from your mail provider, not your
personal email password. Keep SMTP credentials in the backend host's private
environment settings. Verification codes expire after 10 minutes, can be
resent after a one-minute cooldown, and are limited to five guesses.

## Host the full app on Render

The simplest setup keeps the website and API on the same origin. Render hosts
the Python server and serves `Lile Ai.html` as well. The server reads Render's
`PORT` environment variable; keep the frontend and API together on this service.

1. Put `server.py`, `Lile Ai.html`, `README.md`, and `.gitignore` in a GitHub
   repository. Do not upload `.env` files, passwords, or the `data` directory.
2. In Render, choose **New → Web Service** and connect that repository.
3. Configure the service:
   - Runtime/language: **Python**
   - Build command: `python -m py_compile server.py`
   - Start command: `python server.py`
   - Instance type: a paid instance that supports a persistent disk
4. In the service's **Advanced** settings, add a persistent disk mounted at
   `/var/data`. In **Environment**, set:
   - `LILE_HOST` = `0.0.0.0`
   - `LILE_DATABASE` = `/var/data/lile-ai.sqlite3`
   - `LILE_COOKIE_SECURE` = `1`
   - `LILE_ADMIN_EMAIL` = your admin email
   - `LILE_ADMIN_PASSWORD` = a new, private password of at least 14 characters
   - `LILE_ADMIN_NAME` = the admin display/login name (optional; default `Administrator`)
   - Optionally configure a second admin using `LILE_ADMIN2_EMAIL`,
     `LILE_ADMIN2_PASSWORD`, and `LILE_ADMIN2_NAME`
   - `LILE_SMTP_HOST`, `LILE_SMTP_PORT`, `LILE_SMTP_USE_SSL` (or
     `LILE_SMTP_USE_STARTTLS`), `LILE_SMTP_FROM`, and SMTP username/password
     when required by your mail provider
   - `ANTHROPIC_API_KEY` = your key from Anthropic Console (keep this secret).
     `ANTHROPIC_AI_API_KEY` is also accepted as an alias.
   - `ANTHROPIC_MODEL` = `claude-sonnet-4-5` (optional; this is the default)
5. Deploy. Open the Render `onrender.com` address it gives you, then choose
   **Log in** with the admin email and password. The backend creates that admin
   account on first startup and the site opens the Admin Console. Test a tutor
   question; the account needs an available Anthropic API balance to receive
   a Claude response.

Render's free service filesystem is not persistent; SQLite data can be lost
without a persistent disk. Render persistent disks require a paid web service
and tie disk data to that service instance. Do not accept real payments until
you have confirmed the disk is attached and data survives a redeploy. For a
larger production service, use a managed database instead.

### Keep the frontend on Netlify

Netlify serves the static page; it does not run `server.py`. You can keep the
frontend on Netlify and run the Python API on Render as a separate service:

1. Deploy `server.py` on Render using the settings above. Set
   `LILE_ALLOWED_ORIGIN` to the exact public origin of your Netlify site (for
   example, `https://your-site.netlify.app`, with no path or trailing slash),
   and keep `LILE_COOKIE_SECURE=1`. When an allowed origin is configured,
   session cookies default to `SameSite=None`; this requires secure cookies.
2. In `Lile Ai.html`, set the `lile-api-base-url` meta tag's `content` to the
   backend origin Render assigned, such as `https://your-api.onrender.com`.
   Do not add a trailing path like `/api`. Publish the updated HTML to Netlify.
3. Keep `ANTHROPIC_API_KEY` only in the backend host's private environment
   variables. It must never be added to the HTML or Netlify's public frontend
   configuration.

For Netlify's manual drag-and-drop deploy, put a **copy** of the configured AI
page in a clean deploy folder named `index.html`, then upload that folder. Do
not upload this whole workspace: its existing root `index.html` is a different
website. Keep the current Netlify deploy until the new page and backend have
both been tested.

If sign-in reports **Failed to fetch**, check that `lile-api-base-url` points
to the live backend's HTTPS origin (not `localhost`, and without `/api`), the
backend is running, and `LILE_ALLOWED_ORIGIN` exactly matches the deployed
Netlify origin, including `https://` and without a trailing slash. The browser
blocks cross-origin API responses when this origin is missing or incorrect.
The page now reports these API/CORS setup steps instead of the browser's generic
network error.

The backend allows credentialed requests only from the exact origin configured
in `LILE_ALLOWED_ORIGIN`. For reliable sign-in across browsers, use custom
frontend and API domains under the same site (for example,
`www.example.com` and `api.example.com`). The default `netlify.app` and
`onrender.com` domains are cross-site, and some browsers block their
cross-site session cookies even when `SameSite=None` is set.

## Subscription flow

The server is the source of truth for the confirmed monthly prices:

| Plan | Price |
| --- | ---: |
| Pro | ₦13,623.78 |
| Premium | ₦20,435.67 |
| Prestige | ₦27,247.56 |

1. A signed-in user chooses a plan. The backend creates a payment request and
   supplies the exact naira amount, OPay number, and request ID.
2. The user transfers using OPay, opens WhatsApp, and attaches the receipt.
   The page cannot attach or send a receipt on the user's behalf.
3. The user marks the request submitted. It appears in the admin console.
4. An administrator independently checks the WhatsApp proof against the
   transfer, then approves or rejects the request. Approval activates the plan
   for 30 days. The admin console can also issue a single-use activation code
   or activate a user's plan directly.

This is **manual verification**, not an OPay gateway integration. The app does
not know whether a transfer actually occurred. Never approve a request until
you have verified the payment in your OPay account. Do not share merchant API
credentials in chat or commit them to source control.

## Enable live AI tutoring

The tutor calls Anthropic's Claude Messages API from the Python backend. Add
your own Anthropic API key as the private environment variable
`ANTHROPIC_API_KEY` on the backend host (for example, in the Render service's
Environment settings). `ANTHROPIC_AI_API_KEY` is accepted as an alias. Never
put either key in the HTML, Netlify's public frontend, Git, or a chat message.
You need an Anthropic account with API access and available billing/credits;
API usage may incur charges from Anthropic.

Optionally set `ANTHROPIC_MODEL` to a model available to your Anthropic account;
the default is `claude-sonnet-4-5`. Redeploy/restart the backend after adding
the variables. The app shows an AI setup status, and each account's two free
tutor uses are only deducted after a successful AI answer.

The tutor can analyze up to three JPEG, PNG, GIF, or WebP images (2 MB each)
and up to three supported text/code files per request. Uploaded source files
are kept in memory for the active chat but are not stored in browser history.
Fenced code blocks can be downloaded. JavaScript code blocks can be run in a
browser-isolated frame with network access blocked and a 2-second time limit;
code is not executed on the Python backend. This is a focused coding-tutor
feature set, not full parity with the Claude app: it does not include web
search, arbitrary external tools, or Python/server-side code execution.

If you publish only the static page to Netlify, `/api/chat` will not exist
unless the page's API base URL and the backend's allowed frontend origin are
configured as described above. Alternatively, deploy the page and backend
together on Render and leave the API base URL empty for same-origin requests.

## Deployment and security notes

`server.py` is a dependency-free small-app/demo server, not a hardened
high-traffic production stack. It uses hashed passwords, random server-side sessions, HttpOnly
SameSite cookies, origin checks, SQLite transactions, and server-side role and
subscription checks. For an internet-facing launch, deploy behind HTTPS with
a production web server, set `LILE_COOKIE_SECURE=1`, configure backups and
monitoring, and add rate limiting and account recovery. The `file://` URL is
not supported; use the configured frontend and backend URLs.

Publishing only `Lile Ai.html` to Netlify serves the frontend but does **not**
run `server.py`. Authentication, admin access, payment reviews, and activation
codes require the API backend to be separately deployed and configured as
described above. Do not treat the current SQLite server as a production payment
backend or put real customer/payment data on it.

Existing accounts created by the old HTML-only version are stored in that
browser's local storage and are not imported. Users must create new accounts on
the backend. The old demo password data is cleared when this version runs;
chat history remains local to the browser and is separated by account. Password
reset is not implemented yet.
