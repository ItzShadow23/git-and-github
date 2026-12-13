# **فصل 11 - مشاهده تاریخچه تغییرات در Git (Git History)**

## **1. مقدمه**

یکی از قابلیت‌های مهم Git، ثبت و نگهداری تاریخچه تغییرات پروژه است.
هر بار که تغییری را در قالب یک Commit ثبت می‌کنید، Git اطلاعات مربوط به آن را نگهداری می‌کند. با استفاده از این اطلاعات می‌توانید متوجه شوید:

- چه تغییراتی در پروژه ایجاد شده‌اند؟
- هر تغییر توسط چه کسی انجام شده است؟
- هر تغییر در چه زمانی ثبت شده است؟
- چه فایل‌هایی در یک Commit تغییر کرده‌اند؟
- تفاوت نسخه فعلی پروژه با نسخه‌های قبلی چیست؟
- در یک بازه زمانی مشخص چه Commitهایی ثبت شده‌اند؟

به مجموعه اطلاعات مربوط به Commitهای پروژه، **Git History** گفته می‌شود.
این قابلیت در پروژه‌های کوچک و بزرگ اهمیت زیادی دارد؛ زیرا به شما کمک می‌کند روند توسعه را دنبال کنید، مشکلات را پیدا کنید و تغییرات گذشته را بررسی کنید.

## **2. مفهوم Git History**

هر Commit در Git یک Snapshot از وضعیت پروژه در یک لحظه مشخص است.
برای مثال، فرض کنید پروژه شما به شکل زیر توسعه پیدا کرده است:

## **Project History**

1. **Initial Commit**
    ایجاد اولیه پروژه
    Commit 1
2. **Add Homepage**
    اضافه کردن صفحه اصلی
    Commit 2
3. **Add CSS Styles**
    اضافه کردن استایل‌ها
    Commit 3
4. **Fix Navigation**
    رفع مشکل منوی سایت
    Commit 4

Git این Commitها را در تاریخچه Repository نگهداری می‌کند.

با بررسی تاریخچه می‌توانید اطلاعات هر مرحله از توسعه را مشاهده کنید.

## **3. دستور** `git log`

اصلی‌ترین دستور برای مشاهده تاریخچه Commitها:

```
git log
```

این دستور فهرست Commitهای قابل دسترسی از موقعیت فعلی HEAD را نمایش می‌دهد.

### **مثال**

```
commit 9a8cf23957db088dcaf52940261e1537c25e1c2f (HEAD -> main)
Author: Alice <alice@example.com>
Date:   Wed Jan 15 10:00:00 2025 +0000

    Updated index.html with a new line

commit 1a9b31454110f6165135d0c2f066fd763734d98e
Author: Bob <bob@example.com>
Date:   Tue Jan 14 12:00:00 2025 +0000

    Add about page
```

### **بررسی بخش‌های خروجی**

|بخش|توضیح|
|---|---|
|`commit`|شناسه Commit یا Commit Hash|
|`Author`|نام و ایمیل نویسنده|
|`Date`|تاریخ و زمان ثبت Commit|
|Message|پیام Commit|
|`HEAD -> main`|نشان‌دهنده موقعیت HEAD و Branch فعلی|

### **Commit Hash چیست؟**

هر Commit در Git دارای یک شناسه منحصربه‌فرد است که بر اساس محتوای Commit و اطلاعات مرتبط با آن تولید می‌شود.

برای مثال:

```
9a8cf23957db088dcaf52940261e1537c25e1c2f
```

این شناسه را Commit Hash می‌نامند.

معمولاً برای ارجاع به یک Commit، استفاده از چند کاراکتر ابتدایی Hash نیز کافی است؛ به شرطی که در Repository مبهم نباشد.

مثال:

```
git show 9a8cf23
```

### **خروج از صفحه Git Log**

خروجی `git log` ممکن است در یک Pager نمایش داده شود.

برای خروج:

```
q
```

برای جست‌وجوی یک کلمه در صفحه Log:

