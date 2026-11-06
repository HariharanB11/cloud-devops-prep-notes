# 02. Computer Networking – Complete Interview Preparation Notes

**Target Roles:** DevOps Engineer | AWS Cloud Engineer | Cloud Operations Engineer | SRE | Platform Engineer  
**Experience Level:** 1–3 Years  
**Priority:** P1 – Essential

---

# Table of Contents

1. Networking Fundamentals
2. Networking Models – OSI and TCP/IP
3. TCP, UDP, Ports and Sockets
4. Core Networking Protocols
5. Routing and Switching
6. DNS and Web Communication
7. TLS/SSL and HTTPS
8. Reverse Proxy, Forward Proxy, Load Balancer and CDN
9. Network Security
10. Networking Commands and Practical Usage
11. Networking Troubleshooting Methodology
12. Important Networking Interview Questions
13. Production-Based Scenario Questions
14. AWS Networking Interview Questions
15. Hands-on Networking Exercises
16. Quick Revision Cheat Sheet

---

# 1. Networking Fundamentals

## 1.1 What is Computer Networking?

Computer networking is the process of connecting multiple devices so they can communicate and exchange data.

**Example:**

When a user opens `https://example.com`:

1. Browser checks DNS.
2. DNS resolves the domain to an IP address.
3. Client establishes a TCP connection.
4. TLS handshake establishes secure communication.
5. Browser sends an HTTP request.
6. Server processes the request.
7. Server returns an HTTP response.

**DevOps relevance:** Networking is essential for application deployment, server communication, Kubernetes, AWS infrastructure, load balancing and production troubleshooting.

## 1.2 LAN, WAN, MAN, Internet and Intranet

| Type | Meaning | Example |
|---|---|---|
| LAN | Local Area Network | Office network |
| WAN | Wide Area Network | Network connecting multiple offices |
| MAN | Metropolitan Area Network | City-wide network |
| Internet | Global public network | Public websites |
| Intranet | Private internal network | Company internal portal |

**Interview question: What is the difference between LAN and WAN?**

LAN connects devices within a limited geographical area, whereas WAN connects networks across larger geographical distances.

## 1.3 Public and Private IP Addresses

An IP address identifies a device or network interface for communication.

### Public IP

- Globally routable on the internet.
- Assigned by an ISP or cloud provider.
- Used for internet-facing applications.

### Private IP

Used inside private networks and not directly routable across the public internet.

Private IPv4 ranges:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

**AWS example:**

An EC2 instance can have:
- Private IP: 10.0.1.10
- Public IP: 54.x.x.x

The private IP is used for internal VPC communication, while the public IP can provide internet connectivity.

## 1.4 IPv4 and IPv6

### IPv4

- 32-bit address.
- Written in dotted decimal format.
- Example: `192.168.1.10`
- Approximately 4.3 billion possible addresses.

### IPv6

- 128-bit address.
- Written in hexadecimal.
- Example: `2001:db8::1`
- Provides a much larger address space.

**Interview question: Why was IPv6 introduced?**

IPv4 has a limited address space. IPv6 was introduced to provide a significantly larger address space and support modern internet growth.

## 1.5 MAC Address

MAC stands for Media Access Control.

- A Layer 2 hardware/interface address.
- Used for communication within a local network.
- Typically represented as six hexadecimal pairs.

Example:

`00:1A:2B:3C:4D:5E`

**IP vs MAC:**

| IP Address | MAC Address |
|---|---|
| Layer 3 | Layer 2 |
| Logical address | Link-layer address |
| Used for routing | Used for local network delivery |
| Can change | Usually associated with network interface |

## 1.6 Subnetting and CIDR

Subnetting divides a larger network into smaller networks.

CIDR stands for Classless Inter-Domain Routing.

Example:

`192.168.1.0/24`

- Network: 192.168.1.0
- Subnet mask: 255.255.255.0
- Total addresses: 256
- Traditional usable host addresses: 254

### Common CIDR ranges

| CIDR | Total IPv4 Addresses | Traditional Usable Hosts |
|---|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |
| /32 | 1 | 1 address |

Note: AWS reserves five IPv4 addresses in each subnet, so AWS usable address counts differ.

### Example

A VPC has CIDR:

`10.0.0.0/16`

It can be divided into:

- Public subnet: 10.0.1.0/24
- Private subnet: 10.0.2.0/24
- Database subnet: 10.0.3.0/24

Each subnet is a smaller network within the VPC.

### Subnetting formula

For IPv4:

Total addresses = 2^(32 - prefix length)

Traditional usable hosts in a normal subnet = Total addresses - 2.

Exceptions exist for special prefix lengths and cloud provider reservations.

## 1.7 Default Gateway

A default gateway is the device through which a system sends traffic destined for networks outside its local subnet.

Example:

- Server IP: 192.168.1.10
- Gateway: 192.168.1.1
- Destination: 8.8.8.8

Since 8.8.8.8 is outside the local subnet, the server forwards traffic to its default gateway.

Command:

```bash
ip route
```

## 1.8 Static IP vs Dynamic IP

**Static IP:** Manually configured or reserved and remains consistent.

**Dynamic IP:** Assigned automatically, commonly using DHCP.

Use cases:
- Static/reserved IP: servers, infrastructure endpoints.
- Dynamic IP: user devices and temporary workloads.

## 1.9 DHCP

DHCP stands for Dynamic Host Configuration Protocol.

It automatically assigns network configuration to devices.

### DORA process

1. Discover – Client broadcasts DHCP Discover.
2. Offer – DHCP server offers an IP.
3. Request – Client requests the offered IP.
4. Acknowledge – Server confirms the lease.

DHCP generally uses:
- UDP port 67 – Server.
- UDP port 68 – Client.

## 1.10 NAT and PAT

