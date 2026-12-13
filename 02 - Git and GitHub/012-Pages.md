# **فصل 12 - میزبانی وب‌سایت با GitHub Pages (GitHub Pages)**

## **1. مقدمه**

یکی از قابلیت‌های کاربردی GitHub این است که می‌توانیم فایل‌های یک وب‌سایت را مستقیماً از طریق یک Repository منتشر کنیم و بدون خرید هاست یا راه‌اندازی سرور، آن را در اینترنت در دسترس قرار دهیم.

این سرویس **GitHub Pages** نام دارد.

با استفاده از GitHub Pages می‌توانیم پروژه‌های زیر را منتشر کنیم:

- وب‌سایت‌های ساخته‌شده با HTML، CSS و JavaScript
    
- صفحات معرفی شخصی (Portfolio)
    
- مستندات پروژه‌های برنامه‌نویسی
    
- وبلاگ‌های استاتیک
    
- صفحات راهنمای نرم‌افزار
    
- نمونه‌کارهای طراحی وب
    
- وب‌سایت‌های آموزشی

برای مثال، اگر Repository ما شامل فایل‌های زیر باشد:

```
MyWebsite/
│
├── index.html
├── style.css
├── script.js
│
└── images/
    └── logo.png
```

می‌توانیم آن را روی GitHub قرار دهیم و با فعال‌سازی GitHub Pages، وب‌سایت را از طریق یک آدرس عمومی مشاهده کنیم.

**نکته مهم:** GitHub Pages برای میزبانی وب‌سایت‌های استاتیک طراحی شده است؛ بنابراین برای اجرای مستقیم Backendهایی مانند Python، PHP یا Node.js به‌عنوان سرور، مناسب نیست.

## **2. GitHub Pages چیست؟**

**GitHub Pages** سرویس میزبانی وب GitHub است که محتوای یک Repository را به یک وب‌سایت قابل‌دسترسی از طریق اینترنت تبدیل می‌کند.

در حالت معمول، روند کار به این شکل است:

```
Local Repository
       |
       | git add
       | git commit
       | git push
       |
       v
GitHub Repository
       |
       | GitHub Pages
       |
       v
Published Website
       |
       v
https://username.github.io/
```

یعنی:

1. وب‌سایت را روی سیستم خود توسعه می‌دهیم.
    
2. فایل‌های پروژه را با Git مدیریت می‌کنیم.
    
3. تغییرات را به GitHub ارسال می‌کنیم.
    
4. GitHub Pages فایل‌ها را دریافت و منتشر می‌کند.
    
5. کاربران می‌توانند از طریق آدرس وب‌سایت به آن دسترسی داشته باشند.

## **3. تفاوت GitHub Repository و GitHub Pages**

این دو مفهوم به یکدیگر مرتبط هستند، اما یکسان نیستند.

|ویژگی|GitHub Repository|GitHub Pages|
|---|---|---|
|کاربرد|نگهداری و مدیریت فایل‌ها|انتشار وب‌سایت|
|محتوا|کد، تصاویر، مستندات و فایل‌ها|محتوای قابل‌نمایش وب|
|دسترسی|از طریق GitHub|از طریق آدرس وب|
|مدیریت تغییرات|Git و GitHub|Git و GitHub|
|خروجی|مخزن پروژه|وب‌سایت منتشرشده|

برای مثال، فرض کنیم Repository ما به نام `HTML-Doc` است.

این Repository می‌تواند شامل فایل‌های زیر باشد:

```
HTML-Doc/
│
├── README.md
├── index.html
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── lessons/
    ├── lesson-01.html
    └── lesson-02.html
```

Repository محل نگهداری فایل‌ها است؛ اما GitHub Pages این فایل‌ها را به شکل یک وب‌سایت در اختیار کاربران قرار می‌دهد.

## **4. انواع وب‌سایت در GitHub Pages**

GitHub Pages از دو نوع اصلی وب‌سایت پشتیبانی می‌کند.

### **4.1. User Site**

این نوع وب‌سایت برای ساخت صفحه اصلی شخصی یا سازمانی استفاده می‌شود.

نام Repository باید دقیقاً با الگوی زیر مطابقت داشته باشد:

```
username.github.io
```

به‌جای `username` باید نام کاربری GitHub خود را قرار دهیم.

برای مثال:

```
myusername.github.io
```

آدرس وب‌سایت:

```
https://myusername.github.io/
```

ویژگی‌های User Site:

- برای ساخت وب‌سایت شخصی مناسب است.
    
- آدرس آن مستقیماً از نام کاربری GitHub ساخته می‌شود.
    
- Repository باید نام مخصوص User Site را داشته باشد.
    
- معمولاً می‌توان آن را به‌عنوان وب‌سایت اصلی Portfolio استفاده کرد.

### **4.2. Project Site**

این نوع وب‌سایت برای انتشار یک پروژه مشخص استفاده می‌شود.

فرض کنیم Repository ما نام زیر را دارد:

```
HTML-Doc
```

در این حالت آدرس وب‌سایت معمولاً به شکل زیر خواهد بود:

```
https://username.github.io/HTML-Doc/
```

ویژگی‌های Project Site:

- برای انتشار وب‌سایت یک پروژه مناسب است.
    
- لازم نیست Repository نام کاربری GitHub را داشته باشد.
    
- هر Repository می‌تواند وب‌سایت مستقل خود را داشته باشد.
    
- آدرس وب‌سایت شامل نام Repository است.

### **4.3. مقایسه User Site و Project Site**

|ویژگی|User Site|Project Site|
|---|---|---|
|نام Repository|`username.github.io`|نام دلخواه|
|آدرس|`username.github.io`|`username.github.io/repository`|
|کاربرد|وب‌سایت شخصی|وب‌سایت یک پروژه|
|نمونه|Portfolio|مستندات HTML-Doc|

منبع: GitHub Docs - Creating a GitHub Pages Site.

GitHub Docs+1

## **5. پیش‌نیازهای استفاده از GitHub Pages**

قبل از فعال‌سازی GitHub Pages بهتر است موارد زیر را آماده کنیم:

1. یک حساب GitHub داشته باشیم.
    
2. یک Repository ایجاد کرده باشیم.
    
3. فایل‌های وب‌سایت را آماده کرده باشیم.
    
4. فایل ورودی وب‌سایت را مشخص کرده باشیم.
    
5. دسترسی لازم برای مدیریت تنظیمات Repository را داشته باشیم.

فایل ورودی وب‌سایت معمولاً یکی از موارد زیر است:

```
index.html
index.md
README.md
```

GitHub Pages برای پیدا کردن صفحه اصلی، به دنبال فایل ورودی در بالاترین سطح پوشه انتشار می‌گردد.

برای مثال، اگر منبع انتشار `main` و پوشه انتخاب‌شده `/docs` باشد، فایل ورودی باید در مسیر زیر قرار بگیرد:

```
docs/index.html
```

