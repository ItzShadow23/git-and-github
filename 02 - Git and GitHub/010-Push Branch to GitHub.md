# **فصل 10 - ارسال Branch به GitHub در Git (Git Push Branch to GitHub)**

## **1. مقدمه**

در فصل‌های قبلی یاد گرفتی چگونه Branchهای موجود در GitHub را دریافت کنی و در Repository محلی خودت به کار بگیری.
حالا می‌خواهیم مسیر برعکس را بررسی کنیم: **چگونه یک Branch محلی را به GitHub ارسال کنیم؟**

فرض کن در پروژه `HTML-Doc` یک Branch جدید با نام `feature/html-examples` ساخته‌ای و تغییراتی روی آن انجام داده‌ای. این Branch فعلاً فقط در سیستم محلی تو وجود دارد.
برای اینکه سایر توسعه‌دهندگان بتوانند آن را در GitHub مشاهده کنند، باید Branch را با دستور `git push` به Repository راه دور ارسال کنی.

در این فصل یاد می‌گیری:

- چگونه یک Branch محلی جدید بسازی.
    
- چگونه تغییرات آن را Commit کنی.
    
- چگونه Branch را به GitHub ارسال کنی.
    
- چگونه Upstream را تنظیم کنی.
    
- چگونه Branchهای محلی را به‌صورت گروهی ارسال کنی.
    
- چگونه Branch راه دور را حذف کنی.
    
- تفاوت Push معمولی و Force Push چیست.
    
- چگونه خطاهای رایج هنگام ارسال Branch را برطرف کنی.

## **2. مفهوم Push کردن Branch**

در Git، دستور `push` برای ارسال Commitهای محلی به Repository راه دور استفاده می‌شود.

فرض کن در GitHub ساختار زیر را داری:

```
HTML-Doc
│
└── main
```

اما در سیستم محلی یک Branch جدید ساخته‌ای:

```
HTML-Doc
│
├── main
│
└── feature/html-examples
```

در این وضعیت، Branch جدید فقط در سیستم محلی وجود دارد.

با اجرای دستور زیر:

```
git push origin feature/html-examples
```

Branch محلی به GitHub ارسال می‌شود.

ساختار Remote پس از Push:

```
GitHub Repository
│
├── main
│
└── feature/html-examples
```

اکنون Branch جدید در GitHub نیز قابل مشاهده است.

**نکته مهم:** Push کردن Branch به معنی ارسال تمام فایل‌های تغییرکرده نیست؛ Git Commitهای موردنیاز برای به‌روزرسانی Branch راه دور را ارسال می‌کند. بنابراین تغییرات ابتدا باید Commit شده باشند.

## **3. پیش‌نیازهای Push کردن Branch**

قبل از ارسال Branch به GitHub، موارد زیر را بررسی کن:

1. یک Repository محلی داشته باشی.
    
2. Repository به یک Remote مانند `origin` متصل باشد.
    
3. Branch محلی موردنظر وجود داشته باشد.
    
4. تغییرات موردنیاز Commit شده باشند.
    
5. به Repository راه دور دسترسی Push داشته باشی.
    
6. احراز هویت GitHub از طریق SSH یا HTTPS به‌درستی انجام شده باشد.

برای بررسی Remote:

```
git remote -v
```

خروجی احتمالی:

```
origin  git@github.com:username/HTML-Doc.git (fetch)
origin  git@github.com:username/HTML-Doc.git (push)
```

اگر Remote تنظیم نشده باشد، ابتدا باید آن را اضافه کنی:

```
git remote add origin git@github.com:username/HTML-Doc.git
```

## **4. ساخت Branch جدید در سیستم محلی**

ابتدا وارد Repository شو:

```
cd HTML-Doc
```

برای ساخت یک Branch جدید و انتقال به آن:

```
git switch -c feature/html-examples
```

این دستور دو عملیات انجام می‌دهد:

- یک Branch جدید با نام `feature/html-examples` می‌سازد.
    
- Branch جدید را فعال می‌کند.

روش قدیمی‌تر:

```
git checkout -b feature/html-examples
```

برای مشاهده Branchهای محلی:

```
git branch
```

خروجی:

```
* feature/html-examples
  main
```

علامت `*` نشان‌دهنده Branch فعال است.

## **5. ایجاد تغییرات در Branch**

