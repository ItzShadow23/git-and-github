# **فصل 10 - ذخیره موقت تغییرات در Git (Git Stash)**

## **1. مقدمه**

در فرایند توسعه نرم‌افزار، گاهی اوقات در حال انجام یک کار هستید، اما ناگهان لازم می‌شود کار دیگری را انجام دهید.

برای مثال:

- در حال توسعه یک قابلیت جدید هستید.
- هنوز تغییراتتان کامل نشده و نمی‌خواهید آن‌ها را Commit کنید.
- ناگهان باید به Branch دیگری بروید و یک Bug را برطرف کنید.
- پس از اتمام کار فوری، می‌خواهید به تغییرات قبلی خود برگردید.

در چنین شرایطی، دستور `git stash` به شما کمک می‌کند تغییرات ذخیره‌نشده را به‌صورت موقت کنار بگذارید و Working Directory را به وضعیت تمیز برگردانید.
**Git Stash** تغییرات را در یک فضای ذخیره‌سازی موقت نگه می‌دارد تا بتوانید بعداً آن‌ها را بازیابی کنید.
نکته مهم: Stash جایگزین Commit نیست؛ بلکه ابزاری برای نگهداری موقت تغییرات است.

## **2. Git Stash چیست؟**

به‌طور معمول، Git تغییرات شما را در سه بخش مدیریت می‌کند:

1. **Working Directory:** فایل‌هایی که در حال ویرایش آن‌ها هستید.
2. **Staging Area:** تغییراتی که با `git add` برای Commit آماده کرده‌اید.
3. **Repository:** تغییراتی که با Commit ذخیره شده‌اند.

فرض کنید وضعیت پروژه شما به این شکل است:

```
Repository
    |
    v
Working Directory
    |
    +-- Modified Files
    |
    +-- Staged Files
    |
    +-- Untracked Files
```

وقتی دستور `git stash` را اجرا می‌کنید، Git تغییرات فایل‌های Tracked را ذخیره می‌کند و Working Directory و Index را به وضعیت Commit فعلی (HEAD) بازمی‌گرداند.

به این ترتیب می‌توانید بدون Commit کردن تغییرات فعلی، کار دیگری انجام دهید.

### **تفاوت Stash و Commit**

|ویژگی|Git Stash|Git Commit|
|---|---|---|
|هدف|ذخیره موقت تغییرات|ثبت تغییرات در تاریخچه|
|ایجاد Commit در Branch|خیر|بله|
|بازگردانی تغییرات|با `apply` یا `pop`|با دستورات بازیابی یا تغییر تاریخچه|
|مناسب برای|کارهای نیمه‌تمام|تغییرات آماده ثبت|
|ماندگاری|تا زمان حذف Stash|بخشی از تاریخچه Repository|

## **3. ذخیره تغییرات با** `git stash`

ساده‌ترین روش ذخیره موقت تغییرات:

```
git stash
```

این دستور تغییرات فایل‌های Tracked را ذخیره می‌کند؛ چه تغییرات آن‌ها در Staging Area باشند و چه هنوز Staged نشده باشند.

### **مثال عملی**

ابتدا یک فایل موجود در پروژه را تغییر دهید:

```
<h1>Hello World</h1>
```

سپس وضعیت Git را بررسی کنید:

```
git status
```

خروجی احتمالی:

```
On branch main

Changes not staged for commit:
    modified: index.html
```

حالا تغییرات را ذخیره کنید:

```
git stash
```

خروجی احتمالی:

```
Saved working directory and index state WIP on main
```

پس از اجرای دستور، وضعیت Working Directory به آخرین Commit بازمی‌گردد.

برای بررسی:

```
git status
```

خروجی:

```
On branch main

nothing to commit, working tree clean
```

نکته مهم

دستور `git stash` به‌صورت پیش‌فرض فایل‌های Untracked را ذخیره نمی‌کند.

### **چه فایل‌هایی Stash می‌شوند؟**

