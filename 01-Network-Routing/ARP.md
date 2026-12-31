# ARP observations

[Overview](README.md)

The supplied Windows ARP output contained five dynamic IPv4 mappings and four static multicast or broadcast entries. Local device addresses and MAC addresses are omitted for privacy.

| Entry | Meaning |
|---|---|
| Five dynamic entries | Cached local neighbors. The table alone does not confirm which one is the gateway or who is currently on Wi-Fi. |
| 224.0.0.22 | IGMPv3 multicast management |
| 224.0.0.251 | Multicast DNS |
| 224.0.0.252 | Link-local name resolution |
| 255.255.255.255 | Local broadcast |

## First Ethernet hop in scenario 02

Assume the laptop uses Ethernet at 192.168.2.20/24 with gateway 192.168.2.1.

| IP destination | Whose MAC does the laptop need? |
|---|---|
| 192.168.2.50 | The local device at 192.168.2.50 |
| 8.8.8.8 | The router interface at 192.168.2.1 |

Windows checks its neighbor cache first. If it needs a mapping, it broadcasts an ARP request on that link. The owner normally replies directly. Compare the gateway from `ipconfig` with `arp -a` to identify its cached address.
