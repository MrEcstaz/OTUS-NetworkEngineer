# MPLS: BGP free core в Москве и С.-Петербурге

ДЗ 39 (лекции 38-39). Базовый сервис MPLS: коммутация по меткам LDP внутри
офисов, BGP остается только на граничных роутерах.

## 1. Задача

1. Настроить BGP free core в офисе Москва.
2. Настроить BGP free core в офисе С.-Петербург.
3. План работы и изменения зафиксированы в документации.

## 2. План

### 2.1 Роли и топология

Ядро офиса строится по схеме PE/P. PE держат BGP и выносят трафик к
провайдерам, P только коммутируют метки и BGP не знают вовсе.

| Роль | Узел | Обоснование |
|---|---|---|
| PE | R14 | eBGP с AS101 (R22), iBGP AS1001 с R15, стык area 101 (R19) |
| PE | R15 | eBGP с Ламасом AS301 (R21), хаб DMVPN и конец GRE из ДЗ 35 |
| P | R12 | внутренний роутер Москвы, VLAN-ы офисов 10.11.x, HSRP |
| P | R13 | внутренний роутер Москвы, второй набор VLAN-ов, HSRP |
| PE | R18 | eBGP с обоими провайдерами Триады AS520 (R24, R26), конец GRE |
| P | R16 | внутренний роутер СПб, VLAN-ы 10.12.x |
| P | R17 | внутренний роутер СПб, VLAN-ы 10.12.x |

Транзитные линки внутри офисов (все /30):

| Линк | Адреса |
|---|---|
| R12 E0/2 - R14 E0/0 | 10.0.1.1 - 10.0.1.2 |
| R12 E0/3 - R15 E0/1 | 10.0.1.17 - 10.0.1.18 |
| R13 E0/2 - R15 E0/0 | 10.0.1.13 - 10.0.1.14 |
| R13 E0/3 - R14 E0/1 | 10.0.1.5 - 10.0.1.6 |
| R16 E0/1 - R18 E0/0 | 10.0.3.1 - 10.0.3.2 |
| R17 E0/1 - R18 E0/1 | 10.0.3.5 - 10.0.3.6 |

### 2.2 Что включает работа

По лекции 39 база для LSP в пределах домена - LDP: протокол работает в связке с
link-state IGP (у нас OSPF в Москве, внутри СПб - EIGRP), метки раздаются на
predecessor-пути от RIB, LFIB заполняется по best path. Отдельно отмечу: P-роутеры
в текущем дизайне BGP не знали и до MPLS (сессии всегда строились только на
R14/R15/R18, next-hop внешних маршрутов - loopback-и PE, которые разносит IGP).
То есть работа не "снимает BGP с P", а добавляет ядру коммутацию по меткам:
P-роутер с LFIB больше не делает IP-lookup пересылаемых пакетов вообще.

На каждом из семи роутеров:

```
ip cef                              ! уже был включен на всех
mpls label protocol ldp
mpls ldp router-id Loopback0 force
```

На каждом транзитном линке (таблица 2.1):

```
interface <транзит>
 mpls ip
 mpls mtu override 1514            ! в show run отображается как "mpls mtu 1514"
```

`mpls mtu override 1514` - следствие кейса 5.2 (метка съедает 4 байта, на IOL
лечится только так, keyword `override` в running-config не показывается). На
интерфейсах к провайдерам, VLAN-ах доступа и туннелях (Tu0/GRE, Tu1/DMVPN) MPLS
не включается: домен меток ограничен ядром офиса.

## 3. Конфигурация

### 3.1 Москва (R12, R13, R14, R15)

```
! R12 (P)
mpls label protocol ldp
mpls ldp router-id Loopback0 force
interface Ethernet0/2                    ! к R14
 mpls ip
 mpls mtu override 1514
interface Ethernet0/3                    ! к R15
 mpls ip
 mpls mtu override 1514

! R13 (P) - то же, E0/2 (к R15) и E0/3 (к R14)

! R14 (PE) - глобально то же, mpls ip + mpls mtu override 1514 на E0/0, E0/1
! R15 (PE) - глобально то же, mpls ip + mpls mtu override 1514 на E0/0, E0/1
```

Бегущая строка конфига R12 (реальный `show running-config`):

