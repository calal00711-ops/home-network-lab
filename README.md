# VMware Home Network Infrastructure and Troubleshooting Lab

## Project Overview

This project documents a hands-on network infrastructure assessment conducted using VMware Workstation, Windows Server 2025, Windows 11, Kali Linux, Ubuntu Linux, and pfSense.

The objective was to investigate virtual network configurations, identify connected systems, examine IP addressing, verify DHCP and NAT settings, and document network troubleshooting findings.

The lab demonstrates practical networking knowledge through command-line diagnostics, virtualization management, subnet analysis, and technical documentation.

All testing was performed within a personal virtualized lab environment.

---

## Lab Objectives

1. Identify virtual machines and their network configurations.
2. Examine VMware NAT, Bridged, and Host-only networking.
3. Identify IPv4 addresses and subnet assignments.
4. Investigate DHCP configuration.
5. Verify virtual network gateway addresses.
6. Identify pfSense WAN and LAN interfaces.
7. Perform network connectivity diagnostics.
8. Investigate potential IP address conflicts.
9. Document verified findings and configuration differences.
10. Establish a baseline for future network administration.

---

## Lab Environment

### Virtualization Platform

VMware Workstation

### Operating Systems and Technologies

- Windows Server 2025
- Windows 11
- Ubuntu Linux
- Kali Linux
- pfSense
- Windows PowerShell
- Linux Terminal
- FreeBSD networking utilities

### Networking Technologies

- TCP/IP
- IPv4 addressing
- Subnetting
- DHCP
- Network Address Translation (NAT)
- Bridged networking
- Host-only networking
- ARP
- ICMP
- Virtual network adapters

---

## 1. VMware Virtual Network Configuration

The virtual environment contains multiple VMware network configurations.

### VMnet8: NAT Network

| Property | Configuration |
|---|---|
| Virtual Network | VMnet8 |
| Network Type | NAT |
| Subnet | 192.168.118.0/24 |
| Subnet Mask | 255.255.255.0 |
| NAT Gateway | 192.168.118.2 |
| Host Adapter | 192.168.118.1 |
| DHCP Starting Address | 192.168.118.128 |
| DHCP Ending Address | 192.168.118.254 |
| DHCP Status | Enabled |

VMware NAT allows virtual machines to access external networks through the host computer's network connection.

The VMware DHCP service dynamically assigns addresses to virtual machines connected to this network.

### VMnet1: Host-only Network

| Property | Configuration |
|---|---|
| Virtual Network | VMnet1 |
| Network Type | Host-only |
| Subnet | 192.168.49.0/24 |
| Subnet Mask | 255.255.255.0 |
| DHCP Status | Disabled |
| Host Connection | Connected |

Host-only networking provides a private virtual network for communication between connected virtual machines and the host.

### Bridged Networking

The Ubuntu Server virtual machine was configured to use Bridged networking.

Its observed IPv4 address was:

192.168.1.108/24

Bridged networking connects a virtual machine through the host's physical network adapter.

---

## 2. Virtual Machine Network Inventory

The following addresses were observed during the investigation.

| System | IPv4 Address | Network |
|---|---|---|
| VMware Host Adapter VMnet8 | 192.168.118.1 | NAT |
| VMware NAT Gateway | 192.168.118.2 | NAT |
| Windows Server 2025 | 192.168.118.138 | NAT |
| Windows 11 | 192.168.118.142 | NAT |
| Kali Linux | 192.168.118.129 | NAT |
| Ubuntu Clone | 192.168.118.145 | NAT |
| pfSense WAN | 192.168.118.146 | NAT |
| pfSense LAN | 192.168.1.1 | Host-only |
| Ubuntu Server | 192.168.1.108 | Bridged |

These addresses represent the observed configuration during the assessment.

Dynamically assigned addresses may change when DHCP leases are renewed.

---

## 3. Windows Server Network Investigation

### Objective

Examine the Windows Server 2025 network configuration before preparing the server for Active Directory deployment.

### Command Executed

```powershell
Get-NetIPConfiguration
```

### Observed Results

Interface: Ethernet0

IPv4 Address: 192.168.118.138

Default Gateway: 192.168.118.2

DNS Server: 192.168.118.2

### DHCP Verification

```powershell
Get-NetIPInterface -InterfaceAlias Ethernet0 -AddressFamily IPv4 |
Select-Object InterfaceAlias,Dhcp,ConnectionState
```

### Results

InterfaceAlias: Ethernet0

DHCP: Enabled

ConnectionState: Connected

### Finding

The Windows Server virtual machine was configured to receive its IPv4 network settings automatically through DHCP.

A stable IP configuration will be required for the planned Active Directory domain controller deployment.

---

## 4. Static IP Address Investigation

### Objective

Investigate whether 192.168.118.10 could be considered for a future static IP assignment.

This address falls outside the configured VMware DHCP allocation range.

### PowerShell Connectivity Test

```powershell
Test-Connection -ComputerName 192.168.118.10 -Count 4
```

### Observed Error

```text
ResourceUnavailable
Error due to lack of resources
```

The command did not successfully establish connectivity.

### Additional Connectivity Test

```powershell
ping -4 192.168.118.10
```

### Result

```text
Reply from 192.168.118.138:
Destination host unreachable.
```

### Analysis

The response originated from the Windows Server's own IP address.

Although the ping statistics reported four received responses, these were destination-unreachable messages rather than successful replies from the target.

Therefore, the test did not establish connectivity to 192.168.118.10.

---

## 5. ARP Table Investigation

### Objective

Examine the server's local IPv4 neighbor information.

### Command

```powershell
arp -a
```