|نوع فایل|ذخیره با `git stash`|
|---|---|
|Tracked و Modified|بله|
|Tracked و Staged|بله|
|Untracked|خیر|
|Ignored|خیر|

برای ذخیره فایل‌های Untracked نیز باید از گزینه `-u` استفاده کنید.


## **4. ذخیره فایل‌های Untracked با** `git stash -u`

فرض کنید یک فایل جدید ساخته‌اید:

```
index.html
style.css
script.js
```

فایل `script.js` هنوز به Git معرفی نشده است.

اگر دستور زیر را اجرا کنید:

```
git stash
```

فایل `script.js` در Stash قرار نمی‌گیرد.

برای ذخیره فایل‌های Untracked از دستور زیر استفاده کنید:

```
git stash -u
```

شکل کامل‌تر آن:

```
git stash --include-untracked
```

هر دو دستور عملکرد یکسانی دارند.

### **ذخیره فایل‌های Ignored نیز**

اگر بخواهید علاوه بر فایل‌های Tracked و Untracked، فایل‌های Ignored نیز ذخیره شوند، می‌توانید از گزینه `-a` استفاده کنید:

```
git stash -a
```

یا:

```
git stash --all
```

تفاوت گزینه‌ها:

|دستور|فایل‌های ذخیره‌شده|
|---|---|
|`git stash`|Tracked|
|`git stash -u`|Tracked + Untracked|
|`git stash -a`|Tracked + Untracked + Ignored|

توجه کنید که ذخیره فایل‌های Ignored ممکن است شامل فایل‌های حجیم یا خروجی‌های Build نیز باشد.

git-stash Documentation

## **5. ذخیره Stash همراه با پیام**

اگر چندین تغییر را در زمان‌های مختلف Stash کنید، ممکن است بعداً تشخیص اینکه هر Stash مربوط به چه کاری بوده دشوار شود.

برای حل این مشکل می‌توانید هنگام ذخیره Stash یک پیام مشخص کنید:

```
git stash push -m "WIP: homepage redesign"
```

ساختار دستور:

```
git stash push -m "message"
```

مثال‌های دیگر:

```
git stash push -m "WIP: login page"
git stash push -m "Fix: navbar responsive design"
git stash push -m "Feature: user authentication"
```

استفاده از پیام‌های واضح باعث می‌شود مدیریت Stashها ساده‌تر شود.

## **6. مشاهده لیست Stashها با** `git stash list`

هر بار که یک Stash جدید ایجاد می‌کنید، Git آن را در فهرست Stashها قرار می‌دهد.

برای مشاهده تمام Stashهای ذخیره‌شده:

```
git stash list
```

خروجی نمونه:

```
stash@{0}: On main: WIP: homepage redesign
stash@{1}: On main: WIP: login page
stash@{2}: WIP on main: Add new feature
```

### **مفهوم** `stash@{n}`

هر Stash یک شناسه در فهرست دارد.

- `stash@{0}` جدیدترین Stash است.
- `stash@{1}` Stash قبلی است.
- `stash@{2}` Stash قدیمی‌تر است.

هر بار که Stash جدیدی ایجاد می‌کنید، شماره Stashهای قبلی تغییر می‌کند.

برای مثال:

```
Before:
stash@{0}: Login
stash@{1}: Homepage

After creating a new stash:
stash@{0}: Dashboard
stash@{1}: Login
stash@{2}: Homepage
```

بنابراین بهتر است هنگام کار با چند Stash، ابتدا با `git stash list` وضعیت آن‌ها را بررسی کنید.

git-stash Documentation+1

## **7. مشاهده جزئیات Stash با** `git stash show`

برای مشاهده خلاصه تغییرات آخرین Stash:

```
git stash show
```

خروجی احتمالی:

```
src/index.html | 2 +-
1 file changed, 1 insertion(+), 1 deletion(-)
```

این خروجی نشان می‌دهد چه فایل‌هایی تغییر کرده‌اند و تعداد خطوط اضافه یا حذف‌شده چقدر است.

### **مشاهده جزئیات یک Stash مشخص**

