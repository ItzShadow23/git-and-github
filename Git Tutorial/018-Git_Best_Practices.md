# **فصل 18 - بهترین روش‌های کار با Git (Git Best Practices)**

## **1. مقدمه**

یادگیری دستورهای Git به‌تنهایی برای کار حرفه‌ای با پروژه‌ها کافی نیست. باید بدانیم چگونه از این دستورها به شکلی صحیح، منظم و قابل نگهداری استفاده کنیم.

به مجموعه اصول و روش‌هایی که باعث مدیریت بهتر پروژه‌ها، کاهش خطاها و همکاری مؤثرتر می‌شوند، **Git Best Practices** گفته می‌شود.

رعایت این اصول کمک می‌کند:

- تاریخچه پروژه خوانا و قابل فهم باشد.
- پیدا کردن و رفع خطاها آسان‌تر شود.
- تغییرات ناخواسته وارد پروژه نشوند.
- همکاری بین توسعه‌دهندگان ساده‌تر شود.
- امنیت اطلاعات پروژه حفظ شود.
- انتشار نسخه‌های نرم‌افزار قابل مدیریت باشد.

در آموزش W3Schools، اصول اصلی Git Best Practices شامل Commitهای منظم، پیام‌های واضح، استفاده از Branch، دریافت تغییرات پیش از Push، بررسی تغییرات، کوچک نگه داشتن Repository، استفاده از `.gitignore` و Tag کردن نسخه‌ها است.

## **2. اصل اول: Commit کردن منظم (Commit Often)**

یکی از مهم‌ترین اصول Git این است که تغییرات را به‌صورت منظم و در Commitهای کوچک ثبت کنیم.

فرض کن در حال توسعه یک وب‌سایت هستی و تغییرات زیر را انجام می‌دهی:

- ساخت صفحه اصلی
- طراحی Navigation Bar
- ایجاد صفحه ورود
- اصلاح رنگ‌بندی
- اضافه کردن فرم ثبت‌نام

یک روش نامناسب این است که تمام این تغییرات را در پایان کار، داخل یک Commit بزرگ ثبت کنی.

روش بهتر این است که هر تغییر منطقی را جداگانه Commit کنی.

### **مثال روش نامناسب**

```
git add .
git commit -m "Update project"
```

این پیام مشخص نمی‌کند چه تغییراتی انجام شده‌اند.

### **مثال روش مناسب**

```
git add index.html
git commit -m "Add homepage"

git add navbar.html
git commit -m "Add navigation bar"

git add login.html
git commit -m "Add login page"

git add style.css
git commit -m "Update website styling"
```

### **مزایای Commitهای کوچک**

1. بررسی تغییرات آسان‌تر می‌شود.
2. پیدا کردن Commit مسئول یک خطا ساده‌تر است.
3. امکان بازگردانی تغییرات مشخص وجود دارد.
4. اعضای تیم بهتر می‌توانند تغییرات یکدیگر را بررسی کنند.
5. تاریخچه پروژه ساختار منظم‌تری پیدا می‌کند.    

### **نکته مهم: Atomic Commit**

به هر Commit بهتر است فقط یک تغییر منطقی و مستقل اختصاص داده شود.

به این نوع Commit، **Atomic Commit** گفته می‌شود.

برای مثال، اگر یک قابلیت ورود به سیستم را توسعه داده‌ای، تغییرات مرتبط با همان قابلیت می‌توانند در یک Commit قرار بگیرند؛ اما اصلاح یک مشکل مستقل در Footer بهتر است در Commit جداگانه ثبت شود.

مستندات رسمی Git نیز بر جدا کردن تغییرات به مراحل کوچک و منطقی تأکید می‌کند.

gitworkflows Documentation+1

## **3. اصل دوم: نوشتن پیام Commit مناسب (Clear Commit Messages)**

پیام Commit توضیح می‌دهد که چه تغییری در پروژه ثبت شده است.

اگر پیام‌ها نامفهوم باشند، بررسی تاریخچه پروژه در آینده دشوار خواهد شد.

### **3.1. پیام‌های نامناسب**

نمونه‌هایی از پیام‌های ضعیف:

```
Update
Changes
Fix
Test
New
Done
Final
```

این پیام‌ها اطلاعات کافی درباره تغییرات ارائه نمی‌کنند.

### **3.2. پیام‌های مناسب**

```
Add login form
Fix navigation menu
Update homepage layout
Remove unused CSS rules
Add input validation
```

این پیام‌ها مشخص‌تر هستند و هدف Commit را بهتر نشان می‌دهند.

### **3.3. استفاده از حالت امری (Imperative Mood)**

یکی از توصیه‌های رایج در نوشتن پیام Commit، استفاده از حالت امری است.

برای مثال:

|نامناسب|مناسب|
|---|---|
|Added login page|Add login page|
|Fixed navbar bug|Fix navbar bug|
|Updated styles|Update styles|
|Removed unused files|Remove unused files|
|Improved validation|Improve validation|

به جای توصیف کاری که قبلاً انجام شده، از عبارتی استفاده می‌کنیم که تغییر را به‌صورت یک دستور یا هدف بیان کند.

### **3.4. ساختار پیام Commit**

یک پیام Commit می‌تواند شامل دو بخش باشد:

```
Short summary

Detailed explanation
```

بخش اول خلاصه‌ای کوتاه از تغییرات است.

بخش دوم توضیح می‌دهد چرا این تغییر انجام شده یا چه مسئله‌ای را حل می‌کند.

مثال:

```
Fix login validation

Prevent users from submitting the login form
with empty username and password fields.
```

در این مثال:

- خط اول: عنوان Commit
- خط دوم: توضیح تکمیلی درباره هدف تغییر