```
/fix
```

برای رفتن به نتیجه بعدی:

```
n
```

W3Schools

## **4. نمایش خلاصه تاریخچه با** `git log --oneline`

گاهی اوقات خروجی کامل `git log` طولانی است و فقط می‌خواهید فهرست Commitها را به‌سرعت مشاهده کنید.

برای این کار:

```
git log --oneline
```

خروجی نمونه:

```
9a8cf23 Updated index.html with a new line
ee6f320 Merge branch 'feature-x'
1a9b314 Add about page
4e030be Add contact form
09f62be Initial commit
```

هر Commit در یک خط نمایش داده می‌شود و اطلاعات زیر را دارد:

- Hash کوتاه Commit
- Commit Message

این دستور برای بررسی سریع تاریخچه بسیار کاربردی است.

### **محدود کردن تعداد Commitها با** `-n`

اگر فقط بخواهید چند Commit آخر را ببینید:

```
git log -n 5
```

یا:

```
git log --oneline -5
```

این دستورات فقط 5 Commit آخر را نمایش می‌دهند.

## **5. مشاهده جزئیات یک Commit با** `git show`

برای مشاهده اطلاعات کامل یک Commit مشخص، از دستور `git show` استفاده می‌کنیم.

ساختار:

```
git show <commit-hash>
```

مثال:

```
git show 9a8cf23
```

این دستور اطلاعاتی مانند موارد زیر را نمایش می‌دهد:

1. Commit Hash
2. Author
3. Date
4. Commit Message
5. تغییرات فایل‌ها
6. خطوط اضافه یا حذف‌شده

### **مشاهده آخرین Commit**

برای مشاهده جزئیات آخرین Commit:

```
git show HEAD
```

### **مشاهده فقط اطلاعات مشخص**

برای مشاهده خلاصه آماری تغییرات:

```
git show --stat HEAD
```

برای نمایش فقط پیام Commit:

```
git show -s --format=%s HEAD
```

تفاوت `git log` و `git show`:

|دستور|کاربرد|
|---|---|
|`git log`|مشاهده تاریخچه Commitها|
|`git log --oneline`|مشاهده خلاصه تاریخچه|
|`git show HEAD`|مشاهده جزئیات یک Commit|
|`git show <hash>`|مشاهده جزئیات Commit مشخص|

## **6. مقایسه تغییرات با** `git diff`

یکی از مهم‌ترین قابلیت‌های Git، مقایسه نسخه‌های مختلف فایل‌ها است.
دستور `git diff` به شما نشان می‌دهد چه تغییراتی بین دو وضعیت وجود دارند.
برای مثال، فرض کنید محتوای فایل قبل از تغییر به شکل زیر بوده است:

```
<h1>Hello World!</h1>
<p>Welcome to my website.</p>
```

حالا آن را به این شکل تغییر داده‌اید:

```
<h1>Hello Git!</h1>
<p>Welcome to my website.</p>
```

برای مشاهده تفاوت‌ها:

```
git diff
```

خروجی نمونه:

```
-<h1>Hello World!</h1>
+<h1>Hello Git!</h1>
 <p>Welcome to my website.</p>
```

### **معنی علامت‌ها**

|علامت|معنی|
|---|---|
|`-`|خط حذف‌شده|
|`+`|خط اضافه‌شده|
|بدون علامت|خطی که تغییر نکرده است|

در مثال بالا:

- خط `Hello World!` حذف شده است.
- خط `Hello Git!` اضافه شده است.
- خط دوم بدون تغییر باقی مانده است.

**نکته:** `git diff` به‌صورت پیش‌فرض تغییرات Unstaged فایل‌های Tracked را نمایش می‌دهد.

## **7. مقایسه تغییرات Staged با** `git diff --staged`

همان‌طور که در فصل Staging Environment یاد گرفتیم، تغییرات پس از اجرای `git add` وارد Staging Area می‌شوند.

اگر بخواهید تغییراتی را که برای Commit آماده کرده‌اید بررسی کنید، از دستور زیر استفاده کنید:

```
git diff --staged
```

این دستور تغییرات Staging Area را نسبت به Commit فعلی `HEAD` نمایش می‌دهد.

### **مثال**

ابتدا فایل را تغییر دهید:

```
<h1>Hello Git!</h1>
```

سپس آن را Stage کنید:

```
git add index.html
```

حالا:

```
git diff --staged
```

تغییرات آماده‌شده برای Commit نمایش داده می‌شوند.

### **تفاوت** `git diff` **و** `git diff --staged`

|دستور|چه چیزی را مقایسه می‌کند؟|
|---|---|
|`git diff`|Working Directory با Staging Area|
|`git diff --staged`|Staging Area با آخرین Commit|

این تفاوت بسیار مهم است؛ زیرا ممکن است بخشی از تغییرات را Stage کرده باشید و بخش دیگری هنوز در Working Directory باقی مانده باشد.

**مراحل بررسی تغییرات**

**Last Commit (HEAD)**

git diff --staged

**Staging Area**

git diff

**Working Directory**


## **8. مقایسه 2 Commit با** `git diff`

می‌توانید تغییرات بین 2 Commit مختلف را نیز مشاهده کنید.

ساختار:

```
git diff <commit1> <commit2>
```

مثال:

```
git diff 1a9b314 9a8cf23
```

این دستور تفاوت فایل‌ها و محتوای آن‌ها را بین دو Commit مشخص نمایش می‌دهد.

### **مقایسه آخرین Commit با Commit قبلی**

```
git diff HEAD~1 HEAD
```

در این دستور:

- `HEAD` به Commit فعلی اشاره می‌کند.
- `HEAD~1` به اولین والد Commit فعلی اشاره می‌کند.

برای مقایسه 3 Commit قبل با Commit فعلی:

```
git diff HEAD~3 HEAD
```

### **مقایسه یک فایل مشخص بین 2 Commit**

```
git diff 1a9b314 9a8cf23 -- index.html
```

این دستور فقط تغییرات فایل `index.html` را نمایش می‌دهد.

### **کاربرد عملی**

فرض کنید می‌خواهید بررسی کنید در Commit جدید چه تغییراتی نسبت به نسخه قبلی پروژه ایجاد شده‌اند.

```
git diff HEAD~1 HEAD
```

این روش برای Code Review و بررسی تغییرات قبل از انتشار نسخه جدید بسیار مفید است.

W3Schools+1

## **9. فیلتر کردن تاریخچه بر اساس نویسنده**

گاهی اوقات در پروژه‌های تیمی می‌خواهید فقط Commitهای یک توسعه‌دهنده مشخص را مشاهده کنید.

برای این کار از گزینه `--author` استفاده می‌کنیم.

```
git log --author="Alice"
```

این دستور فقط Commitهایی را نمایش می‌دهد که اطلاعات Author آن‌ها با عبارت `Alice` مطابقت داشته باشد.

### **مثال با نام یا ایمیل**

```
git log --author="alice@example.com"
```

### **ترکیب با Oneline**

```
git log --author="Alice" --oneline
```

این ترکیب تاریخچه Commitهای نویسنده موردنظر را به‌صورت خلاصه نمایش می‌دهد.

**نکته:** فیلتر `--author` بر اساس اطلاعات Author ذخیره‌شده در Commit عمل می‌کند، نه لزوماً شخصی که دستور Commit را روی سیستم اجرا کرده است.

## **10. مشاهده Commitها بر اساس زمان**

می‌توانید تاریخچه Git را بر اساس یک بازه زمانی محدود کنید.

### **10.1. مشاهده Commitهای اخیر با** `--since`

برای مشاهده Commitهای ثبت‌شده در 2 هفته اخیر:

```
git log --since="2 weeks ago"
```

مثال‌های دیگر:

```
git log --since="3 days ago"

git log --since="1 month ago"

git log --since="2026-01-01"
```

### **10.2. تعیین پایان بازه با** `--until`

