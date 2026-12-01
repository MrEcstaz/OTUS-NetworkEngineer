# VPN, GRE, DMVPN

ДЗ 35 (лекции 34-35). GRE-туннель между офисами Москва и Санкт-Петербург,
DMVPN между Москвой (хаб), Чокурдахом и Лабытнанги (споки). Полная IP-связность
узлов вовлеченных офисов.

## 1. Задача

1. GRE между Москва и С.-Петербург (point-to-point).
2. DMVPN: Москва - Чокурдах - Лабытнанги (mGRE + NHRP).
3. IP-связность всех узлов офисов, документация и откат.

## 2. План

### 2.1 Участки и роли

| Роль | Узел | Обоснование |
|---|---|---|
| Конец GRE, хаб DMVPN | R15 | Пограничный роутер Москвы, пир с Ламасами (AS301), точка redist BGP-в-OSPF из ДЗ 24; хаб и GRE-конец на одном роутере |
| Конец GRE | R18 | Пограничный роутер СПб |
| Спок DMVPN | R28 | Роутер Чокурдаха (10.13.0.0/16) |
| Спок DMVPN | R27 | Роутер Лабытнанги (по плану ДЗ 1 без хостовой сети, узел - сам роутер) |

### 2.2 Адресация туннелей

Новые служебные сети взяты из незанятых частей пула 10.0.0.0/16 (план ДЗ 1
использует 10.0.0/1/2/3/100.х):

| Сеть | Назначение |
|---|---|
| 10.0.4.0/30 | GRE point-to-point: R15 = .1, R18 = .2 |
| 10.0.5.0/24 | DMVPN overlay: хаб R15 = .1, спок R28 = .2, спок R27 = .3 |

Source и destination обоих туннелей - Loopback0 (10.0.0.15, 10.0.0.18,
10.0.0.27, 10.0.0.28). NBMA-адреса споков в NHRP - тоже их loopback-и, поэтому
underlay требует видимости адресов 10.0.0.15, 10.0.0.27, 10.0.0.28 в обе
стороны (раздел 3.1).

### 2.3 Маршрутизация по туннелям

- GRE: статика офисных /16 через туннель - на R15 `10.12.0.0/16 via 10.0.4.2` с
  redist в OSPF (route-map, только 10.12/16), на R18 `10.11.0.0/16 via 10.0.4.1`
  с redist в EIGRP SPB (named, topology base).
- DMVPN: отдельный процесс EIGRP AS 65005 только на Tu1; сети - оверлейная /24,
  у R28 еще 10.13.0.0/16, у R27 loopback. Фаза 3: на хабе `ip nhrp redirect` и
  `no ip next-hop-self / no ip split-horizon eigrp 65005`, на споках
  `ip nhrp shortcut`. Итог: регистрации и соседство через хаб, трафик
  спок-спок прямым туннелем.

## 3. Конфигурация

### 3.1 Underlay (до туннелей)

Специфика стенда: Москва видит внешних только по default-маршруту от AS101
(R22), а AS101 по политике антитранзита из ДЗ 8 ничего конкретного R14 не
анонсирует. Lamas (AS301) - единственное AS с полной таблицей. Поэтому
underlay-видимость строится на анонсе loopback-ов споков роутером Триады и
двух статиках на R15:

```
! R25 (AS520, RR): анонс loopback-ов площадок, тот же паттерн, что 10.13/16 в ДЗ 30
ip route 10.0.0.27 255.255.255.255 10.0.100.30
ip route 10.0.0.28 255.255.255.255 10.0.100.34
router bgp 520
 address-family ipv4
  network 10.0.0.27 mask 255.255.255.255
  network 10.0.0.28 mask 255.255.255.255

! R15: доступ к спокам через Lamas (его единственный внешний пир)
ip route 10.0.0.27 255.255.255.255 10.0.100.14
ip route 10.0.0.28 255.255.255.255 10.0.100.14

! R27: шлюз по умолчанию на стык с R25 (в под planе Лабытнанги трафика не было)
ip route 0.0.0.0 0.0.0.0 10.0.100.29
```

Проверки underlay (source обязательно loopback0, см. 5.2):

```
R15#ping 10.0.0.18 source loopback 0   Success rate is 100 percent (3/3)
R28#ping 10.0.0.14 source loopback 0   Success rate is 100 percent (3/3)
R28#ping 10.0.0.15 source loopback 0   Success rate is 100 percent (3/3)

! последняя проверка - спок видит туннельный источник хаба напрямую
```

### 3.2 GRE R15 - R18

