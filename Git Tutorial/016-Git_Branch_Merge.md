# **فصل 16 - ادغام شاخه‌ها در Git (Git Branch Merge)**

## **1. مقدمه**

یکی از مهم‌ترین قابلیت‌های Git، امکان کار هم‌زمان روی بخش‌های مختلف یک پروژه است. با استفاده از **Branch** می‌توانیم ویژگی‌های جدید بسازیم، باگ‌ها را برطرف کنیم و تغییرات را بدون تأثیر مستقیم روی شاخه اصلی توسعه دهیم.
اما پس از اتمام کار، باید تغییرات شاخه‌های مختلف را به یکدیگر منتقل کنیم. این فرایند **Merge** نام دارد.

به زبان ساده:

- با `Branch` مسیرهای جداگانه‌ای برای توسعه ایجاد می‌کنیم.
- با `Commit` تغییرات هر مسیر را ثبت می‌کنیم.
- با `Merge` تغییرات یک شاخه را وارد شاخه دیگر می‌کنیم.

برای مثال، فرض کن دو شاخه داریم:

- `main`: شاخه اصلی پروژه
- `emergency-fix`: شاخه‌ای برای رفع یک مشکل فوری

پس از اتمام رفع مشکل، می‌توانیم تغییرات `emergency-fix` را وارد `main` کنیم.

```
git switch main
git merge emergency-fix
```

نکته مهم این است که **Merge همیشه روی شاخه‌ای انجام می‌شود که در حال حاضر روی آن قرار داریم.** بنابراین ترتیب دستورات اهمیت زیادی دارد.
در این فصل، نحوه ادغام شاخه‌ها، انواع Merge، گزینه‌های مهم و مدیریت خطاهای ادغام را یاد می‌گیریم.


## **2. Merge چیست؟**

`Merge` فرایندی است که تغییرات یک شاخه را با شاخه فعلی ترکیب می‌کند.

ساختار کلی دستور:

```
git merge <branch-name>
```

در این دستور:

- شاخه فعلی، مقصد Merge است.
- شاخه‌ای که در دستور مشخص می‌کنیم، منبع تغییرات است.

برای مثال:

```
git switch main
git merge feature-login
```

در این مثال:

|بخش|مقدار|
|---|---|
|شاخه مقصد|`main`|
|شاخه منبع|`feature-login`|
|دستور ادغام|`git merge feature-login`|

پس از اجرای موفق دستور، تغییرات `feature-login` در `main` ادغام می‌شوند.

**نکته:** اجرای `git merge main` در حالی که روی `feature-login` هستیم، نتیجه متفاوتی دارد؛ در این حالت تغییرات `main` وارد `feature-login` می‌شوند.

## **3. آماده‌سازی قبل از Merge**

قبل از ادغام شاخه‌ها بهتر است وضعیت Repository را بررسی کنیم.

ابتدا شاخه فعلی را مشخص می‌کنیم:

```
git branch
```

سپس وضعیت فایل‌ها را بررسی می‌کنیم:

```
git status
```

اگر تغییرات ثبت‌نشده داریم، بهتر است آن‌ها را Commit یا Stash کنیم.

برای ثبت تغییرات:

```
git add .
git commit -m "Save current changes"
```

یا برای ذخیره موقت:

```
git stash
```

پس از اطمینان از وضعیت مناسب Repository، به شاخه مقصد برویم:

```
git switch main
```

و سپس Merge را اجرا کنیم:

```
git merge feature-login
```

Git در شرایط معمول، اگر تغییرات ثبت‌نشده با فایل‌هایی که Merge باید تغییر دهد تداخل داشته باشند، عملیات را متوقف می‌کند.

git-merge Documentation+1

## **4. سناریوی عملی: ادغام یک شاخه در main**

فرض کنیم یک Repository داریم و شاخه‌ای به نام `emergency-fix` برای رفع یک مشکل ساخته‌ایم.

ساختار اولیه:

```
main
 |
 A
 |
 B
```

در این مرحله یک شاخه جدید ایجاد می‌کنیم:

```
git switch -c emergency-fix
```

فایل موردنظر را تغییر می‌دهیم و Commit می‌کنیم:

```
git add index.html
git commit -m "Fix urgent issue"
```

اکنون ساختار تاریخچه به این شکل است:

```
main
 |
 A
 |
 B
  \
   C  emergency-fix
```

حالا باید تغییرات شاخه `emergency-fix` را وارد `main` کنیم.

ابتدا به `main` برمی‌گردیم:

```
git switch main
```

سپس Merge را انجام می‌دهیم:

```
git merge emergency-fix
```

اگر شاخه `main` از زمانی که `emergency-fix` ساخته شده تغییر جدیدی نداشته باشد، Git می‌تواند از روش Fast-forward استفاده کند.

بعد از ادغام:

```
A --- B --- C
            |
          main
          emergency-fix
```

هر دو Branch به Commit یکسان اشاره می‌کنند.

## **5. Fast-forward Merge چیست؟**

حالت پیش‌فرض در صورت امکان
**Fast-forward Merge** ساده‌ترین حالت ادغام در Git است.
این حالت زمانی اتفاق می‌افتد که شاخه مقصد هیچ Commit جدیدی بعد از نقطه‌ای که شاخه منبع از آن منشعب شده، نداشته باشد.

