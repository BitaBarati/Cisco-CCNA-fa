# 02 - پیکربندی پایه روتر و سوئیچ

## 1. راه‌اندازی اولیه Cisco IOS

Cisco IOS یک ابزار راهنمای پیکربندی تعاملی با نام **System Configuration Dialog** ارائه می‌دهد. این ابزار برای انجام پیکربندی اولیه دستگاه، بدون نیاز به وارد کردن دستی تمام دستورات، استفاده می‌شود.

### 1.1 پنجره پیکربندی اولیه (Initial Configuration Dialog)

هنگامی که یک دستگاه Cisco بدون پیکربندی ذخیره‌شده Startup Configuration راه‌اندازی می‌شود، ممکن است پیام زیر نمایش داده شود:

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

دو گزینه در دسترس هستند:

| گزینه | توضیحات |
|---|---|
| `yes` | اجرای ابزار راهنمای پیکربندی تعاملی |
| `no` | رد کردن ابزار راهنما و ورود به CLI |

مثال:

```text
Would you like to enter the initial configuration dialog? [yes/no]: no

Press RETURN to get started!

Router>
```

**چه زمانی گزینه Yes را انتخاب کنیم:**

- پیکربندی اولیه دستگاه.
- پیکربندی هدایت‌شده بدون وارد کردن دستی تک‌تک دستورات.
- تنظیم پارامترهای پایه مدیریتی از طریق ابزار راهنمای تعاملی.

**چه زمانی گزینه No را انتخاب کنیم:**

- پیکربندی دستی Cisco IOS.
- تمرین دستورات CLI.
- دنبال کردن یک روش پیکربندی مشخص.

### 1.2 اجرای دستی دستور Setup

دستور `setup` ابزار System Configuration Dialog را از حالت Privileged EXEC اجرا می‌کند.

```bash
Router> enable
Router# setup
```

نمونه پیام‌های نمایش‌داده‌شده:

```text
--- System Configuration Dialog ---

Would you like to enter basic management setup? [yes/no]: yes

Enter host name [Router]: R1

Enter enable secret: ********
```

پیام‌های واقعی به مدل دستگاه و نسخه IOS بستگی دارند.

برای خروج از این ابزار بدون تکمیل آن، کلیدهای زیر را فشار دهید:

```text
Ctrl + C
```

**نکات مهم:**

- دستور `setup` یک دستور EXEC است.
- این دستور باید از حالت Privileged EXEC اجرا شود.
- این ابزار جایگزینی برای پیکربندی دستی از طریق CLI است.
- پیام‌ها و گزینه‌های Setup بسته به پلتفرم متفاوت هستند.
- انتخاب گزینه `no` در پیام راه‌اندازی اولیه، پیکربندی موجود را پاک نمی‌کند.

## 2. ورود به حالت‌های پیکربندی Cisco IOS

Cisco IOS برای مدیریت دستگاه از حالت‌های دستوری مختلفی استفاده می‌کند.

### 2.1 حالت User EXEC

```bash
Router>
```

امکان دسترسی به دستورات پایه نظارت بر دستگاه را فراهم می‌کند.

### 2.2 حالت Privileged EXEC

```bash
Router> enable
Router#
```

امکان دسترسی به دستورات مدیریتی و بررسی وضعیت دستگاه را فراهم می‌کند.

### 2.3 حالت Global Configuration

```bash
Router# configure terminal
Router(config)#
```

برای پیکربندی تنظیمات کلی دستگاه استفاده می‌شود.

### 2.4 حالت Interface Configuration

```bash
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#
```

برای پیکربندی یک رابط شبکه مشخص استفاده می‌شود.

### دستورات پرکاربرد IOS

| دستور | کاربرد |
|---|---|
| `enable` | ورود به حالت Privileged EXEC |
| `configure terminal` | ورود به حالت Global Configuration |
| `exit` | خروج از حالت پیکربندی فعلی |
| `end` | بازگشت به حالت Privileged EXEC |
| `show running-config` | نمایش پیکربندی فعال |
| `show startup-config` | نمایش پیکربندی ذخیره‌شده |
| `copy running-config startup-config` | ذخیره پیکربندی |

## 3. پیکربندی نام میزبان (Hostname)

دستور `hostname` نام دستگاهی را که در خط فرمان CLI نمایش داده می‌شود، تغییر می‌دهد.

