# **فصل 9 - دریافت Branch از Repository راه دور در Git (Git Pull Branch from Remote)**

## **1. مقدمه**

در فصل‌های قبلی با نحوه ساخت Branch در GitHub و ارسال تغییرات از Repository محلی به Remote آشنا شدیم.

حالا فرض کن یک Branch جدید در GitHub ساخته شده است؛ اما این Branch هنوز در Repository محلی تو وجود ندارد.

برای مثال:

- در GitHub یک Branch با نام `html-skeleton` ساخته‌ای.
    
- Repository محلی تو فقط Branch اصلی یعنی `main` را دارد.
    
- می‌خواهی Branch جدید را دریافت کنی و روی آن کار کنی.

در چنین شرایطی باید ابتدا اطلاعات Repository راه دور را دریافت کنی، Branchهای موجود را بررسی کنی و سپس Branch موردنظر را در محیط محلی فعال کنی.

این فرایند با دستورهای `git fetch`، `git branch` و `git switch` انجام می‌شود.

در این فصل یاد می‌گیری:

- چگونه Branchهای Remote را دریافت کنی.
    
- تفاوت Local Branch و Remote-tracking Branch چیست.
    
- چگونه Branchهای Remote را مشاهده کنی.
    
- چگونه یک Branch موجود در GitHub را در سیستم محلی فعال کنی.
    
- چگونه برای Branch محلی، Upstream تنظیم کنی.
    
- چگونه تغییرات Branch را به‌روزرسانی کنی.
    
- چگونه خطاهای رایج هنگام دریافت Branch را برطرف کنی.

## **2. مفهوم Pull کردن یک Branch از GitHub**

فرض کن Repository تو در GitHub دارای ساختار زیر است:

```
Repository
│
├── main
│
└── html-skeleton
```

اما در سیستم محلی فقط Branch اصلی وجود دارد:

```
Repository
│
└── main
```

در این وضعیت، Branch به نام `html-skeleton` در GitHub وجود دارد، اما هنوز یک Branch محلی مستقل با همین نام ایجاد نکرده‌ای.

برای دریافت آن، ابتدا باید اطلاعات Remote را به‌روزرسانی کنی.

```
git fetch origin
```

سپس می‌توانی Branchهای موجود را بررسی کنی:

```
git branch -a
```

خروجی احتمالی:

```
* main
  remotes/origin/html-skeleton
  remotes/origin/main
```

در این خروجی:

- `main` یک Branch محلی است.
    
- `origin/main` یک Remote-tracking Branch است.
    
- `origin/html-skeleton` نیز یک Remote-tracking Branch است.

در نهایت Branch موردنظر را فعال می‌کنی:

```
git switch --track origin/html-skeleton
```

اکنون یک Branch محلی به نام `html-skeleton` ایجاد می‌شود که تغییرات آن را با Branch متناظر در Remote دنبال می‌کند.

## **3. تفاوت Fetch، Pull و Switch**

این 3 دستور کاربردهای متفاوتی دارند.

|دستور|کاربرد|
|---|---|
|`git fetch`|دریافت اطلاعات و Commitهای جدید از Remote|
|`git pull`|دریافت اطلاعات Remote و ادغام آن‌ها با Branch فعال|
|`git switch`|تغییر Branch فعال|

### **دستور Fetch**

```
git fetch origin
```

این دستور اطلاعات Repository راه دور را دریافت می‌کند و Remote-tracking Branchها را به‌روزرسانی می‌کند.

اما Working Directory را به Branch دیگری تغییر نمی‌دهد.

### **دستور Pull**

```
git pull
```

این دستور معمولاً ترکیبی از دو عملیات است:

```
Fetch + Merge
```

یعنی ابتدا تغییرات Remote را دریافت می‌کند و سپس آن‌ها را با Branch فعلی ادغام می‌کند.

### **دستور Switch**

```
git switch html-skeleton
```

این دستور Branch فعال را تغییر می‌دهد.

اگر Branch محلی وجود نداشته باشد، Git در شرایط مناسب می‌تواند آن را از Remote-tracking Branch متناظر ایجاد کند.

**نکته مهم:** برای دریافت یک Branch جدید از GitHub، استفاده از `git fetch` روش دقیق‌تری است؛ زیرا صرفاً اطلاعات Remote را دریافت می‌کند و Branch فعلی را تغییر نمی‌دهد.

