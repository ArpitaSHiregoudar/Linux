# Load Balancing

### 1. What is it?
**Load Balancing** is the process of distributing incoming network traffic across multiple backend servers (called a **server pool** or **target group**) so no single server gets overwhelmed. A **load balancer** acts as a traffic cop in front of your servers, forwarding requests only to healthy servers and shielding backend infrastructure from direct public exposure.

### 2. Why is it needed?
- **High Availability (No Single Point of Failure):** If one server crashes, the load balancer automatically stops sending traffic to it and routes requests to healthy servers.
- **Scalability:** You can handle more users by adding servers behind the load balancer (**horizontal scaling**) without changing the URL or IP address users connect to.
- **Better Performance:** Spreading requests evenly prevents CPU/memory exhaustion and keeps response times low.
- **Security & DDoS Mitigation:** Backend servers stay in private subnets with no public IPs; the load balancer terminates **TLS/SSL** (HTTPS encryption) and absorbs/filters malicious traffic at the edge.
- **Zero-Downtime Deployments:** You can take one server out of rotation, update your app, verify it works, and put it back without users noticing.

### 3. How does it work?
1. A client (e.g., a browser) sends a request to the load balancer's public IP or DNS name (e.g., `api.example.com`).
2. The load balancer listens on a configured port (e.g., `80` for HTTP or `443` for HTTPS) and evaluates incoming traffic at **Layer 4** (TCP/UDP) or **Layer 7** (HTTP/HTTPS).
3. The load balancer continuously runs **health checks** (periodic pings, TCP handshakes, or HTTP `GET /health` requests) against every backend server to track which ones are healthy.
4. Using a **load balancing algorithm** (like **Round Robin** or **Least Connections**), it picks an available, healthy backend server.
5. It forwards the client's request to the chosen backend server (usually over a private VPC IP) and relays the server's response back to the client.

### 4. Real-world example
Think of a busy supermarket with 5 checkout counters and one queue manager at the front:
- Instead of shoppers randomly crowding Counter 1 while Counters 3 and 4 sit empty, the manager directs each shopper to the next open cashier (**Round Robin**) or the cashier with the shortest line (**Least Connections**).
- If Counter 2's register breaks down, the manager notices right away (**health check**) and stops sending shoppers there until it is fixed.

### 5. Technical example
In a typical AWS VPC setup, an **Nginx** server (or an **AWS Application Load Balancer**) sits in a public subnet and distributes HTTP traffic across two Ubuntu EC2 backend instances in private subnets.

```text
                        Public Internet
                               |
                       [ Client Browser ]
                               |  HTTPS (443)
                               v
                 +---------------------------+
                 |  Load Balancer (L7 / ALB) |
                 |   or Nginx Reverse Proxy  |
                 +---------------------------+
                    /                     \
     Health Check  /                       \  Health Check
    GET /health   /                         \  GET /health
                 v                           v
      +--------------------+       +--------------------+
      |  EC2 Backend 1     |       |  EC2 Backend 2     |
      |  10.0.1.10:8080    |       |  10.0.2.10:8080    |
      |  Status: HEALTHY   |       |  Status: HEALTHY   |
      +--------------------+       +--------------------+
```

**Example 1: Nginx Load Balancer Config on Ubuntu (`sudo` required to edit `/etc/nginx/` and reload service)**

