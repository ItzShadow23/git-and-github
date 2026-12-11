# **فصل 17 - گردش کار در Git (Git Workflow)**

## **1. مقدمه**

تا این مرحله با دستورهای مختلف Git مانند `git add`، `git commit`، `git push`، `git branch` و `git merge` آشنا شدیم.
اما نکته مهم این است که در پروژه‌های واقعی، این دستورها به‌صورت جداگانه استفاده نمی‌شوند؛ بلکه بخشی از یک فرایند مشخص هستند که به آن **Git Workflow** یا گردش کار Git گفته می‌شود.

Git Workflow مشخص می‌کند:

- تغییرات را کجا ایجاد کنیم.
- چه تغییراتی را برای ثبت آماده کنیم.
- چگونه تغییرات را در تاریخچه پروژه ذخیره کنیم.
- چگونه تغییرات را با دیگران به اشتراک بگذاریم.
- چگونه اشتباهات را بررسی و اصلاح کنیم.

طبق مستندات W3Schools، گردش کار پایه Git شامل Working Directory، Staging Area، Repository، دستورهای `git add`، `git commit`، `git push` و `git status` است.

## **2. مفهوم Git Workflow**

Git یک سیستم کنترل نسخه توزیع‌شده (Distributed Version Control System) است.
یعنی هر توسعه‌دهنده می‌تواند یک نسخه محلی از Repository داشته باشد، تغییرات خود را ایجاد کند و آن‌ها را در Repository محلی ثبت کند؛ سپس در صورت نیاز تغییرات را به Repository راه دور ارسال کند.

گردش کار پایه Git را می‌توان به این شکل نمایش داد:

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

این مسیر نشان می‌دهد که تغییرات چگونه از محیط کاری به تاریخچه محلی و سپس به Repository راه دور منتقل می‌شوند.

نکته مهم: `git push` بخشی از گردش کار اشتراک‌گذاری تغییرات است؛ برای ثبت Commit محلی به اینترنت یا اتصال به GitHub نیازی نداریم.

## **3. سه ناحیه اصلی Git**

برای درک صحیح Workflow باید تفاوت سه ناحیه اصلی Git را بدانیم.

### **3.1. Working Directory**

Working Directory همان پوشه پروژه روی کامپیوتر است که فایل‌ها در آن قرار دارند.

در این بخش می‌توانیم:

- فایل جدید ایجاد کنیم.
- فایل‌های موجود را ویرایش کنیم.
- فایل‌ها را حذف کنیم.
- ساختار پوشه‌ها را تغییر دهیم.

Git تغییرات این بخش را شناسایی می‌کند، اما تا زمانی که آن‌ها را Stage یا Commit نکنیم، وارد تاریخچه Repository نمی‌شوند.

### **3.2. Staging Area**

Staging Area یا Index فضایی برای آماده‌سازی تغییرات پیش از Commit است.

با دستور `git add` تغییرات موردنظر را به این بخش منتقل می‌کنیم.

برای مثال:

```
git add index.html
```

در این حالت تغییرات فایل `index.html` برای Commit بعدی آماده می‌شوند.

مزیت اصلی Staging Area این است که می‌توانیم تعیین کنیم دقیقاً کدام تغییرات در Commit بعدی قرار بگیرند.

### **3.3. Repository**

Repository محلی بخشی است که Git اطلاعات Commitها و تاریخچه پروژه را در آن نگهداری می‌کند.

با دستور زیر تغییرات Stage شده را ثبت می‌کنیم:

```
git commit -m "Add homepage"
```

پس از اجرای موفق این دستور، یک Commit جدید در تاریخچه Repository ایجاد می‌شود.

این Commit یک Snapshot از وضعیت فایل‌های تحت کنترل Git در آن لحظه است.

What is Git?+1

## **4. مراحل اصلی Git Workflow**

یک Workflow ساده معمولاً شامل مراحل زیر است:

1. ایجاد یا دریافت Repository
2. بررسی وضعیت پروژه
3. ایجاد تغییرات در فایل‌ها
4. بررسی تغییرات
5. انتقال تغییرات به Staging Area
6. ثبت Commit
7. ارسال Commitها به Remote Repository

در ادامه هر مرحله را بررسی می‌کنیم.

### **4.1. بررسی وضعیت Repository**

قبل از انجام هر کاری بهتر است وضعیت پروژه را بررسی کنیم.

```
git status
```

این دستور اطلاعاتی درباره موارد زیر نمایش می‌دهد:

- Branch فعلی
- فایل‌های Modified
- فایل‌های Untracked
- فایل‌های Staged
- تغییرات ثبت‌نشده

استفاده مکرر از `git status` یکی از عادت‌های مهم در کار با Git است.