### 3.1 پیکربندی نام میزبان سوئیچ

```bash
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)#
```

### 3.2 پیکربندی نام میزبان روتر

```bash
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

### بررسی پیکربندی (Verification)

```bash
SW1# show running-config
```

پیکربندی مورد انتظار:

```text
hostname SW1
```

## 4. پیکربندی توضیحات رابط شبکه (Interface Description)

دستور `description` یک برچسب متنی به رابط شبکه اضافه می‌کند.

این دستور به شناسایی دستگاه‌های متصل و مشخص کردن هدف اتصالات شبکه کمک می‌کند.

### 4.1 پیکربندی توضیحات رابط شبکه

مثال: شناسایی اتصال بین SW1 و R1.

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# description Uplink-to-R1
SW1(config-if)# exit
```

### 4.2 پیکربندی توضیحات چندین رابط شبکه

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# description Connection-to-PC1
SW1(config-if)# exit

SW1(config)# interface fastEthernet 0/2
SW1(config-if)# description Connection-to-PC2
SW1(config-if)# exit
```

### بررسی پیکربندی (Verification)

نمایش توضیحات تمام رابط‌های شبکه:

```bash
SW1# show interfaces description
```

نمایش پیکربندی یک رابط مشخص:

```bash
SW1# show running-config interface gigabitEthernet 0/1
```

### حذف توضیحات رابط شبکه

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no description
```

## 5. پیکربندی آدرس‌های IP

آدرس‌دهی IP به دستگاه‌های شبکه امکان برقراری ارتباط با سایر دستگاه‌ها در یک شبکه IP را می‌دهد.

در یک آزمایشگاه شبکه، ممکن است لازم باشد آدرس‌های IP روی موارد زیر پیکربندی شوند:

- دستگاه‌های انتهایی مانند کامپیوترها.
- رابط‌های فیزیکی روتر.
- رابط‌های مجازی سوئیچ (SVI).

### 5.1 پیکربندی آدرس IPv4 در کامپیوتر ویندوزی

یک کامپیوتر متصل به شبکه برای برقراری ارتباط با سایر دستگاه‌ها به تنظیمات IP مناسب نیاز دارد.

ویندوز امکان پیکربندی تنظیمات IPv4 را از طریق رابط گرافیکی فراهم می‌کند.

#### مرحله 1: باز کردن Network Connections

به مسیر زیر بروید:

```text
Control Panel
    > Network and Internet
        > Network Connections
```

#### مرحله 2: باز کردن Properties کارت شبکه Ethernet

1. آداپتور شبکه Ethernet را پیدا کنید.
2. روی آداپتور کلیک راست کنید.
3. گزینه Properties را انتخاب کنید.

#### مرحله 3: باز کردن Properties مربوط به IPv4

1. گزینه Internet Protocol Version 4 (TCP/IPv4) را انتخاب کنید.
2. روی Properties کلیک کنید.

#### مرحله 4: پیکربندی آدرس IP ثابت (Static IP Address)

گزینه زیر را انتخاب کنید:

```text
Use the following IP address
```

پیکربندی نمونه زیر را وارد کنید:

| فیلد | مقدار |
|---|---|
| IP Address | 10.10.10.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.10.10.254 |
| Preferred DNS | در صورت عدم نیاز، خالی بگذارید |
| Alternate DNS | در صورت عدم نیاز، خالی بگذارید |

برای اعمال تنظیمات روی OK کلیک کنید.

**نکات مهم:**

- آدرس IP باید متعلق به Subnet صحیح باشد.
- زمانی که کامپیوتر نیاز به برقراری ارتباط با دستگاه‌های خارج از Subnet محلی خود دارد، باید Default Gateway پیکربندی شود.
- برای برقراری ارتباط در داخل یک Subnet یکسان، نیازی به Default Gateway نیست.
- DNS برای تبدیل نام میزبان به آدرس IP مورد نیاز است، نه برای برقراری ارتباط پایه بین دستگاه‌هایی که از آدرس IP استفاده می‌کنند.

### 5.2 بررسی پیکربندی IP در ویندوز

Command Prompt را باز کنید:

```cmd
ipconfig
```

برای مشاهده اطلاعات جزئی‌تر:

```cmd
ipconfig /all
```

نمونه خروجی:

```text
Ethernet adapter Ethernet:

IPv4 Address. . . . . . : 10.10.10.1
Subnet Mask . . . . . . : 255.255.255.0
Default Gateway . . . . : 10.10.10.254
```

### 5.3 پیکربندی آدرس IP روی رابط روتر

یک روتر از رابط‌های لایه 3 برای اتصال شبکه‌های IP مختلف استفاده می‌کند.

مثال:

| پارامتر | مقدار |
|---|---|
| Device | R1 |
| Interface | GigabitEthernet0/0 |
| IP Address | 10.10.10.254 |
| Subnet Mask | 255.255.255.0 |
| Network | 10.10.10.0/24 |

#### پیکربندی

```bash
R1> enable
R1# configure terminal

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 10.10.10.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

#### توضیح دستورات

| دستور | کاربرد |
|---|---|
| `interface gigabitEthernet 0/0` | انتخاب رابط روتر |
| `ip address` | اختصاص آدرس IPv4 و Subnet Mask |
| `no shutdown` | فعال کردن رابط |
| `exit` | بازگشت به حالت Global Configuration |

### 5.4 پیکربندی یک رابط دیگر روتر

مثال:

| پارامتر | مقدار |
|---|---|
| Interface | GigabitEthernet0/1 |
| IP Address | 192.168.20.1 |
| Subnet Mask | 255.255.255.0 |

```bash
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

### 5.5 بررسی پیکربندی IP روتر

```bash
R1# show ip interface brief
```

نمونه خروجی:

```text
Interface              IP-Address      OK? Method Status  Protocol
GigabitEthernet0/0     10.10.10.254    YES manual up      up
GigabitEthernet0/1     192.168.20.1    YES manual up      up
```

بررسی یک رابط مشخص:

```bash
R1# show running-config interface gigabitEthernet 0/0
```

### 5.6 آزمایش اتصال بین کامپیوتر و روتر

در کامپیوتر ویندوزی، Command Prompt را باز کنید:

```cmd
ping 10.10.10.254
```

دریافت پاسخ موفق نشان‌دهنده وجود اتصال IP بین کامپیوتر و رابط روتر است.

مثال:

```text
Reply from 10.10.10.254: bytes=32 time<1ms TTL=255
```

### نکات مهم

- برای برقراری ارتباط مستقیم، کامپیوتر و رابط روتر باید آدرس‌هایی در یک Subnet داشته باشند.
- رابط روتر باید با استفاده از دستور `no shutdown` فعال شود.
- Subnet Mask باید به‌درستی پیکربندی شود.
- موفقیت در Ping اتصال را تأیید می‌کند، اما ثابت نمی‌کند که تمام سرویس‌های شبکه به‌درستی کار می‌کنند.

## 6. رابط مجازی سوئیچ (Switch Virtual Interface - SVI)

یک Switch Virtual Interface (SVI) یک رابط منطقی لایه 3 است که به یک VLAN مرتبط می‌شود.

در یک سوئیچ لایه 2، از SVI معمولاً برای مدیریت از راه دور استفاده می‌شود.

در یک سوئیچ لایه 3، رابط‌های SVI همچنین می‌توانند مسیریابی بین VLANها را فراهم کنند.

### 6.1 پیکربندی SVI برای VLAN 1

مثال:

| پارامتر | مقدار |
|---|---|
| Device | SW1 |
| VLAN | 1 |
| IP Address | 10.10.10.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.10.10.254 |

#### پیکربندی

