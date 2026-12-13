# مدیریت و بازیابی تجهیزات Cisco

## 1. مروری بر مدیریت تجهیزات (Device Management Overview)

این مستند روی روش‌های عملی مدیریت و بازیابی تجهیزات Cisco تمرکز دارد.

موضوعات:

- بازیابی رمز عبور روتر (Router Password Recovery)
- بازیابی رمز عبور سوئیچ (Switch Password Recovery)
- بازیابی نرم‌افزار Cisco IOS
- پشتیبان‌گیری از پیکربندی (Configuration Backup)
- بازیابی پیکربندی (Configuration Restore)
- پشتیبان‌گیری و بازیابی فایل IOS
- بررسی و عیب‌یابی (Verification and Troubleshooting)

> مهم: روش‌های بازیابی به مدل سخت‌افزار، Bootloader و نسخه IOS بستگی دارند. همیشه قبل از انجام بازیابی، روش اختصاصی همان پلتفرم را بررسی کنید.

---

## 2. بازیابی رمز عبور روتر (Router Password Recovery)

### 2.1 پیش‌نیازها

قبل از شروع:

- دسترسی فیزیکی به روتر.
- کابل Console.
- نرم‌افزار شبیه‌ساز ترمینال مانند PuTTY.
- آگاهی از مدل روتر و نسخه IOS.

### 2.2 ورود به حالت ROMMON

1. از طریق پورت Console به روتر متصل شوید.
2. نرم‌افزار شبیه‌ساز ترمینال را باز کنید.
3. روتر را مجدداً راه‌اندازی کنید.
4. هنگام فرآیند Boot، سیگنال Break ارسال کنید.
5. منتظر نمایش اعلان ROMMON بمانید.

مثال:

```text
rommon 1 >
```

### 2.3 فرآیند بازیابی رمز عبور

روش‌های بازیابی رمز عبور بسته به پلتفرم روتر و تنظیمات امنیتی متفاوت هستند.

در روترهای قدیمی Cisco که از این قابلیت پشتیبانی می‌کنند، فرآیند بازیابی شامل موارد زیر است:

1. ورود به ROMMON.
2. دور زدن موقت Startup Configuration.
3. راه‌اندازی IOS.
4. بارگذاری پیکربندی اصلی.
5. به‌روزرسانی اطلاعات احراز هویت مدیریتی.
6. بازگرداندن Configuration Register به حالت عادی.
7. ذخیره و بررسی پیکربندی.

برای مشاهده دستورات دقیق بازیابی، از دستورالعمل رسمی Cisco متناسب با مدل روتر و نسخه IOS استفاده کنید.

### 2.4 بررسی پیکربندی روتر

```text
Router> enable
Router# show version
Router# show running-config
Router# show startup-config
Router# show ip interface brief
```

### 2.5 پیکربندی اطلاعات احراز هویت مدیریتی جدید

پس از ایجاد دسترسی مجاز برای بازیابی:

```text
Router# configure terminal

Router(config)# enable secret NewEnablePassword

Router(config)# username admin privilege 15 secret NewAdminPassword

Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit
```

پیکربندی احراز هویت VTY مبتنی بر SSH:

```text
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# transport input ssh
Router(config-line)# exit
```

> نکته: قبل از فعال‌سازی دسترسی SSH، پیش‌نیازهای آن از جمله Hostname، Domain Name و کلیدهای RSA را پیکربندی کنید. محدوده خطوط VTY پشتیبانی‌شده به پلتفرم بستگی دارد.

ذخیره پیکربندی:

```text
Router(config)# end
Router# copy running-config startup-config
```

بررسی:

```text
Router# show running-config
Router# show startup-config
Router# show version
```

---

## 3. بازیابی رمز عبور سوئیچ (Switch Password Recovery)

### 3.1 پیش‌نیازها

قبل از شروع:

- دسترسی فیزیکی به سوئیچ.
- کابل Console.
- نرم‌افزار شبیه‌ساز ترمینال.
- شناسایی دقیق مدل سوئیچ.

### 3.2 مروری بر فرآیند بازیابی

سوئیچ‌های سنتی Catalyst و پلتفرم‌های جدیدتر Catalyst ممکن است از روش‌های بازیابی متفاوتی در Bootloader استفاده کنند.

فرآیند بازیابی به‌طور کلی شامل موارد زیر است:

1. اتصال از طریق پورت Console.
2. ورود به Bootloader اختصاصی پلتفرم.
3. حفظ پیکربندی موجود.
4. راه‌اندازی سوئیچ.
5. بازیابی پیکربندی ذخیره‌شده در صورت پشتیبانی.
6. به‌روزرسانی اطلاعات احراز هویت مدیریتی.
7. ذخیره و بررسی پیکربندی.

> مهم: تصور نکنید روش استفاده از دکمه MODE در سوئیچ‌های Catalyst 2960 برای Catalyst 9000 یا سایر پلتفرم‌ها نیز قابل استفاده است.

### 3.3 بررسی پیکربندی سوئیچ

```text
Switch> enable

Switch# show version
Switch# show running-config
Switch# show startup-config
Switch# show vlan brief
Switch# show interfaces status
```

### 3.4 پیکربندی اطلاعات احراز هویت مدیریتی جدید

پس از ایجاد دسترسی مجاز برای بازیابی:

```text
Switch# configure terminal

Switch(config)# enable secret NewEnablePassword

Switch(config)# username admin privilege 15 secret NewAdminPassword

Switch(config)# line console 0
Switch(config-line)# login local
Switch(config-line)# exit
```

پیکربندی احراز هویت VTY:

```text
Switch(config)# line vty 0 15
Switch(config-line)# login local
Switch(config-line)# transport input ssh
Switch(config-line)# exit
```

> نکته: قبل از پیکربندی، محدوده خطوط VTY در دسترس سوئیچ را بررسی کنید.

ذخیره:

```text
Switch(config)# end
Switch# copy running-config startup-config
```

بررسی:

```text
Switch# show running-config
Switch# show startup-config
Switch# show version
```

### 3.5 نکات مهم

- بازیابی رمز عبور به مدل سوئیچ و Bootloader بستگی دارد.
- در برخی سوئیچ‌ها قابلیت محافظت از بازیابی رمز عبور فعال است.
- فایل‌های `config.text` یا `vlan.dat` را حذف نکنید، مگر اینکه بازنشانی کارخانه‌ای (Factory Reset) صراحتاً مدنظر باشد.
- بازنشانی کارخانه‌ای می‌تواند اطلاعات VLAN و سایر داده‌های پیکربندی را حذف کند.

---

## 4. بازیابی نرم‌افزار Cisco IOS (Cisco IOS Software Recovery)

### 4.1 شناسایی فایل فعلی IOS

نمایش نسخه IOS:

```text
Router# show version
```

بررسی محتویات حافظه Flash:

```text
Router# dir flash:
```

بررسی پیکربندی Boot:

```text
Router# show boot
```

موارد زیر را شناسایی کنید:

- نسخه فعلی IOS.
- نام فایل ایمیج IOS.
- فضای ذخیره‌سازی موجود در Flash.
- فایل ایمیج تنظیم‌شده برای Boot.

### 4.2 بررسی حافظه Flash

```text
Router# dir flash:
```

بررسی کنید که آیا فایل ایمیج موردنیاز IOS وجود دارد یا خیر.

مثال:

```text
c1900-universalk9-mz.SPA.bin
```

### 4.3 پیکربندی Boot System

در پلتفرم‌هایی که از پیکربندی کلاسیک Boot System در IOS پشتیبانی می‌کنند:

```text
Router# configure terminal

Router(config)# no boot system
Router(config)# boot system flash:c1900-universalk9-mz.SPA.bin

Router(config)# end
```

