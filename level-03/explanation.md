# Level 3

## English

This level introduces a **switch**: Host_A, Host_B and Host_C are all connected to the
same switch (`Switch_1`), which forms one single **broadcast domain / Ethernet
segment**. A switch works at layer 2 (it just forwards frames between ports) and does
not need an IP address of its own — that's why it has no editable fields.

Because all three hosts share the same physical segment, they all need an IP address
that belongs to **one common subnet**:

- A1's IP was fixed at `104.198.220.125`; its mask was editable and set to
  `255.255.255.128` (`/25`, block size 128), giving network `104.198.220.0/25`
  (host range `.1`–`.126`).
- C1's mask was fixed at the same `/25`; its IP (`104.198.220.277`, invalid octet) was
  changed to a free address in that block: `104.198.220.100`.
- B1 had both fields editable and originally held an invalid address
  (`127.168.42.42`, wrong format) with a `/16` mask; it was set to
  `104.198.220.101` / `255.255.255.128` — inside the very same `/25` block.

Once all three interfaces sit in `104.198.220.0/25`, the switch can forward frames
between any pair of them and every goal succeeds.

## Русский

В этом уровне появляется **коммутатор (switch)**: Host_A, Host_B и Host_C подключены
к одному свитчу (`Switch_1`), который образует единый **широковещательный домен /
Ethernet-сегмент**. Свитч работает на 2-м уровне (просто передаёт кадры между
портами) и не нуждается в собственном IP-адресе — поэтому у него нет
редактируемых полей.

Так как все три хоста находятся в одном физическом сегменте, всем им нужен
IP-адрес из **одной общей подсети**:

- IP интерфейса A1 зафиксирован как `104.198.220.125`; маска была редактируемой и
  установлена в `255.255.255.128` (`/25`, блок 128 адресов), что даёт сеть
  `104.198.220.0/25` (диапазон хостов `.1`–`.126`).
- Маска C1 зафиксирована на том же `/25`; его IP (`104.198.220.277` — невалидный
  октет) заменён на свободный адрес этого же блока: `104.198.220.100`.
- У B1 оба поля были редактируемыми и изначально содержали невалидный адрес
  (`127.168.42.42`, неверный формат) с маской `/16`; установлены значения
  `104.198.220.101` / `255.255.255.128` — внутри того же блока `/25`.

Когда все три интерфейса оказываются в сети `104.198.220.0/25`, свитч может
передавать кадры между любой парой хостов, и все цели выполняются.
