# **فصل 7 - ثبت تغییرات در Git (Git Commit)**

## **1. مقدمه**

بعد از اینکه تغییرات فایل‌ها را با دستور `git add` وارد محیط Staging کردیم، نوبت به ثبت آن‌ها در تاریخچه Repository می‌رسد.
در Git، این عملیات با دستور `git commit` انجام می‌شود.

**Commit** یک Snapshot از وضعیت فایل‌های آماده‌شده در Staging Area است. هر Commit اطلاعاتی مانند موارد زیر را ذخیره می‌کند:

- تغییراتی که قرار است ثبت شوند.
- پیام توضیحی Commit یا همان Commit Message.
- نام نویسنده و اطلاعات هویتی او.
- تاریخ و زمان ثبت.
- یک شناسه منحصربه‌فرد به نام Commit Hash.

به بیان ساده، Commit به Git می‌گوید:

«این مجموعه از تغییرات را به‌عنوان یک نقطه مشخص در تاریخچه پروژه ذخیره کن.»

نکته مهم: Commit به‌تنهایی تغییرات را به GitHub ارسال نمی‌کند. Commit در Repository محلی ذخیره می‌شود و برای ارسال آن به Repository راه دور، بعداً از دستور `git push` استفاده خواهیم کرد.

git-commit Documentation+1

## **2. جایگاه Commit در چرخه کاری Git**

چرخه اصلی ثبت تغییرات در Git به این شکل است:

**Working Directory**

ایجاد یا ویرایش فایل‌ها

git add

**Staging Area**

انتخاب تغییراتی که باید ثبت شوند

git commit

**Local Repository**

ثبت Snapshot در تاریخچه پروژه

git push

**Remote Repository (GitHub)**

ارسال Commit به Repository راه دور

هر مرحله وظیفه جداگانه‌ای دارد:

|دستور|وظیفه|
|---|---|
|`git add`|آماده‌سازی تغییرات|
|`git commit`|ثبت تغییرات در تاریخچه محلی|
|`git push`|ارسال Commitها به Repository راه دور|

## **3. دستور** `git commit`

### **Syntax**

```
git commit -m "Commit message"
```

اجزای دستور:

- `git`: اجرای Git.
- `commit`: ثبت تغییرات آماده‌شده.
- `-m`: مشخص کردن پیام Commit.
- `"Commit message"`: توضیح کوتاه درباره تغییرات.

### **مثال ساده**

فرض کنیم فایل `index.html` را ویرایش کرده‌ایم و می‌خواهیم تغییرات آن را ثبت کنیم:

```
git add index.html
git commit -m "Add homepage title"
```

در این مثال:

1. دستور `git add` فایل را وارد Staging Area می‌کند.
2. دستور `git commit` تغییرات آماده‌شده را ثبت می‌کند.
3. پیام `Add homepage title` توضیح می‌دهد که چه تغییری انجام شده است.

نمونه خروجی:

```
[main a1b2c3d] Add homepage title
 1 file changed, 1 insertion(+)
```

توضیح خروجی:

- `main`: نام Branch فعلی.
- `a1b2c3d`: بخشی از Commit Hash.
- `Add homepage title`: پیام Commit.
- `1 file changed`: یک فایل تغییر کرده است.
- `1 insertion(+)`: یک خط اضافه شده است.

شناسه و خروجی بالا صرفاً نمونه آموزشی هستند.

## **4. ثبت تغییرات بدون** `-m`

استفاده از `-m` برای پیام‌های کوتاه و ساده مناسب است؛ اما گاهی لازم است توضیحات بیشتری درباره تغییرات بنویسیم.

در این شرایط می‌توانیم دستور زیر را اجرا کنیم:

```
git commit
```

با اجرای این دستور، ویرایشگر پیش‌فرض Git باز می‌شود و می‌توانیم پیام Commit را در آن بنویسیم.

ساختار پیشنهادی پیام چندخطی:

```
Add navigation menu

Add a navigation menu to the homepage.
Include links to the Home, About, and Contact pages.
```

در این ساختار:

- خط اول: خلاصه تغییرات.
- خط دوم: یک خط خالی برای جدا کردن عنوان از توضیحات.
- خطوط بعدی: توضیحات تکمیلی.

