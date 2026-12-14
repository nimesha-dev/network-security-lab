# Activity 02 — IP Address Investigation

- **Date**: 2026-12-14
- **Hostname**: inspiron-3576
- **Investigator**: nimesha
- **Commands**: `ip addr show`, `ip -c -br addr show`

---

## 1. Full Output — `ip addr show`

nimesha@inspiron-3576:~$ ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 54:48:10:e3:a7:26 brd ff:ff:ff:ff:ff:ff
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether d8:9c:67:d6:4b:25 brd ff:ff:ff:ff:ff:ff
    altname wlxd89c67d64b25
    inet 192.168.1.112/24 brd 192.168.1.255 scope global dynamic noprefixroute wlp3s0
       valid_lft 67573sec preferred_lft 67573sec
    inet6 2402:d000:a400:4338:808a:81c5:9ceb:3eb0/64 scope global temporary dynamic 
       valid_lft 290sec preferred_lft 110sec
    inet6 2402:d000:a400:4338:e6e8:3402:f877:ef93/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 290sec preferred_lft 110sec
    inet6 fe80::cc99:c70e:dbeb:547c/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:8a:9e:99 brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
5: br-4257fd254482: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether a2:f4:6f:ab:bc:33 brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.1/16 brd 172.20.255.255 scope global br-4257fd254482
       valid_lft forever preferred_lft forever
6: br-7964ed1a03ab: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether ba:51:22:fd:7b:7f brd ff:ff:ff:ff:ff:ff
    inet 172.19.0.1/16 brd 172.19.255.255 scope global br-7964ed1a03ab
       valid_lft forever preferred_lft forever
7: br-9b54e7a6379d: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether ca:4c:2e:48:3c:94 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-9b54e7a6379d
       valid_lft forever preferred_lft forever
8: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:a1:c8:8a:6f:be brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
nimesha@inspiron-3576:~$ 

![ip addr show output](./screenshots/02-ip-addr-show.png)




## 2. Full Output — `ip -c -br addr show`

nimesha@inspiron-3576:~$ ip -c -br addr show
lo               UNKNOWN        127.0.0.1/8 ::1/128 
enp2s0           DOWN           
wlp3s0           UP             192.168.1.112/24 2402:d000:a400:4338:808a:81c5:9ceb:3eb0/64 2402:d000:a400:4338:e6e8:3402:f877:ef93/64 fe80::cc99:c70e:dbeb:547c/64 
virbr0           DOWN           192.168.122.1/24 
br-4257fd254482  DOWN           172.20.0.1/16 
br-7964ed1a03ab  DOWN           172.19.0.1/16 
br-9b54e7a6379d  DOWN           172.18.0.1/16 
docker0          DOWN           172.17.0.1/16 
nimesha@inspiron-3576:~$ 

![ip -c -br addr show output](./screenshots/03-ip-addr-brief.png)




## 3. Findings

### Active Interface (wlp3s0)
- **IPv4**: `192.168.1.112/24` — private (RFC 1918), DHCP
- **DHCP Lease**: 67,573 sec (~18.7 hours) → home router
- **Gateway subnet**: `192.168.1.0/24` → 254 usable hosts
- **Global IPv6**: `2402:d000:a400:4338:808a:81c5:9ceb:3eb0/64` (temporary, privacy)
- **Stable IPv6**: `2402:d000:a400:4338:e6e8:3402:f877:ef93/64` (mngtmpaddr)
- **Link-local IPv6**: `fe80::cc99:c70e:dbeb:547c/64`

### Loopback (lo)
- IPv4: `127.0.0.1/8`
- IPv6: `::1/128`


### Virtualization Interfaces
- KVM: `virbr0` 192.168.122.1/24 (DOWN)
- Docker: 172.17–20.0.1/16 (all DOWN)

### Key Observations
- Network changed from `10.23.5.0/20` (campus) → `192.168.1.112/24` (home)
- **Now have globally routable IPv6** via native ISP IPv6 (SLAAC)
- `temporary dynamic` = RFC 4941 privacy address (rotates periodically)
- `mngtmpaddr` = stable address used to generate temporary ones


### Security Implications
- **IPv6 is globally routable** → laptop is directly reachable from internet over IPv6 (unless router firewall blocks inbound)
- Must ensure router IPv6 firewall is enabled (cannot rely on NAT for IPv6)
- Temporary privacy addresses reduce tracking but rotate — monitoring must account for multiple IPv6 addresses per host
- Docker/KVM internal networks remain isolated (DOWN)
- Always record exact capture time — DHCP and IPv6 temporary addresses change frequently
