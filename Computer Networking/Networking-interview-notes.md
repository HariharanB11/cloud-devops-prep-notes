# COMPUTER NETWORKING – INTERVIEW NOTES

**Target Roles:** DevOps Engineer | Cloud Engineer | SRE | Platform Engineer  
**Experience Level:** 1–3 Years

---

# 1. NETWORKING FUNDAMENTALS

## What is Computer Networking?

Computer networking is the process of connecting multiple devices so they can communicate and exchange data using protocols.

**Common networking components:**
- Client – Requests services.
- Server – Provides services.
- Router – Forwards traffic between networks.
- Switch – Connects devices within a LAN.
- Firewall – Controls incoming and outgoing traffic.
- Load Balancer – Distributes traffic across multiple servers.
- DNS Server – Resolves domain names into IP addresses.

## Types of Networks

| Network | Description |
|---|---|
| LAN | Local Area Network |
| WAN | Wide Area Network |
| MAN | Metropolitan Area Network |
| WLAN | Wireless LAN |
| VPN | Encrypted connection over another network |

## Public IP vs Private IP

**Public IP:** Globally routable IP address used to communicate over the internet.

**Private IP:** Used inside private networks and not directly routable over the public internet.

Private IPv4 ranges:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

**Important:** Private IP addresses usually require NAT or another gateway mechanism to access the public internet.

## IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Example: 192.168.1.10 | Example: 2001:db8::1 |
| Limited address space | Very large address space |
| Supports broadcast | No broadcast; uses multicast |
| NAT commonly used | Designed to reduce the need for NAT |

## MAC Address vs IP Address

| MAC Address | IP Address |
|---|---|
| Layer 2 address | Layer 3 address |
| Identifies a network interface on a local network | Identifies a network interface's logical network location |
| Usually assigned by manufacturer/software | Assigned manually or dynamically |
| Used by switches | Used by routers |

---

# 2. OSI MODEL

The OSI model explains network communication using seven layers.

| Layer | Name | Function | Examples |
|---|---|---|---|
| 7 | Application | Network services for applications | HTTP, DNS, FTP |
| 6 | Presentation | Data format, encryption, compression | TLS, encoding |
| 5 | Session | Manages communication sessions | Session management |
| 4 | Transport | End-to-end communication | TCP, UDP |
| 3 | Network | IP addressing and routing | IP, ICMP |
| 2 | Data Link | Frames and MAC addressing | Ethernet, ARP |
| 1 | Physical | Transmits raw bits | Cables, signals |

**Easy way to remember:** Please Do Not Throw Sausage Pizza Away.

## Interview Question: What happens when you enter a URL in a browser?

### Interviewer:

> Explain what happens when you enter https://example.com in a browser.

### ✅ Answer

> First, the browser checks its cache and resolves the domain name through DNS to obtain the server's IP address.
>
> Then, the client establishes a TCP connection with the server using the three-way handshake.
>
> For HTTPS, a TLS handshake establishes an encrypted connection and validates the server certificate.
>
> The browser sends an HTTP request to the server. The server processes it and returns an HTTP response.
>
> Finally, the browser renders the response and loads additional resources if required.

---

# 3. TCP AND UDP

## TCP (Transmission Control Protocol)

TCP is a connection-oriented protocol that provides reliable data delivery.

**Features:**
- Connection-oriented.
- Reliable data transmission.
- Error detection and retransmission.
- Maintains packet order.
- Flow and congestion control.

**Used in:** HTTP/HTTPS, SSH, FTP, SMTP.

## UDP (User Datagram Protocol)

UDP is a connectionless protocol that sends data without establishing a connection.

**Features:**
- Faster and lightweight.
- No delivery guarantee.
- No retransmission by default.
- No guaranteed packet ordering.

**Used in:** DNS queries commonly, VoIP, video streaming, online gaming.

## TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Maintains packet order | No ordering guarantee |
| More protocol overhead | Lower protocol overhead |
| HTTP/HTTPS, SSH | DNS, VoIP, streaming |

## TCP Three-Way Handshake

TCP establishes a connection using three steps:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client acknowledges the server.

<pre>
Client                  Server
  |                        |
  |------ SYN ------------>|
  |                        |
  |<----- SYN-ACK ---------|
  |                        |
  |------ ACK ------------>|
  |                        |
  |   Connection Ready     |
</pre>

## TCP Connection Termination

TCP commonly uses a four-step FIN/ACK exchange:

1. Client sends FIN.
2. Server sends ACK.
3. Server sends FIN when ready.
4. Client sends ACK.

## TCP vs UDP Interview Question

### Interviewer:

> Why would you use TCP instead of UDP?

### ✅ Answer

> I use TCP when reliable delivery, packet ordering and retransmission are important, such as SSH, HTTPS and database connections.
>
> UDP is suitable when low latency is more important and the application can tolerate packet loss or handle reliability itself, such as real-time voice and video.

---

# 4. IMPORTANT NETWORK PROTOCOLS AND PORTS

