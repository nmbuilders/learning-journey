 Cybersecurity Lab Progress Report (Kali Linux & Ubuntu VM)

 Overview

This document summarizes practical learning progress in building a virtual cybersecurity lab using Kali Linux and Ubuntu virtual machines. The focus has been on foundational networking, service discovery, packet analysis, and introduction to network security tools.

---

## 1. Virtual Lab Setup

### Tools Used

* VirtualBox
* <img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/12c53df8-5e19-42c8-b536-a8f6fac8c32c" />

* Kali Linux VM
* <img width="1269" height="708" alt="image" src="https://github.com/user-attachments/assets/605d4b1f-38ca-448d-ab5b-1ad7bf8df1f5" />

* Ubuntu VM
* <img width="1280" height="719" alt="image" src="https://github.com/user-attachments/assets/8002e8c2-8fe9-42cc-83ee-577bbbe048f3" />


### Achievements

* Installed and configured both virtual machines
* Verified network communication between VMs
* Ensured both systems are on the same virtual network
* Confirmed IP connectivity using ping tests

---

## 2. Network Connectivity Testing

### Commands Used

```bash
ping <IP-address>
```

### Key Learning

* Successful ping confirms network-layer communication
* 0% packet loss indicates stable connectivity between VMs
* Communication established between Kali (attacker machine) and Ubuntu (target machine)

---

## 3. IP Address Discovery

### Commands Used

```bash
hostname -I
ip a
```

### Key Learning

* Each VM is assigned a unique IP address
* IP addresses are essential for identifying devices on a network
* VirtualBox assigns internal network ranges (e.g. 10.0.2.x or 192.168.x.x)

---

## 4. ARP (Address Resolution Protocol)

### Commands Used

```bash
arp -a
ip neigh
sudo ip neigh flush all
```

### Key Learning

* ARP maps IP addresses to MAC addresses
* Devices use ARP to discover physical addresses on a local network
* ARP requests are broadcast messages
* ARP replies are unicast responses
* ARP tables store recently resolved IP-MAC mappings

### Key Concept

* IP = logical address
* MAC = physical address
* ARP = mechanism that links the two

---

## 5. Network Packet Analysis (Wireshark)

### Tools Used

* Wireshark

### Filters Used

```text
arp
icmp
arp or icmp
```

### Key Learning

* ARP requests appear before communication starts
* ICMP packets are used for ping requests and replies
* Broadcast MAC address: FF:FF:FF:FF:FF:FF
* Difference between broadcast (ARP request) and unicast (ARP reply)

---

## 6. Web Server Setup (Apache)

### Commands Used

```bash
sudo apt install apache2 -y
sudo systemctl start apache2
systemctl status apache2
```

### Key Learning

* Services must be running to expose network ports
* Apache listens on port 80 (HTTP)
* Open ports represent active network services
* Nmap detects open services on a system

---

## 7. Port Scanning (Nmap)

### Tool Used

* Nmap

### Commands Used

```bash
nmap <IP>
nmap -sV <IP>
nmap -sV -p- <IP>
```

### Key Learning

* Port scanning identifies open services on a machine
* `-sV` detects service versions
* Open ports indicate exposed network services
* Closed ports mean no active service is listening

---

## 8. Ettercap Introduction

### Tool Used

* Ettercap

### Setup Steps

* Installed ettercap-graphical
* Launched GUI mode
* Selected network interface
* Scanned for hosts on LAN

### Key Learning

* Ettercap operates at the local network (Layer 2)
* It relies on ARP-based communication
* Hosts on the same subnet can be discovered
* Network visibility depends on correct interface selection

---

## 9. Core Networking Concepts Learned

### ARP Flow

1. Device sends ARP request (broadcast)
2. Target device responds (unicast)
3. Mapping stored in ARP table

### Communication Layers

* Layer 2: MAC addressing (ARP)
* Layer 3: IP addressing (routing, ICMP, TCP/UDP)

---

## 10. Skills Developed

* Virtual machine setup and configuration
* Network troubleshooting in Linux
* Basic Linux command-line usage
* Network scanning with Nmap
* Packet analysis with Wireshark
* Understanding of ARP and local network behavior
* Basic web server deployment in Linux

---

## 11. Next Learning Goals

* Deepen understanding of ARP behavior
* Advanced packet analysis in Wireshark
* Controlled network traffic observation
* Structured use of Ettercap in lab environment
* Introduction to MITM concepts (theoretical first)

---

## Conclusion

This stage of learning establishes a strong foundation in:

* Networking fundamentals
* Service discovery
* Packet-level visibility
* Local network communication behavior

The environment is now ready for advanced network analysis and controlled security testing concepts.