```bash
SW1> enable
SW1# configure terminal

SW1(config)# interface vlan 1
SW1(config-if)# ip address 10.10.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### پیکربندی Default Gateway مدیریتی

```bash
SW1(config)# ip default-gateway 10.10.10.254
```

این دستور Gateway مورد استفاده یک سوئیچ لایه 2 را هنگام برقراری ارتباط با دستگاه‌های خارج از Subnet محلی، در شرایطی که IP Routing غیرفعال است، مشخص می‌کند.

#### بررسی پیکربندی

```bash
SW1# show ip interface brief
SW1# show interfaces vlan 1
```

### 6.2 پیکربندی SVI برای VLAN 10

مثال:

| پارامتر | مقدار |
|---|---|
| VLAN ID | 10 |
| VLAN Name | MANAGEMENT |
| IP Address | 192.168.20.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.20.1 |

#### مرحله 1: ایجاد VLAN 10

```bash
SW1(config)# vlan 10
SW1(config-vlan)# name MANAGEMENT
SW1(config-vlan)# exit
```

#### مرحله 2: اختصاص یک پورت فیزیکی به VLAN 10

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### مرحله 3: پیکربندی SVI

```bash
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.20.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
```

#### مرحله 4: پیکربندی Default Gateway

```bash
SW1(config)# ip default-gateway 192.168.20.1
```

#### مرحله 5: بررسی پیکربندی

```bash
SW1# show vlan brief
SW1# show ip interface brief
SW1# show interfaces vlan 10
```

### نکات مهم

- یک SVI یک رابط مجازی است، نه یک پورت فیزیکی Ethernet.
- قبل از اینکه SVI مربوط به یک VLAN بتواند عملیاتی شود، آن VLAN باید وجود داشته باشد.
- به‌طور معمول، SVI به یک VLAN فعال با حداقل یک پورت عضو عملیاتی در وضعیت Forwarding یا یک Trunk فعال و مناسب که آن VLAN را حمل می‌کند، نیاز دارد.
- دستور `no shutdown` رابط SVI را از نظر مدیریتی فعال می‌کند، اما فعال بودن عملیاتی آن را تضمین نمی‌کند.
- یک سوئیچ لایه 2 معمولاً برای مدیریت از راه دور از `ip default-gateway` استفاده می‌کند.
- یک سوئیچ لایه 3 در صورت فعال بودن `ip routing` می‌تواند از SVIها برای مسیریابی بین VLANها استفاده کند.

### 6.3 تفاوت Router Interface و Switch SVI

| ویژگی | Router Interface | Switch SVI |
|---|---|---|
| نوع رابط | فیزیکی | منطقی |
| پیکربندی | `interface gigabitEthernet 0/0` | `interface vlan 10` |
| آدرس IP | به رابط فیزیکی اختصاص داده می‌شود | به رابط VLAN اختصاص داده می‌شود |
| کاربرد اصلی | مسیریابی بین شبکه‌ها | مدیریت یا مسیریابی بین VLANها |

## 7. پیکربندی سرعت و Duplex رابط شبکه

سرعت و Duplex مشخص می‌کنند که یک رابط Ethernet چگونه با دستگاه متصل به آن ارتباط برقرار کند.

- **Speed:** نرخ انتقال داده.
- **Duplex:** مشخص می‌کند که ارتباط می‌تواند به‌صورت یک‌طرفه یا هم‌زمان در هر دو جهت انجام شود.

### 7.1 پیکربندی مذاکره خودکار (Automatic Negotiation)

زمانی که هر دو دستگاه از این قابلیت پشتیبانی می‌کنند، معمولاً استفاده از مذاکره خودکار توصیه می‌شود.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
SW1(config-if)# exit
```

### 7.2 پیکربندی دستی Speed و Duplex

مثال: تنظیم FastEthernet0/1 برای کار با سرعت 100 Mbps و حالت Full Duplex.

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# exit
```

### 7.3 بازگرداندن تنظیمات پیش‌فرض

```bash
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# no speed
SW1(config-if)# no duplex
```

این دستورات رفتار پیش‌فرض مذاکره رابط شبکه را بازیابی می‌کنند.

### بررسی پیکربندی

```bash
SW1# show interfaces fastEthernet 0/1
```

به دنبال اطلاعاتی مشابه نمونه زیر باشید:

```text
Full-duplex, 100Mb/s
```

### نکات مهم

- معمولاً مذاکره خودکار توصیه می‌شود.
- هر دو سمت اتصال باید از تنظیمات سرعت و Duplex سازگار استفاده کنند.
- عدم تطابق Duplex می‌تواند باعث Collision، خطا و کاهش عملکرد شود.
- مقادیر سرعت پشتیبانی‌شده به سخت‌افزار بستگی دارند.
- رابط‌های Gigabit Ethernet دارای محدودیت‌های مختص به پلتفرم هستند.

## 8. پروتکل Cisco Discovery Protocol (CDP)

CDP یک پروتکل اختصاصی لایه 2 متعلق به Cisco است.

این پروتکل به دستگاه‌هایی که مستقیماً به یکدیگر متصل هستند اجازه می‌دهد اطلاعات مربوط به خود را مبادله کنند.

### 8.1 فعال‌سازی CDP به‌صورت سراسری

```bash
SW1(config)# cdp run
```

### 8.2 غیرفعال‌سازی CDP به‌صورت سراسری

```bash
SW1(config)# no cdp run
```

### 8.3 فعال‌سازی CDP روی یک رابط

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# cdp enable
SW1(config-if)# exit
```