| Protocol | Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web communication |
| HTTPS | 443 | Secure web communication |
| SSH | 22 | Secure remote access |
| FTP | 20, 21 | File transfer |
| SFTP | 22 | Secure file transfer over SSH |
| DNS | 53 | Domain name resolution |
| DHCP | 67, 68 | Dynamic IP assignment |
| SMTP | 25, 587, 465 | Sending email |
| POP3 | 110, 995 | Receiving email |
| IMAP | 143, 993 | Email access |
| MySQL | 3306 | MySQL database |
| PostgreSQL | 5432 | PostgreSQL database |
| MongoDB | 27017 | MongoDB database |
| Redis | 6379 | Redis |
| RDP | 3389 | Remote Desktop |
| NTP | 123 | Time synchronization |
| Kubernetes API | 6443 | Kubernetes API server |
| Kubernetes etcd | 2379, 2380 | etcd client/peer communication |
| Jenkins | 8080 | Default Jenkins web UI |
| Prometheus | 9090 | Prometheus web UI |
| Grafana | 3000 | Grafana web UI |

**Important:** Ports can be changed through configuration. These are common defaults, not mandatory values.

---

# 5. DNS (DOMAIN NAME SYSTEM)

## What is DNS?

DNS translates human-readable domain names into IP addresses.

Example:

`google.com → 142.250.x.x`

## How DNS Resolution Works

1. User enters a domain name.
2. Browser and OS check their DNS caches.
3. The configured DNS resolver is queried.
4. If the answer is not cached, the resolver may query root, TLD and authoritative DNS servers.
5. The authoritative server provides the DNS record.
6. The resolver returns the answer to the client and caches it according to TTL.

## DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 |
| AAAA | Maps hostname to IPv6 |
| CNAME | Alias pointing to another hostname |
| MX | Mail server record |
| TXT | Text information, SPF/DKIM/verification |
| NS | Authoritative name servers |
| PTR | Reverse DNS lookup |
| SOA | Zone authority information |
| SRV | Service location information |

## DNS TTL

TTL (Time To Live) determines how long a DNS response can be cached.

Example: If TTL is 300 seconds, a resolver may cache the answer for 5 minutes.

## DNS Troubleshooting Commands

```bash
# Resolve domain
nslookup google.com

# Detailed DNS query
dig google.com

# Query a specific record
dig google.com A
dig google.com MX
dig google.com TXT

# Query using a specific DNS server
dig @8.8.8.8 google.com

# Trace DNS resolution
dig +trace google.com

# Reverse DNS lookup
dig -x 8.8.8.8

# Check local DNS resolver configuration
cat /etc/resolv.conf
```

## Interview Question: What happens when DNS is not working?

### Interviewer:

> The application is unable to access a domain name. How will you troubleshoot DNS?

### ✅ Answer

> First, I check whether the issue is specific to one domain or affects all domains.
>
> I use `nslookup` or `dig` to verify DNS resolution.
>
> I check the configured DNS resolver, DNS server reachability, DNS records and TTL.
>
> I also test connectivity using the resolved IP address.
>
> If IP connectivity works but domain resolution fails, I focus on DNS configuration or the DNS service.

```bash
nslookup example.com
dig example.com
cat /etc/resolv.conf
ping -c 4 8.8.8.8
```

---

# 6. DHCP (DYNAMIC HOST CONFIGURATION PROTOCOL)

## What is DHCP?

DHCP automatically assigns network configuration to devices.

It can provide:
- IP address.
- Subnet mask.
- Default gateway.
- DNS server.
- Lease duration.

## DHCP DORA Process

1. Discover – Client searches for a DHCP server.
2. Offer – Server offers an IP address.
3. Request – Client requests the offered address.
4. Acknowledge – Server confirms the assignment.

## DHCP Ports

- Server: UDP 67.
- Client: UDP 68.

---

# 7. SUBNETTING AND CIDR

## What is a Subnet?

A subnet is a logical division of an IP network into smaller networks.

Subnetting improves:
- IP address management.
- Network isolation.
- Security.
- Routing efficiency.

## What is CIDR?

CIDR (Classless Inter-Domain Routing) represents an IP network using a prefix length.

Example:

`192.168.1.0/24`

Here:
- Network: 192.168.1.0
- Prefix: /24
- Subnet mask: 255.255.255.0
- Total IPv4 addresses: 256
- Traditionally usable host addresses: 254

## Common CIDR Ranges

| CIDR | Subnet Mask | Total IPv4 Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /30 | 255.255.255.252 | 4 |

For a typical IPv4 subnet, usable hosts are total addresses minus network and broadcast addresses. Special-purpose and cloud networking rules can differ.

## Example: Divide a /24 Network into /26 Subnets

Network: `192.168.1.0/24`

Dividing into /26 produces four subnets:

| Subnet | Address Range | Usable Hosts |
|---|---|---|
| 192.168.1.0/26 | .0 – .63 | .1 – .62 |
| 192.168.1.64/26 | .64 – .127 | .65 – .126 |
| 192.168.1.128/26 | .128 – .191 | .129 – .190 |
| 192.168.1.192/26 | .192 – .255 | .193 – .254 |

## Interview Question: What is the difference between /24 and /16?

### Interviewer:

> What is the difference between 192.168.1.0/24 and 192.168.0.0/16?

### ✅ Answer

> A /24 network has 256 total IPv4 addresses and a subnet mask of 255.255.255.0.
>
> A /16 network has 65,536 total IPv4 addresses and a subnet mask of 255.255.0.0.
>
> A /16 network provides a much larger address range than a /24 network.

---

# 8. ROUTING AND GATEWAY

## What is Routing?

Routing is the process of forwarding packets between different IP networks using routing tables.

## What is a Router?

