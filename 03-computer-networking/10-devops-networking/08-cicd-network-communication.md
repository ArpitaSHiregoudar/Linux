# CI/CD Network Communication

### 1. What is it?
CI/CD network communication is how automation pipelines exchange triggers, build logs, and deployment commands with your servers and clusters over a network. A **webhook** (an automated HTTP POST notification sent when an event like `git push` occurs) starts the pipeline, and a **runner** (the compute machine executing pipeline jobs) connects to targets like AWS EC2 or EKS over **SSH** or **HTTPS**—either from the public internet or from inside a **private VPC** (an isolated virtual network with no direct inbound internet access).

---

### 2. Why is it needed?
- **Automated pipeline triggers:** Webhooks push event notifications immediately instead of wasting resources polling Git repositories every few seconds.
- **Reaching target infrastructure:** Runners must cross firewalls, NAT gateways, and cloud boundaries to deploy code to EC2 instances or update Kubernetes workloads on EKS.
- **Protecting private workloads:** Production EC2 instances and private EKS control planes should not expose SSH (port `22`) or Kubernetes APIs (port `443`) to `0.0.0.0/0` on the public internet.
- **Avoiding brittle IP allowlists:** Cloud-hosted runners rotate through large, changing public IP pools, making static firewall rules hard to maintain safely.

---

### 3. How does it work?
1. **Trigger (Webhook):** A developer pushes code to GitHub. GitHub fires a signed HTTPS `POST` webhook payload (to an external CI server like Jenkins, or internally to GitHub Actions).
2. **Job pickup:**
   - **GitHub-hosted runner:** GitHub spins up an ephemeral VM in its own cloud network.
   - **Self-hosted runner (in private VPC):** An agent running on your private EC2 instance polls GitHub over **outbound HTTPS (`443`)** via a NAT Gateway and picks up the queued job.
3. **Target connection:**
   - The **GitHub-hosted runner** reaches public EC2/EKS endpoints over **SSH (`22`)** or **HTTPS (`443`)** through your Security Groups.
   - The **self-hosted runner** connects directly to private EC2 instances or private EKS API endpoints using **internal VPC private IPs** (`10.x.x.x`), never leaving the AWS network.
4. **Execution & status callback:** The runner executes deployment commands (`ssh`, `docker push`, `kubectl apply`) and streams logs and pass/fail status back to GitHub over outbound HTTPS (`443`).

---

### 4. Real-world example
Think of a high-security office building (**private VPC**) where outsiders are not allowed past the lobby:
- A **GitHub-hosted runner** is an external courier. To deliver a package, the building must open a specific visitor gate (public Security Group rule on port `22` or `443`) and check the courier's badge (SSH key or OIDC token) at the door.
- A **self-hosted runner** is an internal mailroom clerk who already works inside the building. No outside door ever needs to open—the clerk simply checks the central dispatch desk via a one-way outgoing call (**outbound HTTPS `443`**) and walks the package directly to internal offices (**private EC2 / EKS**).

---

### 5. Technical example
#### Architecture: GitHub-Hosted vs. Self-Hosted Runner in a Private VPC

```text
Option A: GitHub-Hosted Runner (Public -> Target)
+-----------------+    HTTPS (443)     +-----------------------+
|   GitHub.com    | -----------------> | GitHub-Hosted Runner  |
|  (Webhook/API)  |                    |  (Public Cloud IP)    |
+-----------------+                    +-----------+-----------+
                                                   | SSH (22) or HTTPS (443)
                                                   v (Requires Public Endpoint / SG Rule)
                                       +-----------------------+
                                       | AWS EC2 / Public EKS  |
                                       +-----------------------+

Option B: Self-Hosted Runner inside Private VPC (Recommended for Private Targets)
+-----------------+   Outbound HTTPS (443) via NAT GW    +-------------------------+
|   GitHub.com    | <=================================== | Self-Hosted Runner EC2  |
|  (Job Queue)    |   (No inbound ports needed!)         | Private Subnet 10.0.2.15|
+-----------------+                                      +------------+------------+
                                                                      | Internal VPC Traffic
                                                         SSH (22)     |     HTTPS (443)
                                                    +-----------------+-----------------+
                                                    v                                   v
                                        +-----------------------+           +-----------------------+
                                        | Private App EC2       |           | Private EKS API       |
                                        | 10.0.2.40 (No Pub IP) |           | (VPC Private DNS)     |
                                        +-----------------------+           +-----------------------+
```

#### Step 1: Verify outbound HTTPS connectivity from an Ubuntu EC2 self-hosted runner
No `sudo` is needed for basic network checks:

```bash
curl -I https://api.github.com
```

**Sample Output (Illustrative):**
```text
HTTP/2 200
server: GitHub.com
content-type: application/json; charset=utf-8
x-ratelimit-limit: 60
```
- `HTTP/2 200`: Confirms the private subnet's route table and NAT Gateway allow outbound TCP `443` and TLS handshake to GitHub.

