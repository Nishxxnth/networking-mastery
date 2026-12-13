# Module 01 - Session 01: Document Your Network Identity

## Objective
- Inspect and document the machine's active network interfaces, MAC address, IPv4 address, subnet prefix, default gateway, and IPv6 addresses using `nmcli`, `ip addr`, and `ip route`.

## Commands Run
```bash
nmcli device status | tee outputs/nmcli.txt
ip addr | tee outputs/ip_addr.txt
ip route | tee outputs/ip_route.txt
```

## Output
```text
$ nmcli device status
DEVICE          TYPE      STATE                   CONNECTION 
wlp3s0          wifi      connected               Nishaanth  
lo              loopback  connected (externally)  lo         
docker0         bridge    connected (externally)  docker0    
p2p-dev-wlp3s0  wifi-p2p  disconnected            --         
eno1            ethernet  unavailable             --         

$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eno1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether cc:28:aa:73:c8:bc brd ff:ff:ff:ff:ff:ff
    altname enp2s0
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 58:02:05:2c:16:60 brd ff:ff:ff:ff:ff:ff
    inet 10.64.141.1/24 brd 10.64.141.255 scope global dynamic noprefixroute wlp3s0
       valid_lft 2681sec preferred_lft 2681sec
    inet6 2409:40f3:2083:69e2:78b5:f7e1:e544:20bb/64 scope global temporary dynamic 
       valid_lft 6997sec preferred_lft 6997sec
    inet6 2409:40f3:2083:69e2:adba:b12a:3661:44dc/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 6997sec preferred_lft 6997sec
    inet6 fe80::db19:c05c:5aed:eae9/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 4e:38:a5:21:21:51 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever

$ ip route
default via 10.64.141.209 dev wlp3s0 proto dhcp src 10.64.141.1 metric 600 
10.64.141.0/24 dev wlp3s0 proto kernel scope link src 10.64.141.1 metric 600 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
```

### Extracted Network Identity (`wlp3s0`)
| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Interface** | `wlp3s0` (`state UP`) | Active Wi-Fi interface connected to `Nishaanth` (`MTU 1500`). |
| **MAC Address** | `58:02:05:2c:16:60` | Hardware address (`link/ether`) used for local Layer 2 delivery. |
| **IPv4 Address** | `10.64.141.1` | Private IPv4 address leased dynamically via DHCP. |
| **Prefix** | `/24` (`255.255.255.0`) | Local subnet `10.64.141.0/24`, broadcast `10.64.141.255`. |
| **Default Gateway** | `10.64.141.209` | Next-hop router IP for all traffic outside `10.64.141.0/24`. |
| **IPv6 (Global)** | `2409:40f3:2083:69e2:adba:b12a:3661:44dc/64`<br>`2409:40f3:2083:69e2:78b5:f7e1:e544:20bb/64` | Publicly routable ISP-assigned IPv6 (`mngtmpaddr` + rotating `temporary` privacy address). |
| **IPv6 (Link-Local)** | `fe80::db19:c05c:5aed:eae9/64` | Auto-generated local-only address (`scope link`) for on-link neighbor discovery. |

## Observations
- **Physical vs. Logical Addresses:** Reconnecting to Wi-Fi assigned a new DHCP IPv4 (`10.64.141.1`) and gateway (`10.64.141.209`), whereas the Wi-Fi MAC address (`58:02:05:2c:16:60`) and link-local IPv6 (`fe80::db19:c05c:5aed:eae9/64`) remained unchanged.
- **Interface States:** `eno1` and `docker0` both show `<...UP>` (administratively enabled) alongside `NO-CARRIER` and `state DOWN` because no Ethernet cable is plugged into `eno1` and no Docker containers are running on `docker0`.
- **Routing Decision:** Traffic inside `10.64.141.0/24` stays on the local link (`scope link`), while all external internet traffic hits the `default` route via `10.64.141.209` out of `wlp3s0` with a Wi-Fi `metric` of `600`.

## Mistakes & Fixes
- Initial terminal outputs were taken before reconnecting Wi-Fi, resulting in stale IPv4/gateway numbers (`10.62.117.1` / `10.62.117.38`). Re-ran all three commands with `tee outputs/*.txt` so the saved artifacts match this report.

## Key Takeaway
- Every active network interface combines a permanent hardware identifier (MAC) for local link delivery with dynamic logical addresses (IPv4/IPv6 + subnet prefix) and routing rules (`default via <gateway>`) to reach external networks.
