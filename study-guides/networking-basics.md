# Networking Basics Cheat Sheet

A quick, copy-paste reference covering the **OSI 7-Layer Model**, **TCP vs. UDP**, **common network ports**, and **IPv4 subnetting basics**—designed for students, freshers, and engineers preparing for networking interviews or certifications like CCNA and Network+.

---

## 1. The OSI 7-Layer Model

A conceptual framework showing how data moves from an application on one device across a network to another device. *(Tip: Mnemonic from Layer 7 down to Layer 1 — **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.)*

| Layer | Name | Data Unit (PDU) | Key Function | Examples / Protocols |
| :--- | :--- | :--- | :--- | :--- |
| **7** | **Application** | Data | User-facing network services | HTTP, HTTPS, DNS, SSH, SMTP |
| **6** | **Presentation** | Data | Formatting, encryption, compression | TLS/SSL, JPEG, JSON, ASCII |
| **5** | **Session** | Data | Starts, manages, and ends sessions | NetBIOS, RPC, SIP |
| **4** | **Transport** | Segment / Datagram | End-to-end delivery & port numbers | TCP, UDP |
| **3** | **Network** | Packet | Logical addressing & routing | IPv4, IPv6, ICMP, OSPF, BGP |
| **2** | **Data Link** | Frame | Local MAC addressing & switching | Ethernet, Wi-Fi (802.11), ARP |
| **1** | **Physical** | Bits | Electrical, optical, or radio signals | Fiber, Cat6 cable, Hubs |

---

## 2. TCP vs. UDP

Both operate at **Layer 4 (Transport)** to move data between applications using port numbers.

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Connection** | Connection-oriented (3-way handshake: `SYN`, `SYN-ACK`, `ACK`) | Connectionless (sends without setup) |
| **Reliability** | Reliable (acknowledgments & retransmissions) | Best-effort (no retransmission) |
| **Ordering** | Guarantees packet order | No ordering guarantee |
| **Speed / Overhead** | Slower (larger 20-byte header) | Faster (smaller 8-byte header) |
| **Common Uses** | Web (HTTP/HTTPS), SSH, Email, File transfers | Video calls, Gaming, Live streaming, DNS |

---

## 3. Common Network Ports

| Port | Protocol | Service | Purpose |
| :--- | :--- | :--- | :--- |
| **20 / 21** | TCP | FTP | File Transfer Protocol (data / control) |
| **22** | TCP | SSH / SFTP | Secure remote terminal & file transfer |
| **23** | TCP | Telnet | Unencrypted remote login *(avoid in production)* |
| **25** | TCP | SMTP | Sending email between mail servers |
| **53** | TCP / UDP | DNS | Translates domain names to IP addresses |
| **67 / 68** | UDP | DHCP | Automatically assigns IP addresses |
| **80** | TCP | HTTP | Unencrypted web traffic |
| **123** | UDP | NTP | Network clock synchronization |
| **161 / 162** | UDP | SNMP | Network device monitoring & traps |
| **443** | TCP | HTTPS | Encrypted web traffic (TLS) |
| **3389** | TCP | RDP | Windows Remote Desktop Protocol |

---

## 4. IPv4 Subnetting Basics

An IPv4 address is **32 bits** long, written as four octets separated by dots (e.g., `192.168.1.10/24`). The **CIDR prefix** (`/24`) tells you how many leading bits belong to the **network**; the remaining bits belong to **hosts**.

* **Total IPs formula:** $2^{(32 - \text{prefix})}$
* **Usable host IPs formula:** $2^{(32 - \text{prefix})} - 2$ *(subtracts the Network ID and Broadcast address)*

### Quick Reference Table

| CIDR | Subnet Mask | Total IPs | Usable Hosts | Typical Use |
| :--- | :--- | :--- | :--- | :--- |
| **/24** | `255.255.255.0` | 256 | 254 | Standard office / home LAN |
| **/25** | `255.255.255.128` | 128 | 126 | Medium department subnet |
| **/26** | `255.255.255.192` | 64 | 62 | Small floor / VLAN |
| **/27** | `255.255.255.224` | 32 | 30 | Small team / server segment |
| **/28** | `255.255.255.240` | 16 | 14 | Branch / DMZ subnet |
| **/29** | `255.255.255.248` | 8 | 6 | Tiny firewall / gateway link |
| **/30** | `255.255.255.252` | 4 | 2 | Point-to-point router link |
| **/32** | `255.255.255.255` | 1 | 1 | Single specific host route |

### Worked Example: `192.168.1.0/26`
* **Host bits:** $32 - 26 = 6$
* **Block size (Total IPs):** $2^6 = 64$
* **Subnets created:** `192.168.1.0`, `192.168.1.64`, `192.168.1.128`, `192.168.1.192`
* **First subnet range:** Network ID `192.168.1.0` | Usable `192.168.1.1 – 192.168.1.62` | Broadcast `192.168.1.63`

---

## 5. Private IPv4 Ranges (RFC 1918)

These addresses are used inside local networks and are **not** routed directly on the public internet:
* `10.0.0.0/8` (`10.0.0.0 – 10.255.255.255`)
* `172.16.0.0/12` (`172.16.0.0 – 172.31.255.255`)
* `192.168.0.0/16` (`192.168.0.0 – 192.168.255.255`)

---

> Explore more free guides and career resources at [StudentsTips](https://github.com/studentstips/StudentsTips) | [studentstips.com](https://www.studentstips.com)
