# grow-shop-api

Minimal Express API for grow-shop.com offer form — single file, single endpoint.
Extends root claude.md. Rules here are grow-shop-api-specific only.

---

## What this project is

- **Type**: Micro-API (infrastructure support for grow-shop landing)
- **Purpose**: Receives purchase offers from the grow-shop.com contact form,
  sends email to owner (Brais) and auto-reply to the visitor via Resend
- **Status**: Simple and intentionally minimal — do not over-engineer

---

## Stack

| Layer | Tech |
|-------|------|
| Runtime | Node.js 20 |
| Framework | Express 4 |
| Email | Resend SDK |
| Deploy | Coolify, manual |

Single file: api.js — no build step, no transpilation. Tests: `npm test` (`api.test.js`, needs `npm install`).

---

## Endpoints

- GET /health → { ok: true }
- POST /api/submit-offer → sends two emails (owner notification + visitor auto-reply)
  Required body: { name, email, turnstileToken }
  Optional body: { offer, message }

Limits: 5 requests per IP per 15 minutes, in memory. Max lengths: name 100, email 254,
  offer 100, message 5000. CORS allows only https://grow-shop.com and https://www.grow-shop.com.
  The visitor auto-reply is fixed text: never put visitor input in it, escaped or not.
---

## Secrets (required on coolify)

- RESEND_API_KEY or ZEABUR_EMAIL_API_KEY — Resend key (server crashes without it)
- TURNSTILE_SECRET_KEY — Turnstile secret (server crashes without it). Tokens are accepted only from the hostnames in `TURNSTILE_HOSTNAMES`.
- TO_EMAIL — destination email for offers (default is set in api.js)

Never commit secrets. Never hardcode them in api.js.

---

## Rules

- All logic lives in api.js — do not split into multiple files unless the project
  clearly outgrows a single file.
- Email sender domain must be a verified Resend domain. Do not change it without
  verifying the new domain in the Resend dashboard first.
- Deploy: manual. Auto-deploy is off in Coolify, so a merge to main is not live until Brais deploys it.
- This API is a companion to grow-shop-landing — coordinate changes that affect
  the form payload (field names, required fields) with the landing repo.