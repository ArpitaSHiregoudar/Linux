# Kubernetes Networking

### 1. What is it?
Kubernetes networking is the system that lets every **Pod** (the smallest deployable unit in Kubernetes, containing one or more containers) communicate with other Pods, nodes, and external users without manual port mapping. It enforces a **flat network model** where every Pod gets its own unique IP address, and Pods can talk to each other directly across different servers using those IPs without **NAT** (Network Address Translation, which rewrites IP addresses in transit). **CNI plugins** (Container Network Interface plugins—add-on networking drivers like Calico, Cilium, or Flannel) implement this connectivity on every cluster node.

---

### 2. Why is it needed?
- **No port conflicts on a shared server:** In plain Docker, two containers on the same host cannot both bind to port `80` on the host IP without mapping different host ports (like `8081:80` and `8082:80`). Giving every Pod its own IP lets each Pod bind to any port (`80`, `8080`, `5432`) cleanly.
- **Seamless multi-node communication:** A cluster spans multiple servers (**nodes**). Containers on Node A need a reliable way to reach containers on Node B using Pod IPs, without knowing which physical or cloud VM hosts them.
- **No NAT complexity between Pods:** Traditional NAT breaks applications that embed or inspect IP addresses (such as service discovery, clustering, or logging). A flat network ensures the source IP a Pod sees is the real Pod IP of the sender.
- **Dynamic Pod lifecycle:** Pods are ephemeral—they get destroyed and recreated with new IPs during scaling or updates. Kubernetes networking pairs Pod IPs with stable virtual IPs (**Services**) and internal **DNS** so apps don't break when Pods move.

---

### 3. How does it work?
1. **Cluster Pod CIDR allocation:** The cluster assigns a non-overlapping private IP range (called a **Pod CIDR**, e.g., `10.244.0.0/16`) across the cluster, and slices a smaller subnet for each node (e.g., `10.244.1.0/24` on Node 1, `10.244.2.0/24` on Node 2).
2. **Pod creation & network namespace:** When Kubernetes schedules a Pod on a node, the container runtime creates an isolated Linux **network namespace** (an independent network stack with its own interfaces and routing table) shared by all containers inside that Pod.
3. **CNI plugin attaches the Pod:** The `kubelet` (the node agent) calls the configured **CNI plugin**. The plugin creates a **veth pair** (virtual Ethernet cable with two ends): one end (`eth0`) goes inside the Pod's namespace, and the other end (`veth...`) stays in the node's root namespace, usually attached to a Linux bridge or routed directly.
4. **Pod IP assignment:** The CNI plugin assigns a unique IP from that node's Pod subnet to the Pod's `eth0` and configures a default route inside the Pod so outbound traffic leaves toward the node.
5. **Same-node Pod-to-Pod traffic:** If Pod A (`10.244.1.10`) talks to Pod B (`10.244.1.11`) on the same node, the Linux kernel forwards packets directly between their `veth` interfaces via the node's bridge or routing table—never leaving the host.
6. **Cross-node Pod-to-Pod traffic:** If Pod A (`10.244.1.10` on Node 1) talks to Pod C (`10.244.2.15` on Node 2), Node 1's CNI routing rules see `10.244.2.0/24` lives on Node 2. Depending on the CNI mode, Node 1 either **encapsulates** the packet inside a node-to-node packet (overlay like VXLAN/Geneve) or **routes** it directly over the underlying VPC network (native routing). Node 2 receives it, strips any encapsulation, and delivers it to Pod C's `veth`.

---

### 4. Real-world example
Think of a large **corporate campus with multiple office buildings** connected by internal shuttles:
- Every employee's desk phone gets a **unique direct extension** (Pod IP) instead of sharing one building switchboard with extension prefixes (host port mapping).
- Calling someone in the **same building** (same-node Pod-to-Pod) goes straight through that building's internal phone wiring (Linux bridge / kernel routing).
- Calling someone in **another building** (cross-node Pod-to-Pod) requires no outside phone number or reception desk translation (no NAT)—you dial their 4-digit extension directly, and the campus phone system (**CNI plugin**) automatically routes the call across the inter-building fiber link to their exact desk.