برای مشاهده Commitهای قبل از یک تاریخ مشخص:

```
git log --until="2026-06-01"
```

### **10.3. استفاده هم‌زمان از** `--since` **و** `--until`

برای مشاهده Commitهای بین 2 تاریخ:

```
git log --since="2026-01-01" --until="2026-06-01"
```

### **10.4. ترکیب با Oneline**

```
git log --since="2 weeks ago" --oneline
```

این دستور Commitهای 2 هفته اخیر را به‌صورت خلاصه نمایش می‌دهد.

## **11. مشاهده فایل‌های تغییرکرده با** `git log --stat`

گاهی اوقات فقط می‌خواهید بدانید هر Commit چه فایل‌هایی را تغییر داده است.

برای این کار:

```
git log --stat
```

خروجی نمونه:

```
commit 9a8cf23

Updated index.html

 index.html | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

این خروجی اطلاعات زیر را نمایش می‌دهد:

|بخش|توضیح|
|---|---|
|`index.html`|فایل تغییرکرده|
|`2`|تعداد خطوط تغییرکرده|
|`1 +`|یک خط اضافه شده|
|`1 -`|یک خط حذف شده|

### **نمایش خلاصه Commitها به‌صورت کوتاه**

```
git log --stat --oneline
```

این دستور اطلاعات Commitها را به همراه آمار تغییرات نمایش می‌دهد.

### **تفاوت** `--stat` **و** `-p`

```
git log --stat
```

خلاصه تغییرات و فایل‌های تغییرکرده را نمایش می‌دهد.

اما:

```
git log -p
```

تغییرات خط‌به‌خط هر Commit را نمایش می‌دهد.
بنابراین اگر فقط به تعداد فایل‌ها و خطوط تغییرکرده نیاز دارید، `--stat` مناسب‌تر است.

## **12. نمایش نمودار تاریخچه Branchها با** `git log --graph`

در پروژه‌هایی که چند Branch دارند، تاریخچه Commitها ممکن است پیچیده شود.
برای مشاهده ارتباط Commitها و Mergeها می‌توانید از گزینه `--graph` استفاده کنید.

```
git log --graph
```

معمولاً این دستور را همراه با `--oneline` استفاده می‌کنیم:

```
git log --graph --oneline
```

خروجی نمونه:

```
* 9a8cf23 Updated index.html
*   ee6f320 Merge branch 'feature-x'
|\
| * 4e030be Add contact form
* | 1a9b314 Add about page
|/
* 09f62be Initial commit
```

### **مفهوم نمودار**

| علامت | مفهوم |  
|---|---|  
| `*` | یک Commit |  
| `|` | ادامه مسیر تاریخچه |  
| `/` | مسیر انشعاب یا اتصال |  
| `\` | مسیر انشعاب یا اتصال |

این نمودار کمک می‌کند متوجه شوید:

- Branchها از کجا ایجاد شده‌اند؟
- کدام Commitها در Branchهای مختلف قرار دارند؟
- چه زمانی Merge انجام شده است؟
- تاریخچه پروژه چگونه شکل گرفته است؟

### **مشاهده تاریخچه تمام Branchها**

```
git log --all --graph --oneline
```

تفاوت مهم:

- `git log --graph` تاریخچه قابل دسترسی از HEAD فعلی را نمایش می‌دهد.
- `git log --all --graph` تاریخچه قابل دسترسی از تمام Referenceهای محلی را نمایش می‌دهد؛ از جمله Branchهای محلی.

دستور کاربردی

برای بررسی سریع تاریخچه یک پروژه، این دستور بسیار مفید است:

```
git log --all --graph --oneline --decorate
```



## **13. گزینه‌های تکمیلی و حرفه‌ای Git History**

در این بخش چند دستور کاربردی دیگر را بررسی می‌کنیم که برای تحلیل تاریخچه پروژه مفید هستند.

### **13.1. نمایش تاریخچه یک فایل مشخص**

اگر بخواهید فقط Commitهایی را مشاهده کنید که یک فایل مشخص را تغییر داده‌اند:

```
git log -- index.html
```

برای مشاهده خلاصه:

```
git log --oneline -- index.html
```

این دستور در پروژه‌هایی که فایل‌های زیادی دارند بسیار کاربردی است.

### **13.2. جست‌وجو در Commit Message**

برای پیدا کردن Commitهایی که پیام آن‌ها شامل یک عبارت مشخص است:

```
git log --grep="login"
```

مثال:

```
git log --grep="bug" --oneline
```

این دستور Commitهایی را که پیامشان شامل عبارت `bug` است نمایش می‌دهد.

برای جست‌وجوی بدون حساسیت به حروف بزرگ و کوچک:

```
git log --grep="bug" -i
```

### **13.3. نمایش تعداد Commitها**

برای شمارش تعداد Commitهای قابل دسترسی از HEAD:

```
git rev-list --count HEAD
```

برای شمارش Commitهای یک Branch مشخص:

```
git rev-list --count main
```

### **13.4. نمایش تاریخچه همراه با نام Branch و Tag**

```
git log --oneline --decorate
```

گزینه `--decorate` اطلاعات Referenceهای مرتبط با Commit را نمایش می‌دهد؛ مانند:

- Branch
- Tag
- HEAD

### **13.5. نمایش اطلاعات سفارشی با** `--format`

می‌توانید نحوه نمایش اطلاعات Commit را خودتان تعیین کنید.

مثال:

```
git log --format="%h | %an | %ad | %s"
```

خروجی نمونه:

```
9a8cf23 | Alice | Wed Jan 15 10:00:00 2025 | Update homepage
1a9b314 | Bob | Tue Jan 14 12:00:00 2025 | Add about page
```

معنی Placeholderها:

|Placeholder|مفهوم|
|---|---|
|`%H`|Hash کامل Commit|
|`%h`|Hash کوتاه Commit|
|`%an`|نام Author|
|`%ae`|ایمیل Author|
|`%cn`|نام Committer|
|`%ce`|ایمیل Committer|
|`%ad`|تاریخ Author|
|`%cd`|تاریخ Committer|
|`%s`|عنوان Commit Message|
|`%b`|متن بدنه Commit Message|

برای نمایش تاریخ با قالب ISO:

```
git log --date=iso --format="%h | %ad | %s"
```

### **13.6. مشاهده تغییرات یک Commit بدون اطلاعات اضافی**

اگر فقط می‌خواهید Diff یک Commit را مشاهده کنید:

```
git show --format= --no-ext-diff HEAD
```

این دستور اطلاعات Header مربوط به Commit را حذف می‌کند و روی نمایش تغییرات تمرکز دارد.


## **14. تفاوت Git History و Git Diff**

این 2 مفهوم به یکدیگر مرتبط هستند، اما کاربرد متفاوتی دارند.

|ویژگی|Git History|Git Diff|
|---|---|---|
|هدف|مشاهده تاریخچه Commitها|مقایسه تغییرات|
|نمایش Author|بله|خیر|
|نمایش تاریخ Commit|بله|خیر|
|نمایش Commit Message|بله|خیر|
|نمایش خطوط اضافه و حذف‌شده|با گزینه‌های مناسب|بله|
|مقایسه 2 Commit|از طریق فیلترها و دستورات مرتبط|بله|

مثال:

برای مشاهده تاریخچه:

```
git log --oneline
```

برای مشاهده تغییرات آخرین Commit نسبت به قبلی:

```
git diff HEAD~1 HEAD
```

برای مشاهده جزئیات آخرین Commit:

```
git show HEAD
```

این دستورات مکمل یکدیگر هستند و در بررسی تغییرات پروژه استفاده می‌شوند.

## **15. اشتباهات رایج در مشاهده تاریخچه**

### **اشتباه 1: انتظار نمایش تغییرات Commit نشده**

اگر فایل را تغییر دهید اما هنوز Commit نکنید، تغییرات در تاریخچه Commitها ظاهر نمی‌شوند.

برای بررسی تغییرات ذخیره‌نشده:

```
git status
git diff
```

### **اشتباه 2: استفاده از** `git log` **برای مشاهده تغییرات فایل**

دستور زیر فقط تاریخچه را نمایش می‌دهد:

```
git log
```

برای مشاهده تغییرات واقعی یک Commit:

```
git show <commit-hash>
```

### **اشتباه 3: اشتباه گرفتن** `git diff` **و** `git diff --staged`

این دو دستور وضعیت‌های متفاوتی را مقایسه می‌کنند.

```
git diff
```

تغییرات Unstaged را نشان می‌دهد.

```
git diff --staged
```

تغییرات Staged را نشان می‌دهد.

### **اشتباه 4: تصور اینکه** `git log` **تمام Branchها را نمایش می‌دهد**

برای مشاهده تاریخچه تمام Referenceهای محلی:

```
git log --all --oneline
```

### **اشتباه 5: فراموش کردن خروج از Pager**

اگر خروجی طولانی باشد، Git ممکن است وارد Pager شود.

برای خروج:

```
q
```

## **16. جدول مرجع دستورات Git History**

|دستور|کاربرد|
|---|---|
|`git log`|نمایش تاریخچه کامل|
|`git log --oneline`|نمایش خلاصه تاریخچه|
|`git log -n 5`|نمایش 5 Commit آخر|
|`git show HEAD`|نمایش جزئیات آخرین Commit|
|`git show <hash>`|نمایش جزئیات Commit مشخص|
|`git diff`|مشاهده تغییرات Unstaged|
|`git diff --staged`|مشاهده تغییرات Staged|
|`git diff HEAD~1 HEAD`|مقایسه Commit فعلی و قبلی|
|`git diff <hash1> <hash2>`|مقایسه 2 Commit|
|`git log --author="Alice"`|فیلتر بر اساس Author|
|`git log --since="2 weeks ago"`|فیلتر بر اساس زمان شروع|
|`git log --until="2026-06-01"`|فیلتر بر اساس زمان پایان|
|`git log --stat`|نمایش آمار تغییرات|
|`git log -p`|نمایش Diff هر Commit|
|`git log --graph --oneline`|نمایش نمودار تاریخچه|
|`git log --all --graph --oneline`|نمایش نمودار تمام Branchهای محلی|
|`git log -- index.html`|تاریخچه یک فایل|
|`git log --grep="bug"`|جست‌وجو در پیام Commit|
|`git log --decorate`|نمایش Referenceهای مرتبط|
|`git rev-list --count HEAD`|شمارش Commitها|

## **17. واژه‌نامه فصل**

|اصطلاح|معنی|
|---|---|
|Git History|تاریخچه تغییرات پروژه|
|Commit History|تاریخچه Commitها|
|Commit Hash|شناسه منحصربه‌فرد Commit|
|Author|نویسنده Commit|
|Committer|شخص ثبت‌کننده Commit|
|HEAD|اشاره‌گر به موقعیت فعلی در تاریخچه|
|Parent Commit|Commit والد|
|Diff|تفاوت بین 2 وضعیت|
|Patch|مجموعه تغییرات|
|Pager|نمایشگر متنی برای خروجی طولانی|
|Graph|نمودار ارتباط Commitها|
|Merge Commit|Commit حاصل از Merge|
|Reference|اشاره‌گر نام‌دار به یک Commit|

## **18. تمرین‌های فصل**

### **تمرین 1 - مشاهده تاریخچه**

1. یک Repository ایجاد کنید.
2. یک فایل `index.html` بسازید.
3. اولین Commit را ثبت کنید.
4. فایل را تغییر دهید و Commit دوم را ثبت کنید.
5. یک بار دیگر فایل را تغییر دهید و Commit سوم را ثبت کنید.
6. با `git log` تاریخچه را مشاهده کنید.
7. با `git log --oneline` خروجی خلاصه را بررسی کنید.

**هدف:** آشنایی با ساختار تاریخچه Commitها.

### **تمرین 2 - بررسی جزئیات Commit**

1. تاریخچه پروژه را نمایش دهید.
2. Hash یکی از Commitها را پیدا کنید.
3. با `git show` جزئیات آن را مشاهده کنید.
4. تغییرات فایل‌ها را بررسی کنید.
5. با `git show --stat` خلاصه آماری را نمایش دهید.

**هدف:** یادگیری بررسی Commitهای مشخص.

### **تمرین 3 - مقایسه تغییرات**

1. یک فایل را تغییر دهید.
2. با `git diff` تغییرات را مشاهده کنید.
3. فایل را Stage کنید.
4. با `git diff --staged` تغییرات را بررسی کنید.
5. تغییرات را Commit کنید.
6. با `git diff HEAD~1 HEAD` تفاوت Commit جدید و قبلی را مشاهده کنید.

**هدف:** شناخت تفاوت وضعیت‌های Working Directory، Staging Area و Repository.

### **تمرین 4 - فیلتر تاریخچه**

1. چند Commit با پیام‌های مختلف ثبت کنید.
2. با `--author` Commitهای یک نویسنده را پیدا کنید.
3. با `--grep` پیام‌های شامل کلمه `fix` را پیدا کنید.
4. با `--since` Commitهای یک بازه زمانی را مشاهده کنید.
5. با `--stat` آمار تغییرات را بررسی کنید.

**هدف:** یادگیری جست‌وجو و فیلتر تاریخچه.

### **تمرین 5 - بررسی نمودار Branchها**

1. یک Branch جدید ایجاد کنید.
2. در آن چند Commit ثبت کنید.
3. به Branch اصلی برگردید.
4. یک Commit دیگر ثبت کنید.
5. Branchها را Merge کنید.
6. دستور زیر را اجرا کنید:

```
git log --all --graph --oneline --decorate
```

**هدف:** درک ساختار تاریخچه در پروژه‌های چند Branchی.

## **19. پاسخ تمرین‌ها**

پیشنهاد می‌شود ابتدا تمرین‌ها را خودتان حل کنید و سپس پاسخ‌ها را بررسی کنید.

### **پاسخ تمرین 1**

```
git init

