# **فصل 8 - مدیریت Branchها در GitHub (GitHub Branch)**

## **1. مقدمه**

یکی از قابلیت‌های مهم Git و GitHub، امکان ایجاد و مدیریت **Branch** است. Branch به شما اجازه می‌دهد بدون ایجاد تغییر مستقیم در شاخه اصلی پروژه، روی قابلیت جدید، اصلاح خطا یا آزمایش یک ایده کار کنید.

برای مثال، فرض کنید یک Repository به نام `HTML-Doc` دارید و شاخه اصلی آن `main` است. می‌خواهید یک صفحه جدید به جزوه HTML اضافه کنید. به‌جای اینکه مستقیماً فایل‌های `main` را تغییر دهید، می‌توانید یک Branch جدید بسازید:

```
main
 └── feature/new-html-page
```

پس از تکمیل تغییرات، می‌توانید آن‌ها را بررسی کنید و در صورت تأیید، با استفاده از Merge یا Pull Request وارد `main` کنید.

در این فصل، مدیریت Branchها را هم از طریق رابط کاربری GitHub و هم از طریق دستورات Git در ترمینال یاد می‌گیریم.

## **2. Branch چیست؟**

Branch در Git یک اشاره‌گر متحرک به یک Commit است. هر Branch مشخص می‌کند که توسعه پروژه در آن مسیر تا کدام Commit پیش رفته است.

به زبان ساده، Branch یک مسیر مستقل برای توسعه بخشی از پروژه ایجاد می‌کند.

برای مثال:

```
A---B---C  main
         \
          D---E  feature/login
```

در این ساختار:

- `main` شاخه اصلی پروژه است.
    
- `feature/login` شاخه‌ای برای توسعه قابلیت ورود کاربران است.
    
- Commitهای `D` و `E` فقط در مسیر Branch جدید قرار دارند.
    
- تغییرات Branch جدید هنوز وارد `main` نشده‌اند.

**نکته:** Branchها نسخه‌های جداگانه و کاملاً مستقل از Repository نیستند؛ آن‌ها مسیرهای متفاوتی در تاریخچه Commitها ایجاد می‌کنند.

## **3. چرا از Branch استفاده می‌کنیم؟**

استفاده از Branch مزایای زیادی دارد:

|کاربرد|توضیح|
|---|---|
|توسعه قابلیت جدید|ساخت یک Branch جدا برای Feature جدید|
|رفع خطا|اصلاح Bug بدون تغییر مستقیم `main`|
|آزمایش|بررسی ایده‌های جدید بدون به‌هم‌ریختن شاخه اصلی|
|همکاری تیمی|هر توسعه‌دهنده می‌تواند روی Branch جداگانه کار کند|
|Code Review|بررسی تغییرات پیش از ورود به Branch اصلی|
|مدیریت نسخه‌ها|نگهداری مسیرهای جداگانه برای توسعه و انتشار|

### **یک مثال کاربردی**

فرض کنید Repository شما این ساختار را دارد:

```
HTML-Doc/
│
├── README.md
├── HTML/
├── CSS/
└── JavaScript/
```

می‌خواهید بخش CSS را توسعه دهید.

به‌جای انجام مستقیم تغییرات روی `main`، یک Branch جدید ایجاد می‌کنید:

```
feature/css-documentation
```

پس از تکمیل مستندات، تغییرات را با یک Pull Request بررسی و وارد `main` می‌کنید.

## **4. انواع Branch در Git و GitHub**

برای مدیریت درست Branchها باید با انواع آن‌ها آشنا باشید.

### **4.1. Local Branch**

Local Branch شاخه‌ای است که در Repository محلی شما وجود دارد.

برای مشاهده آن‌ها:

```
git branch
```

مثال خروجی:

```
  feature/login
* main
```

علامت `*` نشان‌دهنده Branch فعال است.

### **4.2. Remote Branch**

Remote Branch شاخه‌ای است که روی Repository راه دور، مانند GitHub، قرار دارد.

برای مثال:

```
origin/main
origin/feature/login
```

در اینجا `origin` نام Remote و `main` یا `feature/login` نام Branch است.

### **4.3. Remote-tracking Branch**

Remote-tracking Branch نسخه‌ای محلی از وضعیت شناخته‌شده Branch راه دور است.

برای مثال:

```
origin/main
```

این مرجع نشان می‌دهد Git در آخرین Fetch چه وضعیتی از Branch `main` در Remote به دست آورده است.

**نکته مهم:** `origin/main` همان Branch واقعی روی GitHub نیست؛ بلکه یک مرجع محلی برای دنبال‌کردن وضعیت آن است. برای به‌روزرسانی اطلاعات آن از `git fetch` استفاده می‌کنیم.

GitHub+1

### **تفاوت این 3 نوع**

|نوع|محل نگهداری|مثال|
|---|---|---|
|Local Branch|Repository محلی|`main`|
|Remote Branch|Repository راه دور|Branch واقعی `main` در GitHub|
|Remote-tracking Branch|Repository محلی|`origin/main`|

## **5. ساخت Branch در GitHub**

در GitHub می‌توانید بدون استفاده از ترمینال یک Branch جدید ایجاد کنید.

### **مراحل ساخت Branch**

1. وارد GitHub شوید.
    
2. Repository موردنظر را باز کنید.
    
3. روی منوی انتخاب Branch که معمولاً نام `main` را نمایش می‌دهد کلیک کنید.
    
4. نام Branch جدید را وارد کنید.
    
5. گزینه Create branch را انتخاب کنید.

برای مثال:

```
feature/html-semantic-tags
```

پس از ساخت Branch، GitHub معمولاً شما را به Branch جدید منتقل می‌کند و نام آن در منوی Branch نمایش داده می‌شود.

