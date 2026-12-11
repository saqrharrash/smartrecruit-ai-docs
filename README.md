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

- **Multi-tenant SaaS** — full data isolation per company (`tenant_id` + enforced global scopes)
- **AI CV Pipeline** — upload → text extraction → structured LLM parsing → multi-axis scoring
- **Semantic Search** — pgvector embeddings for talent rediscovery & natural-language candidate search
- **Configurable Scoring Weights** — skills / experience / education / location per job posting
- **AI Explainability** — every score includes a breakdown, summary, and recommendation
- **Interview Management** — scheduling, self-scheduling booking portal, automated reminders (24h/1h), `.ics` calendar invites, AI interview prep notes
- **Omnichannel Notifications** — WhatsApp Cloud API with automatic email fallback + `communication_logs`
- **Public Career Portal** — `/careers/{tenant-slug}` with PDPL consent capture on application
- **Billing (Stripe Cashier)** — Starter / Pro / Enterprise plans with per-plan AI quotas
- **REST API (Sanctum)** — programmatic CV upload, candidate listing, semantic job matching
- **Real-time Updates** — Reverb broadcasting → Livewire auto-refresh on scoring/parsing events
- **Bilingual UI** — full Arabic/English with RTL support (`/locale/{locale}` switcher)
- **Compliance** — hash-chained audit logs, consent records (PDPL/GDPR), data retention policies
- **AI Cost Tracking** — `llm_usage_logs` records tokens, cost, latency per tenant
- **AI Evals** — `php artisan ai:eval-cv` precision/recall benchmarking for CV parsing

### Architecture

```
app/
├── Livewire/          # UI: Dashboard, Jobs, Candidates, Applications, Interviews, Careers, Billing, Settings
├── Models/            # Tenant, User, JobPosting, Candidate, JobApplication, Interview, ...
│   └── Concerns/      # BelongsToTenant trait + TenantScope (global scope)
├── Services/
│   ├── AI/
│   │   ├── LLMGateway.php              # all LLM calls: fallback chain + quota + usage logging
│   │   ├── CVTextExtractor.php         # PDF/DOCX/TXT → text (Vision OCR fallback)
│   │   ├── CVParserService.php         # CV → structured profile (Prism structured output)
│   │   ├── ScoringService.php          # multi-axis weighted scoring + explainability
│   │   ├── CandidateSearchService.php  # pgvector hybrid semantic search
│   │   └── EmbeddingService            # via LLMGateway
│   └── AuditLogger.php                 # hash-chained append-only audit
├── Jobs/              # ProcessCandidateCV, ScoreApplication, GenerateJobEmbedding,
│                      # SendApplicationInvite, SendInterviewReminders, GenerateInterviewPrep
└── Http/Controllers/Api/  # Sanctum-protected REST API v1
```

**Pipeline**: `Upload → dedup (cv_hash) → parse → embed → score → stage transition → notify`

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
php artisan test          # 8/8 passing — includes tenant isolation coverage
php artisan ai:eval-cv --tenant=demo-corp --dir=storage/evals/cvs   # AI quality benchmark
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
   - `STRIPE_*`, `WHATSAPP_*` → when needed
4. Migrations run automatically on boot (`migrate --force` in entrypoint)

**Production notes:**
- Ephemeral filesystem on free tier — CV uploads are lost on redeploy. Use **Cloudflare R2 / AWS S3** (`FILESYSTEM_DISK=s3`).
- `BROADCAST_CONNECTION=log` on Render — enable a separate Reverb service for WebSockets.
- `APP_KEY` regenerates on cold starts in the current setup — set a fixed key in env vars to persist sessions.

### Roadmap

- [ ] Google Meet / Zoom Server-to-Server API integration
- [ ] Stripe webhook → automatic plan sync
- [ ] SSO/SAML + white-label career portals
- [ ] Bulk ZIP CV upload
- [ ] Advanced analytics (time-to-hire, source quality)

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