به عبارت دیگر، تاریخچه شاخه مقصد در تاریخچه شاخه منبع قرار گرفته است.

### **مثال**

فرض کنیم ساختار اولیه به این صورت است:

```
A --- B --- C
      |
     main
```

شاخه `feature` از Commit شماره `B` ساخته شده و Commit جدید `C` را دارد.

در این حالت:

```
git switch main
git merge feature
```

Git نیازی به ساخت Commit جدید ندارد و فقط اشاره‌گر `main` را به Commit `C` منتقل می‌کند.

نتیجه:

```
A --- B --- C
            |
       main, feature
```

### **مزایای Fast-forward**

- تاریخچه ساده‌تر باقی می‌ماند.
- Commit اضافی ایجاد نمی‌شود.
- اجرای Merge سریع است.
- برای شاخه‌هایی که تغییرات موازی روی شاخه مقصد ندارند مناسب است.

### **نکته مهم**

Fast-forward به معنی ترکیب هوشمندانه دو تاریخچه مستقل نیست؛ فقط اشاره‌گر شاخه مقصد را جلو می‌برد.

## **6. Non-Fast-forward Merge**

گاهی می‌خواهیم حتی در شرایطی که Fast-forward امکان‌پذیر است، Git یک Merge Commit بسازد.

برای این کار از گزینه `--no-ff` استفاده می‌کنیم.

```
git merge --no-ff feature
```

### **مثال**

فرض کنیم دو شاخه داریم:

```
       C --- D  feature
      /
A --- B
      \
       E --- F  main
```

در این حالت هر دو شاخه بعد از Commit مشترک `B` تغییرات مستقلی داشته‌اند.

Git نمی‌تواند فقط اشاره‌گر `main` را به جلو ببرد؛ باید تغییرات را ترکیب کند و یک Merge Commit بسازد.

نتیجه:

```
       C --- D
      /       \
A --- B ------- M  main
      \       /
       E --- F
```

در این نمودار:

- `B` نقطه مشترک دو شاخه است.
- `D` آخرین Commit شاخه `feature` است.
- `F` آخرین Commit شاخه `main` است.
- `M` یک Merge Commit است.

### **چرا از --no-ff استفاده می‌کنیم؟**

فرض کن یک Feature شامل چند Commit مختلف باشد. با استفاده از `--no-ff` می‌توانیم مشخص کنیم که این تغییرات به‌عنوان یک شاخه مستقل وارد تاریخچه پروژه شده‌اند.

مزیت اصلی آن، حفظ ساختار توسعه و مشخص بودن نقطه ادغام است.

مثال:

```
git switch main
git merge --no-ff feature-login
```

## **7. گزینه --ff-only**

اگر بخواهیم Git فقط زمانی Merge را انجام دهد که امکان Fast-forward وجود داشته باشد، از `--ff-only` استفاده می‌کنیم.

```
git merge --ff-only feature
```

رفتار این گزینه:

- اگر Fast-forward امکان‌پذیر باشد، Merge انجام می‌شود.
    
- اگر Fast-forward امکان‌پذیر نباشد، عملیات متوقف می‌شود.
    
- Merge Commit جدید ساخته نمی‌شود.
    

این گزینه زمانی مفید است که بخواهیم تاریخچه پروژه بدون Merge Commitهای اضافی باقی بماند.

### **مقایسه گزینه‌های Fast-forward**

|دستور|رفتار|
|---|---|
|`git merge feature`|در صورت امکان Fast-forward؛ در غیر این صورت Merge Commit|
|`git merge --ff feature`|اجازه Fast-forward؛ رفتار پیش‌فرض|
|`git merge --no-ff feature`|همیشه ساخت Merge Commit|
|`git merge --ff-only feature`|فقط Fast-forward؛ در غیر این صورت توقف|

جزئیات این رفتارها در مستندات رسمی Git آمده است.

git-merge Documentation+1

## **8. Squash Merge چیست؟**

گاهی یک شاخه شامل Commitهای زیادی است که هرکدام تغییرات کوچکی را ثبت کرده‌اند.

برای مثال:

```
feature-login:

A --- B --- C --- D --- E
```

فرض کن این Commitها شامل موارد زیر هستند:

- ایجاد ساختار اولیه Login
- اصلاح ظاهر فرم
- رفع مشکل اعتبارسنجی
- اصلاح نام متغیرها
- تکمیل قابلیت Login

ممکن است نخواهیم تمام این Commitها به‌صورت جداگانه وارد تاریخچه شاخه اصلی شوند.

در چنین شرایطی می‌توانیم از **Squash Merge** استفاده کنیم.

```
git switch main
git merge --squash feature-login
```

این دستور تغییرات شاخه `feature-login` را به‌صورت یک مجموعه تغییر آماده در Staging Area قرار می‌دهد، اما خودش Commit نهایی را ایجاد نمی‌کند.

بنابراین باید Commit را جداگانه انجام دهیم:

```
git commit -m "Add login feature"
```

### **نتیجه Squash Merge**

