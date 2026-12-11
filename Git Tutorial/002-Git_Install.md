# **💻 فصل 2 - نصب Git و راه‌اندازی محیط اجرا (Git Install)**

در این فصل یاد می‌گیری Git را روی سیستم‌عامل‌های مختلف نصب کنی، محیط اجرای آن را بشناسی، نصب را بررسی کنی و مشکلات رایج را برطرف کنی.
همچنین با مفاهیمی مانند Git Bash، PATH، Default Editor و Line Endings آشنا می‌شوی.

## **1. مقدمه (Introduction)**

### **Git چرا باید نصب شود؟**

Git یک نرم‌افزار مستقل است که برای مدیریت نسخه پروژه‌ها استفاده می‌شود.
برای اجرای دستورات Git باید ابتدا آن را روی سیستم‌عامل خود نصب کنیم.
پس از نصب، می‌توانیم از طریق محیط‌های مختلف با Git کار کنیم:

- **Terminal:** ترمینال سیستم‌عامل‌های macOS و Linux.
- **Command Prompt (CMD):** خط فرمان ویندوز.
- **PowerShell:** محیط خط فرمان و اسکریپت‌نویسی ویندوز.
- **Git Bash:** محیط خط فرمان مخصوص Git در Windows.
- **IDE و Code Editor:** محیط‌هایی مانند Visual Studio Code که امکان استفاده از Git را فراهم می‌کنند.

### **سیستم‌عامل‌های پشتیبانی‌شده**

Git برای سیستم‌عامل‌های اصلی در دسترس است:

|سیستم‌عامل|روش نصب|
|---|---|
|Windows|دانلود و اجرای Installer|
|macOS|Homebrew یا Installer|
|Linux|Package Manager|

### **پیش‌نیازها**

برای نصب Git به موارد زیر نیاز داری:

- دسترسی به اینترنت برای دریافت فایل نصب یا بسته نرم‌افزاری.
- دسترسی مناسب برای نصب نرم‌افزار.
- آشنایی مقدماتی با Terminal یا Command Prompt.

## **2. توضیح مفهومی (Main Explanation)**

### **2.1. نصب Git در Windows**

برای نصب Git در ویندوز، می‌توانیم از Installer رسمی استفاده کنیم.