### NAT – Network Address Translation

NAT translates IP addresses between networks.

Example:

A private EC2 instance accesses the internet through a NAT Gateway using a public IP address.

### PAT – Port Address Translation

PAT translates multiple private connections using different source ports while sharing a public IP.

It is commonly called NAT overload.

**Interview question: Why do private EC2 instances need a NAT Gateway?**

Private EC2 instances may need outbound internet access to download packages, updates or external dependencies without receiving direct inbound internet connections.

---

# 2. Networking Models – OSI and TCP/IP

## 2.1 OSI Model

OSI stands for Open Systems Interconnection.

It has seven layers.

| Layer | Name | Function | Examples |
|---|---|---|---|
| 7 | Application | Application-level communication | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encryption | TLS, encoding |
| 5 | Session | Session management | Session control |
| 4 | Transport | End-to-end delivery | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, ICMP |
| 2 | Data Link | Local network delivery | Ethernet, MAC |
| 1 | Physical | Physical signal transmission | Cables, fiber |

### Easy way to remember

All People Seem To Need Data Processing.

### Interview question: At which OSI layer does a router work?

A router primarily operates at Layer 3 (Network Layer) because it forwards packets based on IP addresses.

A switch typically operates at Layer 2 (Data Link Layer).

## 2.2 TCP/IP Model

The TCP/IP model has four commonly described layers.

| TCP/IP Layer | OSI Equivalent |
|---|---|
| Application | Application, Presentation, Session |
| Transport | Transport |
| Internet | Network |
| Network Access | Data Link, Physical |

## 2.3 Encapsulation and Decapsulation

Encapsulation happens when data moves down the networking stack before transmission.

Example:

1. Application creates HTTP data.
2. Transport layer adds TCP header.
3. Network layer adds IP header.
4. Data link layer adds Ethernet header and trailer.
5. Data is transmitted as bits.

Decapsulation happens at the receiving device when headers are processed and removed layer by layer.

Important terms:

- Application data
- TCP segment / UDP datagram
- IP packet
- Ethernet frame
- Bits

---

# 3. TCP, UDP, Ports and Sockets

## 3.1 TCP

TCP stands for Transmission Control Protocol.

Features:

- Connection-oriented.
- Reliable delivery.
- Ordered data transmission.
- Error detection and retransmission.
- Flow control and congestion control.

Used by:
- HTTP/1.1
- HTTPS
- SSH
- FTP
- Database connections

## 3.2 TCP Three-Way Handshake

TCP establishes a connection using three steps.

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client acknowledges.

```text
Client                  Server
  |                        |
  |-------- SYN ---------->|
  |                        |
  |<----- SYN-ACK ---------|
  |                        |
  |-------- ACK ---------->|
  |                        |
  |   Connection Established
```

**Interview question: Why does TCP use a three-way handshake?**

It establishes and synchronizes connection state and initial sequence numbers between the client and server.

## 3.3 TCP Connection Termination

A normal TCP connection termination generally uses four steps:

1. FIN
2. ACK
3. FIN
4. ACK

TCP can also close connections through RST in certain situations.

## 3.4 UDP

UDP stands for User Datagram Protocol.

Features:

- Connectionless.
- No guaranteed delivery.
- No built-in retransmission.
- Lower protocol overhead.
- Does not guarantee packet ordering.

Used by:
- DNS queries (commonly).
- DHCP.
- VoIP.
- Streaming.
- Real-time communication.

## 3.5 TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Ordered delivery | No ordering guarantee |
| More protocol overhead | Lower overhead |
| Handshake | No connection handshake |
| SSH, HTTPS | DNS, DHCP, VoIP |

## 3.6 Ports and Sockets

A port identifies an application/service endpoint on a host.

A socket is a communication endpoint, commonly represented by an IP address, transport protocol and port.

Example:

`192.168.1.10:443`

Important port numbers:

| Port | Protocol / Service |
|---:|---|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 123 | NTP |
| 143 | IMAP |
| 161/162 | SNMP |
| 389 | LDAP |
| 443 | HTTPS |
| 445 | SMB |
| 465/587 | SMTP over TLS / submission |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 6443 | Kubernetes API |
| 8080 | Common alternate HTTP |
| 9090 | Common Prometheus port |
| 3000 | Common Grafana port |

**Interview question: What happens if two applications use the same port?**

Two processes generally cannot bind to the same IP address and port with the same protocol unless special socket options or configurations allow it. The second application may fail with an address-already-in-use error.

---

# 4. Core Networking Protocols

## 4.1 HTTP

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and web servers.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Discover communication options |

### HTTP status codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 4.2 HTTPS

HTTPS is HTTP communication protected using TLS.

Default port: 443.

HTTPS provides:

- Confidentiality through encryption.
- Integrity through cryptographic protection.
- Authentication through digital certificates.

## 4.3 DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses.

Example:

`google.com → IP address`

DNS commonly uses:
- UDP port 53.
- TCP port 53 for cases such as larger responses and zone transfers.

## 4.4 SSH

SSH stands for Secure Shell.

It provides secure remote access to servers.

Default port: 22.

Example:

```bash
ssh ubuntu@192.168.1.10
```

Copy a file:

```bash
scp file.txt ubuntu@192.168.1.10:/home/ubuntu/
```

Use key authentication:

```bash
ssh -i mykey.pem ubuntu@SERVER_IP
```

## 4.5 FTP and SFTP

FTP:
- File Transfer Protocol.
- Traditionally uses ports 20 and 21.
- Does not encrypt credentials or data by default.

SFTP:
- SSH File Transfer Protocol.
- Runs over SSH.
- Usually uses port 22.
- Encrypts data in transit.

**Interview question: Difference between FTP and SFTP?**

FTP is a traditional file transfer protocol and is not encrypted by default. SFTP transfers files securely over SSH.

