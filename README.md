# kiamoo-healthy — خروجی روزانهٔ سرورهای سالم VPN

آینهٔ **عمومی** از خروجی سالم مخزن خصوصی `kiamoo-vpn-hub`. هر روز ۰۱:۰۰ UTC به‌روزرسانی می‌شود.

## ساب‌لینک مستقیم (برای وارد کردن در کلاینت)
```
https://raw.githubusercontent.com/anahid88/kiamoo-healthy/main/ALL_HEALTHY.txt
```
- **v2rayNG:** منوی سه‌خط ← Subscription group settings ← + ← URL ← ذخیره ← Update
- **Hiddify:** New Profile ← Add from URL ← چسباندن لینک
- **FlClash:** Profiles ← New Profile ← URL

## فایل‌ها
| فایل | محتوا |
|---|---|
| `ALL_HEALTHY.txt` |全部 کانفیگ‌های سالم (یکی از این فایل‌ها را به‌عنوان ساب بگیرید) |
| `<protocol>.txt` | فقط یک پروتکل (`vless`, `ss`, `trojan`, `openvpn`, …) |
| `ipv6.txt` | سالم‌های IPv6 |
| `healthy_index.csv` | شماره، پروتکل، کشور، پرچم، تأخیر، متد handshake، نام برچسب‌خورده |
| `REPORT.md` / `report.json` | آمار |

## فرمت نام کانفیگ
`🇺🇸 0001| kiamoo` — پرچم واقعی کشور (از GeoIP آدرس سرور) + شمارهٔ سراسری ۴رقمی + `kiamoo`.

## نحوهٔ تست
Handshake سطح B (TLS/REALITY، QUIC، TCP، OpenVPN) روی سرور GitHub خارج از ایران، timeout ۳ ثانیه. UDP بدون پاسخ «تأییدنشده» حذف می‌شود. «سالم» = برقراری handshake از خارج از ایران، نه تضمین اتصال از داخل ایران.