به جای وارد کردن تمام Commitهای شاخه Feature، یک Commit جدید در شاخه مقصد ایجاد می‌کنیم.

```
feature-login:

A --- B --- C --- D --- E

main:

A --- B --- S
```

در این مثال `S` یک Commit جدید است که تغییرات نهایی Feature را در خود دارد.

### **نکته مهم**

Squash Merge با Merge معمولی تفاوت دارد:

- Commitهای اصلی شاخه منبع به‌عنوان والدهای Commit جدید ثبت نمی‌شوند.
    
- یک مجموعه تغییر در Staging Area آماده می‌شود.
- باید Commit نهایی را خودمان ایجاد کنیم.
- شاخه منبع به‌صورت خودکار حذف نمی‌شود.

### **چه زمانی از Squash استفاده کنیم؟**

- وقتی شاخه Feature دارای Commitهای کوچک و متعدد است.
- وقتی می‌خواهیم تاریخچه شاخه اصلی ساده‌تر باشد.
- وقتی می‌خواهیم هر Feature در تاریخچه اصلی یک Commit مستقل داشته باشد.

## **9. تفاوت Fast-forward، Non-fast-forward و Squash**

|ویژگی|Fast-forward|Non-fast-forward|Squash|
|---|---|---|---|
|دستور|`git merge`|`git merge --no-ff`|`git merge --squash`|
|Merge Commit|خیر|بله|خیر، به‌صورت خودکار|
|حفظ Commitهای شاخه منبع در تاریخچه|بله|بله|خیر، به شکل Commitهای مستقل|
|Commit دستی بعد از دستور|خیر|معمولاً خیر|بله|
|ساده‌سازی تاریخچه|بله|ساختار شاخه حفظ می‌شود|بله|
|حفظ ارتباط والدین دو شاخه|نیازی به Merge Commit نیست|بله|خیر|

نکته: در Fast-forward، Commitهای شاخه منبع مستقیماً در تاریخچه شاخه مقصد قرار می‌گیرند. در Squash، یک Commit جدید با تغییرات ترکیب‌شده ایجاد می‌شود.

## **10. Merge Conflict چیست؟**

یکی از مهم‌ترین مباحث Git

گاهی دو شاخه یک فایل یا بخش مشترکی از آن را به شکل متفاوتی تغییر می‌دهند.

در چنین شرایطی Git نمی‌تواند به‌صورت خودکار تشخیص دهد کدام تغییر باید باقی بماند.

این وضعیت را **Merge Conflict** می‌نامیم.

### **مثال**

فرض کن در شاخه `main` فایل `index.html` شامل این متن باشد:

```
<h1>Hello World</h1>
<p>Welcome to my website.</p>
```

در شاخه `feature` همین خط را تغییر می‌دهیم:

```
<h1>Hello Git</h1>
<p>Welcome to my website.</p>
```

اما در شاخه `main` نیز همان خط را به شکل دیگری تغییر می‌دهیم:

```
<h1>Hello Developer</h1>
<p>Welcome to my website.</p>
```

حالا اگر بخواهیم `feature` را وارد `main` کنیم، Git با دو تغییر متفاوت در یک بخش مواجه می‌شود.

در این شرایط Merge Conflict رخ می‌دهد.

### **نکته مهم**

هر تغییری در یک فایل باعث Conflict نمی‌شود.

برای مثال اگر یک شاخه خط اول فایل و شاخه دیگر خط دهم همان فایل را تغییر دهد، Git معمولاً می‌تواند هر دو تغییر را به‌صورت خودکار ترکیب کند.

Conflict بیشتر زمانی اتفاق می‌افتد که تغییرات دو شاخه در یک بخش مشترک با یکدیگر ناسازگار باشند.

## **11. نشانه‌های Merge Conflict**

هنگامی که Git نتواند دو تغییر را ترکیب کند، بخش متعارض فایل را با نشانه‌های مشخصی نمایش می‌دهد.

برای مثال:

```
<<<<<<< HEAD
<h1>Hello Developer</h1>
=======
<h1>Hello Git</h1>
>>>>>>> feature
```

معنی هر بخش:

|نشانه|مفهوم|
|---|---|
|`<<<<<<< HEAD`|شروع تغییرات شاخه فعلی|
|`=======`|جداکننده دو نسخه|
|`>>>>>>> feature`|پایان تغییرات شاخه منبع|

در این مثال:

- `HEAD` به نسخه شاخه فعلی اشاره می‌کند.
    
- `feature` به نسخه شاخه‌ای اشاره می‌کند که در حال ادغام آن هستیم.
    

### **نکته**

این نشانه‌ها بخشی از فایل واقعی هستند که Git هنگام Conflict در Working Directory قرار می‌دهد.

باید پس از حل Conflict آن‌ها را حذف کنیم.

## **12. حل Merge Conflict به‌صورت دستی**

برای حل Conflict باید تصمیم بگیریم که:

1. تغییرات شاخه فعلی باقی بمانند.
2. تغییرات شاخه منبع باقی بمانند.
3. ترکیبی از هر دو تغییر ایجاد شود.
4. نسخه‌ای جدید و متفاوت بنویسیم.

برای مثال، می‌توانیم فایل را به این شکل اصلاح کنیم:

```
<h1>Hello Git Developer</h1>
<p>Welcome to my website.</p>
```

در اینجا تغییرات را به شکل دلخواه ترکیب کرده‌ایم.

پس از ذخیره فایل، باید آن را Stage کنیم:

```
git add index.html
```

و سپس Merge را تکمیل کنیم:

```
git merge --continue
```

در بسیاری از Mergeهای معمولی که Conflict دارند، می‌توانیم پس از Stage کردن فایل‌های حل‌شده، با `git commit` نیز عملیات را نهایی کنیم.

### **بررسی وضعیت Merge**

در هر مرحله می‌توانیم وضعیت Repository را بررسی کنیم:

```
git status
```

Git فایل‌هایی را که هنوز Conflict دارند، به ما نشان می‌دهد.

پس از حل تمام Conflictها، باید مطمئن شویم هیچ فایل متعارضی باقی نمانده است.

## **13. لغو Merge با --abort**

گاهی هنگام Merge با Conflictهای پیچیده‌ای مواجه می‌شویم و تصمیم می‌گیریم عملیات را لغو کنیم.

برای این کار از دستور زیر استفاده می‌کنیم:

```
git merge --abort
```

این دستور تلاش می‌کند Repository را به وضعیت قبل از شروع Merge برگرداند.

### **مثال**

```
git switch main
git merge feature
```

فرض کن Conflict رخ داده و نمی‌خواهیم آن را حل کنیم.

می‌توانیم عملیات را لغو کنیم:

```
git merge --abort
```

### **تفاوت --abort و --continue**

|دستور|عملکرد|
|---|---|
|`git merge --abort`|لغو Merge در حال اجرا|
|`git merge --continue`|ادامه Merge پس از حل Conflict|
|`git merge --quit`|خروج از وضعیت پیگیری Merge بدون تلاش برای بازگرداندن تغییرات|

**هشدار:** قبل از Merge، تغییرات محلی خود را Commit یا Stash کنید. به‌خصوص روی رفتار بازگردانی `--abort` برای حفظ تغییرات ثبت‌نشده‌ای که قبل از Merge وجود داشته‌اند، تکیه نکنید.

git-merge Documentation+1

## **14. بررسی نسخه‌های مختلف فایل هنگام Conflict**

Git در زمان یک Merge سه‌طرفه، می‌تواند سه نسخه از فایل متعارض را در اختیار ما قرار دهد:

|نسخه|مفهوم|
|---|---|
|Base|نسخه مشترک قبل از تغییر دو شاخه|
|Ours|نسخه شاخه فعلی|
|Theirs|نسخه شاخه‌ای که در حال ادغام آن هستیم|

برای مشاهده نسخه Base:

```
git show :1:index.html
```

برای مشاهده نسخه Ours:

```
git show :2:index.html
```

برای مشاهده نسخه Theirs:

```
git show :3:index.html
```

این روش زمانی مفید است که بخواهیم دقیقاً بررسی کنیم هر شاخه چه تغییری ایجاد کرده است.

### **انتخاب نسخه Ours یا Theirs**

در بعضی شرایط می‌توانیم تمام نسخه یک فایل را از یک طرف انتخاب کنیم.

برای انتخاب نسخه شاخه فعلی:

```
git checkout --ours index.html
```

برای انتخاب نسخه شاخه منبع:

```
git checkout --theirs index.html
```

در نسخه‌های جدید Git می‌توان از دستور `git restore` نیز استفاده کرد:

```
git restore --ours -- index.html
```

یا:

```
git restore --theirs -- index.html
```

پس از انتخاب نسخه موردنظر:

```
git add index.html
git merge --continue
```

**هشدار:** انتخاب Ours یا Theirs تمام محتوای متعارض فایل را به نسخه انتخاب‌شده برمی‌گرداند. اگر در طرف دیگر تغییرات مهمی وجود داشته باشد، ممکن است آن‌ها را از دست بدهید.

## **15. استفاده از Merge Tool**

برای حل Conflict همیشه لازم نیست فایل‌ها را دستی ویرایش کنیم.

Git امکان استفاده از ابزارهای گرافیکی را نیز فراهم می‌کند.

دستور:

```
git mergetool
```

این دستور ابزار Merge تنظیم‌شده در سیستم را اجرا می‌کند.

ابزارهای رایج برای این کار:

- Visual Studio Code
- Meld
- Beyond Compare
- KDiff3

برای مثال، در Visual Studio Code می‌توانیم دو نسخه متعارض را مشاهده و تغییرات موردنظر را انتخاب یا ترکیب کنیم.

برای بررسی فایل‌های متعارض:

```
git status
```

و برای مشاهده اختلافات:

```
git diff
```

پس از حل Conflict، فایل‌ها را Stage و Merge را تکمیل می‌کنیم:

```
git add .
git merge --continue
```

## **16. بررسی وضعیت Conflict با دستورات Diff**

هنگام Merge Conflict می‌توانیم از چند دستور برای بررسی اختلافات استفاده کنیم.

### **مشاهده تغییرات حل‌نشده**

```
git diff
```

### **مشاهده نسخه شاخه فعلی**

