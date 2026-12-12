# VLAN Network Configuration Project

## 1. Project Overview

This project demonstrates a basic network configuration using VLANs (Virtual Local Area Networks) in Cisco Packet Tracer.

The network consists of one Cisco 2960 switch, one Cisco 1941 router, and six PCs. The switch is configured with three separate VLANs to divide network devices into different groups.

## 2. Network Topology

The network contains the following devices:

- 1 Cisco 2960 Switch
- 1 Cisco 1941 Router
- 6 PCs (PC0 to PC5)
- 3 VLANs (VLAN 10, VLAN 20, and VLAN 30)

Each group of PCs is assigned to a separate VLAN.

## 3. VLAN Configuration

The following VLANs are configured on the switch:

| VLAN ID | VLAN Name | Assigned PCs |
|---|---|---|
| 10 | Front-Desk | PC0, PC1 |
| 20 | Staff | PC2, PC3 |
| 30 | As configured on switch | PC4, PC5 |

## 4. IP Addressing Table

The following table shows the IP addressing information of all six PCs.

| PC Name | IP Address | Subnet Mask | Default Gateway | VLAN |
|---|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0* | Not configured | 10 |
| PC1 | 192.168.10.20 | 255.255.255.0* | Not configured | 10 |
| PC2 | 192.168.20.10 | 255.255.255.0* | Not configured | 20 |
| PC3 | 192.168.20.20 | 255.255.255.0* | Not configured | 20 |
| PC4 | 192.168.30.10 | 255.255.255.0* | Not configured | 30 |
| PC5 | 192.168.30.20 | 255.255.255.0* | Not configured | 30 |

*Subnet masks are assumed to be /24 and must be verified against the actual PC IP configuration.*

## 5. Switch Port Assignment

The switch ports are assigned to VLANs as follows:

| Switch Port | VLAN |
|---|---|
| Fa0/1 | VLAN 10 |
| Fa0/2 | VLAN 10 |
| Fa0/3 | VLAN 20 |
| Fa0/4 | VLAN 20 |
| Remaining Ports | VLAN 30 |

## 6. Network Segmentation

The three groups (Front-Desk, Staff, and VLAN 30) are separated into different VLANs. However, inter-VLAN routing has not yet been configured, so communication between these VLANs is currently not possible.

## 7. Verification

The VLAN configuration was verified using the following Cisco IOS commands:

```bash
show vlan brief
show interfaces status
show running-config
```

The switchport output confirms that the assigned ports belong to their respective VLANs.

## 8. Conclusion

This project successfully demonstrates VLAN creation, port assignment, and network segmentation using Cisco Packet Tracer. The three groups are logically separated into different VLANs, providing a foundation for further network configuration and inter-VLAN routing.
