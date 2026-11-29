# pfSense Network Troubleshooting Lab

## Project Overview
This hands-on lab demonstrates my ability to investigate, diagnose and resolve network connectivity issues in a virtual environment.

## Tools and Technologies
- pfSense Firewall
- VMware Workstation
- Ubuntu Linux
- DHCP
- DNS
- TCP/IP
- ICMP

## Problem Identified
- No internet connectivity
- Missing default route
- Incorrect WAN gateway configuration
- DNS resolution failure

## Troubleshooting Process
1. Checked network interface configurations.
2. Configured the WAN interface to use DHCP.
3. Tested connectivity using ping commands.
4. Investigated the routing table.
5. Identified the missing default route.
6. Added a temporary default gateway.
7. Corrected the default gateway through the pfSense web interface.
8. Verified internet connectivity and DNS resolution.

## Commands Used

```bash
ping -c 4 8.8.8.8
route -n get default
ping -c 4 192.168.24.2
route add default 192.168.24.2
ping -c 4 google.com
```

## Results
- Successfully restored internet connectivity.
- Corrected the default gateway configuration.
- Verified DNS resolution.
- Achieved 0% packet loss during final connectivity tests.
## Skills Demonstrated
- Network troubleshooting
- Firewall configuration
- Routing and gateway management
- Linux command-line skills
- Root cause analysis
- Technical documentation

## Screenshots

### 1. Initial Connectivity Failure
100% packet loss and "No route to host" error.

![Connectivity Failure](IMG_1561.jpeg)

### 2. Gateway Configuration
Gateway configuration changes applied successfully.

![Gateway Configuration](IMG_1560.jpeg)

### 3. Successful Connectivity Test
Internet connectivity and DNS resolution verified with 0% packet loss.

![Successful Connectivity](IMG_1562.jpeg)


## Career Objective
Aspiring SOC Analyst developing practical skills in cybersecurity, network security and security operations.
