# Can you read the access log?

[← Web server lab](README.md)

Try answering before you expand each explanation.

### 1. The browser sends GET /) and receives 404. Is the server running?

<details><summary>Check your answer</summary>

Yes. An HTTP server answered the request. The extra bracket changes the filename. Try / on its own.

</details>

### 2. Why does 127.0.0.1 work over SSH but fail in my laptop browser?

<details><summary>Check your answer</summary>

The SSH command runs on Linux. Your browser runs on your laptop. Each machine has its own loopback address.

</details>

### 3. I pressed Ctrl+C and the site stopped. What changed?

<details><summary>Check your answer</summary>

The Python process ended and released port 12345. The file is still on disk. Start Python again from the website folder.

</details>