git add index.html
git commit -m "Initial commit"

git add index.html
git commit -m "Update homepage"

git add index.html
git commit -m "Add homepage content"

git log

git log --oneline
```

### **پاسخ تمرین 2**

```
git log --oneline

git show <commit-hash>

git show --stat <commit-hash>
```

به‌جای `<commit-hash>` شناسه واقعی Commit را قرار دهید.

### **پاسخ تمرین 3**

```
git diff

git add index.html

git diff --staged

git commit -m "Update homepage"

git diff HEAD~1 HEAD
```

### **پاسخ تمرین 4**

```
git log --author="Alice"

git log --grep="fix" --oneline

git log --since="2 weeks ago"

git log --stat
```

### **پاسخ تمرین 5**

```
git switch -c feature

git add .
git commit -m "Add feature"

git add .
git commit -m "Update feature"

git switch main

git add .
git commit -m "Update main"

git merge feature

git log --all --graph --oneline --decorate
```

## **20. Mini Project - تحلیل تاریخچه یک پروژه**

در این پروژه قرار است تاریخچه یک پروژه کوچک را ایجاد و تحلیل کنید.

### **ساختار پروژه**

```
Git-History-Project/
│
├── index.html
├── about.html
├── style.css
└── script.js
```

### **مرحله 1 - ایجاد Repository**

```
git init
```

فایل‌های اولیه را ایجاد کنید و اولین Commit را ثبت کنید:

```
git add .

