# Указатель проверок

Каждая строка - один снимок терминала. Искать его в тематическом файле по имени
в первой колонке: этим именем раздел начинается. Команды приведены так, как они
набраны на узле, первые три из снимка.

| Файл | Снимков | О чём файл |
|---|---:|---|
| [`S01-S07_early-failures.log`](<S01-S07_early-failures.log>) | 21 | S1-S7: базовые отказы стадии 9 - коммутация, HSRP, первый DMVPN. Серия по 5 пакетов |
| [`S08_edge-dc1-down.log`](<S08_edge-dc1-down.log>) | 18 | S8: полностью выключен EDGE-HQ1 (граничный маршрутизатор серверной 1) - публикации, VPN, интернет |
| [`S09_edge-dc2-down.log`](<S09_edge-dc2-down.log>) | 9 | S9 и S9b: выключен EDGE-HQ2 (граничный маршрутизатор серверной 2) - магистраль, оверлей, публикация |
| [`S10_core-dc1-down.log`](<S10_core-dc1-down.log>) | 18 | S10: выключено ядро CORE-HQ1 - VIP из ЦО, доступ к серверной 2 и почте из филиалов |
| [`S11_core-dc2-down.log`](<S11_core-dc2-down.log>) | 9 | S11 и S11b: выключено ядро CORE-HQ2 - VIP 230/240/250 переходят на живое ядро |
| [`S12_north-no-orion.log`](<S12_north-no-orion.log>) | 10 | S12: у «Севера» отключён основной провайдер «Орион» - интернет, оверлей, обе серверные |
| [`S13_north-nightly-pbr.log`](<S13_north-nightly-pbr.log>) | 5 | S13 и S13e: ночной бекап «Севера» идёт по неактивному каналу (PBR по списку BACKUP-NIGHT) |
| [`S14_ntp-no-master.log`](<S14_ntp-no-master.log>) | 11 | S14: снят ntp master 3 на CORE-HQ1 - филиалы переходят на второй источник и возвращаются |
| [`S15_dark-fiber-cut.log`](<S15_dark-fiber-cut.log>) | 23 | S15: обрыв тёмного волокна между серверными - пять станций, две серверные, FIB до и в окне |
| [`S16_south-no-vector.log`](<S16_south-no-vector.log>) | 10 | S16: у «Юга» отключён провайдер «Вектор» - интернет, оверлей, обе серверные |
| [`S17_edge-dc2-down-external.log`](<S17_edge-dc2-down-external.log>) | 16 | S17: выключен EDGE-HQ2 со стороны внешней маршрутизации - публикации ЦО и выход наружу |
| [`bgp-ingress-hygiene.log`](<bgp-ingress-hygiene.log>) | 26 | BGP: ingress-фильтрация от провайдеров, лишние префиксы в экспорте, свой адресный план |
| [`dhcp-and-dns.log`](<dhcp-and-dns.log>) | 10 | DHCP и DNS: пулы на ядрах и филиальных граничных маршрутизаторах, живой лизинг станции, разрешение имени |
| [`dmvpn-nhrp-ipsec.log`](<dmvpn-nhrp-ipsec.log>) | 6 | DMVPN: условный анонс центрального узла через track, фаза 2 и NHRP shortcut между филиалами |
| [`nat-published-services.log`](<nat-published-services.log>) | 35 | NAT: публикация сайта и почты, PAT-пулы, пути провайдеров к нашему /28, счётчики ACL |
| [`ospf-ipv6-aggregates.log`](<ospf-ipv6-aggregates.log>) | 15 | OSPF: два процесса, агрегаты с метриками, таймеры и BFD-тест на туннеле, проверка IPv6/ULA |
| [`server-emulation-null0.log`](<server-emulation-null0.log>) | 11 | Граница эмуляции серверов: как рождалась плавающая статика с Null0 и «чёрная дыра» |
| [`zbf-firewall-dmz.log`](<zbf-firewall-dmz.log>) | 21 | FW ZBF и DMZ: зоны, zone-pair, счётчики Drop и сессий, проверка что сайт реально в DMZ |

## S01-S07_early-failures.log

