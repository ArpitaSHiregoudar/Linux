# Ingress and Egress in Kubernetes

### 1. What is it?
In Kubernetes, **Ingress** and **Egress** describe the direction of network traffic: **Ingress** is incoming traffic entering a cluster or a **Pod** (the smallest deployable unit in Kubernetes), while **Egress** is outgoing traffic leaving a cluster or a Pod.
At the HTTP/HTTPS layer (Layer 7), a Kubernetes **Ingress** resource is an API object that defines routing rules (by hostname or URL path), and an **Ingress Controller** (such as **Nginx Ingress Controller**) is the actual reverse-proxy software that reads those rules and forwards external requests to internal Services.
At the Pod firewall layer (Layer 3/4), a **NetworkPolicy** uses `ingress` and `egress` rules to control which Pods, **Namespaces** (logical cluster partitions), or IP ranges are allowed to talk to each other.

---

### 2. Why is it needed?
* **Single Entry Point Instead of Many Load Balancers:** Without an Ingress, exposing 10 microservices via `LoadBalancer` Services on AWS would create 10 separate AWS Load Balancers, increasing cloud costs and public IP usage.
* **Host and Path-Based Routing:** Lets one public IP/domain route `api.example.com` to one Service and `example.com/shop` to another, plus terminate TLS/SSL certificates in one place.
* **Zero-Trust Pod Security (Least Privilege):** By default in Kubernetes, *every Pod can talk to every other Pod* and reach the outside internet. A compromised frontend Pod could directly scan or attack your database Pod.
* **Controlled Outbound (Egress) Access:** NetworkPolicy egress rules prevent Pods from making unauthorized outbound connections (e.g., blocking data exfiltration or limiting external API calls to approved IPs/ports).

---

### 3. How does it work?