اکنون می‌توانی فایل‌های پروژه را ویرایش یا فایل جدیدی ایجاد کنی.

برای مثال، یک فایل به نام زیر بساز:

```
examples.html.md
```

محتوای نمونه:

````
# HTML Examples

## Basic HTML

```html
<h1>Hello World</h1>
<p>This is an HTML example.</p>
````

````

پس از ذخیره فایل، وضعیت Repository را بررسی کن:

```bash
git status
````

خروجی احتمالی:

```
On branch feature/html-examples

Untracked files:
  examples.html.md
```

این خروجی نشان می‌دهد فایل جدید هنوز تحت کنترل Git قرار نگرفته و Commit نشده است.

## **6. Stage و Commit کردن تغییرات**

قبل از Push باید تغییرات را وارد Staging Area و سپس Commit کنی.

ابتدا:

```
git add examples.html.md
```

برای بررسی:

```
git status
```

سپس Commit:

```
git commit -m "Add HTML examples"
```

اکنون تغییرات در تاریخچه Branch محلی ثبت شده‌اند.

برای مشاهده آخرین Commit:

```
git log -1 --oneline
```

**نکته:** اگر فایل‌ها را فقط با `git add` وارد Staging Area کرده باشی، هنوز Commit نشده‌اند و با Push معمولی ارسال نخواهند شد.

## **7. ارسال Branch به GitHub**

اکنون می‌توانی Branch محلی را به GitHub ارسال کنی.

Syntax:

```
git push <remote-name> <branch-name>
```

مثال:

```
git push origin feature/html-examples
```

در این دستور:

|بخش|توضیح|
|---|---|
|`git push`|اجرای عملیات ارسال|
|`origin`|نام Repository راه دور|
|`feature/html-examples`|نام Branch محلی موردنظر|

پس از اجرای دستور، Git Commitهای موردنیاز را به Remote ارسال می‌کند و Branch متناظر را ایجاد یا به‌روزرسانی می‌کند.

اکنون می‌توانی در GitHub وارد Repository شوی و Branch جدید را مشاهده کنی.

## **8. تنظیم Upstream هنگام Push**

در اولین Push یک Branch جدید، بهتر است Upstream آن را نیز تنظیم کنی.

دستور:

```
git push --set-upstream origin feature/html-examples
```

شکل کوتاه‌تر:

```
git push -u origin feature/html-examples
```

پارامتر `-u` مخفف `--set-upstream` است.

این دستور علاوه بر ارسال Branch، ارتباط میان Branch محلی و Branch راه دور را تنظیم می‌کند.

ساختار ارتباط:

```
Local Branch
feature/html-examples
        │
        ▼
Upstream Branch
origin/feature/html-examples
```

پس از تنظیم Upstream، معمولاً برای Pushهای بعدی نیازی به نوشتن نام Remote و Branch نداری.

کافی است اجرا کنی:

```
git push
```

همچنین می‌توانی برای دریافت تغییرات Branch راه دور از دستور زیر استفاده کنی:

```
git pull
```

برای بررسی Upstream:

```
git branch -vv
```

خروجی احتمالی:

```
* feature/html-examples a1b2c3d [origin/feature/html-examples] Add HTML examples
  main                 d4e5f6a [origin/main] Initial commit
```

## **9. تفاوت Push معمولی و Push همراه با Upstream**

|دستور|کاربرد|
|---|---|
|`git push origin feature/html-examples`|ارسال Branch به Remote|
|`git push -u origin feature/html-examples`|ارسال Branch و تنظیم Upstream|
|`git push`|ارسال Branch فعال با استفاده از تنظیمات Upstream|

اگر Branch قبلاً Upstream داشته باشد، معمولاً دستور ساده `git push` کافی است.

اما برای اولین Push یک Branch جدید، استفاده از `-u` روش مناسب‌تری است.

## **10. بررسی Branch ارسال‌شده در GitHub**

پس از Push موفق، می‌توانی وضعیت Branch را در سیستم محلی بررسی کنی:

```
git status
```

خروجی احتمالی:

```
On branch feature/html-examples
Your branch is up to date with 'origin/feature/html-examples'.

nothing to commit, working tree clean
```

برای مشاهده Branchهای Remote:

```
git branch -r
```

خروجی:

```
origin/feature/html-examples
origin/main
```

برای مشاهده تمام Branchها:

```
git branch -a
```

خروجی:

```
* feature/html-examples
  main
  remotes/origin/feature/html-examples
  remotes/origin/main
```

همچنین می‌توانی تاریخچه Commitها را بررسی کنی:

```
git log --oneline --graph --decorate --all
```

این دستور برای مشاهده ارتباط میان Branchها و Commitهای آن‌ها کاربرد دارد.

## **11. ارسال تغییرات جدید به Branch قبلی**

فرض کن قبلاً Branch `feature/html-examples` را به GitHub ارسال کرده‌ای.

اکنون فایل دیگری به پروژه اضافه می‌کنی:

```
forms.html.md
```

ابتدا فایل را Stage کن:

```
git add forms.html.md
```

سپس Commit:

```
git commit -m "Add HTML forms examples"
```

در نهایت:

```
git push
```

چون Upstream قبلاً تنظیم شده است، Git می‌داند Commitهای جدید را به کدام Branch ارسال کند.

فرایند معمول توسعه:

```
Edit Files
    |
    v
git add
    |
    v
git commit
    |
    v
git push
    |
    v
GitHub
```

این چرخه را می‌توان برای هر تعداد Commit تکرار کرد.

## **12. ارسال Branch با نام متفاوت در Remote**

گاهی می‌خواهی نام Branch محلی و Branch راه دور متفاوت باشد.

برای مثال:

```
Local Branch: feature/html-examples
Remote Branch: html-examples
```

برای این کار از RefSpec استفاده می‌شود:

```
git push origin feature/html-examples:html-examples
```

ساختار کلی:

```
git push <remote> <local-branch>:<remote-branch>
```

در این مثال:

- `feature/html-examples` نام Branch محلی است.
    
- `html-examples` نام Branch در Remote است.

این روش زمانی مفید است که بخواهی نام محلی و نام Remote را مستقل از یکدیگر مدیریت کنی.

**نکته:** اگر نام Branch راه دور وجود نداشته باشد، Git در صورت مجاز بودن عملیات آن را ایجاد می‌کند.

## **13. ارسال تمام Branchهای محلی**

گاهی چند Branch محلی داری و می‌خواهی تمام آن‌ها را به یک Remote ارسال کنی.

برای این کار:

```
git push --all origin
```

این دستور تمام Branchهای محلی را به Remote با نام `origin` ارسال می‌کند.

فرض کن Branchهای محلی زیر را داری:

```
main
feature/navbar
feature/footer
feature/html-examples
```

با اجرای:

```
git push --all origin
```

تمام Branchهای محلی برای ارسال به Remote در نظر گرفته می‌شوند.

**نکته مهم:** این دستور فقط Branchها را Push می‌کند؛ Tagها با این دستور ارسال نمی‌شوند.

برای ارسال Tagها باید از دستور جداگانه استفاده کنی:

```
git push --tags
```

اگر می‌خواهی تمام Branchها و Tagها را ارسال کنی:

```
git push --all origin
git push --tags origin
```

این دو دستور را تنها زمانی اجرا کن که واقعاً قصد انتشار تمام Branchها و Tagهای محلی را داشته باشی.

## **14. حذف Branch از GitHub**

فرض کن Branch زیر را قبلاً به GitHub ارسال کرده‌ای:

```
feature/old-header
```

اکنون دیگر به آن نیاز نداری و می‌خواهی آن را از Remote حذف کنی.

دستور:

```
git push origin --delete feature/old-header
```

این دستور Branch راه دور را حذف می‌کند.

روش قدیمی‌تر:

```
git push origin :feature/old-header
```

روش اول خواناتر است و معمولاً انتخاب بهتری محسوب می‌شود.

### **تفاوت حذف Local و Remote Branch**

برای حذف Branch محلی:

```
git branch -d feature/old-header
```

برای حذف Branch راه دور:

```
git push origin --delete feature/old-header
```

این دو دستور کار متفاوتی انجام می‌دهند.

|دستور|محل حذف|
|---|---|
|`git branch -d branch-name`|سیستم محلی|
|`git push origin --delete branch-name`|Repository راه دور|

اگر Branch محلی و Remote هر دو وجود داشته باشند، حذف یکی لزوماً دیگری را حذف نمی‌کند.

## **15. Force Push چیست؟**

