# Backend API & Models

## Endpoints
- `GET /api/health/` — Service health check (`{"status": "ok", "service": "sketu-backend"}`)
- `POST /api/jobs/telephony/webhook/` — Signed telephony availability update (`SKETU_ENABLE_TELEPHONY_WEBHOOK`, `X-SKETU-TIMESTAMP` ±300s, HMAC-SHA256 `X-SKETU-SIGNATURE`)
- `POST /api/jobs/workers/<phone>/` — Allowlisted worker profile updates (wage bounds `100`–`50000` INR/day, strict boolean validation)
- `GET /api/jobs/<job_id>/matches/` — Employer-scoped job matches with `require_verified_kyc=True` gating

## Models (`backend/apps/jobs/models.py`)
- `WorkerProfile` — Phone, preferred language (22 scheduled Indian languages), wage expectation, experience, `no_show_count`, `kyc_status`, `is_available_now`
- `JobPosting` — Employer phone, title, language, minimum daily wage, minimum experience, `require_verified_kyc`