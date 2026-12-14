# Network Interface Investigation — Day 01

- **Date**: 2026-12-12
- **Hostname**: inspiron-3576
- **Investigator**: nimesha

---

## 1. Layer 2 — Network Interfaces (`ip link show`)
nimesha@inspiron-3576:~$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN mode DEFAULT group default qlen 1000
    link/ether 54:48:10:e3:a7:26 brd ff:ff:ff:ff:ff:ff
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DORMANT group default qlen 1000
    link/ether d8:9c:67:d6:4b:25 brd ff:ff:ff:ff:ff:ff
    altname wlxd89c67d64b25
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default qlen 1000
    link/ether 52:54:00:8a:9e:99 brd ff:ff:ff:ff:ff:ff
5: br-4257fd254482: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether 8e:b2:3c:b9:3d:9f brd ff:ff:ff:ff:ff:ff
6: br-7964ed1a03ab: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether 0a:e3:fe:42:bc:0b brd ff:ff:ff:ff:ff:ff
7: br-9b54e7a6379d: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether 8e:05:99:2c:de:26 brd ff:ff:ff:ff:ff:ff
8: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether de:5c:ba:4b:90:7b brd ff:ff:ff:ff:ff:ff


---

## 2. Layer 3 — IP Addresses (`ip addr show`)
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
    inet 10.23.5.0/20 brd 10.23.15.255 scope global dynamic noprefixroute wlp3s0
       valid_lft 2561sec preferred_lft 2561sec
    inet6 fe80::3cb:980c:bc2f:b85b/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:8a:9e:99 brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
5: br-4257fd254482: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 8e:b2:3c:b9:3d:9f brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.1/16 brd 172.20.255.255 scope global br-4257fd254482
       valid_lft forever preferred_lft forever
6: br-7964ed1a03ab: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 0a:e3:fe:42:bc:0b brd ff:ff:ff:ff:ff:ff
    inet 172.19.0.1/16 brd 172.19.255.255 scope global br-7964ed1a03ab
       valid_lft forever preferred_lft forever
7: br-9b54e7a6379d: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 8e:05:99:2c:de:26 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-9b54e7a6379d
       valid_lft forever preferred_lft forever
8: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether de:5c:ba:4b:90:7b brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever


---

## 3. Brief Summary (`ip -c -br addr show`)
nimesha@inspiron-3576:~$ ip -c -br addr show
lo               UNKNOWN        127.0.0.1/8 ::1/128 
enp2s0           DOWN           
wlp3s0           UP             10.23.5.0/20 fe80::3cb:980c:bc2f:b85b/64 
virbr0           DOWN           192.168.122.1/24 
br-4257fd254482  DOWN           172.20.0.1/16 
br-7964ed1a03ab  DOWN           172.19.0.1/16 
br-9b54e7a6379d  DOWN           172.18.0.1/16 
docker0          DOWN           172.17.0.1/16 
nimesha@inspiron-3576:~$ 


---

## 4. Findings

### Active Interface
- **wlp3s0** (Wi-Fi) — the only interface carrying traffic

### IPv4 Configuration
- **Address**: 10.23.5.0/20 (private, RFC 1918, DHCP-assigned)
- **Subnet**: 10.23.0.0/20 → **4,094 usable hosts**, ~4,093 peers
- **Lease**: 2561 seconds (~42 minutes) — will auto-renew
- **Broadcast**: 10.23.15.255
- **Scope**: global, dynamic, noprefixroute

### IPv6 Configuration
- **Link-local only**: fe80::3cb:980c:bc2f:b85b/64
- **No global IPv6 address** → IPv4-only internet access

### Loopback
- IPv4: 127.0.0.1/8
- IPv6: ::1/128

### Virtualization Interfaces
- **KVM bridge (virbr0)**: 192.168.122.1/24 (down, no VMs)
- **Docker bridges (4)**:
  - docker0: 172.17.0.1/16
  - br-7964ed1a03ab: 172.19.0.1/16
  - br-9b54e7a6379d: 172.18.0.1/16
  - br-4257fd254482: 172.20.0.1/16
  - All currently DOWN (no containers running)

### Observations
- **Only wlp3s0 is UP** — active attack surface is Wi-Fi only
- **Larger-than-typical subnet** (/20 vs /24) — more potential peers (~4,000)
- **Short DHCP lease** (~42 min) — typical of shared/managed network
- **No global IPv6** — no direct internet reachability via IPv6
- **DHCP lease has changed since last session**: earlier session showed 10.134.142.33/24 → now 10.23.5.0/20 → demonstrates dynamic addressing instability

### Security Implications
- Anyone on `10.23.0.0/20` can route packets to `10.23.5.0`
- **Dynamic IP change** = documentation MUST be timestamped with exact capture time
- **Docker/KVM bridges** are isolated internal segments — not exposed to Wi-Fi
- **fe80::** is link-local only — not globally routable
