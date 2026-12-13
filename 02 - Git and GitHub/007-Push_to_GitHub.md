# **فصل 7 - ارسال تغییرات به Repository راه دور در Git (Git Push to Remote)**

## **1. مقدمه**

تا اینجا یاد گرفتیم چگونه با استفاده از `git pull` تغییرات جدید را از GitHub دریافت کنیم. در این فصل می‌خواهیم فرآیند معکوس را بررسی کنیم: ارسال تغییرات از کامپیوتر خودمان به GitHub.

فرض کن یک پروژه را روی کامپیوتر خودت Clone کرده‌ای و قصد داری تغییراتی در آن ایجاد کنی.

برای مثال:

- فایل جدیدی به پروژه اضافه می‌کنی.
    
- محتوای `README.md` را تغییر می‌دهی.
    
- یک قابلیت جدید به برنامه اضافه می‌کنی.
    
- یک مشکل را در کد اصلاح می‌کنی.
    
- فایل‌های آموزشی جدیدی به Repository اضافه می‌کنی.

پس از انجام تغییرات، آن‌ها ابتدا در Repository محلی تو قرار دارند. برای اینکه این تغییرات در GitHub نیز قابل مشاهده باشند، باید آن‌ها را به Repository راه دور ارسال کنی.

این عملیات با دستور `git push` انجام می‌شود.

**Git Push** به Git اجازه می‌دهد Commitهای محلی را به Repository راه دور ارسال کند تا سایر اعضای پروژه نیز بتوانند آن‌ها را دریافت کنند.

**چرخه ارسال تغییرات به GitHub**

**Local Repository**

ایجاد یا ویرایش فایل‌ها

**git add**

انتقال تغییرات به Staging Area

**git commit**

ثبت تغییرات در تاریخچه محلی

**git push**

ارسال Commitها به Remote

**GitHub Repository**

Updated

نکته بسیار مهم: دستور `git push` فایل‌های تغییرکرده و Commit‌نشده را مستقیماً ارسال نمی‌کند. ابتدا باید تغییرات را با `git add` وارد Staging Area و سپس با `git commit` ثبت کنی.

## **2. مفهوم Git Push**

دستور `git push` برای ارسال Commitها و به‌روزرسانی Referenceهای Repository راه دور استفاده می‌شود.

به زبان ساده:

- `git commit` تغییرات را در Repository محلی ثبت می‌کند.
    
- `git push` Commitهای ثبت‌شده را به Repository راه دور ارسال می‌کند.

برای درک بهتر، فرض کن وضعیت اولیه پروژه به این شکل است:

```
Local Repository          Remote Repository
      main                       main
       |                          |
       A                          A
```

اکنون یک تغییر در کامپیوتر خودت ایجاد می‌کنی و آن را Commit می‌کنی:

```
Local Repository          Remote Repository
      main                       main
       |                          |
       B                          |
       |                          |
       A                          A
```

در این وضعیت، Commit جدید `B` فقط در Repository محلی وجود دارد.

پس از اجرای `git push`:

```
Local Repository          Remote Repository
      main                       main
       |                          |
       B ------------------------ B
       |                          |
       A                          A
```

اکنون هر دو Repository شامل Commit جدید هستند.

## **3. پیش‌نیازهای Git Push**

قبل از استفاده از `git push` باید چند مورد را بررسی کنی.

|پیش‌نیاز|توضیح|
|---|---|
|Git Repository|پروژه باید یک Repository محلی Git باشد.|
|Remote|باید Repository راه دور تعریف شده باشد.|
|Authentication|باید امکان احراز هویت با GitHub را داشته باشی.|
|Permission|باید مجوز ارسال تغییرات به Repository مقصد را داشته باشی.|
|Commit|تغییرات باید با Commit ثبت شده باشند.|
|Branch|باید Branch مقصد را مشخص کرده باشی یا Upstream تنظیم شده باشد.|

برای مشاهده Remoteهای موجود:

```
git remote -v
```

نمونه خروجی:

```
origin  git@github.com:username/HTML-Doc.git (fetch)
origin  git@github.com:username/HTML-Doc.git (push)
```

در این مثال:

- `origin` نام Remote است.
    
- آدرس SSH مقصد ارسال و دریافت را مشخص می‌کند.
    
- `(fetch)` مربوط به دریافت تغییرات است.
    
- `(push)` مربوط به ارسال تغییرات است

اگر هنوز Remote تعریف نکرده‌ای، ابتدا باید آن را اضافه کنی:

```
git remote add origin git@github.com:username/HTML-Doc.git
```

این دستور فقط Remote را تنظیم می‌کند و هنوز هیچ Commitای ارسال نمی‌شود.

## **4. دستور Git Push**

ساده‌ترین روش ارسال تغییرات به GitHub استفاده از دستور `git push` است.

### **Syntax**

```
git push <remote-name> <branch-name>
```

برای مثال:

```
git push origin main
```