طبق راهنمای Pro Git، کوتاه نگه داشتن عنوان و قرار دادن توضیح تکمیلی پس از یک خط خالی، به خوانایی تاریخچه کمک می‌کند.

Contributing to a Project+1

### **3.5. ثبت Commit با توضیحات کامل**

برای ثبت پیام چندخطی می‌توانیم از دستور زیر استفاده کنیم:

```
git commit
```

در این حالت ویرایشگر پیش‌فرض Git باز می‌شود و می‌توانیم عنوان و توضیحات را وارد کنیم.

همچنین می‌توانیم از چند گزینه `-m` استفاده کنیم:

```
git commit -m "Fix login validation" -m "Prevent empty form submission."
```

### **3.6. استفاده از الگوی Conventional Commits**

یکی از قراردادهای رایج در پروژه‌های نرم‌افزاری، Conventional Commits است.

ساختار پایه:

```
<type>: <description>
```

انواع متداول:

|Type|کاربرد|
|---|---|
|`feat`|افزودن قابلیت جدید|
|`fix`|رفع خطا|
|`docs`|تغییر مستندات|
|`style`|تغییرات ظاهری یا قالب‌بندی بدون تغییر منطق|
|`refactor`|بازنویسی کد بدون تغییر رفتار اصلی|
|`test`|افزودن یا اصلاح تست‌ها|
|`chore`|کارهای نگهداری و تنظیمات عمومی|
|`perf`|بهبود عملکرد|
|`build`|تغییرات مربوط به سیستم Build|
|`ci`|تغییرات مربوط به CI|

مثال:

```
feat: add login form
fix: prevent empty password
docs: update installation guide
refactor: simplify user validation
test: add login unit tests
```

این قرارداد الزام خود Git نیست؛ بلکه یک استاندارد قراردادی برای یکدست کردن تاریخچه Commitها است.

## **4. اصل سوم: استفاده از Branchها**

بهتر است قابلیت‌های جدید، اصلاح خطاها و آزمایش‌ها را مستقیماً روی Branch اصلی توسعه ندهیم.

برای این کار از Branch استفاده می‌کنیم.

### **4.1. ساخت Branch برای قابلیت جدید**

```
git switch -c feature/login
```

در این مثال یک Branch با نام `feature/login` ایجاد می‌شود و به آن منتقل می‌شویم.

### **4.2. ساخت Branch برای رفع خطا**

```
git switch -c bugfix/navbar
```

### **4.3. نام‌گذاری استاندارد Branchها**

|Prefix|کاربرد|مثال|
|---|---|---|
|`feature/`|قابلیت جدید|`feature/user-profile`|
|`bugfix/`|رفع خطا|`bugfix/login-error`|
|`hotfix/`|اصلاح اضطراری|`hotfix/payment-failure`|
|`docs/`|مستندات|`docs/api-guide`|
|`refactor/`|بازنویسی کد|`refactor/auth-service`|
|`test/`|تست‌ها|`test/login-tests`|
|`release/`|آماده‌سازی نسخه|`release/1.0.0`|

### **4.4. چرا استفاده از Branch مهم است؟**

فرض کن روی یک وب‌سایت کار می‌کنی.

هم‌زمان باید سه قابلیت توسعه داده شوند:

- Login
    
- Register
    
- Dashboard
    

اگر همه تغییرات روی `main` انجام شوند، مدیریت و بررسی آن‌ها دشوارتر می‌شود.

اما با Branchهای جداگانه:

```
main
 |
 ├── feature/login
 |
 ├── feature/register
 |
 └── feature/dashboard
```

هر قابلیت مستقل توسعه داده می‌شود و پس از بررسی می‌تواند با Branch اصلی ادغام شود.

## **5. اصل چهارم: دریافت تغییرات قبل از ارسال (Pull Before Push)**

در پروژه‌های تیمی ممکن است سایر توسعه‌دهندگان تغییرات جدیدی به Remote Repository ارسال کنند.

اگر Repository محلی ما به‌روز نباشد، ممکن است هنگام Push با خطا مواجه شویم.

به همین دلیل باید قبل از ارسال تغییرات، وضعیت Remote را بررسی کنیم.

### **5.1. دریافت تغییرات**

```
git pull origin main
```

این دستور تغییرات Branch مربوطه در Remote را دریافت و با Branch فعلی ادغام می‌کند؛ مگر اینکه تنظیمات Pull روش دیگری مانند Rebase را مشخص کرده باشند.

### **5.2. ارسال تغییرات**

```
git push origin main
```

### **5.3. Workflow پیشنهادی**

```
git status

git pull origin main

git status

git add .

git diff --staged

git commit -m "Update project"

git push origin main
```

**نکته مهم:** دستور `git pull origin main` همیشه به این معنی نیست که باید روی `main` باشیم. این دستور تغییرات `origin/main` را در Branch فعلی دریافت و ادغام می‌کند.

اگر روی Branch ویژگی کار می‌کنیم، باید ابتدا مشخص کنیم که قصد داریم تغییرات کدام Branch را دریافت کنیم.

### **5.4. روش دقیق‌تر: Fetch و سپس Merge**

برای کنترل بیشتر می‌توانیم این دو مرحله را جدا کنیم:

```
git fetch origin

git log --oneline HEAD..origin/main

git merge origin/main
```

در این روش ابتدا تغییرات Remote را دریافت می‌کنیم، سپس قبل از ادغام می‌توانیم Commitهای جدید را بررسی کنیم.

این روش در پروژه‌های تیمی کنترل بیشتری به ما می‌دهد.

## **6. اصل پنجم: بررسی تغییرات قبل از Commit (Review Changes)**

