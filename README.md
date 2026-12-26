# cisco-switch-lab

Cisco switch lab baseline notes
Date: December 25, 2026
Tool: Cisco Packet Tracer
## Devices
- R1: Cisco 2911 router
- SW1: 2960 switch, closer to the router
- SW2: 2960 switch, where users plug in
- PC1: end user PC
- PRINTER1: printer
## Cabling
- R1 GigabitEthernet0/0 to SW1 FastEthernet0/1
- SW1 FastEthernet0/2 to SW2 FastEthernet0/1
- PC1 FastEthernet0 to SW2 FastEthernet0/2
- PRINTER1 FastEthernet0 to SW2 FastEthernet0/3
## VLANs
- VLAN 10: users (PC1)
- VLAN 20: printers (PRINTER1)
- Both VLANs created on SW1 and SW2 and shown as active with show vlan brief
## Port roles
- SW1 Fa0/1: trunk to R1, allowed VLANs 10 and 20
- SW1 Fa0/2: trunk to SW2, allowed VLANs 10 and 20
- SW2 Fa0/1: trunk to SW1, allowed VLANs 10 and 20
- SW2 Fa0/2: access port, VLAN 10 (PC1)
- SW2 Fa0/3: access port, VLAN 20 (PRINTER1)
## Router subinterfaces
- G0/0.10: dot1Q 10, 192.168.10.1 255.255.255.0
- G0/0.20: dot1Q 20, 192.168.20.1 255.255.255.0
## Endpoint addresses
- PC1: 192.168.10.10, mask 255.255.255.0, gateway 192.168.10.1
- PRINTER1: 192.168.20.50, mask 255.255.255.0, gateway 192.168.20.1
First connectivity tests (from PC1)
- ping 192.168.10.1 (router gateway): passed, 4 sent, 4 received, 0% loss
- ping 192.168.20.50 (printer): passed. First run, 4 sent, 3 received, 1 lost, which is normal while devices learn addresses. Second run, 4 sent, 4 received, 0% loss.
Saved configs
- SW1, SW2 and R1 each saved with copy running-config startup-config
Notes
- Inspection commands (show) change nothing. Commands after configure terminal change the device.
- Do not run shutdown on a port unless a lab step says to.



