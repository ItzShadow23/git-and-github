# **📥 فصل 6 - محیط آماده‌سازی تغییرات در Git (Git Staging Environment)**

## **1. مقدمه**

در فصل‌های قبل یاد گرفتیم چگونه یک Repository ایجاد کنیم، فایل‌های جدید بسازیم و وضعیت آن‌ها را با `git status` بررسی کنیم.
حالا می‌خواهیم با یکی از مهم‌ترین مفاهیم Git آشنا شویم: **Staging Area**.
در Git، هر تغییری که در پروژه ایجاد می‌کنیم، لزوماً نباید در Commit بعدی ثبت شود. ممکن است چند فایل را تغییر داده باشیم، اما فقط بخواهیم بعضی از آن‌ها را در نسخه بعدی پروژه قرار دهیم.
Staging Area دقیقاً برای همین کار طراحی شده است.

در این فصل یاد می‌گیریم:

- Staging Area چیست و چه کاربردی دارد.
- چگونه یک فایل را با `git add` آماده Commit کنیم.
- چگونه چند فایل را هم‌زمان Stage کنیم.
- تفاوت `git add .`، `git add -A` و `git add --all` چیست.
- چگونه فایل‌های Stage شده را بررسی کنیم.
- چگونه یک فایل را از Staging Area خارج کنیم.
- چگونه وضعیت فایل‌ها را در مراحل مختلف بررسی کنیم.

## **2. Staging Area چیست؟**

Staging Area یا Staging Environment یک فضای آماده‌سازی در Git است.
این فضا به ما اجازه می‌دهد مشخص کنیم کدام تغییرات باید در Commit بعدی ثبت شوند.

برای درک بهتر، فرض کن در پروژه خود 3 فایل داریم:

```
myproject/
│
├── index.html
├── style.css
├── script.js
│
└── .git/
```

فرض کن هر 3 فایل را تغییر داده‌ای، اما فقط می‌خواهی تغییرات `index.html` و `style.css` در Commit بعدی ثبت شوند.
در این شرایط می‌توانی فقط همین 2 فایل را Stage کنی.
به این ترتیب، تغییرات `script.js` در Commit بعدی قرار نمی‌گیرند.

### **2.1. چرا به Staging Area نیاز داریم؟**

بدون Staging Area، انتخاب دقیق تغییراتی که باید در هر Commit ثبت شوند دشوارتر می‌شد.

Staging Area به ما کمک می‌کند:

- تغییرات را قبل از Commit بررسی کنیم.
- فقط فایل‌های موردنظر را انتخاب کنیم.
- تغییرات مرتبط را در یک Commit قرار دهیم.
- از ثبت تصادفی فایل‌های غیرمرتبط جلوگیری کنیم.
- کنترل بیشتری روی تاریخچه پروژه داشته باشیم.

### **2.2. جایگاه Staging Area در ساختار Git**

Git را می‌توان از نظر گردش کار به 3 بخش اصلی تقسیم کرد:

**Working Directory**

محیطی که فایل‌ها را ایجاد و ویرایش می‌کنیم

git add

**Staging Area**

تغییرات انتخاب‌شده برای Commit بعدی

git commit

**Repository**

تاریخچه Commitهای ثبت‌شده

|بخش|کاربرد|
|---|---|
|Working Directory|ایجاد و ویرایش فایل‌ها|
|Staging Area|آماده‌سازی تغییرات برای Commit|
|Repository|نگهداری تاریخچه Commitها|

## **3. اضافه کردن فایل به Staging Area با git add**

برای اضافه کردن یک فایل به Staging Area از دستور `git add` استفاده می‌کنیم.

ساختار دستور:

```
git add <file>
```

مثال:

```
git add index.html
```

با اجرای این دستور، فایل `index.html` وارد Staging Area می‌شود.

### **3.1. یک مثال عملی**

فرض کن Repository زیر را داریم:

```
myproject/
│
├── index.html
│
└── .git/
```

ابتدا وضعیت Repository را بررسی می‌کنیم:

```
git status
```

خروجی:

```
Untracked files:
        index.html
```

حالا فایل را Stage می‌کنیم:

```
git add index.html
```

دوباره وضعیت را بررسی می‌کنیم:

```
git status
```

خروجی:

```
On branch main

No commits yet

Changes to be committed:
        new file:   index.html
```

اکنون فایل `index.html` برای Commit آماده است.

### **3.2. آیا git add به معنی ثبت فایل در تاریخچه است؟**

خیر.

این یکی از نکات مهم Git است.

دستور:

```
git add index.html
```

فقط فایل را به Staging Area اضافه می‌کند.

برای ثبت تغییرات در تاریخچه باید از دستور `git commit` استفاده کنیم.

در نتیجه:

- `git add`: آماده‌سازی تغییرات.
- `git commit`: ثبت تغییرات در تاریخچه.

## **4. اضافه کردن چند فایل به Staging Area**

اگر چند فایل داشته باشیم، می‌توانیم هرکدام را جداگانه Stage کنیم.

برای مثال:

```
git add index.html
git add style.css
git add script.js
```

اما روش کوتاه‌تری نیز وجود دارد.

می‌توانیم چند فایل را در یک دستور مشخص کنیم:

```
git add index.html style.css script.js
```

در این حالت هر 3 فایل وارد Staging Area می‌شوند.

### **4.1. چه زمانی فایل‌ها را جداگانه Stage کنیم؟**

زمانی که می‌خواهیم کنترل دقیقی روی فایل‌های انتخاب‌شده داشته باشیم.

برای مثال:

```
git add index.html
git add style.css
```

در این حالت `script.js` وارد Staging Area نمی‌شود.

این روش برای پروژه‌های بزرگ و زمانی که تغییرات مختلفی در فایل‌ها ایجاد کرده‌ایم بسیار مفید است.

## **5. اضافه کردن تمام تغییرات با git add --all**

گاهی در یک پروژه تعداد زیادی فایل داریم و می‌خواهیم تمام تغییرات را برای Commit بعدی آماده کنیم.

برای این کار از دستور زیر استفاده می‌کنیم:

```
git add --all
```

یا شکل کوتاه‌تر آن:

```
git add -A
```

هر دو دستور عملکرد یکسانی دارند.

### **5.1. چه تغییراتی Stage می‌شوند؟**

دستور `git add --all` تمام تغییرات قابل ثبت در Repository را Stage می‌کند:

- فایل‌های جدید (New Files)
- فایل‌های ویرایش‌شده (Modified Files)
- فایل‌های حذف‌شده (Deleted Files)

مثال:

فرض کن وضعیت پروژه به این صورت است:

```
myproject/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── .git/
```

تغییرات زیر را انجام داده‌ایم:

- `index.html` را ویرایش کرده‌ایم.
- `style.css` را ویرایش کرده‌ایم.
- فایل `script.js` را حذف کرده‌ایم.
- فایل جدید `README.md` را ایجاد کرده‌ایم.

حالا اجرا می‌کنیم:

```
git add --all
```

تمام این تغییرات وارد Staging Area می‌شوند.

### **5.2. تفاوت git add --all و git add -A**

هیچ تفاوت عملکردی ندارند:

```
git add --all
```

```
git add -A
```

می‌توانی هرکدام را که راحت‌تر هستی استفاده کنی.

## **6. تفاوت git add . و git add -A**

یکی از نکات مهم در Git، تفاوت این دو دستور است.

### **6.1. دستور git add .**

```
git add .
```

این دستور تغییرات موجود در مسیر فعلی و زیرپوشه‌های آن را Stage می‌کند.

تغییرات شامل:

- فایل‌های جدید
- فایل‌های ویرایش‌شده
- حذف فایل‌ها

### **6.2. دستور git add -A**

```
git add -A
```

این دستور تمام تغییرات Repository را Stage می‌کند، نه فقط تغییرات مسیر فعلی.

### **6.3. مقایسه دستورات**

|دستور|فایل جدید|فایل ویرایش‌شده|فایل حذف‌شده|محدوده|
|---|---|---|---|---|
|`git add .`|بله|بله|بله|مسیر فعلی و زیرپوشه‌ها|
|`git add -A`|بله|بله|بله|کل Working Tree|
|`git add --all`|بله|بله|بله|کل Working Tree|

**نکته مهم:** در نسخه‌های جدید Git، `git add .` نیز حذف فایل‌ها را در مسیر فعلی و زیرپوشه‌های آن Stage می‌کند. رفتار آن در نسخه‌های بسیار قدیمی ممکن است متفاوت باشد.

### **6.4. مثال عملی برای درک تفاوت**

فرض کن ساختار پروژه به این صورت است:

```
myproject/
│
├── index.html
│
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

فرض کن داخل پوشه `css` هستیم:

```
cd css
```

اگر دستور زیر را اجرا کنیم:

```
git add .
```

تغییرات پوشه `css` و زیرپوشه‌های آن Stage می‌شوند.

اما اگر اجرا کنیم:

```
git add -A
```

تمام تغییرات Repository، از جمله تغییرات `index.html` و پوشه `js` نیز Stage می‌شوند.

برای جلوگیری از اشتباه، اگر قصد داری تمام تغییرات پروژه را Stage کنی، بهتر است دستور را از ریشه Repository اجرا کنی.

## **7. بررسی فایل‌های Stage شده با git status**

بعد از اجرای `git add` باید بررسی کنیم چه فایل‌هایی وارد Staging Area شده‌اند.

برای این کار:

```
git status
```

مثال:

```
git add index.html
git add style.css

