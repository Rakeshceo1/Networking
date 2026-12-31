# Route selection worksheet

[PowerShell steps](PowerShell.md) · [CMD steps](CMD.md)

Run A, B and C on each network. Record the route to 8.8.8.8 and the separate TCP test to 1.1.1.1 on port 443. Use labels such as Router A for published results. Keep actual network identifiers in private notes.

| Test | Setup | Wi-Fi total | Ethernet total | Selected adapter | Gateway label | TCP result |
|---|---|---:|---:|---|---|---|
| 1A | Shared router, automatic | — | — | Pending | — | — |
| 1B | Shared router, prefer Wi-Fi | — | — | Pending | — | — |
| 1C | Shared router, prefer Ethernet | — | — | Pending | — | — |
| 2A | Separate routers, automatic | — | — | Pending | — | — |
| 2B | Separate routers, prefer Wi-Fi | — | — | Pending | — | — |
| 2C | Separate routers, prefer Ethernet | — | — | Pending | — | — |

- [ ] Compare source addresses before and after switching.
- [ ] Check whether the gateway changed when the preferred interface changed.
- [ ] Record any more specific routes that explain unexpected results.
- [ ] Verify original settings after each scenario.
