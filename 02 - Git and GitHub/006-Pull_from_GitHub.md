# **فصل 6 - دریافت تغییرات از Repository راه دور در Git (Git Pull from Remote)**

## **1. مقدمه**

یکی از مهم‌ترین قابلیت‌های Git، امکان دریافت تغییراتی است که دیگران در یک Repository راه دور (Remote Repository) ایجاد کرده‌اند.
فرض کن یک پروژه را با استفاده از `git clone` روی کامپیوتر خودت دریافت کرده‌ای. پس از مدتی، شخص دیگری وارد GitHub می‌شود و فایل `README.md` را تغییر می‌دهد و تغییرات را با یک Commit جدید ثبت می‌کند.

در این شرایط، نسخه موجود روی کامپیوتر تو همچنان نسخه قبلی است و از تغییرات جدید خبر ندارد.
برای همگام‌سازی Repository محلی با Repository راه دور، از دستور `git pull` استفاده می‌کنیم.
در این فصل سه دستور مهم را به‌صورت عمیق بررسی می‌کنیم:

- `git fetch`
    
- `git merge`
    
- `git pull`

این سه دستور ارتباط مستقیمی با یکدیگر دارند و درک تفاوت آن‌ها برای کار تیمی با Git ضروری است.

## **2. مفهوم Pull from Remote**

`Pull from Remote` یعنی دریافت تغییرات جدید از یک Repository راه دور و وارد کردن آن‌ها به Branch فعلی در Repository محلی.

برای مثال، فرض کن ساختار پروژه به این شکل است:

```
GitHub Repository
       |
       | New Commit
       |
       v
Remote Repository
       |
       | Fetch + Merge
       |
       v
Local Repository
```

اگر شخص دیگری فایل‌های پروژه را در GitHub تغییر دهد، می‌توانی تغییرات جدید را دریافت کنی و Repository محلی خودت را به‌روز نگه داری.

### **یک مثال ساده**

فرض کن فایل `README.md` در Repository محلی تو چنین محتوایی دارد:

```
# HTML Documentation

Welcome to HTML course.
```

شخص دیگری در GitHub محتوای فایل را به این شکل تغییر می‌دهد:

```
# HTML Documentation

Welcome to HTML course.

This repository contains HTML examples.
```

اکنون نسخه Remote یک Commit جدید دارد، اما نسخه Local هنوز قدیمی است.

با دریافت تغییرات، فایل محلی نیز به نسخه جدید تبدیل می‌شود.

**وضعیت قبل از Pull**

Local

```
README.md

HTML course
```

Remote

```
README.md

HTML course
+ Examples
```

**git pull**

Updated

**Local Repository**

نسخه محلی با تغییرات Remote همگام شده است.

## **3. آشنایی با سه دستور اصلی**

قبل از بررسی `git pull`، باید سه مفهوم زیر را به‌خوبی درک کنی.

|دستور|عملکرد|
|---|---|
|`git fetch`|دریافت تغییرات Remote بدون ادغام در Branch فعلی|
|`git merge`|ادغام تغییرات یک Branch با Branch فعلی|
|`git pull`|دریافت تغییرات و ادغام آن‌ها در یک عملیات|

دستور `git pull` در حالت معمول ترکیبی از `fetch` و `merge` است؛ البته بسته به تنظیمات Git می‌تواند از Rebase نیز برای یکپارچه‌سازی استفاده کند.

GitHub Docs+1

## **4. آشنایی با Git Fetch**

دستور `git fetch` اطلاعات و Commitهای جدید را از Repository راه دور دریافت می‌کند.

نکته مهم این است که `fetch` فایل‌های کاری تو را تغییر نمی‌دهد و تغییرات را مستقیماً وارد Branch فعلی نمی‌کند.

### **Syntax**

```
git fetch <remote-name>
```

برای مثال:

```
git fetch origin
```

در این دستور:

- `git fetch` دستور دریافت تغییرات است.
    
- `origin` نام Remote موردنظر است.

### **Git Fetch چه کاری انجام می‌دهد؟**

فرض کن Repository محلی تو دارای Branch زیر است:

```
main
```

و Remote نیز دارای Branch زیر است:

```
origin/main
```

پس از اجرای:

```
git fetch origin
```

Git اطلاعات جدید را دریافت می‌کند و Remote-tracking Branch را به‌روزرسانی می‌کند.

اما Branch محلی `main` همچنان در وضعیت قبلی باقی می‌ماند.

**قبل از Fetch**

**Local**

```
main
 |
 A
```

**Remote**

```
origin/main
 |
 A
 |
 B
```

**git fetch origin**

**Local**

```
main
 |
 A
```

**Remote-tracking**

```
origin/main
 |
 A
 |
 B
```

Commit جدید دریافت شده، اما هنوز با Branch محلی ادغام نشده است.

### **بررسی وضعیت پس از Fetch**

پس از دریافت تغییرات، می‌توانی وضعیت Repository را بررسی کنی:

```
git status
```

ممکن است خروجی مشابه زیر مشاهده کنی:

```
On branch main
Your branch is behind 'origin/main' by 1 commit,
and can be fast-forwarded.

nothing to commit, working tree clean
```

این پیام نشان می‌دهد که:

- Branch فعلی تو `main` است.
    
- نسخه Remote یک Commit جلوتر است.
    
- هنوز تغییرات Remote وارد Branch محلی نشده‌اند.
    
- Working Tree تو تغییر ذخیره‌نشده‌ای ندارد.

