# Protocol Explorer — конспект по интернет-протоколам

Краткий конспект по сетевым протоколам. Информация взята с сайта:
[protocol-explorer-alpha.vercel.app](https://protocol-explorer-alpha.vercel.app)

## Структура

Протоколы разложены **по тематикам** (папкам). Один протокол — один файл.
В смежных темах — только перекрёстные ссылки.



## Темы

1. [Транспорт (L4)](protocols/01-transport/README.md) — TCP, UDP, QUIC
2. [Сеть (L3)](protocols/02-network/README.md) — IP, IPv6, ICMP, IGMP, BGP
3. [Канальный уровень (L2/L1)](protocols/03-link/README.md) — Ethernet, PPPoE, Wi-Fi
4. [VPN](protocols/04-vpn/README.md) — WireGuard, IPsec
5. [Безопасность](protocols/05-security/README.md) — TLS/SSL, HTTPS, DoH, DNSSEC, SSH, WPA3, RADIUS
6. [Web](protocols/06-web/README.md) — HTTP, WebSocket, WebRTC, Captive Portal
7. [Прокси](protocols/07-proxies/README.md) — HTTP Proxy, SOCKS5, Reverse Proxy
8. [Медиа и VoIP](protocols/08-media/README.md) — SIP, RTSP, RTMP
9. [Почта](protocols/09-mail/README.md) — SMTP, POP3, IMAP
10. [Инфраструктура сети](protocols/10-infrastructure/README.md) — DNS, DHCP, NTP, FTP
11. [LAN-сервисы](protocols/11-lan-services/README.md) — SMB
12. [Промышленность](protocols/12-industrial/README.md) — Modbus

## Правила раскладки

- **HTTP** живёт в `06-web/`, **HTTPS** — в `05-security/` (не дублируются).
- **TLS/SSL** — в `05-security/`, используется в HTTPS, DoH, SMTPS, IMAPS.
- **DNS** — в `10-infrastructure/`, а **DoH** и **DNSSEC** — в `05-security/`.
- **Wi-Fi** — в `03-link/`, а **WPA3** — в `05-security/`.
- **IPsec** и **WireGuard** — в `04-vpn/`, а не в `05-security/`.

## Ссылки

- [Сквозной указатель протоколов](index.md)