### **4.2. ایجاد تغییرات**

در این مرحله فایل‌های پروژه را تغییر می‌دهیم.

برای مثال:

```
MyProject/
│
├── index.html
├── style.css
└── script.js
```

فرض کنیم قصد داریم عنوان صفحه را تغییر دهیم و یک فایل جدید به پروژه اضافه کنیم.

```
MyProject/
│
├── index.html
├── style.css
├── script.js
└── about.html
```

در این مرحله تغییرات هنوز به Staging Area منتقل نشده‌اند.

### **4.3. بررسی تغییرات**

برای مشاهده تغییرات فایل‌هایی که هنوز Stage نشده‌اند:

```
git diff
```

برای مشاهده تغییرات Stage شده:

```
git diff --staged
```

این مرحله کمک می‌کند قبل از Commit، تغییرات ناخواسته را شناسایی کنیم.

### **4.4. انتقال تغییرات به Staging Area**

برای Stage کردن یک فایل مشخص:

```
git add index.html
```

برای Stage کردن تمام تغییرات قابل شناسایی در پوشه فعلی و زیرپوشه‌ها:

```
git add .
```

برای Stage کردن تمام تغییرات فایل‌های Tracked و همچنین فایل‌های جدید و حذف‌شده در کل Working Tree:

```
git add -A
```

تفاوت مهم:

- `git add <file>`: فقط فایل مشخص‌شده را Stage می‌کند.
- `git add .`: تغییرات قابل شناسایی در مسیر فعلی و زیرمسیرهای آن را Stage می‌کند.
- `git add -A`: تمام تغییرات را در کل Working Tree Stage می‌کند.

### **4.5. ثبت Commit**

پس از آماده‌سازی تغییرات، آن‌ها را ثبت می‌کنیم:

```
git commit -m "Update project files"
```

پیام Commit باید مشخص کند چه تغییری ایجاد شده است.

نمونه پیام‌های مناسب:

```
Add navigation menu
Fix login validation
Update homepage styles
Remove unused files
```

### **4.6. ارسال تغییرات به Remote Repository**

پس از ثبت Commit، تغییرات در Repository محلی قرار دارند.

برای ارسال آن‌ها به Remote Repository:

```
git push
```

اگر Upstream برای Branch فعلی تنظیم نشده باشد، می‌توانیم آن را هنگام Push مشخص کنیم:

```
git push -u origin main
```

در این دستور:

- `origin`: نام Remote Repository
- `main`: نام Branch مقصد
- `-u`: تنظیم Upstream برای Push و Pullهای بعدی

پس از تنظیم Upstream، معمولاً اجرای `git push` کافی است.

## **5. بررسی دقیق وضعیت فایل‌ها در Workflow**

یکی از مهم‌ترین مهارت‌ها در Git این است که بتوانیم وضعیت هر فایل را تشخیص دهیم.

Git فایل‌ها را از نظر وضعیت کاری به چند دسته تقسیم می‌کند:

|وضعیت|توضیح|
|---|---|
|Untracked|فایلی که Git هنوز آن را تحت کنترل نسخه قرار نداده است.|
|Modified|فایلی که پس از آخرین Commit تغییر کرده است.|
|Staged|تغییراتی که برای Commit بعدی آماده شده‌اند.|
|Unmodified|فایلی که نسبت به آخرین Commit تغییری نکرده است.|

برای مشاهده وضعیت:

```
git status
```

### **مثال عملی**

فرض کنیم فایل `index.html` را تغییر داده‌ایم.

ابتدا:

```
git status
```

خروجی احتمالی:

```
On branch main

Changes not staged for commit:
  modified: index.html
```

حالا فایل را Stage می‌کنیم:

```
git add index.html
```

دوباره وضعیت را بررسی می‌کنیم:

```
git status
```

خروجی احتمالی:

```
On branch main

Changes to be committed:
  modified: index.html
```

در نهایت Commit می‌کنیم:

```
git commit -m "Update homepage"
```

اکنون تغییرات ثبت شده‌اند و فایل نسبت به آخرین Commit وضعیت Unmodified دارد.

## **6. تفاوت Git Add و Git Commit**

این دو دستور وظایف متفاوتی دارند.

|دستور|وظیفه|
|---|---|
|`git add`|آماده‌سازی تغییرات برای Commit|
|`git commit`|ثبت تغییرات Stage شده در تاریخچه|

برای مثال:

```
git add index.html
git commit -m "Update homepage"
```

دستور اول تغییرات را وارد Staging Area می‌کند.

دستور دوم یک Commit از محتوای Staging Area می‌سازد.

