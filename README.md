# V2Nex

کلاینت VPN برای اندروید؛ ساده، سریع و با پشتیبانی از پروتکل‌های رایج.

**فارسی** | [English](#english)

## درباره

اسم **V2Nex** از **Nexus** (نقطه‌ی اتصال) گرفته شده. V2Nex یک کلاینت VPN **چندهسته‌ای** برای اندروید است:

| هسته | کاربرد |
| --- | --- |
| **Xray** | VLESS، VMess، Trojan، Shadowsocks و ... |
| **sing-box** | Hysteria، Hysteria2، TUIC، AnyTLS، SSH، OpenVPN و ... |
| **WireGuard** | فایل‌ها و کانفیگ‌های WireGuard |
| **AmneziaWG** | کانفیگ‌های AmneziaWG |
| **Open SSTP Client** | SSTP |

## قابلیت‌ها

- **پروتکل‌ها:** VLESS، VMess، Trojan، Shadowsocks (با پلاگین)، SOCKS، Hysteria و Hysteria2 (با obfs و port hopping)، TUIC، AnyTLS، SSH، WireGuard، AmneziaWG، OpenVPN و SSTP
- **SSTP:** خواندن خودکار اسکریپت‌های ویندوزی (`.ps1`) از صفحه‌ی ساب، یا لینک `sstp://user:pass@host:443#name`
- **دکمه‌ی اتصال کشویی:** برای وصل شدن بکش و برای قطع ضربه بزن؛ قرمز (قطع)، آبی (در حال اتصال)، سبز (وصل) همراه با ویبره
- **پروکسی محلی:** SOCKS روی `127.0.0.1:10808` و HTTP روی `127.0.0.1:10809` (پیش‌فرض خاموش، بدون رمز)
- **اسکن QR:** با دوربین یا از تصویر گالری
- **ساب‌اسکریپشن:** دریافت خودکار کانفیگ‌ها، نمایش حجم و تاریخ انقضا (با هشدار قرمز وقتی حجم یا زمان رو به اتمام است)
- **دریافت ساب از تونل:** وقتی VPN وصل است، ساب اول از داخل تونل گرفته می‌شود؛ اگر لیست سرورها نیاید، مستقیم هم امتحان می‌شود (در این حالت پنل IP واقعی را می‌بیند)
- **نام برنامه در پنل:** دستگاه با نام `V2Nex` به پنل معرفی می‌شود
- **تأیید سرور SSH:** کلید سرور بار اول برای تأیید نشان داده می‌شود و اگر بعداً عوض شود، اتصال متوقف می‌شود
- **هشدارها:** عبور نکردن ترافیک بعد از اتصال، کانفیگ بدون بررسی گواهی (insecure)، خاموش شدن DNS امن یا Fragment، و نیامدن لیست سرورها از پنل
- **فرمت‌های ساب:** لینک ساده، base64، JSON پنل‌های مرزبان/پاسارگاد/ربکا (Xray)، Clash و Mihomo (YAML)، sing-box، SIP008 و فایل WireGuard/OpenVPN؛ هر پنلی (3x-ui، سنایی، انیکس، مرزبان، پاسارگاد، ربکا، مرزنشین، Remnawave، Hiddify و ...) پشتیبانی می‌شود
- **منوی هر ساب:** پین، اتصال هوشمند، ویرایش نام و لینک، وب‌سایت پنل، خروجی QR لینک ساب، کپی کانفیگ‌ها، حذف کانفیگ‌های ناموفق و حذف
- **مدیریت گروه‌ها و اشتراک‌ها:** در تنظیمات؛ نام و لینک هر ساب، پین، QR، به‌روزرسانی و حذف
- **اتصال هوشمند قابل خاموش‌شدن:** خاموش = برنامه هیچ‌وقت خودش سرور را عوض نمی‌کند (مناسب کسی که فقط یک IP ثابت می‌خواهد)
- **کیل‌سوئیچ:** اگر تونل ناگهان قطع شود یا تعویض سرور شکست بخورد، اینترنت بسته می‌ماند؛ با «اتصال مجدد خودکار» با فاصله‌ی ۱۰، ۲۰، ۴۰ و سپس هر ۶۰ ثانیه به همان سرور برمی‌گردد
- **تنظیمات از راه دور:** فایل `remote.json` ریشه‌ی ریپو (پیام برای کاربران، حداقل نسخه، DNS پیشنهادی، دامنه‌های مستقیم، آدرس تست پینگ) بدون نسخه‌ی جدید عوض می‌شود
- **HWID:** ارسال شناسه‌ی دستگاه، سیستم‌عامل و مدل به پنل ساب (پیش‌فرض روشن، چون بعضی پنل‌ها اشتراک را به یک دستگاه محدود می‌کنند)
- **اتصال هوشمند:** تست پینگ و اتصال خودکار به سریع‌ترین سرور
- **جستجو** بین کانفیگ‌ها، **منوی نگه‌داشتن** روی هر کانفیگ (پینگ، کپی، ویرایش، حذف)
- **آمار نشست:** مدت اتصال و مجموع ترافیک در صفحه‌ی خانه
- **لینک مستقیم (Deep Link):** باز کردن `vless://` و `vmess://` و `trojan://` و `ss://` و `hysteria2://` و `tuic://` و `v2nex://import?url=` از مرورگر یا تلگرام، یا «اشتراک‌گذاری» متن به V2Nex؛ قبل از افزودن تأیید می‌گیرد
- **قفل برنامه:** با اثر انگشت، چهره یا قفل صفحه‌ی گوشی (اسکرین‌شات و پیش‌نمایش لیست اخیر هم غیرفعال می‌شود)
- **ویجت صفحه‌ی اصلی:** نمایش وضعیت و اتصال/قطع با یک ضربه
- **لاگ اتصال:** ثبت رویدادها روی خود گوشی، با پاک‌سازی لینک‌ها و شناسه‌ها (قابل خاموش‌کردن، کپی و ارسال)
- **TLS Fragment:** تکه‌تکه‌کردن هلوی TLS برای دور زدن فیلترینگ (فقط TLS/Reality روی TCP؛ قابل خاموش‌کردن)
- **IPv6 و MTU:** سوییچ IPv6 (خاموش = بسته‌شدن ترافیک IPv6 بدون نشتی) و انتخاب MTU
- **محافظت DNS:** پرسیدن DNS از داخل تونل و با DoH برای Cloudflare، Google و Quad9
- **GeoIP / Geosite ایران:** باز شدن مستقیم سایت‌ها و IPهای ایرانی، با فایل‌هایی که از داخل تنظیمات دانلود می‌شود
- **گروه جایگزین:** اگر سروری وصل نشد یا قطع شد، سرور بعدیِ همان اشتراک امتحان می‌شود (فقط با اتصال هوشمند روشن)
- **تست کیفیت:** سنجش تاخیر، افت درخواست (Loss) و نوسان (Jitter) هر سرور با چند درخواست پشت‌سرهم؛ فقط با تأیید کاربر، و اتصال هوشمند بر همین اساس بهترین سرور را انتخاب می‌کند
- **پوسته‌ی شخصی‌سازی‌شده:** ۸ رنگ زمینه‌ی تیره، رنگ دلخواه، رنگ از والپیپر (اندروید ۱۲+)، شکل گوشه‌ها، درخشش و حاشیه‌ی کارت‌ها، اندازه‌ی متن و پیش‌نمایش زنده
- **Always-on VPN:** اگر در تنظیمات اندروید برای V2Nex روشن شود، بعد از روشن‌شدن گوشی خودش به سرور انتخاب‌شده وصل می‌شود
- **شبکه‌ی محلی بدون VPN:** آدرس‌های LAN (پرینتر، کست، روتر) مستقیم می‌روند؛ قابل خاموش‌کردن
- **HWID واقعی:** شناسه‌ی دستگاه، سیستم‌عامل و مدل گوشی به پنل ساب فرستاده می‌شود و قابل ویرایش نیست
- **پشتیبان‌گیری و بازیابی** سرورها، ساب‌ها و تنظیمات (کیل‌سوئیچ، IPv6، MTU، DNS امن و ...) از طریق کلیپ‌بورد
- **افزودن آسان کانفیگ:** لینک، فایل `.conf` یا `.ovpn`، کپی از کلیپ‌بورد
- **اشتراک‌گذاری:** نمایش QR و کپی کانفیگ
- **ویرایش کانفیگ:** فرم کارتی برای هر سرور (Transport، TLS / Reality، Fragmentation)؛ ALPN با کلید روشن/خاموش و رنگ متفاوت برای مقداری که پنل تعیین کرده، و فرگمنت مخصوص همان سرور
- **تست پینگ:** تست خودکار سرورها و تست دستی هر سرور
- **اطلاعات اتصال:** نمایش IP و کشور خروجی و سرعت لحظه‌ای دانلود و آپلود
- **WireGuard مثل برنامه‌ی رسمی:** فایل `.conf` کامل اعمال می‌شود
- **تنظیمات:** باز شدن سایت‌های `.ir` بدون VPN، انتخاب DNS، و انتخاب برنامه‌هایی که از VPN خارج باشند
- **آپدیت داخل برنامه:** نسخه‌ی جدید را پیدا می‌کند (در صورت روشن بودن تونل، از داخل تونل) و لینک APK مناسب گوشی را باز می‌کند

## دانلود

آخرین نسخه را از بخش [Releases](../../releases/latest) بگیر.

| فایل | مناسب برای |
| --- | --- |
| `V2Nex-universal.apk` | همه‌ی دستگاه‌ها (اگر مطمئن نیستی، این را نصب کن) |
| `V2Nex-arm64-v8a.apk` | اغلب گوشی‌های جدید |
| `V2Nex-armeabi-v7a.apk` | گوشی‌های قدیمی ۳۲ بیتی |
| `V2Nex-x86_64.apk` و `V2Nex-x86.apk` | شبیه‌ساز و دستگاه‌های x86 |

فایل‌های `app-*-release.apk` همان فایل‌ها هستند و برای آپدیت داخلی نسخه‌های قدیمی نگه داشته شده‌اند.

حداقل نسخه‌ی اندروید: **۷.۰**

## نصب و استفاده

1. فایل APK را از Releases دانلود کن.
2. نصب از منبع ناشناس را برای مرورگر یا فایل‌منیجر فعال کن.
3. APK را نصب و برنامه را باز کن.
4. لینک ساب یا کانفیگ را اضافه کن و یک سرور انتخاب کن.
5. دکمه‌ی اتصال را بزن و مجوز VPN را تأیید کن.

## نکته‌ها

- SSTP با سرورهای SoftEther سازگار است و سازنده‌ی هسته‌ی آن سرورهای دیگر را رسماً پشتیبانی نمی‌کند.
- روی SSTP، پروکسی محلی، «سایت‌های `.ir` بدون VPN» و جدا کردن برنامه‌ها اثر ندارند؛ پینگ آن فقط زمان اتصال TCP را نشان می‌دهد.
- روی WireGuard گزینه‌ی «سایت‌های `.ir` بدون VPN» اثر ندارد.
- کانفیگ‌های AmneziaWG (فایل `.conf` با کلیدهای Jc، S1، H1 و ...) با کتابخانه‌ی AmneziaWG اجرا می‌شوند؛ فایل‌هایی با کلید `Reserved` روی WireGuard ساده پشتیبانی نمی‌شوند.
- فایل‌های OpenVPN باید گواهی‌ها را داخل خود فایل داشته باشند؛ فایلی که به گواهی جدا اشاره کند کار نمی‌کند.

- اگر کانفیگ‌های ساب نیامدند، محدودیت تعداد دستگاه را در پنل بررسی کنید.

## کتابخانه‌ی SSTP

پشتیبانی SSTP از [Open SSTP Client](https://github.com/kittoku/Open-SSTP-Client) (مجوز MIT) استفاده می‌کند. متن مجوز در `app/src/main/assets/open-sstp-client-LICENSE.txt` است.

---

<a id="english"></a>

# V2Nex (English)

An Android VPN client: simple, fast, and supporting the common protocols.

## About

The name **V2Nex** comes from **Nexus** (a connection point). V2Nex is a **multi-core** VPN client:

| Core | Used for |
| --- | --- |
| **Xray** | VLESS, VMess, Trojan, Shadowsocks and more |
| **sing-box** | Hysteria, Hysteria2, TUIC, AnyTLS, SSH, OpenVPN and more |
| **WireGuard** | WireGuard files and configs |
| **AmneziaWG** | AmneziaWG configs |
| **Open SSTP Client** | SSTP |

## Features

### Protocols and configs

- VLESS, VMess (including `vmess://uuid@host:port`), Trojan, Shadowsocks (with plugins), SOCKS, Hysteria and Hysteria2 (obfs, port hopping), TUIC, AnyTLS, SSH, WireGuard, AmneziaWG, OpenVPN and SSTP
- Add a config by link, `.conf` or `.ovpn` file, clipboard, or QR code (camera or gallery image)
- Per-server editor (Transport, TLS / Reality, Fragmentation, ALPN), share as QR or copy
- Full WireGuard `.conf` support
- SSTP: reads Windows scripts (`.ps1`) from the subscription page, or `sstp://user:pass@host:443#name`

### Subscriptions

- Automatic config download, with traffic and expiry information and a warning when either is running out
- Plain links, base64, Marzban / Pasargad / Rebecca JSON (Xray), Clash and Mihomo (YAML), sing-box, SIP008, and WireGuard / OpenVPN files
- Works with 3x-ui, Sanaei, Anix, Marzban, Pasargad, Rebecca, Marzneshin, Remnawave, Hiddify and other panels
- While the VPN is connected, the subscription is fetched through the tunnel first. If the server list does not arrive, it is also tried directly, and the panel then sees your real IP
- The device identifies itself to the panel as `V2Nex`
- HWID: device ID, OS and model are sent to the panel (on by default, because some panels limit a subscription to a number of devices)
- Per-subscription menu and group management: pin, smart connect, rename, edit link, panel website, QR, copy configs, remove failed configs, delete

### Connection

- Slide to connect, tap to disconnect; red, blue and green states with vibration
- Smart connect (can be turned off): tests servers and connects to the fastest
- Fallback to the next server of the same subscription (only with smart connect on)
- Kill switch, with automatic reconnect after 10, 20, 40, then every 60 seconds
- Ping, delay, request loss and jitter tests
- Exit IP and country, live speed, session time and traffic
- Always-on VPN, home screen widget, Quick Settings tile

### Network

- Secure DNS through the tunnel (DoH for Cloudflare, Google and Quad9)
- Iranian GeoIP / Geosite and `.ir` sites can go direct
- TLS Fragment (TLS / Reality over TCP only)
- IPv6 switch and MTU choice
- LAN addresses bypass the VPN; apps can be excluded from the VPN
- Local proxy: SOCKS on `127.0.0.1:10808`, HTTP on `127.0.0.1:10809` (off by default, no password)

### Security and privacy

- SSH host key shown for approval on first use; the connection stops if it changes
- Warnings for configs that skip certificate verification (insecure), for dropped secure DNS or Fragment, and when no traffic gets through
- App lock with fingerprint, face or screen lock (also blocks screenshots)
- On-device connection log with links and IDs removed
- External links ask for confirmation before being added

### More

- Deep links: `vless://`, `vmess://`, `trojan://`, `ss://`, `hysteria2://`, `tuic://`, `v2nex://import?url=`, or share text to V2Nex
- Search, long-press menu, themes (dark backgrounds, accent colors, wallpaper colors on Android 12+, text size)
- Backup and restore through the clipboard (not encrypted, so keep it private)
- Remote settings from `remote.json` (message, minimum version, DNS, direct domains, test URL)
- In-app updates

## Download

Get the latest version from [Releases](../../releases/latest).

| File | For |
| --- | --- |
| `V2Nex-universal.apk` | All devices (choose this if unsure) |
| `V2Nex-arm64-v8a.apk` | Most recent phones |
| `V2Nex-armeabi-v7a.apk` | Older 32-bit phones |
| `V2Nex-x86_64.apk`, `V2Nex-x86.apk` | Emulators and x86 devices |

The `app-*-release.apk` files are the same builds, kept so older versions can update in-app.

Minimum Android version: **7.0**

## Install and use

1. Download the APK from Releases.
2. Allow installing from unknown sources for your browser or file manager.
3. Install and open the app.
4. Add a subscription link or config and select a server.
5. Connect and accept the VPN permission.

## Notes

- SSTP works with SoftEther servers; the core's author does not officially support other servers.
- On SSTP, the local proxy, direct `.ir` sites and per-app exclusion have no effect; ping shows only the TCP connect time.
- Direct `.ir` sites has no effect on WireGuard.
- AmneziaWG configs run on the AmneziaWG library. Plain WireGuard does not support the `Reserved` key.
- OpenVPN files must contain their certificates inline.
- If subscription configs do not appear, check the device limit in your panel.

## SSTP library

SSTP support uses [Open SSTP Client](https://github.com/kittoku/Open-SSTP-Client) (MIT license). The license text is in `app/src/main/assets/open-sstp-client-LICENSE.txt`.