S1-S7: базовые отказы стадии 9 - коммутация, HSRP, первый DMVPN. Серия по 5 пакетов

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t100_base_CORE-HQ1` | CORE-HQ1 | S1-S7 | до отказа | show standby brief; show ip bgp summary |
| `t100_base_EDGE-N1` | EDGE-N1 | S1-S7 | до отказа | show ip bgp summary; show dmvpn | begin Registered |
| `t105_s1_hq1_shut` | EDGE-HQ1 | S1 | в момент отказа | interface Ethernet0/1; shutdown |
| `t105_s1_pcHQ1_during` | VPCS | S1 | в момент отказа | === 2026-12-07 02:48:11 S1 during-fault PC-HQ1: GN-2 transit via VT + inter-site N1 ===; ping 198.51.100.54; ping 10.2.10.11  +1 |
| `t110_s2_hq1_shut` | EDGE-HQ1 | S2 | в момент отказа | interface Loopback0; shutdown |
| `t110_s2_pcN1_during` | VPCS | S2 | в момент отказа | ping 10.1.10.11 30; pipe2 failed; ping 10.1.10.11 |
| `t115_s3_core1_shut` | CORE-HQ1 | S3 | в момент отказа | interface Ethernet0/2.10; shutdown |
| `t115_s3_standby_during` | CORE-HQ2 | S3 | в момент отказа | show standby brief |
| `t115_s3b_core2_during` | CORE-HQ2 | S3b | в момент отказа | enable; show standby brief |
| `t115_s3b_pcHQ1_during` | VPCS | S3b | в момент отказа | pipe2 failed; ping 10.2.10.11 |
| `t120_s4_hq1_shut` | EDGE-HQ1 | S4 | в момент отказа | disable; enable; interface Tunnel0  +3 |
| `t120_s4_pcN1_during` | VPCS | S4 | в момент отказа | ping 10.1.10.11 |
| `t125_s5_n1_shut` | EDGE-N1 | S5 | в момент отказа | disable; enable; interface Ethernet0/0  +4 |
| `t125_s5_pcN1_during` | VPCS | S5 | в момент отказа | ping 10.1.10.11 |
| `t130_s6_pcHQ1_during` | VPCS | S6 | в момент отказа | ping 10.2.10.11 |
| `t130_s6_sw1_shut` | SW-HQ1 | S6 | в момент отказа | interface Ethernet0/0; shutdown; show spanning-tree vlan 10  +1 |
| `t130_s6b_core1_during` | CORE-HQ1 | S6b | в момент отказа | disable; enable; show standby brief  +1 |
| `t135_s7_during_core1` | CORE-HQ1 | S7 | в момент отказа | disable; enable; ping FD00:2:10::1 source FD00:1:10::1  +3 |
| `t135_s7_hq2_shut` | EDGE-HQ2 | S7 | в момент отказа | disable; enable; show bgp ipv6 unicast summary  +3 |
| `t135_s7b_during_core1` | CORE-HQ1 | S7b | в момент отказа | disable; enable; ping FD00:2:10::1 source FD00:1:10::1  +3 |
| `t135_s7b_after_core1` | CORE-HQ1 | S7b | после возврата | disable; enable; show bgp ipv6 unicast FD00:2::/32  +1 |

## S08_edge-dc1-down.log

S8: полностью выключен EDGE-HQ1 (граничный маршрутизатор серверной 1) - публикации, VPN, интернет

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t491_s8_win_PC-E1` | PC-E1 | S8 | окно отказа | ping 10.3.10.1; ping 10.1.140.10 -c 15 -w 1000; ping 10.5.230.10 -c 15 -w 1000  +1 |
| `t491_s8_win_PC-HQ1` | PC-HQ1 | S8 | окно отказа | ping 10.1.10.1; ping 10.1.140.10 -c 15 -w 1000; ping 10.5.230.10 -c 15 -w 1000  +1 |
| `t491_s8_win_PC-N1` | PC-N1 | S8 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 15 -w 1000; ping 10.5.230.10 -c 15 -w 1000  +1 |
| `t491_s8_win_PC-S1` | PC-S1 | S8 | окно отказа | ping 10.4.10.1; ping 10.1.140.10 -c 15 -w 1000; ping 10.5.230.10 -c 15 -w 1000  +1 |
| `t620_s8_EDGE-HQ1` | EDGE-HQ1 | S8 | замер | снимок без эха команд |
| `t620_s8_EDGE-HQ2` | EDGE-HQ2 | S8 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +1 |
| `t621_s8_win_EDGE-HQ1` | EDGE-HQ1 | S8 | окно отказа | show ip interface brief | include Ethernet0|Loopback0 |
| `t621_s8_win_EDGE-HQ2` | EDGE-HQ2 | S8 | окно отказа | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +1 |
| `t621_s8_win_PC-E1` | PC-E1 | S8 | окно отказа | ping 10.3.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t621_s8_win_PC-HQ1` | PC-HQ1 | S8 | окно отказа | ping 10.1.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t621_s8_win_PC-N1` | PC-N1 | S8 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t621_s8_win_PC-S1` | PC-S1 | S8 | окно отказа | ping 10.4.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t622_s8_after_EDGE-HQ2` | EDGE-HQ2 | S8 | после возврата | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +1 |
| `t622_s8_after_PC-E1` | PC-E1 | S8 | после возврата | ping 10.3.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |
| `t622_s8_after_PC-HQ1` | PC-HQ1 | S8 | после возврата | ping 10.1.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |
| `t622_s8_after_PC-HQ2` | PC-HQ2 | S8 | после возврата | ping 10.1.20.1; ping 10.5.250.10 -c 6 -w 1000; ping 10.1.130.10 -c 6 -w 1000  +2 |
| `t622_s8_after_PC-N1` | PC-N1 | S8 | после возврата | ping 10.2.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |
| `t622_s8_after_PC-S1` | PC-S1 | S8 | после возврата | ping 10.4.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |

## S09_edge-dc2-down.log

S9 и S9b: выключен EDGE-HQ2 (граничный маршрутизатор серверной 2) - магистраль, оверлей, публикация

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t275_s9_CORE-HQ2` | CORE-HQ2 | S9 | замер | show ip route 0.0.0.0; show standby brief | include 230|240|250 |
| `t275_s9_EDGE-S1` | EDGE-S1 | S9 | замер | show dmvpn | begin Interface:; show ip route 0.0.0.0 |
| `t275_s9_OR-2` | OR-2 | S9 | замер | ping 198.51.100.129 repeat 5 timeout 1; ping 198.51.100.145 repeat 5 timeout 1 |
| `t275_s9_PC-HQ1` | PC-HQ1 | S9 | замер | ping 10.1.10.1; ping 198.51.100.65; ping 10.1.140.10  +2 |
| `t275_s9_PC-N1` | PC-N1 | S9 | замер | ping 10.2.10.1; ping 198.51.100.65; ping 10.1.140.10  +1 |
| `t321_s9b_EDGE-HQ1` | EDGE-HQ1 | S9b | замер | show ip route 198.51.100.144; show ip bgp 198.51.100.144; show ip nat translations | include 198.51.100.1 |
| `t321_s9b_EDGE-HQ2` | EDGE-HQ2 | S9b | замер | interface Loopback0; shutdown; interface Ethernet0/0  +4 |
| `t321_s9b_PC-HQ1` | PC-HQ1 | S9b | замер | ping 10.1.10.1; ping 198.51.100.65; ping 198.51.100.145 |
| `t321_s9b_VT-2` | VT-2 | S9b | замер | show ip route 0.0.0.0; show ip route 198.51.100.129; show ip bgp 198.51.100.129  +6 |

## S10_core-dc1-down.log

S10: выключено ядро CORE-HQ1 - VIP из ЦО, доступ к серверной 2 и почте из филиалов

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t511_s10_win_PC-E1` | PC-E1 | S10 | окно отказа | ping 10.3.10.1; ping 10.5.230.10 -c 30 -w 1000; ping 10.1.10.1 -c 30 -w 1000  +1 |
| `t511_s10_win_PC-N1` | PC-N1 | S10 | окно отказа | ping 10.2.10.1; ping 10.5.230.10 -c 30 -w 1000; ping 10.1.10.1 -c 30 -w 1000  +1 |
| `t511_s10_win_PC-S1` | PC-S1 | S10 | окно отказа | ping 10.4.10.1; ping 10.5.230.10 -c 30 -w 1000; ping 10.1.10.1 -c 30 -w 1000  +1 |
| `t620_s10_CORE-HQ1` | CORE-HQ1 | S10 | замер | снимок без эха команд |
| `t620_s10_CORE-HQ2` | CORE-HQ2 | S10 | замер | show standby brief; show ip ospf neighbor | include FULL|DOWN; show ip route 10.5.230.10  +1 |
| `t621_s10_win_CORE-HQ1` | CORE-HQ1 | S10 | окно отказа | show ip interface brief | include Ethernet0|Loopback0 |
| `t621_s10_win_CORE-HQ2` | CORE-HQ2 | S10 | окно отказа | show standby brief; show ip ospf neighbor | include FULL|DOWN; show ip route 10.5.230.10  +1 |
| `t621_s10_win_PC-E1` | PC-E1 | S10 | окно отказа | ping 10.3.10.1; ping 10.1.10.1 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +1 |
| `t621_s10_win_PC-HQ1` | PC-HQ1 | S10 | окно отказа | ping 10.1.10.1; ping 10.1.10.1 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t621_s10_win_PC-HQ2` | PC-HQ2 | S10 | окно отказа | ping 10.1.20.1; ping 10.1.10.1 -c 30 -w 1000; ping 10.5.250.10 -c 30 -w 1000  +2 |
| `t621_s10_win_PC-N1` | PC-N1 | S10 | окно отказа | ping 10.2.10.1; ping 10.1.10.1 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +1 |
| `t621_s10_win_PC-S1` | PC-S1 | S10 | окно отказа | ping 10.4.10.1; ping 10.1.10.1 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +1 |
| `t622_s10_after_CORE-HQ2` | CORE-HQ2 | S10 | после возврата | show standby brief; show ip ospf neighbor | include FULL|DOWN; show ip route 10.5.230.10  +1 |
| `t622_s10_after_PC-E1` | PC-E1 | S10 | после возврата | ping 10.3.10.1; ping 10.1.10.1 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +1 |
| `t622_s10_after_PC-HQ1` | PC-HQ1 | S10 | после возврата | ping 10.1.10.1; ping 10.1.10.1 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |
| `t622_s10_after_PC-HQ2` | PC-HQ2 | S10 | после возврата | ping 10.1.20.1; ping 10.1.10.1 -c 6 -w 1000; ping 10.5.250.10 -c 6 -w 1000  +2 |
| `t622_s10_after_PC-N1` | PC-N1 | S10 | после возврата | ping 10.2.10.1; ping 10.1.10.1 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +1 |
| `t622_s10_after_PC-S1` | PC-S1 | S10 | после возврата | ping 10.4.10.1; ping 10.1.10.1 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +1 |

## S11_core-dc2-down.log

S11 и S11b: выключено ядро CORE-HQ2 - VIP 230/240/250 переходят на живое ядро

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t277_s11_CORE-HQ1` | CORE-HQ1 | S11 | замер | show standby brief | include 230|240|250; show ntp status; show ntp associations |
| `t277_s11_EDGE-HQ2` | EDGE-HQ2 | S11 | замер | show ntp status; show ntp associations |
| `t277_s11_OR-2` | OR-2 | S11 | замер | ping 198.51.100.145 repeat 5 timeout 1 |
| `t277_s11_PC-E1` | PC-E1 | S11 | замер | ping 10.3.10.1; ping 10.5.230.10; ping 10.1.140.10 |
| `t345_s11b_pre_PC-N1` | PC-N1 | S11b | до отказа | ping 10.1.130.10; ping 10.1.140.10; ping 10.2.10.1 |
| `t345_s11b_on_CORE-HQ2` | CORE-HQ2 | S11b | в момент отказа | interface Loopback0; no shutdown; interface Ethernet0/0  +2 |
| `t345_s11b_w1_EDGE-HQ1` | EDGE-HQ1 | S11b | серия в окне | show ip route 10.1.140.10; show ip route 10.1.0.0; show ip cef 10.1.140.10  +1 |
| `t345_s11b_w1_PC-N1` | PC-N1 | S11b | серия в окне | ping 10.1.130.10; ping 10.1.140.10; ping 10.2.10.1 |
| `t345_s11b_rev_PC-N1` | PC-N1 | S11b | проверка возврата | ping 10.1.130.10; ping 10.1.140.10; ping 10.2.10.1 |

