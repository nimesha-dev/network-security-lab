# Activity 01 — Network Interface Investigation (Layer 2)

- **Date**: 2026-12-14
- **Hostname**: inspiron-3576
- **Investigator**: nimesha
- **Command**: `ip link show`

---

## Output — `ip link show`

```text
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
