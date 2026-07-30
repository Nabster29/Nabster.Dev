# Nabster.Dev
إذا كنت تستخدم منصة Lovable AI أو سمعت عن إضافة تعدك بالحصول على Prompts غير محدودة وCredits مجان
إضافة Chrome احترافية لـ Lovable AI — بناء غير محدود بدون قيود
المميزات
🌍 ثنائي اللغة — واجهة كاملة عربي وإنجليزي مع دعم RTL
🎁 مفتاح تجريبي فوري — توليد سيريال تجربة 30 دقيقة بنقرة واحدة من الإضافة أو الصفحة
🗂️ 4 صفحات منفصلة — الرئيسية، التفعيل، الإعدادات، المساعدة
🔑 إدارة الترخيص — تفعيل وإلغاء تفعيل مباشر من الـ popup
📊 لوحة إحصائيات — الخطة، الحالة، تاريخ الانتهاء، شريط المدة
🛡️ حماية النموذج — منع استخدام Lovable بدون ترخيص
⚡ جلب الجلسة تلقائياً — استخراج session token من الصفحة
🔔 إشعارات انتهاء الترخيص — تنبيه قبل انتهاء الاشتراك
🎨 تصميم داكن احترافي — gradient، glassmorphism، micro-animations
 هيكل المشروع
 lovable-pro/
├── manifest.json              ← Chrome Extension MV3
├── popup.html                 ← واجهة الـ popup (4 صفحات)
├── scripts/
│   ├── background.js          ← Service worker + API + heartbeat
│   ├── content.js             ← حقن في lovable.dev
│   ├── i18n.js               ← ترجمات عربي / إنجليزي
│   └── popup.js               ← منطق الـ popup + توليد التجربة
├── styles/
│   └── main.css               ← Design system كامل
├── docs/
│   └── index.html             ← GitHub Pages Landing Page
└── icons/
    ├── icon-ar-*.png          ← أيقونة عربية (ل)
    └── icon-en-*.png          ← أيقونة إنجليزية (L)
    👤 المطور
    Nabster29 DZ
    Built with ❤️  DZ — Lovable Pro v2.0.0
