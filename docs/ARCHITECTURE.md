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
                          └──* interviews
job_applications 1──* llm_usage_logs / audit_logs (morph)
candidates 1──* consents, communication_logs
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

## 7. Data & Compliance

- **PII**: candidates table holds CV files + extracted text; encrypted at rest via disk encryption (S3 SSE recommended).
- **Consent**: `consents` table records PDPL/GDPR consent with policy version, IP, timestamp.
- **Audit**: `audit_logs` hash-chained (`prev_hash` → `hash`), append-only (`UPDATED_AT = null`).
- **Retention**: scheduler force-deletes soft-deleted candidates after 90 days.
- **Right to erasure**: endpoint TBD — deletes candidate + cascades applications (Phase 2).

## 8. Queues

| Queue | Jobs | Priority |
|---|---|---|
| `parse` | ProcessCandidateCV | Heavy, retry 3× |
| `score` | ScoreApplication | Depends on parse |
| `embed` | GenerateJobEmbedding | Light |
| `notify` | SendApplicationInvite, SendInterviewReminders | Light |

## 9. API Surface (Phase 2)

- `POST /api/v1/candidates` — programmatic CV submission
- `GET /api/v1/jobs/{id}/matches` — semantic candidate matching
- Webhooks: `application.scored`, `interview.scheduled`
- Sanctum token auth for API consumers

## 10. Known Limitations / Phase 2

- OCR for scanned PDFs is stubbed (needs vision provider integration)
- WhatsApp Cloud API not yet integrated (communication_logs schema ready)
- Interview self-scheduling portal not built
- Stripe billing not integrated
- Livewire/Reverb real-time progress for parsing not wired
- pg_trgm indexes defined for Postgres; SQLite dev falls back to LIKE