## **4. ساختار Local Branch و Remote Branch**

برای درک بهتر این فصل باید 3 مفهوم را از یکدیگر تفکیک کنیم.

### **4.1. Local Branch**

Local Branch شاخه‌ای است که در Repository محلی وجود دارد.

برای مثال:

```
main
html-skeleton
feature/login
```

برای مشاهده Branchهای محلی:

```
git branch
```

### **4.2. Remote Branch**

Remote Branch به شاخه‌ای اشاره دارد که در Repository راه دور، مانند GitHub، وجود دارد.

برای مثال:

```
origin/main
origin/html-skeleton
origin/feature/login
```

در استفاده روزمره Git، این نام‌ها معمولاً به Remote-tracking Branchها اشاره می‌کنند.

### **4.3. Remote-tracking Branch**

Remote-tracking Branch یک مرجع محلی است که آخرین وضعیت شناخته‌شده Git از یک Branch در Remote را نگهداری می‌کند.

برای مثال:

```
origin/main
origin/html-skeleton
```

این Branchها مستقیماً محل کار روزمره تو نیستند؛ بلکه وضعیت Branchهای Remote را نشان می‌دهند.

برای مشاهده آن‌ها:

```
git branch -r
```

برای مشاهده تمام Branchهای محلی و Remote:

```
git branch -a
```

### **مقایسه**

|نوع Branch|مثال|کاربرد|
|---|---|---|
|Local Branch|`main`|کار مستقیم روی پروژه|
|Remote-tracking Branch|`origin/main`|نمایش آخرین وضعیت شناخته‌شده Remote|
|Remote Repository|`origin`|مخزن راه دور مانند GitHub|

## **5. دریافت اطلاعات Branchهای Remote**

برای دریافت آخرین اطلاعات از Remote:

```
git fetch origin
```

در این دستور:

- `git fetch` عملیات دریافت اطلاعات را اجرا می‌کند.
    
- `origin` نام Remote موردنظر است.

اگر چند Remote داشته باشی، می‌توانی Remote دیگری را نیز مشخص کنی:

```
git fetch upstream
```

برای دریافت اطلاعات از تمام Remoteها:

```
git fetch --all
```

برای دریافت اطلاعات و پاک‌سازی Remote-tracking Branchهایی که دیگر در Remote وجود ندارند:

```
git fetch --all --prune
```

### **تفاوت Fetch و تغییر فایل‌ها**

فرض کن در GitHub یک فایل جدید به Branch `html-skeleton` اضافه شده است.

با اجرای دستور زیر:

```
git fetch origin
```

اطلاعات مربوط به Branch دریافت می‌شود، اما فایل‌های Working Directory تو تغییر نمی‌کنند.

برای مشاهده Branch جدید:

```
git branch -r
```

خروجی:

```
origin/main
origin/html-skeleton
```

اکنون Git از وجود این Branch در Remote اطلاع دارد.

## **6. مشاهده تمام Branchها**

برای مشاهده Branchهای محلی:

```
git branch
```

خروجی:

```
* main
```

علامت `*` نشان می‌دهد که در حال حاضر روی Branch `main` قرار داری.

برای مشاهده Branchهای Remote:

```
git branch -r
```

خروجی:

```
origin/html-skeleton
origin/main
```

برای مشاهده تمام Branchها:

```
git branch -a
```

خروجی:

```
* main
  remotes/origin/html-skeleton
  remotes/origin/main
```

در این مرحله مشخص می‌شود که Branch `html-skeleton` در GitHub وجود دارد، اما هنوز Branch محلی آن ساخته نشده است.

## **7. دریافت و فعال‌سازی Branch از Remote**

فرض کنیم Branch زیر در GitHub وجود دارد:

```
origin/html-skeleton
```

اما در Repository محلی فقط Branch `main` وجود دارد.

برای ساخت Branch محلی و اتصال آن به Branch راه دور، دستور زیر را اجرا کن:

```
git switch --track origin/html-skeleton
```

این دستور چند کار انجام می‌دهد:

1. یک Branch محلی با نام `html-skeleton` ایجاد می‌کند.
    
2. Branch محلی را به `origin/html-skeleton` متصل می‌کند.
    
3. Branch جدید را به‌عنوان Branch فعال انتخاب می‌کند.
    
