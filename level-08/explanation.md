# Level 8

## English

The most complex level so far: `office.non-real.com` (Host C) and `home.non-real.com`
(Host D) sit behind a two-router chain (R1 `gate.non-real.com` → R2
`transit.my-isp.org`) that connects out to the `Internet`. The key constraint is that
the **Internet's own routing table is fixed** — it only knows how to reach
`152.170.73.0/26`. That means *every* address behind R1/R2 that must be reachable from
"Somewhere on the Net" has to actually live inside that one `/26` block
(64 addresses, `.0`–`.63`). This is a **VLSM (Variable-Length Subnet Masking)**
exercise: carving one address block into several smaller, differently-sized,
non-overlapping subnets for different links.

The `/26` was split into three pieces:
- `152.170.73.0/27` (`.1`–`.30`) for the Office LAN: C1 = `.1`, R22 = `.2`.
- `152.170.73.32/28` (`.33`–`.46`) for the Home LAN: R23 = `.33`, D1 = `.40` (D1's
  mask is fixed at `/28`, so its subnet size was already decided — only its address
  had to move into free space).
- `152.170.73.60/30` (`.61`–`.62`) for the private R1–R2 transit link: R21 = `.61`,
  R13 = `.62` (R13's IP had to equal R2's *fixed* gateway address, `.62`, since a
  route's gateway must be directly reachable).

With that in place, routing falls into a clean chain:
- Internet → R1 via a fixed route to `152.170.73.0/26`, gateway = R1's WAN address
  `163.107.250.12` (its own fixed interface R12).
- R1 → R2 via a route to that same `152.170.73.0/26` block, gateway = R21
  (`152.170.73.61`) — R1's existing fixed default route (`0.0.0.0/0` → the ISP's own
  uplink `163.107.250.1`) still handles genuinely outside destinations.
- R2 → R1 via a default route (`0.0.0.0/0`), gateway fixed at R13 (`152.170.73.62`) —
  since Office and Home are directly connected to R2, only *other* traffic needs this.
- Host C and Host D each get a default route pointing at their own directly-connected
  router interface (R22 `.2` and R23 `.33`).

## Русский

Самый сложный уровень на данный момент: `office.non-real.com` (хост C) и
`home.non-real.com` (хост D) находятся за цепочкой из двух роутеров (R1
`gate.non-real.com` → R2 `transit.my-isp.org`), которая выходит в `Internet`.
Ключевое ограничение — **таблица маршрутизации самого интернета зафиксирована**: он
знает только, как добраться до `152.170.73.0/26`. Значит, *любой* адрес за R1/R2,
который должен быть достижим "откуда-то из интернета", обязан физически находиться
внутри этого одного блока `/26` (64 адреса, `.0`–`.63`). Это упражнение на **VLSM**
(маски подсети переменной длины): разбиение одного блока адресов на несколько
меньших подсетей разного размера для разных каналов.

Блок `/26` был разделён на три части:
- `152.170.73.0/27` (`.1`–`.30`) для LAN офиса: C1 = `.1`, R22 = `.2`.
- `152.170.73.32/28` (`.33`–`.46`) для домашней LAN: R23 = `.33`, D1 = `.40` (маска
  D1 зафиксирована на `/28`, так что размер подсети был уже задан — оставалось
  только перенести адрес в свободное место).
- `152.170.73.60/30` (`.61`–`.62`) для приватного транзитного канала R1–R2: R21 =
  `.61`, R13 = `.62` (IP интерфейса R13 должен был совпасть с *фиксированным* адресом
  шлюза у R2 — `.62`, так как шлюз маршрута обязан быть напрямую достижим).

После этого маршрутизация выстраивается в чистую цепочку:
- Интернет → R1 через зафиксированный маршрут до `152.170.73.0/26`, шлюз — WAN-адрес
  R1 `163.107.250.12` (его собственный фиксированный интерфейс R12).
- R1 → R2 через маршрут до того же блока `152.170.73.0/26`, шлюз — R21
  (`152.170.73.61`) — существующий фиксированный маршрут по умолчанию R1
  (`0.0.0.0/0` → собственный аплинк провайдера `163.107.250.1`) по-прежнему
  обслуживает действительно внешние адреса назначения.
- R2 → R1 через маршрут по умолчанию (`0.0.0.0/0`), шлюз зафиксирован на R13
  (`152.170.73.62`) — поскольку офис и дом подключены к R2 напрямую, этот маршрут
  нужен только для *остального* трафика.
- Хост C и хост D получают по маршруту умолчанию, указывающему на собственный
  напрямую подключённый интерфейс роутера (R22 `.2` и R23 `.33`).