ذخیره:

```text
Router# copy running-config startup-config
```

بررسی:

```text
Router# show running-config | include boot
Router# show boot
```

### 4.4 کپی فایل ایمیج IOS از سرور TFTP

شبکه نمونه:

| دستگاه | آدرس IP |
|---|---|
| Router | 192.168.10.1 |
| TFTP Server | 192.168.10.100 |

بررسی اتصال:

```text
Router# ping 192.168.10.100
```

کپی فایل ایمیج IOS:

```text
Router# copy tftp: flash:
```

نمونه نشست تعاملی:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? c1900-universalk9-mz.SPA.bin

Destination filename []? c1900-universalk9-mz.SPA.bin
```

بررسی فایل انتقال‌یافته:

```text
Router# dir flash:
```

### 4.5 بررسی صحت فایل ایمیج IOS

در صورت پشتیبانی:

```text
Router# verify /md5 flash:c1900-universalk9-mz.SPA.bin
```

Checksum را با مقدار رسمی ارائه‌شده توسط Cisco برای همان فایل ایمیج دقیق IOS مقایسه کنید.

### 4.6 نکات مهم

- از فایل ایمیج IOS سازگار با مدل دقیق سخت‌افزار استفاده کنید.
- قبل از انتقال فایل ایمیج، ظرفیت حافظه Flash را بررسی کنید.
- هرگز قبل از بررسی و تأیید فایل جایگزین، فایل Boot فعلی را حذف نکنید.
- دستورات ROMMON و روش‌های بازیابی ایمیج بسته به پلتفرم متفاوت هستند.
- برای مدل دستگاه، دستورالعمل رسمی بازیابی Cisco را دنبال کنید.

---

## 5. پشتیبان‌گیری از پیکربندی (Configuration Backup)

### 5.1 ذخیره Running Configuration

Running Configuration در حافظه RAM ذخیره می‌شود.

برای ذخیره آن در Startup Configuration:

```text
Router# copy running-config startup-config
```

شکل کوتاه دستور:

```text
Router# copy run start
```

### 5.2 نمایش پیکربندی‌ها

نمایش پیکربندی فعال:

```text
Router# show running-config
```

نمایش پیکربندی ذخیره‌شده:

```text
Router# show startup-config
```

### 5.3 پشتیبان‌گیری از پیکربندی در سرور TFTP

شبکه نمونه:

| دستگاه | آدرس IP |
|---|---|
| Router | 192.168.10.1 |
| TFTP Server | 192.168.10.100 |

بررسی اتصال:

```text
Router# ping 192.168.10.100
```

پشتیبان‌گیری از Running Configuration:

```text
Router# copy running-config tftp:
```

مثال:

```text
Address or name of remote host []? 192.168.10.100

Destination filename [router-confg]? Router-Backup.cfg
```

فایل پیکربندی به سرور TFTP منتقل می‌شود.

### 5.4 پشتیبان‌گیری از Startup Configuration

```text
Router# copy startup-config tftp:
```

هنگام درخواست، آدرس سرور TFTP و نام فایل مقصد را وارد کنید.

### 5.5 پشتیبان‌گیری از پیکربندی در حافظه Flash محلی

در پلتفرم‌های پشتیبانی‌شده:

```text
Router# copy running-config flash:Router-Backup.cfg
```

بررسی:

```text
Router# dir flash:
```

### 5.6 بررسی نسخه پشتیبان

- تأیید کنید که فایل روی سرور TFTP وجود دارد.
- نام فایل را بررسی کنید.
- اطمینان حاصل کنید که انتقال با موفقیت انجام شده است.
- پیکربندی ذخیره‌شده روی دستگاه را بررسی کنید.

```text
Router# show startup-config
```

---

## 6. بازیابی پیکربندی (Configuration Restore)

### 6.1 بازیابی پیکربندی از TFTP به Running Configuration

بررسی اتصال:

```text
Router# ping 192.168.10.100
```

بازیابی:

```text
Router# copy tftp: running-config
```

مثال:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? Router-Backup.cfg

Destination filename [running-config]?
```

