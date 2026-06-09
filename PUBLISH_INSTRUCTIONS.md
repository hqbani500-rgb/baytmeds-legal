# PUBLISH_INSTRUCTIONS — baytmeds-legal (GitHub Pages)

خطوات النشر اليدوية (ينفّذها المالك).

## 1) إنشاء repository جديد في GitHub
- الاسم: **`baytmeds-legal`**
- الحساب: `hqbani500-rgb`
- عام (Public) — مطلوب لـ GitHub Pages المجاني.

## 2) رفع الملفات
ارفع هذه الملفات إلى جذر المستودع (root):
- `privacy.html`
- `support.html`
- `README.md`

**عبر الطرفية (مرجعي):**
```
cd ~/Desktop/baytmeds-legal
git init
git add privacy.html support.html README.md
git commit -m "Add BaytMeds legal pages"
git branch -M main
git remote add origin https://github.com/hqbani500-rgb/baytmeds-legal.git
git push -u origin main
```
> ملاحظة: لا ترفع `PUBLISH_INSTRUCTIONS.md` إن لم ترغب (اختياري — لا يؤثر على الروابط).

## 3) تفعيل GitHub Pages
- في المستودع: **Settings ▸ Pages**
- **Deploy from branch ▸ Branch: `main` ▸ Folder: `/ (root)`** ▸ Save.
- انتظر دقيقة حتى يُبنى الموقع.

## 4) اختبار الروابط
افتح وتأكد أنهما يعملان:
- https://hqbani500-rgb.github.io/baytmeds-legal/privacy.html
- https://hqbani500-rgb.github.io/baytmeds-legal/support.html

## 5) بعد النجاح
أدخل هذين الرابطين في App Store Connect (Privacy Policy URL + Support URL) كما في `APP_STORE_CONNECT_SETUP_1_2.md`.