4. Upstream Branch را تنظیم می‌کند.

خروجی احتمالی:

```
branch 'html-skeleton' set up to track 'origin/html-skeleton'.
Switched to a new branch 'html-skeleton'
```

اکنون با اجرای دستور زیر می‌توانی Branchهای محلی را مشاهده کنی:

```
git branch
```

خروجی:

```
* html-skeleton
  main
```

اکنون Branch محلی `html-skeleton` را داری و می‌توانی روی آن کار کنی.

## **8. استفاده از Checkout به‌جای Switch**

در نسخه‌های قدیمی‌تر Git، برای تغییر Branch معمولاً از `git checkout` استفاده می‌شد.

مثال:

```
git checkout html-skeleton
```

اگر Branch محلی وجود نداشته باشد، Git در صورت تشخیص یک Branch Remote متناظر می‌تواند آن را ایجاد کند.

خروجی احتمالی:

```
Switched to a new branch 'html-skeleton'
branch 'html-skeleton' set up to track 'origin/html-skeleton'.
```

روش صریح‌تر با `checkout`:

```
git checkout -b html-skeleton origin/html-skeleton
```

در این دستور:

- `-b` یک Branch جدید ایجاد می‌کند.
    
- `html-skeleton` نام Branch محلی است.
    
- `origin/html-skeleton` مبدأ Branch جدید است.

روش جدیدتر و پیشنهادی:

```
git switch --track origin/html-skeleton
```

هر دو روش برای ساخت Branch محلی از یک Branch راه دور کاربرد دارند.

## **9. تفاوت Switch و Switch --track**

این دو دستور رفتار یکسانی ندارند.

### **تغییر به Branch محلی موجود**

```
git switch html-skeleton
```

اگر Branch محلی وجود داشته باشد، Git فقط به آن منتقل می‌شود.

### **ایجاد Branch محلی از Remote**

```
git switch --track origin/html-skeleton
```

این دستور یک Branch محلی ایجاد می‌کند و آن را به Remote-tracking Branch متصل می‌کند.

### **استفاده از نام کوتاه**

اگر Branch محلی وجود نداشته باشد و Git بتواند یک Remote-tracking Branch یکتا با همان نام پیدا کند، معمولاً می‌توانی از دستور زیر استفاده کنی:

```
git switch html-skeleton
```

Git در این شرایط می‌تواند Branch محلی را از `origin/html-skeleton` ایجاد کند.

با این حال، برای آموزش و اسکریپت‌های قابل‌پیش‌بینی بهتر است از دستور صریح استفاده کنی:

```
git switch --track origin/html-skeleton
```

## **10. مفهوم Upstream Branch**

وقتی یک Branch محلی را به Branch متناظر در Remote متصل می‌کنی، Git یک رابطه Tracking ایجاد می‌کند.

برای مثال:

```
Local Branch: html-skeleton
Upstream:     origin/html-skeleton
```

این ارتباط باعث می‌شود Git بداند Branch محلی باید با کدام Branch راه دور مقایسه و همگام‌سازی شود.

برای مشاهده وضعیت:

```
git status
```

خروجی احتمالی:

```
On branch html-skeleton
Your branch is up to date with 'origin/html-skeleton'.

nothing to commit, working tree clean
```

برای مشاهده Upstream:

```
git branch -vv
```

خروجی احتمالی:

```
* html-skeleton  a1b2c3d [origin/html-skeleton] Add HTML skeleton
  main           d4e5f6a [origin/main] Initial commit
```

در این خروجی:

- نام Branch محلی نمایش داده می‌شود.
    
- Hash آخرین Commit نمایش داده می‌شود.
    
- Branch راه دور متصل‌شده داخل براکت قرار می‌گیرد.
    

## **11. Pull کردن تغییرات Branch فعال**

بعد از فعال‌سازی Branch، ممکن است توسعه‌دهنده دیگری تغییرات جدیدی در GitHub ارسال کند.

برای دریافت تغییرات Branch فعال:

```
git pull
```

از آنجا که Upstream تنظیم شده است، Git می‌داند تغییرات را از کدام Branch دریافت کند.

همچنین می‌توانی Remote و Branch را صریحاً مشخص کنی:

```
git pull origin html-skeleton
```

این دستور تغییرات Branch `html-skeleton` از Remote به نام `origin` را دریافت و با Branch فعلی ادغام می‌کند.

