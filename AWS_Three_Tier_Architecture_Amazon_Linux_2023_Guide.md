# AWS Three-Tier Architecture on Amazon Linux 2023
## Complete beginner-friendly implementation guide

**Platform:** AWS  
**Operating system:** Amazon Linux 2023 (AL2023)  
**Web tier:** Nginx  
**Application tier:** PHP-FPM sample application  
**Database tier:** Amazon RDS for MySQL  
**Network:** One VPC, eight subnets across two Availability Zones  
**Access:** Bastion host for administration; use Systems Manager Session Manager where possible

> This guide follows the three-tier design and the practical workflow supplied in the project summary. It adds missing dependency order, route-table and security-group details, validation commands, troubleshooting, and security checks. It deliberately uses Amazon Linux commands—not Ubuntu commands.

---

# 0. Read this before starting

## 0.1 What we are building

A three-tier architecture separates the application into three layers:

1. **Web tier:** Nginx receives HTTP requests from the public Application Load Balancer (ALB).
2. **Application tier:** A private EC2 instance runs PHP-FPM and application logic. In this sample, Nginx on the web tier forwards PHP requests to the application tier.
3. **Database tier:** Amazon RDS for MySQL stores application data. It is private and accepts database connections only from the application tier.

Traffic flow:

```text
Internet user
    |
    v
Internet Gateway
    |
    v
Public Application Load Balancer (HTTP 80 / HTTPS 443)
    |
    v
Web Auto Scaling Group (private Web subnets)
    |
    v
Internal Application Load Balancer (HTTP 80)
    |
    v
Application Auto Scaling Group (private App subnets)
    |
    v
Amazon RDS for MySQL (private DB subnets)
```

A Bastion host is an administration entry point. It is not part of the normal customer request path.

## 0.2 Important design decisions and corrections

- Use two real Availability Zones in the selected AWS Region. Do not type `AZ-A` or `AZ-B`; select actual zones such as the first and second available zones in your Region. The exact zone names differ by account and Region.
- The eight `/20` subnet ranges in this guide fit inside `10.0.0.0/16` and do not overlap.
- A DB subnet group must contain subnets in at least two Availability Zones.
- Private subnets do not become internet-connected just because they have a route table. If instances need public package repositories, configure NAT egress or use suitable VPC endpoints and repositories.
- A single NAT Gateway in one AZ is cheaper than two, but it creates an AZ dependency and cross-AZ data charges. For production resilience, use one NAT Gateway per AZ. For a low-cost lab, create one NAT Gateway only if the cost is acceptable, or use VPC endpoints/controlled offline package installation.
- Create Target Groups before creating Auto Scaling Groups. Create ALBs and listeners before attaching the ASGs to the target groups.
- Do not copy a private SSH key onto a Bastion host as a normal production practice. Prefer AWS Systems Manager Session Manager. If this lab already uses a PEM key on Bastion, protect it, restrict access, and remove it when no longer required.
- Do not expose Web, App, or DB instances directly to the internet.
- RDS must not be publicly accessible.
- Do not terminate base EC2 instances until the AMIs, Launch Templates, Auto Scaling instances, and health checks have all been verified.
- The PHP sample below is a simple reference implementation. If your actual backend is Node.js, Python, Java, or another runtime, do not install PHP as a substitute; use the runtime required by your application.

## 0.3 AWS costs and safety

This practical can create charges for EC2, EBS, RDS, NAT Gateway, public IPv4 addresses, ALBs, data transfer, and snapshots/AMIs. Check the current AWS pricing for your Region before creating resources. Delete lab resources when finished, in dependency order, if you no longer need them.

Never paste passwords, database credentials, private keys, access keys, or secret tokens into screenshots, public repositories, or chat messages.

## 0.4 Naming convention

Use these names consistently:

| Resource | Name |
|---|---|
| VPC | `ThreeTier-VPC` |
| Internet Gateway | `ThreeTier-IGW` |
| Public route table | `Public-RT` |
| Web route table | `Web-RT` |
| App route table | `App-RT` |
| DB route table | `DB-RT` |
| Public subnets | `Public-Subnet-A`, `Public-Subnet-B` |
| Web subnets | `Web-Subnet-A`, `Web-Subnet-B` |
| App subnets | `App-Subnet-A`, `App-Subnet-B` |
| DB subnets | `DB-Subnet-A`, `DB-Subnet-B` |
| Security groups | `Bastion-SG`, `Public-ALB-SG`, `Web-SG`, `Internal-ALB-SG`, `App-SG`, `DB-SG` |
| RDS subnet group | `db-subnet-group` |
| RDS instance | `ThreeTier-MySQL` |
| Bastion EC2 | `Bastion-Host` |
| Base Web EC2 | `Web-Server-Base` |
| Base App EC2 | `App-Server-Base` |
| AMIs | `WebTier-AMI`, `AppTier-AMI` |
| Launch Templates | `Web-Launch-Template`, `App-Launch-Template` |
| Target Groups | `Web-TG`, `App-TG` |
| Load Balancers | `ThreeTier-Public-ALB`, `ThreeTier-Internal-ALB` |
| Auto Scaling Groups | `Web-ASG`, `App-ASG` |

