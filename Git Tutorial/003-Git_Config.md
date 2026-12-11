# **⚙️ فصل 3 - پیکربندی Git (Git Config)**

## **1. مقدمه**

بعد از نصب Git، باید آن را برای محیط کاری خود پیکربندی کنیم. در این مرحله مشخص می‌کنیم:

- نام کاربری یا نامی که در Commitها ثبت می‌شود چیست؟
- آدرس ایمیل ثبت‌شده در Commitها چه باشد؟
- تنظیمات Git برای تمام Repositoryهای کاربر اعمال شوند یا فقط یک Repository خاص؟
- نام پیش‌فرض Branch در Repositoryهای جدید چه باشد؟
- از چه ویرایشگری برای نوشتن پیام Commit استفاده شود؟

این تنظیمات از طریق دستور `git config` انجام می‌شوند.

**نکته مهم:** تنظیمات Git با حساب کاربری GitHub یکسان نیستند. شما می‌توانید Git را بدون داشتن حساب GitHub پیکربندی و استفاده کنید. اطلاعاتی که در Git ثبت می‌کنید، مشخصات نویسنده Commit هستند و لزوماً به معنی ورود به حساب GitHub نیستند.

## **2. دستور** `git config` **چیست؟**

دستور `git config` برای مشاهده، ایجاد، تغییر و حذف تنظیمات Git استفاده می‌شود.

ساختار کلی:

```
git config [options] <key> <value>
```

اجزای دستور:

|بخش|توضیح|
|---|---|
|`git config`|اجرای ابزار تنظیمات Git|
|`options`|تعیین سطح یا نوع عملیات|
|`key`|نام تنظیمی که می‌خواهیم تغییر دهیم|
|`value`|مقداری که برای تنظیم در نظر می‌گیریم|

برای مثال:

```
git config --global user.name "John Doe"
```

در این دستور:

- `--global` مشخص می‌کند تنظیم برای کاربر فعلی سیستم باشد.
- `user.name` کلید تنظیم نام نویسنده Commit است.
- `"John Doe"` مقدار تنظیم است.

## **3. تنظیم نام کاربر (User Name)**

هر Commit در Git اطلاعاتی درباره نویسنده خود دارد. یکی از این اطلاعات، نام نویسنده است.

برای تنظیم نام:

```
git config --global user.name "Your Name"
```

مثال:

```
git config --global user.name "Ali Ahmadi"
```

از این به بعد، در Commitهای جدیدی که از تنظیم Global استفاده می‌کنند، این نام به‌عنوان نام نویسنده ثبت می‌شود.

### **تغییر نام کاربر**

اگر نام را اشتباه وارد کرده باشید، کافی است دستور را دوباره با مقدار صحیح اجرا کنید:

```
git config --global user.name "Correct Name"
```

مقدار قبلی جایگزین می‌شود.

### **مشاهده نام کاربر**

```
git config --global user.name
```

خروجی نمونه:

```
Ali Ahmadi
```

## **4. تنظیم ایمیل کاربر (User Email)**

Git علاوه بر نام، آدرس ایمیل نویسنده را نیز در اطلاعات Commit ذخیره می‌کند.

برای تنظیم ایمیل:

```
git config --global user.email "you@example.com"
```

مثال:

```
git config --global user.email "ali@example.com"
```

برای مشاهده ایمیل:

```
git config --global user.email
```

خروجی نمونه:

```
ali@example.com
```

### **ارتباط ایمیل Git با GitHub**

اگر می‌خواهید Commitهای محلی شما در پروفایل GitHub به حساب کاربری‌تان نسبت داده شوند، بهتر است ایمیلی را تنظیم کنید که در حساب GitHub شما ثبت و تأیید شده است.

همچنین GitHub امکان استفاده از آدرس ایمیل خصوصی و ناشناس‌ساز خود را فراهم می‌کند. در این حالت می‌توانید آدرس `noreply` حساب خود را در Git تنظیم کنید.

**نکته:** تغییر نام یا ایمیل Git فقط روی Commitهای جدید اثر می‌گذارد. اطلاعات نویسنده Commitهای قبلی به‌صورت خودکار تغییر نمی‌کند.