```
! R15
interface Tunnel0
 description GRE Moscow-SPb
 ip address 10.0.4.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel destination 10.0.0.18
 tunnel mode gre ip
!
ip route 10.12.0.0 255.255.0.0 10.0.4.2
ip prefix-list VIA-GRE seq 5 permit 10.12.0.0/16
route-map STATIC2OSPF permit 10
 match ip address prefix-list VIA-GRE
router ospf 1
 redistribute static subnets route-map STATIC2OSPF

! R18 (зеркально)
interface Tunnel0
 description GRE SPb-Moscow
 ip address 10.0.4.2 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel destination 10.0.0.15
 tunnel mode gre ip
!
ip route 10.11.0.0 255.255.0.0 10.0.4.1
router eigrp SPB
 address-family ipv4 unicast autonomous-system 2042
  topology base
   redistribute static metric 100000 100 255 1 1400
```

### 3.3 DMVPN

Хаб R15:

```
interface Tunnel1
 description DMVPN hub
 ip address 10.0.5.1 255.255.255.0
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel mode gre multipoint
 ip nhrp network-id 1005
 ip nhrp authentication OTUS
 ip nhrp map multicast dynamic
 ip nhrp redirect
 no ip next-hop-self eigrp 65005
 no ip split-horizon eigrp 65005
 no ip redirects
!
router eigrp 65005
 no auto-summary
 eigrp router-id 10.0.0.15
 network 10.0.5.0 0.0.0.255
```

Спок R28 (Чокурдах):

```
interface Tunnel1
 description DMVPN spoke COK
 ip address 10.0.5.2 255.255.255.0
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel mode gre multipoint
 ip nhrp network-id 1005
 ip nhrp authentication OTUS
 ip nhrp nhs 10.0.5.1 nbma 10.0.0.15
 ip nhrp map multicast 10.0.0.15
 ip nhrp shortcut
 no ip redirects
!
router eigrp 65005
 no auto-summary
 eigrp router-id 10.0.0.28
 network 10.0.5.0 0.0.0.255
 network 10.13.0.0 0.0.255.255
```

Спок R27 (Лабытнанги) - тот же шаблон, отличаются адреса и рекламируемые
сети (по плану ДЗ 1 хостовой сети у Лабытнанги нет, узел - сам роутер):

```
interface Tunnel1
 description DMVPN spoke LAB
 ip address 10.0.5.3 255.255.255.0
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel mode gre multipoint
 ip nhrp network-id 1005
 ip nhrp authentication OTUS
 ip nhrp nhs 10.0.5.1 nbma 10.0.0.15
 ip nhrp map multicast 10.0.0.15
 ip nhrp shortcut
 no ip redirects
!
router eigrp 65005
 no auto-summary
 eigrp router-id 10.0.0.27
 network 10.0.5.0 0.0.0.255
 network 10.0.0.27 0.0.0.0
```

Отдельный `ip nhrp map 10.0.5.1 10.0.0.15` спокам не нужен: маппинг адреса NHS
создаёт сам из команды `ip nhrp nhs ... nbma ...`, а явный map поверх nhs IOS
отвергает при применении («added through "ip nhrp nhs"»).

## 4. Проверки

### 4.1 GRE

```
R15#show interface Tunnel0 | include up
Tunnel0 is up, line protocol is up

R15#ping 10.0.4.2 repeat 2
Success rate is 100 percent (2/2)
R15#ping 10.0.4.2 size 1400 repeat 2
Success rate is 100 percent (2/2)

! Трассы через туннель: первый хоп - адрес входа в оверлей. Конечные VPCS не
! отвечают на TTL-exceeded, поэтому трасса до 10.12.10.10 обрывается после
! входа в GRE; прохождение туннеля подтверждают первый хоп и пинги узлов ниже
R18#traceroute 10.11.10.100
  1 10.0.4.1 5 msec 1 msec 0 msec
  2 10.0.1.13 1 msec 0 msec 1 msec
  3 10.11.10.100 [AS 1001] 1 msec 1 msec 1 msec
R15#traceroute 10.12.10.10
  1 10.0.4.2 [AS 301] 1 msec 1 msec 0 msec
  2  *  *  *
R12#traceroute 10.12.10.10
  1 10.0.1.18 0 msec 0 msec 0 msec   ! R15, дальше - GRE
  2  *  *  *

! Узлы офисов:
VPCS> ping 10.11.10.100 repeat 5   (VPC8 10.12.10.10 СПб)     seq 1-5, 0 потерь
VPCS> ping 10.12.10.10 repeat 5    (VPC1 10.11.10.100 Москва) seq 1-5, 0 потерь

! Маршрут Москвы получен в СПб по EIGRP как внешняя статика через GRE:
R17#show ip route 10.11.0.0
Routing entry for 10.11.0.0/16
  Known via "eigrp 2042", distance 170, metric 1536000, type external
  Last update from 10.0.3.6 on Ethernet0/1
      Route metric is 1536000, ... minimum MTU 1400 bytes
```