برای ذخیره و خروج، روش کار به ویرایشگر پیش‌فرض شما بستگی دارد. برای مثال، در Vim می‌توانید پس از نوشتن پیام، `Esc` و سپس `:wq` را وارد کنید.

## **5. اصول نوشتن Commit Message**

Commit Message یکی از بخش‌های مهم مدیریت پروژه است. وقتی تعداد Commitها زیاد می‌شود، پیام‌های مناسب کمک می‌کنند تاریخچه پروژه را سریع‌تر درک کنیم.

### **5.1. کوتاه و واضح بنویسید**

پیام باید نشان دهد چه تغییری انجام شده است.

نامناسب:

```
Update
```

مناسب:

```
Add contact form to homepage
```

### **5.2. از فعل امری استفاده کنید**

بهتر است پیام را به شکل یک دستور یا درخواست بیان کنید.

|نامناسب|مناسب|
|---|---|
|`Added login page`|`Add login page`|
|`Fixed navbar bug`|`Fix navbar bug`|
|`Updated README`|`Update README`|
|`Removed old files`|`Remove old files`|

منظور از فعل امری این است که پیام به شکل «انجام بده» نوشته شود، نه «انجام دادم».

### **5.3. عنوان را کوتاه نگه دارید**

یک قاعده رایج این است که خط اول پیام حدود 50 کاراکتر یا کمتر باشد. این یک استاندارد پیشنهادی است، نه محدودیت اجباری Git.

### **5.4. دلیل تغییر را توضیح دهید**

اگر تغییر پیچیده است، فقط نگویید چه چیزی را تغییر داده‌اید؛ دلیل آن را هم توضیح دهید.

```
Improve form validation

Validate email addresses before submitting the form.
Show an error message when the email format is invalid.
```

### **5.5. هر Commit را به یک هدف مشخص اختصاص دهید**

بهتر است تغییرات نامرتبط را در یک Commit قرار ندهید.

مثلاً این دو کار بهتر است در دو Commit جداگانه ثبت شوند:

```
Add user login form
```

```
Update footer styles
```

این کار باعث می‌شود بررسی، بازبینی و بازگردانی تغییرات ساده‌تر شود.

## **6. ثبت تمام تغییرات فایل‌های Track شده با** `-a`

یکی از گزینه‌های کاربردی دستور `git commit`، استفاده از `-a` است.

در حالت معمول باید ابتدا فایل را Stage کنیم:

```
git add index.html
git commit -m "Update homepage"
```

اما اگر فایل از قبل توسط Git شناخته شده باشد، می‌توانیم این دو مرحله را با یک دستور انجام دهیم:

```
git commit -a -m "Update homepage"
```

گزینه `-a` به Git می‌گوید تغییرات فایل‌های Track شده را به‌صورت خودکار Stage کند و سپس Commit را انجام دهد.

### **6.1. چه فایل‌هایی با** `-a` **ثبت می‌شوند؟**

|وضعیت فایل|با `git commit -a`|
|---|---|
|فایل Track شده و ویرایش‌شده|ثبت می‌شود|
|فایل Track شده و حذف‌شده|حذف ثبت می‌شود|
|فایل جدید و Untracked|ثبت نمی‌شود|
|فایل بدون تغییر|تغییری برای ثبت ندارد|

### **6.2. مثال**

فرض کنیم فایل `index.html` قبلاً در Repository ثبت شده است و اکنون آن را تغییر داده‌ایم.

```
git status
```

خروجی نمونه:

```
On branch main

Changes not staged for commit:
  modified: index.html
```

حالا دستور زیر را اجرا می‌کنیم:

```
git commit -a -m "Update homepage title"
```

Git تغییرات فایل Track شده را Stage کرده و Commit را انجام می‌دهد.

### **6.3. محدودیت مهم** `-a`

فرض کنیم یک فایل جدید با نام `about.html` ساخته‌ایم:

```
git status
```

خروجی:

```
Untracked files:
  about.html
```

اگر دستور زیر را اجرا کنیم:

```
git commit -a -m "Add about page"
```

فایل جدید ثبت نمی‌شود؛ چون هنوز توسط Git Track نشده است.

