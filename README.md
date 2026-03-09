Hotel Network Infrastructure Design
Project Overview
This project simulates the network infrastructure of a three-floor hotel environment, designed to demonstrate enterprise networking concepts including segmentation, dynamic routing, and secure device management.
Each floor contains multiple departments that require structured communication while maintaining proper network isolation and scalability.
Network Design
The network topology includes multiple routers and switches connecting the three floors. The design focuses on efficient traffic management, scalability, and security.
Key Implementations
• Serial Router Connections
Routers are connected using DCE serial links with proper clock rate configuration.
• VLAN Segmentation
Multiple VLANs were created to separate departments and reduce broadcast domains.
• Router-on-a-Stick Configuration
Trunk links were configured between switches and routers to enable inter-VLAN routing.
• Dynamic Routing (OSPF)
OSPF routing protocol was implemented between routers to allow scalable and efficient communication between floors.
• Secure Remote Management
SSH was configured on network devices to enable secure administrative access.
• Structured IP Addressing
Subnetting and IP addressing were designed to support the segmented network architecture.
Technologies Used
VLAN Configuration
Trunking (802.1Q)
Router-on-a-Stick
OSPF Routing Protocol
SSH Secure Access
Serial DCE Configuration
IP Addressing & Subnetting
Project Objectives
Demonstrate enterprise-level network segmentation
Implement dynamic routing between multiple routers
Improve broadcast control using VLANs
Enable secure device management
Simulate real-world network design scenarios