### Observed Entries

| IP Address | Observation |
|---|---|
| 192.168.118.2 | Dynamic ARP entry |
| 192.168.118.255 | Broadcast address |
| 224.0.0.22 | Multicast address |
| 224.0.0.252 | Multicast address |

No entry was observed for 192.168.118.10.

### Finding

The absence of an ARP entry did not conclusively establish that the candidate address was unused.

No static IP address was assigned during this investigation.

---

## 6. pfSense Firewall Interface Assessment

### Objective

Identify the firewall's network interfaces and IPv4 configuration.

### Command

```sh
ifconfig em0
```

### WAN Interface

| Property | Value |
|---|---|
| Interface | em0 |
| Description | WAN |
| IPv4 Address | 192.168.118.146 |
| Subnet | 192.168.118.0/24 |
| Interface Status | Active |
| VMware Connection | NAT |

### LAN Interface

| Property | Value |
|---|---|
| Interface | em1 |
| IPv4 Address | 192.168.1.1 |
| Subnet | 192.168.1.0/24 |
| Interface Status | Active |
| VMware Connection | Host-only |

### Finding

The pfSense firewall has interfaces configured on two different IPv4 subnets.

Its WAN interface belongs to VMware's NAT subnet.

Its LAN interface is connected to a Host-only virtual network.

However, the configured pfSense LAN subnet differs from the subnet assigned to VMware VMnet1.

---

## 7. Network Configuration Finding

### Observed Difference

VMware VMnet1:

192.168.49.0/24

pfSense LAN:

192.168.1.0/24

### Technical Analysis

The pfSense LAN interface and the VMware Host-only network have different configured IPv4 subnets.

This difference was identified during the network assessment.

Further connectivity testing would be required to determine whether the configuration affects communication between intended network participants.

No configuration changes were made to resolve this difference during the assessment.

---

## 8. Linux Network Verification

### Command

```bash
ip -4 addr show
```

### Kali Linux

Interface: eth0

IPv4 Address: 192.168.118.129/24

Assignment: Dynamic

### Ubuntu Clone

Interface: ens33

IPv4 Address: 192.168.118.145/24

Assignment: Dynamic

### Ubuntu Server

Interface: ens33

IPv4 Address: 192.168.1.108/24

Assignment: Dynamic

### Finding

Linux networking commands were used to identify active interfaces, IPv4 addresses, and dynamically assigned configurations across multiple virtual machines.

---

## 9. Troubleshooting Methodology

The investigation followed a structured troubleshooting process.

1. Identified the virtual network environment.
2. Examined VMware network adapter settings.
3. Verified DHCP configuration.
4. Identified the NAT gateway.
5. Collected IPv4 addresses from connected systems.
6. Investigated a candidate static IP address.
7. Performed ICMP connectivity testing.
8. Examined ARP information.
9. Inspected pfSense WAN and LAN interfaces.
10. Compared virtual network configurations.

This process emphasized observation and verification before making configuration changes.

---

## 10. Screenshots and Technical Evidence

The following screenshots were collected during the investigation.

### Windows Server Network Baseline

AD-02-Server-Network-Baseline.png

### VMware NAT and DHCP Configuration

AD-3-VMware-NAT-DHCP-Configuration.png.png

### PowerShell Connectivity Test Error

AD-04-Static-IP-Connectivity-Test-Error.png

### VMware NAT Gateway Verification

AD-08-VMware-NAT-Gateway-Verification.png

### pfSense Interface Configuration

NET-01-pfSense-Interface-Configuration.png

### pfSense WAN Interface

NET-02-pfSense-WAN-Interface.png

The screenshots provide supporting evidence for the observed configurations and troubleshooting results.

---

## 11. Skills Demonstrated

### Networking

- IPv4 addressing
- Subnet identification
- DHCP analysis
- NAT networking
- Bridged networking
- Host-only networking
- ARP inspection
- ICMP troubleshooting

### Systems Administration

- Windows Server networking
- Windows PowerShell
- Linux networking commands
- VMware virtual network management
- pfSense interface inspection

### Troubleshooting

- Network discovery
- Command-line diagnostics
- Error interpretation
- IP address conflict investigation
- Configuration comparison
- Technical documentation

---

## 12. Assessment Results

The network discovery and configuration assessment established a documented baseline of the virtualized environment.

### Verified Outcomes

- Identified VMware NAT and Host-only networks.
- Verified the NAT gateway and DHCP allocation range.
- Documented observed virtual machine IP addresses.
- Identified pfSense WAN and LAN interface addresses.
- Examined Windows Server network configuration.
- Investigated a candidate static IP address.
- Identified a difference between pfSense LAN and VMware VMnet1 subnet configurations.

### Assessment Limitations

This project documents network discovery and configuration analysis.

It does not claim:

- Completed end-to-end firewall routing verification.
- Completed domain controller deployment.
- Successful assignment of a static IP address.
- Verified communication between all virtual machines.
- Resolution of every identified configuration difference.

Those activities require separate implementation and verification.

---

## 13. Lessons Learned

This project reinforced the importance of understanding virtual network architecture before modifying network configurations.

The investigation demonstrated how NAT, Host-only, and Bridged networking create different connectivity environments.

It also reinforced the importance of distinguishing successful network communication from diagnostic error responses.

The work provided practical experience using Windows PowerShell, Linux networking commands, VMware configuration tools, and pfSense interface utilities.

---

## Project Status

**Network Discovery and Configuration Assessment: Completed**

**Network Reconfiguration and End-to-End Validation: Not performed as part of this assessment**

This repository documents the verified findings of the network assessment.
