# 🌐 Computer Networking for DevOps & Cloud Engineers (Beginner to Advanced)

> A structured, practical, interview-ready Computer Networking notes series built for Linux administration, AWS, Docker, Kubernetes, CI/CD, and DevSecOps.

---

## What Is Computer Networking?

Computer networking is the practice of connecting computers, servers, containers, and cloud resources so they can exchange data reliably and securely. Whether your laptop connects to an Ubuntu EC2 instance over SSH, Nginx routes traffic to a Docker container, or Kubernetes Pods discover a database, computer networking makes that communication possible.

## Why Is Networking Important for DevOps?

- **Debugging outages fast:** Most "server down" issues in production are actually DNS failures, blocked ports, wrong route tables, or misconfigured Security Groups.
- **Cloud architecture (AWS VPC):** Building secure public/private subnets, Internet Gateways, NAT Gateways, and VPC Endpoints requires solid IP/CIDR and routing fundamentals.
- **Containers & Kubernetes:** Docker bridge networks, port mapping, Kubernetes Services, Ingress, and NetworkPolicies all run on Linux networking (`veth`, `iptables`, DNS).
- **Security (DevSecOps):** Properly configuring firewalls (`ufw`), TLS/HTTPS, VPNs, reverse proxies, and least-privilege Security Groups prevents breaches.
- **CI/CD pipelines:** Automated deployments rely on SSH, webhooks, API calls, and runner-to-server connectivity.

---

## 🗺️ Complete Learning Roadmap

```text
[01 Fundamentals] ──▶ [02 OSI & TCP/IP Models] ──▶ [03 IP Addressing & Subnetting]
                                                               │
┌──────────────────────────────────────────────────────────────┘
▼
[04 Protocols] ──▶ [05 Ports & Sockets] ──▶ [06 Routing & Switching]
                                                       │
┌──────────────────────────────────────────────────────┘
▼
[07 Linux Networking] ──▶ [08 Network Security] ──▶ [09 AWS Cloud Networking]
                                                            │
┌───────────────────────────────────────────────────────────┘
▼
[10 DevOps Networking (Docker, K8s, Nginx, CI/CD)] ──▶ [11 Hands-On EC2 Labs]
```

### Recommended Learning Sequence

| Phase | Modules | Focus |
|---|---|---|
| **Phase 1: Core Foundations** | Modules 01 – 03 | Devices, OSI/TCP-IP models, IPv4/IPv6, CIDR, subnetting, MAC vs IP |
| **Phase 2: How Traffic Moves** | Modules 04 – 06 | TCP/UDP, HTTP/HTTPS, DNS, DHCP, ports, sockets, routing, NAT/PAT |
| **Phase 3: Linux & Security** | Modules 07 – 08 | `ip`, `ss`, `dig`, `curl`, Netplan, `ufw`, TLS/SSL, reverse proxy, LBs |
| **Phase 4: Cloud & DevOps** | Modules 09 – 10 | AWS VPC, Subnets, IGW, NAT GW, SG/NACL, Docker, Kubernetes, CI/CD |
| **Phase 5: Hands-On Practice** | Module 11 | 8 safe step-by-step labs on Ubuntu AWS EC2 from Windows PowerShell |

---

## 📚 Chapter Index & Progress Tracker

### 01. Networking Fundamentals
- [ ] [01. What is Computer Networking](01-networking-fundamentals/01-what-is-computer-networking.md)
- [ ] [02. Types of Networks (LAN, MAN, WAN)](01-networking-fundamentals/02-types-of-networks.md)
- [ ] [03. Network Topologies](01-networking-fundamentals/03-network-topologies.md)
- [ ] [04. Client-Server Architecture](01-networking-fundamentals/04-client-server-architecture.md)
- [ ] [05. Network Devices](01-networking-fundamentals/05-network-devices.md)
- [ ] [06. How the Internet Works](01-networking-fundamentals/06-how-internet-works.md)