**نکته مهم:** اگر پس از اجرای `git add` دوباره فایل را تغییر دهیم، تغییر جدید به‌صورت خودکار وارد Staging Area نمی‌شود.

مثال:

```
git add index.html
```

سپس دوباره فایل را ویرایش می‌کنیم.

در این وضعیت ممکن است فایل هم‌زمان دارای تغییرات Staged و Unstaged باشد.

برای مشاهده این دو دسته:

```
git diff
git diff --staged
```

- `git diff`: تغییرات Unstaged را نشان می‌دهد.
- `git diff --staged`: تغییرات Staged را نشان می‌دهد.

## **7. استفاده از git commit -a**

Git یک روش کوتاه‌تر برای Stage و Commit کردن تغییرات فایل‌های Tracked ارائه می‌دهد.

```
git commit -a -m "Update existing files"
```

این دستور تغییرات فایل‌های Tracked را Stage کرده و سپس Commit می‌کند.

اما یک محدودیت مهم دارد:

**فایل‌های جدید و Untracked با این دستور Stage نمی‌شوند.**

مثال:

فرض کنیم پروژه شامل فایل‌های زیر است:

```
index.html
style.css
about.html
```

اگر `index.html` و `style.css` قبلاً توسط Git Track شده باشند، تغییرات آن‌ها با دستور زیر Stage و Commit می‌شوند:

```
git commit -a -m "Update website"
```

اما اگر `about.html` یک فایل جدید و Untracked باشد، باید ابتدا آن را اضافه کنیم:

```
git add about.html
git commit -a -m "Add about page"
```

البته می‌توانیم همه تغییرات را با روش معمول نیز ثبت کنیم:

```
git add -A
git commit -m "Update website"
```

برای افراد مبتدی، روش دوم معمولاً قابل فهم‌تر و کنترل‌پذیرتر است.

## **8. اصلاح اشتباهات در Git Workflow**

در حین کار ممکن است اشتباهاتی رخ دهد؛ مثلاً:

- فایلی را اشتباهی Stage کنیم.
- تغییرات ناخواسته‌ای ایجاد کنیم.
- پیام Commit را اشتباه بنویسیم.
- یک Commit اشتباه ثبت کنیم.

Git دستورهای مختلفی برای اصلاح این وضعیت‌ها دارد.

### **8.1. خارج کردن فایل از Staging Area**

اگر فایلی را اشتباهی Stage کرده‌ایم:

```
git restore --staged index.html
```

این دستور فایل را از Staging Area خارج می‌کند، اما تغییرات آن را در Working Directory نگه می‌دارد.

### **8.2. لغو تغییرات Unstaged**

برای بازگرداندن یک فایل به وضعیت آخرین Commit:

```
git restore index.html
```

هشدار

این دستور تغییرات Unstaged فایل را حذف می‌کند. اگر این تغییرات را نیاز داشته باشید، ممکن است دیگر نتوانید آن‌ها را بازیابی کنید.

### **8.3. لغو آخرین Commit**

برای لغو آخرین Commit و نگه داشتن تغییرات در Working Directory:

```
git reset HEAD~1
```

در حالت پیش‌فرض، `git reset` از نوع Mixed است؛ بنابراین تغییرات Commit لغوشده در Working Directory باقی می‌مانند، اما از Staging Area خارج می‌شوند.

برای نگه داشتن تغییرات در حالت Staged:

```
git reset --soft HEAD~1
```

برای آشنایی عمیق‌تر با تفاوت Reset و Revert باید فصل اختصاصی Git Reset را مطالعه کنیم.

### **8.4. اصلاح آخرین Commit**

اگر Commit کرده‌ایم اما می‌خواهیم فایل دیگری به آن اضافه کنیم:

```
git add style.css
git commit --amend
```

همچنین می‌توانیم پیام آخرین Commit را اصلاح کنیم:

```
git commit --amend -m "Update website styles"
```

نکته: از `--amend` برای اصلاح Commitهایی که هنوز منتشر نشده‌اند استفاده کنید. تغییر Commit منتشرشده می‌تواند تاریخچه مشترک را برای همکاران مشکل‌ساز کند.

## **9. Workflow کامل در یک پروژه محلی**

در این بخش یک سناریوی کامل را اجرا می‌کنیم.

فرض کنیم می‌خواهیم یک وب‌سایت ساده بسازیم.

### **مرحله 1: ساخت پوشه پروژه**

```
mkdir MyWebsite
cd MyWebsite
```

### **مرحله 2: راه‌اندازی Repository**

```
git init
```

### **مرحله 3: ساخت فایل‌ها**

ساختار پروژه:

```
MyWebsite/
│
├── index.html
└── style.css
```

