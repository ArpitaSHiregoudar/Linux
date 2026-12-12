# Proxy and Reverse Proxy

### 1. What is it?
A **proxy** (or **forward proxy**) is an intermediary server that sits in front of **clients** (user devices) and sends requests to the internet on their behalf, hiding the client's identity. A **reverse proxy** sits in front of **backend servers** (application servers) and receives incoming client requests on their behalf, forwarding them to the right internal server while hiding the backend servers from the public internet.

### 2. Why is it needed?
* **Hiding backend servers:** Exposes only the reverse proxy's IP address to the internet, keeping application servers in private subnets safe from direct attacks.
* **SSL/TLS termination:** Decrypts incoming HTTPS traffic at the reverse proxy so backend apps only handle plain HTTP internally, reducing CPU load and centralizing certificate management.
* **Caching:** Stores copies of static files (images, CSS, JS) or frequent API responses at the proxy to serve users faster and reduce backend load.
* **Client control & privacy (Forward proxy):** Allows organizations to filter outbound websites, log user traffic, or bypass geo-restrictions while masking client IP addresses.
* **Load balancing & routing:** Distributes incoming requests across multiple backend containers or servers and routes paths (e.g., `/api` vs `/`) to different services.

### 3. How does it work?

**Forward Proxy (protects/controls the client):**
1. A client (e.g., a laptop on a corporate network) is configured to send web requests to the forward proxy instead of directly to the destination website.
2. The forward proxy checks access rules (e.g., is the site allowed?) and checks its **cache** for a stored copy.
3. If not cached, the proxy opens a new connection to the target website using the proxy's own IP address.
4. The target website responds to the proxy, and the proxy relays the response back to the client.

**Reverse Proxy (protects/scales the server, e.g., Nginx):**
1. A user types `https://app.example.com`, which resolves via DNS to the reverse proxy's public IP address.
2. The reverse proxy performs **SSL termination** (decrypts HTTPS using its TLS certificate) and checks if the requested item is cached.
3. If a backend call is needed, the proxy forwards a plain HTTP request over the private network to an internal backend server (e.g., `127.0.0.1:3000` or a private EC2/container IP).
4. The backend server returns the response to the reverse proxy, which re-encrypts it over HTTPS and sends it to the user.

### 4. Real-world example
* **Forward Proxy = Personal Assistant:** You want to order lunch without giving the restaurant your phone number or home address. You tell your assistant, who calls the restaurant using their own number, picks up the food, and hands it to you. The restaurant only knows your assistant.
* **Reverse Proxy = Company Receptionist:** When you visit a large office building, you cannot walk straight into the engineers' cubicles. You speak to the receptionist at the front desk, who checks your badge (security/SSL), handles simple FAQs immediately (caching), and forwards specialized requests to the right internal room without ever revealing the room numbers.

### 5. Technical example
On an Ubuntu EC2 instance in an AWS VPC, **Nginx** acts as a reverse proxy on ports `80`/`443` in front of a Node.js backend listening only on `127.0.0.1:3000` (not exposed in the Security Group).

```text
[User Laptop]
     |  HTTPS (port 443)
     v
+-------------------------------------------------------+
| AWS EC2 (Ubuntu)                                      |
|                                                       |
|  [Nginx Reverse Proxy :443]                           |
|   - SSL Termination (Let's Encrypt cert)              |
|   - Caching (/static/)                                |
|   - Hides backend port 3000                           |
|          |  HTTP (127.0.0.1:3000)                     |
|          v                                            |
|  [Node.js App Server :3000] (private, unreachable)    |
+-------------------------------------------------------+
```

**Nginx site configuration (`/etc/nginx/sites-available/app.conf`):**
```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m max_size=100m inactive=60m;

server {
    listen 443 ssl;
    server_name app.example.com;

    # SSL Termination at the reverse proxy
    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        proxy_cache my_cache;
        proxy_cache_valid 200 10m;
        add_header X-Cache-Status $upstream_cache_status;
        proxy_pass http://127.0.0.1:3000;
    }
}
```

Test the Nginx syntax (`sudo` is required to read privileged SSL keys and `/etc/nginx`), reload Nginx, and verify caching headers with `curl` (no `sudo` needed):

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -I https://app.example.com/static/logo.png
```

**Sample Output (illustrative):**
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

HTTP/2 200
server: nginx/1.24.0 (Ubuntu)
content-type: image/png
x-cache-status: HIT
```

