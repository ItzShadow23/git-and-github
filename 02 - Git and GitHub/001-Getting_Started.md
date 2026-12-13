# **فصل 1 - شروع کار با مخزن راه دور در GitHub (Git Remote Get Started)**

## **1. مقدمه**

تا این مرحله یاد گرفتیم چگونه با Git روی کامپیوتر خودمان کار کنیم؛ فایل‌ها را تغییر دهیم، آن‌ها را Stage کنیم، Commit بسازیم، Branch ایجاد کنیم و تغییرات را مدیریت کنیم.
اما در پروژه‌های واقعی معمولاً لازم است کدها را با دیگران به اشتراک بگذاریم یا از یک نسخه پشتیبان آنلاین استفاده کنیم.

برای این کار از سرویس‌هایی مانند موارد زیر استفاده می‌کنیم:

- GitHub
- GitLab
- Bitbucket

این سرویس‌ها امکان نگهداری Repository روی سرور و همکاری با توسعه‌دهندگان دیگر را فراهم می‌کنند.

در این فصل یاد می‌گیریم چگونه یک Repository در GitHub بسازیم، آن را به Repository محلی متصل کنیم و پروژه خود را به GitHub ارسال کنیم.

## **2. تفاوت Git و GitHub**

یکی از مهم‌ترین مفاهیمی که باید در ابتدای کار بدانیم، تفاوت Git و GitHub است.

### **Git چیست؟**

Git یک سیستم کنترل نسخه توزیع‌شده (Distributed Version Control System) است.

با Git می‌توانیم:

- تغییرات فایل‌ها را ثبت کنیم.
- تاریخچه پروژه را نگهداری کنیم.
- Branch ایجاد کنیم.
- تغییرات را Merge کنیم.
- نسخه‌های قبلی پروژه را بررسی کنیم.
- بدون اتصال به اینترنت روی پروژه کار کنیم.

### **GitHub چیست؟**

GitHub یک پلتفرم میزبانی Repositoryهای Git است.

با GitHub می‌توانیم:

- Repositoryهای خود را آنلاین نگهداری کنیم.
- پروژه‌ها را با دیگران به اشتراک بگذاریم.
- با توسعه‌دهندگان همکاری کنیم.
- Pull Request ایجاد کنیم.
- Issue ثبت کنیم.
- از GitHub Actions برای خودکارسازی فرایندها استفاده کنیم.
- صفحات مستندات و وب‌سایت پروژه را منتشر کنیم.

### **مقایسه Git و GitHub**

|ویژگی|Git|GitHub|
|---|---|---|
|نوع|سیستم کنترل نسخه|پلتفرم میزبانی و همکاری|
|اجرای محلی|بله|به‌عنوان سرویس آنلاین|
|مدیریت Commit|بله|نمایش و همکاری روی Commitها|
|مدیریت Branch|بله|بله|
|Merge|بله|از طریق امکاناتی مانند Pull Request|
|نیاز به اینترنت|برای کار محلی خیر|برای استفاده از سرویس آنلاین معمولاً بله|
|Pull Request|ندارد|دارد|
|Issue Management|ندارد|دارد|

**نکته:** Git و GitHub جایگزین یکدیگر نیستند. Git ابزار کنترل نسخه است و GitHub یکی از سرویس‌هایی است که Repositoryهای Git را میزبانی می‌کند.

## **3. مفهوم Remote Repository**

Remote Repository نسخه‌ای از Repository است که در مکانی دیگر، معمولاً روی یک سرور، نگهداری می‌شود.

برای مثال:

```
Your Computer
     |
     | Local Repository
     |
     v
   Git
     |
     | Internet
     |
     v
 GitHub Server
     |
     | Remote Repository
     |
     v
  Your Project
```

در این ساختار:

- Local Repository روی کامپیوتر قرار دارد.
- Remote Repository روی GitHub قرار دارد.
- با `git push` تغییرات محلی را به Remote ارسال می‌کنیم.
- با `git fetch` اطلاعات جدید Remote را دریافت می‌کنیم.
- با `git pull` اطلاعات Remote را دریافت و با Branch فعلی ادغام یا طبق تنظیمات Rebase می‌کنیم.

### **چرا از Remote Repository استفاده می‌کنیم؟**

1. نگهداری نسخه آنلاین پروژه
2. دسترسی به پروژه از دستگاه‌های مختلف
3. همکاری با توسعه‌دهندگان دیگر
4. اشتراک‌گذاری کد
5. پشتیبان‌گیری از تاریخچه پروژه
6. مدیریت پروژه‌های تیمی

## **4. مفهوم Remote در Git**

در Git به یک Repository راه دور، Remote گفته می‌شود.

Remote در واقع یک نام کوتاه برای آدرس Repository راه دور است.

برای مثال:

```
https://github.com/username/MyProject.git
```

به‌جای استفاده مکرر از این آدرس، می‌توانیم نامی مانند `origin` به آن اختصاص دهیم.

```
git remote add origin https://github.com/username/MyProject.git
```

از این پس می‌توانیم به‌جای آدرس کامل از `origin` استفاده کنیم.

### **چرا نام origin؟**

`origin` یک نام قراردادی و پیش‌فرض رایج برای Remote اصلی است.

این نام ویژگی خاص یا دستور جداگانه‌ای نیست؛ می‌توانیم نام دیگری نیز انتخاب کنیم.