## S12_north-no-orion.log

S12: у «Севера» отключён основной провайдер «Орион» - интернет, оверлей, обе серверные

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t620_s12_EDGE-HQ1` | EDGE-HQ1 | S12 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t620_s12_EDGE-N1` | EDGE-N1 | S12 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t621_s12_win_EDGE-N1` | EDGE-N1 | S12 | окно отказа | show ip interface brief | include Ethernet0|Loopback0; show ip route 0.0.0.0; show ip bgp summary | begin Neighbor  +4 |
| `t621_s12_win_PC-E1` | PC-E1 | S12 | окно отказа | ping 10.3.10.1; ping 10.5.230.10 -c 30 -w 1000; ping 198.51.100.129 -c 30 -w 1000  +1 |
| `t621_s12_win_PC-N1` | PC-N1 | S12 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t621_s12_win_PC-S1` | PC-S1 | S12 | окно отказа | ping 10.4.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 198.51.100.129 -c 30 -w 1000  +1 |
| `t622_s12_after_EDGE-N1` | EDGE-N1 | S12 | после возврата | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t622_s12_after_PC-E1` | PC-E1 | S12 | после возврата | ping 10.3.10.1; ping 10.5.230.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |
| `t622_s12_after_PC-N1` | PC-N1 | S12 | после возврата | ping 10.2.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |
| `t622_s12_after_PC-S1` | PC-S1 | S12 | после возврата | ping 10.4.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |

## S13_north-nightly-pbr.log

S13 и S13e: ночной бекап «Севера» идёт по неактивному каналу (PBR по списку BACKUP-NIGHT)

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t279_s13_EDGE-N1` | EDGE-N1 | S13 | замер | show ip policy; show route-map PBR-BACKUP; show access-lists BACKUP-NIGHT  +2 |
| `t333_s13e_mid_EDGE-N1` | EDGE-N1 | S13e | в момент отказа | show ip route 198.51.100.28; show access-lists MCET00; show access-lists MCET02  +2 |
| `t333_s13e_post_EDGE-N1` | EDGE-N1 | S13e | после возврата | show ip route 198.51.100.28; show access-lists MCET00; show access-lists MCET02  +2 |
| `t333_s13e_rev_PC-N1` | PC-N1 | S13e | проверка возврата | unassign; ip 10.2.10.11/24 10.2.10.1; ping 10.1.140.10 |
| `t333_s13e_acl_PC-N1` | PC-N1 | S13e | замер | unassign; ip 10.2.20.141/25 10.2.20.129; ping 10.5.240.10 -c 12 |

## S14_ntp-no-master.log

S14: снят ntp master 3 на CORE-HQ1 - филиалы переходят на второй источник и возвращаются

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t335_ntpfail_pre_EDGE-E1` | EDGE-E1 | S14 | до отказа | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_pre_EDGE-HQ1` | EDGE-HQ1 | S14 | до отказа | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_pre_EDGE-N1` | EDGE-N1 | S14 | до отказа | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_off_CORE-HQ1` | CORE-HQ1 | S14 | в момент отказа | no ntp master 3; show running-config | include ntp master |
| `t335_ntpfail_on_CORE-HQ1` | CORE-HQ1 | S14 | в момент отказа | ntp master 3 |
| `t335_ntpfail_w1_EDGE-E1` | EDGE-E1 | S14 | серия в окне | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_w1_EDGE-HQ1` | EDGE-HQ1 | S14 | серия в окне | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_w1_EDGE-N1` | EDGE-N1 | S14 | серия в окне | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_w2_EDGE-E1` | EDGE-E1 | S14 | серия в окне | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_w2_EDGE-N1` | EDGE-N1 | S14 | серия в окне | show ntp status | include Clock|reference; show ntp associations |
| `t335_ntpfail_rev_EDGE-N1` | EDGE-N1 | S14 | проверка возврата | show ntp status | include Clock|reference; show ntp associations |