در حالت عادی Git اجازه نمی‌دهد با Push کردن، تاریخچه Remote به شکلی ناسازگار و بدون هماهنگی بازنویسی شود.

اما گاهی ممکن است بخواهی تاریخچه یک Branch در GitHub را با تاریخچه محلی جایگزین کنی.

برای این کار از Force Push استفاده می‌شود:

```
git push --force origin feature/html-examples
```

این دستور می‌تواند تاریخچه Branch راه دور را بازنویسی کند.

هشدار

Force Push ممکن است Commitهایی را که دیگران به Branch راه دور ارسال کرده‌اند، از تاریخچه قابل‌دسترسی آن Branch خارج کند.

بنابراین استفاده از آن در Branchهای مشترک و مهم خطرناک است.

### **چه زمانی Force Push اتفاق می‌افتد؟**

برای مثال، فرض کن تاریخچه Remote به این شکل است:

```
A --- B --- C
```

اما تاریخچه محلی را با Rebase یا Reset تغییر داده‌ای:

```
A --- B --- D
```

اکنون تاریخچه محلی و Remote متفاوت هستند.

Push معمولی ممکن است رد شود؛ زیرا Git نمی‌تواند این تغییر را به‌صورت Fast-forward اعمال کند.

در چنین شرایطی ممکن است Force Push لازم باشد؛ اما باید ابتدا مطمئن شوی تغییرات دیگران از بین نمی‌روند.

## **16. Force Push با Lease**

روش امن‌تر نسبت به Force Push معمولی:

```
git push --force-with-lease origin feature/html-examples
```

این دستور قبل از بازنویسی Branch راه دور بررسی می‌کند که وضعیت Remote با انتظاری که Git از آن دارد سازگار باشد.

اگر Remote از زمانی که آخرین وضعیت آن را دریافت کرده‌ای تغییر کرده باشد، Git معمولاً Push را رد می‌کند.

### **تفاوت دو دستور**

|دستور|رفتار|
|---|---|
|`git push --force`|بازنویسی تاریخچه Remote بدون بررسی محافظتی Lease|
|`git push --force-with-lease`|بازنویسی با بررسی وضعیت مورد انتظار Remote|

`--force-with-lease` محافظت بیشتری فراهم می‌کند، اما کاملاً بی‌خطر نیست.

بهتر است پیش از استفاده از آن ابتدا اطلاعات Remote را به‌روزرسانی کنی:

```
git fetch origin
```

سپس تاریخچه را بررسی کنی:

```
git log --oneline --graph --all
```

## **17. بررسی تفاوت Commitهای Local و Remote قبل از Push**

قبل از ارسال تغییرات، بهتر است بدانی چه Commitهایی فقط در سیستم محلی وجود دارند.

فرض کن Branch فعال تو `feature/html-examples` است.

ابتدا اطلاعات Remote را دریافت کن:

```
git fetch origin
```

برای مشاهده Commitهایی که در Local هستند اما در Remote نیستند:

```
git log origin/feature/html-examples..feature/html-examples --oneline
```

برای مشاهده Commitهایی که در Remote هستند اما در Local نیستند:

```
git log feature/html-examples..origin/feature/html-examples --oneline
```

برای مشاهده تعداد Commitهای جلوتر و عقب‌تر:

```
git rev-list --left-right --count feature/html-examples...origin/feature/html-examples
```

خروجی احتمالی:

```
2       1
```

یعنی:

- 2 Commit فقط در Branch محلی وجود دارد.
    
- 1 Commit فقط در Branch راه دور وجود دارد.

در چنین شرایطی Push معمولی ممکن است رد شود؛ زیرا Remote تغییراتی دارد که Local هنوز دریافت نکرده است.

ابتدا باید وضعیت Branchها را بررسی و تغییرات را هماهنگ کنی.

## **18. خطای Non-fast-forward**

یکی از رایج‌ترین خطاها هنگام Push:

```
! [rejected] feature/html-examples -> feature/html-examples (non-fast-forward)
```

این خطا معمولاً زمانی اتفاق می‌افتد که Branch راه دور Commitهایی دارد که در Branch محلی وجود ندارند.

برای مثال:

```
Local:
A --- B --- D

Remote:
A --- B --- C
```

در این وضعیت، Git نمی‌تواند بدون هماهنگ‌سازی تاریخچه، Branch محلی را به Remote ارسال کند.