```nginx
# /etc/nginx/conf.d/load-balancer.conf
upstream app_backends {
    least_conn;                              # Algorithm: send to server with fewest active connections
    server 10.0.1.10:8080 max_fails=3 fail_timeout=15s;  # Passive health check
    server 10.0.2.10:8080 max_fails=3 fail_timeout=15s;
}

server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://app_backends;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;       # Pass client IP to backend
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Test syntax and reload Nginx (`sudo` needed for privileged system config and service management):
```bash
sudo nginx -t && sudo systemctl reload nginx
```

**Sample Output (illustrative):**
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
- `syntax is ok` / `test is successful`: Confirms there are no typos before reloading, preventing downtime.

**Example 2: Verifying Load Distribution from Your Terminal (no `sudo` needed)**
```bash
for i in 1 2 3 4; do curl -s http://app.example.com/whoami; done
```

**Sample Output (illustrative):**
```text
Served by: ip-10-0-1-10
Served by: ip-10-0-2-10
Served by: ip-10-0-1-10
Served by: ip-10-0-2-10
```
- Alternating responses confirm requests are being distributed across both backend servers rather than hitting only one host.

### 6. Important points

**Layer 4 vs Layer 7 Load Balancing:**

| Feature | Layer 4 (Transport Layer) | Layer 7 (Application Layer) |
| :--- | :--- | :--- |
| **Protocols** | TCP, UDP, TLS passthrough | HTTP, HTTPS, WebSockets, gRPC |
| **Routing Basis** | IP address and port only | URL path (`/api`), hostname, headers, cookies |
| **Speed & Latency** | Ultra-fast (does not inspect payload) | Slightly higher latency (decrypts & inspects HTTP) |
| **TLS Termination** | Usually passed through to backends | Typically terminated at the load balancer |
| **Security Features** | Basic network filtering | Supports **WAF** (Web Application Firewall), rate limiting |
| **AWS Equivalent** | **NLB** (Network Load Balancer) | **ALB** (Application Load Balancer) |

**Common Load Balancing Algorithms:**
- **Round Robin:** Sends requests sequentially to each healthy server (`Server 1 -> Server 2 -> Server 1`). Best when servers have equal capacity and requests take similar time.
- **Weighted Round Robin:** Assigns higher weights to bigger servers (e.g., a `c6i.xlarge` gets 2x the traffic of a `c6i.large`).
- **Least Connections:** Sends the next request to the server with the fewest active connections. Best for uneven workloads (e.g., long database queries, video streaming, WebSockets).
- **IP Hash / Sticky Sessions:** Hashes the client's IP (or uses a cookie) so the same user consistently hits the same backend. Avoid if possible—store sessions in Redis instead so backends stay stateless.

**Health Checks (Active vs Passive):**
- **Active Health Checks:** The load balancer actively probes backends every *N* seconds (e.g., `GET /health` expecting HTTP `200 OK`). Used by AWS ALB/NLB.
- **Passive Health Checks:** The load balancer watches real user traffic; if a backend fails *X* consecutive requests (like Nginx `max_fails=3`), it temporarily marks that server unhealthy.
- **Security Note:** Always keep `/health` lightweight (check DB/service readiness without exposing sensitive diagnostics) and never place backend EC2 instances in public subnets when using an external load balancer.

### 7. DevOps relevance
- **AWS (ALB vs NLB):**
  - Use **ALB (Layer 7)** for web apps, REST APIs, and microservices—supports path-based routing (`/api/*` vs `/static/*`), ACM SSL certificates, and AWS WAF integration for blocking SQLi/XSS attacks.
  - Use **NLB (Layer 4)** for ultra-low latency, static IP requirements, non-HTTP protocols (MQTT, gaming, raw TCP/UDP), or handling millions of requests per second.
- **Linux Administration:** Nginx and **HAProxy** are widely used on Ubuntu/Debian hosts as software load balancers and reverse proxies in front of app processes (Node.js, Gunicorn, Go).
- **Docker & Kubernetes:**
  - Kubernetes **Services** (`ClusterIP`, `NodePort`) provide built-in Layer 4 load balancing across Pods using `kube-proxy` (iptables/IPVS).
  - Kubernetes **Ingress** (e.g., AWS Load Balancer Controller or NGINX Ingress Controller) provides Layer 7 HTTP routing and TLS termination.
- **CI/CD & Blue-Green Deployments:** Pipelines deploy new app versions to a new target group, wait for health checks to turn green, and shift load balancer traffic from Blue to Green with zero downtime.

### 8. Quick revision
- **Layer 4 (NLB)** routes on IP + port (TCP/UDP) at ultra-high speed; **Layer 7 (ALB)** inspects HTTP paths, headers, and cookies, enabling smart routing, TLS termination, and WAF protection.
- **Health checks** automatically remove crashed or overloaded backends from rotation so users do not see errors.
- **Round Robin** cycles evenly across servers (best for uniform requests); **Least Connections** picks the least busy server (best for long-lived or uneven requests).
- Keeping backends in **private subnets** behind a load balancer reduces the public attack surface to a single hardened entry point.
