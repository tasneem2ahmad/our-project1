# Salon Website | موقع صالون

[English](#english) | [العربية](#arabic)

<a id="english"></a>

## English

A React website prototype for a hair salon, featuring a home page, salon information, a hair-care product showcase, contact forms, and sign-in/sign-up screens. The project demonstrates component-based UI development, Bootstrap layouts, and client-side routing.

### Pages

| Route | Content |
| --- | --- |
| `/` | Home page with carousel, service cards, statistics, and staff content |
| `/about` | Salon information |
| `/shop` | Hair-care product images and prices |
| `/contact` | Contact form UI |
| `/reg` | Sign-in and sign-up UI |

### Technology stack

- React 17.0.2 and JSX.
- React Router DOM 6.2.
- Bootstrap 5.1 and React Bootstrap 2.
- CSS stylesheets organized by page.
- Axios for the existing login request.
- Create React App tooling through `react-scripts` 2.1.8.

### Run locally

```powershell
git clone https://github.com/tasneem2ahmad/our-project1.git
cd our-project1
npm install --legacy-peer-deps
npm start
```

The development server normally opens `http://localhost:3000/`; use the address printed in the terminal if that port is occupied.

The dependency tree combines older Create React App tooling with newer packages. `--legacy-peer-deps` allows npm to resolve the legacy peer-dependency tree, but does not establish compatibility with every Node.js version. The repository does not pin a Node.js version, and a clean installation/build has not been verified for this documentation update.

### Available commands

| Command | Purpose |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create production output in `build/` |
| `npm test` | Invoke the configured React test runner |

The test script is present, but no dedicated test files are included in the current source tree.

### Project structure

| Path | Responsibility |
| --- | --- |
| `src/index.js` | Application entry point and `BrowserRouter` |
| `src/Maincomponnent.jsx` | Page routes and shared layout |
| `src/NavBar.jsx`, `src/FOOT.jsx` | Shared navigation and footer |
| `src/home/` | Homepage components |
| `src/ABOUT/` | About page |
| `src/SHOP/` | Product showcase |
| `src/CONTACT/` | Contact page and form |
| `src/REG/` | Registration and sign-in screens |
| `public/` | HTML entry point and image assets |

### Current scope

This version presents the salon's React frontend: routed pages, service content, product cards, and account/contact form screens. Backend integration and transactional commerce are covered by the roadmap below.

### Roadmap

These items are planned and are not implemented as complete workflows in this version.

- [ ] Connect login form values to a backend API and implement session handling and user-facing errors.
- [ ] Connect account registration to a backend service with validation.
- [ ] Replace the contact form placeholder with a working message-submission endpoint.
- [ ] Add cart, checkout, and order-submission workflows.
- [ ] Restore missing page assets and standardize asset references.
- [ ] Update the legacy build dependencies and add route/form tests.

### Setup notes

- The current sign-in handler points to a fixed external endpoint and sends no entered credentials. A complete authentication flow is a roadmap item; backend availability has not been verified.
- The contact form currently targets `/action_page.php`, whose implementation is not included.
- Some About-page image references, including `images/loading.gif`, have no matching file in the repository.
- `BrowserRouter` deployments require a host fallback to `index.html` for direct visits to `/about` or `/shop`.
- Preserve applicable third-party template attribution when reusing source markup.

### Maintainer

[Tasneem Shehata](https://github.com/tasneem2ahmad)

---

<a id="arabic"></a>

## العربية

### نبذة عن المشروع

نموذج واجهة ويب لصالون شعر باستخدام React. يعرض الصفحة الرئيسية ومعلومات الصالون ومنتجات العناية بالشعر وصفحة التواصل وواجهات تسجيل الدخول وإنشاء الحساب.

يوضح المشروع تقسيم واجهة المستخدم إلى مكوّنات قابلة لإعادة الاستخدام، واستخدام Bootstrap في التخطيط، والتنقل بين الصفحات باستخدام React Router.

### الصفحات

| المسار | المحتوى |
| --- | --- |
| `/` | صور متحركة للخدمات وبطاقات وإحصاءات ومحتوى فريق العمل |
| `/about` | معلومات الصالون |
| `/shop` | عرض صور وأسعار منتجات العناية بالشعر |
| `/contact` | واجهة نموذج التواصل |
| `/reg` | واجهات تسجيل الدخول وإنشاء الحساب |

### التقنيات المستخدمة

- React 17.0.2 وJSX.
- React Router DOM 6.2.
- Bootstrap 5.1 وReact Bootstrap 2.
- ملفات CSS موزعة حسب الصفحات.
- Axios لطلب تسجيل الدخول الموجود في الكود.
- أدوات Create React App عبر `react-scripts` 2.1.8.

### التشغيل محليًا

```powershell
git clone https://github.com/tasneem2ahmad/our-project1.git
cd our-project1
npm install --legacy-peer-deps
npm start
```

عادة يفتح خادم التطوير على `http://localhost:3000/`. استخدم العنوان الظاهر في الطرفية لو المنفذ مشغول.

المشروع يجمع بين أدوات Create React App قديمة وحزم أحدث. خيار `--legacy-peer-deps` يساعد npm في التعامل مع تعارضات Peer Dependencies، لكنه لا يضمن التوافق مع كل إصدارات Node.js. لا يوجد إصدار Node.js محدد في المستودع، ولم يُختبر تثبيت وبناء جديد أثناء تحديث التوثيق.

### الأوامر المتاحة

| الأمر | الوظيفة |
| --- | --- |
| `npm start` | تشغيل خادم التطوير |
| `npm run build` | إنشاء ملفات الإنتاج في مجلد `build/` |
| `npm test` | استدعاء مشغّل الاختبارات المضبوط في المشروع |

يوجد أمر للاختبار في إعدادات الحزم، لكن لا توجد ملفات اختبارات مخصصة ضمن شجرة الكود الحالية.

### تنظيم المشروع

| المسار | المسؤولية |
| --- | --- |
| `src/index.js` | بداية التطبيق وBrowserRouter |
| `src/Maincomponnent.jsx` | المسارات والتخطيط العام |
| `src/NavBar.jsx` و`src/FOOT.jsx` | شريط التنقل والتذييل |
| `src/home/` | مكوّنات الصفحة الرئيسية |
| `src/ABOUT/` | صفحة التعريف |
| `src/SHOP/` | عرض المنتجات |
| `src/CONTACT/` | صفحة ونموذج التواصل |
| `src/REG/` | واجهات الحسابات |
| `public/` | ملف HTML والصور العامة |

### نطاق النسخة الحالية

تعرض هذه النسخة واجهة الصالون باستخدام React: الصفحات والتنقل ومحتوى الخدمات وبطاقات المنتجات وشاشات الحسابات والتواصل. تكامل الخادم وعمليات الشراء الكاملة موضّحان في خطة التطوير التالية.

### خطط التطوير القادمة

هذه العناصر مخططة، ولا تمثل مسارات تشغيل مكتملة في النسخة الحالية.

- [ ] ربط قيم نموذج الدخول بـAPI وإدارة الجلسة ورسائل الأخطاء للمستخدم.
- [ ] ربط إنشاء الحساب بخادم مع التحقق من المدخلات.
- [ ] استبدال المسار المؤقت لنموذج التواصل بنقطة إرسال رسائل فعلية.
- [ ] إضافة سلة الشراء وإتمام الطلب وإرساله.
- [ ] استكمال ملفات الصور وتوحيد مسارات الأصول.
- [ ] تحديث اعتماديات البناء القديمة وإضافة اختبارات للصفحات والنماذج.

### ملاحظات الإعداد

- معالج الدخول الحالي يتجه إلى عنوان خارجي ثابت ولا يرسل بيانات المستخدم المدخلة. المصادقة المكتملة ضمن الخطة، ولم يُتحقق من توافر الخادم الخارجي.
- نموذج التواصل يشير حاليًا إلى `/action_page.php`، وتنفيذه غير مرفق بالمستودع.
- بعض صور صفحة About، مثل `images/loading.gif`، لا تقابلها ملفات في المستودع.
- يحتاج النشر باستخدام BrowserRouter إلى إعادة المسارات المباشرة إلى `index.html`.
- احتفظ بإشارات النسبة والتراخيص المطلوبة للقوالب المستخدمة.

### المسؤولة عن المستودع

[تسنيم شحاتة](https://github.com/tasneem2ahmad)
