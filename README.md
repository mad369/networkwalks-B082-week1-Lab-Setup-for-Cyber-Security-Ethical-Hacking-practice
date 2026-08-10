   # 🔐 Cybersecurity Lab Environment Setup
<p align="center">

  <img src="https://img.shields.io/badge/Networkwalks-Cybersecurity%20Internship-0A84FF?style=for-the-badge" alt="Networkwalks">

  <img src="https://img.shields.io/badge/Week-01-00C853?style=for-the-badge" alt="Week 1">

  <img src="https://img.shields.io/badge/Phase-01-7C4DFF?style=for-the-badge" alt="Phase 1">

  <img src="https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge" alt="Completed">

</p>

<p align="center">
  <strong
  <strong>networkwalks-B082-week1-Cybersecurity-lab-setup</strong>
</p>

<p align="center">
  VirtualBox • Kali Linux • Virtual Networking • Linux Networking
</p>

---
---

## 🛠️ Tools & Technologies

- 7-Zip
- Oracle VirtualBox
- Kali Linux
- NAT Network
- Linux Networking
- VirtualBox Snapshots

---

# 🚀 Phase 01 — Lab Setup

## 1️⃣ 7-Zip Installation

Installed 7-Zip for extracting and managing virtual machine files.

**Status:** ✅ Completed

<img width="1838" height="878" alt="Screenshot 2026-08-10 183524" src="https://github.com/user-attachments/assets/9ae264c3-6ac4-4186-9119-c63b742e4899" />



---

## 2️⃣ Oracle VirtualBox Installation

Installed and configured Oracle VirtualBox as the virtualization platform for the cybersecurity lab.

**Status:** ✅ Completed

<img width="1829" height="899" alt="Screenshot 2026-08-10 183701" src="https://github.com/user-attachments/assets/73042560-7544-4193-9523-544ea40fe796" />


---

## 3️⃣ NAT Network Configuration

Created a dedicated NAT Network for the lab environment.

```text
Network Type : NAT Network
Network CIDR : 10.0.0.0/24
DHCP         : Enabled
```

**Status:** ✅ Completed

<img width="1918" height="988" alt="Screenshot 2026-08-10 145039" src="https://github.com/user-attachments/assets/43075d4d-8a18-48fa-8286-1bd68f1041a9" />

---

## 4️⃣ Kali Linux VM Setup

Imported the Kali Linux virtual machine into VirtualBox and connected it to the configured NAT Network.

**Status:** ✅ Completed

<img width="1919" height="1013" alt="Screenshot 2026-08-10 114321" src="https://github.com/user-attachments/assets/e62282c6-b75b-4e91-894c-cdee3325dded" />
<img width="1920" height="1080" alt="notebook-kali-2024 1" src="https://github.com/user-attachments/assets/b678e28a-9604-4b19-b442-afeb9337d01e" />



## 5️⃣ Kali Linux Network Configuration

Configured the Kali Linux network interface and verified the network configuration.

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

Created a VirtualBox snapshot to maintain a safe restore point before continuing with future cybersecurity labs.

**Snapshot:** `Phase-1-Base-Lab-Setup`

**Status:** ✅ Completed

<img width="1914" height="994" alt="Screenshot 2026-08-10 152932" src="https://github.com/user-attachments/assets/24323193-b4e6-4d96-a5f4-1521bfe6a00e" />

<img width="1916" height="996" alt="Screenshot 2026-08-10 153013" src="https://github.com/user-attachments/assets/afdd5883-9313-4554-984a-f644aac67dc3" />


> **Add Screenshot Here**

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