### **مرحله 4: بررسی وضعیت**

```
git status
```

چون فایل‌ها هنوز به Git معرفی نشده‌اند، در وضعیت Untracked قرار دارند.

### **مرحله 5: Stage کردن فایل‌ها**

```
git add .
```

### **مرحله 6: بررسی Staging Area**

```
git status
```

اکنون فایل‌ها در بخش Changes to be committed نمایش داده می‌شوند.

### **مرحله 7: ثبت اولین Commit**

```
git commit -m "Initial project setup"
```

### **مرحله 8: ایجاد تغییرات جدید**

فایل `index.html` را ویرایش می‌کنیم و یک بخش جدید به آن اضافه می‌کنیم.

### **مرحله 9: بررسی تغییرات**

```
git diff
```

### **مرحله 10: Stage کردن تغییرات**

```
git add index.html
```

### **مرحله 11: ثبت Commit جدید**

```
git commit -m "Add homepage content"
```

### **مرحله 12: مشاهده تاریخچه**

```
git log --oneline
```

اکنون دو Commit در تاریخچه پروژه داریم.

## **10. Workflow در پروژه‌های متصل به GitHub**

در پروژه‌های واقعی معمولاً Repository محلی به یک Remote Repository در GitHub متصل است.

در این حالت Workflow کمی گسترده‌تر می‌شود.

### **مرحله 1: بررسی Remote**

```
git remote -v
```

این دستور Remoteهای تنظیم‌شده را نمایش می‌دهد.

### **مرحله 2: دریافت تغییرات جدید**

قبل از شروع کار، بهتر است وضعیت Repository محلی را با Remote هماهنگ کنیم.

```
git fetch origin
```

این دستور اطلاعات و Commitهای جدید Remote را دریافت می‌کند، اما به‌تنهایی Branch فعلی را با آن‌ها ادغام نمی‌کند.

برای دریافت و ادغام تغییرات Branch متناظر:

```
git pull
```

در حالت معمول، `git pull` شامل دریافت اطلاعات با Fetch و سپس ادغام تغییرات با Merge است؛ البته رفتار آن می‌تواند با تنظیمات Pull تغییر کند.

### **مرحله 3: ایجاد Branch جدید**

برای اینکه تغییرات جدید را مستقیماً روی `main` انجام ندهیم:

```
git switch -c feature/homepage
```

### **مرحله 4: انجام تغییرات**

فایل‌های موردنیاز را ویرایش می‌کنیم.

### **مرحله 5: Stage کردن تغییرات**

```
git add .
```

### **مرحله 6: ثبت Commit**

```
git commit -m "Add homepage feature"
```

### **مرحله 7: ارسال Branch به GitHub**

```
git push -u origin feature/homepage
```

### **مرحله 8: بررسی و ادغام تغییرات**

در GitHub می‌توانیم یک Pull Request ایجاد کنیم تا تغییرات بررسی شوند و پس از تأیید، در Branch اصلی ادغام شوند.

این فرایند در تیم‌های توسعه نرم‌افزار بسیار رایج است.

GitLab Docs+1

## **11. تفاوت Local Repository و Remote Repository**

برای درک Workflow باید تفاوت این دو را بدانیم.

|ویژگی|Local Repository|Remote Repository|
|---|---|---|
|محل قرارگیری|کامپیوتر شخصی|سرور یا سرویس میزبانی|
|دسترسی|محلی|از طریق شبکه|
|ثبت Commit|با `git commit`|Commitها پس از Push دریافت می‌شوند|
|دریافت تغییرات|از Working Directory و تاریخچه محلی|با `git fetch` یا `git pull`|
|ارسال تغییرات|مبدأ ارسال|با `git push`|

نکته مهم:

`git commit` و `git push` یک کار انجام نمی‌دهند.

```
git commit
     |
     v
Local Repository
     |
     | git push
     v
Remote Repository
```

Commit تغییرات را در Repository محلی ثبت می‌کند؛ Push Commitهای محلی را به Remote ارسال می‌کند.

## **12. Workflow مبتنی بر Branch**

در پروژه‌های حرفه‌ای بهتر است برای هر قابلیت یا اصلاحیه یک Branch جداگانه داشته باشیم.

برای مثال:

```
main
 │
 ├── feature/login
 │
 ├── feature/dashboard
 │
 └── bugfix/navbar
```

هر Branch می‌تواند تغییرات مستقلی داشته باشد.

یک Workflow متداول:

1. دریافت آخرین تغییرات Branch اصلی
2. ایجاد Branch جدید
3. توسعه قابلیت یا رفع اشکال
4. Stage کردن تغییرات
5. ثبت Commit
6. Push کردن Branch
7. ایجاد Pull Request
8. بررسی کد
9. Merge کردن تغییرات
10. حذف Branch اضافی

