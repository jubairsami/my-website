# JUBAIR | جُبَيْر — الموقع الشخصي

موقع شخصي ثنائي اللغة (العربية افتراضيًا + الإنجليزية) لـ **جُبَيْر سامي المصعبي**:
ملف مهني + معرض أعمال + سيرة رقمية.

**التقنيات:** Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Framer Motion · Lenis · Lucide.

---

## 1. التشغيل

> يحتاج Node.js 20 أو أحدث. على هذا الجهاز Node موجود في `~/.local/node/bin`:
> `export PATH=~/.local/node/bin:$PATH`

```bash
npm install          # أول مرة فقط
npm run dev          # بيئة التطوير → http://localhost:3000  (يحوّل تلقائيًا إلى /ar)
npm run build        # بناء نسخة الإنتاج
npm start            # تشغيل نسخة الإنتاج
npm run typecheck    # فحص الأنواع
```

انسخ `.env.example` إلى `.env.local` وعدّل القيم عند الحاجة.

---

## 2. بنية المشروع

```
app/
  [locale]/            ← كل الصفحات تحت /ar و /en
    layout.tsx         ← الخطوط، الاتجاه RTL/LTR، الهيدر، الفوتر، Structured Data
    template.tsx       ← حركة الانتقال بين الصفحات
    page.tsx           ← الرئيسية
    about/ experience/ work/ work/[slug]/ capabilities/ education/ contact/
    admin/             ← صفحة حالة لوحة الإدارة (غير مفعّلة بعد، ومخفية من محركات البحث)
    opengraph-image.tsx← صورة المشاركة الاجتماعية
  api/contact/route.ts ← استقبال نموذج التواصل
  sitemap.ts robots.ts globals.css (نظام التصميم)
components/            ← المكونات القابلة لإعادة الاستخدام
content/               ← ★ كل النصوص والبيانات (هنا تعدّل المحتوى)
  copy.ts              ← نصوص الصفحات والواجهة بالعربية والإنجليزية
  site.ts              ← الاسم، بيانات التواصل، روابط التنقل
  projects.ts          ← المشاريع ودراسات الحالة
  experience.ts        ← الخبرات
  capabilities.ts      ← المهارات
  education.ts         ← المؤهل والشهادات
  status.ts            ← نظام حالات المصداقية
lib/                   ← أدوات: اللغات، الميتاداتا، التحقق من النموذج
supabase/schema.sql    ← مخطط قاعدة البيانات للوحة الإدارة القادمة
docs/                  ← التقارير والخطط
public/                ← الصور والأيقونات
```

---

## 3. تعديل المحتوى

كل نص في الموقع مكتوب بالشكل `{ ar: "…", en: "…" }`. لا توجد نصوص داخل المكونات.

### بيانات التواصل
في `content/site.ts` املأ `value` و`href`:
```ts
{ id: "email", label: {...}, value: "name@domain.com", href: "mailto:name@domain.com" },
{ id: "linkedin", label: {...}, value: "linkedin.com/in/…", href: "https://linkedin.com/in/…" },
```
أي قناة فارغة تظهر «يُضاف لاحقًا»، وتظهر القنوات المملوءة تلقائيًا في الفوتر.

### إضافة مشروع جديد
1. افتح `content/projects.ts`.
2. انسخ كائن مشروع موجود والصقه في المصفوفة.
3. غيّر `slug` (بالإنجليزية، بدون مسافات) — تُنشأ الصفحة تلقائيًا على `/ar/work/<slug>` و`/en/work/<slug>`.
4. اختر `status`: `experience` | `delivered` | `in-progress` | `interest` | `needs-docs`.
5. الصور: ضعها في `public/projects/<slug>/` ثم أضفها في `gallery`:
   ```ts
   gallery: [{ src: "/projects/eklil/01.jpg", alt: { ar: "واجهة متجر إكليل", en: "Eklil storefront" } }]
   ```
6. `outcomes` و`period`: املأهما فقط ببيانات حقيقية؛ إن تُركا فارغين تظهر خانة «يُضاف لاحقًا».

### إضافة خبرة
`content/experience.ts` — نفس الطريقة. `period` يُكتب باللغتين، مثل `{ ar: "2025 — الآن", en: "2025 — Present" }`.

### إضافة شهادة
1. ضع صورة الشهادة في `public/certificates/`.
2. في `content/education.ts` املأ `title` و`issuer` و`date` و`image` (واختياريًا `verifyUrl`).

### المهارات
`content/capabilities.ts` — لا توجد نسب مئوية. بعد تقييم مهارة أضف `level: "foundation" | "working" | "advanced"` و`evidence`.

---

## 4. نظام الهوية

| الرمز | القيمة | الاستخدام |
|---|---|---|
| Primary Dark | `#191A18` | الخلفية الأساسية |
| Warm Ivory | `#F1EEE6` | النص + الأقسام الفاتحة |
| Electric Lime | `#C9F36A` | لون تمييز محدود (CTA، المؤشر، المعين) |
| Sage | `#8D9483` | حالات ثانوية |
| Muted Grey | `#888A80` | نصوص مساعدة |

- **الخطوط:** Alexandria (عناوين عربية) · IBM Plex Sans Arabic (نصوص عربية) · Space Grotesk (عناوين إنجليزية) · Manrope (نصوص إنجليزية).
- **العنصر البصري:** «المعيّن» مأخوذ من نقاط شعار جُبَيْر العربي، ويتكرر كعلامة في الشعار والمؤشر والقوائم.
- **عنصر الهيرو:** حرف الجيم مرسومًا بخط خارجي، وضمّته تحولت إلى معيّن ليموني — العلامة الصغيرة التي تغيّر صوت الحرف، رمزًا للفكرة.

---

## 5. نموذج التواصل

النموذج يتحقق من المدخلات في المتصفح وفي الخادم. لتفعيل الإرسال الحقيقي ضع في متغيرات البيئة:
```
CONTACT_WEBHOOK_URL=https://hook.make.com/…   # أو Zapier / Formspree / Slack Incoming Webhook
```
بدونه يُظهر النموذج رسالة صريحة بأن الرسالة **لم تُرسل** — لا يوجد تأكيد وهمي.

---

## 6. النشر والاستضافة

**الموصى به: Vercel** (مجاني للمواقع الشخصية ويدعم Next.js مباشرة).
1. ارفع المجلد إلى مستودع GitHub.
2. من vercel.com اختر Import Project ← المستودع.
3. أضف متغيرات البيئة: `NEXT_PUBLIC_SITE_URL` (رابط الموقع النهائي) و`CONTACT_WEBHOOK_URL`.
4. Deploy.

**ربط النطاق لاحقًا:** Vercel ← Project ← Settings ← Domains ← أضف النطاق، ثم أضف سجلات DNS التي يعرضها (A أو CNAME) عند مزوّد النطاق. بعدها حدّث `NEXT_PUBLIC_SITE_URL` وأعد النشر حتى يستخدم Sitemap وOpen Graph الرابط الصحيح.

بدائل: Netlify، أو أي خادم Node عبر `npm run build && npm start`.

راجع أيضًا: `docs/REMAINING.md` (المتطلبات المتبقية)، `docs/TEST-REPORT.md` (تقرير الاختبار)، `docs/ADMIN-PLAN.md` (خطة لوحة الإدارة).
