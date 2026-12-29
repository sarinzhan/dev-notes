---
title: Практическое руководство по сети в Linux: интерфейсы, маршруты и namespaces
tags: [linux, networking, iproute2, namespaces, troubleshooting]
learned: 2026-12-28
---
## Кратко
Большинство сетевых проблем в Linux сводится к пяти вопросам: поднят ли интерфейс, есть ли у него IP, есть ли маршрут, отвечает ли сосед и работает ли DNS. Руководство разбирает их в этом порядке и даёт команду для каждого шага. Затем сетевые пространства имён (network namespaces) и кабели `veth` позволяют собрать небольшие сети на одной машине и увидеть те же шаги вживую. О стороне ядра и протоколах — в [[linux-networking]].

## Основное
### Путь пакета
Когда ты запускаешь `curl https://example.com`, Linux проходит эти шаги. Если один не удался, следующие не выполняются.
1. **DNS:** превратить `example.com` в IP-адрес.
2. **Маршрут:** найти маршрут для этого IP; он даёт исходящий интерфейс, IP источника и следующий хоп.
3. **Сосед:** найти MAC-адрес следующего хопа, обычно шлюза.
4. **Отправка:** провести пакет через файрвол и выпустить из интерфейса.
5. **Ответ:** у другой стороны должен быть рабочий маршрут обратно.

| Вопрос | Команда |
|---|---|
| Поднят ли интерфейс? | `ip -br link` |
| Какой у меня IP? | `ip -br a` |
| Куда идут пакеты? | `ip r` |
| Кто есть в моей LAN? | `ip neigh` |
| Разрешается ли имя? | `getent hosts example.com` |
| Что слушает порты? | `ss -tulpn` |
| Что идёт по проводу? | `tcpdump -ni eth0` |

Командам, которые меняют настройки, и `tcpdump` нужен root.

### Уровни TCP/IP
В TCP/IP четыре уровня; номера L пришли из более старой семиуровневой модели OSI ([[osi-and-tcp-ip-models]]).

| Уровень TCP/IP | Номер в OSI | Что делает | Чем оперирует | Протоколы | Чем посмотреть |
|---|---|---|---|---|---|
| Прикладной (Application) | L5–L7 | Придаёт данным смысл | Имена, URL | HTTP, DNS, SSH | `curl`, `dig` |
| Транспортный (Transport) | L4 | Находит нужную программу | Порты | TCP, UDP | `ss` |
| Межсетевой (Internet) | L3 | Находит нужную машину в разных сетях | IP-адреса | IP, ICMP | `ip a`, `ip r`, `ping` |
| Канальный (Link) | L1–L2 | Доставляет следующему устройству в той же сети | MAC-адреса | Ethernet, Wi-Fi, ARP | `ip link`, `ip neigh` |

Каждый уровень добавляет свой заголовок перед данными; получатель снимает их в обратном порядке:

```text
Application                                                   [ HTTP data ]
Transport (L4)                                   [ TCP: ports | HTTP data ]
Internet (L3)                    [ IP: addresses | TCP: ports | HTTP data ]
Link (L2)       [ Ethernet: MACs | IP: addresses | TCP: ports | HTTP data ]
```

- `ping` использует ICMP, в котором нет портов. Успешный ping доказывает, что канальный и межсетевой уровни работают, но ничего не говорит о том, слушает ли порт какая-то программа.

### Интерфейсы и адреса
Интерфейс — это сетевая карта, настоящая или виртуальная. Адрес — это назначенный ей IP, и у одного интерфейса их может быть несколько.

```bash
ip -br link                               # интерфейсы и их состояние
ip -br a                                  # интерфейсы с IP
ip link set eth0 up                       # включить
ip addr add 192.168.1.10/24 dev eth0      # добавить IP
ip addr del 192.168.1.10/24 dev eth0      # удалить его
```

Число после косой черты говорит, сколько бит определяют сеть; остальные определяют хосты.