```
git diff --ours
```

### **مشاهده نسخه شاخه منبع**

```
git diff --theirs
```

### **مشاهده نسخه پایه**

```
git diff --base
```

این گزینه‌ها برای بررسی تفاوت نسخه‌ها در وضعیت Merge Conflict کاربرد دارند.

همچنین می‌توانیم فایل‌های متعارض را با دستور زیر مشاهده کنیم:

```
git diff --name-only --diff-filter=U
```

در این دستور:

- `--name-only` فقط نام فایل‌ها را نمایش می‌دهد.
- `--diff-filter=U` فایل‌های Unmerged را فیلتر می‌کند.

## **17. حذف Branch پس از Merge**

پس از اینکه یک شاخه را با موفقیت Merge کردیم، ممکن است دیگر به آن نیازی نداشته باشیم.

برای حذف یک Branch ادغام‌شده:

```
git branch -d feature
```

برای حذف اجباری Branch:

```
git branch -D feature
```

تفاوت:

- `-d` حذف ایمن است و در صورت تشخیص Commitهای ادغام‌نشده معمولاً اجازه حذف نمی‌دهد.
- `-D` حذف اجباری است و ممکن است دسترسی معمول به Commitهای آن شاخه را از دست بدهیم.

برای مشاهده Branchهای باقی‌مانده:

```
git branch
```

**نکته:** حذف Branch به معنی حذف فوری تمام Commitهای آن از مخزن Git نیست؛ فقط اشاره‌گر Branch حذف می‌شود.

## **18. بررسی تاریخچه پس از Merge**

پس از Merge بهتر است تاریخچه Commitها را بررسی کنیم.

دستور:

```
git log --oneline --graph --all
```

این دستور:

- `--oneline`: هر Commit را در یک خط نمایش می‌دهد.
- `--graph`: ساختار شاخه‌ها و ادغام‌ها را به شکل گرافیکی نشان می‌دهد.
- `--all`: تاریخچه تمام شاخه‌های قابل مشاهده را نمایش می‌دهد.

برای مثال:

```
*   a123456 Merge branch 'feature'
|\
| * b123456 Add login form
| * c123456 Add login validation
* | d123456 Update homepage
|/
* e123456 Initial commit
```

از این خروجی می‌توانیم متوجه شویم که شاخه `feature` با شاخه اصلی ادغام شده است.

## **19. تفاوت Merge و Rebase**

هر دو روش برای ترکیب تغییرات شاخه‌ها استفاده می‌شوند، اما رفتار متفاوتی دارند.

### **Merge**

در Merge تاریخچه شاخه‌ها حفظ می‌شود و در صورت نیاز یک Merge Commit ساخته می‌شود.

```
git switch main
git merge feature
```

### **Rebase**

در Rebase، Commitهای یک شاخه روی نقطه جدیدی از تاریخچه بازپخش می‌شوند.

```
git switch feature
git rebase main
```

### **مقایسه**

|ویژگی|Merge|Rebase|
|---|---|---|
|حفظ ساختار شاخه‌ها|بله|تاریخچه بازنویسی می‌شود|
|ساخت Merge Commit|در صورت نیاز یا با `--no-ff`|خیر|
|تغییر Hash Commitها|معمولاً خیر|بله، برای Commitهای بازپخش‌شده|
|نمایش تاریخچه|ساختار واقعی ادغام|تاریخچه خطی‌تر|
|مناسب برای|ادغام شاخه‌ها|مرتب‌سازی تاریخچه قبل از ادغام|

**نکته مهم:** Rebase روی Commitهایی که قبلاً به اشتراک گذاشته شده‌اند، می‌تواند برای سایر اعضای تیم مشکل ایجاد کند. درباره استفاده از Rebase روی تاریخچه مشترک باید بسیار محتاط بود.

## **20. تفاوت Merge و Pull**

این دو دستور با یکدیگر ارتباط دارند، اما یکسان نیستند.

### **Merge**

تغییرات یک شاخه موجود در Repository محلی را با شاخه فعلی ترکیب می‌کند.

```
git merge feature
```

### **Pull**

تغییرات Repository راه دور را دریافت می‌کند و آن‌ها را با شاخه فعلی ادغام می‌کند.

```
git pull origin main
```

به‌صورت ساده، `git pull` شامل دریافت تغییرات از Remote و سپس ادغام یا بازپخش آن‌ها، بسته به تنظیمات و گزینه‌های Pull است.

معمولاً می‌توان آن را این‌گونه در نظر گرفت:

```
git fetch
git merge
```

البته Pull همیشه دقیقاً معادل این دو دستور با تنظیمات پیش‌فرض نیست؛ ممکن است تنظیمات Pull از Rebase یا روش دیگری استفاده کنند.

برای کنترل بیشتر، می‌توانیم دو مرحله را جداگانه انجام دهیم:

```
git fetch origin
git merge origin/main
```

در این روش ابتدا تغییرات دریافت می‌شوند و سپس خودمان تصمیم می‌گیریم چگونه آن‌ها را ادغام کنیم.



## **21. تفاوت Merge محلی و Pull Request در GitHub**

این دو مفهوم را نباید با یکدیگر اشتباه بگیریم.

