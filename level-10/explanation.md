# Level 10

## English

The final and largest level: four hosts across two switched/routed segments behind
two routers (R1 "Router one", R2 "Router two"), with R1 also facing the `Internet`.
Seven goals cover every pairing plus three "reach the Internet" checks.

The key discovery (learned the hard way, via the error *"invalid default route on
internet I"*): unlike ordinary routers, **the simulated Internet node refuses a bare
`0.0.0.0/0` default route** — its single route entry must name a real, specific
destination network. Since Internet only has **one** route row, every "inside"
network that needs to be Internet-reachable has to be summarized under **one single
CIDR**.

That drove the addressing plan: instead of giving Host three's segment (behind R2,
alongside Host four) an unrelated address block, it was carved out of the *same*
`145.113.200.0/24` supernet already used by Host one/two (`.0/25`, via switch
`Switch one`) and Host four (`.128/26`, fixed). The free space `145.113.200.192/27`
(hosts `.193`–`.222`) was assigned to Host three's link:
- R22 = `145.113.200.193`, H31 (Host three) = `145.113.200.194`, both `/27`.
- Host three's route gateway updated to `145.113.200.193`.
- R1 got a specific route to this new `/27` via R21 (`145.113.200.253`, the R1–R2
  transit link), alongside its existing fixed route to Host four's `/26`.
- With all "inside" networks now sub-blocks of one `/24`, Internet's single route
  could simply be `145.113.200.0/24 → 163.172.250.12` (R1's WAN interface) — one
  entry, covers everyone.

Two smaller fixes along the way: Host one/two's switch segment needed matching
masks (H1's fixed IP was already in `145.113.200.0/25`, but its mask and Host two's
address had to be corrected to match — Host two originally sat in an unrelated
`192.168.0.0/16`), and the R1–R2 transit link's mask (on the R1 side) was tightened
from a stray `/24` to the proper `/30` so it wouldn't overlap the other subnets
carved out of the same `/24`.

## Русский

Финальный и самый большой уровень: четыре хоста в двух коммутируемых/маршрутизируемых
сегментах за двумя роутерами (R1 "Router one", R2 "Router two"), причём R1 также
смотрит в `Internet`. Семь целей покрывают все пары хостов плюс три проверки
"достучаться до интернета".

Главное открытие (усвоенное на своём опыте, через ошибку *"invalid default route on
internet I"*): в отличие от обычных роутеров, **симулированный узел интернета не
принимает пустой маршрут по умолчанию `0.0.0.0/0`** — его единственная запись
маршрута должна называть конкретную реальную сеть назначения. Поскольку у интернета
всего **одна** строка маршрута, каждая "внутренняя" сеть, которая должна быть
достижима из интернета, обязана уместиться в **один-единственный CIDR**.

Это определило план адресации: вместо того чтобы дать сегменту Host three (за R2,
рядом с Host four) никак не связанный блок адресов, его вырезали из **той же**
надсети `145.113.200.0/24`, уже используемой Host one/two (`.0/25`, через свитч
`Switch one`) и Host four (`.128/26`, фиксированный). Свободное пространство
`145.113.200.192/27` (хосты `.193`–`.222`) отдали каналу Host three:
- R22 = `145.113.200.193`, H31 (Host three) = `145.113.200.194`, оба `/27`.
- Шлюз маршрута Host three обновлён на `145.113.200.193`.
- R1 получил конкретный маршрут к этому новому `/27` через R21 (`145.113.200.253`,
  транзитный канал R1–R2), рядом с уже существующим фиксированным маршрутом к `/26`
  Host four.
- Когда все "внутренние" сети стали подблоками одной `/24`, единственный маршрут
  интернета можно было задать просто как `145.113.200.0/24 → 163.172.250.12`
  (WAN-интерфейс R1) — одна запись покрывает всех.

По пути ещё два небольших исправления: сегменту-свитчу Host one/two нужны были
совпадающие маски (фиксированный IP Host one уже был в `145.113.200.0/25`, но его
маску и адрес Host two нужно было привести в соответствие — Host two изначально
находился в никак не связанной сети `192.168.0.0/16`), и маска транзитного канала
R1–R2 (со стороны R1) была ужесточена со случайной `/24` до правильной `/30`, чтобы
не пересекаться с другими подсетями, вырезанными из той же `/24`.
