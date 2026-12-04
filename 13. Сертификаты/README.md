# Сертификаты: IPsec поверх GRE и DMVPN по сертификатам PKI

ДЗ 41 (лекции 40-41 PKI/CA, база IPsec из лекций 36-37). Туннели из ДЗ 35 -
GRE Москва-СПб (Tunnel0) и DMVPN с хабом в Москве (Tunnel1) - закрыты IPsec,
аутентификация IKEv2 не по pre-shared key, а по сертификатам собственного CA:
SCEP-энроллмент, rsa-sig, identity по FQDN.

## 1. Задача

1. GRE поверх IPsec между офисами Москва и С.-Петербург.
2. DMVPN поверх IPsec между Москвой, Чокурдахом и Лабытнанги.
3. IP-связность всех узлов офисов.
4. План работы и изменения зафиксированы в документации.
Дополнительно (взято): IPsec использует CA и сертификаты.

## 2. План

### 2.1 Роли узлов

| Узел | Роль в работе | Что защищаем |
|---|---|---|
| R14 | удостоверяющий центр OTUS-CA, SCEP по HTTP на 10.0.0.14 | - |
| R15 | Москва: конец GRE и хаб DMVPN, IKEv2-пир R18/R27/R28 | Tu0, Tu1 |
| R18 | С.-Петербург: конец GRE | Tu0 |
| R27 | Лабытнанги: спок DMVPN | Tu1 |
| R28 | Чокурдах: спок DMVPN | Tu1 |

CA размещен на R14: это всегда включенный PE Москвы, его loopback 10.0.0.14
достижим от всех четырех шифруемых узлов по существующей BGP/IGP-сетке (NBMA у
нас единое маршрутизируемое пространство без NAT - подтверждается атрибутом D в
таблице DMVPN, п. 6.3). Энроллятся R15, R18, R27, R28.

Шифруется транспорт GRE-туннелей: ESP в transport mode между tunnel source
(Loopback0 сторон), как на лекции 36 для схемы "GRE over IPsec" - снаружи ESP
с protocol 47 внутри, поверх него GRE. Конфигурация самих туннелей (NHRP,
EIGRP 65005, MTU) из ДЗ 35 не менялась, добавлена только строка
`tunnel protection`.

### 2.2 Доверие и параметры

- IKEv2: proposal aes-cbc-256 / sha256 / group 14; аутентификация rsa-sig в
  обе стороны; identity local fqdn Rxx.otus.local, match identity remote fqdn
  domain otus.local - пиры принимаются только из нашего домена.
- ESP: transform-set esp-aes 256 esp-sha256-hmac, mode transport.
- Получение сертификатов: SCEP по HTTP (порт 80 на CA), предварительная
  сверка fingerprint CA-сертификата при `crypto pki authenticate`.

### 2.3 Порядок работ

1. Инфраструктурная подготовка (п. 2.4).
2. CA на R14, SCEP-эндпоинт по HTTP.
3. Trustpoint, authenticate (сверка fingerprint), enroll на R15/R18/R27/R28.
4. IKEv2 proposal/policy/profile, transform-set, ipsec profile на всех четырех.
5. `tunnel protection` на Tu0 (R15, R18) и Tu1 (R15, R27, R28).
6. Проверки SA/DMVPN/связности, регрессия.
7. Отключение HTTP на CA после энроллмента (просили в методичке).

### 2.4 Инфраструктурная подготовка: обратный путь SCEP

Первые попытки SCEP-энроллмента со спок зависли: HTTP-обмен до CA доходил,
ответ не возвращался - обратный путь по сетке провайдеров был дырявым. Дыры две:

- транзитные /30 между споками и провайдерами не были объявлены в BGP AS520;
  добавил `network ... mask 255.255.255.252` на роутерах AS520:

```
R24(config-router)# network 10.0.100.20 mask 255.255.255.252
R25(config-router)# network 10.0.100.28 mask 255.255.255.252
R25(config-router)# network 10.0.100.32 mask 255.255.255.252
R26(config-router)# network 10.0.100.24 mask 255.255.255.252
R26(config-router)# network 10.0.100.36 mask 255.255.255.252
```

- R22 (AS101) отдавал маршруты в сессию с R14 без подмены next-hop:

```
R22(config-router)# neighbor 10.0.100.1 next-hop-self
```

