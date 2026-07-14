# Level 7

## English

Two routers in series: `dev.non-real.net` (Host A) — Router R1 (`tech.non-real.net`)
— Router R2 (`adm.non-real.net`) — `accounting.non-real.net` (Host C). The initial
error, *"Correct IP reached but wrong host"*, is a classic symptom of **overlapping
subnets**: several unrelated links were sharing the exact same address block
`90.198.14.0/24`, so a packet could arrive at the right IP address but on the wrong
physical link/host, because that address existed in more than one place at once.

- R1's two fixed IPs, `90.198.14.1` (R11) and `90.198.14.254` (R12), both sat in the
  same `/24` — impossible for two different interfaces of the same router. Their
  masks (editable) were tightened to `/25` (`255.255.255.128`), splitting the `/24`
  into two non-overlapping halves: `90.198.14.0/25` (host range `.1`–`.126`, used by
  R11 and Host A's A1) and `90.198.14.128/25` (host range `.129`–`.254`, used by R12
  and R2's R21). This is basic **VLSM** (variable-length subnet masking): carving one
  address block into several smaller, non-overlapping subnets.
- A1 (already `90.198.14.2`) just needed its mask changed to `/25` to match R11's new
  subnet.
- R21 was moved to `90.198.14.130`, inside R12's new `/25` block.
- The R22–C1 link was renumbered onto a completely different, unused block
  (`192.168.200.0/24`) to avoid any further collision.
- Each of the four devices needed a default route pointing at its *directly
  connected* next hop: Host A → R11 (`90.198.14.1`), R1 → R21 (`90.198.14.130`),
  R2 → R12 (`90.198.14.254`), Host C → R22 (`192.168.200.1`).

## Русский

Два роутера последовательно: `dev.non-real.net` (хост A) — роутер R1
(`tech.non-real.net`) — роутер R2 (`adm.non-real.net`) — `accounting.non-real.net`
(хост C). Исходная ошибка *"Correct IP reached but wrong host"* — классический
симптом **пересекающихся подсетей**: несколько не связанных друг с другом каналов
использовали один и тот же блок адресов `90.198.14.0/24`, поэтому пакет мог
прийти на правильный IP, но не на тот физический канал/хост, так как этот адрес
существовал сразу в нескольких местах.

- Два фиксированных IP роутера R1 — `90.198.14.1` (R11) и `90.198.14.254` (R12) —
  оба находились в одной и той же сети `/24`, что невозможно для двух разных
  интерфейсов одного роутера. Их маски (редактируемые) были ужесточены до `/25`
  (`255.255.255.128`), разделив `/24` на две непересекающиеся половины:
  `90.198.14.0/25` (диапазон хостов `.1`–`.126`, используется R11 и A1 хоста A) и
  `90.198.14.128/25` (диапазон `.129`–`.254`, используется R12 и R21 роутера R2). Это
  базовый приём **VLSM** (масок подсети переменной длины): разбиение одного блока
  адресов на несколько меньших непересекающихся подсетей.
- Для A1 (уже `90.198.14.2`) достаточно было поменять маску на `/25`, чтобы она
  совпала с новой подсетью R11.
- R21 перенесён на `90.198.14.130` — внутрь нового блока `/25` интерфейса R12.
- Канал R22–C1 перенумерован в совершенно другой, ранее не используемый блок
  (`192.168.200.0/24`), чтобы избежать дальнейших коллизий.
- Каждому из четырёх устройств нужен маршрут по умолчанию, указывающий на
  *напрямую подключённый* следующий узел: хост A → R11 (`90.198.14.1`), R1 → R21
  (`90.198.14.130`), R2 → R12 (`90.198.14.254`), хост C → R22 (`192.168.200.1`).
