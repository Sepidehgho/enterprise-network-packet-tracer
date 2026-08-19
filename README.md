# enterprise-network-packet-tracer
Cisco Packet Tracer lab for routing, switching, IPv4 networking, DHCP, DNS, and network troubleshooting.
# Cisco Packet Tracer – Routed Network with DHCP, DNS & Web Server

## 📌 Project Overview

This project was created using **Cisco Packet Tracer** to design and configure a small routed network consisting of two separate IPv4 networks.

The network demonstrates communication between two subnets through a Cisco router and includes several end devices and network services such as:

* Cisco Router
* Cisco Switch
* DHCP Server
* DNS Server
* Web Server
* Client PCs
* Laptops

The main purpose of this project is to practice **IPv4 addressing, routing, network connectivity, server configuration and troubleshooting** in a simulated Cisco environment.

---

## 🖥️ Network Topology

The network consists of two different /24 networks:


Network 1: 172.16.1.0/24
Network 2: 172.16.2.0/24


The Cisco router provides Layer 3 connectivity between the two networks.

### Logical Topology


                    ┌──────────────────┐
                    │   Cisco Router   │
                    │                  │
                    │ G0/0/0           │
                    │ 172.16.1.1       │
                    │                  │
                    │ G0/0/2           │
                    │ 172.16.2.1       │
                    └───────┬──────────┘
                            │
             ┌──────────────┴──────────────┐
             │                             │
      172.16.1.0/24                 172.16.2.0/24
             │                             │
       ┌─────┴─────┐                 ┌─────┴─────┐
       │   Switch  │                 │   Switch  │
       └─────┬─────┘                 └─────┬─────┘
             │                             │
      ┌──────┼─────────────┐          ┌────┴────┐
      │      │      │      │          │         │
     PC    DHCP    DNS    Web        PC       Laptop


# 🌐 IP Addressing

## Network 1 – 172.16.1.0/24

| Device      |    IP Address | Role            |
| ----------- | ------------: | --------------- |
| Router      |  `172.16.1.1` | Default Gateway |
| DNS Server  |  `172.16.1.2` | DNS Server      |
| Web Server  |  `172.16.1.3` | Web Server      |
| DHCP Server |  `172.16.1.4` | DHCP Server     |
| Client PC   | `172.16.1.10` | Client          |
| Client PC   | `172.16.1.11` | Client          |
| Client PC   | `172.16.1.12` | Client          |

### Subnet

```text
Network:       172.16.1.0/24
Subnet Mask:   255.255.255.0
Default GW:    172.16.1.1
Broadcast:     172.16.1.255
```

---

## Network 2 – 172.16.2.0/24

| Device    |    IP Address | Role            |
| --------- | ------------: | --------------- |
| Router    |  `172.16.2.1` | Default Gateway |
| Client PC | `172.16.2.10` | Client          |
| Laptop    | `172.16.2.11` | Client          |

### Subnet

```text
Network:       172.16.2.0/24
Subnet Mask:   255.255.255.0
Default GW:    172.16.2.1
Broadcast:     172.16.2.255
```

---

# 🔀 Routing

The router connects the two different IP networks.

Because both networks are directly connected to the router, the router can route traffic between them.

```text
172.16.1.0/24
      │
      │
      ▼
172.16.1.1
   Router
172.16.2.1
      │
      │
      ▼
172.16.2.0/24
```

For example, a client in:

```text
172.16.1.0/24
```

can communicate with a client in:

```text
172.16.2.0/24
```

through the router.

---

# 🧩 Network Services

## DHCP Server

The DHCP Server is configured in the `172.16.1.0/24` network.

Its address is:

```text
172.16.1.4
```

The DHCP service can automatically provide clients with network configuration such as:

* IP address
* Subnet mask
* Default gateway
* DNS server

This eliminates the need to manually configure every client.

---

## DNS Server

The DNS Server uses:

```text
172.16.1.2
```

Its purpose is to translate domain names into IP addresses.

For example:

```text
www.example.local
        ↓
172.16.1.3
```

This allows clients to access services using a hostname instead of directly entering an IP address.

---

