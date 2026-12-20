# Порт

**Что это:** 16-битный идентификатор приложения/сервиса на транспортном уровне (L4).
**Диапазоны:**
- 0–1023 — well-known (HTTP 80, HTTPS 443, SSH 22)
- 1024–49151 — registered (например, 3306 MySQL)
- 49152–65535 — ephemeral (временные порты клиента)

**Где используется:** [TCP](../01-transport/tcp.md), [UDP](../01-transport/udp.md), [QUIC](../01-transport/quic.md).
**Связи:** соединение TCP = 4-tuple (src IP, src port, dst IP, dst port).