---

### 5. Technical example
Consider a two-node Kubernetes cluster running on **Ubuntu Linux EC2 instances** inside an **AWS VPC** (`172.31.0.0/16`), using a CNI plugin with cluster Pod CIDR `10.244.0.0/16`:

#### ASCII Diagram: Pod-to-Pod Networking Across Nodes

```text
  EC2 Node 1 (VPC IP: 172.31.10.11)            EC2 Node 2 (VPC IP: 172.31.20.22)
  Pod Subnet: 10.244.1.0/24                    Pod Subnet: 10.244.2.0/24
 +----------------------------------+         +----------------------------------+
 |  +-------------+                 |         |                 +-------------+  |
 |  |  Pod A      |                 |         |                 |  Pod C      |  |
 |  |  (Nginx)    |                 |         |                 |  (API)      |  |
 |  | eth0:       |                 |         |                 | eth0:       |  |
 |  | 10.244.1.10 |                 |         |                 | 10.244.2.15 |  |
 |  +------+------+                 |         |                 +------+------+  |
 |         | veth pair              |         |              veth pair |         |
 |  +------+------+                 |         |                 +------+------+  |
 |  | cni0 /      |  Routing/CNI    |         |    Routing/CNI  | cni0 /      |  |
 |  | Linux Route |  (10.244.2.0/24 |         | (10.244.1.0/24  | Linux Route |  |
 |  | Table       |   -> Node 2)    |         |  -> Node 1)     | Table       |  |
 |  +------+------+                 |         |                 +------+------+  |
 |         |                        |         |                        |         |
 |     eth0 (172.31.10.11)          |         |          eth0 (172.31.20.22)     |
 +---------+------------------------+         +------------------------+---------+
           |                                                           |
           +============ AWS VPC Network (VXLAN / Direct Route) =======+
```

#### Inspecting Pod IPs, CNI Routes, and Testing Connectivity

1. **Check Pod IPs and which node each Pod runs on** (normal user with `kubectl` access, no `sudo` needed):
```bash
kubectl get pods -o wide
```
**Sample Output (illustrative):**
```text
NAME           READY   STATUS    RESTARTS   AGE   IP            NODE
nginx-web      1/1     Running   0          5m    10.244.1.10   ip-172-31-10-11
api-backend    1/1     Running   0          5m    10.244.2.15   ip-172-31-20-22
```
- `IP`: Each Pod has a distinct IP from its host node's Pod subnet (`10.244.1.x` vs `10.244.2.x`).
- `NODE`: Shows the two Pods live on different EC2 nodes.

2. **Check the CNI interfaces and routes on Node 1** (`ip` read commands do not require `sudo`, though inspecting container namespaces or `iptables` does):
```bash
ip addr show type veth
ip route show 10.244.0.0/16
```
**Sample Output (illustrative):**
```text
7: veth4a9c2e1@if3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP
    link/ether 8a:3b:1c:4d:5e:6f brd ff:ff:ff:ff:ff:ff

10.244.1.0/24 dev cni0 proto kernel scope link src 10.244.1.1
10.244.2.0/24 via 10.244.2.0 dev flannel.1 onlink
```
- `veth4a9c2e1@if3`: The host-side end of Pod A's virtual cable. Notice `mtu 1450` (smaller than standard `1500` to leave 50 bytes for VXLAN overlay headers).
- `10.244.1.0/24 dev cni0`: Local Pods on Node 1 are reached directly through the `cni0` bridge.
- `10.244.2.0/24 via ... dev flannel.1`: Traffic for Node 2's Pods is routed into the `flannel.1` VXLAN tunnel interface, which wraps the packet and sends it to `172.31.20.22` over the AWS VPC.

3. **Test cross-node Pod-to-Pod reachability directly from Pod A** (no `sudo` needed):
```bash
kubectl exec -it nginx-web -- curl -s -o /dev/null -w "%{http_code}\n" http://10.244.2.15:8080/health
```
**Sample Output (illustrative):**
```text
200
```
- Pod A reaches Pod C directly on port `8080` using Pod C's IP (`10.244.2.15`), with no port mapping and no NAT.