### 8.4 غیرفعال‌سازی CDP روی یک رابط

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no cdp enable
SW1(config-if)# exit
```

### 8.5 بررسی CDP

نمایش اطلاعات CDP:

```bash
SW1# show cdp
```

نمایش همسایه‌های شناسایی‌شده:

```bash
SW1# show cdp neighbors
```

نمایش اطلاعات جزئی همسایه‌ها:

```bash
SW1# show cdp neighbors detail
```

نمایش اطلاعات یک رابط:

```bash
SW1# show cdp interface gigabitEthernet 0/1
```

### نکات مهم

- CDP یک پروتکل اختصاصی Cisco است.
- دستگاه‌هایی را که مستقیماً متصل هستند شناسایی می‌کند.
- CDP باید به‌صورت سراسری و روی رابط موردنظر فعال باشد.
- CDP می‌تواند نام دستگاه، اطلاعات پلتفرم، نسخه نرم‌افزار و آدرس‌های شبکه را آشکار کند.
- در صورتی که نیازی به شناسایی دستگاه‌ها نیست، CDP را روی رابط‌های متصل به شبکه‌های غیرقابل‌اعتماد غیرفعال کنید.

## 9. پروتکل Link Layer Discovery Protocol (LLDP)

LLDP یک پروتکل استاندارد و مستقل از تولیدکننده برای شناسایی همسایه‌ها در لایه 2 است.

این پروتکل به دستگاه‌های تولیدکنندگان مختلف اجازه می‌دهد اطلاعات شناسایی و رابط‌های خود را مبادله کنند.

### 9.1 فعال‌سازی LLDP به‌صورت سراسری

```bash
SW1(config)# lldp run
```

### 9.2 فعال‌سازی Transmit و Receive

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# lldp receive
SW1(config-if)# exit
```

| دستور | کاربرد |
|---|---|
| `lldp transmit` | ارسال پیام‌های تبلیغاتی LLDP |
| `lldp receive` | پردازش پیام‌های تبلیغاتی دریافتی LLDP |

برای شناسایی دوطرفه همسایه‌ها، هر دو قابلیت مورد نیاز هستند.

### 9.3 فعال‌سازی فقط Transmit

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# lldp transmit
SW1(config-if)# no lldp receive
SW1(config-if)# exit
```

رابط شبکه پیام‌های LLDP را ارسال می‌کند، اما پیام‌های دریافتی را پردازش نمی‌کند.

### 9.4 فعال‌سازی فقط Receive

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# lldp receive
SW1(config-if)# exit
```

رابط شبکه پیام‌های دریافتی LLDP را پردازش می‌کند، اما پیام‌های تبلیغاتی خود را ارسال نمی‌کند.

### 9.5 غیرفعال‌سازی LLDP روی یک رابط

```bash
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# no lldp transmit
SW1(config-if)# no lldp receive
SW1(config-if)# exit
```

### 9.6 غیرفعال‌سازی LLDP به‌صورت سراسری

```bash
SW1(config)# no lldp run
```

### بررسی پیکربندی

نمایش اطلاعات سراسری LLDP:

```bash
SW1# show lldp
```

نمایش همسایه‌های شناسایی‌شده:

```bash
SW1# show lldp neighbors
```

نمایش اطلاعات جزئی همسایه‌ها:

```bash
SW1# show lldp neighbors detail
```

نمایش اطلاعات رابط:

```bash
SW1# show lldp interface gigabitEthernet 0/1
```

### نکات مهم

- LLDP باید با استفاده از `lldp run` به‌صورت سراسری فعال شود.
- قابلیت‌های Transmit و Receive به‌صورت مستقل قابل پیکربندی هستند.
- برای شناسایی دوطرفه همسایه‌ها، هر دو قابلیت مورد نیاز هستند.
- LLDP می‌تواند دستگاه‌های سازگار از تولیدکنندگان مختلف را شناسایی کند.
- پشتیبانی از LLDP و رفتار پیش‌فرض رابط‌ها به پلتفرم و نسخه IOS بستگی دارد.
- پیام‌های LLDP می‌توانند شامل اطلاعات شناسایی دستگاه، اطلاعات پورت، قابلیت‌ها و آدرس‌های مدیریتی باشند.

