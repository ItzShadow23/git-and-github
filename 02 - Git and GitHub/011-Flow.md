# **فصل 11 - گردش کار GitHub در Git (GitHub Flow)**

## **1. مقدمه**

تا اینجا با مفاهیم مختلف Git و GitHub آشنا شدی؛ از ساخت Repository و Commit گرفته تا Branch، Merge، Pull، Push و Pull Request.

اما یک سؤال مهم باقی می‌ماند:

**چگونه باید تمام این قابلیت‌ها را در یک فرایند منظم برای توسعه یک پروژه واقعی استفاده کنیم؟**

پاسخ این سؤال GitHub Flow است.

GitHub Flow یک Workflow ساده و کاربردی برای توسعه نرم‌افزار به‌صورت تیمی است. در این روش، توسعه‌دهندگان برای ایجاد قابلیت‌های جدید یا رفع مشکلات، از Branchهای مستقل استفاده می‌کنند و پس از انجام تغییرات، آن‌ها را از طریق Pull Request بررسی و وارد Branch اصلی می‌کنند.

هدف اصلی GitHub Flow این است که:

- Branch اصلی همیشه در وضعیت قابل‌استفاده باقی بماند.
    
- توسعه قابلیت‌های جدید بدون ایجاد اختلال در کد اصلی انجام شود.
    
- تغییرات قبل از ادغام بررسی شوند.
    
- اعضای تیم بتوانند درباره تغییرات گفت‌وگو کنند.
    
- مشکلات قبل از انتشار نهایی شناسایی شوند.
    
- تاریخچه توسعه پروژه شفاف و قابل‌پیگیری باشد.

## **2. GitHub Flow چیست؟**

GitHub Flow یک مدل گردش کار برای همکاری روی پروژه‌های نرم‌افزاری با استفاده از Git و GitHub است.

در این روش، توسعه‌دهنده مستقیماً روی Branch اصلی پروژه کار نمی‌کند؛ بلکه برای هر قابلیت جدید یا اصلاحیه، یک Branch مستقل ایجاد می‌کند.

ساختار کلی:

## **GitHub Flow**

1. **Create a Branch**
    
    ایجاد Branch جدید برای قابلیت یا اصلاحیه.
    
2. **Make Commits**
    
    ایجاد تغییرات و ثبت آن‌ها با Commit.
    
3. **Open a Pull Request**
    
    درخواست بررسی و ادغام تغییرات.
    
4. **Review**
    
    بررسی کد، دریافت بازخورد و اصلاح مشکلات.
    
5. **Deploy**
    
    آزمایش تغییرات در محیط تست یا انتشار.
    
6. **Merge**
    
    ادغام تغییرات تأییدشده در Branch اصلی.

این مراحل باعث می‌شوند تغییرات قبل از ورود به Branch اصلی بررسی شوند و توسعه پروژه ساختار مشخصی داشته باشد.

## **3. نقش Branch اصلی در GitHub Flow**

در GitHub Flow معمولاً Branch اصلی با نام `main` مشخص می‌شود.

یکی از اصول مهم این Workflow آن است که Branch اصلی باید همیشه در وضعیت قابل‌استفاده و قابل‌انتشار باقی بماند.

برای مثال:

```
HTML-Doc
│
└── main
```

فرض کن می‌خواهی قابلیت جدیدی به پروژه اضافه کنی.

به‌جای اینکه مستقیماً روی `main` کار کنی، یک Branch جدید می‌سازی:

```
HTML-Doc
│
├── main
│
└── feature/html-examples
```

اکنون می‌توانی روی `feature/html-examples` کار کنی، بدون اینکه تغییرات ناتمام وارد `main` شوند.

پس از تکمیل و بررسی تغییرات، Branch جدید با `main` ادغام می‌شود.

**نکته مهم:** قابل‌انتشار بودن `main` به معنی تضمین خودکار کیفیت کد نیست. برای تحقق این اصل، باید از تست، Code Review و در پروژه‌های حرفه‌ای از CI/CD استفاده شود.

## **4. مرحله اول: Create a Branch**

Step 1

اولین مرحله در GitHub Flow ساخت یک Branch جدید است.

هر قابلیت جدید، اصلاحیه یا تغییر مستقل بهتر است Branch مخصوص خودش را داشته باشد.

برای مثال، در پروژه `HTML-Doc` می‌خواهی بخش HTML Forms را اضافه کنی.

ابتدا Branch اصلی را به‌روز کن:

```
git switch main
git pull origin main
```

سپس Branch جدید بساز:

```
git switch -c feature/html-forms
```

اکنون ساختار Repository به این شکل است:

```
main
  |
  └── feature/html-forms
```

### **نام‌گذاری Branchها**

نام Branch باید نشان دهد که قرار است چه کاری انجام شود.

نمونه‌های مناسب:

```
feature/html-forms
feature/css-examples
feature/javascript-basics
bugfix/navbar-overflow
fix/incorrect-links
docs/update-readme
```

### **الگوهای رایج نام‌گذاری**

|Prefix|کاربرد|مثال|
|---|---|---|
|`feature/`|قابلیت جدید|`feature/html-forms`|
|`bugfix/`|رفع یک Bug|`bugfix/navbar-error`|
|`fix/`|اصلاح مشکل|`fix/broken-links`|
|`docs/`|تغییر مستندات|`docs/update-readme`|
|`refactor/`|بازآرایی کد|`refactor/navigation`|
|`test/`|اضافه کردن تست|`test/html-validation`|
|`chore/`|کارهای نگهداری|`chore/update-dependencies`|