```
git stash show stash@{1}
```

### **مشاهده تغییرات کامل با Diff**

برای مشاهده جزئیات کامل تغییرات:

```
git stash show -p
```

یا برای یک Stash مشخص:

```
git stash show -p stash@{1}
```

گزینه `-p` مخفف `--patch` است و تغییرات خط‌به‌خط را نمایش می‌دهد.

### **نمایش فایل‌های Untracked ذخیره‌شده**

برای مشاهده تغییرات مربوط به فایل‌های Untracked نیز می‌توانید از `-u` استفاده کنید:

```
git stash show -u -p
```

این دستور برای بررسی دقیق محتوای Stash بسیار کاربردی است.

git-stash Documentation+1

## **8. بازگردانی تغییرات با** `git stash apply`

برای بازیابی تغییرات ذخیره‌شده، می‌توانید از دستور زیر استفاده کنید:

```
git stash apply
```

این دستور جدیدترین Stash یعنی `stash@{0}` را بازیابی می‌کند.

نکته مهم: دستور `apply` پس از بازیابی، Stash را از فهرست حذف نمی‌کند.

### **مثال عملی**

فرض کنید قبلاً تغییرات زیر را ذخیره کرده‌اید:

```
git stash push -m "WIP: homepage redesign"
```

حالا می‌خواهید تغییرات را بازیابی کنید:

```
git stash apply
```

پس از اجرا، تغییرات دوباره به Working Directory شما بازمی‌گردند.

برای بررسی:

```
git status
```

خروجی احتمالی:

```
On branch main

Changes not staged for commit:
    modified: index.html
```

اگر دوباره دستور زیر را اجرا کنید:

```
git stash list
```

مشاهده می‌کنید که Stash همچنان در فهرست وجود دارد.

### **بازیابی یک Stash مشخص**

اگر چندین Stash داشته باشید، می‌توانید Stash موردنظر را مشخص کنید:

```
git stash apply stash@{1}
```

در این مثال، تغییرات مربوط به `stash@{1}` بازیابی می‌شوند.

**نکته:** اگر Stash شامل تغییرات Staging Area نیز باشد و بخواهید وضعیت Staged آن‌ها حفظ شود، می‌توانید از `--index` استفاده کنید:

```
git stash apply --index
```

بدون این گزینه، تغییرات بازیابی می‌شوند، اما لزوماً وضعیت قبلی آن‌ها در Staging Area حفظ نخواهد شد.

## **9. بازیابی و حذف هم‌زمان با** `git stash pop`

گاهی اوقات می‌خواهید تغییرات ذخیره‌شده را بازیابی کنید و دیگر نیازی به نگهداری Stash نداشته باشید.

برای این کار از دستور زیر استفاده کنید:

```
git stash pop
```

این دستور دو عملیات انجام می‌دهد:

1. تغییرات آخرین Stash را بازیابی می‌کند.
2. در صورت موفقیت، آن Stash را از فهرست حذف می‌کند.

### **مثال**

```
git stash pop
```

خروجی احتمالی:

```
On branch main

Changes not staged for commit:
    modified: index.html

Dropped refs/stash@{0}
```

### **تفاوت** `apply` **و** `pop`

|ویژگی|`git stash apply`|`git stash pop`|
|---|---|---|
|بازیابی تغییرات|بله|بله|
|حذف Stash|خیر|در صورت موفقیت، بله|
|امکان بازیابی مجدد از همان Stash|بله|پس از حذف، خیر|
|مناسب برای|بازیابی بدون حذف|بازیابی و پاک‌سازی|

پیشنهاد

اگر مطمئن نیستید که تغییرات به‌درستی بازیابی خواهند شد، ابتدا از `apply` استفاده کنید. پس از اطمینان از نتیجه، می‌توانید Stash را با `drop` حذف کنید.

نکته فنی: اگر `pop` به دلیل Conflict با شکست مواجه شود، Stash حذف نمی‌شود و باید Conflictها را برطرف کنید.

git-stash Documentation+1

