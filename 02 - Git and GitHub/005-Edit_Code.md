# **فصل 5 - ویرایش کد در GitHub (Git Remote Edit Code)**

## **1. مقدمه**

یکی از قابلیت‌های کاربردی GitHub این است که می‌توانیم فایل‌های یک Repository را مستقیماً از طریق مرورگر ویرایش کنیم؛ بدون اینکه لازم باشد Repository را روی کامپیوتر خودمان Clone کنیم یا از طریق Terminal دستورات Git را اجرا کنیم.

برای مثال، فرض کن یک Repository در GitHub داری و می‌خواهی:

- یک خط از فایل `README.md` را تغییر بدهی.
    
- اشتباه تایپی داخل یک فایل Python را اصلاح کنی.
    
- توضیحات یک فایل HTML را به‌روزرسانی کنی.
    
- یک فایل Markdown را ویرایش کنی.
    
- تغییرات کوچکی در مستندات پروژه ایجاد کنی.

برای این کار می‌توانی وارد GitHub شوی، فایل موردنظر را باز کنی، آن را ویرایش کنی و تغییرات را به‌صورت یک Commit ثبت کنی.
این قابلیت به تو اجازه می‌دهد بدون استفاده از Git محلی، تغییرات را مستقیماً در Repository راه دور ثبت کنی.

در این فصل با روش ویرایش فایل‌ها در GitHub، ثبت Commit، ساخت Branch و ایجاد Pull Request آشنا می‌شویم.

## **2. مفهوم Git Remote Edit Code**

عبارت `Remote Edit Code` به معنای ویرایش کد یا فایل‌هایی است که در یک Repository راه دور قرار دارند.

در حالت معمول، برای ویرایش یک پروژه از طریق Git از چنین فرآیندی استفاده می‌کنیم:

1. Repository را با `git clone` دریافت می‌کنیم.
    
2. فایل‌های پروژه را روی کامپیوتر ویرایش می‌کنیم.
    
3. تغییرات را با `git add` وارد Staging می‌کنیم.
    
4. با `git commit` تغییرات را ثبت می‌کنیم.
    
5. با `git push` تغییرات را به GitHub ارسال می‌کنیم.

اما GitHub امکان ویرایش مستقیم فایل‌ها از طریق رابط کاربری وب را نیز فراهم می‌کند.

در این روش، بخش زیادی از مراحل Git از طریق رابط گرافیکی GitHub انجام می‌شود.

**مقایسه دو روش ویرایش**

Local Editing

ویرایش روی کامپیوتر

Clone Repository

Edit Files

Add → Commit → Push

GitHub Repository

Remote Editing

ویرایش مستقیم در GitHub

GitHub Repository

Edit File in Browser

Commit Changes

Updated Repository

نکته مهم: در روش Remote Editing، تغییرات پس از ثبت Commit در GitHub ذخیره می‌شوند؛ اما نسخه‌ای که قبلاً روی کامپیوتر خودت Clone کرده‌ای، به‌صورت خودکار تغییر نمی‌کند. برای دریافت تغییرات جدید باید از `git pull` استفاده کنی.

## **3. پیش‌نیازهای ویرایش فایل در GitHub**

برای استفاده از این قابلیت به موارد زیر نیاز داری:

|پیش‌نیاز|توضیح|
|---|---|
|GitHub Account|حساب کاربری GitHub|
|Repository|یک Repository در GitHub|
|File|فایلی که قصد ویرایش آن را داری|
|Permission|دسترسی مناسب برای تغییر فایل|
|Internet|اتصال به اینترنت|

اگر Repository متعلق به خودت باشد و مجوز لازم را داشته باشی، می‌توانی فایل‌های آن را ویرایش کنی.

اگر Repository متعلق به شخص دیگری باشد، معمولاً باید از طریق Fork و Pull Request تغییرات خود را پیشنهاد بدهی.

## **4. ورود به Repository و انتخاب فایل**

ابتدا وارد حساب GitHub خود شو.

سپس:

1. وارد Repository موردنظر شو.
    
2. در قسمت فایل‌های Repository، فایل موردنظر را پیدا کن.
    
3. روی نام فایل کلیک کن.
    
4. محتوای فایل را مشاهده کن.

برای مثال، فرض کنیم Repository ما چنین ساختاری دارد:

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

اگر بخواهیم فایل `Introduction.md` را ویرایش کنیم، ابتدا وارد پوشه `HTML` می‌شویم و سپس روی فایل موردنظر کلیک می‌کنیم.

## **5. باز کردن ویرایشگر GitHub**