### **مشاهده Commitهای جدید**

برای مشاهده Commitهایی که در Remote وجود دارند اما هنوز در Branch فعلی نیستند:

```
git log HEAD..origin/main --oneline
```

این دستور Commitهای موجود در `origin/main` را که در `HEAD` فعلی وجود ندارند نمایش می‌دهد.

### **مشاهده تفاوت فایل‌ها**

برای بررسی تفاوت فایل‌های محلی و Remote:

```
git diff HEAD origin/main
```

به این ترتیب می‌توانی قبل از ادغام، تغییرات را بررسی کنی.

`git fetch` یکی از روش‌های امن و کاربردی برای بررسی تغییرات دیگران پیش از وارد کردن آن‌ها به Branch فعلی است.

GitHub Docs+1

## **5. آشنایی با Git Merge**

دستور `git merge` برای ادغام تغییرات یک Branch با Branch فعلی استفاده می‌شود.

در این فصل، هدف ما ادغام تغییرات Remote با Branch محلی است.

### **Syntax**

```
git merge <branch-name>
```

برای مثال:

```
git merge origin/main
```

این دستور تغییرات موجود در `origin/main` را با Branch فعلی ادغام می‌کند.

نکته مهم: دستور `git merge` به‌تنهایی اطلاعات جدیدی از سرور دریافت نمی‌کند. بنابراین بهتر است ابتدا `git fetch` اجرا شود.

### **مثال عملی**

فرض کن وضعیت Repository به شکل زیر است:

```
Local Repository

main
 |
 A
```

اما در GitHub یک Commit جدید ثبت شده است:

```
Remote Repository

origin/main
 |
 A
 |
 B
```

ابتدا تغییرات را دریافت می‌کنیم:

```
git fetch origin
```

سپس آن‌ها را ادغام می‌کنیم:

```
git merge origin/main
```

اکنون Branch محلی نیز Commit جدید را دریافت می‌کند.

**وضعیت پس از Merge**

```
main
 |
 A
 |
 B
```

Up to date

Branch محلی اکنون شامل تغییرات Remote است.

### **Fast-forward Merge**

یکی از حالت‌های ادغام در Git، Fast-forward است.

این حالت زمانی اتفاق می‌افتد که Branch محلی Commit جدیدی نداشته باشد و بتوان آن را مستقیماً به جلو منتقل کرد.

برای مثال:

```
Before:

main
 |
 A

origin/main
 |
 A
 |
 B
 |
 C
```

پس از اجرای:

```
git merge origin/main
```

نتیجه:

```
main
 |
 A
 |
 B
 |
 C
```

در این حالت نیازی به ساخت Merge Commit جدید نیست؛ اشاره‌گر Branch محلی به Commit جدید منتقل می‌شود.

### **Three-way Merge**

اگر Branch محلی و Remote هر دو Commitهای مستقل داشته باشند، ممکن است Git از Three-way Merge استفاده کند.

برای مثال:

```
          B (main)
         /
A -------
         \
          C (origin/main)
```

در این حالت Git از سه نقطه برای ادغام استفاده می‌کند:

- Base: آخرین Commit مشترک
    
- Local: تغییرات Branch فعلی
    
- Remote: تغییرات Branch مقصد

اگر ادغام موفق باشد، ممکن است یک Merge Commit ساخته شود.

```
          B
         / \
A -------   M (main)
         \ /
          C
```

در این ساختار، `M` نشان‌دهنده Merge Commit است.

## **6. آشنایی با Git Pull**

دستور `git pull` برای دریافت تغییرات از Remote و ادغام آن‌ها با Branch فعلی استفاده می‌شود.

در حالت معمول:

```
git pull = git fetch + git merge
```

به این معنی که Git ابتدا تغییرات Remote را دریافت می‌کند و سپس آن‌ها را با Branch فعلی ادغام می‌کند.

### **Syntax**

```
git pull <remote-name> <branch-name>
```

مثال:

```
git pull origin main
```

در این دستور:

|بخش|توضیح|
|---|---|
|`git pull`|دریافت و ادغام تغییرات|
|`origin`|نام Remote|
|`main`|نام Branch مقصد|

### **مثال عملی**

فرض کن در GitHub یک Commit جدید ثبت شده است.

نسخه محلی:

```
main
 |
 A
```

نسخه Remote:

```
origin/main
 |
 A
 |
 B
```

با اجرای دستور زیر:

```
git pull origin main
```

Git تغییرات جدید را دریافت و در Branch فعلی ادغام می‌کند.

نتیجه:

```
main
 |
 A
 |
 B
```

اکنون نسخه محلی به‌روز شده است.

### **خروجی نمونه**

```
git pull origin main
```

خروجی احتمالی:

```
From https://github.com/user/project
 * branch            main       -> FETCH_HEAD
Updating a123456..b789012
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)
```

این خروجی نشان می‌دهد:

- تغییرات از Remote دریافت شده‌اند.
    
- Branch محلی به Commit جدید منتقل شده است.
    
- فایل `README.md` تغییر کرده است.
    
- تعداد تغییرات ثبت‌شده نمایش داده شده است.

## **7. تفاوت Git Fetch، Git Merge و Git Pull**

این سه دستور از مهم‌ترین دستورات ارتباط با Remote هستند.

