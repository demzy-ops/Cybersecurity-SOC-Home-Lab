# Cybersecurity-SOC-Home-Lab
Hands-on cybersecurity home lab focused on SIEM, threat detection, network security, vulnerability assessment, and incident response.

# Cybersecurity SOC Home Lab

## Project Overview
This project involves building a simulated Security Operations Center (SOC) environment to gain hands-on experience in cybersecurity, security monitoring, threat detection, network analysis, and incident response.

## Project Status
In Progress

Start Date: December 22, 2026

## Objectives
- Build a virtual cybersecurity lab.
- Configure an isolated virtual network.
- Deploy Wazuh for security monitoring.
- Monitor and investigate security events.
- Perform vulnerability assessments.
- Analyze network traffic.
- Document security incidents and findings.

## Tools and Technologies
- Oracle VirtualBox
- Wazuh SIEM
- Windows 11
- Linux
- Wireshark (planned)
- Nessus (planned)

## Lab Environment

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 5 7520U |
| Host RAM | 16 GB LPDDR5 |
| Host Storage | NVMe SSD |
| Virtualization | Oracle VirtualBox |
| Wazuh Version | 5.0.0 |
| Virtual Machine RAM | 8 GB |
| Virtual CPUs | 4 |
| Virtual Storage | 50 GB |

## Day 1: Lab Setup - December 22, 2026

### Tasks Completed
- Verified hardware specifications and virtualization support.
- Installed Oracle VirtualBox.
- Downloaded the Wazuh virtual appliance.
- Successfully imported Wazuh into VirtualBox.
- Configured virtual CPU and memory allocation.

### Technical Decisions
Allocated 8 GB of RAM and 4 virtual CPUs to the Wazuh
virtual machine to balance security monitoring requirements
with the available hardware resources.

### Challenges Identified
- Limited available system memory.
- Graphics controller compatibility warning.
- Host-only network configuration pending.
- Download integrity verification pending.

### Skills Developed
- Virtualization
- Hardware resource allocation
- Virtual appliance deployment
- System configuration
- Technical troubleshooting

## Project Progress
- [x] Hardware assessment
- [x] VirtualBox installation
- [x] Wazuh appliance deployment (import only)
- [ ] Network configuration
- [ ] Wazuh dashboard setup
- [ ] Endpoint monitoring
- [ ] Security event investigation
- [ ] Network traffic analysis
- [ ] Vulnerability assessment
- [ ] Incident response report
- [ ] Final project documentation


## Lab Setup Documentation

### 1. VirtualBox Installation
Successfully installed Oracle VirtualBox to establish
a virtualized cybersecurity lab environment.

![VirtualBox Installation](screenshots/virtualbox-installation.png.jpeg)

### 2. Wazuh Resource Allocation
Configured the Wazuh virtual appliance with 4 virtual
CPUs and 8 GB of RAM to accommodate the host
computer's hardware limitations.

![Wazuh Resource Allocation](screenshots/wazuh-resource-allocation.png.jpeg)

### 3. Wazuh Appliance Deployment
Successfully imported the Wazuh 5.0.0 virtual appliance
into VirtualBox with 50 GB of virtual storage.

![Wazuh Appliance Import](screenshots/wazuh-appliance-import.png.jpeg)

### 4. Graphics Controller Troubleshooting
Identified a graphics controller compatibility warning
and selected VMSVGA, the recommended graphics
controller for Linux virtual machines.

![Graphics Controller Configuration](screenshots/graphics-controller-configuration.pn.jpeg)