A router connects different networks and forwards packets based on destination IP addresses.

## What is a Default Gateway?

A default gateway is the router or next-hop device used when the destination is outside the local network.

Example:

A server with IP `192.168.1.10/24` wants to communicate with `8.8.8.8`.

It sends the traffic to its configured default gateway, such as `192.168.1.1`.

## Static vs Dynamic Routing

| Static Routing | Dynamic Routing |
|---|---|
| Manually configured | Routes learned using routing protocols |
| Simple networks | Larger networks |
| No automatic route discovery | Can adapt to topology changes |
| Example: manual route | Examples: OSPF, BGP |

## Routing Commands

```bash
# Display routing table
ip route

# Display IP addresses
ip addr

# Display network interfaces
ip link

# Check route to a destination
ip route get 8.8.8.8

# Add a temporary route
sudo ip route add 10.10.0.0/16 via 192.168.1.1

# Delete a route
sudo ip route del 10.10.0.0/16
```

---

# 9. ARP AND ICMP

## What is ARP?

ARP (Address Resolution Protocol) resolves an IPv4 address into a MAC address within a local network.

Example:

A server wants to send traffic to `192.168.1.20`. It uses ARP to discover the destination MAC address if it is on the same local network.

```bash
# Display ARP/neighbour table
ip neigh

# Display neighbour information
arp -n
```

## What is ICMP?

ICMP (Internet Control Message Protocol) is used for network diagnostics and error reporting.

Examples:
- Ping.
- Destination unreachable.
- Time exceeded.

```bash
# Test connectivity
ping -c 4 google.com

# Trace network path
traceroute google.com

# Alternative on Linux
tracepath google.com
```

**Important:** Ping failure does not always mean a server is down. ICMP may be blocked by a firewall.

---

# 10. FIREWALL AND NETWORK SECURITY

## What is a Firewall?

A firewall monitors and controls incoming and outgoing network traffic based on security rules.

Types:
- Network firewall.
- Host-based firewall.
- Stateful firewall.
- Stateless firewall.
- Web Application Firewall (WAF).

## Stateful vs Stateless Firewall

| Stateful | Stateless |
|---|---|
| Tracks connection state | Evaluates individual packets |
| Understands established connections | Does not maintain connection state |
| Can allow return traffic automatically based on state | Rules generally need explicit direction handling |

## Linux Firewall Commands

### UFW

```bash
# Check status
sudo ufw status

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP and HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow application port
sudo ufw allow 8080/tcp

# Deny a port
sudo ufw deny 3306/tcp

# Enable firewall
sudo ufw enable
```

### firewalld

```bash
# Check status
sudo systemctl status firewalld

# List rules
sudo firewall-cmd --list-all

# Allow port
sudo firewall-cmd --permanent --add-port=8080/tcp

# Reload configuration
sudo firewall-cmd --reload
```

### iptables

```bash
# List firewall rules
sudo iptables -L -n -v

# List NAT rules
sudo iptables -t nat -L -n -v
```

**Production caution:** Before changing firewall rules on a remote server, confirm that SSH access will remain allowed and keep a recovery path.

---

# 11. NAT (NETWORK ADDRESS TRANSLATION)

## What is NAT?

NAT translates IP addresses between networks, commonly allowing private IP addresses to communicate with public networks.

Types:

1. Static NAT – One private IP maps to one public IP.
2. Dynamic NAT – Private IP maps to an available public IP from a pool.
3. PAT – Multiple private devices share a public IP using different port mappings.

## SNAT vs DNAT

| SNAT | DNAT |
|---|---|
| Changes source IP address | Changes destination IP address |
| Commonly used for outbound traffic | Commonly used for inbound traffic forwarding |
| Example: private server accessing internet | Example: public traffic forwarded to an internal server |

## Example

Private server:

`10.0.1.10 → NAT Gateway → Internet`

The NAT gateway translates the private source address to a public address for outbound connectivity.

---

# 12. HTTP AND HTTPS

## What is HTTP?

HTTP is an application-layer protocol used for communication between clients and web servers.

## What is HTTPS?

HTTPS is HTTP secured using TLS encryption.

It provides:
- Encryption.
- Server authentication.
- Data integrity.

## Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve headers only |

## Common HTTP Status Codes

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

## HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Unencrypted by default | Encrypted using TLS |
| Port 80 by default | Port 443 by default |
| No TLS certificate validation | Uses certificate validation |
| Less secure | Protects data in transit |

---

# 13. TLS / SSL HANDSHAKE

## What is SSL/TLS?

TLS (Transport Layer Security) protects communication between clients and servers through encryption and authentication.

SSL is an older, deprecated protocol. Modern HTTPS uses TLS.

## Simplified TLS Handshake

1. Client sends ClientHello with supported TLS versions and cipher suites.
2. Server responds with ServerHello and its certificate.
3. Client validates the certificate and hostname.
4. Client and server establish shared session keys.
5. Encrypted communication begins.

Modern TLS 1.3 uses a streamlined handshake compared with older TLS versions.

## Interview Question: What happens when an SSL certificate expires?

### Interviewer:

> A website is showing a certificate expired error. How will you troubleshoot it?

### ✅ Answer

> First, I check the certificate validity period and identify which certificate is expired.
>
> I inspect the certificate using OpenSSL and verify the hostname, certificate chain and server configuration.
>
> I renew or replace the certificate, install the complete certificate chain and reload the relevant service.
>
> Finally, I verify HTTPS connectivity and monitor certificate expiry.

