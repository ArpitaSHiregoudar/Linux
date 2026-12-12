# TLS and SSL

### 1. What is it?
**TLS (Transport Layer Security)** is a cryptographic protocol that secures communication over a network (such as between a web browser and a web server) by encrypting data, verifying server identity, and preventing tampering. **SSL (Secure Sockets Layer)** was its predecessor—all modern "SSL certificates" and HTTPS websites actually use TLS (versions 1.2 or 1.3), though the term "SSL" is still commonly used out of habit.

---

### 2. Why is it needed?
Without TLS, traffic like HTTP travels in **plaintext**, meaning anyone on the same Wi-Fi network, ISP, or intermediate router can read or alter it. TLS solves four critical problems:

* **Confidentiality (Stops Eavesdropping):** Encrypts passwords, API tokens, cookies, and personal data so attackers sniffing packets cannot read them.
* **Integrity (Stops Tampering):** Uses cryptographic message checks so any modification to data in transit (e.g., injected malware or altered bank amounts) is immediately detected.
* **Authentication (Stops Impersonation):** Uses digital **certificates** issued by trusted **Certificate Authorities (CAs)** to prove you are talking to the real `example.com` and not a fake lookalike server (Man-in-the-Middle attack).
* **Trust, SEO, and Compliance:** Modern browsers mark plain HTTP sites as "Not Secure," search engines penalize them, and standards like PCI-DSS and HIPAA mandate encryption in transit.

---

### 3. How does it work?
TLS uses **both** encryption types together: **asymmetric encryption** (slow, uses a public/private key pair) during the initial **TLS handshake** to authenticate and safely agree on a secret, and **symmetric encryption** (fast, uses one shared key) for all actual data afterward.

