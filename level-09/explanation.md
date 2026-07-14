# Level 9

## English

The biggest topology so far: two hosts (meson, ion) on a shared switch segment behind
router R1 ("proton"), and two more hosts (cation, gluon) each on their own link
behind router R2 ("boson"), which sits behind R1. R1 also connects out to the
`Internet`. Six goals check every combination: LAN-to-LAN, host-to-remote-host, and
host-to-Internet.

Key lesson (discovered from the error *"private subnets not routed over internet"*):
**private/RFC1918 addresses (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) cannot be
used for anything that must be reached from "the Internet"**. The first attempt
numbered the meson/ion LAN as `192.168.158.0/25` and the cation/gluon-side LAN as
`10.0.0.0/24` — both worked for internal host-to-host goals, but the Internet refused
to route back to them. They were renumbered to public-looking ranges:
`56.198.60.0/25` (meson/ion, matching a hint already present in Internet's own
default route `56.198.60.0/22`) and `45.77.10.0/24` (cation), while gluon kept its
already-public `80.10.192.0/18`-style addressing.

Routing then follows the same layered pattern as level 8, just with one more branch:
- Each host has a default route to its own directly-connected router interface.
- R1 carries two specific routes toward R2 (`45.77.10.0/24` and `80.10.192.0/18`, both
  via R21) plus its own fixed default route to the Internet.
- R2 carries a single default route back up to R1 (via R13), since none of its three
  local interfaces need special-casing.
- The Internet's table lists all three "inside" networks, each via R1's WAN address.

## Русский

Самая большая топология на данный момент: два хоста (meson, ion) в общем сегменте
свитча за роутером R1 ("proton"), и ещё два хоста (cation, gluon), каждый на своём
отдельном канале за роутером R2 ("boson"), который находится за R1. R1 также
выходит в `Internet`. Шесть целей проверяют все комбинации: LAN-to-LAN, хост —
удалённый хост, и хост — интернет.

Ключевой урок (обнаруженный по ошибке *"private subnets not routed over internet"*):
**приватные адреса RFC1918 (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) нельзя
использовать ни для чего, что должно быть достижимо "из интернета"**. Первая
попытка пронумеровала LAN meson/ion как `192.168.158.0/25`, а LAN со стороны
cation/gluon как `10.0.0.0/24` — обе сработали для внутренних целей хост-хост, но
интернет отказался маршрутизировать обратно к ним. Их перенумеровали в
публично-выглядящие диапазоны: `56.198.60.0/25` (meson/ion, что совпало с
подсказкой, уже присутствовавшей в собственном маршруте интернета по умолчанию
`56.198.60.0/22`) и `45.77.10.0/24` (cation), тогда как gluon сохранил уже публичную
адресацию в стиле `80.10.192.0/18`.

Дальше маршрутизация следует той же многоуровневой схеме, что и в уровне 8, только
с одной дополнительной веткой:
- У каждого хоста есть маршрут по умолчанию на собственный напрямую подключённый
  интерфейс роутера.
- R1 несёт два конкретных маршрута к R2 (`45.77.10.0/24` и `80.10.192.0/18`, оба
  через R21), плюс собственный фиксированный маршрут по умолчанию в интернет.
- R2 несёт один маршрут по умолчанию обратно к R1 (через R13), так как ни один из
  его трёх локальных интерфейсов не требует особой обработки.
- Таблица интернета перечисляет все три "внутренние" сети, каждую через WAN-адрес
  R1.
