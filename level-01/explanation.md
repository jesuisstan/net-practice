# Level 1

## English

Two independent pairs of hosts are connected directly to each other (no router in between):

- Host A (my PC) — Host B (my little brother's computer)
- Host C (my Mac) — Host D (my little sister's computer)

For two directly connected hosts to talk to each other, they must belong to the **same
subnet**: their IP addresses, combined with the subnet mask, must produce the same
**network address**.

- Interface A1 had an invalid IP (`104.93.23.281` — 281 is not a valid octet, and it was
  outside brother's subnet anyway). B1 is fixed at `104.99.23.12/255.255.255.0`, i.e.
  network `104.99.23.0/24`. So A1 was set to `104.99.23.1`, a free address in the same
  `/24` network.
- Interface D1 had an invalid IP (`211.190.389.42` — 389 is not a valid octet). C1 is
  fixed at `211.191.93.75/255.255.0.0`, i.e. network `211.191.0.0/16`. So D1 was set to
  `211.191.1.1`, a free address in the same `/16` network.

No gateway/router is needed here because both hosts of each pair are on the same
network segment — the packet only needs a matching network address to be delivered
directly.

## Русский

Здесь есть две независимые пары хостов, соединённых напрямую (без роутера):

- Хост A (мой ПК) — Хост B (компьютер младшего брата)
- Хост C (мой Mac) — Хост D (компьютер младшей сестры)

Чтобы два напрямую соединённых хоста могли общаться, они должны находиться в
**одной подсети**: их IP-адрес в сочетании с маской подсети должен давать один и
тот же **адрес сети**.

- У интерфейса A1 был невалидный IP (`104.93.23.281` — 281 не может быть октетом, к
  тому же адрес был вне подсети брата). B1 зафиксирован как
  `104.99.23.12/255.255.255.0`, то есть сеть `104.99.23.0/24`. Поэтому для A1 был
  выбран свободный адрес этой же сети — `104.99.23.1`.
- У интерфейса D1 был невалидный IP (`211.190.389.42` — 389 не может быть октетом).
  C1 зафиксирован как `211.191.93.75/255.255.0.0`, то есть сеть `211.191.0.0/16`.
  Поэтому для D1 был выбран свободный адрес этой же сети — `211.191.1.1`.

Шлюз (роутер) здесь не нужен, так как оба хоста в каждой паре находятся в одном
сегменте сети — для доставки пакета достаточно совпадения адреса сети.