وجود فایل `index.html` در پوشه‌ای دیگر به‌تنهایی کافی نیست.

GitHub Docs

## **6. ساخت Repository برای GitHub Pages**

برای شروع می‌توانیم یک Repository جدید ایجاد کنیم.

### **روش اول: ساخت User Site**

1. وارد حساب GitHub شویم.
    
2. گزینه New Repository را انتخاب کنیم.
    
3. نام Repository را مطابق نام کاربری خود وارد کنیم.

مثال:

```
myusername.github.io
```

4. در صورت نیاز توضیحات Repository را وارد کنیم.
    
5. Repository را ایجاد کنیم.

### **روش دوم: ساخت Project Site**

برای انتشار یک پروژه مستقل، می‌توانیم از Repository موجود استفاده کنیم.

برای مثال:

```
HTML-Doc
```

در این روش نیازی به تغییر نام Repository نیست.

**نکته:** در حساب‌های GitHub Free، برای استفاده از GitHub Pages، Repository باید Public باشد. پلن‌های دیگر می‌توانند امکان انتشار از Repositoryهای Private را نیز داشته باشند؛ اما خود وب‌سایت منتشرشده عمومی است.

GitHub Docs+1

## **7. آماده‌سازی فایل‌های وب‌سایت**

حالا باید فایل‌های وب‌سایت را داخل Repository قرار دهیم.

برای یک وب‌سایت ساده، ساختار زیر مناسب است:

```
myusername.github.io/
│
├── index.html
├── about.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── logo.png
```

### **7.1. ساخت فایل index.html**

فایل `index.html` صفحه اصلی وب‌سایت خواهد بود.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My GitHub Pages Website</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>Welcome to My Website</h1>
    </header>

    <main>
        <p>This website is hosted using GitHub Pages.</p>
    </main>

    <script src="js/script.js"></script>
</body>
</html>
```

### **7.2. ساخت فایل CSS**

مسیر:

```
css/style.css
```

محتوا:

```
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 40px;
}

header {
    text-align: center;
}

main {
    max-width: 800px;
    margin: 30px auto;
    background-color: white;
    padding: 25px;
    border-radius: 10px;
}
```

### **7.3. ساخت فایل JavaScript**

مسیر:

```
js/script.js
```

محتوا:

```
console.log("GitHub Pages is working!");
```

در این مثال، تمام فایل‌های موردنیاز برای اجرای یک وب‌سایت ساده آماده هستند.

## **8. اتصال Repository محلی به GitHub**

اگر Repository را از قبل به‌صورت محلی ساخته‌ایم، باید آن را به Repository موجود در GitHub متصل کنیم.

ابتدا وارد پوشه پروژه می‌شویم:

```
cd myusername.github.io
```

سپس وضعیت Git را بررسی می‌کنیم:

```
git status
```

اگر هنوز Git را در پروژه راه‌اندازی نکرده‌ایم:

```
git init
```

فایل‌ها را به Staging Area اضافه می‌کنیم:

```
git add .
```

یک Commit ایجاد می‌کنیم:

```
git commit -m "Initial website"
```

حالا Remote را اضافه می‌کنیم:

```
git remote add origin https://github.com/myusername/myusername.github.io.git
```

در نهایت Branch اصلی را به GitHub ارسال می‌کنیم:

```
git push -u origin main
```

بعد از این عملیات، فایل‌های پروژه در Repository مربوط به GitHub قرار می‌گیرند.

**نکته:** اگر Remote از قبل وجود داشته باشد، اجرای مجدد `git remote add origin` خطا می‌دهد. در این حالت ابتدا Remoteهای موجود را بررسی می‌کنیم:

```
git remote -v
```

اگر آدرس اشتباه باشد، می‌توانیم آن را تغییر دهیم:

```
git remote set-url origin https://github.com/myusername/myusername.github.io.git
```

این بخش از همان مفاهیم Remote، Commit و Push فصل‌های قبلی استفاده می‌کند.

## **9. فعال‌سازی GitHub Pages**

بعد از ارسال فایل‌ها به GitHub باید GitHub Pages را فعال کنیم.

مراحل:

1. وارد Repository موردنظر در GitHub شویم.
    
2. وارد بخش **Settings** شویم.
    
3. از نوار کناری گزینه **Pages** را انتخاب کنیم.
    
4. در قسمت **Build and deployment**، بخش Source را پیدا کنیم.
    
5. گزینه **Deploy from a branch** را انتخاب کنیم.
    
6. Branch موردنظر را انتخاب کنیم.
    
7. پوشه انتشار را مشخص کنیم.
    
8. روی Save کلیک کنیم.


[データ可視化向けSSG「Observable Framework」のプロジェクト作成〜 GitHub Pages で公開するまで](https://images.openai.com/static-rsc-4/or8JmiSkVxXsGSva3zf3tf7zX7LCEWBgzb1BpMKWq4sAJJj_BwUhGQDi7Az9s3Q9GfqDHdVixXhLiggrMnsgNLtp0X2YfAXeeq3R8QpnyZy116hzaN8-wavNgOmRv6Hw4iQVK_BQNbWKdlfUnwJbCUEObWHdVk3HTU9xj5QzMV8?purpose=inline)

[How to publish and display an html page on GitHub pages (illustrated) | FlipFall Magazine](https://images.openai.com/static-rsc-4/DEQgAM3loGwMcEiIBJaTWcOHb8tseseuPJb5UgCSRb6A45thHvfR5uFi7ubECZo_cl46_cHBYFT6KvM_1dc2d1F1LKtMu9O7ATeGlsesupQpJopy-bP2CIb54l7RsGIKKdAHOtOfQmegxmgARmj6lp4IcPec4tnm3iovzobrk7A?purpose=inline)

[‎](https://images.openai.com/static-rsc-4/OcfSIrts-VlAe9SrJdWeBcaXGjxtQDA0n_8XkpwC_tKNz15kBivBhByuH4scGtJQel81JayVk99gjFqE0xzKS7g1qm9pglwXkEwmSf0vNDrnrMYJUE_r9Sj2xdqIWINB29JaDo2kfEb0ECPqR09pt7zLb1eac2Ef_L_iXAw5BKs?purpose=inline)

برای مثال:

|تنظیم|مقدار|
|---|---|
|Source|Deploy from a branch|
|Branch|`main`|
|Folder|`/ (root)`|

در این حالت GitHub فایل‌های موجود در ریشه Branch `main` را برای انتشار انتخاب می‌کند.

اگر فایل‌های وب‌سایت در پوشه `docs` قرار داشته باشند، می‌توانیم به‌جای Root همان پوشه را انتخاب کنیم.

**نکته:** GitHub در حال حاضر دو روش اصلی برای انتشار ارائه می‌کند: انتشار مستقیم از یک Branch و انتشار با GitHub Actions.

GitHub Docs+1

## **10. انتخاب Branch و Folder برای انتشار**

یکی از قابلیت‌های مهم GitHub Pages این است که مجبور نیستیم تمام فایل‌های Repository را به‌عنوان وب‌سایت منتشر کنیم.

می‌توانیم فقط یک Branch یا پوشه مشخص را انتخاب کنیم.

### **10.1. انتشار از Root**

فرض کنیم ساختار پروژه به شکل زیر است:

```
HTML-Doc/
│
├── index.html
├── style.css
├── script.js
│
├── lessons/
│   ├── lesson-01.html
│   └── lesson-02.html
│
└── README.md
```

اگر تنظیمات زیر را انتخاب کنیم:

```
Branch: main
Folder: / (root)
```

GitHub Pages محتوای ریشه Branch `main` را منتشر می‌کند.

### **10.2. انتشار از پوشه docs**

گاهی تمام فایل‌های وب‌سایت را داخل پوشه‌ای به نام `docs` قرار می‌دهیم:

```
HTML-Doc/
│
├── README.md
│
├── source/
│   └── ...
│
└── docs/
    │
    ├── index.html
    ├── css/
    │   └── style.css
    │
    └── js/
        └── script.js
