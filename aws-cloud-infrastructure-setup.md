# AWS Cloud Infrastructure Setup Guide

A step-by-step guide for creating a VPC-based AWS network for a FastAPI application.

> **Region used in examples:** `ap-southeast-1` (Asia Pacific – Singapore). Choose one AWS Region and keep related resources in that Region.
>
> **Naming convention:** use lowercase kebab-case, include the project name, and describe the resource purpose. Example: `fastapi-vpc`, `fastapi-public-subnet-a`.

---

## 1. Plan the network

Create this network layout:

| Resource            | Name                       | IPv4 CIDR / setting                    |
| ------------------- | -------------------------- | -------------------------------------- |
| VPC                 | `fastapi-vpc`              | `10.0.0.0/16`                          |
| Public subnet       | `fastapi-public-subnet-a`  | `10.0.1.0/24`                          |
| Private subnet      | `fastapi-private-subnet-a` | `10.0.2.0/24`                          |
| Internet Gateway    | `fastapi-igw`              | Attach to `fastapi-vpc`                |
| Public route table  | `fastapi-public-rt`        | `0.0.0.0/0` → Internet Gateway         |
| Private route table | `fastapi-private-rt`       | Local route only initially             |
| Network ACL         | `fastapi-public-nacl`      | Associate with public subnet           |
| Network ACL         | `fastapi-private-nacl`     | Associate with private subnet          |
| Security group      | `fastapi-ec2-sg`           | Attach to the application EC2 instance |

### Understanding CIDR blocks

CIDR (Classless Inter-Domain Routing) describes an IP address range. The number after `/` determines how many bits identify the network. A smaller number means a larger address range.

- `10.0.0.0/16` is the VPC address range. It contains 65,536 total IPv4 addresses.
- `10.0.1.0/24` is a smaller range within the VPC. It contains 256 total addresses.
- `10.0.2.0/24` is another 256-address range within the same VPC.

AWS reserves 5 IPv4 addresses in each subnet, so a `/24` subnet has 251 usable IPv4 addresses for AWS resources.

The two `/24` subnet ranges do not overlap and both fit inside `10.0.0.0/16`.

---

## 2. Create the VPC

1. Open **AWS Console → VPC → Your VPCs**.
2. Choose **Create VPC**.
3. Select **VPC only**.
4. Enter:
   - **Name tag:** `fastapi-vpc`
   - **IPv4 CIDR:** `10.0.0.0/16`
   - **IPv6 CIDR:** No IPv6 CIDR block for this initial exercise.
   - **Tenancy:** Default
5. Choose **Create VPC**.

**Why:** A VPC is your logically isolated network in AWS. The VPC CIDR defines the private IPv4 address range available to its subnets and resources.

---

## 3. Create the public subnet

1. Open **VPC → Subnets → Create subnet**.
2. Select VPC: `fastapi-vpc`.
3. Enter:
   - **Subnet name:** `fastapi-public-subnet-a`
   - **Availability Zone:** choose an AZ in your selected Region, for example `ap-southeast-1a`.
   - **IPv4 subnet CIDR block:** `10.0.1.0/24`
4. Choose **Create subnet**.
5. Select the new subnet → **Actions → Edit subnet settings**.
6. Enable **Auto-assign public IPv4 address** and save.

**Why:** The public subnet will contain resources that need a direct route to and from the internet, such as a public-facing EC2 instance or load balancer. A subnet is considered public because its associated route table has a route to an Internet Gateway; enabling public IPv4 assignment gives launched instances a public address as well.

---

## 4. Create the private subnet

1. Open **VPC → Subnets → Create subnet**.
2. Select VPC: `fastapi-vpc`.
3. Enter:
   - **Subnet name:** `fastapi-private-subnet-a`
   - **Availability Zone:** use the same AZ for this introductory single-AZ setup, or choose another AZ if designing for availability.
   - **IPv4 subnet CIDR block:** `10.0.2.0/24`
4. Choose **Create subnet**.
5. Do **not** enable auto-assign public IPv4 for this subnet.

**Why:** The private subnet is for resources that should not be directly reachable from the public internet, such as a database. It will not have a default route to an Internet Gateway.

> A private subnet can still access the internet for outbound updates if you later add a NAT Gateway and a route to it. A NAT Gateway is not required for this initial setup.

---

## 5. Create and attach the Internet Gateway

1. Open **VPC → Internet Gateways → Create internet gateway**.
2. Set the name tag to `fastapi-igw`.
3. Choose **Create internet gateway**.
4. Select `fastapi-igw` → **Actions → Attach to a VPC**.
5. Select `fastapi-vpc` and attach it.

**Why:** An Internet Gateway connects the VPC to the internet. Attaching it alone does not make a subnet public; the subnet also needs a route to the gateway and instances need public IPv4 addresses.

