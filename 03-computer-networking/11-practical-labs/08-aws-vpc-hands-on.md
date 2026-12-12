# Lab 8: AWS VPC Hands-On Architecture Walkthrough

### 1. Objective
Build and verify an isolated AWS Virtual Private Cloud (VPC) (`10.80.0.0/16`) from your Ubuntu EC2 instance using the AWS CLI, complete with public and private subnets, an Internet Gateway (IGW), custom route tables, and layered Security Groups. You will also inspect how your running EC2 instance maps to its underlying VPC networking and cleanly tear down every lab resource at the end to avoid unexpected charges.

---

### 2. Prerequisites
- **Windows laptop** with PowerShell and an active SSH connection to an **Ubuntu AWS EC2 instance**:
  ```powershell
  ssh -i "your-key.pem" ubuntu@<EC2_PUBLIC_IP>
  ```
- **AWS IAM permissions** available inside the Ubuntu EC2 instance (recommended: an IAM Role attached to the EC2 instance with EC2/VPC permissions, or temporary/lab credentials configured via `aws configure`).
- **Basic Linux utilities** on Ubuntu (`curl`, `unzip`, `iproute2`), installed below if not already present.
- **Cost awareness**: Creating a VPC, subnets, route tables, an Internet Gateway, and Security Groups incurs **$0.00** in AWS. This lab intentionally avoids paid VPC components such as NAT Gateways or unattached Elastic IPs.

---

### 3. Commands / Configuration

> **Privilege Guide:** Every command below states whether it runs on **Windows PowerShell**, on the **Ubuntu EC2 instance as a normal user (`ubuntu`)**, or on Ubuntu **with `sudo`**.
>
> **Safety Warning (SSH Lockout Prevention):** Never modify or delete the Security Group rules or route tables attached to your *currently running management EC2 instance* while learning. All creation and deletion steps in this lab target a **separate, dedicated lab VPC (`10.80.0.0/16`)** so your active SSH session on port `22` remains completely safe.

#### Step 1: Connect from Windows PowerShell
Run on **Windows PowerShell** (local laptop):
```powershell
ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2_PUBLIC_IP>
```
- Connects your Windows terminal to your Ubuntu EC2 instance over TCP port `22`.

#### Step 2: Inspect Your Current EC2 Instance's OS & VPC Networking (Read-Only)
Run on **Ubuntu EC2 (normal user)**:
```bash
ip -br addr
ip route
```
- `ip -br addr` shows your instance's private IP (assigned from its VPC subnet, e.g., `172.31.x.x/20`) on the primary interface (`ens5` or `eth0`). Notice AWS EC2 instances only see their *private* IP inside the OS; the public IP is mapped 1:1 by the Internet Gateway outside the OS.
- `ip route` displays the default gateway (`default via <subnet-router-ip>`), which is always the `.1` address of your VPC subnet CIDR.

Query AWS Instance Metadata Service v2 (IMDSv2) to see which VPC and subnet host your current EC2 instance. Run on **Ubuntu EC2 (normal user)**:
```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
MAC=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/mac)
echo "Instance Region: $(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/region)"
echo "Current VPC ID:  $(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/$MAC/vpc-id)"
echo "Current Subnet:  $(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/network/interfaces/macs/$MAC/subnet-id)"
```
- Retrieves a short-lived IMDSv2 token and reads your current instance's region, VPC ID, and Subnet ID without modifying anything.

#### Step 3: Verify or Install AWS CLI v2
Run on **Ubuntu EC2 (normal user)** to check if `aws` is already installed:
```bash
aws --version
```
If `aws` is not found, install AWS CLI v2. Run on **Ubuntu EC2 (`sudo` required for package install and binary installation)**:
```bash
sudo apt update
sudo apt install -y curl unzip
```
Then download and install the x86_64 bundle (if your EC2 instance is ARM/Graviton `aarch64`, replace `x86_64` with `aarch64`). Run on **Ubuntu EC2 (normal user for download/unzip, `sudo` for `./aws/install`)**:
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip
```
Verify your AWS identity and set your target region. Run on **Ubuntu EC2 (normal user)**:
```bash
export AWS_DEFAULT_REGION="us-east-1"   # Change to your preferred lab region if needed
aws sts get-caller-identity
```
- `aws sts get-caller-identity` confirms your EC2 IAM Role (or configured CLI credentials) can authenticate to AWS. *(If it returns `Unable to locate credentials`, attach an IAM Role to your EC2 instance or run `aws configure` before proceeding.)*

#### Step 4: Create the Lab VPC (`10.80.0.0/16`)
Run on **Ubuntu EC2 (normal user)**:
```bash
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.80.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab8-vpc}]' \
  --query 'Vpc.VpcId' \
  --output text)

