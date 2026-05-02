# 🛡️ Shecan Professional Setup on Linux Server

راهنمای کامل نصب، تنظیم و مدیریت `Shecan DNS` روی سرور لینوکسی (مناسب برای VPS، دیتاسنتر و سرورهای ابری)

---

## 📌 معرفی

`Shecan` یک ابزار خط فرمان برای تغییر DNS سرور شما به DNS‌های شکن (`shecan.ir`) است.

**قابلیت‌ها:**
- دسترسی به سایت‌های محدود شده
- افزایش سرعت رزولوشن دامنه
- بدون نیاز به VPN
- امکان تنظیم دامنه‌های خاص

---

## ⚙️ پیش‌نیازها

ابتدا وجود موارد زیر را بررسی کنید:

```bash
# بررسی اتصال اینترنت
ping -c 4 google.com

# بررسی دسترسی روت
sudo whoami

# بررسی نصب git
git --version

# بررسی status systemd-resolved
systemctl status systemd-resolved
```

**نصب پیش‌نیازها در صورت نبود:**

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -y git systemd-resolved dnsutils

# CentOS/RHEL
sudo yum install -y git systemd-resolved bind-utils
```

---

## 📥 نصب Shecan

```bash
# مرحله 1: کلون مخزن
git clone https://github.com/ariadev/shecan.git

# مرحله 2: ورود به دایرکتوری
cd shecan

# مرحله 3: اعطای دستور اجرا
chmod +x shecan.sh

# مرحله 4: انتقال به مسیر سیستمی
sudo mv shecan.sh /usr/local/bin/shecan

# مرحله 5: تست نصب
shecan --help  # یا just type shecan
```

✅ بعد از این مراحل، دستور `shecan` در کل سیستم در دسترس است.

---

## 🚀 دستورات اصلی

| دستور | توضیح |
|-------|--------|
| `sudo shecan start` | فعال‌سازی DNS شکن |
| `sudo shecan stop` | بازگشت به DNS قبلی |
| `sudo shecan status` | نمایش وضعیت فعلی |
| `sudo shecan restart` | راه‌اندازی مجدد |
| `sudo shecan custom add example.com` | افزودن دامنه خاص |
| `sudo shecan custom remove example.com` | حذف دامنه خاص |
| `sudo shecan custom list` | لیست دامنه‌های خاص |

---

## 🧪 تست و عیب‌یابی

### ۱. بررسی DNS فعال

```bash
systemd-resolve --status | grep -A2 "DNS Servers"
```

خروجی مورد انتظار:

```
DNS Servers: 178.22.122.100
             185.51.200.2
```

### ۲. تست رزولوشن دامنه

```bash
# با nslookup
nslookup github.com

# با dig
dig github.com

# با ping
ping -c 2 github.com
```

### ۳. مشاهده لاگ‌های سیستم

```bash
# لاگ systemd-resolved
sudo journalctl -u systemd-resolved -f

# لاگ عمومی
sudo journalctl -xe | grep shecan
```

### ۴. ریست کامل DNS

```bash
sudo systemctl restart systemd-resolved
sudo shecan stop
sudo shecan start
```

---

## 🛠️ رفع مشکلات رایج

| مشکل | راه‌حل |
|------|--------|
| `command not found: shecan` | `ls -la /usr/local/bin/shecan` را بررسی کنید |
| `Permission denied` | حتماً از `sudo` استفاده کنید |
| DNS تغییر نمی‌کند | `sudo systemctl enable --now systemd-resolved` |
| بعد از ریبوت از بین رفت | از `crontab` استفاده کنید (بخش بعدی) |
| `resolve.conf` قفل است | `sudo chattr -i /etc/resolv.conf` |

---

## 🔄 اجرای خودکار در استارت‌آپ

برای اینکه بعد از هر ریبوت سرور، شکن فعال شود:

```bash
# ویرایش کرون جاب روت
sudo crontab -e
```

سپس این خط را اضافه کنید:

```bash
@reboot sleep 30 && /usr/local/bin/shecan start
```

✅ ذخیره و خارج شوید.

---

## 🧰 اسکریپت مانیتورینگ خودکار

یک فایل اسکریپت برای چک کردن وضعیت شکن هر ۵ دقیقه:

```bash
# ساخت فایل اسکریپت
sudo nano /usr/local/bin/check_shecan.sh
```

محتوای فایل:

```bash
#!/bin/bash