## 4.6 SMTP

SMTP stands for Simple Mail Transfer Protocol.

Used to send emails.

Common ports:
- 25 – Server-to-server SMTP.
- 587 – Message submission with STARTTLS.
- 465 – SMTP over implicit TLS.

## 4.7 DHCP

Automatically assigns IP addresses and network configuration.

Uses UDP 67 and 68.

## 4.8 ICMP

Internet Control Message Protocol.

Used for network diagnostics and error reporting.

Example:

```bash
ping 8.8.8.8
```

ICMP is not TCP or UDP.

## 4.9 ARP

Address Resolution Protocol.

Maps an IPv4 address to a MAC address on a local network.

Example:

```bash
ip neigh
```

ARP operates within IPv4 local network communication.

IPv6 uses Neighbor Discovery Protocol instead of ARP.

## 4.10 TLS/SSL

TLS stands for Transport Layer Security.

It provides encrypted communication between clients and servers.

SSL is an older, deprecated protocol. Modern secure communication uses TLS.

## 4.11 WebSocket

WebSocket provides persistent, bidirectional communication between client and server over a single connection.

Common use cases:
- Chat applications.
- Real-time dashboards.
- Notifications.
- Live tracking applications.

WebSocket starts with an HTTP Upgrade handshake.

## 4.12 NTP

Network Time Protocol synchronizes system clocks.

Common port: UDP 123.

Why is NTP important in DevOps?

- Accurate log timestamps.
- Distributed system consistency.
- Certificate validation.
- Monitoring and incident investigation.

---

# 5. Routing and Switching

## 5.1 What is Routing?

Routing determines the path packets take to reach their destination.

Routers use routing tables to forward packets.

Command:

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0
```

The default route sends traffic to destinations without a more specific matching route.

## 5.2 Static Routing

Routes are manually configured by administrators.

Advantages:
- Simple for small networks.
- Predictable.

Disadvantages:
- Manual maintenance.
- Difficult to scale.

## 5.3 Dynamic Routing

Routers exchange routing information using routing protocols.

Examples:
- OSPF.
- BGP.
- IS-IS.
- RIP.

BGP is widely used for routing between autonomous systems on the internet.

## 5.4 Routing vs Switching

| Routing | Switching |
|---|---|
| Operates primarily at Layer 3 | Traditional switching operates at Layer 2 |
| Uses IP addresses | Uses MAC addresses |
| Connects different networks | Connects devices within a LAN/VLAN |
| Uses routing tables | Uses MAC address tables |

## 5.5 VLAN

VLAN stands for Virtual Local Area Network.

It logically separates devices into different broadcast domains within a switched network.

Example:

- VLAN 10 – Development.
- VLAN 20 – Production.
- VLAN 30 – Management.

## 5.6 Asymmetric Routing

Asymmetric routing occurs when outgoing and incoming traffic follow different network paths.

It can cause issues with:
- Stateful firewalls.
- Network troubleshooting.
- Connection tracking.
- Packet inspection.

## 5.7 Internet Gateway and NAT Gateway (AWS)

### Internet Gateway

An Internet Gateway allows resources in a VPC to communicate with the internet when routing and security rules permit.

A public subnet typically has a route:

`0.0.0.0/0 → Internet Gateway`

### NAT Gateway

A NAT Gateway allows resources in private subnets to initiate outbound IPv4 internet connections without allowing unsolicited internet-initiated inbound connections.

Typical route:

`0.0.0.0/0 → NAT Gateway`

Important:
- NAT Gateway is deployed in a public subnet.
- It requires an Internet Gateway for internet access.
- Private subnet instances use it as their default internet route.
- NAT Gateway does not replace security groups or firewalls.

---

# 6. DNS and Web Communication

## 6.1 DNS Resolution Process

When a user visits `www.example.com`:

1. Browser checks its DNS cache.
2. Operating system checks its DNS cache.
3. Resolver configuration determines the DNS resolver.
4. Recursive resolver checks its cache.
5. If necessary, resolver queries DNS hierarchy.
6. Root server directs it to the relevant TLD servers.
7. TLD server directs it to the authoritative nameservers.
8. Authoritative server returns the requested record.
9. Resolver returns the answer to the client.
10. Browser connects to the returned IP address.

Actual resolution may involve caching and other optimizations, so not every lookup requires contacting all DNS hierarchy levels.

## 6.2 DNS Record Types

| Record | Purpose |
|---|---|
| A | Domain to IPv4 |
| AAAA | Domain to IPv6 |
| CNAME | Alias to another hostname |
| MX | Mail server |
| TXT | Text information, SPF and domain verification |
| NS | Nameserver |
| PTR | Reverse DNS |
| SOA | Zone authority information |

Examples:

```bash
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig -x 8.8.8.8
```

## 6.3 Recursive vs Authoritative DNS

**Recursive resolver:**
- Receives client DNS requests.
- Finds the answer using cache or DNS hierarchy.
- Returns the result.

**Authoritative DNS server:**
- Holds authoritative DNS records for a zone.
- Returns records for domains it manages.

## 6.4 DNS TTL

TTL means Time To Live.

It determines how long a DNS record may be cached.

Example:

TTL = 300 seconds.

A resolver can cache the record for up to 300 seconds.

Lower TTL can help during planned DNS changes, but does not guarantee every client immediately receives the new value.

## 6.5 Domain Registration and Delegation

Domain registration reserves a domain name through a registrar.

DNS delegation specifies which nameservers are authoritative for a domain or subdomain.

Example:

`example.com → ns1.example-dns.com`

A registrar, DNS hosting provider and web hosting provider can be different companies.

---

# 7. TLS/SSL and HTTPS

## 7.1 What is TLS?

TLS protects data exchanged between clients and servers.

It provides:
- Encryption.
- Integrity.
- Authentication.

## 7.2 TLS Handshake

A simplified TLS 1.3 handshake:

1. Client sends ClientHello with supported versions and cipher suites and key-share information.
2. Server responds with ServerHello and its key-share information.
3. Server sends its certificate and authentication information.
4. Client validates the certificate and server identity.
5. Both sides derive session keys.
6. Encrypted application communication begins.

TLS 1.2 has different handshake details and may require additional round trips.

## 7.3 SSL Certificate

A digital certificate binds a public key to an identity, such as a domain name.

Certificate contents include:
- Subject.
- Subject Alternative Names (SAN).
- Issuer.
- Public key.
- Validity period.
- Digital signature.

## 7.4 Certificate Chain

A typical certificate chain:

1. Root CA.
2. Intermediate CA.
3. Server certificate.

The client verifies the certificate chain against trusted certificate authorities.

## 7.5 Certificate Troubleshooting

Check certificate details:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Inspect certificate:

```bash
openssl x509 -in certificate.crt -text -noout
```

Check expiration:

```bash
openssl x509 -in certificate.crt -noout -dates
```

Check hostname:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Common TLS problems:
- Expired certificate.
- Hostname mismatch.
- Missing intermediate certificate.
- Untrusted CA.
- Unsupported TLS version.
- Cipher mismatch.
- Incorrect system clock.

---

# 8. Reverse Proxy, Forward Proxy, Load Balancer and CDN

## 8.1 Reverse Proxy

A reverse proxy sits in front of backend servers and receives requests on their behalf.

Examples:
- Nginx.
- HAProxy.
- Apache HTTP Server.

Responsibilities:
- Request forwarding.
- TLS termination.
- Load distribution.
- Caching.
- Access control.

Example:

```text
Client
  |
  v