|ویژگی|Fetch|Merge|Pull|
|---|---|---|---|
|دریافت اطلاعات از Remote|بله، با تعیین Remote|خیر|بله|
|تغییر Remote-tracking Branch|بله|خیر|بله|
|ادغام با Branch فعلی|خیر|بله|بله|
|امکان بررسی قبل از ادغام|بله|پس از Fetch|معمولاً نیازمند Fetch جداگانه|
|کاربرد|دریافت و بررسی تغییرات|ادغام تغییرات|دریافت و ادغام یکجا|

### **چه زمانی از هرکدام استفاده کنیم؟**

**از Fetch استفاده کن:**

زمانی که می‌خواهی ابتدا تغییرات جدید را دریافت کنی و قبل از ادغام، آن‌ها را بررسی کنی.

```
git fetch origin
```

**از Merge استفاده کن:**

زمانی که تغییرات را قبلاً دریافت کرده‌ای و می‌خواهی آن‌ها را با Branch فعلی ادغام کنی.

```
git merge origin/main
```

**از Pull استفاده کن:**

زمانی که می‌خواهی تغییرات Remote را دریافت و با Branch فعلی ادغام کنی.

```
git pull origin main
```

**نمودار ارتباط سه دستور**

**Remote Repository**

**Fetch**

دریافت تغییرات

**Remote-tracking Branch**

**Merge**

ادغام با Branch فعلی

**Updated Local Repository**

**Pull = Fetch + Integration**

یک دستور برای دریافت و ادغام تغییرات

این رفتار در مستندات رسمی GitHub و Git نیز توضیح داده شده است.

GitHub Docs+1

## **8. مفهوم Remote-tracking Branch**

یکی از مفاهیم مهم در کار با Remote، آشنایی با Remote-tracking Branch است.

فرض کن Repository محلی تو به یک Repository در GitHub متصل است.

در Repository محلی دو نوع Branch مهم داریم:

**Local Branch:**

Branchهایی که برای توسعه محلی استفاده می‌کنی.

مثال:

```
main
develop
feature/login
```

**Remote-tracking Branch:**

Branchهایی که وضعیت آخرین اطلاعات دریافت‌شده از Remote را نشان می‌دهند.

مثال:

```
origin/main
origin/develop
origin/feature/login
```

### **تفاوت main و origin/main**

|Branch|مفهوم|
|---|---|
|`main`|Branch محلی|
|`origin/main`|نمایش محلی آخرین وضعیت دریافت‌شده از Branch اصلی Remote|

نکته: `origin/main` یک Branch معمولی برای توسعه مستقیم نیست. این نام، Remote-tracking Branch است و Git آن را برای پیگیری وضعیت Remote مدیریت می‌کند.

### **مشاهده تمام Branchها**

برای مشاهده Branchهای محلی:

```
git branch
```

برای مشاهده تمام Branchها، شامل Remote-tracking Branchها:

```
git branch -a
```

خروجی نمونه:

```
* main
  develop
  remotes/origin/main
  remotes/origin/develop
```

در این خروجی:

- `main` و `develop` Branchهای محلی هستند.
    
- `remotes/origin/main` و `remotes/origin/develop` Branchهای Remote-tracking هستند.

### **مشاهده Remoteها**

```
git remote -v
```

خروجی نمونه:

```
origin  git@github.com:user/project.git (fetch)
origin  git@github.com:user/project.git (push)
```

## **9. استفاده از Git Pull بدون تعیین Branch**

گاهی می‌توانی دستور `git pull` را بدون وارد کردن نام Remote و Branch اجرا کنی:

```
git pull
```

این دستور از تنظیمات Upstream مربوط به Branch فعلی استفاده می‌کند.

برای مثال، اگر Branch محلی `main` به `origin/main` متصل باشد، دستور زیر:

```
git pull
```

معمولاً همان نتیجه دستور زیر را خواهد داشت:

```
git pull origin main
```

البته این رفتار به تنظیمات Repository و Branch وابسته است.

### **Upstream Branch چیست؟**

Upstream Branch مشخص می‌کند که یک Branch محلی با کدام Branch راه دور ارتباط دارد.

برای مثال:

```
Local Branch: main
Upstream: origin/main
```

با وجود این ارتباط، Git می‌تواند هنگام اجرای `git pull` بدون آرگومان، Remote و Branch مناسب را تشخیص دهد.

### **تنظیم Upstream هنگام Push**

یکی از روش‌های رایج برای تنظیم Upstream:

```
git push -u origin main
```

گزینه `-u` ارتباط Branch محلی با Branch راه دور را تنظیم می‌کند.

بعد از آن، در شرایط معمول می‌توانی از دستورات کوتاه‌تر استفاده کنی:

```
git pull
```

و:

```
git push
```

### **مشاهده اطلاعات Upstream**

```
git branch -vv
```

خروجی نمونه:

```
* main     a123456 [origin/main] Update README
  develop  b234567 [origin/develop] Add examples
```

این دستور اطلاعاتی درباره Commit فعلی و Upstream هر Branch نمایش می‌دهد.

## **10. بررسی تغییرات قبل از Pull**

یکی از عادت‌های خوب در Git این است که قبل از دریافت و ادغام تغییرات، وضعیت Repository را بررسی کنی.

ابتدا:

```
git status
```

سپس اطلاعات Remote را دریافت کن:

```
git fetch origin
```

اکنون می‌توانی تغییرات را بررسی کنی.

### **مشاهده Commitهای جدید**

```
git log HEAD..origin/main --oneline
```

### **مشاهده تغییرات فایل‌ها**

```
git diff HEAD origin/main
```

### **مشاهده Commitهای محلی که در Remote وجود ندارند**