**توجه:** اجرای دستور دوم در حالی که روی Branch دیگری قرار داری، ممکن است تغییرات Branch `html-skeleton` را وارد Branch فعلی کند. بنابراین پیش از اجرا، Branch فعال را بررسی کن:

```
git branch
```

## **12. بررسی وضعیت قبل از Pull**

پیش از دریافت تغییرات بهتر است وضعیت Repository را بررسی کنی.

ابتدا:

```
git status
```

سپس اطلاعات Remote را دریافت کن:

```
git fetch origin
```

و وضعیت Commitهای محلی و Remote را بررسی کن:

```
git log --oneline --graph --decorate --all
```

برای مشاهده تفاوت Branch محلی و Remote:

```
git diff HEAD origin/html-skeleton
```

این دستور تفاوت محتوای فایل‌ها را بین `HEAD` و `origin/html-skeleton` نمایش می‌دهد.

برای مشاهده Commitهایی که در Remote وجود دارند، اما هنوز در Branch محلی نیستند:

```
git log HEAD..origin/html-skeleton --oneline
```

این بررسی به تو کمک می‌کند قبل از ادغام، متوجه شوی چه تغییراتی قرار است دریافت شوند.

## **13. تفاوت Pull و Fetch در دریافت Branch**

فرض کن Branch راه دور `html-skeleton` به‌روزرسانی شده است.

اگر دستور زیر را اجرا کنی:

```
git fetch origin
```

فقط اطلاعات Remote دریافت می‌شود.

اما اگر دستور زیر را اجرا کنی:

```
git pull
```

Git علاوه بر دریافت اطلاعات، تغییرات را با Branch فعلی ادغام می‌کند.

|ویژگی|Fetch|Pull|
|---|---|---|
|دریافت اطلاعات Remote|بله|بله|
|تغییر Working Directory|خیر|ممکن است|
|ادغام تغییرات|خیر|معمولاً بله|
|احتمال Merge Conflict|خیر|بله|
|مناسب برای بررسی قبل از ادغام|بله|کمتر|

**Best Practice:** اگر نمی‌دانی Remote چه تغییراتی دارد، ابتدا `fetch` را اجرا کن و سپس درباره ادغام تصمیم بگیر.

## **14. دریافت Branch از Remote بدون تغییر Branch فعلی**

گاهی فقط می‌خواهی Branchهای جدید GitHub را دریافت کنی، بدون اینکه از Branch فعلی خارج شوی.

برای این کار:

```
git fetch origin
```

سپس:

```
git branch -r
```

اکنون می‌توانی Branchهای Remote را مشاهده کنی.

برای مثال:

```
origin/main
origin/html-skeleton
origin/feature/login
```

در این مرحله همچنان روی Branch قبلی قرار داری.

```
git branch
```

خروجی:

```
* main
```

این روش زمانی مفید است که بخواهی Branchهای جدید را بررسی کنی و بعداً تصمیم بگیری کدام‌یک را فعال کنی.

## **15. حذف Remote-tracking Branchهای قدیمی**

فرض کن Branchی با نام `feature/login` در GitHub حذف شده است.

اما در سیستم محلی هنوز اطلاعات قدیمی آن وجود دارد.

برای پاک‌سازی اطلاعات Branchهای حذف‌شده:

```
git fetch --prune origin
```

یا:

```
git fetch -p origin
```

این دستور Remote-tracking Branchهایی را که دیگر در Remote وجود ندارند پاک می‌کند.

برای بررسی نتیجه:

```
git branch -r
```

**تفاوت مهم:** دستور بالا Branch محلی واقعی را حذف نمی‌کند؛ فقط مرجع محلی مربوط به Branch حذف‌شده در Remote را پاک‌سازی می‌کند.

## **16. مدیریت تغییرات محلی قبل از Switch**

فرض کن روی Branch `main` تغییراتی ایجاد کرده‌ای، اما هنوز آن‌ها را Commit نکرده‌ای.

اکنون می‌خواهی به Branch `html-skeleton` بروی:

```
git switch html-skeleton
```

اگر تغییرات محلی با فایل‌های Branch مقصد تداخل داشته باشند، Git ممکن است اجازه Switch ندهد.

برای بررسی وضعیت:

```
git status
```