این Prefixها یک قرارداد نام‌گذاری رایج هستند و Git آن‌ها را به‌صورت اجباری تعریف نکرده است.

### **Best Practice**

- از نام‌های توصیفی استفاده کن.
    
- نام Branch را کوتاه و خوانا نگه دار.
    
- برای هر وظیفه مستقل، Branch جداگانه بساز.
    
- از نام‌هایی مانند `test`، `new` یا `branch2` در پروژه‌های تیمی خودداری کن.
    
- Branch جدید را معمولاً از آخرین وضعیت `main` ایجاد کن.

## **5. مرحله دوم: Make Changes and Add Commits**

Step 2

بعد از ساخت Branch، می‌توانی تغییرات موردنظر را انجام دهی.

فرض کنیم Branch زیر فعال است:

```
feature/html-forms
```

می‌خواهیم یک فایل برای آموزش فرم‌های HTML ایجاد کنیم:

```
html-forms.md
```

محتوای نمونه:

````
# HTML Forms

## Introduction

HTML Forms are used to collect user input.

## Basic Form

```html
<form action="/submit" method="post">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <button type="submit">Submit</button>
</form>
````

````

پس از ایجاد فایل، وضعیت Repository را بررسی کن:

```bash
git status
````

سپس فایل را وارد Staging Area کن:

```
git add html-forms.md
```

و Commit بساز:

```
git commit -m "Add HTML forms documentation"
```

### **چرا Commitهای کوچک مهم هستند؟**

در GitHub Flow بهتر است تغییرات را در Commitهای کوچک و معنادار ثبت کنی.

برای مثال، به‌جای یک Commit بزرگ:

```
Update everything
```

از چند Commit مشخص استفاده کن:

```
Add HTML forms introduction
Add input elements examples
Add form validation examples
Update HTML forms documentation
```

مزایای Commitهای کوچک:

1. بررسی تغییرات ساده‌تر می‌شود.
    
2. پیدا کردن علت خطاها راحت‌تر است.
    
3. بازگشت به یک مرحله مشخص آسان‌تر می‌شود.
    
4. تاریخچه پروژه خواناتر خواهد بود.
    
5. اعضای تیم بهتر متوجه هدف هر تغییر می‌شوند.

هر Commit باید توضیح دهد چه تغییری انجام شده و در صورت نیاز چرا این تغییر انجام شده است.

## **6. مرحله سوم: Push کردن Branch به GitHub**

Step 3

بعد از ایجاد Commitها، باید Branch محلی را به GitHub ارسال کنی.

دستور:

```
git push -u origin feature/html-forms
```

در این دستور:

- `git push` برای ارسال Commitها استفاده می‌شود.
    
- `-u` ارتباط Upstream را تنظیم می‌کند.
    
- `origin` نام Remote است.
    
- `feature/html-forms` نام Branch محلی است.
    

پس از Push، Branch در GitHub قابل مشاهده خواهد بود.

برای Pushهای بعدی، در صورت تنظیم بودن Upstream کافی است بنویسی:

```
git push
```

### **چرا قبل از Pull Request باید Push کنیم؟**

زیرا GitHub باید به Branch و Commitهای تو دسترسی داشته باشد تا بتواند تغییرات را در رابط کاربری خود نمایش دهد و آن‌ها را با Branch مقصد مقایسه کند.

## **7. مرحله چهارم: Open a Pull Request**

Step 4

Pull Request یا PR یکی از مهم‌ترین قابلیت‌های GitHub برای همکاری تیمی است.

Pull Request در واقع درخواستی برای بررسی و ادغام تغییرات یک Branch در Branch دیگر است.

فرض کن:

```
Source Branch: feature/html-forms
Target Branch: main
```

تو می‌خواهی تغییرات `feature/html-forms` وارد `main` شوند.

برای این کار در GitHub یک Pull Request ایجاد می‌کنی.

### **مراحل ساخت Pull Request**

1. وارد Repository در GitHub شو.
    
2. Branch `feature/html-forms` را Push کرده باش.
    
3. وارد بخش Pull Requests شو.
    
4. گزینه New Pull Request را انتخاب کن.
    
5. Branch مبدأ را انتخاب کن.
    
6. Branch مقصد را روی `main` قرار بده.
    
7. عنوان و توضیحات Pull Request را بنویس.
    
8. گزینه Create Pull Request را انتخاب کن.

### **Source و Target Branch**

|مفهوم|توضیح|
|---|---|
|Source Branch|Branch دارای تغییرات جدید|
|Target Branch|Branch مقصد برای دریافت تغییرات|

در مثال ما:

```
Source: feature/html-forms
Target: main
```

### **نمونه Pull Request**

**Add HTML Forms Documentation**

Open

Example Pull Request

`feature/html-forms`

`main`

**Description**

This pull request adds HTML Forms documentation, including:

- Introduction to HTML Forms
    
- Basic Form Structure
    
- Input Elements
    
- Submit Button Examples

**Purpose**

Add a new educational section to the HTML-Doc repository.

### **چرا Pull Request مهم است؟**

Pull Request فقط ابزاری برای Merge کردن نیست.

از آن برای موارد زیر استفاده می‌شود:

- بررسی کد
    
- گفت‌وگو درباره تغییرات
    
- ثبت پیشنهادها
    
- شناسایی مشکلات
    
