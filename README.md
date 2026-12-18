# SmartRecruit AI

An AI-powered recruitment platform (ATS) — **Laravel 13 + PHP 8.4 + PostgreSQL/pgvector + Livewire 4**.

**منصة توظيف ذكية تعمل بالذكاء الاصطناعي (ATS)** — مبنية بـ Laravel 13 + PHP 8.4 + PostgreSQL/pgvector + Livewire 4.

---

## 🇬🇧 English

### Live Demo

| | |
|---|---|
| **App** | https://smart-hr-ai-web.onrender.com |
| **Login** | `admin@demo.com` / `password` |
| **Careers Portal** | https://smart-hr-ai-web.onrender.com/careers/demo-corp |
| **Docs** | https://github.com/saqrharrash/smartrecruit-ai-docs |

### Features

**AI Recruiting Core**
- **AI CV Pipeline** — upload → text extraction → structured LLM parsing → multi-axis scoring
- **Per-tenant AI Settings** (`/settings/ai`) — each company picks provider (OpenAI, Anthropic, Gemini, Mistral, Groq, DeepSeek, OpenRouter, xAI, Ollama), primary + fallback models, embeddings model, monthly quota, and a live connection test
- **Semantic Search** — pgvector embeddings for talent rediscovery & natural-language candidate search
- **Configurable Scoring Weights** — skills / experience / education / location per job posting
- **Score Calibration Loop** — compares AI axis scores of hired vs rejected candidates and applies suggested weight multipliers to future scoring (`/analytics/pipeline`)
- **AI Explainability** — `/applications/{id}` breaks down every score per axis with strengths, gaps, and red flags
- **Hallucination Guard** — strips parsed claims with no textual evidence in the CV before scoring
- **AI Bias Audit** (`/analytics/bias`) — score-distribution analysis by gender/country/source/job with ≥15pt deviation flagging
- **Post-Interview AI Analysis** — notes/transcript → summary, sentiment, per-axis scores, recommendation
- **AI Evals** — `php artisan ai:eval-cv` precision/recall benchmarking incl. Gulf Arabic CV fixtures