### 02. Networking Models
- [ ] [01. The OSI Model](02-networking-models/01-osi-model.md)
- [ ] [02. The TCP/IP Model](02-networking-models/02-tcp-ip-model.md)
- [ ] [03. OSI Model vs TCP/IP Model](02-networking-models/03-osi-vs-tcp-ip.md)
- [ ] [04. Data Encapsulation and Decapsulation](02-networking-models/04-data-encapsulation.md)

### 03. IP Addressing
- [ ] [01. What is an IP Address?](03-ip-addressing/01-what-is-ip-address.md)
- [ ] [02. IPv4 and IPv6](03-ip-addressing/02-ipv4-and-ipv6.md)
- [ ] [03. Public IP vs Private IP](03-ip-addressing/03-public-vs-private-ip.md)
- [ ] [04. Subnet Mask](03-ip-addressing/04-subnet-mask.md)
- [ ] [05. CIDR Notation](03-ip-addressing/05-cidr-notation.md)
- [ ] [06. Subnetting Basics](03-ip-addressing/06-subnetting-basics.md)
- [ ] [07. Default Gateway](03-ip-addressing/07-default-gateway.md)
- [ ] [08. MAC Address](03-ip-addressing/08-mac-address.md)

### 04. Network Protocols
- [ ] [01. TCP (Transmission Control Protocol)](04-network-protocols/01-tcp.md)
- [ ] [02. UDP (User Datagram Protocol)](04-network-protocols/02-udp.md)
- [ ] [03. TCP vs UDP](04-network-protocols/03-tcp-vs-udp.md)
- [ ] [04. HTTP and HTTPS](04-network-protocols/04-http-and-https.md)
- [ ] [05. DNS (Domain Name System)](04-network-protocols/05-dns.md)
- [ ] [06. DHCP (Dynamic Host Configuration Protocol)](04-network-protocols/06-dhcp.md)
- [ ] [07. ICMP (Internet Control Message Protocol)](04-network-protocols/07-icmp.md)
- [ ] [08. ARP (Address Resolution Protocol)](04-network-protocols/08-arp.md)
- [ ] [09. SSH and SFTP](04-network-protocols/09-ssh-and-sftp.md)

### 05. Ports and Network Services
- [ ] [01. What Are Network Ports?](05-ports-and-network-services/01-what-are-ports.md)
- [ ] [02. Common Network Ports](05-ports-and-network-services/02-common-network-ports.md)
- [ ] [03. Listening vs Established Ports](05-ports-and-network-services/03-listening-vs-established-ports.md)
- [ ] [04. Sockets and Connections](05-ports-and-network-services/04-sockets-and-connections.md)

### 06. Routing and Switching
- [ ] [01. What is Routing?](06-routing-and-switching/01-what-is-routing.md)
- [ ] [02. Routing Tables](06-routing-and-switching/02-routing-tables.md)
- [ ] [03. Static vs Dynamic Routing](06-routing-and-switching/03-static-vs-dynamic-routing.md)
- [ ] [04. What is Switching?](06-routing-and-switching/04-what-is-switching.md)
- [ ] [05. NAT and PAT](06-routing-and-switching/05-nat-and-pat.md)

### 07. Linux Networking
- [ ] [01. Linux Network Interfaces](07-linux-networking/01-network-interfaces.md)
- [ ] [02. The ip Command (iproute2)](07-linux-networking/02-ip-command.md)
- [ ] [03. The ping Command](07-linux-networking/03-ping-command.md)
- [ ] [04. The traceroute Command](07-linux-networking/04-traceroute-command.md)
- [ ] [05. ss and netstat Commands](07-linux-networking/05-ss-and-netstat.md)
- [ ] [06. curl and wget](07-linux-networking/06-curl-and-wget.md)
- [ ] [07. nslookup and dig](07-linux-networking/07-nslookup-and-dig.md)
- [ ] [08. Hostname and /etc/hosts](07-linux-networking/08-hostname-and-hosts-file.md)
- [ ] [09. Linux Network Configuration (Netplan)](07-linux-networking/09-network-configuration.md)
- [ ] [10. Systematic Network Troubleshooting in Linux](07-linux-networking/10-network-troubleshooting.md)