git status
```

خروجی:

```
On branch main

No commits yet

Changes to be committed:
        new file:   index.html
        new file:   style.css
```

### **7.1. بخش Changes to be committed**

این بخش نشان می‌دهد چه تغییراتی برای Commit بعدی آماده شده‌اند.

برای مثال:

```
Changes to be committed:
        new file:   index.html
        modified:   style.css
        deleted:    script.js
```

معنی هر مورد:

|وضعیت|مفهوم|
|---|---|
|`new file`|فایل جدیدی که Stage شده است|
|`modified`|فایل ویرایش‌شده‌ای که Stage شده است|
|`deleted`|فایل حذف‌شده‌ای که حذف آن Stage شده است|

### **7.2. نمایش خلاصه وضعیت**

برای مشاهده خلاصه وضعیت فایل‌ها:

```
git status --short
```

مثال:

```
A  index.html
M  style.css
D  script.js
```

معنی علامت‌ها:

- `A`: فایل جدید به Index اضافه شده است.
- `M`: فایل تغییر کرده است.
- `D`: فایل حذف شده است.

در خروجی Short، جایگاه اول و دوم هر سطر اهمیت دارد:

- ستون اول: وضعیت Staging Area
- ستون دوم: وضعیت Working Directory

مثلاً:

```
AM index.html
```

یعنی فایل جدید Stage شده، اما پس از Stage کردن دوباره تغییر کرده است.

## **8. خارج کردن فایل از Staging Area (Unstage)**

گاهی ممکن است فایلی را اشتباهی Stage کنیم.

برای مثال، می‌خواستیم فقط `index.html` را آماده Commit کنیم، اما به‌اشتباه فایل `debug.log` را هم اضافه کرده‌ایم.

در این شرایط می‌توانیم فایل را از Staging Area خارج کنیم.

به این عملیات **Unstage** گفته می‌شود.

### **8.1. دستور git restore --staged**

ساختار دستور:

```
git restore --staged <file>
```

مثال:

```
git restore --staged index.html
```

این دستور فایل `index.html` را از Staging Area خارج می‌کند.

### **8.2. مثال عملی**

ابتدا فایل را Stage می‌کنیم:

```
git add index.html
```

وضعیت را بررسی می‌کنیم:

```
git status
```

خروجی:

```
Changes to be committed:
        new file:   index.html