**Recruitment Workflow**
- **Multi-tenant SaaS** — full data isolation per company (`tenant_id` + enforced global scopes)
- **Pipeline Analytics** — funnel conversion, time-to-hire, source quality, per-job hire rates
- **Approval Workflows** — moving to *offered*/*hired* requires sign-off; pending approvals panel with approve/reject
- **Talent Pools & Tags** — color-coded pools (`/tags`), filter + assignment on candidates
- **Bulk Operations** — ZIP CV import (extract → dedup → AI pipeline), bulk stage moves, bulk tagging, bulk reject with decision emails
- **Custom Fields** — tenant-defined candidate fields (text/number/date/long text)
- **Interview Scorecards** — 5-criteria 0–5 ratings + recommendation, mirrored to `human_interview_score`
- **Interview Management** — scheduling, self-scheduling booking portal, automated reminders (24h/1h), `.ics` calendar invites, AI prep notes, Hijri (Umm al-Qura) dates
- **Email Drip** — daily follow-up for invited candidates >3 days without an interview

**Compliance & Governance**
- **PDPL Data Subject Portal** — `/candidate/privacy/{token}`: view data, export JSON, manage consents, request full erasure
- **Audit Trail** — hash-chained append-only logs + searchable viewer (`/audit-logs`)
- **Consent Records** — PDPL/GDPR consent capture with policy versions, IP, user agent
- **Credential Verification** — Iqama/National ID/Passport fields with Qiwa/Elm stub verification workflow
- **Rate Limiting + Honeypot** — public apply endpoint protected (5/IP/tenant/hour + bot trap)

**Gulf Market**
- **HyperPay Billing** — Mada/Visa/Mastercard/Apple Pay hosted checkout (SAR) with HMAC-verified webhook → plan activation; Stripe remains for international cards
- **Job-Board Feeds** — public XML feeds for Bayt.com & Naukrigulf (`/feeds/{tenant}/{board}.xml`) with GCC country detection
- **White-Label Career Portal** — per-tenant logo, brand colors, tagline, custom domain (CNAME), hide-powered-by
- **Bilingual UI** — full Arabic/English with RTL, Hijri dates, Arabic-first defaults

**Platform**
- **Omnichannel Notifications** — WhatsApp Cloud API with automatic email fallback + `communication_logs`
- **REST API (Sanctum)** — programmatic CV upload, candidate listing, semantic job matching
- **Real-time Updates** — Reverb broadcasting → Livewire auto-refresh
- **AI Cost Tracking** — `llm_usage_logs` records tokens, cost, latency per tenant
- **Durable CV Storage** — `CvStorage` abstraction; set `CV_DISK=s3` for S3/R2/Spaces
- **Backups** — `php artisan backup:snapshot` weekly JSON export of 11 core tables

### Architecture

```
app/
├── Livewire/          # UI: Dashboard, Jobs, Candidates, Applications, Interviews,
│                      # Careers, Billing, Settings, AiSettings, Analytics (Pipeline, BiasAudit),
│                      # Audit, Tags, CandidatePrivacy
├── Models/            # Tenant, User, JobPosting, Candidate, JobApplication, Interview,
│                      # Consent, Tag, Approval, CommunicationLog, AuditLog, LlmUsageLog, ...
│   └── Concerns/      # BelongsToTenant trait + TenantScope (global scope)
├── Services/
│   ├── AI/
│   │   ├── LLMGateway.php              # all LLM calls: per-tenant config, fallback, quota, usage logging
│   │   ├── CVTextExtractor.php         # PDF/DOCX/TXT → text (Vision OCR fallback)
│   │   ├── CVParserService.php         # CV → structured profile (Prism structured output)
│   │   ├── HallucinationGuard.php      # strips claims with no CV evidence
│   │   ├── ScoringService.php          # multi-axis weighted scoring + calibration + explainability
│   │   ├── CandidateSearchService.php  # pgvector hybrid semantic search
│   │   └── EmbeddingService            # via LLMGateway
│   ├── Analytics/CalibrationService.php# hired-vs-rejected weight suggestions
│   ├── Billing/HyperPayGateway.php     # OPP hosted checkout + webhook signature verify
│   ├── Credentials/                    # Qiwa/Elm verification stubs
│   ├── Feeds/JobFeedService.php        # Bayt/Naukrigulf XML job feeds
│   └── AuditLogger.php                 # hash-chained append-only audit
├── Jobs/              # ProcessCandidateCV, ScoreApplication, GenerateJobEmbedding,
│                      # SendApplicationInvite, SendInterviewReminders, GenerateInterviewPrep,
│                      # SendCandidateFollowUps
├── Support/           # CvStorage (local/S3), Hijri (Umm al-Qura)
└── Http/Controllers/  # Api/ (Sanctum REST), HyperPayWebhookController, JobFeedController
```

**Pipeline**: `Upload → dedup (cv_hash) → parse → hallucination guard → embed → score → stage → approval? → notify`

### Local Setup

```bash
# 1. Dependencies (one-time)
composer install --ignore-platform-req=ext-pcntl --ignore-platform-req=ext-posix
npm install

# 2. Environment
cp .env.example .env
php artisan key:generate

# 3. Database — PostgreSQL with pgvector (Neon recommended):
#    DB_CONNECTION=pgsql + DB_URL="postgresql://..."
#    Use the DIRECT endpoint, NOT the pooler — Laravel transactions
#    break under PgBouncer transaction pooling.
php artisan migrate --seed

# 4. Assets
npm run build        # or: npm run dev

# 5. Run
php artisan serve                                  # http://localhost:8000
php artisan queue:work --queue=parse,score,embed,notify   # background CV processing
php artisan reverb:start                           # WebSockets (optional)
php artisan schedule:work                          # reminders + retention (optional)
```

**Demo account** after `db:seed`: `admin@demo.com` / `password`

**Public endpoints** (no auth):
- Career portal: `/careers/{tenant-slug}`
- Interview self-booking: `/interview/book/{token}`
- Candidate PDPL portal: `/candidate/privacy/{token}`
- Job-board feeds: `/feeds/{tenant}/bayt.xml`, `/feeds/{tenant}/naukrigulf.xml`
- Payment webhook: `POST /webhooks/hyperpay`

### Database — Neon PostgreSQL + pgvector

1. Create a project on [neon.tech](https://neon.tech) (free tier is enough — pgvector supported)
2. Dashboard → Connect → copy the **direct** connection string (host without `-pooler`)
   ```
   postgresql://USER:PASS@ep-xxxx.c-9.us-east-2.aws.neon.tech/neondb?sslmode=require
   ```
3. In `.env`:
   ```
   DB_CONNECTION=pgsql
   DB_URL="postgresql://..."
   ```
   ⚠️ Do NOT use the pooled endpoint with Laravel — DB transactions fail under
   PgBouncer transaction pooling. Migrations auto-create the `vector` extension
   and HNSW indexes.
4. `php artisan migrate:fresh --seed`

### AI Configuration

```env
AI_PROVIDER=openai            # openai | anthropic | gemini | mistral | groq
AI_MODEL=gpt-4o-mini
AI_FALLBACK_PROVIDER=anthropic
AI_FALLBACK_MODEL=claude-haiku-4-5
AI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

Every LLM call is logged to `llm_usage_logs` (tokens, cost, latency, tenant) — visible in Settings.

### Queues

```bash
# Production (Linux):
php artisan horizon

# Local on Windows (no pcntl):
php artisan queue:work --queue=parse,score,embed,notify
```

Queues are workload-split: `parse` (CV extraction), `score` (AI scoring), `embed` (vectors), `notify` (communications).

### API (Sanctum)

```
POST   /api/v1/candidates              Upload a CV programmatically
GET    /api/v1/candidates              List candidates (paginated, filters)
GET    /api/v1/candidates/{id}         Full parsed profile
DELETE /api/v1/candidates/{id}         Right to erasure (PDPL)
GET    /api/v1/jobs/{id}/matches       Semantic job-candidate matching (pgvector)
GET    /api/v1/matches/search?q=...    Natural-language candidate search
```

### Testing

```bash
php artisan test          # 30/30 passing — tenant isolation, PDPL portal, feeds,
                          # HyperPay webhook, approvals, tags, scorecards, backups
php artisan ai:eval-cv --tenant=demo-corp --dir=storage/evals/cvs   # AI quality benchmark
php artisan backup:snapshot    # JSON export of core tables → storage/app/backups
```

### Deployment — Render

Ready via `Dockerfile` + `render.yaml` Blueprint (live at the demo URL above).

1. Push code to GitHub ✅
2. [dashboard.render.com](https://dashboard.render.com) → **New → Blueprint** → connect the repo
   - Creates the `smart-hr-ai-web` service (free tier, sleeps on inactivity)
   - Free tier uses `QUEUE_CONNECTION=sync` — CV processing runs inline.
     For a dedicated worker/scheduler, re-add them in `render.yaml` on paid plans.
3. Set secrets in Render → Environment:
   - `APP_URL` → the service URL
   - `DB_URL` → same Neon string (**direct**, not pooler)
   - `APP_KEY` → copy from the web service if adding worker/scheduler
   - `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` → enables AI parsing/scoring
   - `HYPERPAY_ENTITY_ID` / `HYPERPAY_ACCESS_TOKEN` / `HYPERPAY_SIGNATURE_SECRET` → Mada/cards billing (SAR)
   - `CV_DISK=s3` + `AWS_*` → durable CV storage on S3/R2/Spaces (otherwise files are ephemeral)
   - `STRIPE_*`, `WHATSAPP_*` → when needed
4. Migrations run automatically on boot (`migrate --force` in entrypoint)

**Production notes:**
- Ephemeral filesystem on free tier — set `CV_DISK=s3` + `AWS_*` (S3/R2/Spaces) so CVs survive redeploys; `CvStorage` handles remote reads transparently.
- `BROADCAST_CONNECTION=log` on Render — enable a separate Reverb service for WebSockets.
- `APP_KEY` regenerates on cold starts in the current setup — set a fixed key in env vars to persist sessions.
- Horizon requires the `laravel/horizon` package + Redis (paid plan) — `queue:work` is used on free tier.
- Qiwa/Elm integrations ship as format-validating stubs — live verification needs official partnership API credentials.
- Custom domains for career portals need a CNAME to the app + the domain set under Settings → Career Portal Branding.

### Roadmap

- [ ] Google Meet / Zoom Server-to-Server API integration
- [ ] Live Qiwa/Elm API credentials (stubs ready)
- [ ] Horizon + Redis queue monitoring (needs paid plan)
- [ ] Sentry error tracking (`sentry/sentry-laravel`)
- [ ] SSO/SAML
- [ ] PWA / mobile app, keyboard shortcuts, PDF/Excel report exports
- [ ] Onboarding wizard for new tenants

---

## 🇸🇦 العربية

### العرض المباشر

| | |
|---|---|
| **التطبيق** | https://smart-hr-ai-web.onrender.com |
| **الدخول** | `admin@demo.com` / `password` |
| **بوابة التوظيف** | https://smart-hr-ai-web.onrender.com/careers/demo-corp |
| **التوثيق** | https://github.com/saqrharrash/smartrecruit-ai-docs |

### المميزات

**نواة التوظيف بالذكاء الاصطناعي**
- **خط معالجة CV** — رفع → استخراج نص → Parsing منظم (LLM Structured Output) → Scoring متعدد الأبعاد
- **إعدادات AI لكل شركة** (`/settings/ai`) — كل مستأجر يختار المزود (OpenAI, Anthropic, Gemini, Mistral, Groq, DeepSeek, OpenRouter, xAI, Ollama) والنموذج الأساسي + الاحتياطي + نموذج الـ embeddings + الحصة الشهرية + اختبار اتصال مباشر
- **بحث دلالي** — pgvector embeddings للـ Talent Rediscovery والبحث بلغة طبيعية
- **أوزان تقييم قابلة للضبط** — مهارات / خبرة / تعليم / موقع لكل وظيفة
- **حلقة معايرة الدرجات** — يقارن محاور AI للمعينين vs المرفوضين ويطبق معاملات أوزان مقترحة على التقييمات القادمة (`/analytics/pipeline`)
- **قابلية تفسير AI** — `/applications/{id}` يشرح كل درجة محوراً بمحور مع نقاط القوة والفجوات والعلامات التحذيرية
- **حارس الهلوسة** — يحذف الادعاءات المستخرجة التي لا دليل نصي عليها في الـ CV قبل التقييم
- **تدقيق الانحياز** (`/analytics/bias`) — تحليل توزيع الدرجات حسب الجنس/الدولة/المصدر/الوظيفة مع تنبيه عند انحراف ≥15 نقطة
- **تحليل ما بعد المقابلة** — ملاحظات/نص المقابلة → ملخص + مشاعر + درجات محاور + توصية
- **تقييم AI** — `php artisan ai:eval-cv` لقياس precision/recall مع عينات CV خليجية عربية

**سير عمل التوظيف**
- **SaaS متعدد المستأجرين** — عزل كامل للبيانات بين الشركات (`tenant_id` + global scopes إجبارية)
- **تحليلات خط التوظيف** — تحويل القمع، متوسط وقت التعيين، جودة المصادر، معدلات التعيين لكل وظيفة
- **سير عمل الاعتمادات** — الانتقال إلى *offered*/*hired* يتطلب موافقة؛ لوحة طلبات معلقة مع اعتماد/رفض
- **مجموعات المواهب والوسوم** — مجموعات ملونة (`/tags`) مع فلترة وإسناد على المرشحين
- **عمليات جماعية** — استيراد ZIP للـ CVs (فك → dedup → خط AI)، نقل جماعي للمراحل، وسم جماعي، رفض جماعي مع إيميلات قرار
- **حقول مخصصة** — حقول مرشحين يعرّفها كل tenant (نص/رقم/تاريخ/نص طويل)
- **بطاقات تقييم المقابلات** — 5 معايير بتقييم 0–5 + توصية، تنعكس على `human_interview_score`
- **إدارة المقابلات** — جدولة + بوابة حجز ذاتي + تذكيرات آلية (24س/1س) + مرفق `.ics` + ملاحظات تحضير AI + تواريخ هجرية (أم القرى)
- **تسلسل بريد المتابعة** — متابعة يومية للمدعوين منذ +3 أيام بدون مقابلة

