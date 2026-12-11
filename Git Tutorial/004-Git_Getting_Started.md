# **🚀 فصل 4 - شروع کار با Git (Git Getting Started)**

## **1. مقدمه**

تا اینجا با Git آشنا شدیم، آن را نصب کردیم و تنظیمات اولیه‌اش را انجام دادیم. حالا زمان آن رسیده که اولین پروژه خود را تحت مدیریت Git قرار دهیم.

در این فصل یاد می‌گیریم:

- چگونه یک پوشه برای پروژه ایجاد کنیم.
- چگونه وارد پوشه پروژه شویم.
- چگونه Git را در یک پوشه فعال کنیم.
- Repository چیست و چه نقشی دارد؟
- پوشه مخفی `.git` چیست و چه اطلاعاتی در آن ذخیره می‌شود؟
- چگونه مطمئن شویم Git به‌درستی برای پروژه راه‌اندازی شده است؟

در پایان این فصل، یک Repository محلی خواهیم داشت که آماده مدیریت فایل‌ها و ثبت تغییرات است.

## **2. مراحل شروع کار با Git**

برای شروع کار با Git سه مرحله اصلی داریم:

1. **ایجاد پوشه پروژه (Create Project Folder)**
    یک پوشه برای نگهداری فایل‌های پروژه ایجاد می‌کنیم.
2. **ورود به پوشه پروژه (Navigate to Folder)**
    ترمینال را به مسیر پوشه پروژه منتقل می‌کنیم.
3. **ایجاد Repository (Initialize Git)**
    با دستور `git init`، Git را برای آن پوشه فعال می‌کنیم.

در ادامه هر مرحله را به‌صورت عملی بررسی می‌کنیم.

## **3. ایجاد پوشه پروژه (Creating a Project Folder)**

اولین قدم، ایجاد یک پوشه برای پروژه است.

برای این کار از دستور `mkdir` استفاده می‌کنیم.

### **3.1. دستور mkdir**

ساختار دستور:

```
mkdir folder-name
```

مثال:

```
mkdir myproject
```

این دستور پوشه‌ای با نام `myproject` در مسیر فعلی ترمینال ایجاد می‌کند.

### **3.2. ورود به پوشه با cd**

بعد از ساخت پوشه، باید وارد آن شویم.

برای این کار از دستور `cd` استفاده می‌کنیم:

```
cd myproject
```

حالا مسیر کاری فعلی ترمینال، پوشه `myproject` است.

### **3.3. بررسی مسیر فعلی**

برای اطمینان از اینکه داخل پوشه درست هستیم، می‌توانیم از دستور `pwd` استفاده کنیم:

```
pwd
```

خروجی نمونه:

```
/home/ali/myproject
```

در Windows با Git Bash نیز ممکن است خروجی مشابه زیر ببینید:

```
/c/Users/Ali/myproject
```

### **3.4. اجرای مراحل به‌صورت یکجا**

می‌توانیم ساخت پوشه و ورود به آن را پشت سر هم انجام دهیم:

```
mkdir myproject
cd myproject
```

یا در محیط‌های سازگار با Bash:

```
mkdir myproject && cd myproject
```

علامت `&&` باعث می‌شود دستور دوم فقط در صورت موفقیت دستور اول اجرا شود.

### **3.5. باز کردن Git Bash در پوشه پروژه (Windows)**

اگر از Windows استفاده می‌کنید، لازم نیست حتماً مسیر پوشه را با دستور `cd` وارد کنید.

می‌توانید:

1. File Explorer را باز کنید.
2. وارد پوشه پروژه شوید.
3. روی فضای خالی پوشه راست‌کلیک کنید.
4. گزینه **Open Git Bash Here** را انتخاب کنید.

در این حالت Git Bash مستقیماً در مسیر همان پوشه باز می‌شود.