پس از باز کردن فایل، در قسمت بالای محتوای فایل، دکمه‌ای با آیکون مداد (Edit) مشاهده می‌کنی.

[Contribute to the MyST documentation - MyST Markdown](https://images.openai.com/static-rsc-4/pLdRTBZO8YqOeb4wAlD5ykKvpBUZOTgRrngufHSFhaMklHE_4hM73p8_8BkdTtfnBD4fg92-FvYqs1s0uD19B5n907WtoNvK3_Cvg0SFP8br5XmCqyOHdaysdIfyZGB3aeeffwiAt57CE5U80UjVxYqW1NoZLGZDvSCpKjx4A1k?purpose=inline)

[mystmd.org](https://mystmd.org/guide/contribute-docs?utm_source=chatgpt.com)

با کلیک روی این دکمه، ویرایشگر فایل باز می‌شود.

در این محیط می‌توانی محتوای فایل را تغییر بدهی.

نکته: ویرایشگر معمولی GitHub برای تغییر مستقیم یک فایل طراحی شده است و از CodeMirror استفاده می‌کند.

GitHub Docs+1

## **6. ویرایش محتوای فایل**

پس از باز شدن ویرایشگر، محتوای فایل در یک محیط متنی قابل ویرایش نمایش داده می‌شود.

برای مثال، فرض کنیم محتوای اولیه `README.md` چنین باشد:

```
# HTML Documentation

Welcome to HTML course.

This repository contains HTML examples.
```

می‌خواهیم توضیحات بیشتری به آن اضافه کنیم:

```
# HTML Documentation

Welcome to HTML course.

This repository contains HTML examples and exercises.

## Topics

- Introduction to HTML
- HTML Elements
- HTML Attributes
- HTML Forms
```

برای انجام این تغییرات کافی است متن را مستقیماً در ویرایشگر تغییر بدهی.

در این مرحله هنوز تغییرات به‌عنوان Commit در Repository ثبت نشده‌اند.

## **7. استفاده از Preview**

اگر فایلی که ویرایش می‌کنی Markdown باشد، می‌توانی قبل از ثبت تغییرات، نتیجه نهایی آن را مشاهده کنی.

برای این کار:

1. فایل Markdown را در حالت Edit باز کن.
    
2. محتوای موردنظر را تغییر بده.
    
3. روی گزینه `Preview` کلیک کن.

[Creating new files - GitHub Enterprise Server 3.11 Docs](https://images.openai.com/static-rsc-4/-6YMOne79deKync3V51tmObEhJKY7BkCW8R_O4BBFuzYeJCvwZClOBtN14CLyE5NA4EpmfUNRhAwGSJuO7qR1dJZeMQxZx7Ry8CrD2Xbw6AsxGEBgaUz2if_tKQfefXYbjIQypXr3LTvJegs6cTe-bJH8qPtTQ2DX-ceMkxbTmM?purpose=inline)

[docs.github.com](https://docs.github.com/en/enterprise-server%403.11/repositories/working-with-files/managing-files/creating-new-files?utm_source=chatgpt.com)

برای مثال، اگر این Markdown را بنویسی:

```
# Python Course

## Introduction

Learn Python step by step.

- Variables
- Data Types
- Functions
```

در Preview نتیجه به شکل یک سند قالب‌بندی‌شده نمایش داده می‌شود.

این قابلیت برای ویرایش فایل‌های زیر بسیار مفید است:

- `README.md`
    
- `CONTRIBUTING.md`
    
- `CHANGELOG.md`
    
- مستندات Markdown
    
- فایل‌های آموزشی

## **8. ثبت تغییرات با Commit Changes**

پس از ویرایش فایل، باید تغییرات را در GitHub ثبت کنی.

برای این کار روی دکمه `Commit changes...` کلیک کن.

[O que é o GitHub? O guia definitivo | DataCamp](https://images.openai.com/static-rsc-4/Pb2AWRMfKY4pMVRU4OX1Adt9RIXWzQfKNHR5-3dMnN45k3g2HbAdz5Mmq1mtcdZ8nRwfvauzwkF1tQTb-ceg1wH_JaC1-PeghFLx8Ch_aAWf6GztbmfZILI5HBKebyxrrhWBiN5dqVuWgqAHDXcwE7HRpuN89iRdlvxQtv1lcgU?purpose=inline)

[datacamp.com](https://www.datacamp.com/pt/blog/what-is-github?utm_source=chatgpt.com)

پس از کلیک، پنجره‌ای باز می‌شود که اطلاعات مربوط به Commit را دریافت می‌کند.

معمولاً این اطلاعات شامل موارد زیر هستند:

|گزینه|توضیح|
|---|---|
|Commit message|عنوان و توضیح کوتاه تغییرات|
|Extended description|توضیحات تکمیلی درباره تغییرات|
|Commit option|انتخاب Branch مقصد|
|Author email|ایمیلی که به‌عنوان نویسنده Commit ثبت می‌شود|

در ادامه هرکدام را بررسی می‌کنیم.

## **9. نوشتن Commit Message**

Commit Message توضیح کوتاهی درباره تغییری است که ثبت می‌کنی.

فرض کن در فایل `README.md` بخش جدیدی درباره موضوعات دوره اضافه کرده‌ای.

می‌توانی از این پیام استفاده کنی:

```
Update HTML course topics
```

نمونه‌های دیگر:

```
Fix typo in README
```

```
Add HTML forms documentation
```

```
Update Python examples
```

```
Improve project documentation
```

### **ویژگی‌های یک Commit Message مناسب**

یک پیام مناسب باید:

- کوتاه و واضح باشد.
    
- هدف تغییر را مشخص کند.
    
- بیانگر کاری باشد که انجام داده‌ای.
    
- از پیام‌های مبهم خودداری کند.

نمونه پیام‌های نامناسب:

```
Update
```

```
Changes
```

```
Fix
```

نمونه پیام‌های مناسب:

```
Add HTML table examples
```

```
Fix navigation links in README
```

```
Update CSS selectors documentation
```

## **10. Extended Description**

در قسمت توضیحات تکمیلی می‌توانی جزئیات بیشتری درباره Commit بنویسی.

برای مثال:

**Commit Message:**

```
Update HTML documentation
```

**Extended Description:**

```
- Add HTML forms section
- Update introduction examples
- Fix incorrect documentation links
```

این بخش برای تغییراتی که توضیح آن‌ها با یک عنوان کوتاه کافی نیست، مفید است.

## **11. انتخاب Branch برای ثبت Commit**

یکی از مهم‌ترین قسمت‌های ثبت تغییرات در GitHub، انتخاب Branch مقصد است.

معمولاً دو گزینه در اختیار داری:

1. Commit directly to the current branch
    
2. Create a new branch for this commit and start a pull request

[100% Guide to Get Github Achievements in 2025](https://images.openai.com/static-rsc-4/VFP3fLvmQL3YT9zGZtjP5ZdS59i1lMh5BgLmX-yPwf1iMs9yHZU7qgQWl_YMt6158jOJ25WcFlyUU2rZR_mIpVCgFXAGj4LCZCSuGO83yvcKLTR8GYNP3s2yDIXxp9MGGKZ09s7qQ-74cd7dNjvEXvnbqAPWA3v4CcBtmjjHKAo?purpose=inline)

[githubachievements.com](https://githubachievements.com/?utm_source=chatgpt.com)

### **گزینه اول: Commit directly to the current branch**

با انتخاب این گزینه، تغییرات مستقیماً در Branch فعلی ثبت می‌شوند.

برای مثال، اگر Branch فعلی `main` باشد، Commit مستقیماً در `main` قرار می‌گیرد.

این روش برای تغییرات کوچک و کم‌ریسک در پروژه‌های شخصی مناسب است.

### **گزینه دوم: Create a new branch**

با انتخاب این گزینه، GitHub یک Branch جدید برای تغییرات ایجاد می‌کند.

سپس می‌توانی تغییرات را از طریق Pull Request پیشنهاد بدهی.

برای مثال:

```
main
 │
 ├── feature/update-readme
 │
 └── feature/add-html-examples
```

در این حالت تغییرات مستقیماً وارد `main` نمی‌شوند.

ابتدا باید آن‌ها را بررسی کنی و در صورت تأیید، از طریق Pull Request وارد Branch اصلی کنی.

**نکته:** اگر Branch اصلی Repository محافظت‌شده باشد، ممکن است امکان ثبت مستقیم Commit در آن وجود نداشته باشد. در چنین شرایطی باید از Branch دیگری استفاده کنی و Pull Request ایجاد کنی.

GitHub Docs+1

## **12. تفاوت Commit مستقیم و Pull Request**

این دو روش از نظر فرآیند کاری تفاوت مهمی دارند.

|ویژگی|Direct Commit|Pull Request|
|---|---|---|
|ثبت Commit|مستقیم|در Branch جدید|
|نیاز به Branch جدید|خیر|بله|
|نیاز به بررسی|اختیاری|معمولاً بخشی از فرآیند|
|ورود تغییرات به `main`|مستقیم، در صورت مجاز بودن|پس از Merge|
|مناسب برای|تغییرات کوچک|تغییرات مهم و گروهی|

### **مثال Direct Commit**

فرض کن می‌خواهی یک اشتباه تایپی در `README.md` را اصلاح کنی.

```
main
 │
 └── Commit: Fix README typo
```

تغییر مستقیماً وارد `main` می‌شود.

### **مثال Pull Request**

فرض کن می‌خواهی ساختار مستندات پروژه را تغییر بدهی.

```
main
 │
 └── Create Branch
       │
       └── Edit Documentation
              │
              └── Commit
                     │
                     └── Pull Request
                            │
                            └── Review
                                   │
                                   └── Merge
```

این روش برای پروژه‌های تیمی و تغییرات بزرگ‌تر مناسب‌تر است.

## **13. ویرایش Repository متعلق به شخص دیگر**

یکی از کاربردهای مهم GitHub Edit Code، مشارکت در پروژه‌های Open Source است.

فرض کن Repository متعلق به شخص دیگری است و می‌خواهی اشتباه کوچکی را در مستندات آن اصلاح کنی.

اگر دسترسی مستقیم برای ویرایش نداشته باشی، نمی‌توانی تغییرات را مستقیماً در Branch اصلی ثبت کنی.

در این شرایط GitHub معمولاً فرآیند Fork و Pull Request را در اختیار تو قرار می‌دهد.

### **مراحل کار**

1. وارد Repository شخص موردنظر شو.
    
2. فایل موردنظر را باز کن.
    
3. روی گزینه Edit کلیک کن.
    
4. در صورت درخواست GitHub، گزینه `Fork this repository` را انتخاب کن.
    
5. تغییرات موردنظر را اعمال کن.
    
6. روی `Commit changes...` کلیک کن.
    
7. یک Commit Message مناسب بنویس.
    
8. گزینه `Propose changes` را انتخاب کن.
    
9. عنوان و توضیحات Pull Request را وارد کن.
    
10. روی `Create pull request` کلیک کن.

[Git remote : How to Collaborate](https://images.openai.com/static-rsc-4/gnPxd0qTD8eq1bD2xuv4d5Eg-vegglk1HfjJY5XEl8hxidG_6YdB7_-yACAGYEB3bryZP1nmC6JZOatXGU0g3Y4sJhJTW71KgXOUsetMARYsa2d_rBeJdgp8BSoqCsUr8UV-xMBWtMDdTxap2k5rhn2HdvShFZyXvWMc93WGyEA?purpose=inline)

[thedatafrog.com](https://thedatafrog.com/en/articles/git-remote-collaborate/?utm_source=chatgpt.com)

در این فرآیند، تغییرات ابتدا در Fork تو ثبت می‌شوند و سپس از طریق Pull Request به صاحب Repository پیشنهاد داده می‌شوند.

GitHub Docs+1

## **14. مفهوم Fork در فرآیند ویرایش**

Fork یعنی ایجاد یک نسخه مستقل از Repository شخص دیگری در حساب GitHub خودت.

برای مثال:

```
Original Repository
github.com/user-a/project
          │
          │ Fork
          ▼
Your Repository
github.com/user-b/project
```

پس از Fork می‌توانی تغییرات دلخواهت را در Repository خودت انجام بدهی.

بعد از آن با Pull Request درخواست می‌کنی تغییراتت به Repository اصلی منتقل شوند.

### **تفاوت Fork و Clone**

|ویژگی|Fork|Clone|
|---|---|---|
|محل ایجاد نسخه|حساب GitHub|کامپیوتر|
|نیاز به Git محلی|خیر|بله|
|ایجاد Repository مستقل در حساب|بله|خیر|
|کاربرد اصلی|مشارکت در پروژه دیگران|توسعه محلی|
|ارتباط با Repository اصلی|از طریق Fork Network|از طریق Remote|

نکته: Fork و Clone جایگزین یکدیگر نیستند؛ حتی می‌توانی ابتدا یک Repository را Fork کنی و سپس نسخه Fork شده را روی کامپیوتر خودت Clone کنی.

## **15. همگام‌سازی تغییرات GitHub با کامپیوتر**

فرض کن یک Repository را قبلاً روی کامپیوتر خودت Clone کرده‌ای.

سپس از طریق سایت GitHub یک فایل را ویرایش کرده و Commit جدیدی ثبت می‌کنی.

در این وضعیت:

- Repository روی GitHub به‌روز شده است.
    
- Repository محلی تو هنوز نسخه قبلی را دارد.

برای دریافت تغییرات جدید باید از دستور `git pull` استفاده کنی.

```
git pull origin main
```

در این دستور:

- `git pull` تغییرات Remote را دریافت و با Branch فعلی ادغام می‌کند.
    
- `origin` نام Remote است.
    
- `main` نام Branch مقصد است.

### **مشاهده تغییرات قبل از Pull**

اگر بخواهی ابتدا تغییرات Remote را دریافت کنی اما هنوز آن‌ها را با Branch فعلی ادغام نکنی، می‌توانی از `git fetch` استفاده کنی:

```
git fetch origin
```

سپس وضعیت Repository را بررسی کن:

```
git status
```

و برای مشاهده تفاوت Branch محلی و Remote:

```
git log --oneline HEAD..origin/main
```

این دستور Commitهایی را نشان می‌دهد که در `origin/main` وجود دارند اما هنوز در `HEAD` فعلی تو نیستند.

### **تفاوت Fetch و Pull**

|دستور|عملکرد|
|---|---|
|`git fetch`|دریافت اطلاعات و Commitهای جدید Remote بدون ادغام در Branch فعلی|
|`git pull`|دریافت تغییرات و ادغام آن‌ها در Branch فعلی|

## **16. مدیریت Conflict هنگام دریافت تغییرات**

یکی از مشکلاتی که ممکن است پس از ویرایش مستقیم فایل در GitHub رخ دهد، ایجاد Merge Conflict است.

فرض کن فایل `README.md` را هم در کامپیوتر و هم در GitHub تغییر داده‌ای.

**وضعیت اولیه**

نسخه GitHub

```
Welcome to HTML Course
```

نسخه Local

```
Welcome to HTML Tutorial
```

تغییر هم‌زمان در یک بخش

اگر هر دو تغییر روی بخش یکسانی از فایل انجام شده باشند، هنگام ادغام ممکن است Conflict ایجاد شود.

برای مثال، پس از اجرای:

```
git pull origin main
```

ممکن است Git اعلام کند که Merge Conflict وجود دارد.

### **روش رفع Conflict**

ابتدا وضعیت را بررسی کن:

```
git status
```

سپس فایل دارای Conflict را باز کن.

ممکن است محتوای آن به شکل زیر باشد:

```
<<<<<<< HEAD
Welcome to HTML Tutorial
=======
Welcome to HTML Course
>>>>>>> origin/main
```

معنای علامت‌ها:

|علامت|مفهوم|
|---|---|
|`<<<<<<< HEAD`|شروع تغییرات Branch فعلی|
|`=======`|جداکننده دو نسخه|
|`>>>>>>> origin/main`|پایان تغییرات نسخه Remote|

باید نسخه نهایی موردنظر را انتخاب کنی و علامت‌های Conflict را حذف کنی.

مثلاً:

```
Welcome to HTML Course and Tutorial
```

سپس فایل را ذخیره و مراحل زیر را اجرا کن:

```
git add README.md
git commit -m "Resolve README merge conflict"
```

## **17. تفاوت GitHub File Editor و github.dev**

GitHub فقط یک محیط برای ویرایش فایل‌ها ندارد.

دو ابزار مهم آن عبارت‌اند از:

1. GitHub File Editor
    
2. github.dev

### **GitHub File Editor**

این همان ویرایشگر ساده‌ای است که با کلیک روی آیکون مداد باز می‌شود.

ویژگی‌ها:

- مناسب ویرایش یک فایل
    
- محیط ساده و سریع
    
- امکان Preview برای فایل‌های Markdown
    
- امکان ثبت Commit
    
- امکان ایجاد Branch و Pull Request

### **github.dev**

`github.dev` یک ویرایشگر تحت وب با تجربه‌ای شبیه Visual Studio Code است.

برای باز کردن آن می‌توانی:

- هنگام مشاهده Repository در GitHub کلید `.` را فشار بدهی.
    
- آدرس `github.com` را به `github.dev` تغییر بدهی.
    
- از منوی کنار دکمه Edit گزینه `github.dev` را انتخاب کنی.

[The github.dev web-based editor - GitHub Docs](https://images.openai.com/static-rsc-4/ACyhc7NlJz1xSkfdPZFDzPeqwfTp-Xhd6B80mLazGrGJSJRVW0x5wwzY4bkEEFgzgU0e7QoxPq-juAdE4Z8ey87wlnIAC-fHsaDMf-9M8iYmsX4-L5DXFxu-7vavMc6WgLGQ2V9Msv69xWPET5CsdkvFRFAJGqWZ0COC4YnkCv0?purpose=inline)

[docs.github.com](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor?utm_source=chatgpt.com)

ویژگی‌های آن:

- محیطی مشابه VS Code
    
- File Explorer
    
- Syntax Highlighting
    
- جست‌وجو در فایل‌ها
    
- ویرایش چند فایل
    
- مدیریت تغییرات و Commit
    
- پشتیبانی از برخی امکانات و تنظیمات VS Code

این ویرایشگر در مرورگر اجرا می‌شود و Repository را مانند `git clone` روی کامپیوتر دانلود نمی‌کند. تغییرات ثبت‌نشده آن در فضای ذخیره‌سازی محلی مرورگر نگهداری می‌شوند؛ بنابراین بهتر است تغییرات را به‌طور منظم Commit کنی.

GitHub Docs+1

## **18. مقایسه ابزارهای ویرایش پروژه**

|ابزار|محل اجرا|مناسب برای|
|---|---|---|
|GitHub File Editor|مرورگر|ویرایش سریع یک فایل|
|github.dev|مرورگر|ویرایش چند فایل و تغییرات متوسط|
|GitHub Codespaces|محیط ابری|توسعه و اجرای پروژه|
|VS Code|کامپیوتر|توسعه حرفه‌ای و محلی|
|GitHub Desktop|کامپیوتر|مدیریت گرافیکی Git|

نکته مهم: `github.dev` برای ویرایش و Commit مناسب است، اما برای اجرای کامل برنامه، نصب وابستگی‌ها یا اجرای تست‌ها باید از محیط مناسب‌تری مانند Codespaces یا محیط محلی استفاده کنی.

GitHub Docs+1

## **19. محدودیت‌های ویرایش مستقیم در GitHub**

با وجود کاربردی بودن ویرایش مستقیم، این روش برای تمام پروژه‌ها مناسب نیست.

|محدودیت|توضیح|
|---|---|
|اجرای برنامه|امکان اجرای کامل برنامه در ویرایشگر ساده وجود ندارد.|
|تست کد|نمی‌توانی به‌سادگی تست‌های پروژه را اجرا کنی.|
|تغییرات گسترده|ویرایش چندین فایل ممکن است زمان‌بر باشد.|
|وابستگی‌ها|نصب و مدیریت Packageها در ویرایشگر ساده امکان‌پذیر نیست.|
|Conflict|تغییرات هم‌زمان ممکن است باعث Merge Conflict شوند.|
|فایل‌های باینری|ویرایشگر متنی برای تغییر محتوای فایل‌های باینری مناسب نیست.|

**پیشنهاد:** برای اصلاحات کوچک از GitHub File Editor استفاده کن؛ اما برای توسعه واقعی پروژه، بهتر است از VS Code یا محیطی مانند GitHub Codespaces استفاده کنی.

## **20. اشتباهات رایج هنگام ویرایش کد در GitHub**

### **اشتباه 1: فراموش کردن Commit**

ویرایش فایل به‌تنهایی به معنای ذخیره تغییرات در Repository نیست.

باید پس از ویرایش، گزینه `Commit changes` را انتخاب کنی.

### **اشتباه 2: انتخاب اشتباه Branch**

اگر تغییرات را مستقیماً در `main` ثبت کنی، ممکن است کد اصلی پروژه تحت تأثیر قرار بگیرد.

برای تغییرات مهم بهتر است Branch جداگانه بسازی.

### **اشتباه 3: Commit Message نامناسب**

پیام‌هایی مانند `Update` یا `Changes` اطلاعات کافی درباره تغییرات نمی‌دهند.

### **اشتباه 4: تصور اینکه نسخه محلی خودکار به‌روز می‌شود**

ویرایش در GitHub باعث تغییر خودکار فایل‌های کامپیوتر تو نمی‌شود.

برای دریافت تغییرات:

```
git pull origin main
```

### **اشتباه 5: نادیده گرفتن Preview**

اگر فایل Markdown یا مستندات را ویرایش می‌کنی، قبل از Commit نتیجه را بررسی کن.

### **اشتباه 6: ویرایش مستقیم Branch محافظت‌شده**

ممکن است Branch اصلی دارای Branch Protection باشد. در این صورت باید تغییرات را در Branch جدید ثبت و از طریق Pull Request ارسال کنی.

## **21. Best Practices**

برای استفاده حرفه‌ای از GitHub Edit Code موارد زیر را رعایت کن:

1. برای تغییرات کوچک از File Editor استفاده کن.
    
2. برای تغییرات بزرگ Branch جداگانه بساز.
    
3. از Commit Messageهای واضح استفاده کن.
    
4. قبل از ثبت تغییرات، Preview را بررسی کن.
    
5. برای تغییرات مهم از Pull Request استفاده کن.
    
6. بعد از ویرایش آنلاین، Repository محلی را به‌روز کن.
    
7. قبل از ویرایش پروژه‌های دیگران، ساختار و قوانین مشارکت آن‌ها را بررسی کن.
    
8. تغییرات را به بخش‌های کوچک و قابل بررسی تقسیم کن.
    
9. برای کدهای اجرایی، قبل از Merge تست‌های لازم را انجام بده.
    
10. هیچ‌گاه اطلاعات محرمانه مانند API Key یا Password را در فایل‌های عمومی قرار نده.

## **22. جدول دستورات و مفاهیم مرتبط**

|دستور یا مفهوم|کاربرد|
|---|---|
|Edit File|باز کردن ویرایشگر فایل در GitHub|
|Preview|مشاهده نتیجه تغییرات|
|Commit Changes|ثبت تغییرات در Git|
|Commit Message|توضیح تغییرات ثبت‌شده|
|Create New Branch|ایجاد Branch جدید|
|Pull Request|پیشنهاد تغییرات به Repository مقصد|
|Fork|ایجاد نسخه‌ای مستقل از Repository دیگران|
|`git fetch`|دریافت اطلاعات جدید Remote|
|`git pull`|دریافت و ادغام تغییرات Remote|
|`git status`|بررسی وضعیت Repository|
|`git diff`|مشاهده تفاوت تغییرات|
|`git log`|مشاهده تاریخچه Commitها|

## **23. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Remote Editing|ویرایش فایل در Repository راه دور|
|Web Editor|ویرایشگر تحت وب|
|File Editor|ویرایشگر فایل GitHub|
|Commit|ثبت یک مجموعه تغییرات|
|Commit Message|توضیح مربوط به Commit|
|Branch|شاخه مستقل توسعه|
|Main|Branch اصلی و پیش‌فرض متداول|
|Pull Request|درخواست ادغام تغییرات|
|Fork|ایجاد نسخه مستقل از Repository دیگران|
|Preview|پیش‌نمایش محتوا|
|Merge|ادغام تغییرات|
|Merge Conflict|تعارض بین تغییرات|
|Upstream|Repository یا Branch مرجع|
|Codespaces|محیط توسعه ابری GitHub|
|github.dev|ویرایشگر کد تحت وب GitHub|

## **24. تمرین‌های عملی**

### **تمرین 1: ویرایش README**

یک Repository در GitHub انتخاب کن و فایل `README.md` آن را ویرایش کن.

موارد زیر را انجام بده:

1. یک عنوان جدید اضافه کن.
    
2. توضیحات Repository را تغییر بده.
    
3. یک بخش جدید با عنوان `Features` اضافه کن.
    
4. قبل از ثبت، Preview را بررسی کن.
    
5. تغییرات را با یک Commit Message مناسب ثبت کن.

### **تمرین 2: ساخت Branch هنگام ویرایش**

یک فایل در Repository خودت انتخاب کن.

1. فایل را باز کن.
    
2. یک تغییر کوچک ایجاد کن.
    
3. به‌جای ثبت مستقیم در `main`، یک Branch جدید بساز.
    
4. نام Branch را به شکل زیر انتخاب کن:
    

```
feature/update-documentation
```

5. تغییرات را Commit کن.
    
6. یک Pull Request ایجاد کن.

### **تمرین 3: ویرایش Repository دیگران**

یک Repository عمومی در GitHub پیدا کن.

1. یک فایل Markdown را انتخاب کن.
    
2. یک اصلاح کوچک و مفید انجام بده.
    
3. Repository را Fork کن.
    
4. تغییرات را پیشنهاد بده.
    
5. Pull Request ایجاد کن.

### **تمرین 4: همگام‌سازی Repository محلی**

یک Repository را روی کامپیوتر Clone کن.

سپس:

1. یک فایل را از طریق GitHub ویرایش کن.
    
2. تغییرات را Commit کن.
    
3. وارد Terminal کامپیوتر شو.
    
4. دستور `git fetch origin` را اجرا کن.
    
5. وضعیت Repository را بررسی کن.
    
6. با `git pull origin main` تغییرات را دریافت کن.

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

نمونه محتوای جدید:

```
# HTML Documentation

A complete HTML learning repository.

## Features

- HTML Tutorials
- Practical Examples
- Exercises
- Documentation

## Language

Persian
```

نمونه Commit Message:

```
Update README documentation
```

### **پاسخ تمرین 2**

نام Branch:

```
feature/update-documentation
```

نمونه Commit Message:

```
Add new documentation section
```

در پایان باید یک Pull Request ایجاد شود.

### **پاسخ تمرین 3**

فرآیند کلی:

```
Original Repository
        |
        v
       Fork
        |
        v
Your Repository
        |
        v
    Edit File
        |
        v
      Commit
        |
        v
  Pull Request
        |
        v
  Review and Merge
```

### **پاسخ تمرین 4**

دستورات:

```
git fetch origin

git status

git pull origin main
```

پس از اجرای `git pull`، نسخه محلی باید تغییرات جدیدی را که در Branch مقصد ثبت شده‌اند دریافت کند؛ البته به شرطی که تعارض حل‌نشده‌ای وجود نداشته باشد.

## **26. Mini Project - مدیریت مستندات Repository از طریق GitHub**

پروژه عملی

در این پروژه قرار است یک Repository آموزشی را با استفاده از GitHub File Editor به‌روزرسانی کنی.

**نام پروژه:**

```
HTML-Doc
```

**ساختار Repository:**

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

### **مراحل انجام پروژه**

**مرحله 1: ویرایش README**

اطلاعات زیر را به فایل اضافه کن:

- معرفی پروژه
    
- هدف Repository
    
- زبان مستندات
    
- بخش‌های آموزشی
    
- نحوه مشارکت

**مرحله 2: ایجاد یک Branch جدید**

نام Branch:

```
feature/improve-readme
```

**مرحله 3: ویرایش فایل**

فایل `README.md` را به‌روزرسانی کن.

**مرحله 4: ثبت Commit**

پیام پیشنهادی:

```
Improve project README
```

**مرحله 5: ایجاد Pull Request**

تغییرات را برای بررسی آماده کن.

**مرحله 6: دریافت تغییرات در کامپیوتر**

در نهایت Repository محلی را به‌روزرسانی کن.

```
git pull origin main
```

### **نتیجه مورد انتظار**

در پایان باید بتوانی بدون استفاده از Git محلی، یک فایل را در GitHub ویرایش کنی، تغییرات را در Branch جدید ثبت کنی و از طریق Pull Request آن‌ها را پیشنهاد بدهی.

## **27. سوالات مرور و مصاحبه**

**سوال 1:** قابلیت GitHub Edit Code چه کاربردی دارد؟

**سوال 2:** آیا برای ویرایش فایل در GitHub حتماً باید Repository را Clone کنیم؟

**سوال 3:** Commit Message چیست و چرا اهمیت دارد؟

**سوال 4:** تفاوت Commit مستقیم در `main` و ایجاد Branch جدید چیست؟

**سوال 5:** Pull Request چه کاربردی دارد؟

**سوال 6:** چرا هنگام ویرایش Repository شخص دیگر معمولاً از Fork استفاده می‌کنیم؟

**سوال 7:** تفاوت GitHub File Editor و github.dev چیست؟

**سوال 8:** پس از ویرایش فایل در GitHub، چگونه تغییرات را در Repository محلی دریافت می‌کنیم؟

**سوال 9:** آیا تغییرات ذخیره‌نشده در github.dev به‌صورت خودکار در Repository ثبت می‌شوند؟

**سوال 10:** چرا برای تغییرات بزرگ بهتر است از محیط توسعه محلی یا Codespaces استفاده کنیم؟

## **28. جمع‌بندی**

در این فصل با قابلیت ویرایش مستقیم فایل‌ها در GitHub آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر بسپاری:

- می‌توان فایل‌ها را بدون Clone کردن Repository در GitHub ویرایش کرد.
    
- دکمه Edit با آیکون مداد، ویرایشگر فایل را باز می‌کند.
    
- برای ثبت تغییرات باید Commit ایجاد کنی.
    
- Commit Message باید واضح و توصیفی باشد.
    
- می‌توان تغییرات را مستقیماً در Branch فعلی یا در Branch جدید ثبت کرد.
    
- برای مشارکت در پروژه‌های دیگران از Fork و Pull Request استفاده می‌شود.
    
- برای دریافت تغییرات ثبت‌شده در GitHub روی کامپیوتر از `git pull` استفاده می‌کنیم.
    
- github.dev محیطی پیشرفته‌تر از ویرایشگر ساده GitHub است.

**مهم‌ترین تفاوتی که باید درک کنی:**

ویرایش فایل در GitHub یک روش جایگزین برای ویرایش محلی است، اما Git همچنان مسئول مدیریت نسخه‌ها و ثبت تاریخچه تغییرات است.

---