## **5. چرا باید Git را پیکربندی کنیم؟**

Git برای ثبت اطلاعات نویسنده هر Commit به نام و ایمیل نیاز دارد.

برای مثال، فرض کنید دو توسعه‌دهنده روی یک پروژه کار می‌کنند:

```
Developer A:
Name: Ali
Email: ali@example.com

Developer B:
Name: Sara
Email: sara@example.com
```

وقتی هرکدام تغییری را Commit می‌کنند، Git اطلاعات نویسنده آن Commit را ذخیره می‌کند.

این کار به ما کمک می‌کند:

- مشخص کنیم هر تغییر توسط چه کسی ثبت شده است.
- تاریخچه پروژه را بهتر بررسی کنیم.
- مشارکت اعضای تیم را شناسایی کنیم.
- در پروژه‌های تیمی، تغییرات را قابل پیگیری نگه داریم.

اگر نام و ایمیل تنظیم نشده باشند، Git ممکن است هنگام Commit از شما بخواهد آن‌ها را مشخص کنید؛ بنابراین بهتر است پیش از شروع کار، این تنظیمات را انجام دهید.

## **6. سطوح تنظیمات Git (Configuration Levels)**

یکی از مهم‌ترین مفاهیم `git config`، سطح اعمال تنظیمات است.

Git سه سطح اصلی برای پیکربندی دارد:

System

**تمام کاربران سیستم**

تنظیمات این سطح برای همه کاربران سیستم اعمال می‌شوند.

```
git config --system user.name "System User"
```

Global

**تمام Repositoryهای کاربر فعلی**

تنظیمات این سطح برای Repositoryهای کاربر فعلی اعمال می‌شوند.

```
git config --global user.name "Ali"
```

Local

**فقط Repository فعلی**

تنظیمات این سطح فقط روی Repositoryای که در آن قرار دارید اعمال می‌شوند.

```
git config --local user.name "Project User"
```

### **6.1. System**

تنظیمات System برای تمام کاربران سیستم اعمال می‌شوند.

```
git config --system user.name "System User"
```

فایل تنظیمات System معمولاً در محل نصب Git قرار دارد.

برای تغییر این تنظیمات ممکن است به دسترسی مدیریتی سیستم نیاز داشته باشید.

### **6.2. Global**

تنظیمات Global برای کاربر فعلی سیستم اعمال می‌شوند.

```
git config --global user.name "Ali Ahmadi"
git config --global user.email "ali@example.com"
```

این تنظیمات برای تمام Repositoryهایی که تحت حساب کاربری فعلی کار می‌کنید، قابل استفاده هستند؛ مگر اینکه تنظیمی با اولویت بالاتر وجود داشته باشد.

فایل تنظیمات Global معمولاً در مسیر زیر قرار دارد:

```
~/.gitconfig
```

در Windows معمولاً این فایل در پوشه Home کاربر قرار می‌گیرد.

### **6.3. Local**

تنظیمات Local فقط برای Repository فعلی اعمال می‌شوند.

ابتدا باید وارد پوشه Repository شوید:

```
cd my-project
```

سپس:

```
git config --local user.name "Project Developer"
git config --local user.email "project@example.com"
```

این تنظیمات فقط برای همین پروژه استفاده می‌شوند.

فایل تنظیمات Local در مسیر زیر قرار دارد:

```
.git/config
```

این فایل داخل پوشه مخفی `.git` قرار گرفته است.

### **6.4. تفاوت سطوح تنظیمات**

|سطح|محدوده اثر|فایل معمول|
|---|---|---|
|System|تمام کاربران سیستم|فایل تنظیمات System|
|Global|تمام Repositoryهای کاربر فعلی|`~/.gitconfig`|
|Local|فقط Repository فعلی|`.git/config`|

### *6.5. اولویت تنظیمات (Precedence)**

اگر یک تنظیم در چند سطح مقدار متفاوتی داشته باشد، Git باید تصمیم بگیرد کدام مقدار را استفاده کند.

ترتیب اولویت از بیشترین به کمترین:

**Local**

بالاترین اولویت

**Global**

**System**

پایین‌ترین اولویت

مثال:

فرض کنید تنظیمات زیر را انجام داده‌اید:

```
git config --system user.name "System User"
git config --global user.name "Global User"
```

حالا در یک Repository مشخص اجرا می‌کنید:

```
git config --local user.name "Project User"
```

در این Repository نام زیر استفاده می‌شود:

```
Project User
```

اما در Repository دیگری که تنظیم Local ندارد، نام زیر استفاده خواهد شد:

```
Global User
```

**نکته تکمیلی:** Git یک سطح دیگر به نام Worktree نیز دارد که در سناریوهای پیشرفته‌تر و هنگام استفاده از چند Worktree کاربرد دارد. در این فصل روی سه سطح اصلی تمرکز می‌کنیم.

## **7. مشاهده تنظیمات Git**

برای مشاهده تنظیمات Git می‌توانیم از دستورهای مختلفی استفاده کنیم.

### **7.1. مشاهده تمام تنظیمات**

```
git config --list
```

خروجی نمونه:

```
user.name=Ali Ahmadi
user.email=ali@example.com
init.defaultbranch=main
core.editor=code --wait
```

این دستور تنظیمات قابل مشاهده از منابع مختلف را نمایش می‌دهد.

### **7.2. مشاهده یک تنظیم مشخص**

برای مشاهده مقدار یک تنظیم:

```
git config user.name
```

خروجی:

```
Ali Ahmadi
```

برای مشاهده ایمیل:

```
git config user.email
```

### **7.3. مشاهده تنظیمات یک سطح مشخص**

برای مشاهده تنظیمات Global:

```
git config --global --list
```

برای مشاهده تنظیمات Local:

```
git config --local --list
```

برای مشاهده تنظیمات System:

```
git config --system --list
```

### **7.4. مشاهده محل تعریف تنظیمات**

اگر یک مقدار در چند فایل تعریف شده باشد، می‌توانیم با دستور زیر منبع آن را هم ببینیم:

```
git config --show-origin --list
```

برای مثال، خروجی می‌تواند به این شکل باشد:

```
file:C:/Users/Ali/.gitconfig user.name=Ali
file:.git/config user.email=project@example.com
```

این دستور برای عیب‌یابی تنظیمات بسیار مفید است.

## **8. تغییر و حذف تنظیمات**

### **8.1. تغییر مقدار یک تنظیم**

برای تغییر یک مقدار، کافی است همان دستور را دوباره با مقدار جدید اجرا کنید:

```
git config --global user.name "New Name"
```

### **8.2. حذف یک تنظیم**

برای حذف یک تنظیم مشخص از یک سطح:

```
git config --global --unset user.name
```

مثال حذف Alias:

```
git config --global --unset alias.st
```

### **8.3. حذف تنظیم از سطح Local**

```
git config --local --unset user.email
```

### **8.4. حذف تمام مقادیر یک کلید**

اگر یک کلید چند مقدار داشته باشد، برای حذف تمام مقادیر آن از گزینه `--unset-all` استفاده می‌کنیم:

```
git config --global --unset-all user.name
```

### **8.5. حذف تنظیمات یک سطح**

برای حذف تمام تنظیمات Global به‌صورت یکجا نباید از دستورهای حذف یک کلید استفاده کرد؛ چون هرکدام فقط یک کلید را حذف می‌کنند.

حذف یا بازنویسی کامل فایل تنظیمات می‌تواند باعث از دست رفتن تنظیمات دیگری مانند Aliasها و Editor شود. بنابراین بهتر است فقط تنظیمات موردنیاز را حذف کنید.

## **9. تعیین نام پیش‌فرض Branch**

هنگام ایجاد یک Repository جدید، Git باید یک Branch اولیه ایجاد کند.

برای تعیین نام پیش‌فرض این Branch از تنظیم زیر استفاده می‌کنیم:

```
git config --global init.defaultBranch main
```

بعد از اجرای این دستور، Repositoryهای جدیدی که با `git init` ایجاد می‌کنید، به‌صورت پیش‌فرض از Branch با نام `main` استفاده خواهند کرد.

مثال:

```
mkdir my-project
cd my-project
git init
```

برای بررسی Branch فعلی:

```
git branch --show-current
```

خروجی:

```
main
```

