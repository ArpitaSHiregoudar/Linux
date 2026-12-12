# curl and wget

### 1. What is it?
`curl` (Client URL) and `wget` (Web Get) are command-line tools in Linux used to transfer data over network protocols such as **HTTP** (Hypertext Transfer Protocol) and **HTTPS** (encrypted HTTP using TLS/SSL).  
In simple terms, they act like a text-based web browser inside your terminal: `curl` excels at interacting with **APIs** (Application Programming Interfaces) and inspecting raw server responses, while `wget` is built for downloading files reliably, including recursively downloading directories.

### 2. Why is it needed?
- **No GUI on servers:** Cloud servers like Ubuntu on AWS EC2 run without a graphical web browser, so engineers need terminal tools to test web endpoints and download packages.
- **Debugging web servers and APIs:** Lets you inspect HTTP status codes (like `200 OK`, `404 Not Found`, `502 Bad Gateway`), response headers, redirects, and TLS handshake details directly.
- **Automation and scripting:** Easily runs inside Bash scripts, Dockerfiles, and CI/CD pipelines to fetch artifacts or verify service health without manual clicks.
- **Reliable file downloads:** `wget` can automatically retry failed downloads and resume interrupted large file transfers (`-c`).

### 3. How does it work?
1. You run `curl` or `wget` with a target URL and optional flags (such as an HTTP method like `GET` or `POST`, headers, or output options).
2. The tool resolves the domain name to an IP address via **DNS** (Domain Name System), unless an IP or `localhost` is given directly.
3. It opens a **TCP** (Transmission Control Protocol) connection to the server port (`80` for HTTP, `443` for HTTPS) and performs a **TLS** (Transport Layer Security) handshake if using HTTPS.
4. It sends an HTTP request containing the method, path, and headers (e.g., `Host`, `User-Agent`, `Authorization`).
5. The web server or API (e.g., Nginx or a backend app) processes the request and returns an HTTP response with a status code, response headers, and an optional response body.
6. `curl` prints the body to your terminal by default (unless saved with `-o`), while `wget` saves the downloaded content directly to a file on disk.

### 4. Real-world example
Think of `curl` and `wget` as two ways of picking up information from a store counter without browsing the aisles:
- **`curl` is like asking the clerk a specific question or handing over a form** ("Check if order #123 is ready" or "Submit this JSON form") and immediately hearing the clerk's full reply—including receipts and notes—right in front of you.
- **`wget` is like ordering a boxed package for pickup** ("Download this archive and place it straight into my bag"), with the ability to come back and pick up the remaining items if your trip gets interrupted.

### 5. Technical example
Suppose you SSH from your Windows laptop into an Ubuntu EC2 instance running **Nginx** as a reverse proxy in front of a backend application on port `8080`, and you want to verify both Nginx and the application's `/health` endpoint.

```text
[Windows Laptop] --SSH--> [Ubuntu EC2: curl/wget]
                                 |
                                 v (HTTP/HTTPS)
                           [Nginx :80/:443] ---> [App /health :8080]
```

#### Checking Nginx headers and redirects (`-I` and `-L`)
No `sudo` is required to run `curl` or `wget`.

```bash
curl -IL http://localhost/health
```

**Sample Output (illustrative):**
```text
HTTP/1.1 301 Moved Permanently
Server: nginx/1.24.0 (Ubuntu)
Location: https://localhost/health

HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: application/json
Content-Length: 15
```

**Explanation of flags and output:**
- `-I`: Sends a `HEAD` request and displays **only response headers** (no body), useful for fast status checks.
- `-L`: **Follows redirects** automatically (`301 Moved Permanently` from HTTP to `https://localhost/health`).
- `HTTP/1.1 200 OK` and `Server: nginx/1.24.0`: Confirms Nginx received the request, redirected to HTTPS, and reached a healthy backend.

#### Verbose debugging and testing an API endpoint (`-v`, `-X`, `-o`)
```bash
# Inspect TLS handshake, request headers, and response headers with -v
curl -v https://api.example.com/health

# Send a POST request with JSON data and save response body to a file
curl -X POST https://api.example.com/v1/items \
  -H "Content-Type: application/json" \
  -d '{"name":"web-node-1"}' \
  -o response.json
```

