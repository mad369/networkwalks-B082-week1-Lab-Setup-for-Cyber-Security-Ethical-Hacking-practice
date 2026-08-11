   <h1 align="center"> 💻 Cybersecurity Lab Environment Setup</h1>

<p align="center">
</p>
<p align="center">

  <img src="https://img.shields.io/badge/Cybersecurity-0F172A?style=for-the-badge&labelColor=2563EB&logo=kalilinux&logoColor=white" alt="Cybersecurity" />

  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.2-111827?style=for-the-badge&labelColor=0EA5E9&logo=kalilinux&logoColor=white" alt="Kali Linux" />

  <img src="https://img.shields.io/badge/VirtualBox-v7.2.14-111827?style=for-the-badge&labelColor=2563EB&logo=virtualbox&logoColor=white" alt="VirtualBox" />

  <img src="https://img.shields.io/badge/Linux-111827?style=for-the-badge&labelColor=475569&logo=linux&logoColor=white" alt="Linux" />

  <img src="https://img.shields.io/badge/Networking-111827?style=for-the-badge&labelColor=0891B2" alt="Networking" />

  <img src="https://img.shields.io/badge/Penetration%20Testing-111827?style=for-the-badge&labelColor=7C3AED&logo=kalilinux&logoColor=white" alt="Penetration Testing" />

  <img src="https://img.shields.io/badge/Ethical%20Hacking-111827?style=for-the-badge&labelColor=4F46E5&logo=kalilinux&logoColor=white" alt="Ethical Hacking" />

  <img src="https://img.shields.io/badge/Network-10.0.0.0%2F24-111827?style=for-the-badge&labelColor=0891B2" alt="Network" />

  <img src="https://img.shields.io/badge/Virtualization-111827?style=for-the-badge&labelColor=2563EB&logo=virtualbox&logoColor=white" alt="Virtualization" />

  <img src="https://img.shields.io/badge/Networkwalks-111827?style=for-the-badge&labelColor=2563EB" alt="Networkwalks" />

  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-111827?style=for-the-badge&labelColor=475569" alt="Waqas Karim CCIE" />

  <img src="https://img.shields.io/badge/Developer-Syed%20Bilal%20Ahmed-111827?style=for-the-badge&labelColor=0F766E&logo=github&logoColor=white" alt="Syed Bilal Ahmed" />
</p>
<p align="center">
  <strong
     
  <strong>networkwalks-B082-week1-Cybersecurity-lab-setup</strong>
</p>

<p align="center">
  VirtualBox • Kali Linux • Virtual Networking • Linux Networking
</p>

---
# 🎯 Lab Purpose

The purpose of this lab is to build a **controlled and isolated cybersecurity environment** using Oracle VirtualBox and Kali Linux.

A dedicated virtual lab provides a safer environment for practicing cybersecurity concepts without directly experimenting on production systems or unauthorized networks.

The lab will be used as a foundation for practical learning in:

- Networking
- Linux
- Cisco
- Ethical Hacking
- VAPT
- Security Labs
- Python
- Security Automation

---

# 🖥️ Lab Environment

| Component | Details |
|---|---|
| Host Operating System | Windows 11 |
| Processor | Intel Core i3 / i5 |
| RAM | 8 GB – 16 GB |
| Storage | 512 GB – 1 TB |
| Virtualization Platform | Oracle VirtualBox 7.2.14 |
| VirtualBox Package | Platform Packages |
| Guest Operating System | Kali Linux 2026.2 |
| Network Type | NAT Network |
| Network CIDR | 10.0.0.0/24 |
| Kali Linux IP | 10.0.0.2/24 |
| Gateway | 10.0.0.1 |
| DNS | 8.8.8.8 |

> **Note:** Replace the `Add your actual...` values with the specifications of your own system.

---


# 🔗 Tools & Resources