```
git log origin/main..HEAD --oneline
```

این دستور Commitهایی را نشان می‌دهد که در Branch محلی وجود دارند، اما در `origin/main` نیستند.

### **بررسی وضعیت Ahead و Behind**

```
git status -sb
```

خروجی نمونه:

```
## main...origin/main [ahead 1, behind 2]
```

معنای آن:

- `ahead 1`: Branch محلی یک Commit جلوتر از Remote است.
    
- `behind 2`: Branch محلی دو Commit از Remote عقب‌تر است.

این وضعیت نشان می‌دهد که هر دو طرف تغییراتی دارند که هنوز در طرف دیگر وجود ندارند.

## **11. تفاوت Pull با Merge**

ممکن است این سؤال برایت ایجاد شود که چرا وقتی `git pull` وجود دارد، باید از `git merge` استفاده کنیم؟

تفاوت اصلی در این است که `git pull` عملیات دریافت تغییرات را نیز انجام می‌دهد، اما `git merge` فقط عملیات ادغام را انجام می‌دهد.

### **مثال اول: استفاده از Merge**

```
git fetch origin

git merge origin/main
```

در این روش دو مرحله جداگانه انجام می‌شود.

### **مثال دوم: استفاده از Pull**

```
git pull origin main
```

در این روش هر دو مرحله با یک دستور انجام می‌شوند.

### **مقایسه**

|موضوع|Fetch + Merge|Pull|
|---|---|---|
|تعداد دستورات|2|1|
|کنترل بر زمان ادغام|بیشتر|کمتر|
|بررسی تغییرات پیش از ادغام|ساده‌تر|نیازمند Fetch جداگانه|
|نتیجه در حالت Merge معمولی|مشابه|مشابه|

اگر می‌خواهی کنترل بیشتری روی تغییرات داشته باشی، روش `fetch` و سپس `merge` انتخاب مناسبی است.

اگر تغییرات را بررسی کرده‌ای و آماده ادغام هستی، `pull` روش سریع‌تری است.

## **12. Git Pull و Merge Conflict**

یکی از اتفاقات مهم هنگام اجرای `git pull`، امکان رخ دادن Merge Conflict است.

Conflict زمانی رخ می‌دهد که Git نتواند تغییرات محلی و Remote را به‌صورت خودکار با یکدیگر ادغام کند.

### **مثال عملی**

فرض کن فایل `README.md` در ابتدا چنین محتوایی داشته است:

```
Welcome to HTML Course
```

تو در نسخه محلی آن را به این شکل تغییر می‌دهی:

```
Welcome to HTML Tutorial
```

اما شخص دیگری در GitHub همان خط را به این شکل تغییر می‌دهد:

```
Welcome to HTML Documentation
```

اکنون Git نمی‌تواند به‌صورت خودکار تشخیص دهد کدام تغییر باید باقی بماند.

### **اجرای Pull**

```
git pull origin main
```

ممکن است خروجی مشابه زیر دریافت کنی:

```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

این پیام نشان می‌دهد که ادغام خودکار موفق نبوده است.

### **مشاهده فایل دارای Conflict**

Git ممکن است محتوای فایل را به این شکل نمایش دهد:

```
<<<<<<< HEAD
Welcome to HTML Tutorial
=======
Welcome to HTML Documentation
>>>>>>> origin/main
```

معنای علامت‌ها:

|علامت|مفهوم|
|---|---|
|`<<<<<<< HEAD`|شروع محتوای Branch فعلی|
|`=======`|جداکننده دو نسخه|
|`>>>>>>> origin/main`|پایان محتوای نسخه Remote|

### **رفع Conflict**

باید فایل را باز کنی و نسخه نهایی موردنظرت را انتخاب کنی.

برای مثال:

```
Welcome to HTML Tutorial and Documentation
```

سپس علامت‌های Conflict را حذف کن.

بعد از ذخیره فایل:

```
git add README.md
```

و در نهایت:

```
git commit -m "Resolve README merge conflict"
```

با این کار Conflict برطرف و نتیجه ادغام ثبت می‌شود.

### **بررسی وضعیت**

```
git status
```

اگر تمام تغییرات به‌درستی ثبت شده باشند، Repository از وضعیت Conflict خارج می‌شود.

## **13. لغو عملیات Merge در زمان Conflict**

گاهی ممکن است هنگام ادغام متوجه شوی که نمی‌خواهی عملیات را ادامه بدهی.

اگر عملیات Pull با Merge انجام شده و Merge هنوز کامل نشده باشد، می‌توانی آن را لغو کنی:

```
git merge --abort
```

این دستور تلاش می‌کند Repository را به وضعیت قبل از Merge بازگرداند.

نکته: اگر Pull با Rebase انجام شده باشد، دستور لغو مناسب معمولاً این است:

```
git rebase --abort
```

قبل از لغو عملیات، وضعیت فایل‌ها و تغییرات محلی را بررسی کن؛ به‌خصوص اگر تغییرات ذخیره‌نشده داشته باشی.

## **14. اهمیت Commit کردن تغییرات محلی قبل از Pull**

قبل از اجرای `git pull` بهتر است وضعیت فایل‌های محلی را بررسی کنی.

```
git status
```

اگر تغییرات محلی داری، بهتر است آن‌ها را Commit کنی:

```
git add .
git commit -m "Save local changes"
```

سپس:

```
git pull origin main
```

چرا؟

چون اگر تغییرات محلی و Remote با یکدیگر تداخل داشته باشند، ممکن است عملیات Pull با مشکل مواجه شود.

### **روش دیگر: استفاده از Git Stash**

اگر نمی‌خواهی تغییرات فعلی را Commit کنی، می‌توانی موقتاً آن‌ها را Stash کنی:

```
git stash
```

سپس تغییرات Remote را دریافت کن:

```
git pull origin main
```

در نهایت تغییرات ذخیره‌شده را بازگردان:

```
git stash pop
```

اگر تغییرات Stash با تغییرات Remote تداخل داشته باشند، ممکن است Conflict ایجاد شود.

## **15. آشنایی با Git Pull Rebase**

تا اینجا Pull را با رفتار Merge بررسی کردیم.

اما Git امکان استفاده از Rebase هنگام Pull را نیز فراهم می‌کند.

دستور:

```
git pull --rebase
```

در این روش، Git ابتدا تغییرات Remote را دریافت می‌کند و سپس Commitهای محلی را روی تاریخچه جدید Remote قرار می‌دهد.

### **مثال**

فرض کن تاریخچه Repository به این شکل باشد:

```
          B (Local)
         /