در این دستور:

|بخش|مفهوم|
|---|---|
|`git push`|ارسال Commitها به Remote|
|`origin`|نام Repository راه دور|
|`main`|نام Branch مقصد|

این دستور Branch محلی `main` را به Branch `main` در Remote با نام `origin` ارسال می‌کند.

git-push Documentation+1

### **مثال عملی**

فرض کن Repository محلی چنین وضعیتی دارد:

```
main
 |
 A
 |
 B
 |
 C
```

اما Repository راه دور هنوز فقط Commitهای قبلی را دارد:

```
origin/main
 |
 A
 |
 B
```

اکنون دستور زیر را اجرا می‌کنیم:

```
git push origin main
```

نتیجه:

```
Local Repository          Remote Repository

main                      origin/main
 |                            |
 C -------------------------- C
 |                            |
 B                            B
 |                            |
 A                            A
```

اکنون Commit جدید `C` در GitHub نیز وجود دارد.

## **5. اولین Push به GitHub**

فرض کن یک پروژه جدید روی کامپیوتر ساخته‌ای و می‌خواهی آن را برای اولین بار به GitHub ارسال کنی.

مراحل کار به این شکل هستند:

### **مرحله 1: ساخت Repository محلی**

```
mkdir HTML-Doc

cd HTML-Doc

git init
```

### **مرحله 2: ساخت فایل**

```
touch README.md
```

در ویندوز می‌توانی فایل را از طریق File Explorer یا دستور مناسب Terminal ایجاد کنی.

محتوای نمونه:

```
# HTML Documentation

A complete HTML learning repository.
```

### **مرحله 3: انتقال فایل به Staging Area**

```
git add README.md
```

### **مرحله 4: ثبت Commit**

```
git commit -m "Initial commit"
```

### **مرحله 5: اتصال به GitHub**

```
git remote add origin git@github.com:username/HTML-Doc.git
```

### **مرحله 6: بررسی Branch**

```
git branch
```

اگر نام Branch فعلی `master` است و قصد داری از `main` استفاده کنی:

```
git branch -M main
```

### **مرحله 7: ارسال تغییرات**

```
git push -u origin main
```

اکنون Repository محلی به GitHub متصل شده و اولین Commit ارسال شده است.

## **6. مفهوم گزینه -u یا --set-upstream**

یکی از گزینه‌های مهم دستور `git push`، گزینه `-u` است.

```
git push -u origin main
```

این گزینه مخفف `--set-upstream` است.

با استفاده از آن، Git ارتباط بین Branch محلی و Branch راه دور را تنظیم می‌کند.

برای مثال:

```
Local Branch       Upstream Branch

main      ------>  origin/main
```

پس از تنظیم این ارتباط، Git می‌تواند هنگام اجرای بعضی دستورات، Branch راه دور مرتبط را به‌صورت خودکار تشخیص دهد.

برای مثال، به‌جای:

```
git push origin main
```

می‌توانی از دستور کوتاه‌تر استفاده کنی:

```
git push
```

همچنین در شرایط معمول می‌توانی از دستور زیر برای دریافت تغییرات استفاده کنی:

```
git pull
```

این رفتار به تنظیمات Push و Upstream نیز وابسته است.

git-push Documentation+1

### **مشاهده Upstream**

```
git branch -vv
```

خروجی نمونه:

```
* main a123456 [origin/main] Initial commit
```

قسمت `[origin/main]` نشان می‌دهد Branch محلی `main` به Branch راه دور `origin/main` متصل است.

## **7. ارسال تغییرات با Git Push**

در کار روزمره، معمولاً نیازی نیست هر بار فرآیند اتصال Remote را تکرار کنی.

پس از اینکه Repository راه دور را تنظیم کردی، فرآیند معمول به این شکل است:

### **مرحله 1: بررسی وضعیت**

```
git status
```

### **مرحله 2: بررسی تغییرات**

```
git diff
```

### **مرحله 3: افزودن تغییرات**

برای افزودن تمام تغییرات:

```
git add .
```

### **مرحله 4: ثبت Commit**

```
git commit -m "Update HTML documentation"
```

### **مرحله 5: ارسال به GitHub**

```
git push
```

**Workflow روزمره**

1. **Check Status**
    
    ```
    git status
    ```
    
2. **Stage Changes**
    
    ```
    git add .
    ```
    
3. **Commit Changes**
    
    ```
    git commit -m "Update documentation"
    ```
    
4. **Push Changes**
    
    ```
    git push
    ```

در پایان می‌توانی وارد GitHub شوی و بررسی کنی که Commit جدید در Repository ثبت شده است یا خیر.

## **8. ارسال Branch جدید به GitHub**

فرض کن در Repository محلی یک Branch جدید ایجاد کرده‌ای:

```
git branch feature/html-examples
```

سپس وارد آن می‌شوی:

```
git switch feature/html-examples
```