echo "Created VPC: $VPC_ID"

aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames '{"Value":true}'
```
- Creates a new VPC with CIDR `10.80.0.0/16` (65,536 IPv4 addresses) and stores its ID in `$VPC_ID`.
- Enables internal AWS DNS resolution and public DNS hostnames inside the VPC.

#### Step 5: Create Public and Private Subnets
Run on **Ubuntu EC2 (normal user)**:
```bash
AZ=$(aws ec2 describe-availability-zones --query 'AvailabilityZones[0].ZoneName' --output text)
echo "Using Availability Zone: $AZ"

PUB_SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 10.80.1.0/24 \
  --availability-zone "$AZ" \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab8-public-subnet}]' \
  --query 'Subnet.SubnetId' \
  --output text)

aws ec2 modify-subnet-attribute --subnet-id "$PUB_SUBNET_ID" --map-public-ip-on-launch

PRIV_SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 10.80.2.0/24 \
  --availability-zone "$AZ" \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab8-private-subnet}]' \
  --query 'Subnet.SubnetId' \
  --output text)

echo "Public Subnet:  $PUB_SUBNET_ID (10.80.1.0/24)"
echo "Private Subnet: $PRIV_SUBNET_ID (10.80.2.0/24)"
```
- Both subnets sit in the same Availability Zone (`$AZ`) with non-overlapping `/24` ranges (256 total IPs each, 251 usable in AWS).
- `--map-public-ip-on-launch` ensures instances launched in `lab8-public-subnet` automatically request a public IPv4 address, whereas `lab8-private-subnet` stays private-only.

#### Step 6: Create and Attach an Internet Gateway (IGW)
Run on **Ubuntu EC2 (normal user)**:
```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab8-igw}]' \
  --query 'InternetGateway.InternetGatewayId' \
  --output text)

aws ec2 attach-internet-gateway --vpc-id "$VPC_ID" --internet-gateway-id "$IGW_ID"
echo "Created and attached IGW: $IGW_ID"
```
- Creates an Internet Gateway and attaches it to `lab8-vpc`. Note that attaching an IGW alone does **not** make any subnet public—route tables control which subnets can actually reach the IGW.

#### Step 7: Configure Public and Private Route Tables
Run on **Ubuntu EC2 (normal user)**:
```bash
# 1. Public Route Table: routes 0.0.0.0/0 to the Internet Gateway
PUB_RT_ID=$(aws ec2 create-route-table \
  --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab8-public-rt}]' \
  --query 'RouteTable.RouteTableId' \
  --output text)

aws ec2 create-route \
  --route-table-id "$PUB_RT_ID" \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id "$IGW_ID"

PUB_ASSOC_ID=$(aws ec2 associate-route-table \
  --subnet-id "$PUB_SUBNET_ID" \
  --route-table-id "$PUB_RT_ID" \
  --query 'AssociationId' \
  --output text)

# 2. Private Route Table: local VPC traffic (10.80.0.0/16) only—no route to IGW
PRIV_RT_ID=$(aws ec2 create-route-table \
  --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab8-private-rt}]' \
  --query 'RouteTable.RouteTableId' \
  --output text)

PRIV_ASSOC_ID=$(aws ec2 associate-route-table \
  --subnet-id "$PRIV_SUBNET_ID" \
  --route-table-id "$PRIV_RT_ID" \
  --query 'AssociationId' \
  --output text)

