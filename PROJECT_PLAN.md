# Personal Blog — خطة المشروع وسجل التنفيذ

آخر مراجعة **30 ديسمبر 2026** · Implementation · M01 — Project Setup (مكتملة محليًا)

**اكتمل 6 من 82 مهمة (7.32%)، و6 من 6 في مرحلة الإعداد.** نكمل من **M02 · TASK-007 — Install compatible Breeze Blade starter kit**.

| المهمة | الحالة | آخر نتيجة |
|---|---|---|
| 001 · إنشاء المشروع | مكتملة | Laravel 12.77.0 يعمل على Apache |
| 002 · إعداد البيئة | مكتملة | إعدادات التطوير والاختبارات منفصلة |
| 003 · قاعدة البيانات | مكتملة | 3/3 migrations و9 جداول في personal_blog |
| 004 · Git وGitHub | مكتملة | تم رفع `master` و`develop` والتحقق من التتبّع |
| 005 · الواجهة | مكتملة | نجح البناء وتحقّقنا من ملفات الواجهة على Apache |
| 006 · التحقق النهائي | مكتملة | اجتاز التطبيق فحوص الإعداد بعد تحديث الاعتماديات |

## نقطة الاستكمال

المستودع [personal-blog](https://github.com/khaledBadawyy/personal-blog). الفرع المستقر `master` وفرع التجميع `develop`. نكمل من مجلد المشروع الحالي.

اكتملت مرحلة الإعداد محليًا على `feature/project-setup`. قبل بدء المصادقة نرفع الفرع ونراجع طلب الدمج إلى `develop`، ثم نبدأ `feature/authentication` من النسخة المدمجة.

طريقة العمل المتفق عليها إن خالد ينفّذ بإيده خطوة بخطوة، والشرح بالمصري مع المصطلحات الإنجليزية. نراجع النتيجة قبل الانتقال للمهمة التالية، وننفّذ عنه لما يطلب.

## تشغيل النسخة الحالية والتحقق منها

- [المدونة المحلية](http://localhost/personal-blog/public/) تعمل على Apache ضمن XAMPP. شغّل Apache وMySQL من XAMPP. اسم خدمة MySQL في الواجهة يشير هنا إلى MariaDB.
- من جذر المشروع شغّل الأوامر التالية للمراجعة. لو أمر `php` مش ظاهر في الـ Terminal، استخدم `/opt/lampp/bin/php` مكانه.

```bash
composer validate
php artisan about
php artisan migrate:status
php artisan test
```

الاختبارات الافتراضية تستخدم SQLite في الذاكرة. نراجع اتصال MariaDB بشكل مستقل عبر `php artisan db:show` ونقرأ الصفوف الخاصة بقاعدة `personal_blog` فقط.

## المراحل بالترتيب

1. **Planning** مكتملة وتشمل المتطلبات والقصص والقواعد وERD والمعمارية والمسارات والواجهات والمهام.
2. **Implementation** تشمل M01–M08.
3. **Code Review** تشمل M09 والاختبارات الشاملة.
4. **Finalizing** تشمل 075–080.
5. **Release** تشمل 081–082 وتسليم PR لمستودع التحدي للمراجعة. الاستضافة تحتاج تحديد الوجهة.

## نطاق النسخة الأولى

مدونة لكاتب واحد. للزائر ثلاث صفحات محتوى عامة. الدخول منفصل للإدارة. الهدف تطبيق أساسيات Laravel عمليًا.

**خارج النطاق:** التعليقات والإعجابات والبحث والتسجيل العام وتعدد الكتّاب والأدوار وREST API والإشعارات والإحصائيات المتقدمة وطبقات Repository وService غير الضرورية.

## المتطلبات وقصص المستخدم ومعايير القبول

كل صف يربط حاجة المستخدم بالنتيجة المطلوب اختبارها. FR-04 يخص ترقيم الصفحة الرئيسية، وFR-08 يشمل كل طلبات الإدارة.

| القصة | المتطلبات | بصفتي مستخدمًا | شروط القبول |
|---|---|---|---|
| US-01 | FR-01، FR-04 | زائر أتصفح أحدث المقالات | الأحدث أولًا، عنوان ومقتطف وصورة وتصنيف عند وجودهما، صفحات ورسالة عند الفراغ |
| US-02 | FR-02 | زائر أقرأ مقالًا | عنوان ونص كامل وكاتب وتاريخ وصورة وتصنيف ووسوم إن وجدت، 404 للمعرف المفقود |
| US-03 | FR-03 | زائر أتعرف على الكاتب | About ثابتة بدون دخول |
| US-04 | FR-05، FR-07، FR-08 | كاتب أدخل للإدارة | بريد وكلمة مرور، خطأ عند الفشل، تحويل للإدارة عند النجاح، تعطيل GET وPOST للتسجيل، منع الزائر |
| US-05 | FR-06 | كاتب أنهي الجلسة | خروج آمن وعودة للرئيسية وتعذر الوصول للإدارة بعدها |
| US-06 | FR-09 | كاتب أعرض التصنيفات | جدول مرقّم وأزرار إدارة |
| US-07 | FR-10 | أضيف تصنيفًا | قبول الاسم الفريد ورفض الفارغ والمكرر |
| US-08 | FR-11 | أعدّل تصنيفًا | تحميل الاسم الحالي والسماح بإبقائه ومنع التعارض |
| US-09 | FR-12 | أحذف تصنيفًا | بقاء المقالات دون تصنيف |
| US-10 | FR-13 | أعرض الوسوم | جدول مرقّم وأزرار إدارة |
| US-11 | FR-14 | أضيف وسمًا | اسم مطلوب وفريد |
| US-12 | FR-15 | أعدّل وسمًا | استثناء السجل الحالي من فحص التكرار |
| US-13 | FR-16 | أحذف وسمًا | إزالة روابطه فقط مع بقاء المقالات |
| US-14 | FR-17 | أدير المقالات | جدول مرقّم بالتصنيف والوسوم وإجراءات التعديل والحذف |
| US-15 | FR-18، FR-21، FR-22، FR-23 | أنشر مقالًا | عنوان ونص مطلوبان، صورة وتصنيف ووسوم اختيارية، إتاحة فورية |
| US-16 | FR-19، FR-24 | أعدّل مقالًا | ملء النموذج مسبقًا، حفظ الصورة عند غياب البديل، تنظيف القديمة بعد النجاح، مزامنة الوسوم حتى عند إفراغها |
| US-17 | FR-20 | أحذف مقالًا | تأكيد، حذف المقال وصورته وروابطه مع الاحتفاظ بالتصنيف والوسوم |

لكل CRUD اعرض رسائل النجاح وأخطاء الحقول واحتفظ بالمدخلات الصالحة عند الفشل. اختبر المسارات مباشرة حتى لو كانت الأزرار مخفية.

## قواعد العمل المعتمدة

- **BR-01** — كاتب واحد
- **BR-02** — إنشاء الحساب بـ Seeder دون تخزين كلمة سر حقيقية في Git
- **BR-03** — لا تسجيل عام
- **BR-04** — auth لكل الإدارة
- **BR-05** — القراءة عامة
- **BR-06** — العنوان مطلوب
- **BR-07** — النص مطلوب
- **BR-08** — الصورة اختيارية
- **BR-09** — صفر أو تصنيف واحد
- **BR-10** — صفر أو أكثر من الوسوم
- **BR-11** — النشر فور الحفظ
- **BR-12** — الأحدث أولًا حسب `created_at`
- **BR-13** — روابط المقالات بالـ ID
- **BR-14** — حذف المقال ينظف الصورة والروابط
- **BR-15** — اسم التصنيف مطلوب وفريد
- **BR-16** — اسم الوسم مطلوب وفريد
- **BR-17** — حذف التصنيف يضع `category_id` بقيمة NULL
- **BR-18** — حذف الوسم يزيل روابطه دون المقالات
- **BR-19** — منع تكرار زوج المقال والوسم

## قاعدة البيانات وERD

MariaDB عبر اتصال `mariadb`. المفاتيح `BIGINT UNSIGNED` وid تلقائي. كل جدول عدا الوسيط فيه `created_at` و`updated_at` من نوع `TIMESTAMP`. الحقول مطلوبة إلا عند وضع `?`، والنص القصير `VARCHAR(255)` افتراضيًا.

| الجدول | الحقول والقيود |
|---|---|
| `users` | id PK, name, email UNIQUE, email_verified_at TIMESTAMP?, password hashed, remember_token VARCHAR(100)? |
| `categories` | id PK, name UNIQUE |
| `tags` | id PK, name UNIQUE |
| `articles` | id PK, user_id FK RESTRICT, category_id? FK SET NULL, title, body LONGTEXT, image? مسار الملف |
| `article_tag` | article_id FK CASCADE, tag_id FK CASCADE, PRIMARY KEY(article_id, tag_id) |

```mermaid
erDiagram
    USERS ||--o{ ARTICLES : writes
    CATEGORIES o|--o{ ARTICLES : groups
    ARTICLES ||--o{ ARTICLE_TAG : has
    TAGS ||--o{ ARTICLE_TAG : has
```

`User` و`Category` لكل منهما `hasMany(Article)`. المقال `belongsTo` لكل منهما. `Article` و`Tag` بينهما `belongsToMany` عبر `article_tag` بالترتيب الأبجدي دون Model وسيط. `user_id` يحدد الكاتب من الجلسة. صورة واحدة تكفيها خانة مسار. About ثابتة. جداول Laravel الداخلية منفصلة. أنشئ الجداول بالترتيب أعلاه.

## المعمارية والملفات المستهدفة

PHP 8.2 + Laravel 12 MVC + MariaDB + Eloquent + Blade + Tailwind + Vite + Breeze Blade. المسار المعتاد هو Route ثم Middleware ثم Form Request عند الحاجة ثم Controller يتعامل مع Models ويعيد View أو Redirect. استخدم Route Model Binding وResource Controllers.

```text
app/Models/{User,Article,Category,Tag}.php
app/Http/Controllers/{HomeController,ArticleController}.php
app/Http/Controllers/Auth/
app/Http/Controllers/Admin/{Article,Category,Tag}Controller.php
app/Http/Requests/{Article,Category,Tag}/{Store,Update}<Model>Request.php
database/migrations/*_create_<table>_table.php
database/factories/{User,Article,Category,Tag}Factory.php
database/seeders/{Database,User,Article,Category,Tag}Seeder.php
routes/{web,auth}.php
resources/views/
  layouts/{app,admin,guest}.blade.php
  partials/{navbar,footer,sidebar}.blade.php
  components/{article-card,alert,input-error,primary-button,delete-button,form-input}.blade.php
  auth/login.blade.php
  home.blade.php
  about.blade.php
  articles/show.blade.php
  admin/{articles,categories,tags}/{index,create,edit}.blade.php
storage/app/public/articles/
tests/Feature/Auth/
tests/Feature/{Article,Category,Tag,PublicPages}Test.php
README.md
PROJECT_PLAN.md
```

الأقواس اختصار لملفات متعددة. مثال للطلبات `Article/StoreArticleRequest.php`. الإجمالي 4 Models و5 Controllers للتطبيق خارج المصادقة و6 Form Requests. بيانات التجربة للتطوير فقط.

## التحقق وسلامة البيانات

- `title` مطلوب string حتى 255، `body` مطلوب string يعرض كنص escaped.
- `category_id` nullable integer `exists:categories,id`. `tags` مصفوفة اختيارية، كل عنصر integer distinct `exists:tags,id`. نفّذ `sync` بمصفوفة فارغة عند إلغاء الجميع.
- `image` اختيارية، افتراضي مقترح image وjpg/jpeg/png/webp حتى 2048 KB. استخدم public disk و`storage:link` واسمًا مولّدًا. احفظ البديل قبل حذف القديم، ونظف الملف الجديد عند فشل الحفظ.
- `name` للتصنيف والوسم required string max:255 unique في جدوله. عند التعديل استثنِ الـ Model المرتبط بالمسار.
- CSRF لكل عمليات الكتابة، معاملات لتغييرات المقال وعلاقاته، `validated` فقط مع ضبط mass assignment. اختبر سلامة القيود. حمّل العلاقات المعروضة مسبقًا لتجنب N+1.

## خريطة المسارات المستهدفة

25 تعريفًا وظيفيًا. PUT وPATCH تعريف update واحد. مسارات Laravel الداخلية خارج العد.

| Method | URI | Name | Action / middleware |
|---|---|---|---|
| GET | `/` | home | HomeController@index |
| GET | `/articles/{article}` | articles.show | ArticleController@show |
| GET | `/about` | about | Route::view |
| GET | `/login` | login | guest، عرض النموذج |
| POST | `/login` | — | guest، التحقق |
| POST | `/logout` | logout | auth، إنهاء الجلسة |
| GET | `/admin` | admin.index | auth، callback يحول إلى admin.articles.index |
| GET | `/admin/articles` | admin.articles.index | Admin\ArticleController@index · auth |
| GET | `/admin/articles/create` | admin.articles.create | Admin\ArticleController@create · auth |
| POST | `/admin/articles` | admin.articles.store | Admin\ArticleController@store · auth |
| GET | `/admin/articles/{article}/edit` | admin.articles.edit | Admin\ArticleController@edit · auth |
| PUT/PATCH | `/admin/articles/{article}` | admin.articles.update | Admin\ArticleController@update · auth |
| DELETE | `/admin/articles/{article}` | admin.articles.destroy | Admin\ArticleController@destroy · auth |
| GET | `/admin/categories` | admin.categories.index | Admin\CategoryController@index · auth |
| GET | `/admin/categories/create` | admin.categories.create | Admin\CategoryController@create · auth |
| POST | `/admin/categories` | admin.categories.store | Admin\CategoryController@store · auth |
| GET | `/admin/categories/{category}/edit` | admin.categories.edit | Admin\CategoryController@edit · auth |
| PUT/PATCH | `/admin/categories/{category}` | admin.categories.update | Admin\CategoryController@update · auth |
| DELETE | `/admin/categories/{category}` | admin.categories.destroy | Admin\CategoryController@destroy · auth |
| GET | `/admin/tags` | admin.tags.index | Admin\TagController@index · auth |
| GET | `/admin/tags/create` | admin.tags.create | Admin\TagController@create · auth |
| POST | `/admin/tags` | admin.tags.store | Admin\TagController@store · auth |
| GET | `/admin/tags/{tag}/edit` | admin.tags.edit | Admin\TagController@edit · auth |
| PUT/PATCH | `/admin/tags/{tag}` | admin.tags.update | Admin\TagController@update · auth |
| DELETE | `/admin/tags/{tag}` | admin.tags.destroy | Admin\TagController@destroy · auth |

جميع موارد الإدارة ضمن group باسم `admin.` وبادئة `admin` و`auth`، مع استثناء `show`.

## الواجهات

- شريط عام باسم المدونة وروابط Home وAbout وLogin أو الإدارة حسب الجلسة، وتذييل مشترك. الرئيسية شبكة بطاقات متجاوبة من ثلاثة أعمدة على الشاشات الواسعة لعمود واحد على الهاتف. صورة اختيارية وتصنيف وعنوان ومقتطف ورابط قراءة ثم ترقيم أسفل الشبكة.
- المقال يعرض التصنيف ثم العنوان والكاتب والتاريخ والصورة والنص والوسوم ورابط العودة. About نص تعريفي. الدخول بريد وكلمة مرور وزر دخول.
- الإدارة بشريط لعرض المدونة والخروج وقائمة جانبية للمقالات والتصنيفات والوسوم. لكل مورد زر إضافة وجدول ID والاسم أو العنوان والعلاقات المناسبة وأزرار تعديل وحذف مع تأكيد وترقيم.
- نموذج المقال يجمع العنوان وقائمة تصنيف بخيار فارغ ومربعات اختيار للوسوم ومساحة نص ورفع صورة وعرض الحالية عند التعديل وحفظ وإلغاء. التصنيفات والوسوم حقل اسم فقط مع نفس الإجراءات.

## قائمة التنفيذ

### M01 — Project Setup
- [x] TASK-001 — Initialize Laravel project
- [x] TASK-002 — Configure environment
- [x] TASK-003 — Configure MariaDB database
- [x] TASK-004 — Configure Git repository
- [x] TASK-005 — Install frontend dependencies
- [x] TASK-006 — Verify application setup

### M02 — Authentication
- [ ] TASK-007 — Install compatible Breeze Blade starter kit
- [ ] TASK-008 — Configure login
- [ ] TASK-009 — Disable registration
- [ ] TASK-010 — Create author seeder
- [ ] TASK-011 — Configure logout
- [ ] TASK-012 — Protect admin routes

### M03 — Database & Models
- [ ] TASK-013 — Create Category migration and model
- [ ] TASK-014 — Create Tag migration and model
- [ ] TASK-015 — Create Article migration and model
- [ ] TASK-016 — Create article_tag migration
- [ ] TASK-017 — Define Eloquent relationships
- [ ] TASK-018 — Configure mass assignment
- [ ] TASK-019 — Create factories
- [ ] TASK-020 — Create development seeders
- [ ] TASK-021 — Verify database relationships

### M04 — Layouts & Components
- [ ] TASK-022 — Create public layout
- [ ] TASK-023 — Create admin layout
- [ ] TASK-024 — Create navigation and sidebar
- [ ] TASK-025 — Create reusable components
- [ ] TASK-026 — Implement flash messages
- [ ] TASK-027 — Display validation errors

### M05 — Categories CRUD
- [ ] TASK-028 — Create resource controller
- [ ] TASK-029 — Define resource routes
- [ ] TASK-030 — Create form requests
- [ ] TASK-031 — Implement index and pagination
- [ ] TASK-032 — Implement create and store
- [ ] TASK-033 — Implement edit and update
- [ ] TASK-034 — Implement delete
- [ ] TASK-035 — Test categories CRUD

### M06 — Tags CRUD
- [ ] TASK-036 — Create resource controller and routes
- [ ] TASK-037 — Create form requests
- [ ] TASK-038 — Implement index and pagination
- [ ] TASK-039 — Implement create and store
- [ ] TASK-040 — Implement edit and update
- [ ] TASK-041 — Implement delete
- [ ] TASK-042 — Test tags CRUD

### M07 — Articles CRUD
- [ ] TASK-043 — Create resource controller and routes
- [ ] TASK-044 — Create form requests
- [ ] TASK-045 — Configure public storage
- [ ] TASK-046 — Implement index and pagination
- [ ] TASK-047 — Implement create form
- [ ] TASK-048 — Store article
- [ ] TASK-049 — Upload image
- [ ] TASK-050 — Assign category
- [ ] TASK-051 — Assign tags
- [ ] TASK-052 — Edit and update
- [ ] TASK-053 — Replace image
- [ ] TASK-054 — Sync tags
- [ ] TASK-055 — Delete and clean up image
- [ ] TASK-056 — Test articles CRUD

### M08 — Public Website
- [ ] TASK-057 — Create public routes
- [ ] TASK-058 — Implement homepage
- [ ] TASK-059 — Implement article card
- [ ] TASK-060 — Implement article details
- [ ] TASK-061 — Implement About page
- [ ] TASK-062 — Implement pagination
- [ ] TASK-063 — Handle empty states and 404
- [ ] TASK-064 — Apply eager loading

### M09 — Testing & Code Review
- [ ] TASK-065 — Test authentication
- [ ] TASK-066 — Test public pages
- [ ] TASK-067 — Test CRUD features
- [ ] TASK-068 — Test validation
- [ ] TASK-069 — Test file uploads
- [ ] TASK-070 — Review N+1 queries
- [ ] TASK-071 — Review security
- [ ] TASK-072 — Review code quality
- [ ] TASK-073 — Run Laravel Pint
- [ ] TASK-074 — Verify roadmap coverage

### M10 — Finalizing & Release
- [ ] TASK-075 — Fix remaining bugs
- [ ] TASK-076 — Verify responsive design
- [ ] TASK-077 — Clean unused files
- [ ] TASK-078 — Prepare .env.example
- [ ] TASK-079 — Write README documentation
- [ ] TASK-080 — Verify fresh installation
- [ ] TASK-081 — Prepare release
- [ ] TASK-082 — Submit pull request

## تغطية المنهج

المستهدف 34/34. التنفيذ التعليمي المؤكد حاليًا **0/34**. علّم البند بعد تطبيقه في المدونة وتسجيل دليل الاختبار.

- [ ] Callback functions — Admin redirect
- [ ] Route::view — About
- [ ] Single controller method — Homepage
- [ ] Route parameters — Article details
- [ ] Route naming — Navigation
- [ ] Route groups — Admin
- [ ] Blade variables — Views
- [ ] If/else — Views
- [ ] Loops — Views
- [ ] @include — Views
- [ ] @extends — Views
- [ ] @section — Views
- [ ] @yield — Views
- [ ] Blade components — Views
- [ ] Default Auth model and fields — User and navigation
- [ ] Auth in controller — User and navigation
- [ ] Auth in Blade — User and navigation
- [ ] Auth middleware — User and navigation
- [ ] Migrations — Database and article lists
- [ ] Eloquent models — Database and article lists
- [ ] MVC — Database and article lists
- [ ] belongsTo — Database and article lists
- [ ] hasMany — Database and article lists
- [ ] belongsToMany — Database and article lists
- [ ] Eager loading — Database and article lists
- [ ] N+1 query verification — Database and article lists
- [ ] Resource routes — Admin CRUD
- [ ] Resource controllers — Admin CRUD
- [ ] Forms — Admin CRUD
- [ ] Validation — Admin CRUD
- [ ] Form Requests — Admin CRUD
- [ ] File upload — Admin CRUD
- [ ] Storage — Admin CRUD
- [ ] Pagination — Admin CRUD

## Definition of Done وسجل العمل

تحقق من شروط القبول والصلاحيات والتحقق من المدخلات والاختبارات ذات الصلة. راجع التغييرات ونظافة الكود وأي أخطاء معروفة. سجّل commit مناسبًا. اجمع المهام السابقة لإعداد Git في أول commit عند 004. راجع الاختبارات كاملة وPint والتثبيت النظيف قبل الإصدار.

تدفق Git المعتمد: `master` ثم `develop` ثم `feature/{project-setup,authentication,database,layouts,categories-crud,tags-crud,articles-crud,public-website}`. استخدم Conventional Commits مثل `chore: initialize Laravel project` و`feat: implement author authentication` و`fix: clean up replaced images` و`test: cover article creation` و`docs: update installation instructions`.

ارفع التغييرات دوريًا إلى GitHub بعد كل دفعة متحققة عند تحديد المستودع والفرع. لا ترفع `.env` أو أسرار الحساب أو `vendor` أو `node_modules` أو الصور المرفوعة. احتفظ بـ `composer.lock`. وثّق متطلبات التشغيل والإعداد والبناء والترحيل وحساب الكاتب والاختبارات في README. عند التسليم جهز PR يلخص الميزات والاختبارات والقيود.

بعد كل مهمة حدّث المربع ونقطة الاستكمال وعدد المهام والتغطية. أضف سطرًا بالسجل يتضمن التاريخ والمهمة والتغييرات ونتيجة الاختبارات والفرع وآخر رفع والعوائق والخطوة التالية. وثّق أي قرار يغير الخطة هنا.

## سجل الاستكمال

السجل ده يخص نسخة XAMPP المحلية. سجل 13 ديسمبر في الخطة الأصلية كان يخص بيئة أخرى تستخدم Laravel 13 وPHP 8.4. اعتمدنا Laravel 12 للتوافق مع PHP الموجود على الجهاز. التواريخ أدناه تخص مراجعة النتائج.

### 2026-12-28 | TASK-001 — مكتملة

- ثُبّت Laravel 12.77.0 مباشرة داخل فولدر المشروع باستخدام PHP 8.2.4 وComposer 2.10.3. بدأ المشروع بقاعدة SQLite محلية. لم نثبّت Breeze بعد.
- أصلحنا خطأ HTTP 500 عند تجهيز Blade بمنح مستخدم Apache `daemon` صلاحيات كتابة على `storage/framework` و`storage/logs` و`bootstrap/cache`. انتقلنا لجلسات الملفات بعد خطأ الكتابة في SQLite.
- نجح `composer validate`، وتأكدنا من وجود مفتاح التطبيق دون عرضه. استجابت الصفحة الرئيسية عبر Apache برمز HTTP 200.

### 2026-12-28 | TASK-002 — مكتملة

- ضبطنا `.env` و`.env.example` باسم Personal Blog، وبيئة local وتوقيت Africa/Cairo. يقرأ `config/app.php` متغير `APP_TIMEZONE` مع UTC كقيمة احتياطية. الجلسات والكاش على file والـ queue على sync.
- احتفظنا برابط XAMPP المحلي، وضبطنا `APP_URL` في `phpunit.xml` على `http://localhost` لإصلاح خطأ 404 في اختبار الصفحة الرئيسية. ملف المثال بدون مفتاح تطبيق حقيقي.
- نجح اختبار Unit الافتراضي واختبار Feature للصفحة الرئيسية (2/2). ما زالت تغطية المنهج 0/34 لأن ميزات المدونة نفسها لم تُنفّذ بعد.

### 2026-12-28 | TASK-003 — مكتملة

- أنشأ خالد قاعدة `personal_blog` في phpMyAdmin. صححنا إعداد اسم القاعدة بعد تجاهل السطر المعلّق. اعتمدنا اتصال `mariadb` في ملفي البيئة لأن اتصال `mysql` طلب جدول إحصائيات غير متاح في MariaDB 10.4.28 عند تشغيل `db:show`.
- أكد `migrate:status` أن الملفات الثلاثة لإنشاء جداول المستخدمين والكاش والمهام حالتها Ran في الدفعة الأولى. أكد `db:show` وجود الجداول التسعة التالية.

| المجموعة | الجداول |
|---|---|
| سجل الترحيلات | `migrations` |
| المستخدمون والجلسات | `users`، `password_reset_tokens`، `sessions` |
| التخزين المؤقت | `cache`، `cache_locks` |
| المهام | `jobs`، `job_batches`، `failed_jobs` |

جداول المقالات والتصنيفات والوسوم والجدول الوسيط مؤجلة لمرحلة M03.

### 2026-12-28 | TASK-004 — قيد التنفيذ

- راجعنا `.gitignore` واختبرنا تجاهل `.env` ونسخ البيئة المحلية وقواعد SQLite وملفاتها الجانبية مع السماح بتتبّع `.env.example`.
- أكد `git status` أن مجلد المشروع لم يُهيّأ كمستودع بعد. لا يوجد فرع محلي أو commit حالي. الخطوة التالية تهيئة Git ومراجعة الملفات، ثم ربط GitHub بعد استلام الرابط.

### 2026-12-29 | TASK-004 — مكتملة

- رفع خالد أول commit ‏`11fd1b7` على `master`. راجعنا تطابقه مع GitHub ووجود `.env.example` و`composer.lock` واستبعاد `.env` ومجلدات المكتبات.
- اعتمدنا `master` بدل `main`، وأنشأنا `develop` منه وتحققنا من تطابق الفرعين قبل تحديث الخطة.
- رفع خالد `develop`. تحققنا من تطابق آخر commit محلي مع GitHub عند `6e02796` ومن تتبّع `origin/develop` ونظافة ملفات العمل قبل تحديث السجل. التالي TASK-005.

### 2026-12-30 | TASK-005 — مكتملة

- الفرع `feature/project-setup` من `develop`. راجعنا `package-lock.json` مع Node 24.22.1 وnpm 11.19.1. نجح تشغيل Vite 7.3.8 وTailwind CSS 4.3.5 في التطوير، ولم يرصد `npm audit` ثغرات معروفة.
- نجح `npm run build`. استجاب Apache برمز 200 للصفحة وملفّي CSS وJavaScript تحت `/personal-blog/public/`. طابقنا محتوى الملفين مع ناتج البناء المحدد في manifest. نجح اختبارا Laravel (2/2).
- ملفات البناء والمكتبات مستبعدة من Git. التغييرات محلية ولم يُرفع فرع الميزة. التالي TASK-006.

### 2026-12-30 | TASK-006 — إغلاق M01 محليًا

- نجحت فحوص Composer وPHP وPint. أظهر التدقيق الأول 7 تحذيرات. حدّثنا فقط `egulias/email-validator` إلى 4.0.7 و`league/commonmark` إلى 2.12.2 و`nesbot/carbon` إلى 3.17.0 و`nette/utils` إلى 4.1.7 ضمن القيود الحالية. لم يرصد التدقيق النهائي في Composer وnpm ثغرات معروفة.
- نجح الاختباران الافتراضيان، ومنهما اختبار الصفحة الرئيسية. تحققنا بشكل مستقل من اتصال MariaDB بقاعدة `personal_blog` وتنفيذ 3/3 migrations.
- بعد تنظيف الكاش وبناء الواجهة، أعاد Apache رمز 200 للرئيسية و`/up` و404 لمسار غير موجود. طابقنا CSS وJavaScript المقدّمين عبر HTTP مع ملفات البناء.
- تحققنا من استبعاد ملفات البيئة المحلية والمكتبات ونواتج البناء من Git. آخر رفع موثّق كان على `develop`، وفرع الإعداد محلي. التالي تسليم الفرع ثم TASK-007.