چند تغییر ایجاد می‌کنی و آن‌ها را Commit می‌کنی:

```
git add .

git commit -m "Add HTML examples"
```

اکنون می‌خواهی این Branch را برای اولین بار به GitHub ارسال کنی.

دستور:

```
git push -u origin feature/html-examples
```

این دستور دو کار انجام می‌دهد:

1. Branch محلی را به Remote ارسال می‌کند.
    
2. Upstream Branch آن را تنظیم می‌کند.

پس از اجرای موفق، در GitHub نیز Branch جدید قابل مشاهده خواهد بود.

ساختار Branchها:

```
Local Repository
       |
       ├── main
       |
       └── feature/html-examples
                    |
                    | Push
                    v
Remote Repository
       |
       ├── main
       |
       └── feature/html-examples
```

برای ارسال‌های بعدی همین Branch، معمولاً کافی است دستور زیر را اجرا کنی:

```
git push
```

### **مشاهده Branchهای Remote**

```
git branch -r
```

نمونه خروجی:

```
origin/main
origin/feature/html-examples
```

برای مشاهده تمام Branchها:

```
git branch -a
```

## **9. تفاوت Git Push و Git Push -u**

این دو دستور عملکرد مشابهی در ارسال Commitها دارند، اما در تنظیم Upstream متفاوت‌اند.

|دستور|عملکرد|
|---|---|
|`git push origin main`|ارسال Branch به Remote|
|`git push -u origin main`|ارسال Branch و تنظیم Upstream|
|`git push`|ارسال بر اساس تنظیمات فعلی Branch|

### **مثال**

فرض کن Branch جدیدی با نام زیر ساخته‌ای:

```
feature/login
```

اگر دستور زیر را اجرا کنی:

```
git push origin feature/login
```

Branch به Remote ارسال می‌شود، اما لزوماً Upstream آن تنظیم نمی‌شود.

اگر از دستور زیر استفاده کنی:

```
git push -u origin feature/login
```

Git علاوه بر ارسال Branch، ارتباط Upstream را نیز تنظیم می‌کند.

**پیشنهاد:** برای اولین Push هر Branch جدید، از `-u` استفاده کن.

## **10. تفاوت Git Push و Git Pull**

این دو دستور عملکردهای معکوس یکدیگر دارند.

|ویژگی|Git Push|Git Pull|
|---|---|---|
|جهت انتقال|Local به Remote|Remote به Local|
|هدف|ارسال Commit|دریافت تغییرات|
|تغییر Repository محلی|معمولاً خیر|بله|
|تغییر Repository راه دور|بله|خیر|
|استفاده متداول|اشتراک‌گذاری تغییرات|دریافت تغییرات دیگران|

### **Git Push**

```
git push origin main
```

Commitهای محلی را به GitHub ارسال می‌کند.

### **Git Pull**

```
git pull origin main
```

تغییرات Remote را دریافت و با Branch فعلی ادغام می‌کند.

**مقایسه جهت انتقال اطلاعات**

Push

**Local**

**Remote**

ارسال تغییرات

Pull

**Remote**

**Local**

دریافت تغییرات

## **11. ارسال Commitها به Branch متفاوت**

گاهی ممکن است بخواهی یک Branch محلی را به Branch دیگری در Remote ارسال کنی.

برای این کار از ساختار زیر استفاده می‌شود:

```
git push <remote-name> <local-branch>:<remote-branch>
```

### **مثال**

فرض کن Branch محلی تو `feature/login` است، اما می‌خواهی آن را در Remote با نام `review/login` ایجاد کنی.

```
git push origin feature/login:review/login
```

در این دستور:

- `feature/login` Branch محلی است.
    
- `review/login` Branch مقصد در Remote است.

نتیجه:

```
Local Repository              Remote Repository

feature/login  ------------>  review/login
```

نکته: در این حالت نام Branch محلی و Remote متفاوت است.

این قابلیت زمانی مفید است که بخواهی تغییرات را در یک Branch با نام متفاوت در Repository راه دور منتشر کنی.

## **12. ارسال Tagها به GitHub**

تا اینجا درباره ارسال Branchها صحبت کردیم.

اما Git علاوه بر Branch از Tag نیز پشتیبانی می‌کند.

Tag معمولاً برای مشخص کردن نسخه‌های مهم پروژه استفاده می‌شود.

برای مثال:

```
v1.0.0
v1.1.0
v2.0.0
```

### **ساخت Tag**

```
git tag v1.0.0
```

اکنون Tag در Repository محلی ایجاد شده است.

برای مشاهده Tagها:

```
git tag
```

### **ارسال یک Tag مشخص**

```
git push origin v1.0.0
```

### **ارسال تمام Tagها**

```
git push origin --tags
```

این دستور تمام Tagهای محلی را به Remote ارسال می‌کند.

**مثال تاریخچه نسخه‌ها**