git commit -m "Initial project"
```

### **مرحله 2 - توسعه صفحه اصلی**

محتوای `index.html` را تغییر دهید:

```
<h1>My Website</h1>
<p>Welcome to my website.</p>
```

سپس:

```
git add index.html

git commit -m "Add homepage content"
```

### **مرحله 3 - اضافه کردن صفحه About**

فایل `about.html` را ایجاد کنید:

```
<h1>About Us</h1>
<p>This is our about page.</p>
```

سپس:

```
git add about.html

git commit -m "Add about page"
```

### **مرحله 4 - توسعه CSS**

در فایل `style.css` تغییراتی ایجاد کنید:

```
body {
    font-family: Arial, sans-serif;
}

h1 {
    color: blue;
}
```

سپس:

```
git add style.css

git commit -m "Add website styles"
```

### **مرحله 5 - تحلیل تاریخچه**

اکنون دستورات زیر را اجرا کنید:

```
git log

git log --oneline

git log --stat

git log --graph --oneline

git show HEAD
```

### **مرحله 6 - مقایسه Commitها**

برای مشاهده تغییرات بین 2 Commit:

```
git diff HEAD~1 HEAD
```

برای مشاهده تاریخچه فایل HTML:

```
git log --oneline -- index.html
```

### **مرحله 7 - گزارش نهایی**

در پایان باید بتوانید به این پرسش‌ها پاسخ دهید:

1. چند Commit در پروژه ثبت شده است؟
2. اولین Commit چه زمانی ایجاد شده است؟
3. آخرین Commit چه تغییری ایجاد کرده است؟
4. کدام فایل بیشترین تغییر را داشته است؟
5. چه فایل‌هایی در آخرین Commit تغییر کرده‌اند؟
6. تفاوت آخرین Commit با Commit قبلی چیست؟

هدف پروژه

هدف این پروژه، توانایی بررسی و تحلیل تاریخچه یک Repository واقعی است؛ مهارتی که در Debugging، Code Review و توسعه تیمی اهمیت زیادی دارد.

## **21. سوالات مرور و مصاحبه**

1. Git History چیست و چه کاربردی دارد؟
2. دستور `git log` چه اطلاعاتی نمایش می‌دهد؟
3. تفاوت `git log` و `git log --oneline` چیست؟
4. Commit Hash چیست؟
5. چگونه جزئیات یک Commit مشخص را مشاهده می‌کنیم؟
6. تفاوت `git show` و `git diff` چیست؟
7. تفاوت `git diff` و `git diff --staged` چیست؟
8. چگونه 2 Commit را با یکدیگر مقایسه می‌کنیم؟
9. چگونه Commitهای یک نویسنده مشخص را مشاهده می‌کنیم؟
10. گزینه `--since` چه کاربردی دارد؟
11. چگونه فایل‌های تغییرکرده در هر Commit را مشاهده می‌کنیم؟
12. گزینه `--graph` چه اطلاعاتی نمایش می‌دهد؟
13. چگونه تاریخچه تمام Branchهای محلی را مشاهده می‌کنیم؟
14. چرا تغییرات Commit نشده در `git log` نمایش داده نمی‌شوند؟
15. تفاوت Author و Committer چیست؟

## **22. جمع‌بندی**

در این فصل یاد گرفتیم که Git چگونه تاریخچه تغییرات پروژه را نگهداری می‌کند و چطور می‌توانیم این اطلاعات را بررسی کنیم.

مهم‌ترین دستورات این فصل:

- `git log` برای مشاهده تاریخچه
- `git log --oneline` برای مشاهده خلاصه Commitها
- `git show` برای بررسی جزئیات یک Commit
- `git diff` برای مقایسه تغییرات
- `git diff --staged` برای بررسی تغییرات Staged
- `git log --author` برای فیلتر بر اساس نویسنده
- `git log --since` برای فیلتر زمانی
- `git log --stat` برای مشاهده آمار تغییرات
- `git log --graph` برای مشاهده نمودار تاریخچه
- `git diff HEAD~1 HEAD` برای مقایسه Commitهای متوالی

**مفهوم اصلی فصل:** Git History به شما امکان می‌دهد مسیر توسعه پروژه را بررسی کنید، تغییرات گذشته را بشناسید و علت ایجاد مشکلات را بهتر پیدا کنید.

---