```
mpls label protocol ldp
mpls ldp router-id Loopback0 force
interface Ethernet0/2
 description to R14 e0/0
 ip address 10.0.1.1 255.255.255.252
 ip ospf 1 area 10
 mpls mtu 1514                     ! ведено как "mpls mtu override 1514"
 mpls ip
```

### 3.2 С.-Петербург (R16, R17, R18)

```
! R16 (P)
mpls label protocol ldp
mpls ldp router-id Loopback0 force
interface Ethernet0/1                    ! к R18
 mpls ip
 mpls mtu override 1514

! R17 (P) - то же, E0/1 (к R18)

! R18 (PE) - глобально то же, mpls ip + mpls mtu override 1514 на E0/0, E0/1
```

### 3.3 Границы MPLS-домена

`show mpls interfaces` фиксирует, что LDP включен ровно на транзитах:

```
R12#show mpls interfaces
Interface              IP            Tunnel   BGP Static Operational
Ethernet0/2            Yes (ldp)     No       No  No     Yes
Ethernet0/3            Yes (ldp)     No       No  No     Yes

R16#show mpls interfaces
Interface              IP            Tunnel   BGP Static Operational
Ethernet0/1            Yes (ldp)     No       No  No     Yes
```

## 4. Проверки

### 4.1 BGP free core

На всех P `show ip route bgp` пустой:

```
R12#show ip route bgp
R13#show ip route bgp
R16#show ip route bgp
R17#show ip route bgp
```

BGP при этом живой на PE (аптайм сессий не прерывался ни на минуту настройки):

```
R14#show ip bgp summary | begin Neighbor
10.0.0.15      4   1001   ... 3d22h        ! iBGP Москва
10.0.100.2     4    101   ... 3d22h        ! eBGP AS101
R15#show ip bgp summary | begin Neighbor
10.0.0.14      4   1001   ... 3d22h        ! iBGP Москва
10.0.100.14    4    301   ... 3d22h        ! eBGP Ламас AS301
R18#show ip bgp summary | begin Neighbor
10.0.100.22    4    520   ... 3d22h        ! eBGP Триада R24
10.0.100.26    4    520   ... 3d22h        ! eBGP Триада R26
```

### 4.2 LDP-сессии и LFIB

Сессии на всех транзитных линках, LDP ID = loopback (роутер-id зафиксирован):

```
R12#show mpls ldp neighbor
    Peer LDP Ident: 10.0.0.14:0; Local LDP Ident 10.0.0.12:0
        TCP connection: 10.0.0.14.12242 - 10.0.0.12.646
        State: Oper; Msgs sent/rcvd: 72/75; Downstream
        LDP discovery sources:
          Ethernet0/2, Src IP addr: 10.0.1.2
    Peer LDP Ident: 10.0.0.15:0; Local LDP Ident 10.0.0.12:0
        TCP connection: 10.0.0.15.55434 - 10.0.0.12.646
        State: Oper; Msgs sent/rcvd: 71/80; Downstream
        LDP discovery sources:
          Ethernet0/3, Src IP addr: 10.0.1.18
```

LFIB Москвы целиком. R12 как P меняет метки: для loopback R13 с локальной 16
он переключает на 17 у обоих nexthop (R14 и R15) - ECMP виден двумя строками; для
10.12.0.0/16 ставит метку 29 в сторону R15; до loopback-ов соседних PE и до
транзитных /30 метка не ставится вовсе (Pop Label) - тот самый PHP из лекции
39, egress объявляет implicit null. Видно также, что LDP метчит весь IGP-RIB,
а не только loopback-и: есть записи 10.0.0.19/20 (роутеры area 101/102) и
транзитных /30:

```
R12#show mpls forwarding-table
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
16         17         10.0.0.13/32     0             Et0/2      10.0.1.2
           17         10.0.0.13/32     0             Et0/3      10.0.1.18
17         Pop Label  10.0.0.14/32     0             Et0/2      10.0.1.2
18         Pop Label  10.0.0.15/32     0             Et0/3      10.0.1.18
19         19         10.0.0.19/32     0             Et0/2      10.0.1.2
20         20         10.0.0.20/32     0             Et0/3      10.0.1.18
21         Pop Label  10.0.1.4/30      0             Et0/2      10.0.1.2
22         Pop Label  10.0.1.8/30      0             Et0/2      10.0.1.2
23         Pop Label  10.0.1.12/30     0             Et0/3      10.0.1.18
24         Pop Label  10.0.1.20/30     0             Et0/3      10.0.1.18
25         29         10.12.0.0/16     0             Et0/3      10.0.1.18
```