ابتدا باید آن را اضافه کنیم:

```
git add about.html
git commit -m "Add about page"
```

**نکته:** استفاده از `-a` می‌تواند تغییرات ناخواسته فایل‌های Track شده را نیز وارد Commit کند. قبل از استفاده، وضعیت Repository را بررسی کنید.

W3Schools+1

## **7. مشاهده تاریخچه Commitها با** `git log`

بعد از ثبت چند Commit، ممکن است بخواهیم تاریخچه تغییرات پروژه را مشاهده کنیم.

برای این کار از دستور زیر استفاده می‌کنیم:

```
git log
```

این دستور اطلاعات Commitها را نمایش می‌دهد.

نمونه خروجی:

```
commit dceae35c9d24836eb69ce58671132960f2b0576e
Author: Developer <dev@example.com>
Date:   Wed Dec 11 10:00:00 2026 +0000

    Update homepage title

commit 712c39a18de4a88c3ea87acf90c6246a69009bf6
Author: Developer <dev@example.com>
Date:   Wed Dec 11 09:30:00 2026 +0000

    Add homepage
```

اطلاعات نمایش داده‌شده:

- `commit`: شناسه Commit.
- `Author`: اطلاعات نویسنده.
- `Date`: تاریخ و زمان ثبت.
- متن پایین: Commit Message.

### **7.1. نمایش خلاصه تاریخچه با** `--oneline`

اگر فقط شناسه کوتاه و پیام Commitها را نیاز داشته باشیم:

```
git log --oneline
```

نمونه خروجی:

```
dceae35 Update homepage title
712c39a Add homepage
```

این روش برای مشاهده سریع تاریخچه بسیار کاربردی است.

### **7.2. نمایش فایل‌های تغییرکرده با** `--stat`

برای مشاهده خلاصه فایل‌هایی که در هر Commit تغییر کرده‌اند:

```
git log --stat
```

نمونه خروجی:

```
commit dceae35
    Update homepage title

 index.html | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

این دستور خلاصه‌ای از تغییرات هر Commit را نمایش می‌دهد؛ اما محتوای کامل تغییرات را نشان نمی‌دهد.

### **7.3. محدود کردن تعداد Commitهای نمایش‌داده‌شده**

با استفاده از `-n` می‌توان تعداد Commitهای نمایش‌داده‌شده را محدود کرد:

```
git log -n 3
```

این دستور 3 Commit اخیر را نمایش می‌دهد.

همچنین می‌توان آن را با `--oneline` ترکیب کرد:

```
git log --oneline -n 5
```

## **8. بررسی جزئیات یک Commit با** `git show`

برای مشاهده جزئیات یک Commit مشخص از دستور زیر استفاده می‌کنیم:

```
git show <commit-hash>
```

مثال:

```
git show dceae35
```

این دستور اطلاعاتی مانند موارد زیر را نمایش می‌دهد:

- شناسه Commit
- نویسنده
- تاریخ
- پیام Commit
- تغییرات فایل‌ها

برای مشاهده آخرین Commit نیز می‌توانیم از این دستور استفاده کنیم:

```
git show HEAD
```

`HEAD` معمولاً به آخرین Commit در Branch فعلی اشاره می‌کند.

تفاوت دو دستور:

|دستور|کاربرد|
|---|---|
|`git log`|مشاهده تاریخچه Commitها|
|`git show`|مشاهده جزئیات یک Commit|

## **9. اصلاح آخرین Commit با** `--amend`

گاهی ممکن است پس از ثبت Commit متوجه شویم:

- پیام Commit اشتباه است.
- یک فایل را فراموش کرده‌ایم.
- تغییر کوچکی باید به همان Commit اضافه شود.

برای اصلاح آخرین Commit از `--amend` استفاده می‌کنیم.

### **9.1. اصلاح پیام آخرین Commit**

```
git commit --amend -m "Update homepage layout"
```

این دستور آخرین Commit را با پیام جدید جایگزین می‌کند.

### **9.2. اضافه کردن فایل فراموش‌شده به آخرین Commit**

فرض کنیم فایل `style.css` را فراموش کرده‌ایم.

ابتدا آن را Stage می‌کنیم:

```
git add style.css
```

سپس:

```
git commit --amend --no-edit
```

گزینه `--no-edit` باعث می‌شود پیام قبلی حفظ شود و ویرایشگر پیام باز نشود.

### **9.3. نکته مهم درباره** `--amend`

`--amend` یک Commit جدید با محتوای اصلاح‌شده ایجاد می‌کند و Commit قبلی را در تاریخچه فعلی Branch جایگزین می‌کند. بنابراین Hash آن تغییر می‌کند.

هشدار

اگر Commit قبلی را قبلاً با `git push` به GitHub ارسال کرده‌اید و افراد دیگری نیز از آن استفاده می‌کنند، اصلاح آن با `--amend` می‌تواند تاریخچه مشترک را دچار مشکل کند.

در پروژه‌های مشترک، پیش از بازنویسی تاریخچه منتشرشده، باید هماهنگی لازم انجام شود. برای Commitهای منتشرشده معمولاً ایجاد یک Commit جدید یا استفاده از `git revert` گزینه امن‌تری است.

git-commit Documentation+1

## **10. ایجاد Commit خالی با** `--allow-empty`

در حالت عادی Git اجازه نمی‌دهد بدون وجود تغییر، Commit معمولی ایجاد کنیم.

اما گاهی ممکن است بخواهیم یک Commit بدون تغییر فایل‌ها بسازیم؛ برای مثال، برای علامت‌گذاری یک رویداد در تاریخچه یا اجرای یک فرآیند خودکار.

برای این کار:

```
git commit --allow-empty -m "Start deployment"
```

این دستور یک Commit بدون تغییر محتوای فایل‌ها ایجاد می‌کند.

استفاده از این گزینه در کارهای روزمره ضروری نیست، اما شناخت آن مفید است.

## **11. بررسی تغییرات قبل از Commit**

قبل از ثبت تغییرات بهتر است مطمئن شویم دقیقاً چه چیزی قرار است وارد Commit شود.

برای این کار از چند دستور استفاده می‌کنیم:

|دستور|کاربرد|
|---|---|
|`git status`|بررسی وضعیت فایل‌ها|
|`git diff`|مشاهده تغییرات Stage نشده|
|`git diff --staged`|مشاهده تغییرات آماده ثبت|
|`git diff --cached`|معادل `git diff --staged`|
|`git log --oneline`|مشاهده تاریخچه خلاصه|

### **یک گردش کار پیشنهادی**

```
git status
git add .
git diff --staged
git commit -m "Update project files"
git log --oneline
```

در این فرآیند:

1. وضعیت فایل‌ها را بررسی می‌کنیم.
2. تغییرات را Stage می‌کنیم.
3. محتوای آماده ثبت را بررسی می‌کنیم.
4. Commit را انجام می‌دهیم.
5. تاریخچه را بررسی می‌کنیم.

## **12. تفاوت Commit و Push**

این دو مفهوم بسیار مهم‌اند و نباید با یکدیگر اشتباه گرفته شوند.

|ویژگی|Commit|Push|
|---|---|---|
|هدف|ثبت تغییرات|ارسال Commitها|
|محل انجام|Repository محلی|ارتباط با Repository راه دور|
|نیاز به اینترنت|خیر|معمولاً بله|
|ایجاد تاریخچه|بله|خیر، Commitهای موجود را منتقل می‌کند|
|دستور|`git commit`|`git push`|

مثال:

```
git add .
git commit -m "Add contact page"
```

تا این مرحله، تغییرات فقط در Repository محلی ثبت شده‌اند.

برای ارسال آن‌ها به GitHub، باید از دستور `git push` استفاده کنیم؛ البته به شرطی که Remote و Branch مربوطه تنظیم شده باشند.

## **13. بررسی خطاهای رایج**

### **خطای 1: اجرای Commit بدون Stage کردن تغییرات**

```
git commit -m "Update homepage"
```

اگر تغییری در Staging Area وجود نداشته باشد، Git معمولاً پیامی مانند زیر نمایش می‌دهد:

```
nothing to commit, working tree clean
```

راه‌حل:

```
git add .
git commit -m "Update homepage"
```

### **خطای 2: فراموش کردن فایل جدید**

اگر فایل جدیدی ساخته‌اید، `git commit -a` آن را ثبت نمی‌کند.

راه‌حل:

```
git add new-file.html
git commit -m "Add new file"
```

### **خطای 3: پیام نامناسب**

پیام‌هایی مانند موارد زیر اطلاعات مفیدی درباره تغییرات ارائه نمی‌کنند:

```
Update
Changes
Fix
Test
```

بهتر است پیام دقیق‌تری بنویسید:

```
Fix login form validation
```

### **خطای 4: ثبت تغییرات اشتباه**

ممکن است چند فایل را Stage کرده باشید، درحالی‌که فقط قصد ثبت بعضی از آن‌ها را دارید.

ابتدا بررسی کنید:

```
git status
git diff --staged
```

اگر فایلی را اشتباهی Stage کرده‌اید:

```
git restore --staged file.txt
```

این دستور فایل را از Staging خارج می‌کند، اما تغییرات آن را در Working Directory نگه می‌دارد.

### **خطای 5: مشکل اطلاعات هویتی**

Git برای ثبت Commit به اطلاعات نویسنده نیاز دارد.

اگر اطلاعات هویتی تنظیم نشده باشد، ممکن است با خطایی درباره `user.name` یا `user.email` روبه‌رو شوید.

برای تنظیم اطلاعات:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

برای بررسی تنظیمات:

```
git config --global --list
```

این تنظیمات در سطح کاربر اعمال می‌شوند. اگر برای Repository خاصی تنظیمات جداگانه تعریف کنید، تنظیمات محلی آن Repository اولویت خواهند داشت.

## **14. نکات تکمیلی و حرفه‌ای (Beyond the Source)**

### **14.1. Commit یک Snapshot است، نه صرفاً ذخیره یک فایل**

Commit وضعیت فایل‌های موجود در Index یا همان Staging Area را ثبت می‌کند.

به همین دلیل ممکن است یک فایل را تغییر دهید، Stage کنید، دوباره تغییر دهید و سپس Commit کنید.

مثال:

```
git add index.html
```

حالا فایل را دوباره ویرایش می‌کنیم؛ اما هنوز دستور `git add` را تکرار نکرده‌ایم.

در این شرایط Commit فقط نسخه‌ای را ثبت می‌کند که هنگام آخرین `git add` وارد Index شده است. تغییرات بعدی همچنان در Working Directory باقی می‌مانند.

برای ثبت آن تغییرات نیز باید دوباره Stage کنیم:

```
git add index.html
git commit -m "Update homepage"
```

### **14.2. Commit Hash چیست؟**

هر Commit یک شناسه منحصربه‌فرد دارد که به آن Commit Hash گفته می‌شود.

برای مثال:

```
dceae35c9d24836eb69ce58671132960f2b0576e
```

این شناسه برای مواردی مانند زیر کاربرد دارد:

- بررسی یک Commit مشخص.
- مقایسه نسخه‌های پروژه.
- بازگردانی یا اصلاح تاریخچه.
- شناسایی دقیق یک نقطه از تاریخچه.

در بسیاری از دستورات می‌توان از Hash کوتاه استفاده کرد؛ به شرطی که در Repository مبهم نباشد.

### **14.3.** `HEAD` **چیست؟**

`HEAD` یک اشاره‌گر است که معمولاً Commit فعلی Branch را مشخص می‌کند.

برای مشاهده Commit فعلی:

```
git show HEAD
```

برای مشاهده Hash آن:

```
git rev-parse HEAD
```

### **14.4. تفاوت** `git commit` **و** `git commit -a`

```
git commit -m "Update files"
```

این دستور فقط تغییرات موجود در Staging Area را ثبت می‌کند.

اما:

```
git commit -a -m "Update files"
```

تغییرات فایل‌های Track شده را به‌صورت خودکار Stage و Commit می‌کند.

بنابراین `-a` جایگزین کامل `git add` نیست؛ فایل‌های جدید همچنان به `git add` نیاز دارند.

### **14.5. Commitهای کوچک و هدفمند**

در پروژه‌های حرفه‌ای بهتر است Commitها کوچک و مرتبط باشند.

مثلاً به جای یک Commit بزرگ:

```
Update website
```

از چند Commit مشخص استفاده کنید:

```
Add navigation menu
Fix homepage layout
Add contact form
Update README
```

این روش باعث می‌شود تاریخچه پروژه قابل فهم‌تر و مدیریت تغییرات آسان‌تر شود.

## **15. واژه‌نامه فصل**

|اصطلاح|معنی|
|---|---|
|Commit|ثبت یک Snapshot در تاریخچه|
|Commit Message|پیام توضیحی Commit|
|Commit Hash|شناسه منحصربه‌فرد Commit|
|Snapshot|تصویری از وضعیت فایل‌ها در یک لحظه|
|Staging Area|محیط آماده‌سازی تغییرات|
|Tracked File|فایلی که Git آن را دنبال می‌کند|
|Untracked File|فایلی که هنوز توسط Git دنبال نمی‌شود|
|Commit History|تاریخچه Commitها|
|Author|نویسنده Commit|
|HEAD|اشاره‌گر به Commit فعلی|
|Amend|اصلاح آخرین Commit|
|Empty Commit|Commit بدون تغییر فایل‌ها|
|Remote Repository|مخزن راه دور مانند GitHub|

## **16. تمرین‌ها**

تمرین‌ها را ابتدا بدون مشاهده پاسخ‌ها حل کنید.

### **تمرین 1: اولین Commit**

یک Repository جدید بسازید و مراحل زیر را انجام دهید:

1. یک فایل با نام `index.html` ایجاد کنید.
2. یک عنوان HTML داخل آن قرار دهید.
3. فایل را Stage کنید.
4. یک Commit با پیام مناسب بسازید.
5. تاریخچه را بررسی کنید.

### **تمرین 2: ثبت چند فایل**

در Repository خود 3 فایل ایجاد کنید:

- `index.html`
- `style.css`
- `script.js`

هر 3 فایل را Stage کرده و با یک Commit ثبت کنید.

### **تمرین 3: استفاده از** `-a`

1. یک فایل Track شده را تغییر دهید.
2. با دستور `git commit -a -m "..."` تغییرات آن را ثبت کنید.
3. یک فایل جدید بسازید.
4. دوباره `git commit -a` را اجرا کنید.
5. بررسی کنید چرا فایل جدید ثبت نشده است.
6. فایل جدید را با `git add` اضافه و Commit کنید.

### **تمرین 4: بررسی تاریخچه**

حداقل 3 Commit ایجاد کنید و سپس دستورات زیر را اجرا کنید:

```
git log
git log --oneline
git log --stat
git show HEAD
```

خروجی هر دستور را بررسی کنید و تفاوت آن‌ها را توضیح دهید.

### **تمرین 5: اصلاح Commit**

1. یک Commit ایجاد کنید.
2. پیام آن را با `--amend` تغییر دهید.
3. یک فایل دیگر Stage کنید.
4. با `--amend --no-edit` فایل را به آخرین Commit اضافه کنید.
5. با `git log` تاریخچه را بررسی کنید.

## **17. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git init

echo "<h1>Hello Git</h1>" > index.html

git add index.html
git commit -m "Add homepage"

git log --oneline
```

