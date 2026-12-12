# Kubernetes Services

### 1. What is it?
A **Kubernetes Service** is a stable network abstraction (a permanent virtual IP address and DNS name) that sits in front of a dynamic group of **Pods** (the smallest deployable units running containers in Kubernetes). Because Pods are temporary and get new IP addresses whenever they restart or scale, a Service gives clients a reliable single endpoint that automatically routes traffic to healthy matching Pods.

---

### 2. Why is it needed?
* **Pods have ephemeral (temporary) IPs:** If an Nginx Pod crashes on an Ubuntu worker node and Kubernetes recreates it, the new Pod gets a different IP address. Hardcoding Pod IPs breaks applications immediately.
* **Built-in load balancing across replicas:** When you scale a deployment to 3 backend Pods, clients need a way to split traffic across all 3 without managing IP lists manually.
* **Decouples frontend from backend:** A frontend app only needs to know a stable DNS name (like `backend-svc`) rather than tracking which node or Pod is currently running the backend.
* **Controlled external access:** Pods live on a private cluster network. Services provide safe, structured ways to expose apps inside the cluster, on node ports, or to the internet via cloud load balancers.

---

### 3. How does it work?
1. **Label Selection:** A Service uses a **selector** (key-value tags such as `app: web`) to find all running Pods with matching labels.
2. **Endpoint Tracking:** The Kubernetes control plane watches those Pods and maintains an **EndpointSlice** (or Endpoints) list containing the live IP addresses and ports of healthy, ready Pods.
3. **DNS Registration (CoreDNS):** **CoreDNS** (the cluster's internal DNS server) automatically creates a DNS record for the Service (e.g., `<service-name>.<namespace>.svc.cluster.local`) pointing to the Service's virtual IP—or directly to Pod IPs for a Headless Service.
4. **Packet Routing (`kube-proxy`):** On every Linux worker node, the **`kube-proxy`** agent watches Services and EndpointSlices, then programs Linux kernel networking rules (**`iptables`** or **IPVS** — IP Virtual Server) to intercept traffic headed to the Service IP/NodePort and forward it via **DNAT** (Destination Network Address Translation) to one of the healthy Pod IPs.
5. **Health Filtering:** If a Pod fails its readiness probe, its IP is removed from the EndpointSlice, and `kube-proxy` stops sending traffic to it.

---

### 4. Real-world example
Think of calling a **company's customer support hotline** (`1-800-SUPPORT`).
* The phone number stays the same forever (the **Service** / **ClusterIP**), and you look up "Support" in your contacts (like **CoreDNS**).
* Behind the scenes, support agents log in and log out throughout the day (like **Pods** starting and stopping).
* The automated phone switchboard (**`kube-proxy`**) keeps a live list of available agents and routes your call to whoever is free—so you never need an individual agent's personal phone number.

---

### 5. Technical example
Consider a two-node Kubernetes cluster running on **Ubuntu EC2 instances** inside an **AWS VPC**, managed via SSH from a Windows laptop. You deploy 2 **Nginx** Pods (`app: nginx`) and expose them using different Service types.

```text
Internet / Windows Laptop
        |
        v
[ AWS Network Load Balancer ]  (LoadBalancer Service -> Public IP / DNS)
        |
        v  (forwards to NodeIP:30080)
+---------------------------------------------------------------+
| Ubuntu EC2 Worker Node (AWS VPC)                              |
|                                                               |
|  NodePort (:30080) ---> [ kube-proxy (iptables / IPVS) ]      |
|                              |                                |
|  ClusterIP (10.96.45.12:80) -+---> DNAT load-balances to:      |
|                                    +--> Pod A (10.244.1.15:80)|
|                                    +--> Pod B (10.244.2.22:80)|
|                                                               |
|  CoreDNS (10.96.0.10:53) resolves:                            |
|   - nginx-svc            -> 10.96.45.12 (ClusterIP)           |
|   - nginx-headless       -> 10.244.1.15, 10.244.2.22 (Pods)   |
+---------------------------------------------------------------+
```

#### Step 1: Check Services and Endpoints (run from your laptop or EC2 jump host; no `sudo` needed for `kubectl` when `~/.kube/config` is configured)

```bash
kubectl get svc,endpointslices -l app=nginx
```

**Sample Output (illustrative):**
```text
NAME                     TYPE           CLUSTER-IP     EXTERNAL-IP                                  PORT(S)        AGE
service/nginx-internal   ClusterIP      10.96.45.12    <none>                                       80/TCP         10m
service/nginx-nodeport   NodePort       10.96.88.20    <none>                                       80:30080/TCP   8m
service/nginx-public     LoadBalancer   10.96.102.5    a1b2c3d4-1234.elb.us-east-1.amazonaws.com    80:31422/TCP   5m
service/nginx-headless   ClusterIP      None           <none>                                       80/TCP         3m

NAME                                              ADDRESSTYPE   PORTS   ENDPOINTS                   AGE
endpointslice.discovery.k8s.io/nginx-public-x7k   IPv4          80      10.244.1.15,10.244.2.22     5m
```

**Key parts explained:**
* `CLUSTER-IP`: Virtual IP reachable only inside the cluster (`10.96.45.12`). Notice `nginx-headless` has `None`—no virtual IP is allocated.
* `EXTERNAL-IP`: For `LoadBalancer`, AWS provisions an Elastic Load Balancer (NLB/ALB) hostname.
* `80:30080/TCP`: Service port `80` maps to port `30080` opened on every EC2 worker node (`NodePort`).
* `ENDPOINTS`: The actual live Pod IPs (`10.244.1.15`, `10.244.2.22`) receiving traffic.

#### Step 2: Test CoreDNS Service Discovery from a temporary Pod (no `sudo` needed)

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 -- nslookup nginx-headless.default.svc.cluster.local
```

**Sample Output (illustrative):**
```text
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      nginx-headless.default.svc.cluster.local
Address 1: 10.244.1.15 10-244-1-15.nginx-headless.default.svc.cluster.local
Address 2: 10.244.2.22 10-244-2-22.nginx-headless.default.svc.cluster.local
```

**Key parts explained:**
* `10.96.0.10`: The ClusterIP of CoreDNS inside the cluster.
* Because `nginx-headless` has `clusterIP: None`, CoreDNS returns **all Pod IPs directly** instead of a single virtual IP—useful when clients (like databases) need to connect to specific peers.

#### Step 3: Inspect `kube-proxy` NAT rules on the Ubuntu EC2 node (`sudo` required for `iptables`)

```bash
sudo iptables -t nat -L KUBE-SERVICES -n | grep 10.96.45.12
```

**Sample Output (illustrative):**
```text
KUBE-SVC-XYZ123  tcp  --  0.0.0.0/0  10.96.45.12  /* default/nginx-internal cluster IP */ tcp dpt:80
```

**Key parts explained:**
* `-t nat`: Queries the Linux kernel NAT table managed by `kube-proxy`.
* Traffic destined for `10.96.45.12:80` jumps to chain `KUBE-SVC-XYZ123`, which splits connections probabilistically across Pod IPs (`10.244.1.15` and `10.244.2.22`).

---

### 6. Important points

| Service Type | Virtual IP (`ClusterIP`)? | Reachable From | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **ClusterIP** (default) | Yes | Inside the cluster only | Internal microservices (APIs, Redis, backend-to-DB) |
| **NodePort** | Yes | Inside cluster + `<NodeIP>:<30000-32767>` | Testing, bare-metal clusters, or behind an external proxy |
| **LoadBalancer** | Yes (plus NodePort) | Internet / external network via cloud LB | Production public apps on AWS EKS, GKE, or AKS |
| **Headless** (`clusterIP: None`) | No | Inside cluster via direct Pod IPs from DNS | Stateful apps (Kafka, PostgreSQL, Cassandra clusters) |

* **Layer 4 vs. Layer 7:** Standard Kubernetes Services operate at **Layer 4 (TCP/UDP)**. For HTTP/HTTPS host or path-based routing (Layer 7), use an **Ingress** or **Gateway API** on top of a Service.
* **Port mapping distinction:**
  * `port`: Port exposed on the Service (`ClusterIP`).
  * `targetPort`: Port the container inside the Pod listens on (e.g., Nginx on `80` or Node.js on `3000`).
  * `nodePort`: Static port (`30000–32767` by default) opened on every cluster node.
* **No selector = external bridging:** A Service without a `selector` (paired with a manual `EndpointSlice` or `ExternalName`) can point Pods to an external database like AWS RDS.
* **`kube-proxy` modes:** `iptables` mode is common, while **IPVS** mode uses kernel hash tables for faster performance in large clusters with thousands of Services (some CNIs like Cilium replace `kube-proxy` using **eBPF**).

---

### 7. DevOps relevance
* **AWS EKS & VPC Networking:** Creating a `type: LoadBalancer` Service automatically triggers the AWS Load Balancer Controller (or cloud controller manager) to provision an AWS NLB/ALB and wire security groups to EC2 worker nodes.
* **Microservices & Docker Migration:** Unlike single-host Docker bridge networks where containers share one machine, Kubernetes Services + CoreDNS seamlessly route traffic across multi-node EC2 clusters.
* **Linux Troubleshooting:** When a Service fails in production, DevOps engineers check `kubectl get endpointslices` first (to verify label selectors and readiness probes), test CoreDNS resolution, and inspect `sudo iptables -t nat -L` or `ss -tulpn` on the Linux node.
* **CI/CD Pipelines (GitHub Actions):** Pipelines deploy Services alongside Deployments so zero-downtime rolling updates swap old Pod IPs for new healthy Pod IPs in EndpointSlices without breaking live traffic.

---

### 8. Quick revision
* **ClusterIP** is the default internal-only virtual IP; **NodePort** exposes `<NodeIP>:<30000-32767>` on every node; **LoadBalancer** provisions a cloud load balancer on top of NodePort.
* **Headless Services** (`clusterIP: None`) skip virtual IP allocation so **CoreDNS** returns individual Pod IPs directly (ideal for stateful clusters).
* **CoreDNS** handles service discovery (translating `<svc>.<ns>.svc.cluster.local` to IP), while **`kube-proxy`** programs Linux `iptables`/IPVS rules to load-balance packets to healthy Pod endpoints.
* If a Service returns connection refused or times out, first verify that **Service selectors match Pod labels**, **`targetPort` matches the container's listening port**, and Pods pass **readiness probes** so they appear in `EndpointSlices`.
