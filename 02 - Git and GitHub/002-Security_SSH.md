# **فصل 2 - امنیت در Git با استفاده از SSH (Git Security SSH)**

## **1. مقدمه**

هنگامی که از Git و GitHub استفاده می‌کنیم، برای انجام عملیات‌هایی مانند `push`، `pull` و `fetch` باید Repository محلی را به Repository راه دور متصل کنیم.
برای برقراری این ارتباط، GitHub از روش‌های احراز هویت مختلفی پشتیبانی می‌کند. یکی از روش‌های امن و پرکاربرد، استفاده از پروتکل **SSH (Secure Shell)** است.

SSH به ما اجازه می‌دهد بدون وارد کردن نام کاربری و رمز عبور در هر بار استفاده، ارتباطی امن با GitHub برقرار کنیم.

در این فصل یاد می‌گیریم:

- SSH چیست و چگونه کار می‌کند؟
- تفاوت Public Key و Private Key چیست؟
- چگونه یک SSH Key بسازیم؟
- SSH Agent چه کاربردی دارد؟
- چگونه کلید عمومی را به GitHub اضافه کنیم؟
- چگونه اتصال SSH را آزمایش کنیم؟
- چگونه کلیدهای SSH را مدیریت کنیم؟
- چگونه مشکلات رایج SSH را برطرف کنیم؟

## **2. SSH چیست؟**

**SSH** مخفف عبارت **Secure Shell** است.

SSH یک پروتکل ارتباطی امن است که امکان اتصال به کامپیوترها و سرویس‌های راه دور را از طریق یک کانال رمزنگاری‌شده فراهم می‌کند.

در Git، از SSH برای احراز هویت و برقراری ارتباط امن با سرویس‌هایی مانند GitHub استفاده می‌کنیم.

برای مثال، هنگام استفاده از دستور زیر:

```
git clone git@github.com:username/repository.git
```

Git از طریق SSH به GitHub متصل می‌شود.

### **مزایای استفاده از SSH**

1. **امنیت:** ارتباط بین سیستم محلی و سرور رمزنگاری می‌شود.
2. **احراز هویت:** از کلیدهای رمزنگاری برای شناسایی کاربر استفاده می‌شود.
3. **راحتی:** نیازی نیست در هر عملیات Git نام کاربری و رمز عبور وارد کنید.
4. **مدیریت دسترسی:** می‌توانید کلیدهای مختلفی برای سیستم‌ها و کاربردهای متفاوت داشته باشید.
5. **پشتیبانی از امضای Commit:** SSH علاوه بر احراز هویت، می‌تواند برای امضای Commitها نیز استفاده شود.

GitHub Docs+1

## **3. تفاوت HTTPS و SSH در Git**

برای اتصال Repository محلی به GitHub معمولاً از دو نوع URL استفاده می‌کنیم.

### **روش اول: HTTPS**

```
https://github.com/username/repository.git
```

در این روش، احراز هویت معمولاً با استفاده از Personal Access Token یا ابزارهای مدیریت اعتبارنامه انجام می‌شود.

### **روش دوم: SSH**

```
git@github.com:username/repository.git
```

در این روش، از جفت کلید SSH برای احراز هویت استفاده می‌شود.

|ویژگی|HTTPS|SSH|
|---|---|---|
|نوع اتصال|HTTPS|SSH|
|روش احراز هویت|Token یا Credential Manager|SSH Key|
|نیاز به تنظیم اولیه|معمولاً کمتر|نیازمند ساخت و ثبت کلید|
|استفاده مکرر|با مدیریت اعتبارنامه|با SSH Agent|
|امنیت|امن با تنظیم صحیح|امن با تنظیم صحیح|
|کاربرد|عمومی و ساده|مناسب توسعه‌دهندگان و استفاده مداوم|

**نکته:** هیچ‌کدام ذاتاً برای تمام شرایط بهترین نیستند. انتخاب بین HTTPS و SSH به محیط کاری، سیاست‌های امنیتی و نیازهای شما بستگی دارد.

## **4. SSH Key چیست؟**

SSH برای احراز هویت از یک جفت کلید استفاده می‌کند:

- **Public Key:** کلید عمومی
- **Private Key:** کلید خصوصی

این دو کلید به‌صورت ریاضی با یکدیگر مرتبط هستند و برای احراز هویت امن استفاده می‌شوند.

[A Beginner’s Guide to Setting Up SSH Keys for GitHub | by Alpana Mishra | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/rFbBZMA9XDKcaLz3PzyPvFB1yLoXEWMIVOYBetp881vBEPdFTK7DjGzz4f8XvoUq6cfLkuZN3uDA2fhMhBPnHj0hE5CzG_9BHhxUvnTfKVzfa8NomK04u_laelHyza0uzy8CpvWJ7-Ad0bAssABYQnG12OMDBmCPS0kDbN-9w2Y?purpose=inline)