## 10. ذخیره پیکربندی

Cisco IOS دو فایل پیکربندی مهم را نگهداری می‌کند:

- **Running Configuration:** پیکربندی فعال که در حافظه RAM ذخیره می‌شود.
- **Startup Configuration:** پیکربندی ذخیره‌شده‌ای که هنگام راه‌اندازی دستگاه استفاده می‌شود.

### 10.1 نمایش Running Configuration

```bash
SW1# show running-config
```

### 10.2 نمایش Startup Configuration

```bash
SW1# show startup-config
```

### 10.3 ذخیره Running Configuration

```bash
SW1# copy running-config startup-config
```

هنگامی که نام فایل مقصد درخواست می‌شود، برای پذیرفتن مقدار پیش‌فرض کلید Enter را فشار دهید.

دستور جایگزین:

```bash
SW1# write memory
```

### نکات مهم

- تغییرات پیکربندی بلافاصله در Running Configuration اعمال می‌شوند.
- تغییرات ذخیره‌نشده ممکن است پس از Reload یا قطع برق از بین بروند.
- پس از بررسی تغییرات، پیکربندی را ذخیره کنید.

## 11. چک‌لیست بررسی پیکربندی

پس از تکمیل پیکربندی، دستورات زیر را اجرا کنید.

### پیکربندی دستگاه

```bash
show running-config
show startup-config
```

### پیکربندی رابط‌ها

```bash
show ip interface brief
show interfaces status
show interfaces description
show interfaces
```

### پیکربندی VLAN و SVI

```bash
show vlan brief
show interfaces vlan 1
show interfaces vlan 10
```

### شناسایی همسایه‌ها

```bash
show cdp neighbors detail
show lldp neighbors detail
```

### چک‌لیست بررسی

- [ ] نام میزبان به‌درستی پیکربندی شده است.
- [ ] آدرس‌های IP رابط‌های روتر صحیح هستند.
- [ ] رابط‌های روتر فعال هستند.
- [ ] SVI مدیریتی سوئیچ به‌درستی پیکربندی شده است.
- [ ] VLAN مدیریتی وجود دارد و فعال است.
- [ ] Default Gateway مدیریتی در صورت نیاز پیکربندی شده است.
- [ ] توضیحات رابط‌های شبکه صحیح هستند.
- [ ] تنظیمات Speed و Duplex سازگار هستند.
- [ ] CDP همسایه‌های مورد انتظار را شناسایی می‌کند.
- [ ] LLDP همسایه‌های مورد انتظار را شناسایی می‌کند.
- [ ] Running Configuration در Startup Configuration ذخیره شده است.

## 12. عیب‌یابی (Troubleshooting)

| مشکل | بررسی / راه‌حل |
|---|---|
| رابط در وضعیت Administratively Down است | اجرای دستور `no shutdown` |
| رابط در وضعیت Down/Down است | بررسی کابل، اتصال فیزیکی و رابط دستگاه مقابل |
| رابط در وضعیت Up/Down است | بررسی Layer 2 Encapsulation، Keepalive و رابط دستگاه مقابل |
| آدرس IP اشتباه است | بررسی `show ip interface brief` و پیکربندی رابط |
| SVI در وضعیت Down/Down است | بررسی وجود VLAN و پورت‌های عضو فعال |
| امکان مدیریت سوئیچ از Subnet دیگر وجود ندارد | بررسی `ip default-gateway` و اتصال VLAN مدیریتی |
| VLAN وجود ندارد | بررسی `show vlan brief` و ایجاد VLAN موردنیاز |
| همسایه‌های CDP نمایش داده نمی‌شوند | بررسی `cdp run` و `cdp enable` |
| همسایه‌های LLDP نمایش داده نمی‌شوند | بررسی `lldp run` و تنظیمات Transmit و Receive |
| عملکرد رابط شبکه ضعیف است | بررسی Speed، Duplex، خطاهای CRC و Collision |
| پیکربندی پس از Reload از بین می‌رود | ذخیره با استفاده از `copy running-config startup-config` |

### دستورات کاربردی عیب‌یابی

```bash
show interfaces
show interfaces counters errors
show interfaces status
show ip interface brief
show vlan brief
show running-config
show cdp neighbors detail
show lldp neighbors detail
```
