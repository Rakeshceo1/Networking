# Command Prompt alternative

[Overview](README.md) · [Worksheet](worksheet.md)

Use an administrator Command Prompt locally. Choose either this guide or the PowerShell guide. Record the original automatic/manual settings with the [PowerShell preparation step](PowerShell.md) first. Replace adapter names if necessary.

## Inspect the current setup

```cmd
ipconfig /all
netsh interface ipv4 show interfaces
route print -4
```

Look for two destination rows with network and mask both 0.0.0.0. Compare the Interface column with the addresses in ipconfig. The Metric in route print already includes the interface cost.

## A · Automatic

```cmd
netsh interface ipv4 set interface "Wi-Fi" metric=automatic
netsh interface ipv4 set interface "Ethernet" metric=automatic
```

## B · Prefer Wi-Fi

```cmd
netsh interface ipv4 set interface "Wi-Fi" metric=5
netsh interface ipv4 set interface "Ethernet" metric=50
```

## C · Prefer Ethernet

```cmd
netsh interface ipv4 set interface "Ethernet" metric=5
netsh interface ipv4 set interface "Wi-Fi" metric=50
```

## Verify after each change

```cmd
route print -4
tracert -4 -d -h 1 8.8.8.8
```

The trace requests the first hop only. A router may ignore the probe. When both adapters use the same router, the first hop alone cannot distinguish them. Run the PowerShell route check from CMD with this command.

```cmd
powershell.exe -NoProfile -Command "Find-NetRoute -RemoteIPAddress 8.8.8.8"
```

## Restore

For each adapter originally automatic, use its command from A. For an originally manual adapter, replace the number in B or C with its original metric. Repeat the inspection commands to verify.