echo "Public RT:  $PUB_RT_ID (Association: $PUB_ASSOC_ID)"
echo "Private RT: $PRIV_RT_ID (Association: $PRIV_ASSOC_ID)"
```
- Associating `lab8-public-rt` (with `0.0.0.0/0 -> $IGW_ID`) to `lab8-public-subnet` is what makes it a **public subnet**.
- `lab8-private-rt` retains only the implicit `10.80.0.0/16 -> local` route, keeping `lab8-private-subnet` isolated from direct inbound or outbound Internet traffic.

#### Step 8: Create Layered Security Groups (Least Privilege)
Run on **Ubuntu EC2 (normal user)**:
```bash
# Detect this EC2 instance's public IP or replace with your Windows laptop's public IP
LAB_ADMIN_IP=$(curl -s https://checkip.amazonaws.com)
echo "Admin source IP for SSH rule: ${LAB_ADMIN_IP}/32"

# Public tier SG: SSH from single admin IP (/32) + HTTP (80) from anywhere
PUB_SG_ID=$(aws ec2 create-security-group \
  --group-name lab8-web-public-sg \
  --description "Lab 8 public web tier (SSH restricted + HTTP)" \
  --vpc-id "$VPC_ID" \
  --query 'GroupId' \
  --output text)

aws ec2 authorize-security-group-ingress \
  --group-id "$PUB_SG_ID" \
  --protocol tcp \
  --port 22 \
  --cidr "${LAB_ADMIN_IP}/32"

aws ec2 authorize-security-group-ingress \
  --group-id "$PUB_SG_ID" \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Private tier SG: only accepts port 8080 from instances inside PUB_SG_ID (SG-to-SG chaining)
PRIV_SG_ID=$(aws ec2 create-security-group \
  --group-name lab8-app-private-sg \
  --description "Lab 8 private app tier (allows 8080 from public web SG only)" \
  --vpc-id "$VPC_ID" \
  --query 'GroupId' \
  --output text)

aws ec2 authorize-security-group-ingress \
  --group-id "$PRIV_SG_ID" \
  --protocol tcp \
  --port 8080 \
  --source-group "$PUB_SG_ID"

echo "Public SG:  $PUB_SG_ID"
echo "Private SG: $PRIV_SG_ID"
```
- **Best Practice**: Never open SSH (`22`) to `0.0.0.0/0` in production; lock it to a `/32` host IP.
- **SG-to-SG Reference**: Instead of hardcoding private IP ranges in `lab8-app-private-sg`, `--source-group "$PUB_SG_ID"` dynamically permits traffic from any ENI holding `lab8-web-public-sg`.

#### Step 9: Verify the Architecture
Run on **Ubuntu EC2 (normal user)**:
```bash
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[*].{Name:Tags[?Key==`Name`]|[0].Value,SubnetId:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,AutoPublicIP:MapPublicIpOnLaunch}' \
  --output table

aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --output json

aws ec2 describe-security-groups \
  --group-ids "$PUB_SG_ID" "$PRIV_SG_ID" \
  --output json
```
- Confirms subnet CIDRs, auto-assign public IP flags, route table entries (`local` vs `igw-...`), subnet associations, and Security Group ingress rules.

#### Step 10: Cleanup Checklist (Delete Lab Resources Safely)
> **Warning:** AWS requires VPC dependencies to be deleted in reverse order. Do **not** skip steps or run these against your production/management VPC. Verify `echo "$VPC_ID"` points to `lab8-vpc` before proceeding.

Run on **Ubuntu EC2 (normal user)**:
```bash
# 0. Double-check target VPC ID before deleting anything
echo "Cleaning up Lab VPC: $VPC_ID"

# 1. Delete Security Groups (delete private SG first since it references public SG, or revoke rule first)
aws ec2 delete-security-group --group-id "$PRIV_SG_ID"
aws ec2 delete-security-group --group-id "$PUB_SG_ID"

# 2. Disassociate and delete custom Route Tables (the VPC's default main RT is deleted with the VPC)
aws ec2 disassociate-route-table --association-id "$PUB_ASSOC_ID"
aws ec2 disassociate-route-table --association-id "$PRIV_ASSOC_ID"
aws ec2 delete-route-table --route-table-id "$PUB_RT_ID"
aws ec2 delete-route-table --route-table-id "$PRIV_RT_ID"

# 3. Delete Subnets
aws ec2 delete-subnet --subnet-id "$PUB_SUBNET_ID"
aws ec2 delete-subnet --subnet-id "$PRIV_SUBNET_ID"

# 4. Detach and delete the Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"

# 5. Delete the Lab VPC
aws ec2 delete-vpc --vpc-id "$VPC_ID"

# 6. Verify everything in $VPC_ID is gone (should return an empty list [])
aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" --query 'Vpcs'
```
- **Final Cost-Check Checklist**:
  1. Confirm `aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" --query 'Vpcs'` outputs `[]`.
  2. Confirm no NAT Gateways or unused Elastic IPs exist:
     ```bash
     aws ec2 describe-nat-gateways --filter "Name=state,Values=available,pending" --query 'NatGateways[*].NatGatewayId'
     aws ec2 describe-addresses --query 'Addresses[*].{PublicIp:PublicIp,AssociationId:AssociationId}'
     ```
  3. When you finish all labs for the day, **stop or terminate** your management Ubuntu EC2 instance from the AWS Console so EC2 compute hours do not accumulate.

---

### 4. Expected Output

*(Note: All outputs below are **illustrative sample output**; your exact resource IDs, IP addresses, and Availability Zones will differ.)*

#### Sample Output — OS Network & Metadata Check (Step 2)
```text
$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens5             UP             172.31.24.115/20 fe80::4a2:cdff:fe18:90ab/64

$ ip route
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.24.115 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.24.115 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.24.115 metric 100
```

#### Sample Output — Subnet Verification Table (Step 9)
```text
------------------------------------------------------------------------------------------------
|                                        DescribeSubnets                                       |
+------------------+---------------+----------------+----------------------+-------------------+
|        AZ        | AutoPublicIP  |     CIDR       |        Name          |     SubnetId      |
+------------------+---------------+----------------+----------------------+-------------------+
|  us-east-1a      |  True         |  10.80.1.0/24  |  lab8-public-subnet  |  subnet-0a1b2c3d  |
|  us-east-1a      |  False        |  10.80.2.0/24  |  lab8-private-subnet |  subnet-0e4f5a6b  |
+------------------+---------------+----------------+----------------------+-------------------+
```

#### Sample Output — Route Tables JSON (Step 9)
```json
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0123456789abcdef0",
                    "RouteTableId": "rtb-0pub1111222233334",
                    "SubnetId": "subnet-0a1b2c3d",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "Routes": [
                {
                    "DestinationCidrBlock": "10.80.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-09998887776665554",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "VpcId": "vpc-0abc123def4567890"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0fedcba9876543210",
                    "RouteTableId": "rtb-0priv555566667777",
                    "SubnetId": "subnet-0e4f5a6b",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "Routes": [
                {
                    "DestinationCidrBlock": "10.80.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "VpcId": "vpc-0abc123def4567890"
        }
    ]
}
```

#### Sample Output — Security Groups JSON (Step 9)
```json
{
    "SecurityGroups": [
        {
            "GroupName": "lab8-web-public-sg",
            "GroupId": "sg-0111aaa222bbb333c",
            "IpPermissions": [
                {
                    "IpProtocol": "tcp",
                    "FromPort": 22,
                    "ToPort": 22,
                    "IpRanges": [{ "CidrIp": "203.0.113.45/32" }]
                },
                {
                    "IpProtocol": "tcp",
                    "FromPort": 80,
                    "ToPort": 80,
                    "IpRanges": [{ "CidrIp": "0.0.0.0/0" }]
                }
            ]
        },
        {
            "GroupName": "lab8-app-private-sg",
            "GroupId": "sg-0444ddd555eee666f",
            "IpPermissions": [
                {
                    "IpProtocol": "tcp",
                    "FromPort": 8080,
                    "ToPort": 8080,
                    "UserIdGroupPairs": [
                        {
                            "GroupId": "sg-0111aaa222bbb333c",
                            "UserId": "123456789012"
                        }
                    ]
                }
            ]
        }
    ]
}
```

#### Sample Output — Cleanup Verification (Step 10)
```text
$ aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" --query 'Vpcs'
[]
```

---

### 5. Explanation

- **`ens5` / `172.31.24.115/20` and `default via 172.31.16.1`**: Inside Ubuntu, the guest OS only knows its private VPC IP and the VPC subnet router (`.1`, here `172.31.16.1`). AWS translates between this private IP and the EC2 public IP at the Internet Gateway.
- **`AutoPublicIP: True` vs `False`**: In `DescribeSubnets`, `lab8-public-subnet` (`10.80.1.0/24`) automatically assigns public IPv4 addresses to new instances, while `lab8-private-subnet` (`10.80.2.0/24`) does not.
- **`GatewayId: local` (`10.80.0.0/16`)**: Every VPC route table automatically includes an immutable `local` route with `"State": "active"`. This enables instances in `10.80.1.0/24` and `10.80.2.0/24` to talk to each other across subnets inside the VPC.
- **`0.0.0.0/0` -> `igw-...` (`Origin: CreateRoute`)**: Present **only** in `lab8-public-rt`. Any destination outside `10.80.0.0/16` matches this default route and exits through the Internet Gateway. Because `lab8-private-rt` lacks this entry, resources in the private subnet cannot route directly to the Internet.
- **`AssociationState.State: associated` & `Main: false`**: Confirms each subnet is explicitly bound to its custom route table rather than silently falling back to the VPC's default main route table.
- **`UserIdGroupPairs` (`sg-0111aaa222bbb333c`)**: Shows SG-to-SG chaining on port `8080`. Instead of trusting an entire subnet CIDR, `lab8-app-private-sg` trusts only instances authenticated with `lab8-web-public-sg`.
- **`[]` from `describe-vpcs`**: Confirms the lab VPC and all attached resources have been completely removed.

---

### 6. Troubleshooting Tips

1. **Error: `Unable to locate credentials` when running `aws` commands**
   - **Cause**: Your Ubuntu EC2 instance does not have an IAM Role attached and no CLI profile is configured.
   - **Fix**: In the AWS Console, select your EC2 instance -> **Actions -> Security -> Modify IAM role** and attach an IAM role with EC2/VPC permissions (or run `aws configure` with dedicated lab IAM keys). Verify with `aws sts get-caller-identity`.

2. **Error: `DependencyViolation: The vpc 'vpc-...' has dependencies and cannot be deleted` (or `The internetGateway '...' has dependencies`)**
   - **Cause**: AWS blocks deleting a VPC or IGW while subnets, custom route tables, associations, or Security Groups still reference it—or if you delete `lab8-web-public-sg` before `lab8-app-private-sg` (which references it).
   - **Fix**: Follow Step 10 strictly in order: delete `PRIV_SG_ID` first, then `PUB_SG_ID`, disassociate and delete custom route tables, delete subnets, **detach** the IGW before deleting it, and finally delete the VPC. If your shell variables were lost (e.g., after an SSH disconnect), list resources with `aws ec2 describe-subnets --filters "Name=vpc-id,Values=<your-vpc-id>"` to recover the IDs.

3. **Error: SSH `Connection timed out` after editing Security Groups or launching in the new VPC**
   - **Cause**: Three common causes in AWS: (a) Your Windows laptop's public IP changed (home/mobile ISP) and no longer matches `<YOUR_IP>/32` in the EC2 Security Group; (b) the subnet's route table is missing `0.0.0.0/0 -> igw-...`; or (c) the instance has no public IP (`AutoPublicIP` is `False`).
   - **Fix**: Never edit your management EC2 instance's Security Group during this lab. If your laptop IP changed, update the inbound TCP `22` rule on your management EC2 instance's Security Group in the AWS Console to your current IP (`My IP`).

4. **Error: `InvalidSubnet.Conflict` or `InvalidVpc.Range` when creating subnets**
   - **Cause**: A subnet CIDR falls outside the VPC's `10.80.0.0/16` range or overlaps with an existing subnet CIDR in the same VPC.
   - **Fix**: Ensure every subnet CIDR is a non-overlapping subset of `10.80.0.0/16` (for example `10.80.1.0/24`, `10.80.2.0/24`, `10.80.3.0/24`) and verify existing subnets with `aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID"`.

---

### 7. What I Learned
- How Linux guest networking (`ip -br addr`, `ip route`) and IMDSv2 map an EC2 instance to its underlying AWS VPC, subnet CIDR, and `.1` subnet router.
- How to architect a segmented VPC (`10.80.0.0/16`) using AWS CLI with distinct public (`10.80.1.0/24`) and private (`10.80.2.0/24`) subnets.
- Why an Internet Gateway alone does not expose a subnet, and how custom route table associations (`0.0.0.0/0 -> igw` vs `local` only) enforce public/private isolation.
- How to apply least-privilege Security Group rules using `/32` CIDR restrictions for SSH and Security-Group-to-Security-Group (`--source-group`) chaining between tiers.
- How to safely tear down AWS VPC dependencies in the exact required order and verify zero leftover billable resources.