- **7-Zip:** [https://7-zip.org/download.html](https://7-zip.org/download.html)
- **VirtualBox:** [https://virtualbox.org/wiki/Downloads](https://virtualbox.org/wiki/Downloads)
- **Kali Linux:** [https://kali.org/get-kali](https://kali.org/get-kali)

---

# 📝 Steps 1/6 

- 7-Zip
- Oracle VirtualBox
- Kali Linux
- NAT Network
- Linux Networking
- IPv4
- VirtualBox Snapshots

---

# 🛡️Lab Setup

The Networkwalks Phase 1 workflow consists of six setup steps:

1. Install 7-Zip
2. Install Oracle VirtualBox
3. Configure the VirtualBox NAT Network
4. Download and import Kali Linux
5. Configure Kali Linux IP settings
6. Create a VM snapshot

---
---

# 🚀 Phase 01 — Lab Setup

## 1️⃣ 7-Zip Installation

## What I Did

Installed **7-Zip** to extract and manage the virtual machine files required for the cybersecurity lab.

## Why

The Kali Linux VM files need to be extracted and prepared before importing them into the virtualization environment.

## Result
**Status:** ✅ Completed

<img width="1838" height="878" alt="Screenshot 2026-08-10 183524" src="https://github.com/user-attachments/assets/9ae264c3-6ac4-4186-9119-c63b742e4899" />
<img width="570" height="265" alt="7zip-extract-archive" src="https://github.com/user-attachments/assets/4b6c32b4-e0f5-49a6-832d-8f4e63847b56" />



---

## 2️⃣ Oracle VirtualBox Installation

## What I Did

Installed and configured **Oracle VirtualBox** as the virtualization platform for the cybersecurity laboratory.

## Why

VirtualBox provides the virtualized environment required to run Kali Linux as a separate virtual machine.

## Result

**Status:** ✅ Completed

<img width="1829" height="899" alt="Screenshot 2026-08-10 183701" src="https://github.com/user-attachments/assets/73042560-7544-4193-9523-544ea40fe796" />
<img width="1917" height="1010" alt="Screenshot 2026-08-10 204554" src="https://github.com/user-attachments/assets/8e9899df-e3dc-4ecc-a0fc-51a7f8efa1f1" />




---

## 3️⃣ NAT Network Configuration

## What I Did

Created a dedicated **NAT Network** in Oracle VirtualBox for the cybersecurity lab.

## Why

The NAT Network provides a controlled virtual networking environment for the laboratory machines.
```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
DHCP         : Enabled
```

**Status:** ✅ Completed

<img width="1918" height="988" alt="Screenshot 2026-08-10 145039" src="https://github.com/user-attachments/assets/43075d4d-8a18-48fa-8286-1bd68f1041a9" />

---

## 4️⃣ Kali Linux VM Setup

## What I Did

Downloaded and imported the **Kali Linux virtual machine** into Oracle VirtualBox and connected the VM to the configured `NatNetwork`.

## Why

Kali Linux is used as the primary cybersecurity operating environment for practical security learning, laboratory exercises, and authorized security testing.
## VM Configuration 
Operating System : Kali Linux
Version          : 2026.2
Virtualization   : Oracle VirtualBox
Network          : NatNetwork



**Status:** ✅ Completed

<img width="1919" height="1013" alt="Screenshot 2026-08-10 114321" src="https://github.com/user-attachments/assets/e62282c6-b75b-4e91-894c-cdee3325dded" />
<img width="1920" height="1080" alt="notebook-kali-2024 1" src="https://github.com/user-attachments/assets/b678e28a-9604-4b19-b442-afeb9337d01e" />


## 5️⃣ Kali Linux Network Configuration

### What I Did

Configured the **Kali Linux network interface** with the required IP address, subnet, gateway, and DNS settings.

### Why

Proper IP configuration is required for Kali Linux to communicate with the configured **NAT Network** and access network resources.

```text
IP Address : 10.0.0.2/24
Gateway    : 10.0.0.1
DNS        : 8.8.8.8
```
<img width="1881" height="879" alt="Screenshot_2026-08-10_02_34_59" src="https://github.com/user-attachments/assets/26419205-2c8f-4a6c-82da-09230243174a" />

### Commands Used

```bash
ifconfig
sudo ifconfig eth0 down
sudo ifconfig eth0 up
ping google.com
```
<img width="1920" height="891" alt="Screenshot_2026-08-10_09_29_30" src="https://github.com/user-attachments/assets/cb24fd6c-4303-4aec-b38e-bfdaf4837dff" />

<img width="1920" height="891" alt="Screenshot_2026-08-10_05_32_37" src="https://github.com/user-attachments/assets/d1959ac8-3666-462b-90ee-08c6ae6db979" />


**Status:** ✅ Completed


---

## 6️⃣ VirtualBox Snapshot

### What I Did

Created a **VirtualBox snapshot** after completing the initial Kali Linux lab configuration.

### Why

The snapshot provides a **safe restore point** before continuing with future cybersecurity labs and experiments.

### Snapshot Purpose : Lab Backup & Recovery

**Status:** ✅ Completed

<img width="1914" height="994" alt="Screenshot 2026-08-10 152932" src="https://github.com/user-attachments/assets/24323193-b4e6-4d96-a5f4-1521bfe6a00e" />

<img width="1916" height="996" alt="Screenshot 2026-08-10 153013" src="https://github.com/user-attachments/assets/afdd5883-9313-4554-984a-f644aac67dc3" />

---

# 🎥 Project Demo

A short demonstration of the completed **Cybersecurity Lab Environment Setup**, showing the configured VirtualBox environment, NAT Network, Kali Linux VM, network configuration, and snapshot setup.

📹 **Demo Video:** [Watch the Project Demo](https://github.com/user-attachments/assets/951e0267-c9e3-40a0-85e6-ecb7daed2ac1)

---

# 🏗️ Lab Architecture

```text
Host Machine
     │
     ▼
Oracle VirtualBox
     │
     ▼
NAT Network
10.0.0.0/24
     │
     ▼
Kali Linux VM
10.0.0.2/24
     │
     ▼
Cybersecurity Labs
```

---

# 🧠 Key Learning

During this phase, I gained practical experience with:

- Virtual machine deployment
- VirtualBox configuration
- Kali Linux setup
- IPv4 and subnet configuration
- NAT networking
- Linux network configuration
- Routing and connectivity verification
- VM snapshot and recovery

---

# 🔐 Security & Ethics

This laboratory is intended for **educational and authorized cybersecurity practice only**.

Security testing should only be performed on systems, networks, applications, or devices that you own or have explicit permission to test.

---

# 👨‍🏫 Mentor

**Waqas Karim (CCIE)**

Thank you for the technical guidance and practical learning opportunity throughout the internship.

---
# 📊 Phase 01 Progress

**6 / 6 Steps Completed ✅**

> 🔐 **Learn • Practice • Build • Secure**

**Networkwalks Cybersecurity Internship — Week 01**