A -------
         \
          C (Remote)
```

با Pull معمولی و Merge ممکن است نتیجه چنین باشد:

```
          B -------- M
         /          /
A -------          /
         \        /
          C -----
```

اما با Rebase:

```
A
|
C
|
B'
```

در این حالت Commit محلی `B` با Commit جدیدی به نام `B'` جایگزین می‌شود که روی تاریخچه Remote قرار گرفته است.

### **Syntax**

```
git pull --rebase origin main
```

### **تفاوت Pull و Pull Rebase**

|ویژگی|Pull با Merge|Pull با Rebase|
|---|---|---|
|ادغام تغییرات|Merge|Rebase|
|ایجاد Merge Commit|در صورت نیاز|معمولاً خیر|
|تغییر شناسه Commitهای محلی|خیر|بله|
|شکل تاریخچه|ممکن است شاخه‌ای شود|خطی‌تر می‌شود|
|مناسب برای|حفظ ساختار Merge|تاریخچه خطی|

**نکته مهم:** Rebase تاریخچه Commitها را بازنویسی می‌کند. بنابراین برای Commitهایی که قبلاً با دیگران به اشتراک گذاشته شده‌اند باید با احتیاط از آن استفاده کنی.

git-pull Documentation+1

## **16. گزینه‌های مهم دستور Git Pull**

دستور `git pull` گزینه‌های مختلفی دارد که رفتار آن را تغییر می‌دهند.

### **16.1. Pull با Merge**

```
git pull --no-rebase origin main
```

تغییرات Remote دریافت و با استفاده از Merge وارد Branch فعلی می‌شوند.

### **16.2. Pull با Rebase**

```
git pull --rebase origin main
```

Commitهای محلی پس از تغییرات Remote قرار می‌گیرند.

### **16.3. Pull با Fast-forward Only**

```
git pull --ff-only origin main
```

در این حالت Git فقط زمانی عملیات را انجام می‌دهد که بتوان Branch محلی را با Fast-forward به جلو منتقل کرد.

اگر تاریخچه محلی و Remote از یکدیگر منشعب شده باشند، عملیات متوقف می‌شود.

این گزینه برای زمانی مناسب است که نمی‌خواهی Git به‌صورت خودکار Merge Commit ایجاد کند.

### **16.4. Pull از تمام Remoteها**

```
git pull --all
```

این دستور تلاش می‌کند تغییرات را از تمام Remoteهای پیکربندی‌شده دریافت کند و در Branch فعلی ادغام کند.

توجه کن که `--all` به معنی ادغام تمام Branchهای تمام Remoteها در یک Branch نیست؛ رفتار آن به تنظیمات Fetch و Upstream وابسته است.

### **جدول گزینه‌ها**

|گزینه|کاربرد|
|---|---|
|`--rebase`|استفاده از Rebase به‌جای Merge|
|`--no-rebase`|استفاده از Merge|
|`--ff-only`|اجازه فقط به Fast-forward|
|`--all`|دریافت از تمام Remoteهای پیکربندی‌شده|
|`--verbose`|نمایش جزئیات بیشتر|
|`--quiet`|کاهش پیام‌های خروجی|

رفتار دقیق Pull به تنظیمات Repository و گزینه‌های استفاده‌شده بستگی دارد.

git-pull Documentation+1

## **17. تنظیم رفتار پیش‌فرض Git Pull**

می‌توانی مشخص کنی که Git هنگام اجرای `git pull` به‌صورت پیش‌فرض از Merge یا Rebase استفاده کند.

### **تنظیم Merge به‌عنوان روش پیش‌فرض**

```
git config --global pull.rebase false
```

### **تنظیم Rebase به‌عنوان روش پیش‌فرض**

```
git config --global pull.rebase true
```

### **تنظیم Fast-forward Only**

```
git config --global pull.ff only
```

با این تنظیم، Git هنگام Pull فقط در صورت امکان Fast-forward عملیات را انجام می‌دهد.

### **بررسی تنظیمات**

برای مشاهده تنظیمات مرتبط:

```
git config --get pull.rebase
```

و:

```
git config --get pull.ff
```

اگر می‌خواهی تنظیمات تمام سطوح را مشاهده کنی:

```
git config --list --show-origin
```

نکته: این تنظیمات رفتار Pull را در Repositoryهای مختلف تحت تأثیر قرار می‌دهند. اگر برای پروژه‌ای تنظیم متفاوتی نیاز داری، می‌توانی به‌جای `--global` از تنظیم محلی استفاده کنی:

```
git config pull.rebase false
```

## **18. مدیریت چند Remote با Git Pull**

در Git می‌توانی چند Repository راه دور داشته باشی.

برای مثال:

```
Local Repository
       |
       |----------------|
       |                |
       v                v
   origin            backup
       |                |
       v                v
   GitHub            GitLab
```

برای مشاهده Remoteها:

```
git remote -v
```

نمونه خروجی:

```
origin  git@github.com:user/project.git (fetch)
origin  git@github.com:user/project.git (push)

backup  git@gitlab.com:user/project.git (fetch)
backup  git@gitlab.com:user/project.git (push)
```

### **دریافت از origin**

```
git pull origin main
```

### **دریافت از backup**

```
git pull backup main
```

با این روش می‌توانی مشخص کنی تغییرات از کدام Repository دریافت شوند.

نکته مهم: هنگام Pull، تغییرات Remote موردنظر با Branch فعلی ادغام می‌شوند؛ بنابراین قبل از اجرای دستور مطمئن شو که در Branch مناسبی قرار داری.

## **19. خطاهای رایج هنگام Git Pull**

### **خطای 1: Local Changes Would Be Overwritten**

نمونه پیام:

```
error: Your local changes to the following files
would be overwritten by merge
```

**علت:**

تغییرات ذخیره‌نشده محلی با تغییراتی که قرار است دریافت شوند تداخل دارند.

**راه‌حل اول: Commit**

```
git add .
git commit -m "Save local changes"

git pull origin main
```

**راه‌حل دوم: Stash**

```
git stash

git pull origin main

git stash pop
```

### **خطای 2: Merge Conflict**

نمونه پیام:

```
CONFLICT (content): Merge conflict in README.md
```

**علت:**

Git نمی‌تواند دو تغییر متعارض را به‌صورت خودکار ادغام کند.

**راه‌حل:**

1. فایل دارای Conflict را باز کن.
    
2. تغییرات را بررسی کن.
    
3. نسخه نهایی را انتخاب کن.
    
4. علامت‌های Conflict را حذف کن.
    
5. فایل را Stage کن.
    
6. عملیات Merge را تکمیل کن.

```
git add README.md

git commit -m "Resolve merge conflict"
```

### **خطای 3: No Tracking Information**

نمونه پیام:

```
There is no tracking information for the current branch.
```

**علت:**

Branch فعلی به یک Upstream Branch متصل نیست.

**راه‌حل:**

```
git branch --set-upstream-to=origin/main main
```

بعد از آن:

```
git pull
```

در این مثال فرض کرده‌ایم Branch محلی `main` است و باید به `origin/main` متصل شود.

### **خطای 4: Repository Not Found**

نمونه پیام:

```
fatal: repository not found
```

**علت‌های احتمالی:**

- آدرس Remote اشتباه است.
    
- Repository حذف شده است.
    
- مجوز دسترسی نداری.
    
- احراز هویت انجام نشده است.

ابتدا Remote را بررسی کن:

```
git remote -v
```

در صورت نیاز URL را اصلاح کن:

```
git remote set-url origin git@github.com:user/project.git
```

### **خطای 5: Could Not Read from Remote Repository**

نمونه پیام:

```
fatal: Could not read from remote repository.
```

**علت‌های احتمالی:**

- اتصال اینترنت مشکل دارد.
    
- SSH Key به‌درستی تنظیم نشده است.
    
- دسترسی Repository وجود ندارد.
    
- URL اشتباه است.

برای بررسی اتصال SSH به GitHub:

```
ssh -T git@github.com
```

### **خطای 6: Divergent Branches**

نمونه پیام:

```
fatal: Need to specify how to reconcile divergent branches.
```

**علت:**

Branch محلی و Remote هر دو Commitهای مستقلی دارند و Git نمی‌داند از کدام روش برای ادغام استفاده کند.

**راه‌حل اول: Merge**

```
git pull --no-rebase origin main
```

**راه‌حل دوم: Rebase**

```
git pull --rebase origin main
```

**راه‌حل سوم: Fast-forward Only**

```
git pull --ff-only origin main
```

روش مناسب را با توجه به سیاست پروژه و وضعیت تاریخچه انتخاب کن.

## **20. Best Practices**

برای استفاده حرفه‌ای از `git pull` موارد زیر را رعایت کن:

1. قبل از Pull با `git status` وضعیت Repository را بررسی کن.
    
2. قبل از شروع کار، تغییرات جدید Remote را دریافت کن.
    
3. اگر می‌خواهی تغییرات را بررسی کنی، ابتدا `git fetch` اجرا کن.
    
4. تغییرات محلی مهم را پیش از Pull، Commit یا Stash کن.
    
5. قبل از Pull مطمئن شو در Branch موردنظر قرار داری.
    
6. برای پروژه‌های تیمی، سیاست Merge یا Rebase پروژه را رعایت کن.
    
7. برای Commitهای منتشرشده، از Rebase بدون آگاهی کافی استفاده نکن.
    
8. پس از Pull، وضعیت Repository را دوباره بررسی کن.
    
9. از `git pull --ff-only` برای جلوگیری از ادغام‌های غیرمنتظره در سناریوهای مناسب استفاده کن.
    
10. در صورت بروز Conflict، ابتدا دلیل تعارض را پیدا کن و سپس آن را برطرف کن.

### **یک Workflow پیشنهادی**