این روش باعث می‌شود توسعه قابلیت‌های مختلف بدون ایجاد تداخل مستقیم در Branch اصلی انجام شود.

## **13. انواع Workflow در پروژه‌های نرم‌افزاری**

Git فقط یک روش ثابت برای کار کردن ندارد. تیم‌ها می‌توانند بر اساس اندازه پروژه، تعداد توسعه‌دهندگان و شیوه انتشار نرم‌افزار، Workflow متفاوتی انتخاب کنند.

### **13.1. Basic Workflow**

مناسب پروژه‌های ساده

در این روش مستقیماً روی یک Branch کار می‌کنیم.

```
main
 |
 | Modify
 v
 git add
 |
 v
 git commit
 |
 v
 git push
```

این روش برای پروژه‌های شخصی و کوچک مناسب است.

### **13.2. Feature Branch Workflow**

در این روش برای هر قابلیت یک Branch جداگانه ایجاد می‌کنیم.

```
main
 |
 ├── feature/login
 |
 ├── feature/register
 |
 └── feature/profile
```

پس از تکمیل هر قابلیت، Branch مربوطه با Branch اصلی ادغام می‌شود.

مزایا:

- جداسازی قابلیت‌ها
- کاهش تداخل تغییرات
- امکان بررسی مستقل هر قابلیت
- مدیریت بهتر توسعه هم‌زمان

### **13.3. GitHub Flow**

GitHub Flow یک Workflow ساده برای همکاری تیمی است.

مراحل متداول:

1. ایجاد Branch از Branch اصلی
2. انجام تغییرات
3. ثبت Commit
4. Push کردن Branch
5. ایجاد Pull Request
6. بررسی و دریافت بازخورد
7. Merge کردن Pull Request
8. استقرار یا انتشار تغییرات در صورت نیاز

این Workflow برای تیم‌هایی که به‌صورت مداوم توسعه و انتشار انجام می‌دهند مناسب است.

نکته: GitHub Flow یک روش همکاری و توسعه است، نه یک دستور مستقل Git.

### **13.4. Gitflow Workflow**

Gitflow یک مدل شاخه‌بندی ساختاریافته‌تر است که برای مدیریت توسعه، انتشار و اصلاحات اضطراری طراحی شده است.

Branchهای اصلی آن عبارت‌اند از:

|Branch|کاربرد|
|---|---|
|`main`|نسخه‌های پایدار و منتشرشده|
|`develop`|محل ادغام توسعه‌های آینده|
|`feature/*`|توسعه قابلیت‌های جدید|
|`release/*`|آماده‌سازی نسخه جدید|
|`hotfix/*`|اصلاح فوری نسخه منتشرشده|

این مدل برای برخی پروژه‌های دارای چرخه انتشار مشخص مفید است، اما برای همه پروژه‌ها ضروری نیست.

برای پروژه‌های کوچک، GitHub Flow یا Feature Branch Workflow معمولاً ساده‌تر است.

## **14. مقایسه Workflowها**

|ویژگی|Basic|Feature Branch|GitHub Flow|Gitflow|
|---|---|---|---|---|
|Branch جداگانه|خیر|بله|بله|بله|
|Pull Request|اختیاری|اختیاری|بخش اصلی فرایند|معمولاً وابسته به تیم|
|پیچیدگی|کم|متوسط|کم تا متوسط|زیاد|
|مناسب پروژه شخصی|بله|بله|بله|معمولاً غیرضروری|
|مناسب تیم|محدود|بله|بله|بله|

نکته: این Workflowها قوانین اجباری Git نیستند؛ الگوهایی برای سازمان‌دهی کار تیمی هستند.

## **15. اشتباهات رایج در Git Workflow**

### **اشتباه 1: Commit نکردن تغییرات**

اگر فقط فایل‌ها را تغییر دهیم و Commit نکنیم، تغییرات در تاریخچه ثبت نمی‌شوند.

راه‌حل:

```
git status
git add .
git commit -m "Update project"
```

### **اشتباه 2: تصور اینکه Push همان Commit است**

Push جایگزین Commit نیست.

ابتدا باید Commit ایجاد کنیم و سپس آن را Push کنیم.

### **اشتباه 3: Stage کردن تمام فایل‌ها بدون بررسی**

اجرای بی‌دقت دستور زیر ممکن است فایل‌هایی را وارد Commit کند که قصد ثبت آن‌ها را نداشته‌ایم:

```
git add .
```

راه‌حل:

```
git status
git diff
git add index.html
git diff --staged
```

### **اشتباه 4: فراموش کردن Push**