### **روش اول: Pull با Rebase**

ابتدا:

```
git pull --rebase origin feature/html-examples
```

سپس:

```
git push
```

Rebase باعث می‌شود Commitهای محلی روی آخرین Commitهای دریافت‌شده از Remote قرار بگیرند.

### **روش دوم: Fetch و Merge**

ابتدا:

```
git fetch origin
```

سپس:

```
git merge origin/feature/html-examples
```

پس از حل احتمالی تعارض‌ها:

```
git push
```

### **کدام روش بهتر است؟**

- اگر می‌خواهی تاریخچه خطی‌تری داشته باشی، Rebase گزینه مناسبی است.
    
- اگر می‌خواهی تاریخچه ادغام به‌صورت Merge Commit ثبت شود، Merge مناسب است.
    
- در Branchهای مشترک، پیش از بازنویسی تاریخچه با Rebase، هماهنگی با اعضای تیم اهمیت دارد.

## **19. خطاهای رایج هنگام Push کردن Branch**

|خطا یا وضعیت|دلیل احتمالی|راهکار|
|---|---|---|
|`src refspec ... does not match any`|Branch وجود ندارد یا هنوز Commit ندارد|بررسی `git branch` و Commit|
|`non-fast-forward`|Remote Commitهای جدیدتری دارد|Fetch و سپس Rebase یا Merge|
|`Authentication failed`|مشکل احراز هویت|بررسی SSH یا HTTPS|
|`Permission denied`|دسترسی Push نداری|بررسی مجوز Repository|
|`Repository not found`|URL اشتباه است یا دسترسی نداری|بررسی `git remote -v`|
|`Everything up-to-date`|Commit جدیدی برای ارسال وجود ندارد|بررسی Commit و Branch فعال|
|`No upstream branch`|Upstream تنظیم نشده است|استفاده از `git push -u`|
|`Protected branch`|قوانین محافظت Branch مانع Push مستقیم هستند|استفاده از Branch جدا و Pull Request|

### **خطای No upstream branch**

خروجی احتمالی:

```
fatal: The current branch feature/html-examples has no upstream branch.
```

راهکار:

```
git push -u origin feature/html-examples
```

### **خطای src refspec does not match any**

ابتدا Branchهای محلی را بررسی کن:

```
git branch
```

اگر Branch موردنظر وجود ندارد:

```
git switch -c feature/html-examples
```

اگر هنوز Commitی ثبت نکرده‌ای، ابتدا تغییرات را Commit کن:

```
git add .
git commit -m "Initial HTML examples"
```

سپس Push را اجرا کن:

```
git push -u origin feature/html-examples
```

### **خطای Protected Branch**

ممکن است Repository طوری تنظیم شده باشد که ارسال مستقیم به بعضی Branchها مجاز نباشد.

در این شرایط:

1. یک Branch جدید بساز.
    
2. تغییرات را روی آن Commit کن.
    
3. Branch را به GitHub Push کن.
    
4. یک Pull Request ایجاد کن.
    
5. پس از بررسی و تأیید، تغییرات را Merge کن.

## **20. استفاده از Dry Run**

گاهی می‌خواهی پیش از Push واقعی، بررسی کنی Git چه عملیاتی انجام خواهد داد.

برای این کار:

```
git push --dry-run origin feature/html-examples
```

این دستور عملیات Push را به‌صورت آزمایشی بررسی می‌کند، اما تغییرات را واقعاً به Remote ارسال نمی‌کند.

مثال:

```
git push --dry-run -u origin feature/html-examples
```

این روش برای بررسی اولیه مقصد Push مفید است.

**نکته:** Dry Run تضمین نمی‌کند که Push واقعی حتماً موفق خواهد شد؛ ممکن است وضعیت Remote، مجوزها یا شرایط شبکه تغییر کند.

## **21. ارسال Branchهای محلی به چند Remote**

گاهی یک Repository محلی به چند Remote متصل است.

برای مثال:

```
origin
upstream
backup
```

برای مشاهده Remoteها:

```
git remote -v
```

برای ارسال Branch به `origin`:

```
git push -u origin feature/html-examples
```

برای ارسال همان Branch به `backup`:

```
git push -u backup feature/html-examples
```

این روش زمانی کاربرد دارد که بخواهی پروژه را در چند Repository راه دور نگهداری کنی.