- بررسی تست‌ها
    
- ثبت تاریخچه تصمیم‌های تیم

در واقع Pull Request محیطی برای همکاری و بازبینی تغییرات است.

## **8. مرحله پنجم: Review**

Step 5

پس از ایجاد Pull Request، مرحله بررسی یا Code Review آغاز می‌شود.

در این مرحله اعضای تیم تغییرات را بررسی می‌کنند.

آن‌ها می‌توانند:

- کد را تأیید کنند.
    
- درباره یک بخش سؤال بپرسند.
    
- مشکلات احتمالی را مشخص کنند.
    
- پیشنهاد اصلاح ارائه دهند.
    
- درخواست تغییرات بیشتر داشته باشند.

### **انواع بازخورد در GitHub**

در GitHub می‌توان از گزینه‌های مختلف برای Review استفاده کرد:

|گزینه|مفهوم|
|---|---|
|Comment|ثبت نظر بدون اعلام تأیید یا رد|
|Approve|تأیید تغییرات|
|Request changes|درخواست اصلاح تغییرات|

### **مثال یک Review**

فرض کن یکی از اعضای تیم در Pull Request تو نظری ثبت می‌کند:

```
The HTML Forms section looks good.

Please add an example for the required attribute.
```

یعنی بخش HTML Forms مناسب است، اما باید مثالی برای ویژگی `required` اضافه شود.

در این شرایط لازم نیست Pull Request جدیدی بسازی.

کافی است روی همان Branch تغییرات را انجام دهی.

```
git switch feature/html-forms
```

فایل را اصلاح کن و سپس:

```
git add html-forms.md
git commit -m "Add required attribute example"
git push
```

Commit جدید به‌صورت خودکار به همان Pull Request اضافه می‌شود.

بنابراین نیازی به ایجاد Pull Request دوم نیست.

### **نکته مهم**

Pull Request یک درخواست زنده است؛ یعنی با ارسال Commitهای جدید به Source Branch، محتوای آن به‌روزرسانی می‌شود.

این ویژگی باعث می‌شود تمام بررسی‌ها و گفت‌وگوهای مربوط به یک تغییر در یک مکان باقی بمانند.

## **9. مرحله ششم: Deploy**

Step 6

بعد از Review و رفع مشکلات، نوبت آزمایش تغییرات است.

Deploy به معنی قرار دادن نسخه‌ای از نرم‌افزار در یک محیط اجرایی یا انتشار است.

در GitHub Flow، تغییرات می‌توانند قبل از Merge شدن در محیط تست بررسی شوند.

### **چرا Deploy قبل از Merge اهمیت دارد؟**

ممکن است کد از نظر ظاهری درست باشد، اما هنگام اجرا مشکل داشته باشد.

برای مثال:

- لینک‌ها اشتباه باشند.
    
- فایل‌های CSS بارگذاری نشوند.
    
- یک قابلیت با بخش دیگری ناسازگار باشد.
    
- تست‌ها شکست بخورند.
    
- صفحه در اندازه‌های مختلف نمایش مناسبی نداشته باشد.

بنابراین بهتر است تغییرات قبل از ورود به `main` آزمایش شوند.

### **محیط‌های مختلف Deploy**

|Environment|کاربرد|
|---|---|
|Development|محیط توسعه|
|Testing|محیط آزمایش|
|Staging|محیط شبیه‌سازی Production|
|Production|محیط واقعی و در دسترس کاربران|

### **مثال در پروژه HTML-Doc**

فرض کن پروژه HTML-Doc قرار است به یک وب‌سایت آموزشی تبدیل شود.

می‌توانی Branch جدید را در محیط Preview یا Staging منتشر کنی و موارد زیر را بررسی کنی:

1. صفحات به‌درستی نمایش داده شوند.
    
2. لینک‌های داخلی کار کنند.
    
3. فایل‌های Markdown به‌درستی پردازش شوند.
    
4. تصاویر و فایل‌های جانبی بارگذاری شوند.
    
5. ساختار Navigation صحیح باشد.

پس از تأیید، می‌توانی تغییرات را Merge کنی.

## **10. مرحله هفتم: Merge**

Step 7

پس از Review و آزمایش نهایی، می‌توانی تغییرات را با Branch اصلی ادغام کنی.

در مثال ما:

```
Source: feature/html-forms
Target: main
```

با Merge شدن Pull Request، تغییرات `feature/html-forms` وارد `main` می‌شوند.

### **روش Merge از طریق GitHub**

در صفحه Pull Request:

1. مطمئن شو Reviewهای لازم انجام شده‌اند.
    
2. تست‌ها را بررسی کن.
    
3. مطمئن شو تعارض حل‌نشده‌ای وجود ندارد.
    
4. گزینه Merge pull request را انتخاب کن.
    
5. پیام Merge را بررسی کن.
    
6. Merge را تأیید کن.

### **روش Merge از طریق Terminal**

اگر بخواهی به‌صورت محلی Merge انجام دهی:

```
git switch main
git pull origin main
git merge feature/html-forms
```

سپس در صورت نیاز:

```
git push origin main
```

**توجه:** در Workflow مبتنی بر Pull Request، معمولاً Merge از طریق GitHub انجام می‌شود تا Reviewها و بررسی‌های لازم در همان فرایند ثبت شوند.

### **انواع Merge در GitHub**

GitHub معمولاً 3 روش اصلی برای ادغام Pull Request ارائه می‌کند:

|روش|توضیح|
|---|---|
|Create a merge commit|ایجاد یک Merge Commit|
|Squash and merge|ترکیب Commitهای Branch در یک Commit|
|Rebase and merge|قرار دادن Commitها به‌صورت خطی روی Branch مقصد|

انتخاب روش به سیاست پروژه و نیاز تیم بستگی دارد.

## **11. نمودار کامل GitHub Flow**

## **چرخه توسعه با GitHub Flow**

**main**

Branch اصلی و پایدار

Create Branch

**feature/new-feature**

توسعه قابلیت جدید

Commit + Push

**Pull Request**

درخواست ادغام تغییرات

Review + Testing

**Deploy / Validate**

آزمایش تغییرات

Merge

**main updated**

تغییرات ادغام شدند

این نمودار نمای ساده‌شده چرخه GitHub Flow است؛ در پروژه واقعی ممکن است چندین دور Review، Commit و Deploy انجام شود.

## **12. چرخه کامل دستورات GitHub Flow**

اکنون تمام مراحل را از دید Terminal بررسی می‌کنیم.

فرض کن می‌خواهی قابلیت جدیدی به پروژه `HTML-Doc` اضافه کنی.

### **مرحله 1: به‌روزرسانی main**

```
git switch main
git pull origin main
```

### **مرحله 2: ساخت Branch جدید**

```
git switch -c feature/html-forms
```

### **مرحله 3: ایجاد تغییرات**

فایل‌های موردنیاز را ایجاد یا ویرایش کن.

### **مرحله 4: بررسی تغییرات**

```
git status
git diff
```

### **مرحله 5: Stage کردن تغییرات**

```
git add .
```

### **مرحله 6: Commit**

```
git commit -m "Add HTML forms documentation"
```

### **مرحله 7: ارسال Branch**

```
git push -u origin feature/html-forms
```

### **مرحله 8: ایجاد Pull Request**

در GitHub یک Pull Request از `feature/html-forms` به `main` ایجاد کن.

### **مرحله 9: بررسی و اصلاح**

در صورت دریافت بازخورد، تغییرات را روی همان Branch انجام بده:

```
git add .
git commit -m "Improve HTML forms examples"
git push
```

### **مرحله 10: Merge**

پس از تأیید، Pull Request را Merge کن.

### **مرحله 11: به‌روزرسانی Repository محلی**

```
git switch main
git pull origin main
```

### **مرحله 12: حذف Branch محلی**

اگر دیگر به Branch نیازی نداری:

```
git branch -d feature/html-forms
```

در صورت نیاز، Branch راه دور را نیز حذف کن:

```
git push origin --delete feature/html-forms
```

**نکته:** حذف Branch پس از Merge یک کار رایج برای مرتب نگه داشتن Repository است، اما اجباری نیست.

## **13. تفاوت GitHub Flow و Git Flow**

این دو اصطلاح را نباید با یکدیگر اشتباه بگیری.

هر دو Workflowهایی برای مدیریت توسعه نرم‌افزار با Git هستند، اما ساختار و میزان پیچیدگی متفاوتی دارند.

### **GitHub Flow**

GitHub Flow یک مدل ساده است که معمولاً حول `main` و Branchهای کوتاه‌عمر شکل می‌گیرد.

ساختار نمونه:

```
main
  |
  ├── feature/login
  |
  ├── feature/navbar
  |
  └── bugfix/header
```

هر Branch پس از تکمیل، Review و Merge می‌شود.

### **Git Flow**

Git Flow ساختار رسمی‌تر و پیچیده‌تری دارد و از Branchهای مشخصی برای مدیریت توسعه و انتشار استفاده می‌کند.

Branchهای رایج در Git Flow:

```
main
develop
feature/*
release/*
hotfix/*
```

### **مقایسه**

|ویژگی|GitHub Flow|Git Flow|
|---|---|---|
|پیچیدگی|ساده|بیشتر|
|Branch اصلی|`main`|`main` و `develop`|
|Branchهای Feature|دارد|دارد|
|Release Branch|الزامی نیست|دارد|
|Hotfix Branch|قابل استفاده|ساختار مشخص دارد|
|مناسب برای|توسعه پیوسته|انتشارهای نسخه‌بندی‌شده|
|نیاز به Pull Request|معمولاً بله|بسته به سیاست تیم|

### **چه زمانی GitHub Flow مناسب‌تر است؟**

- پروژه‌های کوچک و متوسط
    
- پروژه‌های وب
    
- تیم‌هایی که مرتب تغییرات منتشر می‌کنند
    
- پروژه‌های Open Source
    
- پروژه‌هایی که از CI/CD استفاده می‌کنند

### **چه زمانی Git Flow مناسب‌تر است؟**

- پروژه‌هایی با چرخه انتشار مشخص
    
- پروژه‌هایی که چند نسخه پشتیبانی‌شده دارند
    
- تیم‌هایی که به Release Branchهای مستقل نیاز دارند
    
- نرم‌افزارهایی با فرایند انتشار پیچیده

هیچ‌کدام از این مدل‌ها برای تمام پروژه‌ها بهترین انتخاب نیستند؛ انتخاب باید بر اساس نیاز پروژه انجام شود.

## **14. GitHub Flow و Pull Request**

Pull Request مرکز اصلی همکاری در GitHub Flow است.

در این روش، توسعه‌دهنده تغییرات خود را در یک Branch مستقل ایجاد می‌کند و سپس با Pull Request از اعضای تیم درخواست بررسی می‌کند.

