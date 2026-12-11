# SmartRecruit AI

> **Live Demo**: https://smart-hr-ai-web.onrender.com — `admin@demo.com` / `password`
>
> **Careers Portal**: https://smart-hr-ai-web.onrender.com/careers/demo-corp

منصة SaaS ذكية لتتبع المتقدمين (ATS) تعمل بالذكاء الاصطناعي — مبنية بـ **Laravel 13 + PHP 8.4 + PostgreSQL/pgvector + Livewire 4**.

## المميزات

- **Multi-tenant SaaS**: عزل كامل للبيانات بين الشركات (`tenant_id` + global scopes إجبارية)
- **AI CV Pipeline**: رفع → استخراج نص → Parsing منظم (LLM Structured Output) → Scoring متعدد الأبعاد
- **Semantic Search**: pgvector embeddings للـ Talent Rediscovery والبحث الدلالي
- **Multi-axis Scoring**: أوزان قابلة للضبط لكل وظيفة (skills/experience/education/location)
- **AI Explainability**: كل قرار scoring موثق بـ breakdown + summary + recommendation
- **Interview Management**: جدولة + self-scheduling + reminders
- **AI Cost Tracking**: `llm_usage_logs` — تكلفة وtokens لكل مستأجر
- **Compliance**: Audit logs بسلسلة hash، Consent records (PDPL/GDPR)، Data retention
- **Omnichannel**: Email/WhatsApp-ready communication logs

## المعمارية

```
app/
├── Livewire/          # UI components (Dashboard, Jobs, Candidates, Applications, Interviews, Settings)
├── Models/            # Tenant, User, JobPosting, Candidate, JobApplication, Interview, ...
│   └── Concerns/      # BelongsToTenant trait + TenantScope (global scope)
├── Services/
│   ├── AI/
│   │   ├── LLMGateway.php          # كل استدعاءات LLM: fallback + quota + usage logging
│   │   ├── CVTextExtractor.php     # PDF/DOCX/TXT → نص (Vision OCR fallback)
│   │   ├── CVParserService.php     # CV → structured profile (Prism structured output)
│   │   ├── ScoringService.php      # multi-axis weighted scoring + explainability
│   │   ├── CandidateSearchService.php  # pgvector hybrid search
│   │   └── EmbeddingService (via LLMGateway)
│   └── AuditLogger.php             # hash-chained append-only audit
└── Jobs/              # ProcessCandidateCV, ScoreApplication, GenerateJobEmbedding, SendApplicationInvite, SendInterviewReminders
```

## التشغيل المحلي

```bash
# 1. Dependencies (مطلوبة مرة واحدة)
composer install --ignore-platform-req=ext-pcntl --ignore-platform-req=ext-posix
npm install

# 2. Environment
cp .env.example .env
php artisan key:generate

# 3. Database — PostgreSQL (Neon) مع pgvector:
#    DB_CONNECTION=pgsql + DB_URL="postgresql://..."
#    ملاحظة: استخدم الـ DIRECT endpoint وليس الـ pooler — Laravel transactions
#    تتعارض مع PgBouncer transaction pooling.
php artisan migrate --seed

# 4. Build assets
npm run build   # أو npm run dev

# 5. Run
php artisan serve          # http://localhost:8000
php artisan queue:work     # معالجة الـ CVs في الخلفية (بديل Horizon محلياً — pcntl غير متوفر على Windows)
php artisan reverb:start   # WebSockets (اختياري)
```

### حساب تجريبي
بعد `db:seed`: `admin@demo.com` / `password`

## Database Setup — Neon PostgreSQL + pgvector