После этого SCEP-обмен прошел целиком, энроллменты R18/R27/R28 выполнились с
первого обращения (фикс R22 проверен в startup-config, `write memory` [OK]).

## 3. Конфигурация CA (R14)

Генерация ключей CA и самого сервера:

```
R14(config)#crypto key generate rsa usage-keys modulus 2048 label OTUS-CA
R14(config)#crypto pki server OTUS-CA
R14(cs-server)# issuer-name CN=OTUS-CA, OU=OTUS
R14(cs-server)# lifetime ca 1825
R14(cs-server)# grant auto
R14(cs-server)# no shutdown
% Certificate Server enabled.
R14(config)#ip http server
```

SCEP-эндпоинт обслуживает встроенный HTTP-сервер, поэтому на CA включен
`ip http server`. Состояние после всех энроллментов:

```
R14#show crypto pki server
Certificate Server OTUS-CA:
    Status: enabled
    State: enabled
    Server's configuration is locked  (enter "shut" to unlock it)
    Issuer name: CN=OTUS-CA, OU=OTUS
    CA cert fingerprint: 8AA4E9BA 6D7ADD5C 2174B9D4 37BF8070
    Granting mode is: auto
    Last certificate issued serial number (hex): 8
    CA certificate expiration timer: 06:37:50 UTC Dec 3 2031
    CRL NextUpdate timer: 12:37:50 UTC Dec 4 2026
    Current primary storage dir: nvram:
    Database Level: Minimum - no cert data written to storage
```

SCEP-эндпоинт обслуживает встроенный HTTP-сервер (`ip http server`). По
окончании энроллментов HTTP снят (как требовала методичка) и конфиг сохранен:

```
R14(config)#no ip http server
Dec  4 11:00:25.941: %PKI-6-CS_DISABLED: Certificate server now disabled.
R14#write memory
Building configuration...
[OK]
```

Сознательные лабораторные упрощения: `grant auto` (автоматическое одобрение
запросов вместо ручного grant по списку), `revocation-check none` и отсутствие
доставки CRL на клиентах. В проде: ручной grant или ACL на энроллмент,
CRL/OCSP, HTTPS вместо HTTP.

## 4. Энроллмент узлов

### 4.1 Ключи и trustpoint (на примере R28)

```
R28(config)#ip domain-name otus.local
R28(config)#crypto key generate rsa usage-keys modulus 2048 label R28
R28(config)#crypto pki trustpoint OTUS-CA
R28(ca-trustpoint)# enrollment url http://10.0.0.14
R28(ca-trustpoint)# fqdn R28.otus.local
R28(ca-trustpoint)# subject-name CN=R28, OU=OTUS
R28(ca-trustpoint)# revocation-check none
R28(ca-trustpoint)# rsakeypair R28
```

В running-config URL нормализуется в `enrollment url http://10.0.0.14:80`.
Хвостовой слэш в URL ломает SCEP - кейс 7.1. FQDN вида Rxx.otus.local попадает
в SubjectAltName/Subject и потом используется в `match identity`. На R15/R18/
R28 ключи генерировались явно и в trustpoint стоит `rsakeypair Rxx`; на R27
явной генерации не было, IOS сам собрал ключ-пару
(`%CRYPTO-6-AUTOGEN: Generated new 512 bit key pair`), поэтому в его trustpoint
строки `rsakeypair` нет - IKEv2-сессии R27 это не мешает.

### 4.2 Доверие к CA со сверкой fingerprint

Fingerprint из выведенного `show crypto pki server` на R14 сверяется руками с
тем, что показывает узел при authenticate:

```
R28(config)#crypto pki authenticate OTUS-CA
Certificate has the following attributes:
       Fingerprint MD5: 8AA4E9BA 6D7ADD5C 2174B9D4 37BF8070
       Fingerprint SHA1: E77E7AFC 79861C34 089615C1 C2D55AEC 13DE8C14

% Do you accept this certificate? [yes/no]: yes
Trustpoint CA certificate accepted.
```

### 4.3 Выдача сертификата