[Creating and deleting branches within your repository - GitHub Docs](https://images.openai.com/static-rsc-4/IL9TbBe7TPYPW8tYjusIZvCJeI54CVdUBn2_5K9XVV2xHxhj5yFjfghcrgrRWY6EcJdC5iZsk4UEDA3uyQAn5Mq4Jq9MYprvOZsSLIhBG00-hxBcQ50Q8GJ2_xhd-Q-Xg4QJiwq1suKnqqcKLnzI7P_YlHA8pli7IJ1gc_gy_bo?purpose=inline)

[Git and GitHub Working Practices: Feature Branch Model](https://images.openai.com/static-rsc-4/2Kc9O3t64RyMQIf6icmHUUVkR3-xIEbgmcHKBIb_A-g6fJexGvQ44YvdFS1di-DqWKJ7bABOblI_Z1iAoJj8ZWBBCKnhz7oP7uGuakbn1FXDItfHkcQuQtfyjs2z8nZfDrI52KxhJy-Y_OqY7EoGdIkyvHH8dtwelij1Mnt-R9w?purpose=inline)

[Branch | Guide to Git for Students](https://images.openai.com/static-rsc-4/XQ8EnNOja7XtCq2o3pKtkON4hg7K3ehtSj8l8Jtk9j-lyMzEa34tFVaIEwVOFVYQse6wN8sVTZ0fnR8TdPe3MwU4sIawEgm50h8_vuufrB59HOQfWm5_GWFNxCKhccAGBV8DP7E6gaFnOkC6GFDRU0vMGXnueCc_9RvMP1e15Tg?purpose=inline)

4

### **نکات نام‌گذاری**

نام Branch باید هدف آن را مشخص کند.

نام‌های مناسب:

```
feature/login
feature/html-documentation
fix/navbar-responsive
docs/readme-update
refactor/user-service
```

نام‌های نامناسب:

```
test
new
branch1
my-work
```

## **6. ویرایش فایل‌ها در Branch جدید GitHub**

پس از ساخت Branch، می‌توانید فایل‌های Repository را مستقیماً در GitHub ویرایش کنید.

### **مراحل**

1. Branch جدید را فعال کنید.
    
2. فایل موردنظر را باز کنید.
    
3. گزینه Edit را انتخاب کنید.
    
4. تغییرات خود را انجام دهید.
    
5. در صورت نیاز از Preview changes برای بررسی تغییرات استفاده کنید.
    
6. گزینه Commit changes را انتخاب کنید.

برای مثال، فرض کنید فایل `index.html` را ویرایش کرده‌اید.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Documentation</title>
</head>
<body>
    <h1>HTML Documentation</h1>
    <p>Welcome to HTML-Doc.</p>
</body>
</html>
```

پس از ویرایش، می‌توانید تغییرات را در همان Branch Commit کنید.

**نکته:** Commit کردن در Branch جدید، به‌صورت خودکار تغییرات را وارد `main` نمی‌کند. این تغییرات در تاریخچه همان Branch باقی می‌مانند تا زمانی که آن‌ها را Merge کنید.

## **7. مشاهده Branchها در GitHub**

برای مشاهده Branchهای یک Repository در GitHub:

1. وارد Repository شوید.
    
2. روی منوی Branch کلیک کنید.
    
3. فهرست Branchهای موجود را مشاهده کنید.
    
4. برای مشاهده اطلاعات بیشتر، می‌توانید وارد صفحه Branches شوید.

[5. Merging Remote Branches — Reproducible Research for Teams with GitHub](https://images.openai.com/static-rsc-4/Fpc1-P0xNru-s5ifurSXE9fZk1LmQ7xB4HDAeovxd1MiaqrxS1XLWmXlend0xnDAzEXnBD7MNlRo_5LbKEqlk94larEc5vEazGZ9SMpWdGIMGcj9y-UFIfUofcQeId6i-tJCGAlJaLCWGYT1wkZhakM4xvuvDqZQTaMyyLiotOM?purpose=inline)

[Git and GitHub Working Practices: Feature Branch Model](https://images.openai.com/static-rsc-4/2Kc9O3t64RyMQIf6icmHUUVkR3-xIEbgmcHKBIb_A-g6fJexGvQ44YvdFS1di-DqWKJ7bABOblI_Z1iAoJj8ZWBBCKnhz7oP7uGuakbn1FXDItfHkcQuQtfyjs2z8nZfDrI52KxhJy-Y_OqY7EoGdIkyvHH8dtwelij1Mnt-R9w?purpose=inline)

[Loop Development - LoopDocs](https://images.openai.com/static-rsc-4/AW756rO4CrD3S9qmGReffHcE9bO5SFMY6oMtq54r9prJwMI3Qpa9Zk3f92lpmyZT-e0v4fUcLbyo89k_573U2KRiUjbFgNgMuRjv7-iC-zOVhbjH956o6qqticR-7Eyz1n_nwelaTQCcfy87vVqkFH1NbWzxXUOINM2m2fmWt8E?purpose=inline)

## **8. مشاهده Branchها در ترمینال**

Git دستورات مختلفی برای مشاهده Branchها در اختیار شما قرار می‌دهد.

### **8.1. مشاهده Local Branchها**

```
git branch
```

این دستور فقط Branchهای محلی را نمایش می‌دهد.

### **8.2. مشاهده Remote-tracking Branchها**

```
git branch -r
```

مثال خروجی:

```
origin/main
origin/feature/login
origin/feature/css-documentation
```

### **8.3. مشاهده تمام Branchها**

```
git branch -a
```

مثال خروجی:

```
* main
  feature/login

  remotes/origin/main
  remotes/origin/feature/login
  remotes/origin/feature/css-documentation
```

### **8.4. مشاهده اطلاعات بیشتر**

```
git branch -vv
```

این دستور علاوه بر نام Branchها، Commit آخر و اطلاعات Upstream را نیز نمایش می‌دهد.

### **8.5. مشاهده Branch فعال**

```
git branch --show-current
```

مثلاً:

```
main
```

این دستور نام Branch فعلی را نمایش می‌دهد.

## **9. جابه‌جایی بین Branchها در GitHub**

در رابط کاربری GitHub، برای جابه‌جایی بین Branchها کافی است:

1. وارد Repository شوید.
    
2. منوی Branch را باز کنید.
    
3. Branch موردنظر را انتخاب کنید.

با انتخاب Branch جدید، GitHub فایل‌ها و محتوای مربوط به همان Branch را نمایش می‌دهد.

## **10. جابه‌جایی بین Branchها در Git**

برای تغییر Branch فعال در Repository محلی از دستور زیر استفاده می‌کنیم:

```
git switch branch-name
```

مثال:

```
git switch main
```

یا:

```
git switch feature/login
```

پس از اجرای دستور، Working Directory و وضعیت فایل‌ها متناسب با Branch انتخاب‌شده به‌روزرسانی می‌شود.

### **دستور قدیمی‌تر: git checkout**

در نسخه‌های قدیمی‌تر Git معمولاً از `checkout` برای جابه‌جایی Branch استفاده می‌شد:

```
git checkout main
```

امروزه استفاده از `git switch` برای جابه‌جایی Branch خواناتر است؛ زیرا وظیفه آن مشخصاً تغییر Branch است.

### **تفاوت switch و checkout**

|دستور|کاربرد|
|---|---|
|`git switch main`|جابه‌جایی به Branch اصلی|
|`git switch -c feature/login`|ساخت و فعال‌کردن Branch جدید|
|`git checkout main`|جابه‌جایی به Branch|
|`git checkout -b feature/login`|ساخت و فعال‌کردن Branch جدید|

دستور `checkout` همچنان کاربرد دارد، اما `switch` و `restore` وظایف آن را به شکل مشخص‌تری تقسیم کرده‌اند.

git-switch Documentation+1

## **11. ساخت Branch از طریق ترمینال**

برای ساخت یک Branch جدید از دستور زیر استفاده می‌کنیم:

```
git branch branch-name
```

مثال:

```
git branch feature/javascript-documentation
```

این دستور Branch را ایجاد می‌کند، اما شما را به آن منتقل نمی‌کند.

برای مشاهده Branchها:

```
git branch
```

خروجی:

```
  feature/javascript-documentation
* main
```

### **ساخت و جابه‌جایی هم‌زمان**

برای ساخت Branch و فعال‌کردن آن به‌صورت هم‌زمان:

```
git switch -c feature/javascript-documentation
```

این دستور معادل اجرای دو دستور زیر است:

```
git branch feature/javascript-documentation
git switch feature/javascript-documentation
```

### **ساخت Branch از یک نقطه مشخص**

به‌صورت پیش‌فرض Branch جدید از Commit فعلی ساخته می‌شود.

اما می‌توانید نقطه شروع را مشخص کنید:

```
git branch new-branch start-point
```

مثال:

```
git branch feature/new-page main
```

در این مثال Branch جدید از وضعیت `main` ساخته می‌شود.

برای ساخت و فعال‌کردن Branch از یک نقطه مشخص:

```
git switch -c feature/new-page main
```

## **12. دریافت Branch ساخته‌شده در GitHub**

یکی از سناریوهای بسیار مهم این است که یک Branch را در GitHub بسازید، اما آن Branch هنوز در Repository محلی شما وجود نداشته باشد.

برای مثال:

در GitHub یک Branch با نام زیر ساخته‌اید:

```
feature/html-skeleton
```

اما در Repository محلی فقط این Branchها را دارید:

```
main
```

در این شرایط باید اطلاعات Remote را دریافت کنید.

### **مرحله اول: دریافت اطلاعات Remote**

```
git fetch origin
```

این دستور اطلاعات جدید Repository راه دور را دریافت می‌کند، اما Branch محلی شما را تغییر نمی‌دهد.

### **مرحله دوم: مشاهده Branchهای موجود**

```
git branch -a
```

خروجی احتمالی:

```
* main
  remotes/origin/main
  remotes/origin/feature/html-skeleton
```

اکنون می‌دانیم Branch جدید در GitHub وجود دارد.

### **مرحله سوم: ساخت Local Branch از Remote Branch**

از دستور زیر استفاده کنید:

```
git switch --track origin/feature/html-skeleton
```

این دستور:

- یک Local Branch با نام `feature/html-skeleton` ایجاد می‌کند.
    
- آن را فعال می‌کند.
    
- آن را به `origin/feature/html-skeleton` متصل می‌کند.
    
- Upstream را تنظیم می‌کند.

پس از اجرای دستور، می‌توانید وضعیت را بررسی کنید:

```
git branch -vv
```

خروجی احتمالی:

```
* feature/html-skeleton abc1234 [origin/feature/html-skeleton] Add HTML skeleton
  main                  def5678 [origin/main] Initial commit
```

### **روش کوتاه‌تر**

اگر نام Local Branch و Remote Branch یکسان باشد، Git معمولاً می‌تواند Branch راه دور را تشخیص دهد:

```
git switch feature/html-skeleton
```

اگر Git فقط یک Branch راه دور با این نام پیدا کند، ممکن است Local Branch را به‌صورت خودکار ایجاد و به Upstream متصل کند.

با این حال، برای آموزش و کنترل دقیق‌تر، استفاده از `--track` واضح‌تر است.

git-switch Documentation+1

## **13. مفهوم Upstream Branch**

Upstream Branch شاخه‌ای است که Local Branch شما آن را دنبال می‌کند.

برای مثال:

```
Local Branch:
feature/login

Upstream:
origin/feature/login
```

با تنظیم Upstream، Git می‌داند که برای Pull و Push معمولاً باید با کدام Branch راه دور ارتباط برقرار کند.

### **تنظیم Upstream هنگام Push**

```
git push -u origin feature/login
```

گزینه `-u` همان `--set-upstream` است.

### **تنظیم Upstream برای Branch موجود**

```
git branch --set-upstream-to=origin/feature/login feature/login
```

### **حذف تنظیم Upstream**

```
git branch --unset-upstream feature/login
```

### **مشاهده Upstream**

```
git branch -vv
```

این دستور اطلاعات ارتباط Branchهای محلی با Upstream آن‌ها را نمایش می‌دهد.

## **14. حذف Branch در GitHub**

اگر Branch دیگر موردنیاز نباشد، می‌توانید آن را از GitHub حذف کنید.

### **روش گرافیکی**

1. وارد Repository شوید.
    
2. صفحه Branches را باز کنید.
    
3. Branch موردنظر را پیدا کنید.
    
4. روی آیکون حذف (سطل زباله) کلیک کنید.

[Merging changes and contributing to the project — Introduction to version control with Git documentation](https://images.openai.com/static-rsc-4/ggUa_Ze2I2iY4JDwsmo0MmFQtTd1ikY2jILgZZYBUPhKyvEu5KIBid56YQV236ldwxNQRveQY2olFeCDD5_MZxZ-W03yT3vLRS23Rv_AS2L6IJI_3S5rvT_PNJr_GVA67Q7ep--LwynISWq1vyW31rvKAoJBykZ6kbPOPpPdbCU?purpose=inline)

[mmesiti.github.io](https://mmesiti.github.io/git-intro/merging/?utm_source=chatgpt.com)

**نکته:** Branchهای محافظت‌شده ممکن است اجازه حذف نداشته باشند. همچنین حذف Branch ممکن است برای اعضای تیمی که هنوز به آن نیاز دارند مشکل ایجاد کند.

## **15. حذف Local Branch در Git**

برای حذف یک Branch محلی از دستور زیر استفاده می‌کنیم:

```
git branch -d branch-name
```

مثال:

```
git branch -d feature/login
```

گزینه `-d` به Git اجازه می‌دهد Branch را در صورتی حذف کند که تغییرات آن به‌اندازه کافی Merge شده باشند.

اگر Branch هنوز Merge نشده باشد، Git معمولاً از حذف آن جلوگیری می‌کند.

### **حذف اجباری Branch**

```
git branch -D feature/login
```

گزینه `-D` معادل حذف اجباری است.

**هشدار:** اگر Branch هنوز Merge نشده باشد، حذف اجباری ممکن است باعث شود دسترسی آسان به Commitهای آن از بین برود. قبل از استفاده از آن مطمئن شوید که تغییرات موردنیاز را از دست نمی‌دهید.

git-branch Documentation

### **تفاوت -d و -D**

|دستور|عملکرد|
|---|---|
|`git branch -d branch-name`|حذف مشروط Branch|
|`git branch -D branch-name`|حذف اجباری Branch|

## **16. حذف Remote Branch**

برای حذف Branch از Repository راه دور مانند GitHub از دستور زیر استفاده می‌کنیم:

```
git push origin --delete branch-name
```

مثال:

```
git push origin --delete feature/login
```

این دستور Branch راه دور را حذف می‌کند.

### **تفاوت حذف Local و Remote Branch**

|عملیات|دستور|
|---|---|
|حذف Local Branch|`git branch -d feature/login`|
|حذف اجباری Local Branch|`git branch -D feature/login`|
|حذف Remote Branch|`git push origin --delete feature/login`|

**نکته مهم:** حذف Remote Branch به‌صورت خودکار Local Branch را حذف نمی‌کند.

برای مثال، پس از حذف `feature/login` از GitHub ممکن است همچنان این Branch را در Repository محلی داشته باشید:

```
feature/login
```

### **پاک‌سازی Remote-tracking Branchهای قدیمی**

پس از حذف Branch از GitHub، برای پاک‌کردن مراجع قدیمی در Repository محلی از دستور زیر استفاده کنید:

```
git fetch --prune
```

یا:

```
git remote prune origin
```

این دستورات مراجع Remote-tracking مربوط به Branchهای حذف‌شده را پاک می‌کنند؛ Local Branchهای شما را حذف نمی‌کنند.

## **17. تغییر نام Branch**

گاهی نام Branch مناسب نیست و می‌خواهیم آن را تغییر دهیم.

برای تغییر نام Local Branch از دستور زیر استفاده می‌کنیم:

```
git branch -m old-name new-name
```

مثال:

```
git branch -m feature/login feature/user-login
```

اکنون نام Branch از `feature/login` به `feature/user-login` تغییر کرده است.

### **تغییر نام Branch فعال**

اگر در همان Branch قرار دارید، می‌توانید فقط نام جدید را مشخص کنید:

```
git branch -m feature/user-login
```

### **تغییر نام Branch در GitHub**

GitHub امکان تغییر نام Branch را از طریق صفحه Branches فراهم می‌کند.

مراحل کلی:

1. وارد Repository شوید.
    
2. صفحه Branches را باز کنید.
    
3. Branch موردنظر را پیدا کنید.
    
4. گزینه Rename branch را انتخاب کنید.
    
5. نام جدید را وارد کنید.
    
6. تغییر نام را تأیید کنید.

[repository - git: how to rename a branch (both local and remote)? - Stack Overflow](https://images.openai.com/static-rsc-4/AAnGoXIRw1NXS3O9FAXLXnOrfgYpUzYse0T482cx7Ih5LFnsc3PYcUXn_EIbTEMvt-YvQujFzi8cRvqYrb-ZEttxRTd7pV1UDKrdYJvdc8jnfyUGsmeXJ9ejN3InSEDqIv6-YOPTI5PXHjrVKlv_tan0IaPSxDyWtRF5Thl2udo?purpose=inline)

[stackoverflow.com](https://stackoverflow.com/questions/30590083/git-how-to-rename-a-branch-both-local-and-remote?utm_source=chatgpt.com)

### **نکته مهم درباره تغییر نام در GitHub**

تغییر نام Branch در GitHub به این معنی نیست که تمام Repositoryهای محلی هم خودکار به‌روزرسانی می‌شوند.

پس از تغییر نام Branch راه دور، همکاران باید تنظیمات Local خود را نیز به‌روزرسانی کنند.

برای مثال:

```
git branch -m old-name new-name
git fetch origin
git branch -u origin/new-name new-name
```

در صورت نیاز، مرجع پیش‌فرض Remote را نیز به‌روزرسانی کنید:

```
git remote set-head origin -a
```

و برای پاک‌کردن مراجع قدیمی:

```
git remote prune origin
```

تغییر نام Branch در GitHub می‌تواند روی Pull Requestها، تنظیمات Branch Protection و ابزارهای وابسته نیز اثر بگذارد. برای همین بهتر است تغییر نام Branchهای مهم با هماهنگی اعضای تیم انجام شود.

GitHub Docs

## **18. Merge کردن Branchها**

پس از تکمیل کار روی یک Branch، معمولاً می‌خواهیم تغییرات آن را وارد Branch اصلی کنیم.

این عملیات Merge نام دارد.

فرض کنید ساختار Repository شما به شکل زیر است:

```
A---B---C  main
         \
          D---E  feature/login
```

می‌خواهیم تغییرات `feature/login` را وارد `main` کنیم.

### **روش اول: Merge از طریق GitHub**

روش رایج در پروژه‌های تیمی استفاده از Pull Request است.

مراحل:

1. وارد Repository شوید.
    
2. Branch مربوط به Feature را انتخاب کنید.
    
3. گزینه Compare & Pull Request را انتخاب کنید.
    
4. توضیحات تغییرات را بنویسید.
    
5. Pull Request را ایجاد کنید.
    
6. تغییرات را بررسی کنید.
    
7. در صورت تأیید، Merge را انجام دهید.

[How to publish a design history post using the GitHub website - Becoming a teacher design history - Department for Education](https://images.openai.com/static-rsc-4/fF_9uEn7Lo2j6-DTCXKIL3P8bikm4hIoU91R-7ihZc586Q3UNIg1193KJKAcIOuvVnqNwSfqtpDU39T4vGLfcAd8dIqI6vARB1_7bugn19-UqyY2atcNCoCRkQK8sZoqyzCE-QWf32l7Y-xoCpK4AXRcQkg98gcl6aTl8PEGXvo?purpose=inline)

[Creating a Github Bot to Automatically Verify Snapshot Usage in a Pull Request | by Diego Rodrigues | Marionete | Medium](https://images.openai.com/static-rsc-4/rf3mP9dqlSY2SZymLJZLUwCizzGlmfcoqkrvD403lsNVOs-agx9HX7Nqp6se79VLeJohEqFIz1-I56oycQ9CEAkJM7F8MM1ja5yQ-6RJ3jljJmmvma1r9M2ZcMIQX1SJCfBqhhzMSX52duZ31JuiYmmrPlTEOcF1UmsmRoYStF4?purpose=inline)

[Cara Merge Menggunakan GitHub – SkillPlus](https://images.openai.com/static-rsc-4/-A28x5fn13OdLlXKUillTa-3CabSf4LcpseerpO-OLD2uGc69Vurlqge2IQX3hGmme2z7RnEIJREXXRoHJ0wv9uXx5jtL7ojRogs2ipCOqyG1pkrPDFwPSmSB7VVMaLGlaVQUAM7huTIJM-zBDWx5Do59E7JNVT_kgzDbN9Z1dg?purpose=inline)

6

### **روش دوم: Merge از طریق ترمینال**

ابتدا باید به Branch مقصد برویم:

```
git switch main
```

سپس Branch موردنظر را Merge کنیم:

```
git merge feature/login
```

در این مثال، تغییرات `feature/login` وارد `main` می‌شوند.

**نکته:** دستور Merge تغییرات Branch مشخص‌شده را در Branch فعال ادغام می‌کند. بنابراین قبل از اجرای آن، با `git branch --show-current` مطمئن شوید در Branch مقصد هستید.

W3Schools+1

## **19. Protected Branches**

Protected Branch به Branchای گفته می‌شود که برای محافظت از قسمت‌های مهم پروژه، محدودیت‌هایی روی آن اعمال شده است.

برای مثال:

```
main
```

معمولاً Branch اصلی پروژه است و ممکن است محافظت شود.

### **چرا Branch را محافظت می‌کنیم؟**

برای جلوگیری از:

- حذف تصادفی Branch اصلی
    
- ارسال تغییرات تأییدنشده
    
- Force Push ناخواسته
    
- ورود کد ناسالم به پروژه
    
- تغییر مستقیم کد بدون بررسی

### **محدودیت‌های متداول**

بسته به تنظیمات Repository، ممکن است موارد زیر فعال باشند:

|محدودیت|توضیح|
|---|---|
|Require a pull request|تغییرات باید از طریق Pull Request وارد شوند|
|Require approvals|نیاز به تأیید اعضای تیم|
|Require status checks|اجرای موفق تست‌ها و بررسی‌های خودکار|
|Restrict who can push|محدودکردن افراد مجاز به Push|
|Block force pushes|جلوگیری از Force Push|
|Prevent deletion|جلوگیری از حذف Branch|

GitHub برای Branchهای محافظت‌شده محدودیت‌های متفاوتی ارائه می‌کند و تنظیمات دقیق به دسترسی و قوانین Repository بستگی دارد.

GitHub Docs

### **Best Practice**

در پروژه‌های واقعی بهتر است:

- Branch اصلی مانند `main` محافظت شود.
    
- توسعه قابلیت‌ها در Branchهای جدا انجام شود.
    
- تغییرات مهم از طریق Pull Request وارد `main` شوند.
    
- تست‌های پروژه پیش از Merge اجرا شوند.
    
- دسترسی Push مستقیم به Branch اصلی محدود باشد.

## **20. یک Workflow کامل برای مدیریت Branchها**

اکنون تمام مطالب را در قالب یک سناریوی واقعی اجرا می‌کنیم.

فرض کنید Repository محلی شما به GitHub متصل است و می‌خواهید قابلیت جدیدی به پروژه اضافه کنید.

### **مرحله اول: دریافت آخرین تغییرات**

```
git switch main
git pull origin main
```

### **مرحله دوم: ساخت Branch جدید**

```
git switch -c feature/html-semantic-elements
```

### **مرحله سوم: انجام تغییرات**

فایل‌های موردنیاز را ویرایش کنید.

### **مرحله چهارم: بررسی وضعیت**

```
git status
```

### **مرحله پنجم: Stage کردن تغییرات**

```
git add .
```

### **مرحله ششم: Commit کردن**

```
git commit -m "Add semantic HTML documentation"
```

### **مرحله هفتم: ارسال Branch به GitHub**

```
git push -u origin feature/html-semantic-elements
```

### **مرحله هشتم: ایجاد Pull Request**

در GitHub یک Pull Request از Branch زیر:

```
feature/html-semantic-elements
```

به Branch زیر ایجاد کنید:

```
main
```

### **مرحله نهم: Merge کردن**

پس از بررسی تغییرات، Pull Request را Merge کنید.

### **مرحله دهم: بازگشت به main و دریافت تغییرات**

```
git switch main
git pull origin main
```

### **مرحله یازدهم: حذف Branch محلی**

```
git branch -d feature/html-semantic-elements
```

اگر Branch از GitHub نیز حذف نشده باشد، می‌توانید آن را از طریق GitHub یا دستور زیر حذف کنید:

```
git push origin --delete feature/html-semantic-elements
```

این Workflow یکی از روش‌های رایج توسعه قابلیت‌های جدید در پروژه‌های GitHub است.

## **21. اشتباهات رایج هنگام مدیریت Branch**

### **اشتباه 1: ویرایش مستقیم main**

اگر چند قابلیت مختلف را مستقیماً روی `main` توسعه دهید، مدیریت تغییرات دشوار می‌شود.

**راه‌حل:** برای هر قابلیت یا اصلاح مهم، Branch جداگانه بسازید.

### **اشتباه 2: تصور اینکه git branch تمام Branchها را نمایش می‌دهد**

```
git branch
```

این دستور فقط Local Branchها را نمایش می‌دهد.

برای مشاهده Remote Branchها:

```
git branch -r
```

برای مشاهده هر دو:

```
git branch -a
```

### **اشتباه 3: تصور اینکه git fetch یک Branch محلی ایجاد می‌کند**

```
git fetch origin
```

این دستور اطلاعات Remote را دریافت می‌کند، اما لزوماً Local Branch جدیدی نمی‌سازد.

برای ساخت Local Branch:

```
git switch --track origin/feature/login
```

### **اشتباه 4: حذف Branch فعال**

نمی‌توانید Branchای را که در حال حاضر روی آن قرار دارید، مستقیماً با `git branch -d` حذف کنید.

ابتدا به Branch دیگری بروید:

```
git switch main
```

سپس:

```
git branch -d feature/login
```

### **اشتباه 5: اشتباه گرفتن حذف Local و Remote**

```
git branch -d feature/login
```

فقط Local Branch را حذف می‌کند.

اما:

```
git push origin --delete feature/login
```

Branch راه دور را حذف می‌کند.

### **اشتباه 6: استفاده غیرضروری از Force Delete**

```
git branch -D feature/login
```

ممکن است Branch دارای تغییرات Merge نشده را حذف کند.

قبل از استفاده، وضعیت آن را بررسی کنید:

```
git log main..feature/login
```

این دستور Commitهایی را نشان می‌دهد که در `main` وجود ندارند، اما در `feature/login` وجود دارند.

### **اشتباه 7: فراموش کردن Upstream**

اگر Branch جدید را Push کنید ولی Upstream آن تنظیم نشده باشد، ممکن است دستورات ساده `git push` و `git pull` بدون مشخص‌کردن Remote و Branch قابل استفاده نباشند.

راه‌حل:

```
git push -u origin feature/login
```

## **22. Best Practices برای مدیریت Branch**

|توصیه|دلیل|
|---|---|
|برای هر Feature یک Branch بسازید|جداسازی قابلیت‌ها|
|نام Branch را توصیفی انتخاب کنید|شناسایی سریع هدف|
|Branchهای کوتاه‌عمر داشته باشید|کاهش پیچیدگی Merge|
|قبل از شروع کار Pull بگیرید|جلوگیری از کار روی نسخه قدیمی|
|از Pull Request استفاده کنید|بررسی کیفیت تغییرات|
|Branch اصلی را محافظت کنید|جلوگیری از تغییرات ناخواسته|
|Branchهای قدیمی را حذف کنید|مرتب نگه‌داشتن Repository|
|قبل از حذف، وضعیت Merge را بررسی کنید|جلوگیری از ازدست‌رفتن تغییرات|
|از Force Push روی Branch مشترک خودداری کنید|جلوگیری از اختلال در کار تیم|
|به‌صورت منظم Fetch کنید|به‌روز نگه‌داشتن اطلاعات Remote|

### **استاندارد پیشنهادی برای نام‌گذاری Branch**

می‌توانید از Prefixهای زیر استفاده کنید:

|Prefix|کاربرد|مثال|
|---|---|---|
|`feature/`|قابلیت جدید|`feature/user-login`|
|`fix/`|رفع خطا|`fix/navbar-bug`|
|`docs/`|مستندات|`docs/html-guide`|
|`refactor/`|بازنویسی کد|`refactor/database`|
|`test/`|تست|`test/login-validation`|
|`release/`|آماده‌سازی انتشار|`release/v1.0`|
|`hotfix/`|اصلاح فوری|`hotfix/security-issue`|

این Prefixها قراردادهای نام‌گذاری هستند و Git آن‌ها را به‌عنوان دستور یا نوع خاصی از Branch تفسیر نمی‌کند.

## **23. جدول مرجع دستورات Branch**

|دستور|کاربرد|
|---|---|
|`git branch`|نمایش Local Branchها|
|`git branch -r`|نمایش Remote-tracking Branchها|
|`git branch -a`|نمایش تمام Branchها|
|`git branch -vv`|نمایش Branchها همراه Upstream|
|`git branch --show-current`|نمایش Branch فعال|
|`git branch name`|ساخت Branch|
|`git switch name`|جابه‌جایی Branch|
|`git switch -c name`|ساخت و فعال‌کردن Branch|
|`git switch --track origin/name`|دریافت و دنبال‌کردن Remote Branch|
|`git branch -d name`|حذف مشروط Local Branch|
|`git branch -D name`|حذف اجباری Local Branch|
|`git branch -m old new`|تغییر نام Local Branch|
|`git branch -u origin/name`|تنظیم Upstream برای Branch فعال|
|`git branch --unset-upstream`|حذف تنظیم Upstream|
|`git fetch origin`|دریافت اطلاعات Remote|
|`git fetch --prune`|دریافت اطلاعات و پاک‌سازی مراجع حذف‌شده|
|`git push -u origin name`|ارسال Branch و تنظیم Upstream|
|`git push origin --delete name`|حذف Remote Branch|
|`git merge name`|Merge کردن Branch|
|`git remote prune origin`|پاک‌سازی Remote-tracking Branchهای قدیمی|

## **24. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Branch|شاخه توسعه|
|Main Branch|شاخه اصلی|
|Local Branch|شاخه محلی|
|Remote Branch|شاخه راه دور|
|Remote-tracking Branch|مرجع محلی دنبال‌کننده Branch راه دور|
|Upstream|شاخه‌ای که Local Branch دنبال می‌کند|
|Tracking|دنبال‌کردن وضعیت یک Branch دیگر|
|Merge|ادغام تغییرات|
|Pull Request|درخواست بررسی و ادغام تغییرات|
|Protected Branch|شاخه محافظت‌شده|
|Feature Branch|شاخه توسعه قابلیت جدید|
|Branch Naming|استاندارد نام‌گذاری شاخه‌ها|
|Fast-forward|ادغام بدون ایجاد Merge Commit جدید|
|Merge Conflict|تعارض هنگام ادغام|
|Prune|پاک‌سازی مراجع قدیمی|
|Force Delete|حذف اجباری|
|Working Tree|فایل‌های در حال کار Repository|

## **25. تمرین‌های فصل**

Beginner

**تمرین 1 - مشاهده Branchها**

در یک Repository دستورات زیر را اجرا کنید:

```
git branch
git branch -r
git branch -a
git branch --show-current
```

هدف: تفاوت Local و Remote Branchها را مشاهده کنید.

Beginner

**تمرین 2 - ساخت Branch**

یک Branch با نام زیر ایجاد کنید:

```
feature/html-basics
```

سپس آن را فعال کنید.

Intermediate

**تمرین 3 - تغییر نام**

نام Branch زیر را تغییر دهید:

```
feature/html-basics
```

به:

```
docs/html-basics
```

Intermediate

**تمرین 4 - دریافت Remote Branch**

در GitHub یک Branch با نام زیر بسازید:

```
feature/css-guide
```

سپس با دستورات Git آن را در Repository محلی دریافت و فعال کنید.

Intermediate

**تمرین 5 - حذف Branch**

یک Branch آزمایشی ایجاد کنید و سپس آن را:

- از Repository محلی حذف کنید.
    
- از GitHub حذف کنید.
    
- مراجع قدیمی Remote را پاک‌سازی کنید.

Advanced

**تمرین 6 - Workflow کامل**

یک Branch جدید برای توسعه قابلیت زیر ایجاد کنید:

```
feature/javascript-guide
```

سپس:

1. یک فایل جدید ایجاد کنید.
    
2. تغییرات را Commit کنید.
    
3. Branch را به GitHub Push کنید.
    
4. یک Pull Request بسازید.
    
5. آن را Merge کنید.
    
6. Branch اضافی را حذف کنید.

## **26. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git branch
git branch -r
git branch -a
git branch --show-current
```

### **پاسخ تمرین 2**

```
git switch -c feature/html-basics
```

### **پاسخ تمرین 3**

```
git branch -m feature/html-basics docs/html-basics
```

### **پاسخ تمرین 4**

```
git fetch origin
git branch -a
git switch --track origin/feature/css-guide
```

### **پاسخ تمرین 5**

```
git switch main
git branch -d feature/test
git push origin --delete feature/test
git fetch --prune
```

در این مثال فرض شده Branch موردنظر قبلاً Merge شده و نام آن `feature/test` است.

### **پاسخ تمرین 6**

```
git switch main
git pull origin main

git switch -c feature/javascript-guide

touch javascript.md

git add javascript.md
git commit -m "Add JavaScript guide"

git push -u origin feature/javascript-guide
```

سپس در GitHub یک Pull Request از `feature/javascript-guide` به `main` بسازید و پس از بررسی، آن را Merge کنید.

در پایان:

```
git switch main
git pull origin main

git branch -d feature/javascript-guide
git push origin --delete feature/javascript-guide

git fetch --prune
```

## **27. Mini Project - مدیریت Branchهای Repository به نام HTML-Doc**

در این پروژه می‌خواهیم یک Workflow واقعی برای توسعه Repository آموزشی خود بسازیم.

### **وضعیت اولیه**

فرض کنید Repository شما به شکل زیر است:

```
HTML-Doc/
│
├── README.md
│
├── HTML/
│   ├── index.md
│   └── elements.md
│
├── CSS/
│   └── index.md
│
└── JavaScript/
    └── index.md
```

Branch اصلی:

```
main
```

### **مرحله اول: ایجاد Branch برای HTML**

```
git switch main
git pull origin main

git switch -c docs/html
```

### **مرحله دوم: ایجاد فایل جدید**

```
touch HTML/forms.md
```

محتوای فایل را بنویسید و ذخیره کنید.

### **مرحله سوم: Commit**

```
git add HTML/forms.md
git commit -m "Add HTML forms documentation"
```

### **مرحله چهارم: Push**

```
git push -u origin docs/html
```

### **مرحله پنجم: ایجاد Pull Request**

در GitHub یک Pull Request ایجاد کنید:

```
Base: main
Compare: docs/html
```

### **مرحله ششم: Merge**

پس از بررسی، تغییرات را Merge کنید.

### **مرحله هفتم: توسعه CSS**

```
git switch main
git pull origin main

git switch -c docs/css
```

یک فایل جدید ایجاد کنید:

```
touch CSS/selectors.md
```

سپس:

```
git add CSS/selectors.md
git commit -m "Add CSS selectors documentation"
git push -u origin docs/css
```

برای این Branch نیز Pull Request بسازید و پس از تأیید Merge کنید.

### **نتیجه نهایی**

در پایان، Repository شما دارای مستندات جدید است و تاریخچه توسعه آن نیز به‌صورت منظم ثبت شده است.

این روش برای توسعه تدریجی یک Repository آموزشی و مستنداتی بسیار مناسب است.

## **28. سوالات مرور و مصاحبه**

**سوال 1:** Branch در Git چیست؟

پاسخ: یک اشاره‌گر متحرک به Commit است که امکان توسعه مستقل در مسیرهای مختلف پروژه را فراهم می‌کند.

**سوال 2:** تفاوت `git branch` و `git branch -a` چیست؟

پاسخ: اولی فقط Local Branchها را نمایش می‌دهد؛ دومی Local و Remote-tracking Branchها را نمایش می‌دهد.

**سوال 3:** آیا `git fetch` یک Local Branch جدید ایجاد می‌کند؟

پاسخ: به‌طور معمول خیر؛ اطلاعات Remote را دریافت می‌کند و مراجع Remote-tracking را به‌روزرسانی می‌کند.

**سوال 4:** چگونه یک Remote Branch را به Local Branch تبدیل می‌کنیم؟

پاسخ:

```
git switch --track origin/feature/login
```

**سوال 5:** تفاوت `git branch -d` و `git branch -D` چیست؟

پاسخ: اولی حذف مشروط و دومی حذف اجباری است.

**سوال 6:** چگونه یک Remote Branch را حذف می‌کنیم؟

پاسخ:

```
git push origin --delete feature/login
```

**سوال 7:** آیا حذف Remote Branch باعث حذف Local Branch می‌شود؟

پاسخ: خیر.

**سوال 8:** Upstream چه کاربردی دارد؟

پاسخ: مشخص می‌کند Local Branch با کدام Branch راه دور ارتباط دارد.

**سوال 9:** Protected Branch چیست؟

پاسخ: Branchای است که برای محافظت از پروژه، محدودیت‌هایی مانند جلوگیری از Force Push یا الزام Pull Request روی آن اعمال می‌شود.

**سوال 10:** تفاوت Merge از طریق Pull Request و Merge از طریق ترمینال چیست؟

پاسخ: هر دو می‌توانند تغییرات Branch را ادغام کنند؛ اما Pull Request امکاناتی مانند Code Review، تأیید تغییرات و بررسی‌های خودکار را فراهم می‌کند.

## **29. جمع‌بندی فصل**

در این فصل با مدیریت Branchها در Git و GitHub آشنا شدیم.

مهم‌ترین مهارت‌هایی که یاد گرفتیم:

- ایجاد Branch در GitHub و ترمینال
    
- مشاهده Local و Remote Branchها
    
- جابه‌جایی بین Branchها
    
- دریافت Branch ساخته‌شده در GitHub
    
- تنظیم Upstream
    
- حذف و تغییر نام Branch
    
- Merge کردن Branchها
    
- آشنایی با Protected Branches
    
- استفاده از Pull Request
    
- اجرای یک Workflow واقعی برای توسعه پروژه

مهم‌ترین نکته این فصل این است که **برای توسعه قابلیت‌های جدید، به‌جای تغییر مستقیم Branch اصلی، از Branchهای مستقل استفاده کنید.**

این کار باعث می‌شود تاریخچه پروژه منظم‌تر، بررسی تغییرات آسان‌تر و همکاری تیمی مطمئن‌تر باشد.

---