```

حالا آن را Unstage می‌کنیم:

```
git restore --staged index.html
```

دوباره وضعیت را بررسی می‌کنیم:

```
git status
```

اگر این فایل هنوز Commit نشده باشد، دوباره در بخش Untracked نمایش داده می‌شود.

### **8.3. آیا Unstage کردن باعث حذف فایل می‌شود؟**

خیر.

این نکته بسیار مهم است.

دستور:

```
git restore --staged index.html
```

فقط فایل را از Staging Area خارج می‌کند.

- فایل از پوشه پروژه حذف نمی‌شود.
- محتوای فایل پاک نمی‌شود.
- تغییرات فایل از بین نمی‌روند.
- فقط وضعیت Stage آن تغییر می‌کند.

### **8.4. خارج کردن چند فایل از Staging Area**

برای خارج کردن چند فایل:

```
git restore --staged index.html style.css
```

برای خارج کردن تمام تغییرات Stage شده:

```
git restore --staged .
```

این دستور را با دقت استفاده کن؛ زیرا تمام تغییرات Stage شده در مسیر فعلی و زیرپوشه‌های آن را از Staging Area خارج می‌کند.

## **9. روش قدیمی‌تر Unstage کردن با git reset**

قبل از معرفی دستور `git restore` در Git، معمولاً از `git reset` برای خارج کردن فایل از Staging Area استفاده می‌شد.

مثال:

```
git reset HEAD index.html
```

این دستور در Repositoryهایی که حداقل یک Commit دارند، تغییرات Stage شده فایل را از Index خارج می‌کند و فایل را در Working Directory نگه می‌دارد.

روش پیشنهادی برای این کار در نسخه‌های جدید Git:

```
git restore --staged index.html
```

### **9.1. تفاوت git restore --staged و git reset**

در این کاربرد مشخص، هر دو دستور می‌توانند یک فایل را Unstage کنند.

اما `git reset` کاربردهای گسترده‌تری دارد و می‌تواند روی HEAD، Index و در برخی حالت‌ها Working Directory اثر بگذارد.

بنابراین برای خارج کردن ساده فایل از Staging Area، استفاده از `git restore --staged` واضح‌تر است.

### **9.2. نکته مهم قبل از اولین Commit**

اگر هنوز اولین Commit را ثبت نکرده‌ای، ممکن است دستور زیر با خطا مواجه شود:

```
git restore --staged index.html
```

دلیل آن این است که هنوز `HEAD` به Commitای اشاره نمی‌کند که Git بتواند Index را با آن مقایسه کند.

در این وضعیت، برای خارج کردن فایل جدید از Index می‌توانی از دستور زیر استفاده کنی:

```
git rm --cached index.html
```

این دستور فایل را از Index حذف می‌کند، اما نسخه موجود در Working Directory را نگه می‌دارد.

برای بررسی:

```
git status
```

اکنون فایل دوباره Untracked خواهد بود.

## **10. بررسی محتوای Staging Area با git diff**

گاهی فقط دانستن اینکه چه فایل‌هایی Stage شده‌اند کافی نیست؛ می‌خواهیم محتوای تغییراتی را که قرار است Commit شوند نیز بررسی کنیم.

برای این کار از دستور `git diff` استفاده می‌کنیم.

### **10.1. تفاوت git diff و git diff --staged**

دستور زیر تغییرات Working Directory نسبت به Staging Area را نمایش می‌دهد:

```
git diff
```

اما دستور زیر تغییرات Staging Area نسبت به آخرین Commit را نمایش می‌دهد:

```
git diff --staged
```

این دستور با شکل زیر نیز معادل است:

```
git diff --cached
```

### **10.2. مثال عملی**

فرض کن فایل `index.html` را تغییر داده‌ای:

```
<h1>Hello World</h1>
<p>Welcome to my website.</p>
```

حالا آن را Stage می‌کنیم:

```
git add index.html
```

برای مشاهده تغییرات آماده Commit:

```
git diff --staged
```

خروجی نمونه:

```
+<h1>Hello World</h1>
+<p>Welcome to my website.</p>
```

اکنون بعد از Stage کردن، یک خط جدید به فایل اضافه می‌کنیم:

```
<h1>Hello World</h1>
<p>Welcome to my website.</p>
<footer>Copyright 2026</footer>
```

حالا:

```
git diff
```

خط جدید را نمایش می‌دهد؛ زیرا این تغییر بعد از آخرین اجرای `git add` ایجاد شده و هنوز Stage نشده است.

اما:

```
git diff --staged
```

فقط محتوایی را نشان می‌دهد که قبلاً Stage شده بود.

### **10.3. چرا این موضوع مهم است؟**

فرض کن یک فایل را Stage کرده‌ای و سپس تغییر دیگری در آن ایجاد می‌کنی.

در این شرایط یک فایل می‌تواند هم‌زمان:

- تغییرات Stage شده داشته باشد.
- تغییرات Stage نشده نیز داشته باشد.

به همین دلیل بررسی `git diff --staged` قبل از Commit اهمیت زیادی دارد.

## **11. دستور git add فقط یک بار اجرا نمی‌شود**

یکی از نکات مهم Git این است که اجرای `git add` یک تصویر از محتوای فایل در همان لحظه را وارد Index می‌کند.

فرض کن فایل زیر را ایجاد کرده‌ای:

```
<h1>Hello</h1>
```

آن را Stage می‌کنی:

```
git add index.html
```

حالا محتوای فایل را تغییر می‌دهی:

```
<h1>Hello Git</h1>
```

تغییر دوم به‌صورت خودکار وارد Staging Area نمی‌شود.

برای اضافه شدن تغییر جدید باید دوباره اجرا کنی:

```
git add index.html
```

بنابراین:

**ترتیب اتفاق‌ها**

1. **ایجاد فایل**
    
    ```
    <h1>Hello</h1>
    ```
    
1. **اجرای git add**
    نسخه فعلی فایل وارد Index می‌شود.
    
2. **ویرایش دوباره فایل**
    
    ```
    <h1>Hello Git</h1>
    ```
    
    تغییر جدید هنوز Stage نشده است.
    
1. **اجرای مجدد git add**
    نسخه جدید فایل وارد Index می‌شود.

این رفتار به ما اجازه می‌دهد کنترل کنیم دقیقاً چه نسخه‌ای از هر فایل در Commit بعدی قرار بگیرد.

## **12. اضافه کردن بخشی از تغییرات یک فایل (Interactive Staging)**

در پروژه‌های بزرگ، گاهی یک فایل شامل چند تغییر مستقل است.

ممکن است بخواهیم فقط بخشی از تغییرات آن را Commit کنیم.

Git برای این کار قابلیت Interactive Staging دارد.

دستور:

```
git add -p
```

گزینه `-p` مخفف Patch است.

این دستور تغییرات فایل‌ها را به بخش‌هایی به نام Hunk تقسیم می‌کند و اجازه می‌دهد انتخاب کنیم کدام بخش وارد Staging Area شود.

### **12.1. مثال**

فرض کن در فایل `index.html` دو تغییر مستقل ایجاد کرده‌ای:

```
<h1>Welcome</h1>

