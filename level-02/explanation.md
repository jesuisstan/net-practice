# Level 2

## English

Again, two independent pairs of directly connected hosts, but this time some pairs
have a **broken subnet mask** instead of (or in addition to) a broken IP, and one pair
used the reserved **loopback** range by mistake.

- Pair A–B: A1's IP was editable, B1's mask was editable. B1 is fixed at
  `192.168.121.222`. Its mask must be `/27` (`255.255.255.224`, block size 32) to match
  A1's fixed mask, which puts B1 in the network `192.168.121.192/27` (host range
  .193–.222). A1 was set to `192.168.121.201`, a free address in that same block, and
  B1's mask was fixed from the invalid `255.255.255.32` to `255.255.255.224`.
- Pair C–D: both masks were fixed at `/30` (`255.255.255.252`, block size 4), and both
  IPs were editable but originally in the `127.0.0.0/8` **loopback** range, which is
  reserved for a machine talking to itself and is rejected as an "outside interface"
  address (log: *loopback address detected on outside interface*). They were changed
  to `10.0.0.1` and `10.0.0.2`, two host addresses inside the same `/30` block
  (network `10.0.0.0`, broadcast `10.0.0.3`).

Lesson: a subnet mask must be a run of contiguous `1` bits (only certain byte values
are valid: 128/192/224/240/248/252/254/255), and some IP ranges (like `127.0.0.0/8`)
are reserved and cannot be used as regular host addresses.

## Русский

Снова две независимые пары напрямую соединённых хостов, но в этот раз проблема была
не только (или не столько) в самом IP, сколько в **некорректной маске подсети**, а
также в ошибочном использовании зарезервированного диапазона **loopback**.

- Пара A–B: у A1 был редактируемый IP, у B1 — редактируемая маска. B1 зафиксирован на
  `192.168.121.222`. Чтобы совпасть с фиксированной маской A1 (`/27`,
  `255.255.255.224`, блок 32 адреса), маска B1 тоже должна быть `/27` — тогда B1
  попадает в сеть `192.168.121.192/27` (диапазон хостов .193–.222). Для A1 выбран
  свободный адрес этой же сети — `192.168.121.201`, а маска B1 исправлена с невалидной
  `255.255.255.32` на `255.255.255.224`.
- Пара C–D: обе маски зафиксированы как `/30` (`255.255.255.252`, блок 4 адреса), а
  оба IP были редактируемыми, но изначально находились в диапазоне
  **loopback** `127.0.0.0/8`, который зарезервирован для обращения устройства к самому
  себе и не может использоваться как обычный внешний адрес (лог: *loopback address
  detected on outside interface*). Адреса заменены на `10.0.0.1` и `10.0.0.2` — два
  адреса хостов внутри одного блока `/30` (сеть `10.0.0.0`, широковещательный адрес
  `10.0.0.3`).

Вывод: маска подсети должна состоять из непрерывной последовательности единичных
бит (допустимы только определённые значения байта: 128/192/224/240/248/252/254/255),
а некоторые диапазоны IP (например, `127.0.0.0/8`) зарезервированы и не могут
использоваться как обычные адреса хостов.