ممکن است Commitها فقط در کامپیوتر خودمان ثبت شده باشند.

راه‌حل:

```
git push
```

### **اشتباه 5: انجام همه تغییرات روی main**

در پروژه‌های تیمی بهتر است تغییرات مستقل را در Branchهای جداگانه انجام دهیم.

### **اشتباه 6: Commitهای بسیار بزرگ**

اگر تعداد زیادی تغییر نامرتبط را در یک Commit ثبت کنیم، بررسی و عیب‌یابی پروژه دشوارتر می‌شود.

راه‌حل: تغییرات مرتبط را در Commitهای کوچک و معنادار ثبت کنیم.

### **اشتباه 7: نادیده گرفتن وضعیت Repository**

قبل از Commit، Merge، Pull یا Push بهتر است وضعیت پروژه را بررسی کنیم:

```
git status
```

## **16. Best Practices در Git Workflow**

1. قبل از شروع کار، وضعیت Repository را بررسی کنید.
2. Commitهای کوچک و معنادار ایجاد کنید.
3. برای هر قابلیت یا اصلاحیه از Branch مناسب استفاده کنید.
4. قبل از Commit تغییرات را با `git diff` بررسی کنید.
5. فقط فایل‌های موردنیاز را Stage کنید.
6. پیام Commit را واضح و توصیفی بنویسید.
7. تغییرات را به‌صورت منظم Push کنید.
8. قبل از ادغام تغییرات، کد را بررسی و آزمایش کنید.
9. از Commit کردن فایل‌های حساس مانند رمز عبور و کلیدهای API خودداری کنید.
10. فایل‌های غیرضروری را با `.gitignore` از کنترل نسخه خارج کنید.
11. قبل از کار روی Branch مشترک، تغییرات Remote را بررسی کنید.
12. از بازنویسی تاریخچه Commitهای منتشرشده بدون هماهنگی با تیم خودداری کنید.

این توصیه‌ها با اصول مستندات رسمی Git درباره جدا کردن تغییرات، Commitهای منطقی و مدیریت Branchها هم‌راستا هستند.

gitworkflows Documentation+1

## **17. جدول مرجع دستورهای Git Workflow**

|دستور|کاربرد|
|---|---|
|`git status`|بررسی وضعیت Repository|
|`git diff`|مشاهده تغییرات Unstaged|
|`git diff --staged`|مشاهده تغییرات Staged|
|`git add <file>`|Stage کردن فایل مشخص|
|`git add .`|Stage کردن تغییرات مسیر فعلی و زیرمسیرها|
|`git add -A`|Stage کردن تمام تغییرات Working Tree|
|`git commit -m "message"`|ثبت Commit|
|`git commit -a -m "message"`|Stage و Commit تغییرات فایل‌های Tracked|
|`git commit --amend`|اصلاح آخرین Commit|
|`git restore <file>`|لغو تغییرات Unstaged|
|`git restore --staged <file>`|خارج کردن فایل از Staging Area|
|`git reset HEAD~1`|لغو آخرین Commit با حفظ تغییرات در Working Directory|
|`git log --oneline`|مشاهده تاریخچه Commitها|
|`git fetch`|دریافت اطلاعات Remote|
|`git pull`|دریافت و ادغام تغییرات Remote|
|`git push`|ارسال Commitها به Remote|
|`git remote -v`|مشاهده Remoteهای تنظیم‌شده|
|`git switch -c <branch>`|ایجاد و جابه‌جایی به Branch جدید|
|`git merge <branch>`|ادغام Branch مشخص در Branch فعلی|

## **18. واژه‌نامه Git Workflow**

|اصطلاح|معنی|
|---|---|
|Git Workflow|گردش کار Git|
|Working Directory|پوشه کاری پروژه|
|Staging Area|محیط آماده‌سازی تغییرات|
|Index|نام فنی Staging Area|
|Repository|مخزن Git|
|Local Repository|مخزن محلی|
|Remote Repository|مخزن راه دور|
|Commit|ثبت یک Snapshot در تاریخچه|
|Push|ارسال Commitها به Remote|
|Pull|دریافت و ادغام تغییرات Remote|
|Fetch|دریافت اطلاعات Remote بدون ادغام خودکار|
|Branch|شاخه توسعه|
|Feature Branch|شاخه توسعه یک قابلیت|
|Pull Request|درخواست بررسی و ادغام تغییرات|
|GitHub Flow|الگوی همکاری مبتنی بر GitHub|
|Gitflow|مدل شاخه‌بندی ساختاریافته|
|Untracked|فایل تحت کنترل نسخه قرار نگرفته|
|Modified|فایل تغییر کرده|
|Staged|تغییر آماده ثبت|
|Upstream|Branch راه دور مرتبط با Branch محلی|

