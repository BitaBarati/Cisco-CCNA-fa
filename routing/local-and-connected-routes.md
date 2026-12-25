
# مسیرهای Local و Connected در سیسکو — پیکربندی و بررسی با CLI

## 1. معرفی

روترهای سیسکو زمانی که یک اینترفیس دارای آدرس IP باشد و از نظر عملیاتی فعال باشد، به‌صورت خودکار دو نوع مسیر مهم را در جدول مسیریابی ایجاد می‌کنند:

- **Connected Route (C):** نشان‌دهنده شبکه‌ای است که مستقیماً به یک اینترفیس فعال روتر متصل است.
- **Local Route (L):** نشان‌دهنده آدرس IP خود روتر است که روی آن اینترفیس پیکربندی شده است.

این مسیرها به‌صورت خودکار ایجاد می‌شوند و نیازی به پیکربندی دستی ندارند.

## 2. سناریوی آزمایشگاه

در این سناریو، دو اینترفیس روتر را پیکربندی می‌کنیم و مسیرهای Local و Connected ایجادشده را بررسی می‌کنیم.

| اینترفیس | آدرس IP | Subnet Mask | شبکه متصل |
|---|---|---|---|
| G0/0 | 192.168.10.1 | 255.255.255.0 | 192.168.10.0/24 |
| G0/1 | 192.168.20.1 | 255.255.255.0 | 192.168.20.0/24 |

**مسیرهای مورد انتظار در جدول مسیریابی:**

| نوع مسیر | مقصد |
|---|---|
| Connected (C) | 192.168.10.0/24 |
| Local (L) | 192.168.10.1/32 |
| Connected (C) | 192.168.20.0/24 |
| Local (L) | 192.168.20.1/32 |

> نام اینترفیس‌ها ممکن است بسته به مدل روتر متفاوت باشد. قبل از پیکربندی، اینترفیس‌های موجود را بررسی کنید.

## 3. بررسی اینترفیس‌های روتر

وارد حالت Privileged EXEC شوید:

```text
Router> enable
Router#
```

نمایش وضعیت اینترفیس‌ها و آدرس‌های IP:

```text
Router# show ip interface brief
```

این دستور اطلاعات زیر را نمایش می‌دهد:

- نام اینترفیس‌ها
- آدرس‌های IP اختصاص‌یافته
- وضعیت اینترفیس
- وضعیت پروتکل اینترفیس

نمایش اطلاعات کامل اینترفیس‌ها:

```text
Router# show interfaces
```

بررسی تنظیمات یک اینترفیس مشخص:

```text
Router# show running-config interface gigabitEthernet 0/0
```

## 4. پیکربندی اینترفیس‌های روتر

وارد حالت Global Configuration شوید:

```text
Router# configure terminal
Router(config)#
```

### پیکربندی G0/0

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# description LAN_10
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

### پیکربندی G0/1

