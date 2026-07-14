# Level 5

## English

This is the first level with a real **default gateway / routing table**. Machine A
and Machine B are each on their own point-to-point link to the router ("The Mighty
Router"), through interfaces A1↔R1 and B1↔R2. Since A and B are on *different*
subnets, they cannot reach each other directly — they must send traffic to their
local router interface, which then forwards it to the other side.

- A1 had to be placed in R1's fixed subnet: R1 = `81.58.164.126/255.255.255.128`
  (`/25`, network `81.58.164.0/25`). A1 was set to `81.58.164.100/255.255.255.128`.
- B1 had to be placed in R2's fixed subnet: R2 = `133.55.168.254/255.255.192.0`
  (`/18`, network `133.55.128.0/18`). B1 was set to `133.55.150.1/255.255.192.0`.
- Machine A's route was invalid (`10..0.0.0/8` — malformed CIDR) and pointed to a
  gateway (`192.168.0.254`) that isn't even reachable from A's own subnet. It was
  changed to a **default route** (`default`, matching any destination) with gateway
  `81.58.164.126` — R1's address, i.e. the router's interface actually sitting on
  Machine A's own segment. A **gateway address is only useful if it is directly
  reachable**, so it must belong to the same subnet as the host that uses it.
- Machine B's route destination was already fixed as `default`; only its gateway was
  wrong. It was corrected to `133.55.168.254` — R2's address, the router's interface
  on Machine B's segment.

With correct addressing plus a default route pointing at the right local gateway,
every host can now reach the router directly, and each host can reach the other via
the router.

## Русский

Это первый уровень с настоящим **шлюзом по умолчанию / таблицей маршрутизации**.
Machine A и Machine B находятся каждый на своём отдельном двухточечном канале с
роутером ("The Mighty Router") через интерфейсы A1↔R1 и B1↔R2. Так как A и B
находятся в *разных* подсетях, они не могут связаться напрямую — трафик нужно
сначала отправить на локальный интерфейс роутера, а тот перешлёт его на другую
сторону.

- A1 нужно было разместить в фиксированной подсети R1: R1 =
  `81.58.164.126/255.255.255.128` (`/25`, сеть `81.58.164.0/25`). Для A1 установлено
  `81.58.164.100/255.255.255.128`.
- B1 нужно было разместить в фиксированной подсети R2: R2 =
  `133.55.168.254/255.255.192.0` (`/18`, сеть `133.55.128.0/18`). Для B1 установлено
  `133.55.150.1/255.255.192.0`.
- Маршрут Machine A был невалидным (`10..0.0.0/8` — неправильный формат CIDR) и
  указывал на шлюз (`192.168.0.254`), который вообще недостижим из подсети A. Он был
  заменён на **маршрут по умолчанию** (`default`, покрывающий любой адрес назначения)
  со шлюзом `81.58.164.126` — адресом R1, то есть интерфейса роутера, реально
  находящегося в том же сегменте, что и Machine A. **Адрес шлюза полезен, только
  если он напрямую достижим** — значит, он должен принадлежать той же подсети, что
  и хост, который его использует.
- Маршрут назначения Machine B уже был зафиксирован как `default`; неверным был
  только шлюз. Он исправлен на `133.55.168.254` — адрес R2, интерфейса роутера в
  сегменте Machine B.

При правильной адресации и маршруте по умолчанию, указывающем на верный локальный
шлюз, каждый хост теперь достигает роутера напрямую, а также друг друга через
роутер.