| CIDR | Маска | Доступно хостов | Типичное применение |
|---|---|---|---|
| `/32` | 255.255.255.255 | 1 | Один адрес |
| `/30` | 255.255.255.252 | 2 | Связь между двумя маршрутизаторами |
| `/24` | 255.255.255.0 | 254 | Домашняя или офисная LAN |
| `/16` | 255.255.0.0 | 65 534 | Большая частная сеть, по умолчанию в Docker |

- Частные диапазоны, которые не маршрутизируются в интернете: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` ([[ip-addressing-and-nat]]).
- Имя вида `eth0@if12` означает, что интерфейс — один конец виртуального кабеля, а другой конец — интерфейс 12 в другом namespace. Так обычно бывает внутри контейнера.

### Типы интерфейсов и уровни
Интерфейсы Linux работают на L2 (Ethernet-кадры, MAC-адреса) или на L3 (только IP-пакеты). Физические карты охватывают ещё и L1. Ни один тип интерфейса не работает на L4, где живут порты TCP и UDP.

| Тип | Уровень | Что делает | Пример применения |
|---|---|---|---|
| Ethernet (`eth0`, `enp3s0`) | L1 + L2 | Физическая сетевая карта | Подключить сервер к коммутатору |
| Wi-Fi (`wlan0`) | L1 + L2 | Физическая радиокарта | Подключить ноутбук к точке доступа |
| `bridge` | L2 | Виртуальный коммутатор, пересылает по MAC | `docker0` соединяет контейнеры |
| `veth` | L2 | Виртуальный кабель с двумя концами | Подключить контейнер к bridge |
| `vlan` | L2 | Делит один канал с помощью тегов | Разделить офисную и гостевую сети |
| `bond` | L2 | Объединяет несколько карт | Сервер остаётся в сети при обрыве одного кабеля |
| `macvlan` | L2 | Дополнительные виртуальные карты, у каждой свой MAC | Дать контейнеру собственный адрес в LAN |
| `ipvlan` | L2 или L3 | Дополнительные виртуальные карты с общим MAC | То же, если коммутатор допускает один MAC на порт |
| `tap` | L2 | Передаёт кадры программе | Сетевая карта виртуальной машины |
| `tun` | L3 | Передаёт IP-пакеты программе | OpenVPN |
| `vxlan` | L2 поверх UDP | Растягивает LAN поверх IP-сети | Поды Kubernetes на разных узлах |
| `wireguard` | L3 поверх UDP | Шифрованный туннель | VPN между домом и офисом |
| `ipip`, `gre`, `sit` | L3 | Переносят пакеты внутри IP | Связать две площадки без шифрования |
| `dummy` | на практике L3 | Интерфейс, который всегда поднят | Держать сервисный IP |
| `lo` | на практике L3 | Машина общается сама с собой | Локальная база на `127.0.0.1` |

- IP не делает интерфейс устройством L3. IP принадлежит сетевому стеку ядра, поэтому bridge коммутирует кадры и без него. IP нужен bridge, только когда сам хост пользуется этой сетью, например как шлюз.

Создание распространённых типов (удалить любой можно командой `ip link del <name>`):

```bash
ip -d link show eth0                      # подробности, включая тип
ip -br link show type veth                # показать только один тип

# bridge и veth: воткнуть один конец кабеля в коммутатор
ip link add br0 type bridge
ip link add veth-a type veth peer name veth-b
ip link set veth-a master br0

# VLAN 10 на eth0 (порт коммутатора должен передавать его с тегом)
ip link add link eth0 name eth0.10 type vlan id 10
ip addr add 192.168.10.5/24 dev eth0.10
ip link set eth0.10 up

# bond: работает eth1, при сбое — eth2 (не бери карту, через которую идёт SSH)
ip link add bond0 type bond mode active-backup miimon 100
ip link set eth1 down
ip link set eth2 down
ip link set eth1 master bond0
ip link set eth2 master bond0
ip link set bond0 up