#### Step 2: Check the self-hosted runner service and open listening ports
Use `sudo` when inspecting system services or process ownership of sockets:

```bash
sudo systemctl status actions.runner.* --no-pager
sudo ss -tlnp
```

**Sample Output (Illustrative):**
```text
● actions.runner.myorg-myapp.vpc-runner-01.service - GitHub Actions Runner
     Loaded: loaded (/etc/systemd/system/actions.runner.myorg-myapp.vpc-runner-01.service; enabled)
     Active: active (running) since Sun 2026-12-13 03:40:12 UTC; 25min ago

State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
LISTEN  0       128     0.0.0.0:22           0.0.0.0:*          users:(("sshd",pid=1142,fd=3))
```
- `active (running)`: The runner agent is alive and maintaining its outbound HTTPS long-poll connection to GitHub (so it does **not** need an inbound listening port of its own).
- `LISTEN ... 0.0.0.0:22`: Only `sshd` is listening, and in a private subnet its AWS Security Group only accepts port `22` from internal VPC CIDRs or a bastion/SSM path—never from the internet.

#### Step 3: Minimal GitHub Actions workflow targeting a private VPC runner
```yaml
jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - name: Deploy to private EC2 over internal SSH
        run: |
          ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=yes ubuntu@10.0.2.40 "docker compose up -d"
      - name: Update private EKS workload over internal HTTPS
        run: |
          aws eks update-kubeconfig --region us-east-1 --name prod-private-eks
          kubectl apply -f k8s/deployment.yaml
```
*(In production, store deploy keys in GitHub Secrets or use AWS IAM OIDC / AWS SSM instead of static credentials.)*

---

### 6. Important points

| Feature | GitHub-Hosted Runner | Self-Hosted Runner (Private VPC) |
| :--- | :--- | :--- |
| **Network location** | GitHub's public cloud | Inside your own AWS VPC subnet |
| **How jobs start** | GitHub provisions VM directly | Runner polls GitHub over outbound `443` |
| **Inbound firewall on target** | Must allow runner public IPs (or use SSM/OIDC) | Only allow internal VPC Security Group traffic |
| **Access to private EC2/EKS** | No direct access without VPN/Bastion/SSM | Direct access via private IPs (`10.x.x.x`) |
| **Maintenance** | Fully managed & ephemeral | You patch OS, runner agent, and disk cleanup |

- **Webhooks need verification:** When receiving webhooks (e.g., on Jenkins or an API gateway), always verify the `X-Hub-Signature-256` HMAC header so attackers cannot trigger fake builds.
- **Never open SSH (`22`) to `0.0.0.0/0`:** GitHub-hosted runner IPs change frequently. If you cannot use a self-hosted runner, prefer **AWS Systems Manager (SSM) Session Manager** or **AWS IAM OIDC** over opening port `22` to the world.
- **No inbound ports for self-hosted runners:** Because the runner initiates an **outbound** TLS connection to GitHub (`443`), your VPC Security Group can block **all** inbound traffic to the runner itself.
- **Verify identity on both protocols:** Always validate SSH host keys (`known_hosts`) to prevent man-in-the-middle attacks, and use valid TLS certificates for HTTPS/EKS API calls.

---

### 7. DevOps relevance
- **Linux Administration:** Managing the `actions.runner` `systemd` unit, rotating `~/.ssh/authorized_keys`, hardening `sshd_config`, and cleaning up stale Docker/build caches on runner disks.
- **AWS:** Placing self-hosted runners in private subnets with a **NAT Gateway** (or VPC Interface Endpoints for ECR/STS/S3), chaining Security Groups (`sg-runner` -> `sg-app-ec2` on port `22`), and using **IAM Instance Profiles / OIDC** so pipelines never store static AWS access keys.
- **Docker:** Runners authenticate to Amazon ECR over HTTPS (`443`) to pull/push images; using a VPC Endpoint (`PrivateLink`) keeps large image transfers inside AWS and reduces NAT Gateway costs.
- **Kubernetes (EKS):** Keeping the EKS API server private (`endpointPrivateAccess=true`) and running `kubectl`/`helm` from an in-VPC self-hosted runner ensures cluster admin traffic never touches the public internet.
- **CI/CD Security:** Isolating dev and prod self-hosted runners into separate VPCs or subnets, and running **ephemeral** (single-use) self-hosted runners so one job cannot leave credentials behind for the next job.

---

### 8. Quick revision
- **Webhooks** use outbound HTTPS `POST` requests to trigger CI/CD pipelines immediately when repository events occur.
- **GitHub-hosted runners** live on the public internet and need public endpoints, dynamic IP handling, or AWS SSM/OIDC to reach EC2/EKS.
- **Self-hosted runners in private VPCs** pull jobs over **outbound HTTPS (`443`)**—requiring **zero inbound firewall ports**—and deploy directly to private EC2 (`22`) and private EKS (`443`).
- Prefer **OIDC / IAM roles** and **private VPC endpoints** over static AWS keys or opening `0.0.0.0/0` in Security Groups.