این عملیات دستورات پیکربندی را با پیکربندی فعلی Running Configuration ادغام می‌کند.

### 6.2 بازیابی پیکربندی به Startup Configuration

```text
Router# copy tftp: startup-config
```

مثال:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? Router-Backup.cfg

Destination filename [startup-config]?
```

این عملیات، Startup Configuration ذخیره‌شده را با نسخه پشتیبان دانلودشده جایگزین می‌کند.

پیکربندی بازیابی‌شده در راه‌اندازی عادی بعدی دستگاه بارگذاری می‌شود.

### 6.3 بازیابی از حافظه Flash محلی

بازیابی در Running Configuration:

```text
Router# copy flash:Router-Backup.cfg running-config
```

بازیابی در Startup Configuration:

```text
Router# copy flash:Router-Backup.cfg startup-config
```

### 6.4 ذخیره و بررسی

پس از بازیابی در Running Configuration:

```text
Router# copy running-config startup-config
```

بررسی:

```text
Router# show running-config
Router# show startup-config
Router# show ip interface brief
Router# show ip route
```

### 6.5 تفاوت دستورات مهم

| دستور | عملکرد |
|---|---|
| `copy running-config startup-config` | ذخیره پیکربندی فعال |
| `copy startup-config running-config` | بارگذاری پیکربندی ذخیره‌شده در RAM |
| `copy tftp: running-config` | ادغام پیکربندی دانلودشده |
| `copy tftp: startup-config` | جایگزینی Startup Configuration ذخیره‌شده |
| `copy flash:filename running-config` | بارگذاری نسخه پشتیبان محلی در پیکربندی فعال |

> مهم: بارگذاری یک پیکربندی در Running Configuration به‌طور خودکار دستوراتی را که در نسخه پشتیبان وجود ندارند، از پیکربندی فعلی حذف نمی‌کند.

---

## 7. پشتیبان‌گیری و بازیابی فایل ایمیج IOS

### 7.1 شناسایی فایل ایمیج IOS

```text
Router# show version
Router# dir flash:
Router# show boot
```

نام صحیح فایل ایمیج IOS را شناسایی کنید.

مثال:

```text
c1900-universalk9-mz.SPA.bin
```

### 7.2 پشتیبان‌گیری از فایل ایمیج IOS در TFTP

بررسی اتصال:

```text
Router# ping 192.168.10.100
```

کپی فایل ایمیج IOS:

```text
Router# copy flash:c1900-universalk9-mz.SPA.bin tftp:
```

مثال:

```text
Address or name of remote host []? 192.168.10.100

Destination filename [c1900-universalk9-mz.SPA.bin]?
```

منتظر بمانید تا انتقال کامل شود.

بررسی کنید که فایل ایمیج روی سرور TFTP وجود داشته باشد.

### 7.3 بازیابی فایل ایمیج IOS از TFTP

فضای ذخیره‌سازی موجود در Flash را بررسی کنید:

```text
Router# dir flash:
```

کپی فایل ایمیج:

```text
Router# copy tftp: flash:
```

مثال:

```text
Address or name of remote host []? 192.168.10.100

Source filename []? c1900-universalk9-mz.SPA.bin

Destination filename []? c1900-universalk9-mz.SPA.bin
```

بررسی:

```text
Router# dir flash:
```

بررسی صحت فایل:

```text
Router# verify /md5 flash:c1900-universalk9-mz.SPA.bin
```

### 7.4 پیکربندی فایل ایمیج Boot

در پلتفرم‌های کلاسیک IOS که از این قابلیت پشتیبانی می‌کنند:

```text
Router# configure terminal

Router(config)# no boot system
Router(config)# boot system flash:c1900-universalk9-mz.SPA.bin