```
Commit A
   |
Commit B
   |
Commit C  ← v1.0.0
   |
Commit D
   |
Commit E  ← v1.1.0
```

Tagها می‌توانند نسخه‌های مهم پروژه را مشخص کنند و در GitHub نیز نمایش داده شوند.

نکته: `git push` معمولی لزوماً تمام Tagهای محلی را ارسال نمی‌کند. برای ارسال Tagها باید از دستورهای مربوط به Tag استفاده کنی.

git-push Documentation+1

## **13. مفهوم Force Push**

گاهی Git اجازه ارسال تغییرات را نمی‌دهد؛ زیرا تاریخچه Branch محلی و Remote با یکدیگر سازگار نیستند.

یکی از روش‌هایی که Git برای بازنویسی تاریخچه ارائه می‌دهد، Force Push است.

### **دستور Force Push**

```
git push --force origin main
```

یا شکل کوتاه‌تر:

```
git push -f origin main
```

این دستور محدودیت معمول Fast-forward را کنار می‌گذارد و می‌تواند اشاره‌گر Branch راه دور را به Commit دیگری منتقل کند.

هشدار مهم

استفاده نادرست از Force Push ممکن است باعث حذف یا غیرقابل‌دسترس شدن Commitهایی شود که دیگران به Repository ارسال کرده‌اند. به همین دلیل، نباید از آن به‌عنوان راه‌حل معمول خطاهای Push استفاده کنی.

git-push Documentation+1

### **مثال**

فرض کن تاریخچه Remote چنین باشد:

```
A
|
B
|
C
```

اما تاریخچه محلی پس از Rebase به شکل دیگری درآمده است:

```
A
|
D
|
E
```

در این وضعیت، Push معمولی ممکن است رد شود؛ زیرا تاریخچه محلی شامل Commitهای Remote نیست.

Force Push می‌تواند تاریخچه Remote را به مسیر محلی تغییر دهد:

```
A
|
D
|
E
```

در نتیجه Commitهای قبلی `B` و `C` ممکن است از تاریخچه قابل‌دسترسی Branch حذف شوند.

### **روش امن‌تر: Force with Lease**

به‌جای استفاده مستقیم از `--force`، معمولاً بهتر است از گزینه زیر استفاده کنی:

```
git push --force-with-lease origin main
```

این گزینه بررسی می‌کند که وضعیت Branch راه دور از زمانی که آخرین اطلاعات آن را دریافت کرده‌ای، به شکل غیرمنتظره تغییر نکرده باشد.

اگر Remote تغییر جدیدی داشته باشد که با وضعیت مورد انتظار تو مطابقت نداشته باشد، Git Push را رد می‌کند.

این گزینه ایمن‌تر از `--force` است، اما به معنای بی‌خطر بودن کامل بازنویسی تاریخچه نیست.

git-push Documentation+1

### **مقایسه**

|دستور|توضیح|
|---|---|
|`git push`|ارسال معمولی با بررسی‌های حفاظتی|
|`git push --force`|ارسال اجباری با کنار گذاشتن بررسی‌های معمول|
|`git push --force-with-lease`|ارسال اجباری همراه با بررسی وضعیت مورد انتظار Remote|

**قانون مهم:** برای اصلاح یک Push ناموفق، ابتدا دلیل رد شدن را پیدا کن. Force Push نباید اولین راه‌حل تو باشد.

## **14. خطای Non-Fast-Forward**

یکی از رایج‌ترین خطاهایی که هنگام اجرای `git push` با آن مواجه می‌شوی، خطای Non-Fast-Forward است.

### **نمونه پیام خطا**

```
! [rejected] main -> main (non-fast-forward)

error: failed to push some refs to
'git@github.com:username/HTML-Doc.git'
```

### **علت خطا**

این خطا معمولاً زمانی اتفاق می‌افتد که Repository راه دور Commitهایی دارد که در تاریخچه محلی تو وجود ندارند.

برای مثال:

```
          B (Local)
         /
A -------
         \
          C (Remote)
```

در این حالت:

- تو Commit `B` را به‌صورت محلی ایجاد کرده‌ای.
    
- شخص دیگری Commit `C` را در GitHub ارسال کرده است.
    
- تاریخچه Local و Remote از یکدیگر منشعب شده‌اند.
    

Git اجازه نمی‌دهد بدون بررسی و ادغام تغییرات، تاریخچه Remote را با Push معمولی بازنویسی کنی.

### **روش رفع خطا**

ابتدا تغییرات Remote را دریافت کن:

```
git fetch origin
```

سپس آن‌ها را با Branch فعلی ادغام کن:

```
git merge origin/main
```

اگر Merge موفق باشد، دوباره Push کن:

```
git push origin main
```

### **روش جایگزین با Rebase**

می‌توانی از این روش نیز استفاده کنی:

```
git pull --rebase origin main
```

سپس:

```
git push origin main
```

این روش Commitهای محلی را روی تاریخچه جدید Remote قرار می‌دهد.