### 4.2 DMVPN: регистрации и соседство

```
R15#show dmvpn
Interface: Tunnel1, Type:Hub, NHRP Peers:2,
 # Ent  Peer NBMA Addr Peer Tunnel Add State  UpDn Tm Attrb
     1 10.0.0.28              10.0.5.2    UP 00:03:30     D
     1 10.0.0.27              10.0.5.3    UP 00:03:41     D

R15#show ip eigrp neighbors      ! Tu1: 10.0.5.2 и 10.0.5.3, uptime 3 мин

R28#show dmvpn
Interface: Tunnel1, Type:Spoke, NHRP Peers:2,
     1 10.0.0.15              10.0.5.1    UP 00:10:21     S
     1 10.0.0.27              10.0.5.3    UP 00:02:53     D   ! динамическая
                                                               ! регистрация
                                                               ! второго спока
```

### 4.3 DMVPN: таблицы и связность

```
! Таблицы: префиксы споков с next-hop друг у друга напрямую (фаза 3);
! сеть 10.13.0.0 0.0.255.255 захватывает и Loopback100 NAT-пула, поэтому
! в таблицах встречается еще 10.13.100.0/24 - это ожидаемо
R27#show ip route eigrp
D 10.13.10.0/24 [90/28185600] via 10.0.5.2, Tunnel1
D 10.13.20.0/24 [90/28185600] via 10.0.5.2, Tunnel1
D 10.13.99.0/24 [90/28185600] via 10.0.5.2, Tunnel1

R15#show ip route eigrp
D 10.13.10.0/24 [90/26905600] via 10.0.5.2, Tunnel1  (...)

! Узел Чокурдаха достает узел Лабытнанги:
VPCS> ping 10.0.0.27 repeat 5     (VPC30 10.13.10.10) seq 1-5, 0 потерь

! Прямой туннель спок-спок: трасса не идет через хаб
R27#traceroute 10.13.10.10
  1 10.0.5.2 0 msec 0 msec 1 msec
  2 10.13.10.10 1 msec 1 msec 0 msec

! NHRP-маппинг, построенный при первом же трафике (R28):
10.0.5.3/32 via 10.0.5.3
   Type: dynamic, Flags: router nhop
   NBMA address: 10.0.0.27

! Оверлейный MTU: пакеты 1400 проходят оба туннеля
R15#ping 10.0.5.2 size 1400 repeat 2
Success rate is 100 percent (2/2)
```

### 4.4 Регрессия: под него не задето

```
VPCS> ping 10.11.10.100 repeat 5   (VPC30 Чок. - Москва)      5/5
VPCS> ping 10.0.0.25  repeat 5     (VPC31 - внешний через NAT) 5/5
VPCS> ping 10.13.20.10 repeat 5    (VPC1 - Чокурдах)           5/5

R15#show ip bgp summary | begin Neighbor
10.0.0.14   4  1001  ... 2d00h   2      ! iBGP с R14 не переподнимался
10.0.100.14 4   301  ... 2d00h   2      ! eBGP с Lamas не переподнимался
```

NAT/HSRP/DHCP/NTP и анонсы ДЗ 20-30 не менялись; изменения чужих конфигов -
только два network и два статика на R25 (повторяют паттерн 10.13/16 из ДЗ 30)
и статик-дефолт на R27.

## 5. Кейсы по ходу работы

### 5.1 Underlay нельзя строить на P2P-адресах стыков

Первая версия underlay-статиков вела на NBMA-адреса споков 10.0.100.28/30 и
10.0.100.32/30. Пинги умерли: провайдеры эти /30 не анонсируют и не маршрутизи-
руют (10.0.100.0/24 - внутренние стыки площадок), запрос умирал на первом же
провайдере. Логичное решение - NBMA тоже loopback-и: R25 анонсирует
10.0.0.27/28 в BGP (уже умел это с 10.13/16), R15 имеет на них статик через
свой пир с Lamas, споки живут по default-маршруту. После анонса туннели
поднялись с первой попытки.

### 5.2 Пинги underlay проверяли с source loopback0