[medium.com](https://medium.com/%40alpanamishra2009/a-beginners-guide-to-setting-up-ssh-keys-for-github-e8e60418c733?utm_source=chatgpt.com)

### **4.1. Public Key**

کلید عمومی بخشی از جفت کلید SSH است که می‌توانیم آن را در سرویس‌هایی مانند GitHub ثبت کنیم.

ویژگی‌ها:

- قابل اشتراک‌گذاری است.
- در حساب GitHub ثبت می‌شود.
- معمولاً پسوند `.pub` دارد.
- به‌تنهایی نباید امکان دسترسی خصوصی به سیستم شما را فراهم کند.

مثال نام فایل:

```
id_ed25519.pub
```

### **4.2. Private Key**

کلید خصوصی باید فقط در اختیار خودتان باشد.

ویژگی‌ها:

- روی کامپیوتر شخصی نگهداری می‌شود.
- نباید در GitHub یا Repository قرار بگیرد.
- نباید برای دیگران ارسال شود.
- معمولاً بدون پسوند `.pub` است.

مثال نام فایل:

```
id_ed25519
```

نکته امنیتی بسیار مهم

هرگز فایل Private Key را در GitHub آپلود نکنید و آن را در اختیار دیگران قرار ندهید.

اگر Private Key افشا شود، باید آن را جایگزین کنید و کلید قبلی را از حساب GitHub خود حذف کنید.

## **5. ساختار فایل‌های SSH**

کلیدهای SSH معمولاً در پوشه‌ای به نام `.ssh` نگهداری می‌شوند.

مسیر این پوشه در سیستم‌عامل‌های مختلف:

|سیستم‌عامل|مسیر|
|---|---|
|Windows|`C:\Users\USERNAME\.ssh`|
|Linux|`~/.ssh`|
|macOS|`~/.ssh`|

پس از ساخت یک کلید Ed25519، ساختار فایل‌ها معمولاً به این شکل خواهد بود:

```
.ssh/
│
├── id_ed25519
├── id_ed25519.pub
└── known_hosts
```

توضیح فایل‌ها:

|فایل|کاربرد|
|---|---|
|`id_ed25519`|کلید خصوصی|
|`id_ed25519.pub`|کلید عمومی|
|`known_hosts`|اطلاعات سرورهایی که قبلاً به آن‌ها متصل شده‌اید|
|`config`|تنظیمات اتصال SSH|

فایل `config` اختیاری است و برای مدیریت تنظیمات اتصال استفاده می‌شود.

## **6. الگوریتم Ed25519 چیست؟**

هنگام ساخت SSH Key باید الگوریتم رمزنگاری مورد استفاده را مشخص کنیم.

یکی از الگوریتم‌های مناسب و رایج برای SSH، **Ed25519** است.

برای ساخت کلید با این الگوریتم از دستور زیر استفاده می‌کنیم:

```
ssh-keygen -t ed25519 -C "your@email.com"
```

توضیح اجزای دستور:

|بخش|کاربرد|
|---|---|
|`ssh-keygen`|ابزار ساخت SSH Key|
|`-t`|تعیین نوع الگوریتم|
|`ed25519`|الگوریتم مورد استفاده|
|`-C`|افزودن توضیح یا Comment|
|`"your@email.com"`|برچسبی برای شناسایی کلید|

مقدار Email صرفاً برای شناسایی کلید است و به‌تنهایی نقش احراز هویت ندارد.

**نکته:** در صورت استفاده از سیستم یا محیطی که Ed25519 را پشتیبانی نمی‌کند، باید از الگوریتم سازگار دیگری استفاده کنید.

GitHub Docs+1

## **7. بررسی کلیدهای SSH موجود**

قبل از ساخت کلید جدید، بهتر است بررسی کنیم آیا قبلاً SSH Key ساخته‌ایم یا خیر.

در ترمینال دستور زیر را اجرا کنید:

```
ls -al ~/.ssh
```

این دستور فایل‌ها و پوشه‌های موجود در مسیر `.ssh` را نمایش می‌دهد.

اگر فایل‌هایی مانند موارد زیر مشاهده کردید:

```
id_ed25519
id_ed25519.pub
```

احتمالاً قبلاً یک جفت کلید Ed25519 ساخته‌اید.

در Windows PowerShell نیز می‌توانید از این دستور استفاده کنید:

```
Get-ChildItem $HOME\.ssh
```

**نکته:** اگر کلید مناسبی از قبل دارید، لزوماً نیازی به ساخت کلید جدید نیست. ابتدا مطمئن شوید که کلید متعلق به خودتان است و از امنیت آن اطمینان دارید.

## **8. ساخت SSH Key جدید**

برای ساخت کلید جدید دستور زیر را اجرا کنید:

```
ssh-keygen -t ed25519 -C "your@email.com"
```

پس از اجرای دستور، محیط ترمینال چند سؤال از شما می‌پرسد.

### **مرحله اول: انتخاب مسیر ذخیره‌سازی**

ممکن است پیام زیر نمایش داده شود:

```
Enter file in which to save the key:
```

در این مرحله می‌توانید مسیر پیش‌فرض را با فشردن `Enter` انتخاب کنید.

مسیر پیش‌فرض معمولاً به شکل زیر است:

```
~/.ssh/id_ed25519
```

اگر قبلاً کلیدی با این نام دارید، مراقب باشید آن را ناخواسته بازنویسی نکنید. می‌توانید نام دیگری انتخاب کنید:

```
~/.ssh/id_ed25519_github
```

### **مرحله دوم: تعیین Passphrase**

سپس با پیامی مشابه زیر روبه‌رو می‌شوید:

```
Enter passphrase (empty for no passphrase):
```

در این مرحله می‌توانید یک عبارت عبور انتخاب کنید.

**Passphrase** یک لایه امنیتی اضافه برای محافظت از Private Key است.

اگر شخصی به فایل Private Key دسترسی پیدا کند، وجود Passphrase می‌تواند مانع استفاده آسان از آن شود.

### **مرحله سوم: تأیید Passphrase**

```
Enter same passphrase again:
```

عبارت عبور را مجدداً وارد کنید.

در نهایت، دو فایل ساخته می‌شوند:

```
id_ed25519
id_ed25519.pub
```

## **9. تفاوت Password و Passphrase**

این دو مفهوم مشابه هستند، اما کاربرد متفاوتی دارند.

|ویژگی|Password|Passphrase|
|---|---|---|
|کاربرد|احراز هویت در سرویس‌ها|محافظت از کلید خصوصی|
|محل استفاده|حساب کاربری یا سرویس|فایل Private Key|
|مثال|رمز ورود حساب|عبارت عبور SSH Key|

برای مثال، Passphrase می‌تواند یک عبارت طولانی و غیرقابل حدس باشد.

**Best Practice:** هنگام ساخت SSH Key، استفاده از Passphrase قوی توصیه می‌شود.

## **10. SSH Agent چیست؟**

**SSH Agent** برنامه‌ای است که کلیدهای خصوصی SSH را مدیریت می‌کند.

فرض کنید برای Private Key خود یک Passphrase تعیین کرده‌اید.

اگر SSH Agent نداشته باشید، ممکن است هنگام استفاده از کلید، بارها نیاز به وارد کردن Passphrase داشته باشید.

SSH Agent می‌تواند کلید خصوصی را در حافظه مدیریت کند و Passphrase آن را برای استفاده‌های بعدی نگه دارد.

[3. UNIX primer — RCIC 1.0.0 documentation](https://images.openai.com/static-rsc-4/8jRCwxymH__Skz6vOomiQU9GBezCzFW97GYBTUzYxe8zwSj4igUJWrZuwwLLwtMMYlYqnLlv4GbHxD2rxKm98bbJ_L_2ixHkM-USmbh0fZ2iRsZsMl3Qmlhk1E7D1IZNUfmNUeSeQeCnoaFLbV3wKVW9fCFgGkC1MaU71_CpxOg?purpose=inline)

[web3.oit.uci.edu](https://web3.oit.uci.edu/guides/unix-primer.html?utm_source=chatgpt.com)

### **وظایف SSH Agent**

- مدیریت SSH Keyها
- نگهداری موقت کلیدهای بارگذاری‌شده
- مدیریت Passphraseها
- فراهم کردن امکان استفاده از کلید بدون وارد کردن مکرر Passphrase

**نکته:** SSH Agent کلید خصوصی را جایگزین نمی‌کند؛ بلکه دسترسی به کلید را مدیریت می‌کند.

## **11. فعال‌سازی SSH Agent**

در Linux، macOS و Git Bash می‌توانید از دستور زیر استفاده کنید:

```
eval "$(ssh-agent -s)"
```

این دستور SSH Agent را در پس‌زمینه اجرا می‌کند و متغیرهای محیطی مورد نیاز را تنظیم می‌کند.

در صورت موفقیت، ممکن است خروجی مشابه زیر مشاهده کنید:

```
Agent pid 12345
```

این عدد شناسه پردازش Agent است.

### **فعال‌سازی در Windows PowerShell**

اگر از OpenSSH داخلی Windows استفاده می‌کنید، می‌توانید PowerShell را با دسترسی Administrator باز کرده و اجرا کنید:

```
Get-Service -Name ssh-agent | Set-Service -StartupType Manual

Start-Service ssh-agent
```

دستور اول نوع شروع سرویس را تنظیم می‌کند و دستور دوم سرویس را اجرا می‌کند.

GitHub Docs+1

## **12. افزودن Private Key به SSH Agent**

پس از فعال‌سازی Agent، باید کلید خصوصی را به آن معرفی کنیم.

دستور:

```
ssh-add ~/.ssh/id_ed25519
```

در این دستور:

- `ssh-add` ابزار افزودن کلید به Agent است.
- `~/.ssh/id_ed25519` مسیر Private Key است.

اگر برای کلید Passphrase تعیین کرده باشید، ممکن است در این مرحله از شما خواسته شود آن را وارد کنید.

پس از اضافه شدن کلید، SSH Agent می‌تواند از آن برای احراز هویت استفاده کند.

### **اگر نام کلید متفاوت باشد**

برای مثال، اگر نام کلید شما `id_ed25519_github` باشد:

```
ssh-add ~/.ssh/id_ed25519_github
```

**نکته:** مسیری که به `ssh-add` می‌دهید باید مسیر فایل Private Key باشد، نه فایل دارای پسوند `.pub`.

## **13. کپی کردن Public Key**

پس از ساخت SSH Key، باید کلید عمومی را در حساب GitHub خود ثبت کنیم.

برای این کار ابتدا محتوای فایل Public Key را کپی می‌کنیم.

### **Windows - Git Bash**

```
clip < ~/.ssh/id_ed25519.pub
```

### **macOS**

```
pbcopy < ~/.ssh/id_ed25519.pub
```

### **Linux**

```
cat ~/.ssh/id_ed25519.pub
```

در Linux، خروجی دستور را به‌صورت دستی انتخاب و کپی کنید.

**نکته امنیتی:** همیشه فایل دارای پسوند `.pub` را کپی کنید.

این فایل کلید عمومی است؛ نه فایل Private Key.

## **14. افزودن SSH Key به GitHub**

پس از کپی کردن Public Key، باید آن را به حساب GitHub خود اضافه کنید.

مراحل:

1. وارد حساب GitHub شوید.
2. روی تصویر پروفایل کلیک کنید.
3. وارد بخش **Settings** شوید.
4. از منوی سمت چپ وارد **SSH and GPG keys** شوید.
5. روی **New SSH key** کلیک کنید.
6. یک عنوان مناسب برای کلید انتخاب کنید.
7. نوع کلید را روی **Authentication Key** قرار دهید.
8. محتوای Public Key را در قسمت Key وارد کنید.
9. روی **Add SSH key** کلیک کنید.

[【これで完璧】githubにsshで接続する](https://images.openai.com/static-rsc-4/Kn-0Qm1z8hHgvwvcOaYUMPe0Q9Dy-fN2E78hHwLdgz7XxEttxVXijppunemOPmjoPT7cv-Qfx8uKil83-6Ub_limZKS5IXbjaAeRdouGw02XFnXQy8fTvmYEEWgL_pJMa_ADWt4M_ihE9zE3kemHacE5_VhiqCTjXs5Npg7U384?purpose=inline)

[zenn.dev](https://zenn.dev/itsmedachan/articles/df839ae9043d02?utm_source=chatgpt.com)

### **انتخاب عنوان مناسب**

عنوان باید مشخص کند این کلید متعلق به کدام دستگاه است.

مثال:

```
Personal Laptop - Windows
```

یا:

```
Desktop Computer - Linux
```

### **Authentication Key چیست؟**

کلیدی است که برای احراز هویت و دسترسی به Repositoryها از طریق SSH استفاده می‌شود.

در GitHub، کلیدهای SSH می‌توانند برای احراز هویت یا امضای Commit نیز استفاده شوند؛ این دو کاربرد تنظیمات و ملاحظات خود را دارند.

GitHub+1

## **15. آزمایش اتصال SSH به GitHub**

پس از ثبت Public Key، باید مطمئن شویم اتصال SSH به‌درستی برقرار شده است.

دستور زیر را اجرا کنید:

```
ssh -T git@github.com
```

این دستور تلاش می‌کند از طریق SSH به GitHub متصل شود.

در اولین اتصال ممکن است پیامی درباره اعتبار سرور نمایش داده شود.

نمونه:

```
The authenticity of host 'github.com' can't be established.

Are you sure you want to continue connecting (yes/no)?
```

قبل از تأیید، اثرانگشت نمایش‌داده‌شده را با اثرانگشت رسمی GitHub مقایسه کنید.

اگر معتبر بود، وارد کنید:

```
yes
```

در صورت موفقیت، خروجی مشابه زیر نمایش داده می‌شود:

```
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

این پیام یعنی احراز هویت SSH با موفقیت انجام شده است.

عبارت `does not provide shell access` خطا نیست؛ GitHub از طریق این اتصال، Shell عمومی در اختیار شما قرار نمی‌دهد.

GitHub Docs+1

## **16. مشاهده کلیدهای بارگذاری‌شده در SSH Agent**

برای مشاهده کلیدهایی که در حال حاضر به SSH Agent اضافه شده‌اند، از دستور زیر استفاده کنید:

```
ssh-add -l
```

این دستور فهرست کلیدهای بارگذاری‌شده را نمایش می‌دهد.

اگر کلیدی بارگذاری نشده باشد، ممکن است پیامی مشابه زیر مشاهده کنید:

```
The agent has no identities.
```

### **تفاوت** `ssh-add -l` **و** `ls ~/.ssh`

|دستور|کاربرد|
|---|---|
|`ssh-add -l`|نمایش کلیدهای بارگذاری‌شده در Agent|
|`ls ~/.ssh`|نمایش فایل‌های موجود در پوشه SSH|

این دو دستور اطلاعات یکسانی نمایش نمی‌دهند.

ممکن است یک کلید در پوشه `.ssh` وجود داشته باشد، اما هنوز به SSH Agent اضافه نشده باشد.

## **17. حذف کلید از SSH Agent**

اگر بخواهیم یک کلید را از SSH Agent خارج کنیم، از دستور `ssh-add -d` استفاده می‌کنیم.

```
ssh-add -d ~/.ssh/id_ed25519
```

این دستور کلید مشخص‌شده را از Agent حذف می‌کند.

**توجه:** این دستور فایل Private Key را از کامپیوتر حذف نمی‌کند؛ فقط آن را از Agent خارج می‌کند.

### **حذف تمام کلیدها از Agent**

```
ssh-add -D
```

تفاوت:

|دستور|عملکرد|
|---|---|
|`ssh-add -d`|حذف یک کلید مشخص از Agent|
|`ssh-add -D`|حذف تمام کلیدها از Agent|


## **18. تغییر آدرس Remote از HTTPS به SSH**

فرض کنید قبلاً Repository خود را با HTTPS به GitHub متصل کرده‌اید:

```
git remote -v
```

خروجی:

```
origin  https://github.com/username/repository.git (fetch)
origin  https://github.com/username/repository.git (push)
```

حالا می‌خواهید از SSH استفاده کنید.

### **مرحله اول: تغییر آدرس Remote**

دستور زیر را اجرا کنید:

```
git remote set-url origin git@github.com:username/repository.git
```

در این دستور:

- `git remote set-url` آدرس Remote را تغییر می‌دهد.
- `origin` نام Remote است.
- `git@github.com:username/repository.git` آدرس SSH Repository است.

### **مرحله دوم: بررسی تغییرات**

```
git remote -v
```

خروجی مورد انتظار:

```
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

اکنون Repository محلی از SSH برای ارتباط با GitHub استفاده می‌کند.

### **مرحله سوم: آزمایش ارتباط**

```
git fetch origin
```

اگر تنظیمات SSH صحیح باشد و دسترسی لازم را داشته باشید، Git می‌تواند اطلاعات Repository راه دور را دریافت کند.

**نکته:** تغییر Remote URL محتوای Repository یا Commitهای شما را تغییر نمی‌دهد؛ فقط روش اتصال را عوض می‌کند.

## **19. استفاده از چند SSH Key**

گاهی ممکن است بخواهید از یک کامپیوتر به چند حساب GitHub یا سرویس Git مختلف متصل شوید.

برای مثال:

- حساب شخصی GitHub
- حساب کاری GitHub
- حساب GitLab

در این شرایط می‌توانید برای هر حساب یک SSH Key مستقل بسازید.

مثال ساختار فایل‌ها:

```
.ssh/
│
├── id_ed25519_personal
├── id_ed25519_personal.pub
│
├── id_ed25519_work
├── id_ed25519_work.pub
│
└── config
```

### **تنظیم فایل SSH Config**

فایل `config` در مسیر `.ssh` به شما اجازه می‌دهد برای اتصال‌های مختلف، تنظیمات جداگانه تعریف کنید.

نمونه:

```
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

توضیح تنظیمات:

|گزینه|کاربرد|
|---|---|
|`Host`|نام مستعار اتصال|
|`HostName`|آدرس سرور واقعی|
|`User`|کاربر اتصال SSH|
|`IdentityFile`|مسیر Private Key|
|`IdentitiesOnly`|محدود کردن احراز هویت به کلید مشخص‌شده|

### **استفاده از حساب شخصی**

آدرس Remote:

```
git@github-personal:username/repository.git
```

### **استفاده از حساب کاری**

آدرس Remote:

```
git@github-work:company/repository.git
```

در این روش، SSH با توجه به نام مستعار، کلید مناسب را انتخاب می‌کند.

**نکته:** هر دو نام مستعار به `github.com` متصل می‌شوند؛ تفاوت آن‌ها در کلید احراز هویت مورد استفاده است.

## **20. تنظیمات امنیتی فایل‌های SSH**

از آنجایی که Private Key اطلاعات حساسی دارد، باید دسترسی به آن را محدود کنیم.

در Linux و macOS می‌توانیم از دستور زیر استفاده کنیم:

```
chmod 600 ~/.ssh/id_ed25519
```

این دستور مجوز فایل را به شکلی تنظیم می‌کند که فقط مالک فایل بتواند آن را بخواند و بنویسد.

برای پوشه SSH نیز معمولاً از این دستور استفاده می‌شود:

```
chmod 700 ~/.ssh
```

### **معنی مجوزها**

|Permission|معنی|
|---|---|
|`600`|فقط مالک اجازه خواندن و نوشتن دارد|
|`700`|فقط مالک اجازه خواندن، نوشتن و اجرا دارد|

**توجه:** دستور `chmod` مخصوص سیستم‌های Unix-like مانند Linux و macOS است. برای Windows باید از تنظیمات مجوز فایل در سیستم‌عامل استفاده کنید.

## **21. تفاوت SSH Authentication و SSH Commit Signing**

SSH فقط برای اتصال به GitHub استفاده نمی‌شود.

دو کاربرد مهم آن عبارت‌اند از:

### **21.1. SSH Authentication**

در این حالت از SSH Key برای اثبات هویت شما هنگام اتصال به GitHub استفاده می‌شود.

مثلاً:

```
git push origin main
```

Git با استفاده از SSH Key احراز هویت می‌کند.

### **21.2. SSH Commit Signing**

در این حالت از کلید SSH برای امضای دیجیتال Commit استفاده می‌شود.

هدف این است که بتوان صحت امضای Commit و ارتباط آن با کلید امضاکننده را بررسی کرد.

این قابلیت با احراز هویت SSH متفاوت است.

|ویژگی|Authentication|Commit Signing|
|---|---|---|
|هدف|اثبات هویت هنگام اتصال|تأیید امضای Commit|
|زمان استفاده|عملیات ارتباطی Git|هنگام ساخت Commit|
|تنظیم در GitHub|Authentication Key|Signing Key|
|کاربرد اصلی|دسترسی به Repository|اعتبارسنجی Commit|

**نکته:** اگر می‌خواهید از یک SSH Key هم برای Authentication و هم برای Signing استفاده کنید، در GitHub باید آن را برای هر دو کاربرد به‌درستی ثبت کنید.

GitHub Docs+2

## **22. خطاهای رایج SSH و روش رفع آن‌ها**

### **خطای اول: Permission denied (publickey)**

نمونه خطا:

```
git@github.com: Permission denied (publickey).
```

معنی: GitHub نتوانسته هویت شما را با کلید SSH تأیید کند.

دلایل احتمالی:

- Public Key در حساب GitHub ثبت نشده است.
- Private Key به SSH Agent اضافه نشده است.
- از کلید اشتباهی استفاده می‌کنید.
- آدرس Remote صحیح نیست.
- کلید متعلق به حساب دیگری است.

راهکار:

ابتدا کلیدهای بارگذاری‌شده را بررسی کنید:

```
ssh-add -l
```

سپس در صورت نیاز کلید را اضافه کنید:

```
ssh-add ~/.ssh/id_ed25519
```

اتصال را آزمایش کنید:

```
ssh -T git@github.com
```

### **خطای دوم: Could not open a connection to your authentication agent**

نمونه:

```
Could not open a connection to your authentication agent.
```

معنی: SSH Agent فعال نیست یا ترمینال به آن دسترسی ندارد.

راهکار در Git Bash:

```
eval "$(ssh-agent -s)"
```

سپس:

```
ssh-add ~/.ssh/id_ed25519
```

### **خطای سوم: The agent has no identities**

نمونه:

```
The agent has no identities.
```

معنی: در حال حاضر هیچ کلیدی به SSH Agent اضافه نشده است.

راهکار:

```
ssh-add ~/.ssh/id_ed25519
```

### **خطای چهارم: Host key verification failed**

نمونه:

```
Host key verification failed.
```

معنی: اعتبارسنجی هویت سرور SSH با مشکل روبه‌رو شده است.

دلایل احتمالی:

- اطلاعات ثبت‌شده در `known_hosts` با سرور فعلی تطابق ندارد.
- کلید میزبان تغییر کرده است.
- اتصال قبلی به سرور با مشکل مواجه شده است.

**نکته امنیتی:** برای رفع این خطا، بدون بررسی اثرانگشت رسمی GitHub، اطلاعات `known_hosts` را حذف نکنید یا هشدار را نادیده نگیرید.

### **خطای پنجم: Repository not found**

نمونه:

```
ERROR: Repository not found.
```

دلایل احتمالی:

- نام Repository اشتباه است.
- آدرس Remote صحیح نیست.
- حساب شما مجوز دسترسی به Repository را ندارد.
- SSH Key به حساب دارای دسترسی متصل نیست.

بررسی Remote:

```
git remote -v
```

### **خطای ششم: SSH Key در Windows کار نمی‌کند**

گاهی در Windows چند نسخه از OpenSSH وجود دارد؛ برای مثال نسخه داخلی Windows و نسخه همراه Git for Windows.

ممکن است SSH Agent با یک نسخه کار کند، اما Git از نسخه دیگری استفاده کند.

در چنین شرایطی می‌توانید بررسی کنید Git از کدام SSH استفاده می‌کند:

```
where ssh
```

در Git Bash نیز:

```
which ssh
```

در صورت نیاز، می‌توان Git را به استفاده از OpenSSH داخلی Windows هدایت کرد:

```
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

این تنظیم را فقط زمانی انجام دهید که واقعاً با ناسازگاری SSH Agent و SSH Client مواجه شده‌اید.

GitHub Docs+2

## **23. عیب‌یابی پیشرفته SSH**

اگر اتصال SSH برقرار نمی‌شود، می‌توانید از حالت Verbose استفاده کنید.

```
ssh -vT git@github.com
```

این دستور اطلاعات بیشتری درباره فرایند اتصال نمایش می‌دهد.

برای اطلاعات بیشتر:

```
ssh -vvT git@github.com
```

و برای جزئیات بسیار بیشتر:

```
ssh -vvvT git@github.com
```

این اطلاعات می‌توانند نشان دهند:

- کدام SSH Key انتخاب شده است.
- آیا SSH Agent فعال است؟
- آیا کلید به Agent اضافه شده است؟
- آیا سرور کلید را پذیرفته است؟
- در کدام مرحله اتصال شکست خورده است؟

**نکته امنیتی:** اگر خروجی عیب‌یابی را برای دیگران ارسال می‌کنید، اطلاعات حساس احتمالی مانند مسیرهای شخصی یا جزئیات محیط خود را بررسی و در صورت نیاز حذف کنید. هرگز Private Key یا Passphrase را ارسال نکنید.

## **24. Best Practices در استفاده از SSH**

برای استفاده امن و حرفه‌ای از SSH، موارد زیر را رعایت کنید:

1. برای ساخت کلیدهای جدید، در صورت سازگاری از Ed25519 استفاده کنید.
2. برای Private Key یک Passphrase قوی تعیین کنید.
3. فایل Private Key را به هیچ‌وجه در Repository قرار ندهید.
4. فقط Public Key را در GitHub ثبت کنید.
5. برای دستگاه‌های مختلف، کلیدهای مستقل داشته باشید.
6. برای هر کلید عنوان مشخصی انتخاب کنید.
7. پیش از ساخت کلید جدید، کلیدهای موجود را بررسی کنید.
8. از SSH Agent برای مدیریت کلیدهای دارای Passphrase استفاده کنید.
9. اتصال SSH را با `ssh -T git@github.com` آزمایش کنید.
10. اثرانگشت سرور را پیش از تأیید اتصال اولیه بررسی کنید.
11. اگر کلیدی افشا شد، آن را از حساب GitHub حذف و کلید جدیدی تولید کنید.
12. کلیدهای مربوط به دستگاه‌های قدیمی یا غیرقابل اعتماد را از حساب خود حذف کنید.
13. از یک کلید مشترک برای افراد مختلف استفاده نکنید.
14. فایل `.ssh/config` را برای مدیریت چند حساب به‌درستی تنظیم کنید.
15. کلیدهای SSH را در فایل `.gitignore` قرار دادن کافی نمی‌دانید؛ آن‌ها را اساساً خارج از Repository نگه دارید.

## **25. جدول مرجع دستورات SSH**

|دستور|کاربرد|
|---|---|
|`ssh-keygen -t ed25519`|ساخت SSH Key|
|`ssh-keygen -t ed25519 -C "email"`|ساخت کلید همراه با Comment|
|`ls -al ~/.ssh`|مشاهده فایل‌های SSH|
|`eval "$(ssh-agent -s)"`|فعال‌سازی Agent در محیط‌های سازگار|
|`ssh-add ~/.ssh/id_ed25519`|افزودن کلید به Agent|
|`ssh-add -l`|نمایش کلیدهای بارگذاری‌شده|
|`ssh-add -d ~/.ssh/id_ed25519`|حذف یک کلید از Agent|
|`ssh-add -D`|حذف تمام کلیدها از Agent|
|`ssh -T git@github.com`|آزمایش اتصال به GitHub|
|`ssh -vT git@github.com`|آزمایش اتصال همراه با جزئیات|
|`chmod 600 ~/.ssh/id_ed25519`|محدود کردن دسترسی Private Key|
|`git remote -v`|مشاهده آدرس Remote|
|`git remote set-url origin URL`|تغییر آدرس Remote|

## **26. واژه‌نامه فصل**

|اصطلاح|معنی|
|---|---|
|SSH|پروتکل ارتباطی امن|
|Secure Shell|پوسته امن|
|SSH Key|کلید احراز هویت SSH|
|Public Key|کلید عمومی|
|Private Key|کلید خصوصی|
|Key Pair|جفت کلید|
|SSH Agent|ابزار مدیریت کلیدهای SSH|
|Passphrase|عبارت عبور محافظ کلید خصوصی|
|Authentication|احراز هویت|
|Encryption|رمزنگاری|
|Fingerprint|اثرانگشت رمزنگاری‌شده|
|Host|میزبان یا سرور|
|`known_hosts`|فایل ثبت هویت میزبان‌های شناخته‌شده|
|`ssh-keygen`|ابزار تولید کلید SSH|
|`ssh-add`|ابزار مدیریت کلیدهای Agent|
|IdentityFile|مسیر فایل کلید خصوصی|
|SSH Config|فایل تنظیمات اتصال SSH|
|Commit Signing|امضای دیجیتال Commit|

## **27. تمرین‌های فصل**

### **تمرین 1: شناخت SSH**

به سؤالات زیر پاسخ دهید:

1. SSH مخفف چیست؟
2. تفاوت Public Key و Private Key چیست؟
3. کدام کلید باید در GitHub ثبت شود؟
4. آیا می‌توان Private Key را در Repository قرار داد؟
5. SSH Agent چه کاربردی دارد؟

### **تمرین 2: ساخت SSH Key**

یک SSH Key با الگوریتم Ed25519 بسازید.

شرایط:

- از Email دلخواه خود به‌عنوان Comment استفاده کنید.
- برای کلید Passphrase تعیین کنید.
- نام پیش‌فرض کلید را در صورت نداشتن کلید قبلی انتخاب کنید.
- وجود دو فایل Public و Private را بررسی کنید.

### **تمرین 3: مدیریت SSH Agent**

کارهای زیر را انجام دهید:

1. SSH Agent را فعال کنید.
2. Private Key را به آن اضافه کنید.
3. کلیدهای بارگذاری‌شده را نمایش دهید.
4. کلید را از Agent حذف کنید.
5. دوباره وضعیت Agent را بررسی کنید.

### **تمرین 4: اتصال به GitHub**

1. Public Key را کپی کنید.
2. آن را در حساب GitHub ثبت کنید.
3. اتصال SSH را آزمایش کنید.
4. پیام موفقیت‌آمیز اتصال را بررسی کنید.

### **تمرین 5: تغییر HTTPS به SSH**

یک Repository محلی که با HTTPS به GitHub متصل است انتخاب کنید.

آن را به SSH تغییر دهید و با دستور `git remote -v` نتیجه را بررسی کنید.

## **28. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

1. Secure Shell
2. Public Key برای ثبت در سرویس و Private Key برای نگهداری محرمانه در سیستم محلی استفاده می‌شود.
3. Public Key
4. خیر.
5. مدیریت کلیدهای خصوصی و فراهم کردن امکان استفاده از آن‌ها بدون وارد کردن مکرر Passphrase.

### **پاسخ تمرین 2**

```
ssh-keygen -t ed25519 -C "your@email.com"
```

بررسی فایل‌ها:

```
ls -al ~/.ssh
```

### **پاسخ تمرین 3**

فعال‌سازی Agent:

```
eval "$(ssh-agent -s)"
```

افزودن کلید:

```
ssh-add ~/.ssh/id_ed25519
```

مشاهده کلیدها:

```
ssh-add -l
```

حذف کلید:

```
ssh-add -d ~/.ssh/id_ed25519
```

بررسی مجدد:

```
ssh-add -l
```

### **پاسخ تمرین 4**

```
ssh -T git@github.com
```

خروجی موفقیت‌آمیز باید شامل نام کاربری GitHub شما و پیام احراز هویت موفق باشد.

### **پاسخ تمرین 5**

```
git remote set-url origin git@github.com:username/repository.git
```

بررسی:

```
git remote -v
```

## **29. Mini Project - راه‌اندازی اتصال امن GitHub با SSH**

پروژه عملی

در این پروژه می‌خواهیم یک Repository محلی را با استفاده از SSH به GitHub متصل کنیم.

### **مرحله 1: بررسی SSH**

```
ssh -V
```

این دستور نسخه SSH را نمایش می‌دهد.

### **مرحله 2: بررسی کلیدهای موجود**

```
ls -al ~/.ssh
```

اگر کلید مناسب ندارید، یک کلید جدید بسازید:

```
ssh-keygen -t ed25519 -C "your@email.com"
```

### **مرحله 3: فعال‌سازی Agent**

```
eval "$(ssh-agent -s)"
```

### **مرحله 4: افزودن کلید**

```
ssh-add ~/.ssh/id_ed25519
```

### **مرحله 5: ثبت Public Key در GitHub**

```
clip < ~/.ssh/id_ed25519.pub
```

کلید کپی‌شده را در بخش SSH and GPG keys حساب GitHub ثبت کنید.

### **مرحله 6: آزمایش اتصال**

```
ssh -T git@github.com
```

### **مرحله 7: اتصال Repository**

```
git remote set-url origin git@github.com:username/repository.git
```

### **مرحله 8: آزمایش عملیات Git**

```
git fetch origin
git pull origin main
git push origin main
```

در صورتی که تمام مراحل به‌درستی انجام شوند، Repository شما می‌تواند از طریق SSH با GitHub ارتباط برقرار کند.

## **30. سؤالات مرور و مصاحبه**

1. SSH چیست و چه کاربردی در Git دارد؟
2. تفاوت HTTPS و SSH چیست؟
3. Public Key و Private Key چه تفاوتی دارند؟
4. چرا نباید Private Key را در GitHub قرار دهیم؟
5. دستور `ssh-keygen` چه کاری انجام می‌دهد؟
6. الگوریتم Ed25519 چیست؟
7. Passphrase چه کاربردی دارد؟
8. SSH Agent چیست؟
9. تفاوت `ssh-add -l` و `ssh-add -d` چیست؟
10. دستور `ssh -T git@github.com` چه کاری انجام می‌دهد؟
11. چرا ممکن است با خطای `Permission denied (publickey)` مواجه شویم؟
12. چگونه می‌توان یک Repository را از HTTPS به SSH تغییر داد؟
13. فایل `known_hosts` چه کاربردی دارد؟
14. چگونه چند SSH Key را برای چند حساب GitHub مدیریت می‌کنیم؟
15. تفاوت SSH Authentication و SSH Commit Signing چیست؟

## **31. جمع‌بندی**

در این فصل با SSH و کاربرد آن در GitHub آشنا شدیم.

مهم‌ترین مواردی که باید به خاطر بسپارید:

- SSH یک روش امن برای اتصال به Repositoryهای راه دور است.
- SSH از دو کلید Public و Private استفاده می‌کند.
- Public Key را در GitHub ثبت می‌کنیم.
- Private Key باید محرمانه باقی بماند.
- `ssh-keygen` برای ساخت کلید استفاده می‌شود.
- `ssh-agent` کلیدهای خصوصی را مدیریت می‌کند.
- `ssh-add` برای افزودن و حذف کلیدها از Agent استفاده می‌شود.
- `ssh -T git@github.com` برای آزمایش اتصال SSH کاربرد دارد.
- با `git remote set-url` می‌توان روش اتصال Repository را از HTTPS به SSH تغییر داد.

**مهم‌ترین نکته این فصل:** کلید عمومی را به اشتراک بگذارید، اما کلید خصوصی را همیشه محرمانه نگه دارید.

---