Nginx Reverse Proxy
  |
  +------ Backend 1
  |
  +------ Backend 2
```

## 8.2 Forward Proxy

A forward proxy sits between clients and external servers.

Common purposes:
- Internet access control.
- Content filtering.
- Monitoring.
- IP masking.

## 8.3 Load Balancer

A load balancer distributes incoming traffic across multiple backend servers.

Common algorithms:
- Round Robin.
- Least Connections.
- Weighted Round Robin.
- IP Hash.

Types:

**Layer 4 Load Balancer**
- Works with TCP/UDP connections.
- Uses network and transport information.

**Layer 7 Load Balancer**
- Understands application protocols such as HTTP.
- Can route based on hostname, path or headers.

AWS examples:
- Application Load Balancer – Layer 7.
- Network Load Balancer – Layer 4.
- Gateway Load Balancer – Used for deploying and scaling network virtual appliances.

## 8.4 CDN

CDN stands for Content Delivery Network.

It distributes content through geographically distributed edge locations.

Benefits:
- Reduced latency.
- Reduced origin load.
- Faster static content delivery.
- Improved availability and DDoS resilience.

AWS example: Amazon CloudFront.

---

# 9. Network Security

## 9.1 Firewall

A firewall controls network traffic based on configured rules.

It can filter traffic based on:
- Source IP.
- Destination IP.
- Port.
- Protocol.
- Connection state.
- Application characteristics, depending on firewall type.

## 9.2 Security Groups (AWS)

Security Groups are stateful virtual firewalls associated with AWS network interfaces and resources such as EC2 instances.

Characteristics:
- Allow rules only.
- Stateful.
- Return traffic for permitted connections is automatically allowed.
- Rules can reference other security groups.

Example:

Application EC2:
- Inbound TCP 443 from internet-facing ALB security group.
- No direct SSH access from the internet.

## 9.3 Network ACL (NACL)

NACL is a subnet-level firewall in AWS.

Characteristics:
- Stateless.
- Supports allow and deny rules.
- Uses numbered rules evaluated in ascending order.
- Requires inbound and outbound rules.

## 9.4 Security Group vs NACL

| Security Group | NACL |
|---|---|
| Resource/ENI level | Subnet level |
| Stateful | Stateless |
| Allow rules only | Allow and deny |
| Return traffic automatically allowed | Return traffic must be permitted explicitly |
| Evaluates all applicable rules | Evaluates rules by number |

## 9.5 VPN

VPN stands for Virtual Private Network.

It creates an encrypted communication path over an untrusted network.

Use cases:
- Remote employee access.
- Connecting offices.
- Connecting on-premises infrastructure to AWS.

AWS examples:
- Site-to-Site VPN.
- AWS Client VPN.

## 9.6 DDoS Protection

DDoS stands for Distributed Denial of Service.

Attackers generate large amounts of traffic to exhaust resources or disrupt availability.

Protection methods:
- Rate limiting.
- WAF.
- CDN.
- Traffic filtering.
- Autoscaling.
- DDoS protection services.

AWS example: AWS Shield and AWS WAF.

---

# 10. Networking Commands and Practical Usage

## 10.1 Check IP Address

```bash
ip addr
ip -br addr
hostname -I
```

## 10.2 Check Routing Table

```bash
ip route
ip route get 8.8.8.8
```

## 10.3 Check Network Interfaces

```bash
ip link
```

## 10.4 Test Connectivity

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Difference:
- If IP ping works but domain ping fails, investigate DNS.
- If both fail, investigate connectivity, routing and ICMP filtering.

Remember: Ping failure alone does not prove that an application is unavailable. ICMP may be blocked.

## 10.5 Trace Network Path

```bash
traceroute google.com
tracepath google.com
```

Alternative:

```bash
mtr google.com
```

`mtr` combines continuous ping and traceroute-style path analysis.

## 10.6 Check Listening Ports

```bash
ss -tulnp
ss -lntp
ss -ant
```

Options:
- t – TCP.
- u – UDP.
- l – Listening.
- n – Numeric.
- p – Process information.

## 10.7 Find Process Using a Port

```bash
sudo lsof -i :8080
sudo ss -lntp | grep 8080
```

## 10.8 Test Port Connectivity

```bash
nc -zv SERVER_IP 443
nc -zv SERVER_IP 22
```

## 10.9 DNS Troubleshooting

```bash
dig google.com
dig +short google.com
nslookup google.com
host google.com
```

Check configured DNS:

```bash
cat /etc/resolv.conf
```

## 10.10 HTTP Troubleshooting

```bash
curl -I https://example.com
curl -v https://example.com
curl -L https://example.com
```

Check response headers:

```bash
curl -sI https://example.com
```

Check only HTTP status:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

## 10.11 Test TLS

```bash
openssl s_client -connect example.com:443 -servername example.com
```

## 10.12 Packet Capture

`tcpdump` captures network packets.

Capture traffic on an interface:

```bash
sudo tcpdump -i eth0
```

Capture port 443:

```bash
sudo tcpdump -i eth0 port 443
```

Capture traffic from a specific host:

```bash
sudo tcpdump -i eth0 host 192.168.1.10
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