نکته: اگر هنگام Rebase تعارض ایجاد شد، ابتدا آن را برطرف کن و سپس Rebase را ادامه بده.

## **15. حذف Branch از GitHub با Push**

دستور `git push` فقط برای ارسال Commit نیست؛ می‌توان از آن برای حذف Branch راه دور نیز استفاده کرد.

### **Syntax**

```
git push <remote-name> --delete <branch-name>
```

مثال:

```
git push origin --delete feature/login
```

این دستور Branch با نام `feature/login` را از Remote حذف می‌کند.

برای مثال:

```
Before:

origin
 |
 ├── main
 ├── develop
 └── feature/login
```

پس از اجرای دستور:

```
After:

origin
 |
 ├── main
 └── develop
```

نکته مهم: این دستور Branch محلی را حذف نمی‌کند.

برای حذف Branch محلی نیز می‌توانی از دستور زیر استفاده کنی:

```
git branch -d feature/login
```

البته Git در صورتی اجازه حذف عادی Branch را می‌دهد که تغییرات آن به‌درستی ادغام شده باشند.

## **16. ارسال تمام Branchها به GitHub**

گاهی ممکن است بخواهی تمام Branchهای محلی را به Remote ارسال کنی.

برای این کار:

```
git push --all origin
```

این دستور تمام Branchهای محلی را به Remote ارسال می‌کند.

مثال:

```
Local Repository

main
develop
feature/login
feature/dashboard
```

با اجرای:

```
git push --all origin
```

Git تلاش می‌کند تمام Branchهای محلی را به Remote ارسال کند.

نکته مهم: این دستور به معنی ارسال تمام فایل‌ها یا تمام Tagها نیست. برای Tagها از `git push --tags` استفاده می‌شود.

همچنین قبل از ارسال همه Branchها، وضعیت و محتوای آن‌ها را بررسی کن؛ ممکن است بعضی Branchها مناسب انتشار نباشند.

git-push Documentation+1

## **17. استفاده از Dry Run برای بررسی Push**

اگر می‌خواهی قبل از ارسال واقعی، نتیجه احتمالی Push را بررسی کنی، می‌توانی از `--dry-run` استفاده کنی.

### **Syntax**

```
git push --dry-run origin main
```

این دستور عملیات Push را به‌صورت آزمایشی بررسی می‌کند، اما تغییرات واقعی را در Remote ثبت نمی‌کند.

### **مثال**

```
git push --dry-run origin main
```

خروجی احتمالی:

```
To github.com:username/HTML-Doc.git
   a123456..b789012  main -> main
```

این روش برای بررسی مقصد و وضعیت احتمالی Push مفید است.

اما توجه داشته باش که Dry Run تضمین نمی‌کند Push واقعی در زمان بعدی حتماً موفق خواهد شد؛ ممکن است وضعیت Remote، مجوزها یا شرایط شبکه تغییر کند.

## **18. بررسی نتیجه Push در GitHub**

پس از اجرای موفق دستور Push، بهتر است نتیجه را بررسی کنی.

### **روش اول: بررسی GitHub**

1. وارد GitHub شو.
    
2. Repository موردنظر را باز کن.
    
3. Branch موردنظر را انتخاب کن.
    
4. فایل‌های تغییرکرده را بررسی کن.
    
5. وارد بخش Commits شو.
    
6. Commit جدید را مشاهده کن.

### **روش دوم: بررسی وضعیت محلی**

```
git status
```

اگر همه‌چیز به‌درستی ارسال شده باشد، معمولاً خروجی مشابه زیر مشاهده می‌کنی:

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### **روش سوم: مشاهده تاریخچه**

```
git log --oneline -5
```

با این دستور می‌توانی آخرین Commitهای محلی را بررسی کنی.

برای مشاهده ارتباط تاریخچه محلی و Remote:

```
git log --oneline --graph --all
```

## **19. خطاهای رایج هنگام Git Push**

### **خطای 1: Everything up-to-date**

نمونه خروجی:

```
Everything up-to-date
```

**علت:**

Commit جدیدی برای ارسال وجود ندارد یا Branch محلی و Remote از نظر Commitهای قابل ارسال هماهنگ هستند.

**راه‌حل:**

ابتدا بررسی کن که تغییرات را Commit کرده باشی:

```
git status
```

اگر تغییرات Commit نشده داری:

```
git add .

git commit -m "Update project files"

git push
```

### **خطای 2: Authentication Failed**

نمونه پیام:

```
fatal: Authentication failed
```

**علت‌های احتمالی:**

- احراز هویت با GitHub انجام نشده است.
    
- Credential اشتباه است.
    
- SSH Key به‌درستی تنظیم نشده است.
    
- دسترسی حساب به Repository کافی نیست.

اگر از SSH استفاده می‌کنی، اتصال را بررسی کن:

```
ssh -T git@github.com
```

