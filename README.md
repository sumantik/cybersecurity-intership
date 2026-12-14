# cybersecurity-intership
Hands-on labs, vulnerability assessments, penetration testing reports, and security documentation completed during my 60-day Cybersecurity &amp; Ethical Hacking Internship at ApexPlanet Software Pvt. Ltd.
## Networking Basics

### 1. OSI Model (7 Layers)
The Open Systems Interconnection (OSI) model standardizes how data moves across a network from physical hardware up to user applications:

| Layer | Name | Core Function & Examples |
| :--- | :--- | :--- |
| **7** | **Application** | Provides network services directly to end-user software (HTTP, FTP, DNS, SMTP). |
| **6** | **Presentation** | Handles data translation, character encoding, compression, and encryption (SSL/TLS, ASCII, JPEG). |
| **5** | **Session** | Establishes, manages, and terminates communication sessions between applications (NetBIOS, RPC). |
| **4** | **Transport** | Manages end-to-end delivery, error recovery, and flow control via ports (TCP, UDP). |
| **3** | **Network** | Handles logical addressing and packet routing across different networks (IP, ICMP, routers). |
| **2** | **Data Link** | Manages node-to-node frame delivery and physical addressing on a local segment (MAC addresses, Ethernet, switches). |
| **1** | **Physical** | Transmits raw bitstreams (1s and 0s) over physical media (cables, fiber optics, Wi-Fi radio waves). |

---

### 2. TCP/IP Protocol Suite
The TCP/IP suite is the practical 4-layer model used by the modern internet:
* **Application Layer:** Combines OSI Layers 5–7; handles user-facing protocols (HTTP, DNS, SSH).
* **Transport Layer:** Maps to OSI Layer 4; manages host-to-host communication via TCP and UDP.
* **Internet Layer:** Maps to OSI Layer 3; handles IP addressing and packet routing across networks.
* **Network Interface Layer:** Combines OSI Layers 1–2; handles physical hardware and MAC-level transmission.

**TCP vs. UDP:**
* **TCP (Transmission Control Protocol):** Connection-oriented and reliable. It establishes a session using a **3-way handshake** (`SYN` → `SYN-ACK` → `ACK`), guarantees packet order, and retransmits lost packets (used for web browsing, SSH, and file transfers).
* **UDP (User Datagram Protocol):** Connectionless and faster with lower overhead. It sends datagrams without a handshake or delivery guarantees (used for DNS lookups, video streaming, and online gaming).

---

### 3. DNS & HTTP/HTTPS
* **DNS (Domain Name System):** Acts as the internet's phonebook by translating human-readable domain names (e.g., `example.com`) into machine-routable IP addresses (e.g., `93.184.216.34`) via recursive and authoritative DNS servers.
* **HTTP (Hypertext Transfer Protocol):** The stateless application-layer protocol used to request and deliver web pages (typically on **Port 80**). Data travels in plaintext, leaving it vulnerable to packet sniffing and interception.
* **HTTPS (HTTP Secure):** Wraps standard HTTP traffic inside **TLS (Transport Layer Security)** encryption (typically on **Port 443**). TLS authenticates the server via digital certificates and encrypts all traffic in transit to ensure confidentiality and integrity.

---

### 4. IP Addressing, Subnetting, and NAT
* **IPv4 vs. IPv6:**
  * **IPv4:** Uses 32-bit addresses written in dotted-decimal notation (e.g., `192.168.56.101`), supporting roughly 4.3 billion addresses.
  * **IPv6:** Uses 128-bit hexadecimal addresses (e.g., `2001:0db8:85a3::8a2e:0370:7334`) to solve IPv4 address exhaustion and simplify routing.
* **Subnetting:** Divides a larger IP network into smaller, isolated subnetworks using a **subnet mask** (e.g., `255.255.255.0` or `/24` CIDR notation). The mask separates the **network portion** (shared by all devices on the subnet) from the **host portion** (unique to each device).
* **NAT (Network Address Translation):** Translates private, non-routable internal IP addresses (such as `10.x.x.x`, `172.16.x.x–172.31.x.x`, or `192.168.x.x` in a home network or VM lab) into a single public IP address at the router/gateway, conserving public IPv4 addresses and hiding internal host structures from external networks.