### **پاسخ تمرین 2**

```
git init

touch index.html style.css script.js

git add index.html style.css script.js

git commit -m "Add initial project files"
```

### **پاسخ تمرین 3**

```
echo "<h1>Updated</h1>" > index.html

git commit -a -m "Update homepage"
```

حالا یک فایل جدید بسازید:

```
touch about.html
```

اجرای دستور زیر فایل جدید را ثبت نمی‌کند:

```
git commit -a -m "Add about page"
```

برای ثبت فایل:

```
git add about.html
git commit -m "Add about page"
```

### **پاسخ تمرین 4**

```
git log
```

نمایش کامل تاریخچه.

```
git log --oneline
```

نمایش خلاصه تاریخچه.

```
git log --stat
```

نمایش خلاصه فایل‌های تغییرکرده.

```
git show HEAD
```

نمایش جزئیات آخرین Commit.

### **پاسخ تمرین 5**

```
git add index.html
git commit -m "Initial homepage"
```

اصلاح پیام:

```
git commit --amend -m "Add homepage"
```

اضافه کردن فایل جدید به همان Commit:

```
git add style.css
git commit --amend --no-edit
```

بررسی تاریخچه:

```
git log --oneline
```

## **18. Mini Project - مدیریت تاریخچه یک وب‌سایت ساده**

