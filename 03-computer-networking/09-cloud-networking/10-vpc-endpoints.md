# VPC Endpoints (Gateway & Interface)

### 1. What is it?
A **VPC Endpoint** is a virtual networking component inside an AWS **VPC** (**Virtual Private Cloud**, your isolated private network in AWS) that lets your EC2 instances connect privately to AWS services like S3, DynamoDB, or ECR without using a **NAT Gateway** or **Internet Gateway (IGW)**. Traffic stays completely inside the AWS private network instead of going over the public internet. There are two types: **Gateway Endpoints** (route-table based) and **Interface Endpoints** (powered by **AWS PrivateLink**, which places a private network interface inside your subnet).

### 2. Why is it needed?
- **Eliminates NAT Gateway costs:** Sending large S3 backups or pulling Docker images from ECR through a NAT Gateway incurs hourly fees plus per-GB data processing charges; Gateway Endpoints for S3 and DynamoDB are completely free.
- **Zero internet exposure:** Private subnets (like database or backend app subnets) often must have no route to the internet for security or compliance (PCI-DSS, HIPAA, SOC 2).
- **Lower latency and higher reliability:** Traffic stays on AWS's internal backbone rather than hairpinning out through a NAT Gateway and public AWS edge endpoints.
- **Granular access control:** You can attach an **Endpoint Policy** (an IAM-style resource policy) to restrict which specific S3 buckets or ECR repositories can be accessed from your VPC.

### 3. How does it work?
#### Gateway Endpoint (S3 and DynamoDB)
1. You create a Gateway Endpoint for `com.amazonaws.<region>.s3` (or `dynamodb`) and select which **Route Tables** to update.
2. AWS automatically adds a route in those route tables pointing a **Prefix List** (a managed list of S3/DynamoDB IP ranges, e.g., `pl-63a5400a`) to the endpoint target (`vpce-xxxxxxxx`).
3. When an EC2 instance queries S3, DNS still resolves `s3.<region>.amazonaws.com` to a public AWS IP, **but** the route table intercepts that IP and sends the packet directly over AWS's private internal network to S3—no IGW or NAT Gateway needed.

#### Interface Endpoint (ECR, Secrets Manager, CloudWatch, etc.)
1. You create an Interface Endpoint for a service (e.g., `com.amazonaws.<region>.ecr.dkr`) and attach it to one or more private subnets with a **Security Group** allowing inbound TCP port `443` (HTTPS).
2. AWS creates an **ENI** (**Elastic Network Interface**—a virtual network card) with a **private IP address** from your subnet's CIDR range (for example, `10.0.2.45`).
3. With **Private DNS** enabled, internal VPC DNS resolves the service's standard hostname (e.g., `123456789012.dkr.ecr.ap-south-1.amazonaws.com`) directly to that private ENI IP (`10.0.2.45`) instead of a public IP.
4. Your application connects to `10.0.2.45:443`, and **AWS PrivateLink** tunnels the traffic privately to the AWS service.

### 4. Real-world example
Imagine working inside a secure corporate campus with multiple buildings (your private VPC subnets and AWS services like S3/ECR):
- **Without a VPC Endpoint (NAT Gateway):** To send a package from Building A to the Mailroom (S3), you have to walk out of the campus gate onto the public highway, pay a toll at the security booth (NAT Gateway), and re-enter the Mailroom from the street.
- **With a VPC Endpoint:** You use a dedicated underground private hallway inside the campus. You never step onto the public street, pay no highway tolls, and only authorized staff with the right badge (Endpoint Policy / Security Group) can walk through the hallway.

### 5. Technical example
Suppose an **Ubuntu Linux EC2 instance** (`10.0.2.15`) sits in a **private subnet** (`10.0.2.0/24`) with **no Internet Gateway** and **no NAT Gateway**. It needs to read files from **Amazon S3** and pull Docker images from **Amazon ECR**.

```text
+-----------------------------------------------------------------------+
| AWS VPC (10.0.0.0/16)                                                 |
|                                                                       |
|  Private Subnet (10.0.2.0/24)                                         |
|  +-----------------------+       Port 443 (Private IP: 10.0.2.45)     |
|  | Ubuntu EC2 (10.0.2.15)|------------------------------------+       |
|  +-----------------------+                                    |       |
|              |                                                v       |
|              | Route Table:                          +---------------+ |
|              | 10.0.0.0/16 -> local                  | Interface     | |
|              | pl-xxxx (S3) -> vpce-gw123            | Endpoint ENI  | |
|              v                                       | (ECR API/DKR) | |
|  +-----------------------+                           +-------+-------+ |
|  | Gateway Endpoint      |                                   |         |
|  | (vpce-gw123 for S3)   |                                   |         |
|  +-----------+-----------+                                   |         |
+--------------|-----------------------------------------------|---------+
               | AWS Private Backbone                          | AWS PrivateLink
               v                                               v
        +--------------+                                +--------------+
        |  Amazon S3   |                                |  Amazon ECR  |
        +--------------+                                +--------------+
```

#### Step 1: Verify DNS resolution for ECR (Interface Endpoint with Private DNS)
Run `dig` on the Ubuntu EC2 instance (`sudo` is **not** needed):

```bash
dig +short 123456789012.dkr.ecr.ap-south-1.amazonaws.com
```

**Sample Output:**
```text
10.0.2.45
10.0.3.88
```
- **Explanation:** Because Private DNS is enabled on the ECR Interface Endpoint, the public-looking ECR hostname resolves directly to **private VPC IPs** (`10.0.2.45`, `10.0.3.88`—one ENI per Availability Zone) instead of public internet IPs.