### 08. Network Security
- [ ] [01. Firewalls](08-network-security/01-firewalls.md)
- [ ] [02. iptables and UFW](08-network-security/02-iptables-and-ufw.md)
- [ ] [03. TLS and SSL](08-network-security/03-tls-and-ssl.md)
- [ ] [04. VPN (Virtual Private Network)](08-network-security/04-vpn.md)
- [ ] [05. Proxy and Reverse Proxy](08-network-security/05-proxy-and-reverse-proxy.md)
- [ ] [06. Load Balancing](08-network-security/06-load-balancing.md)
- [ ] [07. Common Network Attacks & Defenses](08-network-security/07-common-network-attacks.md)

### 09. Cloud Networking (AWS)
- [ ] [01. Cloud Networking Fundamentals](09-cloud-networking/01-cloud-networking-fundamentals.md)
- [ ] [02. AWS VPC (Virtual Private Cloud)](09-cloud-networking/02-aws-vpc.md)
- [ ] [03. Public and Private Subnets](09-cloud-networking/03-public-and-private-subnets.md)
- [ ] [04. AWS Route Tables](09-cloud-networking/04-route-tables.md)
- [ ] [05. Internet Gateway (IGW)](09-cloud-networking/05-internet-gateway.md)
- [ ] [06. NAT Gateway](09-cloud-networking/06-nat-gateway.md)
- [ ] [07. AWS Security Groups](09-cloud-networking/07-security-groups.md)
- [ ] [08. Network ACLs (NACLs)](09-cloud-networking/08-network-acls.md)
- [ ] [09. VPC Peering](09-cloud-networking/09-vpc-peering.md)
- [ ] [10. VPC Endpoints (Gateway & Interface)](09-cloud-networking/10-vpc-endpoints.md)

### 10. DevOps Networking
- [ ] [01. Docker Networking](10-devops-networking/01-docker-networking.md)
- [ ] [02. Container-to-Container & External Communication](10-devops-networking/02-container-communication.md)
- [ ] [03. Kubernetes Networking](10-devops-networking/03-kubernetes-networking.md)
- [ ] [04. Kubernetes Services](10-devops-networking/04-kubernetes-services.md)
- [ ] [05. Ingress and Egress in Kubernetes](10-devops-networking/05-ingress-and-egress.md)
- [ ] [06. Nginx as a Reverse Proxy](10-devops-networking/06-nginx-and-reverse-proxy.md)
- [ ] [07. Load Balancers in DevOps](10-devops-networking/07-load-balancers.md)
- [ ] [08. CI/CD Network Communication](10-devops-networking/08-cicd-network-communication.md)

---

## 🧪 Practical Lab Checklist (Ubuntu EC2 + Windows PowerShell)

> Connect to your lab instance first:
> ```powershell
> ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
> ```

- [ ] [Lab 01: Explore Network Interfaces on Ubuntu EC2](11-practical-labs/01-explore-network-interfaces.md)
- [ ] [Lab 02: Understand IP Addressing and Routing Tables](11-practical-labs/02-understand-ip-and-routing.md)
- [ ] [Lab 03: Test DNS Resolution and /etc/hosts](11-practical-labs/03-test-dns-resolution.md)
- [ ] [Lab 04: Check Open Ports with Nginx](11-practical-labs/04-check-open-ports.md)
- [ ] [Lab 05: Configure UFW Firewall Safely on EC2](11-practical-labs/05-configure-ufw-firewall.md)
- [ ] [Lab 06: Test Client-Server Communication](11-practical-labs/06-test-client-server-communication.md)
- [ ] [Lab 07: Troubleshoot Network Connectivity Step by Step](11-practical-labs/07-troubleshoot-network-connectivity.md)
- [ ] [Lab 08: AWS VPC Hands-On Architecture Walkthrough](11-practical-labs/08-aws-vpc-hands-on.md)

---

*Remember to stop or terminate AWS EC2 instances, NAT Gateways, and Elastic IPs after labs to avoid unnecessary AWS charges.*