## **19. تمرین‌ها**

تمرین‌ها را به ترتیب انجام بده. هدف این است که بتوانی بدون مراجعه مداوم به جزوه، یک Workflow کامل را اجرا کنی.

### **تمرین 1 - Basic Workflow**

یک Repository جدید بساز و مراحل زیر را انجام بده:

1. یک پوشه با نام `GitWorkflowPractice` ایجاد کن.
2. Git را در آن راه‌اندازی کن.
3. یک فایل `README.md` بساز.
4. وضعیت Repository را بررسی کن.
5. فایل را Stage کن.
6. یک Commit با پیام مناسب ایجاد کن.
7. تاریخچه Commitها را مشاهده کن.

### **تمرین 2 - بررسی Staging Area**

در یک Repository:

1. دو فایل `index.html` و `style.css` بساز.
2. هر دو را تغییر بده.
3. فقط `index.html` را Stage کن.
4. با `git status` وضعیت را بررسی کن.
5. با `git diff` تغییرات Unstaged را مشاهده کن.
6. با `git diff --staged` تغییرات Stage شده را مشاهده کن.
7. هر دو فایل را در Commitهای مناسب ثبت کن.

### **تمرین 3 - اصلاح اشتباه**

مراحل زیر را انجام بده:

1. یک فایل موجود را تغییر بده.
2. آن را Stage کن.
3. با `git restore --staged` آن را از Staging Area خارج کن.
4. فایل را دوباره Stage کن.
5. یک تغییر جدید در همان فایل ایجاد کن.
6. تفاوت تغییرات Staged و Unstaged را بررسی کن.

### **تمرین 4 - GitHub Workflow**

یک Repository در GitHub بساز و آن را به Repository محلی متصل کن.

سپس:

1. یک Branch با نام `feature/about-page` بساز.
2. فایل `about.html` را ایجاد کن.
3. تغییرات را Stage و Commit کن.
4. Branch را به GitHub Push کن.
5. یک Pull Request ایجاد کن.
6. تغییرات را پس از بررسی با `main` ادغام کن.

### **تمرین 5 - طراحی Workflow**

فرض کن یک تیم 3 نفره روی یک وب‌سایت کار می‌کند.

وظایف:

- توسعه صفحه ورود
- توسعه صفحه ثبت‌نام
- اصلاح Navigation Bar

یک Workflow طراحی کن که در آن هر توسعه‌دهنده بتواند مستقل کار کند و تغییرات در نهایت به `main` منتقل شوند.

برای هر قابلیت، نام Branch، پیام Commit و مراحل ادغام را مشخص کن.

## **20. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
mkdir GitWorkflowPractice
cd GitWorkflowPractice

git init

touch README.md

git status

git add README.md

git commit -m "Initial commit"

git log --oneline
```

### **پاسخ تمرین 2**

```
touch index.html style.css

git add index.html

git status

git diff

git diff --staged

git add style.css

git commit -m "Add initial website files"
```

### **پاسخ تمرین 3**

```
git restore --staged index.html

git add index.html

git restore --staged index.html

git add index.html

git diff

git diff --staged
```

در این تمرین هدف مشاهده تفاوت تغییرات Stage شده و Stage نشده است. برای ایجاد تغییر جدید بین مراحل، باید فایل را در ویرایشگر دوباره تغییر بدهی.

### **پاسخ تمرین 4**

```
git switch -c feature/about-page

git add about.html

git commit -m "Add about page"

git push -u origin feature/about-page
```

سپس در GitHub یک Pull Request از `feature/about-page` به `main` ایجاد می‌کنیم.

پس از بررسی و تأیید، Pull Request را Merge می‌کنیم.

### **پاسخ تمرین 5**

ساختار پیشنهادی:

```
main
 │
 ├── feature/login
 │
 ├── feature/register
 │
 └── bugfix/navbar
```

هر توسعه‌دهنده Branch مخصوص خودش را ایجاد می‌کند.

برای مثال:

```
git switch main
git pull

git switch -c feature/login
```

پس از توسعه:

```
git add .
git commit -m "Add login page"

git push -u origin feature/login
```

سپس Pull Request ایجاد می‌شود و بعد از بررسی، تغییرات Merge خواهند شد.

## **21. Mini Project - مدیریت Workflow یک وب‌سایت**

پروژه عملی

در این پروژه قرار است یک وب‌سایت ساده را با Git مدیریت کنی.

**هدف:** تمرین کامل Workflow شامل Branch، Stage، Commit، Push و Merge.

### **ساختار پروژه**

```
MyWebsite/
│
├── index.html
├── about.html
├── contact.html
│
├── css/
│   └── style.css
│
└── README.md
```

### **مرحله 1: ایجاد Repository**

```
mkdir MyWebsite
cd MyWebsite

