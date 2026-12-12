# Load Balancers in DevOps

### 1. What is it?
A **load balancer** is a traffic cop (software or managed cloud service) that sits in front of your servers and distributes incoming client requests across multiple healthy backend instances (called **targets** or **upstreams**). In DevOps, it provides a single stable entry point (IP address or DNS name) while automatically hiding server failures, scaling events, and zero-downtime application deployments behind the scenes.

### 2. Why is it needed?
- **High availability (no single point of failure):** If one EC2 instance or container crashes, the load balancer detects the failure via **health checks** (periodic test pings/requests) and stops sending traffic to it.
- **Horizontal scalability:** Instead of buying one giant server, you can add or remove smaller servers behind the load balancer as traffic rises and falls.
- **Zero-downtime deployments:** You can drain connections from old application versions and shift traffic smoothly to new versions during rolling or blue-green deployments.
- **Security and SSL/TLS termination:** The load balancer can sit in a public subnet, decrypt HTTPS traffic (**TLS termination**), and forward plain HTTP or re-encrypted traffic to backend servers tucked safely inside private subnets.
- **Smart routing:** Modern Layer 7 load balancers can route `/api/*` to an API service and `/images/*` to a media service using one public domain.

### 3. How does it work?
1. **DNS resolution:** A user visits `app.example.com`, and DNS resolves it to the load balancer's public IP or CNAME (e.g., an AWS ALB DNS endpoint).
2. **Listener receives traffic:** The load balancer listens on a configured port and protocol (such as TCP 443 for HTTPS or TCP 80 for HTTP).
3. **TLS termination & rule evaluation (for Layer 7):** If using HTTPS on an Application Load Balancer, it decrypts the TLS certificate, inspects the HTTP host/path headers, and selects a matching **target group** (a logical group of backend servers).
4. **Target selection & health filtering:** Using a routing algorithm (such as Round Robin or Least Outstanding Requests), it picks only targets marked **healthy** by recent health checks.
5. **Connection forwarding & response:** It forwards the request to the chosen backend's private IP and port, waits for the response, and relays that response back to the client.
6. **Connection draining (deregistration delay):** When a server is marked for removal during scaling or deployment, the load balancer stops sending *new* requests to it while letting *in-flight* requests finish cleanly.

### 4. Real-world example
Think of a busy airport security checkpoint. Instead of every passenger walking straight to a single officer's booth (which creates huge lines or stops completely if that officer takes a break), an airport staff member stands at the front of the queue and directs passengers to whichever open lane has an available scanner. If lane 3 closes for maintenance, passengers already inside lane 3 finish screening, while new passengers are routed only to lanes 1, 2, and 4—no one notices a disruption.

### 5. Technical example
In a standard AWS VPC production setup, an **Application Load Balancer (ALB)** sits in public subnets and routes traffic to Ubuntu EC2 instances running Nginx or Docker containers in private subnets.

```text
Internet Client (Browser / curl)
        |  HTTPS (443)
        v
+---------------------------------------+
|  AWS ALB (Public Subnets)             |
|  - TLS Termination                    |
|  - Rule: /api/* -> API Target Group   |
|  - Rule: /*     -> Web Target Group   |
+---------------------------------------+
     |                         |
     | HTTP (8080)             | HTTP (80)
     v                         v
+-------------------+   +-------------------+
| EC2 / Pod (Blue)  |   | EC2 / Pod (Green) |  (Private Subnets)
| 10.0.10.12        |   | 10.0.11.25        |
| Health: /healthz  |   | Health: /healthz  |
+-------------------+   +-------------------+
```

**Testing health checks and load distribution from your Ubuntu EC2 jump host (or local Linux terminal):**

First, inspect the load-balanced endpoint headers (`sudo` is **not** needed):

```bash
curl -i http://my-app-alb-123456.us-east-1.elb.amazonaws.com/healthz
```

**Sample Output (illustrative):**
```text
HTTP/1.1 200 OK
Date: Sat, 13 Dec 2026 04:00:12 GMT
Content-Type: application/json
Connection: keep-alive
X-Served-By: web-server-01

{"status":"healthy","version":"v1.4.2"}
```

**What this tells you:**
- `HTTP/1.1 200 OK`: The ALB reached a healthy target and forwarded its response. (If all targets fail health checks, an AWS ALB returns `503 Service Temporarily Unavailable` or `502 Bad Gateway` if a backend drops the connection.)
- `X-Served-By: web-server-01`: A custom response header (often set in Nginx or your app) that confirms which backend handled this request; running `curl` again should alternate to `web-server-02` under Round Robin.

