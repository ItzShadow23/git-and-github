# **فصل 4 - تنظیم و تغییر آدرس Repository راه دور در Git (Git Set Remote)**

## **1. مقدمه**

در فصل‌های قبل یاد گرفتیم چگونه یک Repository محلی را به GitHub متصل کنیم و از SSH برای برقراری ارتباط امن استفاده کنیم.

در این فصل می‌خواهیم با نحوه تنظیم و تغییر آدرس Repository راه دور آشنا شویم.

گاهی ممکن است:

- یک Repository را با HTTPS متصل کرده باشیم و بخواهیم از SSH استفاده کنیم.
- آدرس Repository در GitHub تغییر کرده باشد.
- Repository را به حساب یا سازمان دیگری منتقل کرده باشیم.
- بخواهیم آدرس Remote مربوط به `origin` را اصلاح کنیم.
- بخواهیم برای دریافت و ارسال اطلاعات از آدرس‌های متفاوتی استفاده کنیم.

دستور اصلی این فصل:

```
git remote set-url origin <new-url>
```

این دستور آدرس Remote موجود را تغییر می‌دهد.

## **2. Remote در Git چیست؟**

Remote به یک Repository راه دور اشاره می‌کند که معمولاً روی سرویسی مانند GitHub، GitLab یا Bitbucket قرار دارد.

برای مثال، Repository محلی شما ممکن است به Repository زیر متصل باشد:

```
https://github.com/username/HTML-Doc.git
```

Git این آدرس را با یک نام مشخص ذخیره می‌کند.

نام متداول Remote اصلی:

```
origin
```

بنابراین به‌جای استفاده مکرر از آدرس کامل، می‌توانیم از نام `origin` استفاده کنیم.

مثال:

```
git fetch origin
```

```
git push origin main
```

**نکته:** `origin` نام قراردادی Remote است و یک نام اجباری یا کلمه رزروشده محسوب نمی‌شود.

GitHub+1

## **3. آدرس Remote چیست؟**

هر Repository راه دور دارای یک URL است که Git از آن برای برقراری ارتباط استفاده می‌کند.

دو روش رایج برای اتصال به GitHub عبارت‌اند از:

### **HTTPS**

```
https://github.com/username/HTML-Doc.git
```

### **SSH**

```
git@github.com:username/HTML-Doc.git
```

هر دو آدرس به یک Repository اشاره می‌کنند، اما روش احراز هویت آن‌ها متفاوت است.

|ویژگی|HTTPS|SSH|
|---|---|---|
|ساختار آدرس|`https://...`|`git@github.com:...`|
|احراز هویت|Token یا Credential Manager|SSH Key|
|تنظیم اولیه|معمولاً ساده‌تر|نیازمند تنظیم SSH|
|کاربرد|اتصال عمومی|اتصال با کلید SSH|