[AI探索系列之一：Windows11使用Claude Code - 信息安全知识库](https://images.openai.com/static-rsc-4/13ric0TQ3C3mlpsk5NbCGY3KMkzJsyGkXHOhyRQFC0tr3VGRYXZQLbSP-2vbnT-ivlQRvyPL6FmjJsDwCeA0rNYwxxDgZwkwXI2Fk9LWf_aaSazR5ZMkzEvmQSRx953eP2hhYsYXvsbcuC8Ew8BDfK8hlkVfJVKd2regahn0KSE?purpose=inline)

[gm7.org](https://www.gm7.org/archives/39148?utm_source=chatgpt.com)

**مرحله اول: دریافت Git**

به وب‌سایت رسمی Git مراجعه کن:

[Git Official Website](https://git-scm.com/install/windows?utm_source=chatgpt.com)

نسخه متناسب با معماری سیستم خود را دریافت کن.
معمولاً برای کامپیوترهای امروزی، نسخه 64-bit مناسب است.

**مرحله دوم: اجرای Installer**

پس از دانلود فایل نصب، آن را اجرا کن.
در طول نصب چندین گزینه مشاهده خواهی کرد.
در حالت معمول می‌توانی تنظیمات پیشنهادی Installer را حفظ کنی؛ اما بهتر است گزینه‌های مهم را بشناسی.

[Git Installation](https://images.openai.com/static-rsc-4/b4muj6KyvViXOmTtwFHJEv43s4r6Jt6OWdZzByYR0hUO3RYx6Y1LPJoOxFim_9erDV4bDJc-_9coFTliBw5eDwPLr_YILEoCRrMlhdr3KvZmPtjXUdvA-JaWBrqi19coHTq_bSOh0DyKCDTbjR-putMPFeIAS2U1LwYAnGSeCcw?purpose=inline)

[tutorialspoint.com](https://www.tutorialspoint.com/git/git-installation.htm?utm_source=chatgpt.com)

**مرحله سوم: انتخاب اجزای نصب**

بسته به نسخه Installer، ممکن است گزینه‌هایی مانند موارد زیر را مشاهده کنی:

- Git Bash Here
- Git GUI Here
- Git LFS
- Associate .git* configuration files
- Associate .sh files

توضیح:

|گزینه|کاربرد|
|---|---|
|Git Bash Here|امکان بازکردن Git Bash از منوی راست‌کلیک پوشه|
|Git GUI Here|بازکردن رابط گرافیکی Git|
|Git LFS|پشتیبانی از مدیریت فایل‌های بزرگ|
|Associate .git*|مرتبط‌کردن فایل‌های پیکربندی Git با برنامه مربوط|
|Associate .sh|مرتبط‌کردن فایل‌های Shell Script با محیط مناسب|

این گزینه‌ها بسته به نسخه Git ممکن است متفاوت باشند.

**مرحله چهارم: انتخاب Editor**

در طول نصب ممکن است از تو خواسته شود ویرایشگر پیش‌فرض Git را انتخاب کنی.

برای مثال:

- Vim
- Visual Studio Code
- Notepad
- Notepad++

این ویرایشگر زمانی استفاده می‌شود که Git بخواهد متنی مانند پیام Commit را از طریق یک ویرایشگر خارجی دریافت کند.

اگر Visual Studio Code را انتخاب کنی، می‌توانی پیام Commit را در محیط آن بنویسی.

**مرحله پنجم: تنظیم PATH**

یکی از مهم‌ترین مراحل نصب، انتخاب نحوه دسترسی به Git از طریق PATH است.

معمولاً گزینه‌ای با عنوان زیر مشاهده می‌کنی:

`Git from the command line and also from 3rd-party software`

این گزینه پیشنهاد مناسبی برای اکثر کاربران است.

با انتخاب آن می‌توانی Git را از محیط‌هایی مانند CMD، PowerShell و نرم‌افزارهای دیگر اجرا کنی.

**مرحله ششم: تنظیم Line Endings**

در Installer ویندوز ممکن است گزینه‌ای با عنوان زیر نمایش داده شود:

`Checkout Windows-style, commit Unix-style line endings`

این گزینه رفتار Git را هنگام دریافت و ثبت فایل‌های متنی مشخص می‌کند.

درباره آن در بخش‌های بعدی توضیح می‌دهیم.

**مرحله هفتم: تکمیل نصب**

پس از انتخاب تنظیمات:

1. گزینه Next را انتخاب کن.
2. مراحل نصب را ادامه بده.
3. منتظر بمان تا نصب تکمیل شود.
4. در پایان Git Bash را اجرا کن.

[Getting Started with Git Bash | Tower Blog](https://images.openai.com/static-rsc-4/5OwIjNf-8CF2DjGSbLVkBqkj8fQskeMMBwtcKTFTdHrhk93TAmLbeXqiAFd5-VZGMW9ohcjQTW70134Br-_85X-a9UyMWBaFezDeSNSSTkr1TR4t_4mTLzrB6mCPbHlM1NHnyGje1J-aMsNzNWsk-UKrjKXKaQwXpENad3NpmDQ?purpose=inline)

[git-tower.com](https://www.git-tower.com/blog/git-bash?utm_source=chatgpt.com)

نصب Git در Windows

اکنون Git روی سیستم نصب شده است.

### **2.2. نصب Git در macOS**

برای نصب Git در macOS چند روش وجود دارد.

#### **روش اول: استفاده از Homebrew**

Homebrew یک Package Manager محبوب برای نصب و مدیریت نرم‌افزارها در macOS است.

ابتدا Terminal را باز کن.

سپس دستور زیر را اجرا کن:

```
brew install git
```

این دستور Git را از طریق Homebrew نصب می‌کند.

برای بررسی نصب:

```
git --version
```

#### **روش دوم: استفاده از Installer**

می‌توانی از صفحه رسمی نصب Git برای macOS نیز استفاده کنی:

[Git for macOS](https://git-scm.com/install/mac?utm_source=chatgpt.com)

نسخه مناسب را دریافت و مراحل نصب را دنبال کن.

#### **روش سوم: استفاده از Xcode Command Line Tools**

macOS ابزارهای توسعه‌ای به نام Xcode Command Line Tools دارد که شامل Git نیز می‌شود.

برای بررسی یا نصب این ابزارها:

```
xcode-select --install
```

اگر ابزارها نصب نباشند، پنجره نصب آن‌ها نمایش داده می‌شود.

پس از تکمیل نصب:

```
git --version
```

**نکته:** در macOS ممکن است چند نسخه Git روی سیستم وجود داشته باشد. دستور `which git` مشخص می‌کند هنگام اجرای دستور، کدام فایل اجرایی استفاده می‌شود.

### **2.3. نصب Git در Linux**

در Linux معمولاً از Package Manager توزیع برای نصب Git استفاده می‌کنیم.

Package Manager نرم‌افزاری است که نصب، به‌روزرسانی و حذف برنامه‌ها را مدیریت می‌کند.

#### **Ubuntu و Debian**

ابتدا فهرست بسته‌ها را به‌روزرسانی کن:

```
sudo apt update
```

سپس Git را نصب کن:

```
sudo apt install git
```

#### **Fedora**

```
sudo dnf install git
```

#### **Arch Linux**

```
sudo pacman -S git
```

#### **openSUSE**

```
sudo zypper install git
```

پس از نصب در هرکدام از این توزیع‌ها، دستور زیر را اجرا کن:

```
git --version
```

**نکته:** دستور نصب Git در توزیع‌های مختلف Linux متفاوت است؛ زیرا هر توزیع از Package Manager مخصوص خود استفاده می‌کند.

### **2.4. Git Bash چیست؟**

**Git Bash** یک محیط ترمینال برای Windows است که همراه Git for Windows ارائه می‌شود.
این محیط امکان اجرای دستورات Git و بسیاری از دستورات Unix-like را در ویندوز فراهم می‌کند.

[GitHub - RahmadBasri/LATIHAN-PYTHON · GitHub](https://images.openai.com/static-rsc-4/rvPRknY0Gu1ztb6JKJC5RZlqhG5XDCbS6F6fkQJ1MH0xlwG0z9qsC2qLTIsMBFn1HS7dNpxEW6d4bGQ_G0V1PTLAmtqeSG8J-QjhmHhT82WC0dcC1uRSGsDfcBka5MkAijKBdmQVX8wPJeWs8JdyYjCaxjbsQSI2jKhVQhWDBfk?purpose=inline)

[github.com](https://github.com/RahmadBasri/LATIHAN-PYTHON?utm_source=chatgpt.com)

برای مثال در Git Bash می‌توانی دستورات زیر را اجرا کنی:

```
pwd
```

نمایش مسیر فعلی.

```
ls
```

نمایش فایل‌ها و پوشه‌های مسیر فعلی.

```
cd Documents
```

ورود به پوشه Documents.

```
mkdir MyProject
```

ایجاد پوشه جدید.

### **تفاوت Git Bash و CMD**

|ویژگی|Git Bash|CMD|
|---|---|---|
|محیط اجرا|Bash|Windows Command Prompt|
|دستورات Unix|پشتیبانی از بسیاری از آن‌ها|به‌صورت پیش‌فرض خیر|
|دستورات Git|بله|در صورت نصب و تنظیم PATH|
|Shell Script|Bash|پشتیبانی مستقیم از Bash ندارد|
|مناسب Git|بله|بله|

### **تفاوت Git Bash و PowerShell**

PowerShell محیط خط فرمان پیشرفته ویندوز است که قابلیت‌های اسکریپت‌نویسی و مدیریت سیستم را نیز دارد.

|ویژگی|Git Bash|PowerShell|
|---|---|---|
|زبان دستورات|Bash|PowerShell|
|دستورات Unix|بسیاری از آن‌ها|برخی دستورات معادل یا Alias|
|Git|بله|بله، با نصب و PATH مناسب|
|مدیریت سیستم Windows|محدودتر|قدرتمند|
|اسکریپت‌نویسی|Bash Script|PowerShell Script|

**نکته مهم:** برای اجرای Git الزاماً به Git Bash نیاز نداری. اگر Git در PATH قرار گرفته باشد، می‌توانی دستورات Git را از CMD، PowerShell و ترمینال VS Code نیز اجرا کنی.

### **2.5. بررسی نصب Git (Verifying Installation)**

پس از نصب، باید بررسی کنیم که Git به‌درستی نصب شده است.

ترمینال موردنظر خود را باز کن و دستور زیر را اجرا کن:

```
git --version
```

نمونه خروجی:

```
git version 2.43.0.windows.1
```

این نسخه صرفاً یک نمونه است و ممکن است نسخه نصب‌شده روی سیستم تو متفاوت باشد.

اگر خروجی مشابه دریافت کردی، Git قابل اجرا است.

اگر با خطا مواجه شدی، ممکن است:

- Git به‌درستی نصب نشده باشد.
- مسیر Git در PATH قرار نگرفته باشد.
- ترمینال قبل از نصب باز شده باشد و هنوز تنظیمات جدید PATH را دریافت نکرده باشد.

برای بررسی محل اجرای Git:

در Windows:

```
where git
```

در macOS و Linux:

```
which git
```

این دستورات مسیر فایل اجرایی Git را نمایش می‌دهند.

## **3. ساختار، تنظیمات و مفاهیم مهم نصب (Installation Settings)**

### **3.1. متغیر محیطی PATH چیست؟**

**PATH (Environment Variable)** یک متغیر محیطی در سیستم‌عامل است که مسیر پوشه‌های حاوی فایل‌های اجرایی را نگهداری می‌کند.

وقتی در Terminal دستوری مانند زیر وارد می‌کنی:

```
git --version
```

سیستم‌عامل باید بتواند فایل اجرایی Git را پیدا کند.

اگر مسیر Git در PATH قرار داشته باشد، می‌توانی دستور Git را از مسیرهای مختلف اجرا کنی.

#### **مثال ساده**

فرض کن Git در مسیر زیر نصب شده است:

```
C:\Program Files\Git\cmd\git.exe
```

اگر مسیر پوشه زیر در PATH قرار گرفته باشد:

```
C:\Program Files\Git\cmd
```

می‌توانی از هر پوشه‌ای دستور زیر را اجرا کنی:

```
git --version
```

اما اگر Git در PATH نباشد، ممکن است با خطای زیر مواجه شوی:

```
'git' is not recognized as an internal or external command
```

#### **تفاوت PATH و Working Directory**

این دو مفهوم را با یکدیگر اشتباه نگیر:

|مفهوم|کاربرد|
|---|---|
|PATH|مسیرهایی که سیستم برای پیدا کردن برنامه‌های اجرایی جستجو می‌کند.|
|Working Directory|پوشه‌ای که ترمینال در حال حاضر داخل آن قرار دارد.|

برای مشاهده Working Directory:

```
pwd
```

برای مشاهده PATH در Git Bash:

```
echo $PATH
```

در PowerShell:

```
$env:Path
```

### **3.2. اضافه کردن Git به PATH در Windows**

اگر هنگام نصب گزینه مناسب PATH را انتخاب نکرده باشی، می‌توانی بعداً آن را تنظیم کنی.

**مراحل:**

1. در Start Menu عبارت `Environment Variables` را جستجو کن.
2. گزینه `Edit the system environment variables` را باز کن.
3. روی `Environment Variables` کلیک کن.
4. متغیر `Path` را در بخش User variables یا System variables پیدا کن.
5. گزینه Edit را انتخاب کن.
6. مسیر پوشه Git را اضافه کن.

مسیر رایج:

```
C:\Program Files\Git\cmd
```

مسیر دیگری که در نصب Git وجود دارد:

```
C:\Program Files\Git\bin
```

برای دسترسی معمول به Git از CMD و PowerShell، مسیر `cmd` انتخاب مناسبی است.

7. تمام پنجره‌ها را با OK ببند.
8. ترمینال را ببند و دوباره باز کن.

سپس اجرا کن:

```
git --version
```

[How to add Python to PATH on Windows 11](https://images.openai.com/static-rsc-4/_AL9asAIim_o-QFB-5EEE9wQ667pp7INnEnFjy5lNmH6PjrsuhWZr6bOoRX8DdhdEBoyYavxRpHsEu25VVuughUrQVCBpTIsm6C5WAoxDZQ7lGj5g5vUFH55qpe-NwwGpngvhT_ChQBALEj2zewZTT8-lfH3vwQVhYQIPfzbdP4?purpose=inline)

[allthings.how](https://allthings.how/how-to-add-python-to-path-on-windows-11-2/?utm_source=chatgpt.com)

> **نکته مهم:** هنگام ویرایش PATH، مقادیر موجود را حذف نکن. فقط مسیر جدید را به فهرست اضافه کن.

### **3.3. اضافه کردن Git به PATH در macOS**

اگر Git از طریق Homebrew نصب شده باشد، معمولاً PATH به‌صورت خودکار تنظیم می‌شود.

برای بررسی مسیر:

```
which git
```

اگر لازم باشد مسیر Homebrew را تنظیم کنی، ابتدا محل نصب آن را مشخص کن.

مسیرهای متداول:

|معماری|مسیر رایج Homebrew|
|---|---|
|Apple Silicon|`/opt/homebrew/bin`|
|Intel|`/usr/local/bin`|

برای Apple Silicon می‌توانی در فایل `~/.zprofile` این دستور را قرار بدهی:

```
eval "$(/opt/homebrew/bin/brew shellenv)"
```

سپس:

```
source ~/.zprofile
```

برای بررسی:

```
which git
git --version
```

**اصلاح نکته منبع:** W3Schools مسیر `/usr/local/bin` را به‌عنوان نمونه معرفی می‌کند؛ اما در مک‌های Apple Silicon مسیر پیش‌فرض Homebrew معمولاً `/opt/homebrew` است. بنابراین نباید مسیرهای قدیمی را بدون بررسی روی تمام سیستم‌ها اعمال کرد.

### **3.4. اضافه کردن Git به PATH در Linux**

در بیشتر توزیع‌های Linux، Package Manager مسیر Git را به‌صورت خودکار در PATH قرار می‌دهد.

برای بررسی:

```
which git
```

معمولاً خروجی مشابه زیر دریافت می‌کنی:

```
/usr/bin/git
```

اگر Git در PATH نباشد، ابتدا باید مسیر نصب واقعی آن را بررسی کنی.

در صورت نیاز می‌توانی PATH را در فایل‌هایی مانند موارد زیر تنظیم کنی:

- `~/.bashrc`
- `~/.profile`
- `~/.zshrc`

برای مثال:

```
export PATH="/usr/bin:$PATH"
```

سپس:

```
source ~/.bashrc
```

> این مسیر فقط نمونه است. اگر Git از قبل در `/usr/bin` قرار داشته باشد، معمولاً نیازی به اضافه‌کردن مجدد آن نیست.

### **3.5. Default Editor چیست؟**

**Default Editor** ویرایشگر متنی پیش‌فرض Git است.

Git در بعضی عملیات نیاز دارد متنی از کاربر دریافت کند.

یکی از مهم‌ترین نمونه‌ها، نوشتن پیام Commit است.

فرض کن دستور زیر را اجرا می‌کنی:

```
git commit
```

بدون استفاده از گزینه `-m`، Git ممکن است ویرایشگر پیش‌فرض را باز کند تا پیام Commit را بنویسی.

می‌توانی ویرایشگر موردنظر خود را مشخص کنی.

#### **تنظیم Visual Studio Code**

اگر دستور `code` در PATH قابل دسترسی باشد:

```
git config --global core.editor "code --wait"
```

پارامتر `--wait` اهمیت زیادی دارد.

این گزینه باعث می‌شود Git تا زمانی که فایل ویرایشگر بسته نشده است، منتظر بماند.

#### **تنظیم Notepad در Windows**

```
git config --global core.editor "notepad"
```

#### **تنظیم Vim**

```
git config --global core.editor "vim"
```

#### **مشاهده ویرایشگر تنظیم‌شده**

```
git config --global core.editor
```

**نکته:** انتخاب Default Editor در زمان نصب اجباری نیست و هر زمان بخواهی می‌توانی آن را تغییر بدهی.

### **3.6. Line Endings چیست؟**

یکی از نکات مهم هنگام کار با Git در سیستم‌عامل‌های مختلف، نحوه نمایش پایان خطوط در فایل‌های متنی است.

هر خط در یک فایل متنی باید نشانه‌ای برای پایان خود داشته باشد.

دو نوع رایج Line Ending عبارت‌اند از:

|سیستم‌عامل|نوع Line Ending|کاراکتر|
|---|---|---|
|Windows|CRLF|`\r\n`|
|Linux|LF|`\n`|
|macOS جدید|LF|`\n`|

CRLF مخفف Carriage Return + Line Feed است.

LF مخفف Line Feed است.

#### **چرا Line Endings اهمیت دارند؟**

فرض کن تو در Windows روی یک فایل Python کار می‌کنی و هم‌تیمی‌ات از Linux استفاده می‌کند.
اگر نحوه مدیریت Line Endings درست تنظیم نشده باشد، ممکن است Git تغییراتی غیرضروری در تعداد زیادی از خطوط فایل تشخیص دهد.

این موضوع می‌تواند باعث شود:

- Diffها شلوغ شوند.
- بررسی تغییرات دشوار شود.
- اختلاف‌های غیرضروری در Commitها ایجاد شوند.

#### **تنظیمات Git برای Line Endings**

یکی از تنظیمات مهم Git:

```
git config --global core.autocrlf true
```

این تنظیم معمولاً برای کاربران Windows مناسب است.

رفتار آن:

- هنگام دریافت فایل‌های متنی، LF را به CRLF تبدیل می‌کند.
- هنگام ثبت تغییرات، CRLF را به LF تبدیل می‌کند.

برای macOS و Linux معمولاً این تنظیم پیشنهاد می‌شود:

```
git config --global core.autocrlf input
```

در این حالت:

- هنگام ثبت تغییرات، CRLF به LF تبدیل می‌شود.
- هنگام دریافت فایل‌ها، تبدیل معکوس خودکار انجام نمی‌شود.

برای بررسی مقدار فعلی:

```
git config --global core.autocrlf
```

مقایسه تنظیمات:

|مقدار|رفتار|
|---|---|
|`true`|تبدیل CRLF به LF هنگام Commit و LF به CRLF هنگام Checkout|
|`input`|تبدیل CRLF به LF هنگام Commit، بدون تبدیل هنگام Checkout|
|`false`|غیرفعال‌کردن تبدیل خودکار|

**نکته حرفه‌ای:** در پروژه‌های تیمی بهتر است علاوه بر تنظیمات محلی هر توسعه‌دهنده، سیاست یکسانی برای Line Endings با استفاده از `.gitattributes` تعریف شود. این موضوع را در فصل مربوط به Git Attributes بررسی می‌کنیم.

### **3.7. به‌روزرسانی و حذف Git (Updating and Uninstalling)**

Git مانند سایر نرم‌افزارها به‌روزرسانی دریافت می‌کند.

به‌روزرسانی معمولاً شامل موارد زیر است:

- قابلیت‌های جدید
- رفع باگ‌ها
- بهبود عملکرد
- اصلاح مشکلات امنیتی

#### **Windows**

می‌توانی نسخه جدید را از سایت رسمی دریافت و Installer را اجرا کنی.

[Download Git for Windows](https://git-scm.com/install/windows?utm_source=chatgpt.com)

#### **macOS**

اگر از Homebrew استفاده می‌کنی:

```
brew update
brew upgrade git
```

#### **Ubuntu و Debian**

```
sudo apt update
sudo apt install --only-upgrade git
```

#### **حذف Git**

|سیستم‌عامل|روش حذف|
|---|---|
|Windows|Settings → Apps → Installed Apps → Git → Uninstall|
|macOS|حذف بر اساس روش نصب و مدیریت بسته‌ها|
|Linux|استفاده از Package Manager|

مثلاً در Ubuntu:

```
sudo apt remove git
```

این دستور Git را حذف می‌کند؛ اما لزوماً فایل‌های پیکربندی کاربر و تمام اطلاعات Repositoryها را حذف نمی‌کند.

> **هشدار:** حذف Git از سیستم، با حذف Repositoryهای پروژه یکسان نیست. اطلاعات پروژه و پوشه‌های `.git` را جداگانه مدیریت کن.

## **4. مثال‌های آموزشی (Examples)**

### **مثال 1: بررسی نصب Git در Windows**

**هدف:** مطمئن شویم Git به‌درستی نصب شده است.

Git Bash یا PowerShell را باز کن.

دستور:

```
git --version
```

خروجی نمونه:

```
git version 2.x.x.windows.x
```

نتیجه: Git از طریق ترمینال قابل اجرا است.

### **مثال 2: بررسی مسیر Git**

**هدف:** پیدا کردن محل فایل اجرایی Git.

در PowerShell:

```
where.exe git
```

خروجی نمونه:

```
C:\Program Files\Git\cmd\git.exe
```

در Git Bash:

```
which git
```

این دستور مسیر Git را در محیط Bash نمایش می‌دهد.

### **مثال 3: تنظیم Visual Studio Code به‌عنوان Editor**

**هدف:** انتخاب VS Code برای ویرایش پیام Commit.

```
git config --global core.editor "code --wait"
```

برای بررسی:

```
git config --global --get core.editor
```

خروجی:

```
code --wait
```

### **مثال 4: تنظیم Line Endings در Windows**

**هدف:** تنظیم تبدیل پایان خطوط برای کار با پروژه‌های چندسیستمی.

```
git config --global core.autocrlf true
```

برای بررسی:

```
git config --global --get core.autocrlf
```

خروجی:

```
true
```

### **مثال 5: بررسی کامل محیط Git**

**هدف:** بررسی وضعیت نصب و تنظیمات اصلی Git.

دستورات زیر را اجرا کن:

```
git --version
git --exec-path
git config --global --list
```

توضیح:

- `git --version`: نسخه Git را نمایش می‌دهد.
- `git --exec-path`: مسیر برنامه‌ها و ابزارهای اجرایی داخلی Git را نمایش می‌دهد.
- `git config --global --list`: تنظیمات سطح کاربر را نمایش می‌دهد.

## **5. مثال‌های کاربردی (Practical Examples)**

### **سناریو 1: آماده‌سازی محیط توسعه Python در Windows**

فرض کن می‌خواهی پروژه‌های Python خود را با Git مدیریت کنی.

مراحل:

1. نصب Git for Windows.
2. انتخاب گزینه مناسب PATH.
3. نصب Visual Studio Code در صورت نیاز.
4. انتخاب VS Code به‌عنوان Default Editor.
5. اجرای PowerShell یا ترمینال VS Code.
6. بررسی نصب Git.

دستورات:

```
git --version
git config --global core.editor "code --wait"
```

اکنون محیط اولیه برای کار با Git آماده است.

### **سناریو 2: همکاری با توسعه‌دهندگان Linux و Windows**

فرض کن در یک تیم، بعضی توسعه‌دهندگان از Windows و برخی از Linux استفاده می‌کنند.

در این شرایط باید به Line Endings توجه کنی.

برای Windows:

```
git config --global core.autocrlf true
```

برای Linux:

```
git config --global core.autocrlf input
```

همچنین بهتر است سیاست پایان خطوط پروژه در `.gitattributes` مشخص شود.

### **سناریو 3: رفع مشکل شناسایی نشدن Git**

فرض کن در PowerShell دستور زیر را اجرا می‌کنی:

```
git --version
```

اما خطا دریافت می‌کنی:

```
git : The term 'git' is not recognized
```

راه‌حل:

1. بررسی کن Git نصب شده باشد.
2. مسیر نصب Git را پیدا کن.
3. مسیر `C:\Program Files\Git\cmd` را به PATH اضافه کن.
4. PowerShell را ببند و دوباره باز کن.
5. دستور `git --version` را اجرا کن.    

## **6. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: نصب Git بدون تنظیم PATH**

**اشتباه:** نصب Git و تلاش برای اجرای آن در PowerShell، بدون تنظیم PATH.

**مشکل:** سیستم نمی‌تواند فایل اجرایی Git را پیدا کند.

**روش صحیح:** هنگام نصب، گزینه `Git from the command line and also from 3rd-party software` را انتخاب کن.

### **اشتباه 2: اضافه‌کردن مسیر اشتباه به PATH**

**اشتباه:** اضافه‌کردن مسیر یک فایل به‌جای مسیر پوشه حاوی آن.

مثلاً:

```
C:\Program Files\Git\cmd\git.exe
```

**روش صحیح:**

```
C:\Program Files\Git\cmd
```

PATH باید مسیر پوشه را دریافت کند، نه مسیر فایل اجرایی.

### **اشتباه 3: باز نگه‌داشتن ترمینال هنگام نصب Git**

**مشکل:** ترمینال قبلی ممکن است تغییرات PATH را دریافت نکرده باشد.

**روش صحیح:** پس از نصب یا تغییر PATH، ترمینال را ببند و مجدداً باز کن.

### **اشتباه 4: انتخاب Editor نامناسب**

**مشکل:** هنگام اجرای Commit ممکن است ویرایشگری باز شود که نحوه خروج از آن را نمی‌دانی.

برای مثال، در Vim خروج از محیط و ذخیره تغییرات برای کاربران مبتدی ممکن است دشوار باشد.

**روش صحیح:** اگر با Vim آشنایی نداری، می‌توانی VS Code یا Notepad را انتخاب کنی.

### **اشتباه 5: تغییر غیرضروری تنظیمات Line Endings**

**مشکل:** تنظیم اشتباه `core.autocrlf` ممکن است باعث تبدیل‌های ناخواسته یا نمایش تغییرات غیرضروری شود.

**روش صحیح:** متناسب با سیستم‌عامل و سیاست پروژه تنظیم کن و برای پروژه‌های تیمی از `.gitattributes` استفاده کن.

### **اشتباه 6: استفاده از sudo برای تمام خطاهای نصب یا اجرا**

**اشتباه:**

```
sudo git status
```

**مشکل:** اجرای دستورات Git با دسترسی Administrator یا Root می‌تواند باعث ایجاد فایل‌هایی با مالکیت نامناسب شود.

**روش صحیح:** دستورات معمول Git را با دسترسی کاربر عادی اجرا کن. فقط برای عملیات نصب سیستمی یا تغییراتی که واقعاً به مجوز مدیریتی نیاز دارند، از دسترسی بالاتر استفاده کن.

## **7. نکات مهم و کلیدی (Key Notes)**

1. Git را فقط از منابع معتبر، ترجیحاً وب‌سایت رسمی، دریافت کن.
2. نصب Git در Windows با Installer انجام می‌شود.
3. در macOS می‌توانی از Homebrew استفاده کنی.
4. در Linux بهتر است از Package Manager توزیع استفاده کنی.
5. Git Bash محیط اجرای دستورات Git در Windows است.
6. برای اجرای Git الزاماً به Git Bash نیاز نداری.
7. دستور `git --version` نصب و قابلیت اجرای Git را بررسی می‌کند.
8. PATH امکان اجرای Git از ترمینال‌های مختلف را فراهم می‌کند.
9. `git config --global core.editor` ویرایشگر پیش‌فرض Git را تعیین می‌کند.
10. گزینه `--wait` در VS Code برای اجرای صحیح ویرایشگر توسط Git اهمیت دارد.
11. Line Endings در همکاری بین سیستم‌عامل‌های مختلف اهمیت دارند.
12. `core.autocrlf` رفتار تبدیل پایان خطوط را کنترل می‌کند.
13. بهتر است تنظیمات Line Endings پروژه‌های تیمی در `.gitattributes` نیز مشخص شوند.
14. پس از تغییر PATH، ترمینال را مجدداً باز کن.
15. به‌روزرسانی Git باعث دسترسی به قابلیت‌ها و اصلاحات جدید می‌شود.
16. حذف Git به معنی حذف Repositoryهای پروژه نیست.

## **8. نکات تکمیلی و فراتر از منبع (Beyond the Source)**

### **8.1. انواع سطوح تنظیمات Git (Git Configuration Levels)**

یکی از موضوعات مهمی که بهتر است از همین ابتدا بشناسی، سطوح مختلف تنظیمات Git است.

Git تنظیمات خود را در چند سطح نگهداری می‌کند.

|سطح|گزینه|محدوده تأثیر|
|---|---|---|
|System|`--system`|تمام کاربران سیستم|
|Global|`--global`|کاربر فعلی|
|Local|`--local`|Repository فعلی|

برای مثال:

```
git config --global core.editor "code --wait"
```

این تنظیم برای تمام Repositoryهای کاربر فعلی اعمال می‌شود.

اما:

```
git config --local core.editor "notepad"
```

فقط روی Repository فعلی تأثیر می‌گذارد.

**نکته:** تنظیمات Local معمولاً اولویت بیشتری نسبت به Global و System دارند.

در فصل بعد، Git Config را به‌صورت کامل بررسی خواهیم کرد.

### **8.2. تفاوت Git CLI و Git GUI**

برای استفاده از Git دو روش اصلی وجود دارد.

**Git CLI (Command Line Interface)**

استفاده از دستورات Git در ترمینال.

مثال:

```
git status
git add .
git commit -m "Update project"
```

**Git GUI (Graphical User Interface)**

استفاده از محیط گرافیکی برای مدیریت Repository.

[Top 5 Git Clients: An In-Depth Comparison for Savvy Developers](https://images.openai.com/static-rsc-4/vd6SFb4idtZeJLTCFahxyeavwfzlYQQHkNBIaJhGsOJ3IYN9A80-xn6xCGhUqRwLSpbep1xiG9sc9eSM4T3AhS0XlDiwtBAkyOvEn1pRyf3x0ueek4dg15xZetGCdgpwrNBrrbgsMDMjirAY5GY6lalsKkZ_PljkjI3dFblYqz8?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/top-5-git-clients-in-depth-comparison-savvy-mohamed-a-elsayed-ow2rf?utm_source=chatgpt.com)

نمونه ابزارها:

- GitHub Desktop
- GitKraken
- Sourcetree

پیشنهاد من برای یادگیری: ابتدا Git CLI را یاد بگیر و سپس از GUI به‌عنوان ابزار کمکی استفاده کن.

### **8.3. تفاوت Git Bash و WSL**

این دو ابزار در Windows گاهی با یکدیگر اشتباه گرفته می‌شوند.

**Git Bash:** محیط Bash همراه با Git for Windows است که امکان اجرای Git و مجموعه‌ای از ابزارهای Unix-like را فراهم می‌کند.

**WSL (Windows Subsystem for Linux):** قابلیتی در Windows است که امکان اجرای محیط Linux را فراهم می‌کند.

|ویژگی|Git Bash|WSL|
|---|---|---|
|هدف اصلی|اجرای Git و دستورات Bash|اجرای محیط Linux|
|نیاز به توزیع Linux|خیر|بله|
|اجرای برنامه‌های Linux|محدود|بله|
|مناسب کارهای توسعه|بله|بله|
|محیط کامل Linux|خیر|بله|

اگر صرفاً قصد یادگیری Git را داری، Git Bash کاملاً کافی است.

### **8.4. بررسی محل نصب Git و نسخه فعال**

گاهی ممکن است چند نسخه Git روی سیستم نصب شده باشد.

برای مثال:

- یک نسخه همراه Git for Windows
- یک نسخه نصب‌شده توسط ابزار توسعه دیگر
- یک نسخه نصب‌شده از طریق Package Manager

در Windows:

```
where.exe git
```

در Linux و macOS:

```
which -a git
```

این دستورات به شناسایی نسخه‌های قابل دسترسی از طریق PATH کمک می‌کنند.

### **8.5. تفاوت Core.autocrlf و .gitattributes**

این دو مفهوم با یکدیگر ارتباط دارند، اما یکسان نیستند.

|ویژگی|core.autocrlf|.gitattributes|
|---|---|---|
|نوع تنظیم|تنظیم Git|فایل تنظیمات پروژه|
|محدوده|معمولاً سطح کاربر|سطح Repository|
|هدف|مدیریت تبدیل Line Endings|تعیین سیاست فایل‌ها|
|کاربرد تیمی|وابسته به تنظیمات هر فرد|یکسان‌سازی رفتار پروژه|

برای مثال، در `.gitattributes` می‌توانی بنویسی:

```
*.py text eol=lf
*.js text eol=lf
*.bat text eol=crlf
```

در این مثال:

- فایل‌های Python با LF مدیریت می‌شوند.
- فایل‌های JavaScript با LF مدیریت می‌شوند.
- فایل‌های Batch با CRLF مدیریت می‌شوند.

این کار باعث می‌شود سیاست پایان خطوط برای اعضای مختلف تیم مشخص باشد.

## **9. واژه‌نامه تخصصی (Glossary)**

|اصطلاح انگلیسی|معادل فارسی|توضیح|
|---|---|---|
|Installation|نصب|قرار دادن نرم‌افزار روی سیستم|
|Installer|نصب‌کننده|برنامه نصب نرم‌افزار|
|Terminal|ترمینال|محیط اجرای دستورات|
|Git Bash|گیت بش|محیط Bash مخصوص Git در Windows|
|Command Prompt|خط فرمان ویندوز|محیط دستوری CMD|
|PowerShell|پاورشل|محیط خط فرمان و اسکریپت‌نویسی Windows|
|Homebrew|هوم‌برو|Package Manager برای macOS|
|Package Manager|مدیر بسته|ابزار نصب و مدیریت نرم‌افزارها|
|PATH|مسیر اجرایی|متغیر محیطی مسیر برنامه‌ها|
|Environment Variable|متغیر محیطی|متغیری در سطح سیستم یا کاربر|
|Default Editor|ویرایشگر پیش‌فرض|ویرایشگر مورد استفاده Git|
|Line Ending|پایان خط|کاراکتر مشخص‌کننده انتهای خط|
|CRLF|پایان خط ویندوزی|ترکیب Carriage Return و Line Feed|
|LF|پایان خط یونیکسی|کاراکتر Line Feed|
|Checkout|دریافت فایل‌ها|قرار دادن نسخه موردنظر فایل‌ها در Working Directory|
|Update|به‌روزرسانی|نصب نسخه جدید نرم‌افزار|
|Uninstall|حذف نصب|حذف نرم‌افزار از سیستم|
|Troubleshooting|عیب‌یابی|شناسایی و رفع مشکلات|
|WSL|زیرسیستم Windows برای Linux|اجرای محیط Linux در Windows|
|CLI|رابط خط فرمان|تعامل با نرم‌افزار از طریق دستور|
|GUI|رابط گرافیکی|تعامل با نرم‌افزار از طریق عناصر بصری|
|core.autocrlf|تنظیم تبدیل پایان خطوط|کنترل تبدیل خودکار CRLF و LF|
|Xcode Command Line Tools|ابزارهای خط فرمان Xcode|مجموعه ابزارهای توسعه در macOS|

## **10. سوالات تمرینی (Exercises)**

۵ تمرین

### **تمرین 1 - مفهومی**

به سوالات زیر پاسخ بده:

1. Git را از چه منبعی باید دریافت کنیم؟
2. تفاوت Git Bash و CMD چیست؟
3. PATH چه کاربردی دارد؟
4. چگونه می‌توانیم از نصب صحیح Git مطمئن شویم؟
5. آیا برای استفاده از Git در Windows حتماً باید Git Bash را اجرا کنیم؟

### **تمرین 2 - نصب و راه‌اندازی**

فرض کن از Windows استفاده می‌کنی و می‌خواهی Git را نصب کنی.

مراحل نصب را از دریافت فایل تا اجرای اولین دستور توضیح بده.

همچنین مشخص کن هنگام نصب کدام گزینه PATH را انتخاب می‌کنی و چرا.

### **تمرین 3 - تحلیل خطا**

فرض کن Git را نصب کرده‌ای، اما هنگام اجرای دستور زیر:

```
git --version
```

خطای زیر دریافت می‌کنی:

```
'git' is not recognized as an internal or external command
```

به سوالات پاسخ بده:

1. علت احتمالی خطا چیست؟
2. چگونه مسیر نصب Git را پیدا می‌کنی؟
3. کدام پوشه را باید به PATH اضافه کنی؟
4. پس از تغییر PATH چه کاری باید انجام بدهی؟

### **تمرین 4 - تنظیمات Git**

دستورات مناسب برای انجام کارهای زیر را بنویس:

1. بررسی نسخه Git.
2. تنظیم VS Code به‌عنوان Default Editor.
3. تنظیم `core.autocrlf` برای Windows.
4. مشاهده مقدار `core.autocrlf`.
5. نمایش تنظیمات Global.    

### **تمرین 5 - تحلیل سناریو**

فرض کن در یک تیم توسعه نرم‌افزار فعالیت می‌کنی.

اعضای تیم از Windows، macOS و Linux استفاده می‌کنند.

به سوالات پاسخ بده:

1. چرا باید به Line Endings توجه کنیم؟
2. CRLF و LF چه تفاوتی دارند؟
3. چرا تنظیمات `.gitattributes` برای تیم مفید است؟
4. آیا همه اعضای تیم باید دقیقاً از یک سیستم‌عامل استفاده کنند؟
5. برای مدیریت پایان خطوط فایل‌های Python چه تنظیمی می‌توانی در `.gitattributes` قرار بدهی؟

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

1. از وب‌سایت رسمی Git یعنی `git-scm.com`.
2. Git Bash محیط Bash است؛ CMD خط فرمان استاندارد Windows است.
3. PATH مسیر پوشه‌های حاوی برنامه‌های اجرایی را در اختیار سیستم قرار می‌دهد.
4. با اجرای `git --version`.
5. خیر. در صورت تنظیم صحیح PATH می‌توان از CMD، PowerShell و ترمینال VS Code نیز استفاده کرد.

### **پاسخ تمرین 2**

مراحل پیشنهادی:

1. ورود به وب‌سایت رسمی Git.
2. دریافت Installer مناسب Windows.
3. اجرای Installer.
4. انتخاب اجزای موردنیاز.
5. انتخاب Editor.
6. انتخاب گزینه مناسب PATH.
7. تکمیل نصب.
8. اجرای PowerShell یا Git Bash.
9. اجرای دستور `git --version`.

گزینه پیشنهادی PATH:

`Git from the command line and also from 3rd-party software`

زیرا امکان استفاده از Git در محیط‌های مختلف را فراهم می‌کند.

### **پاسخ تمرین 3**

1. احتمالاً Git در PATH قرار ندارد یا ترمینال تنظیمات جدید را دریافت نکرده است.
2. در مسیر نصب معمولاً می‌توان پوشه Git را در `C:\Program Files\Git` پیدا کرد.
3. مسیر زیر:

```
C:\Program Files\Git\cmd
```

4. ترمینال را ببند و دوباره باز کن و دستور زیر را اجرا کن:

```
git --version
```

### **پاسخ تمرین 4**

**1. بررسی نسخه Git**

```
git --version
```

**2. تنظیم VS Code**

```
git config --global core.editor "code --wait"
```

**3. تنظیم Line Endings برای Windows**

```
git config --global core.autocrlf true
```

**4. مشاهده مقدار تنظیم**

```
git config --global --get core.autocrlf
```

**5. نمایش تنظیمات Global**

```
git config --global --list
```

### **پاسخ تمرین 5**

1. برای جلوگیری از اختلاف‌های غیرضروری در فایل‌های متنی و Diffها.
2. CRLF از دو کاراکتر `\r\n` تشکیل شده و LF فقط یک کاراکتر `\n` است.
3. چون سیاست مدیریت فایل‌ها را در سطح پروژه مشخص می‌کند و اعضای تیم از تنظیمات یکسانی پیروی می‌کنند.
4. خیر. Git امکان همکاری میان سیستم‌عامل‌های مختلف را فراهم می‌کند.
5. تنظیم پیشنهادی:

```
*.py text eol=lf
```

این تنظیم فایل‌های Python را با Line Ending از نوع LF مدیریت می‌کند.

## **12. چالش عملی (Mini Project / Challenge)**

پروژه عملی

### **پروژه: آماده‌سازی محیط توسعه Git**

**هدف:** نصب و آماده‌سازی کامل Git برای استفاده در پروژه‌های برنامه‌نویسی.

### **مراحل انجام**

1. Git را روی سیستم خود نصب کن.
2. یک محیط ترمینال مناسب انتخاب کن.
3. نسخه Git را بررسی کن.
4. مسیر اجرای Git را پیدا کن.
5. VS Code را به‌عنوان Editor تنظیم کن.
6. تنظیم `core.autocrlf` را متناسب با سیستم‌عامل خود انتخاب کن.
7. تنظیمات Global را مشاهده کن.
8. یک پوشه آزمایشی به نام `GitPractice` ایجاد کن.
9. ترمینال را در پوشه باز کن.
10. آمادگی محیط برای ایجاد اولین Repository را بررسی کن.

### **دستورات مورد انتظار**

```
git --version
git --exec-path
git config --global --list
git config --global core.editor "code --wait"
```

### **نتیجه مورد انتظار**

در پایان باید:

- Git نصب و قابل اجرا باشد.
- بتوانی از ترمینال موردنظر خود Git را اجرا کنی.
- Editor مناسب را تنظیم کرده باشی.
- PATH را بشناسی.
- تنظیمات اولیه را بررسی کنی.

**نکته:** هنوز نیازی به ایجاد Repository یا Commit نیست؛ این مباحث در فصل‌های بعدی انجام می‌شوند.

## **13. سوالات مصاحبه و ارزیابی (Interview / Review Questions)**

1. Git Bash چیست و چه تفاوتی با CMD دارد؟
2. PATH چیست و چرا هنگام نصب Git اهمیت دارد؟
3. تفاوت CRLF و LF چیست؟
4. چرا برای VS Code هنگام تنظیم Git Editor از `--wait` استفاده می‌کنیم؟
5. تفاوت `core.autocrlf` و `.gitattributes` چیست؟    

## **14. جمع‌بندی (Summary)**

در این فصل یاد گرفتیم چگونه Git را روی سیستم‌عامل‌های مختلف نصب و محیط آن را آماده کنیم.

### **نقشه ذهنی فصل**

```
Git Installation
│
├── Windows
│   ├── Installer
│   ├── Git Bash
│   └── PATH
│
├── macOS
│   ├── Homebrew
│   ├── Installer
│   └── Xcode Tools
│
├── Linux
│   ├── APT
│   ├── DNF
│   ├── Pacman
│   └── Zypper
│
├── Configuration
│   ├── Default Editor
│   ├── PATH
│   └── Line Endings
│
├── Verification
│   ├── git --version
│   ├── which git
│   └── where git
│
└── Maintenance
    ├── Update
    ├── Uninstall
    └── Troubleshooting
```

### **بعد از مطالعه این فصل باید بتوانی:**

- Git را روی Windows، macOS و Linux نصب کنی.
- تفاوت Git Bash، CMD و PowerShell را توضیح بدهی.
- نصب Git را بررسی کنی.
- PATH را درک و در صورت نیاز تنظیم کنی.
- Editor پیش‌فرض Git را تغییر بدهی.
- تفاوت CRLF و LF را توضیح بدهی.
- تنظیمات `core.autocrlf` را بشناسی.
- مشکلات رایج نصب Git را برطرف کنی.

---