[Uploading large files to GitHub using LFS | by Kiel Dang | Medium](https://images.openai.com/static-rsc-4/EeambJdzyxstDEcVUQ1nm1qdziRuZPWSa3o-ZxUJbXh4ZEDAnOPEQCzaBaLEi5t86Shk8Y_VMUXeFHHP3JHl9JPJ0MYrhBdghonkTDTemM4JIOl4BjUKBoO1V9K73C853B3NWw6tMhkohlRSvYKYo6TsSRKl9ANiMle57vrfdf8?purpose=inline)

[medium.com](https://medium.com/%40kirudang/uploading-large-files-to-github-using-lfs-1cd3707a6474?utm_source=chatgpt.com)

**نکته:** در نسخه‌های مختلف Windows و Git ممکن است محل یا عنوان این گزینه کمی متفاوت باشد.

## **4. ایجاد اولین Repository با git init**

بعد از ورود به پوشه پروژه، باید Git را برای آن فعال کنیم.

برای این کار از دستور زیر استفاده می‌کنیم:

```
git init
```

این دستور مخفف Initialize Git Repository است.

### **4.1. اجرای دستور**

فرض کنیم داخل پوشه `myproject` هستیم:

```
git init
```

خروجی نمونه:

```
Initialized empty Git repository in /home/ali/myproject/.git/
```

این پیام نشان می‌دهد که یک Repository خالی ایجاد شده است.

### **4.2. منظور از Empty Repository چیست؟**

وقتی یک Repository جدید ایجاد می‌کنیم، هنوز هیچ Commitای در تاریخچه آن وجود ندارد.

به همین دلیل Git آن را یک Repository خالی معرفی می‌کند.

این به معنی خالی بودن پوشه پروژه نیست؛ بلکه به این معنی است که هنوز هیچ نسخه‌ای در تاریخچه Git ثبت نشده است.

### **4.3. آیا git init فایل‌های پروژه را حذف یا جابه‌جا می‌کند؟**

خیر.

دستور `git init` فایل‌های موجود در پوشه را حذف نمی‌کند و آن‌ها را به محل دیگری منتقل نمی‌کند.

این دستور فقط ساختار داخلی Git را در پوشه پروژه ایجاد می‌کند تا بتواند تغییرات فایل‌ها را مدیریت کند.

## **5. Repository چیست؟**

Repository یا مخزن، محیطی است که Git از طریق آن فایل‌ها و تاریخچه تغییرات یک پروژه را مدیریت می‌کند.

یک Repository معمولاً شامل دو بخش مفهومی است:

1. فایل‌ها و پوشه‌های پروژه که در Working Directory قرار دارند.
2. اطلاعات داخلی Git که در پوشه `.git` ذخیره می‌شوند.

برای مثال، ساختار یک پروژه می‌تواند چنین باشد:

```
myproject/
│
├── index.html
├── style.css
├── script.js
│
└── .git/
```

در این ساختار:

- `index.html`، `style.css` و `script.js` فایل‌های پروژه هستند.
- `.git` اطلاعات داخلی Repository را نگهداری می‌کند.

### **5.1. Repository چه کاری انجام می‌دهد؟**

Git از Repository برای مدیریت تاریخچه پروژه استفاده می‌کند.

با استفاده از آن می‌توانیم:

- تغییرات فایل‌ها را بررسی کنیم.
- نسخه‌های مختلف پروژه را ثبت کنیم.
- به نسخه‌های قبلی بازگردیم.
- Branch ایجاد کنیم.
- تغییرات را با دیگر توسعه‌دهندگان به اشتراک بگذاریم.

### **5.2. تفاوت Project Folder و Git Repository**

هر پوشه‌ای لزوماً Git Repository نیست.

برای مثال:

```
myproject/
├── index.html
└── style.css
```

این پوشه به‌تنهایی یک پوشه معمولی است.

اما بعد از اجرای:

```
git init
```

Git Repository درون آن ایجاد می‌شود.

بنابراین می‌توان گفت:

- Project Folder: محل نگهداری فایل‌های پروژه.
- Git Repository: ساختاری که Git برای مدیریت فایل‌ها و تاریخچه پروژه ایجاد می‌کند.

Repository می‌تواند یک پوشه پروژه موجود باشد که با `git init` به Git Repository تبدیل شده است.

## **6. پوشه مخفی .git چیست؟**

یکی از مهم‌ترین اتفاقاتی که هنگام اجرای `git init` رخ می‌دهد، ایجاد پوشه‌ای به نام `.git` است.

این پوشه محل ذخیره اطلاعات داخلی Git است.

```
myproject/
│
├── index.html
├── style.css
│
└── .git/
```

### **6.1. چه اطلاعاتی داخل .git قرار دارد؟**

پوشه `.git` اطلاعات مهمی را نگهداری می‌کند، از جمله:

|بخش|کاربرد|
|---|---|
|`HEAD`|مشخص می‌کند HEAD به کدام مرجع اشاره دارد.|
|`config`|تنظیمات مخصوص Repository|
|`objects/`|ذخیره اشیای داخلی Git|
|`refs/`|نگهداری مراجع Branchها و Tagها|
|`hooks/`|محل قرارگیری Hookهای Git|
|`index`|اطلاعات مربوط به Staging Area|

ساختار دقیق این پوشه ممکن است با توجه به نسخه Git و تنظیمات Repository متفاوت باشد.

### **6.2. چرا پوشه .git مخفی است؟**

در سیستم‌عامل‌های مبتنی بر Unix، نام‌هایی که با نقطه شروع می‌شوند، معمولاً به‌عنوان فایل یا پوشه مخفی در نظر گرفته می‌شوند.

به همین دلیل پوشه `.git` در نمایش عادی فایل‌ها دیده نمی‌شود.

### **6.3. نمایش پوشه .git در Linux و macOS**

برای مشاهده فایل‌ها و پوشه‌های مخفی از دستور زیر استفاده می‌کنیم:

```
ls -a
```

خروجی نمونه:

```
.  ..  .git
```

اگر فایل‌های پروژه نیز وجود داشته باشند:

```
.  ..  .git  index.html  style.css
```

گزینه `-a` مخفف All است و فایل‌های مخفی را نیز نمایش می‌دهد.

### **6.4. نمایش پوشه .git در Windows**

در Windows می‌توانید از File Explorer استفاده کنید:

1. وارد پوشه پروژه شوید.
2. به بخش View بروید.
3. گزینه Show را انتخاب کنید.
4. گزینه Hidden items را فعال کنید.

اکنون پوشه `.git` قابل مشاهده خواهد بود.

[How to turn on hidden files and folders on Windows](https://images.openai.com/static-rsc-4/jPKVCJ2o5tyLZicYaChVQfuEWVjEGjCSKHp1Z7ERIjXMQskKVXRqQlb3TP9qGYVON99NvnAnZrjkwjwNaOFClPrMd1KDkpRyROgFZp4XqF4VxvAAfc72sZW-kxzv1YfeoqVRzzXEBu1wTvPQkI6xQLPMMt3RLqNPjgy6ghDplmc?purpose=inline)

[autodesk.com](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/How-to-enable-hidden-files-and-folders-on-Windows.html?utm_source=chatgpt.com)

### **6.5. آیا باید پوشه .git را تغییر دهیم؟**

معمولاً خیر.

پوشه `.git` بخش اصلی ساختار داخلی Repository است. حذف یا تغییر دستی فایل‌های آن ممکن است باعث آسیب دیدن تاریخچه یا ساختار Repository شود.

**نکته بسیار مهم:** اگر پوشه `.git` را حذف کنید، فایل‌های معمولی پروژه باقی می‌مانند، اما اطلاعات Repository و تاریخچه Git آن پوشه از بین می‌رود.

## **7. بررسی وضعیت Repository**

بعد از اجرای `git init` بهتر است مطمئن شویم Git پروژه را شناسایی کرده است.

برای این کار از دستور زیر استفاده می‌کنیم:

```
git status
```

خروجی نمونه:

```
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

این خروجی چند نکته مهم را نشان می‌دهد:

- `On branch main`: در حال حاضر روی Branch با نام `main` قرار داریم.
- `No commits yet`: هنوز هیچ Commitای ثبت نشده است.
- `nothing to commit`: در حال حاضر تغییری برای ثبت در تاریخچه وجود ندارد.

اگر نام Branch پیش‌فرض را در فصل قبل روی `main` تنظیم نکرده باشید، ممکن است نام دیگری مانند `master` نمایش داده شود.

### **7.1. بررسی اینکه داخل Repository هستیم یا نه**

یکی از روش‌های مناسب برای بررسی Repository فعلی:

```
git rev-parse --is-inside-work-tree
```

اگر داخل یک Git Repository باشید، خروجی زیر را دریافت می‌کنید:

```
true
```

برای مشاهده مسیر ریشه Repository:

```
git rev-parse --show-toplevel
```

خروجی نمونه:

```
/home/ali/myproject
```

این دستور حتی اگر داخل یکی از زیرپوشه‌های پروژه باشید، مسیر ریشه Repository را نمایش می‌دهد.

### **7.2. تفاوت مسیر فعلی با ریشه Repository**

فرض کنید ساختار پروژه به این صورت است:

```
myproject/
│
├── index.html
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

اگر داخل پوشه `css` باشید:

```
cd myproject/css
```

دستور زیر:

```
pwd
```

مسیر پوشه `css` را نمایش می‌دهد.

اما دستور:

```
git rev-parse --show-toplevel
```

مسیر `myproject` را نمایش می‌دهد؛ چون آن پوشه ریشه Repository است.

## **8. اجرای git init در پوشه‌های مختلف**

دستور `git init` همیشه در پوشه‌ای که ترمینال در آن قرار دارد، Repository ایجاد می‌کند.

برای مثال:

```
mkdir project-a
mkdir project-b
```

اگر وارد `project-a` شویم:

```
cd project-a
git init
```

Repository داخل `project-a` ایجاد می‌شود.

اما اگر به پوشه دیگری برویم و دستور را اجرا کنیم:

```
cd ../project-b
git init
```

Repository جدید داخل `project-b` ساخته می‌شود.

### **8.1. اجرای مجدد git init**

اگر پوشه از قبل Git Repository باشد، اجرای دوباره دستور:

```
git init
```

معمولاً Repository جدیدی با تاریخچه جداگانه ایجاد نمی‌کند؛ بلکه ساختار موجود را دوباره مقداردهی اولیه یا بررسی می‌کند.

بنابراین اجرای مجدد آن برای Repository موجود معمولاً مشکلی ایجاد نمی‌کند.

با این حال، برای شروع کار روزمره لازم نیست مرتباً `git init` را اجرا کنید.

### **8.2. ایجاد Repository در مسیر مشخص**

می‌توانیم مسیر پوشه موردنظر را مستقیماً به دستور بدهیم:

```
git init myproject
```

این دستور در صورت نبود پوشه، آن را ایجاد می‌کند و Repository را در آن مقداردهی اولیه می‌کند.

همچنین می‌توانیم مسیر مشخصی را وارد کنیم:

```
git init /path/to/myproject
```

در Windows با Git Bash:

```
git init /c/Users/Ali/Documents/myproject
```

## **9. تفاوت git init و git clone**

این دو دستور هر دو برای شروع کار با Repository استفاده می‌شوند، اما کاربرد متفاوتی دارند.

| ویژگی                     | `git init`            | `git clone`                    |
| ------------------------- | --------------------- | ------------------------------ |
| کاربرد                    | ایجاد Repository جدید | دریافت یک Repository موجود     |
| نیاز به Repository آنلاین | خیر                   | معمولاً بله                    |
| تاریخچه قبلی              | ندارد                 | تاریخچه موجود را دریافت می‌کند |
| کاربرد رایج               | شروع پروژه جدید       | شروع همکاری روی پروژه موجود    |
| ایجاد پوشه `.git`         | بله                   | بله                            |

### **مثال git init**

```
mkdir myproject
cd myproject
git init
```

در این حالت یک Repository جدید و محلی ایجاد می‌کنیم.

### **مثال git clone**

```
git clone https://github.com/user/repository.git
```

در این حالت یک کپی محلی از Repository موجود دریافت می‌کنیم.

**نکته:** `git clone` صرفاً فایل‌ها را دانلود نمی‌کند؛ بلکه اطلاعات Repository و تاریخچه قابل دریافت آن را نیز به محیط محلی منتقل می‌کند.

## **10. مدیریت خطاهای رایج هنگام شروع کار**

### **10.1. خطای git: command not found**

نمونه خطا:

```
git: command not found
```

یا در Windows:

```
'git' is not recognized as an internal or external command
```

دلایل احتمالی:

- Git نصب نشده است.
- مسیر Git به PATH اضافه نشده است.
- ترمینال پس از نصب مجدداً باز نشده است.

راه‌حل:

```
git --version
```

اگر Git شناسایی نشد، نصب و PATH را بررسی کنید.

### **10.2. خطای Permission Denied**

نمونه:

```
Permission denied
```

این خطا ممکن است به دلیل نداشتن مجوز نوشتن در پوشه مقصد رخ دهد.

راه‌حل‌های مناسب:

- از پوشه‌ای استفاده کنید که اجازه نوشتن در آن دارید.
- دسترسی‌های پوشه را بررسی کنید.
- در صورت نیاز و با آگاهی از پیامدها، از دسترسی مدیریتی استفاده کنید.

**نکته:** استفاده از `sudo` یا اجرای ترمینال به‌عنوان Administrator راه‌حل عمومی برای تمام خطاهای Permission نیست.

### **10.3. خطای Repository داخل Repository دیگر**

فرض کنید یک Repository دارید:

```
parent-project/
└── .git/
```

حالا داخل آن یک پوشه دیگر ایجاد می‌کنید و دوباره `git init` اجرا می‌کنید:

```
parent-project/
│
├── .git/
│
└── child-project/
    └── .git/
```

اکنون یک Repository تو‌در‌تو ایجاد شده است.

این وضعیت ممکن است باعث سردرگمی در مدیریت فایل‌ها شود؛ زیرا پوشه فرزند Repository مستقل خودش را دارد.

اگر قصد ساخت Repository مستقل ندارید، قبل از اجرای `git init` بررسی کنید که درون Repository دیگری قرار نداشته باشید:

```
git rev-parse --show-toplevel
```

اگر دستور موفق شود، مسیر ریشه Repository فعلی را نمایش می‌دهد.

## **11. نکات حرفه‌ای (Beyond the Source)**

### **11.1. تفاوت Working Directory و Repository**

این دو اصطلاح را نباید با یکدیگر اشتباه بگیریم.

**Working Directory** همان محیطی است که فایل‌های پروژه را در آن مشاهده و ویرایش می‌کنیم.

**Repository** ساختار Git برای نگهداری اطلاعات و تاریخچه پروژه است.

برای درک بهتر، ساختار زیر را در نظر بگیر:

```
myproject/
│
├── index.html
├── style.css
│
└── .git/
```

در این مثال:

- `index.html` و `style.css` بخشی از Working Directory هستند.
- `.git` اطلاعات داخلی Git را نگهداری می‌کند.

### **11.2. ایجاد Repository بدون تغییر تنظیمات پیش‌فرض**

در فصل قبل با این دستور آشنا شدیم:

```
git config --global init.defaultBranch main
```

اما می‌توانیم هنگام اجرای `git init` نیز نام Branch اولیه را مشخص کنیم:

```
git init --initial-branch=main
```

یا از شکل کوتاه‌تر استفاده کنیم:

```
git init -b main
```

این روش برای زمانی مناسب است که می‌خواهیم فقط یک Repository خاص را با نام Branch مشخص ایجاد کنیم.

### **11.3. بررسی مسیر Git Directory**

برای مشاهده مسیر پوشه داخلی Git:

```
git rev-parse --git-dir
```

خروجی ممکن است به این صورت باشد:

```
.git
```

اگر داخل یک Repository باشید، این دستور مسیر Git Directory مربوط به آن را نمایش می‌دهد.

### **11.4. تفاوت git init با ثبت اولین Commit**

اجرای:

```
git init
```

فقط Repository را ایجاد می‌کند.

این دستور به‌تنهایی هیچ فایل پروژه‌ای را وارد تاریخچه نمی‌کند.

برای ثبت اولین نسخه پروژه در آینده باید مراحل زیر را انجام دهیم:

```
git add .
git commit -m "Initial commit"
```

این سه مفهوم را به خاطر بسپار:

| دستور        | عملکرد                         |
| ------------ | ------------------------------ |
| `git init`   | ایجاد Repository               |
| `git add`    | آماده‌سازی تغییرات برای Commit |
| `git commit` | ثبت تغییرات در تاریخچه         |

جزئیات `git add` و `git commit` را در فصل‌های بعد به‌صورت مستقل بررسی می‌کنیم.

### **11.5. آیا می‌توان Repository را از یک پوشه معمولی خارج کرد؟**

بله. اگر بخواهید Git دیگر آن پوشه را به‌عنوان Repository مدیریت نکند، حذف پوشه `.git` باعث حذف اطلاعات Repository می‌شود.

اما این کار تاریخچه Commitها، Branchها و تنظیمات Local را نیز از بین می‌برد.

بنابراین پیش از انجام آن باید از اطلاعات مهم نسخه پشتیبان داشته باشید.

## **12. واژه‌نامه (Glossary)**

| اصطلاح            | معنی                     |
| ----------------- | ------------------------ |
| Getting Started   | شروع کار                 |
| Project Folder    | پوشه پروژه               |
| Directory         | دایرکتوری یا پوشه        |
| `mkdir`           | ایجاد پوشه               |
| `cd`              | تغییر مسیر فعلی          |
| `pwd`             | نمایش مسیر فعلی          |
| Initialize        | مقداردهی اولیه           |
| `git init`        | ایجاد Git Repository     |
| Repository        | مخزن مدیریت نسخه         |
| Working Directory | محیط کاری پروژه          |
| Git Directory     | پوشه اطلاعات داخلی Git   |
| Hidden Folder     | پوشه مخفی                |
| `.git`            | پوشه داخلی Git           |
| `git status`      | نمایش وضعیت Repository   |
| Root Directory    | ریشه پروژه یا Repository |
| `git clone`       | دریافت کپی یک Repository |
| Nested Repository | Repository تو‌در‌تو      |
| Commit            | ثبت یک نسخه از تغییرات   |

## **13. تمرین‌ها (Exercises)**

### **تمرین 1: ساخت اولین Repository**

یک پوشه با نام `first-git-project` ایجاد کن.

سپس:

1. وارد پوشه شو.
2. Git را در آن مقداردهی اولیه کن.
3. وضعیت Repository را بررسی کن.
4. مسیر ریشه Repository را نمایش بده.

### **تمرین 2: بررسی پوشه .git**

داخل Repository تمرین اول:

1. فایل‌ها و پوشه‌های مخفی را نمایش بده.
2. وجود پوشه `.git` را بررسی کن.
3. فایل `config` را در پوشه `.git` پیدا کن.
4. محتوای فایل تنظیمات Local را مشاهده کن.

### **تمرین 3: ایجاد Repository با Branch مشخص**

یک Repository جدید با نام `second-project` ایجاد کن.

این بار هنگام اجرای `git init`، نام Branch اولیه را مستقیماً روی `main` قرار بده.

سپس Branch فعلی را بررسی کن.

### **تمرین 4: بررسی تفاوت مسیرها**

ساختار زیر را ایجاد کن:

```
my-project/
│
├── index.html
│
└── css/
    └── style.css
```

داخل پوشه `css` قرار بگیر و دستورات زیر را اجرا کن:

```
pwd
git rev-parse --show-toplevel
```

تفاوت خروجی این دو دستور را توضیح بده.

### **تمرین 5: تشخیص Repository**

دو پوشه به نام‌های `project-a` و `project-b` ایجاد کن.

فقط در `project-a` دستور `git init` را اجرا کن.

حالا بررسی کن:

- کدام پوشه Repository است؟
- اجرای `git status` در هر پوشه چه نتیجه‌ای دارد؟
- دستور `git rev-parse --is-inside-work-tree` در هر پوشه چه خروجی‌ای می‌دهد؟

## **14. پاسخ تمرین‌ها (Exercise Solutions)**

### **پاسخ تمرین 1**

```
mkdir first-git-project
cd first-git-project

git init

git status

git rev-parse --show-toplevel
```

### **پاسخ تمرین 2**

در Linux و macOS یا Git Bash:

```
ls -a
```

مشاهده فایل تنظیمات:

```
cat .git/config
```

خروجی ممکن است مشابه این باشد:

```
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
```

مقادیر دقیق ممکن است با توجه به سیستم‌عامل و تنظیمات Git متفاوت باشند.

### **پاسخ تمرین 3**

```
mkdir second-project
cd second-project

git init -b main

git branch --show-current
```

خروجی:

```
main
```

### **پاسخ تمرین 4**

```
mkdir my-project
cd my-project

git init

mkdir css

touch index.html
touch css/style.css

cd css

pwd
git rev-parse --show-toplevel
```

خروجی نمونه:

```
/home/ali/my-project/css
/home/ali/my-project
```

دستور اول مسیر فعلی ترمینال را نمایش می‌دهد؛ اما دستور دوم مسیر ریشه Repository را نشان می‌دهد.

### **پاسخ تمرین 5**

ساخت پوشه‌ها:

```
mkdir project-a
mkdir project-b
```

ایجاد Repository:

```
cd project-a
git init
```

بررسی پروژه اول:

```
git rev-parse --is-inside-work-tree
```

خروجی:

```
true
```

بررسی پروژه دوم:

```
cd ../project-b

git rev-parse --is-inside-work-tree
```

خروجی:

```
fatal: not a git repository
```

بنابراین `project-a` یک Repository است و `project-b` هنوز یک پوشه معمولی محسوب می‌شود.

## **15. پروژه کوچک (Mini Project)**

Practical Project

**عنوان: ایجاد اولین Repository برای یک وب‌سایت شخصی**

هدف این پروژه، ایجاد یک ساختار واقعی برای یک پروژه وب و آماده‌سازی آن با Git است.

### **مرحله اول: ایجاد پوشه پروژه**

```
mkdir personal-website
cd personal-website
```

### **مرحله دوم: ایجاد Repository**

```
git init -b main
```

### **مرحله سوم: ایجاد ساختار پروژه**

```
personal-website/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
```

برای ایجاد این ساختار با دستورات ترمینال:

```
mkdir css
mkdir js
mkdir images

touch index.html
touch css/style.css
touch js/script.js
```

اگر از Windows CMD استفاده می‌کنی، می‌توانی به‌جای `touch` از دستور زیر استفاده کنی:

```
type nul > index.html
```

### **مرحله چهارم: بررسی Repository**

```
git status
```

در این مرحله باید فایل‌های جدید را در وضعیت Untracked مشاهده کنی.

### **مرحله پنجم: بررسی مسیرها**

```
pwd

git rev-parse --show-toplevel

git rev-parse --git-dir
```

### **مرحله ششم: بررسی ساختار داخلی Git**

در Git Bash یا Linux/macOS:


```
ls -a
```

و:

```
ls .git
```

### **خروجی مورد انتظار**

در پایان باید:

- یک پوشه پروژه وب داشته باشی.
- Git در آن مقداردهی اولیه شده باشد.
- Branch اولیه `main` باشد.
- پوشه `.git` وجود داشته باشد.
- فایل‌های پروژه در Working Directory قرار داشته باشند.
- Git بتواند فایل‌های جدید را شناسایی کند.

**نکته:** در این پروژه هنوز اولین Commit را ثبت نمی‌کنیم؛ این کار را در فصل‌های بعدی یاد می‌گیریم.

## **16. سوالات مصاحبه و مرور (Interview Questions)**

**سوال 1: دستور** `git init` **چه کاری انجام می‌دهد؟**

پاسخ: یک Git Repository جدید در پوشه فعلی ایجاد می‌کند یا Repository موجود را دوباره مقداردهی اولیه می‌کند.

**سوال 2: پوشه** `.git` **چه کاربردی دارد؟**

پاسخ: اطلاعات داخلی Git مانند تنظیمات Repository، اشیای Git، مراجع Branchها و اطلاعات مربوط به تاریخچه را نگهداری می‌کند.

**سوال 3: آیا اجرای** `git init` **باعث ثبت اولین Commit می‌شود؟**

پاسخ: خیر. این دستور فقط Repository را ایجاد می‌کند. برای ثبت Commit باید ابتدا تغییرات را Stage و سپس Commit کنیم.

**سوال 4: تفاوت** `git init` **و** `git clone` **چیست؟**

پاسخ: `git init` یک Repository جدید ایجاد می‌کند؛ اما `git clone` یک Repository موجود را دریافت و در محیط محلی کپی می‌کند.

**سوال 5: دستور** `git rev-parse --show-toplevel` **چه کاربردی دارد؟**

پاسخ: مسیر ریشه Repository فعلی را نمایش می‌دهد.

## **17. جمع‌بندی فصل**

در این فصل اولین قدم عملی خود را با Git برداشتیم.

مهم‌ترین دستورهای این فصل:

| دستور                                 | کاربرد                                |
| ------------------------------------- | ------------------------------------- |
| `mkdir myproject`                     | ایجاد پوشه                            |
| `cd myproject`                        | ورود به پوشه                          |
| `pwd`                                 | نمایش مسیر فعلی                       |
| `git init`                            | ایجاد Repository                      |
| `git init -b main`                    | ایجاد Repository با Branch اولیه main |
| `git status`                          | مشاهده وضعیت Repository               |
| `ls -a`                               | نمایش فایل‌ها و پوشه‌های مخفی         |
| `git rev-parse --is-inside-work-tree` | بررسی قرار داشتن داخل Repository      |
| `git rev-parse --show-toplevel`       | نمایش ریشه Repository                 |
| `git rev-parse --git-dir`             | نمایش مسیر Git Directory              |
| `git clone`                           | دریافت Repository موجود               |

**گردش کار پایه‌ای که باید به خاطر بسپاری:**

```
Create Folder
      ↓
Navigate to Folder
      ↓
Initialize Git
      ↓
Git Repository Created
      ↓
Check Repository Status
```

از این مرحله به بعد می‌توانیم فایل‌های پروژه را به Git معرفی کنیم و تغییرات آن‌ها را مدیریت کنیم.

---