قبل از ثبت Commit باید مطمئن شویم فقط تغییرات موردنظر وارد Staging Area شده‌اند.

برای این کار از چند دستور استفاده می‌کنیم.

### **6.1. بررسی وضعیت فایل‌ها**

```
git status
```

این دستور مشخص می‌کند:

- کدام فایل‌ها تغییر کرده‌اند.
- کدام فایل‌ها Untracked هستند.
- کدام فایل‌ها Stage شده‌اند.
- کدام تغییرات هنوز آماده Commit نیستند.

### **6.2. مشاهده تغییرات Unstaged**

```
git diff
```

### **6.3. مشاهده تغییرات Staged**

```
git diff --staged
```

### **6.4. بررسی خلاصه تغییرات**

```
git diff --stat
```

### **6.5. بررسی فایل‌های آماده Commit**

```
git diff --name-only --staged
```

### **6.6. Workflow پیشنهادی قبل از Commit**

```
git status

git diff

git add .

git status

git diff --staged

git commit -m "Update homepage"
```

این روش کمک می‌کند قبل از ثبت تغییرات، محتوای Commit را بررسی کنیم.

**نکته حرفه‌ای:** اگر چند تغییر مستقل در یک فایل وجود دارد و می‌خواهیم فقط بخشی از آن‌ها را Stage کنیم، می‌توانیم از دستور زیر استفاده کنیم:

```
git add -p
```

Git تغییرات را به بخش‌های کوچک‌تر تقسیم می‌کند و اجازه می‌دهد هر بخش را جداگانه برای Commit انتخاب کنیم.

## **7. اصل ششم: کوچک نگه داشتن Repository (Keep Repositories Small)**

یکی دیگر از اصول مهم Git، جلوگیری از اضافه شدن فایل‌های حجیم و غیرضروری به Repository است.

هرچقدر Repository بزرگ‌تر باشد، معمولاً عملیات Clone، Fetch و نگهداری آن دشوارتر خواهد شد.

### **7.1. چه فایل‌هایی نباید بدون دلیل وارد Repository شوند؟**

نمونه‌هایی از فایل‌های غیرضروری:

|نوع فایل|مثال|
|---|---|
|فایل‌های موقت|`temp.tmp`|
|فایل‌های Log|`debug.log`|
|خروجی Build|`dist/`|
|فایل‌های Cache|`__pycache__/`|
|وابستگی‌های نصب‌شده|`node_modules/`|
|فایل‌های محیط توسعه|`.idea/`|
|فایل‌های حجیم داده|`dataset.zip`|
|فایل‌های موقت سیستم‌عامل|`.DS_Store`|

البته تمام این فایل‌ها همیشه غیرضروری نیستند. برای مثال، در بعضی پروژه‌ها فایل‌های تنظیمات IDE یا داده‌های نمونه باید در Repository قرار بگیرند.

تصمیم باید بر اساس نیاز واقعی پروژه گرفته شود.

### **7.2. استفاده از Git LFS**

اگر پروژه به فایل‌های حجیم مانند ویدئو، فایل‌های گرافیکی یا Dataset نیاز دارد، می‌توان از Git LFS استفاده کرد.

Git LFS مخفف Git Large File Storage است.

این ابزار فایل‌های حجیم را به شکل متفاوتی مدیریت می‌کند و در Repository اصلی به‌جای محتوای کامل فایل، Pointer آن نگهداری می‌شود.

نمونه نصب و استفاده:

```
git lfs install
```

معرفی فایل‌های PSD به Git LFS:

```
git lfs track "*.psd"
```

بررسی فایل‌های Track شده:

```
git lfs ls-files
```

پس از اجرای `git lfs track` معمولاً فایل `.gitattributes` ایجاد یا به‌روزرسانی می‌شود.

باید آن را نیز Commit کنیم:

```
git add .gitattributes
git add design.psd

git commit -m "Add design file using Git LFS"
```

نکته: Git LFS محدودیت‌های ذخیره‌سازی و انتقال مخصوص به سرویس میزبان دارد؛ بنابراین پیش از استفاده در پروژه‌های بزرگ باید سهمیه‌ها و هزینه‌ها را بررسی کنیم.

## **8. اصل هفتم: استفاده از .gitignore**

فایل `.gitignore` یکی از ابزارهای مهم برای جلوگیری از ورود فایل‌های غیرضروری به Repository است.

این فایل به Git می‌گوید کدام فایل‌ها و پوشه‌های Untracked را نادیده بگیرد.

### **8.1. ساخت فایل .gitignore**

در ریشه پروژه فایلی با نام زیر ایجاد می‌کنیم:

```
.gitignore
```

برای مثال:

```
MyProject/
│
├── .git/
├── .gitignore
├── main.py
├── config.py
├── __pycache__/
└── .env
```

### **8.2. نوشتن قوانین .gitignore**

نمونه:

```
# Python cache
__pycache__/
*.pyc

# Environment variables
.env

# Log files
*.log

# Virtual environment
venv/
.venv/

# IDE settings
.idea/
.vscode/

# Operating system files
.DS_Store
Thumbs.db
```

در این مثال Git فایل‌ها و پوشه‌های مشخص‌شده را نادیده می‌گیرد.

### **8.3. قوانین مهم .gitignore**

|الگو|کاربرد|
|---|---|
|`file.txt`|نادیده گرفتن فایل با این نام مطابق محل الگو|
|`*.log`|تمام فایل‌های دارای پسوند `.log`|
|`temp/`|پوشه `temp`|
|`*.pyc`|تمام فایل‌های Python Bytecode|
|`!important.log`|خارج کردن فایل از یک قانون Ignore|
|`/build/`|پوشه `build` در ریشه Repository|
|`**/cache/`|پوشه‌های `cache` در هر سطح|