```text
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# description LAN_20
Router(config-if)# ip address 192.168.20.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

ذخیره تنظیمات:

```text
Router(config)# end
Router# copy running-config startup-config
```

**کاربرد دستورات:**

| دستور | کاربرد |
|---|---|
| `interface gigabitEthernet 0/0` | انتخاب اینترفیس |
| `description LAN_10` | افزودن توضیحات به اینترفیس |
| `ip address` | اختصاص آدرس IPv4 و Subnet Mask |
| `no shutdown` | فعال کردن اینترفیس |
| `exit` | بازگشت به حالت پیکربندی قبلی |
| `copy running-config startup-config` | ذخیره تنظیمات فعلی |

## 5. بررسی مسیرهای Connected و Local

نمایش کامل جدول مسیریابی IPv4:

```text
Router# show ip route
```

نمونه خروجی:

```text
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
L    192.168.10.1/32 is directly connected, GigabitEthernet0/0
C    192.168.20.0/24 is directly connected, GigabitEthernet0/1
L    192.168.20.1/32 is directly connected, GigabitEthernet0/1
```

**معنی کدهای مسیر:**

| کد | معنی |
|---|---|
| C | مسیر متصل (Connected) |
| L | مسیر محلی (Local) |

### نمایش فقط مسیرهای Connected

```text
Router# show ip route connected
```

از این دستور زمانی استفاده می‌کنیم که بخواهیم فقط شبکه‌هایی را مشاهده کنیم که مستقیماً به روتر متصل هستند.

### نمایش فقط مسیرهای Local

```text
Router# show ip route local
```

از این دستور برای مشاهده آدرس‌های IP خود اینترفیس‌های روتر که در جدول مسیریابی ثبت شده‌اند استفاده می‌کنیم.

### بررسی یک شبکه مشخص

```text
Router# show ip route 192.168.10.0
```

این دستور اطلاعات مسیریابی مربوط به شبکه مشخص‌شده را نمایش می‌دهد.

### بررسی یک آدرس IP مشخص

```text
Router# show ip route 192.168.10.1
```

این دستور به شناسایی مسیر مورد استفاده برای رسیدن به یک آدرس مقصد مشخص کمک می‌کند.

## 6. تفاوت مهم بین Local و Connected

| ویژگی | Connected (C) | Local (L) |
|---|---|---|
| نشان‌دهنده | شبکه متصل مستقیم | آدرس IP خود اینترفیس روتر |
| Prefix | معمولاً Subnet اینترفیس | در IPv4 برابر /32 |
| ایجاد خودکار | بله | بله |
| نیاز به پیکربندی دستی مسیر | خیر | خیر |
| کاربرد | دسترسی به دستگاه‌های شبکه متصل مستقیم | شناسایی ترافیک مقصدی که خود روتر است |

**مثال:**

اگر یک اینترفیس با تنظیمات زیر پیکربندی شود:

```text
ip address 192.168.10.1 255.255.255.0
```

روتر مسیرهای زیر را ایجاد می‌کند:

```text
C 192.168.10.0/24
L 192.168.10.1/32
```

- `192.168.10.0/24` نشان‌دهنده شبکه متصل مستقیم است.
- `192.168.10.1/32` نشان‌دهنده آدرس IP خود اینترفیس روتر است.

## 7. عیب‌یابی (Troubleshooting)

### مشکل 1: مسیر Connected نمایش داده نمی‌شود

وضعیت اینترفیس را بررسی کنید:

```text
Router# show ip interface brief
```

وضعیت کامل اینترفیس را بررسی کنید:

```text
Router# show interfaces gigabitEthernet 0/0
```

دلایل احتمالی:

- اینترفیس از نظر مدیریتی غیرفعال است.
- اینترفیس آدرس IP ندارد.
- اتصال فیزیکی برقرار نیست.
- اینترفیس یا Line Protocol در وضعیت عملیاتی فعال نیست.

اگر اینترفیس از نظر مدیریتی غیرفعال است:

```text
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# end
```

### مشکل 2: اینترفیس آدرس IP ندارد

آدرس IP صحیح را پیکربندی کنید:

```text
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# end
```

### مشکل 3: بررسی مجدد جدول مسیریابی

```text
Router# show ip route
```

بررسی کنید که مسیرهای مورد انتظار با کدهای `C` و `L` در جدول وجود داشته باشند.

## 8. دستورات کاربردی تکمیلی CLI

| دستور | کاربرد |
|---|---|
| `show ip route` | نمایش جدول مسیریابی IPv4 |
| `show ip route connected` | نمایش مسیرهای Connected |
| `show ip route local` | نمایش مسیرهای Local |
| `show ip interface brief` | نمایش آدرس IP و وضعیت اینترفیس‌ها |
| `show interfaces` | نمایش اطلاعات کامل اینترفیس‌ها |
| `show running-config` | نمایش تنظیمات فعال روتر |
| `show running-config interface g0/0` | نمایش تنظیمات یک اینترفیس مشخص |
| `show ip protocols` | نمایش اطلاعات پروتکل‌های مسیریابی |
| `ping 192.168.10.1` | بررسی دسترسی IP به مقصد |
| `traceroute 192.168.10.10` | نمایش مسیر لایه ۳ تا مقصد |

## 9. چک‌لیست بررسی عملی

- [ ] پیکربندی آدرس IP روی G0/0
- [ ] پیکربندی آدرس IP روی G0/1
- [ ] فعال‌سازی هر دو اینترفیس با دستور `no shutdown`
- [ ] بررسی وضعیت اینترفیس‌ها با `show ip interface brief`
- [ ] نمایش جدول مسیریابی با `show ip route`
- [ ] شناسایی مسیرهای دارای کد `C`
- [ ] شناسایی مسیرهای دارای کد `L`
- [ ] بررسی مسیرهای Connected با Prefix برابر `/24`
- [ ] بررسی مسیرهای Local با Prefix برابر `/32`
- [ ] ذخیره تنظیمات

## 10. نکات کلیدی

- مسیرهای Connected برای شبکه‌هایی ایجاد می‌شوند که مستقیماً به روتر متصل هستند.
- مسیرهای Local برای آدرس‌های IP خود اینترفیس‌های روتر ایجاد می‌شوند.
- هر دو نوع مسیر زمانی در جدول مسیریابی قرار می‌گیرند که اینترفیس مربوطه از نظر عملیاتی فعال باشد.
- مسیرهای Local در IPv4 از Prefix برابر `/32` استفاده می‌کنند.
- مسیرهای Connected در IPv4 از Prefix شبکه‌ای استفاده می‌کنند که روی اینترفیس پیکربندی شده است.
- برای مشاهده اطلاعات مسیریابی از دستور `show ip route` استفاده کنید.
- برای عیب‌یابی وضعیت اینترفیس‌ها از دستور `show ip interface brief` استفاده کنید.
