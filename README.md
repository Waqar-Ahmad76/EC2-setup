# Provisioning My First AWS EC2 Instance

The first step of my hands-on Cloud & DevOps lab practice: setting up an AWS cloud environment and provisioning an Ubuntu EC2 instance. Instead of clicking through the default launch wizard, the focus was on getting the **security and networking fundamentals right from day one**, with cost control, key-based authentication, and least-privilege firewall rules.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![SSH](https://img.shields.io/badge/Access-SSH-4D4D4D?logo=gnubash&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Cloud%20Security-2E7D32)

---
**LinkedIn Post** [Here](https://lnkd.in/p/drw4sGfa)

## Table of Contents

- [Overview](#overview)
- [Instance Configuration](#instance-configuration)
- [Step 1 – Launch the Instance](#step-1--launch-the-instance)
- [Step 2 – Create and Secure the Key Pair](#step-2--create-and-secure-the-key-pair)
- [Step 3 – Configure the Security Group](#step-3--configure-the-security-group)
- [Step 4 – Connect over SSH](#step-4--connect-over-ssh)
- [Screenshots](#screenshots)
- [Cost Control Tips](#cost-control-tips)
- [Troubleshooting](#troubleshooting)
- [Key Learnings](#key-learnings)
- [Next Steps](#next-steps)
- [Acknowledgments](#acknowledgments)

---

## Overview

```
  Local Terminal
       │  ssh -i key.pem ubuntu@<PUBLIC_IP>
       ▼
  Security Group
   ├─ 22  (SSH)   → My IP only
   ├─ 80  (HTTP)  → Anywhere
   └─ 443 (HTTPS) → Anywhere
       │
       ▼
  EC2 Instance (Ubuntu, t3.micro, gp3)
```

---

## Instance Configuration

| Setting            | Value                    | Why                                              |
|--------------------|--------------------------|--------------------------------------------------|
| AMI                | Ubuntu Server            | Widely used, well-documented Linux distribution  |
| Architecture       | x86_64                   | Broad software and package compatibility         |
| Instance type      | t3.micro                 | Free-tier eligible, enough for lab workloads     |
| CPU credits        | Standard                 | Prevents unexpected charges from burst usage     |
| Root volume        | gp3                      | Cheaper and faster baseline than gp2             |
| Key pair           | RSA (`.pem`)             | Key-based SSH authentication, no passwords       |
| SSH (22)           | My IP only               | Limits admin access to a single trusted source   |
| HTTP / HTTPS       | 0.0.0.0/0                | Ready for upcoming web deployments               |

---

## Step 1 – Launch the Instance

1. Open the AWS Console and go to **EC2 → Launch instance**.
2. Give the instance a descriptive **Name** tag.
3. Select an **Ubuntu Server** AMI with **64-bit (x86)** architecture.
4. Choose the **t3.micro** instance type.
5. Under **Configure storage**, set the root volume type to **gp3**.
6. Under **Advanced details → Credit specification**, select **Standard** (t3 instances default to *Unlimited*, which can incur extra charges if CPU credits run out).

---

## Step 2 – Create and Secure the Key Pair

1. In the **Key pair (login)** section, choose **Create new key pair**.
2. Select **RSA** as the type and **.pem** as the format, then download it.
3. Restrict the private key's permissions so only your user can read it (SSH refuses keys that are too open):

```bash
chmod 400 your-key.pem
ls -l your-key.pem
# -r-------- 1 user user ... your-key.pem
```

> **Keep the `.pem` file private.** Never commit it to Git or share it. Add `*.pem` to your `.gitignore`.

---

## Step 3 – Configure the Security Group

Create a new Security Group with these inbound rules:

| Type  | Protocol | Port | Source          |
|-------|----------|------|-----------------|
| SSH   | TCP      | 22   | My IP           |
| HTTP  | TCP      | 80   | 0.0.0.0/0, ::/0 |
| HTTPS | TCP      | 443  | 0.0.0.0/0, ::/0 |

Outbound rules are left at the default (all traffic allowed) so the instance can download updates and packages.

> If your home IP changes, SSH access will stop working until you update the SSH rule with your new IP.

---

## Step 4 – Connect over SSH

Once the instance state shows **Running** and status checks pass, copy its **Public IPv4 address** and connect:

```bash
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

Type `yes` when asked to confirm the host fingerprint. Then verify the environment:

```bash
whoami          # ubuntu
uname -m        # x86_64
lsb_release -a  # Ubuntu version
df -h /         # root volume size
```

Update the system packages:

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Screenshots

### 1. Launching the Instance – Name and Settings
<img width="1280" alt="EC2 launch configuration" src="https://github.com/user-attachments/assets/bb34646a-77d3-434d-bf5f-6908e8d860c1" />


### 2. SSH Connection from the Terminal
<img width="1280" alt="SSH into EC2 instance" src="https://github.com/user-attachments/assets/85e6d7f4-88c3-4c89-b633-f36071d8bf88" />

---

## Cost Control Tips

- **Stop** the instance when not in use; you are not billed for compute while it's stopped (storage is still billed).
- **Terminate** instances you no longer need, and check that the EBS volume is deleted too.
- Keep CPU credits on **Standard** for burstable instances.
- Set up an **AWS Budget** with an email alert to catch unexpected charges early.

---

## Troubleshooting

| Problem | Likely Cause / Fix |
|---|---|
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Run `chmod 400 your-key.pem` |
| `Permission denied (publickey)` | Wrong key file or wrong username (Ubuntu AMIs use `ubuntu`) |
| `Connection timed out` | SSH rule doesn't match your current IP, or instance isn't running |
| Public IP changed | Happens after stop/start; use the new IP or attach an Elastic IP |

---

## Key Learnings

- Choosing instance type, architecture, and storage with cost in mind
- Why burstable instances' CPU credit mode matters for billing
- How key-based SSH authentication works and why private key permissions matter
- Applying least privilege with Security Groups: SSH limited to a single IP
- Preparing a server's network rules ahead of web deployments

---

## Next Steps

- [ ] Deploy containerized workloads (Docker) onto the instance
- [ ] Automate provisioning (e.g. user data scripts, AWS CLI, or Terraform)

---

## Acknowledgments

Thanks to **Pakistan Japan Centre**, **Plus W株式会社**, and **Hafiz Muhammad Umair Munir** for their guidance and support.

---

**Tags:** `AWS` `EC2` `Cloud Computing` `DevOps` `Linux` `Cloud Security` `Learning in Public`