3 راهکار اصلی داری:

### **روش اول: Commit کردن تغییرات**

اگر تغییرات آماده هستند:

```
git add .
git commit -m "Save current changes"
```

سپس:

```
git switch html-skeleton
```

### **روش دوم: استفاده از Stash**

اگر هنوز نمی‌خواهی تغییرات را Commit کنی:

```
git stash
```

سپس Branch را تغییر بده:

```
git switch html-skeleton
```

برای بازگرداندن تغییرات:

```
git stash pop
```

### **روش سوم: کنار گذاشتن تغییرات**

اگر تغییرات را نیاز نداری و مطمئن هستی که می‌خواهی آن‌ها را حذف کنی:

```
git restore .
```

این دستور تغییرات ثبت‌نشده فایل‌های تحت کنترل Git را کنار می‌گذارد. پیش از استفاده مطمئن شو که به آن تغییرات احتیاج نداری.

## **17. دریافت Branch با نام متفاوت**

گاهی نام Branch محلی با نام Branch راه دور متفاوت است.

برای مثال، در GitHub نام Branch این است:

```
origin/html-skeleton
```

اما می‌خواهی Branch محلی را با نام `html-layout` بسازی.

از دستور زیر استفاده کن:

```
git switch --track -c html-layout origin/html-skeleton
```

در این دستور:

- `--track` رابطه Tracking را تنظیم می‌کند.
    
- `-c` یک Branch محلی جدید می‌سازد.
    
- `html-layout` نام Branch محلی است.
    
- `origin/html-skeleton` Branch راه دور است.

اکنون ساختار به این شکل خواهد بود:

```
Local:
html-layout

Remote-tracking:
origin/html-skeleton
```

برای بررسی:

```
git branch -vv
```

این قابلیت زمانی مفید است که بخواهی نام‌گذاری محلی متفاوتی نسبت به Remote داشته باشی.

## **18. بررسی تفاوت Branch محلی و Remote**

برای مشاهده Commitهایی که در Local وجود دارند، اما هنوز در Remote نیستند:

```
git log origin/html-skeleton..html-skeleton --oneline
```

برای مشاهده Commitهایی که در Remote وجود دارند، اما هنوز در Local نیستند:

```
git log html-skeleton..origin/html-skeleton --oneline
```

برای مشاهده تعداد Commitهای جلوتر و عقب‌تر:

```
git rev-list --left-right --count html-skeleton...origin/html-skeleton
```

خروجی احتمالی:

```
2       3
```

در این خروجی:

- عدد سمت چپ: تعداد Commitهای موجود فقط در Branch محلی.
    
- عدد سمت راست: تعداد Commitهای موجود فقط در Branch راه دور.

این اطلاعات برای تشخیص وضعیت همگام‌سازی بسیار کاربردی هستند.

## **19. سناریوی کامل: دریافت Branch جدید از GitHub**

فرض کنیم یک Repository به نام `HTML-Doc` داری.

در GitHub دو Branch وجود دارد:

```
main
html-skeleton
```

اما در سیستم محلی فقط `main` وجود دارد.

### **مرحله 1: ورود به Repository**

```
cd HTML-Doc
```

### **مرحله 2: بررسی Remote**

```
git remote -v
```

خروجی:

```
origin  git@github.com:username/HTML-Doc.git (fetch)
origin  git@github.com:username/HTML-Doc.git (push)
```

### **مرحله 3: دریافت اطلاعات Remote**

```
git fetch origin
```

### **مرحله 4: مشاهده Branchهای Remote**

```
git branch -r
```

خروجی:

```
origin/main
origin/html-skeleton
```

### **مرحله 5: ایجاد Branch محلی و اتصال به Remote**

```
git switch --track origin/html-skeleton
```

### **مرحله 6: بررسی Branch فعال**

```
git branch
```

خروجی:

```
* html-skeleton
  main
```

### **مرحله 7: بررسی وضعیت Upstream**

```
git status
```

خروجی:

```
On branch html-skeleton
Your branch is up to date with 'origin/html-skeleton'.

nothing to commit, working tree clean
```

### **مرحله 8: مشاهده فایل‌ها**

اکنون می‌توانی فایل‌های Branch جدید را در Editor خود مشاهده و ویرایش کنی.

نتیجه

Branch موجود در GitHub با موفقیت به‌عنوان یک Branch محلی در Repository تو قابل استفاده است.