## Web Server

The Web Server is configured with:

```text
172.16.1.3
```

The server can host a web page that can be accessed by clients using a web browser.

For example:

```text
http://172.16.1.3
```

If DNS is configured correctly, the web server can also be accessed using its hostname.

---

# 🔌 Router Interfaces

The router provides connectivity between the two networks.

### Interface 1

```text
GigabitEthernet0/0/0
IP Address: 172.16.1.1
Subnet Mask: 255.255.255.0
```

### Interface 2

```text
GigabitEthernet0/0/2
IP Address: 172.16.2.1
Subnet Mask: 255.255.255.0
```

These interfaces act as the **default gateways** for their respective networks.

---

# 🖥️ Client Configuration

Clients in the network can be configured either manually or using DHCP.

For a DHCP-based configuration, the client requests its network information from the DHCP server.

A typical client configuration contains:

```text
IP Address:       DHCP
Subnet Mask:      DHCP
Default Gateway:  172.16.1.1
DNS Server:       172.16.1.2
```

Clients in the second network use:

```text
Default Gateway: 172.16.2.1
```

---

# 🧪 Connectivity Testing

After configuring the network, connectivity can be tested using several commands.

## 1. Test the local gateway

From a client in Network 1:

```bash
ping 172.16.1.1
```

From a client in Network 2:

```bash
ping 172.16.2.1
```

---

## 2. Test communication between networks

From a client in Network 1:

```bash
ping 172.16.2.10
```

This verifies that traffic can travel through the router from:

```text
172.16.1.0/24
```

to:

```text
172.16.2.0/24
```

---

## 3. Test the DNS Server

```bash
ping 172.16.1.2
```

---

## 4. Test the Web Server

```bash
ping 172.16.1.3
```

Then open a web browser on a client and enter:

```text
http://172.16.1.3
```

---

# 🔍 Cisco Troubleshooting Commands

The following commands can be used to verify the configuration and troubleshoot connectivity problems.

### Check interfaces

```bash
show ip interface brief
```

This displays:

* Interface status
* IP addresses
* Administrative status
* Protocol status

---

### Check the routing table

```bash
show ip route
```

The router should show both networks as directly connected.

Expected networks:

```text
172.16.1.0/24
172.16.2.0/24
```

---

### Check interface configuration

```bash
show running-config
```

---

### Check MAC addresses

```bash
show interfaces
```

or:

```bash
show interfaces | include address
```

---

### Test connectivity

```bash
ping <IP-address>
```

Example:

```bash
ping 172.16.2.10
```

---

### Trace the path

On a PC:

```bash
tracert 172.16.2.10
```

On Linux/macOS:

```bash
traceroute 172.16.2.10
```

This can be used to verify that traffic is passing through the router.

---

# 🛠️ Technologies Used

* Cisco Packet Tracer
* Cisco IOS
* IPv4
* TCP/IP
* Ethernet
* Routing
* Switching
* DHCP
* DNS
* HTTP/Web Server
* Network Troubleshooting
* Ping
* Traceroute / Tracert
* MAC Addressing
* Subnetting

---

# 🎯 Learning Objectives

This project was created to practice and demonstrate:

1. Designing a small enterprise network
2. Creating multiple IPv4 subnets
3. Configuring router interfaces
4. Configuring default gateways
5. Connecting clients through switches
6. Configuring DHCP services
7. Configuring DNS services
8. Configuring a Web Server
9. Testing communication between different networks
10. Troubleshooting network connectivity
11. Understanding MAC and IP addressing
12. Using Cisco IOS verification commands

---

# 📁 Project Files

The repository contains the Cisco Packet Tracer project file:



The `.pkt` file can be opened using **Cisco Packet Tracer**.



---

# 🚀 Possible Future Improvements

The network can be extended with additional enterprise networking features, for example:

* VLAN configuration
* Inter-VLAN Routing
* DHCP Relay
* Static Routing
* Dynamic Routing with OSPF
* ACLs
* NAT
* Port Security
* SSH instead of Telnet
* Network segmentation
* Firewall configuration
* Redundant links
* Additional servers
* Network monitoring