## **10. حذف یک Stash با** `git stash drop`

اگر دیگر به یک Stash احتیاج ندارید، می‌توانید آن را حذف کنید.

برای حذف جدیدترین Stash:

```
git stash drop
```

برای حذف یک Stash مشخص:

```
git stash drop stash@{1}
```

خروجی احتمالی:

```
Dropped stash@{1}
```

توجه داشته باشید که حذف یک Stash به معنی حذف تغییرات آن از Working Directory نیست؛ بلکه فقط ورودی مربوط به آن را از فهرست Stashها حذف می‌کند.

## **11. حذف تمام Stashها با** `git stash clear`

اگر بخواهید تمام Stashهای ذخیره‌شده را حذف کنید:

```
git stash clear
```

این دستور تمام ورودی‌های Stash را حذف می‌کند.

هشدار

دستور `git stash clear` را با دقت اجرا کنید. پس از حذف، Stashها دیگر از طریق روش‌های معمول Git قابل بازیابی نیستند و ممکن است با Garbage Collection برای همیشه از بین بروند.

بنابراین قبل از اجرای این دستور، حتماً فهرست Stashها را بررسی کنید:

```
git stash list
```

git-stash Documentation

## **12. ایجاد Branch از یک Stash با** `git stash branch`

یکی از کاربردی‌ترین قابلیت‌های Stash، ایجاد یک Branch جدید بر اساس تغییرات ذخیره‌شده است.

فرض کنید:

- روی Branch به نام `main` کار می‌کردید.
- تغییرات زیادی ایجاد کردید.
- آن‌ها را Stash کردید.
- بعداً تغییرات زیادی در `main` ایجاد شده است.
- اکنون می‌خواهید تغییرات قدیمی را بازیابی کنید، اما احتمال دارد با Conflict مواجه شوید.

در این شرایط می‌توانید از دستور زیر استفاده کنید:

```
git stash branch new-feature
```

این دستور یک Branch جدید ایجاد می‌کند و تغییرات آخرین Stash را روی آن بازیابی می‌کند.

### **انتخاب Stash مشخص**

```
git stash branch new-feature stash@{1}
```

### **این دستور چه کارهایی انجام می‌دهد؟**

1. یک Branch جدید ایجاد می‌کند.
2. Branch را بر اساس Commitای که Stash در آن ایجاد شده بود، شروع می‌کند.
3. تغییرات Stash را بازیابی می‌کند.
4. در صورت موفقیت، Stash موردنظر را از فهرست حذف می‌کند.

### **مثال عملی**

```
git stash push -m "WIP: user authentication"

git stash list

git stash branch authentication-feature stash@{0}
```

اکنون Branch جدیدی به نام `authentication-feature` دارید که تغییرات ذخیره‌شده روی آن بازیابی شده‌اند.

این روش زمانی مفید است که تغییرات Branch فعلی نسبت به زمان ایجاد Stash بسیار زیاد شده باشند و بازیابی مستقیم با `apply` یا `pop` مشکل ایجاد کند.

git-stash Documentation

## **13. گزینه‌های تکمیلی Git Stash**

تا اینجا دستورات اصلی Stash را بررسی کردیم. در ادامه چند قابلیت پیشرفته‌تر را می‌بینیم.

### **13.1. نگهداری تغییرات Staged با** `--keep-index`

فرض کنید چند فایل را با `git add` وارد Staging Area کرده‌اید و می‌خواهید فقط تغییرات باقی‌مانده را Stash کنید.

از دستور زیر استفاده کنید:

```
git stash push --keep-index
```

شکل کوتاه:

```
git stash push -k
```

این گزینه تغییرات Staged را در Index نگه می‌دارد و تغییرات دیگر را Stash می‌کند.

مثال:

```
git add index.html

git stash push --keep-index
```

در این حالت تغییرات `index.html` که Staged شده‌اند، در Staging Area باقی می‌مانند.

### **13.2. ذخیره فقط تغییرات Staged با** `--staged`