**نکته:** ارسال به چند Remote به‌صورت خودکار و هم‌زمان اتفاق نمی‌افتد؛ مگر اینکه تنظیمات جداگانه‌ای برای آن تعریف کرده باشی.

## **22. Best Practices**

برای مدیریت حرفه‌ای Branchها هنگام Push این نکات را رعایت کن:

1. قبل از Push، Branch فعال را با `git branch` بررسی کن.
    
2. قبل از Push، وضعیت تغییرات را با `git status` بررسی کن.
    
3. تغییرات مرتبط را در Commitهای مستقل و معنادار ثبت کن.
    
4. برای اولین Push از `git push -u` استفاده کن.
    
5. برای Pushهای بعدی، در صورت تنظیم بودن Upstream از `git push` استفاده کن.
    
6. قبل از Push به Branchهای مشترک، اطلاعات Remote را با `git fetch` به‌روزرسانی کن.
    
7. از Force Push روی Branch اصلی و Branchهای مشترک خودداری کن.
    
8. در صورت نیاز به Force Push، ابتدا `--force-with-lease` را بررسی کن.
    
9. برای تغییرات جدید از Branchهای مستقل استفاده کن.
    
10. برای ادغام تغییرات در `main` از Pull Request استفاده کن.
    
11. از `git push --all` فقط زمانی استفاده کن که قصد ارسال تمام Branchهای محلی را داری.
    
12. قبل از حذف Branch راه دور، مطمئن شو که دیگر به آن نیاز نداری.
    
13. از Commit Messageهای واضح و قابل‌فهم استفاده کن.
    
14. فایل‌های حساس مانند رمز عبور، Token و کلید خصوصی را به Repository ارسال نکن.

## **23. جدول مرجع دستورات**

|دستور|کاربرد|
|---|---|
|`git switch -c branch-name`|ساخت و فعال‌سازی Branch جدید|
|`git checkout -b branch-name`|روش قدیمی‌تر ساخت Branch|
|`git add .`|افزودن تغییرات به Staging|
|`git commit -m "message"`|ثبت Commit|
|`git push origin branch-name`|ارسال Branch به Remote|
|`git push -u origin branch-name`|ارسال Branch و تنظیم Upstream|
|`git push`|ارسال Branch فعال با Upstream|
|`git push --all origin`|ارسال تمام Branchهای محلی|
|`git push --tags origin`|ارسال تمام Tagها|
|`git push origin --delete branch-name`|حذف Branch از Remote|
|`git push --force origin branch-name`|Force Push|
|`git push --force-with-lease origin branch-name`|Force Push با بررسی Lease|
|`git push --dry-run origin branch-name`|بررسی آزمایشی Push|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git pull --rebase`|دریافت و Rebase کردن تغییرات|
|`git branch -vv`|مشاهده Upstream|
|`git remote -v`|مشاهده Remoteها|

## **24. واژه‌نامه**

|اصطلاح|توضیح|
|---|---|
|Push|ارسال Commitها به Repository راه دور|
|Local Branch|شاخه محلی|
|Remote Branch|شاخه موجود در Repository راه دور|
|Upstream|Branch راه دوری که Branch محلی دنبال می‌کند|
|Tracking|ارتباط میان Branch محلی و Remote|
|Commit|ثبت یک مجموعه تغییر در تاریخچه Git|
|Staging Area|محیط آماده‌سازی تغییرات برای Commit|
|RefSpec|ساختار تعیین مبدأ و مقصد ارسال در Git|
|Fast-forward|به‌روزرسانی Branch بدون ایجاد انشعاب در تاریخچه|
|Non-fast-forward|وضعیتی که به‌روزرسانی عادی Branch ممکن نیست|
|Force Push|ارسال اجباری با امکان بازنویسی تاریخچه Remote|
|Lease|بررسی وضعیت مورد انتظار Remote پیش از Force Push|
|Remote|Repository راه دور|
|Pull Request|درخواست بررسی و ادغام تغییرات در GitHub|

## **25. تمرین‌ها**

### **تمرین 1: ساخت Branch و ارسال آن**

در Repository محلی خود یک Branch با نام زیر بساز:

```
feature/navbar
```

سپس یک فایل جدید ایجاد کن، آن را Commit کن و به GitHub ارسال کن.

### **تمرین 2: تنظیم Upstream**

Branch زیر را به GitHub ارسال کن:

```
feature/footer
```

دستور باید به‌گونه‌ای باشد که Upstream نیز تنظیم شود.

### **تمرین 3: Push بعدی**

فرض کن Branch `feature/navbar` قبلاً به GitHub ارسال شده و Upstream دارد.

اکنون فایل جدیدی ایجاد کرده‌ای و آن را Commit کرده‌ای.

برای ارسال تغییرات چه دستوری اجرا می‌کنی؟

### **تمرین 4: ارسال با نام متفاوت**

فرض کن نام Branch محلی تو این است:

```
feature/html-layout
```

اما می‌خواهی نام آن در GitHub این باشد:

```
html-layout
```

دستور Push مناسب را بنویس.

### **تمرین 5: حذف Branch راه دور**

Branch زیر را از GitHub حذف کن:

```
feature/old-footer
```

### **تمرین 6: ارسال تمام Branchها**

فرض کن Branchهای محلی زیر را داری:

```
main
feature/navbar
feature/footer
feature/sidebar
```

دستوری بنویس که تمام آن‌ها را به `origin` ارسال کند.

### **تمرین 7: بررسی وضعیت قبل از Push**

می‌خواهی قبل از Push بررسی کنی چه Commitهایی در Local وجود دارند، اما هنوز به Remote ارسال نشده‌اند.

دستور مناسب را بنویس.

### **تمرین 8: تحلیل خطا**

فرض کن هنگام اجرای دستور زیر:

```
git push origin feature/navbar
```

با خطای زیر مواجه شده‌ای:

```
! [rejected] feature/navbar -> feature/navbar (non-fast-forward)
```

به سؤالات پاسخ بده:

1. علت احتمالی خطا چیست؟
    
2. چگونه اطلاعات Remote را دریافت می‌کنی؟
    
3. چگونه تغییرات Remote را با تغییرات محلی هماهنگ می‌کنی؟
    
4. پس از هماهنگ‌سازی، چه دستوری اجرا می‌کنی؟

## **26. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git switch -c feature/navbar
git add .
git commit -m "Add navbar"
git push -u origin feature/navbar
```

