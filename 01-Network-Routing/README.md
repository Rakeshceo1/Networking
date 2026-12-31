[← Home](../README.md) · Lab 01 · Windows

# Wi-Fi or Ethernet? How Windows chooses a route

My laptop has two IP addresses. Which one will it use when I open a website?

[PowerShell steps](../PowerShell.md) · [CMD alternative](../CMD.md) · [Six-test worksheet](../worksheet.md) · [ARP notes](../ARP.md)

## 1 · One shared router

![Laptop and shared router](../same-router.svg)

Both adapters can point to the same gateway. The router usually translates either private IP to the same public IPv4 address. Check the **source IP and adapter** to tell which path Windows chose.

## 2 · Two different routers

![Laptop with two gateways](../two-routers.svg)

Here Wi-Fi uses 192.168.1.1 and Ethernet uses 192.168.2.1. Check **NextHop** for the gateway. Different access points can still share one router.

## 3 · Check before changing anything

Run these commands on Windows. A virtual machine has its own routes.

~~~powershell
Get-NetIPConfiguration
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
    Format-Table InterfaceAlias, NextHop, RouteMetric, InterfaceMetric
Find-NetRoute -RemoteIPAddress 8.8.8.8
~~~

The first command shows the addresses. The second lists default routes. The third predicts the route without testing internet access.

## 4 · Predict the result

DHCP can supply the IP address, subnet mask and gateway. Windows uses them to build routes. With a /24 mask, the first three numbers identify the local network.

**First find the most specific match. Then compare costs.** Total cost is route metric plus interface metric.

| Destination with two routers | Expected choice | Why |
|---|---|---|
| 192.168.1.50 | Wi-Fi | Its local /24 beats the default /0. |
| 192.168.2.50 | Ethernet | This device is on the wired network. |
| 8.8.8.8 | Lower total cost | Both default routes match equally. |

## 5 · Try three settings on each network

| Test | Wi-Fi metric | Ethernet metric | Check |
|---|---:|---:|---|
| A | Auto | Auto | Which adapter did Windows pick? |
| B | 5 | 50 | Does Wi-Fi win? |
| C | 50 | 5 | Does Ethernet win? |

Use the [PowerShell guide](../PowerShell.md) to save your settings, run each test and restore the original values. The six measurements are pending. A VPN or different route costs can change the result. A router can remain reachable during an ISP outage, so failover is not guaranteed.

[Windows metrics](https://learn.microsoft.com/en-us/windows-server/networking/technologies/network-subsystem/net-sub-interface-metric) · [Find-NetRoute](https://learn.microsoft.com/en-us/powershell/module/nettcpip/find-netroute)