---

# 1. Plan the VPC and subnet address ranges

## 1.1 VPC

Create a VPC with:

- Name: `ThreeTier-VPC`
- IPv4 CIDR: `10.0.0.0/16`
- Tenancy: Default

The VPC is the private network boundary for the architecture.

## 1.2 Subnet plan

Create these eight subnets. Select two actual AZs in the same Region.

| Subnet | CIDR | Availability Zone | Purpose |
|---|---|---|---|
| Public-Subnet-A | `10.0.0.0/20` | AZ 1 | Public ALB and Bastion |
| Public-Subnet-B | `10.0.16.0/20` | AZ 2 | Public ALB |
| Web-Subnet-A | `10.0.32.0/20` | AZ 1 | Web EC2 |
| Web-Subnet-B | `10.0.48.0/20` | AZ 2 | Web EC2 |
| App-Subnet-A | `10.0.64.0/20` | AZ 1 | App EC2 |
| App-Subnet-B | `10.0.80.0/20` | AZ 2 | App EC2 |
| DB-Subnet-A | `10.0.96.0/20` | AZ 1 | RDS subnet group |
| DB-Subnet-B | `10.0.112.0/20` | AZ 2 | RDS subnet group |

**Console steps:**

1. Open AWS Console and select the intended Region.
2. Search for **VPC**.
3. Open **Your VPCs** → **Create VPC**.
4. Choose **VPC only**.
5. Enter `ThreeTier-VPC` and `10.0.0.0/16`.
6. Create the VPC.
7. Open **Subnets** → **Create subnet**.
8. Select `ThreeTier-VPC`.
9. Create each subnet using the table above.
10. Verify each subnet shows the correct VPC, CIDR and AZ.

**Validation:** No CIDR may overlap another subnet. All eight subnets must belong to `ThreeTier-VPC`.

---

# 2. Create and attach the Internet Gateway

1. VPC Console → **Internet gateways** → **Create internet gateway**.
2. Name it `ThreeTier-IGW`.
3. Create it.
4. Select it → **Actions** → **Attach to a VPC**.
5. Select `ThreeTier-VPC`.
6. Attach it.

An Internet Gateway alone does not make a subnet public. The subnet also needs a route to the IGW and instances need public IPv4 addresses when direct inbound/outbound internet access is required.

---

# 3. Configure route tables and outbound access

## 3.1 Public route table

1. VPC → **Route tables** → **Create route table**.
2. Name: `Public-RT`.
3. VPC: `ThreeTier-VPC`.
4. Create.
5. Open **Routes** → **Edit routes** → **Add route**.
6. Destination: `0.0.0.0/0`.
7. Target: `ThreeTier-IGW`.
8. Save.
9. Open **Subnet associations** → **Edit subnet associations**.
10. Associate only `Public-Subnet-A` and `Public-Subnet-B`.

## 3.2 Private route tables

Create three separate route tables:

- `Web-RT`, associated only with Web-Subnet-A and Web-Subnet-B.
- `App-RT`, associated only with App-Subnet-A and App-Subnet-B.
- `DB-RT`, associated only with DB-Subnet-A and DB-Subnet-B.

Do not add a route to the Internet Gateway in these private route tables.

## 3.3 NAT Gateway decision

Private EC2 instances may need outbound access for `dnf` package installation and updates.

**Option A – NAT Gateway (simple for this lab):**

1. Allocate an Elastic IP in VPC → **Elastic IPs**.
2. Create a NAT Gateway in `Public-Subnet-A`.
3. Wait until NAT Gateway state is **Available**.
4. Add `0.0.0.0/0` → NAT Gateway to `Web-RT` and `App-RT`.
5. Do not add this route to `DB-RT` unless there is a specific, justified database maintenance requirement.

For higher availability, create a NAT Gateway in each AZ and route each private subnet to the NAT Gateway in its own AZ. NAT Gateways are billable.

**Option B – No NAT Gateway:**

Use appropriate VPC endpoints, private package mirrors, or another controlled software-delivery method. S3 and Systems Manager endpoints can help with specific services, but they do not automatically provide general access to public package repositories. Do not assume `dnf update` will work without a valid egress path.

## 3.4 Enable public IPv4 assignment for the public subnet