### **اجزای مهم Pull Request**

|بخش|کاربرد|
|---|---|
|Title|عنوان تغییرات|
|Description|توضیح هدف و جزئیات|
|Commits|Commitهای موجود در PR|
|Files changed|فایل‌های تغییرکرده|
|Conversation|گفت‌وگو و بازخورد|
|Checks|نتیجه تست‌ها و بررسی‌های خودکار|
|Reviewers|اعضای مسئول بررسی|
|Merge|ادغام تغییرات|

### **یک Description حرفه‌ای**

برای Pull Request بهتر است ساختار توضیحات مشخص باشد:

```
## Summary

Add HTML Forms documentation.

## Changes

- Add basic form structure.
- Add input examples.
- Add submit button example.
- Explain form attributes.

## Testing

- Checked Markdown formatting.
- Reviewed code examples.
- Verified internal links.

## Related Issues

Closes #12
```

### **چرا Description اهمیت دارد؟**

یک Pull Request ممکن است توسط چند توسعه‌دهنده بررسی شود؛ حتی افرادی که در نوشتن کد آن مشارکت نداشته‌اند.

توضیح مناسب باعث می‌شود آن‌ها سریع‌تر متوجه شوند:

- چه چیزی تغییر کرده است؟
    
- چرا این تغییر لازم بوده است؟
    
- چه فایل‌هایی تحت تأثیر قرار گرفته‌اند؟
    
- چگونه می‌توان تغییرات را آزمایش کرد؟

## **15. ارتباط GitHub Flow با Issues**

در GitHub می‌توان از Issues برای مدیریت وظایف، مشکلات و قابلیت‌های جدید استفاده کرد.

فرض کن می‌خواهی قابلیت HTML Forms را به پروژه اضافه کنی.

ابتدا یک Issue ایجاد می‌کنی:

```
Title:
Add HTML Forms Documentation

Description:
Create documentation for HTML Forms.

Tasks:
- Explain form structure.
- Add input examples.
- Add submit button example.
- Explain form attributes.
```

سپس برای انجام آن Branch می‌سازی:

```
git switch main
git pull origin main
git switch -c feature/html-forms
```

پس از تکمیل تغییرات، Commit می‌سازی و Branch را Push می‌کنی.

در Pull Request می‌توانی Issue مربوطه را با عبارت زیر مرتبط کنی:

```
Closes #12
```

اگر شماره Issue برابر `12` باشد، GitHub پس از Merge شدن Pull Request، آن Issue را به‌صورت خودکار می‌بندد؛ مشروط بر اینکه شرایط پشتیبانی‌شده برای ارتباط و بستن Issue برقرار باشد.

### **چرخه Issue تا Merge**

```
Issue Created
      |
      v
Branch Created
      |
      v
Changes & Commits
      |
      v
Push to GitHub
      |
      v
Pull Request
      |
      v
Review & Testing
      |
      v
Merge
      |
      v
Issue Closed
```

این روش برای مدیریت پروژه‌های تیمی بسیار کاربردی است.

## **16. ارتباط GitHub Flow با Code Review**

Code Review فرایند بررسی تغییرات کد توسط یک یا چند توسعه‌دهنده دیگر است.

هدف آن صرفاً پیدا کردن اشتباهات Syntax نیست؛ بلکه بررسی کیفیت، ساختار، امنیت و قابل‌نگهداری بودن تغییرات نیز اهمیت دارد.

### **مواردی که در Code Review بررسی می‌شوند**

1. آیا تغییرات با هدف Issue مطابقت دارند؟
    
2. آیا کد خوانا و قابل‌فهم است؟
    
3. آیا نام‌گذاری متغیرها، توابع و فایل‌ها مناسب است؟
    
4. آیا تغییرات باعث ایجاد مشکل در بخش‌های دیگر می‌شوند؟
    
5. آیا تست‌های موردنیاز وجود دارند؟
    
6. آیا اطلاعات حساس یا رمز عبور در کد قرار گرفته است؟
    
7. آیا مستندات با تغییرات جدید هماهنگ شده‌اند؟
    
8. آیا Commitها و Pull Request توضیحات مناسبی دارند؟

### **نمونه بازخورد**

فرض کن در Pull Request یکی از اعضای تیم این نظر را ثبت می‌کند:

```
The documentation looks good.

However, the examples section needs
a code example for input validation.
```

تو می‌توانی تغییرات را انجام بدهی:

```
git switch feature/html-forms
```

سپس فایل را اصلاح کنی:

```
git add .
git commit -m "Add input validation example"
git push
```

تغییرات جدید در همان Pull Request نمایش داده می‌شوند.

## **17. ارتباط GitHub Flow با CI/CD**

CI/CD یکی از مفاهیم مهم در توسعه نرم‌افزار حرفه‌ای است.

این مفهوم کمک می‌کند بخشی از بررسی‌ها، تست‌ها و فرایند انتشار نرم‌افزار به‌صورت خودکار انجام شود.

### **CI چیست؟**

CI مخفف Continuous Integration است.

در این روش، تغییرات توسعه‌دهندگان به‌صورت مداوم با پروژه اصلی یکپارچه می‌شوند و تست‌های خودکار برای بررسی آن‌ها اجرا می‌شوند.

برای مثال، با ایجاد Pull Request می‌توان تست‌های زیر را اجرا کرد:

- بررسی Syntax
    
- اجرای Unit Test
    
