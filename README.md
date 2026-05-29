# Blackout Hunt — Feedback Backend

Dependency-free Node service that ingests in-game player **feedback** (bug reports, feature
ideas, praise, end-of-round surveys) and optional **performance/log telemetry**, serves an
owner-only **dashboard**, and emails a copy of each submission as a durable backup.

This is the deployable backend for the game **Blackout Hunt**. Run it on any always-on host
so player submissions reach you even when your own PC is off.

## Run locally

```sh
node server.mjs        # listens on $PORT (default 8787) and $BIND_HOST (default 127.0.0.1)
node test-feedback.mjs # test suite (no network/deps)
```

No dependencies — Node 20+ only.

## Deploy to a free always-on host (e.g. Koyeb)

Because it's dependency-free, the build/run is just `node server.mjs`. Set these environment
variables on the host:

| Variable | Needed | Notes |
| --- | --- | --- |
| `BIND_HOST` | yes (cloud) | Set `0.0.0.0` so the platform can reach the listener |
| `PORT` | auto | Most hosts inject this; the app honors it |
| `ADMIN_TOKEN` | recommended | Locks the dashboard at `/admin?key=...` |
| `PUBLIC_BASE_URL` | recommended | Your public URL, e.g. `https://yourapp.koyeb.app` |
| `FEEDBACK_EMAIL_TO` | for email | Recipient inbox |
| `SMTP_HOST` `SMTP_PORT` `SMTP_USER` `SMTP_PASS` | for email | e.g. `smtp.gmail.com` `587` `you@gmail.com` `<app password>` |
| `FEEDBACK_EMAIL_FROM` | optional | Defaults to `SMTP_USER` |
| `EMAIL_FEEDBACK_KINDS` | optional | e.g. `bug,idea,praise,other` to skip bulk surveys |
| `FEEDBACK_RATE_LIMIT` `TELEMETRY_RATE_LIMIT` | optional | per-IP / 5 min (defaults 300 / 600) |

For Gmail, `SMTP_PASS` is an **App Password** (requires 2-Step Verification), not your normal
password. Test sending with `node email-notify.mjs --test`.

Then point the game's `FeedbackBackendBaseUrl` (in `Config/DefaultGame.ini`) at the host URL.

## Routes

- `POST /feedback` — bug / idea / praise / other / survey (public, rate-limited)
- `POST /telemetry/session` — FPS/hitch summary, device info, recent logs (public, rate-limited)
- `GET /admin?key=TOKEN` — HTML dashboard (owner only)
- `GET /admin/feedback.json?key=TOKEN`, `GET /admin/telemetry.json?key=TOKEN` — raw entries
- `GET /health`

Storage is `data/*.jsonl`. On hosts with an ephemeral filesystem the dashboard history resets
on redeploy — the **email backup** is the durable per-submission copy.

A `Dockerfile` is included for container hosts; buildpack hosts can use the npm `start` script.