1. أنشئ مشروعاً على [neon.tech](https://neon.tech) (Free tier كافٍ — يدعم pgvector)
2. من Dashboard → Connect خذ الـ **direct connection string** (بدون `-pooler` في الـ host)
   ```
   postgresql://USER:PASS@ep-xxxx.c-9.us-east-2.aws.neon.tech/neondb?sslmode=require
   ```
3. في `.env`:
   ```
   DB_CONNECTION=pgsql
   DB_URL="postgresql://..."
   ```
   ⚠️ لا تستخدم الـ pooled endpoint مع Laravel — معاملات قاعدة البيانات (transactions)
   تتعطل عبر PgBouncer transaction pooling. الـ migrations تنشئ `vector`
   extension و HNSW indexes تلقائياً.
4. `php artisan migrate:fresh --seed`

## AI Configuration

```env
AI_PROVIDER=openai            # openai | anthropic | gemini | mistral | groq
AI_MODEL=gpt-4o-mini
AI_FALLBACK_PROVIDER=anthropic
AI_FALLBACK_MODEL=claude-haiku-4-5
AI_EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

كل استدعاء LLM يُسجَّل في `llm_usage_logs` (tokens, cost, latency, tenant) — راجع صفحة Settings.

## Queue Workers (Horizon)

```bash
# الإنتاج (Linux):
php artisan horizon

# محلياً على Windows (بدون pcntl):
php artisan queue:work --queue=parse,score,embed,notify
```

الـ Queues مقسمة حسب الـ workload: `parse` (CV extraction)، `score` (AI scoring)، `embed` (vectors)، `notify` (communications).

## الاختبارات

```bash
php artisan test
```

## ملاحظات Windows

- `ext-pcntl` و `ext-posix` غير متوفرة على Windows → ثبّت الحزم بـ `--ignore-platform-req`، واستخدم `queue:work` بدلاً من `horizon` محلياً.
- spatie/pdf-to-text يحتاج `poppler` على Windows (اختياري — DOCX/TXT يعملان بدونها).

## Phase 2 — تم تنفيذه ✅

- [x] Public career portal: `/careers/{tenant-slug}` — عرض الوظائف + تقديم CV مع consent (PDPL)
- [x] Self-scheduling booking portal: `/interview/book/{token}` — 14 يوم × slots + meeting link + AI prep
- [x] WhatsApp Cloud API service + Email fallback + `communication_logs`
- [x] Interview invitations via Mailables + `.ics` calendar attachment
- [x] Interview reminders (24h/1h) عبر Scheduler
- [x] Stripe billing (Cashier) + خطط Starter/Pro/Enterprise — dev mode بدون مفاتيح
- [x] AI Evals: `php artisan ai:eval-cv --tenant=slug --dir=storage/evals/cvs`
- [x] REST API (Sanctum): `POST /api/v1/candidates`, `GET /api/v1/jobs/{id}/matches`, `GET /api/v1/matches/search`
- [x] Real-time updates: Reverb broadcast → Livewire auto-refresh
- [x] Candidate profile page + PDPL consent management

## النشر على Render

المشروع جاهز للنشر عبر Docker (`Dockerfile` + `render.yaml` blueprint):

### الخطوات

1. ادفع الكود إلى GitHub (تم ✅)
2. في [dashboard.render.com](https://dashboard.render.com) → **New → Blueprint** → اربط المستودع
   - Render سيقرأ `render.yaml` وينشئ خدمة `smart-hr-ai-web` (free tier، ينام بعد خمول)
   - ملاحظة: النسخة المجانية تستخدم `QUEUE_CONNECTION=sync` — معالجة الـ CVs تتم فوراً
     أثناء الطلب. لإضافة worker/scheduler لاحقاً أعدهما في `render.yaml` بخطط مدفوعة.
3. عيّن المتغيرات السرية في لوحة Render:
   - `APP_URL` → رابط الخدمة بعد إنشائها
   - `DB_URL` → نفس رابط Neon (`postgresql://...` — استخدم **direct** وليس pooler)
   - `APP_KEY` للـ worker/scheduler → انسخه من خدمة الويب (نفس المفتاح!)
   - `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` — لتفعيل الـ AI parsing/scoring
   - `STRIPE_*`, `WHATSAPP_*` — عند الحاجة
4. الـ migrations تعمل تلقائياً عند إقلاع خدمة الويب (`migrate --force` في entrypoint)

### ⚠️ ملاحظات مهمة

- **Filesystem مؤقت**: Render لا يوفر تخزيناً دائماً في الخطط المجانية — ملفات الـ CVs المرفوعة ستُفقد عند إعادة النشر. للإنتاج استخدم **Cloudflare R2 / AWS S3** (`FILESYSTEM_DISK=s3`).
- **Queue متزامن**: `QUEUE_CONNECTION=sync` — كل job يعمل داخل الطلب. للـ bulk uploads
  أضف worker service مدفوع + `QUEUE_CONNECTION=database`.
- **Reverb/WebSockets**: غير مُفعّل على Render حالياً (`BROADCAST_CONNECTION=log`). لتفعيله أضف خدمة Reverb منفصلة.
- **Neon free tier**: sufficient للتطوير؛ الإنتاج يحتاج خطة Neon المدفوعة أو خادم PostgreSQL آخر.

## Phase 3 (قادم)

- [ ] Google Meet / Zoom Server-to-Server API حقيقية
- [ ] Stripe webhook → sync plan تلقائي
- [ ] SSO/SAML + White-label career portal
- [ ] Bulk ZIP upload للـ CVs
- [ ] Advanced analytics (time-to-hire, source quality)
- [ ] Multi-language UI كامل (i18n)