برای شروع یک جلسه کاری روی پروژه:

```
git status

git fetch origin

git log HEAD..origin/main --oneline

git diff HEAD origin/main

git pull origin main
```

این روش به تو اجازه می‌دهد قبل از ادغام، Commitهای جدید و تفاوت فایل‌ها را بررسی کنی.

## **21. جدول مرجع دستورات**

|دستور|کاربرد|
|---|---|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git merge origin/main`|ادغام تغییرات Remote|
|`git pull origin main`|دریافت و ادغام تغییرات|
|`git pull`|دریافت از Upstream فعلی|
|`git pull --rebase`|دریافت و ادغام با Rebase|
|`git pull --no-rebase`|دریافت و ادغام با Merge|
|`git pull --ff-only`|Pull فقط در حالت Fast-forward|
|`git pull --all`|دریافت از تمام Remoteها|
|`git status`|بررسی وضعیت Repository|
|`git status -sb`|نمایش خلاصه وضعیت Branch|
|`git branch -a`|مشاهده Branchهای محلی و Remote-tracking|
|`git branch -vv`|مشاهده اطلاعات Upstream|
|`git remote -v`|مشاهده Remoteها|
|`git log --oneline`|مشاهده تاریخچه Commitها|
|`git diff HEAD origin/main`|بررسی تفاوت Local و Remote|
|`git stash`|ذخیره موقت تغییرات|
|`git stash pop`|بازگرداندن تغییرات Stash|
|`git merge --abort`|لغو Merge در حال انجام|
|`git rebase --abort`|لغو Rebase در حال انجام|

## **22. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Pull|دریافت و یکپارچه‌سازی تغییرات Remote|
|Fetch|دریافت اطلاعات و Commitهای Remote|
|Merge|ادغام دو تاریخچه یا Branch|
|Rebase|قرار دادن Commitها روی مبنای جدید|
|Remote|Repository راه دور|
|Local Repository|Repository محلی|
|Remote-tracking Branch|نمایش محلی وضعیت آخرین دریافت‌شده از Branch راه دور|
|Upstream|Branch مرجع یک Branch محلی|
|Fast-forward|جلو بردن مستقیم اشاره‌گر Branch|
|Three-way Merge|ادغام با استفاده از سه نقطه مرجع|
|Merge Conflict|تعارض بین تغییرات|
|Divergent Branches|Branchهایی که مسیر Commit آن‌ها از یکدیگر جدا شده است|
|Working Tree|فایل‌های در حال کار در Repository|
|Staging Area|محیط آماده‌سازی Commit|
|HEAD|اشاره‌گر به Commit یا وضعیت فعلی Checkout|
|FETCH_HEAD|اطلاعات مرجع مربوط به آخرین Fetch|
|Ahead|تعداد Commitهای محلی جلوتر از Upstream|
|Behind|تعداد Commitهای محلی عقب‌تر از Upstream|
|Git Stash|ذخیره موقت تغییرات محلی|

## **23. تمرین‌های عملی**

### **تمرین 1: دریافت تغییرات با Fetch**

یک Repository در GitHub ایجاد کن و آن را روی کامپیوتر Clone کن.

سپس:

1. وارد GitHub شو.
    
2. فایل `README.md` را ویرایش کن.
    
3. تغییرات را Commit کن.
    
4. در کامپیوتر دستور `git fetch origin` را اجرا کن.
    
5. وضعیت Repository را بررسی کن.
    
6. Commitهای جدید را مشاهده کن.

هدف: درک تفاوت Remote و Local پس از Fetch.

### **تمرین 2: ادغام با Merge**

پس از انجام تمرین اول:

1. دستور `git merge origin/main` را اجرا کن.
    
2. فایل `README.md` را باز کن.
    
3. تغییرات جدید را بررسی کن.
    
4. دستور `git status` را اجرا کن.

هدف: درک نقش Merge در به‌روزرسانی Branch محلی.

### **تمرین 3: استفاده از Pull**

یک تغییر جدید در GitHub ایجاد کن.

سپس در Repository محلی:

```
git pull origin main
```

بررسی کن که تغییرات جدید به Repository محلی منتقل شده‌اند یا خیر.

### **تمرین 4: بررسی تغییرات پیش از Pull**

دستورات زیر را اجرا کن:

```
git fetch origin

git log HEAD..origin/main --oneline

git diff HEAD origin/main
```

تغییرات جدید را بررسی کن و سپس آن‌ها را ادغام کن.

### **تمرین 5: کار با Pull Rebase**

در یک Repository آزمایشی، یک Commit محلی ایجاد کن و در GitHub نیز یک Commit جدید ثبت کن.

سپس دستور زیر را اجرا کن:

```
git pull --rebase origin main
```

تاریخچه Commitها را قبل و بعد از Rebase بررسی کن.

### **تمرین 6: شبیه‌سازی Merge Conflict**

1. یک فایل با نام `test.txt` بساز.
    
2. آن را Commit و Push کن.
    
3. همان خط از فایل را در GitHub تغییر بده.
    
4. همان خط را در نسخه محلی نیز تغییر بده.
    
5. تغییر محلی را Commit کن.
    
6. دستور Pull را اجرا کن.
    
7. Conflict را بررسی و حل کن.    

## **24. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

پس از ویرایش فایل در GitHub:

```
git fetch origin

git status

git log HEAD..origin/main --oneline
```

در این مرحله تغییرات جدید دریافت شده‌اند، اما هنوز در Branch محلی ادغام نشده‌اند.

### **پاسخ تمرین 2**

```
git merge origin/main

