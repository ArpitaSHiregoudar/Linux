# HTTP and HTTPS

### 1. What is it?
**HTTP (Hypertext Transfer Protocol)** is the standard application-layer protocol used by clients (like web browsers or CLI tools) and servers to exchange web data such as HTML pages, JSON, and files over a network. **HTTPS (HTTP Secure)** is HTTP wrapped inside **TLS (Transport Layer Security)**—a cryptographic protocol that encrypts the traffic and verifies the server's identity.

---

### 2. Why is it needed?
* **Standardized web communication:** Gives every browser, mobile app, API, and server a common request-and-response language.
* **Stateless simplicity:** Each request carries all the information needed to process it, making web servers easy to scale across multiple instances.
* **Data privacy (HTTPS):** Plain HTTP sends usernames, passwords, and API tokens in readable plaintext; HTTPS encrypts traffic so attackers on the same Wi-Fi or network path cannot read it.
* **Data integrity and authenticity (HTTPS):** TLS prevents attackers from tampering with responses in transit (for example, injecting malware) and proves the server is genuine using a digital **SSL/TLS certificate**.

---

### 3. How does it work?
1. **DNS lookup & TCP connection:** The client resolves the domain name to an IP address and opens a **TCP (Transmission Control Protocol)** connection to port `80` (HTTP) or `443` (HTTPS).
2. **TLS handshake (HTTPS only):** Before any HTTP data is sent, the client and server verify the server's digital certificate and agree on temporary encryption keys.
3. **HTTP request:** The client sends a request containing a **method** (like `GET` or `POST`), a **path** (like `/api/users`), **headers** (metadata like `Host` or `Authorization`), and an optional **body** (data payload).
4. **Server processing:** The web server (such as Nginx) or application handles the request and prepares a response.
5. **HTTP response:** The server replies with a 3-digit **status code** (like `200 OK`), **headers** (like `Content-Type`), and an optional **body** (HTML or JSON).

---

### 4. Real-world example
Think of sending a letter through the postal system:
* **HTTP** is like sending a **postcard**. Any postal worker or bystander along the route can read what you wrote and even alter the message, and anyone could fake the return address.
* **HTTPS** is like sending a letter inside a **locked, tamper-proof security envelope** with a verified government seal. Only the intended recipient has the key to open and read it, and the seal proves who sent it.

---

### 5. Technical example
Suppose you SSH from your Windows laptop into an Ubuntu EC2 instance running **Nginx** and verify a local web service or remote API using `curl` (a command-line HTTP client).

```text
+------------------+          TCP :443 + TLS Handshake          +-------------------+
|   Ubuntu EC2     | ==========================================> |   HTTPS Server    |
|  (curl client)   | <--------- Encrypted HTTP Req/Res --------> | (Nginx / API GW)  |
+------------------+                                             +-------------------+
```

Run `curl -Iv` (`-I` fetches headers only via `HEAD`, `-v` shows verbose connection and TLS details). No `sudo` is needed for `curl`.

```bash
curl -Iv https://example.com
```

**Sample Output (illustrative):**
```text
* Connected to example.com (93.184.216.34) port 443
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
* Server certificate:
*  subject: CN=example.com
*  issuer: C=US; O=DigiCert Inc; CN=DigiCert Global G2 TLS RSA SHA256 2020 CA1
*  SSL certificate verify ok.
> HEAD / HTTP/2
> Host: example.com
> User-Agent: curl/8.5.0
>
< HTTP/2 200
< content-type: text/html; charset=UTF-8
< content-length: 1256
```

**Important parts of the output:**
* `port 443`: Confirms HTTPS traffic (HTTP uses port `80`).
* `TLSv1.3` & `SSL certificate verify ok`: Confirms the TLS handshake succeeded and the server's certificate is trusted.
* `> HEAD / HTTP/2`: The outgoing request method, path, and protocol version (`>` means sent by client).
* `< HTTP/2 200`: The server's status code indicating success (`<` means received from server).

To test a `POST` request with JSON data against a local Docker container or Nginx reverse proxy on port `8080`:

```bash
curl -i -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"devops","password":"secret"}'
```

---

### 6. Important points

**HTTP vs HTTPS**

| Feature | HTTP | HTTPS |
| :--- | :--- | :--- |
| **Full Form** | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| **Default Port** | `80` | `443` |
| **Encryption** | None (plaintext) | Encrypted using TLS (successor to SSL) |
| **Authentication** | None | Verifies server identity via TLS certificate |
| **Data Integrity** | Can be modified in transit | Protected against tampering |
| **Overhead** | Slightly lower (no TLS handshake) | Minimal extra latency for initial TLS handshake |
| **Use Case** | Local testing inside trusted networks | All public websites, APIs, and logins |

**Core HTTP Methods**
* **`GET`:** Retrieve data without changing server state (e.g., loading a webpage or fetching user details).
* **`POST`:** Send data to create a new resource or trigger an action (e.g., submitting a form or creating a record).
* **`PUT`:** Replace an existing resource completely with the sent payload (idempotent: repeating it gives the same result).
* **`DELETE`:** Remove a specified resource on the server.

**HTTP Status Code Categories**
* **`2xx` (Success):** Request succeeded (e.g., `200 OK`, `201 Created`, `204 No Content`).
* **`3xx` (Redirection):** Client must take another step, usually follow a new URL (e.g., `301 Moved Permanently`, `302 Found`).
* **`4xx` (Client Error):** Problem with the client's request (e.g., `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`).
* **`5xx` (Server Error):** Valid request, but the server failed to fulfill it (e.g., `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`).

**TLS Encryption Basics**
* HTTPS uses **asymmetric encryption** (public/private keys) during the TLS handshake to verify the server certificate and safely exchange a shared secret, then switches to fast **symmetric encryption** (like AES-GCM) for the actual HTTP data.

---

### 7. DevOps relevance
* **Linux & Nginx:** Engineers configure Nginx as a **reverse proxy** on Ubuntu EC2 to terminate HTTPS (decrypt TLS on port `443`) using Let's Encrypt (`certbot`) certificates and forward plain HTTP to backend app containers on localhost ports.
* **AWS (ALB & Security Groups):** An **Application Load Balancer (ALB)** handles HTTPS termination using AWS Certificate Manager (ACM) certificates; **Security Groups** must allow inbound TCP port `80` (usually redirected to `443`) and `443`.
* **Docker & Kubernetes:** Containers typically listen on unencrypted HTTP ports (`8080`, `3000`) inside private networks, while Kubernetes **Ingress** controllers handle TLS termination and use HTTP `GET` health checks (`200 OK`) for liveness and readiness probes.
* **CI/CD (GitHub Actions):** Pipelines use `curl` over HTTPS to call REST APIs, trigger webhooks, download artifacts securely, and run smoke tests checking for `200` responses after deployment.

---

### 8. Quick revision
* **HTTP** uses port `80` in plaintext; **HTTPS** uses port `443` with **TLS encryption** for confidentiality, integrity, and server authentication.
* The four essential HTTP methods are **`GET`** (read), **`POST`** (create), **`PUT`** (replace/update), and **`DELETE`** (remove).
* Status codes tell the outcome: **`2xx`** success, **`3xx`** redirect, **`4xx`** client error (`401`/`403`/`404`), and **`5xx`** server error (`500`/`502`/`503`).
* Use `curl -Iv <url>` on Linux to inspect HTTP headers, status codes, and TLS certificate verification without needing `sudo`.
* In production cloud setups, TLS is commonly terminated at an **AWS ALB**, **Nginx reverse proxy**, or **Kubernetes Ingress**.