Save capture:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Read capture:

```bash
tcpdump -r capture.pcap
```

Use Wireshark to inspect packet captures graphically.

**Important:** Packet captures may contain sensitive information. Capture only authorized traffic and protect the resulting files.

---

# 11. Networking Troubleshooting Methodology

Use this troubleshooting sequence in production:

1. Understand the problem and scope.
2. Identify affected users and services.
3. Check whether DNS resolves.
4. Check IP reachability where appropriate.
5. Verify the route.
6. Check port connectivity.
7. Check firewall and security rules.
8. Check TLS and certificates.
9. Check HTTP response.
10. Check application and backend health.
11. Identify root cause.
12. Mitigate and verify.
13. Document RCA.

## 11.1 Connection Timeout vs Connection Refused

### Connection Timeout

The client does not receive a response within the timeout period.

Possible causes:
- Firewall dropping traffic.
- Incorrect routing.
- Server unreachable.
- Network outage.
- Server overloaded.

### Connection Refused

The destination is reachable, but the connection is actively rejected.

Possible causes:
- Service not running.
- No process listening on the port.
- Firewall actively rejecting traffic.
- Application bound to a different interface.

Interview answer:

A timeout generally indicates that a connection could not be established in time. Connection refused generally means the connection attempt received an active rejection.

## 11.2 Website Is Not Opening

Investigate:

```bash
dig example.com
ping example.com
curl -Iv https://example.com
nc -zv example.com 443
traceroute example.com
```

Then investigate:
- DNS.
- Routing.
- Security groups.
- NACLs.
- Firewall.
- Load balancer health.
- TLS.
- Application logs.

## 11.3 HTTP 502 Bad Gateway

Meaning:

A gateway or proxy received an invalid response from an upstream server.

Possible causes:
- Backend application down.
- Incorrect upstream configuration.
- Backend connection reset.
- Backend protocol mismatch.
- Proxy timeout or upstream failure.

Check:

```bash
systemctl status nginx
curl -v http://127.0.0.1:8080
sudo journalctl -u nginx -n 100
```

## 11.4 HTTP 503 Service Unavailable

Possible causes:
- No healthy backend servers.
- Application overloaded.
- Maintenance mode.
- Capacity shortage.
- Load balancer target health failure.

## 11.5 HTTP 504 Gateway Timeout

Meaning:

The gateway did not receive a timely response from the upstream service.

Possible causes:
- Slow backend.
- Database delays.
- Network latency.
- Incorrect timeout configuration.
- Backend resource exhaustion.

---

# 12. Important Networking Interview Questions and Answers

## Q1. What is an IP address?

An IP address is a logical network address used to identify a network interface and route packets across IP networks.

## Q2. What is the difference between public and private IP?

Public IP addresses are globally routable. Private IP addresses are used inside private networks and require NAT or another gateway for typical internet access.

## Q3. What is subnetting?

Subnetting divides a larger IP network into smaller logical networks to improve address management, isolation and routing.

## Q4. What is CIDR?

CIDR is a method of representing IP networks using prefix notation, such as `10.0.0.0/16`.

## Q5. What is a default gateway?

It is the next-hop device used when a destination does not match a more specific route.

## Q6. What is DNS?

DNS translates domain names into IP addresses and provides other domain-related records.

## Q7. What is DHCP?

DHCP automatically assigns IP addresses and network configuration to clients.

## Q8. What is NAT?

NAT translates IP addresses between networks, commonly allowing private IPv4 addresses to communicate externally.

## Q9. What is the OSI model?

A seven-layer reference model used to understand network communication and troubleshoot networking issues.

## Q10. What is the difference between TCP and UDP?

TCP provides reliable, ordered, connection-oriented delivery. UDP provides connectionless datagram delivery without built-in reliability or ordering guarantees.

## Q11. Explain the TCP three-way handshake.

SYN, SYN-ACK and ACK establish a TCP connection and synchronize connection state.

## Q12. What is a port?

A port identifies a service or application endpoint on a host.

## Q13. What is a socket?

A socket is a communication endpoint associated with a transport protocol and network addressing information.

## Q14. What is the difference between HTTP and HTTPS?

HTTPS is HTTP protected by TLS encryption and authentication.

## Q15. What is ARP?

ARP resolves an IPv4 address to a MAC address on a local network.

## Q16. What is ICMP?

ICMP is used for IP network diagnostics and error reporting.

## Q17. What is a reverse proxy?

A reverse proxy receives client requests and forwards them to backend servers.

## Q18. What is a load balancer?

It distributes incoming traffic across multiple backend servers to improve scalability and availability.

