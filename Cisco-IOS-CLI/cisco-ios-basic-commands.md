# دستورات پایه Cisco IOS

## 1. ورود به حالت‌های CLI

| دستور | حالت | توضیحات |
|---|---|---|
| `enable` | User EXEC | ورود به حالت Privileged EXEC |
| `disable` | Privileged EXEC | بازگشت به حالت User EXEC |
| `configure terminal` | Privileged EXEC | ورود به حالت Global Configuration |
| `exit` | حالت‌های پیکربندی | خروج از حالت فعلی |
| `end` | حالت‌های پیکربندی | بازگشت به حالت Privileged EXEC |

## 2. پیکربندی دستگاه

### تنظیم نام میزبان (Hostname)

**حالت:** Global Configuration

```text
Router(config)# hostname R1
R1(config)#
```

نام میزبان دستگاه را تغییر می‌دهد.

### پیکربندی رابط شبکه (Interface)

**حالت:** Global Configuration → Interface Configuration

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```

یک آدرس IP را پیکربندی کرده و رابط شبکه را فعال می‌کند.

## 3. دستورات Show

دستورات Show عمدتاً در حالت Privileged EXEC اجرا می‌شوند.

| دستور | توضیحات |
|---|---|
| `show version` | نمایش نسخه IOS و اطلاعات دستگاه |
| `show running-config` | نمایش پیکربندی فعال فعلی |
| `show startup-config` | نمایش پیکربندی ذخیره‌شده |
| `show ip interface brief` | نمایش آدرس‌های IP و وضعیت رابط‌های شبکه |
| `show interfaces` | نمایش اطلاعات جزئی رابط‌های شبکه |
| `show ip route` | نمایش جدول مسیریابی |
| `show clock` | نمایش تاریخ و زمان دستگاه |

### مثال: بررسی وضعیت رابط شبکه

```text
R1# show ip interface brief
```

خلاصه‌ای از رابط‌های شبکه، آدرس‌های IP و وضعیت عملیاتی آن‌ها را نمایش می‌دهد.

## 4. مدیریت پیکربندی

### ذخیره پیکربندی

**حالت:** Privileged EXEC

```text
R1# copy running-config startup-config
```

پیکربندی فعلی را در حافظه NVRAM ذخیره می‌کند تا پس از راه‌اندازی مجدد دستگاه بارگذاری شود.

### بررسی پیکربندی

```text
R1# show running-config
R1# show startup-config
```

پیکربندی فعال و پیکربندی ذخیره‌شده را برای مقایسه نمایش می‌دهد.

## 5. راهنمای دستورات و تکمیل خودکار

| دستور | توضیحات |
|---|---|
| `?` | نمایش دستورات در دسترس |
| `show ?` | نمایش دستورات Show در دسترس |
| `show ip ?` | نمایش دستورات مرتبط با IP |
| `Tab` | تکمیل خودکار دستوری که بخشی از آن وارد شده است |
| `Ctrl + A` | انتقال مکان‌نما به ابتدای خط |
| `Ctrl + E` | انتقال مکان‌نما به انتهای خط |

## 6. آزمایش عملی – پیکربندی پایه روتر

### توپولوژی

- 1 Router (R1)
- 1 PC (PC1)
- 1 کابل Copper Straight-Through

### پیکربندی

**مرحله 1 – تنظیم نام میزبان**

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
```

**مرحله 2 – پیکربندی رابط شبکه**

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

**مرحله 3 – بررسی رابط شبکه**

```text
R1# show ip interface brief
```

**مرحله 4 – ذخیره پیکربندی**

```text
R1# copy running-config startup-config
```

**مرحله 5 – بررسی پیکربندی ذخیره‌شده**

```text
R1# show startup-config
```

## 7. نکات مهم

- `running-config` در حافظه RAM ذخیره می‌شود و شامل پیکربندی فعال است.
- `startup-config` در حافظه NVRAM ذخیره می‌شود و هنگام راه‌اندازی دستگاه بارگذاری می‌شود.
- دستور `no shutdown` یک رابط شبکه را که به‌صورت مدیریتی غیرفعال شده است، فعال می‌کند.
- دستورات Show معمولاً در حالت Privileged EXEC اجرا می‌شوند.
- برای اینکه Line Protocol یک رابط روتر به وضعیت Up برسد، رابط باید متصل بوده و از نظر عملیاتی فعال باشد.