**الامتثال والحوكمة**
- **بوابة PDPL للمرشح** — `/candidate/privacy/{token}`: عرض البيانات، تصدير JSON، إدارة الموافقات، طلب المحو الكامل
- **سجل تدقيق** — logs متسلسلة بـ hash + عارض قابل للبحث (`/audit-logs`)
- **سجلات الموافقة** — التقاط موافقة PDPL/GDPR مع إصدارات السياسة وIP وuser agent
- **التحقق من المؤهلات** — حقول إقامة/هوية وطنية/جواز مع سير عمل تحقق Qiwa/Elm (stubs)
- **حد معدل + honeypot** — حماية بوابة التقديم العامة (5/IP/tenant/ساعة + فخ روبوتات)

**السوق الخليجي**
- **فوترة HyperPay** — دفع مدى/فيزا/ماستركارد/Apple Pay مستضاف (SAR) مع webhook موقّع HMAC → تفعيل الخطة؛ Stripe للبطاقات الدولية
- **خلاصات الوظائف** — XML feeds عامة لـ Bayt.com وNaukrigulf (`/feeds/{tenant}/{board}.xml`) مع كشف الدولة خليجياً
- **بوابة توظيف بعلامة بيضاء** — شعار وألوان وشعار نصي ودومين مخصص (CNAME) وإخفاء Powered by لكل شركة
- **واجهة ثنائية اللغة** — عربي/إنجليزي كامل مع RTL وتواريخ هجرية وافتراضي عربي