```bash
# Check certificate details
openssl s_client -connect example.com:443 -servername example.com

# Display certificate validity dates
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates

# Check certificate subject and issuer
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer
```

---

# 14. LOAD BALANCER

## What is a Load Balancer?

A load balancer distributes incoming requests across multiple backend servers to improve availability, scalability and performance.

## Types

**Layer 4 Load Balancer:**
- Operates at the transport layer.
- Routes traffic using IP addresses and TCP/UDP ports.

**Layer 7 Load Balancer:**
- Operates at the application layer.
- Can route based on HTTP hostnames, paths and headers.

## Common Load Balancing Algorithms

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially |
| Weighted Round Robin | Distributes based on assigned weights |
| Least Connections | Selects server with fewer active connections |
| IP Hash | Uses client IP to select backend |

## Health Checks

A load balancer periodically checks backend health.

If a backend fails health checks, it can stop sending traffic to that backend.

## Interview Question: One backend is unhealthy. What happens?

### Interviewer:

> One application server behind the load balancer is unhealthy. What will happen?

### ✅ Answer

> The load balancer detects the unhealthy backend through health checks and stops routing new requests to it.
>
> Traffic is distributed to healthy backend instances.
>
> I would investigate the unhealthy server, check the application service, logs, network connectivity and health-check path.
>
> After resolving the issue, I verify that the backend becomes healthy and receives traffic again.

---

# 15. VPN AND PROXY

## What is VPN?

A VPN creates an encrypted connection over an untrusted network, allowing secure communication between devices or networks.

Common types:
- Site-to-Site VPN.
- Remote Access VPN.

## What is a Proxy?

A proxy acts as an intermediary between a client and a destination server.

Types:
- Forward Proxy – Acts on behalf of clients.
- Reverse Proxy – Acts on behalf of backend servers.

## Reverse Proxy vs Load Balancer

| Reverse Proxy | Load Balancer |
|---|---|
| Receives requests on behalf of backend servers | Distributes traffic across backends |
| Can handle SSL termination and routing | Focuses on traffic distribution and availability |
| May route to one or multiple backends | Commonly routes to multiple backends |
| Nginx, Apache | AWS ALB, NLB |

A reverse proxy can also perform load balancing.

---

# 16. IMPORTANT LINUX NETWORKING COMMANDS

## IP and Interface Commands

```bash
# Display IP addresses
ip addr

# Display interfaces
ip link

# Display routing table
ip route

# Display network neighbours
ip neigh

# Display hostname
hostname

# Display hostname and IP information
hostname -I
```

## Connectivity Commands

```bash
# Test connectivity
ping -c 4 8.8.8.8

# Test DNS resolution
nslookup google.com

# Detailed DNS query
dig google.com

# Trace network route
traceroute google.com

# Alternative
tracepath google.com
```

## Port and Connection Commands

```bash
# Show listening TCP and UDP ports
sudo ss -tulnp

# Show listening TCP ports
sudo ss -tlnp

# Check a specific port
sudo ss -tulnp | grep 8080

# Check whether a port is reachable
nc -zv 192.168.1.10 8080

# Check HTTP response
curl -I https://example.com

# Detailed HTTP troubleshooting
curl -v https://example.com

# Check which process uses a port
sudo lsof -i :8080
```

## Packet Capture

```bash
# Capture packets on an interface
sudo tcpdump -i eth0

# Capture traffic for a specific port
sudo tcpdump -i eth0 port 80

# Capture DNS traffic
sudo tcpdump -i eth0 port 53

# Capture traffic to/from an IP
sudo tcpdump -i eth0 host 192.168.1.10

# Capture and save packets
sudo tcpdump -i eth0 -w capture.pcap
```

## Network Configuration

```bash
# Display DNS configuration
cat /etc/resolv.conf

# Display hosts file
cat /etc/hosts

# Display listening sockets
sudo ss -tulnp

# Display network statistics
ss -s

# Check MTU
ip link show
```

**Note:** Interface names such as `eth0` may differ. Use `ip link` to identify the correct interface.

---

# 17. NETWORK TROUBLESHOOTING APPROACH

Use this sequence when an application or server cannot communicate:

1. Check whether the application is running.
2. Check whether the expected port is listening.
3. Check local connectivity.
4. Check IP address and subnet.
5. Check routing and default gateway.
6. Check DNS resolution.
7. Check firewall and security rules.
8. Check remote port connectivity.
9. Inspect packet flow if required.
10. Review application and system logs.

**Useful commands:**

```bash
ip addr
ip route
ip neigh
ss -tulnp
ping -c 4 <destination-ip>
dig <domain>
nc -zv <destination-ip> <port>
curl -v http://<domain>
traceroute <destination-ip>
sudo tcpdump -i any host <destination-ip>
```

---

# 18. COMMON NETWORKING INTERVIEW QUESTIONS

### Q1. What is the difference between a switch and a router?

**Answer:**

A switch connects devices within a local network and forwards Ethernet frames using MAC addresses. A router connects different IP networks and forwards packets using IP addresses.

### Q2. What is the difference between bandwidth and latency?

**Answer:**

Bandwidth is the maximum data transfer capacity of a connection. Latency is the time taken for data to travel from source to destination.

### Q3. What is packet loss?

**Answer:**