CEF на P уже работает по метке, без IP-lookup:

```
R12#show ip cef 10.12.10.10
10.12.0.0/16
  nexthop 10.0.1.18 Ethernet0/3 label 29
```

LFIB СПб симметричен: P роутеры СПб ставят метку R18 для всех внешних
префиксов, R18 как PE снимает метку и уходит дальше по IP:

```
R17#show mpls forwarding-table | include 10.11
31         20         10.11.0.0/16     0             Et0/1      10.0.3.6
R18#show mpls forwarding-table | include 10.11
20         No Label   10.11.0.0/16     8676          Tu0        point2point
```

### 4.3 Трафик идет помеченным

Трассировка видит метки (ICMP Time Exceeded с MPLS label sub-TLV, RFC 4950),
первый хоп отвечает "из-под метки":

```
R12#traceroute 10.12.10.10
  1 10.0.1.18 [MPLS: Label 29 Exp 0] 1 msec 1 msec 1 msec
R16#traceroute 10.11.99.2
  1 10.0.3.2 [MPLS: Label 20 Exp 0] 1 msec 1 msec 0 msec
```

Количественное доказательство - счетчик Bytes Label на PE. Счетчик инкрементируется
там, где помеченный пакет ПРИНИМАЕТСЯ (кейс 5.1), поэтому цифры стоят на R15 и
R18 - это байты, пришедшие от их P-роутеров с метками 29 и 20 соответственно:

```
R15#show mpls forwarding-table | include 10.12
29         No Label   10.12.0.0/16     8676          Tu0        point2point
R18#show mpls forwarding-table | include 10.11
20         No Label   10.11.0.0/16     8676          Tu0        point2point
```

Пользовательская связность через помеченное ядро (после включения MPLS):

```
VPCS> ping 10.12.10.10 repeat 5   (VPC1 10.11.10.100 Москва -> VPC8 10.12.10.10 СПб)    5/5
VPCS> ping 10.11.10.100 repeat 5  (VPC8 10.12.10.10 СПб -> VPC1 10.11.10.100 Москва)    5/5
```

### 4.4 MTU с меткой

До фикса (mpls mtu по умолчанию 1500):

```
R12#ping 10.0.0.15 size 1500 df-bit   Success rate is 100 percent (2/2)  ! PHP, без метки
R12#ping 10.0.0.13 size 1500 df-bit   Success rate is 0 percent (0/2)    ! транзит, 1500+4
R12#ping 10.0.0.13 size 1400 df-bit   Success rate is 100 percent (2/2)  ! 1400+4 влезает
```

После `mpls mtu override 1514` на транзитах:

```
R12#ping 10.0.0.13 size 1500 df-bit   Success rate is 100 percent (2/2)
R12#ping 10.0.0.13 size 1510 df-bit   Success rate is 0 percent (0/2)
```

Разбор - в кейсе 5.2.

### 4.5 Регрессия

- VPC1 <-> VPC8 в обе стороны 5/5 (4.3);
- VPC30 Чокурдах -> 10.0.0.27 Лабытнанги 5/5: DMVPN фаза 3 из ДЗ 35 работает,
  туннельные интерфейсы в MPLS-домен не включены и не затронуты;
- все BGP-сессии R14/R15/R18 без переподнятий (3d22h, 4.1);
- OSPF-соседства FULL, LDP-сессии Oper. Во время MTU-экспериментов (4.4)
  зафиксирован однократный ре-естейбл OSPF-соседств и LDP-сессий на Москве;
  после финальной конфигурации переподнятий не наблюдалось;
- NAT/DHCP/NTP из ДЗ 30 не затрагивались.

## 5. Кейсы по ходу работы

### 5.1 Счетчик Bytes Label стоит на том, кто принимает метку, а не на том, кто ставит