- بررسی کیفیت کد
    
- بررسی وابستگی‌ها
    
- بررسی امنیت
    
- بررسی ساخت پروژه

### **CD چیست؟**

CD بسته به کاربرد می‌تواند به Continuous Delivery یا Continuous Deployment اشاره کند.

**Continuous Delivery:** تغییرات پس از بررسی و تست آماده انتشار هستند، اما ممکن است تأیید انسانی برای انتشار لازم باشد.

**Continuous Deployment:** تغییراتی که تمام بررسی‌های لازم را با موفقیت پشت سر بگذارند، می‌توانند به‌صورت خودکار منتشر شوند.

### **ارتباط CI/CD با GitHub Flow**

```
Create Branch
      |
      v
Make Changes
      |
      v
Push
      |
      v
Pull Request
      |
      v
Automated Tests
      |
      v
Code Review
      |
      v
Deploy / Test
      |
      v
Merge
      |
      v
Production Deployment
```

در پروژه‌های حرفه‌ای، می‌توان از GitHub Actions برای اجرای این مراحل استفاده کرد.

## **18. قوانین محافظت از Branch اصلی**

یکی از راه‌های حفظ کیفیت `main` استفاده از Branch Protection Rules یا Repository Rulesets در GitHub است.

با این تنظیمات می‌توان مشخص کرد چه شرایطی برای تغییر Branch اصلی لازم است.

برای مثال:

- جلوگیری از Push مستقیم به `main`
    
- اجباری کردن Pull Request
    
- الزام به تأیید Review
    
- الزام به موفقیت تست‌های خودکار
    
- جلوگیری از Force Push
    
- جلوگیری از حذف Branch محافظت‌شده

### **یک تنظیم پیشنهادی برای main**

|قانون|وضعیت پیشنهادی|
|---|---|
|Require Pull Request|فعال|
|Require Approving Reviews|فعال|
|Require Status Checks|در صورت وجود CI فعال|
|Block Force Push|فعال|
|Restrict Deletions|فعال|

این تنظیمات باعث می‌شوند تغییرات بدون بررسی وارد Branch اصلی نشوند.

البته تعداد Reviewهای لازم و سایر محدودیت‌ها باید با اندازه و نیاز تیم متناسب باشند.

## **19. اشتباهات رایج در GitHub Flow**

|اشتباه|مشکل|راهکار|
|---|---|---|
|کار مستقیم روی `main`|احتمال ورود تغییرات ناتمام|ساخت Branch مستقل|
|Branchهای بسیار طولانی‌عمر|دشوار شدن Merge و افزایش Conflict|تقسیم کار به تغییرات کوچک|
|Commit Message نامناسب|دشوار شدن بررسی تاریخچه|استفاده از پیام‌های توصیفی|
|Pull Request بسیار بزرگ|بررسی سخت و زمان‌بر|تقسیم تغییرات به PRهای کوچک|
|نداشتن Review|کاهش احتمال شناسایی مشکلات|درخواست Review|
|Merge بدون تست|احتمال ورود Bug|اجرای تست قبل از Merge|
|Push نکردن Commitهای جدید|نمایش ندادن اصلاحات در PR|اجرای `git push`|
|نادیده گرفتن بازخوردها|باقی ماندن مشکلات|پاسخ به Review و اصلاح کد|
|حذف نکردن Branchهای قدیمی|شلوغ شدن Repository|حذف Branch پس از Merge|
|Force Push بدون هماهنگی|احتمال از دست رفتن تغییرات دیگران|استفاده محتاطانه از `--force-with-lease`|

## **20. Best Practices در GitHub Flow**

برای استفاده حرفه‌ای از GitHub Flow این اصول را رعایت کن:

1. Branch اصلی را تا حد امکان همیشه قابل‌انتشار نگه دار.
    
2. برای هر قابلیت یا اصلاحیه یک Branch مستقل بساز.
    
3. Branchها را از آخرین وضعیت `main` ایجاد کن.
    
4. از نام‌های توصیفی برای Branchها استفاده کن.
    
5. Commitهای کوچک و معنادار بساز.
    
6. Pull Requestهای کوچک و متمرکز ایجاد کن.
    
7. برای تغییرات مهم از اعضای تیم Review بگیر.
    
8. قبل از Merge تست‌های لازم را اجرا کن.
    
9. از Branch Protection برای محافظت از `main` استفاده کن.
    
10. پس از Merge، Branchهای موقت و غیرضروری را حذف کن.
    
11. Issueها را به Pull Requestهای مرتبط متصل کن.
    
12. در پروژه‌های حرفه‌ای از CI/CD برای خودکارسازی تست و انتشار استفاده کن.

## **21. جدول مرجع GitHub Flow**

|مرحله|عملیات|دستور یا ابزار|
|---|---|---|
|Create Branch|ساخت Branch|`git switch -c`|
|Make Changes|ویرایش فایل‌ها|Code Editor|
|Stage|آماده‌سازی تغییرات|`git add`|
|Commit|ثبت تغییرات|`git commit`|
|Push|ارسال Branch|`git push -u`|
|Pull Request|درخواست بررسی|GitHub Pull Requests|
|Review|بررسی تغییرات|GitHub Review|
|Deploy|آزمایش یا انتشار|GitHub Actions / Hosting|
|Merge|ادغام Branchها|GitHub Merge|

## **22. واژه‌نامه**