if ! systemd-resolve --status | grep -q "178.22.122.100"; then
    echo "$(date): Shecan is not active! Restarting..." >> /var/log/shecan_monitor.log
    /usr/local/bin/shecan restart
else
    echo "$(date): Shecan is active" >> /var/log/shecan_monitor.log
fi
```

ساخت فایل اجرایی و افزودن به کرون:

```bash
sudo chmod +x /usr/local/bin/check_shecan.sh
sudo crontab -e
```

اضافه کنید:

```bash
*/5 * * * * /usr/local/bin/check_shecan.sh
```

---

## 📂 پشتیبان‌گیری از DNS قبلی

ابزار `shecan` به‌طور خودکار از فایل `/etc/resolv.conf` در مسیر زیر بکاپ می‌گیرد:

```bash
/etc/resolv.conf.shecan.backup
```

**بازیابی دستی:**

```bash
# روش 1: استفاده از بکاپ خودکار
sudo cp /etc/resolv.conf.shecan.backup /etc/resolv.conf

# روش 2: تنظیم دستی DNS (مثل Google)
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
echo "nameserver 8.8.4.4" | sudo tee -a /etc/resolv.conf
```

---

## 📊 دموی سریع (فرآیند کامل گام‌به‌گام)

```bash
# 1. نصب پیش‌نیازها
sudo apt update && sudo apt install -y git systemd-resolved

# 2. نصب shecan
git clone https://github.com/ariadev/shecan.git
cd shecan
chmod +x shecan.sh
sudo mv shecan.sh /usr/local/bin/shecan

# 3. فعال‌سازی
sudo shecan start

# 4. بررسی
sudo shecan status
systemd-resolve --status | grep -A2 "DNS Servers"

# 5. تست
nslookup github.com

# 6. تنظیم استارت‌آپ
(sudo crontab -l ; echo "@reboot sleep 30 && /usr/local/bin/shecan start") | sudo crontab -

# 7. لذت ببرید 🎉
```

---

## 🔐 نکات امنیتی

- همیشه از `sudo` برای اجرای دستورات `shecan` استفاده کنید
- تغییر DNS روی سرورهای حساس را با احتیاط انجام دهید
- قبل از تغییر، از فایل `/etc/resolv.conf` بکاپ بگیرید
- در محیط‌های تولیدی (production) ابتدا روی سرور تست امتحان کنید

---

## 📚 منابع مفید

- [وبسایت رسمی شکن](https://shecan.ir)
- [مخزن گیت‌هاب ابزار](https://github.com/ariadev/shecan)
- [مستندات systemd-resolved](https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html)

---

## ❓ سوالات متداول

**س: آیا شکن به تنهایی تحریم‌ها را دور می‌زند؟**  
ج: خیر، فقط DNS را تغییر می‌دهد. برخی سایت‌ها نیاز به VPN یا پروکسی دارند.

**س: روی کدام توزیع‌ها کار می‌کند؟**  
ج: Ubuntu، Debian، CentOS، RHEL، Fedora و هر توزیعی با systemd.

**س: آیا به اینترنت سرور من سرعت می‌بخشد؟**  
ج: در برخی موارد سرعت رزولوشن DNS افزایش می‌یابد، اما پهنای باند تغییری نمی‌کند.

---

## 📝 جمع‌بندی

✅ با اجرای این راهنما، یک **راه‌اندازی حرفه‌ای، پایدار و خودکار** از شکن روی سرور لینوکسی خود خواهید داشت.

اگر به مشکل برخوردید یا نیاز به تنظیمات پیشرفته‌تر دارید، یک issue در گیت‌هاب باز کنید یا در بخش نظرات بپرسید.

---

**ساخته شده با ❤️ برای جامعه لینوکس و شکن**
