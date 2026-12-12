# VLAN Network Configuration Project

## 1. Project Overview

This project demonstrates the configuration of Virtual Local Area Networks (VLANs) using Cisco Packet Tracer.

The network consists of one Cisco 2960 switch, one Cisco 1941 router, and six PCs. The network is divided into three separate VLANs to organize devices into different departments or groups.

The main objectives of this project are:

- To create and configure VLANs.
- To assign switch ports to different VLANs.
- To configure IP addressing for all PCs.
- To assign default gateways to each VLAN.
- To implement network segmentation.
- To understand basic switching and routing concepts.

## 2. Network Topology

The network topology includes the following devices:

- 1 Cisco 2960 Switch
- 1 Cisco 1941 Router
- 6 PCs (PC0, PC1, PC2, PC3, PC4, PC5)
- 3 VLANs (VLAN 10, VLAN 20, VLAN 30)

All six PCs are connected to the Cisco switch. Each pair of PCs belongs to a separate VLAN.



## 3. VLAN Configuration

Three VLANs have been configured on the Cisco 2960 switch.

| VLAN ID | VLAN Name | Assigned PCs |
|---|---|---|
| 10 | Front-Desk | PC0, PC1 |
| 20 | Staff | PC2, PC3 |
| 30 | Coworking | PC4, PC5 |

Each VLAN represents a separate network group.

## 4. IP Addressing Table

The following table shows the IP addresses, subnet masks, and default gateways assigned to all six PCs.

| PC Name | IP Address | Subnet Mask | Default Gateway | VLAN |
|---|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | VLAN 10 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 | VLAN 10 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 | VLAN 20 |
| PC3 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | VLAN 20 |
| PC4 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 | VLAN 30 |
| PC5 | 192.168.30.20 | 255.255.255.0 | 192.168.30.1 | VLAN 30 |

## 5. Switch Port Assignment

The switch ports have been assigned to their respective VLANs.

| Switch Port | VLAN ID | VLAN Name |
|---|---|---|
| Fa0/1 | 10 | Front-Desk |
| Fa0/2 | 10 | Front-Desk |
| Fa0/3 | 20 | Staff |
| Fa0/4 | 20 | Staff |
| Fa0/5 | 30 | Coworking |
| Fa0/6 | 30 | Coworking |



## 6. Network Segmentation

The three groups (Front-Desk, Staff, and Coworking) are separated into different VLANs. However, inter-VLAN routing has not yet been configured, so communication between these VLANs is currently not possible.

## 7. Verification

The VLAN configuration was verified using the following Cisco IOS commands:

```bash
show vlan brief
show interfaces switchport
show running-config
```

These commands help verify:

- VLAN creation and status.
- Switch port assignments.
- Current switch configuration.

## 8. Conclusion

This project demonstrates VLAN configuration, IP addressing, switch port assignment, and network segmentation using Cisco Packet Tracer.

Three separate VLANs have been created to organize network devices into different groups. This configuration provides a foundation for further networking tasks, including inter-VLAN routing and network communication.