اگر بخواهید فقط تغییرات Staged را در Stash ذخیره کنید:

```
git stash push --staged
```

شکل کوتاه:

```
git stash push -S
```

این قابلیت برای جدا کردن تغییرات مرتبط از تغییرات دیگر بسیار مفید است.

### **13.3. ذخیره انتخابی تغییرات با** `--patch`

گاهی نمی‌خواهید تمام تغییرات یک فایل را Stash کنید.

در این شرایط:

```
git stash push -p
```

Git تغییرات را به بخش‌های کوچک‌تری تقسیم می‌کند و از شما می‌پرسد کدام بخش‌ها ذخیره شوند.

گزینه‌های مهم در حالت Interactive:

|گزینه|عملکرد|
|---|---|
|`y`|ذخیره این بخش|
|`n`|رد کردن این بخش|
|`q`|خروج|
|`a`|ذخیره این بخش و تمام بخش‌های باقی‌مانده فایل|
|`d`|رد کردن این بخش و تمام بخش‌های باقی‌مانده فایل|

این قابلیت برای زمانی مناسب است که در یک فایل چند تغییر مستقل دارید.

### **13.4. Stash کردن فایل یا مسیر مشخص**

می‌توانید فقط تغییرات یک فایل مشخص را ذخیره کنید:

```
git stash push -m "Save index changes" -- index.html
```

یا چند فایل:

```
git stash push -m "Save frontend changes" -- index.html style.css
```

در این حالت فقط مسیرهای مشخص‌شده هدف دستور قرار می‌گیرند.

### **13.5. نمایش تنظیمات Stash**

Git اجازه می‌دهد تعیین کنید که آیا `git stash show` به‌صورت پیش‌فرض فایل‌های Untracked را هم در نظر بگیرد یا خیر.

برای فعال‌کردن این رفتار:

```
git config stash.showIncludeUntracked true
```

برای غیرفعال‌کردن:

```
git config stash.showIncludeUntracked false
```

git-stash Documentation

## **14. مدیریت Conflict هنگام بازیابی Stash**

گاهی اوقات هنگام اجرای `git stash apply` یا `git stash pop` با Conflict مواجه می‌شوید.
این اتفاق زمانی رخ می‌دهد که تغییرات موجود در Stash با تغییرات فعلی پروژه در یک بخش از فایل تداخل داشته باشند.

### **مثال**

فرض کنید هنگام ایجاد Stash، محتوای فایل به این شکل بوده است:

```
print("Hello World")
```

پس از Stash کردن، در Branch فعلی همان خط را به این شکل تغییر داده‌اید:

```
print("Welcome")
```

حالا اگر Stash را بازیابی کنید، Git ممکن است نتواند به‌صورت خودکار تصمیم بگیرد کدام تغییر باید باقی بماند.

### **مراحل حل Conflict**

ابتدا Stash را بازیابی کنید:

```
git stash apply
```

در صورت بروز Conflict، وضعیت را بررسی کنید:

```
git status
```

سپس فایل دارای Conflict را باز کنید.

ممکن است محتوای آن به شکل زیر باشد:

```
<<<<<<< Updated upstream
print("Welcome")
=======
print("Hello World")
>>>>>>> Stashed changes
```

مفهوم علامت‌ها:

- `<<<<<<<` شروع بخش اول Conflict
- `=======` جداکننده دو بخش
- `>>>>>>>` پایان بخش دوم Conflict

نسخه نهایی موردنظر را انتخاب و علامت‌های Conflict را حذف کنید.

برای مثال:

```
print("Welcome")
```

پس از حل Conflict، فایل را به Staging Area اضافه کنید:

```
git add file.py
```

سپس وضعیت را بررسی کنید:

```
git status
```

اگر از `git stash apply` استفاده کرده باشید، Stash همچنان باقی است. پس از اطمینان از بازیابی صحیح، می‌توانید آن را حذف کنید:

```
git stash drop stash@{0}
```

