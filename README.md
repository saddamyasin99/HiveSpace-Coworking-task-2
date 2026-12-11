# HiveSpace-Coworking-task-2
Inter VLAN routing with Router on a Stick in Cisco Packet Tracer: 802.1Q trunking, router subinterfaces, and troubleshooting an incomplete dot1q encapsulation.
# Inter-VLAN Routing Using Router-on-a-Stick in Cisco Packet Tracer

## Overview

This lab configures **inter-VLAN routing using the Router-on-a-Stick method**. One physical router interface (`Gig0/0`) is split into three logical subinterfaces, one per VLAN, and connects to a Cisco 2960 switch over a single 802.1Q trunk link. The lab also documents a real troubleshooting case: inter-VLAN pings failed at first because of an incomplete `encapsulation` command on one subinterface.

## Objectives

- Create and name VLANs 10, 20 and 30 on a Layer 2 switch
- Assign access ports to the correct VLANs
- Configure an 802.1Q trunk between the switch and the router
- Configure router subinterfaces with `dot1q` encapsulation to act as default gateways
- Verify intra-VLAN and inter-VLAN connectivity with `ping`
- Troubleshoot a failed inter-VLAN configuration

## Topology

| Device | Model | Role |
|---|---|---|
| Router0 | Cisco 1941 | Inter-VLAN router (`Gig0/0` to switch `Fa0/7`) |
| Switch | Cisco 2960-24TT | VLAN switch with access ports and one trunk |
| PC0 - PC5 | PC-PT | End hosts, two per VLAN |

## Addressing and VLAN Plan

| VLAN | Name | Switch Ports | Subnet | Gateway (Router Subinterface) | Hosts |
|---|---|---|---|---|---|
| 10 | Front-Disk | Fa0/1 - Fa0/2 | 192.168.10.0/24 | 192.168.10.1 (`Gig0/0.10`) | PC0 (.10), PC1 (.20) |
| 20 | Staff | Fa0/3 - Fa0/4 | 192.168.20.0/24 | 192.168.20.1 (`Gig0/0.20`) | PC2 (.10), PC3 (.20) |
| 30 | Coworking | Fa0/5 - Fa0/6 | 192.168.30.0/24 | 192.168.30.1 (`Gig0/0.30`) | PC4 (.10), PC5 (.20) |

Trunk link: Switch `Fa0/7` to Router `Gig0/0`, carrying VLANs 10, 20 and 30.

## Configuration

### 1. Switch: VLANs and access ports

```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name Front-Disk
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name Staff
Switch(config-vlan)# exit
Switch(config)# vlan 30
Switch(config-vlan)# name Coworking
Switch(config-vlan)# exit

Switch(config)# interface range fa0/1-2
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# exit
Switch(config)# interface range fa0/3-4
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# exit
Switch(config)# interface range fa0/5-6
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# exit
Switch(config)# exit
Switch# write
```

### 2. Switch: trunk toward the router

```
Switch(config)# interface fa0/7
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# end
Switch# write
```

### 3. Router: subinterfaces (Router-on-a-Stick)

```
Router> enable
Router# configure terminal
Router(config)# interface gig0/0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface gig0/0.10
Router(config-subif)# encapsulation dot1q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gig0/0.20
Router(config-subif)# encapsulation dot1q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit

Router(config)# interface gig0/0.30
Router(config-subif)# encapsulation dot1q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit
```

Each PC must use the matching subinterface address as its **default gateway** (for example, PC0 and PC1 use `192.168.10.1`).

## Verification

### Trunk status

`show interfaces trunk` on the switch confirms that `Fa0/7` is trunking with 802.1Q encapsulation, native VLAN 1, and VLANs 10, 20 and 30 allowed, active, and forwarding in spanning tree.

### Connectivity tests

| Source | Destination | Result | Meaning |
|---|---|---|---|
| PC0 (VLAN 10) | 192.168.10.20 (PC1) | Success, 0% loss | Intra-VLAN switching works |
| PC2 (VLAN 20) | 192.168.20.10 / .20 | Success | Intra-VLAN switching works |
| PC4 (VLAN 30) | 192.168.30.20 (PC5) | Success | Intra-VLAN switching works |
| PC0 (VLAN 10) | 192.168.20.20 (VLAN 20) | Request timed out, 100% loss | Inter-VLAN routing not working |
| PC2 (VLAN 20) | 192.168.30.10 (VLAN 30) | Request timed out, 100% loss | Inter-VLAN routing not working |
| PC4 (VLAN 30) | 192.168.20.10 (VLAN 20) | Request timed out, 100% loss | Inter-VLAN routing not working |

## Troubleshooting: Why Inter-VLAN Pings Failed

Intra-VLAN traffic worked, which proved that the VLANs, access ports and trunk were correct. Only traffic that had to cross the router failed, so the problem was on the router side.

**Root cause:** While configuring `Gig0/0.30`, the encapsulation command was entered without the VLAN ID:

```
Router(config-subif)# encapsulation dot1q
% Incomplete command.
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
```

The router rejected the command with `% Incomplete command.`, so the subinterface was never tied to VLAN 30. The IP address was still accepted, which makes the mistake easy to miss. Without `encapsulation dot1q 30`, the subinterface cannot process tagged VLAN 30 frames, and VLAN 30 has no working gateway.

**Fix:**

```
Router(config)# interface gig0/0.30
Router(config-subif)# encapsulation dot1q 30
Router(config-subif)# end
Router# write memory
```

**Checks after the fix:**

- `show ip interface brief` should list `Gig0/0.10`, `Gig0/0.20` and `Gig0/0.30` as up/up with the correct IPs.
- `show running-config` (or `show interfaces gig0/0.30`) should show `encapsulation dot1Q 30` on the third subinterface.
- Confirm each PC has the correct default gateway, then repeat the inter-VLAN pings. The first ping may time out while ARP resolves, which is normal.

## Key Takeaways

- Router-on-a-Stick uses **one physical link and multiple subinterfaces**, one per VLAN, with `encapsulation dot1q <vlan-id>` binding each subinterface to its VLAN.
- If intra-VLAN pings work but inter-VLAN pings fail, check the router subinterfaces and PC default gateways first.
- Always read CLI output for errors such as `% Incomplete command.`, because later commands may still succeed and hide the mistake.
- The physical interface needs `no shutdown`, but it needs no IP address when subinterfaces are used.
- Restricting the trunk with `switchport trunk allowed vlan` follows the principle of least privilege.

## Notes

- VLAN 10 is named `Front-Disk` in this lab; this may have been meant as `Front-Desk`. Rename it with `vlan 10` then `name Front-Desk` if so.
- Consider changing the native VLAN from the default VLAN 1 on production trunks.

## Tools Used

Cisco Packet Tracer, Cisco IOS CLI

## Skills Demonstrated

VLAN configuration, 802.1Q trunking, inter-VLAN routing, router subinterfaces, network verification, systematic troubleshooting