For the public subnet used by Bastion, confirm **Auto-assign public IPv4 address** is enabled if you want to connect directly over SSH. This setting is separate from the route table.

**Validation:**

- Public-RT has `10.0.0.0/16 → local` and `0.0.0.0/0 → IGW`.
- Web-RT and App-RT have local routes and, if NAT is used, a default route to NAT.
- DB-RT has the local route and no internet default route.
- Each route table is associated with the intended subnets only.

---

# 4. Create Security Groups

Security Groups are stateful virtual firewalls. Use Security Group references as sources where possible instead of broad CIDR ranges.

Create these groups in `ThreeTier-VPC`.

## 4.1 Bastion-SG

Inbound:
- SSH TCP 22 from **your current public IP address /32 only**, if using SSH.

Outbound:
- Allow the required outbound traffic. The default all-outbound rule is acceptable for this controlled lab.

Do not use `0.0.0.0/0` as the SSH source.

## 4.2 Public-ALB-SG

Inbound:
- HTTP TCP 80 from `0.0.0.0/0` for a basic HTTP lab.
- For production, use HTTPS TCP 443 and configure an ACM certificate; redirect HTTP to HTTPS.

Outbound:
- HTTP TCP 80 to `Web-SG` (or retain default outbound while validating).

## 4.3 Web-SG

Inbound:
- HTTP TCP 80 from `Public-ALB-SG`.
- Do not add public SSH. Use Systems Manager or a tightly controlled administrative path.

Outbound:
- HTTP TCP 80 to `Internal-ALB-SG` for Web-to-App forwarding.
- HTTPS TCP 443 if the instance needs external package access through NAT.
- Other required outbound ports only.

## 4.4 Internal-ALB-SG

Inbound:
- HTTP TCP 80 from `Web-SG`.

Outbound:
- HTTP TCP 80 to `App-SG`.

## 4.5 App-SG

Inbound:
- HTTP TCP 80 from `Internal-ALB-SG`.
- For a PHP-FPM design, Web Nginx may connect to the App Nginx service over HTTP. Keep this port restricted to the Internal ALB and Web tier as the design requires.

Outbound:
- MySQL TCP 3306 to `DB-SG`.
- HTTPS TCP 443 if required for package access through NAT.

## 4.6 DB-SG

Inbound:
- MySQL/Aurora TCP 3306 from `App-SG` only.

Do not allow database access from `0.0.0.0/0`, the public ALB, or the Bastion unless a temporary, specifically approved administrative task requires it.

**Validation:** Review each Security Group after creation. Confirm the source is the intended Security Group ID, not a similarly named group in another VPC.

---

# 5. Create the RDS DB subnet group

1. Open **RDS**.
2. Choose **Subnet groups** → **Create DB subnet group**.
3. Name: `db-subnet-group`.
4. Description: `Private subnets for ThreeTier MySQL`.
5. VPC: `ThreeTier-VPC`.
6. Select the two DB subnets: `DB-Subnet-A` and `DB-Subnet-B`.
7. Create.

RDS DB subnet groups need subnets in at least two AZs so RDS can support Multi-AZ configurations.

---

# 6. Create Amazon RDS for MySQL

1. RDS → **Databases** → **Create database**.
2. Choose **Standard create**.
3. Engine: **MySQL**.
4. Choose an engine version supported in your Region.
5. Select a template appropriate for a lab or production; review the cost implications.
6. DB instance identifier: `ThreeTier-MySQL`.
7. Set a strong master username and password. Store the password securely; do not put it in source code.
8. Select an instance class appropriate for the workload and budget.
9. Storage: choose a suitable size; enable storage autoscaling only if appropriate and understood.
10. Connectivity:
    - VPC: `ThreeTier-VPC`
    - DB subnet group: `db-subnet-group`
    - Public access: **No**
    - VPC security group: `DB-SG`
    - Port: `3306`
11. Availability: choose Multi-AZ if required and affordable. A lab can use Single-AZ, but it does not provide the same availability.
12. Initial database name: optionally `threetierdb`.
13. Review backup retention, encryption, monitoring and deletion protection.
14. Create database.
15. Wait until status is **Available**.

Record the RDS endpoint from the Connectivity & security section. It will look similar to:

```text
three-tier-mysql.xxxxxxxxxxxx.ap-south-1.rds.amazonaws.com
```

Do not use the example endpoint. Use your actual endpoint.

**Validation:** Confirm the RDS instance is Available, Public access is No, the VPC and subnet group are correct, and DB-SG allows TCP 3306 from App-SG.

---

# 7. Create the Bastion EC2 instance

A Bastion is an administrative jump host. Prefer Systems Manager Session Manager where possible; it avoids opening inbound SSH and avoids copying PEM files to the Bastion.

## 7.1 Launch configuration

