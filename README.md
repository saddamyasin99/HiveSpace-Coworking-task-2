## 1. VLAN Configuration and Network Segmentation

### Overview

In Task 2, the HiveSpace Coworking office network was divided into three separate logical groups using Virtual Local Area Networks (VLANs). The purpose of this configuration is to organize office devices into separate networks using a single physical Cisco 2960 switch.

VLANs allow devices belonging to different departments or work areas to operate in separate broadcast domains. This improves network organization, reduces unnecessary broadcast traffic, and provides better network isolation.

### 2. VLAN Design

Three VLANs were created and configured on the switch according to the office requirements.

| VLAN ID | VLAN Name | Assigned Ports | Purpose |
|---|---|---|---|
| 10 | Front-Desk | Fa0/1 – Fa0/2 | Front desk devices |
| 20 | Staff | Fa0/3 – Fa0/4 | Staff devices |
| 30 | Coworking | Fa0/5 – Fa0/6 | Coworking area devices |

Each VLAN has two connected PCs. The switch access ports were configured to ensure that each device belongs to its designated VLAN.

### 3. Switch Port Configuration

The switch ports were configured in access mode and assigned to their respective VLANs.

- FastEthernet 0/1 and 0/2 were assigned to VLAN 10.
- FastEthernet 0/3 and 0/4 were assigned to VLAN 20.
- FastEthernet 0/5 and 0/6 were assigned to VLAN 30.

The switch configuration was verified using Cisco IOS commands, including `show vlan brief` and `show interfaces switchport`.

### 4. Network Segmentation and Isolation

After configuring the VLANs, the office network was logically divided into three independent broadcast domains.

Devices within the same VLAN can communicate with each other, while devices belonging to different VLANs remain isolated at this stage.

This separation helps organize network traffic and prevents direct communication between different groups without a Layer 3 routing mechanism.

### 5. Inter-VLAN Routing Status

Inter-VLAN routing has not been configured in Task 2.

Although the switch has a trunk connection prepared for the router, no router subinterfaces or default gateways have been configured for inter-VLAN communication as part of this task.

Therefore, devices in VLAN 10, VLAN 20, and VLAN 30 cannot communicate with devices in other VLANs at this stage.

Inter-VLAN routing using the Router-on-a-Stick method will be implemented in Task 3.

### 6. Verification and Results

The following commands were used to verify the switch configuration:

- `show vlan brief` – Verified VLAN creation, names, and assigned access ports.
- `show interfaces switchport` – Verified the switchport mode and VLAN assignment.
- `show interfaces trunk` – Verified the trunk link configuration.

The verification confirms that all three VLANs were successfully created and the access ports were assigned correctly.

### 7. Conclusion

Task 2 successfully implements VLAN-based network segmentation for the HiveSpace Coworking office. Three separate groups have been created on a single physical switch, with their respective devices assigned to the correct VLANs.