R14/R28/R27 не пинговали друг друга даже по рабочим путям: implicit source у
пинга - адрес исходящего интерфейса (транзитный /30 или внутренняя 10.0.1.0/24
Москвы), ответа на которые у провайдера нет. С `source loopback 0` все проверки
сошлись (3/3). Тот же принцип зафиксирован в конфигах: туннельные источники -
loopback-и, у R27 под это добавлен дефолт-маршрут.

### 5.3 Статика на R18 «спрятала» 10.11 из EIGRP

Как только на R18 появился статик 10.11/16 через GRE (AD 1 против 20 у BGP),
BGP-маршрут стал неактивным, а redistribute bgp раздает только активные
маршруты - R17 на время остался вообще без 10.11/16. Лечится redist static:
офисный префикс пришел в EIGRP как D EX, связность восстановилась и маршрут
пошел через GRE (трасса R18 hop1 10.0.4.1).

### 5.4 В EIGRP named redistribute живет в topology base

На R18 `redistribute static` на уровне address-family не существует
(% Invalid input), `default-metric` тоже. Правильное место - topology base
внутри address-family (там же, где уже был redistribute bgp из ДЗ 20).

### 5.5 Споки не видели друг друга: split-horizon и next-hop-self на хабе

С базовым EIGRP-конфигом спок-спок соседствуют через хаб, но маршрутов друг
друга не получают: default split-horizon на интерфейсе хаба не дает
рекламировать префикс обратно в тот же интерфейс, а next-hop-self подменяет
next-hop на адрес хаба. По лекции 35 (демо фазы 3) на Tu1 хаба добавлены
`no ip split-horizon eigrp 65005` и `no ip next-hop-self eigrp 65005` -
префиксы появились с честным next-hop, первый же пинг VPC30-10.0.0.27 построил
прямой туннель (динамический NHRP-map 10.0.0.27 в таблице R28, трасса R27 в
Чокурдах идет одним хопом 10.0.5.2, хаб в пути не участвует).

## 6. Порядок отката

Зеркально настройке, чужие конфиги возвращаются в состояние ДЗ 30:

1. R15: `no router eigrp 65005` (или no-строки network), interface Tunnel1 -
   `no ip nhrp network-id` (остальное сносится вместе с интерфейсом),
   `no interface Tunnel1`; interface Tunnel0 - снять описание и адрес,
   `no interface Tunnel0`; `no ip route 10.12.0.0 255.255.0.0 10.0.4.2`,
   `no redistribute static subnets route-map STATIC2OSPF` в ospf 1,
   удалить prefix-list и route-map; `no ip route 10.0.0.27 ...`,
   `no ip route 10.0.0.28 ...`.
2. R18: `no interface Tunnel0`, `no ip route 10.11.0.0 255.255.0.0 10.0.4.1`,
   `no redistribute static` в topology base af ipv4.
3. R28, R27: `no router eigrp 65005`, `no interface Tunnel1`; R27 дополнительно
   `no ip route 0.0.0.0 0.0.0.0 10.0.100.29`.
4. R25: `no network 10.0.0.27 ...`, `no network 10.0.0.28 ...` (AF ipv4),
   `no ip route 10.0.0.27 ...`, `no ip route 10.0.0.28 ...`; network и маршруты
   из ДЗ 30 (10.13/16) не трогать.
5. `write memory` на затронутых узлах после каждого этапа.
6. Контроль отката: туннельных интерфейсов нет, `show ip bgp 10.0.0.27` пусто,
   офисная матрица связности (ДЗ 30 раздел 4.6) проходит как раньше, BGP-сессии
   не переподнимались.

## 7. Соответствие критериям ДЗ

1. GRE между Москва и СПб: Tunnel0 R15-R18 (10.0.4.0/30), up/up, узлы офисов
   ходят друг к другу через туннель (трассы 4.1, пинги VPC1-VPC8).
2. DMVPN Москва-Чокурдах-Лабытнанги: хаб R15, споки R28/R27, mGRE+NHRP
   (network-id 1005, аутентификация), EIGRP 65005, фаза 3 с shortcut/redirect;
   регистрации, соседство и прямой спок-спок туннель на 4.2-4.3.
3. IP-связность узлов офисов: VPC30-10.0.0.27 5/5, VPC1-VPC8 в обе стороны,
   office-таблицы через GRE-статики (4.1) и EIGRP-оверлей (4.3).
4. Регрессия: связность и протоколы предыдущих работ не задеты (4.4).
5. Документация: этот README (план, конфиги, проверки, кейсы, откат).