|اصطلاح|توضیح|
|---|---|
|GitHub Flow|گردش کار توسعه با Git و GitHub|
|Workflow|فرایند انجام مجموعه‌ای از عملیات|
|Branch|شاخه مستقل در تاریخچه Git|
|Commit|ثبت مجموعه‌ای از تغییرات|
|Pull Request|درخواست بررسی و ادغام تغییرات|
|Code Review|بررسی کد توسط توسعه‌دهندگان|
|Reviewers|افراد مسئول بررسی Pull Request|
|Merge|ادغام تغییرات Branchها|
|Deploy|قرار دادن نرم‌افزار در محیط اجرایی|
|Production|محیط واقعی نرم‌افزار|
|Staging|محیط آزمایشی شبیه Production|
|CI|یکپارچه‌سازی مداوم تغییرات|
|CD|تحویل یا انتشار مداوم|
|Branch Protection|قوانین محافظت از Branch|
|Issue|وظیفه، مشکل یا پیشنهاد در GitHub|
|Source Branch|Branch دارای تغییرات|
|Target Branch|Branch مقصد ادغام|
|Release|نسخه آماده انتشار نرم‌افزار|

## **23. تمرین‌ها**

### **تمرین 1: ساخت Branch**

در Repository خود Branch زیر را بساز:

```
feature/css-examples
```

سپس بررسی کن که Branch جدید فعال شده باشد.

### **تمرین 2: Commit**

یک فایل Markdown با نام `css-examples.md` بساز و چند مثال CSS در آن قرار بده.

سپس تغییرات را با یک Commit مناسب ثبت کن.

### **تمرین 3: Push و Pull Request**

Branch ساخته‌شده را به GitHub ارسال کن و یک Pull Request از آن به `main` ایجاد کن.

### **تمرین 4: Review**

فرض کن یکی از اعضای تیم از تو می‌خواهد یک مثال CSS دیگر اضافه کنی.

تغییرات را روی همان Branch انجام بده و به Pull Request ارسال کن.

### **تمرین 5: Merge**

پس از بررسی تغییرات، Pull Request را Merge کن.

سپس Repository محلی را به‌روزرسانی کن.

### **تمرین 6: مقایسه Workflowها**

به سؤالات زیر پاسخ بده:

1. تفاوت GitHub Flow و Git Flow چیست؟
    
2. چرا در GitHub Flow مستقیماً روی `main` کار نمی‌کنیم؟
    
3. Pull Request چه کاربردی دارد؟
    
4. چرا Commitهای کوچک بهتر از Commitهای بسیار بزرگ هستند؟
    
5. Code Review چه نقشی در کیفیت پروژه دارد؟
    
6. Deploy قبل از Merge چه مزیتی دارد؟
    
7. CI/CD چگونه می‌تواند GitHub Flow را بهبود دهد؟
## **24. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git switch main
git pull origin main
git switch -c feature/css-examples
git branch
```

### **پاسخ تمرین 2**

```
git add css-examples.md
git commit -m "Add CSS examples"
```

### **پاسخ تمرین 3**

```
git push -u origin feature/css-examples
```

سپس در GitHub یک Pull Request از `feature/css-examples` به `main` ایجاد کن.

### **پاسخ تمرین 4**

```
git switch feature/css-examples
```

پس از اصلاح فایل:

```
git add css-examples.md
git commit -m "Add another CSS example"
git push
```

### **پاسخ تمرین 5**

پس از Merge شدن Pull Request:

```
git switch main
git pull origin main
```

در صورت عدم نیاز به Branch:

```
git branch -d feature/css-examples
```

### **پاسخ تمرین 6**

1. GitHub Flow ساده‌تر است و معمولاً بر `main` و Branchهای کوتاه‌عمر تکیه دارد؛ Git Flow ساختار Branchهای بیشتری مانند `develop` و `release` دارد.
    
2. برای جلوگیری از ورود مستقیم تغییرات ناتمام به Branch اصلی.
    
3. برای درخواست بررسی و ادغام تغییرات.
    
4. چون بررسی، عیب‌یابی و بازگشت به Commitهای کوچک ساده‌تر است.
    
5. برای شناسایی مشکلات و بهبود کیفیت و قابلیت نگهداری کد.
    
6. امکان شناسایی مشکلات اجرایی پیش از ورود تغییرات به Branch اصلی.
    
7. با اجرای خودکار تست‌ها، بررسی‌ها و فرایند انتشار.

## **25. Mini Project - اجرای GitHub Flow در HTML-Doc**

در این پروژه قرار است یک قابلیت جدید را با استفاده از GitHub Flow به Repository آموزشی `HTML-Doc` اضافه کنی.

پروژه عملی

### **هدف پروژه**

اضافه کردن یک بخش جدید به مستندات HTML با استفاده از یک Branch مستقل و انتشار آن از طریق Pull Request.

### **مرحله 1: بررسی Repository**

```
cd HTML-Doc
git status
git remote -v
```

### **مرحله 2: به‌روزرسانی main**

```
git switch main
git pull origin main
```

### **مرحله 3: ساخت Branch**

```
git switch -c feature/html-tables
```

### **مرحله 4: ساخت فایل آموزشی**

فایل زیر را بساز:

```
html-tables.md
```

محتوای نمونه:

````
# HTML Tables

## Introduction

HTML Tables are used to display data in rows and columns.

## Basic Table

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>25</td>
    </tr>
</table>
````

## **Table Structure**

- `<table>`: Defines a table.
    
- `<tr>`: Defines a row.
    
- `<th>`: Defines a header cell.
    
- `<td>`: Defines a data cell.

````

### مرحله 5: بررسی تغییرات

```bash
git status
git diff
````