1. EC2 → **Instances** → **Launch instances**.
2. Name: `Bastion-Host`.
3. AMI: **Amazon Linux 2023**.
4. Instance type: choose an eligible, low-cost type available in your Region.
5. Key pair: select or create a key pair and download the private key safely.
6. Network:
   - VPC: `ThreeTier-VPC`
   - Subnet: `Public-Subnet-A`
   - Auto-assign public IP: Enable
   - Security Group: `Bastion-SG`
7. Storage: use the minimum suitable encrypted EBS volume.
8. Launch.

## 7.2 Connect

From Windows PowerShell, use your actual key path and Bastion public IP:

```powershell
ssh -i "C:\Users\YOUR_USERNAME\Downloads\ThreeTier.pem" ec2-user@BASTION_PUBLIC_IP
```

If SSH reports an unprotected private-key file, correct the Windows file permissions or use the supported SSH client guidance for Windows. Do not paste the private key into chat.

## 7.3 If this lab already uses a key on Bastion

The supplied project summary says `ThreeTier.pem` was transferred to Bastion and permission was set:

```bash
chmod 400 ~/ThreeTier.pem
```

This is a lab-specific arrangement, not the preferred production pattern. Do not repeat key transfers unnecessarily. Remove the key from Bastion after the lab if it is no longer required.

---

# 8. Create the base Application EC2 instance

This guide uses a sample PHP application tier. If the actual project uses a different backend runtime, substitute the matching runtime and deployment steps.

1. EC2 → **Launch instances**.
2. Name: `App-Server-Base`.
3. AMI: **Amazon Linux 2023**.
4. Instance type: choose a suitable low-cost type.
5. Key pair: use the selected key pair only if SSH administration is required.
6. Network:
   - VPC: `ThreeTier-VPC`
   - Subnet: `App-Subnet-A`
   - Auto-assign public IP: Disable
   - Security Group: `App-SG`
7. Launch.

## 8.1 Connect to the private App instance

If using the PEM-on-Bastion lab setup:

```bash
ssh -i ~/ThreeTier.pem ec2-user@APP_PRIVATE_IP
```

Replace `APP_PRIVATE_IP` with the actual private IPv4 address shown in EC2.

If you are using Session Manager, connect through Systems Manager instead.

## 8.2 Check the operating system

```bash
cat /etc/os-release
```

Confirm it identifies Amazon Linux 2023.

## 8.3 Update packages

```bash
sudo dnf update -y
```

If this hangs or times out, stop and troubleshoot routing, NAT, DNS, Security Group egress, Network ACLs and VPC endpoints. Do not repeatedly run the command without fixing connectivity.

## 8.4 Install the sample App Tier packages

```bash
sudo dnf install -y nginx php php-fpm php-mysqlnd mariadb105
```

If a package name is unavailable in your enabled AL2023 repositories, check the available package name with:

```bash
dnf search php
dnf search mariadb
```

Do not switch to Ubuntu commands.

## 8.5 Start services

```bash
sudo systemctl enable --now nginx
sudo systemctl enable --now php-fpm
```

Verify:

```bash
sudo systemctl status nginx
sudo systemctl status php-fpm
```

Both should show:

```text
Active: active (running)
```

Press `q` to exit the status view.

## 8.6 Create a basic application-tier test page

```bash
sudo mkdir -p /usr/share/nginx/html
```

```bash
echo '<h1>Application Tier Working</h1>' | sudo tee /usr/share/nginx/html/index.html
```

Test locally:

```bash
curl -i http://localhost/
```

Expected HTTP status: `200 OK`, with the test HTML in the response.

This confirms Nginx is responding locally. It does not yet prove RDS connectivity or complete Web-to-App integration.

---

# 9. Create the base Web EC2 instance

1. EC2 → **Launch instances**.
2. Name: `Web-Server-Base`.
3. AMI: **Amazon Linux 2023**.
4. Instance type: choose a suitable low-cost type.
5. Key pair: select the required key pair if SSH is needed.
6. Network:
   - VPC: `ThreeTier-VPC`
   - Subnet: `Web-Subnet-A`
   - Auto-assign public IP: Disable
   - Security Group: `Web-SG`
7. Launch.

Connect using the approved administration method.

## 9.1 Install Nginx

```bash
sudo dnf update -y
```

```bash
sudo dnf install -y nginx
```

Start and enable:

```bash
sudo systemctl enable --now nginx
```

Verify:

```bash
sudo systemctl status nginx
```

## 9.2 Create the Web Tier test page

```bash
echo '<h1>Web Tier Working Successfully!</h1>' | sudo tee /usr/share/nginx/html/index.html
```

Test:

```bash
curl -i http://localhost/
```