# macvlan: вторая виртуальная карта на eth0
ip link add link eth0 name macvlan0 type macvlan mode bridge
ip link set macvlan0 up

# TUN и TAP: линка нет, пока их не откроет программа
ip tuntap add dev tun0 mode tun
ip tuntap add dev tap0 mode tap

# VXLAN между двумя хостами (на втором поменяй местами local и remote и возьми 10.100.0.2/24)
ip link add vxlan100 type vxlan id 100 local 192.168.1.10 remote 192.168.1.20 dstport 4789 dev eth0
ip addr add 10.100.0.1/24 dev vxlan100
ip link set vxlan100 up

# dummy: IP, который не зависит от кабеля
ip link add dummy0 type dummy
ip addr add 10.255.0.1/32 dev dummy0
ip link set dummy0 up
```

### Маршрутизация
Ядро выбирает самый специфичный совпавший маршрут (с самым длинным префиксом). Если префиксы одинаковы, побеждает меньшая `metric`. Подробности: [[network-routing]].

```bash
$ ip r
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10

ip route get 8.8.8.8                      # какой маршрут будет выбран
ip route add 10.0.0.0/8 via 192.168.1.254 # добавить статический маршрут
ip route add default via 192.168.1.1      # задать шлюз
ip route del 10.0.0.0/8                   # удалить маршрут

sysctl net.ipv4.ip_forward                # 0 = выкл., 1 = вкл.
sysctl -w net.ipv4.ip_forward=1           # работать маршрутизатором до перезагрузки
```

- С такой таблицей до `192.168.1.20` пакет идёт напрямую, а до `8.8.8.8` — через шлюз `192.168.1.1`.
- Шлюз должен быть доступен по уже существующему маршруту, поэтому маршрут LAN добавляется раньше маршрута по умолчанию.
- По умолчанию Linux отбрасывает пакеты, адресованные не ему; `ip_forward=1` превращает его в маршрутизатор.
- При пустом `ip r` работают только собственные адреса машины. Всё остальное, даже та же LAN, завершается ошибкой `Network is unreachable`.

### Соседи (ARP)
В LAN пакеты доставляются по MAC-адресу. ARP спрашивает сеть «у кого 192.168.1.1?», а Linux сохраняет ответ в таблице соседей ([[arp]]).

```bash
ip neigh                                  # показать таблицу
ip neigh flush dev eth0                   # очистить её
tcpdump -ni eth0 arp                      # смотреть запросы и ответы
```

| Состояние | Значение |
|---|---|
| `REACHABLE` | Недавно подтверждён |
| `STALE` | Известен, но будет перепроверен при использовании; это нормально |
| `INCOMPLETE` | Запрос отправлен, ответа ещё нет |
| `FAILED` | Ответа нет: хост выключен, находится в другой сети или IP неверный |

- Для удалённого IP, например `8.8.8.8`, Linux ищет MAC шлюза, а не удалённого хоста.

### DNS
Если `ping 8.8.8.8` работает, а `ping google.com` — нет, проблема в DNS. Большинство программ сначала смотрят в `/etc/hosts`, затем обращаются к серверам из `/etc/resolv.conf`; порядок задан в `/etc/nsswitch.conf` ([[dns-resolution]]).

```bash
getent hosts example.com                  # разрешить имя так, как это делают программы
dig +short example.com                    # спросить только DNS, без /etc/hosts
dig @1.1.1.1 example.com                  # спросить конкретный сервер
cat /etc/resolv.conf                      # настроенные серверы
resolvectl status                         # реальные серверы при systemd-resolved
```

- `127.0.0.53` в `resolv.conf` означает, что локально работает systemd-resolved; `resolvectl` показывает, какие серверы он использует.
- Если `dig @1.1.1.1` работает, а обычный `dig` — нет, проблема в настроенном DNS-сервере.

### Порты и сокеты
IP находит машину, а порт — программу. Сервис принимает соединения только на том адресе, который слушает.

```bash
ss -tulpn                                 # слушающие порты TCP и UDP с программами
ss -tn state established                  # открытые TCP-соединения
nc -vz 192.168.1.20 22                    # проверить TCP-порт
curl -v http://192.168.1.20:8080          # проверить HTTP-сервис
```

| Адрес прослушивания | Кто может подключиться |
|---|---|
| `127.0.0.1:8080` | Только эта машина |
| `192.168.1.10:8080` | Любой, кому доступен этот IP |
| `0.0.0.0:8080` | Любой, кому доступен хотя бы один IPv4-адрес машины |
| `[::]:8080` | То же для IPv6, а обычно и для IPv4 |

### Файрвол и NAT
Файрвол ядра — это netfilter. Текущий инструмент — `nft`; `iptables` старше, но всё ещё встречается в Docker и Kubernetes.

| Хук | Какие пакеты видит |
|---|---|
| `prerouting` | Всё входящее, до решения о маршруте; здесь происходит проброс портов |
| `input` | Пакеты для этой машины |
| `forward` | Пакеты, проходящие через эту машину |
| `output` | Пакеты, созданные этой машиной |
| `postrouting` | Всё исходящее; здесь происходит source NAT |

```bash
nft list ruleset                          # все правила
iptables -L -n -v                         # правила фильтрации со счётчиками пакетов
iptables -t nat -L -n -v                  # правила NAT