**نکته:** اگر از `git stash pop` استفاده کنید و بازیابی به Conflict برخورد کند، Git Stash را خودکار حذف نمی‌کند. پس از حل Conflict می‌توانید آن را به‌صورت دستی حذف کنید.

git-stash Documentation

## **15. نکات مهم و Best Practices**

برای استفاده حرفه‌ای از Git Stash به نکات زیر توجه کنید:

1. **از پیام‌های مشخص استفاده کنید.**
    به‌جای:
    
    ```
    git stash
    ```
    
    بهتر است بنویسید:
    
    ```
    git stash push -m "WIP: payment integration"
    ```
    
1. **Stash را برای نگهداری طولانی‌مدت استفاده نکنید.**
    اگر تغییرات شما مهم هستند، بهتر است آن‌ها را Commit کنید.
2. **قبل از بازیابی Stash وضعیت پروژه را بررسی کنید.**
    
    ```
    git status
    ```
    
3. **قبل از حذف Stashها فهرست را بررسی کنید.**
    
    ```
    git stash list
    ```
    
1. **در صورت تردید از** `apply` **استفاده کنید.**
    چون Stash را حذف نمی‌کند.
    
2. **برای فایل‌های Untracked از** `-u` **استفاده کنید.**
    در غیر این صورت فایل‌های جدید ذخیره نمی‌شوند.
3. **Stashها به‌صورت خودکار به Remote ارسال نمی‌شوند.**
    Stash را نباید با Commit یا Push اشتباه بگیرید.
4. **از** `clear` **با احتیاط استفاده کنید.**
    این دستور تمام Stashها را حذف می‌کند.

## **16. جدول مرجع دستورات Git Stash**

این جدول برای مرور سریع دستورات مهم فصل مناسب است.

|دستور|کاربرد|
|---|---|
|`git stash`|ذخیره تغییرات|
|`git stash push`|ذخیره تغییرات|
|`git stash -u`|ذخیره همراه با Untracked|
|`git stash -a`|ذخیره همراه با Ignored|
|`git stash push -m "msg"`|ذخیره همراه پیام|
|`git stash list`|مشاهده Stashها|
|`git stash show`|نمایش خلاصه تغییرات|
|`git stash show -p`|نمایش Diff کامل|
|`git stash apply`|بازیابی بدون حذف|
|`git stash apply stash@{1}`|بازیابی Stash مشخص|
|`git stash pop`|بازیابی و حذف|
|`git stash drop`|حذف یک Stash|
|`git stash clear`|حذف تمام Stashها|
|`git stash branch name`|ایجاد Branch از Stash|
|`git stash push -k`|نگهداری تغییرات Staged|
|`git stash push -S`|ذخیره فقط تغییرات Staged|
|`git stash push -p`|انتخاب بخش‌های موردنظر برای ذخیره|

## **17. واژه‌نامه فصل**

|اصطلاح|معنی|
|---|---|
|Stash|ذخیره موقت تغییرات|
|Stash Stack|فهرست Stashهای ذخیره‌شده|
|Working Directory|محیط کاری پروژه|
|Staging Area|محیط آماده‌سازی Commit|
|Tracked File|فایلی که Git آن را دنبال می‌کند|
|Untracked File|فایلی که هنوز تحت کنترل Git نیست|
|Ignored File|فایلی که توسط Git نادیده گرفته می‌شود|
|Apply|بازیابی تغییرات بدون حذف Stash|
|Pop|بازیابی و حذف Stash در صورت موفقیت|
|Drop|حذف یک Stash|
|Conflict|تداخل تغییرات|
|Patch|مجموعه‌ای از تغییرات|
|Index|ساختار داخلی Git برای مدیریت Staging Area|

## **18. تمرین‌های فصل**

تمرین‌ها را به‌ترتیب انجام دهید. سعی کنید قبل از مشاهده پاسخ‌ها، خودتان دستورات مناسب را پیدا کنید.

### **تمرین 1 - Stash ساده**