```

در تنظیمات GitHub Pages انتخاب می‌کنیم:

```
Branch: main
Folder: /docs
```

در این حالت فایل اصلی باید اینجا باشد:

```
docs/index.html
```

### **10.3. تفاوت Root و docs**

|ویژگی|Root|docs|
|---|---|---|
|محل فایل اصلی|`index.html`|`docs/index.html`|
|Branch|`main`|`main`|
|کاربرد|پروژه‌های کوچک|Repositoryهای دارای فایل‌های جانبی|
|نیاز به پوشه جداگانه|خیر|بله|

**نکته مهم:** اگر پوشه `docs` را به‌عنوان Source انتخاب کرده‌ایم، حذف این پوشه باعث می‌شود فرآیند Build و انتشار سایت با خطا مواجه شود.

GitHub Docs+1

## **11. انتشار وب‌سایت با GitHub Actions**

روش دیگری که GitHub Pages ارائه می‌کند، استفاده از **GitHub Actions** است.

در روش Branch Publishing، GitHub از یک Branch و پوشه مشخص برای انتشار استفاده می‌کند.

اما در روش GitHub Actions می‌توانیم یک Workflow تعریف کنیم که:

1. کد پروژه را دریافت کند.
    
2. در صورت نیاز پروژه را Build کند.
    
3. فایل‌های خروجی را آماده کند.
    
4. فایل‌ها را به GitHub Pages ارسال کند.

این روش برای پروژه‌های حرفه‌ای‌تر مناسب است.

### **11.1. تفاوت Deploy from a branch و GitHub Actions**

|ویژگی|Deploy from a branch|GitHub Actions|
|---|---|---|
|تنظیمات اولیه|ساده|نیازمند Workflow|
|Build سفارشی|محدودتر|انعطاف‌پذیر|
|مناسب برای HTML ساده|بله|بله|
|مناسب برای React/Vite و ابزارهای Build|قابل استفاده با خروجی آماده|مناسب‌تر|
|کنترل فرآیند انتشار|محدودتر|بیشتر|

### **11.2. ساخت Workflow**

فرض کنیم یک پروژه ساده HTML داریم و می‌خواهیم با GitHub Actions آن را منتشر کنیم.

ابتدا مسیر زیر را ایجاد می‌کنیم:

```
.github/workflows/deploy.yml
```

محتوای فایل:

```
name: Deploy Website

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload Artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: .

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

این Workflow برای انتشار یک وب‌سایت استاتیک از ریشه Repository طراحی شده است.

توضیح بخش‌های مهم:

- `name`: نام Workflow.
    
- `on`: مشخص می‌کند چه زمانی Workflow اجرا شود.
    
- `push`: اجرای Workflow پس از Push به Branch مشخص.
    
- `workflow_dispatch`: امکان اجرای دستی Workflow.
    
- `permissions`: دسترسی‌های موردنیاز برای انتشار.
    
- `actions/checkout`: دریافت فایل‌های Repository.
    
- `actions/configure-pages`: آماده‌سازی محیط GitHub Pages.
    
- `actions/upload-pages-artifact`: آماده‌سازی فایل‌های انتشار.
    
- `actions/deploy-pages`: انتشار فایل‌ها.

برای فعال‌کردن این روش، از مسیر زیر اقدام می‌کنیم:

```
Repository
    |
    v
Settings
    |
    v
Pages
    |
    v
Build and deployment
    |
    v
Source: GitHub Actions
```

**نکته:** نسخه Actionهای استفاده‌شده در مثال، نسخه‌های مشخص‌شده در این نمونه هستند. در پروژه واقعی بهتر است مستندات رسمی و نسخه‌های معتبر و جاری Actionها را بررسی کنیم.