## S15_dark-fiber-cut.log

S15: обрыв тёмного волокна между серверными - пять станций, две серверные, FIB до и в окне

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t670_s15_CORE-HQ1` | CORE-HQ1 | S15 | замер | show ip interface brief | include Ethernet0/1|Ethernet0/2; show ip ospf neighbor | include FULL|DOWN; show standby brief  +2 |
| `t670_s15_PC-E1` | PC-E1 | S15 | замер | ping 10.3.10.1; ping 10.5.230.10 -c 5 -w 1000; ping 10.1.140.10 -c 5 -w 1000 |
| `t670_s15_PC-HQ1` | PC-HQ1 | S15 | замер | ping 10.1.10.1; ping 10.5.230.10 -c 5 -w 1000; ping 10.5.250.10 -c 5 -w 1000 |
| `t670_s15_PC-HQ2` | PC-HQ2 | S15 | замер | ping 10.1.20.1; ping 10.1.140.10 -c 5 -w 1000; ping 10.1.150.10 -c 5 -w 1000 |
| `t670_s15_PC-N1` | PC-N1 | S15 | замер | ping 10.2.10.1; ping 10.1.140.10 -c 5 -w 1000; ping 10.5.230.10 -c 5 -w 1000 |
| `t670_s15_PC-S1` | PC-S1 | S15 | замер | ping 10.4.10.1; ping 10.5.240.10 -c 5 -w 1000; ping 10.1.140.10 -c 5 -w 1000 |
| `t670_s15_SW-HQ1` | SW-HQ1 | S15 | замер | show etherchannel summary; show interfaces trunk; show spanning-tree vlan 10  +2 |
| `t671_s15_win_CORE-HQ1` | CORE-HQ1 | S15 | окно отказа | show ip interface brief | include Ethernet0/1|Ethernet0/2; show ip ospf neighbor | include FULL|DOWN; show standby brief  +2 |
| `t671_s15_win_PC-E1` | PC-E1 | S15 | окно отказа | ping 10.3.10.1; ping 10.5.230.10 -c 60 -w 1000; ping 10.1.140.10 -c 60 -w 1000 |
| `t671_s15_win_PC-HQ1` | PC-HQ1 | S15 | окно отказа | ping 10.1.10.1; ping 10.5.230.10 -c 60 -w 1000; ping 10.5.250.10 -c 60 -w 1000 |
| `t671_s15_win_PC-HQ2` | PC-HQ2 | S15 | окно отказа | ping 10.1.20.1; ping 10.1.140.10 -c 60 -w 1000; ping 10.1.150.10 -c 60 -w 1000 |
| `t671_s15_win_PC-N1` | PC-N1 | S15 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 60 -w 1000; ping 10.5.230.10 -c 60 -w 1000 |
| `t671_s15_win_PC-S1` | PC-S1 | S15 | окно отказа | ping 10.4.10.1; ping 10.5.240.10 -c 60 -w 1000; ping 10.1.140.10 -c 60 -w 1000 |
| `t671_s15_win_SW-HQ1` | SW-HQ1 | S15 | окно отказа | show etherchannel summary; show interfaces trunk; show spanning-tree vlan 10  +2 |
| `t672_s15_after_CORE-HQ1` | CORE-HQ1 | S15 | после возврата | show ip interface brief | include Ethernet0/1|Ethernet0/2; show ip ospf neighbor | include FULL|DOWN; show standby brief  +2 |
| `t672_s15_after_PC-E1` | PC-E1 | S15 | после возврата | ping 10.3.10.1; ping 10.5.230.10 -c 5 -w 1000; ping 10.1.140.10 -c 5 -w 1000 |
| `t672_s15_after_PC-HQ1` | PC-HQ1 | S15 | после возврата | ping 10.1.10.1; ping 10.5.230.10 -c 5 -w 1000; ping 10.5.250.10 -c 5 -w 1000 |
| `t672_s15_after_PC-HQ2` | PC-HQ2 | S15 | после возврата | ping 10.1.20.1; ping 10.1.140.10 -c 5 -w 1000; ping 10.1.150.10 -c 5 -w 1000 |
| `t672_s15_after_PC-N1` | PC-N1 | S15 | после возврата | ping 10.2.10.1; ping 10.1.140.10 -c 5 -w 1000; ping 10.5.230.10 -c 5 -w 1000 |
| `t672_s15_after_PC-S1` | PC-S1 | S15 | после возврата | ping 10.4.10.1; ping 10.5.240.10 -c 5 -w 1000; ping 10.1.140.10 -c 5 -w 1000 |
| `t678_fiberback_CORE-HQ1` | CORE-HQ1 | S15 | замер | show ip interface brief | include Ethernet0/1; show ip route | include Ethernet0/1; show ip cef 10.5.230.10  +2 |
| `t678_fiberbase_CORE-HQ1` | CORE-HQ1 | S15 | замер | show ip interface brief | include Ethernet0/1; show ip route | include Ethernet0/1; show ip cef 10.5.230.10  +2 |
| `t678_fiberwin_CORE-HQ1` | CORE-HQ1 | S15 | замер | show ip interface brief | include Ethernet0/1; show ip route | include Ethernet0/1; show ip cef 10.5.230.10  +2 |

## S16_south-no-vector.log

S16: у «Юга» отключён провайдер «Вектор» - интернет, оверлей, обе серверные

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t650_s16_EDGE-HQ2` | EDGE-HQ2 | S16 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t650_s16_EDGE-S1` | EDGE-S1 | S16 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t651_s16_win_EDGE-S1` | EDGE-S1 | S16 | окно отказа | show ip interface brief | include Ethernet0|Loopback0; show ip route 0.0.0.0; show ip bgp summary | begin Neighbor  +4 |
| `t651_s16_win_PC-E1` | PC-E1 | S16 | окно отказа | ping 10.3.10.1; ping 10.5.230.10 -c 30 -w 1000; ping 198.51.100.129 -c 30 -w 1000  +1 |
| `t651_s16_win_PC-N1` | PC-N1 | S16 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 198.51.100.129 -c 30 -w 1000  +1 |
| `t651_s16_win_PC-S1` | PC-S1 | S16 | окно отказа | ping 10.4.10.1; ping 10.1.140.10 -c 30 -w 1000; ping 10.5.230.10 -c 30 -w 1000  +2 |
| `t652_s16_after_EDGE-S1` | EDGE-S1 | S16 | после возврата | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show dmvpn | include Legend:|UP|DOWN|NHRP  +3 |
| `t652_s16_after_PC-E1` | PC-E1 | S16 | после возврата | ping 10.3.10.1; ping 10.5.230.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |
| `t652_s16_after_PC-N1` | PC-N1 | S16 | после возврата | ping 10.2.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |
| `t652_s16_after_PC-S1` | PC-S1 | S16 | после возврата | ping 10.4.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |

## S17_edge-dc2-down-external.log

S17: выключен EDGE-HQ2 со стороны внешней маршрутизации - публикации ЦО и выход наружу

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t650_s17_CORE-HQ1` | CORE-HQ1 | S17 | замер | show ip route 0.0.0.0; show ip bgp summary | begin Neighbor; show ip bgp 198.51.100.128  +5 |
| `t650_s17_OR-1` | OR-1 | S17 | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip route 198.51.100.128  +1 |
| `t650_s17_VT-1` | VT-1 | S17 | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip route 198.51.100.128  +1 |
| `t651_s17_win_OR-1` | OR-1 | S17 | окно отказа | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip route 198.51.100.128  +1 |
| `t651_s17_win_PC-E1` | PC-E1 | S17 | окно отказа | ping 10.3.10.1; ping 10.5.230.10 -c 20 -w 1000; ping 198.51.100.129 -c 20 -w 1000  +1 |
| `t651_s17_win_PC-HQ1` | PC-HQ1 | S17 | окно отказа | ping 10.1.10.1; ping 198.51.100.6 -c 20 -w 1000; ping 198.51.100.65 -c 20 -w 1000  +1 |
| `t651_s17_win_PC-HQ2` | PC-HQ2 | S17 | окно отказа | ping 10.1.20.1; ping 198.51.100.6 -c 20 -w 1000; ping 198.51.100.65 -c 20 -w 1000  +1 |
| `t651_s17_win_PC-N1` | PC-N1 | S17 | окно отказа | ping 10.2.10.1; ping 10.1.140.10 -c 20 -w 1000; ping 198.51.100.129 -c 20 -w 1000  +1 |
| `t651_s17_win_PC-S1` | PC-S1 | S17 | окно отказа | ping 10.4.10.1; ping 10.1.140.10 -c 20 -w 1000; ping 10.5.230.10 -c 20 -w 1000  +2 |
| `t651_s17_win_VT-1` | VT-1 | S17 | окно отказа | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip route 198.51.100.128  +1 |
| `t652_s17_after_OR-1` | OR-1 | S17 | после возврата | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip route 198.51.100.128  +1 |
| `t652_s17_after_PC-E1` | PC-E1 | S17 | после возврата | ping 10.3.10.1; ping 10.5.230.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |
| `t652_s17_after_PC-HQ1` | PC-HQ1 | S17 | после возврата | ping 10.1.10.1; ping 198.51.100.6 -c 6 -w 1000; ping 198.51.100.65 -c 6 -w 1000  +1 |
| `t652_s17_after_PC-HQ2` | PC-HQ2 | S17 | после возврата | ping 10.1.20.1; ping 198.51.100.6 -c 6 -w 1000; ping 198.51.100.65 -c 6 -w 1000  +1 |
| `t652_s17_after_PC-N1` | PC-N1 | S17 | после возврата | ping 10.2.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 198.51.100.129 -c 6 -w 1000  +1 |
| `t652_s17_after_PC-S1` | PC-S1 | S17 | после возврата | ping 10.4.10.1; ping 10.1.140.10 -c 6 -w 1000; ping 10.5.230.10 -c 6 -w 1000  +2 |

## bgp-ingress-hygiene.log

BGP: ingress-фильтрация от провайдеров, лишние префиксы в экспорте, свой адресный план

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t481_ingress_CORE-HQ1` | CORE-HQ1 | BGP | замер | show ip bgp 198.51.100.160 | include BGP routing|Paths|localpref|no entry; show ip bgp 198.51.100.176 | include BGP routing|Paths|localpref|no entry |
| `t481_ingress_EDGE-HQ1` | EDGE-HQ1 | BGP | замер | show ip prefix-list OR-IN; clear ip bgp 198.51.100.2 in; do show ip bgp 198.51.100.160  +3 |
| `t481_ingress_EDGE-HQ2` | EDGE-HQ2 | BGP | замер | show ip prefix-list VT-IN; clear ip bgp 198.51.100.6 in; do show ip bgp 198.51.100.160  +3 |
| `t517_e1bgp_EDGE-E1` | EDGE-E1 | BGP | замер | ping 198.51.100.34 source 198.51.100.33 repeat 2; show ip bgp neighbors 198.51.100.34 | include Neighbor is|state|Connect|Last|Error|remote; show run | section router bgp 65000 |
| `t517_e1bgp_GN-1` | GN-1 | BGP | замер | show run | section router bgp 64603; show ip bgp summary | begin Neighbor |
| `t531_deadjunk_after_EDGE-HQ1` | EDGE-HQ1 | BGP | после возврата | show ip bgp neighbors 198.51.100.2 advertised-routes; show route-map TO-OR; show running-config | section route-map TO-OR |
| `t531_deadjunk_after_EDGE-HQ2` | EDGE-HQ2 | BGP | после возврата | show ip bgp neighbors 198.51.100.6 advertised-routes; show route-map TO-VT; show running-config | section route-map TO-VT |
| `t531_deadjunk_fix_EDGE-HQ1` | EDGE-HQ1 | BGP | правка конфигурации | снимок без эха команд |
| `t531_deadjunk_fix_EDGE-HQ2` | EDGE-HQ2 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_fix2_EDGE-E1` | EDGE-E1 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_fix2_EDGE-HQ1` | EDGE-HQ1 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_fix2_EDGE-HQ2` | EDGE-HQ2 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_fix2_EDGE-N1` | EDGE-N1 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_fix2_EDGE-S1` | EDGE-S1 | BGP | правка конфигурации | снимок без эха команд |
| `t542_inbound_verify_EDGE-E1` | EDGE-E1 | BGP | контрольный замер | show running-config | section ^ipv6 prefix-list OR-IN6 |
| `t542_inbound_verify_EDGE-HQ1` | EDGE-HQ1 | BGP | контрольный замер | show running-config | section ^ip prefix-list OR-IN; show running-config | section ^ipv6 prefix-list OR-IN6 |
| `t542_inbound_verify_EDGE-HQ2` | EDGE-HQ2 | BGP | контрольный замер | show running-config | section ^ip prefix-list VT-IN; show running-config | section ^ipv6 prefix-list VT-IN6 |
| `t542_inbound_verify_EDGE-N1` | EDGE-N1 | BGP | контрольный замер | show running-config | section ^ipv6 prefix-list OR-IN6 |
| `t542_inbound_verify_EDGE-S1` | EDGE-S1 | BGP | контрольный замер | show running-config | section ^ipv6 prefix-list VT-IN6 |
| `t543_inbound_after_EDGE-E1` | EDGE-E1 | BGP | после возврата | show ip route 10.4.0.0 | include Known via|Last update from; show ipv6 route FD00:1::/32 | include Known via; show ip route 10.1.0.0 | include Known via|Last update from |
| `t543_inbound_after_EDGE-HQ1` | EDGE-HQ1 | BGP | после возврата | show ip route 10.4.0.0 | include Known via|Last update from; show ipv6 route FD00:1::/32 | include Known via; show ip route 10.1.0.0 | include Known via|Last update from |
| `t543_inbound_after_EDGE-HQ2` | EDGE-HQ2 | BGP | после возврата | show ip route 10.4.0.0 | include Known via|Last update from; show ipv6 route FD00:1::/32 | include Known via; show ip route 10.1.0.0 | include Known via|Last update from |
| `t543_inbound_after_EDGE-N1` | EDGE-N1 | BGP | после возврата | show ip route 10.4.0.0 | include Known via|Last update from; show ipv6 route FD00:1::/32 | include Known via; show ip route 10.1.0.0 | include Known via|Last update from |
| `t543_inbound_after_EDGE-S1` | EDGE-S1 | BGP | после возврата | show ip route 10.4.0.0 | include Known via|Last update from; show ipv6 route FD00:1::/32 | include Known via; show ip route 10.1.0.0 | include Known via|Last update from |
| `t566_ownspace_EDGE-HQ1` | EDGE-HQ1 | BGP | замер | show access-lists TRANSIT-OWN |
| `t566_ownspace_EDGE-HQ2` | EDGE-HQ2 | BGP | замер | show access-lists TRANSIT-OWN |

## dhcp-and-dns.log

DHCP и DNS: пулы на ядрах и филиальных граничных маршрутизаторах, живой лизинг станции, разрешение имени

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t424_dns_CORE-HQ1` | CORE-HQ1 | DHCP и DNS | замер | ping core-hq1.meridian.local repeat 1 timeout 1 |
| `t424_dns_EDGE-E1` | EDGE-E1 | DHCP и DNS | замер | ping core-hq1.meridian.local repeat 1 timeout 1 |
| `t424_dns_EDGE-N1` | EDGE-N1 | DHCP и DNS | замер | ping core-hq1.meridian.local repeat 1 timeout 1 |
| `t660_dhcpfix_pre_CORE-HQ1` | CORE-HQ1 | DHCP и DNS | до отказа | show ip dhcp pool |
| `t660_dhcpfix_pre_EDGE-N1` | EDGE-N1 | DHCP и DNS | до отказа | show ip dhcp pool |
| `t660_dhcpfix_post_CORE-HQ1` | CORE-HQ1 | DHCP и DNS | после возврата | show ip dhcp pool; show run | section ip dhcp |
| `t660_dhcpfix_post_EDGE-N1` | EDGE-N1 | DHCP и DNS | после возврата | show ip dhcp pool; show run | section ip dhcp |
| `t664_dhcplease2_after_PC-N1` | PC-N1 | DHCP и DNS | после возврата | ip 10.2.10.12 255.255.255.0 10.2.10.1; show ip; ping 10.2.10.1  +1 |
| `t664_dhcplease2_lease_EDGE-N1` | EDGE-N1 | DHCP и DNS | замер | show ip dhcp binding; show run | section ip dhcp excluded |
| `t664_dhcplease2_lease_PC-N1` | PC-N1 | DHCP и DNS | замер | show ip |