پروژه عملی

هدف این پروژه، تمرین چرخه کامل Stage و Commit و مدیریت تاریخچه است.

### **ساختار پروژه**

```
MyWebsite/
│
├── index.html
├── about.html
├── style.css
└── script.js
```

### **مرحله 1: ایجاد Repository**

```
mkdir MyWebsite
cd MyWebsite

git init
```

### **مرحله 2: ایجاد فایل‌ها**

```
touch index.html about.html style.css script.js
```

### **مرحله 3: اضافه کردن محتوای اولیه**

در فایل `index.html`:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

### **مرحله 4: اولین Commit**

```
git add index.html
git commit -m "Add homepage"
```

### **مرحله 5: اضافه کردن استایل**

در فایل `style.css`:

```
body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

h1 {
    color: #333;
}
```

ثبت تغییرات:

```
git add style.css
git commit -m "Add homepage styles"
```

### **مرحله 6: اضافه کردن صفحه About**

در فایل `about.html`:

```
<!DOCTYPE html>
<html>
<head>
    <title>About</title>
</head>
<body>
    <h1>About Us</h1>
    <p>This is our website.</p>
</body>
</html>
```

ثبت تغییرات:

```
git add about.html
git commit -m "Add about page"
```

### **مرحله 7: بررسی تاریخچه**