**Sample Output for `curl -v` (illustrative):**
```text
* Trying 203.0.113.10:443...
* Connected to api.example.com (203.0.113.10) port 443
* TLSv1.3 (IN), TLS handshake, Finished
> GET /health HTTP/1.1
> Host: api.example.com
< HTTP/1.1 200 OK
< Content-Type: application/json
{"status":"ok"}
```

**Explanation of flags and output:**
- `-v` (verbose): Shows TCP connection info, TLS handshake, outgoing request lines (`>`), and incoming response headers (`<`).
- `-X POST`: Specifies the HTTP method (`GET`, `POST`, `PUT`, `DELETE`).
- `-o response.json`: Writes the output body to `response.json` instead of printing to `stdout`.

#### Downloading a release file reliably with `wget`
```bash
wget -O app.tar.gz https://example.com/releases/app-v1.0.tar.gz
```

**Sample Output (illustrative):**
```text
Saving to: 'app.tar.gz'
app.tar.gz          100%[===================>]   4.20M  12.5MB/s    in 0.3s
2026-12-13 04:00:00 (12.5 MB/s) - 'app.tar.gz' saved [4404019/4404019]
```

**Explanation:**
- `-O app.tar.gz` (uppercase `-O` in `wget`, vs lowercase `-o` in `curl`): Saves the downloaded file with a custom filename. Add `-c` (`wget -c ...`) to resume an interrupted download.

### 6. Important points

| Feature | `curl` | `wget` |
| :--- | :--- | :--- |
| **Primary strength** | Testing APIs, inspecting headers, sending custom HTTP methods/payloads | Downloading files, mirroring/recursive downloads |
| **Default output** | Prints response body to terminal (`stdout`) | Saves response directly to a file on disk |
| **Save to named file** | `-o filename` (lowercase `-o`) | `-O filename` (uppercase `-O`) |
| **Follow redirects** | Off by default (use `-L`) | On by default |
| **Recursive download** | Not supported | Supported (`-r`) |
| **Common protocols** | HTTP, HTTPS, FTP, SFTP, SCP, SMTP, etc. | HTTP, HTTPS, FTP |

- **Fail on HTTP errors in scripts:** By default, `curl` exits with code `0` even on `404` or `500` responses; add `-f` (`curl -fsSL`) so scripts fail immediately on HTTP errors while staying silent (`-s`), showing errors (`-S`), and following redirects (`-L`).
- **Self-signed certs in testing:** Use `curl -k` only in isolated local/dev environments to skip TLS certificate verification—never in production scripts.
- **Check exact status codes:** `curl -s -o /dev/null -w "%{http_code}\n" http://localhost/health` prints only the numeric HTTP status code (e.g., `200`).

### 7. DevOps relevance
- **Linux administration & Nginx checks:** Engineers run `curl -I http://localhost` or `curl -v --resolve example.com:443:127.0.0.1 https://example.com` right on an EC2 host to verify Nginx virtual hosts and SSL certificates before exposing traffic publicly.
- **AWS EC2 & VPC troubleshooting:** Used inside an EC2 instance to verify outbound internet/NAT Gateway connectivity, test internal Application Load Balancer (ALB) target health endpoints, and query the EC2 Instance Metadata Service (IMDSv2) via `http://169.254.169.254/latest/api/token`.
- **Docker & Kubernetes:** Frequently used in `Dockerfile` `HEALTHCHECK` instructions (e.g., `HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1`), container readiness debugging (`kubectl exec` into a pod to curl another service's ClusterIP), and fetching binaries during image builds.
- **CI/CD (GitHub Actions):** Used in workflow steps to download CLI tools (`curl -fsSLO` or `wget`), run post-deploy smoke tests against staging `/health` endpoints, and send webhook notifications via `POST` requests.

### 8. Quick revision
- **`curl` prints to terminal and is ideal for APIs; `wget` saves to disk and is ideal for downloading files.**
- **Essential `curl` flags:** `-I` (headers only), `-v` (verbose/TLS debug), `-L` (follow redirects), `-X` (HTTP method), `-o` (save output to file).
- **Safe scripting pattern:** Use `curl -fsSL` in automation so HTTP `4xx`/`5xx` responses return a non-zero exit code.
- **`curl` uses lowercase `-o` to name output files; `wget` uses uppercase `-O`.**
- **Health check shortcut:** `curl -f http://localhost:8080/health` quickly validates Nginx and backend service availability in EC2, Docker, and CI/CD pipelines.