---

## 6. Create the public route table

1. Open **VPC → Route Tables → Create route table**.
2. Enter:
   - **Name:** `fastapi-public-rt`
   - **VPC:** `fastapi-vpc`
3. Choose **Create route table**.
4. Select `fastapi-public-rt` → **Routes → Edit routes → Add route**.
5. Add:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Internet Gateway → `fastapi-igw`
6. Save changes.
7. Open **Subnet associations → Edit subnet associations**.
8. Select `fastapi-public-subnet-a` and save.

The route table should contain:

| Destination   | Target        |
| ------------- | ------------- |
| `10.0.0.0/16` | `local`       |
| `0.0.0.0/0`   | `fastapi-igw` |

**Why:** The `local` route allows communication within the VPC. The default route sends traffic for destinations outside the VPC through the Internet Gateway. Associating this table with the public subnet makes that subnet public.

---

## 7. Create the private route table

1. Open **VPC → Route Tables → Create route table**.
2. Enter:
   - **Name:** `fastapi-private-rt`
   - **VPC:** `fastapi-vpc`
3. Choose **Create route table**.
4. Keep the automatically created `10.0.0.0/16` → `local` route.
5. Open **Subnet associations → Edit subnet associations**.
6. Select `fastapi-private-subnet-a` and save.

For this initial setup, do **not** add `0.0.0.0/0` to the Internet Gateway.

The private route table should contain:

| Destination   | Target  |
| ------------- | ------- |
| `10.0.0.0/16` | `local` |

**Why:** This keeps the private subnet from having a direct internet route. If private instances later need outbound internet access, add a NAT Gateway in a public subnet and route `0.0.0.0/0` to that NAT Gateway.

---

## 8. Configure Network ACLs (NACLs)

A Network ACL is a subnet-level traffic filter. It is **stateless**, so inbound and outbound traffic must be allowed separately. NACL rules are evaluated in ascending rule-number order; the first matching rule is applied.

Each subnet is associated with one NACL at a time. A new subnet is automatically associated with the VPC's default NACL unless you associate a custom one.

### 8.1 Public NACL

1. Open **VPC → Network ACLs → Create network ACL**.
2. Name it `fastapi-public-nacl`.
3. Select VPC `fastapi-vpc` and create it.
4. Open **Subnet associations → Edit subnet associations**.
5. Associate `fastapi-public-subnet-a`.
6. Configure rules appropriate for the services you intend to expose.

For a simple learning setup, the default NACL's allow-all rules are often easier to start with. If you create a restrictive custom NACL, you must explicitly allow the required inbound and outbound traffic, including return/ephemeral ports.

## Network ACL (NACL) Rules

A Network ACL controls inbound and outbound traffic at the subnet level. Unlike Security Groups, NACLs are stateless, meaning inbound and outbound traffic must be explicitly allowed.

### Inbound Rules

| Rule # | Type            | Protocol | Port Range | Source              | Allow/Deny |
| -----: | --------------- | -------- | ---------- | ------------------- | ---------- |
|    100 | HTTP            | TCP      | 80         | `0.0.0.0/0`         | Allow      |
|    110 | HTTPS           | TCP      | 443        | `0.0.0.0/0`         | Allow      |
|    120 | SSH             | TCP      | 22         | `YOUR_PUBLIC_IP/32` | Allow      |
|    130 | Ephemeral Ports | TCP      | 1024-65535 | `0.0.0.0/0`         | Allow      |
|    `*` | All Traffic     | All      | All        | `0.0.0.0/0`         | Deny       |

### Outbound Rules

| Rule # | Type            | Protocol | Port Range | Destination | Allow/Deny |
| -----: | --------------- | -------- | ---------- | ----------- | ---------- |
|    100 | HTTP            | TCP      | 80         | `0.0.0.0/0` | Allow      |
|    110 | HTTPS           | TCP      | 443        | `0.0.0.0/0` | Allow      |
|    120 | Ephemeral Ports | TCP      | 1024-65535 | `0.0.0.0/0` | Allow      |
|    `*` | All Traffic     | All      | All        | `0.0.0.0/0` | Deny       |

### Rule Explanations

| Rule                         | Purpose                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------- |
| HTTP (80)                    | Allows incoming HTTP web traffic.                                               |
| HTTPS (443)                  | Allows secure HTTPS web traffic.                                                |
| SSH (22)                     | Allows remote server administration. Restrict access to your public IP address. |
| Ephemeral Ports (1024-65535) | Allows return traffic through temporary client-side ports.                      |
| `*` Deny                     | Automatically denies traffic that does not match any preceding rule.            |

### Important Notes