برای اطلاعات بیشتر می‌توانید مستندات [GitHub درباره Remote Repositoryها](https://docs.github.com/en/get-started/git-basics/about-remote-repositories?utm_source=chatgpt.com) را مطالعه کنید.

GitHub Docs+1

## **4. دستور git remote set-url**

این دستور برای تغییر آدرس یک Remote موجود استفاده می‌شود.

### **Syntax**

```
git remote set-url <remote-name> <new-url>
```

اجزای دستور:

|بخش|کاربرد|
|---|---|
|`git`|اجرای Git|
|`remote`|مدیریت Remoteها|
|`set-url`|تغییر آدرس Remote|
|`<remote-name>`|نام Remote موردنظر|
|`<new-url>`|آدرس جدید Repository|

مثال:

```
git remote set-url origin https://github.com/username/HTML-Doc.git
```

در این مثال، آدرس Remote با نام `origin` تغییر می‌کند.

**نکته مهم:** این دستور Remote جدید ایجاد نمی‌کند؛ فقط آدرس Remote موجود را تغییر می‌دهد.

GitHub Docs+1

## **5. بررسی Remote قبل از تغییر**

قبل از تغییر آدرس، بهتر است وضعیت فعلی Remote را بررسی کنیم.

دستور:

```
git remote -v
```

خروجی فرضی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

در این خروجی:

- نام Remote برابر `origin` است.
- آدرس فعلی از نوع HTTPS است.
- آدرس برای Fetch و Push یکسان است.

### **تفاوت git remote و git remote -v**

```
git remote
```

فقط نام Remoteها را نمایش می‌دهد.

```
git remote -v
```

نام و آدرس Remoteها را نمایش می‌دهد.

|دستور|خروجی|
|---|---|
|`git remote`|نام Remoteها|
|`git remote -v`|نام و URL مربوط به Remoteها|

## **6. تغییر آدرس Remote از HTTPS به SSH**

یکی از کاربردهای اصلی این دستور، تغییر روش اتصال از HTTPS به SSH است.

فرض کنید Repository شما در حال حاضر با HTTPS متصل شده است.

### **مرحله 1: بررسی آدرس فعلی**

```
git remote -v
```

خروجی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

### **مرحله 2: تغییر آدرس به SSH**

```
git remote set-url origin git@github.com:username/HTML-Doc.git
```

### **مرحله 3: بررسی نتیجه**

```
git remote -v
```

خروجی:

```
origin  git@github.com:username/HTML-Doc.git (fetch)
origin  git@github.com:username/HTML-Doc.git (push)
```

اکنون Remote شما از SSH استفاده می‌کند.

[GitHub : Permission denied(public key) | by DorianDelaval | Medium](https://images.openai.com/static-rsc-4/zIxwtmJ2ZRVeFTi5HkD7GstClY4hwpZTCBkLWzUUJjGyYzq6FfklvgFU_-kVgCpwCvZBZvvcELO2YON9JCQ6kUeKcB0kD29w8XSBOJt4MoO9A7zFafJ2YDn629jSotYtqLzeipgMwwNuv6flJttGLBVMJQPetou9pLXWRjzapSI?purpose=inline)

[medium.com](https://medium.com/%40doriandelaval/github-permission-denied-public-key-89bb3ec022d?utm_source=chatgpt.com)

**نکته:** تغییر آدرس Remote هیچ تغییری در فایل‌ها، Commitها و Branchهای محلی شما ایجاد نمی‌کند. فقط مقصد ارتباطی Git تغییر می‌کند.

GitHub Docs+1

## **7. تغییر آدرس Remote از SSH به HTTPS**

این فرایند برعکس حالت قبلی است.

فرض کنید Remote شما با SSH تنظیم شده است:

```
git@github.com:username/HTML-Doc.git
```

می‌خواهید آن را به HTTPS تغییر دهید.

### **مرحله 1: بررسی آدرس فعلی**

```
git remote -v
```

### **مرحله 2: تغییر آدرس**

```
git remote set-url origin https://github.com/username/HTML-Doc.git
```

### **مرحله 3: بررسی نتیجه**

```
git remote -v
```

خروجی:

```
origin  https://github.com/username/HTML-Doc.git (fetch)
origin  https://github.com/username/HTML-Doc.git (push)
```

اکنون اتصال شما از HTTPS استفاده می‌کند.

**نکته امنیتی:** GitHub برای عملیات Git از طریق HTTPS، احراز هویت با Personal Access Token یا Credential Manager را پشتیبانی می‌کند. رمز عبور معمول حساب GitHub برای این نوع احراز هویت قابل استفاده نیست.

GitHub Docs+1

## **8. تغییر آدرس Remoteهای مختلف**

فرض کنید Repository محلی شما چند Remote دارد:

```
origin
backup
upstream
```

می‌توانید آدرس هرکدام را به‌صورت مستقل تغییر دهید.

### **تغییر origin**

```
git remote set-url origin https://github.com/username/project.git
```

### **تغییر backup**

```
git remote set-url backup git@github.com:username/project-backup.git
```

### **تغییر upstream**

```
git remote set-url upstream https://github.com/company/project.git
```

برای بررسی همه Remoteها:

```
git remote -v
```

**نکته:** در دستور `set-url` باید نام Remote موجود را دقیق وارد کنید.

## **9. تفاوت git remote add و git remote set-url**

این دو دستور از مهم‌ترین دستورات مدیریت Remote هستند.

### **git remote add**

برای افزودن Remote جدید استفاده می‌شود.

```
git remote add origin https://github.com/username/project.git
```

### **git remote set-url**

برای تغییر آدرس Remote موجود استفاده می‌شود.

```
git remote set-url origin git@github.com:username/project.git
```

### **مقایسه**

|ویژگی|`remote add`|`remote set-url`|
|---|---|---|
|افزودن Remote جدید|بله|خیر|
|تغییر آدرس Remote|خیر|بله|
|نیاز به Remote موجود|خیر|بله|
|ایجاد نام Remote|بله|خیر|
|تغییر URL قبلی|خیر|بله|

مثال کاربردی:

اگر دستور زیر را اجرا کنید:

```
git remote add origin https://github.com/user/project.git
```

و Remote با نام `origin` از قبل وجود داشته باشد، خطا دریافت می‌کنید.

در چنین شرایطی، اگر قصد تغییر آدرس را دارید، باید از دستور زیر استفاده کنید:

```
git remote set-url origin https://github.com/user/new-project.git
```

GitHub+1

## **10. تنظیم URL جداگانه برای Fetch و Push**

Git این امکان را فراهم می‌کند که آدرس دریافت اطلاعات و ارسال اطلاعات متفاوت باشد.

به‌طور معمول، هر دو عملیات از یک URL استفاده می‌کنند:

```
origin  https://github.com/username/project.git (fetch)
origin  https://github.com/username/project.git (push)
```

اما گاهی ممکن است بخواهید:

- اطلاعات را از یک Repository دریافت کنید.
- Commitها را به Repository دیگری ارسال کنید.

برای چنین شرایطی می‌توان Push URL جداگانه تعریف کرد.

### **تنظیم Push URL**

```
git remote set-url --push origin git@github.com:username/project-publish.git
```

در این مثال:

- آدرس Fetch همان آدرس قبلی باقی می‌ماند.
- آدرس Push به Repository جدید تغییر می‌کند.

### **بررسی نتیجه**

```
git remote -v
```

خروجی فرضی:

```
origin  https://github.com/username/project-source.git (fetch)
origin  git@github.com:username/project-publish.git (push)
```

### **حذف Push URL اختصاصی**

اگر بخواهید Git دوباره از URL اصلی برای Push استفاده کند:

```
git config --unset-all remote.origin.pushurl
```

سپس:

```
git remote -v
```

**نکته پیشرفته:** آدرس Fetch و Push می‌توانند متفاوت باشند، اما باید به یک جریان کاری منطقی تعلق داشته باشند. اگر می‌خواهید از یک Repository دریافت کنید و به یک Repository مستقل دیگر ارسال کنید، معمولاً تعریف دو Remote مجزا شفاف‌تر است.

git-remote Documentation+1

## **11. تغییر URL با استفاده از old URL**

دستور `git remote set-url` یک قابلیت پیشرفته‌تر نیز دارد.

می‌توانیم مشخص کنیم کدام URL قبلی باید با URL جدید جایگزین شود.

### **Syntax**

```
git remote set-url <remote-name> <new-url> <old-url>
```

مثال:

```
git remote set-url origin https://github.com/user/new-project.git https://github.com/user/old-project.git
```

در این مثال، Git تلاش می‌کند URL قدیمی مشخص‌شده را با URL جدید جایگزین کند.

این قابلیت زمانی مفید است که یک Remote چند URL داشته باشد و بخواهید URL مشخصی را تغییر دهید.

برای استفاده معمول، همان شکل ساده دستور کافی است:

```
git remote set-url origin <new-url>
```

git-remote Documentation

## **12. مشاهده URL یک Remote مشخص**

اگر بخواهید فقط URL یک Remote را مشاهده کنید، می‌توانید از دستور زیر استفاده کنید:

```
git remote get-url origin
```

خروجی:

```
git@github.com:username/HTML-Doc.git
```

برای مشاهده URL مربوط به Push:

```
git remote get-url --push origin
```

این دستور برای بررسی مقصد ارسال Commitها کاربرد دارد.

### **مقایسه دستورات**

|دستور|کاربرد|
|---|---|
|`git remote -v`|مشاهده تمام Remoteها|
|`git remote get-url origin`|مشاهده URL دریافت Remote|
|`git remote get-url --push origin`|مشاهده URL ارسال Remote|
|`git remote show origin`|مشاهده اطلاعات تفصیلی Remote|

## **13. خطاهای رایج هنگام تغییر Remote**

### **خطای 1: No such remote**

نمونه:

```
fatal: No such remote 'origin'
```

**علت:** Remote با نام `origin` در Repository وجود ندارد.

بررسی:

```
git remote
```

راه‌حل:

اگر Remote وجود ندارد، آن را اضافه کنید:

```
git remote add origin https://github.com/username/project.git
```

یا اگر Remote با نام دیگری وجود دارد، نام صحیح را در دستور استفاده کنید.

### **خطای 2: اشتباه وارد کردن URL**

ممکن است آدرس جدید اشتباه باشد.

برای مثال:

```
git remote set-url origin git@github.com:username/wrong-name.git
```

در این حالت، تغییر URL ممکن است با موفقیت انجام شود، اما هنگام Fetch یا Push با خطای Repository not found مواجه شوید.

راه‌حل:

```
git remote -v
```

آدرس را بررسی و در صورت نیاز اصلاح کنید.

### **خطای 3: Permission denied (publickey)**

نمونه:

```
git@github.com: Permission denied (publickey).
```

**علت:** احراز هویت SSH موفق نیست.

بررسی:

```
ssh -T git@github.com
```

همچنین کلیدهای SSH و ثبت Public Key در GitHub را بررسی کنید.

### **خطای 4: Repository not found**

نمونه:

```
ERROR: Repository not found.
```

دلایل احتمالی:

- Repository حذف شده است.
- آدرس اشتباه است.
- نام حساب یا سازمان اشتباه است.
- مجوز دسترسی به Repository خصوصی را ندارید.

### **خطای 5: URL تغییر کرده اما Push انجام نمی‌شود**

تغییر URL به‌تنهایی دسترسی ایجاد نمی‌کند.

اگر به Repository مقصد مجوز نوشتن نداشته باشید، حتی با URL صحیح نیز Push موفق نخواهد شد.

در این شرایط موارد زیر را بررسی کنید:

```
git remote -v
```

```
git status
```

```
ssh -T git@github.com
```

و در نهایت مجوز دسترسی حساب خود را بررسی کنید.

GitHub Docs+1

## **14. Best Practices**

برای مدیریت صحیح Remoteها:

1. قبل از تغییر URL، با `git remote -v` وضعیت فعلی را بررسی کنید.
    
2. از نام‌های واضح برای Remoteها استفاده کنید.
    
3. هنگام تغییر URL، آدرس را مستقیماً از GitHub دریافت کنید.
    
4. بعد از تغییر، حتماً URL جدید را بررسی کنید.
    
5. برای تغییر HTTPS به SSH از `set-url` استفاده کنید.
    
6. برای تغییر SSH به HTTPS نیز از همان دستور استفاده کنید.
    
7. بین Fetch URL و Push URL تفاوت قائل شوید.
    
8. اگر دو Repository مستقل دارید، معمولاً آن‌ها را با دو Remote مجزا مدیریت کنید.
    
9. قبل از Push، مطمئن شوید مقصد صحیح است.
    
10. به خاطر داشته باشید تغییر URL به معنی تغییر دسترسی‌ها نیست.

## **15. جدول مرجع دستورات**

|دستور|کاربرد|
|---|---|
|`git remote`|نمایش نام Remoteها|
|`git remote -v`|نمایش URLها|
|`git remote add origin URL`|افزودن Remote|
|`git remote set-url origin URL`|تغییر URL|
|`git remote set-url --push origin URL`|تغییر Push URL|
|`git remote get-url origin`|دریافت Fetch URL|
|`git remote get-url --push origin`|دریافت Push URL|
|`git remote show origin`|مشاهده اطلاعات Remote|
|`git remote rename origin new-name`|تغییر نام Remote|
|`git remote remove origin`|حذف Remote|
|`git config --unset-all remote.origin.pushurl`|حذف Push URL اختصاصی|

## **16. واژه‌نامه فصل**

|اصطلاح|معنی|
|---|---|
|Remote|مخزن راه دور|
|Remote URL|آدرس مخزن راه دور|
|`origin`|نام متداول Remote اصلی|
|`set-url`|تغییر آدرس Remote|
|Fetch URL|آدرس دریافت اطلاعات|
|Push URL|آدرس ارسال اطلاعات|
|HTTPS|پروتکل ارتباطی امن مبتنی بر HTTP|
|SSH|پروتکل ارتباطی امن|
|Upstream|مخزن یا Branch مرجع|
|Authentication|احراز هویت|
|Credential Manager|ابزار مدیریت اعتبارنامه|
|Personal Access Token|توکن دسترسی شخصی|

## **17. تمرین‌های فصل**

### **تمرین 1: تغییر HTTPS به SSH**

یک Repository انتخاب کنید که با HTTPS متصل شده است.

وظایف:

1. URL فعلی را مشاهده کنید.
    
2. URL را به SSH تغییر دهید.
    
3. نتیجه را بررسی کنید.

### **تمرین 2: تغییر SSH به HTTPS**

یک Repository که با SSH متصل شده است انتخاب کنید.

آن را به HTTPS تغییر دهید.

### **تمرین 3: مدیریت Fetch و Push**

یک Repository با نام `origin` تعریف کنید.

سپس:

1. Fetch URL را روی Repository اصلی قرار دهید.
    
2. Push URL را روی Repository دیگری تنظیم کنید.
    
3. با `git remote -v` نتیجه را بررسی کنید.

### **تمرین 4: عیب‌یابی**

فرض کنید دستور زیر را اجرا کرده‌اید:

```
git remote set-url upstream https://github.com/user/project.git
```

و خطای زیر دریافت شده است:

```
fatal: No such remote 'upstream'
```

علت خطا چیست و چگونه آن را برطرف می‌کنید؟

## **18. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
git remote -v
```

```
git remote set-url origin git@github.com:username/project.git
```

```
git remote -v
```

### **پاسخ تمرین 2**

```
git remote set-url origin https://github.com/username/project.git
```

### **پاسخ تمرین 3**

تنظیم Fetch URL:

```
git remote set-url origin https://github.com/user/project-source.git
```

تنظیم Push URL:

```
git remote set-url --push origin git@github.com:user/project-publish.git
```

بررسی:

```
git remote -v
```

### **پاسخ تمرین 4**

دلیل خطا این است که Remote با نام `upstream` وجود ندارد.

ابتدا Remoteهای موجود را بررسی می‌کنیم:

```
git remote -v
```

اگر قصد ایجاد Remote جدید را داریم:

```
git remote add upstream https://github.com/user/project.git
```

اگر Remote دیگری با نام متفاوت وجود دارد و قصد تغییر آن را داریم، باید نام صحیح آن را استفاده کنیم.

## **19. Mini Project - مدیریت آدرس Remote یک Repository**

پروژه عملی

در این پروژه می‌خواهیم یک Repository را بین HTTPS و SSH جابه‌جا کنیم و تنظیمات آن را بررسی کنیم.

### **مرحله 1: بررسی Repository**

وارد پوشه پروژه شوید:

```
cd HTML-Doc
```

سپس:

```
git remote -v
```

### **مرحله 2: تغییر به HTTPS**

```
git remote set-url origin https://github.com/username/HTML-Doc.git
```

### **مرحله 3: بررسی تغییر**

```
git remote -v
```

### **مرحله 4: تغییر مجدد به SSH**

```
git remote set-url origin git@github.com:username/HTML-Doc.git
```

### **مرحله 5: بررسی نهایی**

```
git remote -v
```

### **مرحله 6: بررسی اتصال**

```
ssh -T git@github.com
```

### **مرحله 7: دریافت اطلاعات Repository**

```
git fetch origin
```

اگر همه تنظیمات صحیح باشند، Git می‌تواند از طریق Remote جدید با GitHub ارتباط برقرار کند.

## **20. سؤالات مرور و مصاحبه**

1. دستور `git remote set-url` چه کاربردی دارد؟
    
2. تفاوت `git remote add` و `git remote set-url` چیست؟
    
3. چگونه URL یک Remote را مشاهده می‌کنیم؟
    
4. چگونه اتصال HTTPS را به SSH تغییر می‌دهیم؟
    
5. چگونه اتصال SSH را به HTTPS تغییر می‌دهیم؟
    
6. آیا تغییر Remote URL باعث تغییر Commitها می‌شود؟
    
7. تفاوت Fetch URL و Push URL چیست؟
    
8. چگونه Push URL اختصاصی تنظیم می‌کنیم؟
    
9. خطای `No such remote` چه مفهومی دارد؟
    
10. آیا تغییر Remote URL باعث ایجاد دسترسی به Repository خصوصی می‌شود؟    

## **21. جمع‌بندی**

در این فصل با نحوه تنظیم و تغییر آدرس Repositoryهای راه دور آشنا شدیم.

مهم‌ترین دستور این فصل:

```
git remote set-url origin <new-url>
```

با استفاده از آن می‌توانیم:

- اتصال HTTPS را به SSH تغییر دهیم.
    
- اتصال SSH را به HTTPS تغییر دهیم.
    
- آدرس Remoteهای مختلف را اصلاح کنیم.
    
- Fetch URL و Push URL را جداگانه مدیریت کنیم.

**تفاوت اصلی فصل 21 و فصل 22:**

- فصل 21: یاد گرفتیم چگونه یک Remote با SSH اضافه کنیم.
    
- فصل 22: یاد گرفتیم چگونه آدرس Remote موجود را تغییر دهیم.

---