Packet loss occurs when packets fail to reach their destination. It can be caused by network congestion, faulty hardware, wireless interference or configuration issues.

### Q4. What is MTU?

**Answer:**

MTU (Maximum Transmission Unit) is the maximum packet size that can be transmitted over a network link without fragmentation at that layer.

### Q5. What is a subnet mask?

**Answer:**

A subnet mask identifies the network and host portions of an IPv4 address.

### Q6. What is a default route?

**Answer:**

A default route is used when no more specific route matches the destination. It is commonly represented as `0.0.0.0/0` in IPv4.

### Q7. What is a loopback address?

**Answer:**

A loopback address refers to the local machine. The common IPv4 loopback address is `127.0.0.1`.

### Q8. What is localhost?

**Answer:**

Localhost is the hostname used to refer to the local machine. It commonly resolves to `127.0.0.1` for IPv4 and `::1` for IPv6.

### Q9. What is the difference between 127.0.0.1 and 0.0.0.0?

**Answer:**

`127.0.0.1` refers to the local loopback interface. `0.0.0.0` can represent all local IPv4 interfaces when a server binds to it, or the default route in routing tables, depending on context.

### Q10. What is a socket?

**Answer:**

A socket is a communication endpoint identified by an IP address, transport protocol and port. It enables applications to communicate over a network.

### Q11. What is port forwarding?

**Answer:**

Port forwarding maps traffic arriving at a particular IP address and port to another internal IP address and port.

### Q12. What is the difference between a public subnet and private subnet?

**Answer:**

A public subnet has a route to an internet gateway in a cloud VPC. A private subnet does not have a direct route to an internet gateway for direct public internet access. Private resources may use a NAT gateway for outbound internet access.

### Q13. What is a 502 Bad Gateway?

**Answer:**

A 502 error occurs when a gateway or reverse proxy receives an invalid response from an upstream server. I would check backend health, application status, proxy configuration and connectivity.

### Q14. What is a 504 Gateway Timeout?

**Answer:**

A 504 error occurs when a gateway or proxy does not receive a timely response from an upstream server. I would investigate backend response time, network connectivity and timeout settings.

### Q15. What is the difference between 502 and 504?

**Answer:**

502 indicates an invalid response from the upstream server. 504 indicates the upstream server did not respond within the configured timeout.

### Q16. What is a three-way handshake?

**Answer:**

It is the TCP connection establishment process using SYN, SYN-ACK and ACK packets.

### Q17. What is a DNS propagation delay?

**Answer:**

It refers to the time taken for updated DNS information to become visible through resolvers and caches. TTL and resolver caching influence the process.

### Q18. What is a CDN?

**Answer:**

A Content Delivery Network distributes content through geographically distributed edge locations to reduce latency and improve content delivery.

### Q19. What is a WAF?

**Answer:**

A Web Application Firewall filters HTTP/HTTPS traffic and helps protect web applications from attacks such as SQL injection and cross-site scripting.

### Q20. What is the difference between ingress and egress traffic?

**Answer:**

Ingress is traffic entering a system or network. Egress is traffic leaving a system or network.

---

# 19. PRODUCTION NETWORK TROUBLESHOOTING SCENARIOS

# SCENARIO 1: SERVER IS NOT REACHABLE

### Interviewer:

> A production server is not reachable. How will you troubleshoot it?

### ✅ Answer

> First, I confirm the impact and whether the issue affects one user, one network or everyone.
>
> I verify the server status, IP address, network interface, routing table and firewall rules.
>
> Then I test connectivity using ping, traceroute and port connectivity checks.
>
> I also check cloud security groups, network ACLs and routing configuration if the server is hosted in AWS or Azure.
>
> After identifying the root cause, I restore connectivity and verify application access.

```bash
ip addr
ip route
ping -c 4 <server-ip>
traceroute <server-ip>
nc -zv <server-ip> 22
sudo ss -tulnp
```

# SCENARIO 2: APPLICATION IS NOT ACCESSIBLE ON PORT 8080

### Interviewer:

> The application is running, but users cannot access it on port 8080. What will you check?

### ✅ Answer

> First, I verify that the application process is running and listening on port 8080.
>
> I check whether it is listening on localhost or all required interfaces.
>
> Then I check firewall rules, cloud security groups, network ACLs and load balancer configuration.
>
> I test the application locally and remotely to identify where connectivity is failing.
>
> Finally, I fix the configuration and verify external access.

```bash
sudo ss -tulnp | grep 8080
curl -v http://localhost:8080
nc -zv <server-ip> 8080
sudo ufw status
```

# SCENARIO 3: DNS RESOLUTION IS FAILING

### Interviewer:

> Users cannot access an application using its domain name, but the server IP is reachable. What will you do?

### ✅ Answer

> Since the IP is reachable, I first focus on DNS resolution.
>
> I use `dig` and `nslookup` to inspect the DNS response.
>
> I check A or CNAME records, DNS resolver configuration, authoritative DNS servers and TTL.
>
> I verify that the domain points to the correct IP or load balancer.
>
> After correcting the DNS configuration, I verify resolution through multiple resolvers.

```bash
dig example.com
nslookup example.com
dig @8.8.8.8 example.com
cat /etc/resolv.conf
```

# SCENARIO 4: WEBSITE IS SLOW

### Interviewer:

> A production website is responding very slowly. How will you troubleshoot it?