**نکته:** این تنظیم فقط روی Repositoryهای جدیدی اثر دارد که پس از اعمال آن ایجاد می‌شوند. نام Branchهای Repositoryهای قبلی را تغییر نمی‌دهد.

## **10. تنظیمات کاربردی دیگر Git**

علاوه بر نام و ایمیل، می‌توانیم تنظیمات دیگری را نیز مدیریت کنیم.

### **10.1. تنظیم ویرایشگر پیش‌فرض**

Git در بعضی عملیات‌ها، مانند نوشتن پیام Commit، به ویرایشگر متن نیاز دارد.

برای مثال، اگر از VS Code استفاده می‌کنید:

```
git config --global core.editor "code --wait"
```

گزینه `--wait` باعث می‌شود Git تا زمانی که فایل ویرایشگر بسته نشده است، منتظر بماند.

برای مشاهده تنظیم:

```
git config --global core.editor
```

### **10.2. ساخت Alias**

Alias به ما اجازه می‌دهد برای دستورهای طولانی Git، نام‌های کوتاه تعریف کنیم.

مثال:

```
git config --global alias.st status
```

از این به بعد به‌جای:

```
git status
```

می‌توانید بنویسید:

```
git st
```

یک مثال دیگر:

```
git config --global alias.co checkout
```

حالا می‌توانید از دستور زیر استفاده کنید:

```
git co main
```

Aliasها فقط شکل کوتاه‌شده دستورها هستند و قابلیت‌های جدیدی به Git اضافه نمی‌کنند.

### **10.3. مشاهده تمام تنظیمات همراه با منبع**

```
git config --show-origin --list
```

این دستور برای زمانی مناسب است که نمی‌دانید یک مقدار از کدام فایل یا سطح آمده است.

## **11. مثال عملی: پیکربندی کامل Git**

فرض کنید می‌خواهیم Git را برای کار روزمره خود آماده کنیم.

### **مرحله اول: تنظیم اطلاعات کاربر**

```
git config --global user.name "Ali Ahmadi"
git config --global user.email "ali@example.com"
```

### **مرحله دوم: تعیین Branch پیش‌فرض**

```
git config --global init.defaultBranch main
```

### **مرحله سوم: تعیین ویرایشگر**

```
git config --global core.editor "code --wait"
```

### **مرحله چهارم: ساخت Alias**

```
git config --global alias.st status
git config --global alias.co checkout
```

### **مرحله پنجم: مشاهده تنظیمات**

```
git config --global --list
```

خروجی نمونه:

```
user.name=Ali Ahmadi
user.email=ali@example.com
init.defaultbranch=main
core.editor=code --wait
alias.st=status
alias.co=checkout
```

### **مرحله ششم: ساخت Repository آزمایشی**

```
mkdir config-test
cd config-test
git init
```

بررسی Branch:

```
git branch --show-current
```

بررسی نام و ایمیل مؤثر:

```
git config user.name
git config user.email
```

## **12. اشتباهات رایج**

### **اشتباه اول: اشتباه گرفتن نام Git با نام GitHub**

```
git config --global user.name "Ali"
```

این دستور نام حساب GitHub شما را تغییر نمی‌دهد. فقط نامی را تعیین می‌کند که در Commitهای جدید Git ثبت می‌شود.

### **اشتباه دوم: استفاده از ایمیل اشتباه**

اگر ایمیل Commitها با ایمیل‌های تأییدشده حساب GitHub شما مطابقت نداشته باشد، ممکن است Commitها به حساب GitHub شما نسبت داده نشوند.

### **اشتباه سوم: استفاده از** `--local` **خارج از Repository**

این دستور:

```
git config --local user.name "Ali"
```

باید داخل یک Repository اجرا شود؛ زیرا تنظیم Local متعلق به همان Repository است.

### **اشتباه چهارم: تصور اینکه Global همیشه اولویت دارد**

اگر برای یک Repository تنظیم Local تعریف شده باشد، مقدار Local بر مقدار Global اولویت دارد.

### **اشتباه پنجم: تصور اینکه تغییر تنظیمات، Commitهای قبلی را تغییر می‌دهد**