```
R28(config)#crypto pki enroll OTUS-CA
% Create a challenge password. You will need to verbally provide this
   password to the CA Administrator in order to revoke your certificate.
Password: ******
Re-enter password: ******
% The subject name in the certificate will include: CN=R28, OU=OTUS
% The subject name in the certificate will include: R28.otus.local
Request certificate from CA? [yes/no]: yes
% Certificate request sent to Certificate Authority
*...: %PKI-6-CERTRET: Certificate received from Certificate Authority
*...: %PKI-6-CERTRET: Certificate received from Certificate Authority
```

Два CERTRET - не дублирование: образ запросил пару ключей (usage-keys), CA
выдал сертификат подписи и сертификат шифрования (кейс 7.2).

### 4.4 Что получилось (R15)

```
R15#show crypto pki certificates
Certificate
  Status: Available
  Certificate Serial Number (hex): 03
  Certificate Usage: Encryption
  Issuer: cn=OTUS-CA, ou=OTUS
  Subject:
    Name: R15.otus.local
    hostname=R15.otus.local
    cn=R15
    ou=OTUS
  Validity Date:
    start date: 07:33:45 UTC Dec 4 2026
    end   date: 07:33:45 UTC Dec 4 2027
  Associated Trustpoints: OTUS-CA

Certificate
  Status: Available
  Certificate Serial Number (hex): 02
  Certificate Usage: Signature
  ... (тот же Subject)

CA Certificate
  Status: Available
  Certificate Serial Number (hex): 01
  ...
  Validity Date:
    start date: 06:37:50 UTC Dec 4 2026
    end   date: 06:37:50 UTC Dec 3 2031
```

Итого CA выпустил сертификаты с серий 02 по 08 (последняя в
`show crypto pki server`), все четыре узла сохранили сертификаты в nvram.

## 5. Конфигурация IKEv2/IPsec

Набор идентичен на R15/R18/R27/R28, отличается только local fqdn.

### 5.1 IKEv2

```
R15#show running-config | section crypto ikev2
crypto ikev2 proposal PROP-IPSEC
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy POL-IPSEC
 proposal PROP-IPSEC
crypto ikev2 profile IKEV2-CERT
 match identity remote fqdn domain otus.local
 identity local fqdn R15.otus.local
 authentication remote rsa-sig
 authentication local rsa-sig
 pki trustpoint OTUS-CA
```

### 5.2 Transform-set и ipsec-профили

```
crypto ipsec transform-set TS-IPSEC esp-aes 256 esp-sha256-hmac
 mode transport
```

На обычных узлах один профиль; на хабе R15 - два, из-за ограничения mGRE на
одном tunnel source (кейс 7.3):

```
R15#show run | section crypto ipsec profile
crypto ipsec profile PROF-DMVPN
 set transform-set TS-IPSEC
 set ikev2-profile IKEV2-CERT
crypto ipsec profile PROF-IPSEC
 set transform-set TS-IPSEC
 set ikev2-profile IKEV2-CERT
```

Ввести профиль через `set ikev2 profile IKEV2-CERT` образ не дает - кейс 7.4,
в running-config строка нормализуется в `set ikev2-profile`.

### 5.3 Туннели

R15 Tunnel0 (к R18), финальный вид:

```
interface Tunnel0
 description GRE Moscow-SPb
 ip address 10.0.4.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel destination 10.0.0.18
 tunnel protection ipsec profile PROF-IPSEC
```

R18 Tunnel0 - зеркально (10.0.4.2, destination 10.0.0.15, тот же профиль).

R15 Tunnel1 (mGRE-хаб): вся конфигурация NHRP/EIGRP из ДЗ 35 без изменений,
добавлена одна строка с отдельным профилем:

```
R15(config)#interface Tunnel1
R15(config-if)#tunnel protection ipsec profile PROF-DMVPN
```

R27 Tunnel1 (спок Лабытнанги), финальный вид:

```
interface Tunnel1
 description DMVPN spoke LAB
 ip address 10.0.5.3 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp authentication OTUS
 ip nhrp map multicast 10.0.0.15
 ip nhrp network-id 1005
 ip nhrp nhs 10.0.5.1 nbma 10.0.0.15
 ip nhrp shortcut
 ip tcp adjust-mss 1360
 tunnel source Loopback0
 tunnel mode gre multipoint
 tunnel protection ipsec profile PROF-IPSEC
```

R28 Tunnel1 (спок Чокурдах) - тот же набор с адресом 10.0.5.2 и описанием
DMVPN spoke COK, `tunnel protection ipsec profile PROF-IPSEC`.