### ✅ Answer

> First, I identify whether the slowness affects all users or only specific users or regions.
>
> I check application response time, server CPU, memory, network latency and packet loss.
>
> I use curl to inspect response timing and traceroute or mtr to investigate network delays.
>
> I also check load balancer metrics, backend health, database latency and application logs.
>
> After identifying the bottleneck, I apply the fix and compare response times before and after.

```bash
curl -w "DNS: %{time_namelookup}\nConnect: %{time_connect}\nTLS: %{time_appconnect}\nTotal: %{time_total}\n" -o /dev/null -s https://example.com

ping -c 10 <destination-ip>
traceroute <destination-ip>
ss -s
```

# SCENARIO 5: CONNECTION TIMED OUT

### Interviewer:

> Your application is unable to connect to a database server and receives a connection timeout. What will you check?

### ✅ Answer

> First, I verify the database server status and confirm the destination IP address and port.
>
> I check whether the database is listening on the expected interface and port.
>
> Then I test network connectivity using `nc`.
>
> I inspect firewall rules, security groups, network ACLs, routing tables and subnet connectivity.
>
> If the network path is healthy, I investigate database connection limits and application configuration.

```bash
nc -zv <db-ip> 5432
ip route
sudo ss -tulnp | grep 5432
```

# SCENARIO 6: CONNECTION REFUSED

### Interviewer:

> An application receives connection refused when connecting to a server. What does it mean?

### ✅ Answer

> Connection refused generally means the destination was reachable, but the connection was actively rejected.
>
> I check whether the service is running and listening on the expected port.
>
> I also verify the bind address, firewall rules and whether the application is listening on the correct interface.
>
> After correcting the issue, I retry the connection.

```bash
sudo ss -tulnp
sudo systemctl status <service>
nc -zv <server-ip> <port>
```

# SCENARIO 7: HIGH PACKET LOSS

### Interviewer:

> Users report intermittent connectivity and packet loss. How will you troubleshoot it?

### ✅ Answer

> First, I measure packet loss and latency using ping.
>
> I use mtr or traceroute to identify where packet loss or latency begins.
>
> I check interface errors, network utilization, bandwidth, routing changes and network device health.
>
> I also compare results from multiple source locations to identify whether the issue is local or upstream.
>
> Once the faulty link or configuration is identified, I work with the network team or cloud provider to resolve it and verify stability.

```bash
ping -c 20 <destination-ip>
mtr <destination-ip>
ip -s link
ss -s
```

# SCENARIO 8: PORT IS ALREADY IN USE

### Interviewer:

> Your application fails to start because port 8080 is already in use. What will you do?

### ✅ Answer

> First, I identify which process is using port 8080.
>
> I check whether it is an existing application instance or an unrelated service.
>
> If it is an unexpected process, I investigate why it is running before stopping it.
>
> I either stop the conflicting service safely or configure the application to use another port.
>
> Finally, I restart the application and verify the listening port.

```bash
sudo lsof -i :8080
sudo ss -tulnp | grep 8080
ps -fp <PID>
```

# SCENARIO 9: LOAD BALANCER RETURNS 502

### Interviewer:

> Your application is returning 502 Bad Gateway behind a load balancer. How will you investigate?

### ✅ Answer

> First, I check the load balancer target health and backend application status.
>
> I verify that the application is listening on the expected port and that the health-check path returns a successful response.
>
> I inspect security groups, firewall rules, backend connectivity and reverse proxy configuration.
>
> I review application logs to identify crashes or invalid upstream responses.
>
> After fixing the issue, I verify that the backend becomes healthy and the application returns successful responses.

```bash
sudo ss -tulnp
curl -v http://localhost:<port>/<health-path>
sudo systemctl status <service>
sudo journalctl -u <service> -n 100
```

# SCENARIO 10: SSH CONNECTION IS TIMING OUT

### Interviewer:

> You are unable to SSH into an EC2 instance. The connection times out. What will you check?

### ✅ Answer

> First, I verify that the EC2 instance is running and has the expected public or private IP address.
>
> I check the security group to confirm that inbound TCP port 22 is allowed from my source IP.
>
> Then I inspect subnet route tables, internet gateway or VPN connectivity, network ACLs and the instance firewall.
>
> I also verify that the SSH service is running and the instance is reachable through the correct network path.
>
> If required, I use an approved alternate access method such as Systems Manager Session Manager or EC2 serial console, depending on availability.

# SCENARIO 11: HTTPS IS NOT WORKING

### Interviewer:

> The website works over HTTP but fails over HTTPS. How will you troubleshoot it?

### ✅ Answer

> First, I check whether the server is listening on port 443.
>
> I verify the TLS certificate, certificate chain, hostname and expiration date.
>
> I inspect the reverse proxy or load balancer TLS configuration.
>
> I also check inbound firewall rules and security groups for HTTPS traffic.
>
> After fixing the certificate or configuration issue, I validate the HTTPS handshake using OpenSSL and curl.

```bash
sudo ss -tulnp | grep 443
curl -Iv https://example.com
openssl s_client -connect example.com:443 -servername example.com
```

# SCENARIO 12: APPLICATION WORKS LOCALLY BUT NOT FROM ANOTHER SERVER

### Interviewer:

> Your application works using localhost, but another server cannot access it. What could be the reason?

### ✅ Answer