<p>My first website</p>
```

و:

```
<footer>Copyright 2026</footer>
```

می‌خواهی فقط تغییر مربوط به عنوان و متن را Stage کنی و تغییر Footer را برای Commit بعدی نگه داری.

اجرا کن:

```
git add -p
```

Git تغییرات را نمایش می‌دهد و معمولاً گزینه‌هایی مشابه این ارائه می‌کند:

```
Stage this hunk [y,n,q,a,d,s,e,?]?
```

معنی گزینه‌های مهم:

|گزینه|عملکرد|
|---|---|
|`y`|Stage کردن بخش فعلی|
|`n`|رد کردن بخش فعلی|
|`q`|خروج|
|`a`|Stage کردن بخش فعلی و تمام بخش‌های بعدی|
|`d`|رد کردن بخش فعلی و بخش‌های بعدی|
|`s`|تقسیم بخش فعلی به بخش‌های کوچک‌تر|
|`e`|ویرایش دستی Patch|

**نکته:** تقسیم‌بندی Hunkها به فاصله و ساختار خطوط تغییرکرده بستگی دارد. بنابراین همیشه تضمین نمی‌شود که Git دقیقاً هر تغییر منطقی را در یک Hunk جدا قرار دهد.

## **13. فایل‌های Ignored و Staging Area**

در فصل قبل با فایل `.gitignore` آشنا شدیم.

این فایل مشخص می‌کند چه فایل‌ها و پوشه‌هایی به‌صورت پیش‌فرض توسط Git نادیده گرفته شوند.

مثال:

```
.env
*.log
__pycache__/
```

اگر فایل زیر را ایجاد کنیم:

```
debug.log
```

Git به‌صورت پیش‌فرض آن را Stage نمی‌کند.

حتی اگر دستور زیر را اجرا کنیم:

```
git add --all
```

فایل‌های Ignored همچنان نادیده گرفته می‌شوند.

### **13.1. آیا می‌توان فایل Ignored را به‌صورت اجباری Stage کرد؟**

بله، با گزینه `-f`:

```
git add -f debug.log
```

اما باید دقت کنیم؛ زیرا ممکن است فایل‌های Ignored شامل اطلاعات حساس مانند Password یا Token باشند.

**توصیه:** فایل‌های خصوصی مانند `.env` را بدون دلیل مشخص و آگاهی از محتوای آن‌ها وارد Repository نکن.

## **14. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: تصور اینکه git add فایل را Commit می‌کند**

```
git add index.html
```

این دستور فقط فایل را Stage می‌کند.

برای ثبت آن در تاریخچه باید بعداً از `git commit` استفاده کنیم.

### **اشتباه 2: تصور اینکه تغییرات بعد از git add خودکار Stage می‌شوند**

اگر بعد از اجرای `git add` فایل را تغییر دهی، تغییرات جدید Stage نشده باقی می‌مانند.

راه‌حل:

```
git add index.html
```

را دوباره اجرا کن.

### **اشتباه 3: استفاده از git add --all بدون بررسی تغییرات**

```
git add --all
```

این دستور تمام تغییرات قابل ثبت در Repository را Stage می‌کند.

اگر فایل‌های غیرمرتبط یا حساس داشته باشی، ممکن است ناخواسته وارد Commit بعدی شوند.

قبل از اجرا:

```
git status
```

و بعد از آن:

```
git diff --staged
```

را بررسی کن.

### **اشتباه 4: اشتباه گرفتن Unstage و Delete**

دستور:

```
git restore --staged index.html
```

فایل را از Staging Area خارج می‌کند؛ اما آن را از پوشه پروژه حذف نمی‌کند.

### **اشتباه 5: تصور اینکه git add . همیشه تمام Repository را پوشش می‌دهد**

این دستور به مسیر فعلی و زیرپوشه‌های آن محدود است.

اگر می‌خواهی تمام Repository را Stage کنی، بهتر است از ریشه پروژه اجرا کنی یا از:

```
git add -A
```

استفاده کنی.

### **اشتباه 6: Commit کردن بدون بررسی Staging Area**

ممکن است چند فایل غیرمرتبط را Stage کرده باشی.

قبل از Commit همیشه اجرا کن:

```
git status
git diff --staged
```

## **15. نکات کلیدی و حرفه‌ای (Beyond the Source)**

### **15.1. نام دیگر Staging Area، Index است**

در مستندات Git ممکن است به‌جای Staging Area با واژه `Index` مواجه شوی.

این دو اصطلاح در کاربرد معمول Git به یک بخش اشاره می‌کنند.

فایل Index معمولاً در مسیر زیر قرار دارد:

```
.git/index
```

Index یک فایل داخلی Git است که اطلاعات مربوط به محتوای آماده Commit را نگهداری می‌کند.

نباید آن را مستقیماً ویرایش کنی.

### **15.2. Staging Area یک Snapshot از تغییرات انتخاب‌شده است**

وقتی اجرا می‌کنی:

```
git add index.html
```

Git محتوای فعلی فایل را در Index قرار می‌دهد.

بنابراین Staging Area صرفاً فهرستی از نام فایل‌ها نیست؛ بلکه محتوایی را نگهداری می‌کند که قرار است در Commit بعدی ثبت شود.

### **15.3. تفاوت git add با انتقال فایل به GitHub**

این دستور:

```
git add index.html
```

هیچ فایلی را به GitHub ارسال نمی‌کند.

مراحل اصلی به این صورت هستند:

|دستور|کاربرد|
|---|---|
|`git add`|آماده‌سازی تغییرات|
|`git commit`|ثبت محلی تغییرات|
|`git push`|ارسال Commitها به Repository راه دور|

بنابراین Stage کردن و Commit کردن هر دو عملیات محلی هستند.

### **15.4. Stage کردن فایل و Stage کردن بخشی از فایل**

دو روش اصلی داریم:

```
git add index.html
```

این دستور تمام محتوای فعلی فایل را Stage می‌کند.

اما:

```
git add -p
```

اجازه می‌دهد فقط بخش‌های انتخاب‌شده از تغییرات را Stage کنیم.

این قابلیت در پروژه‌های تیمی و حرفه‌ای بسیار مفید است.

### **15.5. بررسی تغییرات قبل از Commit**

یک گردش کار مناسب برای آماده‌سازی Commit:

```
git status

