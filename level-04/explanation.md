# Level 4

## English

This level adds a **router** (`My_Gate`) with three interfaces (R1, R2, R3), plus a
switch. Host A and Host B are connected via `Switch-1` to the router's `R1`
interface — so A, B and R1 all sit on the **same Ethernet segment / subnet**, exactly
like a switched network. R2 and R3 belong to other, already-correctly-configured
links of the router and are not involved in this level's goals — they're only there to
show a router can have several interfaces, each its own little network.

The goals ask A and B to reach each other, and also to reach the router itself
(`My_Gate`) — this checks that a **default gateway device is also just a normal host
on its own subnet**, addressable directly by its own interface IP.

- A1's IP is fixed at `80.209.117.132`; its mask was set to `255.255.255.192` (`/26`,
  block 64), giving network `80.209.117.128/26` (host range `.129`–`.190`). This block
  was picked because it doesn't overlap the router's other subnets on `80.209.117.0/25`
  (R2) and `80.209.117.192/26` (R3).
- B1 was given `80.209.117.150` / `255.255.255.192` — inside that same `/26`.
- R1 was given `80.209.117.129` / `255.255.255.192` — the first usable host address of
  that block.

With A1, B1 and R1 all in `80.209.117.128/26`, the switch happily delivers frames
between any pair of them.

## Русский

В этом уровне появляется **роутер** (`My_Gate`) с тремя интерфейсами (R1, R2, R3), а
также свитч. Host A и Host B подключены через `Switch-1` к интерфейсу `R1` роутера —
то есть A, B и R1 находятся в **одном Ethernet-сегменте / подсети**, как в обычной
коммутируемой сети. Интерфейсы R2 и R3 относятся к другим, уже корректно
настроенным линиям роутера и не участвуют в целях этого уровня — они просто
показывают, что у роутера может быть несколько интерфейсов, каждый в своей
маленькой сети.

Цели уровня требуют, чтобы A и B видели друг друга, а также чтобы оба видели сам
роутер (`My_Gate`) — это проверяет, что **шлюз по умолчанию — это тоже обычный узел
в своей подсети**, к которому можно обратиться напрямую по IP его интерфейса.

- IP интерфейса A1 зафиксирован как `80.209.117.132`; маска установлена в
  `255.255.255.192` (`/26`, блок 64), что даёт сеть `80.209.117.128/26` (диапазон
  хостов `.129`–`.190`). Этот блок выбран потому, что он не пересекается с другими
  подсетями роутера: `80.209.117.0/25` (R2) и `80.209.117.192/26` (R3).
- Для B1 установлено `80.209.117.150` / `255.255.255.192` — внутри того же `/26`.
- Для R1 установлено `80.209.117.129` / `255.255.255.192` — первый доступный адрес
  этого блока.

Когда A1, B1 и R1 находятся в одной сети `80.209.117.128/26`, свитч успешно
передаёт кадры между любой парой этих узлов.