---

### 6. Important points
- **Kubernetes mandates 4 core networking rules:**
  1. Every Pod gets its own IP.
  2. All Pods can communicate with all other Pods without NAT (on both same and different nodes).
  3. All nodes can communicate with all Pods without NAT.
  4. The IP a Pod sees for itself is the same IP others see for it.
- **Containers inside the same Pod share one IP:** Two containers in one Pod (e.g., app + log sidecar) share the same network namespace, so they talk to each other over `localhost` (`127.0.0.1`) and cannot bind to the same port.
- **Pod IPs are ephemeral, Services are stable:** Never hardcode Pod IPs in configs. Use a Kubernetes **Service** (ClusterIP + CoreDNS) to load-balance across Pod IPs automatically.
- **CNI plugin comparison:**

| CNI Plugin | Data Plane / Mode | Key Features | Common Use Case |
| :--- | :--- | :--- | :--- |
| **Flannel** | VXLAN overlay (or host-gw) | Very simple, lightweight, no NetworkPolicy | Small clusters, learning, basic labs |
| **Calico** | BGP routing or VXLAN / IP-in-IP | Mature L3 routing, rich **NetworkPolicies** | Production on-prem & multi-cloud |
| **Cilium** | **eBPF** (in-kernel routing/filtering) | High performance, L7 policies, Hubble observability | Modern high-scale production clusters |
| **AWS VPC CNI** | Native VPC ENIs (no overlay) | Pods get real AWS VPC IPs, near-native speed | **Amazon EKS** clusters |

- **MTU matters in overlays:** Overlay CNI plugins (VXLAN/Geneve) add encapsulation headers (~50 bytes). If the Pod MTU is not lowered (e.g., `1450` or `8951` on AWS jumbo frames), large packets drop or fragment silently.

---

### 7. DevOps relevance
- **AWS & Cloud VPC Planning (EKS):** With **AWS VPC CNI**, Pods consume real IP addresses from your VPC subnets (`172.31.x.x`). DevOps engineers must size VPC CIDR blocks carefully so clusters don't run out of IPs during autoscaling, and check Security Groups / NACLs for node-to-node traffic (e.g., UDP `8472` for VXLAN or BGP TCP `179` for Calico).
- **Linux Administration & Troubleshooting:** Debugging broken Pod connectivity relies on core Linux networking tools—checking `ip route`, `ip link`, `iptables`/`nftables` rules, `tcpdump` on `veth` or `eth0` interfaces, and `ss -tulpn` inside nodes or debug Pods.
- **Kubernetes Security (Zero Trust):** By default, Kubernetes' flat network allows **every Pod to talk to every other Pod** across namespaces. DevOps teams use CNI-enforced **NetworkPolicies** (firewall rules at Pod level) to restrict database Pods so only backend API Pods can reach port `5432`.
- **Docker vs. Kubernetes Mindset:** Docker on a single host defaults to host-local bridge IPs (`172.17.0.x`) and `-p` port publishing; Kubernetes replaces manual `-p` mapping with cluster-wide Pod IPs + Services + Ingress/Gateway API.

---

### 8. Quick revision
- **Flat Network Model:** Every Pod has a unique cluster-wide IP, and Pods on any node communicate directly with each other **without NAT**.
- **Shared Pod Namespace:** Containers inside the *same* Pod share one IP and communicate via `localhost`, while separate Pods get separate IPs.
- **CNI Plugins:** Plug-and-play Linux networking drivers (Flannel, Calico, Cilium, AWS VPC CNI) that create `veth` pairs, assign Pod IPs, and route traffic across nodes.
- **Cross-Node Delivery:** Traffic moves from Pod `eth0` -> `veth` -> host bridge/routing table -> either an **overlay tunnel** (VXLAN) or **native routing** (BGP / AWS VPC) to reach the destination node and target Pod.
- **Security Note:** A flat network means open Pod-to-Pod access by default—use **NetworkPolicies** (enforced by a capable CNI like Calico or Cilium) to lock down traffic.