1. **TCP Connection:** First, the client and server complete a standard 3-way TCP handshake (on port `443` for HTTPS).
2. **ClientHello:** The client sends its supported TLS versions (e.g., TLS 1.3, 1.2), **cipher suites** (supported encryption algorithms), and a random number.
3. **ServerHello & Certificate:** The server picks the strongest mutually supported TLS version and cipher suite, and sends back its **TLS certificate** (containing its **public key**, domain name, and the CA's digital signature).
4. **Certificate Verification:** The client checks that the certificate is valid (not expired), matches the requested domain, and chains up to a trusted CA already installed on the user's OS or browser.
5. **Key Exchange (Session Key Creation):** Using asymmetric cryptography (typically **ECDHE** for **Forward Secrecy**), both sides securely derive the exact same **symmetric session key** without ever sending that key over the network.
6. **Encrypted Data Transfer:** Both sides switch to fast symmetric encryption (e.g., AES-GCM) using the shared session key for the rest of the connection. (In **TLS 1.3**, steps 2–5 are condensed into just **1 round-trip** instead of 2.)

---

### 4. Real-world example
Think of sending confidential company contracts through an armored courier:

* **Authentication (Certificate):** Before handing over documents, you check the courier's official government-backed ID badge (issued by a trusted authority) to confirm they actually work for the right company.
* **Asymmetric Key Exchange (TLS Handshake):** You and the courier agree on a unique padlock combination using a sealed, tamper-proof method so no bystander overhears it.
* **Symmetric Encryption (Data Transfer):** Once the combination is agreed upon, you lock all subsequent boxes with that shared padlock—fast, simple, and unreadable to anyone who intercepts the truck.

---

### 5. Technical example

#### TLS Handshake & Nginx HTTPS Flow
```text
Client (Browser)                              Ubuntu EC2 (Nginx on :443)
      |                                                   |
      |--- 1. TCP SYN / SYN-ACK / ACK ------------------->|
      |--- 2. ClientHello (TLS 1.3, ciphers) ------------>|
      |<-- 3. ServerHello + Certificate (Public Key) -----|
      |    (Verifies CA chain & domain name)              |
      |<== 4. ECDHE Key Exchange -> Shared Session Key ==>|
      |                                                   |
      |=== 5. Encrypted HTTP (GET /) ====================>|  [Nginx decrypts TLS]
      |                                                   |  ---> forwards HTTP to localhost:8080
      |<== 6. Encrypted HTTP Response (200 OK) ===========|
```

#### Step 1: Configure Nginx HTTPS on Ubuntu EC2 (with Let's Encrypt)
On an Ubuntu EC2 instance, install Certbot (`sudo` is required to install packages, bind ports 80/443, and write to `/etc/letsencrypt/` and `/etc/nginx/`):

```bash
sudo apt update && sudo apt install -y nginx certbot python3-certbot-nginx
sudo certbot --nginx -d app.example.com
```

Certbot automatically proves domain ownership via HTTP-01 challenge, obtains a free certificate from **Let's Encrypt**, and updates `/etc/nginx/sites-available/default`:

```nginx
server {
    listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

Test and reload Nginx (`sudo` is required to read private keys and reload the Nginx service):

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### Step 2: Inspect the Live TLS Certificate & Handshake
Run this from your laptop or EC2 terminal (`sudo` is **not** needed—this is an outbound read-only check):

```bash
openssl s_client -connect app.example.com:443 -servername app.example.com </dev/null
```

**Sample Output (illustrative):**
```text
CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R10
verify return:1
depth=0 CN = app.example.com
verify return:1
---
Certificate chain
 0 s:CN = app.example.com
   i:C = US, O = Let's Encrypt, CN = R10
 1 s:C = US, O = Let's Encrypt, CN = R10
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
```

**What the important parts mean:**
* **`-servername app.example.com`**: Sends **SNI (Server Name Indication)** so Nginx knows which site's certificate to present if multiple domains share one IP.
* **`depth=2 -> depth=1 -> depth=0`**: Shows the full **chain of trust** from the root CA (`ISRG Root X1`) → intermediate CA (`R10`) → leaf domain certificate (`app.example.com`).
* **`New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384`**: Confirms TLS 1.3 was negotiated with strong symmetric encryption (`AES-256-GCM`).
* **`Verify return code: 0 (ok)`**: Proves the certificate chain is valid and trusted.

---

### 6. Important points

#### Symmetric vs Asymmetric Encryption
| Feature | Symmetric Encryption | Asymmetric Encryption |
| :--- | :--- | :--- |
| **Keys Used** | 1 shared secret key (encrypt & decrypt) | 2 keys: Public Key (encrypt/verify) & Private Key (decrypt/sign) |
| **Speed** | Very fast (ideal for bulk traffic) | Slow / CPU-heavy |
| **Common Algorithms** | AES-128-GCM, AES-256-GCM, ChaCha20 | RSA, ECDSA, ECDHE |
| **Role in TLS** | Encrypts all actual HTTP/app data after handshake | Verifies identity & exchanges session key during handshake |

#### Let's Encrypt vs AWS ACM (AWS Certificate Manager)
| Feature | Let's Encrypt (Certbot) | AWS ACM |
| :--- | :--- | :--- |
| **Cost** | Free | Free (for public certs used with AWS services) |
| **Validity & Renewal** | 90 days; auto-renewed by Certbot timer/cron | 13 months; auto-renewed by AWS with zero server maintenance |
| **Where You Use It** | Directly on EC2, Nginx, Apache, bare-metal Linux | AWS ALB, CloudFront, API Gateway (private key is managed by AWS and cannot be exported to EC2) |

* **Never share your Private Key (`privkey.pem`):** Anyone with your private key can impersonate your server. Keep file permissions strict (e.g., `600` owned by `root`).
* **Use `fullchain.pem`, not just `cert.pem`:** Serving only the leaf certificate without the intermediate CA causes "untrusted certificate" errors on mobile browsers and CLI tools like `curl`.
* **Disable old protocols:** Never allow SSLv3, TLS 1.0, or TLS 1.1—they have known vulnerabilities. Stick to **TLS 1.2 and TLS 1.3**.
* **SAN (Subject Alternative Name):** Modern browsers check the SAN field (not just the older Common Name `CN`) to match domains and wildcards like `*.example.com`.

---

### 7. DevOps relevance
* **AWS & Cloud Load Balancers (TLS Termination):** In production, DevOps teams usually terminate TLS at the **AWS Application Load Balancer (ALB)** or **CloudFront** using **AWS ACM**, then forward plain HTTP (or re-encrypted HTTPS) inside a private VPC subnet. This offloads CPU work and eliminates manual certificate rotation on EC2 instances.
* **Linux Administration & Automation:** When terminating TLS on Nginx or HAProxy on a Linux VM, always verify Certbot's `systemd` timer (`systemctl list-timers`) so 90-day Let's Encrypt certificates renew automatically without causing midnight outages.
* **Docker & Kubernetes:** Containers typically run plain HTTP internally on ports like `8080` or `3000`. In Kubernetes, **cert-manager** automatically requests Let's Encrypt certificates, stores them in **Kubernetes Secrets**, and mounts them into the **Ingress controller** (e.g., NGINX Ingress).
* **CI/CD & Security Monitoring:** Pipelines and monitoring tools (Prometheus `blackbox_exporter`, AWS Config) alert teams 15–30 days before certificate expiration, and enforce HTTPS-only endpoints for webhooks, container registries, and API gateways.

---

### 8. Quick revision
* **TLS replaced SSL:** Modern HTTPS uses TLS 1.2 or TLS 1.3; SSL is deprecated and insecure.
* **Hybrid encryption:** TLS uses **asymmetric** cryptography during the handshake (authentication + key exchange) and fast **symmetric** encryption for actual data transfer.
* **Certificates prove identity:** A trusted CA signs the server's public key and domain name; always serve the full certificate chain (`fullchain.pem`) and protect `privkey.pem`.
* **Let's Encrypt vs AWS ACM:** Use Certbot/Let's Encrypt directly on Nginx/Linux VMs or Kubernetes (`cert-manager`), and use AWS ACM for zero-maintenance TLS termination on AWS ALBs and CloudFront.
* **Quick debugging command:** Use `openssl s_client -connect domain:443 -servername domain` or `curl -vI https://domain` to check certificate expiry, chain order, and negotiated TLS version.