1. یک Repository جدید ایجاد کنید.
2. یک فایل به نام `index.html` بسازید.
3. داخل آن چند خط HTML بنویسید.
4. فایل را Commit کنید.
5. محتوای فایل را تغییر دهید.
6. تغییرات را با `git stash` ذخیره کنید.
7. با `git status` وضعیت پروژه را بررسی کنید.
8. تغییرات را با `git stash apply` بازیابی کنید.

**هدف:** درک عملکرد Stash و Apply.

### **تمرین 2 - ذخیره چند Stash**

1. فایل `index.html` را تغییر دهید.
2. تغییرات را با پیام `Homepage Update` ذخیره کنید.
3. فایل `style.css` را تغییر دهید.
4. تغییرات را با پیام `CSS Update` ذخیره کنید.
5. با `git stash list` فهرست Stashها را مشاهده کنید.
6. فقط Stash مربوط به `Homepage Update` را بازیابی کنید.

**هدف:** مدیریت چند Stash و انتخاب Stash مشخص.

### **تمرین 3 - فایل Untracked**

1. یک فایل جدید به نام `script.js` بسازید.
2. بدون اجرای `git add` دستور `git stash` را اجرا کنید.
3. بررسی کنید آیا فایل ذخیره شده است یا خیر.
4. فایل دیگری به نام `app.js` بسازید.
5. این بار از `git stash -u` استفاده کنید.
6. با `git stash list` Stashها را بررسی کنید.

**هدف:** شناخت تفاوت Tracked و Untracked.

### **تمرین 4 - Apply و Pop**

1. یک فایل را تغییر دهید.
2. تغییرات را Stash کنید.
3. با `git stash apply` آن‌ها را بازیابی کنید.
4. فهرست Stashها را بررسی کنید.
5. مجدداً تغییرات را به وضعیت تمیز برگردانید.
6. از `git stash pop` استفاده کنید.
7. دوباره فهرست Stashها را بررسی کنید.

**هدف:** شناخت تفاوت Apply و Pop.

### **تمرین 5 - Branch از Stash**

1. روی Branch `main` یک فایل را تغییر دهید.
2. تغییرات را با پیام مشخص Stash کنید.
3. یک Branch جدید به نام `feature-from-stash` ایجاد کنید.
4. با `git stash branch` تغییرات را روی Branch جدید بازیابی کنید.
5. وضعیت Branch و فایل‌ها را بررسی کنید.

**هدف:** یادگیری بازیابی تغییرات در Branch جدید.

## **19. پاسخ تمرین‌ها**

این بخش برای بررسی پاسخ‌هاست؛ ابتدا تمرین‌ها را مستقل انجام دهید.

### **پاسخ تمرین 1**

```
git init

git add index.html

git commit -m "Initial commit"
```

پس از تغییر فایل:

```
git stash

git status

git stash apply

git status
```

### **پاسخ تمرین 2**

```
git stash push -m "Homepage Update"

git stash push -m "CSS Update"

git stash list
```

برای بازیابی Stash مربوط به Homepage:

```
git stash apply stash@{1}
```

در این مثال فرض شده `Homepage Update` قدیمی‌تر از `CSS Update` است.

### **پاسخ تمرین 3**

```
git stash
```

فایل Untracked ذخیره نمی‌شود.

حالا:

```
git stash -u
```

این بار فایل‌های Untracked نیز ذخیره می‌شوند.

### **پاسخ تمرین 4**

```
git stash

git stash apply

git stash list
```

پس از بازگرداندن پروژه به وضعیت تمیز و ایجاد مجدد تغییرات موردنظر:

```
git stash

git stash pop

git stash list
```

### **پاسخ تمرین 5**

```
git stash push -m "Feature development"

git stash branch feature-from-stash
```

برای بررسی:

```
git branch

git status

git stash list
```

## **20. Mini Project - مدیریت کارهای نیمه‌تمام با Git Stash**

در این پروژه قرار است یک سناریوی واقعی توسعه نرم‌افزار را شبیه‌سازی کنید.

### **سناریو**

فرض کنید روی یک وب‌سایت کار می‌کنید و در حال توسعه صفحه ورود کاربران هستید.

