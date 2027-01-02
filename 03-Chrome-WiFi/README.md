# Lab 03 · Keep Chrome on Wi-Fi

**Scenario A** · Windows networking · PowerShell · Microsoft Defender Firewall  
**Author** Darsi Rakesh · **Status** Ready for practical testing

## The question

My laptop has Wi-Fi and Ethernet connected. How can I browse in Google Chrome over Wi-Fi, keep Ethernet available to other apps, and make Chrome stop loading new websites when Wi-Fi disconnects?

## The answer

Give Wi-Fi a lower interface metric so Windows usually chooses it first. Then create an **outbound firewall rule** that blocks Chrome on Ethernet.

The metric affects **every app**. The block applies only to **the selected Chrome executable on the selected adapter**. Other apps can still use Ethernet when Windows selects it.

```mermaid
flowchart TD
    A[Chrome opens a website] --> B{Which route does Windows choose?}
    B -->|Wi-Fi| C[The Ethernet rule does not apply]
    B -->|Ethernet| D[The rule blocks Chrome]
    C --> E[The website can load]
    D --> F[The connection fails]
    style E fill:#14532d,color:#fff
    style F fill:#991b1b,color:#fff
```

### Why outbound?

Ask **who starts the connection?** When you open a website, Chrome starts the connection from your laptop. That makes it outbound. The website replies over that connection. You do not need a separate inbound rule for the reply.

In the earlier web server lab, another device started a connection to your server on port `12345`. From the server's point of view, that was inbound.

## 1. Check the laptop before changing anything

Use a Windows laptop with working Wi-Fi and Ethernet. Run the lab locally, with no VPN, proxy or additional active network adapters. Open Chrome, then open **Windows PowerShell as Administrator**. Use the same window throughout.

```powershell
Get-NetAdapter | Format-Table Name, Status, LinkSpeed
Get-NetIPConfiguration
Get-NetFirewallProfile -PolicyStore ActiveStore | Format-Table Name, Enabled
```

- Find the two adapter names and check that both show `Up`.
- Find each adapter's IP address and default gateway. The gateway is the router used to reach other networks.
- Check that the firewall is enabled for the network profiles you use. Stop if it is disabled.

Change the two names below to match your output. For example, your wired adapter might be called `Ethernet 2`.

```powershell
$wifi = 'Wi-Fi'
$wired = 'Ethernet'
$rule = 'Chrome-Block-Ethernet'
$chromePath = Get-Process chrome | Select-Object -First 1 -ExpandProperty Path
$chromePath
Get-NetFirewallRule -Name $rule -ErrorAction SilentlyContinue
```

Check that the path ends in `chrome.exe`. If a rule appears, stop and review it before continuing. Use a unique rule name so cleanup only removes your lab rule.

**Baseline test** — Disconnect Wi-Fi briefly. Check that Chrome can open a fresh website over Ethernet. If it fails already, fix Ethernet first. Reconnect Wi-Fi.

## 2. Understand the routing decision

```powershell
Get-NetRoute -DestinationPrefix '0.0.0.0/0','::/0' |
    Format-Table InterfaceAlias, DestinationPrefix, NextHop, RouteMetric, InterfaceMetric
```

The default routes are `0.0.0.0/0` for IPv4 and `::/0` for IPv6. Windows first looks for the most specific route that matches the destination. This is called **longest prefix match**. Among equally specific routes for the same destination, a lower total metric wins.

| Example IPv4 route | Route metric | Interface metric | Total |
|---|---:|---:|---:|
| Wi-Fi | 10 | 5 | **15** |
| Ethernet | 10 | 50 | 60 |

Wi-Fi wins in this example. A more specific Ethernet route can still win for a particular destination. The firewall cannot redirect a blocked connection to Wi-Fi.

## 3. Save the original settings and prefer Wi-Fi

Run this backup once. It records automatic or manual settings separately for IPv4 and IPv6. Keep it until you finish cleanup.

```powershell
$backup = Join-Path $HOME 'Lab03-original-metrics.csv'
Get-NetIPInterface -InterfaceAlias $wifi,$wired |
    Select-Object InterfaceAlias, AddressFamily, AutomaticMetric, InterfaceMetric |
    Export-Csv -Path $backup -NoTypeInformation -NoClobber -ErrorAction Stop
Import-Csv $backup | Format-Table
```

If the backup fails or already exists, stop and check it before changing anything. Confirm that both adapters appear.

```powershell
Set-NetIPInterface -InterfaceAlias $wifi -InterfaceMetric 5
Set-NetIPInterface -InterfaceAlias $wired -InterfaceMetric 50
Test-NetConnection example.com -Port 443 |
    Select-Object InterfaceAlias, SourceAddress, TcpTestSucceeded
```