منبع: [GitHub Docs - Configuring a Publishing Source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site?source=post_page-----b18ac9da7d19----------------------&utm_source=chatgpt.com) و [GitHub Actions Documentation](https://docs.github.com/en/actions?utm_source=chatgpt.com).

## **12. مشاهده وب‌سایت منتشرشده**

بعد از فعال‌سازی GitHub Pages، باید منتظر بمانیم تا فرآیند انتشار کامل شود.

برای مشاهده آدرس وب‌سایت:

1. وارد Repository شویم.
    
2. به Settings برویم.
    
3. گزینه Pages را انتخاب کنیم.
    
4. در بخش GitHub Pages، گزینه Visit site را انتخاب کنیم.

[GitHub Pages로 웹사이트 무료 호스팅하기 | Engineering Blog by Dale Seo](https://images.openai.com/static-rsc-4/otvVEPlquZbCmmVHFuoYugRllLGnsd1YDmTsMKPxvv_MeGgHmsilQsHpBQoAlJAY7xx0tTllDDfQb9U8nOhLUhJwhCIsz6gpVWYqQCMNnOucRAmhVmqVrCbKSIcczjKROaB8kJhYRx6csPbUDDsKxVHGqQwEr-IElfaR_2fqfHY?purpose=inline)

[daleseo.com](https://daleseo.com/github-pages/?utm_source=chatgpt.com)

### **12.1. آدرس User Site**

اگر نام Repository این باشد:

```
myusername.github.io
```

آدرس سایت:

```
https://myusername.github.io/
```

### **12.2. آدرس Project Site**

اگر نام Repository این باشد:

```
HTML-Doc
```

آدرس سایت:

```
https://myusername.github.io/HTML-Doc/
```

### **12.3. مدت زمان انتشار**

انتشار تغییرات معمولاً بلافاصله انجام نمی‌شود.

GitHub اعلام می‌کند که ممکن است انتشار تغییرات تا 10 دقیقه زمان ببرد.

اگر تغییرات را در وب‌سایت مشاهده نکردیم، باید وضعیت Deployment را بررسی کنیم.

GitHub Docs

## **13. به‌روزرسانی وب‌سایت**

یکی از مزیت‌های GitHub Pages این است که برای به‌روزرسانی وب‌سایت نیازی به آپلود دستی فایل‌ها در یک هاست جداگانه نداریم.

کافی است تغییرات را با Git به GitHub ارسال کنیم.

فرض کنیم فایل `index.html` را تغییر داده‌ایم.

ابتدا وضعیت پروژه را بررسی می‌کنیم:

```
git status
```

سپس تغییرات را به Staging Area اضافه می‌کنیم:

```
git add .
```

Commit ایجاد می‌کنیم:

```
git commit -m "Update website content"
```

در نهایت تغییرات را Push می‌کنیم:

```
git push origin main
```

اگر GitHub Pages از Branch `main` منتشر شود، تغییرات پس از Build و Deployment در وب‌سایت نمایش داده می‌شوند.

چرخه کلی:

```
Edit Files
    |
    v
git add .
    |
    v
git commit
    |
    v
git push
    |
    v
GitHub Actions / Pages Build
    |
    v
Deploy
    |
    v
Updated Website
```

## **14. مسیر فایل‌ها و Relative Path در GitHub Pages**

یکی از رایج‌ترین مشکلات هنگام انتشار وب‌سایت در GitHub Pages، اشتباه در مسیر فایل‌ها است.

این موضوع به‌خصوص در Project Site اهمیت دارد.

### **14.1. مسیر نسبی (Relative Path)**

فرض کنیم ساختار پروژه به این شکل باشد:

```
HTML-Doc/
│
├── index.html
│
├── css/
│   └── style.css
│
└── images/
    └── logo.png
```

در فایل `index.html` می‌توانیم از مسیرهای زیر استفاده کنیم:

```
<link rel="stylesheet" href="css/style.css">

<img src="images/logo.png" alt="Logo">
```

این مسیرها نسبت به محل فایل HTML محاسبه می‌شوند.

### **14.2. مسیر مطلق (Absolute Path)**

اگر بنویسیم:

```
<link rel="stylesheet" href="/css/style.css">
```

مرورگر فایل را از ریشه دامنه درخواست می‌کند.

اما در Project Site آدرس وب‌سایت شامل نام Repository است:

```
https://myusername.github.io/HTML-Doc/
```

در نتیجه مرورگر به این مسیر مراجعه می‌کند:

```
https://myusername.github.io/css/style.css
```

درحالی‌که فایل واقعی در این مسیر قرار دارد:

```
https://myusername.github.io/HTML-Doc/css/style.css
```

به همین دلیل ممکن است CSS یا تصاویر بارگذاری نشوند.

### **14.3. راه‌حل**

برای پروژه‌های ساده از مسیر نسبی استفاده می‌کنیم:

```
<link rel="stylesheet" href="css/style.css">
```

یا:

```
<img src="./images/logo.png" alt="Logo">
```

اما اگر از Framework یا ابزار Build استفاده می‌کنیم، باید تنظیم Base Path آن را مطابق مسیر انتشار پروژه تنظیم کنیم.

مثلاً در Vite، برای Project Site می‌توانیم در تنظیمات `vite.config.js` از مقدار Base مناسب استفاده کنیم:

```
import { defineConfig } from "vite";

export default defineConfig({
    base: "/HTML-Doc/"
});
```

در این مثال، نام `HTML-Doc` باید با نام Repository هماهنگ باشد.

**نکته:** برای User Site معمولاً Base Path ریشه دامنه است؛ اما برای Project Site باید نام Repository نیز در مسیر لحاظ شود.

## **15. استفاده از فایل .nojekyll**

GitHub Pages به‌صورت پیش‌فرض از Jekyll برای فرآیند Build برخی سایت‌ها استفاده می‌کند.

Jekyll یک Static Site Generator است که برای ساخت وب‌سایت‌های استاتیک استفاده می‌شود.

گاهی ممکن است بخواهیم فایل‌های پروژه بدون پردازش Jekyll منتشر شوند.

در چنین شرایطی می‌توانیم فایلی با نام زیر در ریشه منبع انتشار قرار دهیم:

```
.nojekyll
```

ساختار:

```
HTML-Doc/
│
├── .nojekyll
├── index.html
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

این فایل خالی است و محتوای خاصی نیاز ندارد.

کاربرد آن:

- جلوگیری از پردازش Jekyll در انتشار از Branch.
    
- کمک به انتشار برخی پوشه‌ها و فایل‌هایی که Jekyll ممکن است نادیده بگیرد.
    
- مناسب برای بعضی خروجی‌های آماده ابزارهای Frontend.
    

**نکته:** در روش GitHub Actions، تنظیمات Build و انتشار به Workflow وابسته است؛ بنابراین نباید فرض کنیم اضافه‌کردن `.nojekyll` همیشه ضروری است.

## **16. اتصال دامنه اختصاصی (Custom Domain)**

به‌صورت پیش‌فرض، GitHub Pages یک آدرس با دامنه `github.io` در اختیار ما قرار می‌دهد.

اما می‌توانیم از دامنه اختصاصی خودمان نیز استفاده کنیم.

برای مثال:

```
myusername.github.io
```

می‌تواند به دامنه‌ای مانند این متصل شود:

```
www.example.com
```

### **16.1. مراحل اتصال دامنه**

ابتدا باید دامنه موردنظر را خریداری کرده باشیم.

سپس:

1. وارد Repository شویم.
    
2. به Settings برویم.
    
3. گزینه Pages را انتخاب کنیم.
    
4. بخش Custom domain را پیدا کنیم.
    
5. دامنه خود را وارد کنیم.
    
6. روی Save کلیک کنیم.
    
7. وارد پنل مدیریت DNS دامنه شویم.
    
8. رکوردهای موردنیاز را تنظیم کنیم.

[How to link your Namecheap domain to GitHub Pages - DEV Community](https://images.openai.com/static-rsc-4/PcJiD2g24nHOxzvcpQQ4OuWMMLkTF5TbkEliE441G7ruFJAw3ykWF7cxH5xO5NH1Kv39X4k9YXewG79QKfgvSwJ6bRdoYWNumBhq7UagptsA1Bsn6bZD76buzVpopH7TnN2SNh9GjrDygQxqrY7nIwwrfF9JGYlxHN83Hk25J4M?purpose=inline)

[dev.to](https://dev.to/fabrizio-bagala/how-to-link-your-namecheap-domain-to-github-pages-49a0?utm_source=chatgpt.com)

### **16.2. انواع DNS Record**

برای اتصال دامنه به GitHub Pages، بسته به نوع دامنه از رکوردهای DNS مختلفی استفاده می‌کنیم.

|نوع Record|کاربرد|
|---|---|
|A|اتصال دامنه اصلی به IPv4|
|AAAA|اتصال دامنه اصلی به IPv6|
|CNAME|اتصال Subdomain به یک نام دامنه دیگر|
|ALIAS|اتصال دامنه اصلی به مقصد دامنه‌ای|
|ANAME|نوعی Record برای اتصال دامنه اصلی|

برای دامنه اصلی مانند:

```
example.com
```

می‌توان از رکوردهای A استفاده کرد.

آدرس‌های IPv4 اعلام‌شده در مستندات GitHub عبارت‌اند از:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

برای یک Subdomain مانند:

```
www.example.com
```

می‌توان از CNAME استفاده کرد و آن را به دامنه GitHub Pages متصل کرد.

مقدار دقیق DNS باید مطابق راهنمای رسمی GitHub و پنل ارائه‌دهنده دامنه تنظیم شود.

GitHub Docs+1

### **16.3. فایل CNAME**

هنگامی که دامنه اختصاصی را از طریق تنظیمات GitHub Pages برای انتشار از Branch ثبت می‌کنیم، GitHub می‌تواند فایلی با نام زیر در ریشه منبع انتشار ایجاد کند:

```
CNAME
```

محتوای نمونه:

```
www.example.com
```

این فایل نام دامنه را مشخص می‌کند.

**نکته مهم:** وجود فایل CNAME به‌تنهایی کافی نیست. تنظیم دامنه در GitHub و رکوردهای DNS نیز باید درست باشند. در انتشار با Workflow سفارشی، فایل CNAME به همین شکل نقش الزامی ندارد.

GitHub Docs+1

## **17. فعال‌سازی HTTPS**

HTTPS نسخه امن HTTP است که ارتباط میان مرورگر و وب‌سایت را رمزنگاری می‌کند.

آدرس HTTP:

```
http://example.com
```

آدرس HTTPS:

```
https://example.com
```

GitHub Pages از HTTPS پشتیبانی می‌کند.

برای فعال‌سازی اجبار به استفاده از HTTPS:

1. وارد Repository شویم.
    
2. به Settings برویم.
    
3. گزینه Pages را انتخاب کنیم.
    
4. در بخش GitHub Pages گزینه Enforce HTTPS را فعال کنیم.

[📔 Configuring a custom domain for your GitHub Pages site](https://images.openai.com/static-rsc-4/0tEARueNiqk27JDWoHlhx6xiUkB4pyvpnWXDcJE1J_8UAx78PcA1jyoG4jh9lisbDaVqUTXHgwoB21n2Y3Uz0pJIMpNYcZgeeTmQYUi7wRg7eoauTRAC3KYpYYfVQF1KXnP_TDe3C1g9ZRn_jQY75Iow096TEkDIoEXs9hZ6rsg?purpose=inline)

[cmwang.net](https://cmwang.net/blog/2023/10/configuring-a-custom-domain-for-your-github-pages-site/?utm_source=chatgpt.com)

### **مزایای HTTPS**

- رمزنگاری ارتباط مرورگر و وب‌سایت
    
- جلوگیری از دست‌کاری ساده اطلاعات در مسیر انتقال
    
- افزایش امنیت اتصال
    
- جلوگیری از هشدارهای ناامن بودن وب‌سایت در مرورگر

دامنه‌های `github.io` که پس از تاریخ اعلام‌شده در مستندات GitHub ایجاد شده‌اند، به‌صورت خودکار از HTTPS پشتیبانی می‌کنند.

**نکته امنیتی:** HTTPS به این معنی نیست که GitHub Pages برای دریافت رمز عبور، اطلاعات کارت بانکی یا پردازش تراکنش‌های حساس مناسب است.

GitHub Docs

## **18. محدودیت‌های GitHub Pages**

GitHub Pages برای انتشار وب‌سایت‌های استاتیک طراحی شده است و جایگزین کامل یک سرور Backend نیست.

### **18.1. قابلیت‌های پشتیبانی‌شده**

|فناوری|پشتیبانی|
|---|---|
|HTML|بله|
|CSS|بله|
|JavaScript|بله|
|تصاویر|بله|
|فایل‌های Static|بله|
|خروجی React یا Vue|بله، پس از Build|
|خروجی Vite|بله|
|Jekyll|بله|

### **18.2. مواردی که مستقیماً پشتیبانی نمی‌شوند**

|فناوری یا قابلیت|وضعیت|
|---|---|
|اجرای مستقیم Python در سرور|خیر|
|اجرای PHP در سرور|خیر|
|اجرای مستقیم Node.js Backend|خیر|
|دیتابیس سرورمحور|خیر|
|پردازش سمت سرور|خیر|
|API اختصاصی روی همان هاست|خیر|

برای مثال، اگر این فایل را در Repository قرار دهیم:

```
app.py
```

GitHub Pages آن را به‌عنوان یک برنامه Python اجرا نمی‌کند.

همین مسئله برای فایل‌های PHP و سرور Node.js نیز وجود دارد.

### **18.3. راه‌حل برای پروژه‌های Full Stack**

اگر پروژه ما نیاز به Backend داشته باشد، می‌توانیم معماری زیر را پیاده‌سازی کنیم:

```
              User
               |
               v
          Web Browser
               |
               v
        GitHub Pages
        (Frontend)
               |
               | HTTP Request
               v
        External Backend
               |
               v
            Database
```

در این معماری:

- Frontend روی GitHub Pages قرار می‌گیرد.
    
- Backend روی یک سرویس مناسب میزبانی می‌شود.
    
- دیتابیس روی یک سرویس جداگانه قرار می‌گیرد.
    
- Frontend از طریق API با Backend ارتباط برقرار می‌کند.

## **19. محدودیت‌های حجمی و استفاده**

GitHub Pages محدودیت‌هایی برای اندازه Repository، سایت منتشرشده و میزان استفاده دارد.

طبق مستندات فعلی GitHub:

|محدودیت|مقدار|
|---|---|
|اندازه پیشنهادی Source Repository|1 GB|
|حداکثر اندازه سایت منتشرشده|1 GB|
|حداکثر زمان Deployment|10 دقیقه|
|محدودیت نرم پهنای باند ماهانه|100 GB|
|محدودیت نرم Build در ساعت|10 بار|

این مقادیر محدودیت‌های سرویس هستند و نباید آن‌ها را تضمین عملکرد یا ظرفیت نامحدود در نظر بگیریم.

همچنین GitHub Pages برای میزبانی رایگان فروشگاه اینترنتی، تجارت آنلاین یا سرویس SaaS که اساساً با هدف تسهیل معاملات تجاری ایجاد شده باشد، طراحی نشده است.

برای پروژه‌های بزرگ یا پرترافیک باید از سرویس میزبانی متناسب با نیاز پروژه استفاده کنیم.

GitHub Docs+1

## **20. مدیریت وضعیت انتشار و بررسی خطاها**

گاهی ممکن است تغییرات را Push کنیم، اما وب‌سایت به‌روزرسانی نشود.

در چنین شرایطی باید وضعیت Deployment را بررسی کنیم.

### **20.1. بررسی GitHub Actions**

وارد Repository شویم و از منوی بالایی گزینه Actions را انتخاب کنیم.

در این بخش می‌توانیم وضعیت اجرای Workflowها را ببینیم.

[Work smarter; not harder: COVID-19 processing for the WHO/Europe](https://images.openai.com/static-rsc-4/8UW6BUifjbi4iM4E2umR3CLbK2jbPm0iUPKch3j4ooBLF-guLCKOSeSeRbocORKk947DLcZtpRzlHsCP15CeT2XatXVZx03SkYfTBGXTy5SBek-nJxmkHR2aybOeWn4NdNnkrYZYwlnkVrkQmennXUJ7ULiVJRvhWGnLI2_VxhY?purpose=inline)

[jumpingrivers.com](https://www.jumpingrivers.com/blog/who-shiny-covid-maintenance-github-actions/?utm_source=chatgpt.com)

وضعیت‌های رایج:

|وضعیت|مفهوم|
|---|---|
|Success|عملیات با موفقیت انجام شده|
|Failed|اجرای Workflow با خطا مواجه شده|
|In Progress|عملیات هنوز در حال اجرا است|
|Cancelled|اجرای Workflow لغو شده|

### **20.2. بررسی وضعیت Pages**

از مسیر زیر می‌توانیم وضعیت وب‌سایت را مشاهده کنیم:

```
Repository
    |
    v
Settings
    |
    v
Pages
    |
    v
Build and deployment
```

اگر تنظیمات درست باشند، آدرس وب‌سایت در همین بخش نمایش داده می‌شود.

### **20.3. بررسی مشکلات با Developer Tools**

اگر وب‌سایت باز می‌شود اما CSS یا تصاویر نمایش داده نمی‌شوند، می‌توانیم از Developer Tools مرورگر استفاده کنیم.

در Chrome:

```
F12
```

سپس وارد تب Network می‌شویم.

در این قسمت می‌توانیم درخواست‌های ناموفق را بررسی کنیم.

برای مثال:

```
GET /HTML-Doc/css/style.css

404 Not Found
```

این خطا نشان می‌دهد مرورگر نتوانسته فایل CSS را پیدا کند.

دلایل احتمالی:

- مسیر فایل اشتباه است.
    
- نام فایل با حروف بزرگ و کوچک متفاوت است.
    
- فایل در Repository وجود ندارد.
    
- فایل هنوز Push نشده است.
    
- مسیر Project Site به‌درستی تنظیم نشده است.

## **21. غیرفعال‌کردن GitHub Pages**

اگر دیگر به وب‌سایت منتشرشده نیاز نداشته باشیم، می‌توانیم GitHub Pages را غیرفعال کنیم.

مراحل:

1. وارد Repository شویم.
    
2. گزینه Settings را انتخاب کنیم.
    
3. وارد Pages شویم.
    
4. در کنار وضعیت وب‌سایت، منوی سه‌نقطه را باز کنیم.
    
5. گزینه Unpublish site را انتخاب کنیم.

[Unpublishing a GitHub Pages site - GitHub Docs](https://images.openai.com/static-rsc-4/fZJHbSDyhnlKeqPcuknbJcy0z6q_i9oMeOcHP6woaC4pse8KjeBX1VPm_EAHSiVA7MhRZbxPtDgExOlbc3kJUTNXCkElBJlZKLehKz7w_c6TjTYmJxNHGlRCk1r9ACJCgTQeuuptcKfgMjxXaDhopHedH92LloKjJXh55PTsJlE?purpose=inline)

[docs.github.com](https://docs.github.com/en/pages/getting-started-with-github-pages/unpublishing-a-github-pages-site?utm_source=chatgpt.com)

با این کار وب‌سایت از حالت انتشار خارج می‌شود.

**نکته:** غیرفعال‌کردن GitHub Pages به معنی حذف Repository نیست. فایل‌های پروژه همچنان در GitHub باقی می‌مانند.

اگر دیگر به Repository هم نیازی نداشته باشیم، می‌توانیم آن را جداگانه حذف کنیم.

GitHub Docs+1

## **22. خطاهای رایج در GitHub Pages**

|خطا یا مشکل|دلیل احتمالی|راه‌حل|
|---|---|---|
|404 Not Found|فایل ورودی وجود ندارد|بررسی `index.html`|
|CSS بارگذاری نمی‌شود|مسیر CSS اشتباه است|بررسی Relative Path|
|تصاویر نمایش داده نمی‌شوند|مسیر یا نام تصویر اشتباه است|بررسی مسیر و حروف بزرگ و کوچک|
|سایت منتشر نمی‌شود|Branch یا Folder اشتباه است|بررسی Settings > Pages|
|Workflow Failed|خطا در Workflow|بررسی Actions|
|تغییرات نمایش داده نمی‌شوند|Deployment هنوز کامل نشده|بررسی وضعیت انتشار و صبر کردن|
|Repository Not Found|آدرس Repository اشتباه است|بررسی Remote|
|Custom Domain کار نمی‌کند|DNS اشتباه است|بررسی رکوردهای DNS|
|HTTPS فعال نمی‌شود|گواهی هنوز آماده نشده|بررسی DNS و وضعیت Certificate|
|صفحه اصلی باز نمی‌شود|فایل ورودی در مسیر اشتباه است|انتقال `index.html` به ریشه Source|
|سایت Project به‌هم ریخته است|Base Path اشتباه است|تنظیم مسیر پروژه|

### **22.1. خطای 404**

اگر آدرس وب‌سایت را باز کنیم و با خطای 404 مواجه شویم، ابتدا باید بررسی کنیم که فایل ورودی در محل درست قرار دارد.

برای مثال:

```
HTML-Doc/
│
├── index.html
└── css/
    └── style.css
```

اگر Source برابر `main / root` باشد، این ساختار صحیح است.

اما اگر Source برابر `main / docs` باشد، ساختار باید به این صورت باشد:

```
HTML-Doc/
│
└── docs/
    ├── index.html
    └── css/
        └── style.css
```

### **22.2. خطای تفاوت حروف بزرگ و کوچک**

در GitHub Pages مسیرها نسبت به حروف بزرگ و کوچک حساس هستند.

مثلاً:

```
Style.css
```

و:

```
style.css
```

دو نام متفاوت محسوب می‌شوند.

پس اگر در HTML نوشته باشیم:

```
<link rel="stylesheet" href="css/style.css">
```

اما نام فایل واقعی این باشد:

```
css/Style.css
```

ممکن است فایل پیدا نشود.

## **23. Best Practices برای GitHub Pages**

برای مدیریت حرفه‌ای وب‌سایت بهتر است نکات زیر را رعایت کنیم.

### **23.1. ساختار مناسب Repository**

فایل‌های پروژه را منظم نگه داریم.

```
Website/
│
├── index.html
│
├── pages/
│   ├── about.html
│   └── contact.html
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── README.md
│
└── .gitignore
```

### **23.2. استفاده از Commit Message مناسب**

به‌جای Commitهای مبهم:

```
git commit -m "Update"
```

از پیام‌های مشخص استفاده کنیم:

```
git commit -m "Add homepage layout"
```

```
git commit -m "Fix navigation links"
```

```
git commit -m "Update responsive styles"
```

### **23.3. استفاده از Branch برای توسعه**

بهتر است تغییرات مهم را مستقیماً روی `main` انجام ندهیم.

برای مثال:

```
git switch -c feature/new-homepage
```

بعد از انجام تغییرات:

```
git add .
git commit -m "Add new homepage"
git push -u origin feature/new-homepage
```

سپس یک Pull Request ایجاد می‌کنیم و بعد از بررسی، تغییرات را Merge می‌کنیم.

### **23.4. محافظت از اطلاعات حساس**

فایل‌های زیر نباید در وب‌سایت منتشر شوند:

- رمز عبور
    
- API Key خصوصی
    
- Access Token
    
- اطلاعات شخصی کاربران
    
- فایل‌های تنظیمات محرمانه

حتی اگر Repository خصوصی باشد، وب‌سایت GitHub Pages منتشرشده عمومی است.

بنابراین فایل‌های محرمانه را نباید در محتوای منتشرشده قرار دهیم.

GitHub Docs+1

### **23.5. بررسی قبل از انتشار**

قبل از Push نهایی بهتر است:

```
git status
```

```
git diff
```

و در صورت نیاز:

```
git diff --cached
```

را اجرا کنیم تا تغییرات را بررسی کنیم.

## **24. جدول دستورات و تنظیمات مهم GitHub Pages**

|دستور یا تنظیم|کاربرد|
|---|---|
|`git init`|راه‌اندازی Git|
|`git add .`|افزودن فایل‌ها به Staging|
|`git commit -m "message"`|ایجاد Commit|
|`git remote add origin URL`|افزودن Remote|
|`git remote -v`|مشاهده Remoteها|
|`git push -u origin main`|ارسال Branch اصلی|
|`git push origin main`|ارسال تغییرات جدید|
|`git status`|بررسی وضعیت Repository|
|`git switch -c branch-name`|ساخت Branch جدید|
|`Settings > Pages`|تنظیم GitHub Pages|
|`Visit site`|مشاهده وب‌سایت|
|`Unpublish site`|غیرفعال‌کردن انتشار|
|`Enforce HTTPS`|اجبار به استفاده از HTTPS|

## **25. واژه‌نامه GitHub Pages**

|اصطلاح|توضیح|
|---|---|
|GitHub Pages|سرویس میزبانی وب GitHub|
|Hosting|میزبانی وب‌سایت|
|Static Website|وب‌سایت استاتیک|
|User Site|وب‌سایت شخصی یا سازمانی|
|Project Site|وب‌سایت یک پروژه|
|Publishing Source|منبع انتشار|
|Deployment|فرآیند انتشار|
|Build|آماده‌سازی خروجی پروژه|
|GitHub Actions|سیستم اجرای خودکار Workflow|
|Workflow|مجموعه مراحل خودکار|
|Custom Domain|دامنه اختصاصی|
|DNS|سیستم مدیریت نام دامنه|
|CNAME|نوعی DNS Record|
|HTTPS|پروتکل امن ارتباط وب|
|Jekyll|ابزار ساخت وب‌سایت استاتیک|
|Relative Path|مسیر نسبی|
|Absolute Path|مسیر مطلق|
|`.nojekyll`|فایل غیرفعال‌کننده پردازش Jekyll در انتشار Branch|
|Artifact|فایل خروجی آماده انتشار|
|Base Path|مسیر پایه وب‌سایت|
|Unpublish|خارج‌کردن سایت از حالت انتشار|

## **26. تمرین‌های فصل**

### **تمرین 1 - ساخت User Site**

یک Repository با نام زیر ایجاد کن:

```
yourusername.github.io
```

سپس:

1. فایل `index.html` بساز.
    
2. یک عنوان و متن در آن قرار بده.
    
3. فایل را به GitHub Push کن.
    
4. GitHub Pages را فعال کن.
    
5. وب‌سایت را با آدرس `https://yourusername.github.io/` مشاهده کن.

### **تمرین 2 - ساخت Project Site**

یک Repository با نام زیر بساز:

```
HTML-Doc
```

سپس:

1. یک فایل `index.html` ایجاد کن.
    
2. پوشه `css` ایجاد کن.
    
3. فایل `style.css` را در آن قرار بده.
    
4. فایل HTML را به CSS متصل کن.
    
5. GitHub Pages را از Branch `main` و پوشه Root فعال کن.
    
6. آدرس وب‌سایت را بررسی کن.

### **تمرین 3 - انتشار از پوشه docs**

یک Repository با ساختار زیر ایجاد کن:

```
MyProject/
│
├── README.md
│
└── docs/
    ├── index.html
    └── style.css
```

وظایف:

1. GitHub Pages را فعال کن.
    
2. Branch را روی `main` قرار بده.
    
3. Folder را روی `/docs` تنظیم کن.
    
4. بررسی کن که وب‌سایت به‌درستی نمایش داده شود.

### **تمرین 4 - رفع خطای مسیر**

فرض کن ساختار پروژه این است:

```
HTML-Doc/
│
├── index.html
│
└── css/
    └── style.css
```

اما در فایل HTML از مسیر زیر استفاده شده است:

```
<link rel="stylesheet" href="/css/style.css">
```

توضیح بده:

1. چرا این مسیر ممکن است در Project Site مشکل ایجاد کند؟
    
2. چه تفاوتی بین مسیر نسبی و مطلق وجود دارد؟
    
3. مسیر صحیح پیشنهادی چیست؟
    

### **تمرین 5 - به‌روزرسانی وب‌سایت**

پس از انتشار سایت، عنوان صفحه را تغییر بده.

سپس با Git:

1. تغییرات را بررسی کن.
    
2. فایل را Stage کن.
    
3. Commit بساز.
    
4. تغییرات را Push کن.
    
5. انتشار مجدد را بررسی کن.
    

## **27. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

ساختار:

```
yourusername.github.io/
│
└── index.html
```

محتوای فایل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first GitHub Pages website.</p>
</body>
</html>
```

دستورات:

```
git init
git add .
git commit -m "Create website"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

سپس از Settings > Pages انتشار را فعال می‌کنیم.

### **پاسخ تمرین 2**

ساختار:

```
HTML-Doc/
│
├── index.html
│
└── css/
    └── style.css
```

در فایل HTML:

```
<link rel="stylesheet" href="css/style.css">
```

در تنظیمات GitHub Pages:

```
Source: Deploy from a branch
Branch: main
Folder: / (root)
```

### **پاسخ تمرین 3**

تنظیمات صحیح:

```
Source: Deploy from a branch
Branch: main
Folder: /docs
```

فایل ورودی باید در این مسیر قرار داشته باشد:

```
docs/index.html
```

### **پاسخ تمرین 4**

مسیر:

```
<link rel="stylesheet" href="/css/style.css">
```

از ریشه دامنه شروع می‌شود.

در Project Site ممکن است مرورگر به مسیر اشتباه مراجعه کند.

مسیر پیشنهادی:

```
<link rel="stylesheet" href="css/style.css">
```

این مسیر نسبت به محل فایل HTML محاسبه می‌شود.

### **پاسخ تمرین 5**

```
git status
git add index.html
git commit -m "Update page title"
git push origin main
```

پس از تکمیل Deployment، نسخه جدید وب‌سایت نمایش داده خواهد شد.

## **28. Mini Project - انتشار مستندات HTML-Doc**

پروژه عملی

در این پروژه می‌خواهیم Repository آموزشی `HTML-Doc` را به یک وب‌سایت مستندات تبدیل کنیم.

هدف این است که علاوه بر نگهداری فایل‌های آموزشی در GitHub، کاربران بتوانند مطالب را از طریق یک وب‌سایت مشاهده کنند.

### **مرحله 1 - ساختار پروژه**

ساختار پیشنهادی:

```
HTML-Doc/
│
├── README.md
│
├── docs/
│   │
│   ├── index.html
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   ├── images/
│   │
│   └── lessons/
│       ├── lesson-01.html
│       ├── lesson-02.html
│       └── lesson-03.html
│
└── .gitignore
```

### **مرحله 2 - ساخت صفحه اصلی**

فایل:

```
docs/index.html
```

محتوا:

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Documentation</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>HTML Documentation</h1>
        <p>مستندات آموزشی HTML</p>
    </header>

    <main>
        <section>
            <h2>درس‌های آموزشی</h2>

            <ul>
                <li>
                    <a href="lessons/lesson-01.html">Lesson 01</a>
                </li>

                <li>
                    <a href="lessons/lesson-02.html">Lesson 02</a>
                </li>

                <li>
                    <a href="lessons/lesson-03.html">Lesson 03</a>
                </li>
            </ul>
        </section>
    </main>

    <footer>
        <p>Powered by GitHub Pages</p>
    </footer>
</body>
</html>
```

### **مرحله 3 - ساخت CSS**

فایل:

```
docs/css/style.css
```

محتوا:

```
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 0;
    color: #333;
}

header {
    background-color: #24292f;
    color: white;
    text-align: center;
    padding: 40px 20px;
}

main {
    max-width: 900px;
    margin: 30px auto;
    padding: 25px;
    background-color: white;
    border-radius: 10px;
}

li {
    margin: 15px 0;
}

a {
    color: #0969da;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

footer {
    text-align: center;
    padding: 20px;
}
```

### **مرحله 4 - ساخت یک درس نمونه**

فایل:

```
docs/lessons/lesson-01.html
```

محتوا:

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lesson 01</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <header>
        <h1>Lesson 01</h1>
    </header>

    <main>
        <h2>آشنایی با HTML</h2>

        <p>
            HTML زبان نشانه‌گذاری برای ساختاردهی صفحات وب است.
        </p>

        <a href="../index.html">بازگشت به صفحه اصلی</a>
    </main>
</body>
</html>
```

### **مرحله 5 - انتشار با GitHub Pages**

وارد تنظیمات Repository شو و این مقادیر را انتخاب کن:

```
Source: Deploy from a branch
Branch: main
Folder: /docs
```

سپس Save را انتخاب کن.

### **مرحله 6 - ارسال تغییرات**

```
git add .
git commit -m "Add HTML documentation website"
git push origin main
```

### **مرحله 7 - بررسی نتیجه**

پس از تکمیل انتشار، آدرس سایت را باز کن:

```
https://yourusername.github.io/HTML-Doc/
```

باید صفحه اصلی مستندات و لینک درس‌ها نمایش داده شوند.

هدف پروژه

در پایان باید بتوانی:

- یک Repository را به وب‌سایت تبدیل کنی.
    
- GitHub Pages را فعال کنی.
    
- از پوشه `docs` برای انتشار استفاده کنی.
    
- صفحات HTML را به یکدیگر متصل کنی.
    
- تغییرات را با Git مدیریت کنی.
    
- نسخه جدید وب‌سایت را با Push منتشر کنی.

## **29. سؤالات مرور و مصاحبه**

1. GitHub Pages چیست؟
    
2. تفاوت User Site و Project Site چیست؟
    
3. نام Repository برای User Site باید چه الگویی داشته باشد؟
    
4. فایل ورودی GitHub Pages چیست؟
    
5. تفاوت انتشار از Root و docs چیست؟
    
6. GitHub Pages از چه زبان‌هایی برای ساخت صفحات وب پشتیبانی می‌کند؟
    
7. آیا می‌توان Python Backend را مستقیماً روی GitHub Pages اجرا کرد؟
    
8. تفاوت Deploy from a branch و GitHub Actions چیست؟
    
9. چگونه وب‌سایت را به‌روزرسانی می‌کنیم؟
    
10. Custom Domain چیست؟
    
11. فایل CNAME چه کاربردی دارد؟
    
12. تفاوت HTTP و HTTPS چیست؟
    
13. چرا مسیرهای مطلق ممکن است در Project Site مشکل ایجاد کنند؟
    
14. فایل `.nojekyll` چه کاربردی دارد؟
    
15. چگونه وضعیت Deployment را بررسی می‌کنیم؟
    
16. چگونه GitHub Pages را غیرفعال می‌کنیم؟
    
17. چرا نباید API Key خصوصی را در فایل‌های منتشرشده قرار دهیم؟
    
18. چگونه یک وب‌سایت Full Stack را با استفاده از GitHub Pages میزبانی می‌کنیم؟

## **30. جمع‌بندی فصل**

در این فصل با GitHub Pages آشنا شدیم و یاد گرفتیم چگونه یک Repository را به یک وب‌سایت واقعی تبدیل کنیم.

مهم‌ترین مواردی که یاد گرفتیم:

- GitHub Pages یک سرویس میزبانی وب‌سایت استاتیک است.
    
- برای انتشار می‌توان از User Site یا Project Site استفاده کرد.
    
- فایل ورودی معمولاً `index.html` است.
    
- می‌توان از Root یا پوشه `docs` برای انتشار استفاده کرد.
    
- برای انتشار ساده می‌توان از Branch Publishing استفاده کرد.
    
- برای فرآیندهای Build سفارشی می‌توان از GitHub Actions استفاده کرد.
    
- با Git Push می‌توان وب‌سایت را به‌روزرسانی کرد.
    
- امکان اتصال Custom Domain و فعال‌سازی HTTPS وجود دارد.
    
- GitHub Pages برای اجرای مستقیم Backend مناسب نیست.
    
- برای مدیریت حرفه‌ای انتشار باید ساختار فایل‌ها، مسیرها و وضعیت Deployment را بررسی کنیم.

**مفهوم اصلی این فصل:**

```
Git
 |
 v
Local Repository
 |
 v
GitHub Repository
 |
 v
GitHub Pages
 |
 v
Live Website
```

---