## dmvpn-nhrp-ipsec.log

DMVPN: условный анонс центрального узла через track, фаза 2 и NHRP shortcut между филиалами

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t508_hubcond2_EDGE-HQ1` | EDGE-HQ1 | DMVPN | замер | show track brief; show run | inc track|ip route 10\.|ipv6 route |
| `t508_hubcond2_EDGE-HQ2` | EDGE-HQ2 | DMVPN | замер | show track brief; show run | inc track|ip route 10\.|ipv6 route |
| `t663_nhrp2_ctrl_PC-N1` | PC-N1 | DMVPN | контрольная точка | снимок без эха команд |
| `t663_nhrp2_pre_EDGE-N1` | EDGE-N1 | DMVPN | до отказа | show ip nhrp shortcut; show ip route 10.4.10.11 |
| `t663_nhrp2_after2_EDGE-N1` | EDGE-N1 | DMVPN | после возврата | show ip nhrp shortcut; show ip nhrp dynamic; show ip route 10.4.10.11  +1 |
| `t663_nhrp2_spoke2spoke_PC-N1` | PC-N1 | DMVPN | замер | снимок без эха команд |

## nat-published-services.log

NAT: публикация сайта и почты, PAT-пулы, пути провайдеров к нашему /28, счётчики ACL

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t480_southweb_EDGE-HQ1` | EDGE-HQ1 | NAT | замер | show ip route 198.51.100.178; show ip nat translations | include 198.51.100.129; show policy-map type inspect zone-pair | include Zone-pair|Drop |
| `t480_southweb_EDGE-HQ2` | EDGE-HQ2 | NAT | замер | show ip route 198.51.100.178; show ip nat translations | include 198.51.100.129; show policy-map type inspect zone-pair | include Zone-pair|Drop |
| `t480_southweb_PC-S1` | PC-S1 | NAT | замер | ping 198.51.100.129 -c 5 -w 1000 |
| `t496_e1pub_EDGE-E1` | EDGE-E1 | NAT | замер | show running-config | include ip nat|ip route 198|prefix-list MY-AGG|prefix-list GN-IN; show ip bgp summary | begin Neighbor; show ip bgp neighbors 198.51.100.34 advertised-routes |
| `t496_e1pub_GN-1` | GN-1 | NAT | замер | снимок без эха команд |
| `t518_e1adv_EDGE-E1` | EDGE-E1 | NAT | замер | show ip bgp neighbors 198.51.100.34 advertised-routes; 10.3.0.0/16      0.0.0.0                       100  32768 i; show ip bgp neighbors 198.51.100.22 advertised-routes |
| `t518_e1pat_EDGE-E1` | EDGE-E1 | NAT | замер | show ip nat translations | include 198.51.100.19|Total |
| `t518_e1pat_PC-E1` | PC-E1 | NAT | замер | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000; ping 198.51.100.69 -c 5 -w 1000 |
| `t524_or1pub_OR-1` | OR-1 | NAT | замер | show ip bgp | include 198.51.100.144|198.51.100.128|Network; show ip bgp 198.51.100.144/28 |
| `t534_asym_PC-E1` | PC-E1 | NAT | замер | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t534_asym_PC-N1` | PC-N1 | NAT | замер | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t534_asym_PC-S1` | PC-S1 | NAT | замер | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t535_where_EDGE-HQ1` | EDGE-HQ1 | NAT | замер | show ip nat translations | include 198.51.100.12; show ip nat translations | include 198.51.100.14; show ip nat translations total  +2 |
| `t535_where_EDGE-HQ2` | EDGE-HQ2 | NAT | замер | show ip nat translations | include 198.51.100.12; show ip nat translations | include 198.51.100.14; show ip nat translations total  +2 |
| `t535_where_PC-S1` | PC-S1 | NAT | замер | ping 198.51.100.145 -c 25 -w 1000 |
| `t553_win_EDGE-S1` | EDGE-S1 | NAT | окно отказа | show ip nat translations | include 198.51.100 |
| `t553_win_PC-S1` | PC-S1 | NAT | окно отказа | ping 198.51.100.145 -c 25 -i 1000 -w 1000 |
| `t562_cnt_EDGE-N1` | EDGE-N1 | NAT | счётчики в окне | show access-lists | include extended|icmp any any |
| `t562_cnt_EDGE-S1` | EDGE-S1 | NAT | счётчики в окне | show access-lists | include extended|icmp any any |
| `t562_cnt_PC-N1` | PC-N1 | NAT | счётчики в окне | ping 198.51.100.145 -c 6 -w 1000 |
| `t562_cnt_PC-S1` | PC-S1 | NAT | счётчики в окне | ping 198.51.100.145 -c 6 -w 1000 |
| `t567_after_OR-1` | OR-1 | NAT | после возврата | ping 198.51.100.129 repeat 3; ping 198.51.100.145 repeat 3 |
| `t567_after_PC-HQ1` | PC-HQ1 | NAT | после возврата | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t567_after_PC-N1` | PC-N1 | NAT | после возврата | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t567_after_PC-S1` | PC-S1 | NAT | после возврата | ping 198.51.100.129 -c 5 -w 1000; ping 198.51.100.145 -c 5 -w 1000 |
| `t600_pubdiag_EDGE-HQ1` | EDGE-HQ1 | NAT | замер | снимок без эха команд |
| `t600_pubdiag_EDGE-HQ2` | EDGE-HQ2 | NAT | замер | show ip bgp summary | begin Neighbor; show ip bgp 198.51.100.128; show ip route 198.51.100.129  +4 |
| `t603_pubfix_EDGE-HQ2` | EDGE-HQ2 | NAT | замер | show run | section route-map TO-VT; clear ip bgp 198.51.100.6 out |
| `t603_pubfix_VT-1` | VT-1 | NAT | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144 |
| `t633_pubpath_EDGE-S1` | EDGE-S1 | NAT | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip bgp summary | include Neighbor|198.51.100 |
| `t633_pubpath_GN-1` | GN-1 | NAT | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip bgp summary | include Neighbor|AS  +1 |
| `t633_pubpath_OR-1` | OR-1 | NAT | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip bgp summary | include Neighbor|AS  +1 |
| `t633_pubpath_VT-1` | VT-1 | NAT | замер | show ip bgp 198.51.100.128; show ip bgp 198.51.100.144; show ip bgp summary | include Neighbor|AS  +1 |
| `t661_natfix_pre_EDGE-HQ2` | EDGE-HQ2 | NAT | до отказа | show ip nat pool; show ip bgp | include 198.51.100.96|198.51.100.110|198.51.100.112 |
| `t661_natfix_post_EDGE-HQ2` | EDGE-HQ2 | NAT | после возврата | show ip nat pool; show ip route 198.51.100.112; show ip bgp | include 198.51.100.96|198.51.100.110|198.51.100.112  +2 |

## ospf-ipv6-aggregates.log

OSPF: два процесса, агрегаты с метриками, таймеры и BFD-тест на туннеле, проверка IPv6/ULA

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t435_ospf_EDGE-N1` | EDGE-N1 | OSPF | замер | show ip route 10.1.140.10; show ip ospf 2 neighbor |
| `t436_ospf_CORE-HQ1` | CORE-HQ1 | OSPF | замер | show ip route 10.3.0.0; show ip bgp summary | begin Neighbor |
| `t513_aggrpl_EDGE-HQ1` | EDGE-HQ1 | OSPF | замер | show ip prefix-list AGG-OWN; show ip prefix-list AGG-OTHER; show ipv6 prefix-list AGG-OWN6  +2 |
| `t513_aggrpl_EDGE-HQ2` | EDGE-HQ2 | OSPF | замер | show ip prefix-list AGG-OWN; show ip prefix-list AGG-OTHER; show ipv6 prefix-list AGG-OWN6  +2 |
| `t514_aggrcheck_EDGE-E1` | EDGE-E1 | OSPF | замер | show ip route 10.1.0.0; show ip route 10.5.0.0 |
| `t514_aggrcheck_EDGE-HQ1` | EDGE-HQ1 | OSPF | замер | show ip prefix-list AGG-OWN; show ip prefix-list AGG-OTHER |
| `t514_aggrcheck_EDGE-N1` | EDGE-N1 | OSPF | замер | show ip route 10.1.0.0; show ip route 10.5.0.0; show ip ospf 2 database external | include Link ID|Adv|Metric |
| `t515_bfdtest_EDGE-HQ1` | EDGE-HQ1 | OSPF | замер | show ip ospf 2 interface Tunnel0 | include BFD|Timer |
| `t572_v6p2mp_EDGE-HQ1` | EDGE-HQ1 | OSPF | замер | снимок без эха команд |
| `t572_v6p2mp_EDGE-N1` | EDGE-N1 | OSPF | замер | снимок без эха команд |
| `t573_v6chk_EDGE-E1` | EDGE-E1 | OSPF | замер | show ipv6 ospf 2 neighbor; show ipv6 route | include FD00:1::|FD00:5::; ping FD00:1:130::1 repeat 3 |
| `t573_v6chk_EDGE-HQ1` | EDGE-HQ1 | OSPF | замер | show ipv6 ospf 2 neighbor |
| `t573_v6chk_EDGE-HQ2` | EDGE-HQ2 | OSPF | замер | show ipv6 ospf 2 neighbor |
| `t573_v6chk_EDGE-N1` | EDGE-N1 | OSPF | замер | show ipv6 ospf 2 neighbor; show ipv6 route | include FD00:1::|FD00:5::; ping FD00:1:130::1 repeat 3 |
| `t573_v6chk_EDGE-S1` | EDGE-S1 | OSPF | замер | show ipv6 ospf 2 neighbor; show ipv6 route | include FD00:1::|FD00:5::; ping FD00:1:130::1 repeat 3 |