Expected: HTTP `200 OK` and the HTML page.

To test the private IP from another instance, the source instance must be allowed by Web-SG and routing must be correct.

---

# 10. Configure Web-to-App communication

The Web tier must forward dynamic application requests to the internal application tier. A static Nginx page alone does not create a three-tier application.

This sample uses Nginx on the Web tier and an Internal ALB to reach the App tier.

## 10.1 Confirm the App service responds

From the Web instance, test the Internal ALB only after it has been created and its listener/target group are configured:

```bash
curl -i http://INTERNAL_ALB_DNS/
```

Replace the placeholder with the actual internal ALB DNS name. This request should return the App Tier test page.

## 10.2 Configure Web Nginx as a reverse proxy

Back up the default configuration:

```bash
sudo cp -a /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
```

Create a site configuration file:

```bash
sudo tee /etc/nginx/conf.d/app-proxy.conf > /dev/null <<'EOF'
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://INTERNAL_ALB_DNS;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF
```

Before testing, replace `INTERNAL_ALB_DNS` in the file with the actual internal ALB DNS name. Do not leave the placeholder.

Check syntax:

```bash
sudo nginx -t
```

If successful, reload:

```bash
sudo systemctl reload nginx
```

Test locally:

```bash
curl -i http://localhost/
```

The response should now come from the App tier through the Internal ALB. If you want to serve static assets directly from Web Nginx, configure a dedicated static path rather than proxying every path.

---

# 11. Test Application Tier to RDS connectivity

## 11.1 Confirm RDS details

From RDS → Databases → `ThreeTier-MySQL`, record:

- Endpoint
- Port (normally 3306)
- Database name
- Master username or application database username

Do not share the password in screenshots or chat.

## 11.2 Confirm network rules

- App-SG outbound permits TCP 3306 to DB-SG.
- DB-SG inbound permits TCP 3306 from App-SG.
- RDS is in the same VPC or connected network.
- RDS is not publicly accessible.
- DB subnet group contains the two private DB subnets.

## 11.3 Test the TCP port from App EC2

Install the MySQL client if not already installed:

```bash
sudo dnf install -y mariadb105
```

Test the port:

```bash
nc -vz RDS_ENDPOINT 3306
```

Replace `RDS_ENDPOINT` with the real endpoint.

If `nc` is not installed, install the package that provides it using the AL2023 repository, or use the MySQL client connection test below.

A successful TCP test indicates the network path is open; it does not prove the database username/password is valid.

## 11.4 Connect to MySQL

```bash
mysql -h RDS_ENDPOINT -P 3306 -u DB_USERNAME -p
```

Replace placeholders. Enter the password only at the password prompt.

After connecting:

```sql
SHOW DATABASES;
```

Select your database:

```sql
USE threetierdb;
```

Create a test table:

```sql
CREATE TABLE IF NOT EXISTS connection_test (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(150) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert a row:

```sql
INSERT INTO connection_test (message)
VALUES ('Application EC2 connected to Amazon RDS');
```

Read it:

```sql
SELECT * FROM connection_test;
```

Exit:

```sql
EXIT;
```

If authentication fails, verify credentials and database grants. If the connection times out, inspect routing and Security Groups before changing database credentials.

---

# 12. Configure a PHP-FPM sample application on App EC2

This is a simple proof-of-connectivity application. It demonstrates the App tier talking to RDS. Do not use hard-coded credentials in a real project.

## 12.1 Configure Nginx to pass PHP to PHP-FPM

Create a dedicated server configuration:

```bash
sudo tee /etc/nginx/conf.d/app-php.conf > /dev/null <<'EOF'
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass 127.0.0.1:9000;
    }

    location ~ /\. {
        deny all;
    }
}
EOF
```

Check the PHP-FPM listening address:

```bash
sudo grep -E '^(listen|user|group)' /etc/php-fpm.d/www.conf
```

For this sample configuration, PHP-FPM must listen on `127.0.0.1:9000`. If the file uses a Unix socket, either change it to `127.0.0.1:9000` or update Nginx's `fastcgi_pass` to the actual socket path. Keep the Nginx and PHP-FPM settings consistent.

Validate and reload:

```bash
sudo nginx -t
sudo systemctl restart php-fpm
sudo systemctl reload nginx
```

## 12.2 Create a PHP runtime test

```bash
sudo tee /usr/share/nginx/html/info.php > /dev/null <<'EOF'
<?php
echo "PHP is running on the Application Tier";
?>
EOF
```

Test locally:

```bash
curl -i http://localhost/info.php
```

Expected: HTTP `200 OK` and the text `PHP is running on the Application Tier`.

Remove the test file after verification:

```bash
sudo rm -f /usr/share/nginx/html/info.php
```

Do not leave `phpinfo()` or diagnostic pages publicly accessible.

## 12.3 Store database configuration securely

For a learning lab, use a root-owned environment file with restricted permissions. For production, prefer AWS Secrets Manager or Systems Manager Parameter Store with IAM permissions.

Example file:

```bash
sudo install -m 600 -o root -g root /dev/null /etc/three-tier-db.env
```

Edit it:

```bash
sudo vi /etc/three-tier-db.env
```

Add the following, replacing the placeholders:

```text
DB_HOST=RDS_ENDPOINT
DB_PORT=3306
DB_NAME=threetierdb
DB_USER=APP_DB_USER
DB_PASSWORD=REPLACE_WITH_SECRET
```

Do not put real credentials in a Git repository or a shared document. The simple PHP example below reads this file only when run through an appropriately configured service; do not assume a web worker can read a root-only file. For a real deployment, inject secrets through a secure service configuration with a dedicated application user and minimal file permissions.

For a classroom connectivity test, you may instead use a temporary local script run from the shell and remove it immediately after testing. Avoid exposing credentials through a web-accessible PHP file.

---

# 13. Create AMIs

Create AMIs only after the base instances are correctly configured and tested.

## 13.1 Web AMI

1. EC2 → Instances.
2. Select `Web-Server-Base`.
3. Actions → Image and templates → Create image.
4. Name: `WebTier-AMI`.
5. Description: `Configured Amazon Linux 2023 Web Tier`.
6. Leave **No reboot** unchecked for a consistent image unless you understand the filesystem consistency implications.
7. Create image.
8. EC2 → AMIs → Owned by me.
9. Wait for status **Available**.

## 13.2 App AMI

Repeat for `App-Server-Base`:

- Name: `AppTier-AMI`
- Description: `Configured Amazon Linux 2023 Application Tier`

Wait until it is **Available**.

**Important:** AMIs include EBS snapshots and can incur storage charges. Do not delete base instances until the AMIs and subsequent Auto Scaling instances have been verified.

---

# 14. Create Launch Templates

Launch Templates define how Auto Scaling launches replacement EC2 instances.

## 14.1 Web Launch Template

1. EC2 → Launch Templates → Create launch template.
2. Name: `Web-Launch-Template`.
3. AMI: `WebTier-AMI`.
4. Instance type: select a type supported by your account and budget.
5. Key pair: select only if required for your administration method.
6. Network interface/Security Group: `Web-SG`.
7. Do not hard-code a subnet in the template if the ASG will select two Web subnets.
8. Configure storage and IAM instance profile as required.
9. Create.

## 14.2 App Launch Template

Create:

- Name: `App-Launch-Template`
- AMI: `AppTier-AMI`
- Security Group: `App-SG`
- Instance type: suitable type
- No public IP assignment
- IAM instance profile if the instance needs AWS service access

Do not put database passwords or PEM private keys into User Data or the Launch Template.

---

# 15. Create Target Groups

Create Target Groups before creating the Load Balancers and Auto Scaling Groups.

## 15.1 Web-TG

1. EC2 → Target Groups → Create target group.
2. Target type: **Instances**.
3. Name: `Web-TG`.
4. Protocol: HTTP.
5. Port: 80.
6. VPC: `ThreeTier-VPC`.
7. Health check protocol: HTTP.
8. Health check path: `/`.
9. Create.

Do not manually register the base instance if the ASG will manage target registration.

## 15.2 App-TG

Create:

- Target type: Instances
- Name: `App-TG`
- Protocol: HTTP
- Port: 80
- VPC: `ThreeTier-VPC`
- Health check path: `/`

**Health check requirement:** The App target must return a successful HTTP response on `/`. If it does not, create a dedicated health endpoint and set the Target Group health check path to it. A target that fails health checks will not receive normal traffic.

---

# 16. Create the Internal Application Load Balancer

The Internal ALB routes Web-tier traffic to App-tier instances.

1. EC2 → Load Balancers → Create Load Balancer.
2. Choose **Application Load Balancer**.
3. Name: `ThreeTier-Internal-ALB`.
4. Scheme: **Internal**.
5. IP address type: IPv4.
6. VPC: `ThreeTier-VPC`.
7. Select `App-Subnet-A` and `App-Subnet-B`.
8. Security Group: `Internal-ALB-SG`.
9. Listener: HTTP port 80.
10. Default action: forward to `App-TG`.
11. Create and wait until state is **Active**.

Record the Internal ALB DNS name. Configure Web Nginx to proxy to this DNS name, as described in Step 10.

---

# 17. Create the Public Application Load Balancer

1. EC2 → Load Balancers → Create Load Balancer.
2. Choose **Application Load Balancer**.
3. Name: `ThreeTier-Public-ALB`.
4. Scheme: **Internet-facing**.
5. IP address type: IPv4.
6. VPC: `ThreeTier-VPC`.
7. Select `Public-Subnet-A` and `Public-Subnet-B`.
8. Security Group: `Public-ALB-SG`.
9. Listener: HTTP port 80.
10. Default action: forward to `Web-TG`.
11. Create and wait until state is **Active**.

For production, configure HTTPS with an ACM certificate and redirect HTTP to HTTPS. Do not treat plain HTTP as suitable for transmitting credentials or sensitive user data.

---

# 18. Create Auto Scaling Groups

Create the Load Balancers and Target Groups first. Then create the ASGs and attach the correct Target Group.

## 18.1 Web-ASG

1. EC2 → Auto Scaling Groups → Create Auto Scaling group.
2. Name: `Web-ASG`.
3. Launch Template: `Web-Launch-Template`.
4. Select VPC: `ThreeTier-VPC`.
5. Select `Web-Subnet-A` and `Web-Subnet-B`.
6. Desired capacity: 1.
7. Minimum capacity: 1.
8. Maximum capacity: 4.
9. Attach to an existing load balancer.
10. Choose `Web-TG`.
11. Enable ELB health checks.
12. Configure a scaling policy if required. For example, target tracking on average CPU can be added after basic health is confirmed.
13. Review and create.

## 18.2 App-ASG

Repeat:

- Name: `App-ASG`
- Launch Template: `App-Launch-Template`
- Subnets: `App-Subnet-A`, `App-Subnet-B`
- Desired: 1
- Minimum: 1
- Maximum: 4
- Target Group: `App-TG`
- Enable ELB health checks

**Important:** ASG desired/min/max values control instance count, not application correctness. Confirm the launched instances boot correctly and pass Target Group health checks.

---

# 19. End-to-end testing

Perform these checks in order.

## 19.1 Check EC2 instances

EC2 → Instances:

- Base instances remain available until final verification is complete.
- Web-ASG has the desired number of running instances.
- App-ASG has the desired number of running instances.
- Auto Scaling instances are in the expected private subnets.
- Web and App instances have no public IPv4 address.

## 19.2 Check Target Groups

EC2 → Target Groups:

- `Web-TG`: registered ASG targets should become **Healthy**.
- `App-TG`: registered ASG targets should become **Healthy**.

If targets are unhealthy, inspect the health-check reason, instance service, port, path, Security Groups, NACLs and route tables.

## 19.3 Check Internal ALB

From a Web EC2 instance, run:

```bash
curl -i http://INTERNAL_ALB_DNS/
```

Replace the placeholder with the actual internal ALB DNS name.

Expected: HTTP success and the App Tier response.

## 19.4 Check Public ALB

1. EC2 → Load Balancers.
2. Select `ThreeTier-Public-ALB`.
3. Copy its DNS name.
4. Open `http://PUBLIC_ALB_DNS/` in a browser or run:

```bash
curl -i http://PUBLIC_ALB_DNS/
```

Expected: HTTP success and the response from the application path configured behind Web Nginx.

## 19.5 Test database integration

Use the application-tier test described in Step 11. Confirm the application can read and write a test row in RDS. Do not expose database credentials or an administrative database endpoint to the browser.

## 19.6 Test Auto Scaling replacement

Do not terminate base instances. To test replacement:

1. Confirm each ASG has one healthy instance.
2. Identify an instance owned by `Web-ASG`.
3. Terminate only that ASG-managed instance.
4. Watch the ASG Activity tab.
5. Confirm a replacement launches and becomes Healthy in `Web-TG`.
6. Repeat with an instance owned by `App-ASG`.
7. Confirm the application path works after replacement.

Never terminate the RDS instance or the only administrative host as part of this test.

---

# 20. Troubleshooting guide

## 20.1 `dnf update` hangs or times out

Likely causes:
- No NAT Gateway or valid outbound route.
- NAT Gateway is not Available.
- Private route table has no route to NAT.
- NAT Gateway is not in a public subnet with a route to the IGW.
- Security Group egress or Network ACL blocks traffic.
- DNS resolution or repository endpoint issue.

Check:

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

```bash
getent hosts amazonlinux.com
```

```bash
curl -I --connect-timeout 5 https://amazonlinux.com
```

DNS resolving does not prove HTTPS connectivity. Fix the route/egress path before retrying package installation.

## 20.2 `curl localhost` says connection refused

Check:

```bash
sudo systemctl status nginx
```

Start:

```bash
sudo systemctl enable --now nginx
```

Check whether Nginx listens on port 80:

```bash
sudo ss -lntp | grep ':80'
```

Check configuration:

```bash
sudo nginx -t
```

View logs:

```bash
sudo journalctl -u nginx --no-pager -n 50
```

## 20.3 SSH permission denied

Check:
- Correct username: `ec2-user` for Amazon Linux.
- Correct private key.
- Key pair matches the instance.
- Bastion-SG allows TCP 22 from your current public IP.
- App-SG allows SSH only from Bastion-SG if SSH is being used.
- Network routes and NACLs allow the connection.

Do not change SSH to `0.0.0.0/0` as a shortcut.

## 20.4 RDS connection timeout

Check:
- RDS status is Available.
- App EC2 and RDS are in the intended VPC/network.
- DB-SG inbound TCP 3306 source is App-SG.
- App-SG egress permits TCP 3306 to DB-SG.
- Correct RDS endpoint and port are used.
- NACLs and route tables are not blocking traffic.

A timeout usually points to a network path issue; an access-denied error usually points to authentication or database grants.

## 20.5 Target Group reports Unhealthy

Check:
- Instance service is running.
- Application listens on the Target Group port.
- Health check path returns HTTP success.
- Target Group uses the correct VPC and protocol.
- Instance Security Group permits traffic from the ALB Security Group.
- Application startup completes before health checks fail.

Useful commands:

```bash
sudo systemctl status nginx
```

```bash
curl -i http://localhost/
```

```bash
sudo ss -lntp
```

## 20.6 Nginx configuration test fails

Run:

```bash
sudo nginx -t
```

Read the exact file and line number in the error. Correct the configuration before reloading. Do not reload a broken configuration.

---

# 21. Final verification checklist

Mark each item only after checking it in AWS or on the instance.

## Network
- [ ] VPC CIDR is `10.0.0.0/16`.
- [ ] Eight non-overlapping subnets exist in two AZs.
- [ ] IGW is attached to the VPC.
- [ ] Public route table routes `0.0.0.0/0` to IGW.
- [ ] Private route tables are associated correctly.
- [ ] Private egress is deliberately configured or deliberately disabled.

## Security
- [ ] Bastion SSH is restricted to a trusted IP, or Session Manager is used.
- [ ] Web accepts HTTP only from Public-ALB-SG.
- [ ] Internal ALB accepts HTTP only from Web-SG.
- [ ] App accepts HTTP only from Internal-ALB-SG.
- [ ] RDS accepts MySQL only from App-SG.
- [ ] No private EC2 or RDS public access is enabled.
- [ ] Secrets are not committed to source control.

## Compute and database
- [ ] Bastion access works.
- [ ] Web Nginx is active and returns HTTP success.
- [ ] App service is active and returns HTTP success.
- [ ] App EC2 connects to RDS.
- [ ] Test row can be inserted and read.
- [ ] Web-to-App request succeeds.

## Load balancing and scaling
- [ ] Web-TG targets are Healthy.
- [ ] App-TG targets are Healthy.
- [ ] Internal ALB is Active and routes to App-TG.
- [ ] Public ALB is Active and routes to Web-TG.
- [ ] Web-ASG launches in both Web subnets.
- [ ] App-ASG launches in both App subnets.
- [ ] ASG replacement test succeeds.
- [ ] Public ALB DNS returns the expected application response.

---

# 22. Cleanup after the lab

If you no longer need the environment, delete resources carefully to stop ongoing charges. Export anything you need first.

A typical cleanup order is:

1. Reduce or delete Auto Scaling Groups.
2. Delete Load Balancers.
3. Delete Target Groups.
4. Delete Launch Templates.
5. Deregister AMIs and delete associated snapshots if no longer required.
6. Delete EC2 instances and Bastion.
7. Delete RDS only after taking any required final snapshot and confirming deletion protection settings.
8. Delete NAT Gateways and release unused Elastic IPs.
9. Delete DB subnet groups.
10. Delete Security Groups after dependent resources are gone.
11. Delete route tables, subnets, Internet Gateway and VPC.

AWS may prevent deletion while dependencies remain. Follow the console's dependency message rather than force-deleting unrelated resources.

---

# 23. Project completion criteria

The project is complete only when all of these are true:

1. A browser reaches the Public ALB.
2. Public ALB forwards to healthy Web targets.
3. Web Nginx forwards application requests to the Internal ALB.
4. Internal ALB forwards to healthy App targets.
5. App logic connects privately to RDS MySQL.
6. The application can perform a database read/write test.
7. Web and App Auto Scaling Groups replace a terminated ASG-managed instance.
8. Private EC2 instances and RDS are not directly exposed to the internet.

**Final note:** The supplied project summary identifies existing resources and earlier IP addresses, but those details must be rechecked in the AWS Console before commands are run. Private IPs can change if an instance is replaced. Use the current EC2 private IP and actual RDS/ALB endpoints shown in your account.