## Q19. What is the difference between Layer 4 and Layer 7 load balancing?

Layer 4 uses transport-level information such as TCP/UDP addresses and ports. Layer 7 understands application protocols such as HTTP and can route using hostnames, paths and headers.

## Q20. What is a CDN?

A CDN distributes content across geographically distributed edge locations to reduce latency and origin load.

## Q21. What is a TLS certificate?

It is a digital certificate that binds a public key to an identity, such as a domain name.

## Q22. What is a DNS TTL?

TTL determines how long DNS records can be cached.

## Q23. What is a VLAN?

A VLAN logically separates devices into different Layer 2 broadcast domains.

## Q24. What is asymmetric routing?

It occurs when request and response packets follow different network paths.

## Q25. What is packet loss?

Packet loss occurs when transmitted network packets fail to reach their destination.

## Q26. What is latency?

Latency is the time taken for data to travel between endpoints.

## Q27. What is bandwidth?

Bandwidth is the maximum data transfer capacity of a network connection.

## Q28. What is throughput?

Throughput is the actual amount of data successfully transferred per unit of time.

## Q29. What is the difference between bandwidth and latency?

Bandwidth represents data transfer capacity, while latency represents communication delay.

## Q30. What is MTU?

Maximum Transmission Unit is the maximum packet payload size that can be transmitted over a network link without fragmentation at that layer.

A common Ethernet MTU is 1500 bytes.

## Q31. What is a firewall?

A firewall controls incoming and outgoing traffic based on security policies.

## Q32. What is a VPN?

A VPN creates a protected communication tunnel over an untrusted network.

## Q33. What is the difference between Security Groups and NACLs?

Security Groups are stateful and associated with network interfaces. NACLs are stateless and applied at subnet level.

## Q34. What is a NAT Gateway?

An AWS managed service that allows private subnet resources to initiate outbound IPv4 connections without exposing them to unsolicited inbound internet connections.

## Q35. What is the difference between an Internet Gateway and NAT Gateway?

An Internet Gateway enables internet connectivity for appropriately routed VPC resources. A NAT Gateway provides outbound IPv4 connectivity for private subnet resources.

---

# 13. Production-Based Scenario Questions

## Scenario 1: Website Is Not Opening

**Question:** Users report that the application website is unavailable. How do you troubleshoot?

**Answer:**

Step 1: Check DNS.

```bash
dig example.com
```

Step 2: Check connectivity.

```bash
ping example.com
```

Step 3: Check HTTPS.

```bash
curl -Iv https://example.com
```

Step 4: Check port.

```bash
nc -zv example.com 443
```

Step 5: Check load balancer health and security rules.

Step 6: Check backend application logs.

```bash
journalctl -u application -n 100
```

Identify the failing layer and restore service.

## Scenario 2: DNS Resolves to the Wrong IP

**Possible causes:**
- Incorrect DNS record.
- Stale DNS cache.
- Wrong nameserver delegation.
- DNS propagation still in progress.
- Incorrect local hosts file entry.

**Commands:**

```bash
dig example.com
dig @8.8.8.8 example.com
cat /etc/hosts
```

Compare authoritative and recursive DNS answers before changing records.

## Scenario 3: Application Is Running but Port Is Not Accessible

Check:

```bash
sudo ss -lntp
```

Possible root causes:
- Application listening on localhost only.
- Incorrect port.
- Firewall blocking traffic.
- Wrong security group.
- Incorrect route.

Example:

An application listens on:

`127.0.0.1:8080`

It cannot be accessed directly through the server's external interface.

If intended, configure it to listen on the correct interface, with appropriate security controls.

## Scenario 4: Connection Timeout

Investigate:

1. Is the destination reachable?
2. Is the route correct?
3. Are firewall rules allowing traffic?
4. Are AWS Security Groups and NACLs correct?
5. Is the destination listening?
6. Is there packet loss?

Commands:

```bash
ip route
nc -zv SERVER_IP 443
traceroute SERVER_IP
```

## Scenario 5: Connection Refused

Check:

```bash
sudo ss -lntp
sudo systemctl status nginx
```

Possible causes:
- Service stopped.
- Port incorrect.
- Service bound to localhost.
- Firewall rejection.

## Scenario 6: Website Works Internally but Not Externally

Check:
- Public IP or DNS record.
- Internet Gateway route.
- Security Group inbound rules.
- NACL inbound and outbound rules.
- OS firewall.
- Load balancer listeners.
- Application bind address.

Do not immediately open all ports. Identify the exact missing network path.

## Scenario 7: HTTPS Certificate Expired

Check:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Inspect:

```bash
openssl x509 -in certificate.crt -noout -dates
```

Resolution:

1. Obtain or renew the certificate.
2. Install the correct certificate and chain.
3. Update the relevant load balancer or web server.
4. Reload/redeploy safely.
5. Verify hostname, certificate chain and expiry.

## Scenario 8: HTTP 502 Error

Investigate:
- Reverse proxy health.
- Backend process status.
- Upstream IP and port.
- Backend response.
- Proxy and application logs.

```bash
curl -v http://127.0.0.1:8080
journalctl -u nginx -n 100
```

## Scenario 9: HTTP 504 Error

Investigate:
- Slow API.
- Database latency.
- Backend connection delays.
- Network congestion.
- Proxy/load balancer timeout settings.

Do not simply increase timeouts without finding the underlying delay.

## Scenario 10: Packet Loss

Check:

```bash
ping -c 100 SERVER_IP
mtr SERVER_IP
```

Investigate:
- Network congestion.
- Interface errors.
- Routing.
- Firewall.
- Provider network issues.

Intermediate routers may rate-limit ICMP, so correlate packet loss with end-to-end application behavior.

## Scenario 11: Server Cannot Reach an External API

Check:

```bash
dig api.example.com
ip route
nc -zv api.example.com 443
curl -Iv https://api.example.com
```

Investigate:
- DNS.
- Default route.
- NAT Gateway.
- Firewall egress.
- Proxy configuration.
- API allowlisting.
- TLS certificate trust.

## Scenario 12: AWS EC2 Private Instance Cannot Access Internet

Check:

1. Private subnet route table.
2. NAT Gateway availability.
3. NAT Gateway public subnet route to Internet Gateway.
4. NAT Gateway Elastic IP.
5. Security Group outbound rules.
6. NACL outbound and ephemeral return traffic.
7. DNS resolution.
8. Network connectivity.

Typical routing:

Private subnet:

`0.0.0.0/0 → NAT Gateway`

Public subnet:

`0.0.0.0/0 → Internet Gateway`

## Scenario 13: ALB Shows Unhealthy Targets

Check:
- Target group port.
- Health check path.
- Health check protocol.
- Application status.
- Security Group between ALB and EC2.
- NACL.
- Application response code.

Example:

```bash
curl -I http://localhost:8080/health
```

The health check must match the configured path, protocol and expected success codes.

## Scenario 14: Intermittent API Failures

Possible causes:
- Network packet loss.
- Backend overload.
- Connection pool exhaustion.
- DNS changes.
- Load balancer health changes.
- Unstable database connections.

Check application metrics, network metrics, logs and traces. Correlate timestamps to identify the source.

## Scenario 15: WebSocket Connection Fails

Investigate:
- HTTP Upgrade headers.
- Reverse proxy WebSocket configuration.
- Load balancer idle timeout.
- TLS.
- Backend availability.
- Authentication and authorization.

---

# 14. AWS Networking Interview Questions

## Q1. What is a VPC?

A Virtual Private Cloud is an isolated virtual network in AWS where cloud resources are deployed.

## Q2. What is a subnet?

A subnet is a range of IP addresses inside a VPC, associated with one Availability Zone.

## Q3. What is a public subnet?

A subnet with a route to an Internet Gateway. Resources also need appropriate addressing and security configuration to communicate directly with the internet.

## Q4. What is a private subnet?

A subnet that does not have a direct route to an Internet Gateway for internet access.

It may use NAT Gateway for outbound internet connectivity.

## Q5. What is a route table?

A route table contains rules determining where network traffic is directed.

## Q6. What is VPC Peering?

VPC Peering connects two VPCs through private IP routing.

Peering is not transitive.

## Q7. What is Transit Gateway?

AWS Transit Gateway is a network hub that connects multiple VPCs and on-premises networks.

## Q8. What is VPC Endpoint?

VPC Endpoints provide private connectivity to supported AWS services without requiring an internet gateway or NAT for that service path.

Types:
- Gateway Endpoint.
- Interface Endpoint.

## Q9. What is Elastic IP?

An Elastic IP is a static public IPv4 address that can be associated with supported AWS resources.

## Q10. What happens if a Security Group allows traffic but NACL blocks it?

Traffic is blocked because both controls must permit the relevant communication.

## Q11. How do you troubleshoot EC2 SSH connectivity?

Check:
- Instance state.
- Public IP or reachable private network.
- Route table.
- Internet Gateway or VPN/bastion path.
- Security Group TCP 22.
- NACL.
- OS firewall.
- SSH service.
- Key and username.

## Q12. How do two EC2 instances in private subnets communicate?

They can communicate using private IP addresses when their routes and security policies permit the traffic.

## Q13. What is VPC Flow Logs?

VPC Flow Logs capture information about IP traffic going to and from network interfaces, subnets or VPCs.

Useful for investigating accepted and rejected traffic.

## Q14. What is AWS Route 53?

Route 53 is an AWS DNS and domain registration service. It supports DNS routing policies and health checks.

## Q15. What is the difference between ALB and NLB?

ALB operates at Layer 7 and supports HTTP-aware routing. NLB operates at Layer 4 and handles TCP/UDP/TLS traffic.

---

# 15. Hands-on Networking Exercises

Complete these exercises on a Linux VM, local machine or authorized lab environment.

Do not perform packet capture or port scanning against systems without permission.

## Exercise 1: Understand Your Network

Execute:

```bash
hostname -I
ip addr
ip route
ip link
```

Tasks:
- Identify your IP.
- Identify your network interface.
- Identify your default gateway.
- Identify your subnet.

## Exercise 2: Understand DNS

```bash
dig google.com
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
```

Tasks:
- Identify DNS server.
- Identify resolved IP.
- Understand TTL.
- Compare IPv4 and IPv6 results.