git add index.html style.css

git status

git diff --staged
```

در این روش ابتدا وضعیت را بررسی می‌کنیم، سپس فایل‌های موردنظر را Stage می‌کنیم و در نهایت محتوای آماده Commit را بازبینی می‌کنیم.

## **16. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Staging Area|محیط آماده‌سازی تغییرات|
|Staging Environment|محیط Stage|
|Index|ساختار داخلی نگهداری تغییرات آماده Commit|
|Stage|آماده‌سازی تغییرات|
|Unstage|خارج کردن تغییرات از Staging Area|
|`git add`|اضافه کردن تغییرات به Index|
|`git add --all`|Stage کردن تمام تغییرات|
|`git add -A`|شکل کوتاه `git add --all`|
|`git add .`|Stage کردن تغییرات مسیر فعلی|
|`git status`|نمایش وضعیت Repository|
|`git diff`|نمایش تغییرات Stage نشده|
|`git diff --staged`|نمایش تغییرات Stage شده|
|`git restore --staged`|خارج کردن تغییرات از Staging Area|
|Patch|مجموعه‌ای از تغییرات|
|Hunk|یک بخش از تغییرات فایل|
|Interactive Staging|انتخاب تعاملی تغییرات|
|Snapshot|تصویر یک نسخه از محتوای فایل‌ها|
|Working Directory|محیط کاری پروژه|
|Ignored File|فایل نادیده‌گرفته‌شده|

## **17. تمرین‌ها (Exercises)**

تمرین‌ها را به ترتیب انجام بده. سعی کن قبل از مشاهده پاسخ‌ها، خودت دستورات را بنویسی.

### **تمرین 1: Stage کردن یک فایل**

یک Repository ایجاد کن و فایل‌های زیر را داخل آن بساز:

```
index.html
style.css
script.js
```

سپس:

1. وضعیت Repository را بررسی کن.
2. فقط `index.html` را Stage کن.
3. وضعیت Repository را دوباره بررسی کن.
4. مشخص کن کدام فایل‌ها Stage شده‌اند و کدام‌ها هنوز Untracked هستند.

### **تمرین 2: Stage کردن چند فایل**

داخل Repository تمرین قبل:

1. فایل‌های `style.css` و `script.js` را هم‌زمان Stage کن.
2. وضعیت Repository را بررسی کن.
3. با دستور مناسب، تمام فایل‌های Stage شده را مشاهده کن.

### **تمرین 3: استفاده از git add --all**

یک Repository ایجاد کن و مراحل زیر را انجام بده:

1. فایل `index.html` ایجاد کن.
2. فایل `style.css` ایجاد کن.
3. هر دو فایل را Stage و Commit کن.
4. فایل `index.html` را تغییر بده.
5. فایل `style.css` را حذف کن.
6. فایل `script.js` را ایجاد کن.
7. تمام تغییرات را با یک دستور Stage کن.
8. وضعیت Repository را بررسی کن.

مشخص کن هر فایل در چه وضعیتی قرار دارد.

### **تمرین 4: Unstage کردن فایل**

یک Repository ایجاد کن و فایل‌های زیر را بساز:

```
index.html
style.css
script.js
```

سپس:

1. هر 3 فایل را Stage کن.
2. فقط `script.js` را از Staging Area خارج کن.
3. وضعیت Repository را بررسی کن.
4. توضیح بده چرا `script.js` حذف نشده است.

### **تمرین 5: بررسی تفاوت git diff و git diff --staged**

یک Repository ایجاد کن و فایل `index.html` را بساز.

سپس:

1. محتوایی داخل فایل قرار بده.
2. فایل را Stage کن.
3. دوباره فایل را تغییر بده.
4. دستور `git diff` را اجرا کن.
5. دستور `git diff --staged` را اجرا کن.
6. تفاوت خروجی‌ها را توضیح بده.

## **18. پاسخ تمرین‌ها (Exercise Solutions)**

### **پاسخ تمرین 1**

ساخت Repository:

```
mkdir staging-test
cd staging-test