تغییر `user.name` یا `user.email` فقط روی Commitهای بعدی اثر دارد. برای تغییر اطلاعات Commitهای قبلی باید تاریخچه Git را بازنویسی کرد که موضوعی پیشرفته‌تر است.

### **اشتباه ششم: تصور اینکه** `git config --list` **فقط تنظیمات Global را نشان می‌دهد**

این دستور می‌تواند تنظیمات مؤثر از سطوح مختلف را نمایش دهد. برای محدود کردن نمایش به یک سطح، از گزینه‌هایی مانند `--global` و `--local` استفاده کنید.

### **اشتباه هفتم: تصور اینکه Git حتماً اطلاعات کاربر را هنگام Commit می‌پرسد**

اگر هویت نویسنده تنظیم نشده باشد، Git معمولاً هنگام Commit با خطای شناسایی هویت مواجه می‌شود؛ نباید روی نمایش یک فرم یا درخواست تعاملی برای وارد کردن اطلاعات حساب کرد.

## **13. نکات کلیدی و حرفه‌ای (Beyond the Source)**

### **13.1. تفاوت Author و Committer**

در Git دو مفهوم مهم وجود دارد:

- **Author:** شخصی که در اصل تغییر را ایجاد کرده است.
    
- **Committer:** شخصی که Commit را ایجاد کرده یا آن را در تاریخچه ثبت کرده است.
    

در Commitهای معمولی، این دو معمولاً یک نفر هستند؛ اما در عملیات‌هایی مانند برخی Rebaseها یا اعمال Patch ممکن است متفاوت باشند.

تنظیمات زیر اطلاعات پیش‌فرض هویت Git را مشخص می‌کنند:

```
git config user.name
git config user.email
```

### **13.2. تنظیمات Git فقط به نام و ایمیل محدود نیستند**

Git تنظیمات بسیار زیادی دارد؛ از جمله:

|تنظیم|کاربرد|
|---|---|
|`user.name`|نام نویسنده|
|`user.email`|ایمیل نویسنده|
|`init.defaultBranch`|نام Branch اولیه|
|`core.editor`|ویرایشگر پیش‌فرض|
|`core.autocrlf`|مدیریت Line Endings|
|`alias.*`|تعریف نام کوتاه برای دستورها|
|`pull.rebase`|تعیین رفتار پیش‌فرض Pull در ارتباط با Rebase|
|`commit.gpgsign`|فعال یا غیرفعال کردن امضای Commit به‌صورت پیش‌فرض|

### **13.3. تنظیمات Git می‌توانند چندمقداری باشند**

بعضی کلیدهای تنظیمات ممکن است چند مقدار داشته باشند. برای مثال، یک تنظیم می‌تواند چند مسیر یا مقدار مختلف را نگه دارد.

برای مشاهده تمام مقادیر یک کلید:

```
git config --get-all some.key
```

برای حذف تمام مقادیر آن:

```
git config --unset-all some.key
```

### **13.4. بررسی مقدار نهایی یک تنظیم**

برای مشاهده مقدار نهایی که Git در Repository فعلی استفاده می‌کند:

```
git config user.name
```

برای پیدا کردن منبع تنظیمات:

```
git config --show-origin --get user.name
```

این دستور هنگام وجود تنظیمات تکراری در سطوح مختلف بسیار کاربردی است.

### **13.5. تنظیم هویت متفاوت برای پروژه‌های مختلف**

فرض کنید روی پروژه‌های شخصی و کاری فعالیت می‌کنید.

برای تمام Repositoryها:

```
git config --global user.name "Ali Personal"
git config --global user.email "personal@example.com"
```

سپس داخل Repository کاری:

```
git config --local user.name "Ali Work"
git config --local user.email "work@example.com"
```

در نتیجه، هر پروژه هویت مناسب خودش را برای Commitهای جدید خواهد داشت.

**نکته امنیتی:** اطلاعات حساس مانند Password، Access Token و کلید خصوصی SSH را در فایل تنظیمات Git یا Repository عمومی قرار ندهید.

