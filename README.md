# Wi-Fi or Ethernet? How Windows chooses a route

**Darsi Rakesh** · Windows networking lab · IPv4 · PowerShell & CMD

When both adapters are connected, which one carries a new internet request? This lab compares **one shared router** with **two independent routers**. Run three tests on each network and record the adapter, source IP and gateway Windows selects.

[PowerShell lab](PowerShell.md) · [CMD alternative](CMD.md) · [Six-test worksheet](worksheet.md) · [ARP notes](ARP.md)

## 01 / Same router

![Wi-Fi and Ethernet on one laptop lead to a shared gateway and internet connection](same-router.svg)

Both adapters can have their own route to the same gateway. Switching adapters usually leaves the public IPv4 address unchanged. Check the **interface name and source IP** to see which path Windows chose.

## 02 / Different routers

![Wi-Fi and Ethernet connect to two routers on separate subnets](two-routers.svg)

Each adapter has its own gateway in this example. Look at **NextHop** to identify the selected router. Separate access points can still share one router. Two independent internet connections may have different public IPs.

## First check, no changes

Run these commands in PowerShell on the Windows laptop. A virtual machine has its own routing table.

```powershell
Get-NetIPConfiguration
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
    Format-Table InterfaceAlias, NextHop, RouteMetric, InterfaceMetric
Find-NetRoute -RemoteIPAddress 8.8.8.8
```

The first command shows the adapter addresses. The second lists the default routes. The third shows the route and local address Windows would use for this destination. It does not test whether the internet works.

## How Windows decides

1. **Build the table.** DHCP can supply the address, subnet mask and gateway. Windows uses them to add routes. A manually configured address also works.
2. **Match the destination.** For example, applying the mask `255.255.255.0` to `192.168.1.10` gives the network `192.168.1.0/24`. A matching /24 wins over a /0 default route.
3. **Compare costs.** Among equally specific eligible routes, Windows normally prefers the lowest **route metric + interface metric**.
4. **Deliver locally.** For an off-network destination, Ethernet uses the gateway's MAC address for the first hop. [See the ARP example](ARP.md).

| Destination in scenario 02 | Matching routes | Expected choice |
|---|---|---|
| 192.168.1.50 | Wi-Fi /24 and both /0 routes | Wi-Fi, even if Ethernet costs less |
| 192.168.2.50 | Ethernet /24 and both /0 routes | Ethernet |
| 8.8.8.8 | Both /0 routes | Lower total cost |

## Experiment plan

| Test | Wi-Fi interface metric | Ethernet interface metric | What to observe |
|---|---:|---:|---|
| 1A / 2A | Automatic | Automatic | Record the values Windows assigns |
| 1B / 2B | 5 | 50 | Check whether Wi-Fi wins |
| 1C / 2C | 50 | 5 | Check whether Ethernet wins |

These are example settings. A VPN, specific route or different route costs can change the outcome. Preference leaves the other path available. A router can stay reachable during an ISP outage, so switching is not guaranteed.

**Status** · ARP observations are summarized with identifiers removed. All six routing tests await measurements. Use the [worksheet](worksheet.md) to record results and restore your settings at the end of each scenario.

## References

[Windows interface metrics](https://learn.microsoft.com/en-us/windows-server/networking/technologies/network-subsystem/net-sub-interface-metric) · [Find-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute) · [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
