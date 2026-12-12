# Nginx as a Reverse Proxy

### 1. What is it?
A **reverse proxy** is a server that sits in front of one or more backend applications, receives incoming client requests from the internet, and forwards them to the appropriate internal application server. **Nginx** (pronounced "engine-x") is a lightweight, high-performance web server commonly used as a reverse proxy in Linux and cloud environments. Instead of users talking directly to your application (like a Node.js, Python, or Docker container app), they talk to Nginx on standard web ports (`80` or `443`), and Nginx safely passes the traffic to your app running on an internal port (such as `3000` or `8080`).

---

### 2. Why is it needed?
- **Hide internal ports and architecture:** Users visit `https://app.example.com` instead of `http://203.0.113.10:3000`. Internal application ports stay closed to the public internet.
- **Single entry point for multiple apps:** One EC2 server can host multiple apps or APIs under different paths (`/api` -> port `5000`, `/` -> port `3000`) or different domain names on the same port `80`/`443`.
- **SSL/TLS termination:** Nginx handles HTTPS certificates (such as Let's Encrypt) in one place, so your backend Docker containers can simply serve plain HTTP locally.
- **Preserve client metadata:** By passing forwarding headers (`Host`, `X-Real-IP`, `X-Forwarded-For`), Nginx lets your backend app know who the real user is and which domain they requested.
- **Static file caching & buffering:** Nginx serves static assets (images, CSS, JS) directly and buffers slow client connections so your backend app stays fast and responsive.

---

### 3. How does it work?
1. A client (browser or `curl`) sends an HTTP/HTTPS request to your EC2 public IP or domain on port `80` or `443`.
2. **Nginx** accepts the connection and matches the request against its configuration (`server_name` and `location` blocks).
3. Nginx adds or updates HTTP **forwarding headers** (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) so the backend knows the original client details.
4. Using the **`proxy_pass`** directive, Nginx opens a local connection to the backend app or Docker container (for example, `http://127.0.0.1:8080`).
5. The backend app processes the request and sends the response back to Nginx.
6. Nginx returns that response to the client—making it appear as if Nginx handled everything itself.

---

### 4. Real-world example
Think of Nginx as the **front desk receptionist** at a large office building:
- Visitors (clients) only enter through the main lobby door (ports `80`/`443`) and talk to the receptionist (Nginx), never wandering straight into restricted employee offices (backend containers on ports `3000`, `5000`, `8080`).
- Depending on what the visitor asks for (the URL path or domain), the receptionist routes the request to the right department (`proxy_pass`).
- The receptionist also tells the department who the visitor is (`X-Real-IP`) so the internal team knows who made the request.

---

### 5. Technical example

#### Scenario: Routing EC2 Public Traffic to a Dockerized App
You have an **Ubuntu EC2 instance** inside an **AWS VPC**:
- Your **AWS Security Group** allows inbound `22` (SSH from your Windows laptop), `80` (HTTP), and `443` (HTTPS)—and keeps `8080` closed to the internet.
- A Docker container runs your web app mapped to localhost only: `127.0.0.1:8080->8080/tcp`.
- Nginx listens on port `80` and forwards requests to `http://127.0.0.1:8080`.

```text
Internet Client (203.0.113.50)
        |
        |  HTTP GET /api/users (Port 80)
        |  Host: api.example.com
        v
+-------------------------------------------------------+
| AWS EC2 (Ubuntu) - Security Group: 80/443 Open        |
|                                                       |
|  +-------------------------------------------------+  |
|  | Nginx (Port 80)                                 |  |
|  |  - proxy_pass http://127.0.0.1:8080;            |  |
|  |  - Host: $host                                  |  |
|  |  - X-Real-IP: 203.0.113.50                      |  |
|  |  - X-Forwarded-For: 203.0.113.50                |  |
|  +------------------------+------------------------+  |
|                           |  Localhost (127.0.0.1)    |
|                           v                           |
|  +-------------------------------------------------+  |
|  | Docker Container (127.0.0.1:8080 -> App :8080)  |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

#### Step 1: Run the app container bound to localhost (`127.0.0.1`)
From your SSH session on the Ubuntu EC2 instance (using `docker` group permissions, no `sudo` needed if user is in `docker` group; otherwise prefix with `sudo`):

```bash
docker run -d --name my-api -p 127.0.0.1:8080:8080 my-api-image:latest
```

#### Step 2: Create the Nginx reverse proxy config
Create `/etc/nginx/sites-available/my-api` (`sudo` required because `/etc/nginx` is owned by `root`):

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        # Preserve original domain, client IP, proxy chain, and protocol
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Step 3: Enable the site, test syntax, and reload Nginx
(`sudo` is required to create symlinks in `/etc/nginx/sites-enabled`, test config, and reload the system service.)

```bash
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

**Sample Output (`sudo nginx -t`):**
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
- **`syntax is ok` / `test is successful`:** Confirms there are no typos or missing semicolons before reloading. Always run `nginx -t` before `reload` so you do not break live traffic.

#### Step 4: Verify routing and forwarding locally
(No `sudo` needed for `curl`.)

```bash
curl -i -H "Host: api.example.com" http://127.0.0.1/health
```

**Sample Output:**
```text
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: application/json
Connection: keep-alive

{"status":"ok","upstream":"my-api:8080"}
```
- **`Server: nginx/1.24.0 (Ubuntu)`:** Shows Nginx received the request and returned the response.
- **`{"status":"ok","upstream":"my-api:8080"}`:** Proves the response body came from the Docker container on port `8080`.

---

### 6. Important points

#### Forwarding Headers Reference
Without `proxy_set_header`, the backend app thinks every request comes from `127.0.0.1` and has `Host: 127.0.0.1:8080`.

| Header | Nginx Variable | What It Tells the Backend App |
| :--- | :--- | :--- |
| `Host` | `$host` | Original domain name requested by the client (e.g., `api.example.com`). |
| `X-Real-IP` | `$remote_addr` | Actual IP address of the client connecting to Nginx. |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Comma-separated list of client + proxy IPs (useful behind AWS ALB/Cloudflare). |
| `X-Forwarded-Proto` | `$scheme` | Original protocol (`http` or `https`) used by the client. |

#### Forward Proxy vs. Reverse Proxy

| Feature | Forward Proxy | Reverse Proxy (Nginx) |
| :--- | :--- | :--- |
| **Sits in front of** | Clients (users / corporate laptops) | Backend servers / containers |
| **Protects / hides** | Client identity & outbound access | Server IPs, ports, & topology |
| **Common example** | Corporate internet proxy, VPN gateway | Nginx, AWS ALB, Cloudflare |

#### Trailing Slash Gotcha in `proxy_pass`
- `proxy_pass http://127.0.0.1:8080;` (no trailing slash): Requests to `/api/users` are forwarded **as-is** (`/api/users`).
- `proxy_pass http://127.0.0.1:8080/;` (with trailing slash inside `location /api/`): Nginx **strips** `/api/` and forwards `/users`.

---

### 7. DevOps relevance
- **Linux Administration:** Managing `/etc/nginx/sites-available` and `sites-enabled`, validating configs with `sudo nginx -t`, inspecting logs in `/var/log/nginx/access.log` and `error.log`, and reloading cleanly with `sudo systemctl reload nginx`.
- **AWS & EC2:** Binding apps to `127.0.0.1` keeps Security Groups tight (only `80`/`443` exposed). When an EC2 sits behind an AWS Application Load Balancer (ALB), Nginx reads `X-Forwarded-For` to trace the real client IP.
- **Docker:** Running multiple containers on one host (`:3000`, `:5000`, `:8080`) or on a Docker bridge network (`proxy_pass http://api-container:8080;`) with Nginx acting as the single gateway container.
- **Kubernetes:** The **NGINX Ingress Controller** uses the exact same reverse proxy concepts (`Host`-based routing, path matching, TLS termination, and `X-Forwarded-*` headers) to route cluster traffic to Services and Pods.
- **CI/CD:** Deployment pipelines (e.g., GitHub Actions) commonly push updated Docker images, restart containers on a new port or same port, and reload Nginx with zero downtime.

---

### 8. Quick revision
- **Nginx as a reverse proxy** accepts public traffic on ports `80`/`443` and forwards it internally using `proxy_pass`.
- Always bind local Docker app ports to `127.0.0.1` (e.g., `-p 127.0.0.1:8080:8080`) so clients cannot bypass Nginx and hit the app directly.
- Set `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` using `proxy_set_header` so backend logs, redirects, and rate limits work accurately.
- Watch the trailing slash on `proxy_pass`: without it, the full path is preserved; with it, the matched `location` prefix is stripped.
- Always run `sudo nginx -t` before `sudo systemctl reload nginx` to prevent broken configurations from dropping traffic.
