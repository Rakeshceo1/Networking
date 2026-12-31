[← Home](../README.md) · Lab 02 · Linux

# Remote web server deployment and HTTP analysis

I could log in over SSH, but the page showed **404**. The clue was one extra character in the access log.

```text
"GET /) HTTP/1.1" 404 -
"GET /favicon.ico HTTP/1.1" 404 -
```

The first request asked for a file called `)`. Removing the bracket opened the page. The second request was for a browser tab icon. A missing icon does not stop the main page from loading.

## Two connections, two jobs

```mermaid
flowchart TD
  A["Laptop"] --> B["SSH terminal"]
  A --> C["Browser"]
  B -->|"TCP 22 by default"| D["Linux shell"]
  D -->|"Starts"| E["Python HTTP server"]
  C -->|"GET / on TCP 12345"| E
  E -->|"200 and index.html"| C
```

SSH lets me control the remote machine. HTTP delivers the page. SSH encrypts the terminal session. This separate HTTP connection sends the page in plain text.

## 1 · Prepare a small site

On your laptop, replace USER and SERVER_IP with the login name and reachable address of your lab VM.

```bash
ssh USER@SERVER_IP
```

After login, run these commands on Linux. Use a private lab network and a folder containing only files you want to share.

```bash
mkdir -p ~/WebServer
cd ~/WebServer
nano index.html
```

The first command creates the folder. The second enters it. Nano opens a file for editing. Keep your existing HTML or paste the source from the [practice page](index.html) into a new file. Save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

## 2 · Start Python in the first SSH window

```bash
pwd
ls -lah
python3 -m http.server 12345
```

Check that the directory is correct and contains index.html. The option `-m` runs Python’s built-in http.server module. The last number selects the TCP port. Leave this window open to see requests.

| Address | Meaning |
|---|---|
| 0.0.0.0 | Python is listening on all local IPv4 interfaces in this lab. |
| SERVER_IP | The destination to enter in the laptop browser. |
| 127.0.0.1 | The computer running the command. Inside SSH that is the remote Linux machine. |

## 3 · Check from both ends

On the laptop open `http://SERVER_IP:12345/`. Use the actual IP. In a second SSH window run these commands on Linux.

```bash
ss -ltn 'sport = :12345'
curl -i http://127.0.0.1:12345/
curl -i 'http://127.0.0.1:12345/)'
```

The first command checks for a listening TCP socket. The next two send GET requests and show the response headers and body. Match each request with the log in the first window.

| Test path | Local replay with the sample page | Interpretation |
|---|---|---|
| `/` | 200 | Python found the default page. |
| `/index.html` | 200 | The named file exists. |
| `/)` | 404 | The extra bracket changed the path. |
| `/favicon.ico` | 404 | No icon file was provided. |

These four status codes were reproduced on a local test server. The original remote session supplied the two 404 log lines above.

## 4 · Decide what to check next

- **404 in the log** means the request reached a web server. Compare the URL with the filename, including capital letters.
- **Directory listing** means you should check the working folder and the name index.html.
- **Local curl works but the laptop times out** means you should check the address, listening interface, VM network and firewall rules. [Check the route from Windows](../01-Network-Routing/).
- **Keyboard interrupt received** means Python stopped. Start it again if you are still testing.

Finish with **Ctrl+C** in the first window. Run the ss command again to confirm the listener is gone. Python’s built-in server is for temporary practice. Keep passwords and private keys outside the served folder.

[Python HTTP server reference](https://docs.python.org/3/library/http.server.html)