### **مرحله 6: ثبت Commit**

```
git add html-tables.md
git commit -m "Add HTML tables documentation"
```

### **مرحله 7: ارسال Branch**

```
git push -u origin feature/html-tables
```

### **مرحله 8: ایجاد Pull Request**

در GitHub یک Pull Request با مشخصات زیر ایجاد کن:

```
Title:
Add HTML Tables Documentation

Source:
feature/html-tables

Target:
main
```

توضیحات:

```
## Summary

Add HTML Tables documentation.

## Changes

- Explain HTML Tables.
- Add a basic table example.
- Explain table elements.

## Testing

- Review Markdown formatting.
- Check HTML examples.
```

### **مرحله 9: شبیه‌سازی Code Review**

فرض کن Reviewer از تو می‌خواهد یک مثال برای `colspan` اضافه کنی.

فایل را اصلاح کن و سپس:

```
git add html-tables.md
git commit -m "Add colspan example"
git push
```

اکنون Pull Request به‌روزرسانی می‌شود.

### **مرحله 10: بررسی و Merge**

در GitHub تغییرات را بررسی کن و پس از تأیید، Pull Request را Merge کن.

### **مرحله 11: همگام‌سازی Repository محلی**

```
git switch main
git pull origin main
```

### **مرحله 12: پاک‌سازی Branch**

```
git branch -d feature/html-tables
```

در صورت نیاز، Branch راه دور را نیز حذف کن:

```
git push origin --delete feature/html-tables
```

### **نتیجه نهایی**

در این پروژه تمام مراحل GitHub Flow را تجربه کردی:

- ساخت Branch
    
- ایجاد تغییرات
    
- Commit
    
- Push
    
- Pull Request
    
- Review
    
- اصلاح تغییرات
    
- Merge
    
- به‌روزرسانی `main`

این دقیقاً همان چرخه‌ای است که در بسیاری از پروژه‌های واقعی برای توسعه قابلیت‌های جدید استفاده می‌شود.

## **26. سؤالات مرور و مصاحبه**

**1. GitHub Flow چیست؟**

یک Workflow ساده برای همکاری و توسعه نرم‌افزار با استفاده از Branch، Commit، Pull Request، Review، Deploy و Merge است.

**2. چرا Branch اصلی باید قابل‌انتشار باشد؟**

تا نسخه اصلی پروژه در هر زمان وضعیت قابل‌استفاده‌ای داشته باشد و تغییرات ناتمام به آن وارد نشوند.

**3. چرا برای هر قابلیت Branch جداگانه می‌سازیم؟**

برای جداسازی تغییرات، جلوگیری از تداخل کارها و ساده‌تر شدن بررسی و ادغام.

**4. Pull Request چه تفاوتی با Merge دارد؟**

Pull Request درخواست بررسی و ادغام تغییرات است؛ Merge عملیات واقعی ادغام Branchها است.

**5. آیا پس از ایجاد Pull Request می‌توان تغییرات جدیدی ارسال کرد؟**

بله. Commitهای جدیدی که به Source Branch ارسال شوند، به همان Pull Request اضافه می‌شوند.

**6. Code Review چیست؟**

فرایند بررسی تغییرات کد توسط دیگر توسعه‌دهندگان برای شناسایی مشکلات و بهبود کیفیت نرم‌افزار.

**7. چرا Deploy قبل از Merge انجام می‌شود؟**

برای آزمایش تغییرات و شناسایی مشکلات احتمالی قبل از ورود آن‌ها به Branch اصلی.

**8. تفاوت CI و CD چیست؟**

CI بر یکپارچه‌سازی و اجرای بررسی‌های خودکار تمرکز دارد؛ CD فرایند آماده‌سازی یا انتشار مداوم نرم‌افزار را پوشش می‌دهد.

**9. GitHub Flow برای چه پروژه‌هایی مناسب است؟**

برای پروژه‌هایی که توسعه و انتشار مداوم دارند و از Branch و Pull Request برای مدیریت تغییرات استفاده می‌کنند.

**10. آیا GitHub Flow الزاماً به CI/CD نیاز دارد؟**

خیر. GitHub Flow بدون CI/CD نیز قابل‌اجرا است؛ اما استفاده از آن‌ها می‌تواند کیفیت و سرعت فرایند توسعه را بهبود دهد.

## **27. جمع‌بندی**

در این فصل با GitHub Flow و نحوه استفاده عملی از قابلیت‌های Git و GitHub در یک Workflow منظم آشنا شدی.

مهم‌ترین مراحل این Workflow عبارت‌اند از:

1. Create a Branch
    
2. Make Changes
    
3. Add Commits
    
4. Push
    
5. Open a Pull Request
    
6. Review
    
7. Deploy
    
8. Merge

دستورات اصلی:

```
git switch main
git pull origin main

git switch -c feature/new-feature

git add .
git commit -m "Add new feature"

git push -u origin feature/new-feature

git switch main
git pull origin main

git branch -d feature/new-feature
```

مهم‌ترین نکته این فصل این است که GitHub Flow فقط مجموعه‌ای از دستورات Git نیست؛ بلکه یک روش سازمان‌یافته برای همکاری، بازبینی، آزمایش و انتشار تغییرات در پروژه‌های نرم‌افزاری است.

---