If you run **Nginx** locally on Ubuntu as a reverse-proxy load balancer before deploying to AWS, check its upstream configuration (`sudo` is needed only when reloading systemd/Nginx):

```bash
sudo nginx -t
```

**Sample Output (illustrative):**
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Then reload without dropping active connections (`sudo` required):

```bash
sudo systemctl reload nginx
```

### 6. Important points

#### AWS ALB vs. NLB Comparison
| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) |
| :--- | :--- | :--- |
| **OSI Layer** | **Layer 7** (Application: HTTP, HTTPS, gRPC, WebSockets) | **Layer 4** (Transport: TCP, UDP, TLS passthrough) |
| **Routing Intelligence** | Hostname (`api.site.com`), URL path (`/v2/`), HTTP headers, query strings | IP address and port only (no HTTP header inspection) |
| **IP Addressing** | Dynamic IPs behind a DNS CNAME (changes as ALB scales) | Static IP per Availability Zone (supports Elastic IPs) |
| **Latency & Throughput** | Low latency; built for web apps and microservices | Ultra-low latency; handles millions of requests/sec and sudden spikes |
| **Client IP Visibility** | Passed via `X-Forwarded-For` HTTP header | Preserved natively at TCP level (when target is Instance ID) |
| **Best Use Case** | REST APIs, Kubernetes Ingress, microservices, path-based routing | Gaming, IoT, raw TCP/UDP protocols, private VPC endpoints (PrivateLink), static IP allowlisting |

#### Key Operational Concepts
- **Health Checks vs. Readiness Probes:** Load balancers ping a health endpoint (e.g., `GET /healthz`). Ensure the endpoint checks real dependencies only when appropriate—if a database blip causes every server to fail health checks simultaneously, the load balancer will take your *entire* fleet offline.
- **Sticky Sessions (Session Affinity):** Forces a user to hit the same backend using cookies. Avoid this in cloud-native DevOps; store sessions in Redis or JWTs so any instance can serve any request.
- **Deregistration Delay (Connection Draining):** AWS defaults to 300 seconds; in fast CI/CD pipelines, engineers often tune this down (e.g., 15–30 seconds) so deployments finish faster while still letting active HTTP requests complete.
- **Cross-Zone Load Balancing:** Distributes traffic evenly across targets in *all* Availability Zones (enabled by default on ALB, optional on NLB).

### 7. DevOps relevance
- **Kubernetes (`Service` vs. `Ingress`):**
  - `Service` of type `LoadBalancer`: Tells the cloud controller (e.g., AWS Load Balancer Controller) to provision a Layer 4 **NLB** (or Classic LB) dedicated to that single Kubernetes Service. Expensive if created for every microservice.
  - `Ingress`: A Layer 7 routing resource backed by an Ingress Controller (such as AWS ALB Ingress Controller or NGINX Ingress Controller). It provisions **one shared ALB** that routes traffic to dozens of internal `ClusterIP` Services by hostname or URL path (`api.example.com` vs. `app.example.com`).
- **Zero-Downtime Rolling Deployments:**
  - In ECS, Auto Scaling Groups, or Kubernetes `Deployment`, new containers/pods must pass their **readiness probe / ALB health check** *before* old instances are placed into **draining** state and terminated. This guarantees zero dropped HTTP requests.
- **Blue-Green Deployments via CI/CD (GitHub Actions / Terraform):**
  - Keep **Blue** (`v1` target group) serving 100% of production traffic while deploying **Green** (`v2` target group) alongside it.
  - Run automated smoke tests against Green using a test listener (e.g., port 8443) or header rule (`X-Canary: true`).
  - Switch the ALB weighted target group rule from `Blue: 100% / Green: 0%` to `Blue: 0% / Green: 100%` (or shift 10% → 50% → 100% for **Canary releases**). Rollback is an instant weight reversal.

### 8. Quick revision
- **ALB = Layer 7 (HTTP/HTTPS/gRPC)** for smart path/host routing and TLS termination; **NLB = Layer 4 (TCP/UDP)** for ultra-low latency, static IPs, and non-HTTP traffic.
- **Health checks + connection draining** are what enable zero-downtime scaling and rolling updates without dropping active user requests.
- In **Kubernetes**, `type: LoadBalancer` typically provisions one Layer 4 NLB per service, while **Ingress** uses a single Layer 7 ALB (or NGINX proxy) to route to many services.
- **Blue-Green deployments** use two target groups behind one load balancer listener, allowing instant traffic cutover and instant rollback by changing listener weights.
- Avoid **sticky sessions** in modern DevOps architectures so any healthy container or EC2 instance can handle any request seamlessly.