## **14. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Configuration|پیکربندی و تنظیمات|
|Git Config|ابزار مدیریت تنظیمات Git|
|User Name|نام نویسنده Commit|
|User Email|ایمیل نویسنده Commit|
|System|سطح تنظیمات کل سیستم|
|Global|سطح تنظیمات کاربر فعلی|
|Local|سطح تنظیمات Repository فعلی|
|Precedence|اولویت|
|Repository|مخزن پروژه|
|Commit|ثبت یک نسخه از تغییرات|
|Author|نویسنده تغییر|
|Committer|ثبت‌کننده Commit|
|Alias|نام مستعار برای دستور|
|Default Branch|شاخه پیش‌فرض|
|Editor|ویرایشگر متن|
|Unset|حذف یک مقدار تنظیماتی|

## **15. تمرین‌ها (Exercises)**

تمرین‌ها را به ترتیب انجام بده. هدف این است که بدون نگاه کردن به پاسخ‌ها بتوانی دستورات را بنویسی.

### **تمرین 1: تنظیم اطلاعات کاربر**

نام و ایمیل خودت را به‌صورت Global تنظیم کن.

سپس با دستور مناسب، هر دو مقدار را مشاهده کن.

### **تمرین 2: تنظیم Branch پیش‌فرض**

نام Branch پیش‌فرض Repositoryهای جدید را روی `main` قرار بده.

یک Repository جدید بساز و بررسی کن که Branch اولیه آن چه نامی دارد.

### **تمرین 3: تفاوت Global و Local**

ابتدا نام خودت را به‌صورت Global تنظیم کن.

سپس یک Repository جدید بساز و نام متفاوتی را برای آن به‌صورت Local تعریف کن.

بررسی کن که:

1. داخل Repository چه نامی نمایش داده می‌شود؟
2. خارج از آن Repository چه نامی نمایش داده می‌شود؟
3. چرا این دو مقدار متفاوت هستند؟

### **تمرین 4: ساخت Alias**

برای دستورهای زیر Alias تعریف کن:

|دستور اصلی|Alias پیشنهادی|
|---|---|
|`git status`|`git st`|
|`git checkout`|`git co`|
|`git branch`|`git br`|
|`git log --oneline`|`git lg`|

سپس Aliasها را اجرا و عملکرد آن‌ها را بررسی کن.

### **تمرین 5: بررسی و حذف تنظیمات**

1. تمام تنظیمات Global را نمایش بده.
2. منبع تنظیم `user.name` را پیدا کن.
3. Alias مربوط به `git st` را حذف کن.
4. بررسی کن که Alias حذف شده باشد.

## **16. پاسخ تمرین‌ها (Exercise Solutions)**

### **پاسخ تمرین 1**

```
git config --global user.name "Ali Ahmadi"
git config --global user.email "ali@example.com"

git config --global user.name
git config --global user.email
```

### **پاسخ تمرین 2**

```
git config --global init.defaultBranch main

mkdir test-project
cd test-project

git init

git branch --show-current
```

خروجی مورد انتظار:

```
main
```

### **پاسخ تمرین 3**

ابتدا تنظیم Global:

```
git config --global user.name "Global User"
```

ساخت Repository:

```
mkdir local-test
cd local-test

git init
```

تنظیم Local:

```
git config --local user.name "Local User"
```

بررسی:

```
git config user.name
```

خروجی:

```
Local User
```

حالا از Repository خارج شو:

```
cd ..
```

بررسی مجدد:

```
git config user.name
```

خروجی:

```
Global User
```

دلیل: تنظیم Local نسبت به Global اولویت بیشتری دارد.

### **پاسخ تمرین 4**

```
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline"
```

برای اجرا:

```
git st
git co main
git br
git lg
```

### **پاسخ تمرین 5**

مشاهده تنظیمات:

```
git config --global --list
```

مشاهده منبع تنظیم:

```
git config --show-origin --get user.name
```

حذف Alias:

```
git config --global --unset alias.st
```

بررسی حذف:

```
git config --global --get alias.st
```

اگر خروجی‌ای نمایش داده نشود و دستور با کد خروج غیرصفر پایان یابد، یعنی مقدار موردنظر پیدا نشده است.

## **17. پروژه کوچک (Mini Project)**

Practical Project

**عنوان پروژه: راه‌اندازی محیط Git برای دو نوع پروژه**

هدف این پروژه، تمرین تنظیمات Global و Local در یک سناریوی واقعی است.