**المنصة**
- **إشعارات متعددة القنوات** — WhatsApp Cloud API مع fallback تلقائي للبريد + `communication_logs`
- **REST API (Sanctum)** — رفع CV برمجياً، قائمة مرشحين، مطابقة دلالية مع الوظائف
- **تحديثات لحظية** — بث Reverb → تحديث Livewire تلقائي
- **تتبع تكلفة AI** — `llm_usage_logs` تسجل tokens والتكلفة وزمن الاستجابة لكل مستأجر
- **تخزين CV دائم** — `CvStorage` abstraction؛ اضبط `CV_DISK=s3` لـ S3/R2/Spaces
- **نسخ احتياطي** — `php artisan backup:snapshot` تصدير JSON أسبوعي لـ 11 جدول أساسي

### المعمارية

```
app/
├── Livewire/          # واجهة: Dashboard, Jobs, Candidates, Applications, Interviews,
│                      # Careers, Billing, Settings, AiSettings, Analytics (Pipeline, BiasAudit),
│                      # Audit, Tags, CandidatePrivacy
├── Models/            # Tenant, User, JobPosting, Candidate, JobApplication, Interview,
│                      # Consent, Tag, Approval, CommunicationLog, AuditLog, LlmUsageLog, ...
│   └── Concerns/      # BelongsToTenant trait + TenantScope (global scope)
├── Services/
│   ├── AI/
│   │   ├── LLMGateway.php              # كل استدعاءات LLM: إعدادات لكل مستأجر + fallback + quota + usage
│   │   ├── CVTextExtractor.php         # PDF/DOCX/TXT → نص (Vision OCR fallback)
│   │   ├── CVParserService.php         # CV → ملف منظم (Prism structured output)
│   │   ├── HallucinationGuard.php      # حذف الادعاءات بلا دليل في الـ CV
│   │   ├── ScoringService.php          # تقييم متعدد الأبعاد + معايرة + قابلية تفسير
│   │   ├── CandidateSearchService.php  # بحث دلالي هجين عبر pgvector
│   │   └── EmbeddingService            # عبر LLMGateway
│   ├── Analytics/CalibrationService.php# اقتراحات أوزان من بيانات التعيين/الرفض
│   ├── Billing/HyperPayGateway.php     # دفع مستضاف OPP + تحقق توقيع webhook
│   ├── Credentials/                    # stubs تحقق Qiwa/Elm
│   ├── Feeds/JobFeedService.php        # خلاصات وظائف Bayt/Naukrigulf XML
│   └── AuditLogger.php                 # تدقيق متسلسل append-only
├── Jobs/              # ProcessCandidateCV, ScoreApplication, GenerateJobEmbedding,
│                      # SendApplicationInvite, SendInterviewReminders, GenerateInterviewPrep,
│                      # SendCandidateFollowUps
├── Support/           # CvStorage (محلي/S3), Hijri (أم القرى)
└── Http/Controllers/  # Api/ (REST Sanctum), HyperPayWebhookController, JobFeedController
```