```
git log --oneline
```

### **مرحله 8: بررسی آخرین Commit**

```
git show HEAD
```

### **مرحله 9: ایجاد یک تغییر جدید**

فایل `index.html` را تغییر دهید و سپس:

```
git add index.html
git diff --staged
git commit -m "Update homepage content"
```

### **مرحله 10: بررسی وضعیت نهایی**

```
git status
```

اگر همه تغییرات ثبت شده باشند، خروجی باید مشابه زیر باشد:

```
On branch main
nothing to commit, working tree clean
```

**نتیجه پروژه:** شما یک Repository با چند Commit هدفمند ساخته‌اید و می‌توانید تاریخچه و جزئیات تغییرات آن را بررسی کنید.

## **19. سوالات مرور و مصاحبه**

1. Commit در Git چیست و چه اطلاعاتی ذخیره می‌کند؟
2. تفاوت `git commit` و `git push` چیست؟
3. دستور `git commit -a` چه کاری انجام می‌دهد و چه محدودیتی دارد؟
4. تفاوت `git log` و `git show` چیست؟
5. گزینه `--amend` چه کاربردی دارد و چرا استفاده از آن برای Commitهای منتشرشده باید با احتیاط باشد؟
6. Commit Hash چیست؟
7. چرا بهتر است هر Commit یک هدف مشخص داشته باشد؟
8. تفاوت `git commit -m "message"` با اجرای ساده `git commit` چیست؟

## **20. جمع‌بندی**

در این فصل یاد گرفتیم که چگونه تغییرات آماده‌شده در Staging Area را با `git commit` در تاریخچه Repository ثبت کنیم.

دستورات اصلی این فصل:

|دستور|کاربرد|
|---|---|
|`git commit -m "message"`|ثبت تغییرات Stage شده|
|`git commit`|ثبت تغییرات با ویرایشگر پیام|
|`git commit -a -m "message"`|ثبت تغییرات فایل‌های Track شده|
|`git log`|مشاهده تاریخچه|
|`git log --oneline`|مشاهده خلاصه تاریخچه|
|`git log --stat`|مشاهده خلاصه فایل‌های تغییرکرده|
|`git show HEAD`|مشاهده جزئیات آخرین Commit|
|`git commit --amend`|اصلاح آخرین Commit|
|`git commit --allow-empty`|ایجاد Commit بدون تغییر فایل‌ها|

مهم‌ترین نکته این فصل:

`git add` **تغییرات را برای ثبت آماده می‌کند و** `git commit` **آن تغییرات را در تاریخچه محلی Repository ذخیره می‌کند.**

---