## Exercise 3: Test Network Connectivity

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
traceroute google.com
```

Tasks:
- Compare IP and domain connectivity.
- Understand latency.
- Identify the route.

## Exercise 4: Understand Listening Ports

```bash
sudo ss -tulnp
```

Tasks:
- Identify SSH port.
- Identify web server port.
- Identify application ports.
- Identify processes listening on each port.

## Exercise 5: Create a Local HTTP Server

Start:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

In another terminal:

```bash
curl http://127.0.0.1:8000
```

Check:

```bash
ss -lntp | grep 8000
```

Observe the difference between binding to localhost and binding to an accessible network interface.

Stop the server using Ctrl+C.

## Exercise 6: Test Port Connectivity

Start a local listener:

```bash
nc -l 9000
```

From another terminal:

```bash
nc -zv 127.0.0.1 9000
```

Tasks:
- Understand listening ports.
- Test successful connections.
- Stop the listener and observe connection failure.

## Exercise 7: Understand HTTP Responses

```bash
curl -I https://example.com
curl -v https://example.com
curl -L https://example.com
```

Tasks:
- Identify status codes.
- Inspect response headers.
- Understand redirects.
- Observe TLS negotiation.

## Exercise 8: TLS Certificate Inspection

```bash
openssl s_client -connect google.com:443 -servername google.com
```

Tasks:
- Identify certificate issuer.
- Identify validity dates.
- Understand certificate chain.
- Identify TLS version.

## Exercise 9: Packet Capture

```bash
sudo tcpdump -i any port 53
```

In another terminal:

```bash
dig example.com
```

Observe DNS traffic.

Stop capture using Ctrl+C.

## Exercise 10: Simulate a Port Failure

1. Start a local HTTP server on port 8000.
2. Verify it using curl.
3. Stop the server.
4. Test the same port again.

```bash
curl http://127.0.0.1:8000
nc -zv 127.0.0.1 8000
```

Explain why the result changed.

## Exercise 11: Subnetting Practice

Calculate:

1. 192.168.1.0/24
2. 10.0.0.0/16
3. 172.16.1.0/25
4. 192.168.10.0/26
5. 10.10.10.0/28

For each identify:
- Network address.
- Subnet mask.
- Total IP addresses.
- Traditional usable host count.
- Broadcast address.

## Exercise 12: AWS Networking Lab

Build a basic AWS network:

```text
                    Internet
                       |
                 Internet Gateway
                       |
                 Public Subnet
                       |
                   NAT Gateway
                       |
                 Private Subnet
                       |
                   EC2 Instance
```

Tasks:
1. Create a VPC.
2. Create public and private subnets in one Availability Zone.
3. Attach Internet Gateway.
4. Configure public subnet route table.
5. Create NAT Gateway with Elastic IP.
6. Configure private subnet route table.
7. Launch a private EC2 instance.
8. Verify outbound internet access.
9. Verify that the private instance has no direct public inbound access.
10. Delete resources after practice to avoid ongoing costs.

**Cost warning:** NAT Gateway, public IPv4 addresses and EC2 instances can incur charges. Create this lab only when needed and delete resources immediately afterward.

---

# 16. Interview Preparation – Self Assessment

Before moving to the next topic, verify that you can complete the following independently.

## Theory

- [ ] Explain public and private IP addresses.
- [ ] Explain subnetting and CIDR.
- [ ] Explain OSI and TCP/IP models.
- [ ] Explain TCP three-way handshake.
- [ ] Explain TCP vs UDP.
- [ ] Explain DNS resolution.
- [ ] Explain HTTP vs HTTPS.
- [ ] Explain TLS handshake.
- [ ] Explain routing and switching.
- [ ] Explain NAT and PAT.
- [ ] Explain reverse proxy and load balancer.
- [ ] Explain Security Groups and NACLs.

## Practical commands

- [ ] Use `ip addr` and `ip route`.
- [ ] Use `ping` and `traceroute`.
- [ ] Use `dig` and `nslookup`.
- [ ] Use `ss` and `lsof`.
- [ ] Use `curl`.
- [ ] Use `nc`.
- [ ] Use `openssl s_client`.
- [ ] Use `tcpdump`.
- [ ] Interpret common HTTP status codes.

## Troubleshooting

- [ ] Diagnose DNS failure.
- [ ] Diagnose connection timeout.
- [ ] Diagnose connection refused.
- [ ] Diagnose port connectivity issues.
- [ ] Diagnose TLS certificate problems.
- [ ] Diagnose HTTP 502, 503 and 504.
- [ ] Diagnose private EC2 internet connectivity.
- [ ] Diagnose ALB unhealthy targets.

---

# 17. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| IP | Logical network address |
| MAC | Link-layer address |
| DNS | Domain to IP resolution |
| DHCP | Automatic IP assignment |
| NAT | IP translation |
| TCP | Reliable, ordered transport |
| UDP | Connectionless transport |
| ARP | IPv4 to MAC resolution |
| ICMP | Network diagnostics |
| HTTP | Web communication |
| HTTPS | HTTP over TLS |
| SSH | Secure remote access |
| TLS | Secure communication |
| Router | Forwards packets between networks |
| Switch | Connects devices in a LAN |
| Firewall | Filters network traffic |
| VPN | Protected network tunnel |
| CDN | Distributed content delivery |
| Proxy | Intermediary for requests |
| Load Balancer | Distributes traffic |
| MTU | Maximum transmission unit |
| Latency | Communication delay |
| Bandwidth | Network capacity |
| Throughput | Actual data transfer rate |
| Packet Loss | Packets not reaching destination |

## Important Ports

```text
21    FTP
22    SSH
25    SMTP
53    DNS
67/68 DHCP
80    HTTP
123   NTP
443   HTTPS
3306  MySQL
5432  PostgreSQL
6379  Redis
6443  Kubernetes API
8080  Alternate HTTP
9090  Prometheus (common default)
3000  Grafana (common default)
```

---

# 18. How to Answer Networking Questions in Interviews

Use this structure:

1. Define the concept.
2. Explain how it works.
3. Give a practical example.
4. Explain where you used it in cloud or DevOps.
5. Mention troubleshooting commands where applicable.

Example:

**Question: How would you troubleshoot an application that is not accessible?**

"I would start by checking DNS resolution using dig. Then I would verify routing and connectivity using ip route, ping and traceroute. Next, I would verify whether the application port is reachable using nc and check listening ports using ss. I would inspect security groups, NACLs, firewalls and load balancer health. Finally, I would check TLS using openssl and application logs to identify the root cause."

This approach demonstrates practical troubleshooting knowledge rather than memorized definitions.

---

**Completion Goal:** Be able to explain the networking fundamentals, execute the commands independently, understand packet flow and troubleshoot common production connectivity problems without depending on a GUI.

**Next Topic:** AWS Cloud Fundamentals and AWS Networking – VPC, Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups, NACLs, VPC Peering, Transit Gateway and VPC Endpoints.