git status
```

اکنون تغییرات دریافت‌شده در Branch محلی ادغام می‌شوند.

### **پاسخ تمرین 3**

```
git pull origin main

git status
```

اگر عملیات موفق باشد، وضعیت Branch باید با Upstream آن هماهنگ شده باشد.

### **پاسخ تمرین 4**

```
git fetch origin

git log HEAD..origin/main --oneline

git diff HEAD origin/main

git merge origin/main
```

### **پاسخ تمرین 5**

```
git pull --rebase origin main

git log --oneline --graph --all
```

در صورت موفقیت، Commitهای محلی روی تاریخچه جدید Remote قرار می‌گیرند.

### **پاسخ تمرین 6**

پس از اجرای Pull و مشاهده Conflict:

```
git status
```

فایل دارای Conflict را باز کن و محتوای نهایی را انتخاب کن.

سپس:

```
git add test.txt

git commit -m "Resolve test file conflict"
```

## **25. Mini Project - همگام‌سازی Repository آموزشی HTML-Doc**

پروژه عملی

در این پروژه قرار است یک Repository آموزشی را بین GitHub و کامپیوتر خودت همگام‌سازی کنی.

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

### **مرحله 1: Clone کردن Repository**

```
git clone git@github.com:USERNAME/HTML-Doc.git
```

سپس وارد پوشه شو:

```
cd HTML-Doc
```

### **مرحله 2: بررسی وضعیت Repository**

```
git status
```

### **مرحله 3: ایجاد تغییر در GitHub**

از طریق سایت GitHub فایل `README.md` را تغییر بده و این بخش را اضافه کن:

```
## Learning Resources

- HTML Tutorials
- CSS Tutorials
- Practical Examples
- Exercises
```

تغییرات را با پیام زیر Commit کن:

```
Update learning resources
```

### **مرحله 4: دریافت اطلاعات Remote**

به Terminal برگرد و اجرا کن:

```
git fetch origin
```

### **مرحله 5: بررسی تغییرات**

```
git log HEAD..origin/main --oneline
```

سپس:

```
git diff HEAD origin/main
```

### **مرحله 6: به‌روزرسانی Repository**

```
git pull origin main
```

### **مرحله 7: بررسی نتیجه**

```
git status

git log --oneline -5
```

فایل `README.md` را باز کن و مطمئن شو تغییرات جدید دریافت شده‌اند.

### **نتیجه مورد انتظار**

در پایان این پروژه باید بتوانی:

- Repository را روی کامپیوتر دریافت کنی.
    
- تغییرات Remote را با Fetch مشاهده کنی.
    
- تغییرات را با Merge ادغام کنی.
    
- با Pull به‌روزرسانی را در یک دستور انجام بدهی.
    
- تفاوت Local و Remote را بررسی کنی.

## **26. سوالات مرور و مصاحبه**

1. دستور `git pull` چه کاری انجام می‌دهد؟
    
2. تفاوت `git fetch` و `git pull` چیست؟
    
3. چرا `git fetch` فایل‌های Working Tree را تغییر نمی‌دهد؟
    
4. دستور `git merge origin/main` چه کاربردی دارد؟
    
5. مفهوم `origin/main` چیست؟
    
6. تفاوت Local Branch و Remote-tracking Branch چیست؟
    
7. چرا ممکن است هنگام اجرای Pull با Merge Conflict مواجه شویم؟
    
8. چگونه می‌توان یک Merge در حال انجام را لغو کرد؟
    
9. تفاوت `git pull --rebase` و `git pull --no-rebase` چیست؟
    
10. مفهوم Upstream Branch چیست؟
    
11. چگونه می‌توان Commitهای جدید Remote را پیش از ادغام مشاهده کرد؟
    
12. گزینه `--ff-only` چه کاربردی دارد؟
    
13. چه زمانی بهتر است به‌جای Pull از Fetch و Merge جداگانه استفاده کنیم؟
    
14. اگر Local و Remote هر دو Commitهای جدید داشته باشند، چه اتفاقی ممکن است رخ دهد؟
    
15. چرا بهتر است قبل از Pull وضعیت Repository را با `git status` بررسی کنیم؟

## **27. جمع‌بندی**

در این فصل با نحوه دریافت تغییرات از Repository راه دور آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر بسپاری:

- `git fetch` اطلاعات جدید Remote را دریافت می‌کند، اما آن‌ها را با Branch فعلی ادغام نمی‌کند.
    
- `git merge` تغییرات یک Branch را با Branch فعلی ادغام می‌کند.
    
- `git pull` معمولاً ترکیبی از Fetch و Merge است.
    
- `origin/main` یک Remote-tracking Branch است.
    
- با `git pull --rebase` می‌توان از Rebase برای یکپارچه‌سازی تغییرات استفاده کرد.
    
- با `git pull --ff-only` می‌توان فقط در صورت امکان Fast-forward تغییرات را دریافت و ادغام کرد.
    
- Merge Conflict زمانی رخ می‌دهد که Git نتواند تغییرات را به‌صورت خودکار ادغام کند.
    
- برای بررسی تغییرات قبل از ادغام، استفاده از Fetch روش مناسبی است.

**مهم‌ترین دستور این فصل:**

```
git pull origin main
```

این دستور در شرایط معمول برای دریافت تغییرات جدید از Branch `main` در Remote با نام `origin` و ادغام آن‌ها در Branch فعلی استفاده می‌شود.

---