#### Step 2: Verify private subnet has no default internet route, yet S3 works
Run `ip route` and `aws s3 ls` on the Ubuntu instance (`sudo` is **not** needed):

```bash
ip route show
aws s3 ls s3://my-private-app-artifacts/
```

**Sample Output:**
```text
default via 10.0.2.1 dev ens5 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev ens5 proto kernel scope link src 10.0.2.15

2026-12-13 03:45:12    1048576 app-release.tar.gz
```
- **Explanation:** Even though the VPC route table has **no `0.0.0.0/0 -> nat-gw` or `igw` route**, `aws s3 ls` succeeds because the VPC route table contains the AWS-managed S3 prefix list (`pl-xxxx -> vpce-gw123`), routing S3 packets directly over the Gateway Endpoint. *(Note: On Linux, `default via 10.0.2.1` only sends packets to the VPC router; the VPC route table decides where traffic goes next.)*

#### Step 3: Pull a container image from ECR privately
If Docker is configured for the current user (or using `sudo` if your user is not in the `docker` group):

```bash
docker pull 123456789012.dkr.ecr.ap-south-1.amazonaws.com/backend-api:v1.4
```

**Sample Output:**
```text
v1.4: Pulling from backend-api
a3ed95caeb02: Pull complete
9c1b6dd6c11d: Pull complete
Digest: sha256:4e388ab32b10dc8dbc7e28144f552830adc74787c1e2c0824032078a79f227fb
Status: Downloaded newer image for 123456789012.dkr.ecr.ap-south-1.amazonaws.com/backend-api:v1.4
```
- **Explanation:** Note that ECR requires **both** `ecr.api` (for authentication/token API calls) and `ecr.dkr` (for `docker pull`/`push`), **plus an S3 Gateway Endpoint** because ECR stores the actual image layers in AWS-managed S3 buckets!

### 6. Important points
| Feature | Gateway Endpoint | Interface Endpoint (PrivateLink) |
| :--- | :--- | :--- |
| **Supported Services** | **Only** Amazon S3 and DynamoDB | Almost all other AWS services (ECR, SSM, Secrets Manager, STS, SQS, CloudWatch, etc.) & custom services |
| **How it works** | Route table entry using an AWS Prefix List (`pl-xxxx`) | Elastic Network Interface (ENI) with a private IP in your subnet |
| **Cost** | **Free** (no hourly or per-GB endpoint charges) | Hourly charge per AZ + per-GB data processing fee |
| **Security Groups** | Not supported (control via Route Tables & Endpoint Policy) | **Supported** (must allow inbound TCP `443` from app/VPC CIDR) |
| **DNS Resolution** | Resolves to public IPs, routed privately via Route Table | Resolves to **private ENI IPs** when Private DNS is enabled |
| **Cross-Region / On-Prem** | Cannot be accessed from on-premises VPN/Direct Connect | **Can** be accessed from on-premises via VPN or Direct Connect |

- **ECR Trap (Very Common Interview Question):** Creating only `ecr.api` and `ecr.dkr` Interface Endpoints will still fail `docker pull` in an isolated subnet unless you **also add an S3 Gateway Endpoint**, because ECR image layers are downloaded from S3.
- **VPC DNS Requirements:** For Interface Endpoints with Private DNS, both `enableDnsSupport` and `enableDnsHostnames` must be enabled on the VPC.
- **IAM + Endpoint Policy:** Access requires **both** the instance's IAM Role to allow the action **and** the VPC Endpoint Policy to allow it (explicit deny in either blocks access).

### 7. DevOps relevance
- **Docker & Container Builds:** Private EC2 build servers or ECS tasks pull base images and push application images to **ECR** via `ecr.api`, `ecr.dkr`, and `s3` endpoints without paying NAT Gateway data fees on gigabytes of image layers.
- **Kubernetes (Amazon EKS):** Fully private EKS clusters (no public node IPs, no NAT Gateway) rely on VPC Endpoints for `ec2`, `ecr.api`, `ecr.dkr`, `s3`, `sts`, and `logs` so worker nodes can join the cluster, pull pods, and ship logs privately.
- **Linux Administration (AWS SSM):** Using Interface Endpoints (`ssm`, `ssmmessages`, `ec2messages`) lets admins open an interactive shell on private Ubuntu instances via **AWS Systems Manager Session Manager** without SSH port `22`, Bastion hosts, or public IPs.
- **CI/CD Pipelines:** Self-hosted **GitHub Actions** or GitLab runners placed in private subnets upload build artifacts to S3 and fetch secrets from AWS Secrets Manager completely over private AWS links.

### 8. Quick revision
- **VPC Endpoints** keep traffic between your VPC and AWS services entirely on the private AWS network—no IGW or NAT Gateway required.
- **Gateway Endpoints** are **free**, work via **Route Table prefix lists**, and support **only S3 and DynamoDB**.
- **Interface Endpoints** use **AWS PrivateLink** to place a **private-IP ENI** inside your subnet, require a **Security Group (TCP 443)**, and cost hourly + per-GB.
- Pulling Docker images privately from **ECR** requires **3 endpoints**: `ecr.api` (Interface), `ecr.dkr` (Interface), and `s3` (Gateway, for image layers).
- **Gateway Endpoints** only work inside the same VPC, whereas **Interface Endpoints** can also be reached from on-premises networks over VPN/Direct Connect.
