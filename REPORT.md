# healthy سرورها (تست اتصال موفق)

تاریخ: 2027-01-01T07:52:30

ورودی: 68,840 · **سالم: 16,511** · IPv6 سالم: 2

فرمت نام: `🇺🇸 0001| kiamoo` (پرچم کشور + شمارهٔ سراسری ۴رقمی)

روش تست: Handshake سطح B (TLS/QUIC/TCP/OpenVPN) بدون ارسال ترافیک واقعی؛ UDP بدون پاسخ، «تأییدنشده» و حذف می‌شود.

نکته: اجرا روی GitHub Actions (خارج ایران، با پشتیبانی IPv6) نتایج کامل‌تری از اجرای محلی می‌دهد.


| پروتکل | سالم |
|---|---:|
| `vless.txt` | 9,637 |
| `vmess.txt` | 190 |
| `ss.txt` | 2,527 |
| `wireguard_amnezia.txt` | 559 |
| `sstp.txt` | 157 |
| `ikev2.txt` | 0 |
| `openvpn.txt` | 677 |
| `openconnect.txt` | 27 |
| `tor.txt` | 150 |
| `psiphon.txt` | 0 |
| `trojan.txt` | 2,204 |
| `hysteria2.txt` | 3 |
| `masque.txt` | 34 |
| `tuic.txt` | 0 |
| `socks5.txt` | 6 |
| `http.txt` | 339 |
| `hysteria.txt` | 0 |
| `mysterium-noop.txt` | 1 |
| `mysterium-openvpn.txt` | 0 |
| `wireguard.txt` | 0 |

## بر اساس کشور
| کشور | تعداد |
|---|---:|
| 🇺🇸 US | 7,477 |
| 🇨🇦 CA | 1,050 |
| 🇩🇪 DE | 1,009 |
| 🇫🇮 FI | 732 |
| 🇬🇧 GB | 645 |
| 🇳🇱 NL | 633 |
| 🇷🇺 RU | 499 |
| 🇵🇭 PH | 449 |
| 🇫🇷 FR | 324 |
| 🇭🇰 HK | 237 |
| 🇯🇵 JP | 227 |
| 🇸🇬 SG | 205 |
| 🇵🇱 PL | 188 |
| 🇸🇪 SE | 184 |
| 🇮🇷 IR | 168 |
| 🇧🇿 BZ | 136 |
| 🇨🇷 CR | 122 |
| 🇰🇷 KR | 116 |
| 🇮🇹 IT | 96 |
| 🇰🇿 KZ | 92 |
| 🇪🇸 ES | 87 |
| 🇸🇦 SA | 87 |
| 🇹🇷 TR | 84 |
| 🇮🇳 IN | 80 |
| 🇧🇷 BR | 76 |
| 🇨🇾 CY | 73 |
| 🇦🇺 AU | 67 |
| 🇧🇬 BG | 66 |
| 🇦🇪 AE | 62 |
| 🇨🇭 CH | 61 |

## بر اساس روش handshake
| روش | تعداد |
|---|---:|
| `tcp` | 12,516 |
| `tls` | 3,281 |
| `tcp_ovpn` | 677 |
| `quic` | 37 |