# маскарадинг: много частных хостов делят IP маршрутизатора
iptables -t nat -A POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
```

Набор правил nftables, который разрешает SSH, ping и ответы на собственные соединения и отбрасывает все остальные входящие пакеты:

```text
table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    tcp dport 22 accept
  }
}
```

### Как сделать изменения постоянными
Всё, что задано через `ip`, `sysctl -w`, `nft` или `iptables`, теряется при перезагрузке. Используй одну систему настройки — ту, которая уже работает в дистрибутиве.

| Система | Где встречается | Где хранятся настройки |
|---|---|---|
| Netplan | Ubuntu | `/etc/netplan/*.yaml` |
| NetworkManager | Fedora, RHEL, большинство десктопов | `nmcli` или `/etc/NetworkManager/system-connections/` |
| systemd-networkd | Минимальные серверы | `/etc/systemd/network/*.network` |
| ifupdown | Серверы Debian | `/etc/network/interfaces` |

Статический адрес в Netplan; `netplan try` сам откатывает изменения без подтверждения, и это защищает при работе по SSH:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

То же в NetworkManager, где `"eth0"` — имя подключения из `nmcli con show`:

```bash
nmcli con mod "eth0" ipv4.method manual ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
nmcli con up "eth0"
```

- Пересылка: добавь `net.ipv4.ip_forward = 1` в `/etc/sysctl.d/99-forward.conf` и выполни `sysctl --system`.
- nftables: сохрани правила в `/etc/nftables.conf` и включи сервис `nftables`.

### Поиск неисправностей
Иди снизу вверх и остановись на первой неудачной проверке ([[network-debugging-toolkit]]).
1. `ip -br link`: интерфейс в состоянии UP?
2. `ip -br a`: правильный ли у него IP?
3. `ip r`: есть ли маршрут LAN и маршрут по умолчанию?
4. `ping 192.168.1.1`: отвечает ли шлюз?
5. `ping 8.8.8.8`: отвечает ли интернет?
6. `getent hosts example.com`: работает ли DNS?
7. `nc -vz example.com 443`: открыт ли порт?
8. `tcpdump -ni eth0 host 8.8.8.8`: уходят ли пакеты и возвращаются ли ответы?

| Ошибка | Вероятная причина |
|---|---|
| `Network is unreachable` | Нет подходящего маршрута |
| `Destination Host Unreachable` | Маршрут есть, но следующий хоп не отвечает на ARP |
| `No route to host` | То же самое, или пакет отклонил файрвол |
| `Connection refused` | Хост доступен, но порт никто не слушает, или отклоняет файрвол |
| `Connection timed out` | Пакеты отбрасывает файрвол, или ответы не могут вернуться |
| `Temporary failure in name resolution` | DNS-сервер недоступен или не настроен |
| `Name or service not known` | DNS работает, но такого имени нет |

- Чтобы увидеть, где путь обрывается, используй `tracepath 8.8.8.8` или `mtr 8.8.8.8`.

## Пример
Сетевое пространство имён (network namespace) — это отдельная копия сети со своими интерфейсами, IP и маршрутами, поэтому одна машина может изображать несколько компьютеров ([[virtualization-and-containers]]). `ip -n pc1 ...` выполняет команду `ip` внутри `pc1`; `ip netns exec pc1 ...` запускает там любую программу. Одноразовая песочница для лабораторных:

```bash
docker run -it --rm --privileged --name netlab ubuntu:24.04 bash
apt update && apt install -y iproute2 iputils-ping tcpdump iptables
```

### Лабораторная 1: два компьютера, соединённые кабелем

```text
pc1                         pc2
10.0.0.1/24                 10.0.0.2/24
    |                           |
   eth0                        eth0
    |                           |
    +-------- veth pair --------+
```

```bash
# два компьютера
ip netns add pc1
ip netns add pc2

# один кабель, по концу в каждом
ip link add eth0 netns pc1 type veth peer name eth0 netns pc2

# IP на каждом конце
ip -n pc1 addr add 10.0.0.1/24 dev eth0
ip -n pc2 addr add 10.0.0.2/24 dev eth0

# включить оба конца
ip -n pc1 link set eth0 up
ip -n pc2 link set eth0 up

# проверить, затем посмотреть маршрут и узнанный MAC
ip netns exec pc1 ping -c1 10.0.0.2
ip -n pc1 r
ip -n pc1 neigh

# удалить всё
ip netns del pc1
ip netns del pc2
```

1. **L3:** `pc1` видит, что `10.0.0.2` в его собственной сети `10.0.0.0/24`, поэтому маршрутизатор не нужен.
2. **L2:** `pc1` спрашивает по ARP, у кого `10.0.0.2`, и `pc2` отвечает своим MAC-адресом.
3. **L2:** пакет проходит через пару veth в кадре, адресованном на этот MAC.
4. **L3:** `pc2` видит свой IP и отвечает тем же путём.

### Лабораторная 2: две сети, соединённые маршрутизатором

```text
    pc1                       router                       pc2
10.0.1.10/24        10.0.1.1/24   10.0.2.1/24        10.0.2.10/24
gw 10.0.1.1              |             |              gw 10.0.2.1
     |                   |             |                   |
    eth0 ---- veth ---- eth1          eth2 ---- veth ---- eth0
```

```bash
# три машины
ip netns add pc1
ip netns add router
ip netns add pc2

# два кабеля, оба приходят в маршрутизатор
ip link add eth0 netns pc1 type veth peer name eth1 netns router
ip link add eth0 netns pc2 type veth peer name eth2 netns router

# адреса
ip -n pc1 addr add 10.0.1.10/24 dev eth0
ip -n router addr add 10.0.1.1/24 dev eth1
ip -n router addr add 10.0.2.1/24 dev eth2
ip -n pc2 addr add 10.0.2.10/24 dev eth0

# включить всё
ip -n pc1 link set eth0 up
ip -n router link set eth1 up
ip -n router link set eth2 up
ip -n pc2 link set eth0 up

# каждый компьютер отправляет остальной трафик маршрутизатору
ip -n pc1 route add default via 10.0.1.1
ip -n pc2 route add default via 10.0.2.1

# разрешить маршрутизатору пересылать пакеты
ip netns exec router sysctl -w net.ipv4.ip_forward=1

# проверить: в ответе ttl=63, потому что маршрутизатор уменьшает TTL на единицу
ip netns exec pc1 ping -c1 10.0.2.10

# второй терминал: смотреть MAC-адреса, затем повторить с eth2
ip netns exec router tcpdump -eni eth1 "arp or icmp"

# удалить всё
ip netns del pc1
ip netns del router
ip netns del pc2
```

Маршрутизатор заменяет заголовок канального уровня, но сохраняет IP-адреса:

| Кабель | MAC источника | MAC назначения | IP источника | IP назначения |
|---|---|---|---|---|
| от `pc1` к `router` | `pc1` eth0 | `router` eth1 | 10.0.1.10 | 10.0.2.10 |
| от `router` к `pc2` | `router` eth2 | `pc2` eth0 | 10.0.1.10 | 10.0.2.10 |

Тот же путь по шагам, где хост A — это `pc1`, а хост B — `pc2` (адрес B и имена интерфейсов маршрутизатора немного отличаются):

```anim
router-header-rewrite
```

### Лабораторная 3: сеть контейнеров через bridge
Сеть контейнера собрана из трёх возможностей ядра: namespace, пара veth и bridge, который соединяет несколько кабелей ([[docker-networking]]).

```text
+------------------------ Linux host ------------------------+
|  namespace red                      namespace blue         |
|  eth0 10.200.0.2/24                 eth0 10.200.0.3/24     |
|       |                                  |                 |
|    veth-red                          veth-blue             |
|       |                                  |                 |
|  +----+------ bridge br0 10.200.0.1/24 --+----+            |
|                       |                                    |
|               forwarding and NAT                           |
|                       |                                    |
|             host eth0 192.168.1.10/24                      |
+-----------------------|------------------------------------+
              router 192.168.1.1, internet
```

```bash
# коммутатор
ip link add br0 type bridge
ip addr add 10.200.0.1/24 dev br0
ip link set br0 up

# первый «контейнер»
ip netns add red
ip link add veth-red type veth peer name eth0 netns red
ip link set veth-red master br0 up
ip -n red link set lo up
ip -n red addr add 10.200.0.2/24 dev eth0
ip -n red link set eth0 up
ip -n red route add default via 10.200.0.1

# второй «контейнер»
ip netns add blue
ip link add veth-blue type veth peer name eth0 netns blue
ip link set veth-blue master br0 up
ip -n blue link set lo up
ip -n blue addr add 10.200.0.3/24 dev eth0
ip -n blue link set eth0 up
ip -n blue route add default via 10.200.0.1

# проверить
ip netns exec red ping -c1 10.200.0.3
ip netns exec red ip -br a                # eth0@if..., как внутри настоящего контейнера

# доступ в интернет из red: хост пересылает и маскирует
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
ip netns exec red ping -c1 8.8.8.8

# удалить всё
ip netns del red
ip netns del blue
ip link del br0
iptables -t nat -D POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
```

## Подводные камни
- Сервис, который работает локально, но недоступен с другого хоста, часто слушает `127.0.0.1`. Внутри контейнера этот адрес означает сам контейнер.
- Загрузка правил с `policy drop` по SSH без правила для твоего реального порта SSH закроет доступ тебе самому.
- Некоторые хосты и сети блокируют ping, поэтому один неудачный ping не доказывает, что хост выключен.
- С macvlan сам хост не может достучаться до адреса контейнера через родительский интерфейс.
- Если на хосте установлен Docker, его правила файрвола могут блокировать пересылаемый трафик лабораторных, даже между `red` и `blue`.
- `ip -all netns del` удаляет все именованные namespaces; запускай её только в песочнице.
- Связанные заметки: [[linux-networking]] — стек ядра и протоколы, [[tcpdump]] — чтение захватов, [[linux-commands]] — остальные инструменты командной строки.