## **20. خطاهای رایج هنگام دریافت Branch**

|خطا یا وضعیت|دلیل احتمالی|راهکار|
|---|---|---|
|Branch not found|نام Branch اشتباه است یا اطلاعات Remote قدیمی هستند|`git fetch origin`|
|No tracking information|برای Branch فعلی Upstream تنظیم نشده است|`git branch --set-upstream-to=origin/branch-name`|
|Your local changes would be overwritten|تغییرات محلی با Branch مقصد تداخل دارند|Commit یا Stash|
|Authentication failed|مشکل احراز هویت|بررسی SSH یا HTTPS|
|Repository not found|آدرس Remote اشتباه است یا دسترسی نداری|بررسی `git remote -v`|
|Already up to date|تغییر جدیدی برای دریافت وجود ندارد|وضعیت فعلی را بررسی کن|
|Branch already exists|Branch محلی با همین نام موجود است|از `git switch` استفاده کن|

### **خطای No tracking information**

اگر Branch محلی وجود دارد، اما Upstream آن تنظیم نشده است:

```
git branch --set-upstream-to=origin/html-skeleton html-skeleton
```

پس از تنظیم Upstream می‌توانی از دستور ساده زیر استفاده کنی:

```
git pull
```

### **خطای Branch not found**

ابتدا اطلاعات Remote را دریافت کن:

```
git fetch origin
```

سپس نام دقیق Branch را بررسی کن:

```
git branch -r
```

ممکن است نام Branch به بزرگی و کوچکی حروف حساس باشد؛ بنابراین نام دقیق را از خروجی Git کپی کن.

### **خطای Authentication**

برای بررسی اتصال SSH به GitHub:

```
ssh -T git@github.com
```

همچنین آدرس Remote را بررسی کن:

```
git remote -v
```

## **21. Best Practices**

برای مدیریت حرفه‌ای Branchهای Remote این نکات را رعایت کن:

1. پیش از ساخت Branch محلی از Remote، ابتدا `git fetch` را اجرا کن.
    
2. برای مشاهده Branchهای Remote از `git branch -r` استفاده کن.
    
3. برای مشاهده تمام Branchها از `git branch -a` استفاده کن.
    
4. برای ساخت Branch محلی همراه با Upstream از `git switch --track` استفاده کن.
    
5. پیش از Switch کردن Branch، وضعیت تغییرات محلی را با `git status` بررسی کن.
    
6. برای دریافت تغییرات Branch فعال، از `git pull` استفاده کن.
    
7. پیش از ادغام تغییرات مهم، با `git fetch` وضعیت Remote را بررسی کن.
    
8. برای پاک‌سازی Branchهای Remote حذف‌شده از `git fetch --prune` استفاده کن.
    
9. از نام‌های واضح و قابل‌فهم برای Branchها استفاده کن.
    
10. از کار مستقیم روی Branch اصلی `main` برای توسعه قابلیت‌های جدید خودداری کن.
    
11. برای Branchهای مشترک، پیش از Pull کردن تغییرات دیگران، تغییرات محلی خود را بررسی کن.
    
12. در پروژه‌های تیمی، تغییرات را از طریق Pull Request بازبینی و ادغام کن.

## **22. جدول دستورات مهم این فصل**