### **8.4. نکته بسیار مهم: .gitignore فایل‌های Tracked را حذف نمی‌کند**

فرض کن فایل `.env` قبلاً وارد Repository شده است.

بعداً آن را به `.gitignore` اضافه می‌کنیم:

```
.env
```

اما Git همچنان فایل را Track می‌کند.

برای متوقف کردن Tracking فایل بدون حذف آن از کامپیوتر:

```
git rm --cached .env
```

سپس تغییرات را Commit می‌کنیم:

```
git add .gitignore

git commit -m "Ignore environment file"
```

اگر فایل داخل یک پوشه باشد:

```
git rm -r --cached config/
```

این دستور Tracking فایل‌ها را متوقف می‌کند، اما نسخه‌های آن‌ها را از Working Directory حذف نمی‌کند.

### **8.5. بررسی اینکه چرا یک فایل Ignore شده است**

```
git check-ignore -v .env
```

این دستور مشخص می‌کند کدام قانون `.gitignore` باعث نادیده گرفته شدن فایل شده است.

### **8.6. ساخت .gitignore متناسب با پروژه**

برای مثال، در پروژه Python:

```
__pycache__/
*.py[cod]

.venv/
venv/

.env
.env.*

.pytest_cache/
.mypy_cache/

*.log
```

در پروژه Java:

```
*.class

target/
build/

.idea/
.vscode/

*.log
```

در پروژه JavaScript:

```
node_modules/

dist/
build/

.env
.env.*

coverage/

*.log
```

نکته امنیتی: فایل `.gitignore` جایگزین مدیریت امن اطلاعات محرمانه نیست. اگر یک رمز عبور یا API Key قبلاً Commit شده باشد، اضافه کردن آن به `.gitignore` اطلاعات قبلی را از تاریخچه حذف نمی‌کند.

## **9. اصل هشتم: Tag کردن نسخه‌های نرم‌افزار (Tag Releases)**

در پروژه‌های نرم‌افزاری معمولاً نسخه‌های مشخصی منتشر می‌شوند.

برای مثال:

```
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Git Tag به ما کمک می‌کند یک Commit مشخص را با نامی قابل شناسایی علامت‌گذاری کنیم.

### **9.1. ساخت Tag**

```
git tag v1.0.0
```

### **9.2. مشاهده Tagها**

```
git tag
```

### **9.3. مشاهده اطلاعات یک Tag**

```
git show v1.0.0
```

### **9.4. ساخت Annotated Tag**

روش پیشنهادی برای علامت‌گذاری نسخه‌های رسمی:

```
git tag -a v1.0.0 -m "First stable release"
```

Annotated Tag اطلاعات بیشتری مانند نام Tagger، تاریخ و پیام را نگهداری می‌کند.

### **9.5. ارسال Tag به Remote**

```
git push origin v1.0.0
```

برای ارسال تمام Tagهای محلی:

```
git push origin --tags
```

### **9.6. ساخت Tag برای یک Commit مشخص**

```
git tag -a v1.0.0 <commit-hash> -m "Release version 1.0.0"
```

به این ترتیب می‌توانیم یک Commit قدیمی را نیز به‌عنوان نسخه مشخص علامت‌گذاری کنیم.

### **9.7. تفاوت Branch و Tag**

|ویژگی|Branch|Tag|
|---|---|---|
|کاربرد|ادامه توسعه|علامت‌گذاری یک نقطه در تاریخچه|
|حرکت با Commit جدید|بله|به‌طور معمول خیر|
|استفاده متداول|توسعه قابلیت|انتشار نسخه|
|مثال|`feature/login`|`v1.0.0`|

برای آشنایی عمیق‌تر با Tagها، فصل Git Tagging را مرور کن.

## **10. اصل نهم: محافظت از اطلاعات محرمانه (Protect Sensitive Information)**

یکی از خطرناک‌ترین اشتباهات در کار با Git، قرار دادن اطلاعات محرمانه در Repository است.

نمونه اطلاعات حساس:

- Password
- API Key
- Access Token
- Private Key
- Database Credentials
- اطلاعات اتصال به سرویس‌های خارجی

### **10.1. نمونه اشتباه**

فرض کن در فایل `config.py` اطلاعات اتصال به پایگاه داده را قرار داده‌ای:

```
DATABASE_URL = "postgresql://admin:secret123@localhost/database"
API_KEY = "my-secret-api-key"
```

اگر این فایل را Commit کنی، ممکن است اطلاعات حساس وارد تاریخچه Git شوند.

حتی اگر فایل را در Commit بعدی حذف کنی، اطلاعات محرمانه ممکن است همچنان در Commitهای قبلی باقی بمانند.

### **10.2. روش بهتر: استفاده از Environment Variables**

به جای قرار دادن اطلاعات حساس در کد، آن‌ها را از Environment Variables دریافت کن.

مثال Python:

```
import os

