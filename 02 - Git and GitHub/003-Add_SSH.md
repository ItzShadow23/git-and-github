# **فصل 3 - افزودن SSH به Repository در Git (Git Remote Add SSH)**

## **1. مقدمه**

در فصل قبل با SSH، ساخت کلیدهای عمومی و خصوصی، راه‌اندازی SSH Agent و اتصال امن به GitHub آشنا شدیم.
در این فصل می‌خواهیم از SSH برای اتصال یک Repository محلی به Repository راه دور در GitHub استفاده کنیم.
فرض کنید یک پروژه روی کامپیوتر خود دارید و می‌خواهید آن را به GitHub متصل کنید. برای این کار باید آدرس SSH مخزن راه دور را به Git معرفی کنیم.

دستور اصلی این فصل:

```
git remote add origin git@github.com:username/repository.git
```

با اجرای این دستور، Git آدرس Repository راه دور را با نام `origin` ذخیره می‌کند.

در این فصل یاد می‌گیریم:

- چگونه آدرس SSH یک Repository را از GitHub دریافت کنیم؟
- چگونه یک Remote جدید با SSH بسازیم؟
- تفاوت `git remote add` و `git remote set-url` چیست؟
- چگونه Remote را بررسی کنیم؟
- چگونه تغییرات را با SSH به GitHub ارسال کنیم؟
- چگونه خطاهای رایج اتصال را برطرف کنیم؟

## **2. پیش‌نیازهای اتصال با SSH**

قبل از افزودن Remote با SSH باید شرایط زیر برقرار باشند:

1. Git روی سیستم نصب شده باشد.
2. یک Repository محلی داشته باشید.
3. یک Repository در GitHub ساخته باشید.
4. یک SSH Key معتبر داشته باشید.
5. Public Key در حساب GitHub ثبت شده باشد.
6. اتصال SSH به GitHub با موفقیت آزمایش شده باشد.

برای بررسی اتصال:

```
ssh -T git@github.com
```

خروجی موفقیت‌آمیز معمولاً مشابه زیر است:

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

اگر این پیام را دریافت کردید، احراز هویت SSH شما موفق بوده است.

## **3. آدرس SSH در GitHub چیست؟**

هر Repository در GitHub دارای آدرس مخصوصی برای Clone و ارتباط با آن است.

برای دریافت آدرس SSH:

1. وارد Repository موردنظر در GitHub شوید.
2. روی دکمه **Code** کلیک کنید.
3. تب **SSH** را انتخاب کنید.
4. آدرس نمایش‌داده‌شده را کپی کنید.