فایل‌های پروژه:

```
Website/
│
├── index.html
├── style.css
└── script.js
```

در حین توسعه صفحه ورود، یک مشکل فوری در صفحه اصلی پیدا می‌کنید و باید آن را برطرف کنید.

### **مراحل پروژه**

**مرحله 1 - ایجاد Repository**

```
git init
```

فایل‌های پروژه را بسازید و اولین Commit را ثبت کنید:

```
git add .

git commit -m "Initial project"
```

**مرحله 2 - شروع توسعه صفحه ورود**

در فایل‌های پروژه تغییراتی ایجاد کنید.

```
git status
```

**مرحله 3 - ذخیره کار نیمه‌تمام**

```
git stash push -u -m "WIP: login page"
```

**مرحله 4 - ایجاد Branch برای رفع مشکل**

```
git switch -c bugfix-homepage
```

یک مشکل فرضی را برطرف کنید و تغییرات را Commit کنید:

```
git add .

git commit -m "Fix homepage bug"
```

**مرحله 5 - بازگشت به Branch اصلی**

```
git switch main
```

**مرحله 6 - بازیابی کار نیمه‌تمام**

```
git stash list

git stash apply stash@{0}
```

**مرحله 7 - تکمیل قابلیت ورود**

تغییرات را بررسی کنید، توسعه را ادامه دهید و در نهایت Commit کنید:

```
git add .

git commit -m "Add login page"
```

**مرحله 8 - پاک‌سازی Stash**

پس از اطمینان از اینکه تغییرات به‌درستی Commit شده‌اند:

```
git stash list

git stash drop stash@{0}
```

هدف پروژه

در پایان باید بتوانید بدون از دست دادن تغییرات نیمه‌تمام، بین کارهای مختلف جابه‌جا شوید و آن‌ها را در زمان مناسب بازیابی کنید.

## **21. سوالات مرور و مصاحبه**

1. Git Stash چیست و چه زمانی از آن استفاده می‌کنیم؟
2. تفاوت Git Stash و Git Commit چیست؟
3. دستور `git stash` چه فایل‌هایی را ذخیره می‌کند؟
4. چگونه فایل‌های Untracked را نیز Stash کنیم؟
5. تفاوت `git stash apply` و `git stash pop` چیست؟
6. مفهوم `stash@{0}` چیست؟
7. چگونه یک Stash مشخص را بازیابی کنیم؟
8. دستور `git stash drop` چه کاری انجام می‌دهد؟
9. تفاوت `git stash drop` و `git stash clear` چیست؟
10. چگونه از یک Stash یک Branch جدید بسازیم؟
11. در صورت ایجاد Conflict هنگام بازیابی Stash چه کاری باید انجام دهیم؟
12. آیا Stashها به‌صورت خودکار به GitHub ارسال می‌شوند؟
13. گزینه `--keep-index` چه کاربردی دارد؟
14. گزینه `--patch` چه امکانی در اختیار ما قرار می‌دهد؟

## **22. جمع‌بندی**

در این فصل با یکی از ابزارهای کاربردی Git برای مدیریت تغییرات موقت آشنا شدیم.

مهم‌ترین دستورات این فصل:

- `git stash` برای ذخیره موقت تغییرات
- `git stash -u` برای ذخیره فایل‌های Untracked
- `git stash push -m` برای ذخیره همراه پیام
- `git stash list` برای مشاهده Stashها
- `git stash show -p` برای مشاهده جزئیات تغییرات
- `git stash apply` برای بازیابی بدون حذف
- `git stash pop` برای بازیابی و حذف
- `git stash drop` برای حذف یک Stash
- `git stash clear` برای حذف تمام Stashها
- `git stash branch` برای ایجاد Branch از Stash

**مفهوم اصلی این فصل:** با Git Stash می‌توانید تغییرات نیمه‌تمام را موقتاً کنار بگذارید، بدون اینکه مجبور باشید آن‌ها را Commit کنید.

---