**Part A: HTTP/HTTPS Ingress (Nginx Ingress Controller)**
1. A user sends an HTTPS request (e.g., `https://app.example.com/orders`) that hits an AWS Load Balancer or NodePort, which forwards it to the **Nginx Ingress Controller** Pod.
2. The Nginx Ingress Controller watches the Kubernetes API for **Ingress** manifests and dynamically updates its internal `nginx.conf` routing table.
3. Nginx inspects the request's `Host` header (`app.example.com`) and URL path (`/orders`), terminates TLS if configured, and matches an Ingress rule.
4. Nginx forwards the request directly to the target backend **Pod IPs** (looked up via the Service's **Endpoints** / **EndpointSlice**, bypassing `kube-proxy` extra hops).

**Part B: Pod-Level Ingress & Egress (`NetworkPolicy`)**
1. You apply a `NetworkPolicy` YAML targeting specific Pods using `podSelector` labels (e.g., `app: postgres`).
2. The cluster's **CNI (Container Network Interface)** plugin (like Calico or Cilium — note that default `kubenet`/flannel without a policy engine ignores NetworkPolicies) reads the policy.
3. The CNI configures Linux kernel firewall rules (`iptables`, `nftables`, or `eBPF`) on each worker node.
4. Once a Pod is selected by a `NetworkPolicy` for `Ingress` or `Egress`, it switches to **default-deny** for that direction: only traffic matching the explicit `from` (ingress) or `to` (egress) rules is permitted.

---

### 4. Real-world example
Think of an **office building**:
* **Ingress Controller (Nginx)** is the **front-desk receptionist**. Visitors arrive at one main street address (`example.com`). Based on who they ask for (`Host`) or which department they need (`/billing` vs `/support`), the receptionist sends them to the right internal team.
* **NetworkPolicy (Ingress & Egress)** is the **keycard badge system** inside the building. Even after entering the building, an intern badge (frontend Pod) cannot open the Finance Vault door (database Pod **ingress**), and employees cannot carry company laptops out through restricted exits to unapproved external sites (**egress**).

---

### 5. Technical example

Consider a Kubernetes cluster running on **Ubuntu Linux EC2 instances** inside an **AWS VPC**, accessed via SSH from your Windows laptop.

```text
Internet / Windows Laptop
         |
         v  HTTPS (app.example.com/api  or  admin.example.com)
[ AWS NLB / EC2 Public IP ]
         |
         v
[ Nginx Ingress Controller Pod ]  <-- Reads Ingress rules (Host & Path)
    |                       |
    | /api                  | admin.example.com
    v                       v
[ api-svc ]             [ admin-svc ]
    |
    v
[ api-pod ]  ---(Egress allowed on TCP 5432)--->  [ db-pod (NetworkPolicy) ]
                                                        ^
                                                        | (Blocked: no matching rule)
[ untrusted-pod ]  --------------- X -------------------+
```

#### Step 1: Host & Path Routing with Nginx Ingress (`ingress.yaml`)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: prod
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-svc
                port:
                  number: 8080
```

#### Step 2: Restrict Database Ingress and API Egress (`networkpolicy.yaml`)
This policy ensures `db` Pods only accept TCP `5432` from `api` Pods, and `api` Pods can only send egress traffic to `db` Pods (`5432`) and DNS (`53`).

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-ingress-policy
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress-policy
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: db
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

#### Step 3: Verify on Ubuntu EC2 via SSH
*(Note: `kubectl` and `curl` do not require `sudo` when using your user's `~/.kube/config`.)*

```bash
kubectl apply -f ingress.yaml -f networkpolicy.yaml
kubectl get ingress,networkpolicy -n prod
```

**Sample Output (illustrative):**
```text
NAME                                    CLASS   HOSTS                             ADDRESS          PORTS   AGE
ingress.networking.k8s.io/app-ingress   nginx   app.example.com,admin.example.com 54.210.12.88     80      2m

NAME                                                POD-SELECTOR   AGE
networkpolicy.networking.k8s.io/db-ingress-policy   app=db         2m
networkpolicy.networking.k8s.io/api-egress-policy   app=api        2m
```

**Output explanation:**
* `CLASS: nginx`: Confirms the Nginx Ingress Controller owns this Ingress resource.
* `ADDRESS: 54.210.12.88`: The external LoadBalancer/Node IP where DNS A-records for `app.example.com` and `admin.example.com` should point.
* `POD-SELECTOR: app=db`: Shows which Pods are now protected by the NetworkPolicy.

Test host-header routing from your terminal without modifying DNS:
```bash
curl -H "Host: app.example.com" http://54.210.12.88/api/health
```

**Sample Output (illustrative):**
```text
{"status":"ok","service":"api-svc"}
```

---

### 6. Important points
* **Ingress resource != Ingress Controller:** Applying an `Ingress` YAML does nothing unless an **Ingress Controller** (e.g., `ingress-nginx`, Traefik, AWS ALB Controller) is running in the cluster.
* **`pathType` matters:** `Exact` matches the exact URL path (`/api`), while `Prefix` matches the prefix path (`/api` matches `/api/v1`, `/api/users`).
* **DNS (`UDP/TCP 53`) in Egress Policies:** If you apply an `Egress` NetworkPolicy without allowing port `53` to `kube-system` (CoreDNS), your Pod will fail to resolve service names like `db-svc` or external domains!
* **Additive & Namespaced:** NetworkPolicies are **namespace-scoped** and **additive** (union of allowed rules; there is no explicit "deny" rule).
* **AWS Security Groups vs. NetworkPolicy:** AWS Security Groups filter traffic at the **EC2 node / ENI** level; Kubernetes NetworkPolicy filters traffic at the **Pod** level.

| Feature | Kubernetes `Ingress` (Nginx) | Kubernetes `NetworkPolicy` |
| :--- | :--- | :--- |
| **OSI Layer** | Layer 7 (HTTP / HTTPS) | Layer 3 / Layer 4 (IP / TCP / UDP) |
| **Primary Job** | Route external traffic by Host/Path & TLS | Firewall Pod-to-Pod & Pod-to-External traffic |
| **Traffic Direction** | North-South (External -> Cluster) | East-West (Pod <-> Pod) & Egress |
| **Enforced By** | Ingress Controller Pod (Nginx) | CNI Plugin (Calico, Cilium, etc.) |

---

### 7. DevOps relevance
* **Kubernetes & Microservices:** Standard pattern for exposing multiple APIs/frontends behind one TLS-terminated endpoint while enforcing zero-trust isolation between `frontend`, `backend`, and `database` tiers.
* **AWS (EKS & VPC):** In EKS, Nginx Ingress typically sits behind an AWS Network Load Balancer (NLB), while AWS VPC Security Groups control node/NLB access and CNI/Calico enforces Pod NetworkPolicies.
* **Linux Administration:** Under the hood, Nginx runs as a Linux process handling sockets/epoll, and NetworkPolicies translate directly into Linux `iptables` chains or `eBPF` maps on each worker node.
* **CI/CD (GitHub Actions):** Pipelines validate Ingress/NetworkPolicy manifests (using `kubeconform` or `helm lint`) before deploying, and smoke-test endpoints with `curl -H "Host: ..."` in staging.

---

### 8. Quick revision
* **Ingress (L7)** routes external HTTP/HTTPS traffic into cluster Services using **Host** and **Path** rules, executed by an **Ingress Controller** (like Nginx).
* **Ingress & Egress (`NetworkPolicy`, L3/L4)** act as a Pod-level firewall; once a Pod is selected, unmatched traffic in that policy direction is **denied by default**.
* Always allow **DNS (port 53 to CoreDNS in `kube-system`)** when writing restrictive `Egress` NetworkPolicies.
* A CNI plugin that supports NetworkPolicies (e.g., **Calico** or **Cilium**) is required—otherwise policies exist in the API but are not enforced on Linux nodes.