git init -b main
```

ایجاد فایل‌ها:

```
touch index.html style.css script.js
```

بررسی وضعیت:

```
git status
```

Stage کردن فقط یک فایل:

```
git add index.html
```

بررسی مجدد:

```
git status
```

خروجی مورد انتظار:

```
Changes to be committed:
        new file:   index.html

Untracked files:
        script.js
        style.css
```

### **پاسخ تمرین 2**

```
git add style.css script.js
```

بررسی وضعیت:

```
git status
```

نمایش خلاصه:

```
git status --short
```

خروجی احتمالی:

```
A  index.html
A  script.js
A  style.css
```

هر 3 فایل اکنون Stage شده‌اند.

### **پاسخ تمرین 3**

ایجاد Repository:

```
mkdir add-all-test
cd add-all-test

git init -b main
```

ایجاد فایل‌ها:

```
touch index.html style.css
```

Stage و Commit:

```
git add --all

git commit -m "Add initial files"
```

تغییر فایل:

```
echo "<h1>Hello Git</h1>" > index.html
```

حذف فایل:

```
rm style.css
```

ایجاد فایل جدید:

```
touch script.js
```

Stage کردن تمام تغییرات:

```
git add --all
```

بررسی:

```
git status
```

خروجی احتمالی:

```
Changes to be committed:
        deleted:    style.css
        modified:   index.html
        new file:   script.js
```

### **پاسخ تمرین 4**

ایجاد Repository:

```
mkdir unstage-test
cd unstage-test

git init -b main
```

ایجاد فایل‌ها:

```
touch index.html style.css script.js
```

Stage کردن تمام فایل‌ها:

```
git add --all
```

خارج کردن یک فایل:

```
git restore --staged script.js
```

بررسی:

```
git status
```

خروجی:

```
Changes to be committed:
        new file:   index.html
        new file:   style.css

Untracked files:
        script.js
```

فایل `script.js` حذف نشده است؛ فقط از Staging Area خارج شده است.

### **پاسخ تمرین 5**

ایجاد Repository:

```
mkdir diff-test
cd diff-test

git init -b main
```

ایجاد فایل:

```
touch index.html
```

محتوای اولیه:

```
<h1>Hello World</h1>
```

Stage کردن فایل:

```
git add index.html
```

حالا فایل را تغییر بده:

```
<h1>Hello Git</h1>
<p>Welcome to Git.</p>
```

اجرای دستور اول:

```
git diff
```

این دستور تغییرات جدیدی را نشان می‌دهد که هنوز Stage نشده‌اند.

اجرای دستور دوم:

```
git diff --staged
```

این دستور محتوایی را نمایش می‌دهد که قبلاً Stage شده است.

بنابراین دو دستور، دو بخش متفاوت از تغییرات را بررسی می‌کنند.

## **19. پروژه کوچک (Mini Project)**

Practical Project

**عنوان پروژه: مدیریت تغییرات یک وب‌سایت با Staging Area**

### **هدف پروژه**

ساخت یک وب‌سایت ساده و تمرین انتخاب فایل‌ها و تغییراتی که باید در Commit بعدی قرار بگیرند.

### **مرحله 1: ایجاد Repository**

```
mkdir staging-website
cd staging-website

git init -b main
```

### **مرحله 2: ایجاد ساختار پروژه**

```
staging-website/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── README.md
```

ایجاد پوشه‌ها و فایل‌ها:

```
mkdir css js

touch index.html
touch css/style.css
touch js/script.js
touch README.md
```

### **مرحله 3: ایجاد محتوای اولیه**

محتوای `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <h1>Welcome</h1>
    <p>My first website.</p>

    <script src="js/script.js"></script>
</body>
</html>
```

محتوای `css/style.css`:

```
body {
    font-family: Arial, sans-serif;
}

h1 {
    color: blue;
}
```

محتوای `js/script.js`:

```
console.log("Website started");
```

محتوای `README.md`:

```
# My Website