## 6. Проверки

### 6.1 IKEv2 SA

На хабе три активные сессии, аутентификация сертификатом (Auth RSA),
крипонаборы совпадают с политикой:

```
R15#show crypto ikev2 sa
Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         10.0.0.15/500         10.0.0.18/500         none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: RSA, Auth verify: RSA
2         10.0.0.15/500         10.0.0.28/500         none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: RSA, Auth verify: RSA
3         10.0.0.15/500         10.0.0.27/500         none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: RSA, Auth verify: RSA
```

Все SA на порту 500, ESP-in-UDP-4500 нет: NAT между узлами отсутствует, NAT-T
не понадобился (согласуется с атрибутом D в таблице DMVPN, п. 6.3).

### 6.2 IPsec SA и счетчики зашифрованного трафика

R15, transform и счетчики по пирам (include-выжимка из полного вывода):

```
R15#show crypto ipsec sa
interface: Tunnel0   remote ident ... (10.0.0.18/...)  current_peer 10.0.0.18 port 500
   #pkts encaps: 7, #pkts encrypt: 7, #pkts digest: 7
   transform: esp-256-aes esp-sha256-hmac, in use settings ={Transport, }
interface: Tunnel1   current_peer 10.0.0.27 port 500
   #pkts encaps: 51, #pkts encrypt: 51, #pkts digest: 51
   transform: esp-256-aes esp-sha256-hmac, in use settings ={Transport, }
interface: Tunnel1   current_peer 10.0.0.28 port 500
   #pkts encaps: 59, #pkts encrypt: 59, #pkts digest: 59
   transform: esp-256-aes esp-sha256-hmac, in use settings ={Transport, }
```

Зеркально на R28: пир R15 - `#pkts encaps: 54`, пир R27 - `#pkts encaps: 7`.
Ненулевые инкапсуляция/декапсуляция на всех SA - трафик туннелей идет
зашифрованным.

### 6.3 DMVPN: хаб, споки, spoke-to-spoke по shortcut

Регистрация spoke-ов на хаб после включения шифрования:

```
R15#show dmvpn | include Attrb|10.0.0.2
 # Ent  Peer NBMA Addr Peer Tunnel Add State  UpDn Tm Attrb
     1 10.0.0.28              10.0.5.2    UP 00:01:08     D
     1 10.0.0.27              10.0.5.3    UP 00:00:46     D
```

EIGRP 65005 поверх зашифрованного Tu1: соседи 10.0.5.2 и 10.0.5.3 на Tunnel1
(вывод `show ip eigrp neighbors`, uptime 00:01:20/00:01:44).

Spoke-to-spoke через NHRP shortcut работает и поверх IPsec: R27 получил
динамическую запись на R28 напрямую и поднял с ним отдельный IKEv2/IPsec SA:

```
R27#ping 10.0.5.2 repeat 5 timeout 1
Success rate is 100 percent (5/5), round-trip min/avg/max = 9/13/16 ms
R27#show ip nhrp | begin 10.0.5.2
10.0.5.2/32 via 10.0.5.2
   Tunnel1 created 00:00:04, expire 01:59:56
   Type: dynamic, Flags: router used nhop
   NBMA address: 10.0.0.28
R27#show crypto session | include Peer|status
Session status: UP-ACTIVE
Peer: 10.0.0.28 port 500
Session status: UP-ACTIVE
Peer: 10.0.0.15 port 500
```

На R28 по пиру R27 горит `#pkts encaps: 7` - трафик shortcut шел напрямую и в
шифрованном виде.

### 6.4 Проверки туннельных сегментов

```
R15#ping 10.0.4.2 repeat 5 timeout 1     Success rate is 100 percent (5/5)
R15#ping 10.0.4.2 size 1400 df-bit repeat 2   Success rate is 100 percent (2/2)
R27#ping 10.0.5.2 repeat 5 timeout 1     Success rate is 100 percent (5/5)
R28#ping 10.0.5.3 repeat 5 timeout 1     Success rate is 100 percent (5/5)
```

1400-байтовый пакет с DF через Tu0 проходит: overhead ESP (plaintext mtu 1458
в `show crypto ipsec sa`) в запас ip mtu 1400 из ДЗ 35 влезает.

### 6.5 Матрица связности офисов