**Git Merge** یک عملیات در Git است که تغییرات شاخه‌ها را ترکیب می‌کند.

**Pull Request** یک قابلیت در پلتفرم‌هایی مانند GitHub است که به اعضای تیم اجازه می‌دهد تغییرات یک شاخه را برای بررسی و ادغام پیشنهاد دهند.

در یک Pull Request معمولاً می‌توانیم:

- تغییرات را بررسی کنیم.
- درباره کدها نظر بدهیم.
- مشکلات را شناسایی کنیم.
- تأیید اعضای تیم را دریافت کنیم.
- در نهایت تغییرات را Merge کنیم.

پس Pull Request خودش یک دستور Git نیست؛ بلکه یک فرایند همکاری و بازبینی کد است.

## **22. مشکلات رایج هنگام Merge**

|مشکل|علت احتمالی|راه‌حل|
|---|---|---|
|`Already up to date`|تغییر جدیدی برای ادغام وجود ندارد|بررسی Branch و تاریخچه|
|`CONFLICT`|تغییرات ناسازگار در دو شاخه|حل دستی Conflict|
|`not something we can merge`|نام Branch اشتباه است یا Ref معتبر نیست|بررسی `git branch`|
|`local changes would be overwritten`|تغییرات ثبت‌نشده با Merge تداخل دارند|Commit یا Stash|
|`refusing to merge unrelated histories`|دو تاریخچه Commit ارتباط مشترک ندارند|بررسی علت و در صورت اطمینان استفاده از `--allow-unrelated-histories`|
|`cannot lock ref`|مشکل در به‌روزرسانی Ref یا هم‌زمانی عملیات Git|بررسی وضعیت Repository و فرایندهای Git|

### **نکته درباره unrelated histories**

گاهی دو Repository مستقل ساخته شده‌اند و هیچ Commit مشترکی ندارند.

برای مثال، یک Repository محلی ساخته‌ایم و یک Repository دیگر در GitHub به‌صورت مستقل ایجاد شده است.

در چنین شرایطی ممکن است هنگام Merge با خطای تاریخچه‌های نامرتبط روبه‌رو شویم.

اگر مطمئن هستیم که باید این دو تاریخچه ترکیب شوند، می‌توانیم از گزینه زیر استفاده کنیم:

```
git merge origin/main --allow-unrelated-histories
```

این گزینه را بدون بررسی علت خطا استفاده نکنید؛ ممکن است Conflictهای زیادی ایجاد شود.

## **23. Best Practices برای Merge**

برای مدیریت حرفه‌ای Branchها و Merge بهتر است نکات زیر را رعایت کنیم:

1. قبل از Merge، وضعیت Repository را با `git status` بررسی کنید.
2. تغییرات محلی مهم را Commit یا Stash کنید.
3. قبل از ادغام، شاخه مقصد را با دقت انتخاب کنید.
4. از نام‌های واضح برای Branchها استفاده کنید.
5. شاخه‌های Feature را تا حد امکان کوچک و متمرکز نگه دارید.
6. Conflictها را با دقت حل کنید و صرفاً یک نسخه را بدون بررسی انتخاب نکنید.
7. پس از Merge، تاریخچه را بررسی کنید.
8. پس از اتمام کار، Branchهای غیرضروری را حذف کنید.
9. برای پروژه‌های تیمی از Pull Request و Code Review استفاده کنید.
10. قبل از Merge، تغییرات شاخه مقصد را در نظر بگیرید.

## **24. جدول مرجع دستورات Merge**

|دستور|عملکرد|
|---|---|
|`git merge feature`|ادغام شاخه Feature در شاخه فعلی|
|`git merge --ff feature`|اجازه Fast-forward|
|`git merge --no-ff feature`|ساخت Merge Commit حتی در صورت امکان Fast-forward|
|`git merge --ff-only feature`|فقط Fast-forward|
|`git merge --squash feature`|آماده‌سازی تغییرات برای یک Commit جدید|
|`git merge --abort`|لغو Merge در حال اجرا|
|`git merge --continue`|ادامه Merge پس از حل Conflict|
|`git merge --quit`|خروج از وضعیت پیگیری Merge|
|`git mergetool`|اجرای ابزار گرافیکی حل Conflict|
|`git diff`|مشاهده اختلافات|
|`git status`|بررسی وضعیت Repository|
|`git log --graph --oneline --all`|مشاهده تاریخچه شاخه‌ها|
|`git branch -d feature`|حذف ایمن Branch|
|`git branch -D feature`|حذف اجباری Branch|

## **25. واژه‌نامه**

|اصطلاح|معنی|
|---|---|
|Merge|ادغام تغییرات شاخه‌ها|
|Merge Commit|Commit حاصل از ادغام چند تاریخچه|
|Fast-forward|جلو بردن اشاره‌گر شاخه بدون ساخت Merge Commit|
|Non-fast-forward|ادغام همراه با ساخت Merge Commit|
|Squash Merge|ترکیب تغییرات در قالب یک Commit جدید|
|Merge Conflict|تعارض بین تغییرات شاخه‌ها|
|Base|نسخه مشترک پیش از تغییر دو شاخه|
|Ours|نسخه شاخه فعلی|
|Theirs|نسخه شاخه منبع|
|Abort|لغو عملیات|
|Continue|ادامه عملیات|
|Pull Request|درخواست بررسی و ادغام تغییرات در پلتفرم‌هایی مانند GitHub|