### **پاسخ تمرین 2**

```
git push -u origin feature/footer
```

### **پاسخ تمرین 3**

```
git push
```

### **پاسخ تمرین 4**

```
git push -u origin feature/html-layout:html-layout
```

### **پاسخ تمرین 5**

```
git push origin --delete feature/old-footer
```

### **پاسخ تمرین 6**

```
git push --all origin
```

### **پاسخ تمرین 7**

ابتدا:

```
git fetch origin
```

سپس:

```
git log origin/feature/navbar..feature/navbar --oneline
```

### **پاسخ تمرین 8**

1. احتمالاً Remote دارای Commitهایی است که در Local وجود ندارند.
    
2. دریافت اطلاعات:
    

```
git fetch origin
```

3. هماهنگ‌سازی با Rebase:

```
git pull --rebase origin feature/navbar
```

4. ارسال مجدد:

```
git push
```

اگر هنگام Rebase تعارض ایجاد شد، ابتدا باید آن را برطرف کنی و سپس Rebase را ادامه بدهی.

## **27. Mini Project - انتشار Branch جدید در HTML-Doc**

در این پروژه یک Branch جدید برای توسعه مثال‌های HTML ایجاد می‌کنیم و آن را در GitHub منتشر می‌کنیم.

پروژه عملی

### **مرحله 1: ورود به Repository**

```
cd HTML-Doc
```

### **مرحله 2: بررسی وضعیت پروژه**

```
git status
git branch
git remote -v
```

مطمئن شو تغییرات ناخواسته‌ای در Repository وجود ندارد و Remote به‌درستی تنظیم شده است.

### **مرحله 3: ساخت Branch**

```
git switch -c feature/html-examples
```

### **مرحله 4: ساخت فایل جدید**

فایل زیر را ایجاد کن:

```
examples.html.md
```

محتوا:

````
# HTML Examples

## Basic HTML

```html
<h1>Hello World</h1>
<p>This is an HTML example.</p>
````

## **HTML Lists**

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

````

### مرحله 5: بررسی تغییرات

```bash
git status
````

### **مرحله 6: Stage کردن فایل**

```
git add examples.html.md
```

