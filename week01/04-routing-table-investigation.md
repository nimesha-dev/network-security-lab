# Activity 04 — Routing Table Investigation

- **Date**: 2026-12-15
- **Commands**: `ip route show`, `ip route get 8.8.8.8`

## Output: `ip route show`

nimesha@inspiron-3576:~$ ip route show
default via 192.168.1.1 dev wlp3s0 proto dhcp src 192.168.1.112 metric 600 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
172.18.0.0/16 dev br-9b54e7a6379d proto kernel scope link src 172.18.0.1 linkdown 
172.19.0.0/16 dev br-7964ed1a03ab proto kernel scope link src 172.19.0.1 linkdown 
172.20.0.0/16 dev br-4257fd254482 proto kernel scope link src 172.20.0.1 linkdown 
192.168.1.0/24 dev wlp3s0 proto kernel scope link src 192.168.1.112 metric 600 
192.168.122.0/24 dev virbr0 proto kernel scope link src 192.168.122.1 linkdown 


## Output: `ip route get 8.8.8.8`

nimesha@inspiron-3576:~$ ip route get 8.8.8.8
8.8.8.8 via 192.168.1.1 dev wlp3s0 src 192.168.1.112 uid 1000 
    cache 


---

## Findings

- **Current host IP/Subnet**: `192.168.1.112/24` (private home network, DHCP)
- **Default gateway**: `192.168.1.1` via `wlp3s0`
- **Local subnet route**: `192.168.1.0/24` reached directly over Wi-Fi
- **Internet path for `8.8.8.8`**: via `192.168.1.1`, source `192.168.1.112`
- **Virtual networks**: Docker (`172.17–20.0.0/16`) and KVM (`192.168.122.0/24`) routes exist but are `linkdown` (inactive)

### Security Implications
- Default route is learned via DHCP (`proto dhcp`) → vulnerable to **rogue DHCP / gateway hijacking**
- Anyone controlling `192.168.1.1` can inspect or redirect all outbound internet traffic (Man-in-the-Middle risk)
- Inactive Docker/KVM bridges become internal attack surfaces when containers or VMs are started