Setting a manual metric turns off automatic metric selection. Look for your Wi-Fi name and `True`. This test checks PowerShell's route to one destination. If it shows Ethernet, compare the route totals in Step 2 before proceeding.

## 4. Block Chrome on Ethernet

Run this block once. PowerShell groups the settings in `$settings` and passes them to the command using `@settings`.

```powershell
$settings = @{
    Name           = $rule
    DisplayName    = 'Lab 03 - Block Chrome on Ethernet'
    Direction      = 'Outbound'
    Program        = $chromePath
    InterfaceAlias = $wired
    Action         = 'Block'
    Profile        = 'Any'
    Protocol       = 'Any'
    Enabled        = 'True'
}
New-NetFirewallRule @settings
```

| Setting | Why it matters |
|---|---|
| Direction | Outbound covers connections Chrome starts. |
| Program | The full path identifies the Chrome executable. |
| InterfaceAlias | The rule follows the adapter even if DHCP changes its IP address. |
| Action | Block stops matching traffic, including local sites reached over Ethernet. |
| Profile | Any covers Private, Public and Domain networks. |
| Protocol | Any covers both TCP and UDP, including HTTP/3 over QUIC. |

Check the active rule, application path and adapter separately.

```powershell
$active = Get-NetFirewallRule -PolicyStore ActiveStore -Name $rule
$active | Format-Table DisplayName, Enabled, Direction, Action
$active | Get-NetFirewallApplicationFilter | Select-Object Program
$active | Get-NetFirewallInterfaceFilter | Select-Object InterfaceAlias
```

Expect `True`, `Outbound`, `Block`, the Chrome path and your wired adapter name. You can also open `wf.msc` and select **Outbound Rules**.

## 5. Prove the rule works

Close and reopen Chrome between tests. Use a fresh page in an Incognito window to avoid mistaking a cached page for a live connection. Keep Ethernet connected throughout.

| Test | Expected Chrome result | Observed result |
|---|---|---|
| Both connected, Wi-Fi route preferred | New page loads | Pending |
| Wi-Fi disconnected | New page fails | Pending |
| Wi-Fi reconnected and preferred | New page loads again | Pending |

**The most important check** — While Wi-Fi is disconnected and Chrome fails, run this in PowerShell.

```powershell
Test-NetConnection example.com -Port 443 |
    Select-Object InterfaceAlias, SourceAddress, TcpTestSucceeded
```

If the output shows Ethernet and `True`, PowerShell can still reach the site over Ethernet. This helps distinguish a Chrome restriction from a broken Ethernet connection. No second browser is required.

For a stronger check, keep Wi-Fi off and temporarily disable only the lab rule. Retry Chrome, then immediately enable the rule and retry again.

```powershell
Disable-NetFirewallRule -Name $rule
# Test a new page in Chrome now. It should load.
Enable-NetFirewallRule -Name $rule
# Test again. The new connection should fail.
```

Run those two commands **one at a time**. Reconnect Wi-Fi when finished.

> **Why checking your public IP can mislead you**  
> Both adapters may share a router and public IPv4 address. Compare the adapter name and local source address in the test output. That output describes PowerShell's connection. The Chrome tests show how the application behaves.

## 6. Undo the lab

Remove only the rule you created. Restore each adapter's original metric settings from Step 3.

```powershell
Remove-NetFirewallRule -Name 'Chrome-Block-Ethernet'
$backup = Join-Path $HOME 'Lab03-original-metrics.csv'
foreach ($row in (Import-Csv $backup)) {
    $adapter = @{
        InterfaceAlias = $row.InterfaceAlias
        AddressFamily  = $row.AddressFamily
    }
    if ($row.AutomaticMetric -eq 'Enabled') {
        Set-NetIPInterface @adapter -AutomaticMetric Enabled
    } else {
        Set-NetIPInterface @adapter -InterfaceMetric ([int]$row.InterfaceMetric)
    }
}
Get-NetIPInterface -InterfaceAlias $wifi,$wired |
    Format-Table InterfaceAlias, AddressFamily, AutomaticMetric, InterfaceMetric
```

Compare the settings with the backup. Windows may recalculate automatic values. Repeat the Ethernet-only baseline test to confirm Chrome works again.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Chrome fails while Wi-Fi is on | Confirm Wi-Fi has Internet access and check which route wins for the destination. |
| Chrome still works with Wi-Fi off | Check the active rule, Chrome path, adapter name, cached pages and any additional network paths. |
| Chrome and PowerShell both fail | Repeat the baseline test and check Ethernet, its gateway and DNS. |

## Microsoft Learn

- [Set-NetIPInterface and metric selection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/set-netipinterface)
- [New-NetFirewallRule and rule conditions](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)
- [Test-NetConnection and connectivity checks](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Remove-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/remove-netfirewallrule)
