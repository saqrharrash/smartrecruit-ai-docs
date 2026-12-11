# SmartRecruit AI — Architecture Document

## 1. Vision

AI-Native Applicant Tracking System (ATS) as a multi-tenant SaaS. AI is not a feature — it is the core pipeline: every CV is parsed, embedded, scored, and explained automatically.

## 2. Technology Stack

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Laravel 13 / PHP 8.4 | Single-language codebase, mature ecosystem |
| Frontend | Livewire 4 + Blade + Tailwind | CRUD-heavy app; no SPA build complexity |
| Auth | Laravel Fortify + Fortify views | Headless auth: login, register, 2FA, passkeys |
| Permissions | spatie/laravel-permission | Roles: owner / recruiter / interviewer |
| AI | Prism PHP | Provider-agnostic LLM gateway (OpenAI/Anthropic/Gemini) + structured output + embeddings |
| Database | PostgreSQL + pgvector + pg_trgm | Vector similarity + hybrid search natively |
| Queue | Laravel Horizon (prod) / queue:work (dev) | Isolated workloads: parse / score / embed / notify |
| Realtime | Laravel Reverb | WebSocket broadcasting |
| Storage | Laravel Filesystem (S3-compatible ready) | CV files on private disk + signed URLs |
| Audit | Custom hash-chained audit_logs | Tamper-evident compliance trail (PDPL/GDPR) |

## 3. Domain Model

```
tenants 1──* users (tenant_id)
tenants 1──* job_postings ──* job_applications *── candidates
tenants 1──* tags ──* candidate_tag *── candidates
                          └──* interviews
tenants 1──* approvals ──* job_applications
job_applications 1──* llm_usage_logs / audit_logs (morph)
candidates 1──* consents, communication_logs, custom_fields (json)
```

## 4. Multi-Tenancy Strategy

- Every tenant-owned table has `tenant_id` (FK → tenants, cascade).
- `BelongsToTenant` trait registers `TenantScope` global scope.
- `TenantScope` resolves tenant from `Auth::user()->tenant_id`; **null context → zero rows** (fail-closed, prevents leaks).
- Escape hatch: `Model::withoutTenantScope()` — only for queue jobs/console, always with explicit tenant restore (`auth()->setUser($tenant->users()->first())`).
- Unique constraint `(tenant_id, cv_hash)` prevents cross-tenant CV dedup leaks.

## 5. AI Pipeline

```
Upload (Livewire, mimes+size validation)
  → hash_file sha256 dedup
  → store on private disk
  → ProcessCandidateCV job [queue: parse]
      → CVTextExtractor: PDF (spatie/pdf-to-text) / DOCX (PhpWord) / TXT
      → scanned/low-text → OCR fallback (vision LLM)
      → CVParserService → Prism structured output → parsed_profile JSON
      → confidence heuristic → parsed | needs_review | failed
      → LLMGateway.embed → pgvector embedding
      → dispatch ScoreApplication for pending applications
  → ScoreApplication job [queue: score]
      → ScoringService → per-axis LLM scores
      → deterministic weighted total (scoring_weights per job)
      → auto stage transition: invited / scored / rejected
      → explainability summary generated
      → audit log entry
  → SendApplicationInvite [queue: notify]
```

### LLMGateway guarantees

- **Quota**: `tenant->consumeAiQuota()` before every call — hard stop at plan limit.
- **Fallback**: primary provider → fallback provider on exception.
- **Observability**: every call → `llm_usage_logs` (purpose, provider, model, tokens, cost_usd, latency_ms, tenant, candidate, application).
- **Structured output**: Prism `ObjectSchema` — JSON-schema-validated responses only.

## 6. Scoring Model

Per job posting, `scoring_weights` defines axis weights (skills, experience, education, location_lang). The LLM scores each axis 0-100 with evidence; the final score is computed deterministically:

```
total = Σ(axis_score × normalized_weight) / 100
```

This keeps scoring **auditable**: the breakdown is stored in `ai_score_breakdown` and shown in the UI.

**Calibration loop (Phase 2)**: `CalibrationService` compares mean axis scores of hired vs rejected applications and derives per-axis multipliers (0.7–1.4×), persisted in `tenant.settings.calibration.weights`. `ScoringService` merges these into job weights at scoring time, so the model improves from human hiring outcomes.