This is my first website managed by Git.
```

### **مرحله 4: اولین Stage**

فقط فایل‌های HTML و CSS را Stage کن:

```
git add index.html css/style.css
```

بررسی:

```
git status
```

در این مرحله فایل‌های HTML و CSS باید Stage شده باشند و فایل‌های JavaScript و README هنوز Untracked باشند.

### **مرحله 5: بررسی تغییرات آماده Commit**

```
git diff --staged
```

محتوای فایل‌های انتخاب‌شده را بررسی کن.

### **مرحله 6: خارج کردن یک فایل از Staging Area**

فایل CSS را Unstage کن:

```
git restore --staged css/style.css
```

وضعیت را بررسی کن:

```
git status
```

اکنون فقط `index.html` باید Stage شده باشد.

### **مرحله 7: اضافه کردن فایل‌های باقی‌مانده**

```
git add --all
```

بررسی:

```
git status
```

اکنون تمام فایل‌های پروژه باید برای Commit آماده باشند.

### **مرحله 8: بررسی نهایی**

```
git diff --staged
```

تمام تغییرات را بررسی کن و مطمئن شو فقط فایل‌های موردنظر انتخاب شده‌اند.

**خروجی مورد انتظار:**

- یک Repository مستقل داشته باشی.
- ساختار اولیه وب‌سایت را ایجاد کرده باشی.
- بتوانی فایل‌ها را جداگانه Stage کنی.
- بتوانی یک فایل را Unstage کنی.
- بتوانی تمام تغییرات را با `git add --all` آماده کنی.
- بتوانی محتوای آماده Commit را با `git diff --staged` بررسی کنی.

## **20. سوالات مصاحبه و مرور (Interview Questions)**

**سوال 1: Staging Area چیست؟**

پاسخ: محیطی در Git است که تغییرات انتخاب‌شده را برای Commit بعدی نگهداری می‌کند.

**سوال 2: دستور** `git add` **چه کاری انجام می‌دهد؟**

پاسخ: محتوای فایل‌ها را به Index اضافه می‌کند تا برای Commit بعدی آماده شوند.

**سوال 3: تفاوت** `git add .` **و** `git add -A` **چیست؟**

پاسخ: `git add .` تغییرات مسیر فعلی و زیرپوشه‌های آن را Stage می‌کند؛ اما `git add -A` تمام تغییرات Working Tree را Stage می‌کند.

**سوال 4: چگونه یک فایل را از Staging Area خارج می‌کنیم؟**

پاسخ:

```
git restore --staged filename
```

**سوال 5: آیا اجرای** `git add` **باعث ثبت تغییرات در تاریخچه می‌شود؟**

پاسخ: خیر. این دستور فقط تغییرات را آماده Commit می‌کند. برای ثبت آن‌ها باید از `git commit` استفاده کنیم.

**سوال 6: تفاوت** `git diff` **و** `git diff --staged` **چیست؟**

پاسخ: اولی تغییرات Stage نشده را نشان می‌دهد و دومی تغییرات آماده Commit را نسبت به آخرین Commit نمایش می‌دهد.

**سوال 7: چگونه تمام تغییرات Repository را Stage می‌کنیم؟**

پاسخ:

```
git add --all
```

**سوال 8: آیا تغییرات بعد از اجرای git add به‌صورت خودکار Stage می‌شوند؟**

پاسخ: خیر. هر بار که محتوای جدیدی ایجاد یا ویرایش می‌شود، برای وارد کردن آن به Index باید دوباره `git add` اجرا شود.

## **21. جمع‌بندی فصل**

در این فصل با یکی از مهم‌ترین بخش‌های گردش کار Git یعنی Staging Area آشنا شدیم.

مهم‌ترین دستورات این فصل:

|دستور|کاربرد|
|---|---|
|`git add filename`|Stage کردن یک فایل|
|`git add file1 file2`|Stage کردن چند فایل|
|`git add .`|Stage کردن تغییرات مسیر فعلی|
|`git add -A`|Stage کردن تمام تغییرات|
|`git add --all`|معادل `git add -A`|
|`git status`|بررسی وضعیت فایل‌ها|
|`git status --short`|نمایش خلاصه وضعیت|
|`git restore --staged filename`|خارج کردن فایل از Staging Area|
|`git diff`|بررسی تغییرات Stage نشده|
|`git diff --staged`|بررسی تغییرات Stage شده|
|`git add -p`|انتخاب تعاملی بخش‌هایی از تغییرات|

**مهم‌ترین گردش کار این فصل:**

```
Working Directory
        |
        | git add
        v
   Staging Area
        |
        | git diff --staged
        v
  Review Changes
        |
        | git commit
        v
    Repository
```

به خاطر داشته باش:

**Staging Area به ما اجازه می‌دهد قبل از ثبت تغییرات، دقیقاً مشخص کنیم چه چیزی وارد Commit بعدی شود.**

---