1. NACL rules are evaluated in ascending order by rule number. The first matching rule is applied.
2. NACLs are stateless, so inbound and outbound rules must be configured independently.
3. Replace `YOUR_PUBLIC_IP/32` with your actual public IPv4 address followed by `/32`.
4. The `*` rule is the default catch-all deny rule and cannot be deleted or modified.
5. These rules are an illustrative configuration for a public web server. Adapt them to your actual network requirements.
6. Security Groups should also be configured to restrict access to your EC2 instances.

**Recommendation:** For an initial learning environment, the default NACL (allow all inbound and outbound traffic) is sufficient. Use custom NACL rules when you have specific subnet-level traffic restrictions to enforce.

### 8.2 Private NACL

1. Create another Network ACL named `fastapi-private-nacl` in `fastapi-vpc`.
2. Associate `fastapi-private-subnet-a`.
3. Configure inbound and outbound rules for the private workloads and their required communication paths.

**Important:** Do not apply arbitrary restrictive rules before identifying the traffic your application needs. Because NACLs are stateless, an inbound allow rule does not automatically allow the response traffic. For an initial learning deployment, retaining the default NACL until you are ready to design explicit rules is a reasonable choice.

---

## 9. Create the EC2 security group

A security group is a resource-level virtual firewall. It is **stateful**, so response traffic for an allowed connection is automatically permitted.

1. Open **EC2 → Network & Security → Security Groups** (or **VPC → Security Groups**).
2. Choose **Create security group**.
3. Enter:
   - **Security group name:** `fastapi-ec2-sg`
   - **Description:** `Security group for FastAPI application EC2 instance`
   - **VPC:** `fastapi-vpc`
4. Add inbound rules for the initial SSH administration:

| Type | Protocol | Port | Source        | Purpose               |
| ---- | -------- | ---: | ------------- | --------------------- |
| SSH  | TCP      |   22 | My IP (`/32`) | Administrative access |

5. Leave outbound traffic at the default allow-all setting for this learning setup.
6. Create the security group.
7. Attach `fastapi-ec2-sg` to the EC2 instance that will run in `fastapi-public-subnet-a`.

When you configure a public web server later, add:

| Type  | Protocol | Port | Source      | Purpose                      |
| ----- | -------- | ---: | ----------- | ---------------------------- |
| HTTP  | TCP      |   80 | `0.0.0.0/0` | Public web traffic           |
| HTTPS | TCP      |  443 | `0.0.0.0/0` | Encrypted public web traffic |

Do not expose the FastAPI development port (commonly `8000`) directly to the public internet. Use a reverse proxy such as Nginx on ports 80/443.

**Why:** Security groups control which network traffic can reach or leave an individual resource. Use the narrowest practical inbound sources, especially for SSH.

---

## 10. Verify the network before launching or using EC2

Check each item:

- [ ] `fastapi-vpc` exists with CIDR `10.0.0.0/16`.
- [ ] `fastapi-public-subnet-a` exists with CIDR `10.0.1.0/24`.
- [ ] `fastapi-private-subnet-a` exists with CIDR `10.0.2.0/24`.
- [ ] `fastapi-igw` is attached to `fastapi-vpc`.
- [ ] `fastapi-public-rt` has `0.0.0.0/0` → `fastapi-igw`.
- [ ] `fastapi-public-rt` is associated with `fastapi-public-subnet-a`.
- [ ] `fastapi-private-rt` has only the local route for this initial design.
- [ ] `fastapi-private-rt` is associated with `fastapi-private-subnet-a`.
- [ ] The public subnet auto-assigns public IPv4 addresses.
- [ ] The private subnet does not auto-assign public IPv4 addresses.
- [ ] Each custom NACL is associated with the intended subnet, or the default NACL is intentionally retained.
- [ ] `fastapi-ec2-sg` is attached to the EC2 instance and SSH is restricted to your IP.

### Important networking distinction

A subnet is not public merely because its name says “public.” For an EC2 instance to be reachable over IPv4 from the internet, all of these must be true:

1. The subnet's associated route table has `0.0.0.0/0` pointing to an attached Internet Gateway.
2. The EC2 instance has a public IPv4 address or Elastic IP.
3. Its security group allows the required inbound traffic.
4. Its subnet NACL allows the inbound traffic and corresponding return traffic.

---

## 11. Recommended architecture

For this learning environment:

- **Public subnet:** EC2 running the FastAPI application behind Nginx.
- **Private subnet:** Database or other internal services, when you are ready to separate them.
- **Internet Gateway:** Public internet connectivity for the public subnet.
- **Security groups:** Restrict traffic between application and data resources.
- **NACLs:** Additional subnet-level traffic filtering.

For production, consider using multiple Availability Zones, private database subnets, backups, monitoring, and a NAT Gateway or other controlled egress solution if private resources need outbound internet access. A NAT Gateway has an ongoing cost, so account for it before creating one.
