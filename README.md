# GEL-guest VPN (VLESS + WebSocket + TLS)

Исправленная конфигурация для **sing-box** / **v2rayNG** / **Nekobox** / **Shadowrocket** и др.

## Что было не так

Ссылка `vless://…` подключалась к серверу (пинг/тест проходил), но трафик в интернет не шёл из‑за типичных проблем клиента:

1. **DNS** — запросы шли мимо туннеля или по сломанному IPv6 на LTE.
2. **Маршрутизация** — не весь трафик уходил в outbound `proxy`.
3. **TLS** — не было uTLS fingerprint (`fp=chrome`) и ALPN, из‑за чего на части сетей WebSocket обрывался.
4. **UDP** — без `packetEncoding=xudp` UDP (QUIC, VoIP, часть приложений) не работал.

## Быстрый старт

### Вариант 1: исправленная ссылка (импорт в приложение)

Скопируйте строку из файла [`share/GEL-guest-fixed.url`](share/GEL-guest-fixed.url).

### Вариант 2: полный конфиг sing-box (рекомендуется)

1. Установите **sing-box** / **SFI** / **Hiddify** / **Nekobox** с движком sing-box.
2. Импортируйте [`sing-box/client.json`](sing-box/client.json).
3. Включите режим **TUN / VPN** (не только «прокси»), чтобы работали Wi‑Fi и сотовая сеть.

### Вариант 3: Xray (v2rayNG, Nekoray)

Импортируйте [`xray/client.json`](xray/client.json) или подпрофиль outbound в своё приложение.

## Параметры сервера

| Параметр | Значение |
|----------|----------|
| Адрес | `real.gelfand.dev` |
| Порт | `443` |
| UUID | `3f8427c3-45c1-40d4-982b-86c447a32d0c` |
| Транспорт | WebSocket |
| Path | `/realws-7vzd9or6mxoqa3x4` |
| Host / SNI | `real.gelfand.dev` |
| TLS | включён, fingerprint Chrome |

## Если всё ещё не работает на LTE

- В sing-box включён `dns.strategy: ipv4_only` — принудительный IPv4 (частая причина на мобильных сетях).
- Отключите **Mux / 多路复用** в настройках приложения.
- Проверьте, что включён **глобальный режим** / **TUN**, а не «только прокси для браузера».