اگر از HTTPS استفاده می‌کنی، باید از روش احراز هویت پشتیبانی‌شده GitHub استفاده کنی؛ Password معمولی حساب GitHub برای Git over HTTPS روش معتبر احراز هویت نیست.

### **خطای 3: Permission Denied**

نمونه پیام:

```
ERROR: Permission to username/project.git denied
```

**علت:**

حساب کاربری تو اجازه Push به Repository مقصد را ندارد.

**راه‌حل:**

- دسترسی Repository را بررسی کن.
    
- از صاحب Repository درخواست دسترسی کن.
    
- اگر پروژه متعلق به شخص دیگری است، از Fork و Pull Request استفاده کن.    

### **خطای 4: Non-Fast-Forward**

نمونه پیام:

```
! [rejected] main -> main (non-fast-forward)
```

**علت:**

Remote دارای Commitهایی است که هنوز در تاریخچه محلی تو وجود ندارند.

**راه‌حل پیشنهادی:**

```
git fetch origin

git merge origin/main

git push origin main
```

یا در صورت مناسب بودن Workflow:

```
git pull --rebase origin main

git push origin main
```

### **خطای 5: No Upstream Branch**

نمونه پیام:

```
fatal: The current branch feature/login has no upstream branch.
```

**علت:**

Branch محلی هنوز به Branch راه دور متصل نشده است.

**راه‌حل:**

```
git push -u origin feature/login
```

### **خطای 6: Repository Not Found**

نمونه پیام:

```
fatal: repository not found
```

**علت‌های احتمالی:**

- آدرس Remote اشتباه است.
    
- Repository وجود ندارد.
    
- دسترسی لازم را نداری.

بررسی Remote:

```
git remote -v
```

اصلاح آدرس:

```
git remote set-url origin git@github.com:username/HTML-Doc.git
```

### **خطای 7: Branch Protection**

ممکن است هنگام Push به Branch اصلی با پیامی مشابه زیر مواجه شوی:

```
remote: error: GH006: Protected branch update failed
```

**علت:**

Branch مقصد دارای قوانین محافظتی است و Push مستقیم مجاز نیست.

**راه‌حل:**

یک Branch جدید ایجاد کن:

```
git switch -c feature/update-docs
```

سپس:

```
git push -u origin feature/update-docs
```

در نهایت یک Pull Request برای ادغام تغییرات ایجاد کن.

## **20. Best Practices**

برای استفاده حرفه‌ای از `git push` موارد زیر را رعایت کن:

1. قبل از Push وضعیت Repository را با `git status` بررسی کن.
    
2. فقط تغییراتی را Commit کن که آماده ثبت هستند.
    
3. برای هر Commit یک پیام واضح و توصیفی بنویس.
    
4. قبل از ارسال تغییرات، مطمئن شو Remote صحیح انتخاب شده است.
    
5. برای اولین Push یک Branch جدید از `-u` استفاده کن.
    
6. قبل از Push به Branch اصلی، تغییرات Remote را بررسی کن.
    
7. در پروژه‌های تیمی، از Branchهای مستقل و Pull Request استفاده کن.
    
8. از `--force` بدون شناخت کامل وضعیت تاریخچه استفاده نکن.
    
9. برای Force Push در صورت نیاز از `--force-with-lease` استفاده کن.
    
10. Tagهای مهم نسخه‌بندی را به Remote ارسال کن.
    
11. اطلاعات محرمانه مانند Password و API Key را در Repository عمومی قرار نده.
    
12. پس از Push، نتیجه را در GitHub بررسی کن.

### **Workflow پیشنهادی برای کار روزمره**

برای کار روی یک پروژه مشترک می‌توانی از این ترتیب استفاده کنی:

```
git status

git pull --rebase origin main

git add .

git commit -m "Update project documentation"

git push
```

این Workflow ابتدا تغییرات Remote را دریافت می‌کند، سپس تغییرات محلی را ثبت و ارسال می‌کند.

البته اگر در پروژه از Merge به‌جای Rebase استفاده می‌شود، باید مطابق سیاست پروژه عمل کنی.

## **21. جدول مرجع دستورات Git Push**

|دستور|کاربرد|
|---|---|
|`git push`|ارسال تغییرات با استفاده از تنظیمات فعلی|
|`git push origin main`|ارسال Branch محلی main به origin/main|
|`git push -u origin main`|ارسال Branch و تنظیم Upstream|
|`git push origin feature/login`|ارسال Branch جدید|
|`git push --all origin`|ارسال تمام Branchهای محلی|
|`git push --tags`|ارسال تمام Tagهای محلی|
|`git push origin v1.0.0`|ارسال یک Tag مشخص|
|`git push --force origin main`|ارسال اجباری و بازنویسی Reference مقصد|
|`git push --force-with-lease origin main`|Force Push همراه با بررسی وضعیت Remote|
|`git push --dry-run origin main`|بررسی آزمایشی Push|
|`git push origin --delete feature/login`|حذف Branch راه دور|
|`git push origin main:review/main`|ارسال main محلی به Branch با نام دیگر در Remote|