- **SaaS متعدد المستأجرين** — عزل كامل للبيانات بين الشركات (`tenant_id` + global scopes إجبارية)
- **خط معالجة CV بالذكاء الاصطناعي** — رفع → استخراج نص → Parsing منظم (LLM Structured Output) → Scoring متعدد الأبعاد
- **بحث دلالي** — pgvector embeddings للـ Talent Rediscovery والبحث بلغة طبيعية
- **أوزان تقييم قابلة للضبط** — مهارات / خبرة / تعليم / موقع لكل وظيفة
- **قابلية تفسير AI** — كل درجة موثقة بـ breakdown + summary + recommendation
- **إدارة المقابلات** — جدولة + بوابة حجز ذاتي + تذكيرات آلية (24س/1س) + مرفق `.ics` + ملاحظات تحضير AI
- **إشعارات متعددة القنوات** — WhatsApp Cloud API مع fallback تلقائي للبريد + `communication_logs`
- **بوابة توظيف عامة** — `/careers/{tenant-slug}` مع تسجيل موافقة PDPL عند التقديم
- **فوترة (Stripe Cashier)** — خطط Starter / Pro / Enterprise مع حصص AI لكل خطة
- **REST API (Sanctum)** — رفع CV برمجياً، قائمة مرشحين، مطابقة دلالية مع الوظائف
- **تحديثات لحظية** — بث Reverb → تحديث Livewire تلقائي عند التقييم/التحليل
- **واجهة ثنائية اللغة** — عربي/إنجليزي كامل مع دعم RTL (`/locale/{locale}`)
- **امتثال** — سجلات تدقيق متسلسلة بـ hash، سجلات موافقة (PDPL/GDPR)، سياسات الاحتفاظ بالبيانات
- **تتبع تكلفة AI** — `llm_usage_logs` تسجل tokens والتكلفة وزمن الاستجابة لكل مستأجر
- **تقييم AI** — `php artisan ai:eval-cv` لقياس precision/recall لاستخراج CV

### المعمارية

```
app/
├── Livewire/          # واجهة: Dashboard, Jobs, Candidates, Applications, Interviews, Careers, Billing, Settings
├── Models/            # Tenant, User, JobPosting, Candidate, JobApplication, Interview, ...
│   └── Concerns/      # BelongsToTenant trait + TenantScope (global scope)
├── Services/
│   ├── AI/
│   │   ├── LLMGateway.php              # كل استدعاءات LLM: fallback + quota + usage logging
│   │   ├── CVTextExtractor.php         # PDF/DOCX/TXT → نص (Vision OCR fallback)
│   │   ├── CVParserService.php         # CV → ملف منظم (Prism structured output)
│   │   ├── ScoringService.php          # تقييم متعدد الأبعاد + قابلية تفسير
│   │   ├── CandidateSearchService.php  # بحث دلالي هجين عبر pgvector
│   │   └── EmbeddingService            # عبر LLMGateway
│   └── AuditLogger.php                 # تدقيق متسلسل append-only
├── Jobs/              # ProcessCandidateCV, ScoreApplication, GenerateJobEmbedding,
│                      # SendApplicationInvite, SendInterviewReminders, GenerateInterviewPrep
└── Http/Controllers/Api/  # REST API v1 محمي بـ Sanctum
```

**خط المعالجة**: `رفع → منع تكرار (cv_hash) → تحليل → embeddings → تقييم → انتقال مرحلة → إشعار`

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
php artisan test          # 8/8 ناجحة — تشمل عزل المستأجرين
php artisan ai:eval-cv --tenant=demo-corp --dir=storage/evals/cvs   # تقييم جودة AI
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
   - `STRIPE_*`, `WHATSAPP_*` → عند الحاجة
4. الـ migrations تعمل تلقائياً عند الإقلاع (`migrate --force` في entrypoint)

**ملاحظات إنتاجية:**
- نظام ملفات مؤقت في الخطة المجانية — ملفات CVs المرفوعة تُفقد عند إعادة النشر. استخدم **Cloudflare R2 / AWS S3** (`FILESYSTEM_DISK=s3`).
- `BROADCAST_CONNECTION=log` على Render — فعّل خدمة Reverb منفصلة للـ WebSockets.
- `APP_KEY` يتجدد عند cold starts حالياً — عيّن مفتاحاً ثابتاً في env vars لاستمرارية الجلسات.

### خارطة الطريق

- [ ] Google Meet / Zoom Server-to-Server API
- [ ] Stripe webhook → مزامنة الخطط تلقائياً
- [ ] SSO/SAML + بوابات توظيف بعلامة بيضاء (white-label)
- [ ] رفع ZIP جماعي للـ CVs
- [ ] تحليلات متقدمة (time-to-hire, source quality)