### **مرحله 7: Commit**

```
git commit -m "Add HTML examples"
```

### **مرحله 8: بررسی Commit**

```
git log -1 --oneline
```

### **مرحله 9: ارسال Branch به GitHub**

```
git push -u origin feature/html-examples
```

### **مرحله 10: بررسی نتیجه**

```
git branch -vv
```

سپس وارد GitHub شو و Branch جدید را بررسی کن.

### **مرحله 11: ایجاد تغییر دوم**

فایل دیگری با نام زیر ایجاد کن:

```
html-forms.md
```

سپس:

```
git add html-forms.md
git commit -m "Add HTML forms examples"
```

### **مرحله 12: ارسال تغییر دوم**

```
git push
```

### **مرحله 13: ایجاد Pull Request**

در GitHub:

1. وارد Repository شو.
    
2. Branch `feature/html-examples` را انتخاب کن.
    
3. گزینه Compare & Pull Request را انتخاب کن.
    
4. Branch مقصد را `main` قرار بده.
    
5. توضیح تغییرات را بنویس.
    
6. Pull Request را ایجاد کن.

اکنون می‌توانی تغییرات Branch جدید را بررسی و در صورت تأیید با `main` ادغام کنی.

## **28. سؤالات مرور و مصاحبه**

**1. دستور** `git push origin feature/navbar` **چه کاری انجام می‌دهد؟**

Branch محلی `feature/navbar` را به Branch متناظر در Remote با نام `origin` ارسال می‌کند.

**2. تفاوت** `git push` **و** `git push -u` **چیست؟**

دستور دوم علاوه بر Push، Upstream را تنظیم می‌کند.

**3. چرا قبل از Push باید Commit انجام دهیم؟**

زیرا Push برای انتقال Commitها است و تغییرات Commit نشده به‌صورت عادی ارسال نمی‌شوند.

**4. تفاوت حذف Local Branch و Remote Branch چیست؟**

برای حذف Local Branch از `git branch -d` و برای حذف Remote Branch از `git push origin --delete` استفاده می‌کنیم.

**5. Force Push چه خطری دارد؟**

ممکن است Commitهای دیگران را از تاریخچه قابل‌دسترسی Branch راه دور خارج کند.

**6. چرا** `--force-with-lease` **بهتر از** `--force` **است؟**

زیرا وضعیت مورد انتظار Remote را بررسی می‌کند و در صورت تشخیص تغییر غیرمنتظره، می‌تواند Push را رد کند.

**7. دستور** `git push --all origin` **چه می‌کند؟**

تمام Branchهای محلی را برای ارسال به Remote مشخص‌شده در نظر می‌گیرد.

**8. تفاوت** `git push --tags` **و** `git push --all` **چیست؟**

اولی Tagها و دومی Branchهای محلی را ارسال می‌کند.

**9. RefSpec چیست؟**

ساختاری است که مشخص می‌کند کدام مرجع محلی به کدام مرجع Remote ارسال شود.

**10. چه زمانی خطای Non-fast-forward رخ می‌دهد؟**

معمولاً زمانی که Branch راه دور Commitهایی دارد که در Branch محلی وجود ندارند و Push عادی نمی‌تواند تاریخچه را به‌روزرسانی کند.

## **29. جمع‌بندی**

در این فصل یاد گرفتی چگونه Branchهای محلی را به GitHub ارسال کنی و آن‌ها را در Repository راه دور در دسترس قرار بدهی.

مهم‌ترین دستورات این فصل:

```
git switch -c feature/navbar

git add .
git commit -m "Add navbar"

git push -u origin feature/navbar

git push

git push --all origin

git push origin --delete feature/navbar
```

نکات کلیدی:

- برای اولین Push یک Branch از `git push -u` استفاده کن.
    
- برای Pushهای بعدی، در صورت تنظیم بودن Upstream از `git push` استفاده کن.
    
- برای ارسال تمام Branchهای محلی از `git push --all` استفاده کن.
    
- برای حذف Branch راه دور از `git push origin --delete` استفاده کن.
    
- از Force Push با احتیاط استفاده کن.
    
- برای هماهنگ‌سازی تاریخچه قبل از Push، از Fetch و سپس Merge یا Rebase استفاده کن.
    
- برای ادغام تغییرات در Branch اصلی، از Pull Request بهره ببر.
    

---