DATABASE_URL = os.getenv("DATABASE_URL")
API_KEY = os.getenv("API_KEY")
```

مقادیر را در محیط اجرا تنظیم می‌کنیم.

نمونه فایل `.env`:

```
DATABASE_URL=postgresql://admin:password@localhost/database
API_KEY=my-secret-api-key
```

فایل `.env` نباید وارد Repository شود.

```
.env
```

### **10.3. استفاده از فایل نمونه**

برای اینکه سایر توسعه‌دهندگان بدانند چه متغیرهایی لازم است، یک فایل نمونه ایجاد می‌کنیم:

`.env.example`

```
DATABASE_URL=
API_KEY=
DEBUG=False
```

این فایل نباید حاوی مقادیر واقعی و محرمانه باشد.

### **10.4. اگر اطلاعات محرمانه اشتباهی Commit شدند چه کنیم؟**

صرفاً حذف فایل کافی نیست.

اقدامات ضروری:

1. کلید یا رمز افشاشده را فوراً باطل یا تعویض کن.
    
2. اعتبارنامه جدید ایجاد کن.
    
3. در صورت نیاز دسترسی‌های مرتبط را بررسی کن.
    
4. با ابزارهای مناسب، اطلاعات محرمانه را از تاریخچه Git پاک‌سازی کن.
    
5. اگر Repository مشترک است، اعضای تیم را از تغییر تاریخچه مطلع کن.
    

**نکته امنیتی:** حتی پس از پاک‌سازی تاریخچه، باید فرض کنیم اطلاعات افشاشده ممکن است قبلاً مشاهده یا کپی شده باشند. بنابراین چرخاندن یا تعویض Secret اولویت دارد.

## **11. اصل دهم: بررسی و آزمایش قبل از انتشار**

قبل از اینکه تغییرات را Merge یا Release کنیم، باید مطمئن شویم که پروژه درست کار می‌کند.

یک Workflow حرفه‌ای می‌تواند شامل این مراحل باشد:

```
Write Code
    |
    v
Review Changes
    |
    v
Run Tests
    |
    v
Fix Errors
    |
    v
Commit
    |
    v
Push
    |
    v
Code Review
    |
    v
Merge
    |
    v
Release
```

### **11.1. اجرای تست‌ها قبل از Commit**

برای مثال، در پروژه Python:

```
python -m unittest
```

یا اگر از pytest استفاده می‌کنی:

```
pytest
```

### **11.2. بررسی وضعیت Repository**

```
git status
```

### **11.3. بررسی تغییرات**

```
git diff
git diff --staged
```

### **11.4. بررسی تاریخچه**

```
git log --oneline --graph --all
```

هدف این است که قبل از انتشار، خطاهای احتمالی را شناسایی کنیم.

## **12. اصل یازدهم: مدیریت صحیح Branch اصلی**

در پروژه‌های تیمی بهتر است Branch اصلی مانند `main` همیشه وضعیت قابل قبول و پایداری داشته باشد.

برای این منظور:

- توسعه قابلیت‌ها در Branch جداگانه انجام شود.
- تغییرات قبل از Merge بررسی شوند.
- تست‌های لازم اجرا شوند.
- تغییرات ناقص وارد Branch اصلی نشوند.
- در صورت نیاز، Branch اصلی با Branch Protection محافظت شود.

در GitHub می‌توان برای Branch اصلی قوانینی مانند موارد زیر تعریف کرد:

- الزام به Pull Request
- الزام به تأیید اعضای تیم
- الزام به موفقیت تست‌های خودکار
- محدود کردن Push مستقیم
- جلوگیری از Force Push

این موارد تنظیمات GitHub هستند، نه دستورهای داخلی Git.

## **13. اصل دوازدهم: استفاده از .gitignore و .gitattributes در کنار هم**

این دو فایل کاربرد متفاوتی دارند.

|فایل|وظیفه|
|---|---|
|`.gitignore`|تعیین فایل‌ها و پوشه‌های Untracked که باید نادیده گرفته شوند|
|`.gitattributes`|تعیین ویژگی‌های فایل‌ها در Git|

برای مثال، در `.gitattributes` می‌توانیم نحوه مدیریت Line Endings را مشخص کنیم:

```
* text=auto

*.py text eol=lf
*.js text eol=lf
*.bat text eol=crlf
```

این تنظیمات می‌تواند از بروز اختلاف‌های غیرضروری در فایل‌ها هنگام کار روی سیستم‌عامل‌های مختلف جلوگیری کند.

همچنین می‌توان از `.gitattributes` برای تعیین فایل‌های Binary و تنظیم رفتار Diff یا Merge استفاده کرد.

## **14. اصل سیزدهم: استفاده از نام‌گذاری استاندارد**

نام‌گذاری مناسب در Git باعث می‌شود ساختار پروژه و تاریخچه آن خواناتر باشد.

### **14.1. نام‌گذاری Branch**

نام‌های مناسب:

```
feature/user-authentication
bugfix/login-validation
docs/git-guide
refactor/database-layer
hotfix/payment-error
```

نام‌های نامناسب:

```
test
new
branch1
mybranch
final
```

### **14.2. نام‌گذاری Tag**

برای نسخه‌های منتشرشده بهتر است از یک الگوی مشخص استفاده کنیم.

مثال:

```
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

یکی از قراردادهای رایج برای شماره‌گذاری نسخه‌ها، Semantic Versioning است.

ساختار:

```
MAJOR.MINOR.PATCH
```

- `MAJOR`: تغییرات ناسازگار با نسخه‌های قبلی
- `MINOR`: افزودن قابلیت جدید سازگار
- `PATCH`: اصلاح خطاهای سازگار

مثال:

|نسخه|مفهوم|
|---|---|
|`1.0.0`|اولین نسخه پایدار|
|`1.1.0`|افزودن قابلیت جدید|
|`1.1.1`|اصلاح خطا|
|`2.0.0`|تغییر ناسازگار با نسخه قبلی|

Semantic Versioning یک قرارداد شماره‌گذاری نسخه است و Git آن را به‌صورت خودکار اعمال نمی‌کند.

## **15. Workflow پیشنهادی برای کار روزانه**

با ترکیب اصولی که یاد گرفتیم، می‌توانیم یک Workflow مناسب برای پروژه‌های شخصی و تیمی ایجاد کنیم.

### **شروع کار**

```
git status

git switch main

git pull origin main
```

### **ایجاد Branch جدید**