### **سناریو**

فرض کن دو نوع پروژه داری:

- پروژه‌های شخصی
- پروژه‌های کاری

می‌خواهی اطلاعات نویسنده Commitها در این دو دسته متفاوت باشد.

### **مرحله اول: تنظیم اطلاعات عمومی**

```
git config --global user.name "Personal Developer"
git config --global user.email "personal@example.com"
git config --global init.defaultBranch main
git config --global alias.st status
git config --global alias.br branch
```

### **مرحله دوم: ساخت پروژه شخصی**

```
mkdir personal-project
cd personal-project

git init
```

اطلاعات نویسنده را بررسی کن:

```
git config user.name
git config user.email
```

### **مرحله سوم: ساخت پروژه کاری**

از پوشه پروژه شخصی خارج شو:

```
cd ..
```

پروژه کاری را بساز:

```
mkdir work-project
cd work-project

git init
```

اطلاعات Local را تنظیم کن:

```
git config --local user.name "Work Developer"
git config --local user.email "work@example.com"
```

### **مرحله چهارم: بررسی تفاوت تنظیمات**

در پروژه کاری:

```
git config user.name
git config user.email
```

سپس در پروژه شخصی:

```
cd ../personal-project

git config user.name
git config user.email
```

### **مرحله پنجم: بررسی تنظیمات و منابع**

در هر دو Repository اجرا کن:

```
git config --show-origin --list
```

**خروجی مورد انتظار پروژه:**

- پروژه شخصی از تنظیمات Global استفاده کند.
    
- پروژه کاری از تنظیمات Local استفاده کند.
    
- هر دو Repository از Branch پیش‌فرض `main` استفاده کنند.
    
- Aliasهای تعریف‌شده در سطح Global در هر دو Repository قابل استفاده باشند.
    

## **18. سوالات مصاحبه و مرور (Interview Questions)**

**سوال 1: دستور** `git config` **چه کاربردی دارد؟**

پاسخ: برای مشاهده، ایجاد، تغییر و حذف تنظیمات Git مانند نام، ایمیل، Editor و تنظیمات Repository استفاده می‌شود.

**سوال 2: تفاوت** `--global` **و** `--local` **چیست؟**

پاسخ: `--global` تنظیمات را برای تمام Repositoryهای کاربر فعلی اعمال می‌کند؛ اما `--local` فقط روی Repository فعلی اثر دارد.

**سوال 3: اگر یک تنظیم هم در Global و هم در Local تعریف شده باشد، کدام مقدار استفاده می‌شود؟**

پاسخ: مقدار Local؛ زیرا اولویت آن از Global بیشتر است.

**سوال 4: آیا تغییر** `user.name` **باعث تغییر اطلاعات Commitهای قبلی می‌شود؟**

پاسخ: خیر. این تنظیم فقط روی Commitهای جدید اثر می‌گذارد.

**سوال 5: چگونه نام Branch پیش‌فرض Repositoryهای جدید را روی** `main` **قرار می‌دهیم؟**

پاسخ:

```
git config --global init.defaultBranch main
```

## **19. جمع‌بندی فصل**

در این فصل با پیکربندی Git آشنا شدیم و یاد گرفتیم چگونه محیط کاری خود را آماده کنیم.

مهم‌ترین دستورهای این فصل:

|دستور|کاربرد|
|---|---|
|`git config --global user.name "Name"`|تنظیم نام کاربر|
|`git config --global user.email "Email"`|تنظیم ایمیل|
|`git config --list`|مشاهده تنظیمات|
|`git config user.name`|مشاهده نام مؤثر|
|`git config --global --list`|مشاهده تنظیمات Global|
|`git config --local --list`|مشاهده تنظیمات Local|
|`git config --show-origin --list`|مشاهده تنظیمات همراه با منبع|
|`git config --global --unset alias.st`|حذف یک تنظیم|
|`git config --global init.defaultBranch main`|تعیین Branch پیش‌فرض|
|`git config --global alias.st status`|ساخت Alias|

**مهم‌ترین مفهومی که باید به خاطر بسپاری:**

ترتیب اولویت تنظیمات Git به این صورت است:

```
Local > Global > System
```

---