**خط المعالجة**: `رفع → منع تكرار (cv_hash) → تحليل → حارس هلوسة → embeddings → تقييم → مرحلة → اعتماد؟ → إشعار`

**نقاط عامة** (بدون تسجيل):
- بوابة التوظيف: `/careers/{tenant-slug}`
- حجز المقابلة الذاتي: `/interview/book/{token}`
- بوابة خصوصية PDPL: `/candidate/privacy/{token}`
- خلاصات الوظائف: `/feeds/{tenant}/bayt.xml` و`/feeds/{tenant}/naukrigulf.xml`
- webhook الدفع: `POST /webhooks/hyperpay`

### التشغيل المحلي

```bash
# 1. التبعيات (مرة واحدة)
composer install --ignore-platform-req=ext-pcntl --ignore-platform-req=ext-posix
npm install

# 2. البيئة
cp .env.example .env
php artisan key:generate

# 3. قاعدة البيانات — PostgreSQL مع pgvector (Neon موصى به):
#    DB_CONNECTION=pgsql + DB_URL="postgresql://..."
#    استخدم الـ DIRECT endpoint وليس الـ pooler — معاملات Laravel
#    تتعطل عبر PgBouncer transaction pooling.
php artisan migrate --seed

# 4. الأصول
npm run build        # أو: npm run dev

# 5. التشغيل
php artisan serve                                  # http://localhost:8000
php artisan queue:work --queue=parse,score,embed,notify   # معالجة CVs في الخلفية
php artisan reverb:start                           # WebSockets (اختياري)
php artisan schedule:work                          # تذكيرات + احتفاظ (اختياري)
```

