Inter-VLAN Routing Using Cisco Packet Tracer
	**Project Overview**
This project demonstrates the implementation of Inter-VLAN Routing using Cisco Packet Tracer and Router-on-a-Stick.
The network consists of four departments, each assigned to a separate VLAN and IP subnet. A Cisco router enables communication between the different VLANs.
**Project Objectives**
•	Create and configure VLANs.
•	Assign switch ports to VLANs.
•	Configure trunk links.
•	Configure Router-on-a-Stick.
•	Assign IP addresses and default gateways.
•	Verify communication between different VLANs.
	**Technologies Used**
•	Cisco Packet Tracer
•	Cisco ISR4331 Router
•	Cisco 2960 Switch
•	VLAN
•	IEEE 802.1Q
•	Router-on-a-Stick

**	**VLAN and IP Addressing Scheme****
Department	   VLAN	                     Network	                             Gateway
HR	            10	                   192.168.10.0/24	                     192.168.10.1
Finance	        20	                   192.168.20.0/24	                     192.168.20.1
Audit	          30	                   192.168.30.0/24	                     192.168.30.1
Administration	40	                   192.168.40.0/24	                     192.168.40.1
**VLAN Configuration**
The four VLANs were created and assigned to their respective switch ports.
i.e. VLAN 10,20,30,40
**Trunk Configuration**
The switch trunk interface was configured using IEEE 802.1Q, allowing VLANs 10, 20, 30, and 40.
**Router Configuration**
Router subinterfaces were configured to serve as gateways, enabling communication between VLANs
**Testing and Verification**
Ping tests were conducted between subnets to verify inter-VLAN communication.n.
**Conclusion**
This project provided hands-on experience in creating VLANs, configuring trunk links, assigning IP addresses, implementing Router-on-a-Stick, and testing network connectivity. It demonstrates how a router enables communication between multiple logically separated networks.

