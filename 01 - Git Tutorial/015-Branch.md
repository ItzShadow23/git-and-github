# **فصل 15 - مدیریت شاخه‌ها در Git (Git Branch)**

## **1. مقدمه**

یکی از قابلیت‌های مهم Git، امکان توسعه هم‌زمان بخش‌های مختلف یک پروژه بدون ایجاد تداخل در کارهاست.

فرض کنید در حال توسعه یک وب‌سایت هستید و می‌خواهید:

- طراحی صفحه اصلی را تغییر دهید.
- یک سیستم ورود کاربران اضافه کنید.
- یک باگ را برطرف کنید.
- یک قابلیت جدید را آزمایش کنید.

اگر تمام این تغییرات را مستقیماً روی نسخه اصلی پروژه انجام دهید، ممکن است تغییرات نیمه‌تمام با یکدیگر تداخل پیدا کنند.

Git برای حل این مشکل از مفهومی به نام **Branch** استفاده می‌کند.

Branch به شما اجازه می‌دهد یک مسیر کاری مستقل در تاریخچه پروژه ایجاد کنید و تغییرات خود را بدون تأثیر مستقیم بر سایر شاخه‌ها توسعه دهید.

برای مثال:

## **ساختار ساده Branchها**

[Understanding Git Branches](https://images.openai.com/static-rsc-4/kwabfu4m5BpCuM3DY1NTsKGMRdE3a60isa_6mIu0BVsrkFtHcyaP3eL3A_5m2LFTu3EIZH0Nc7nmcGxS1ckwYbXes6Pq4MkRlFmXEIxd68_bVL9rwjb3z4jWnAUT9j3Nk153o0zo4qC4jRisXeyTvymSfiBH5deXvVTYOP_mrbU?purpose=inline)

[clevertechie.com](https://clevertechie.com/guides/understanding-branches?utm_source=chatgpt.com)

نمایی مفهومی از شاخه اصلی و شاخه‌های مستقل توسعه.

در این فصل یاد می‌گیریم:

- Branch چیست و چگونه کار می‌کند؟
- چگونه Branch جدید بسازیم؟
- چگونه بین Branchها جابه‌جا شویم؟
- چگونه Branchها را مشاهده، تغییر نام و حذف کنیم؟
- چگونه تغییرات یک Branch را با Branch دیگر ادغام کنیم؟
- چگونه از Branchها در پروژه‌های واقعی استفاده کنیم؟

## **2. Branch چیست؟**

در Git، یک Branch در واقع یک نام یا اشاره‌گر (Pointer) به یک Commit مشخص است.

هر زمان که یک Branch جدید ایجاد می‌کنیم، Git آن را به Commit فعلی متصل می‌کند.

وقتی در آن Branch یک Commit جدید ثبت می‌کنیم، اشاره‌گر Branch به Commit جدید منتقل می‌شود.

برای مثال، فرض کنید تاریخچه پروژه به این شکل باشد:

```
A --- B --- C
            |
           main
```

در این وضعیت، Branch به نام `main` به Commit با شناسه `C` اشاره می‌کند.

حالا یک Branch جدید به نام `feature` ایجاد می‌کنیم:

```
A --- B --- C
            |
        main, feature
```

در ابتدا هر دو Branch به یک Commit اشاره می‌کنند.

اگر در Branch `feature` یک Commit جدید ثبت کنیم:

```
A --- B --- C --- D
            |     |
           main  feature
```

اکنون:

- `main` همچنان به Commit `C` اشاره می‌کند.
- `feature` به Commit `D` اشاره می‌کند.

بنابراین تاریخچه دو Branch از یک نقطه مشترک شروع شده اما اکنون مسیرهای متفاوتی دارند.

**نکته مهم:** Branch در Git یک کپی کامل و مستقل از پروژه نیست؛ بلکه یک اشاره‌گر سبک به یک Commit است. هنگام جابه‌جایی Branch، Git وضعیت Working Directory و Staging Area را متناسب با Branch مقصد به‌روزرسانی می‌کند.

## **3. چرا از Branch استفاده می‌کنیم؟**

Branchها در پروژه‌های کوچک و بزرگ کاربرد دارند.

### **3.1 توسعه قابلیت جدید**

فرض کنید می‌خواهید سیستم ثبت‌نام کاربران را به پروژه اضافه کنید.

به‌جای تغییر مستقیم `main` یک Branch ایجاد می‌کنید:

```
git branch feature/register
```

حالا می‌توانید بدون تغییر مستقیم نسخه اصلی، قابلیت ثبت‌نام را توسعه دهید.

### **3.2 رفع باگ**

فرض کنید یک مشکل فوری در پروژه پیدا شده است.

می‌توانید Branch جداگانه‌ای بسازید:

```
git branch bugfix/login-error
```

پس از رفع مشکل، تغییرات را با Branch اصلی ادغام می‌کنید.

### **3.3 آزمایش ایده‌های جدید**

برای آزمایش یک قابلیت که هنوز مطمئن نیستید به پروژه اضافه شود:

```
git branch experiment/new-layout
```

در صورت موفقیت می‌توانید آن را ادغام کنید و در غیر این صورت Branch را حذف کنید.

### **3.4 توسعه هم‌زمان توسط چند نفر**

در پروژه‌های تیمی، هر توسعه‌دهنده می‌تواند روی Branch مستقل خود کار کند.
این روش احتمال تداخل تغییرات را کاهش می‌دهد و فرآیند توسعه را منظم‌تر می‌کند.

### **مقایسه کار با Branch و بدون Branch**

|بدون Branch|با Branch|
|---|---|
|تغییرات مستقیماً روی نسخه اصلی انجام می‌شوند.|تغییرات در مسیر مستقل انجام می‌شوند.|
|مدیریت کارهای نیمه‌تمام دشوارتر است.|کارهای نیمه‌تمام جدا نگهداری می‌شوند.|
|آزمایش قابلیت‌های جدید پرریسک‌تر است.|آزمایش قابلیت‌ها امن‌تر است.|
|تفکیک وظایف تیم دشوارتر است.|هر وظیفه می‌تواند Branch مستقل داشته باشد.|

## **4. Branch پیش‌فرض (Main Branch)**

هنگام ایجاد یک Repository جدید، Git یک Branch اولیه ایجاد می‌کند.

نام رایج این Branch در پروژه‌های امروزی:

```
main
```

در Repositoryهای قدیمی‌تر ممکن است نام آن `master` باشد.

Branch اصلی معمولاً محل نگهداری نسخه پایدار یا مسیر اصلی توسعه پروژه است.

### **بررسی نام Branch فعلی**

```
git branch
```

خروجی فرضی:

```
* main
```

علامت `*` نشان می‌دهد که در حال حاضر روی Branch به نام `main` قرار داریم.

### **مشاهده Branch فعلی با Status**

```
git status
```

خروجی:

```
On branch main
nothing to commit, working tree clean
```

در این خروجی عبارت `On branch main` نشان می‌دهد Branch فعلی `main` است.

### **تغییر نام Branch پیش‌فرض هنگام Init**

اگر بخواهیم هنگام ایجاد Repository نام Branch اولیه را مشخص کنیم:

```
git init -b main
```

یا برای تنظیم نام پیش‌فرض تمام Repositoryهای جدید:

```
git config --global init.defaultBranch main
```

این تنظیم فقط نام Branch اولیه Repositoryهای جدید را تعیین می‌کند و Branchهای موجود را تغییر نام نمی‌دهد.

## **5. ایجاد Branch جدید با** `git branch`

برای ساخت یک Branch جدید از دستور زیر استفاده می‌کنیم:

### **Syntax**

```
git branch <branch-name>
```

مثال:

```
git branch feature/login
```

این دستور یک Branch با نام `feature/login` ایجاد می‌کند.

**نکته مهم:** اجرای `git branch` به‌تنهایی شما را به Branch جدید منتقل نمی‌کند.

فرض کنید در Branch `main` هستیم:

```
git branch feature/login
```

اکنون Branch جدید ساخته شده، اما همچنان روی `main` قرار داریم.

برای بررسی:

```
git branch
```

خروجی:

```
  feature/login
* main
```

علامت `*` هنوز کنار `main` قرار دارد.

### **ایجاد Branch از یک Commit مشخص**

می‌توانیم Branch جدید را از یک نقطه مشخص در تاریخچه ایجاد کنیم:

```
git branch feature/login HEAD~2
```

در این مثال، Branch جدید از Commitی ساخته می‌شود که 2 Commit قبل از `HEAD` قرار دارد.

همچنین می‌توان از نام یک Branch دیگر استفاده کرد:

```
git branch feature/login develop
```

در این حالت Branch جدید از آخرین Commit مربوط به `develop` ایجاد می‌شود.

GitHub+1

## **6. مشاهده Branchها با** `git branch`

برای مشاهده Branchهای محلی Repository:

```
git branch
```

خروجی فرضی:

```
  bugfix/header
  feature/login
* main
```

علامت `*` نشان‌دهنده Branch فعال است.

### **6.1 مشاهده Branchهای Remote**

برای مشاهده Branchهای محلی و Remote:

```
git branch -a
```

خروجی فرضی:

```
  feature/login
* main
  remotes/origin/main
  remotes/origin/develop
```

در این خروجی:

- `feature/login` یک Branch محلی است.
- `main` یک Branch محلی است.
- `origin/main` یک Remote-tracking Branch است.
- `origin/develop` نیز یک Remote-tracking Branch است.

### **6.2 مشاهده فقط Branchهای Remote**

```
git branch -r
```

این دستور فقط Remote-tracking Branchها را نمایش می‌دهد.

### **6.3 نمایش آخرین Commit هر Branch**

```
git branch -v
```

خروجی فرضی:

```
  feature/login a1b2c3d Add login page
* main          e4f5g6h Initial commit
```

این دستور اطلاعاتی درباره آخرین Commit هر Branch نمایش می‌دهد.

### **6.4 نمایش اطلاعات Tracking**

```
git branch -vv
```

این دستور علاوه بر اطلاعات قبلی، وضعیت Upstream Branch را نیز نمایش می‌دهد.

### **6.5 نمایش Branchهای ادغام‌شده**

```
git branch --merged
```

Branchهایی را نمایش می‌دهد که Commitهای آن‌ها در Branch فعلی ادغام شده‌اند.

### **6.6 نمایش Branchهای ادغام‌نشده**

```
git branch --no-merged
```

Branchهایی را نمایش می‌دهد که هنوز در Branch فعلی ادغام نشده‌اند.

git-branch Documentation

## **7. جابه‌جایی بین Branchها با** `git switch`

برای رفتن از یک Branch به Branch دیگر از دستور `git switch` استفاده می‌کنیم.

### **Syntax**

```
git switch <branch-name>
```

مثال:

```
git switch feature/login
```

خروجی:

```
Switched to branch 'feature/login'
```

اکنون روی Branch جدید قرار داریم.

### **بررسی Branch فعلی**

```
git branch
```

خروجی:

```
* feature/login
  main
```

### **بازگشت به Branch قبلی**

```
git switch main
```

اکنون دوباره روی `main` قرار داریم.

### **جابه‌جایی سریع به Branch قبلی**

```
git switch -
```

این دستور شما را به Branch قبلی منتقل می‌کند.

برای مثال:

```
git switch feature/login
git switch -
```

دستور دوم به Branchی که پیش از `feature/login` فعال بوده است بازمی‌گردد.

### **تفاوت** `git switch` **و** `git checkout`

در نسخه‌های قدیمی‌تر Git، دستور `checkout` برای چند عملیات مختلف استفاده می‌شد:

- جابه‌جایی بین Branchها
- بازیابی فایل‌ها
- رفتن به یک Commit مشخص

برای ساده‌تر شدن استفاده، Git دستورهای `switch` و `restore` را معرفی کرد.

|دستور|کاربرد|
|---|---|
|`git switch`|جابه‌جایی بین Branchها|
|`git restore`|بازیابی فایل‌ها|
|`git checkout`|روش قدیمی‌تر برای هر دو دسته عملیات|

مثال روش قدیمی:

```
git checkout feature/login
```

روش جدید:

```
git switch feature/login
```

برای کدهای جدید، استفاده از `switch` برای تغییر Branch و `restore` برای بازیابی فایل‌ها خواناتر است.

git-switch Documentation+1

## **8. ایجاد و جابه‌جایی هم‌زمان با** `git switch -c`

تا اینجا یاد گرفتیم که برای ساخت Branch جدید ابتدا از `git branch` استفاده کنیم و سپس با `git switch` به آن منتقل شویم.

اما Git راه کوتاه‌تری نیز دارد.

### **Syntax**

```
git switch -c <branch-name>
```

گزینه `-c` مخفف `--create` است.

مثال:

```
git switch -c feature/register
```

این دستور دو کار انجام می‌دهد:

1. Branch جدیدی به نام `feature/register` ایجاد می‌کند.
2. بلافاصله شما را به آن منتقل می‌کند.

خروجی:

```
Switched to a new branch 'feature/register'
```

### **مقایسه دو روش**

روش اول:

```
git branch feature/register
git switch feature/register
```

روش دوم:

```
git switch -c feature/register
```

هر دو روش نتیجه یکسانی دارند؛ اما روش دوم کوتاه‌تر است.

### **ایجاد Branch از یک نقطه مشخص**

می‌توانیم هنگام ایجاد Branch، نقطه شروع آن را نیز مشخص کنیم:

```
git switch -c feature/register HEAD~2
```

در این مثال Branch جدید از Commitی ساخته می‌شود که 2 Commit قبل از `HEAD` قرار دارد.

### **تفاوت** `-c` **و** `-C`

```
git switch -c feature/register
```

اگر Branch از قبل وجود داشته باشد، Git خطا می‌دهد.

اما:

```
git switch -C feature/register
```

اگر Branch وجود داشته باشد، آن را به نقطه شروع مشخص‌شده منتقل می‌کند و سپس به آن سوئیچ می‌کند.

**هشدار:** استفاده از `-C` می‌تواند اشاره‌گر Branch موجود را جابه‌جا کند. اگر Commitهای مهمی فقط از طریق آن Branch قابل دسترسی باشند، ممکن است دسترسی معمول به آن‌ها را از دست بدهید. بدون اطمینان از وضعیت Branch از این گزینه استفاده نکنید.

git-switch Documentation+1

## **9. کار کردن داخل یک Branch**

بعد از ایجاد و فعال‌کردن Branch جدید، می‌توانیم فایل‌های پروژه را ویرایش کنیم.

فرض کنید Repository ما این ساختار را دارد:

```
my-project/
│
├── index.html
├── style.css
└── README.md
```

در حال حاضر روی `main` قرار داریم.

ابتدا Branch جدید می‌سازیم:

```
git switch -c feature/new-design
```

حالا فایل `index.html` را تغییر می‌دهیم و یک فایل جدید به نام `banner.jpg` به پروژه اضافه می‌کنیم.

وضعیت پروژه را بررسی می‌کنیم:

```
git status
```

خروجی فرضی:

```
On branch feature/new-design

Changes not staged for commit:
    modified:   index.html

Untracked files:
    banner.jpg
```

در این وضعیت:

- فایل `index.html` تغییر کرده است.
- فایل `banner.jpg` هنوز توسط Git ردیابی نمی‌شود.
- هیچ‌کدام هنوز Commit نشده‌اند.

### **افزودن تغییرات به Staging Area**

```
git add --all
```

یا به‌صورت جداگانه:

```
git add index.html banner.jpg
```

سپس:

```
git status
```

خروجی:

```
On branch feature/new-design

Changes to be committed:
    new file:   banner.jpg
    modified:   index.html
```

اکنون تغییرات را Commit می‌کنیم:

```
git commit -m "Add new website design"
```

این Commit روی Branch فعلی یعنی `feature/new-design` ثبت می‌شود، نه روی `main`.

### **نکته مهم**

هر Commit به Branch فعال تعلق دارد.

بنابراین همیشه قبل از شروع یک کار جدید، Branch فعلی را بررسی کنید:

```
git status
```

یا:

```
git branch
```


## **10. هر Branch وضعیت فایل‌های خودش را دارد**

یکی از مهم‌ترین ویژگی‌های Branch این است که هر Branch می‌تواند نسخه متفاوتی از فایل‌های پروژه را داشته باشد.

فرض کنید در Branch `feature/new-design` فایل زیر را ایجاد کرده‌ایم:

```
banner.jpg
```

و فایل `index.html` را نیز تغییر داده‌ایم.

حالا ساختار پروژه در این Branch به شکل زیر است:

```
my-project/
│
├── index.html
├── style.css
├── README.md
└── banner.jpg
```

اکنون به Branch اصلی برمی‌گردیم:

```
git switch main
```

اگر فایل `banner.jpg` فقط در Branch قبلی Commit شده باشد و در `main` وجود نداشته باشد، بعد از جابه‌جایی دیگر آن را در Working Directory نمی‌بینیم.

ساختار پروژه در `main`:

```
my-project/
│
├── index.html
├── style.css
└── README.md
```

همچنین محتوای `index.html` به نسخه‌ای برمی‌گردد که در Commit مربوط به `main` ثبت شده است.

### **چرا این اتفاق می‌افتد؟**

چون هر Branch به Commit متفاوتی اشاره می‌کند و هر Commit وضعیت مشخصی از فایل‌های پروژه را نگهداری می‌کند.

هنگام جابه‌جایی Branch، Git فایل‌های Working Directory را مطابق نسخه Branch مقصد به‌روزرسانی می‌کند.

**نکته بسیار مهم:** تغییرات Commit‌شده در یک Branch به‌صورت خودکار وارد Branch دیگر نمی‌شوند. برای انتقال آن‌ها باید از روش‌هایی مانند Merge یا Cherry-pick استفاده کنیم.

## **11. مدیریت تغییرات ثبت‌نشده هنگام جابه‌جایی Branch**

یکی از موارد مهم در کار با Branchها، وضعیت تغییرات ثبت‌نشده است.

فرض کنید روی `main` هستید و فایل `index.html` را تغییر داده‌اید، اما هنوز Commit نکرده‌اید.

حالا می‌خواهید به Branch دیگری بروید:

```
git switch feature/login
```

چه اتفاقی می‌افتد؟

پاسخ به نوع تغییرات و تفاوت فایل‌ها در دو Branch بستگی دارد.

### **حالت اول: تغییرات با Branch مقصد تداخل ندارند**

اگر تغییرات محلی باعث از بین رفتن اطلاعات هنگام جابه‌جایی نشوند، Git ممکن است اجازه Switch بدهد و تغییرات را همراه شما به Branch مقصد منتقل کند.

### **حالت دوم: تغییرات با Branch مقصد تداخل دارند**

اگر جابه‌جایی باعث از دست رفتن تغییرات محلی شود، Git معمولاً عملیات را متوقف می‌کند.

خروجی احتمالی:

```
error: Your local changes to the following files would be overwritten by checkout
```

### **راهکار اول: Commit کردن تغییرات**

اگر تغییرات آماده ثبت هستند:

```
git add .
git commit -m "Save current changes"
```

سپس:

```
git switch feature/login
```

### **راهکار دوم: استفاده از Git Stash**

اگر تغییرات هنوز آماده Commit نیستند:

```
git stash
```

سپس:

```
git switch feature/login
```

هر زمان به Branch قبلی برگشتید:

```
git switch main
git stash pop
```

تغییرات ذخیره‌شده دوباره بازیابی می‌شوند.

### **راهکار سوم: استفاده از گزینه** `--merge`

```
git switch --merge feature/login
```

این گزینه تلاش می‌کند تغییرات محلی را هنگام جابه‌جایی حفظ کند؛ اما اگر تداخل ایجاد شود ممکن است نیاز به حل Conflict داشته باشید.

**نکته:** از گزینه‌های اجباری مانند `--discard-changes` بدون بررسی استفاده نکنید؛ چون ممکن است تغییرات محلی شما از بین بروند.

git-switch Documentation+1

## **12. ایجاد Branch اضطراری (Emergency Branch)**

یکی از کاربردهای مهم Branch در پروژه‌های واقعی، رفع مشکلات فوری است.

فرض کنید در حال توسعه یک قابلیت جدید در Branch زیر هستید:

```
feature/new-design
```

هنوز کارتان تمام نشده است؛ اما متوجه می‌شوید در نسخه اصلی پروژه یک باگ مهم وجود دارد.

نمی‌خواهید کار نیمه‌تمام خود را با تغییرات رفع باگ مخلوط کنید.

راهکار:

1. به `main` برگردید.
2. یک Branch جدید برای رفع باگ بسازید.
3. باگ را برطرف کنید.
4. تغییرات را Commit کنید.
5. آن‌ها را با `main` ادغام کنید.
6. دوباره به Branch توسعه برگردید.

### **مرحله 1 - بازگشت به Main**

```
git switch main
```

### **مرحله 2 - ایجاد Branch اضطراری**

```
git switch -c bugfix/emergency
```

این Branch از آخرین Commit مربوط به `main` ساخته می‌شود.

### **مرحله 3 - اصلاح مشکل**

فایل موردنظر را ویرایش کنید.

### **مرحله 4 - ثبت تغییرات**

```
git add .
git commit -m "Fix critical error"
```

### **مرحله 5 - ادغام با Main**

```
git switch main
git merge bugfix/emergency
```

در این مرحله تغییرات Branch اضطراری وارد `main` می‌شوند.

### **مرحله 6 - بازگشت به کار قبلی**

```
git switch feature/new-design
```

اکنون می‌توانید توسعه قابلیت جدید را ادامه دهید.

**نمای کلی این سناریو**

```

main
  |
  A --- B ------------------- E
         \                 /
          C --- D --------
          bugfix/emergency

  A --- B --- F --- G
          \
           feature/new-design
  
```

نمودار مفهومی: تغییرات رفع باگ در مسیر اصلی ادغام می‌شوند و Branch توسعه مستقل باقی می‌ماند.

این سناریو نشان می‌دهد که چگونه می‌توانیم بدون از دست دادن کارهای نیمه‌تمام، وظایف فوری را مدیریت کنیم.

## **13. حذف Branch با** `git branch -d`

بعد از اتمام یک قابلیت یا رفع یک باگ، ممکن است دیگر به Branch مربوطه نیازی نداشته باشیم.

برای حذف Branch از دستور زیر استفاده می‌کنیم:

### **Syntax**

```
git branch -d <branch-name>
```

مثال:

```
git branch -d bugfix/emergency
```

خروجی فرضی:

```
Deleted branch bugfix/emergency (was a1b2c3d).
```

با اجرای این دستور Branch حذف می‌شود.

### **چرا از** `-d` **استفاده می‌کنیم؟**

گزینه `-d` یک روش ایمن برای حذف Branch است.

اگر Git تشخیص دهد Commitهای Branch هنوز در Branch مقصد یا مسیر فعلی ادغام نشده‌اند، از حذف آن جلوگیری می‌کند.

برای مثال:

```
git branch -d feature/new-design
```

اگر تغییرات این Branch هنوز ادغام نشده باشند، ممکن است با خطای زیر مواجه شوید:

```
error: The branch 'feature/new-design' is not fully merged.
```

در این حالت Git برای جلوگیری از حذف تصادفی تغییرات، اجازه حذف نمی‌دهد.

**نکته:** نمی‌توانید Branch فعلی را حذف کنید. ابتدا باید به Branch دیگری منتقل شوید.

مثال:

```
git switch main
git branch -d feature/new-design
```

## **14. حذف اجباری Branch با** `git branch -D`

گاهی می‌خواهیم Branchی را حذف کنیم که هنوز ادغام نشده است.

برای این کار از گزینه `-D` استفاده می‌کنیم:

```
git branch -D feature/experiment
```

این دستور Branch را بدون بررسی وضعیت ادغام حذف می‌کند.

### **تفاوت** `-d` **و** `-D`

|دستور|عملکرد|
|---|---|
|`git branch -d name`|حذف ایمن Branch ادغام‌شده|
|`git branch -D name`|حذف اجباری Branch حتی اگر ادغام نشده باشد|

### **هشدار مهم**

حذف Branch با `-D` به معنی حذف فوری تمام Commitهای آن از دیتابیس Git نیست؛ اما اشاره‌گر Branch حذف می‌شود و ممکن است دسترسی معمول به Commitهای آن از بین برود.

اگر Commitهای مهم فقط از طریق همان Branch قابل دسترسی باشند، ممکن است بعداً بازیابی آن‌ها دشوار شود.

بنابراین قبل از حذف اجباری، وضعیت Branch را بررسی کنید:

```
git log --oneline feature/experiment
```

همچنین می‌توانید Branchهای ادغام‌نشده را مشاهده کنید:

```
git branch --no-merged
```

GitHub+2

## **15. تغییر نام Branch با** `git branch -m`

گاهی نام یک Branch مناسب نیست یا می‌خواهیم نام آن را با استاندارد پروژه هماهنگ کنیم.

برای تغییر نام از گزینه `-m` استفاده می‌کنیم.

### **تغییر نام Branch فعلی**

```
git branch -m new-name
```

مثال:

```
git branch -m feature/login-page
```

این دستور نام Branch فعلی را به `feature/login-page` تغییر می‌دهد.

### **تغییر نام یک Branch مشخص**

```
git branch -m old-name new-name
```

مثال:

```
git branch -m feature/login feature/user-login
```

در این مثال نام Branch از `feature/login` به `feature/user-login` تغییر می‌کند.

### **تغییر نام اجباری با** `-M`

اگر Branch مقصد از قبل وجود داشته باشد، `-m` معمولاً اجازه تغییر نام نمی‌دهد.

برای تغییر نام اجباری می‌توان از `-M` استفاده کرد:

```
git branch -M old-name new-name
```

**هشدار:** این گزینه می‌تواند Branch مقصد موجود را جایگزین کند. قبل از استفاده، Branchها و Commitهای آن‌ها را بررسی کنید.

### **تغییر نام Branch در GitHub**

تغییر نام Branch محلی به‌صورت خودکار نام Branch در GitHub را تغییر نمی‌دهد.

برای هماهنگ‌کردن نسخه Remote باید تغییرات مربوط به Remote را نیز مدیریت کنید.

## **16. ایجاد Branch از یک Branch دیگر**

فرض کنید دو Branch داریم:

```
main
develop
```

می‌خواهیم Branch جدیدی به نام `feature/dashboard` ایجاد کنیم که از آخرین Commit مربوط به `develop` شروع شود.

ابتدا:

```
git branch feature/dashboard develop
```

این دستور Branch جدید را ایجاد می‌کند، اما شما را به آن منتقل نمی‌کند.

برای انتقال:

```
git switch feature/dashboard
```

یا هر دو کار را با یک دستور انجام دهید:

```
git switch -c feature/dashboard develop
```

### **کاربرد**

این قابلیت زمانی مفید است که:

- چندین Branch توسعه داشته باشیم.
- قابلیت جدیدی وابسته به تغییرات Branch دیگری باشد.
- بخواهیم از یک نقطه مشخص در تاریخچه توسعه را شروع کنیم.

## **17. Branchهای محلی و Remote**

تا اینجا بیشتر با Branchهای Local کار کردیم.

اما در پروژه‌هایی که از GitHub، GitLab یا Bitbucket استفاده می‌کنند، معمولاً Branchهای Remote نیز وجود دارند.

### **Local Branch چیست؟**

Branchی است که در Repository محلی شما وجود دارد.

برای مشاهده:

```
git branch
```

### **Remote-tracking Branch چیست؟**

Remote-tracking Branch تصویری از وضعیت یک Branch در Repository راه دور است که Git بعد از Fetch به‌روزرسانی می‌کند.

برای مشاهده:

```
git branch -r
```

مثال خروجی:

```
origin/main
origin/develop
origin/feature/login
```

### **مشاهده تمام Branchها**

```
git branch -a
```

خروجی:

```
* main
  feature/login
  remotes/origin/main
  remotes/origin/develop
```

### **ارسال Branch محلی به GitHub**

فرض کنید Branch زیر را ساخته‌ایم:

```
git switch -c feature/login
```

برای ارسال آن به Remote:

```
git push -u origin feature/login
```

گزینه `-u` یا `--set-upstream` ارتباط بین Branch محلی و Branch راه دور را تنظیم می‌کند.

بعد از این کار، در بسیاری از شرایط می‌توانیم از دستور ساده‌تر استفاده کنیم:

```
git push
```

و برای دریافت تغییرات:

```
git pull
```

### **دریافت اطلاعات Branchهای Remote**

```
git fetch
```

این دستور اطلاعات Remote را دریافت می‌کند و Remote-tracking Branchها را به‌روزرسانی می‌کند.

**نکته:** `git branch -r` Branchهای Remote را نمایش می‌دهد؛ اما برای دریافت آخرین وضعیت آن‌ها باید Fetch انجام شود.

## **18. الگوی نام‌گذاری Branchها**

در پروژه‌های حرفه‌ای بهتر است نام Branchها واضح، قابل فهم و متناسب با کاری باشد که انجام می‌دهیم.

### **نام‌گذاری پیشنهادی**

|Prefix|کاربرد|مثال|
|---|---|---|
|`feature/`|قابلیت جدید|`feature/user-login`|
|`bugfix/`|رفع باگ|`bugfix/header-error`|
|`hotfix/`|اصلاح فوری|`hotfix/payment-crash`|
|`experiment/`|آزمایش ایده|`experiment/new-layout`|
|`refactor/`|بازآرایی کد|`refactor/auth-service`|
|`docs/`|تغییر مستندات|`docs/update-readme`|
|`test/`|تغییرات تست|`test/login-tests`|
|`release/`|آماده‌سازی نسخه|`release/1.0.0`|

### **Best Practices در نام‌گذاری**

1. نام Branch باید هدف آن را مشخص کند.
2. نام‌ها را کوتاه و قابل فهم انتخاب کنید.
3. از فاصله در نام Branch استفاده نکنید.
4. برای جداکردن کلمات از `-` یا `/` استفاده کنید.
5. در یک پروژه از یک استاندارد ثابت استفاده کنید.
6. برای هر وظیفه مشخص، یک Branch مستقل ایجاد کنید.

مثال‌های مناسب:

```
feature/user-registration
feature/dashboard
bugfix/login-validation
docs/git-guide
refactor/database-layer
```

مثال‌های نامناسب:

```
test
new
my-branch
final-final
change2
```

## **19. تفاوت Branch، Commit و Working Directory**

برای درک بهتر Branch باید این 3 مفهوم را از یکدیگر تفکیک کنیم.

|مفهوم|توضیح|
|---|---|
|Branch|اشاره‌گر به یک Commit مشخص|
|Commit|یک Snapshot از وضعیت پروژه|
|Working Directory|فایل‌هایی که در حال حاضر در محیط کاری مشاهده و ویرایش می‌کنیم|

### **ارتباط آن‌ها**

فرض کنید تاریخچه پروژه به این شکل باشد:

```
A --- B --- C
            |
           main
```

در اینجا:

- `main` یک Branch است.
- `C` یک Commit است.
- فایل‌های پروژه در Working Directory مطابق Commit `C` هستند.
    

اگر یک Branch جدید بسازیم:

```
git branch feature
```

و به آن برویم:

```
git switch feature
```

در ابتدا هر دو Branch به Commit `C` اشاره می‌کنند.

حالا تغییراتی ایجاد و Commit می‌کنیم:

```
A --- B --- C --- D
            |     |
           main  feature
```

اکنون Working Directory نیز مطابق Commit `D` خواهد بود.

این مدل ذهنی کمک می‌کند بفهمیم چرا تغییرات یک Branch لزوماً در Branch دیگر دیده نمی‌شوند.

## **20. اشتباهات رایج در مدیریت Branch**

### **اشتباه 1: تصور اینکه** `git branch` **شما را به Branch جدید منتقل می‌کند**

```
git branch feature/login
```

این دستور فقط Branch را ایجاد می‌کند.

برای انتقال:

```
git switch feature/login
```

یا از ابتدا:

```
git switch -c feature/login
```

### **اشتباه 2: Commit کردن در Branch اشتباه**

قبل از Commit وضعیت Branch را بررسی کنید:

```
git status
```

اگر روی Branch اشتباه هستید، ابتدا وضعیت تغییرات را بررسی کنید و سپس جابه‌جا شوید.

### **اشتباه 3: انتظار مشاهده تغییرات یک Branch در Branch دیگر**

اگر تغییرات را در `feature/login` Commit کرده‌اید، به‌صورت خودکار در `main` نمایش داده نمی‌شوند.
برای انتقال تغییرات باید از Merge یا روش‌های دیگر استفاده کنید.

### **اشتباه 4: حذف Branch ادغام‌نشده با** `-D`

```
git branch -D feature/login
```

این دستور بدون بررسی ادغام، Branch را حذف می‌کند.

قبل از آن:

```
git branch --no-merged
```

### **اشتباه 5: جابه‌جایی بدون بررسی تغییرات محلی**

قبل از Switch:

```
git status
```

اگر تغییرات ثبت‌نشده دارید، درباره Commit کردن یا Stash کردن آن‌ها تصمیم بگیرید.

### **اشتباه 6: تصور اینکه تغییر نام Local Branch، Remote را نیز تغییر می‌دهد**

```
git branch -m old-name new-name
```

این دستور فقط Branch محلی را تغییر نام می‌دهد.

Branch راه دور باید جداگانه مدیریت شود.

## **21. Best Practices**

برای مدیریت حرفه‌ای Branchها:

1. برای هر قابلیت جدید یک Branch مستقل ایجاد کنید.
2. Branch اصلی را تا حد امکان پایدار نگه دارید.
3. نام‌های واضح و استاندارد انتخاب کنید.
4. پیش از شروع کار، Branch فعلی را بررسی کنید.
5. Commitهای کوچک و هدفمند ایجاد کنید.
6. تغییرات Branch اصلی را به‌صورت منظم دریافت کنید.
7. Branchهای تکمیل‌شده و غیرضروری را حذف کنید.
8. قبل از حذف Branch، وضعیت Merge را بررسی کنید.
9. از `-D` فقط در شرایطی استفاده کنید که از حذف Branch مطمئن هستید.
10. در پروژه‌های تیمی، Branchهای مستقل برای وظایف مختلف ایجاد کنید.

## **22. جدول مرجع دستورات Git Branch**

|دستور|کاربرد|
|---|---|
|`git branch`|نمایش Branchهای محلی|
|`git branch name`|ایجاد Branch جدید|
|`git branch -a`|نمایش Local و Remote Branchها|
|`git branch -r`|نمایش Remote-tracking Branchها|
|`git branch -v`|نمایش آخرین Commit هر Branch|
|`git branch -vv`|نمایش اطلاعات بیشتر و Upstream|
|`git branch --merged`|نمایش Branchهای ادغام‌شده|
|`git branch --no-merged`|نمایش Branchهای ادغام‌نشده|
|`git branch name HEAD~2`|ایجاد Branch از Commit مشخص|
|`git switch name`|جابه‌جایی به Branch|
|`git switch -`|بازگشت به Branch قبلی|
|`git switch -c name`|ایجاد و فعال‌کردن Branch جدید|
|`git switch -c name develop`|ایجاد Branch از `develop`|
|`git switch -C name`|ایجاد اجباری یا بازنشانی Branch و انتقال به آن|
|`git branch -d name`|حذف ایمن Branch|
|`git branch -D name`|حذف اجباری Branch|
|`git branch -m new-name`|تغییر نام Branch فعلی|
|`git branch -m old new`|تغییر نام Branch مشخص|
|`git branch -M old new`|تغییر نام اجباری|
|`git push -u origin name`|ارسال Branch و تنظیم Upstream|
|`git fetch`|دریافت اطلاعات Remote|
|`git status`|نمایش Branch فعلی و وضعیت فایل‌ها|

## **23. واژه‌نامه Git Branch**

|اصطلاح|معنی|
|---|---|
|Branch|شاخه|
|Main Branch|شاخه اصلی|
|Feature Branch|شاخه توسعه قابلیت|
|Bugfix Branch|شاخه رفع باگ|
|Hotfix|اصلاح فوری|
|Pointer|اشاره‌گر|
|HEAD|اشاره‌گر به وضعیت فعلی Checkout|
|Local Branch|شاخه محلی|
|Remote Branch|شاخه راه دور|
|Remote-tracking Branch|اشاره‌گر محلی به وضعیت Branch راه دور|
|Upstream|Branch راه دور مرتبط با Branch محلی|
|Merge|ادغام تغییرات|
|Switch|جابه‌جایی بین Branchها|
|Snapshot|تصویر وضعیت پروژه در یک Commit|
|Working Directory|محیط کاری پروژه|
|Staging Area|محیط آماده‌سازی Commit|
|Conflict|تداخل تغییرات|
|Tracking|دنبال‌کردن Branch راه دور|

## **24. تمرین‌های Git Branch**

### **تمرین 1 - ساخت Branch**

یک Repository ایجاد کنید و Branchی به نام `feature/about-page` بسازید.

**سؤال:** آیا بعد از اجرای `git branch feature/about-page` روی Branch جدید قرار می‌گیرید؟

### **تمرین 2 - مشاهده Branchها**

حداقل 3 Branch ایجاد کنید:

```
main
feature/login
feature/register
```

سپس تمام Branchهای محلی را نمایش دهید.

**سؤال:** علامت `*` کنار نام کدام Branch قرار می‌گیرد؟

### **تمرین 3 - جابه‌جایی Branch**

بین `main` و `feature/login` جابه‌جا شوید.

سپس با یک دستور به Branch قبلی برگردید.

### **تمرین 4 - ایجاد و انتقال هم‌زمان**

Branch جدیدی به نام `bugfix/header` ایجاد کنید و بلافاصله به آن منتقل شوید.

**سؤال:** چه تفاوتی بین `git branch` و `git switch -c` وجود دارد؟

### **تمرین 5 - کار کردن در Branch**

در Branch `feature/login` یک فایل به نام `login.html` ایجاد کنید.

سپس:

1. فایل را Stage کنید.
2. آن را Commit کنید.
3. به `main` برگردید.
4. بررسی کنید آیا فایل `login.html` وجود دارد یا خیر.

**سؤال:** چرا فایل در `main` مشاهده نمی‌شود؟

### **تمرین 6 - تغییر نام Branch**

نام Branch زیر را تغییر دهید:

```
feature/register
```

نام جدید:

```
feature/user-registration
```

### **تمرین 7 - حذف Branch**

Branch زیر را حذف کنید:

```
feature/user-registration
```

ابتدا از روش ایمن استفاده کنید.

**سؤال:** اگر Branch ادغام نشده باشد چه اتفاقی می‌افتد؟

### **تمرین 8 - Branch اضطراری**

در حال توسعه قابلیت جدیدی هستید؛ اما باید یک باگ فوری را برطرف کنید.
با استفاده از Branchهای مستقل این سناریو را اجرا کنید.

### **تمرین 9 - بررسی Remote Branch**

تمام Branchهای Local و Remote را نمایش دهید.
**سؤال:** تفاوت `git branch -a` و `git branch -r` چیست؟

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git branch feature/about-page
```

خیر. این دستور فقط Branch را ایجاد می‌کند.

### **پاسخ تمرین 2**

```
git branch
```

علامت `*` کنار Branch فعال قرار می‌گیرد.

### **پاسخ تمرین 3**

```
git switch feature/login
```

```
git switch main
```

برای بازگشت سریع به Branch قبلی:

```
git switch -
```

### **پاسخ تمرین 4**

```
git switch -c bugfix/header
```

این دستور Branch را ایجاد می‌کند و بلافاصله به آن منتقل می‌شود.

### **پاسخ تمرین 5**

```
git switch feature/login
```

```
git add login.html
git commit -m "Add login page"
```

```
git switch main
```

فایل در `main` مشاهده نمی‌شود، زیرا Commit آن فقط در Branch `feature/login` ثبت شده است.

### **پاسخ تمرین 6**

```
git branch -m feature/register feature/user-registration
```

### **پاسخ تمرین 7**

```
git branch -d feature/user-registration
```

اگر Branch ادغام نشده باشد، Git از حذف آن جلوگیری می‌کند.

### **پاسخ تمرین 8**

```
git switch main
git switch -c bugfix/emergency
```

پس از رفع مشکل:

```
git add .
git commit -m "Fix emergency bug"
```

سپس:

```
git switch main
git merge bugfix/emergency
```

### **پاسخ تمرین 9**

```
git branch -a
```

تمام Branchهای Local و Remote-tracking را نمایش می‌دهد.

```
git branch -r
```

فقط Remote-tracking Branchها را نمایش می‌دهد.

## **26. Mini Project - مدیریت Branchهای یک وب‌سایت**

در این پروژه قرار است یک Repository ساده برای توسعه یک وب‌سایت ایجاد کنیم.

هدف این است که بتوانیم قابلیت‌های مختلف را در Branchهای مستقل توسعه دهیم.

### **مرحله 1 - ایجاد Repository**

```
mkdir Website-Development
cd Website-Development
git init -b main
```

### **مرحله 2 - ایجاد فایل اولیه**

فایلی با نام `index.html` بسازید:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
</body>
</html>
```

سپس:

```
git add .
git commit -m "Create initial website"
```

### **مرحله 3 - ایجاد Branch طراحی**

```
git switch -c feature/homepage-design
```

در فایل `index.html` تغییراتی ایجاد کنید و یک فایل `style.css` بسازید.

سپس:

```
git add .
git commit -m "Add homepage design"
```

### **مرحله 4 - ایجاد Branch ورود کاربران**

به Branch اصلی برگردید:

```
git switch main
```

Branch جدید بسازید:

```
git switch -c feature/login
```

یک فایل به نام `login.html` ایجاد کنید.

سپس:

```
git add .
git commit -m "Add login page"
```

### **مرحله 5 - ایجاد Branch رفع باگ**

به `main` برگردید:

```
git switch main
```

Branch جدید بسازید:

```
git switch -c bugfix/homepage-title
```

عنوان صفحه را اصلاح کنید و تغییرات را ثبت کنید:

```
git add .
git commit -m "Fix homepage title"
```

### **مرحله 6 - بررسی Branchها**

```
git branch
```

خروجی مورد انتظار:

```
* bugfix/homepage-title
  feature/homepage-design
  feature/login
  main
```

### **مرحله 7 - بررسی فایل‌ها در Branchهای مختلف**

به Branch طراحی بروید:

```
git switch feature/homepage-design
```

بررسی کنید فایل `style.css` وجود دارد.

سپس:

```
git switch feature/login
```

بررسی کنید فایل `login.html` وجود دارد.

در نهایت:

```
git switch main
```

بررسی کنید که فایل‌های جدید هنوز در `main` وجود ندارند.

### **مرحله 8 - بررسی Branchهای ادغام‌نشده**

```
git branch --no-merged
```

این دستور Branchهایی را که هنوز در Branch فعلی ادغام نشده‌اند نمایش می‌دهد.

### **اهداف پروژه**

در پایان باید بتوانید:
- چند Branch مستقل ایجاد کنید.
- بین Branchها جابه‌جا شوید.
- تغییرات متفاوتی در هر Branch ثبت کنید.
- تفاوت فایل‌ها در Branchهای مختلف را مشاهده کنید.
- Branchهای تکمیل‌شده را مدیریت کنید.
- از حذف ناخواسته تغییرات جلوگیری کنید.

## **27. سؤالات مرور و مصاحبه**

1. Branch در Git چیست؟
2. چرا Branchها در پروژه‌های نرم‌افزاری اهمیت دارند؟
3. تفاوت `git branch` و `git switch` چیست؟
4. دستور `git switch -c` چه کاری انجام می‌دهد؟
5. علامت `*` در خروجی `git branch` چه مفهومی دارد؟
6. تفاوت `git branch -d` و `git branch -D` چیست؟
7. چگونه نام یک Branch را تغییر می‌دهیم؟
8. تفاوت `git switch` و `git checkout` چیست؟
9. Remote-tracking Branch چیست؟
10. چرا تغییرات یک Branch به‌صورت خودکار در Branch دیگر نمایش داده نمی‌شوند؟
11. چگونه می‌توانیم Branch جدیدی از یک Commit مشخص بسازیم؟
12. هنگام جابه‌جایی Branch با تغییرات ثبت‌نشده چه اتفاقی می‌افتد؟
13. گزینه `-u` در دستور `git push` چه کاربردی دارد؟
14. تفاوت `git branch -a` و `git branch -r` چیست؟
15. در چه شرایطی استفاده از Branch اضطراری مفید است؟

## **28. جمع‌بندی**

در این فصل با یکی از مهم‌ترین قابلیت‌های Git آشنا شدیم: Branch Management.

مهم‌ترین دستورات این فصل:

**ایجاد Branch:**

```
git branch feature/login
```

**ایجاد و جابه‌جایی هم‌زمان:**

```
git switch -c feature/login
```

**مشاهده Branchها:**

```
git branch
```

**مشاهده تمام Branchها:**

```
git branch -a
```

**جابه‌جایی بین Branchها:**

```
git switch main
```

**بازگشت به Branch قبلی:**

```
git switch -
```

**تغییر نام Branch:**

```
git branch -m old-name new-name
```

**حذف ایمن Branch:**

```
git branch -d feature/login
```

**حذف اجباری Branch:**

```
git branch -D feature/login
```

**مشاهده Branchهای ادغام‌نشده:**

```
git branch --no-merged
```

**ارسال Branch به Remote:**

```
git push -u origin feature/login
```

مهم‌ترین نکته این فصل این است که Branchها به ما اجازه می‌دهند چند مسیر توسعه مستقل داشته باشیم و بدون ایجاد تغییر مستقیم در نسخه اصلی، قابلیت‌های جدید را توسعه دهیم.

---