**حساب تجريبي** بعد `db:seed`: `admin@demo.com` / `password`

### قاعدة البيانات — Neon PostgreSQL + pgvector

1. أنشئ مشروعاً على [neon.tech](https://neon.tech) (الخطة المجانية كافية — pgvector مدعوم)
2. من Dashboard → Connect انسخ **direct** connection string (host بدون `-pooler`)
   ```
   postgresql://USER:PASS@ep-xxxx.c-9.us-east-2.aws.neon.tech/neondb?sslmode=require
   ```
3. في `.env`:
   ```
   DB_CONNECTION=pgsql
   DB_URL="postgresql://..."
   ```
   ⚠️ لا تستخدم الـ pooled endpoint مع Laravel — المعاملات تتعطل عبر
   PgBouncer transaction pooling. الـ migrations تنشئ `vector` extension
   وفهارس HNSW تلقائياً.
4. `php artisan migrate:fresh --seed`

### إعداد الذكاء الاصطناعي

```env
AI_PROVIDER=openai            # openai | anthropic | gemini | mistral | groq
AI_MODEL=gpt-4o-mini
AI_FALLBACK_PROVIDER=anthropic
AI_FALLBACK_MODEL=claude-haiku-4-5
AI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

كل استدعاء LLM يُسجَّل في `llm_usage_logs` (tokens, cost, latency, tenant) — ظاهر في صفحة Settings.

### الـ Queues

```bash
# الإنتاج (Linux):
php artisan horizon

# محلياً على Windows (بدون pcntl):
php artisan queue:work --queue=parse,score,embed,notify
```

الـ Queues مقسمة حسب الـ workload: `parse` (استخراج CV)، `score` (تقييم AI)، `embed` (vectors)، `notify` (اتصالات).

### API (Sanctum)

```
POST   /api/v1/candidates              رفع CV برمجياً
GET    /api/v1/candidates              قائمة المرشحين (pagination + filters)
GET    /api/v1/candidates/{id}         الملف الكامل المحلل
DELETE /api/v1/candidates/{id}         الحق في المحو (PDPL)
GET    /api/v1/jobs/{id}/matches       مطابقة دلالية وظيفة↔مرشح (pgvector)
GET    /api/v1/matches/search?q=...    بحث دلالي بلغة طبيعية
```

### الاختبارات

```bash
php artisan test          # 30/30 ناجحة — عزل المستأجرين، بوابة PDPL، الخلاصات،
                          # webhook الدفع، الاعتمادات، الوسوم، بطاقات التقييم، النسخ
php artisan ai:eval-cv --tenant=demo-corp --dir=storage/evals/cvs   # تقييم جودة AI
php artisan backup:snapshot    # تصدير JSON للجداول الأساسية → storage/app/backups
```

### النشر على Render

جاهز عبر `Dockerfile` + `render.yaml` Blueprint (مباشر على رابط العرض أعلاه).

1. ادفع الكود إلى GitHub ✅
2. [dashboard.render.com](https://dashboard.render.com) → **New → Blueprint** → اربط المستودع
   - ينشئ خدمة `smart-hr-ai-web` (free tier، ينام بعد خمول)
   - النسخة المجانية تستخدم `QUEUE_CONNECTION=sync` — معالجة CVs تتم داخل الطلب.
     لإضافة worker/scheduler مخصصين أعدهما في `render.yaml` على الخطط المدفوعة.
3. عيّن المتغيرات السرية في Render → Environment:
   - `APP_URL` → رابط الخدمة
   - `DB_URL` → نفس رابط Neon (**direct** وليس pooler)
   - `APP_KEY` → انسخه من خدمة الويب عند إضافة worker/scheduler
   - `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` → لتفعيل parsing/scoring
   - `HYPERPAY_ENTITY_ID` / `HYPERPAY_ACCESS_TOKEN` / `HYPERPAY_SIGNATURE_SECRET` → فوترة مدى/بطاقات (SAR)
   - `CV_DISK=s3` + `AWS_*` → تخزين CV دائم على S3/R2/Spaces (وإلا الملفات مؤقتة)
   - `STRIPE_*`, `WHATSAPP_*` → عند الحاجة
4. الـ migrations تعمل تلقائياً عند الإقلاع (`migrate --force` في entrypoint)

**ملاحظات إنتاجية:**
- نظام ملفات مؤقت في الخطة المجانية — اضبط `CV_DISK=s3` + `AWS_*` (S3/R2/Spaces) لتخزين CVs دائم؛ `CvStorage` يتعامل مع الأقراص البعيدة شفافة.
- `BROADCAST_CONNECTION=log` على Render — فعّل خدمة Reverb منفصلة للـ WebSockets.
- `APP_KEY` يتجدد عند cold starts حالياً — عيّن مفتاحاً ثابتاً في env vars لاستمرارية الجلسات.
- Horizon يحتاج حزمة `laravel/horizon` + Redis (خطة مدفوعة) — نستخدم `queue:work` على الخطة المجانية.
- تكاملات Qiwa/Elm تعمل كـ stubs تتحقق من الصيغة — التحقق الفعلي يحتاج بيانات اعتماد API رسمية.
- الدومينات المخصصة لبوابات التوظيف تحتاج CNAME للتطبيق + الدومين في الإعدادات ← هوية بوابة التوظيف.

### خارطة الطريق

- [ ] Google Meet / Zoom Server-to-Server API
- [ ] بيانات اعتماد Qiwa/Elm API الفعلية (الـ stubs جاهزة)
- [ ] Horizon + Redis لمراقبة الطوابير (يحتاج خطة مدفوعة)
- [ ] Sentry لتتبع الأخطاء (`sentry/sentry-laravel`)
- [ ] SSO/SAML
- [ ] PWA / تطبيق جوال، اختصارات لوحة المفاتيح، تصدير PDF/Excel
- [ ] معالج إعداد أولي للمستأجرين الجدد


---

<div dir="rtl">

## 🔗 المعرض الرقمي الكامل

هذا المشروع جزء من معرض **صقر هراش** للأنظمة الرقمية — استعرض المزيد من الأنظمة والمشاريع مع صور تفصيلية وروابط تجريبية:

**[srhdeveloper.vercel.app — معرض الأنظمة الرقمية](https://srhdeveloper.vercel.app)**

</div>