> One possible reason is that the application is bound only to the loopback address.
>
> I check the listening address using `ss`.
>
> If required, I configure the application to listen on the appropriate private interface or `0.0.0.0`, subject to security requirements.
>
> Then I check firewall rules, security groups, routing and network connectivity between the servers.
>
> Finally, I test the connection from the remote server.

```bash
sudo ss -tulnp
curl http://localhost:8080
nc -zv <server-private-ip> 8080
```

# SCENARIO 13: DNS WORKS BUT APPLICATION DOES NOT CONNECT

### Interviewer:

> DNS resolution is successful, but the application cannot connect to the destination. What will you investigate?

### ✅ Answer

> Successful DNS resolution confirms that the hostname resolves to an IP address, but it does not guarantee application connectivity.
>
> I verify the resolved IP and test the destination port using `nc`.
>
> I check routing, firewalls, security groups, network ACLs and whether the destination service is listening.
>
> If TCP connectivity works, I investigate TLS, application protocol, authentication and backend health.

```bash
dig example.com
nc -zv example.com 443
curl -v https://example.com
```

# SCENARIO 14: NETWORK INTERFACE IS DOWN

### Interviewer:

> A Linux server suddenly loses network connectivity. How will you investigate?

### ✅ Answer

> First, I inspect the network interface state and IP configuration.
>
> I check interface errors, carrier status, routing and network service logs.
>
> I investigate whether a recent configuration change, driver issue or infrastructure failure caused the problem.
>
> After correcting the issue, I verify the interface state, gateway reachability and application connectivity.

```bash
ip link
ip addr
ip -s link
ip route
journalctl -u NetworkManager -n 100
```

---

# 20. NETWORKING IN AWS – INTERVIEW ESSENTIALS

## What is Amazon VPC?

Amazon VPC is a logically isolated virtual network in AWS where we launch resources such as EC2 instances, RDS databases and load balancers.

## Important VPC Components

| Component | Purpose |
|---|---|
| VPC | Isolated virtual network |
| Subnet | Divides VPC IP ranges |
| Route Table | Controls routing |
| Internet Gateway | Enables internet routing for public resources |
| NAT Gateway | Enables outbound internet access for private IPv4 resources |
| Security Group | Stateful virtual firewall |
| Network ACL | Stateless subnet-level firewall |
| VPC Peering | Private connectivity between VPCs |
| Transit Gateway | Connects multiple VPCs and networks |
| VPC Endpoint | Private connectivity to supported AWS services |
| VPN Gateway | VPN connectivity to external networks |

## Public vs Private Subnet

**Public Subnet:**
- Has a route to an Internet Gateway.
- Can host internet-facing resources.
- Resources need suitable public addressing and security rules for direct internet access.

**Private Subnet:**
- Does not have a direct route to an Internet Gateway for direct public internet access.
- Can use a NAT Gateway for outbound IPv4 internet access.
- Commonly hosts application and database servers.

## Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Enables internet connectivity for eligible VPC resources | Enables private IPv4 resources to initiate outbound internet connections |
| Attached to VPC | Deployed in a subnet |
| Supports inbound and outbound routing when configured | Does not allow unsolicited inbound internet connections |
| Used by public subnet routes | Used by private subnet routes |

## Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Stateful | Stateless |
| Attached to network interfaces/resources | Associated with subnets |
| Supports allow rules only | Supports allow and deny rules |
| Return traffic is automatically allowed for tracked connections | Return traffic needs appropriate rules |

## Interview Question: How does a private EC2 instance access the internet?

### Interviewer:

> An EC2 instance is deployed in a private subnet. It needs internet access to download packages. How will you configure it?

### ✅ Answer

> I deploy a NAT Gateway in a public subnet and assign it an Elastic IP.
>
> I ensure the public subnet route table has a default route to the Internet Gateway.
>
> Then I configure the private subnet route table with a default route pointing to the NAT Gateway.
>
> I verify the security group, network ACL and DNS settings.
>
> The private instance can then initiate outbound IPv4 internet connections without requiring a public IP address.

## VPC Peering

VPC Peering connects two VPCs privately using AWS networking.

Important points:
- Peering can connect VPCs in different accounts or regions.
- CIDR ranges must not overlap.
- Routes must be configured on both sides.
- Security rules must allow required traffic.
- VPC Peering does not provide transitive routing.

## VPC Endpoint

VPC Endpoints allow private connectivity from a VPC to supported AWS services without requiring an internet gateway or NAT for that service path.

Types:
- Gateway Endpoint – Commonly S3 and DynamoDB.
- Interface Endpoint – Powered by AWS PrivateLink.

## AWS Network Troubleshooting

When an EC2 instance cannot communicate:

1. Verify instance state and IP address.
2. Check subnet and VPC CIDR.
3. Check route tables.
4. Check Internet Gateway or NAT Gateway routes.
5. Check security groups.
6. Check network ACL inbound and outbound rules.
7. Check DNS settings.
8. Verify application listening ports.
9. Test connectivity from source to destination.

---

# 21. HANDS-ON NETWORKING LABS

## LAB 1: Check IP Address and Network Interfaces

```bash
ip addr
ip link
hostname -I
```

**Task:** Identify the server IP, interface name and interface state.

## LAB 2: Check Routing

```bash
ip route
ip route get 8.8.8.8
```

**Task:** Identify the default gateway and route used to reach the internet.

## LAB 3: DNS Troubleshooting

