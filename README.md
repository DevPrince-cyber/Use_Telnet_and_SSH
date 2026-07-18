# Remote Network Connectivity Lab

#### Introduction
This repository documents the steps taken to establish a remote connection to a network router using both Telnet and Secure Shell (SSH) protocols. This activity serves as a practical demonstration of verifying network connectivity and understanding the security differences between insecure and secure remote management protocols.

#### Part 1: Verify Connectivity
The initial phase involves ensuring that the host machine (PC) is correctly configured and has a path to the destination device (Router HQ).

#### Step 1: Verify IP Addressing
To confirm that the PC has successfully received an IP address configuration from the DHCP server, access the Command Prompt on the PC and execute the following command:

`ipconfig`

This command displays the current TCP/IP network configuration values, confirming that the host has obtained an IP address, subnet mask, and default gateway.

#### Step 2: Verify Connectivity to HQ
Once the IP configuration is confirmed, use the `ping` command to verify reachability:

`ping 64.100.1.1`

A successful ping response indicates that the routing and physical connectivity between the PC and the HQ router are functional.

#### Part 2: Access a Remote Device
This section demonstrates the transition from insecure remote administration to secure, encrypted management.

#### Step 1: Telnet to HQ
Attempting to connect via Telnet serves as a test of the router's current configuration regarding legacy management protocols.

Command:
`telnet 64.100.1.1`

*Note: In modern network configurations, this connection often fails or is explicitly rejected by the router if Telnet is disabled in favor of SSH for security reasons.*

#### Step 2: SSH to HQ
SSH (Secure Shell) provides a secure, encrypted channel for remote administrative access. To establish a connection, use the following command:

`ssh -l admin 64.100.1.1`

When prompted for the password, enter:
`class`

Upon successful authentication, you will have CLI access to the router HQ, allowing for secure remote device management.

# Markdown

#### Step 1: Verify IP Addressing
![Verify IP Address](verify-ip-address.png)

#### Step 1: Telnet to HQ / Step 2: SSH to HQ
![SSH and Telnet attempt](ssh-telnet-attempt.png)
