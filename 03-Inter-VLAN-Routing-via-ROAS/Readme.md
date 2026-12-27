# Lab 03: Inter-VLAN Routing via Router-on-a-Stick (ROAS)

## 📌 Objective
Configure **Router-on-a-Stick (ROAS)** on a **Cisco 2901 Router** and **2960 Switch** to enable Layer 3 communication across four isolated departmental VLANs (**Sales, Finance, HR, and Tech**). Configure an **802.1Q trunk link** between the switch and router, and create logical router subinterfaces with `dot1q` encapsulation to act as default gateways for each `/28` subnet.

---

## 🗺️ Network Topology
<img width="798" height="486" alt="Topolgy ROAS" src="https://github.com/user-attachments/assets/69d18428-ff85-42f5-878e-a4717071c00b" />


---

## 📊 VLAN, Subinterface Gateway & IP Addressing Table

| Department | VLAN ID | Subnet | Subnet Mask | Router Subinterface & Gateway (`Router1`) | Assigned Hosts & Switch Ports |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sales** | `10` | `10.10.15.0/28` | `255.255.255.240` | `Gig0/0.10` — `10.10.15.10` | `SALES PC0` (`10.10.15.1` – `Fa0/1`)<br>`SALES PC1` (`10.10.15.2` – `Fa0/2`) |
| **Finance** | `20` | `10.10.17.0/28` | `255.255.255.240` | `Gig0/0.20` — `10.10.17.10` | `FINANCE PC4` (`10.10.17.5` – `Fa0/5`)<br>`FINANCE PC5` (`10.10.17.6` – `Fa0/6`) |
| **HR** | `30` | `10.10.16.0/28` | `255.255.255.240` | `Gig0/0.30` — `10.10.16.10` | `HR PC2` (`10.10.16.1` – `Fa0/3`)<br>`HR PC3` (`10.10.16.2` – `Fa0/4`) |
| **Tech** | `40` | `10.10.18.0/28` | `255.255.255.240` | `Gig0/0.40` — `10.10.18.10` | `TECH PC6` (`10.10.18.1` – `Fa0/7`)<br>`TECH PC7` (`10.10.18.2` – `Fa0/8`) |
| **Trunk Link** | `1,10,20,30,40` | *N/A (802.1Q Tagged)* | *N/A* | `Gig0/0` (Parent Interface) | Switch `Fa0/9` ↔ Router `Gig0/0` |

---

## ⚙️ Key Device Configurations

### 1. Switch Configuration (`Switch0` — VLANs, Access Ports & 802.1Q Trunk)
```ios
enable
configure terminal

! Create Departmental VLANs
vlan 10
 name SALES
vlan 20
 name FINANCE
vlan 30
 name HR
vlan 40
 name TECH
exit

! Configure Access Ports
interface range FastEthernet0/1 - 2
 description Sales Department (VLAN 10)
 switchport access vlan 10
 

interface range FastEthernet0/3 - 4
 description HR Department (VLAN 30)
 switchport access vlan 30
 

interface range FastEthernet0/5 - 6
 description Finance Department (VLAN 20)
 switchport access vlan 20
 

interface range FastEthernet0/7 - 8
 description Tech Department (VLAN 40)
 switchport access vlan 40
 

! Configure 802.1Q Trunk Port to Router1
interface FastEthernet0/9
 description 802.1Q Trunk Link to Router1 Gig0/0
 switchport mode trunk
end
```

### 2. Router Configuration (Router1 — Subinterfaces & 802.1Q Encapsulation) 
```iOS
enable
configure terminal

! Enable Physical Parent Interface
interface GigabitEthernet0/0
 description Trunk Link to Switch0 Fa0/9
 no shutdown

! Configure Logical Subinterfaces
interface GigabitEthernet0/0.1
 description Default Gateway for Sales (VLAN 10)
 encapsulation dot1Q 10
 ip address 10.10.15.10 255.255.255.240

interface GigabitEthernet0/0.2
 description Default Gateway for Finance (VLAN 20)
 encapsulation dot1Q 20
 ip address 10.10.17.10 255.255.255.240

interface GigabitEthernet0/0.3
 description Default Gateway for HR (VLAN 30)
 encapsulation dot1Q 30
 ip address 10.10.16.10 255.255.255.240

interface GigabitEthernet0/0.4
 description Default Gateway for Tech (VLAN 40)
 encapsulation dot1Q 40
 ip address 10.10.18.10 255.255.255.240
end
```

## ✅ Verification & Testing

**Commands Executed**

**show ip route (on Router1)** — Verified all four /28 subnets (10.10.15.0/28 through 10.10.18.0/28) appear as Directly Connected (C) routes via subinterfaces Gig0/0.1–Gig0/0.4.

<img width="985" height="543" alt="Screenshot 2026-12-24 at 3 24 59 PM" src="https://github.com/user-attachments/assets/d71c768b-08c8-467f-be0f-a7095cc7b175" />

**show ip interface brief (on Router1)** — Confirmed physical port Gig0/0 and all four subinterfaces are in up/up state.

<img width="1008" height="374" alt="Screenshot 2026-12-24 at 3 19 45 PM" src="https://github.com/user-attachments/assets/2497a280-43e0-483d-b48e-efb833e683a1" />

**show interfaces trunk (on Switch0)** — Verified Fa0/9 is actively trunking 802.1q for VLANs 1, 10, 20, 30, 40. 

<img width="851" height="338" alt="Screenshot 2026-12-24 at 2 52 07 PM" src="https://github.com/user-attachments/assets/780897b0-2cf3-4750-a33b-7a27af907519" />

**Connectivity Test Results**

**Inter-VLAN Ping (Success):** TECH PC 6 (10.10.18.1, VLAN 40) successfully pinged HR PC2 (10.10.16.1, VLAN 30), FINANCE PC4 (10.10.17.5, VLAN 20), and SALES PC 1 (10.10.15.2, VLAN 20) through Router1.

<img width="783" height="424" alt="Screenshot 2026-12-27 at 10 36 31 AM" src="https://github.com/user-attachments/assets/e2470a95-1d0d-4674-bdfa-bd56f17f431e" />

<img width="783" height="440" alt="Screenshot 2026-12-27 at 10 36 50 AM" src="https://github.com/user-attachments/assets/f7e2570b-4245-4fcd-8bd2-870b8a3158cd" />

<img width="783" height="453" alt="Screenshot 2026-12-27 at 10 35 47 AM" src="https://github.com/user-attachments/assets/da930d05-abc8-4de8-a015-4663baee2464" />


---


## 🛠️ Troubleshooting Notes

**Issue Encountered:** Attempting to assign an IP address directly to a subinterface (Gig0/0.1) before configuring trunking encapsulation resulted in an IOS error. (Configuring IP routing on a LAN subinterface is only allowed if that subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q, or ISL vLAN).

**Resolution:** Executed encapsulation dot1Q <vlan-id> first on every subinterface prior to entering ip address, and ensured no shutdown was applied to the parent Gig0/0 interface.

<img width="877" height="322" alt="Screenshot 2026-12-24 at 3 15 08 PM" src="https://github.com/user-attachments/assets/9afc4ce3-1cb3-43ba-88d7-2229e73d87bb" />

<img width="877" height="428" alt="Screenshot 2026-12-24 at 3 15 28 PM" src="https://github.com/user-attachments/assets/28f04dbb-5543-4928-98ae-c5a98930c28d" />




