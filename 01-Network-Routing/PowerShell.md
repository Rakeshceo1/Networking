# PowerShell lab

[Overview](README.md) · [Results](worksheet.md)

Use an administrator PowerShell window on your own Windows laptop. Work locally because switching routes can interrupt a remote session. Keep this window open through restoration. These steps change IPv4 only.

## Prepare each scenario

Connect both adapters. Run `Get-NetAdapter` and replace the names below if needed. Save the original settings **once before any changes**. Copy the four displayed fields into your private notes in case the window closes.

```powershell
$wifi = 'Wi-Fi'
$wired = 'Ethernet'
$before = Get-NetIPInterface -AddressFamily IPv4 -InterfaceAlias $wifi,$wired |
    Select-Object InterfaceAlias,InterfaceIndex,AutomaticMetric,InterfaceMetric
$before | Format-Table
Get-NetIPConfiguration
```

Check that both adapters appear. If either is missing, correct the names before proceeding.

## A · Automatic metrics

If both already show Enabled, go straight to verification. Otherwise enable automatic metrics for this baseline.

```powershell
Set-NetIPInterface -InterfaceAlias $wifi,$wired -AddressFamily IPv4 -AutomaticMetric Enabled
```

## B · Prefer Wi-Fi

```powershell
Set-NetIPInterface -InterfaceAlias $wifi -AddressFamily IPv4 -InterfaceMetric 5
Set-NetIPInterface -InterfaceAlias $wired -AddressFamily IPv4 -InterfaceMetric 50
```

## C · Prefer Ethernet

```powershell
Set-NetIPInterface -InterfaceAlias $wired -AddressFamily IPv4 -InterfaceMetric 5
Set-NetIPInterface -InterfaceAlias $wifi -AddressFamily IPv4 -InterfaceMetric 50
```

## Verify after each test

```powershell
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
    Select-Object InterfaceAlias,NextHop,RouteMetric,InterfaceMetric,
        @{Name='Total';Expression={$_.RouteMetric + $_.InterfaceMetric}}
Find-NetRoute -RemoteIPAddress 8.8.8.8
Test-NetConnection 1.1.1.1 -Port 443 -InformationLevel Detailed
```

Read the interface and source address for each destination. The TCP test contacts a different public IP. A successful test confirms that specific connection. If only one default route exists, changing metrics cannot create the missing route. Record the result before moving on.

## Restore after C or if you stop early

```powershell
foreach ($item in $before) {
    if ($item.AutomaticMetric -eq 'Enabled') {
        Set-NetIPInterface -InterfaceIndex $item.InterfaceIndex -AddressFamily IPv4 -AutomaticMetric Enabled
    } else {
        Set-NetIPInterface -InterfaceIndex $item.InterfaceIndex -AddressFamily IPv4 -InterfaceMetric $item.InterfaceMetric
    }
}
Get-NetIPInterface -InterfaceAlias $wifi,$wired -AddressFamily IPv4 |
    Format-Table InterfaceAlias,AutomaticMetric,InterfaceMetric
```

Compare with your notes. Automatic values can change with link speed. If the window closed, use the recorded values with the [CMD instructions](CMD.md). Reconnect for scenario 02 and repeat from Prepare.