| Источник | Назначение | Результат | Путь |
|---|---|---|---|
| VPC1 10.11.10.100 Москва | VPC8 10.12.10.10 СПб | 5/5 | Tu0, ESP (SA п. 6.2) |
| VPC8 10.12.10.10 СПб | 10.11.10.100 | 5/5 | Tu0, ESP |
| VPC30 Чокурдах (за R28) | 10.0.0.27 Лабытнанги | 5/5 | DMVPN, трафик через хаб |
| VPC30 Чокурдах | 10.11.10.100 Москва | 5/5 | DMVPN, ESP Tu1 R28-R15 |

У R27 нет пользовательских VLAN (loopback, Tu1 и uplink к провайдеру), поэтому
в сторону Лабытнанги проверялся loopback 10.0.0.27.

### 6.6 Регрессия

- BGP R14/R15/R18: все сессии established, Up/Down 5d02h - ни одного
  переподнятия за время настройки PKI/IPsec:

```
R14#show ip bgp summary | include Neighbor|[0-9]\.[0-9]+
10.0.0.15       4         1001   ... 5d02h           4
10.0.100.2      4          101   ... 5d02h           1
R15#show ip bgp summary | include Neighbor|[0-9]\.[0-9]+
10.0.0.14       4         1001   ... 5d02h           2
10.0.100.14     4          301   ... 5d02h           2
R18#show ip bgp summary | include Neighbor|[0-9]\.[0-9]+
10.0.100.22     4          520   ... 5d02h          17
10.0.100.26     4          520   ... 5d02h          17
```

- EIGRP 65005 в DMVPN: соседи обоих spoke-ов на Tu1 (п. 6.3);
- VPC1-VPC8 5/5 в обе стороны (п. 6.5);
- инфраструктурные правки BGP из п. 2.4 сохранены на R22/R24/R25/R26
  (полезны сами по себе, к шифрованию обратного пути CA не относятся).

## 7. Кейсы по ходу работы

### 7.1 Хвостовой слэш в enrollment url убивает SCEP

`enrollment url http://10.0.0.14:80/` (со слэшем на конце) - энроллмент
падает, CA-шная сторона отвечает пустым телом (`cert length = 0`). Без слэша,
`http://10.0.0.14`, обмен проходит целиком. Рабочий вариант зафиксирован на
всех узлах.

### 7.2 Образ просит пару ключей - CA выдает два сертификата

Ключи генерировались `crypto key generate rsa usage-keys` (отдельные пары
подписи и шифрования), и при энроллменте узел отправляет два запроса: в логе
Request Fingerprint отдельно для Signature и Encryption, затем два
`%PKI-6-CERTRET`. В `show crypto pki certificates` лежат оба сертификата
(Serial 02 Signature, 03 Encryption для R15) плюс CA-сертификат. К IKEv2 это
претензий не предъявляет - rsa-sig использует signature-сертификат, но знать
про расщепление полезно: считать "1 узел = 1 сертификат" при аудите серий
ошибочно.

### 7.3 На один tunnel source нельзя два mGRE-туннеля с одним ipsec-профилем

R15 - конец и Tu0 (point-to-point GRE к R18), и Tu1 (mGRE-хаб), tunnel source
на обоих - Loopback0. Попытка назначить на Tu1 тот же профиль, что на Tu0:

```
R15(config-if)#tunnel protection ipsec profile PROF-IPSEC
Error: mGRE Tunnels with same source must 'share' the same profile
```

Попытка перевести Tu1 в shared:

```
R15(config-if)#tunnel protection ipsec profile PROF-IPSEC shared
Error: All interfaces sharing this IPSec profile must be configured using the
'shared' keyword'.
```

Требуется `shared` на всех интерфейсах с профилем, включая рабочий Tu0, - а
это значит снять и заново навесить защиту на живой GRE Москва-СПб. Выбран
вариант без разрыва: второй идентичный по крипонаборам профиль PROF-DMVPN
только для Tu1. Криптонаборы у профилей одинаковые, различаются только имя и
отсутствие `shared`.

### 7.4 "Тихая" поломка: хаб без tunnel protection ломает DMVPN целиком

Симптом на спике R27 после навешивания защиты: `Tunnel1 is up, line protocol
is up`, NHRP-запись до хаба статическая и "валидная", но `show crypto ikev2 sa`
пустой, счетчики IPsec нулевые, spoke-to-spoke не строится. На хабе R15 при
этом в `show crypto ikev2 stats` накопилось:

```
Total incoming IKEv2 SA Count:    0        active:        0        negotiating: 0
Incoming IKEv2 Requests: 506      accepted:      506      rejected:    0
```

506 принятых запросов при нуле поднятых SA - спиок стучится IKEv2, а хаб не
отвечает: на его Tu1 строка `tunnel protection` потерялась при правках, GRE
без шифрования принимает "голый" protocol 47, line protocol остается
поднятым, и поломка маскируется. Диагноз поставлен сравнением zero-counter SA на спике с
нулевым incoming SA count на хаб при ненулевом счетчике запросов. Лечение:
PROF-DMVPN на Tu1 хаба (см. 7.3) - neighbor EIGRP поднялся в тот же момент:

```
Dec  4 10:56:00.429: %DUAL-5-NBRCHANGE: EIGRP-IPv4 65005: Neighbor 10.0.5.2 (Tunnel1) is up: new adjacency
```

Со спика R27 хаб не "отлип" сам: IKEv2 ушел в backoff перебора пиров, сессия
восстановилась только после сброса Tunnel1 на спике. Урок: после изменения tunnel
protection проверять не line protocol (он врет), а `show crypto ikev2 sa` и
`show dmvpn` на обеих сторонах.

### 7.5 Синтаксис ipsec-профиля: `set ikev2 profile` не вводится

```
R15(ipsec-profile)# set ikev2 profile IKEV2-CERT
                                      ^
% Invalid input detected at '^' marker.
```

Образ принимает `set ikev2 IKEV2-CERT`, а в running-config строка
нормализуется в `set ikev2-profile IKEV2-CERT`. При сравнении конфигов
скриптом/глазом по документации обе формы - одна и та же строка.

## 8. Порядок отката

Зеркально настройке; туннели после шага 1 возвращаются в открытое состояние из
ДЗ 35:

1. Снять tunnel protection: на R27 и R28 Tu1 - `no tunnel protection ipsec
   profile PROF-IPSEC`; на R15 Tu1 - `no tunnel protection ipsec profile
   PROF-DMVPN`; на Tu0 снимать с обеих сторон сразу (R15 и R18 -
   `no tunnel protection ipsec profile PROF-IPSEC`), иначе GRE одна сторона
   начнет требовать ESP, а вторая нет.
2. Контроль: pings п. 6.4 проходят, `show dmvpn` - оба spoke UP, матрица 6.5
   сходится, `show crypto ipsec sa` пустой.
3. `write memory` на R15/R18/R27/R28.
4. Глубокий откат PKI (не требуется для "туннели открыты"): на узлах удалить
   IKEv2/IPsec профили, `no crypto pki trustpoint OTUS-CA` и обнулить ключи;
   на R14 `no crypto pki server OTUS-CA` (с подтверждением удаления CA-сертификата,
   ключей и базы). HTTP на CA уже отключен.
5. Правки BGP из п. 2.4 (анонсы /30, next-hop-self на R22) не откатывать -
   они чинят маршрутизацию транзитных сегментов и к PKI не привязаны.

## 9. Соответствие критериям ДЗ

1. GRE поверх IPsec Москва-СПб: Tu0 R15-R18 под `tunnel protection`, IKEv2 SA
   READY с rsa-sig (6.1), ESP-счетчики nonzero (6.2), связность VPC1-VPC8 5/5
   в обе стороны (6.5), 1400 DF через туннель 2/2 (6.4).
2. DMVPN поверх IPsec Москва-Чокурдах-Лабытнанги: хаб и оба spoke с tunnel
   protection (5.3), регистрация spoke-ов (6.3), spoke-spoke shortcut
   зашифрован (6.3), сегменты Tu1 5/5 (6.4), EIGRP 65005 жив (6.3).
3. IP-связность всех узлов офисов: матрица 6.5, межфилиальные VPC проходят
   через шифрованные туннели; лабытнангский сегмент представлен loopback R27.
4. CA и сертификаты: собственный OTUS-CA на R14 (раздел 3), SCEP-энроллмент
   четырех узлов с fingerprint-проверкой (раздел 4), IKEv2 rsa-sig без PSK.
5. Документация: этот README - план, конфиги, проверки, кейсы, откат.
