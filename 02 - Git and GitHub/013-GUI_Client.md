# **فصل 13 - رابط‌های گرافیکی Git (Git GUI Clients)**

## **1. مقدمه**

تا اینجا در فصل‌های قبلی یاد گرفتیم چگونه Git را از طریق Terminal و دستورات متنی مدیریت کنیم.

برای مثال، برای مشاهده وضعیت Repository از دستور زیر استفاده می‌کردیم:

```
git status
```

برای ایجاد Commit:

```
git add .
git commit -m "Update project"
```

و برای ارسال تغییرات به GitHub:

```
git push origin main
```

اما همیشه لازم نیست تمام عملیات Git را از طریق دستورات متنی انجام دهیم.

ابزارهایی وجود دارند که امکانات Git را در قالب یک رابط گرافیکی (Graphical User Interface یا GUI) نمایش می‌دهند. به این ابزارها **Git GUI Clients** گفته می‌شود.

با استفاده از این برنامه‌ها می‌توانیم بسیاری از عملیات Git را با کلیک روی دکمه‌ها و گزینه‌های مختلف انجام دهیم.

برای مثال می‌توانیم:

- وضعیت فایل‌های تغییرکرده را مشاهده کنیم.
    
- تغییرات فایل‌ها را قبل از Commit بررسی کنیم.
    
- فایل‌ها را به Staging Area اضافه کنیم.
    
- Commit ایجاد کنیم.
    
- Branch بسازیم و بین Branchها جابه‌جا شویم.
    
- تغییرات را Push و Pull کنیم.
    
- تاریخچه Commitها را به‌صورت گرافیکی ببینیم.
    
- Merge Conflictها را بررسی و حل کنیم.
    
- Repositoryهای محلی و Remote را مدیریت کنیم.

**نکته مهم:** ابزارهای گرافیکی جایگزین Git نیستند؛ آن‌ها رابطی برای استفاده راحت‌تر از قابلیت‌های Git هستند. در بیشتر موارد، عملیات اصلی همچنان توسط Git انجام می‌شود.


## **2. GUI چیست؟**

GUI مخفف عبارت زیر است:

**Graphical User Interface**

به معنی رابط کاربری گرافیکی.

در یک برنامه دارای GUI، کاربر به‌جای واردکردن دستورات متنی، با عناصر گرافیکی مانند موارد زیر تعامل می‌کند:

- Button
    
- Menu
    
- Toolbar
    
- Dialog
    
- Checkbox
    
- Panel
    
- Window
    
- Icon

برای درک تفاوت، فرض کنیم می‌خواهیم فایل‌های تغییرکرده را به Staging Area اضافه کنیم.

### **روش اول: استفاده از Terminal**

```
git add .
```

### **روش دوم: استفاده از Git GUI**

1. برنامه Git GUI را باز می‌کنیم.
    
2. Repository موردنظر را انتخاب می‌کنیم.
    
3. فایل‌های تغییرکرده را مشاهده می‌کنیم.
    
4. فایل‌های موردنظر را انتخاب می‌کنیم.
    
5. گزینه Stage را می‌زنیم.

در هر دو روش، هدف یکسان است؛ فقط شیوه تعامل با Git متفاوت است.

## **3. Git GUI Client چیست؟**

یک Git GUI Client نرم‌افزاری است که امکانات Git را در قالب یک محیط گرافیکی ارائه می‌کند.

این برنامه‌ها معمولاً از طریق Git با Repository تعامل دارند و عملیات موردنیاز را اجرا می‌کنند.

ساختار کلی:

```
              User
                |
                v
          Git GUI Client
                |
                v
               Git
                |
       +--------+--------+
       |                 |
       v                 v
 Local Repository   Remote Repository
                         |
                         v
                       GitHub
```

برای مثال، وقتی در GitHub Desktop روی Commit کلیک می‌کنیم، این برنامه عملیات Commit را برای Repository محلی انجام می‌دهد.

وقتی روی Push کلیک می‌کنیم، تغییرات محلی به Remote ارسال می‌شوند.

### **تفاوت Git و Git GUI Client**

|ویژگی|Git|Git GUI Client|
|---|---|---|
|ماهیت|سیستم کنترل نسخه|رابط گرافیکی برای Git|
|روش تعامل|عمدتاً دستورات متنی|دکمه‌ها و منوها|
|مدیریت Repository|بله|بله، با استفاده از Git|
|ایجاد Commit|بله|بله|
|مدیریت Branch|بله|بله|
|نیاز به Git|ابزار اصلی Git است|معمولاً بله|
|وابستگی به رابط گرافیکی|خیر|بله|

## **4. چرا از Git GUI Client استفاده کنیم؟**

مهم‌ترین مزایا عبارت‌اند از:

### **4.1. مشاهده گرافیکی تغییرات**

به‌جای اجرای مکرر دستورهای مختلف، می‌توانیم فایل‌های تغییرکرده را در یک محیط گرافیکی مشاهده کنیم.

برای مثال:

[Version Control with Git and GitHub — Version Control with Git and GitHub](https://images.openai.com/static-rsc-4/cJev_oag7J2ArROymjLgKgo-mcHFDlKI_k8XA_-uJt6NjqGZLYgCtZIQs4vjU0JdPte28tDwWPTf27iEd5E7yo0IkNeGiH4bWf8Jg9OWGNtqgz_Vl-BkowidSp48pRJ9yrhxw4TQyw57nmjR2rmvEE3klU3FUI2h1YHx8oDpNzs?purpose=inline)

[carpentries-mit.github.io](https://carpentries-mit.github.io/githublesson/notebooks.html?utm_source=chatgpt.com)

معمولاً اطلاعات زیر نمایش داده می‌شوند:

- نام فایل
    
- وضعیت فایل
    
- خطوط اضافه‌شده
    
- خطوط حذف‌شده
    
- محتوای تغییرکرده

### **4.2. مدیریت ساده‌تر Staging Area**

در Terminal باید دستورهای زیر را اجرا کنیم:

```
git add index.html
```

اما در رابط گرافیکی می‌توانیم فقط فایل موردنظر را انتخاب و Stage کنیم.

این قابلیت زمانی مفید است که تعداد زیادی فایل تغییر کرده باشند، اما بخواهیم فقط بعضی از آن‌ها را Commit کنیم.

### **4.3. مشاهده تاریخچه Commitها**

بسیاری از Git GUI Clientها تاریخچه Repository را به‌صورت نمودار نمایش می‌دهند.

[Git - GUI Clients](https://images.openai.com/static-rsc-4/zYR-88HblqpuaBhGoNSquqUjvpUPlrCmwOWyOTn2x44ChZiw5Xgyz1TsLOWVXiM8ePEx5U8akG1Y4O0n2RhrtmCu3Dn1kMyRLIZJ8KIVe5-oJ63tFKqWXOHVWN7coOmbxbqH34ljykNBdHPguFZd-nItBZAOjWvuUudOjj12cmk?purpose=inline)

[git-scm.com](https://git-scm.com/tools/guis?os=android&utm_source=chatgpt.com)

در این نمودار می‌توانیم موارد زیر را مشاهده کنیم:

- Commitهای مختلف
    
- Branchها
    
- Mergeها
    
- ارتباط Commitها با یکدیگر
    
- مسیر توسعه پروژه

### **4.4. مدیریت آسان‌تر Branchها**

در محیط گرافیکی معمولاً می‌توانیم:

- Branch جدید ایجاد کنیم.
    
- Branch فعلی را تغییر دهیم.
    
- Branchها را Merge کنیم.
    
- Branchها را حذف کنیم.
    
- وضعیت Branchهای Remote را بررسی کنیم.
    

### **4.5. کمک به رفع Merge Conflict**

بعضی ابزارهای گرافیکی امکان مقایسه نسخه‌های مختلف یک فایل را فراهم می‌کنند.

این ویژگی باعث می‌شود تشخیص تغییرات و انتخاب نسخه موردنظر راحت‌تر باشد.

البته استفاده از GUI به معنی حذف نیاز به درک مفهوم Merge Conflict نیست.

### **4.6. کاهش نیاز به حفظ‌کردن دستورات**

برای مثال، به‌جای حفظ دستور:

```
git push -u origin feature/login
```

می‌توانیم در محیط گرافیکی Branch را انتخاب و آن را Push کنیم.

با این حال، آشنایی با دستورات Terminal همچنان ضروری است؛ چون همه ابزارها تمام قابلیت‌های Git را ارائه نمی‌کنند.

## **5. دسته‌بندی Git GUI Clients**

ابزارهای گرافیکی Git را می‌توانیم بر اساس نوع استفاده به چند گروه تقسیم کنیم.

|دسته|توضیح|نمونه|
|---|---|---|
|Dedicated Git Client|برنامه مستقل برای مدیریت Git|GitHub Desktop|
|Advanced Git Client|ابزارهای حرفه‌ای با امکانات گسترده|GitKraken|
|IDE Integration|قابلیت Git در محیط توسعه|VS Code|
|Git GUI Built-in|ابزارهای همراه Git|Git GUI|
|File Explorer Integration|یکپارچه‌سازی با فایل منیجر|TortoiseGit|

هر دسته برای نیاز متفاوتی طراحی شده است.

برای مثال، اگر فقط بخواهیم Repositoryهای GitHub را مدیریت کنیم، GitHub Desktop انتخاب ساده‌ای است.

اما اگر بخواهیم تاریخچه پیچیده Branchها را به شکل گرافیکی تحلیل کنیم، ابزارهایی مانند GitKraken قابلیت‌های بیشتری دارند.

## **6. معرفی GitHub Desktop**

[GitHub - desktop/desktop: Focus on what matters instead of fighting with Git. · GitHub](https://images.openai.com/static-rsc-4/m5cDNnnXk5GaZn_HAGVeFgp5pxkU6kSTFqfU1yif1geeiBUZW9GkpsTr5nbtZtcFEpKw4YmNfYM4FiH6YXPaRl6ZFXGjKj8GCmZLdhvpSF77PedYHgTvKzHiCXNyx63zKxPWXK5JTZZfLaJy7LnTy4pjhoQjcWNZWL33M7F_A50?purpose=inline)

**GitHub Desktop**

یک ابزار گرافیکی رایگان برای مدیریت Repositoryهای Git است که توسط GitHub ارائه می‌شود.

سیستم‌عامل‌های پشتیبانی‌شده: Windows و macOS.

وب‌سایت رسمی: [desktop.github.com](https://desktop.github.com/?utm_source=chatgpt.com)

GitHub Desktop یکی از گزینه‌های مناسب برای شروع کار با Git GUI است.

### **6.1. ویژگی‌های GitHub Desktop**

- رابط کاربری ساده
    
- اتصال مستقیم به حساب GitHub
    
- Clone کردن Repositoryها
    
- مشاهده تغییرات فایل‌ها
    
- Stage کردن فایل‌ها
    
- ایجاد Commit
    
- Push و Pull
    
- مدیریت Branchها
    
- مشاهده تاریخچه Commitها
    
- ایجاد و مدیریت Pull Request با امکانات مرتبط

### **6.2. مزایای GitHub Desktop**

- یادگیری آسان
    
- رابط کاربری ساده و خلوت
    
- یکپارچگی مناسب با GitHub
    
- مناسب برای پروژه‌های شخصی و آموزشی
    
- رایگان و متن‌باز

### **6.3. محدودیت‌های GitHub Desktop**

- امکانات پیشرفته آن نسبت به بعضی ابزارهای تخصصی محدودتر است.
    
- برای تحلیل پیچیده تاریخچه Git، ابزارهای تخصصی‌تری وجود دارند.
    
- برخی عملیات خاص Git ممکن است به Terminal نیاز داشته باشند.

### **6.4. نصب GitHub Desktop**

برای نصب:

1. وارد وب‌سایت رسمی شویم.
    
2. نسخه مناسب سیستم‌عامل خود را دریافت کنیم.
    
3. برنامه را نصب کنیم.
    
4. آن را اجرا کنیم.
    
5. با حساب GitHub وارد شویم.

[GitHub Desktop | Simple collaboration from your desktop · GitHub](https://images.openai.com/static-rsc-4/10sUVxURS9B1hZKwOn6vmBaqS9E8pdT9KwhXt5-K19shgKa3zF5Sp9nQvX4cguSgkYi_8tTVMsw370YYO-KYHmiSpBRuWcaUrAH5Yy-EhHDIqqXwPCMkPjFwXef4K1qQKK6dNCeFGamSniDW_HvBuzJpF__3Y3RZIGu01irjvTI?purpose=inline)

[github.com](https://github.com/apps/desktop?utm_source=chatgpt.com)

منابع: [GitHub Desktop Documentation](https://docs.github.com/en/desktop?utm_source=chatgpt.com) و [GitHub Desktop Official Website](https://desktop.github.com/?utm_source=chatgpt.com).

## **7. معرفی GitKraken**

[GitLens Tutorial: How to use the VS Code Extension | OpsMatters](https://images.openai.com/static-rsc-4/Qe-cI2Jfo5FvPK3z21lZPhoyPi6J40Whwykbga9zQe4q6BTv6_Rw58e2BCVDaULidELZmDKGB6PPaUK0YeWYckQobktv6SLYovYSRmeBanhoi-a8cUA0nCx2W_RRAJsr_7cmKbKg-BudJFOvZsJ-UlFy_UN0B6COR5r6pdsHhBo?purpose=inline)

**GitKraken**

یک Git Client حرفه‌ای با رابط گرافیکی پیشرفته و نمودار بصری تاریخچه Commitها.

سیستم‌عامل‌ها: Windows، macOS و Linux.

وب‌سایت رسمی: [gitkraken.com](https://www.gitkraken.com/git-client?utm_source=chatgpt.com)

GitKraken برای افرادی مناسب است که می‌خواهند ساختار Branchها و ارتباط Commitها را به‌صورت تصویری بررسی کنند.

### **7.1. ویژگی‌های GitKraken**

- نمایش گرافیکی Commit Graph
    
- مدیریت Branchها
    
- مشاهده تاریخچه تغییرات
    
- مقایسه Commitها
    
- مدیریت Merge
    
- ابزارهای حل Merge Conflict
    
- پشتیبانی از GitHub، GitLab و Bitbucket
    
- مدیریت چند Repository
    
- پشتیبانی از Git Worktree

[GitKraken’s Git Tools Free For Students - GitHub Student Dev Pack | GitKraken](https://images.openai.com/static-rsc-4/2N3Ip9Xx4QYnbGzEviG8OGWgdFI9ISVIT8BqpJ-EAvPZwj_DOg1VVpWH1HRv9SJ1IR-9dZ7EwR7Cg26QhuvCzd-1dEQdKDbUlLzMywG3VhZd7X7KhVLDPsPYz1gmeBD3WuAtsnWsFVESfKPpVAMrV5fbXvAbwY0VwSnnKjz0Y5I?purpose=inline)

[gitkraken.com](https://www.gitkraken.com/github-student-developer-pack-bundle?utm_source=chatgpt.com)

### **7.2. Commit Graph چیست؟**

یکی از مهم‌ترین قابلیت‌های GitKraken، نمایش Commit Graph است.

فرض کنیم سه Branch داریم:

```
main
  |
  A
  |
  B
  |\
  | \
  |  C
  |  |
  |  D
  | /
  E
  |
  F
```

در این نمودار:

- هر حرف نماینده یک Commit است.
    
- مسیرهای جداشده نشان‌دهنده Branchهای مختلف هستند.
    
- اتصال مجدد مسیرها نشان‌دهنده Merge است.

GitKraken این ساختار را به‌صورت گرافیکی نمایش می‌دهد و به ما کمک می‌کند تاریخچه پیچیده پروژه را راحت‌تر درک کنیم.

### **7.3. مزایای GitKraken**

- نمودار تاریخچه بسیار قابل‌فهم
    
- مدیریت بصری Branchها
    
- امکانات مناسب برای Merge و Conflict
    
- پشتیبانی از چند سرویس Git
    
- مناسب برای پروژه‌های چندشاخه‌ای

### **7.4. محدودیت‌های GitKraken**

- برخی امکانات نیازمند اشتراک پولی هستند.
    
- رابط کاربری آن ممکن است برای افراد کاملاً مبتدی کمی پیچیده باشد.
    
- نسبت به ابزارهای ساده‌تر، منابع بیشتری مصرف می‌کند.
    

### **7.5. نصب GitKraken**

1. وارد وب‌سایت رسمی شویم.
    
2. نسخه مناسب سیستم‌عامل را دریافت کنیم.
    
3. برنامه را نصب کنیم.
    
4. حساب کاربری را راه‌اندازی کنیم.
    
5. Repository موردنظر را باز کنیم.
    

مستندات رسمی: [GitKraken Desktop Documentation](https://help.gitkraken.com/gitkraken-desktop/gitkraken-desktop-home/?utm_source=chatgpt.com).

## **8. معرفی Sourcetree**

[Sourcetree app icon | Request Detail | Icons8](https://images.openai.com/static-rsc-4/_gHHhhbkVf-a7UAVLt-VUL6yX86uD0fTcAo7hxTuFlo-PFlxL-bTx6JXHBoxFzrFlPIgAm47Iwuzx6dwX9RmvKDrUdNC3i_SSKuwFZTGy-nCmc_wbgflrTDsJ7n5dYIeJNa7o_1Y9nPpdj9pQDXK3VnlUWLGAP4mjOPgOldG2y0?purpose=inline)

**Sourcetree**

یک Git Client رایگان از شرکت Atlassian برای مدیریت Repositoryهای Git.

سیستم‌عامل‌ها: Windows و macOS.

وب‌سایت رسمی: [Atlassian Sourcetree](https://www.atlassian.com/software/sourcetree?utm_source=chatgpt.com)

Sourcetree امکانات متنوعی برای مدیریت Git در اختیار کاربران قرار می‌دهد و برای افرادی که می‌خواهند کنترل بیشتری روی عملیات Git داشته باشند، گزینه مناسبی است.

### **8.1. ویژگی‌های Sourcetree**

- مشاهده تاریخچه Commitها
    
- مدیریت Branchها
    
- Stage کردن فایل‌ها
    
- Commit و Push
    
- Pull و Fetch
    
- مدیریت Stash
    
- اجرای Cherry-pick
    
- مقایسه تغییرات
    
- مدیریت Merge
    
- اتصال به Repositoryهای مختلف

[Repository history and code diffs | Sourcetree | Atlassian Documentation](https://images.openai.com/static-rsc-4/2EaFEHejhK0aJKVBsIGuLkahZ3__yVBkwRUOiHdxIHSGLPbNTeiVpMnwkgFMrzKvFkDjKRY9QA-ht_FSqpE2s7rBj-Ryy1H_TASOIlqdx9SIPqn_Z-jwIraarPlYu2vE1H41z2Fq8Lf0Iu8tWTnco4x0CQETZDSBMJsJMvUe-rk?purpose=inline)

[confluence.atlassian.com](https://confluence.atlassian.com/get-started-with-sourcetree/repository-history-and-code-diffs-847359147.html?utm_source=chatgpt.com)

### **8.2. Stash در Sourcetree**

فرض کنیم روی یک Branch در حال توسعه هستیم، اما می‌خواهیم موقتاً به Branch دیگری برویم.

نمی‌خواهیم تغییرات فعلی را Commit کنیم.

می‌توانیم از قابلیت Stash استفاده کنیم.

در Terminal:

```
git stash
```

در Sourcetree نیز می‌توانیم از گزینه Stash برای ذخیره موقت تغییرات استفاده کنیم.

برای بازگرداندن تغییرات:

```
git stash pop
```

### **8.3. Cherry-pick در Sourcetree**

فرض کنیم یک Commit در Branch دیگری ایجاد کرده‌ایم و فقط همان Commit را می‌خواهیم به Branch فعلی منتقل کنیم.

در Terminal:

```
git cherry-pick <commit-hash>
```

Sourcetree نیز امکان انتخاب Commit و اجرای Cherry-pick را از طریق رابط گرافیکی فراهم می‌کند.

### **8.4. مزایای Sourcetree**

- امکانات گسترده
    
- مناسب برای مدیریت Repositoryهای مختلف
    
- قابلیت مشاهده جزئیات تاریخچه
    
- پشتیبانی از عملیات پیشرفته Git
    
- رایگان برای استفاده

### **8.5. محدودیت‌های Sourcetree**

- رابط کاربری ممکن است برای مبتدیان شلوغ باشد.
    
- بعضی بخش‌ها به آشنایی قبلی با Git نیاز دارند.
    
- نسبت به GitHub Desktop ممکن است شروع کار کمی دشوارتر باشد.

منبع: [Atlassian - Sourcetree](https://www.atlassian.com/software/sourcetree?utm_source=chatgpt.com).

## **9. معرفی Git GUI**

Git GUI یک ابزار گرافیکی ساده است که همراه با توزیع Git ارائه می‌شود.

این ابزار برای انجام عملیات پایه Git طراحی شده است.

[Basics of GIT GUI. Using GIT GUI for windows for Version… | by Pawan Piumal | Medium](https://images.openai.com/static-rsc-4/QDqfj8RIs_tI1Xn2XGIc5u7Nc24Kv_YTejKBI0WlKvAwyrCfROyCsiHsbjULQwgkGCP9AfGQZgZH2wlaN4jHwT4l36SqOt5VNN8E_rRqmlthFjc6jARuqOTyoC0AWGlSSxS1Xcg3ESec3Ex2b3cZnHgCK99qeV_UzjAXzuBKw9I?purpose=inline)

[medium.com](https://medium.com/%40pawanpiumal1/basics-of-git-gui-71366702fc26?utm_source=chatgpt.com)

### **9.1. ویژگی‌های Git GUI**

- مشاهده وضعیت فایل‌ها
    
- Stage کردن تغییرات
    
- ایجاد Commit
    
- مشاهده تاریخچه
    
- مدیریت برخی عملیات Repository
    
- ارسال تغییرات به Remote

### **9.2. اجرای Git GUI در Windows**

پس از نصب Git for Windows، معمولاً می‌توانیم از منوی Start برنامه Git GUI را اجرا کنیم.

همچنین می‌توانیم در Terminal وارد پوشه Repository شویم و دستور زیر را اجرا کنیم:

```
git gui
```

برای مشاهده تاریخچه گرافیکی نیز می‌توانیم از دستور زیر استفاده کنیم:

```
gitk
```

### **9.3. تفاوت Git GUI و GitHub Desktop**

|ویژگی|Git GUI|GitHub Desktop|
|---|---|---|
|رابط کاربری|ساده و قدیمی‌تر|مدرن و ساده|
|نصب جداگانه|معمولاً همراه Git|بله|
|مدیریت Commit|بله|بله|
|ارتباط با GitHub|با تنظیمات Remote|یکپارچگی بیشتر|
|مدیریت Branch|امکانات پایه|امکانات مناسب‌تر|
|مناسب مبتدیان|قابل استفاده|بسیار مناسب|

**نکته:** Git GUI و GitHub Desktop دو نرم‌افزار متفاوت هستند. Git GUI بخشی از ابزارهای همراه Git است؛ اما GitHub Desktop یک برنامه مستقل محسوب می‌شود.

## **10. مدیریت Git در Visual Studio Code**

[Nate Herk | AI Automation - Data Science YouTube Channel | Developer Educators](https://images.openai.com/static-rsc-4/PFTeA9krpbCGXvLEk9tWAQkNXkLh4m4u3Xz_rvLKMLJKX9teJ9qCrJGysqhSBrOySDH5Pp5rn9qOfS97LuwDHm0ok2iQpOl1WriIm4TUMjD_XIW3kWQgNeGbEaeiA3_iKBF7iyBwedm_PAAh4lIQtnUSg5NDnuUQQppliYcobJA?purpose=inline)

**Visual Studio Code**

یک Code Editor محبوب که قابلیت مدیریت Git را به‌صورت داخلی ارائه می‌دهد.

سیستم‌عامل‌ها: Windows، macOS و Linux.

وب‌سایت رسمی: [code.visualstudio.com](https://code.visualstudio.com/?utm_source=chatgpt.com)

یکی از مزایای VS Code این است که برای بسیاری از عملیات Git نیازی به خروج از محیط کدنویسی نداریم.

### **10.1. پنل Source Control**

برای مشاهده امکانات Git در VS Code، از نوار کناری گزینه Source Control را انتخاب می‌کنیم.

می‌توانیم از میان‌بر زیر نیز استفاده کنیم:

```
Ctrl + Shift + G
```

[Quickstart: use source control in VS Code](https://images.openai.com/static-rsc-4/YuUoDv4-Con5MWW92xxwHTgFQzp4B9js_2cL1MdkjPkeci5P8_yu47Kmbqx3jfhQ3LwYwFKSZFE5FUCaqz_At0e_ldcUicpil46JCGoSzhFo7nQQdFmWlRzGz6J_eBu0lh6oiILcbkjCW8yxOgbVwqehMHbvGAVo3PNKQK5z0hY?purpose=inline)

[code.visualstudio.com](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git?utm_source=chatgpt.com)

در این پنل امکانات زیر در دسترس هستند:

- مشاهده فایل‌های تغییرکرده
    
- Stage کردن فایل‌ها
    
- Unstage کردن فایل‌ها
    
- نوشتن Commit Message
    
- ایجاد Commit
    
- مشاهده Branch فعلی
    
- Sync و Push و Pull
    
- مدیریت Merge Conflict

### **10.2. مشاهده تغییرات فایل‌ها**

وقتی فایلی را تغییر می‌دهیم، VS Code آن را در قسمت Changes نمایش می‌دهد.

با انتخاب فایل، تفاوت نسخه فعلی و نسخه قبلی را مشاهده می‌کنیم.

[CodeRefinery](https://images.openai.com/static-rsc-4/7s8TpspFUKfuey8oQn_CUpC2-H0rTGZWIF-gfkEFYmGlLc9oqCmu9bYciuF3TkKZjU9pvAAUNY3g8uaqQHZKX-Z5Sbs_M_BUS-7QFVOjhLrCdBQJ8joF9Dog5h4jmVwFdtgFLESChKRxuWLzBnjgMRcyCU5zNSNbFhVjAmuM-fA?purpose=inline)

[coderefinery.github.io](https://coderefinery.github.io/IDEs/01-introduction-to-dev-tools/?utm_source=chatgpt.com)

در این محیط:

- خطوط اضافه‌شده مشخص هستند.
    
- خطوط حذف‌شده مشخص هستند.
    
- می‌توانیم تغییرات را قبل از Commit بررسی کنیم.
    

### **10.3. Stage کردن فایل‌ها**

فرض کنیم دو فایل تغییر کرده‌اند:

```
index.html
style.css
```

اما فقط می‌خواهیم `index.html` را Commit کنیم.

در پنل Source Control، کنار فایل `index.html` روی علامت `+` کلیک می‌کنیم.

فایل به بخش Staged Changes منتقل می‌شود.

این کار معادل دستور زیر است:

```
git add index.html
```

### **10.4. ایجاد Commit**

در قسمت Message یک توضیح وارد می‌کنیم:

```
Update homepage layout
```

سپس روی Commit کلیک می‌کنیم.

این عملیات معادل دستور زیر است:

```
git commit -m "Update homepage layout"
```

### **10.5. Push و Pull**

بعد از Commit، می‌توانیم تغییرات را با Push به Remote ارسال کنیم.

برای دریافت تغییرات Remote نیز از Pull استفاده می‌کنیم.

|عملیات|مفهوم|
|---|---|
|Fetch|دریافت اطلاعات Remote|
|Pull|دریافت و ادغام تغییرات|
|Push|ارسال Commitهای محلی|
|Sync|همگام‌سازی محلی و Remote|

**نکته مهم:** Commit کردن به معنی Push کردن نیست. Commit فقط تغییرات را در تاریخچه محلی ثبت می‌کند. برای ارسال آن‌ها به GitHub باید Push انجام شود.

Visual Studio Code+1

### **10.6. مدیریت Branch در VS Code**

در نوار وضعیت پایین VS Code معمولاً نام Branch فعلی نمایش داده می‌شود.

با کلیک روی نام Branch می‌توانیم:

- Branch جدید ایجاد کنیم.
    
- Branch دیگری را انتخاب کنیم.
    
- بین Branchها جابه‌جا شویم.
    
- Branchها را مدیریت کنیم.

برای مثال، اگر روی `main` باشیم و بخواهیم یک Branch جدید بسازیم:

```
feature/new-homepage
```

می‌توانیم از گزینه Create New Branch استفاده کنیم.

### **10.7. مدیریت Merge Conflict در VS Code**

وقتی Git نتواند تغییرات دو Branch را به‌صورت خودکار ادغام کند، Merge Conflict ایجاد می‌شود.

VS Code ابزارهایی برای بررسی و رفع این تعارض ارائه می‌کند.

[visual studio code - Is it possible to change VSCode 3-way merge editor layout? - Stack Overflow](https://images.openai.com/static-rsc-4/ubyHaMt2o9LwBlTxi7UkhITjsn3SiaUdrM_GlsCeyj8nLIhRzOyj689TCZWlnOQN5ksSOn9LQ7gNlmFzRydvMp_lF9PS0H8l05mS0oy4acoTNNjbQ5KSGUFZcw8Jklwi51tzHHWHddT_3fXl711E-_7mVZXSxWtJN6SPqnbilnE?purpose=inline)

[stackoverflow.com](https://stackoverflow.com/questions/77374695/is-it-possible-to-change-vscode-3-way-merge-editor-layout?utm_source=chatgpt.com)

گزینه‌های رایج:

|گزینه|کاربرد|
|---|---|
|Accept Current Change|حفظ تغییر فعلی|
|Accept Incoming Change|حفظ تغییر ورودی|
|Accept Both Changes|حفظ هر دو تغییر|
|Compare Changes|مقایسه دو نسخه|

بعد از انتخاب یا ویرایش تغییرات، باید فایل را ذخیره و Stage کنیم و سپس عملیات Merge را تکمیل کنیم.

**هشدار:** گزینه Accept Both همیشه نتیجه صحیحی تولید نمی‌کند. گاهی لازم است کد را به‌صورت دستی ترکیب کنیم.

منبع: [VS Code - Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview/?utm_source=chatgpt.com) و [VS Code - Resolve Merge Conflicts](https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts?utm_source=chatgpt.com).

## **11. مقایسه Git GUI Clients معروف**

در این جدول ابزارهای اصلی این فصل را با یکدیگر مقایسه می‌کنیم.

|ابزار|سیستم‌عامل|کاربرد اصلی|سطح پیشنهادی|
|---|---|---|---|
|GitHub Desktop|Windows, macOS|مدیریت ساده GitHub|مبتدی|
|GitKraken|Windows, macOS, Linux|مدیریت بصری و پیشرفته|متوسط تا حرفه‌ای|
|Sourcetree|Windows, macOS|مدیریت گسترده Git|متوسط تا حرفه‌ای|
|Git GUI|Windows و سایر محیط‌های سازگار|عملیات پایه Git|مبتدی|
|VS Code Git|Windows, macOS, Linux|مدیریت Git هنگام کدنویسی|مبتدی تا حرفه‌ای|

منبع: [Git - GUI Clients](https://git-scm.com/download/gui?utm_source=chatgpt.com).

## **12. ابزارهای گرافیکی دیگر**

علاوه بر ابزارهایی که بررسی کردیم، نرم‌افزارهای دیگری نیز برای مدیریت Git وجود دارند.

[Fork: A fast and friendly git client for Mac | Product Hunt](https://images.openai.com/static-rsc-4/L07s0F4SGEJJRXFY_0ea3J-vVbGJm_zx3gd9GvK9PwYb26vFHgDokf_n9420De0dscI1-4CtWUSVnmYTm3wtrkqUWPW8GpHonAKidhoplJWDgCwYJIdOUCuSbUdYTRK70xEocYZleCokSdzeow1BZHAU42UhdmC11eAO_7SIiBY?purpose=inline)

**Fork**

یک Git Client با رابط کاربری مدرن و امکاناتی مانند Commit Graph، مدیریت Branch و مقایسه تغییرات.

[وب‌سایت رسمی Fork](https://git-fork.com/?utm_source=chatgpt.com)

[Tower — The most powerful Git client for Mac and Windows](https://images.openai.com/static-rsc-4/TAzWt3V8R7inV6CpfnOt404KGcxXDp51D0M7rDEpMZYFWdJTsIhvR2kegOn3sLv-UyDUZ6xZ3NoWdK8RpbtBog5wJVHP19FO_HaJIajZb5GBPnUW0Z6JadaglQCsKppUTI8rCqEZo9WYhoBBlHS1J_dYQ5bgqap0Wfpyrc2isFY?purpose=inline)

**Tower**

ابزار تخصصی Git با امکانات مدیریت Commit، Branch و عملیات پیشرفته.

[وب‌سایت رسمی Tower](https://www.git-tower.com/?utm_source=chatgpt.com)

[ملف:TortoiseGit logo.svg - المعرفة](https://images.openai.com/static-rsc-4/fzbXegUHaosB2jF77F2dEYKVQxC4w_o-3Li3rOkCwhPxeqrYoVzePRNf61jskancONL03fnjNhfbTqYiwcdPvvGCYIJbnIxw4fu3_Q7srrKQ20jdeXyHds2KBUcfSFQjPlTYabrQX1eTNAi7c0AUbo5AiY-WrMYhR0ZiriTTDLc?purpose=inline)

**TortoiseGit**

ابزاری برای یکپارچه‌سازی Git با Windows File Explorer؛ بسیاری از عملیات Git از طریق منوی راست‌کلیک قابل انجام هستند.

[وب‌سایت رسمی TortoiseGit](https://tortoisegit.org/?utm_source=chatgpt.com)

[GitHub - gitextensions/gitextensions: Git Extensions is a standalone UI tool for managing git repositories. It also integrates with Windows Explorer and Microsoft Visual Studio (2015/2017/2019). · GitHub](https://images.openai.com/static-rsc-4/vbnMiJCl23OvAzxItZ8YU68mUFrMg52OuO74G2Uyvu8_QdsER5sPDpfp6W2KsMyZXtlUDJOJBZKu5Nybt6MVIu8TjOU23KNOpFc_8k9uwMxWjN9YzyevdA_DmzmfR1aNjQs8QULn61ahF-Vey53vj0bgLE0Nh4IpUJVfUBb3QNk?purpose=inline)

**Git Extensions**

یک ابزار گرافیکی برای مدیریت Repository، Commit، Branch و تاریخچه Git.

[وب‌سایت رسمی Git Extensions](https://gitextensions.github.io/?utm_source=chatgpt.com)

[changelog · main · git-cola / git-cola-fedora · GitLab](https://images.openai.com/static-rsc-4/3bZDNcwVogGDZHx8K2_YTGjL6BgGKQfjcnFo1VJSsT5LDwkwAQluCa96A0_AyKAljwrRWc34tWOwMu4ZOTx1EzMf49aP9rReepdyucp105qI3QxW-yGK8fNVXVcgq9GAjpS4dk_IplQNxI_aD37PS19hN-KnIZ-jqJ8jNEecGOk?purpose=inline)

**Git Cola**

یک رابط گرافیکی متن‌باز برای مدیریت عملیات Git.

[وب‌سایت رسمی Git Cola](https://git-cola.github.io/?utm_source=chatgpt.com)

برای مشاهده فهرست کامل‌تر می‌توانیم به صفحه رسمی Git مراجعه کنیم:

[Git Official GUI Clients Directory](https://git-scm.com/tools/guis.html?utm_source=chatgpt.com).

## **13. مقایسه عملیات Git در Terminal و GUI**

یکی از مهارت‌های مهم این است که بدانیم هر دکمه در ابزار گرافیکی معادل کدام دستور Git است.

|عملیات|Terminal|GUI|
|---|---|---|
|بررسی وضعیت|`git status`|مشاهده Changes|
|افزودن فایل|`git add file`|Stage|
|افزودن همه فایل‌ها|`git add .`|Stage All|
|حذف از Staging|`git restore --staged file`|Unstage|
|ایجاد Commit|`git commit -m "message"`|Commit|
|مشاهده تاریخچه|`git log`|History / Graph|
|مشاهده تغییرات|`git diff`|Diff Viewer|
|ساخت Branch|`git branch name`|Create Branch|
|تغییر Branch|`git switch name`|Checkout / Switch|
|Merge|`git merge name`|Merge|
|دریافت اطلاعات Remote|`git fetch`|Fetch|
|دریافت و ادغام|`git pull`|Pull|
|ارسال تغییرات|`git push`|Push|
|ذخیره موقت|`git stash`|Stash|
|حذف Branch|`git branch -d name`|Delete Branch|

**نکته:** نام و محل گزینه‌ها ممکن است در نسخه‌های مختلف نرم‌افزارها متفاوت باشد.

## **14. Workflow عملی با GitHub Desktop**

در این بخش یک فرآیند کامل را با GitHub Desktop انجام می‌دهیم.

فرض کنیم یک Repository به نام `HTML-Doc` در GitHub داریم.

### **مرحله 1 - Clone کردن Repository**

ابتدا GitHub Desktop را باز می‌کنیم.

از منوی زیر:

```
File > Clone Repository
```

Repository موردنظر را انتخاب می‌کنیم.

[Descomplicando o uso do GitHub: um guia simples para pessoas leigas - DEV Community](https://images.openai.com/static-rsc-4/pd8AJhIXBVEgXPW6E8PmOTKwkMrte6F-8t6EkypmGBAT5haB0B7CxAHWBVrkuZtJnMOKC_x79g--37JuM7T9uYAU10i82OFYQpS0fm1JsfAJJNNg4VnOJnqZHndFXp8dGLzpcYhCWKvtrs4XkNTI6r1HYqHLfL9lzC7v9J182sQ?purpose=inline)

[dev.to](https://dev.to/feministech/pt-br-github-para-leigos-4i7j?utm_source=chatgpt.com)

سپس مسیر ذخیره Repository روی سیستم را مشخص می‌کنیم.

در نهایت روی Clone کلیک می‌کنیم.

### **مرحله 2 - بازکردن Repository**

بعد از Clone، Repository محلی در GitHub Desktop در دسترس خواهد بود.

از منوی زیر می‌توانیم آن را در ویرایشگر باز کنیم:

```
Repository > Open in Visual Studio Code
```

یا از File Explorer وارد پوشه Repository شویم.

### **مرحله 3 - ایجاد تغییرات**

فرض کنیم فایل زیر را تغییر می‌دهیم:

```
index.html
```

یک عنوان جدید به صفحه اضافه می‌کنیم و فایل را ذخیره می‌کنیم.

### **مرحله 4 - مشاهده تغییرات**

به GitHub Desktop بازمی‌گردیم.

در قسمت Changes فایل‌های تغییرکرده نمایش داده می‌شوند.

[Stage, commit and push changes - iDEC Resources Wiki](https://images.openai.com/static-rsc-4/boxIbPDoCX6n5RBqyqAosm_wHHiLQdFbIfCVzYIOTxHWB1jX-sIpmlxaoP2MeLWyakWRd7iINN6pYxD-Iin5ecVeoO063-R5bx9V1SEw0-cFCmwmJz5UBDAWCUllF05y10QxNrWhmaEGeZaZuFIeFGRLa95l74lCfy_NsS6S7CA?purpose=inline)

[wiki.idec.io](https://wiki.idec.io/team_wiki/push/?utm_source=chatgpt.com)

با انتخاب فایل، می‌توانیم تغییرات آن را بررسی کنیم.

### **مرحله 5 - Commit کردن**

در قسمت Summary یک پیام وارد می‌کنیم:

```
Update homepage content
```

سپس روی Commit to main کلیک می‌کنیم.

اکنون تغییرات در تاریخچه محلی ثبت شده‌اند.

### **مرحله 6 - Push کردن**

پس از Commit، گزینه Push origin را انتخاب می‌کنیم.

[GitHub Desktop | The Undo Button for Vibe Coders. - DEV Community](https://images.openai.com/static-rsc-4/7mrhmzIz6mn-ElGeh_KcksSZkmMCEU0EVhRJgDtSo5K1BEcHvXxNgQXsqB9f2NDOmYvCkjeunGO4sa6UODhddrA77TEjUIv7KulnNEtDjZynBzIRMlaiKb7wLaUrI5X_S9Vj6cvFe5yTMp1TvZRfLyXAEEskjzZjSg1ZD86LayI?purpose=inline)

[dev.to](https://dev.to/dererk_copeland_10ced0b89/github-desktop-the-undo-button-for-vibe-coders-2307?utm_source=chatgpt.com)

با این کار Commitهای محلی به GitHub ارسال می‌شوند.

### **مرحله 7 - بررسی نتیجه**

برای اطمینان از ارسال تغییرات، می‌توانیم Repository را در وب‌سایت GitHub باز کنیم.

باید Commit جدید را در تاریخچه Repository مشاهده کنیم.

## **15. Workflow حرفه‌ای با Branch در Git GUI**

یکی از کاربردهای مهم GUI، مدیریت Branchها است.

فرض کنیم می‌خواهیم قابلیت جدیدی به پروژه `HTML-Doc` اضافه کنیم.

### **مرحله 1 - ساخت Branch**

در GitHub Desktop از منوی زیر استفاده می‌کنیم:

```
Branch > New Branch
```

نام Branch:

```
feature/new-navigation
```

### **مرحله 2 - انجام تغییرات**

فایل‌های موردنیاز را ویرایش می‌کنیم.

مثلاً:

```
index.html
css/style.css
```

### **مرحله 3 - Commit**

تغییرات را بررسی می‌کنیم و Commit می‌سازیم.

```
Add new navigation menu
```

### **مرحله 4 - Push Branch**

روی Publish branch یا Push origin کلیک می‌کنیم.

اکنون Branch جدید در GitHub نیز وجود دارد.

### **مرحله 5 - ایجاد Pull Request**

در GitHub Desktop می‌توانیم گزینه Preview Pull Request یا Create Pull Request را انتخاب کنیم.

سپس وارد GitHub می‌شویم و Pull Request را ایجاد می‌کنیم.

### **مرحله 6 - Merge**

بعد از بررسی تغییرات، Pull Request را Merge می‌کنیم.

نمودار کلی:

```
main
 |
 A
 |
 B
  \
   \
    C -------- feature/new-navigation
    |
    D
    |
    v
 Pull Request
    |
    v
  Review
    |
    v
  Merge
    |
    v
   main
```

## **16. مدیریت Merge Conflict با Git GUI**

Merge Conflict زمانی اتفاق می‌افتد که Git نتواند تغییرات مختلف را به‌صورت خودکار ترکیب کند.

فرض کنیم در Branch اصلی این متن وجود دارد:

```
Welcome to HTML-Doc
```

اما در Branch دیگری آن را به این شکل تغییر داده‌ایم:

```
Welcome to My HTML Documentation
```

اگر تغییرات ناسازگار در یک بخش از فایل ایجاد شده باشند، ممکن است هنگام Merge تعارض ایجاد شود.

### **16.1. تشخیص Conflict**

ابزارهای گرافیکی معمولاً فایل‌های دارای تعارض را با وضعیت مشخص نمایش می‌دهند.

### **16.2. بررسی تغییرات**

در این مرحله باید نسخه‌های مختلف را بررسی کنیم.

برای مثال:

```
Current Change:

Welcome to HTML-Doc
```

```
Incoming Change:

Welcome to My HTML Documentation
```

### **16.3. انتخاب نتیجه**

می‌توانیم:

- نسخه فعلی را نگه داریم.
    
- نسخه ورودی را نگه داریم.
    
- هر دو را ترکیب کنیم.
    
- نتیجه نهایی را دستی بنویسیم.

### **16.4. تکمیل عملیات**

پس از حل تعارض:

1. فایل را ذخیره می‌کنیم.
    
2. تغییرات حل‌شده را Stage می‌کنیم.
    
3. وضعیت Merge را بررسی می‌کنیم.
    
4. عملیات را با Commit تکمیل می‌کنیم.

اگر در حال Rebase باشیم، روش تکمیل عملیات متفاوت است و باید مراحل Rebase را ادامه دهیم.

**نکته:** ابزار گرافیکی به ما در انتخاب تغییرات کمک می‌کند، اما تشخیص اینکه کدام نسخه از نظر منطقی صحیح است بر عهده برنامه‌نویس است.

Visual Studio Code

## **17. آیا می‌توان از چند Git GUI Client برای یک Repository استفاده کرد؟**

بله.

یک Repository می‌تواند هم‌زمان از طریق Terminal و چند ابزار گرافیکی مدیریت شود.

برای مثال:

```
                HTML-Doc
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Terminal  VS Code  GitHub Desktop
          |         |         |
          +---------+---------+
                    |
                    v
               Git Repository
                    |
                    v
                  GitHub
```

همه این ابزارها با همان Repository محلی کار می‌کنند.

### **نکات مهم هنگام استفاده از چند ابزار**

- قبل از تغییر Branch، وضعیت Repository را بررسی کنیم.
    
- تغییرات Commit نشده را بدون بررسی کنار نگذاریم.
    
- اگر در یک ابزار تغییراتی ایجاد کردیم، وضعیت را در ابزار دیگر Refresh یا بررسی کنیم.
    
- عملیات هم‌زمان روی یک Repository را بدون درک وضعیت Git انجام ندهیم.
    
- از اجرای چند عملیات متداخل مانند Merge و Rebase به‌صورت هم‌زمان خودداری کنیم.

**مثال:** می‌توانیم فایل‌ها را در VS Code ویرایش کنیم، Commit را در GitHub Desktop انجام دهیم و برای بررسی جزئیات تاریخچه از Terminal استفاده کنیم.

این روش کاملاً امکان‌پذیر است.

## **18. اشتباهات رایج هنگام استفاده از Git GUI**

|اشتباه|توضیح|راه‌حل|
|---|---|---|
|تصور اینکه Save همان Commit است|ذخیره فایل، تغییر را در تاریخچه Git ثبت نمی‌کند|Stage و Commit انجام دهیم|
|تصور اینکه Commit همان Push است|Commit فقط محلی است|Push را جداگانه انجام دهیم|
|Stage کردن همه فایل‌ها|ممکن است فایل‌های ناخواسته وارد Commit شوند|قبل از Commit بررسی کنیم|
|انتخاب Branch اشتباه|ممکن است تغییرات در Branch دیگری ثبت شوند|Branch فعال را بررسی کنیم|
|حذف اشتباهی تغییرات|Discard ممکن است کارهای ثبت‌نشده را حذف کند|قبل از Discard نسخه پشتیبان بگیریم|
|نادیده‌گرفتن Conflict|ممکن است عملیات Merge ناقص باقی بماند|تمام تعارض‌ها را حل کنیم|
|خطای Authentication|اعتبارسنجی GitHub درست تنظیم نشده است|حساب یا SSH را بررسی کنیم|
|عدم نمایش تغییرات|برنامه وضعیت Repository را Refresh نکرده است|Repository را Refresh کنیم|

### **18.1. تفاوت Discard و Unstage**

این دو عملیات را نباید با یکدیگر اشتباه بگیریم.

**Unstage:**

فایل را از Staging Area خارج می‌کند، اما تغییرات آن را حذف نمی‌کند.

معادل:

```
git restore --staged file.txt
```

**Discard Changes:**

تغییرات ثبت‌نشده فایل را دور می‌اندازد و آن را به نسخه قبلی بازمی‌گرداند.

معادل رایج:

```
git restore file.txt
```

هشدار

Discard ممکن است باعث از دست رفتن تغییرات شود. قبل از اجرای آن، مطمئن شویم که به تغییرات نیاز نداریم.

Visual Studio Code

## **19. Best Practices برای استفاده از Git GUI**

1. همیشه قبل از Commit، Diff فایل‌ها را بررسی کن.
    
2. برای هر Commit یک پیام واضح بنویس.
    
3. فایل‌های غیرضروری را وارد Staging Area نکن.
    
4. قبل از Push، Branch فعال را بررسی کن.
    
5. برای قابلیت‌های جدید از Branch جداگانه استفاده کن.
    
6. قبل از Merge، تغییرات را بررسی و تست کن.
    
7. تغییرات مهم را بدون بررسی Discard نکن.
    
8. برای عملیات پیچیده، از Terminal نیز استفاده کن.
    
9. از ابزارهای رسمی و به‌روز استفاده کن.
    
10. دستورات اصلی Git را یاد بگیر و صرفاً به GUI وابسته نباش.

## **20. انتخاب ابزار مناسب**

برای انتخاب Git GUI Client بهتر است ابتدا نیاز خود را مشخص کنیم.

|نیاز|ابزار پیشنهادی|
|---|---|
|شروع یادگیری Git|GitHub Desktop|
|مدیریت Repositoryهای GitHub|GitHub Desktop|
|مشاهده گرافیکی Commitها|GitKraken|
|مدیریت عملیات پیشرفته Git|GitKraken یا Sourcetree|
|کدنویسی و مدیریت Git در یک محیط|VS Code|
|انجام عملیات پایه بدون نصب نرم‌افزار جداگانه|Git GUI|
|مدیریت Git از Windows Explorer|TortoiseGit|

### **پیشنهاد برای یادگیری**

بهتر است حداقل با این دو محیط کار کنیم:

**GitHub Desktop:** برای یادگیری گردش کار گرافیکی Git.

**VS Code:** برای مدیریت Git در کنار کدنویسی.

در کنار آن‌ها، Terminal را نیز حفظ کنیم تا بتوانیم عملیات پیشرفته را انجام دهیم و در صورت بروز مشکل، محدود به امکانات GUI نباشیم.

## **21. جدول مرجع اصطلاحات GUI**

|اصطلاح|مفهوم|
|---|---|
|GUI|رابط کاربری گرافیکی|
|Git Client|نرم‌افزار تعامل با Git|
|Repository|مخزن پروژه|
|Changes|فایل‌های تغییرکرده|
|Stage|افزودن تغییرات به Staging Area|
|Unstage|خارج‌کردن تغییرات از Staging|
|Commit|ثبت تغییرات در تاریخچه محلی|
|Push|ارسال Commitها به Remote|
|Pull|دریافت و ادغام تغییرات Remote|
|Fetch|دریافت اطلاعات Remote|
|Branch|شاخه توسعه|
|Checkout|تغییر یا انتخاب Branch|
|Merge|ادغام Branchها|
|Conflict|تعارض تغییرات|
|Diff|مقایسه تغییرات|
|Commit Graph|نمودار تاریخچه Commitها|
|Stash|ذخیره موقت تغییرات|
|Cherry-pick|انتقال یک Commit مشخص|
|Discard|دور انداختن تغییرات ثبت‌نشده|
|Sync|همگام‌سازی محلی و Remote|

## **22. تمرین‌های فصل**

### **تمرین 1 - نصب GitHub Desktop**

1. GitHub Desktop را نصب کن.
    
2. با حساب GitHub وارد شو.
    
3. یک Repository موجود را Clone کن.
    
4. Repository را باز کن.
    
5. نام Repository و Branch فعال را پیدا کن.
    

### **تمرین 2 - Commit گرافیکی**

در Repository تمرین قبل:

1. یک فایل جدید بساز.
    
2. آن را ذخیره کن.
    
3. تغییرات را در GitHub Desktop مشاهده کن.
    
4. فایل را Stage کن.
    
5. یک Commit با پیام مناسب بساز.
    
6. Commit را در History بررسی کن.

### **تمرین 3 - Push و Pull**

1. تغییرات محلی ایجاد کن.
    
2. آن‌ها را Commit کن.
    
3. با GitHub Desktop به GitHub Push کن.
    
4. یک فایل را از طریق وب‌سایت GitHub تغییر بده.
    
5. با GitHub Desktop تغییرات جدید را Fetch و Pull کن.

### **تمرین 4 - مدیریت Branch**

یک Branch جدید با نام زیر بساز:

```
feature/update-readme
```

سپس:

1. فایل README را تغییر بده.
    
2. Commit بساز.
    
3. Branch را Push کن.
    
4. یک Pull Request ایجاد کن.
    
5. تغییرات را Merge کن.

### **تمرین 5 - مقایسه Git GUI و Terminal**

عملیات زیر را ابتدا در GitHub Desktop و سپس در Terminal انجام بده:

- Stage
    
- Commit
    
- Push
    
- Pull
    
- Create Branch

هدف این است که معادل هر عملیات گرافیکی را در دستورات Git تشخیص بدهی.

## **23. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

بعد از نصب GitHub Desktop و ورود به حساب، از مسیر زیر Repository را Clone می‌کنیم:

```
File > Clone Repository
```

سپس Repository و مسیر محلی را انتخاب می‌کنیم.

### **پاسخ تمرین 2**

پس از ایجاد فایل:

```
git status
```

در GitHub Desktop فایل در بخش Changes دیده می‌شود.

بعد از Stage و نوشتن پیام Commit، تغییرات را ثبت می‌کنیم.

معادل دستوری:

```
git add .
git commit -m "Add new file"
```

### **پاسخ تمرین 3**

بعد از Commit:

```
git push origin main
```

برای دریافت تغییرات جدید:

```
git fetch origin
git pull origin main
```

### **پاسخ تمرین 4**

ساخت Branch:

```
git switch -c feature/update-readme
```

پس از تغییر README:

```
git add README.md
git commit -m "Update README"
git push -u origin feature/update-readme
```

سپس Pull Request را ایجاد و بعد از بررسی Merge می‌کنیم.

### **پاسخ تمرین 5**

|عملیات|دستور|
|---|---|
|Stage|`git add .`|
|Commit|`git commit -m "message"`|
|Push|`git push`|
|Pull|`git pull`|
|Create Branch|`git switch -c branch-name`|

## **24. Mini Project - مدیریت HTML-Doc با GitHub Desktop و VS Code**

پروژه عملی

در این پروژه می‌خواهیم Repository آموزشی `HTML-Doc` را با دو ابزار GitHub Desktop و VS Code مدیریت کنیم.

### **هدف پروژه**

- مدیریت Repository با GitHub Desktop
    
- ویرایش فایل‌ها با VS Code
    
- مشاهده تغییرات
    
- Stage و Commit
    
- ساخت Branch
    
- Push و Pull
    
- ایجاد Pull Request

### **مرحله 1 - Clone کردن Repository**

GitHub Desktop را باز کن و Repository زیر را Clone کن:

```
HTML-Doc
```

### **مرحله 2 - بازکردن در VS Code**

از منوی Repository گزینه زیر را انتخاب کن:

```
Open in Visual Studio Code
```

### **مرحله 3 - ایجاد تغییرات**

فایل `README.md` را باز کن و بخش زیر را به آن اضافه کن:

```
## Git GUI Clients

This repository is managed using GitHub Desktop and Visual Studio Code.
```

فایل را ذخیره کن.

### **مرحله 4 - بررسی تغییرات**

به GitHub Desktop برگرد.

فایل `README.md` باید در بخش Changes نمایش داده شود.

Diff را بررسی کن.

### **مرحله 5 - ایجاد Branch**

از منوی Branch یک Branch جدید بساز:

```
feature/git-gui-documentation
```

### **مرحله 6 - Commit**

پیام زیر را وارد کن:

```
Add Git GUI documentation
```

سپس Commit را ایجاد کن.

### **مرحله 7 - Push**

روی Publish branch کلیک کن.

اکنون Branch در GitHub نیز وجود دارد.

### **مرحله 8 - Pull Request**

یک Pull Request ایجاد کن و تغییرات را بررسی کن.

### **مرحله 9 - Merge**

بعد از بررسی، Pull Request را Merge کن.

### **مرحله 10 - همگام‌سازی**

به Branch اصلی برگرد و تغییرات جدید را دریافت کن.

معادل دستوری:

```
git switch main
git pull origin main
```

خروجی مورد انتظار

در پایان باید بتوانی یک Repository واقعی را با ترکیب GitHub Desktop و VS Code مدیریت کنی و تمام مراحل توسعه تا Merge را انجام بدهی.

## **25. سؤالات مرور و مصاحبه**

1. Git GUI Client چیست؟
    
2. تفاوت Git و Git GUI Client چیست؟
    
3. چرا از ابزارهای گرافیکی Git استفاده می‌کنیم؟
    
4. تفاوت GitHub Desktop و GitKraken چیست؟
    
5. GitKraken چه کاربردی دارد؟
    
6. Commit Graph چیست؟
    
7. Sourcetree چه قابلیت‌هایی دارد؟
    
8. Git GUI چیست؟
    
9. Git GUI چه تفاوتی با GitHub Desktop دارد؟
    
10. پنل Source Control در VS Code چه کاربردی دارد؟
    
11. تفاوت Stage و Commit چیست؟
    
12. تفاوت Commit و Push چیست؟
    
13. چگونه در VS Code یک فایل را Stage می‌کنیم؟
    
14. چگونه در Git GUI یک Branch جدید می‌سازیم؟
    
15. Merge Conflict چیست؟
    
16. Discard و Unstage چه تفاوتی دارند؟
    
17. آیا می‌توان یک Repository را هم‌زمان با Terminal و GUI مدیریت کرد؟
    
18. چرا یادگیری دستورات Terminal با وجود استفاده از GUI اهمیت دارد؟
    
19. چه زمانی بهتر است از GitKraken یا Sourcetree استفاده کنیم؟
    
20. آیا Git GUI Clientها جایگزین Git هستند؟

## **26. جمع‌بندی فصل**

در این فصل با ابزارهای گرافیکی مدیریت Git آشنا شدیم.

مهم‌ترین ابزارهایی که بررسی کردیم:

- GitHub Desktop
    
- GitKraken
    
- Sourcetree
    
- Git GUI
    
- Visual Studio Code
    
- Fork
    
- Tower
    
- TortoiseGit

همچنین یاد گرفتیم که:

- GUI روشی گرافیکی برای تعامل با Git است.
    
- می‌توانیم Stage، Commit، Push و Pull را با رابط گرافیکی انجام دهیم.
    
- ابزارهای گرافیکی امکان مشاهده تاریخچه و Branchها را فراهم می‌کنند.
    
- بعضی ابزارها برای مدیریت Merge Conflict امکانات ویژه دارند.
    
- یک Repository می‌تواند با چند Git Client مدیریت شود.
    
- GUI جایگزین دانش Git و Terminal نیست.

**مفهوم اصلی فصل:**

```
             Git
              |
      +-------+-------+
      |       |       |
      v       v       v
   Terminal  GUI     IDE
              |
       +------+------+
       |      |      |
       v      v      v
    Stage  Commit   Push
       |      |      |
       +------+------+
              |
              v
         Repository
```

---