## **22. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Push|ارسال Commitها به Repository راه دور|
|Remote|Repository راه دور|
|Local Repository|Repository محلی|
|Upstream|Branch مرجع یک Branch محلی|
|Tracking Branch|Branch متصل به یک Branch راه دور|
|Commit|ثبت مجموعه تغییرات|
|Branch|شاخه توسعه|
|Tag|نشان‌گذاری یک Commit مشخص|
|Force Push|ارسال اجباری همراه با بازنویسی Reference مقصد|
|Non-fast-forward|وضعیتی که Push معمولی نمی‌تواند Branch مقصد را به‌صورت ایمن جلو ببرد|
|Fast-forward|انتقال مستقیم اشاره‌گر Branch به Commit جدیدتر|
|Authentication|احراز هویت|
|Permission|سطح دسترسی|
|Remote-tracking Branch|نمایش محلی وضعیت آخرین دریافت‌شده از Branch راه دور|
|Dry Run|اجرای آزمایشی بدون ثبت تغییر واقعی|
|Ref|Reference یا اشاره‌گر به یک شیء در Git|
|RefSpec|مشخص‌کننده مبدأ و مقصد انتقال Referenceها|

## **23. تمرین‌های عملی**

### **تمرین 1: اولین Push**

یک Repository جدید به نام `Git-Push-Practice` ایجاد کن.

سپس:

1. آن را روی کامپیوتر خودت ایجاد کن.
    
2. فایل `README.md` بساز.
    
3. فایل را به Staging Area منتقل کن.
    
4. یک Commit ایجاد کن.
    
5. Remote را با نام `origin` تنظیم کن.
    
6. اولین Push را انجام بده.

هدف: یادگیری فرآیند کامل ارسال اولیه پروژه به GitHub.

### **تمرین 2: ارسال تغییرات جدید**

یک فایل جدید به Repository اضافه کن.

مراحل زیر را انجام بده:

```
git status

git add .

git commit -m "Add new file"

git push
```

سپس وارد GitHub شو و بررسی کن که فایل جدید در Repository قرار گرفته باشد.

### **تمرین 3: ارسال Branch جدید**

یک Branch با نام زیر بساز:

```
feature/add-examples
```

سپس:

1. وارد Branch جدید شو.
    
2. یک فایل HTML اضافه کن.
    
3. تغییرات را Commit کن.
    
4. Branch را به GitHub ارسال کن.
    
5. در GitHub وجود Branch را بررسی کن.

### **تمرین 4: ارسال Tag**

یک Tag با نام زیر ایجاد کن:

```
v1.0.0
```

سپس آن را به GitHub ارسال کن.

### **تمرین 5: بررسی Dry Run**

یک Commit جدید ایجاد کن.

سپس دستور زیر را اجرا کن:

```
git push --dry-run origin main
```

بررسی کن که آیا Git امکان Push را تشخیص می‌دهد یا خیر.

### **تمرین 6: شبیه‌سازی Non-fast-forward**

این تمرین را فقط روی یک Repository آزمایشی انجام بده.

1. یک Repository را روی کامپیوتر Clone کن.
    
2. یک Commit محلی ایجاد کن.
    
3. از طریق GitHub یک Commit جدید ثبت کن.
    
4. بدون دریافت تغییرات Remote، Push را امتحان کن.
    
5. خطای Non-fast-forward را مشاهده کن.
    
6. با `git fetch` و `git merge` مشکل را برطرف کن.
    
7. دوباره Push کن.

هدف: درک علت رد شدن Push و روش صحیح حل آن.

## **24. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
mkdir Git-Push-Practice

cd Git-Push-Practice

git init

touch README.md

git add README.md

git commit -m "Initial commit"

git branch -M main

git remote add origin git@github.com:USERNAME/Git-Push-Practice.git

git push -u origin main
```

به‌جای `USERNAME` نام کاربری GitHub خودت را قرار بده.

### **پاسخ تمرین 2**

```
git status

git add .

git commit -m "Add new file"

git push
```

### **پاسخ تمرین 3**

```
git switch -c feature/add-examples

git add .

git commit -m "Add HTML examples"

git push -u origin feature/add-examples
```

### **پاسخ تمرین 4**

```
git tag v1.0.0

git push origin v1.0.0
```

### **پاسخ تمرین 5**

```
git push --dry-run origin main
```

این دستور نتیجه احتمالی ارسال را بررسی می‌کند، اما تغییری در Remote ثبت نمی‌کند.

### **پاسخ تمرین 6**

```
git fetch origin

git merge origin/main