**Important parts of the output:**
* `syntax is ok` / `test is successful`: Confirms `/etc/nginx` config has no typos before reloading live traffic.
* `HTTP/2 200`: Nginx handled the HTTPS/TLS connection cleanly for the client.
* `server: nginx/1.24.0 (Ubuntu)`: Only Nginx is visible to the caller; the Node.js backend on port `3000` remains completely hidden.
* `x-cache-status: HIT`: Shows the file was served directly from Nginx's cache (`MISS` on first request, `HIT` on subsequent requests) without hitting the backend app.

*(Note: When a forward proxy is used on an internal Linux server without direct internet access, tools like `apt` or `curl` use environment variables such as `export HTTPS_PROXY="http://proxy.internal:3128"`.)*

### 6. Important points
* **Proxy vs Reverse Proxy Comparison:**

| Feature | Forward Proxy | Reverse Proxy |
| :--- | :--- | :--- |
| **Sits in front of** | Clients (users, internal servers) | Backend servers (apps, APIs, containers) |
| **Acts on behalf of** | The client | The server |
| **Who is hidden?** | Client IP is hidden from destination servers | Backend server IPs/ports are hidden from clients |
| **Main use cases** | Outbound filtering, anonymity, client caching, bypassing blocks | SSL termination, load balancing, server caching, WAF/security |
| **Who configures it?** | Client/network admin (browser, OS, `HTTP_PROXY`) | Server/DevOps admin (DNS points to the proxy) |
| **Common tools** | Squid, corporate proxies, SOCKS5 (`ssh -D`) | Nginx, HAProxy, Envoy, AWS ALB, Cloudflare |

* **Forwarding client headers:** Because the backend server only sees the reverse proxy's IP, always pass `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` so backend logs and apps know the real user IP and original protocol (`https`).
* **Security Group rule:** On AWS EC2, allow ports `80`/`443` from `0.0.0.0/0` to the reverse proxy, and keep backend ports (e.g., `3000`, `8080`) bound to `127.0.0.1` or restricted to the proxy's Security Group.
* **Cache invalidation risk:** Never cache dynamic or user-specific API responses (like `/api/profile`) without proper cache-control rules, or one user could receive another user's data.

### 7. DevOps relevance
* **Linux Administration:** Nginx or HAProxy runs on Ubuntu hosts to front Python (Gunicorn), Node.js, or Go services, handling SSL certificates via Certbot/Let's Encrypt and serving static assets efficiently.
* **AWS:** **Application Load Balancer (ALB)** and **Amazon CloudFront** work as managed reverse proxies—terminating TLS via ACM certificates, caching at edge locations, and routing traffic to EC2 instances in private subnets. In locked-down VPCs, private servers use outbound proxies (e.g., Squid) to pull OS updates safely.
* **Docker:** Multi-container apps using Docker Compose commonly place an Nginx container on ports `80`/`443` that proxies requests by service name (e.g., `proxy_pass http://backend:8000;`) over a private Docker bridge network.
* **Kubernetes:** **Ingress Controllers** (such as NGINX Ingress Controller or Envoy/Gateway API) act as cluster-wide reverse proxies, terminating TLS and routing external hostnames/paths to internal ClusterIP Services.
* **CI/CD:** GitHub Actions self-hosted runners inside private corporate networks often require `HTTP_PROXY` / `HTTPS_PROXY` environment variables to fetch packages or reach external registries through an approved forward proxy.

### 8. Quick revision
* **Forward proxy** protects and represents **clients** (hides client IPs, filters outbound traffic); **reverse proxy** protects and represents **servers** (hides backend IPs/ports).
* **SSL termination** at a reverse proxy (like Nginx) decrypts HTTPS once at the edge so backend apps stay simpler and faster.
* **Caching** at the proxy serves repeated static or public responses immediately, cutting latency and backend CPU/database load.
* Always include `X-Forwarded-For` and `X-Forwarded-Proto` headers when proxying so backends see the real client IP and scheme.
* In cloud and containers, **AWS ALB**, **CloudFront**, **Docker Nginx**, and **Kubernetes Ingress** are all everyday reverse proxies.
