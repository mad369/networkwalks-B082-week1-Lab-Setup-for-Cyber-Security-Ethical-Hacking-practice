# networkwalks-B082-week1-Cybersecurity-lab-setup
# 🔐 Cybersecurity Lab Environment Setup
<p align="center">

  <img src="https://img.shields.io/badge/Networkwalks-Cybersecurity%20Internship-0A84FF?style=for-the-badge" alt="Networkwalks">

  <img src="https://img.shields.io/badge/Week-01-00C853?style=for-the-badge" alt="Week 1">

  <img src="https://img.shields.io/badge/Phase-01-7C4DFF?style=for-the-badge" alt="Phase 1">

  <img src="https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge" alt="Completed">

</p>

<p align="center">
  <strong>Building a Controlled Cybersecurity Lab Environment</strong>
</p>

<p align="center">
  VirtualBox • Kali Linux • Virtual Networking • Linux Networking
</p>

---


### Week 01 • Project 01 • Phase 01
**Networkwalks Cybersecurity Internship**

---

## 📌 Project Overview

This project documents the setup of a controlled cybersecurity lab environment using **VirtualBox and Kali Linux** for hands-on cybersecurity training.

### Project Details

| Field | Details |
|---|---|
| Company | Networkwalks |
| Internship | Cybersecurity Internship |
| Week | 01 |
| Phase | 01 |
| Date | 09/08/2026 |
| Mentor | Waqas Karim (CCIE) |
| Status | ✅ Completed |

---

## 🛠️ Tools Used

- 7-Zip
- Oracle VirtualBox
- Kali Linux
- NAT Network
- Linux Networking
- VirtualBox Snapshots

---

# 🚀 Phase 1 — Lab Setup

## 1️⃣ Install 7-Zip

Installed 7-Zip for managing and extracting virtual machine files.

**Status:** ✅ Completed

![7-Zip Installation](screenshots/phase-1/01-7zip-installation.png)

---

## 2️⃣ Install VirtualBox

Installed Oracle VirtualBox as the virtualization platform for the cybersecurity lab.

**Status:** ✅ Completed

![VirtualBox](screenshots/phase-1/02-virtualbox-installation.png)

---

## 3️⃣ Configure NAT Network

Created a dedicated NAT Network for the lab environment.

```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
```

**Status:** ✅ Completed

![NAT Network](screenshots/phase-1/03-nat-network.png)

---

## 4️⃣ Import Kali Linux

Downloaded and imported the Kali Linux virtual machine into VirtualBox.

**Status:** ✅ Completed

![Kali Linux](screenshots/phase-1/04-kali-linux.png)

---

## 5️⃣ Configure Kali Linux IP

Connected Kali Linux to the configured NAT Network and verified its network configuration.

Commands used:

```bash
ip addr
ip route
```

**Status:** ✅ Completed

![Kali IP Configuration](screenshots/phase-1/05-ip-configuration.png)

---

## 6️⃣ Create VM Snapshot

Created a VirtualBox snapshot to maintain a safe restore point for future security labs.

**Snapshot:** `Phase-1-Base-Lab-Setup`

**Status:** ✅ Completed

![VM Snapshot](screenshots/phase-1/06-vm-snapshot.png)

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
     │
     ▼
Cybersecurity Labs
```

---

# 🧠 Key Learning

Through this phase, I gained practical experience in:

- Virtual machine deployment
- VirtualBox configuration
- Kali Linux setup
- NAT networking
- Linux IP configuration
- Network routing
- VM snapshot management
- Cybersecurity lab preparation

---

# 🔐 Security Disclaimer

This lab is intended for **educational and authorized cybersecurity practice only**.

Security testing should only be performed on systems you own or have explicit permission to test.

---

# 👨‍🏫 Mentor

**Waqas Karim (CCIE)**

Thank you for the guidance and practical learning opportunity during the internship.

---

# 👤 Author

**Syed Bilal Ahmed**

Cybersecurity Intern | Linux | Python | Ethical Hacking

📧 `syedbilalali8611@gmail.com`

---

## 📁 Repository Structure

```text
networkwalks-B082-week1-Cybersecurity-lab-setup/
│
├── README.md
│
└── screenshots/
    └── phase-1/
        ├── 01-7zip-installation.png
        ├── 02-virtualbox-installation.png
        ├── 03-nat-network.png
        ├── 04-kali-linux.png
        ├── 05-ip-configuration.png
        └── 06-vm-snapshot.png
```

---

### 📊 Phase 1 Progress

**6 / 6 Steps Completed ✅**

> 🔐 **Learn • Practice • Build • Secure**

**Networkwalks Cybersecurity Internship — Week 01**
