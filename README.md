#  Cisco Packet Tracer – Computer Networks Project  
### VLSM, Dynamic Routing & NAT

This repository contains my **Computer Networks course project**, implemented using **Cisco Packet Tracer (Student Version 8.2.2+)**.

The project focuses on designing and configuring a **complex enterprise network** using **VLSM, dynamic routing protocols, route redistribution, DHCP, NAT, and ACLs**.

---

##  Key Technologies Used

- Cisco Packet Tracer  
- VLSM (Variable Length Subnet Masking)  
- Dynamic Routing Protocols:
  - OSPF (Area 1 & Area 2)
  - EIGRP (AS 11)
  - RIP
- Route Redistribution
- DHCP
- NAT
- Access Control Lists (ACLs)

---

##  Project Objectives

- Design and simulate a multi-router network with minimal documentation  
- Perform subnetting using **VLSM** based on host requirements  
- Implement multiple routing protocols across different network blocks  
- Configure route redistribution between **OSPF, EIGRP, and RIP**  
- Centralize IP address assignment using **DHCP**  
- Implement **NAT** for private-to-public IP translation  
- Apply **ACLs** to restrict access to specific servers  

---

##  Network Highlights

### VLSM
- Implemented on all networks
- CIDR adjustments applied where required

### Routing Configuration
- OSPF Area 1 (First block)
- EIGRP AS 11 (Second block)
- RIP (Third block)
- OSPF Area 2 (Second row)

### Route Redistribution
- OSPF <> EIGRP  
- OSPF <> RIP  
- EIGRP <> RIP  
- OSPF Area 1 <> OSPF Area 2  

### DHCP
- **DHCP 2** serves upper-row networks  
- **DHCP 1** serves OSPF Area 2 and lower-row RIP networks  

### NAT
- NAT configured on **Router 10**

### ACL Restrictions
- **Network L**: One PC blocked from accessing the Web Server  
- **Network E**: One PC blocked from accessing the Data Server  
- **Network A**: All hosts blocked from accessing the TFTP Server  

---

##  Repository Contents

- `.pkt` – Cisco Packet Tracer simulation file  
- Network documentation  
- (Optional) VLSM design explanation  

---

##  Important Notes

- TFTP, Web, and Data servers are treated as **hosts only**
- No actual server services are enabled

![alt text](<Project Topology.png>)