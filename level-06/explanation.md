# Level 6

## English

Now the topology reaches "the Internet" itself: `webserv.non-real.com` (Host A) sits
behind a switch and a router (`gate.non-real.com`), which itself connects to a
simulated `Internet` cloud. This models a typical **server behind a NAT/edge router**
setup, and shows that routing has to work correctly in **both directions** — the
Internet side also needs a route back to the server's subnet.

- A1's fixed IP is `56.235.188.227`. R1 (the router's LAN-side interface) has a fixed
  mask `/25` (`255.255.255.128`) and IP `56.235.188.254`, which sits in network
  `56.235.188.128/25` (host range `.129`–`.254`) — and `.227` is inside that same
  block. So A1's editable mask was set to `255.255.255.128` to match.
- Host A's default route (`0.0.0.0/0`) pointed to the wrong gateway (`56.235.188.1`,
  outside its own subnet — unreachable). It was corrected to `56.235.188.254`, R1's
  real address on Host A's segment.
- The router's own outbound route was `10.0.0.0/8`, which only covers private
  addresses and would never match a request to "somewhere on the Internet". It was
  replaced with a default route `0.0.0.0/0` so **any** non-local destination is
  forwarded out through R2 to the Internet.
- The Internet's route back was too narrow: `56.235.188.0/31` only covers two
  addresses (`.0`–`.1`) and doesn't include the server's actual address `.227`. It was
  corrected to `56.235.188.128/25`, exactly the server's real subnet, so return
  traffic finds its way back through the router.

This level's lesson: a working connection needs **matching routes on both ends** —
the forward path (host → router → Internet) and the reverse path (Internet → router →
host) are configured independently and both must be correct.

## Русский

Теперь топология доходит до самого "Интернета": `webserv.non-real.com` (хост A)
находится за свитчем и роутером (`gate.non-real.com`), который, в свою очередь,
подключён к смоделированному облаку `Internet`. Это моделирует типичную схему
**сервера за пограничным роутером/NAT** и показывает, что маршрутизация должна
работать корректно **в обе стороны** — со стороны интернета тоже нужен обратный
маршрут к подсети сервера.

- Фиксированный IP интерфейса A1 — `56.235.188.227`. R1 (LAN-интерфейс роутера) имеет
  фиксированную маску `/25` (`255.255.255.128`) и IP `56.235.188.254`, что даёт сеть
  `56.235.188.128/25` (диапазон хостов `.129`–`.254`) — и `.227` входит в этот же
  блок. Поэтому редактируемая маска A1 установлена в `255.255.255.128`, чтобы
  совпасть.
- Маршрут по умолчанию хоста A (`0.0.0.0/0`) указывал на неверный шлюз
  (`56.235.188.1`, вне своей подсети — недостижим). Исправлен на `56.235.188.254` —
  реальный адрес R1 в сегменте хоста A.
- Собственный исходящий маршрут роутера был `10.0.0.0/8`, который покрывает только
  приватные адреса и никогда не совпадёт с запросом "куда-то в интернет". Заменён на
  маршрут по умолчанию `0.0.0.0/0`, чтобы **любой** не локальный адрес назначения
  пересылался наружу через R2 в интернет.
- Обратный маршрут со стороны интернета был слишком узким: `56.235.188.0/31`
  покрывает только два адреса (`.0`–`.1`) и не включает реальный адрес сервера
  `.227`. Исправлен на `56.235.188.128/25` — ровно реальную подсеть сервера, чтобы
  обратный трафик находил дорогу назад через роутер.

Вывод этого уровня: для работающего соединения нужны **согласованные маршруты с
обеих сторон** — прямой путь (хост → роутер → интернет) и обратный путь (интернет →
роутер → хост) настраиваются независимо, и оба должны быть верными.