```
git switch -c feature/new-feature
```

### **توسعه قابلیت**

فایل‌های موردنیاز را ایجاد یا ویرایش می‌کنیم.

### **بررسی تغییرات**

```
git status

git diff
```

### **Stage کردن**

```
git add .
```

### **بررسی محتوای Commit**

```
git diff --staged
```

### **اجرای تست‌ها**

```
python -m unittest
```

### **ثبت Commit**

```
git commit -m "Add new feature"
```

### **ارسال Branch**

```
git push -u origin feature/new-feature
```

### **بررسی و ادغام**

در GitHub یک Pull Request ایجاد می‌کنیم.

پس از بررسی کد و موفقیت تست‌ها، تغییرات را با Branch اصلی ادغام می‌کنیم.

### **پاک‌سازی Branch**

پس از ادغام موفق:

```
git switch main

git pull origin main

git branch -d feature/new-feature
```

این Workflow یک الگوی پیشنهادی است و بسته به ساختار تیم و پروژه می‌تواند تغییر کند.

## **16. اشتباهات رایج در رعایت Git Best Practices**

|اشتباه|مشکل|راه‌حل|
|---|---|---|
|Commitهای بسیار بزرگ|بررسی تغییرات دشوار می‌شود|Commitهای کوچک و منطقی|
|پیام‌های نامفهوم|تاریخچه خوانایی ندارد|پیام‌های توصیفی|
|توسعه مستقیم روی `main`|احتمال ورود تغییرات ناقص|استفاده از Branch|
|Push بدون بررسی Remote|احتمال رد شدن Push یا Conflict|Fetch و بررسی تغییرات|
|استفاده بی‌دقت از `git add .`|ثبت فایل‌های ناخواسته|بررسی `git status`|
|Commit کردن `.env`|افشای اطلاعات محرمانه|استفاده از `.gitignore`|
|Commit کردن فایل‌های حجیم|افزایش حجم Repository|استفاده از Git LFS|
|حذف فایل بدون حذف Tracking|فایل همچنان Track می‌شود|`git rm --cached`|
|فراموش کردن Tag نسخه‌ها|شناسایی نسخه‌ها دشوار می‌شود|استفاده از Annotated Tag|
|Commit بدون اجرای تست|احتمال ورود خطا به پروژه|اجرای تست قبل از Merge|

## **17. جدول مرجع Git Best Practices**

|اصل|دستور یا ابزار مرتبط|
|---|---|
|Commit منظم|`git commit`|
|پیام مناسب|`git commit -m`|
|استفاده از Branch|`git switch -c`|
|دریافت تغییرات|`git pull`|
|دریافت و بررسی تغییرات|`git fetch`|
|بررسی وضعیت|`git status`|
|بررسی تغییرات|`git diff`|
|بررسی تغییرات آماده Commit|`git diff --staged`|
|Stage انتخابی|`git add -p`|
|مدیریت فایل‌های Ignore|`.gitignore`|
|بررسی قوانین Ignore|`git check-ignore -v`|
|حذف Tracking|`git rm --cached`|
|مدیریت فایل حجیم|Git LFS|
|ساخت نسخه|`git tag -a`|
|ارسال Tag|`git push origin <tag>`|
|بررسی تاریخچه|`git log --oneline`|
|اجرای تست|`pytest` یا `python -m unittest`|
|مدیریت ویژگی فایل‌ها|`.gitattributes`|

## **18. واژه‌نامه Git Best Practices**

|اصطلاح|معنی|
|---|---|
|Best Practices|بهترین روش‌های انجام کار|
|Atomic Commit|Commit شامل یک تغییر منطقی مستقل|
|Commit Message|پیام توضیحی Commit|
|Imperative Mood|حالت امری در نوشتن پیام|
|Conventional Commits|قرارداد استاندارد پیام Commit|
|Feature Branch|شاخه توسعه قابلیت|
|Code Review|بررسی کد|
|Repository Size|حجم Repository|
|Git LFS|ابزار مدیریت فایل‌های حجیم|
|`.gitignore`|فایل تعیین موارد نادیده گرفته‌شده|
|`.gitattributes`|فایل تعیین ویژگی فایل‌ها در Git|
|Environment Variable|متغیر محیطی|
|Secret|اطلاعات محرمانه|
|Annotated Tag|تگ همراه با اطلاعات و توضیحات|
|Semantic Versioning|الگوی شماره‌گذاری نسخه|
|Branch Protection|قوانین محافظت از Branch|
|Force Push|ارسال اجباری تغییرات و بازنویسی وضعیت Remote|
|Code Review|بررسی تغییرات پیش از ادغام|

## **19. تمرین‌ها**

این تمرین‌ها برای تبدیل اصول Git Best Practices به عادت‌های عملی طراحی شده‌اند.

### **تمرین 1 - اصلاح پیام‌های Commit**

پیام‌های زیر را به پیام‌های مناسب تبدیل کن:

```
Update
Fix
Added files
Final changes
New feature
```

شرط: پیام‌ها باید واضح، کوتاه و با حالت امری نوشته شوند.

### **تمرین 2 - طراحی Atomic Commit**

فرض کن تغییرات زیر را در یک پروژه انجام داده‌ای:

- اضافه کردن صفحه Login
- اصلاح رنگ دکمه‌ها
- رفع مشکل اعتبارسنجی فرم
- اضافه کردن توضیحات به README

مشخص کن چه Commitهایی باید ایجاد شوند و برای هرکدام پیام مناسب بنویس.

### **تمرین 3 - ساخت .gitignore**

برای یک پروژه Python فایل `.gitignore` بساز که موارد زیر را نادیده بگیرد:

