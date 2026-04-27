# SOE Software Store — متجر البرمجيات

## الرفع على Railway (مجاناً — 5 دقائق فقط)

### الخطوة 1: ارفع على GitHub
1. افتح https://github.com على الموبايل
2. اضغط **+** ثم **New repository**
3. الاسم: `soe-store` ثم **Create**
4. اضغط **uploading an existing file**
5. ارفع **جميع الملفات** من هذا الـ ZIP
6. اضغط **Commit changes**

### الخطوة 2: انشر على Railway
1. افتح https://railway.app
2. سجّل بحساب GitHub
3. اضغط **New Project** ← **Deploy from GitHub repo**
4. اختر `soe-store`
5. اضغط **Add Plugin** ← **MySQL** (قاعدة البيانات مجانية)
6. اضغط **Variables** وأضف:
   ```
   JWT_SECRET = اكتب اي نص طويل هنا مثلا 50 حرف عشوائي
   NODE_ENV = production
   ```
7. اضغط **Deploy** ✅

### الموقع يشتغل تلقائياً!
- Railway سيعطيك رابط مثل: `https://soe-store-production.up.railway.app`
- لوحة التحكم: `https://your-link.railway.app/admin`
- بيانات الدخول: `admin@soe.com` / `Admin123!`

---

## إضافة البريد الإلكتروني (اختياري)

لإرسال مفاتيح الرخص تلقائياً بالبريد:
1. في Railway → Variables أضف:
   ```
   SMTP_USER = your@gmail.com
   SMTP_PASS = your_gmail_app_password
   ```
2. للحصول على Gmail App Password:
   - اذهب لـ Google Account → Security → 2FA → App Passwords
   - أنشئ كلمة مرور لـ "Mail"

## إضافة الدفع موياسر (اختياري)
```
MOYASAR_SECRET_KEY = sk_live_xxx
MOYASAR_PUBLISHABLE_KEY = pk_live_xxx
MOYASAR_LIVE_MODE = true
```