Router(config)# end
```

ذخیره:

```text
Router# copy running-config startup-config
```

بررسی:

```text
Router# show running-config | include boot
Router# show boot
Router# show version
```

### 7.5 بررسی پس از Reload

این مرحله را فقط در یک بازه زمانی مجاز برای انجام عملیات نگهداری اجرا کنید:

```text
Router# reload
```

پس از راه‌اندازی مجدد:

```text
Router> enable

Router# show version
Router# show boot
Router# dir flash:
```

تأیید کنید که فایل ایمیج IOS مورد انتظار در حال اجرا است.

---

## 8. عیب‌یابی و بررسی (Troubleshooting and Verification)

### 8.1 مشکلات رایج

| مشکل | علت احتمالی | روش بررسی |
|---|---|---|
| روتر وارد ROMMON نمی‌شود | سیگنال Break شناسایی نشده است | اتصال Console را بررسی کنید |
| بازیابی رمز عبور در دسترس نیست | قابلیت محافظت از بازیابی فعال است | سیاست بازیابی پلتفرم را بررسی کنید |
| سوئیچ وارد Bootloader نمی‌شود | روش بازیابی اشتباه است | مدل سوئیچ را بررسی کنید |
| انتقال TFTP ناموفق است | مشکل اتصال یا نام فایل | از Ping استفاده کنید و تنظیمات سرور را بررسی کنید |
| فایل ایمیج IOS راه‌اندازی نمی‌شود | فایل ایمیج نامعتبر یا ناسازگار است | سازگاری فایل ایمیج را بررسی کنید |
| بازیابی پیکربندی ناموفق است | نام فایل یا اتصال به سرور اشتباه است | سرور TFTP را بررسی کنید |
| پیکربندی پس از Reload از بین می‌رود | Running Configuration ذخیره نشده است | Startup Configuration را بررسی کنید |
| روتر با فایل ایمیج اشتباه راه‌اندازی می‌شود | پیکربندی Boot اشتباه است | دستور Show Boot را بررسی کنید |

### 8.2 دستورات کاربردی بررسی

```text
show version
show running-config
show startup-config
show flash:
dir flash:
show boot
show ip interface brief
show ip route
show logging
```

### 8.3 چک‌لیست بازیابی

- [ ] مدل سخت‌افزار و نسخه IOS را بررسی کنید.
- [ ] دسترسی Console را تأیید کنید.
- [ ] پیکربندی اصلی را حفظ کنید.
- [ ] اطلاعات احراز هویت مدیریتی را بررسی کنید.
- [ ] در صورت کاربرد، Configuration Register را بررسی کنید.
- [ ] فایل ایمیج صحیح IOS را تأیید کنید.
- [ ] در صورت پشتیبانی، صحت فایل ایمیج را بررسی کنید.
- [ ] Running Configuration را ذخیره کنید.
- [ ] Startup Configuration را بررسی کنید.
- [ ] عملکرد عادی Boot را تأیید کنید.
- [ ] اتصال شبکه را آزمایش کنید.

---

## 9. توصیه‌های عملیاتی (Operational Recommendations)

- از پیکربندی‌ها نسخه پشتیبان خارجی نگهداری کنید.
- یک نسخه تأییدشده از فایل ایمیج صحیح IOS داشته باشید.
- قبل از استقرار در محیط عملیاتی، روش‌های بازیابی را در آزمایشگاه تست کنید.
- در صورت پشتیبانی، از روش‌های امن انتقال فایل استفاده کنید.
- از فایل‌های پشتیبان محافظت کنید، زیرا ممکن است حاوی اطلاعات حساس پیکربندی باشند.
- بدون اطلاع از کاربرد فایل‌های موجود در Flash، از حذف آن‌ها خودداری کنید.
- مدل دستگاه‌ها، نسخه‌های IOS، نام فایل‌های پشتیبان و روش‌های بازیابی را مستند کنید.
