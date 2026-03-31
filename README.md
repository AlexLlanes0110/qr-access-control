# qr-access-control

**Type:** SaaS (web app / API)

## What it is
QR-based access control service: generates/validates codes, manages permissions, and logs access events. Designed to integrate with smart locks via provider adapters.

## MVP
- [ ] Admin: units/doors + users
- [ ] Generate QR token (time-bound)
- [ ] Validate QR token (API endpoint)
- [ ] Audit log (who/when/where)
- [ ] Provider adapter interface (mock first)

## Repo structure
- `docs/` system docs
- `src/` app code (later)

## Notes
No secrets in repo (.env, keys).