Первая мысль для доказательства "ядро коммутирует метки" - посмотреть Bytes
Label Switched на P-роутере, который пушит метку PE. Но счетчик на R12, R13 и
R17 остался нулевым, хотя трафик через них шел (пинги VPC 5/5). Пришлось снять
LFIB на PE: нулевые счетчики на ингрессе - семантика IOS (Bytes Label Switched
считает байты, полученные помеченными и переключенные по LFIB; локально
сформированная метка в счет не идет). Настоящее доказательство - R15 и R18 с
8676 байтами на метках 29 и 20 от своих P. Тот же вывод, кстати, объясняет,
почему у P записи 10.0.0.14/15 показывают Pop Label и 0 байт: на соседние PE
метка не ставится вообще (PHP, implicit null от egress).

### 5.2 Метка +4 байта убивает транзитный пакет 1500, и на IOL это лечится только mpls mtu

Пакеты 1500 с DF транзитом через P перестали проходить (0/2), хотя напрямую к
соседнему PE (PHP, метка не ставится) проходили, а 1400 транзитом проходили
всегда: 1500 + 4 байта метки не проходят проверку mpls mtu=1500 на исходящем
транзитном интерфейсе. Команды `mtu` на интерфейсе IOL нет вообще
(`mtu ?` = % Unrecognized command), а справка `mpls mtu ?` дает диапазон всего
64-1500 и keyword override; `mpls mtu override ?` - диапазон 1501-1580.
Спас именно он (в running-config отображается как `mpls mtu 1514`): после
`mpls mtu override 1514` стандартный пакет 1500 идет транзитом 2/2, а 1510 -
уже нет (все еще упирается в MTU интерфейса на физическом уровне проверки). Для стенда с пользовательским
трафиком это не критично (VPCS ходит мелкими пакетами, туннели GRE из ДЗ 35
уже ограничены mtu 1400), но в реальной сети ровно поэтому ядро крутят с MTU
9000, о чем и лекция 39 намекала подводным камнем.

### 5.3 LDP не раздаст метку на default-маршрут, и BGP-free core от этого не ломается

В LFIB R12 нет записи 0.0.0.0/0: LDP по умолчанию не назначает метку на
default (это защита от случайной коммутации всего интернета). Default-трафик
Москвы идет IP-lookup'ом до PE - и этого достаточно: смысл BGP-free core не в
том, чтобы меткой было накрыто все под ноль, а в том, что P не знает BGP и не
участвует в решениях о внешней маршрутизации. Внешние префиксы, которые PE
раздали в IGP (NSSA external 10.12.0.0/16 в Москве, D EX 10.11.0.0/16 в СПб),
метками накрыты, и основной межфилиальный трафик идет по LSP.

## 6. Порядок отката

Зеркально настройке, конфиги прошлых работ не затрагивались, кроме самого MPLS:

1. R12, R13: `no mpls ip`, `no mpls mtu` на E0/2 и E0/3; R14, R15: то же на
   E0/0 и E0/1; R16, R17: то же на E0/1; R18: то же на E0/0 и E0/1.
2. На всех семи: `no mpls ldp router-id Loopback0`, `no mpls label protocol ldp`
   (вернется дефолт).
3. `write memory` на затронутых узлах после каждого этапа.
4. Контроль отката: `show mpls interfaces` пустой, `show ip route bgp` на P по
   прежнему пустой (BGP с P и не было), матрица связности (VPC1-VPC8 5/5,
   VPC30-10.0.0.27 5/5) проходит как на 4.3, BGP-сессии не переподнимаются.

## 7. Соответствие критериям ДЗ

1. BGP free core в Москве: LDP на R12/R13/R14/R15, меточное ядро (LFIB 4.2,
   CEF с меткой), на P `show ip route bgp` пустой, BGP только на PE (4.1).
2. BGP free core в СПб: то же на R16/R17/R18, PE - R18 (4.2), трассировки с
   метками в обоих офисах (4.3).
3. Связность через ядро: VPC1-VPC8 5/5 в обе стороны (4.3), количественно -
   8676 байт помеченного трафика на каждом PE; регрессия DMVPN и BGP чистая
   (4.5).
4. Документация: этот README - план, роли PE/P, конфиги, проверки, MTU-кейс,
   откат.