- پوشه `__pycache__`
- فایل‌های `.pyc`
- پوشه `.venv`
- فایل `.env`
- فایل‌های Log
- پوشه `.pytest_cache`

### **تمرین 4 - مدیریت فایل Tracked**

فرض کن فایل `.env` قبلاً وارد Repository شده است.

اکنون می‌خواهی:

1. فایل را به `.gitignore` اضافه کنی.
2. Tracking آن را متوقف کنی.
3. فایل روی کامپیوتر باقی بماند.
4. تغییرات را Commit کنی.

از دستورهای مناسب استفاده کن.

### **تمرین 5 - مدیریت نسخه‌ها**

فرض کن پروژه‌ای داری که نسخه اولیه آن منتشر شده است.

مراحل زیر را انجام بده:

1. یک Annotated Tag با نام `v1.0.0` بساز.
2. اطلاعات Tag را مشاهده کن.
3. Tag را به Remote ارسال کن.
4. نسخه بعدی را با نام `v1.1.0` مشخص کن.

### **تمرین 6 - Workflow حرفه‌ای**

یک پروژه فرضی با نام `TaskManager` در نظر بگیر.

قابلیت‌های زیر باید به پروژه اضافه شوند:

- ایجاد Task
- حذف Task
- ویرایش Task
- جست‌وجوی Task

برای هر قابلیت:

- نام Branch مناسب انتخاب کن.
- یک یا چند Commit منطقی تعریف کن.
- پیام Commit مناسب بنویس.
- روش ادغام با `main` را مشخص کن.

## **20. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
Update → Update homepage layout
Fix → Fix login validation
Added files → Add configuration files
Final changes → Prepare project release
New feature → Add user authentication
```

### **پاسخ تمرین 2**

یک پاسخ مناسب:

```
feat: add login page

style: update button colors

fix: validate login form

docs: update project README
```

به این ترتیب هر Commit یک تغییر منطقی مستقل را نشان می‌دهد.

### **پاسخ تمرین 3**

```
__pycache__/
*.pyc

.venv/

.env

*.log

.pytest_cache/
```

### **پاسخ تمرین 4**

ابتدا `.env` را به `.gitignore` اضافه می‌کنیم.

سپس:

```
git rm --cached .env

git add .gitignore

git status

git commit -m "Stop tracking environment file"
```

فایل `.env` روی کامپیوتر باقی می‌ماند، اما Git دیگر آن را Track نمی‌کند.

اگر اطلاعات حساس قبلاً در Commitهای قبلی ثبت شده باشند، باید آن‌ها را افشاشده فرض کنیم و اعتبارنامه‌ها را تعویض کنیم.

### **پاسخ تمرین 5**

```
git tag -a v1.0.0 -m "First stable release"

git show v1.0.0

git push origin v1.0.0
```

برای نسخه بعدی:

```
git tag -a v1.1.0 -m "Second release"

git push origin v1.1.0
```

### **پاسخ تمرین 6**

ساختار Branchها:

```
main
 |
 ├── feature/create-task
 |
 ├── feature/delete-task
 |
 ├── feature/edit-task
 |
 └── feature/search-task
```

نمونه توسعه قابلیت ایجاد Task:

```
git switch main

git pull origin main

git switch -c feature/create-task
```

پس از توسعه:

```
git add .

git diff --staged

git commit -m "Add task creation"

git push -u origin feature/create-task
```

سپس Pull Request ایجاد می‌کنیم و پس از بررسی و اجرای تست‌ها، آن را با `main` ادغام می‌کنیم.

همین روند را برای سایر قابلیت‌ها تکرار می‌کنیم.

## **21. Mini Project - ساخت Repository استاندارد و حرفه‌ای**

پروژه عملی

در این پروژه قرار است یک Repository با رعایت اصول Git Best Practices ایجاد کنیم.

**نام پروژه:** `Python-TaskManager`

**هدف:** ساخت یک Repository مرتب، قابل نگهداری و آماده توسعه تیمی.

### **مرحله 1: ساخت Repository**

```
mkdir Python-TaskManager

cd Python-TaskManager

git init
```

### **مرحله 2: ساخت ساختار پروژه**

```
Python-TaskManager/
│
├── .gitignore
├── .env.example
├── README.md
│
├── src/
│   ├── __init__.py
│   └── main.py
│
├── tests/
│   └── test_main.py
│
└── requirements.txt
```

### **مرحله 3: ساخت .gitignore**

```
__pycache__/
*.pyc

.venv/
venv/

.env

.pytest_cache/
.mypy_cache/

*.log

.idea/
.vscode/

.DS_Store
Thumbs.db
```

### **مرحله 4: ساخت فایل نمونه Environment**

```
DATABASE_URL=
API_KEY=
DEBUG=False
```

نام فایل باید `.env.example` باشد.

### **مرحله 5: ساخت README**

در فایل `README.md` اطلاعات زیر را قرار بده:

- نام پروژه
- توضیحات
- ویژگی‌ها
- روش نصب
- روش اجرا
- روش اجرای تست‌ها

### **مرحله 6: اولین Commit**

```
git add .

git status

git diff --staged

git commit -m "Initial project setup"
```

### **مرحله 7: توسعه قابلیت جدید**

```
git switch -c feature/add-task
```

قابلیت ایجاد Task را توسعه بده.

```
git add src/ tests/

git commit -m "Add task creation"
```

### **مرحله 8: اجرای تست‌ها**

```
python -m unittest
```

### **مرحله 9: ارسال Branch**

```
git push -u origin feature/add-task
```

### **مرحله 10: انتشار نسخه اولیه**

پس از تکمیل توسعه و ادغام تغییرات در `main`:

```
git switch main

git pull origin main