|دستور|کاربرد|
|---|---|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git fetch --all`|دریافت اطلاعات تمام Remoteها|
|`git fetch --prune`|دریافت اطلاعات و پاک‌سازی Branchهای Remote حذف‌شده|
|`git branch`|مشاهده Branchهای محلی|
|`git branch -r`|مشاهده Branchهای Remote|
|`git branch -a`|مشاهده تمام Branchها|
|`git switch branch-name`|تغییر Branch فعال|
|`git switch --track origin/branch-name`|ساخت Branch محلی متصل به Remote|
|`git checkout branch-name`|تغییر Branch با روش قدیمی‌تر|
|`git checkout -b branch-name origin/branch-name`|ساخت Branch محلی از Remote|
|`git pull`|دریافت و ادغام تغییرات Branch فعال|
|`git pull origin branch-name`|دریافت و ادغام Branch مشخص|
|`git branch -vv`|مشاهده Upstream هر Branch|
|`git status`|بررسی وضعیت Repository|
|`git stash`|ذخیره موقت تغییرات|
|`git stash pop`|بازگرداندن تغییرات Stash شده|
|`git log --oneline --graph --all`|مشاهده تاریخچه تمام Branchها|

## **23. واژه‌نامه**

|اصطلاح|توضیح|
|---|---|
|Local Branch|شاخه محلی Repository|
|Remote Branch|شاخه موجود در Repository راه دور|
|Remote-tracking Branch|مرجع محلی برای دنبال کردن وضعیت Branch راه دور|
|Fetch|دریافت اطلاعات از Remote|
|Pull|دریافت و ادغام تغییرات Remote|
|Switch|تغییر Branch فعال|
|Checkout|دستور قدیمی‌تر برای تغییر Branch و مدیریت فایل‌ها|
|Upstream|Branch راه دوری که Branch محلی آن را دنبال می‌کند|
|Tracking|ارتباط میان Branch محلی و Branch راه دور|
|Prune|پاک‌سازی مراجع Remote حذف‌شده|
|Working Directory|پوشه فایل‌های کاری پروژه|
|Merge|ادغام تغییرات دو Branch|

## **24. تمرین‌ها**

### **تمرین 1: مشاهده Branchهای Remote**

یک Repository را باز کن و دستورهای زیر را اجرا کن:

```
git fetch origin
git branch -r
```

**سؤال:** چه تفاوتی میان خروجی `git branch` و `git branch -r` وجود دارد؟

### **تمرین 2: دریافت Branch جدید**

فرض کن در GitHub یک Branch با نام `feature/navbar` ساخته شده است.

دستورهای لازم را برای دریافت و فعال‌سازی آن بنویس.

### **تمرین 3: بررسی Upstream**

پس از فعال‌سازی Branch جدید، دستور مناسب برای مشاهده Branch راه دور متصل به آن را بنویس.

### **تمرین 4: دریافت تغییرات**

فرض کن توسعه‌دهنده دیگری تغییراتی را به Branch `feature/navbar` ارسال کرده است.

چگونه تغییرات را در سیستم محلی دریافت می‌کنی؟

### **تمرین 5: پاک‌سازی Branch**

فرض کن Branch `feature/old-header` در GitHub حذف شده است، اما هنوز در خروجی `git branch -r` دیده می‌شود.

چگونه اطلاعات قدیمی آن را پاک می‌کنی؟

### **تمرین 6: تحلیل خروجی**

خروجی زیر را بررسی کن:

```
* main
  feature/login
  remotes/origin/main
  remotes/origin/login
  remotes/origin/navbar
```

به سؤالات پاسخ بده:

1. چند Branch محلی وجود دارد؟
    
2. چند Remote-tracking Branch وجود دارد؟
    
3. اکنون روی کدام Branch قرار داری؟
    
4. آیا Branch محلی `navbar` وجود دارد؟
    
5. برای ساخت Branch محلی `navbar` از Remote چه دستوری مناسب است؟

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

`git branch` فقط Branchهای محلی را نشان می‌دهد؛ اما `git branch -r` فقط Remote-tracking Branchها را نمایش می‌دهد.

### **پاسخ تمرین 2**

```
git fetch origin
git switch --track origin/feature/navbar
```

### **پاسخ تمرین 3**

```
git branch -vv
```

### **پاسخ تمرین 4**

ابتدا باید روی Branch موردنظر قرار بگیری:

```
git switch feature/navbar
```

سپس:

```
git pull
```

### **پاسخ تمرین 5**

```
git fetch --prune origin
```

### **پاسخ تمرین 6**

1. 2 Branch محلی: `main` و `feature/login`
    
2. 3 Remote-tracking Branch
    
3. Branch فعال `main` است.
    
4. خیر، Branch محلی `navbar` وجود ندارد.
    
5. دستور مناسب:

```
git switch --track origin/navbar
```

## **26. Mini Project - دریافت Branch جدید در HTML-Doc**

در این پروژه می‌خواهیم یک Branch جدید را از GitHub دریافت و در سیستم محلی فعال کنیم.

فرض کن Repository به نام `HTML-Doc` در GitHub داری.

### **مرحله 1: ساخت Branch در GitHub**

در GitHub وارد Repository شو و یک Branch جدید با نام زیر بساز:

```
feature/html-examples
```

### **مرحله 2: دریافت اطلاعات Remote**

در Terminal وارد Repository محلی شو:

```
cd HTML-Doc
```

سپس:

```
git fetch origin
```

### **مرحله 3: بررسی Branchهای Remote**

```
git branch -r
```

باید Branch جدید را در خروجی مشاهده کنی:

```
origin/feature/html-examples
```

### **مرحله 4: ساخت Branch محلی**

```
git switch --track origin/feature/html-examples
```

### **مرحله 5: ساخت فایل جدید**

یک فایل Markdown با نام زیر بساز:

```
examples.html.md
```

محتوای نمونه:

````
# HTML Examples

## Introduction

This section contains HTML examples.

## Basic HTML

```html
<h1>Hello World</h1>
<p>This is an HTML example.</p>
````