## **26. تمرین‌های فصل**

### **تمرین 1 - Merge ساده**

یک Repository ایجاد کنید و مراحل زیر را انجام دهید:

1. یک Branch به نام `feature-header` بسازید.
2. وارد آن شوید.
3. یک فایل به نام `header.html` ایجاد کنید.
4. فایل را Commit کنید.
5. به `main` برگردید.
6. شاخه `feature-header` را با `main` ادغام کنید.
7. نتیجه را با `git log` بررسی کنید.    

### **تمرین 2 - Fast-forward**

یک Branch به نام `feature-footer` بسازید.

یک Commit در آن ایجاد کنید، سپس بدون ایجاد Commit جدید در `main`، آن را Merge کنید.

بررسی کنید آیا Git از Fast-forward استفاده کرده است یا خیر.

### **تمرین 3 - Non-fast-forward**

مراحل زیر را انجام دهید:

1. یک Branch به نام `feature-about` بسازید.
2. در آن یک تغییر ایجاد و Commit کنید.
3. به `main` برگردید.
4. یک تغییر مستقل در `main` ایجاد و Commit کنید.
5. شاخه `feature-about` را با `--no-ff` ادغام کنید.
6. تاریخچه را با `git log --graph --oneline --all` مشاهده کنید.

### **تمرین 4 - Squash Merge**

یک Branch به نام `feature-contact` بسازید.

در آن حداقل 3 Commit ایجاد کنید.

سپس:

1. به `main` برگردید.
2. از `git merge --squash` استفاده کنید.
3. تغییرات را بررسی کنید.
4. یک Commit نهایی ایجاد کنید.
5. تاریخچه را بررسی کنید.

### **تمرین 5 - Merge Conflict**

یک فایل به نام `index.html` بسازید.

مراحل زیر را انجام دهید:

1. در `main` یک متن اولیه قرار دهید و Commit کنید.
2. یک Branch به نام `feature-title` بسازید.
3. یک خط مشخص از فایل را تغییر دهید و Commit کنید.
4. به `main` برگردید.
5. همان خط را به شکل متفاوتی تغییر دهید و Commit کنید.
6. شاخه `feature-title` را Merge کنید.
7. Conflict را مشاهده کنید.
8. Conflict را به‌صورت دستی حل کنید.
9. فایل را Stage کنید.
10. Merge را تکمیل کنید.

## **27. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git init -b main

git switch -c feature-header

echo "<header>My Website</header>" > header.html

git add header.html
git commit -m "Add header"

git switch main

git merge feature-header

git log --oneline --graph --all
```

### **پاسخ تمرین 2**

```
git switch -c feature-footer

echo "<footer>Copyright</footer>" > footer.html

git add footer.html
git commit -m "Add footer"

git switch main

git merge feature-footer
```

اگر `main` بعد از ایجاد `feature-footer` تغییر نکرده باشد، Merge به‌صورت Fast-forward انجام می‌شود.

### **پاسخ تمرین 3**

```
git switch -c feature-about

echo "<h1>About Us</h1>" > about.html

git add about.html
git commit -m "Add about page"

git switch main

echo "<h1>Home Page</h1>" > home.html

git add home.html
git commit -m "Add home page"

git merge --no-ff feature-about

git log --oneline --graph --all
```

### **پاسخ تمرین 4**

```
git switch -c feature-contact

echo "<h1>Contact</h1>" > contact.html
git add contact.html
git commit -m "Create contact page"

echo "<p>Email: test@example.com</p>" >> contact.html
git add contact.html
git commit -m "Add email"

echo "<p>Phone: 123456789</p>" >> contact.html
git add contact.html
git commit -m "Add phone"

git switch main

git merge --squash feature-contact

git status

git commit -m "Add contact page"

git log --oneline --graph --all
```

### **پاسخ تمرین 5**

```
git init -b main

echo "<h1>Welcome</h1>" > index.html

git add index.html
git commit -m "Initial page"

git switch -c feature-title

echo "<h1>Welcome to Git</h1>" > index.html

git add index.html
git commit -m "Update title in feature"

git switch main

echo "<h1>Welcome Developer</h1>" > index.html

git add index.html
git commit -m "Update title in main"

git merge feature-title
```

در این مرحله احتمالاً Conflict رخ می‌دهد.

فایل را باز می‌کنیم و محتوای آن را اصلاح می‌کنیم:

```
<h1>Welcome to Git Developer</h1>
```

سپس:

```
git add index.html
git merge --continue

git status
```

## **28. Mini Project - مدیریت شاخه‌های یک وب‌سایت**

پروژه عملی

در این پروژه قرار است یک وب‌سایت ساده را با استفاده از چند Branch توسعه دهیم.

### **هدف پروژه**

ساخت یک وب‌سایت با بخش‌های زیر:

- صفحه اصلی
- صفحه درباره ما
- صفحه تماس با ما
- Header
- Footer

### **مرحله 1 - ایجاد Repository**

```
mkdir Website-Project