git tag -a v1.0.0 -m "First stable release"

git push origin v1.0.0
```

### **معیار تکمیل پروژه**

- Repository ساختار منظم داشته باشد.
- فایل `.gitignore` ایجاد شده باشد.
- فایل `.env` وارد Repository نشده باشد.
- فایل `.env.example` وجود داشته باشد.
- پیام Commitها واضح باشند.
- برای قابلیت جدید Branch مستقل ساخته شده باشد.
- تست‌ها اجرا شده باشند.
- تغییرات از طریق Pull Request ادغام شده باشند.
- نسخه `v1.0.0` ایجاد شده باشد.

## **22. چک‌لیست حرفه‌ای Git**

این چک‌لیست را می‌توانی هنگام کار روی هر پروژه بررسی کنی.

**چک‌لیست رعایت اصول Git**

قبل از شروع کار، وضعیت Repository را بررسی می‌کنم.

تغییرات را در Branch مناسب انجام می‌دهم.
Commitهای کوچک و مستقل ایجاد می‌کنم.
پیام‌های Commit را واضح و توصیفی می‌نویسم.
قبل از Commit از git diff استفاده می‌کنم.
محتوای Staging Area را بررسی می‌کنم.
فایل‌های غیرضروری را با .gitignore مدیریت می‌کنم.
اطلاعات محرمانه را وارد Repository نمی‌کنم.
قبل از ادغام، تست‌ها را اجرا می‌کنم.
تغییرات را از طریق Pull Request بررسی می‌کنم.
نسخه‌های مهم را با Tag مشخص می‌کنم.
پس از تکمیل کار، وضعیت Remote را بررسی می‌کنم.
بازنشانی چک‌لیست

## **23. سوالات مرور و مصاحبه**

**سوال 1: چرا باید Commitهای کوچک ایجاد کنیم؟**
پاسخ: برای اینکه هر تغییر مستقل قابل بررسی، ردیابی و در صورت نیاز قابل بازگردانی باشد.

**سوال 2: Atomic Commit چیست؟**
پاسخ: Commitی که یک تغییر منطقی و مستقل را ثبت می‌کند.

**سوال 3: پیام Commit مناسب چه ویژگی‌هایی دارد؟**
پاسخ: واضح، کوتاه، توصیفی و ترجیحاً با حالت امری نوشته می‌شود.

**سوال 4: Conventional Commits چیست؟**
پاسخ: قراردادی برای یکسان‌سازی ساختار پیام‌های Commit، مانند `feat:`، `fix:` و `docs:`.

**سوال 5: چرا نباید مستقیماً روی main توسعه دهیم؟**
پاسخ: چون ممکن است تغییرات ناقص یا آزمایش‌نشده وارد Branch اصلی شوند.

**سوال 6: چرا قبل از Push باید وضعیت Remote را بررسی کنیم؟**
پاسخ: برای اطلاع از تغییرات جدید و جلوگیری از مشکلات ناشی از قدیمی بودن تاریخچه محلی.

**سوال 7: وظیفه .gitignore چیست؟**
پاسخ: مشخص کردن فایل‌ها و پوشه‌های Untracked که Git باید نادیده بگیرد.

**سوال 8: آیا .gitignore فایل‌های قبلاً Track شده را متوقف می‌کند؟**
پاسخ: خیر. برای متوقف کردن Tracking باید از `git rm --cached` استفاده کنیم.

**سوال 9: Git LFS چه کاربردی دارد؟**
پاسخ: مدیریت فایل‌های حجیم خارج از روش معمول ذخیره فایل‌های Git.

**سوال 10: Annotated Tag چه تفاوتی با Lightweight Tag دارد؟**
پاسخ: Annotated Tag دارای اطلاعاتی مانند نام Tagger، تاریخ و پیام است؛ Lightweight Tag صرفاً یک اشاره‌گر به Commit است.

**سوال 11: اگر API Key را اشتباهی Commit کنیم، حذف فایل کافی است؟**
پاسخ: خیر. باید کلید افشاشده را باطل یا تعویض کنیم و در صورت نیاز تاریخچه را نیز پاک‌سازی کنیم.

**سوال 12: Semantic Versioning چیست؟**
پاسخ: یک قرارداد شماره‌گذاری نسخه با ساختار `MAJOR.MINOR.PATCH` است.

## **24. جمع‌بندی**

در این فصل یاد گرفتیم که استفاده حرفه‌ای از Git فقط به دانستن دستورها محدود نمی‌شود؛ بلکه باید روش صحیح استفاده از آن‌ها را نیز بدانیم.

مهم‌ترین اصول این فصل:

1. Commitهای کوچک و منظم ایجاد کن.
2. پیام‌های Commit را واضح بنویس.
3. برای قابلیت‌ها و اصلاحیه‌ها Branch مستقل بساز.
4. قبل از Push، وضعیت Remote را بررسی کن.
5. قبل از Commit تغییرات را بررسی کن.
6. Repository را با فایل‌های غیرضروری حجیم نکن.
7. از `.gitignore` استفاده کن.
8. اطلاعات محرمانه را وارد Git نکن.
9. نسخه‌های مهم را با Tag مشخص کن.
10. قبل از Merge و Release تست‌ها را اجرا کن.

### **مسیر کلی یک Workflow حرفه‌ای**

```
Start
  |
  v
Check Repository
  |
  v
Update Main
  |
  v
Create Branch
  |
  v
Develop Feature
  |
  v
Review Changes
  |
  v
Run Tests
  |
  v
Create Atomic Commits
  |
  v
Push Branch
  |
  v
Create Pull Request
  |
  v
Code Review
  |
  v
Merge
  |
  v
Tag Release
```

---