# Lab 02: Inter-VLAN Routing via Multilayer Switch (SVIs)

## 📌 Objective
Configure high-speed Layer 3 Inter-VLAN routing across four departments (**Sales, Finance, HR, and Marketing**) using a **Cisco 3560-24PS Multilayer Switch**. Enable routing on the switch and configure **Switch Virtual Interfaces (SVIs)** to serve as default gateways for each `/28` subnet, allowing seamless end-to-end communication between isolated VLANs.

---

## 🗺️ Network Topology
<img width="1013" height="485" alt="Topology" src="https://github.com/user-attachments/assets/e344c8c8-4c49-4039-910f-0c3b786257f7" />

---

## 📊 VLAN, SVI Gateway & IP Addressing Table

| Department | VLAN ID | Subnet | Subnet Mask | SVI Gateway (`Multilayer Switch0`) | Assigned Hosts & Ports |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sales** | `2` | `10.10.10.0/28` | `255.255.255.240` | `10.10.10.10` | `SALES PC 0` (`10.10.10.2` – `Fa0/3`)<br>`SALES PC 1` (`10.10.10.1` – `Fa0/1`) |
| **Finance** | `3` | `10.10.11.0/28` | `255.255.255.240` | `10.10.11.10` | `FINANCE PC 2` (`10.10.11.1` – `Fa0/4`)<br>`FINANCE PC 3` (`10.10.11.2` – `Fa0/2`) |
| **HR** | `4` | `10.10.12.0/28` | `255.255.255.240` | `10.10.12.10` | `HR PC 4` (`10.10.12.1` – `Fa0/8`)<br>`HR PC 5` (`10.10.12.2` – `Fa0/7`) |
| **Marketing** | `5` | `10.10.13.0/28` | `255.255.255.240` | `10.10.13.10` | `MARKETING PC 6` (`10.10.13.1` – `Fa0/6`)<br>`MARKETING PC 7` (`10.10.13.2` – `Fa0/5`) |

---

## ⚙️ Key Multilayer Switch Configurations (`Multilayer Switch0`)

### 1. Enable Layer 3 Routing & Create VLANs
```ios
enable
configure terminal
ip routing

vlan 2
 name SALES
vlan 3
 name FINANCE
vlan 4
 name HR
vlan 5
 name MARKETING
exit 
```
### 2. Assign Access Ports to VLANs
```iOS
interface FastEthernet0/1
 description Connected to SALES PC 1
 switchport access vlan 2
 
interface FastEthernet0/3
 description Connected to SALES PC 0
 switchport access vlan 2
 
interface FastEthernet0/2
 description Connected to FINANCE PC 3
 switchport access vlan 3
 
interface FastEthernet0/4
 description Connected to FINANCE PC 2
 switchport access vlan 3
 
interface FastEthernet0/7
 description Connected to HR PC 5
 switchport access vlan 4
 
interface FastEthernet0/8
 description Connected to HR PC 4
 switchport access vlan 4
 
interface FastEthernet0/5
 description Connected to MARKETING PC 7
 switchport access vlan 5
 
interface FastEthernet0/6
 description Connected to MARKETING PC 6
 switchport access vlan 5 
```

### 3. Configure Switch Virtual Interfaces (SVIs)
```iOS
interface Vlan 2
 description Default Gateway for Sales
 ip address 10.10.10.10 255.255.255.240
 
interface Vlan 3
 description Default Gateway for Finance
 ip address 10.10.11.10 255.255.255.240
 

interface Vlan 4
 description Default Gateway for HR
 ip address 10.10.12.10 255.255.255.240
 

interface Vlan 5
 description Default Gateway for Marketing
 ip address 10.10.13.10 255.255.255.240 
``` 

✅ **Verification & Testing**

**Commands Executed:**

**1. show ip route** - Verified all four /28 subnets (10.10.10.0/28 through 10.10.13.0/28) appear as Directly Connected (C) routes via Vlan2–Vlan5. 

<img width="975" height="506" alt="Show IP Route" src="https://github.com/user-attachments/assets/6b4bb09d-9803-42bf-863f-8d922bb29bef" />

**2. show ip interface brief** - Confirmed all SVIs (Vlan2 through Vlan5) show up/up line and protocol status.

<img width="973" height="255" alt="Show IP int Br" src="https://github.com/user-attachments/assets/b2e36644-02ee-4e19-bc80-e8102c62b073" /> 


<img width="978" height="147" alt="Show IP int br" src="https://github.com/user-attachments/assets/cd295b87-dffb-4ec9-ad9a-4aad38bb8ef0" />


**3. show vlan brief** — Verified access ports Fa0/1 through Fa0/8 are mapped to their respective departmental VLANs. 

<img width="1075" height="411" alt="VLAN NAME change verify" src="https://github.com/user-attachments/assets/c9e09340-52c3-4afe-ab32-ef36e7fc4bd2" />

**Connectivity Test Results**

**Inter-VLAN Ping (Success):** MARKETING PC 6 **(10.10.13.1, VLAN 5)** successfully **pinged** FINANCE PC 2 **(10.10.11.1, VLAN 3)**, HR PC 5 **(10.10.12.2, VLAN 4)**, and SALES PC 0 **(10.10.10.2, VLAN 2)** via the Multilayer Switch SVIs.

<img width="876" height="577" alt="Screenshot 2026-12-23 at 8 08 01 PM" src="https://github.com/user-attachments/assets/21087480-9ec3-4171-91f9-3d924b75ba9a" />

<img width="728" height="363" alt="Screenshot 2026-12-23 at 8 09 03 PM" src="https://github.com/user-attachments/assets/7f735601-c053-4ed0-bfd4-6dc9089589f1" />
<img width="728" height="357" alt="Screenshot 2026-12-23 at 8 08 42 PM" src="https://github.com/user-attachments/assets/23022485-b148-4190-895e-d4de1fe3b87e" />


🛠️ **Troubleshooting Notes**

• **Issue Encountered:** After creating all four SVIs and assigning default gateways on the PCs, hosts could ping their own SVI gateway (10.10.10.10) but could not reach PCs in other VLANs.

• **Resolution:** Layer 3 routing is disabled by default on Cisco Catalyst 3560 switches. Executing ip routing in global configuration mode populated the IP routing table and immediately enabled full inter-VLAN communication.