## server-emulation-null0.log

Граница эмуляции серверов: как рождалась плавающая статика с Null0 и «чёрная дыра»

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t342_overlay_pre_EDGE-N1` | EDGE-N1 | Граница эмуляции серверов | до отказа | show ip route 10.5.0.0; show ip route 10.5.230.10; show ipv6 route FD00:5::/32  +1 |
| `t342_overlay_fail_EDGE-N1` | EDGE-N1 | Граница эмуляции серверов | в момент отказа | show ip route 10.5.0.0; show ip route 10.5.230.10; show ipv6 route FD00:5::/32  +2 |
| `t342_overlay_fail_PC-N1` | PC-N1 | Граница эмуляции серверов | в момент отказа | ping 10.5.230.10; ping 10.5.240.10; ping 10.2.10.1 |
| `t342_overlay_on_CORE-HQ1` | CORE-HQ1 | Граница эмуляции серверов | в момент отказа | interface Loopback0; no shutdown; interface Ethernet0/0  +2 |
| `t342_overlay_after_EDGE-N1` | EDGE-N1 | Граница эмуляции серверов | после возврата | show ip route 10.5.0.0; show ip route 10.5.230.10; show ipv6 route FD00:5::/32  +1 |
| `t342_overlay_rev_PC-N1` | PC-N1 | Граница эмуляции серверов | проверка возврата | ping 10.5.230.10; ping 10.5.240.10; ping 10.2.10.1 |
| `t343_blackhole_pre_EDGE-N1` | EDGE-N1 | Граница эмуляции серверов | до отказа | show ip cef 10.5.230.10 detail; show ip cef 10.5.240.10 detail; show ip route 10.5.0.0 |
| `t343_blackhole_w1_PC-N1` | PC-N1 | Граница эмуляции серверов | серия в окне | ping 10.5.230.10; ping 10.5.240.10; ping 10.2.10.1 |
| `t343_blackhole_fix_EDGE-HQ1` | EDGE-HQ1 | Граница эмуляции серверов | правка конфигурации | ip route 10.5.0.0 255.255.0.0 Null0 254; ipv6 route FD00:5::/32 Null0 254; show ip route 10.5.0.0  +1 |
| `t343_blackhole_fixed_PC-N1` | PC-N1 | Граница эмуляции серверов | после правки | ping 10.5.230.10; ping 10.5.240.10; ping 10.2.10.1 |
| `t343_blackhole_rev_EDGE-N1` | EDGE-N1 | Граница эмуляции серверов | проверка возврата | show ip cef 10.5.230.10 detail; show ip cef 10.5.240.10 detail; show ip route 10.5.0.0 |

## zbf-firewall-dmz.log

FW ZBF и DMZ: зоны, zone-pair, счётчики Drop и сессий, проверка что сайт реально в DMZ

| Снимок | Узел | Сценарий | Фаза | Команды |
|---|---|---|---|---|
| `t401_dmz_CORE-HQ1` | CORE-HQ1 | FW ZBF и DMZ | замер | show policy-map type inspect zone-pair; show zone security |
| `t401_dmz_CORE-HQ2` | CORE-HQ2 | FW ZBF и DMZ | замер | show policy-map type inspect zone-pair; show zone security |
| `t401_dmz_SW-HQ2` | SW-HQ2 | FW ZBF и DMZ | замер | снимок без эха команд |
| `t403_dmzfix_CORE-HQ1` | CORE-HQ1 | FW ZBF и DMZ | замер | show run | section policy-map type inspect; show policy-map type inspect zone-pair; show zone-pair security |
| `t403_dmzfix_CORE-HQ2` | CORE-HQ2 | FW ZBF и DMZ | замер | show run | section policy-map type inspect; show policy-map type inspect zone-pair; show zone-pair security |
| `t405_verify_CORE-HQ1` | CORE-HQ1 | FW ZBF и DMZ | контрольный замер | show policy-map type inspect zone-pair |
| `t405_verify_OR-2` | OR-2 | FW ZBF и DMZ | контрольный замер | ping 198.51.100.129 repeat 5 timeout 1; ping 198.51.100.145 repeat 5 timeout 1; telnet 198.51.100.129 80  +1 |
| `t405_verify_PC-N1` | PC-N1 | FW ZBF и DMZ | контрольный замер | ping 10.2.10.1; ping 10.2.20.10; ping 10.1.140.10  +3 |
| `t405_verify_PC-S1` | PC-S1 | FW ZBF и DMZ | контрольный замер | ping 10.4.10.1; ping 10.4.20.10; ping 10.1.140.10  +2 |
| `t415_dmzpassive_CORE-HQ1` | CORE-HQ1 | FW ZBF и DMZ | замер | снимок без эха команд |
| `t415_dmzpassive_CORE-HQ2` | CORE-HQ2 | FW ZBF и DMZ | замер | снимок без эха команд |
| `t425_dmztest_PC-HQ1` | PC-HQ1 | FW ZBF и DMZ | замер | ping 10.1.150.140 |
| `t425_dmztest_PC-HQ2` | PC-HQ2 | FW ZBF и DMZ | замер | ip 10.1.150.140 255.255.255.128 10.1.150.129; show ip; ping 10.1.10.11  +1 |
| `t564_zbf_EDGE-HQ2` | EDGE-HQ2 | FW ZBF и DMZ | замер | show policy-map type inspect zone-pair | include Zone-pair|class|dropped|inspected |
| `t564_zbf_PC-S1` | PC-S1 | FW ZBF и DMZ | замер | ping 198.51.100.145 -c 6 -w 1000 |
| `t565_zbf_EDGE-HQ2` | EDGE-HQ2 | FW ZBF и DMZ | замер | show policy-map type inspect zone-pair in-out |
| `t565_zbf_PC-S1` | PC-S1 | FW ZBF и DMZ | замер | ping 198.51.100.145 -c 6 -w 1000 |
| `t632_dmzproof_CORE-HQ1` | CORE-HQ1 | FW ZBF и DMZ | замер | show ip bgp summary | include Neighbor|10.255.255; show policy-map type inspect zone-pair |
| `t632_dmzproof_EDGE-HQ1` | EDGE-HQ1 | FW ZBF и DMZ | замер | show ip bgp summary | include Neighbor|10.255.255; show policy-map type inspect zone-pair |
| `t632_dmzproof_PC-HQ1` | PC-HQ1 | FW ZBF и DMZ | замер | ping 10.1.150.140 -c 5 -w 1000 |
| `t632_dmzproof_SW-HQ2` | SW-HQ2 | FW ZBF и DMZ | замер | снимок без эха команд |

Всего снимков: 274 в 18 файлах.
