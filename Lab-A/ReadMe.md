# Lab A: Identification of Network Configuration

**Objective:** Identify the local device's IP configuration and understand basic network information

## Tasks
1. Record the device's private IP address, subnet/prefix, and default gateway.
2. Identify the network interface currently in use
3. Record the number of neighbour/ARP entries shown, without attempting to access other devices.
4. Explain why an organisation should maintain an inventory of network devices.

---

**Tools:** Windows Command Prompt

### Window Commands 
```
ipconfig /all 
arp -a 
route print 
```
---

## A Short Table of the device's network configuration
| Network Parameter | Recorded Value | Command Used (Windows) |
| :--- | :--- | :--- |
| **Active Network Interface** | 10.92.154.58 | `ipconfig /all`|
| **Private IP Address** | 10.92.154.58 | `ipconfig /all`|
| **Subnet Mask** | 255.255.255.0 | `ipconfig /all`|
| **Default Gateway** | 10.92.154.228 | `route print`|
| **ARP Entry Count** | 7 | `arp -a`|

---

### Reason an organisation should maintain inventory of network devices
Maintaining an accurate network and device inventory is foundational to defensive cybersecurity because you cannot protect or monitor assets you do not know exist. By documenting active interfaces, private IP addresses, subnet boundaries, default gateways, and expected local neighbors (such as ARP or neighbor entries), defenders establish a clear baseline of normal network behavior. 

When an unauthorized device connects to a subnet, a rogue host spoofs an IP/MAC address, or unexpected routing changes appear, an up-to-date inventory makes those anomalies immediately visible rather than blending into routine traffic. It also accelerates incident response and vulnerability management by showing which specific hosts are exposed to a newly discovered flaw or compromise, ensuring patches, firewall rules, and containment actions are applied accurately and quickly.