**Bias auditing**: `Analytics\BiasAudit` groups score distributions by gender proxy, country, source, and job — flagging ≥15pt deviations for fairness review.

**Hallucination guard**: `HallucinationGuard` post-processes parsed profiles and drops skills/experience/education claims that lack textual evidence in the extracted CV (Arabic-diacritic-insensitive matching).

## 7. Data & Compliance

- **PII**: candidates table holds CV files + extracted text; storage disk configurable via `CV_DISK` (local dev, S3/R2 in prod).
- **Consent**: `consents` table records PDPL/GDPR consent with policy version, IP, timestamp.
- **PDPL portal**: `/candidate/privacy/{token}` lets candidates view/export (JSON) their data, manage consents, and request full erasure — no login required.
- **Audit**: `audit_logs` hash-chained (`prev_hash` → `hash`), append-only, browsable at `/audit-logs`.
- **Retention**: scheduler force-deletes soft-deleted candidates after 90 days.
- **Credentials**: Qiwa/Elm identity verification fields on candidates; stub providers validate ID formats until official API credentials are provisioned.

## 8. Queues

| Queue | Jobs | Priority |
|---|---|---|
| `parse` | ProcessCandidateCV | Heavy, retry 3× |
| `score` | ScoreApplication | Depends on parse |
| `embed` | GenerateJobEmbedding | Light |
| `notify` | SendApplicationInvite, SendInterviewReminders, SendCandidateFollowUps | Light |

Follow-up drip (Phase 5): `SendCandidateFollowUps` emails invited candidates >3 days old with no interview in motion, once per application (`followup_sent_at`).

## 9. Payments, Feeds & White-Label (Phase 3)

- **HyperPay (OPP)**: hosted checkout for Mada/Visa/Mastercard/Apple Pay (SAR). `POST /webhooks/hyperpay` verifies HMAC-SHA256 signature and activates the plan + AI quota. Stripe Cashier remains for international cards — gateway selectable per checkout.
- **Job feeds**: `JobFeedService` emits Bayt.com JobFeed 4.0-compatible XML at `/feeds/{tenant}/bayt.xml` and `/feeds/{tenant}/naukrigulf.xml` with GCC country detection from location strings.
- **White-label**: tenant `settings.branding` (logo, primary/accent colors, tagline, custom domain, hide-powered-by) drives `layouts.career`; a CNAME'd domain resolves the tenant at `/` and redirects to its careers board.

## 10. Workflow & Admin (Phase 5)

- **Approvals**: stage transitions to `offered`/`hired` create `approvals` rows (pending → approved/rejected); bulk moves behave the same. UI panel on `/applications`.
- **Talent pools**: `tags` + `candidate_tag` pivot; filter on candidates index, assignment on profile.
- **Bulk ops**: ZIP CV import (dedup by `cv_hash` → `ProcessCandidateCV` per file), bulk stage/tag/reject-with-email.
- **Custom fields**: `tenant.settings.custom_fields` definitions render as typed inputs on candidate profiles → `candidates.custom_fields` JSON.
- **Scorecards**: 5-criteria 0–5 ratings + recommendation in `interviews.scorecard_data.scorecard`; average mirrored to `job_applications.human_interview_score`.

## 11. Infrastructure (Phase 6)

- `CvStorage` centralizes CV file access; `CV_DISK=s3` + `AWS_*` enables S3/R2/Spaces (remote files are downloaded to temp for parsing).
- Rate limiting (5 applications/IP/tenant/hour) + honeypot field on the public apply form.
- `php artisan backup:snapshot` exports 11 core tables to timestamped JSON (weekly schedule, 14-snapshot retention).

## 12. Remaining Limitations

- Horizon + Redis monitoring requires the `laravel/horizon` package and a paid queue backend.
- Sentry error tracking requires `sentry/sentry-laravel` + DSN.
- Live Qiwa/Elm verification requires official partnership credentials (stubs validate formats only).
- Google Meet/Zoom Server-to-Server integration not yet wired (meeting links are placeholders).
- pg_trgm indexes defined for Postgres; SQLite dev falls back to LIKE.
