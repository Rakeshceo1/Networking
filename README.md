# Networking

**Darsi Rakesh** • Windows networking and Linux web servers

When a website fails to open, I start with two questions. Which path did the laptop choose? Did the request reach the server?

![One laptop with two network paths to the same router](01-Network-Routing/same-router.svg)

| Start here | What you will learn | Evidence |
|---|---|---|
| [01 · Network routing](01-Network-Routing/README.md) | Predict whether Windows will choose Wi-Fi or Ethernet. Check the answer in PowerShell. | ARP cache reviewed. Six routing tests remain open. |
| [02 · Remote web server deployment and HTTP analysis](02-Web-Server/README.md) | Serve an HTML file on TCP port 12345 and read the server log to diagnose a 404. | Page opened after the URL was corrected. |

[Practice reading HTTP logs](02-Web-Server/Practice.md) · [Record routing results](01-Network-Routing/worksheet.md)

## Try the examples

Download the repository using **Code → Download ZIP**, extract it and open [index.html](index.html) in your browser. Switch between two routers and one shared router, change the costs, then compare the paths `/` and `/)`. The examples run offline and leave your network settings alone.

## Quick checks

| Question | Command | What to look for |
|---|---|---|
| Which adapter would Windows use? | `Find-NetRoute -RemoteIPAddress 8.8.8.8` | The interface name and source IP |
| Is the Linux server listening? | `ss -ltn 'sport = :12345'` | A row marked LISTEN |
| Can it return a page? | `curl -i http://127.0.0.1:12345/` | Run on the server and check the first line for 200 |

Use a private practice network. Addresses in the diagrams are examples. The lab notes omit real client addresses and login details.
