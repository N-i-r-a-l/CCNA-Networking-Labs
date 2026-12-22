Lab 01: Multi-Switch VLAN Segmentation & Native VLAN Security.

Objectives: Configure Layer 2 network segmentation across two Cisco 2960 switches to isolate traffic for four departments **(Sales, Finance, HR, and Marketing)**. Secure the inter-switch 802.1Q trunk link against VLAN hopping attacks by changing the default Native VLAN from VLAN 1 to **VLAN 10**
Network Topology: <img width="1315" height="481" alt="network topology" src="https://github.com/user-attachments/assets/cc23f3fe-ffde-4c14-9ec4-ae9d279fc8d5" />
## 📊 VLAN & IP Addressing Table

| Department | VLAN ID | Subnet | Subnet Mask | Switch 1 Host | Switch 2 Host |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sales** | `2` | `10.10.1.0/29` | `255.255.255.248` | `10.10.1.1` (PC0) | `10.10.1.2` (PC7) |
| **Finance** | `3` | `10.10.2.0/29` | `255.255.255.248` | `10.10.2.1` (PC1) | `10.10.2.2` (PC6) |
| **HR** | `4` | `10.10.3.0/29` | `255.255.255.248` | `10.10.3.1` (PC2) | `10.10.3.2` (PC5) |
| **Marketing** | `5` | `10.10.4.0/29` | `255.255.255.248` | `10.10.4.1` (PC3) | `10.10.4.2` (PC4) |
| **Native (Trunk)** | `10` | *N/A (Untagged)* | *N/A* | *Trunk Port* | *Trunk Port* |
## ⚙️ Key Switch Configurations
### 1. Create VLANs (Applied on Both Switches)
```ios
enable
configure terminal
vlan 2
 name SALES
vlan 3
 name FINANCE
vlan 4
 name HR
vlan 5
 name MARKETING
vlan 10
 name NATIVE_VLAN
exit

2. Configure Access Ports (Example from Switch 1)

interface FastEthernet0/1
 description Connected to Sales PC0
 switchport mode access
 switchport access vlan 2
 no shutdown

interface FastEthernet0/2
 description Connected to Finance PC1
 switchport mode access
 switchport access vlan 3
 no shutdown

interface FastEthernet0/3
 description Connected to HR PC2
 switchport mode access
 switchport access vlan 4
 no shutdown

interface FastEthernet0/4
 description Connected to Marketing PC3
 switchport mode access
 switchport access vlan 5
 no shutdown

3. Configure 802.1Q Trunk & Native VLAN (Applied on Both Switches)

interface FastEthernet0/5
 description 802.1Q Trunk Link to peer switch
 switchport mode trunk
 switchport trunk native vlan 10
 switchport trunk allowed vlan 2-5,10
 no shutdown


✅ Verification & Testing

Commands Executed

• show vlan brief — Verified all four departmental VLANs and VLAN 10 exist and are assigned to the proper access ports. <img width="1067" height="459" alt="VERIFY VLAN configs SW1" src="https://github.com/user-attachments/assets/824523bb-7d89-42e7-baa3-5fca96db604c" />
 

• show interfaces trunk — Confirmed Fa0/5 is operating in 802.1q trunking mode with Native VLAN set to 10. <img width="1075" height="544" alt="Native vlan 10" src="https://github.com/user-attachments/assets/85f464f6-e2b8-4c36-9d35-07375dfff18e" />


Connectivity Test Results

• Intra-VLAN Ping (Success): PC0 (10.10.1.1) successfully pinged PC7 (10.10.1.2) across the trunk link in VLAN 2.
 

• Inter-VLAN Ping (Blocked): PC0 (10.10.1.1, VLAN 2) failed to ping PC6 (10.10.2.2, VLAN 3), confirming Layer 2 broadcast isolation without a Layer 3 router.

> 📂 *Want to see every command and test? View all 19 verification screenshots in the [`./screenshots`](./screenshots) folder.*


🛠️ Troubleshooting Notes

• Issue Encountered: While updating the Native VLAN on Switch1 before configuring Switch2, Cisco Discovery Protocol (CDP) logged a %CDP-4-NATIVE_VLAN_MISMATCH console alert.

• Resolution: Configured switchport trunk native vlan 10 on the matching trunk interface of Switch2, which immediately resolved the mismatch and restored normal untagged control-plane traffic across the trunk.