````

### مرحله 6: ثبت تغییرات

```bash
git add examples.html.md
git commit -m "Add HTML examples"
````

### **مرحله 7: ارسال تغییرات به GitHub**

```
git push
```

چون هنگام ساخت Branch، Upstream تنظیم شده است، معمولاً نیازی نیست Remote و Branch را دوباره مشخص کنی.

### **نتیجه نهایی**

در پایان:

- Branch جدید از GitHub دریافت شده است.
    
- Branch محلی به Branch راه دور متصل شده است.
    
- فایل جدید ساخته شده است.
    
- تغییرات Commit شده‌اند.
    
- تغییرات به GitHub ارسال شده‌اند.

## **27. سؤالات مرور و مصاحبه**

**1. تفاوت** `git fetch` **و** `git pull` **چیست؟**

Fetch اطلاعات Remote را دریافت می‌کند؛ Pull علاوه بر دریافت، تغییرات را معمولاً با Branch فعلی ادغام می‌کند.

**2. دستور** `git branch -r` **چه کاری انجام می‌دهد؟**

Remote-tracking Branchها را نمایش می‌دهد.

**3. تفاوت** `git branch -a` **و** `git branch -r` **چیست؟**

اولی تمام Branchهای محلی و Remote-tracking را نشان می‌دهد؛ دومی فقط Branchهای Remote-tracking را نمایش می‌دهد.

**4. دستور** `git switch --track origin/main` **چه کاری انجام می‌دهد؟**

یک Branch محلی متصل به `origin/main` ایجاد و آن را فعال می‌کند؛ البته اگر Branch محلی متناظر از قبل وجود نداشته باشد.

**5. Remote-tracking Branch چیست؟**

مرجعی محلی است که آخرین وضعیت شناخته‌شده یک Branch در Remote را نمایش می‌دهد.

**6. چرا بعد از ساخت Branch در GitHub، آن را در** `git branch` **نمی‌بینیم؟**

زیرا `git branch` فقط Branchهای محلی را نشان می‌دهد. برای دریافت اطلاعات Remote باید Fetch انجام شود و برای ساخت Branch محلی باید آن را فعال یا ایجاد کرد.

**7. دستور** `git fetch --prune` **چه کاربردی دارد؟**

اطلاعات Remote را دریافت می‌کند و Remote-tracking Branchهای حذف‌شده را پاک‌سازی می‌کند.

**8. Upstream چه کاربردی دارد؟**

به Git می‌گوید Branch محلی با کدام Branch راه دور در ارتباط است؛ در نتیجه اجرای دستورهایی مانند `git pull` و `git push` ساده‌تر می‌شود.

## **28. جمع‌بندی**

در این فصل یاد گرفتی که چگونه یک Branch موجود در GitHub را در Repository محلی دریافت و فعال کنی.

مهم‌ترین دستورات این فصل:

```
git fetch origin
git branch -r
git branch -a
git switch --track origin/branch-name
git branch -vv
git pull
git fetch --prune
```

نکته کلیدی این فصل تفاوت میان دریافت اطلاعات Remote و ساخت Branch محلی است:

- `git fetch` اطلاعات Remote را به‌روزرسانی می‌کند.
    
- `git branch -r` Branchهای Remote را نشان می‌دهد.
    
- `git switch --track` Branch محلی متصل به Remote ایجاد می‌کند.
    
- `git pull` تغییرات Branch راه دور را با Branch فعال ادغام می‌کند.
    

این مفاهیم پایه مدیریت Branchها در پروژه‌های تیمی و کار با GitHub هستند.

---