git init
```

### **مرحله 2: ایجاد فایل‌ها**

فایل‌های پروژه را ایجاد کن و محتوای اولیه آن‌ها را بنویس.

### **مرحله 3: اولین Commit**

```
git add .

git commit -m "Initial website structure"
```

### **مرحله 4: توسعه صفحه About**

```
git switch -c feature/about-page
```

صفحه About را تکمیل کن.

```
git add about.html

git commit -m "Add about page"
```

### **مرحله 5: توسعه صفحه Contact**

به Branch اصلی برگرد و Branch جدید ایجاد کن:

```
git switch main

git switch -c feature/contact-page
```

صفحه Contact را تکمیل کن.

```
git add contact.html

git commit -m "Add contact page"
```

### **مرحله 6: ادغام قابلیت‌ها**

به `main` برگرد و Branchها را ادغام کن:

```
git switch main

git merge feature/about-page

git merge feature/contact-page
```

### **مرحله 7: بررسی تاریخچه**

```
git log --oneline --graph --all
```

### **مرحله 8: ارسال تغییرات**

اگر Remote تنظیم کرده‌ای:

```
git push
```

### **معیار تکمیل پروژه**

- Repository ایجاد شده باشد.
- اولین Commit ثبت شده باشد.
- دو Branch مستقل ساخته شده باشند.
- هر Branch حداقل یک Commit داشته باشد.
- هر دو Branch با `main` ادغام شده باشند.
- تاریخچه Commitها بررسی شده باشد.
- تغییرات به Remote ارسال شده باشند.

## **22. سوالات مرور و مصاحبه**

**سوال 1:** Git Workflow چیست؟

پاسخ: مجموعه‌ای از مراحل و دستورها برای مدیریت تغییرات، ثبت Commitها و به اشتراک‌گذاری آن‌ها در Git است.

**سوال 2:** سه ناحیه اصلی Git کدام‌اند؟

پاسخ:

- Working Directory
- Staging Area
- Repository

**سوال 3:** تفاوت `git add` و `git commit` چیست؟
پاسخ: `git add` تغییرات را برای Commit آماده می‌کند؛ `git commit` آن‌ها را در تاریخچه Repository ثبت می‌کند.

**سوال 4:** آیا اجرای `git commit` تغییرات را به GitHub ارسال می‌کند؟
پاسخ: خیر. برای ارسال تغییرات باید از `git push` استفاده کنیم.

**سوال 5:** تفاوت `git fetch` و `git pull` چیست؟
پاسخ: Fetch اطلاعات Remote را دریافت می‌کند، اما Pull علاوه بر دریافت اطلاعات، تغییرات را با Branch فعلی ادغام می‌کند یا طبق تنظیمات Pull، آن‌ها را Rebase می‌کند.

**سوال 6:** چرا باید قبل از Commit از `git status` استفاده کنیم؟
پاسخ: برای بررسی فایل‌های Staged، Unstaged و Untracked و جلوگیری از ثبت تغییرات ناخواسته.

**سوال 7:** آیا `git commit -a` فایل‌های جدید را ثبت می‌کند؟
پاسخ: خیر. این دستور فقط تغییرات فایل‌های Tracked را Stage و Commit می‌کند.

**سوال 8:** چرا از Feature Branch استفاده می‌کنیم؟
پاسخ: برای جدا کردن توسعه قابلیت‌ها و جلوگیری از تداخل مستقیم تغییرات با Branch اصلی.

**سوال 9:** Pull Request چیست؟
پاسخ: درخواستی برای بررسی و ادغام تغییرات یک Branch در Branch دیگر که در پلتفرم‌هایی مانند GitHub استفاده می‌شود.

**سوال 10:** تفاوت Commit و Push چیست؟
پاسخ: Commit تغییرات را در Repository محلی ثبت می‌کند؛ Push آن Commitها را به Remote Repository ارسال می‌کند.

## **23. جمع‌بندی**

در این فصل با مفهوم Git Workflow و نحوه استفاده از دستورهای Git در یک فرایند واقعی آشنا شدیم.

مهم‌ترین مسیر کاری Git:

```
Modify Files
     |
     v
 git status
     |
     v
  git diff
     |
     v
   git add
     |
     v
 git diff --staged
     |
     v
  git commit
     |
     v
   git push
```

نکته اصلی این فصل این است که Git صرفاً مجموعه‌ای از دستورها نیست؛ بلکه یک روش منظم برای مدیریت تغییرات پروژه است.

---