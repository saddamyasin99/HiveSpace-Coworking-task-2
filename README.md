# VLAN Network Configuration Project

## 1. Project Overview

This project demonstrates VLAN (Virtual Local Area Network) configuration using Cisco Packet Tracer.

The network consists of one Cisco 2960 switch, one Cisco 1941 router, and six PCs. The network is divided into three separate VLANs to organize devices into different groups.

The main purpose of this project is to configure VLANs, assign switch ports, and implement network segmentation.

## 2. Network Topology

The network includes the following devices:

- 1 Cisco 2960 Switch
- 1 Cisco 1941 Router
- 6 PCs (PC0 to PC5)
- 3 VLANs

Each group of PCs is connected to the switch and assigned to a separate VLAN.

## 3. VLAN Configuration

The following VLANs are configured on the Cisco switch:

| VLAN ID | VLAN Name | Assigned PCs |
|---|---|---|
| 10 | Front-Desk | PC0, PC1 |
| 20 | Staff | PC2, PC3 |
| 30 | Coworking | PC4, PC5 |

## 4. IP Addressing Table

The following table shows the IP addressing information for all six PCs.

| PC Name | IP Address | Subnet Mask | Default Gateway | VLAN |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | VLAN 10 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 | VLAN 10 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 | VLAN 20 |
| PC3 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | VLAN 20 |
| PC4 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 | VLAN 30 |
| PC5 | 192.168.30.20 | 255.255.255.0 | 192.168.30.1 | VLAN 30 |

## 5. Switch Port Assignment

The switch ports are assigned to the VLANs as follows:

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
show interfaces status
show running-config
```

The `show vlan brief` command confirms that VLANs 10, 20, and 30 are active and that the switch ports are assigned to their respective VLANs.

## 8. Conclusion

This project demonstrates VLAN configuration and network segmentation using Cisco Packet Tracer. Three separate groups have been created to organize network devices and improve network management.
