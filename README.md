# TokSave 🚀

> TikTok Video Downloader — No Watermark · Free · Multi-language

---

## للمدير (Admin) — دليل الإطلاق خطوة بخطوة

### المتطلبات
- حساب GitHub (مجاني)
- حساب Vercel (مجاني)
- حساب Supabase (مجاني)
- حساب Cloudflare (مجاني)
- حساب Upstash (مجاني)

---

## الخطوة 1 — رفع الكود على GitHub

1. اذهب إلى [github.com](https://github.com) وسجّل دخول
2. اضغط زر **New repository**
3. اسمه: `toksave` — اضغط **Create repository**
4. حمّل ملفات هذا المجلد كاملاً إلى الـ repository

---

## الخطوة 2 — إنشاء قاعدة البيانات على Supabase

1. اذهب إلى [supabase.com](https://supabase.com) وسجّل حساب مجاني
2. اضغط **New Project** — اسمه `toksave`
3. افتح **SQL Editor** والصق هذا الكود ثم نفّذه:

```sql
CREATE TABLE downloads (
  id BIGSERIAL PRIMARY KEY,
  ip_hash TEXT NOT NULL,
  url_hash TEXT NOT NULL,
  lang TEXT DEFAULT 'en',
  success BOOLEAN DEFAULT true,
  error TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_downloads_created ON downloads(created_at DESC);
ALTER TABLE downloads ENABLE ROW LEVEL SECURITY;
```

4. احفظ هذه المعلومات من **Settings > API**:
   - `Project URL` → هذا هو `SUPABASE_URL`
   - `anon public key` → هذا هو `SUPABASE_ANON_KEY`
   - `service_role key` → هذا هو `SUPABASE_SERVICE_ROLE_KEY`

---

## الخطوة 3 — إنشاء Rate Limiter على Upstash

1. اذهب إلى [upstash.com](https://upstash.com) وسجّل حساب مجاني
2. اضغط **Create Database** — اسمه `toksave-ratelimit`
3. اختر المنطقة الأقرب لجمهورك
4. احفظ:
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`

---

## الخطوة 4 — النشر على Vercel

1. اذهب إلى [vercel.com](https://vercel.com) وسجّل بحساب GitHub
2. اضغط **Add New Project** → اختر repository الـ `toksave`
3. قبل النشر، اضغط **Environment Variables** وأضف:

| Variable | Value |
|----------|-------|
| `NEXT_PUBLIC_APP_URL` | `https://toksave.vercel.app` |
| `NEXT_PUBLIC_APP_NAME` | `TokSave` |
| `NEXT_PUBLIC_SUPABASE_URL` | من الخطوة 2 |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | من الخطوة 2 |
| `SUPABASE_SERVICE_ROLE_KEY` | من الخطوة 2 |
| `UPSTASH_REDIS_REST_URL` | من الخطوة 3 |
| `UPSTASH_REDIS_REST_TOKEN` | من الخطوة 3 |
| `COBALT_API_URL` | `https://api.cobalt.tools` |

4. اضغط **Deploy** — انتظر 2-3 دقائق
5. الموقع شغّال على `toksave.vercel.app` 🎉

---

## الخطوة 5 — إعداد Cloudflare (حماية + سرعة)

1. اذهب إلى [cloudflare.com](https://cloudflare.com) وسجّل حساب مجاني
2. عندما تشتري دومين، أضفه هنا
3. في **DNS Settings**، أضف CNAME يشير لـ `cname.vercel-dns.com`
4. في **Speed > Optimization**: فعّل Auto Minify و Brotli
5. في **Security**: اختر Security Level = Medium

---

## الخطوة 6 — إضافة Google AdSense (ربح)

1. اذهب إلى [adsense.google.com](https://adsense.google.com)
2. أضف موقعك وانتظر الموافقة (3-14 يوم)
3. بعد الموافقة، أضف ID في Environment Variables:
   `NEXT_PUBLIC_ADSENSE_ID` = `ca-pub-XXXXXXXX`

---

## هيكل الملفات

```
toksave/
├── src/
│   ├── app/
│   │   ├── [lang]/
│   │   │   └── page.tsx          ← الصفحة الرئيسية
│   │   ├── api/
│   │   │   ├── download/route.ts ← API التحميل
│   │   │   ├── sitemap/route.ts  ← SEO Sitemap
│   │   │   └── robots/route.ts   ← SEO Robots
│   │   ├── components/
│   │   │   └── ui/Downloader.tsx ← أداة التحميل
│   │   ├── globals.css
│   │   └── layout.tsx
│   ├── lib/
│   │   ├── downloader.ts         ← محرك التحميل
│   │   ├── ratelimit.ts          ← حماية من الإساءة
│   │   └── supabase.ts           ← قاعدة البيانات
│   ├── middleware.ts              ← توجيه اللغات
│   └── i18n.ts
├── messages/
│   ├── en.json                   ← نصوص إنجليزي
│   └── ar.json                   ← نصوص عربي
├── .env.example                  ← نسخه إلى .env.local
├── next.config.js
├── tailwind.config.ts
└── vercel.json
```

---

## إضافة لغة جديدة

1. انسخ `messages/en.json` إلى `messages/XX.json` (مثال: `es.json` للإسباني)
2. ترجم كل النصوص
3. أضف اللغة في `src/middleware.ts` في قائمة `locales`
4. انشر من جديد على Vercel

---

## مشاكل شائعة

**الموقع لا يعمل:** تحقق من Environment Variables في Vercel

**التحميل فاشل:** تحقق من أن `COBALT_API_URL` صحيح

**Rate limit سريع جداً:** غيّر `10` في `src/lib/ratelimit.ts` إلى رقم أكبر

---

## التكلفة الشهرية الحالية: $0 ✅

| الخدمة | الخطة | التكلفة |
|--------|-------|---------|
| Vercel | Hobby | مجاني |
| Supabase | Free | مجاني |
| Cloudflare | Free | مجاني |
| Upstash | Free | مجاني |
| Cobalt API | Public | مجاني |

---

*Built with Next.js 14 · Tailwind CSS · Supabase · Cloudflare · Vercel*