git push origin main
```

اگر Merge Conflict ایجاد شد، ابتدا باید آن را برطرف کنی و سپس Push را انجام بدهی.

## **25. Mini Project - انتشار نسخه جدید HTML-Doc در GitHub**

پروژه عملی

در این پروژه قرار است یک نسخه جدید از Repository آموزشی HTML-Doc را ایجاد و در GitHub منتشر کنی.

**نام پروژه:**

```
HTML-Doc
```

ساختار پروژه:

```
HTML-Doc/
│
├── README.md
│
├── HTML/
│   ├── Introduction.md
│   ├── Elements.md
│   └── Attributes.md
│
├── CSS/
│   ├── Introduction.md
│   └── Selectors.md
│
└── Examples/
    ├── index.html
    └── style.css
```

### **مرحله 1: بررسی Repository**

```
git status

git remote -v

git branch
```

### **مرحله 2: دریافت تغییرات جدید**

```
git pull origin main
```

### **مرحله 3: ایجاد Branch جدید**

```
git switch -c feature/add-html-examples
```

### **مرحله 4: اضافه کردن فایل جدید**

فایل زیر را ایجاد کن:

```
Examples/forms.html
```

محتوای نمونه:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Forms</title>
</head>
<body>

    <h1>HTML Forms</h1>

    <form>
        <label for="username">Username:</label>
        <input type="text" id="username" name="username">

        <button type="submit">Submit</button>
    </form>

</body>
</html>
```

### **مرحله 5: بررسی تغییرات**

```
git status

git diff
```

### **مرحله 6: ثبت Commit**

```
git add .

git commit -m "Add HTML forms example"
```

### **مرحله 7: ارسال Branch به GitHub**

```
git push -u origin feature/add-html-examples
```

### **مرحله 8: بررسی در GitHub**

وارد Repository شو و موارد زیر را بررسی کن:

- آیا Branch جدید ایجاد شده است؟
    
- آیا فایل `forms.html` در Branch جدید وجود دارد؟
    
- آیا Commit جدید نمایش داده می‌شود؟

### **مرحله 9: ایجاد Pull Request**

در GitHub یک Pull Request از Branch زیر:

```
feature/add-html-examples
```

به Branch زیر ایجاد کن:

```
main
```

پس از بررسی تغییرات، آن‌ها را Merge کن.

### **نتیجه مورد انتظار**

در پایان این پروژه باید بتوانی:

- یک فایل جدید به پروژه اضافه کنی.
    
- تغییرات را Commit کنی.
    
- Branch جدید بسازی.
    
- Branch را به GitHub ارسال کنی.
    
- Pull Request ایجاد کنی.
    
- تغییرات را وارد Branch اصلی کنی.

## **26. سوالات مرور و مصاحبه**

1. دستور `git push` چه کاربردی دارد؟
    
2. تفاوت `git commit` و `git push` چیست؟
    
3. چرا قبل از Push باید Commit ایجاد کنیم؟
    
4. مفهوم `origin` چیست؟
    
5. دستور `git push -u origin main` چه تفاوتی با `git push origin main` دارد؟
    
6. Upstream Branch چیست؟
    
7. چگونه یک Branch جدید را به GitHub ارسال می‌کنیم؟
    
8. چگونه Tagها را به GitHub ارسال می‌کنیم؟
    
9. خطای Non-fast-forward به چه معناست؟
    
10. چه تفاوتی بین `--force` و `--force-with-lease` وجود دارد؟
    
11. چگونه یک Branch را از GitHub حذف می‌کنیم؟
    
12. دستور `git push --all origin` چه کاربردی دارد؟
    
13. گزینه `--dry-run` چه کاری انجام می‌دهد؟
    
14. چرا ممکن است Push به Branch اصلی رد شود؟
    
15. در صورت نداشتن Permission برای Push به Repository دیگران چه کاری باید انجام دهیم؟

## **27. جمع‌بندی**

در این فصل با نحوه ارسال تغییرات از Repository محلی به GitHub آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر بسپاری:

- `git push` برای ارسال Commitهای محلی به Remote استفاده می‌شود.
    
- قبل از Push باید تغییرات را با `git add` و `git commit` ثبت کنی.
    
- برای اولین Push یک Branch جدید، استفاده از `-u` مناسب است.
    
- برای ارسال Branchهای جدید می‌توان از `git push -u origin branch-name` استفاده کرد.
    
- برای ارسال Tagها از `git push --tags` استفاده می‌شود.
    
- خطای Non-fast-forward معمولاً به دلیل وجود Commitهای دریافت‌نشده در Remote رخ می‌دهد.
    
- `--force` می‌تواند تاریخچه قابل‌دسترسی Remote را بازنویسی کند.
    
- `--force-with-lease` روش محتاطانه‌تری برای Force Push است.
    
- برای پروژه‌های تیمی بهتر است تغییرات را در Branch مستقل ارسال و از Pull Request استفاده کنی.

**مهم‌ترین دستور این فصل:**

```
git push origin main
```

این دستور Commitهای Branch محلی `main` را به Branch `main` در Remote با نام `origin` ارسال می‌کند.

---