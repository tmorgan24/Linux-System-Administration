# Lab 08 - Linux Network Management

## Objective

Develop hands-on Linux system administration skills by examining network interfaces, IP addressing, routing tables, DNS configuration, network connectivity, and listening network sockets.

## Lab Environment

- Operating System: Red Hat Enterprise Linux 10 (RHEL 10)
- Virtualization Platform: Oracle VirtualBox
- Username: linuxadmin
- Hostname: localhost
- Network Interface: enp0s3
- Lab Date: December 26, 2026

## 1. Create Lab Working Directory

Created a dedicated working directory for Lab 08.

```bash
cd ~
mkdir lab08
cd lab08
pwd
```

Working directory:

`/home/linuxadmin/lab08`

## 2. Identify Network Interfaces

Displayed the available network interfaces and examined their operational status.

```bash
ip link show
```

Results:

- lo: Loopback interface
- enp0s3: Ethernet interface
- Interface status: UP
- MTU: 1500

![Network Interfaces](lab08-01-network-interface.png)

## 3. Display IP Addresses

Examined IPv4 and IPv6 addresses assigned to the system.

```bash
ip addr show
```

Results:

- IPv4 Address: 10.0.2.15/24
- Broadcast Address: 10.0.2.255
- Loopback Address: 127.0.0.1/8
- Address Assignment: Dynamic
- IPv6 Configuration: Present

![IP Addresses](lab08-02-ip-addresses.png)

## 4. Check NetworkManager Device Status

Used the NetworkManager command-line interface to verify network device connectivity.

```bash
nmcli device status
```

Results:

- Device: enp0s3
- Type: Ethernet
- State: Connected
- Connection: enp0s3

![NetworkManager Status](lab08-03-networkmanager-status.png)

## 5. Examine the Routing Table

Displayed the system routing table to identify the default gateway and local network routes.

```bash
ip route show
```

Results:

- Default Gateway: 10.0.2.2
- Local Network: 10.0.2.0/24
- Network Interface: enp0s3
- Routing Protocol for Default Route: DHCP
- Route Metric: 100

![Routing Table](lab08-04-routing-table.png)

## 6. Test Default Gateway Connectivity

Verified communication between the Linux virtual machine and its default gateway.

```bash
ping -c 4 10.0.2.2
```

Results:

- Packets Transmitted: 4
- Packets Received: 4
- Packet Loss: 0%
- Average Latency: 6.231 ms
- Connectivity Status: Successful

![Gateway Connectivity](lab08-05-gateway-connectivity.png)

## 7. Test External Network Connectivity

Verified external network connectivity using a public IP address.

```bash
ping -c 4 8.8.8.8
```

Results:

- Packets Transmitted: 4
- Packets Received: 4
- Packet Loss: 0%
- Average Latency: 45.818 ms
- Connectivity Status: Successful

![External Connectivity](lab08-06-external-connectivity.png)

## 8. Verify DNS Resolution

Tested hostname resolution and external connectivity using a domain name.

```bash
ping -c 4 google.com
```

Results:

- Domain: google.com
- Resolved IP Address: 172.253.156.139
- Packets Transmitted: 4
- Packets Received: 4
- Packet Loss: 0%
- Average Latency: 29.632 ms
- DNS Resolution: Successful

![DNS Resolution](lab08-07-dns-resolution.png)

## 9. Examine DNS Configuration

Reviewed the system DNS resolver configuration.

```bash
cat /etc/resolv.conf
```

Results:

- Configuration Managed By: NetworkManager
- IPv4 DNS Server: 172.20.1.1
- IPv6 DNS Server: fd17:625c:f037:2::3

![DNS Configuration](lab08-08-dns-configuration.png)

## 10. Identify Network Sockets and Listening Ports

Examined TCP and UDP listening sockets and identified their associated system processes.

```bash
sudo ss -tulnp
```

Identified the following ports and processes:

| Port | Protocol | Process | Purpose |
|------|----------|---------|---------|
| 22 | TCP | sshd | Secure remote administration |
| 323 | UDP | chronyd | Time synchronization management |
| 631 | TCP | cupsd | Printing services |
| 5353 | UDP | avahi-daemon | Local network discovery |
| 9090 | TCP | systemd | Possible Cockpit web console socket |

Port 9090 was observed listening under systemd. The associated application was not independently verified.

![Network Sockets](lab08-09-network-sockets.png)

## 11. Perform Final Network Verification

Retrieved detailed network interface configuration using NetworkManager.

```bash
nmcli device show enp0s3
```

Verified:

- Network Interface: enp0s3
- Connection Type: Ethernet
- Connection State: 100 (connected)
- IPv4 Address: 10.0.2.15/24
- Default Gateway: 10.0.2.2
- IPv4 DNS Server: 172.20.1.1
- MTU: 1500
- Network Carrier: On
- IPv6 Configuration: Present

![Network Verification](lab08-10-network-verification.png)

## Troubleshooting Experience

During DNS connectivity testing, the following command returned an invalid argument error:

```bash
ping -c google.com
```

Identified that the `-c` option requires a numerical packet count.

Corrected the command:

```bash
ping -c 4 google.com
```

The corrected command successfully resolved the domain name and received all four ICMP replies with zero packet loss.

This exercise reinforced the importance of command syntax, error interpretation, and systematic network troubleshooting.

## Network Troubleshooting Methodology

Applied a structured approach to network diagnostics:

1. Verify network interface status.
2. Confirm IP address assignment.
3. Examine the routing table.
4. Test default gateway connectivity.
5. Test external IP connectivity.
6. Verify DNS resolution.
7. Examine DNS resolver configuration.
8. Identify listening ports and associated processes.
9. Confirm overall network configuration.

## Skills Demonstrated

- Linux network interface administration
- IPv4 and IPv6 configuration inspection
- NetworkManager and nmcli
- Routing table analysis
- Default gateway identification
- DHCP configuration identification
- ICMP connectivity testing
- DNS resolution troubleshooting
- DNS resolver configuration inspection
- TCP and UDP socket analysis
- Network service identification
- Command-line troubleshooting
- Technical documentation

## Enterprise Application

These skills are applicable to Linux server administration, network incident troubleshooting, infrastructure support, service availability verification, and security-related network auditing.

## Conclusion

Successfully completed Linux network management and troubleshooting exercises on Red Hat Enterprise Linux 10.

Verified network interface connectivity, IP addressing, routing, external network access, DNS resolution, and listening network services.

All connectivity tests completed with zero packet loss.

The exercises focused on inspecting and validating existing network configurations without modifying network settings.

**Lab Status: Successfully Completed**