cd Website-Project

git init -b main
```

فایل اصلی را ایجاد کنید:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

سپس Commit کنید:

```
git add .
git commit -m "Initial website"
```

### **مرحله 2 - توسعه Header**

```
git switch -c feature/header
```

فایل `header.html` را بسازید و Commit کنید:

```
git add .
git commit -m "Add website header"
```

### **مرحله 3 - توسعه About**

به شاخه اصلی برگردید:

```
git switch main
```

یک Branch جدید بسازید:

```
git switch -c feature/about
```

فایل `about.html` را ایجاد کنید:

```
<h1>About Us</h1>
<p>We are learning Git.</p>
```

سپس:

```
git add .
git commit -m "Add about page"
```

### **مرحله 4 - ادغام شاخه‌ها**

به `main` برگردید:

```
git switch main
```

ابتدا Header را ادغام کنید:

```
git merge --no-ff feature/header
```

سپس About را ادغام کنید:

```
git merge --no-ff feature/about
```

### **مرحله 5 - بررسی تاریخچه**

```
git log --oneline --graph --all
```

### **مرحله 6 - پاک‌سازی Branchها**

```
git branch -d feature/header

git branch -d feature/about
```

### **خروجی مورد انتظار**

در پایان باید:

- تمام تغییرات در `main` قرار گرفته باشند.
- دو Branch مربوط به Feature حذف شده باشند.
- تاریخچه Commitها قابل مشاهده باشد.
- Merge Commitها در تاریخچه وجود داشته باشند.

## **29. سوالات مرور و مصاحبه**

**سوال 1:** دستور Merge در Git چه کاری انجام می‌دهد؟
**پاسخ:** تغییرات یک Branch را با Branch فعلی ترکیب می‌کند.

**سوال 2:** قبل از اجرای Merge باید روی کدام Branch باشیم؟
**پاسخ:** روی Branch مقصد؛ یعنی شاخه‌ای که قرار است تغییرات در آن وارد شوند.

**سوال 3:** Fast-forward Merge چیست؟
**پاسخ:** حالتی که Git بدون ساخت Merge Commit، اشاره‌گر Branch مقصد را به Commit جدید منتقل می‌کند.

**سوال 4:** تفاوت `--no-ff` و `--ff-only` چیست؟
**پاسخ:** `--no-ff` همیشه Merge Commit ایجاد می‌کند؛ `--ff-only` فقط در صورت امکان Fast-forward اجازه ادغام می‌دهد.

**سوال 5:** Squash Merge چه کاربردی دارد؟
**پاسخ:** تغییرات چند Commit را به‌صورت یک مجموعه تغییر آماده می‌کند تا بتوانیم آن‌ها را در قالب یک Commit جدید ثبت کنیم.

**سوال 6:** Merge Conflict چه زمانی رخ می‌دهد؟
**پاسخ:** زمانی که Git نتواند تغییرات دو شاخه را به‌صورت خودکار ترکیب کند.

**سوال 7:** دستور لغو Merge چیست؟
**پاسخ:**

```
git merge --abort
```

**سوال 8:** تفاوت Ours و Theirs چیست؟
**پاسخ:** Ours نسخه Branch فعلی و Theirs نسخه Branch منبع در عملیات Merge است.

**سوال 9:** آیا پس از Merge باید Branch منبع را حذف کنیم؟
**پاسخ:** اجباری نیست، اما پس از اطمینان از ادغام موفق، معمولاً Branchهای غیرضروری حذف می‌شوند.

**سوال 10:** تفاوت Merge و Pull چیست؟
**پاسخ:** Merge تغییرات یک Branch موجود را ادغام می‌کند؛ Pull ابتدا تغییرات Remote را دریافت می‌کند و سپس طبق تنظیمات، آن‌ها را با Branch فعلی ادغام یا Rebase می‌کند.

## **30. جمع‌بندی فصل**

در این فصل با یکی از مهم‌ترین قابلیت‌های Git یعنی Merge آشنا شدیم.

موارد اصلی که باید یاد گرفته باشیم:

1. Merge برای ترکیب تغییرات Branchها استفاده می‌شود.
2. دستور Merge روی Branch فعلی اجرا می‌شود.
3. Fast-forward بدون ایجاد Merge Commit انجام می‌شود.
4. `--no-ff` همیشه Merge Commit ایجاد می‌کند.
5. `--ff-only` فقط Fast-forward را می‌پذیرد.
6. Squash تغییرات چند Commit را برای ثبت در یک Commit جدید آماده می‌کند.
7. Merge Conflict زمانی اتفاق می‌افتد که Git نتواند تغییرات را خودکار ترکیب کند.
8. Conflict را می‌توان دستی یا با Merge Tool حل کرد.
9. `git merge --abort` برای لغو Merge است.
10. پس از ادغام موفق می‌توان Branchهای غیرضروری را حذف کرد.

**مهم‌ترین دستوری که از این فصل باید به خاطر بسپاری:**

```
git switch main
git merge feature
```

یعنی ابتدا وارد شاخه مقصد شو و سپس شاخه منبع را در آن ادغام کن.

---