برای مثال:

```
git remote add github https://github.com/username/MyProject.git
```

یا:

```
git remote add upstream https://github.com/owner/project.git
```

در پروژه‌های معمولی که یک Remote اصلی دارند، استفاده از `origin` رایج‌تر است.

git-remote Documentation+1

## **5. ساخت حساب GitHub**

برای استفاده از GitHub ابتدا باید یک حساب کاربری داشته باشیم.

[GitHub Vs. Bitbucket: Which Code Hosting Platform is Best? - Hatica](https://images.openai.com/static-rsc-4/h6nY0yf7JsEycY0Sx4mRb8nNKCcIcOBcXiDBB5zoyQB53kJfJ3b9fumZfym32-9QtI9bMIOfte8A4pxGn5j31kvTkB5L6rFXiUBQgJque7-Zjv7CR_c2oXmVt6Bh1m44flmqva6djfbFywIxlr_rYABjp8Znp5gQnvWf0wXwtYs?purpose=inline)

**GitHub**

پلتفرم میزبانی و مدیریت پروژه‌های Git

[ورود به وب‌سایت GitHub](https://github.com/?utm_source=chatgpt.com)

مراحل ساخت حساب:

1. وارد وب‌سایت GitHub شو.
2. گزینه Sign up را انتخاب کن.
3. آدرس ایمیل خود را وارد کن.
4. یک Password مناسب انتخاب کن.
5. مراحل تأیید حساب را تکمیل کن.
6. وارد حساب کاربری خود شو.

### **نکته درباره ایمیل Git**

بهتر است ایمیلی که در تنظیمات Git استفاده می‌کنی با ایمیل حساب GitHub هماهنگ باشد؛ به‌خصوص اگر می‌خواهی Commitها به حساب GitHub تو نسبت داده شوند.

البته GitHub می‌تواند چند ایمیل تأییدشده را به حساب متصل کند.

## **6. ساخت Repository در GitHub**

پس از ورود به حساب GitHub باید یک Repository جدید ایجاد کنیم.

### **مرحله 1: ورود به بخش Repository**

از صفحه اصلی GitHub روی گزینه New یا بخش ساخت Repository کلیک کن.

[github 블로그 시작하기 | KTW의 개발 블로그](https://images.openai.com/static-rsc-4/5MeKoIUxowkOHzMcJSS-uzpeWsqWLZSSwf-CSytmCNlQW6tVzGeEKBu_IIlDj3qboX-Se04gVuNEou_w0-1Ci7D_MdcNJ1ePfF-bPIhd0AQ0rf3Yz0VvNmxNH0QCgBe0G2D8MFzEn5qP9FRozBYHkVH2F8o1OXWpIUt7eslT-lc?purpose=inline)

[ktw-dev.github.io](https://ktw-dev.github.io/posts/github-%EB%B8%94%EB%A1%9C%EA%B7%B8-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0/?utm_source=chatgpt.com)

### **مرحله 2: وارد کردن اطلاعات Repository**

در صفحه ساخت Repository چند گزینه مشاهده می‌کنی.

[A Beginner’s Guide to Git — How to Start and Create your First Repository](https://images.openai.com/static-rsc-4/ANrNdU4XtRS0DEO-wLjALxq2jGMCCp4CQCtejHL6KAVJC0Rh-YtMK98_tergWNNBMUsUgUa6fdzJxhwpd4kaVT56HhxIox9WCU7et7H13qrypVjdU9y46QNXhdyhQft7yDIBKB1B622LgQhaXlaWXxLuKPedCxVxBNUsouPvw3w?purpose=inline)

[freecodecamp.org](https://www.freecodecamp.org/news/a-beginners-guide-to-git-how-to-create-your-first-github-project-c3ff53f56861/?utm_source=chatgpt.com)

|گزینه|توضیح|
|---|---|
|Owner|مالک Repository|
|Repository name|نام Repository|
|Description|توضیح کوتاه درباره پروژه|
|Public|قابل مشاهده برای عموم|
|Private|فقط قابل دسترسی برای افراد مجاز|
|Add a README file|ساخت خودکار README|
|Add .gitignore|انتخاب الگوی Ignore|
|Choose a license|انتخاب مجوز پروژه|

### **مرحله 3: انتخاب نام Repository**

برای مثال:

```
HTML-Doc
```

### **مرحله 4: نوشتن Description**

برای Repository آموزشی HTML می‌توانیم از این توضیح استفاده کنیم:

```
A Persian HTML learning repository containing
structured documentation, practical examples,
and exercises for learning HTML.
```

### **مرحله 5: انتخاب Public یا Private**

**Public Repository**

هر شخصی می‌تواند محتوای Repository را مشاهده کند. این گزینه برای جزوه‌ها، پروژه‌های آموزشی و نمونه‌کدهای عمومی مناسب است.

**Private Repository**

فقط مالک و افرادی که دسترسی دریافت کرده‌اند می‌توانند Repository را مشاهده کنند.

### **مرحله 6: ساخت Repository**

پس از تکمیل گزینه‌ها، روی Create repository کلیک کن.

اکنون Repository تو در GitHub ایجاد شده است.

**نکته:** اگر Repository محلی از قبل Commit دارد، برای اتصال ساده‌تر معمولاً بهتر است هنگام ساخت Repository آنلاین، گزینه‌های ایجاد خودکار README، `.gitignore` و License را انتخاب نکنی؛ زیرا ممکن است تاریخچه اولیه Remote با تاریخچه محلی متفاوت شود. در ادامه این حالت را بررسی می‌کنیم.

## **7. آشنایی با آدرس Repository**

هر Repository در GitHub یک آدرس اینترنتی دارد.

برای مثال:

```
https://github.com/username/HTML-Doc
```

اما برای اتصال Git معمولاً از آدرس Clone استفاده می‌کنیم:

```
https://github.com/username/HTML-Doc.git
```

این آدرس را می‌توانیم از دکمه Code در صفحه Repository دریافت کنیم.

[Cloning a repository - GitHub Docs](https://images.openai.com/static-rsc-4/lLr4eKjThzxcAZeEspNGdup12KI39GidDnczv1pvdZ-M6-AWPP69YMANpR4XhTOHL34K30LRrCG8Xopj2QCf6eQAtT5Z8nD7KCs1RF21gi3Neyq0BU56JuAY9xyQCqPgTDWx2p8_gk6V3dOXaKYJzidBBCPmMaWe79VosEiF-6U?purpose=inline)

[docs.github.com](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?platform=mac&utm_source=chatgpt.com)

GitHub معمولاً دو روش اصلی برای اتصال Git ارائه می‌دهد:

- HTTPS
- SSH

در ادامه هر دو روش را بررسی می‌کنیم.

## **8. روش‌های اتصال به GitHub**

برای اتصال Repository محلی به GitHub دو روش متداول وجود دارد.

### **8.1. اتصال با HTTPS**

در این روش از آدرس HTTPS استفاده می‌کنیم.

مثال:

```
https://github.com/username/HTML-Doc.git
```

اتصال با HTTPS برای شروع کار ساده است و به ساخت SSH Key نیاز ندارد.

برای عملیات نیازمند احراز هویت، GitHub از روش‌هایی مانند Personal Access Token یا Credential Manager استفاده می‌کند. رمز عبور عادی حساب GitHub دیگر روش معتبر احراز هویت Git از طریق HTTPS نیست.

مزایا:

- راه‌اندازی ساده
- مناسب برای افراد مبتدی
- امکان استفاده از Credential Manager
- سازگاری مناسب با شبکه‌های مختلف

### **8.2. اتصال با SSH**

در روش SSH از یک جفت کلید رمزنگاری استفاده می‌کنیم:

- Private Key: روی کامپیوتر خودمان باقی می‌ماند.
- Public Key: در تنظیمات حساب GitHub قرار می‌گیرد.

نمونه آدرس SSH:

```
git@github.com:username/HTML-Doc.git
```

مزایا:

- احراز هویت بدون وارد کردن مکرر اطلاعات حساب
- مناسب برای کارهای توسعه روزمره
- امنیت مبتنی بر کلید عمومی و خصوصی

برای استفاده از SSH باید ابتدا SSH Key بسازیم و کلید عمومی را به GitHub اضافه کنیم. این موضوع در فصل اختصاصی GitHub SSH بررسی خواهد شد.

GitHub+1

### **مقایسه HTTPS و SSH**

|ویژگی|HTTPS|SSH|
|---|---|---|
|نوع آدرس|`https://...`|`git@...`|
|نیاز به SSH Key|خیر|بله|
|راه‌اندازی اولیه|ساده‌تر|نیازمند تنظیم کلید|
|احراز هویت|Token یا Credential Manager|SSH Key|
|مناسب افراد مبتدی|بسیار مناسب|پس از یادگیری SSH|

## **9. اتصال Repository محلی به GitHub**

فرض کنیم یک Repository محلی داریم و می‌خواهیم آن را به GitHub متصل کنیم.

ساختار پروژه:

```
HTML-Doc/
│
├── README.md
├── index.html
├── css/
│   └── style.css
│
└── examples/
    └── example.html
```

ابتدا باید وارد پوشه پروژه شویم:

```
cd HTML-Doc
```

### **مرحله 1: بررسی وضعیت Repository**

```
git status
```

اگر قبلاً Git را راه‌اندازی نکرده‌ایم:

```
git init
```

### **مرحله 2: بررسی Branch فعلی**

```
git branch
```

اگر Branch فعلی `master` است و قصد داریم از `main` استفاده کنیم:

```
git branch -M main
```

این دستور نام Branch فعلی را به `main` تغییر می‌دهد.

### **مرحله 3: ثبت تغییرات محلی**

اگر هنوز Commit ایجاد نکرده‌ایم:

```
git add .
git commit -m "Initial project setup"
```

### **مرحله 4: اضافه کردن Remote**

آدرس Repository را از GitHub کپی می‌کنیم.

سپس:

```
git remote add origin https://github.com/username/HTML-Doc.git
```

در این دستور:

- `git remote`: مدیریت Repositoryهای راه دور
- `add`: اضافه کردن Remote جدید
- `origin`: نام Remote
- آدرس پایانی: آدرس Repository در GitHub

### **مرحله 5: بررسی اتصال**

```
git remote -v
```

خروجی احتمالی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

اگر چنین خروجی‌ای مشاهده کردی، Remote با موفقیت به Repository محلی اضافه شده است.

### **مرحله 6: ارسال پروژه به GitHub**

```
git push -u origin main
```

این دستور تغییرات Branch محلی `main` را به Branch راه دور `main` ارسال می‌کند.

گزینه `-u` همان `--set-upstream` است و ارتباط Upstream را برای Push و Pullهای بعدی تنظیم می‌کند.

پس از این مرحله معمولاً می‌توانیم از دستور ساده زیر استفاده کنیم:

```
git push
```

GitHub Docs+1

## **10. آشنایی با دستور git remote**

دستور `git remote` برای مدیریت Remoteهای Repository استفاده می‌شود.

### **10.1. مشاهده نام Remoteها**

```
git remote
```

خروجی:

```
origin
```

### **10.2. مشاهده نام و آدرس Remoteها**

```
git remote -v
```

خروجی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

### **10.3. نمایش اطلاعات یک Remote**

```
git remote show origin
```

این دستور اطلاعاتی درباره Remote، Branchها و وضعیت Tracking نمایش می‌دهد.

### **10.4. مشاهده آدرس یک Remote**

```
git remote get-url origin
```

### **10.5. تغییر آدرس Remote**

اگر آدرس Repository تغییر کرده باشد:

```
git remote set-url origin https://github.com/username/New-Repo.git
```

### **10.6. تغییر نام Remote**

```
git remote rename origin github
```

اکنون نام Remote به `github` تغییر کرده است.

### **10.7. حذف Remote**

```
git remote remove origin
```

یا:

```
git remote rm origin
```

این دستور فقط تنظیمات Remote را از Repository محلی حذف می‌کند؛ Repository آنلاین را از GitHub پاک نمی‌کند.

### **جدول مرجع دستورهای git remote**

|دستور|کاربرد|
|---|---|
|`git remote`|نمایش نام Remoteها|
|`git remote -v`|نمایش نام و URL|
|`git remote add`|اضافه کردن Remote|
|`git remote show`|نمایش اطلاعات Remote|
|`git remote get-url`|مشاهده URL|
|`git remote set-url`|تغییر URL|
|`git remote rename`|تغییر نام Remote|
|`git remote remove`|حذف Remote محلی|

git-remote Documentation+1

## **11. ارسال تغییرات به GitHub (Git Push)**

پس از اتصال Repository محلی به GitHub، می‌توانیم تغییرات را به Remote ارسال کنیم.

فرض کنیم فایل زیر را تغییر داده‌ایم:

```
index.html
```

ابتدا تغییرات را Stage می‌کنیم:

```
git add index.html
```

سپس Commit می‌سازیم:

```
git commit -m "Update homepage"
```

در نهایت تغییرات را Push می‌کنیم:

```
git push
```

### **چرا ابتدا Commit و سپس Push؟**

چون Push، تغییرات ثبت‌شده در Commitها را ارسال می‌کند.

```
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
       |
       | git push
       v
Remote Repository
```

### **ارسال یک Branch مشخص**

```
git push origin feature/login
```

در این دستور Branch محلی `feature/login` به Remote با نام `origin` ارسال می‌شود.

### **ارسال اولین Branch**

```
git push -u origin main
```

بعد از تنظیم Upstream:

```
git push
```

کافی است.

## **12. دریافت تغییرات از GitHub**

گاهی تغییرات Repository آنلاین از طریق GitHub یا توسط اعضای تیم ایجاد می‌شوند.

برای دریافت این تغییرات از دستورهای Fetch و Pull استفاده می‌کنیم.

### **12.1. استفاده از git fetch**

```
git fetch origin
```

این دستور اطلاعات جدید Remote را دریافت می‌کند و Remote-tracking Branchها را به‌روزرسانی می‌کند، اما تغییرات را خودکار وارد Working Branch فعلی نمی‌کند.

برای مشاهده Branchهای راه دور:

```
git branch -r
```

### **12.2. استفاده از git pull**

```
git pull
```

این دستور اطلاعات Remote را دریافت می‌کند و سپس طبق تنظیمات Pull، آن‌ها را با Branch فعلی ادغام یا Rebase می‌کند.

### **تفاوت Fetch و Pull**

|ویژگی|Fetch|Pull|
|---|---|---|
|دریافت اطلاعات Remote|بله|بله|
|ادغام خودکار در Branch فعلی|خیر|طبق تنظیمات، بله|
|تغییر Working Directory|معمولاً خیر|ممکن است|
|مناسب بررسی قبل از ادغام|بله|کمتر|

### **مثال عملی**

```
git fetch origin

git log --oneline HEAD..origin/main
```

در این مرحله می‌توانیم Commitهای جدید Remote را بررسی کنیم.

اگر تصمیم به ادغام گرفتیم:

```
git merge origin/main
```

یا در حالت ساده‌تر:

```
git pull origin main
```

**نکته:** اگر تغییرات محلی Commit نشده باشند، Pull ممکن است به دلیل احتمال تداخل متوقف شود. قبل از Pull وضعیت Repository را بررسی کن.

## **13. اتصال Repository موجود در GitHub به کامپیوتر (Git Clone)**

تا اینجا یاد گرفتیم چگونه یک Repository محلی را به GitHub متصل کنیم.

اما گاهی Repository از قبل در GitHub وجود دارد و می‌خواهیم آن را روی کامپیوتر دریافت کنیم.

برای این کار از `git clone` استفاده می‌کنیم.

### **مرحله 1: دریافت آدرس Repository**

در GitHub وارد صفحه Repository شو و از گزینه Code آدرس HTTPS یا SSH را کپی کن.

### **مرحله 2: اجرای Clone**

```
git clone https://github.com/username/HTML-Doc.git
```

Git یک پوشه با نام Repository ایجاد می‌کند و فایل‌ها و تاریخچه موردنیاز را دریافت می‌کند.

### **مرحله 3: ورود به پوشه**

```
cd HTML-Doc
```

### **مرحله 4: بررسی Remote**

```
git remote -v
```

خروجی احتمالی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

نکته مهم: وقتی از `git clone` استفاده می‌کنیم، Git معمولاً Remote اصلی را با نام `origin` به‌صورت خودکار تنظیم می‌کند. بنابراین نیازی نیست دوباره `git remote add origin` اجرا کنیم.

Working with Remotes+1

## **14. تفاوت git init و git clone**

این دو دستور هر دو برای شروع کار با Repository استفاده می‌شوند، اما کاربرد متفاوتی دارند.

|ویژگی|`git init`|`git clone`|
|---|---|---|
|کاربرد|ساخت Repository محلی جدید|دریافت Repository موجود|
|نیاز به Repository آنلاین|خیر|معمولاً بله|
|دریافت تاریخچه قبلی|خیر|بله|
|ساخت Remote خودکار|خیر|معمولاً `origin`|
|ساخت پوشه پروژه|فقط در صورت نیاز با دستور جداگانه|معمولاً خودکار|

### **استفاده از git init**

```
mkdir MyProject
cd MyProject

git init
```

این روش زمانی مناسب است که می‌خواهیم پروژه‌ای را از صفر شروع کنیم.

### **استفاده از git clone**

```
git clone https://github.com/username/MyProject.git
```

این روش زمانی مناسب است که Repository از قبل وجود دارد.

## **15. دو سناریوی اصلی اتصال Git و GitHub**

باید این تفاوت را به‌خوبی یاد بگیری؛ چون در پروژه‌های واقعی بسیار مهم است.

### **سناریو اول: Repository محلی از قبل وجود دارد**

فرض کن پروژه‌ای روی کامپیوتر ساخته‌ای و اکنون می‌خواهی آن را در GitHub منتشر کنی.

```
Local Repository
       |
       | git remote add origin
       v
Remote Connection
       |
       | git push -u origin main
       v
GitHub Repository
```

دستورها:

```
git init

git add .

git commit -m "Initial commit"

git remote add origin https://github.com/username/MyProject.git

git push -u origin main
```

این سناریو برای پروژه‌هایی مناسب است که ابتدا به‌صورت محلی ایجاد شده‌اند.

### **سناریو دوم: Repository ابتدا در GitHub ساخته شده است**

فرض کن Repository را در GitHub ایجاد کرده‌ای و اکنون می‌خواهی آن را روی کامپیوتر دریافت کنی.

```
GitHub Repository
       |
       | git clone
       v
Local Repository
       |
       | Modify
       v
  git commit
       |
       | git push
       v
GitHub Repository
```

دستورها:

```
git clone https://github.com/username/MyProject.git

cd MyProject

git status
```

در این حالت Remote به‌صورت خودکار تنظیم شده است.

## **16. مشکل مهم: Repository محلی و Remote هر دو Commit دارند**

یکی از مشکلات رایج هنگام اتصال Git به GitHub زمانی اتفاق می‌افتد که:

- Repository محلی از قبل Commit داشته باشد.
- Repository آنلاین نیز به‌صورت مستقل Commit اولیه داشته باشد.

برای مثال:

Repository محلی:

```
Initial Local Commit
       |
       v
Add HTML Files
```

Repository آنلاین:

```
Initial Remote Commit
       |
       v
Add README
```

در این حالت دو تاریخچه مستقل وجود دارد.

اگر بخواهیم آن‌ها را مستقیماً Push کنیم، ممکن است با خطای زیر مواجه شویم:

```
! [rejected] main -> main (fetch first)
```

### **راه‌حل**

ابتدا تغییرات Remote را دریافت می‌کنیم:

```
git pull origin main --allow-unrelated-histories
```

اگر Merge Conflict ایجاد شد، آن را حل می‌کنیم.

سپس:

```
git add .
git commit -m "Merge remote and local histories"
```

و در نهایت:

```
git push origin main
```

**هشدار:** گزینه `--allow-unrelated-histories` فقط زمانی مناسب است که واقعاً دو تاریخچه مستقل را قصد داریم ادغام کنیم. در شرایط معمول بهتر است از ابتدا یک تاریخچه مشترک داشته باشیم.

اگر Repository آنلاین هنوز اطلاعات مهمی ندارد و قرار است تاریخچه محلی جایگزین آن شود، راه‌حل ممکن است متفاوت باشد؛ قبل از Force Push باید مطمئن شویم هیچ Commit مهمی از بین نمی‌رود.

## **17. احراز هویت هنگام اتصال به GitHub**

هنگام اجرای دستورهایی مانند `git push`، GitHub باید مطمئن شود که اجازه دسترسی به Repository را داریم.

### **17.1. احراز هویت با HTTPS**

اگر از HTTPS استفاده می‌کنیم، برای عملیات نیازمند احراز هویت باید از روش‌های معتبر GitHub استفاده کنیم.

روش‌های رایج:

- Personal Access Token (PAT)
- Git Credential Manager
- ابزار GitHub CLI

نکته: GitHub دیگر Password معمولی حساب را برای Git Authentication از طریق HTTPS قبول نمی‌کند.

### **17.2. Personal Access Token**

Personal Access Token یک توکن است که می‌تواند برای احراز هویت و دسترسی به Repositoryها استفاده شود.

برای مثال، هنگام Push ممکن است Git اطلاعات زیر را درخواست کند:

```
Username: your-username
Password: your-token
```

در این حالت باید Token را به‌عنوان Password وارد کنیم.

نکته امنیتی

- Token را داخل کد قرار نده.
    
- Token را در GitHub Repository ذخیره نکن.
    
- آن را برای دیگران ارسال نکن.
- فقط مجوزهای موردنیاز را به Token بده.
- در صورت افشا شدن، آن را Revoke کن.

### **17.3. استفاده از Git Credential Manager**

Git Credential Manager ابزاری برای مدیریت اطلاعات احراز هویت است.

با استفاده از آن می‌توانیم به‌جای وارد کردن مکرر اطلاعات حساب، احراز هویت را از طریق روش‌های امن مدیریت کنیم.

برای اطلاعات بیشتر:

[Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager?utm_source=chatgpt.com)

### **17.4. احراز هویت با SSH**

در روش SSH به جای Token از کلیدهای عمومی و خصوصی استفاده می‌کنیم.

ساختار کلی:

```
Your Computer
     |
     | Private Key
     |
     v
SSH Authentication
     |
     | Public Key Verification
     |
     v
GitHub
```

برای آشنایی کامل با ساخت SSH Key، افزودن آن به GitHub و تست اتصال، فصل اختصاصی GitHub SSH را مطالعه خواهیم کرد.

## **18. خطاهای رایج هنگام اتصال به GitHub**

### **خطای 1: remote origin already exists**

پیام:

```
error: remote origin already exists.
```

علت: قبلاً Remoteای با نام `origin` تعریف شده است.

بررسی:

```
git remote -v
```

اگر فقط قصد تغییر آدرس را داریم:

```
git remote set-url origin https://github.com/username/MyProject.git
```

### **خطای 2: Repository not found**

پیام:

```
fatal: repository not found
```

دلایل احتمالی:

- آدرس Repository اشتباه است.
- Repository حذف شده است.
- به Repository خصوصی دسترسی نداریم.
- نام Owner یا Repository اشتباه وارد شده است.

راه‌حل:

```
git remote -v
```

آدرس را بررسی کن و مطمئن شو به Repository موردنظر دسترسی داری.

### **خطای 3: Authentication failed**

علت‌های احتمالی:

- Token نامعتبر است.
- Token منقضی شده است.
- مجوزهای لازم به Token داده نشده‌اند.
- اطلاعات ذخیره‌شده در Credential Manager اشتباه هستند.

راه‌حل: احراز هویت را دوباره تنظیم کن و Token معتبر با مجوزهای مناسب بساز.

### **خطای 4: Failed to push some refs**

پیام:

```
! [rejected] main -> main (fetch first)
```

علت: Remote دارای Commitهایی است که در Repository محلی وجود ندارند.

راه‌حل معمول:

```
git fetch origin

git pull origin main

git push origin main
```

اگر Conflict ایجاد شد، ابتدا باید آن را حل کنیم.

### **خطای 5: src refspec main does not match any**

پیام:

```
error: src refspec main does not match any
```

دلایل احتمالی:

- هنوز Commitی ایجاد نکرده‌ایم.
- Branch محلی `main` وجود ندارد.
- نام Branch را اشتباه وارد کرده‌ایم.

بررسی:

```
git branch
```

اگر هنوز Commit نداریم:

```
git add .

git commit -m "Initial commit"
```

اگر Branch فعلی `master` است و می‌خواهیم آن را `main` کنیم:

```
git branch -M main
```

سپس:

```
git push -u origin main
```

## **19. Best Practices هنگام کار با GitHub Remote**

1. قبل از اضافه کردن Remote، آدرس Repository را بررسی کن.
2. از نام `origin` برای Remote اصلی استفاده کن.
3. پس از اضافه کردن Remote، با `git remote -v` آن را بررسی کن.
4. قبل از Push، وضعیت Repository را با `git status` بررسی کن.
5. قبل از Pull، تغییرات محلی ثبت‌نشده را بررسی کن.
6. از Token یا SSH برای احراز هویت استفاده کن.
7. اطلاعات محرمانه را وارد Repository نکن.
8. برای Repositoryهای تیمی از Branchهای مستقل استفاده کن.
9. قبل از ادغام تاریخچه‌های مستقل، ساختار Commitها را بررسی کن.
10. از Force Push بدون آگاهی از پیامدهای آن خودداری کن.
11. برای پروژه‌های موجود در GitHub از `git clone` استفاده کن.
12. برای پروژه‌های محلی موجود از `git remote add` استفاده کن.

## **20. جدول مرجع دستورات این فصل**

|دستور|کاربرد|
|---|---|
|`git remote`|نمایش نام Remoteها|
|`git remote -v`|نمایش آدرس Remoteها|
|`git remote add origin <url>`|اتصال Remote جدید|
|`git remote show origin`|مشاهده اطلاعات Remote|
|`git remote get-url origin`|دریافت آدرس Remote|
|`git remote set-url origin <url>`|تغییر آدرس Remote|
|`git remote rename origin github`|تغییر نام Remote|
|`git remote remove origin`|حذف Remote|
|`git push`|ارسال Commitها|
|`git push -u origin main`|ارسال و تنظیم Upstream|
|`git pull`|دریافت و ادغام یا Rebase طبق تنظیمات|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git clone <url>`|دریافت Repository|
|`git branch -r`|نمایش Remote-tracking Branchها|
|`git branch -a`|نمایش Local و Remote-tracking Branchها|

## **21. واژه‌نامه Git Remote**

|اصطلاح|معنی|
|---|---|
|Remote Repository|مخزن راه دور|
|Local Repository|مخزن محلی|
|Remote|نام و تنظیمات اتصال به مخزن راه دور|
|Origin|نام رایج Remote اصلی|
|Upstream|مخزن یا Branch مرجع برای دریافت و ارسال تغییرات|
|Clone|دریافت یک Repository موجود|
|Push|ارسال Commitها به Remote|
|Pull|دریافت و ادغام یا Rebase تغییرات|
|Fetch|دریافت اطلاعات Remote بدون ادغام در Branch فعلی|
|HTTPS|پروتکل ارتباطی امن|
|SSH|پروتکل ارتباطی امن مبتنی بر کلید|
|PAT|Personal Access Token|
|Credential Manager|ابزار مدیریت اطلاعات احراز هویت|
|Remote-tracking Branch|اشاره‌گر محلی به وضعیت Branch راه دور|
|Authentication|احراز هویت|
|Authorization|تعیین سطح دسترسی|
|Repository URL|آدرس Repository|
|GitHub|پلتفرم میزبانی Repositoryهای Git|

## **22. تمرین‌ها**

### **تمرین 1 - ساخت Repository در GitHub**

یک Repository با نام `Git-Practice` در GitHub ایجاد کن.

شرایط:

1. Repository از نوع Public باشد.
2. Description مناسبی داشته باشد.
3. هنگام ساخت، README را به‌صورت خودکار ایجاد نکن.
4. آدرس HTTPS آن را کپی کن.

### **تمرین 2 - اتصال Repository محلی**

یک پوشه با نام `Git-Practice` در کامپیوتر بساز.

سپس:

1. Git را در آن راه‌اندازی کن.
2. یک فایل `README.md` ایجاد کن.
3. یک Commit بساز.
4. Remote را با نام `origin` اضافه کن.
5. اتصال را بررسی کن.

### **تمرین 3 - Push کردن پروژه**

پروژه تمرین قبل را به GitHub ارسال کن.

شرایط:

- Branch اصلی `main` باشد.
- اولین Push با تنظیم Upstream انجام شود.
- پس از Push، Repository را در مرورگر بررسی کن.

### **تمرین 4 - Clone کردن Repository**

یک Repository عمومی را از GitHub انتخاب کن و آن را Clone کن.

سپس:

1. وارد پوشه پروژه شو.
2. Remote را بررسی کن.
3. Branchهای موجود را نمایش بده.
4. یک فایل جدید بساز.
5. آن را Commit کن.

### **تمرین 5 - مدیریت Remote**

در یک Repository آزمایشی:

1. Remote با نام `origin` ایجاد کن.
2. Remoteها را مشاهده کن.
3. نام Remote را به `github` تغییر بده.
4. آدرس آن را مشاهده کن.
5. Remote را حذف کن.

### **تمرین 6 - تفاوت Fetch و Pull**

یک Repository در GitHub ایجاد کن و آن را Clone کن.

سپس:

1. یک تغییر از طریق وب‌سایت GitHub ایجاد و Commit کن.
2. در کامپیوتر `git fetch` اجرا کن.
3. با `git status` و `git log` وضعیت را بررسی کن.
4. با `git pull` تغییرات را وارد Branch محلی کن.
5. فایل تغییرکرده را بررسی کن.

## **23. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

از صفحه GitHub وارد New Repository شو و اطلاعات زیر را وارد کن:

```
Repository name: Git-Practice
Description: A repository for practicing Git and GitHub.
Visibility: Public
Initialize README: Disabled
```

پس از ساخت، آدرس HTTPS را کپی کن.

### **پاسخ تمرین 2**

```
mkdir Git-Practice

cd Git-Practice

git init

touch README.md

git add README.md

git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/username/Git-Practice.git

git remote -v
```

### **پاسخ تمرین 3**

```
git push -u origin main
```

بعد از اجرای موفق:

```
git push
```

### **پاسخ تمرین 4**

```
git clone https://github.com/username/Repository.git

cd Repository

git remote -v

git branch -a
```

سپس:

```
git add .

git commit -m "Add practice file"
```

### **پاسخ تمرین 5**

```
git remote add origin https://github.com/username/Git-Practice.git

git remote -v

git remote rename origin github

git remote get-url github

git remote remove github
```

### **پاسخ تمرین 6**

پس از ایجاد Commit در GitHub:

```
git fetch origin
```

برای مشاهده Commitهای Remote که هنوز در Branch محلی نیستند:

```
git log --oneline HEAD..origin/main
```

سپس:

```
git pull origin main
```

اکنون تغییرات Remote وارد Branch فعلی شده‌اند.

## **24. Mini Project - انتشار یک پروژه محلی در GitHub**

پروژه عملی

در این پروژه قرار است یک Repository محلی را به GitHub متصل کنیم و آن را به‌صورت آنلاین منتشر کنیم.

**نام پروژه:** `Python-Calculator`

### **مرحله 1: ایجاد پروژه**

```
mkdir Python-Calculator

cd Python-Calculator

git init
```

### **مرحله 2: ساخت فایل‌ها**

ساختار:

```
Python-Calculator/
│
├── README.md
├── main.py
│
└── tests/
    └── test_calculator.py
```

### **مرحله 3: نوشتن برنامه**

در فایل `main.py`:

```
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b


def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")

    return a / b
```

### **مرحله 4: ثبت اولین Commit**

```
git add .

git commit -m "Initial calculator implementation"
```

### **مرحله 5: ساخت Repository در GitHub**

نام Repository:

```
Python-Calculator
```

هنگام ساخت، README را به‌صورت خودکار ایجاد نکن؛ زیرا فایل README را از قبل در Repository محلی ساخته‌ایم.

### **مرحله 6: اتصال Remote**

```
git remote add origin https://github.com/username/Python-Calculator.git
```

### **مرحله 7: بررسی اتصال**

```
git remote -v
```

### **مرحله 8: ارسال پروژه**

```
git branch -M main

git push -u origin main
```

### **مرحله 9: ایجاد تغییر جدید**

تابع جدیدی به برنامه اضافه کن.

```
def power(a, b):
    return a ** b
```

سپس:

```
git add main.py

git commit -m "Add power operation"

git push
```

### **مرحله 10: بررسی GitHub**

وارد Repository در GitHub شو و بررسی کن:

- فایل‌های پروژه وجود داشته باشند.
- Commitها نمایش داده شوند.
- Branch اصلی `main` باشد.
- آخرین تغییرات در GitHub قابل مشاهده باشند.

### **معیار تکمیل پروژه**

- Repository محلی ساخته شده باشد.
- حداقل 2 Commit داشته باشد.
- Repository آنلاین ساخته شده باشد.
- Remote با نام `origin` تنظیم شده باشد.
- Branch اصلی `main` باشد.
- اولین Push موفق باشد.
- Commit دوم نیز Push شده باشد.
- پروژه در GitHub قابل مشاهده باشد.

## **25. سوالات مرور و مصاحبه**

**سوال 1: تفاوت Git و GitHub چیست؟**
پاسخ: Git یک سیستم کنترل نسخه است؛ GitHub یک پلتفرم آنلاین برای میزبانی Repositoryهای Git و همکاری روی آن‌هاست.

**سوال 2: Remote Repository چیست؟**
پاسخ: نسخه‌ای از Repository است که در مکانی دیگر، معمولاً روی یک سرور، نگهداری می‌شود.

**سوال 3: origin چیست؟**
پاسخ: یک نام قراردادی و رایج برای Remote اصلی Repository است.

**سوال 4: دستور** `git remote add` **چه کاری انجام می‌دهد؟**
پاسخ: یک Remote جدید با نام و URL مشخص به Repository محلی اضافه می‌کند.

**سوال 5: تفاوت** `git remote -v` **و** `git remote` **چیست؟**
پاسخ: اولی آدرس Remoteها را نیز نمایش می‌دهد؛ دومی فقط نام آن‌ها را.

**سوال 6: تفاوت** `git init` **و** `git clone` **چیست؟**
پاسخ: `git init` یک Repository جدید ایجاد می‌کند؛ `git clone` یک Repository موجود را دریافت می‌کند.

**سوال 7: چرا از** `git push -u origin main` **استفاده می‌کنیم؟**
پاسخ: برای ارسال Branch و تنظیم Upstream آن.

**سوال 8: آیا** `git fetch` **تغییرات را وارد فایل‌های پروژه می‌کند؟**
پاسخ: خیر. Fetch اطلاعات Remote را دریافت می‌کند، اما آن‌ها را به‌صورت خودکار با Branch فعلی ادغام نمی‌کند.

**سوال 9: آیا حذف Remote باعث حذف Repository آنلاین می‌شود؟**
پاسخ: خیر. فقط تنظیمات اتصال محلی حذف می‌شود.

**سوال 10: اگر Repository محلی و آنلاین هر دو Commit مستقل داشته باشند چه اتفاقی می‌افتد؟**
پاسخ: ممکن است Push رد شود و لازم باشد تاریخچه‌ها را دریافت و در صورت لزوم ادغام کنیم.

## **26. جمع‌بندی**

در این فصل یاد گرفتیم چگونه Git را به GitHub متصل کنیم و پروژه‌های محلی خود را در فضای آنلاین منتشر کنیم.

مهم‌ترین دستورهای این فصل:

```
# Add remote
git remote add origin <url>

# Verify remote
git remote -v

# Push local branch
git push -u origin main

# Push future changes
git push

# Fetch remote changes
git fetch origin

# Pull remote changes
git pull

# Clone repository
git clone <url>

# Change remote URL
git remote set-url origin <url>

# Remove remote
git remote remove origin
```

### **نقشه کلی اتصال Git به GitHub**

**Local Repository**

پروژه روی کامپیوتر

**git remote add origin**

تنظیم اتصال به Remote

**git push -u origin main**

ارسال Commitها

**GitHub Repository**

نسخه آنلاین پروژه

---