```bash
dig google.com
nslookup google.com
dig @8.8.8.8 google.com
```

**Task:** Compare DNS responses from the configured resolver and a public resolver.

## LAB 4: Check Listening Ports

```bash
sudo ss -tulnp
```

**Task:** Identify which process is listening on ports 22, 80 and 8080, if present.

## LAB 5: Run a Web Server and Test Connectivity

Terminal 1:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Terminal 2:

```bash
curl http://localhost:8080
nc -zv localhost 8080
```

**Task:** Start a basic web server and verify its port.

Stop the server using `Ctrl+C`.

## LAB 6: Simulate a Port Conflict

Start one web server:

```bash
python3 -m http.server 8080
```

Open another terminal:

```bash
python3 -m http.server 8080
```

**Task:** Observe the address already in use error. Identify the process:

```bash
sudo ss -tulnp | grep 8080
sudo lsof -i :8080
```

## LAB 7: HTTP Troubleshooting

```bash
curl -I https://example.com
curl -v https://example.com
```

**Task:** Understand HTTP status codes, response headers and TLS connection details.

## LAB 8: Packet Capture

```bash
sudo tcpdump -i any port 53
```

In another terminal:

```bash
dig google.com
```

**Task:** Observe DNS traffic using tcpdump. Stop capture with `Ctrl+C`.

## LAB 9: Trace Network Path

```bash
traceroute google.com
```

If unavailable, install the appropriate package or use:

```bash
tracepath google.com
```

**Task:** Understand the network hops between your machine and the destination.

## LAB 10: AWS VPC Networking Lab

Build a simple VPC architecture:

- Create a VPC.
- Create one public subnet.
- Create one private subnet.
- Attach an Internet Gateway.
- Configure public subnet route table.
- Create a NAT Gateway if outbound internet access from the private subnet is required.
- Configure private subnet route table.
- Launch test EC2 instances.
- Configure security groups and network ACLs.
- Test connectivity between the instances.

**Cleanup:** Terminate EC2 instances, delete NAT Gateways and release unused Elastic IPs. Remove other resources when no longer needed to avoid charges.

---

# 22. QUICK REVISION CHEAT SHEET

| Topic | Remember |
|---|---|
| OSI Model | 7 Layers |
| TCP | Reliable, connection-oriented |
| UDP | Connectionless, low overhead |
| DNS | Domain to IP resolution |
| DHCP | Automatically assigns IP configuration |
| ARP | IPv4 to MAC resolution on local network |
| ICMP | Network diagnostics |
| NAT | IP address translation |
| HTTP | Port 80 |
| HTTPS | Port 443 |
| SSH | Port 22 |
| DNS | Port 53 |
| MySQL | Port 3306 |
| PostgreSQL | Port 5432 |
| TCP Handshake | SYN, SYN-ACK, ACK |
| CIDR /24 | 256 total IPv4 addresses |
| Default Gateway | Next hop outside local network |
| Firewall | Controls network traffic |
| Load Balancer | Distributes traffic |
| VPN | Secure network connection |
| Reverse Proxy | Intermediary for backend servers |
| TLS | Encrypts network communication |
| 502 | Invalid upstream response |
| 504 | Upstream timeout |
| 127.0.0.1 | Loopback |
| 0.0.0.0 | All IPv4 interfaces when binding |
| AWS IGW | Internet routing for eligible public resources |
| AWS NAT Gateway | Outbound IPv4 internet access for private resources |
| AWS Security Group | Stateful |
| AWS Network ACL | Stateless |

---

# 23. INTERVIEW TROUBLESHOOTING FRAMEWORK

For any networking production issue, follow this approach:

1. **Understand:** What is failing? Which application, server, port or domain?
2. **Impact:** Is it affecting one user, one server, one subnet or all users?
3. **Scope:** Check whether the issue is local, DNS-related, network-related or application-related.
4. **Check:** Verify IP, interface, routing, DNS, ports and firewall rules.
5. **Investigate:** Use ping, dig, curl, nc, traceroute, ss and tcpdump.
6. **Identify:** Find the actual root cause instead of restarting services blindly.
7. **Mitigate:** Restore service safely.
8. **Verify:** Test connectivity and application functionality.
9. **RCA:** Document root cause, impact and resolution.
10. **Prevent:** Add monitoring, alerts, redundancy and configuration validation.

## Final Interview Preparation Checklist

- [ ] Explain the OSI and TCP/IP models.
- [ ] Explain TCP vs UDP.
- [ ] Explain the TCP three-way handshake.
- [ ] Memorize common networking ports.
- [ ] Understand DNS resolution and record types.
- [ ] Understand DHCP and DORA.
- [ ] Practice CIDR and subnet calculations.
- [ ] Understand routing and default gateways.
- [ ] Understand ARP, ICMP and NAT.
- [ ] Understand HTTP, HTTPS and TLS.
- [ ] Understand firewalls and security rules.
- [ ] Understand load balancers and reverse proxies.
- [ ] Practice Linux networking commands.
- [ ] Troubleshoot DNS, port, timeout and connection-refused errors.
- [ ] Understand AWS VPC networking.
- [ ] Practice the production troubleshooting scenarios.
- [ ] Complete the hands-on labs.

**Interview goal:** Be able to explain how traffic travels from a client to an application server, identify where connectivity fails, use Linux commands to investigate the issue, restore service safely and explain the root cause.