# 🏠 Cyber Security Home Lab — Setup Guide

A complete guide to building a personal cyber security home lab using free/open-source tools. Designed for students and IT professionals looking to practise security skills in a safe, isolated environment.

> This is the lab setup I use to practise alongside my **Master of Cyber Security** at Charles Darwin University.

---

## Lab Overview

```
Host Machine (Windows 10/11 or Linux)
└── Hypervisor: VirtualBox (free) or VMware Workstation
    ├── pfSense VM          ← Firewall / router / VPN
    ├── Windows Server 2019 ← Active Directory, DNS, DHCP
    ├── Windows 10 Client   ← Domain-joined workstation
    ├── Kali Linux          ← Attacker / pentesting machine
    └── Ubuntu Server       ← Web server / SIEM / logging
```

---

## What You Can Practise

| Skill | How |
|-------|-----|
| Active Directory admin | Set up AD DS, create users, OUs, GPOs |
| Firewall configuration | Configure pfSense rules, VLANs, VPN |
| Network scanning | Use Nmap, Wireshark on isolated lab network |
| Vulnerability scanning | Run OpenVAS / Greenbone against lab VMs |
| Log monitoring (SIEM) | Forward logs to Wazuh or ELK Stack |
| Incident response | Simulate attacks, analyse logs, respond |
| Endpoint hardening | Apply Group Policy hardening to Windows VMs |
| MFA & identity | Configure Azure AD free tier with lab tenant |

---

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 8 GB | 16–32 GB |
| CPU | 4 cores | 8+ cores (with VT-x/AMD-V) |
| Storage | 200 GB HDD | 500 GB SSD |
| Hypervisor | VirtualBox 7.x | VMware Workstation Pro |

---

## Setup Guide

### Step 1 — Install VirtualBox

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install virtualbox virtualbox-ext-pack

# Windows: download from https://www.virtualbox.org/
```

Create an **isolated internal network** in VirtualBox: `File → Tools → Network Manager → Host-Only Networks`  
Name it: `LabNet` | IP: `10.0.0.0/24`

---

### Step 2 — Deploy pfSense (Firewall)

1. Download pfSense CE ISO from [pfsense.org](https://www.pfsense.org/download/)
2. Create VM: 1 CPU, 1 GB RAM, 8 GB disk
3. Add 2 network adapters:
   - **Adapter 1** → NAT (WAN — internet access)
   - **Adapter 2** → Host-Only `LabNet` (LAN — lab network)
4. Install pfSense, set LAN IP to `10.0.0.1`
5. Access pfSense web GUI at `https://10.0.0.1`

**Key pfSense configurations:**
```
LAN rules:
- Allow LAN → internet (HTTP/HTTPS)
- Block inter-VLAN by default
- Log all blocked traffic

DNS: Enable DNS Resolver, enable DNSSEC
VPN: Set up OpenVPN for remote lab access
```

---

### Step 3 — Windows Server 2019 (Domain Controller)

1. Download Windows Server 2019 Evaluation (180-day free) from Microsoft
2. Create VM: 2 CPU, 4 GB RAM, 60 GB disk, `LabNet` adapter
3. Set static IP: `10.0.0.10`
4. Install Active Directory Domain Services (AD DS)

```powershell
# Install AD DS role
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest -DomainName "lab.local" -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force)
```

5. Configure DNS to point to `10.0.0.10`
6. Create test users, OUs, and Group Policies

---

### Step 4 — Kali Linux (Attack Machine)

1. Download Kali Linux from [kali.org](https://www.kali.org/get-kali/)
2. Create VM: 2 CPU, 4 GB RAM, 40 GB disk, `LabNet` adapter
3. Set IP: `10.0.0.50` (or DHCP)

**Essential tools pre-installed in Kali:**
```
nmap        - network scanning
wireshark   - packet analysis
metasploit  - exploitation framework
burpsuite   - web app testing
john        - password cracking
hashcat     - GPU password cracking
responder   - LLMNR/NBT-NS poisoning
bloodhound  - AD attack path mapping
```

---

### Step 5 — Wazuh SIEM (Log Monitoring)

Wazuh is a free, open-source SIEM. Deploy on Ubuntu Server:

```bash
# Quick install (all-in-one)
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Access dashboard at `https://10.0.0.30:443`  
Install Wazuh agents on Windows VMs to forward event logs.

---

## Lab Exercises

### Exercise 1 — Active Directory Enumeration
```bash
# From Kali, enumerate AD (with valid credentials)
enum4linux -a 10.0.0.10
ldapsearch -x -H ldap://10.0.0.10 -b "dc=lab,dc=local"
```
**Goal:** Understand what information an attacker can gather from AD. Then harden it.

### Exercise 2 — Password Spray Detection
```bash
# Simulate from Kali (use test accounts only)
hydra -L users.txt -p "Winter2024!" smb://10.0.0.10
```
**Goal:** Observe Event ID 4625 in Windows Security logs. Configure account lockout policy.

### Exercise 3 — Firewall Rule Analysis
- Attempt to reach internet from lab VMs with firewall disabled
- Enable pfSense rules and observe blocked traffic in logs
- Practice writing rules to allow only necessary traffic

### Exercise 4 — Log Analysis
- Generate login failures, successful logins, account creation events
- View in Wazuh SIEM dashboard
- Create a custom alert for 5+ failed logins in 60 seconds

---

## Network Diagram

```
Internet
    │
[pfSense VM]  10.0.0.1
    │  LabNet (10.0.0.0/24)
    ├── [Windows Server DC]   10.0.0.10
    ├── [Windows 10 Client]   10.0.0.20  (DHCP)
    ├── [Ubuntu SIEM/Wazuh]   10.0.0.30
    └── [Kali Linux]          10.0.0.50
```

---

## Resources

- [TryHackMe](https://tryhackme.com) — guided learning paths (SOC, pentesting, AD)
- [Hack The Box Academy](https://academy.hackthebox.com) — skill-based labs
- [Microsoft Learn](https://learn.microsoft.com) — free Azure AD and M365 training
- [ACSC Essential Eight](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/essential-eight)
- [SANS Cyber Aces](https://www.sans.org/cyberaces/) — free foundational courses

---

## Author

**Md Rouful Alam Majumder**  
Master of Cyber Security — Charles Darwin University, Australia  
[GitHub](https://github.com/rouful2023) · [Email](mailto:rouful.info@gmail.com)