[Syncing to GitHub | Modelbit Documentation](https://images.openai.com/static-rsc-4/J0altgBLhwnfaeuIm0bDO4RnMTU3I1UQEnShhdj7xJcgNL1cD6CpVxworR8f19ZWSBTalddhceMAhYyyNRnnEpd3738FoRaYI5z_ragu29kVF1UYBMGpZjVFFhlmWoeokafflPgpZARDiFd_zwKJqFPqhIJu35Iz9WKNaf3cdV4?purpose=inline)

[doc.modelbit.com](https://doc.modelbit.com/git/syncing-to-github/?utm_source=chatgpt.com)

ساختار آدرس SSH:

```
git@github.com:username/repository.git
```

اجزای آدرس:

|بخش|مفهوم|
|---|---|
|`git`|نام کاربری اتصال SSH|
|`github.com`|آدرس سرور GitHub|
|`username`|نام حساب یا سازمان مالک Repository|
|`repository`|نام Repository|
|`.git`|پسوند رایج آدرس Git Repository|

مثال:

```
git@github.com:octocat/Hello-World.git
```

در این مثال:

- `octocat` مالک Repository است.
- `Hello-World` نام Repository است.
- اتصال از طریق SSH انجام می‌شود.

**نکته:** آدرس SSH با آدرس HTTPS متفاوت است. هنگام استفاده از SSH، ابتدای آدرس `git@github.com:` است، نه `https://github.com/`.

GitHub+1

## **4. دستور git remote add**

برای افزودن یک Repository راه دور به Repository محلی از دستور زیر استفاده می‌کنیم:

```
git remote add <remote-name> <remote-url>
```

اجزای دستور:

|بخش|کاربرد|
|---|---|
|`git`|اجرای Git|
|`remote`|مدیریت Repositoryهای راه دور|
|`add`|افزودن Remote جدید|
|`<remote-name>`|نام دلخواه Remote|
|`<remote-url>`|آدرس Repository راه دور|

برای GitHub معمولاً نام `origin` را انتخاب می‌کنیم.

بنابراین دستور به این شکل خواهد بود:

```
git remote add origin git@github.com:username/repository.git
```

این دستور فقط اطلاعات Remote را در تنظیمات Repository محلی ذخیره می‌کند؛ هنوز هیچ فایلی را به GitHub ارسال نمی‌کند.

GitHub+1

## **5. مفهوم origin چیست؟**

`origin` یک نام قراردادی و متداول برای Remote اصلی Repository است.

فرض کنید Repository محلی شما با Repository زیر در GitHub ارتباط دارد:

```
git@github.com:username/HTML-Doc.git
```

می‌توانید این آدرس را با نام `origin` ذخیره کنید.

پس از آن، به‌جای نوشتن آدرس طولانی، می‌توانید از نام `origin` استفاده کنید.

برای مثال:

```
git fetch origin
```

یا:

```
git push origin main
```

نکته مهم این است که `origin` نامی ویژه و اجباری در Git نیست؛ شما می‌توانید نام دیگری انتخاب کنید.

برای مثال:

```
git remote add github git@github.com:username/repository.git
```

در این حالت نام Remote شما `github` خواهد بود.

## **6. افزودن Remote با SSH به Repository محلی**

فرض کنید پروژه‌ای روی کامپیوتر دارید و می‌خواهید آن را به GitHub متصل کنید.

ساختار پروژه:

```
MyProject/
│
├── main.py
├── README.md
└── .git/
```

ابتدا وارد پوشه پروژه شوید:

```
cd MyProject
```

سپس دستور زیر را اجرا کنید:

```
git remote add origin git@github.com:username/MyProject.git
```

در این مثال، Git آدرس SSH مخزن GitHub را با نام `origin` ذخیره می‌کند.

برای بررسی:

```
git remote -v
```

خروجی:

```
origin  git@github.com:username/MyProject.git (fetch)
origin  git@github.com:username/MyProject.git (push)
```

اکنون Repository محلی به Remote متصل شده است.

اتصال Remote انجام شد

**توجه:** اتصال Remote به معنی ارسال فایل‌ها نیست. برای ارسال Commitها باید از `git push` استفاده کنید.

## **7. تفاوت Fetch و Push در خروجی git remote -v**

هنگام اجرای دستور زیر:

```
git remote -v
```

برای هر Remote معمولاً دو آدرس نمایش داده می‌شود:

```
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

معنی آن‌ها:

- `(fetch)`: آدرسی که Git برای دریافت اطلاعات از Remote استفاده می‌کند.
- `(push)`: آدرسی که Git برای ارسال اطلاعات به Remote استفاده می‌کند.

در حالت معمول هر دو آدرس یکسان هستند؛ اما Git امکان تنظیم آدرس‌های متفاوت برای دریافت و ارسال را نیز فراهم می‌کند.

## **8. بررسی Remoteهای موجود**

برای مشاهده نام Remoteهای موجود:

```
git remote
```

خروجی:

```
origin
```

برای مشاهده نام و آدرس آن‌ها:

```
git remote -v
```

خروجی:

```
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

اگر هیچ Remoteای تعریف نشده باشد، دستور `git remote` خروجی‌ای نمایش نمی‌دهد.

## **9. ارسال Commitها به GitHub با SSH**

پس از افزودن Remote، می‌توانیم Commitهای محلی را به GitHub ارسال کنیم.

ابتدا وضعیت Repository را بررسی کنید:

```
git status
```

سپس تغییرات را Stage کنید:

```
git add .
```

یک Commit ایجاد کنید:

```
git commit -m "Initial commit"
```

در نهایت:

```
git push -u origin main
```

توضیح دستور:

|بخش|کاربرد|
|---|---|
|`git push`|ارسال Commitها به Remote|
|`-u`|تنظیم Upstream برای Branch فعلی|
|`origin`|نام Remote|
|`main`|نام Branch مقصد|

گزینه `-u` باعث می‌شود در دفعات بعد، در شرایط معمول بتوانید فقط از دستور زیر استفاده کنید:

```
git push
```

البته اگر نام Branch شما `main` نیست، باید نام واقعی Branch را جایگزین کنید.

GitHub Docs+1

## **10. تفاوت git remote add و git remote set-url**

این دو دستور کاربرد متفاوتی دارند و نباید آن‌ها را با یکدیگر اشتباه بگیریم.

### **دستور git remote add**

برای افزودن یک Remote جدید استفاده می‌شود.

```
git remote add origin git@github.com:username/repository.git
```

این دستور زمانی مناسب است که هنوز Remoteای با نام `origin` تعریف نکرده باشید.

### **دستور git remote set-url**

برای تغییر آدرس یک Remote موجود استفاده می‌شود.

```
git remote set-url origin git@github.com:username/repository.git
```

برای مثال، فرض کنید Repository شما قبلاً با HTTPS متصل شده است:

```
origin  https://github.com/username/repository.git
```

حالا می‌خواهید اتصال را به SSH تغییر دهید.

```
git remote set-url origin git@github.com:username/repository.git
```

### **مقایسه**

|ویژگی|`remote add`|`remote set-url`|
|---|---|---|
|کاربرد|افزودن Remote|تغییر آدرس Remote|
|نیاز به Remote قبلی|ندارد|دارد|
|ایجاد نام Remote|بله|خیر|
|تغییر آدرس موجود|خیر|بله|

**قانون ساده برای به خاطر سپردن:**

- اگر Remote وجود ندارد: `add`
- اگر Remote وجود دارد و می‌خواهید آدرسش را عوض کنید: `set-url`

GitHub+1

## **11. تغییر اتصال از HTTPS به SSH**

یکی از کاربردهای مهم این فصل، تبدیل اتصال HTTPS به SSH است.

فرض کنید Repository شما قبلاً با HTTPS متصل شده است.

### **مرحله اول: بررسی آدرس فعلی**

```
git remote -v
```

خروجی:

```
origin  https://github.com/username/repository.git (fetch)
origin  https://github.com/username/repository.git (push)
```

### **مرحله دوم: تغییر آدرس**

```
git remote set-url origin git@github.com:username/repository.git
```

### **مرحله سوم: بررسی مجدد**

```
git remote -v
```

خروجی:

```
origin  git@github.com:username/repository.git (fetch)
origin  git@github.com:username/repository.git (push)
```

اکنون Remote شما از SSH استفاده می‌کند.

**نکته:** این تغییر باعث حذف Commitها، Branchها یا فایل‌های Repository نمی‌شود. فقط آدرس ارتباطی Remote تغییر می‌کند.

GitHub Docs+1

## **12. افزودن چند Remote به یک Repository**

Git اجازه می‌دهد یک Repository محلی را به چند Repository راه دور متصل کنید.

برای مثال، ممکن است بخواهید پروژه خود را هم‌زمان به GitHub و یک سرور دیگر متصل کنید.

```
git remote add origin git@github.com:username/project.git
```

```
git remote add backup git@github.com:username/project-backup.git
```

اکنون با دستور زیر Remoteها را مشاهده کنید:

```
git remote -v
```

خروجی:

```
backup  git@github.com:username/project-backup.git (fetch)
backup  git@github.com:username/project-backup.git (push)

origin  git@github.com:username/project.git (fetch)
origin  git@github.com:username/project.git (push)
```

### **ارسال Commitها به Remote اصلی**

```
git push origin main
```

### **ارسال Commitها به Remote پشتیبان**

```
git push backup main
```

در این حالت، هر دو Remote به یک Repository محلی متصل هستند، اما مقصد ارسال اطلاعات متفاوت است.

**نکته:** افزودن چند Remote به معنی همگام‌سازی خودکار آن‌ها نیست. برای ارسال تغییرات به هر Remote باید عملیات مربوط به آن را جداگانه انجام دهید.

## **13. تفاوت Remote با Clone**

این دو مفهوم به یکدیگر مرتبط هستند، اما یکسان نیستند.

### **Clone**

با دستور `git clone` یک کپی محلی از Repository راه دور ایجاد می‌کنیم.

```
git clone git@github.com:username/repository.git
```

Git هنگام Clone کردن، اطلاعات Remote اصلی را نیز معمولاً با نام `origin` تنظیم می‌کند.

### **Remote Add**

با `git remote add` یک آدرس راه دور را به Repository محلی موجود اضافه می‌کنیم.

```
git remote add origin git@github.com:username/repository.git
```

### **مقایسه**

|ویژگی|Clone|Remote Add|
|---|---|---|
|ساخت کپی محلی|بله|خیر|
|افزودن Remote|معمولاً بله|بله|
|دریافت تاریخچه Repository|بله|خیر|
|ایجاد پوشه Repository|معمولاً بله|خیر|
|کاربرد|دریافت یک Repository موجود|اتصال Repository محلی موجود|

**نکته مهم:** اگر Repository را با `git clone` دریافت کرده‌اید، معمولاً نیازی نیست دوباره `origin` را اضافه کنید.

## **14. خطاهای رایج هنگام افزودن Remote با SSH**

### **خطای اول: remote origin already exists**

نمونه:

```
error: remote origin already exists.
```

**علت:** قبلاً یک Remote با نام `origin` تعریف شده است.

بررسی Remoteهای موجود:

```
git remote -v
```

اگر فقط قصد تغییر آدرس را دارید:

```
git remote set-url origin git@github.com:username/repository.git
```

اگر می‌خواهید Remote دیگری اضافه کنید، نام متفاوتی انتخاب کنید:

```
git remote add github-backup git@github.com:username/backup.git
```

### **خطای دوم: Permission denied (publickey)**

نمونه:

```
git@github.com: Permission denied (publickey).
```

**علت:** GitHub نتوانسته هویت شما را با SSH Key تأیید کند.

بررسی اتصال:

```
ssh -T git@github.com
```

بررسی کلیدهای Agent:

```
ssh-add -l
```

در صورت نیاز:

```
ssh-add ~/.ssh/id_ed25519
```

همچنین مطمئن شوید Public Key در حساب GitHub ثبت شده است.

### **خطای سوم: Repository not found**

نمونه:

```
ERROR: Repository not found.
```

دلایل احتمالی:

- نام حساب اشتباه است.
- نام Repository اشتباه است.
- آدرس SSH نادرست است.
- حساب شما دسترسی لازم به Repository خصوصی را ندارد.

برای بررسی آدرس:

```
git remote -v
```

### **خطای چهارم: No such remote**

نمونه:

```
fatal: No such remote 'origin'
```

**علت:** Remote موردنظر در Repository وجود ندارد.

برای بررسی:

```
git remote
```

اگر Remote تعریف نشده است، آن را اضافه کنید:

```
git remote add origin git@github.com:username/repository.git
```

### **خطای پنجم: Could not resolve hostname**

نمونه:

```
ssh: Could not resolve hostname github.com
```

**علت:** سیستم نمی‌تواند نام دامنه GitHub را به آدرس شبکه تبدیل کند.

دلایل احتمالی:

- مشکل اتصال اینترنت
- مشکل DNS
- تنظیمات شبکه یا Proxy
- محدودیت شبکه در دسترسی به GitHub

در این شرایط ابتدا اتصال شبکه و امکان دسترسی به GitHub را بررسی کنید.

GitHub+2

## **15. Best Practices**

برای مدیریت حرفه‌ای Remoteهای SSH این نکات را رعایت کنید:

1. برای Remote اصلی معمولاً از نام `origin` استفاده کنید.
2. آدرس SSH را مستقیماً از بخش Code در GitHub دریافت کنید.
3. قبل از افزودن Remote جدید، Remoteهای موجود را بررسی کنید.
4. برای تغییر آدرس Remote موجود از `set-url` استفاده کنید.
5. بعد از افزودن Remote، با `git remote -v` آن را بررسی کنید.
6. قبل از Push، مطمئن شوید SSH Authentication موفق است.
7. برای Repositoryهای مختلف از نام‌های واضح و قابل تشخیص استفاده کنید.
8. از افزودن Remoteهای تکراری با نام‌های متفاوت بدون نیاز واقعی خودداری کنید.
9. برای پروژه‌های مهم، مقصد Push را قبل از ارسال Commit بررسی کنید.
10. Private Key را خارج از پوشه پروژه نگهداری کنید.

## **16. جدول مرجع دستورات فصل**

|دستور|کاربرد|
|---|---|
|`git remote`|نمایش نام Remoteها|
|`git remote -v`|نمایش نام و آدرس Remoteها|
|`git remote add origin URL`|افزودن Remote جدید|
|`git remote set-url origin URL`|تغییر آدرس Remote|
|`git remote show origin`|نمایش اطلاعات Remote|
|`git remote remove origin`|حذف Remote|
|`git remote rename origin github`|تغییر نام Remote|
|`ssh -T git@github.com`|آزمایش اتصال SSH|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git pull origin main`|دریافت و ادغام تغییرات|
|`git push origin main`|ارسال Commitها|
|`git push -u origin main`|ارسال و تنظیم Upstream|

## **17. تمرین‌های فصل**

### **تمرین 1: دریافت آدرس SSH**

به یک Repository در GitHub بروید و آدرس SSH آن را پیدا کنید.

به سؤالات پاسخ دهید:

1. آدرس SSH با چه عبارتی شروع می‌شود؟
2. تفاوت آدرس SSH و HTTPS چیست؟
3. چرا باید از آدرس SSH صحیح استفاده کنیم؟

### **تمرین 2: افزودن Remote**

یک Repository محلی ایجاد کنید و آن را به یک Repository در GitHub متصل کنید.

شرایط:

- نام Remote باید `origin` باشد.
- روش اتصال باید SSH باشد.
- آدرس Remote را پس از افزودن بررسی کنید.

### **تمرین 3: تغییر HTTPS به SSH**

یک Repository انتخاب کنید که با HTTPS متصل شده است.

آن را به SSH تغییر دهید و خروجی `git remote -v` را بررسی کنید.

### **تمرین 4: مدیریت چند Remote**

یک Repository محلی را به دو Repository راه دور متصل کنید.

نام Remoteها:

- `origin`
- `backup`

سپس Commitهای خود را به هر دو Remote ارسال کنید.

### **تمرین 5: عیب‌یابی**

فرض کنید هنگام اجرای دستور زیر با خطا مواجه می‌شوید:

```
git remote add origin git@github.com:username/project.git
```

خروجی:

```
error: remote origin already exists.
```

به سؤالات پاسخ دهید:

1. دلیل این خطا چیست؟
2. چگونه Remoteهای موجود را بررسی می‌کنید؟
3. اگر بخواهید آدرس `origin` را تغییر دهید، از چه دستوری استفاده می‌کنید؟

## **18. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

آدرس SSH معمولاً با این ساختار شروع می‌شود:

```
git@github.com:
```

نمونه:

```
git@github.com:username/project.git
```

در مقابل، آدرس HTTPS با `https://github.com/` شروع می‌شود.

### **پاسخ تمرین 2**

افزودن Remote:

```
git remote add origin git@github.com:username/project.git
```

بررسی:

```
git remote -v
```

### **پاسخ تمرین 3**

```
git remote set-url origin git@github.com:username/project.git
```

بررسی:

```
git remote -v
```

### **پاسخ تمرین 4**

افزودن Remoteها:

```
git remote add origin git@github.com:username/project.git
```

```
git remote add backup git@github.com:username/project-backup.git
```

ارسال به Remote اصلی:

```
git push -u origin main
```

ارسال به Remote پشتیبان:

```
git push backup main
```

### **پاسخ تمرین 5**

دلیل خطا این است که Remoteای با نام `origin` از قبل وجود دارد.

بررسی:

```
git remote -v
```

تغییر آدرس:

```
git remote set-url origin git@github.com:username/project.git
```

## **19. Mini Project - انتشار یک پروژه محلی در GitHub با SSH**

پروژه عملی

در این پروژه یک Repository محلی را از ابتدا به GitHub متصل می‌کنیم.

### **مرحله 1: ساخت Repository محلی**

```
mkdir Python-Calculator
cd Python-Calculator
git init
```

### **مرحله 2: ایجاد فایل پروژه**

فایل `main.py`:

```
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


print(add(10, 5))
print(subtract(10, 5))
```

### **مرحله 3: ایجاد Commit**

```
git add .
git commit -m "Initial commit"
```

### **مرحله 4: ساخت Repository در GitHub**

در GitHub یک Repository با نام زیر بسازید:

```
Python-Calculator
```

برای این تمرین بهتر است هنگام ساخت Repository، گزینه‌های ایجاد خودکار README و Gitignore را انتخاب نکنید تا تاریخچه محلی و راه دور از ابتدا مستقل نشوند.

### **مرحله 5: دریافت آدرس SSH**

آدرس Repository را از بخش Code و تب SSH کپی کنید.

نمونه:

```
git@github.com:username/Python-Calculator.git
```

### **مرحله 6: افزودن Remote**

```
git remote add origin git@github.com:username/Python-Calculator.git
```

### **مرحله 7: بررسی Remote**

```
git remote -v
```

### **مرحله 8: ارسال پروژه**

```
git branch -M main
git push -u origin main
```

### **مرحله 9: بررسی نتیجه**

به Repository خود در GitHub مراجعه کنید.

باید فایل زیر را مشاهده کنید:

```
main.py
```

اکنون پروژه محلی شما با استفاده از SSH به GitHub متصل شده و Commitهای آن منتشر شده‌اند.

## **20. سؤالات مرور و مصاحبه**

1. دستور `git remote add` چه کاری انجام می‌دهد؟
2. چرا معمولاً نام `origin` را برای Remote انتخاب می‌کنیم؟
3. ساختار آدرس SSH در GitHub چگونه است؟
4. تفاوت `git remote add` و `git remote set-url` چیست؟
5. آیا افزودن Remote باعث ارسال فایل‌ها به GitHub می‌شود؟
6. چگونه آدرس Remoteهای موجود را مشاهده می‌کنیم؟
7. تفاوت `git clone` و `git remote add` چیست؟
8. چگونه یک Repository را از HTTPS به SSH تغییر می‌دهیم؟
9. آیا می‌توان چند Remote به یک Repository محلی اضافه کرد؟
10. خطای `remote origin already exists` چه مفهومی دارد؟
11. برای ارسال Commitها به Remote اصلی از چه دستوری استفاده می‌کنیم؟
12. گزینه `-u` در دستور `git push -u origin main` چه کاربردی دارد؟

## **21. جمع‌بندی**

در این فصل یاد گرفتیم چگونه یک Repository محلی را با استفاده از SSH به GitHub متصل کنیم.

مهم‌ترین دستورات این فصل:

```
git remote add origin git@github.com:username/repository.git
```

برای افزودن Remote جدید.

```
git remote -v
```

برای مشاهده و بررسی آدرس Remoteها.

```
git remote set-url origin git@github.com:username/repository.git
```

برای تغییر آدرس Remote موجود.

```
git push -u origin main
```

برای ارسال Commitها و تنظیم Upstream.

**نکته کلیدی:** در فصل قبل یاد گرفتیم چگونه SSH Key بسازیم و احراز هویت کنیم؛ در این فصل یاد گرفتیم چگونه از آن برای اتصال Repository محلی به GitHub استفاده کنیم.

---