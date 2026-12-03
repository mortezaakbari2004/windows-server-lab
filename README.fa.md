[English](README.md) | **فارسی**

<div dir="rtl">

# آزمایشگاه زیرساخت شبکه و اکتیو دایرکتوری در ویندوز سرور (Windows Server AD Lab)

یک آزمایشگاه عملی مجازی مبتنی بر ویندوز سرور ۲۰۲۵ و کلاینت ویندوز، شامل پیاده‌سازی و پیکربندی سرویس‌های Active Directory Domain Services (AD DS)، DNS، DHCP، الحاق به دامین (Domain Join) و Group Policy (GPO). این پروژه یک آزمایشگاه خودآموخته در محیط مجازی است، نه یک استقرار عملیاتی سازمانی (Production).

---

## ۱. نمای کلی پروژه (Project Overview)

در این پروژه یک محیط شبکه اداری کوچک بر پایه اکتیو دایرکتوری در بستر مجازی‌سازی پیاده‌سازی شده است. دامین کنترلر بر روی ویندوز سرور ۲۰۲۵ با نام میزبان `DC01` مدیریت هویت، تحلیل نام (DNS) و تخصیص خودکار آدرس IP (DHCP) برای دامنه `lab.local` را بر عهده دارد.

سیستم کلاینت با نام میزبان `CL01` آدرس شبکه خود را از طریق DHCP دریافت می‌کند، به دامین ملحق می‌شود و با یک حساب کاربری استاندارد دامین وارد سیستم می‌شود. یک GPO که روی OU سطح بالا لینک شده است، یک بنر اخطار ورود (Logon Banner) را روی کلاینت نمایش می‌دهد.

---

## ۲. مشخصات و پیکربندی محیط آزمایشگاه (Specifications)

| مؤلفه | مشخصات |
| --- | --- |
| نام دامین (Domain Name) | `lab.local` |
| دامین کنترلر | `DC01` |
| سیستم‌عامل DC01 | Windows Server 2025 |
| آدرس IPv4 سرور DC01 | `192.168.10.10 /24` (استاتیک) |
| Default Gateway سرور DC01 | `192.168.10.1` |
| سرور DNS در DC01 | `127.0.0.1` |
| سیستم کلاینت | `CL01` |
| سیستم‌عامل کلاینت | Windows 10 |
| آدرس IPv4 کلاینت CL01 | `192.168.10.50` (DHCP Lease) |
| سرور DNS در CL01 | `192.168.10.10` |
| حساب کاربری دامین | `makbari` (Standard User) |

---

## ۳. توپولوژی شبکه (Network Topology)

```text
                  192.168.10.0/24
                         |
      +------------------+------------------+
      |                  |                  |
 Gateway            DC01                CL01
 192.168.10.1       192.168.10.10       192.168.10.50 (DHCP)
                    Windows Server      Windows 10
                    2025
                    AD DS / DNS / DHCP
```

---

## ۴. تکنولوژی‌ها و سرویس‌ها (Technologies & Services)

| سرویس | نقش در آزمایشگاه |
| --- | --- |
| Active Directory Domain Services (AD DS) | مدیریت متمرکز هویت و حساب‌های کاربری دامنه `lab.local` |
| Domain Name System (DNS) | تحلیل نام در دامنه، با Forward و Reverse Lookup Zone |
| Dynamic Host Configuration Protocol (DHCP) | تخصیص خودکار آدرس IPv4 به کلاینت‌ها |
| Group Policy (GPO) | اعمال تنظیمات متمرکز از طریق GPO لینک‌شده به OU با نام `Company_HQ` |

---

## ۵. مراحل پیاده‌سازی (Implementation Details)

آزمایشگاه به ترتیب زیر پیاده‌سازی شد:

1. تنظیم آدرس IP استاتیک روی DC01.
2. نصب رول AD DS از طریق Server Manager.
3. ترفیع (Promotion) سرور DC01 به عنوان اولین Domain Controller دامنه `lab.local`.
4. ساخت ساختار OU و کاربر `makbari` در کنسول Active Directory Users and Computers (ADUC).
5. پیکربندی Forward و Reverse Lookup Zone در DNS.
6. نصب رول DHCP Server، مجوزدهی (Authorization) به آن در اکتیو دایرکتوری، و ساخت و فعال‌سازی Scope.
7. بررسی دریافت DHCP Lease توسط CL01.
8. الحاق CL01 به دامین `lab.local` با یک حساب ادمین دامین (Domain Administrator) و ری‌استارت کلاینت.
9. ورود به CL01 با کاربر استاندارد دامین `lab\makbari` و بررسی نشست کاربری با `whoami`.
10. ساخت `GPO_Security_Banner` و لینک آن به OU با نام `Company_HQ`.
11. انتقال حساب کامپیوتر CL01 از کانتینر پیش‌فرض Computers به OU با نام `Workstations`.
12. اجرای `gpupdate /force` روی CL01، ری‌استارت کلاینت و بررسی نمایش بنر در صفحه ورود.

---

## ۶. ساختار واحدهای سازمانی (Active Directory OU Structure)

ساختار OU زیر در دامنه `lab.local` ایجاد شد:

```text
lab.local
└── Company_HQ
    ├── Departments
    │   └── IT
    ├── Security_Groups
    └── Workstations
```

حساب کاربری `makbari` با دسترسی استاندارد (غیر ادمین) ایجاد شد.

---

## ۷. پیکربندی DNS

رول DNS Server روی DC01 اجرا می‌شود و موارد زیر پیکربندی شد:

* **Forward Lookup Zone:** برای تبدیل نام میزبان به آدرس IP.
* **Reverse Lookup Zone:** برای تبدیل آدرس IP به نام میزبان.

در DC01، تنظیم DNS کارت شبکه روی آدرس Loopback یعنی `127.0.0.1` قرار دارد. کلاینت‌ها از آدرس IP استاتیک سرور، یعنی `192.168.10.10`، به عنوان سرور DNS استفاده می‌کنند و CL01 با همین آدرس تنظیم شده است.

---

## ۸. پیکربندی DHCP

رول DHCP Server روی DC01 اجرا می‌شود و در اکتیو دایرکتوری Authorize شده است.

| پارامتر | مقدار |
| --- | --- |
| بازه آدرس‌دهی (Scope Range) | `192.168.10.50` تا `192.168.10.150` |
| Option 003 (Router) | `192.168.10.1` |
| Option 006 (DNS Servers) | `192.168.10.10` |
| وضعیت Scope | فعال (Active) |

کلاینت CL01 آدرس `192.168.10.50` را از این Scope دریافت کرد.

---

## ۹. الحاق به دامین و احراز هویت (Domain Join & Authentication)

کلاینت CL01 با یک حساب ادمین دامین (Domain Administrator) به دامنه `lab.local` ملحق شد. پس از ری‌استارت، با کاربر استاندارد دامین `lab\makbari` وارد سیستم شد. کاربر واردشده با دستور زیر بررسی شد:

```cmd
whoami
```

خروجی: `lab\makbari`

---

## ۱۰. پیکربندی Group Policy

یک GPO با نام **`GPO_Security_Banner`** ساخته و به OU با نام **`Company_HQ`** لینک شد. به طور پیش‌فرض، کامپیوتری که به دامین ملحق می‌شود در کانتینر Computers قرار می‌گیرد که بخشی از ساختار OU با نام `Company_HQ` نیست. بنابراین حساب کامپیوتر CL01 به OU با نام `Workstations` که زیرمجموعه `Company_HQ` است منتقل شد تا پالیسی را به ارث ببرد.

این GPO دو تنظیم Interactive Logon را برای نمایش اخطار مجاز بودن دسترسی در زمان ورود پیکربندی می‌کند:

* **Interactive logon: Message title for users attempting to log on:** مقدار `"Company Lab Security Notice"` (مطابق اسکرین‌شات، همراه با دابل‌کوتیشن وارد شده است)
* **Interactive logon: Message text for users attempting to log on:** متن اخطار امنیتی

این تنظیمات در سطح کامپیوتر اعمال می‌شوند، بنابراین پس از به‌روزرسانی پالیسی، CL01 ری‌استارت شد:

```cmd
gpupdate /force
```

پس از ری‌استارت، بنر در صفحه ورود نمایش داده شد.

---

## ۱۱. مستندات تصویری (Verification & Screenshots)

تمامی اسکرین‌شات‌ها در پوشه `screenshots/` قرار دارند:

### راه‌اندازی دامین کنترلر (Domain Controller Setup)

![پیکربندی آی‌پی استاتیک DC01](screenshots/01-server-static-ip.png)
*تصویر ۱. تنظیمات کارت شبکه DC01 و آدرس IP استاتیک.*

![نصب رول AD DS](screenshots/02-adds-role-installation.png)
*تصویر ۲. نصب رول Active Directory Domain Services در Server Manager.*

![ترفیع سرور به دامین کنترلر](screenshots/03-domain-promotion-configuration.png)
*تصویر ۳. ترفیع DC01 به عنوان اولین دامین کنترلر دامنه `lab.local`.*

### اشیاء اکتیو دایرکتوری (Active Directory Objects)

![ساختار OU در ADUC](screenshots/04-aduc-ou-structure.png)
*تصویر ۴. ساختار OU با نام Company_HQ و گروه‌های امنیتی در ADUC.*

![ساخت حساب کاربری دامین](screenshots/05-aduc-user-created.png)
*تصویر ۵. حساب کاربری makbari ایجادشده در اکتیو دایرکتوری.*

### DNS

![زون‌های DNS](screenshots/06-dns-zones-configured.png)
*تصویر ۶. زون‌ها و رکوردهای DNS دامنه `lab.local`.*

### DHCP

![نصب رول DHCP](screenshots/07-dhcp-role-installed.png)
*تصویر ۷. نصب رول DHCP و Authorization آن در اکتیو دایرکتوری.*

![پیکربندی Scope در DHCP](screenshots/08-dhcp-scope-configured.png)
*تصویر ۸. تعریف Scope برای بازه `192.168.10.50` تا `192.168.10.150`.*

![Scope فعال در DHCP](screenshots/09-dhcp-scope-active.png)
*تصویر ۹. فعال بودن Scope و Scope Options پیکربندی‌شده.*

### پیکربندی کلاینت (Client Configuration)

![دریافت آدرس از DHCP در کلاینت](screenshots/10-client-dhcp-lease.png)
*تصویر ۱۰. کلاینت CL01 با آدرس IP دریافت‌شده به صورت خودکار از DHCP.*

![الحاق کلاینت به دامین](screenshots/11-client-domain-joined.png)
*تصویر ۱۱. پیام تأیید الحاق CL01 به دامنه `lab.local`.*

![ورود با کاربر دامین](screenshots/12-client-domain-login-verified.png)
*تصویر ۱۲. ورود با حساب `makbari` و خروجی دستور `whoami` روی CL01.*

### Group Policy

![اعمال GPO بنر امنیتی](screenshots/13-gpo-applied-verified.png)
*تصویر ۱۳. بنر امنیتی `GPO_Security_Banner` در صفحه ورود CL01.*

---

## ۱۲. مهارت‌های به‌کار‌رفته در این آزمایشگاه (Skills Demonstrated)

* نصب و پیکربندی Active Directory Domain Services روی ویندوز سرور.
* ترفیع سرور به Domain Controller.
* ایجاد ساختار واحدهای سازمانی (OU).
* ایجاد حساب‌های کاربری دامین.
* پیکربندی Forward و Reverse Lookup Zone در DNS.
* نصب، Authorize و پیکربندی سرور DHCP همراه با Scope و Scope Options.
* الحاق کلاینت ویندوز به دامین و انتقال حساب کامپیوتر آن به یک OU.
* ایجاد و لینک GPO و بررسی اعمال آن روی کلاینت.
* استفاده از `whoami` و `gpupdate /force` برای بررسی‌های ساده سمت کلاینت.
* مستندسازی محیط آزمایشگاه همراه با جزئیات پیکربندی و اسکرین‌شات.

---

## ۱۳. اهداف پروژه (Project Objectives)

* ساخت یک محیط کارکردی اکتیو دایرکتوری از پایه در آزمایشگاه مجازی.
* کسب تجربه عملی با سرویس‌های اصلی زیرساخت ویندوز سرور.
* درک وابستگی AD DS، DNS و DHCP به یکدیگر.
* تمرین الحاق به دامین و ورود کاربر از یک ایستگاه کاری.
* اعمال یک خط‌مشی امنیتی متمرکز با Group Policy و بررسی آن روی کلاینت.

</div>