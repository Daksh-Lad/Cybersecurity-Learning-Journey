## 1. Common Ports — CompTIA A+ 220-1201 (2.1)

### Why port numbers matter

TCP and UDP port numbers help a device communicate with the appropriate network service. They are useful when troubleshooting communication failures and when configuring a firewall. Firewalls may allow or block traffic based on the protocol and port number, so recognizing a port is not enough by itself: understand what service uses it and why that service exists.

### Common port reference

| Service or protocol     | Port | Transport                         | Purpose and details from the lesson                                                                                                       |
| ----------------------- | ---: | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| FTP data                |   20 | TCP                               | File Transfer Protocol data-transfer port, commonly associated with **active FTP**.                                                       |
| FTP control             |   21 | TCP                               | FTP control/administration connection; used for commands such as listing files and managing remote files.                                 |
| SSH                     |   22 | TCP                               | Secure Shell; encrypted remote command-line administration. Preferred over Telnet for secure remote management.                           |
| Telnet                  |   23 | TCP                               | Remote command-line administration similar in use to SSH, but communication is unencrypted and sent in clear text.                        |
| SMTP                    |   25 | TCP                               | Simple Mail Transfer Protocol; transfers email between mail servers and may be used by devices to submit outgoing email to a mail server. |
| DNS                     |   53 | UDP (as emphasized in the lesson) | Domain Name System; resolves host/domain names to IP addresses.                                                                           |
| DHCP server             |   67 | UDP                               | Server-side port used in DHCP address assignment.                                                                                         |
| DHCP client             |   68 | UDP                               | Client-side port used in DHCP address assignment.                                                                                         |
| HTTP                    |   80 | TCP                               | Hypertext Transfer Protocol; standard, unencrypted web communication.                                                                     |
| POP3                    |  110 | TCP                               | Post Office Protocol version 3; retrieves email to a client.                                                                              |
| IMAP4                   |  143 | TCP                               | Internet Message Access Protocol version 4; receives and manages email while synchronizing mailbox changes across clients.                |
| NetBIOS Name Service    |  137 | UDP                               | Older Windows/NetBIOS name service, conceptually similar to DNS name resolution.                                                          |
| NetBIOS Session Service |  139 | TCP                               | Older Windows/NetBIOS sessions, including sessions used to transfer files.                                                                |
| LDAP                    |  389 | TCP                               | Lightweight Directory Access Protocol; accesses directory information such as users, organizational units, and resources.                 |
| HTTPS                   |  443 | TCP                               | Hypertext Transfer Protocol Secure; web communication protected with encryption.                                                          |
| SMB over direct hosting |  445 | TCP                               | Server Message Block traffic between modern Windows systems without relying on the older NetBIOS session method.                          |
| RDP                     | 3389 | TCP                               | Remote Desktop Protocol; remote desktop access and control, mainly for Windows computers.                                                 |

The transcript discusses **LDAPS** (Lightweight Directory Access Protocol Secure) alongside LDAP but does not state an LDAPS port number in this lesson. It identifies LDAP as TCP 389.

### FTP — File Transfer Protocol

FTP is a general-purpose file-transfer protocol supported by many operating systems. It can do more than copy files: users can list directory contents, add or delete files, rename files, and perform other file-management tasks. FTP often requires authentication, such as a username and password, although a server can be configured for anonymous or generic login.

- **TCP 21** is commonly the control/administration connection.
- **TCP 20** is commonly used for active-mode data transfer.
- FTP implementations and modes do not all use the two ports in exactly the same way; the lesson identifies the common association above.
- Because file transfers and control information may include sensitive data, FTP should not be confused with an encrypted remote-management protocol.

### SSH and Telnet — remote command-line access

Administrators often need to log in to servers and other network devices remotely to change configurations or diagnose problems.

- **SSH (TCP 22)** provides an encrypted communication link for remote command-line administration. Use SSH when supported.
- **Telnet (TCP 23)** provides a similar-looking command-line session and can use a username and password, but the communication is sent in clear text without encryption. Someone able to capture the traffic may be able to read the session contents, including credentials.
- Telnet may still be encountered on old equipment that does not support SSH. Its lack of encryption is why organizations commonly disable or prohibit it.

### Email protocols: sending versus receiving

- **SMTP (TCP 25)** sends email from one mail server to another. A printer, appliance, or other device may also be configured to send alerts through an SMTP mail server.
- **POP3 (TCP 110)** retrieves email to a client.
- **IMAP4 (TCP 143)** supports richer mailbox management. Users can create folders, move messages, and have mailbox changes synchronize across multiple email clients. This is useful when checking the same account on a computer and a mobile device.

### DNS — name resolution

People usually remember names such as `www.professormesser.com` rather than numeric IP addresses. DNS translates a fully qualified domain name (FQDN) into an IP address that a device can use to communicate. DNS is important enough that organizations commonly operate multiple DNS servers or use cached DNS information for resilience.

### DHCP — automatic configuration

DHCP automatically supplies a device with IP configuration, such as an IP address and other network parameters, rather than requiring an administrator or user to type every value manually. The lesson associates DHCP with UDP 67 (server) and UDP 68 (client). The detailed DORA process and lease behavior are covered in [Section 6](#6-dhcp--comptia-a-core-1-220-1201-24).

### HTTP and HTTPS

- **HTTP (TCP 80)** carries web traffic without the transport encryption described in the lesson.
- **HTTPS (TCP 443)** protects web communication with encryption. A large percentage of browser traffic uses HTTPS, although unencrypted HTTP services still exist.

### Windows file sharing: SMB, CIFS, and NetBIOS

**SMB (Server Message Block)** supports Windows file sharing and can also be used for printer queues and other communication between Windows systems. It may also be referred to as **CIFS (Common Internet File System)**.

Older Windows systems commonly used NetBIOS-related services:

- **UDP 137:** NetBIOS Name Service.
- **TCP 139:** NetBIOS Session Service, including sessions for file transfer.

Modern Windows systems can communicate directly over IP without using NetBIOS for this function. This is commonly called direct-hosted SMB or NetBIOS-less communication and uses **TCP 445**.

### LDAP — directory access

Organizations often maintain a central directory containing information about users, devices, organizational structures, and network resources. LDAP can query this directory and, depending on the directory/service, support workflows involving user authentication and related information.

Directory data may be organized into elements such as:

- **Organization** — the overall organization.
- **Organizational unit (OU)** — a subdivision such as Production, Support, or Engineering.
- **Common name (CN)** — an individual or object name, such as a person named Sam or Daniel.

A common application is Microsoft Active Directory. LDAP commonly uses TCP 389. The transcript names LDAPS but does not give its port in this lesson.

### RDP — remote desktop

**Remote Desktop Protocol (RDP)** commonly uses TCP 3389. It allows a technician or user to view and control a remote desktop, primarily on Windows systems. Depending on the configuration, it can provide access to the whole remote computer or an individual remote application. RDP clients are available for operating systems beyond Windows, including macOS, Linux, and mobile platforms.

## 2. Wireless Network Technologies — CompTIA A+ 220-1201 (2.2)

### IEEE 802.11 and Wi-Fi generations

Wi-Fi is based on wireless networking standards developed by the **IEEE (Institute of Electrical and Electronics Engineers)**, specifically the 802.11 working group. The older standard names use a letter suffix, which can be harder to remember, so Wi-Fi generation names provide a simpler label.

| IEEE standard | Common Wi-Fi name in the lesson |
|---|---|
| 802.11ac | Wi-Fi 5 |
| 802.11ax | Wi-Fi 6; Wi-Fi 6E is the extended designation discussed for 6 GHz operation |
| 802.11be | Wi-Fi 7 |

### Frequency bands, channels, and bandwidth

Wi-Fi can use the **2.4 GHz, 5 GHz, and 6 GHz** frequency ranges. Some access points and client devices can use more than one range, including simultaneous operation across ranges.

The IEEE groups wireless frequencies into **channels**. A channel number is often easier to identify in a device's wireless configuration than a detailed frequency value. The lesson gives these examples:

- **2.4 GHz, channel 6:** 2.437 GHz.
- **5 GHz, channel 44:** 5.220 GHz.

The amount of spectrum allocated to a communication is its **bandwidth**. Common channel bandwidths discussed in the lesson are **20, 40, 80, and 160 MHz**.

- **2.4 GHz** has relatively little spectrum. In a crowded area, nearby wireless networks and other devices can cause interference. The lesson illustrates three non-overlapping 20 MHz ranges in 2.4 GHz, so channel selection is limited.
- **5 GHz** provides more available frequencies and supports wider bandwidths, including 20, 40, 80, and 160 MHz.
- **6 GHz** provides still more spectrum and more possible frequency/bandwidth combinations.

Wider bandwidth can increase potential throughput, but it also consumes more spectrum. Channel choices and interference therefore matter when configuring a wireless network.

### Bluetooth and the ISM band

Bluetooth is commonly used for short-range personal peripherals, such as wireless headsets and speakers. It uses the **2.4 GHz unlicensed ISM band**. ISM stands for **Industrial, Scientific, and Medical**; these frequencies can be used without obtaining an individual specialized radio license, subject to the applicable operating rules.

Compared with Wi-Fi coverage across a building, consumer Bluetooth devices generally have a more limited range. The lesson gives a typical maximum range of about **10 meters** for consumer Bluetooth devices. This makes Bluetooth well suited to devices used close to a person.

### RFID — Radio Frequency Identification

**RFID** identifies or tracks items using radio-frequency communication. Uses mentioned in the lesson include:

- Building-access badges and cards.
- Product tags and manufacturing/assembly-line tracking.
- Pet identification tags that can be scanned to retrieve an ID.

A common RFID tag is tiny, sometimes approximately the size of a grain of rice. An access-card tag may be flat; an antenna surrounds or sits around the RFID chip.

**Passive RFID:** A passive tag has no battery and is normally unpowered. When a scanner is brought close, radio-frequency energy from the scanner powers the tag long enough for it to send an ID code. The scanner can then compare the ID with a database to identify the tag or its associated object.

**Active RFID:** Some tags contain batteries and can power themselves, allowing them to be scanned from longer distances than passive tags.

### NFC — Near-Field Communication

**NFC** builds on RFID concepts and supports two-way communication at very short range, rather than only the one-way identification described for basic RFID. Uses include:

- Paying at a point-of-sale terminal with a phone or smartwatch.
- Helping a mobile device provide wireless-network or Bluetooth setup information to another device.
- Identification or door access, using a phone with NFC capability.

## 3. Network Services — CompTIA A+ 220-1201 (2.3)

Organizations and data centers run many services. Each has a particular role, and larger environments often use redundancy or centralized management to keep services available and easier to administer.

### DNS service

A **DNS server** resolves an FQDN such as `google.com` or `professormesser.com` to an IP address. DNS can also provide reverse lookups and other information. It is a **distributed database**: different DNS servers manage different domains and records, while caching can allow a requester to use a previously retrieved result.

A domain's DNS information is usually maintained on the authoritative DNS servers responsible for it. The local internet service provider or an organization's internal DNS servers may handle DNS requests for users. Redundant DNS servers help keep name resolution available.

### DHCP service

**Dynamic Host Configuration Protocol (DHCP)** automatically assigns IP addresses and other configuration settings when a device joins a network or renews its configuration. In an enterprise, multiple DHCP servers may be deployed for redundancy so that another server can provide configuration if one becomes unavailable. See [Section 6](#6-dhcp--comptia-a-core-1-220-1201-24) for scopes, leases, reservations, and DORA.

### File-sharing service

File-sharing services centrally store files so that authorized users can access and collaborate on documents, spreadsheets, and other information.

- Windows environments commonly use **SMB (Server Message Block)**.
- Apple environments may use **AFP (Apple Filing Protocol)**, as described in the lesson.
- The operating system usually hides the underlying protocol. Users see a familiar file manager where they can open, drag, drop, rename, and modify files.

### Print service

A print service manages incoming print jobs, queues them, and sends them to the correct printer. The service can run on a separate computer or be built into a network printer itself. A printer may have a network interface or expansion card that provides the network connection and the print-service functionality.

The lesson names these network-printing protocols:

- **SMB (Server Message Block)**.
- **IPP (Internet Printing Protocol)**.
- **LPD (Line Printer Daemon)**.

### Email service

Email servers send, receive, and store email messages. They may be cloud-hosted by an internet or cloud provider, or run in an organization's own data center. Email has a high availability expectation: users generally expect messages to flow and their mailboxes to remain accessible. Administrators therefore plan for uptime and service resilience.

The lesson discusses SMTP for sending and POP3/IMAP for receiving in [Section 1](#1-common-ports--comptia-a-core-1-220-1201-21).

### Centralized logging, syslog, and SIEM

Routers, switches, servers, firewalls, and other devices can generate log files. **Syslog** is a protocol used to forward log messages to a central location so that events from many different systems can be collected together.

A **SIEM** is a central security-log analysis platform. The transcript expands SIEM as “Security Information and Event Manager”; the common expansion is **Security Information and Event Management**. A SIEM can consolidate and correlate events from diverse systems, helping an organization see relationships that might be hard to identify by reviewing individual logs. Because it collects logs over time from many devices, the server or storage supporting it needs adequate capacity and retention planning.

### Web service

A **web server** responds to browser requests, typically using HTTP or HTTPS. Web developers store web content on the server, often including **HTML (Hypertext Markup Language)** files. The browser retrieves the files, interprets the HTML, and renders the page as a graphical display.

### Authentication server and AAA

An authentication service checks a user's credentials and helps control access to network resources. It is sometimes called an **AAA server**, where AAA stands for:

- **Authentication:** verifies who the user or device is.
- **Authorization:** determines what the authenticated identity is permitted to access.
- **Accounting:** records relevant access or activity information.

An enterprise commonly maintains users in a central database so that accounts can be administered consistently. Each person should have their own credentials rather than sharing a family-style account. Authentication services are important enough that enterprises often deploy redundant servers; otherwise, a failed authentication server could prevent users from accessing many other resources. A small home network often does not have a separate authentication server because there are fewer shared services and users may simply share credentials.

### Database server and SQL

A **database server** stores information in structured tables. A **relational database** links tables through relationships, allowing related information to be stored separately while still being queried together. The lesson compares tables to large spreadsheets, but relational databases can express relationships between different sets of data.

**SQL (Structured Query Language)** is a standard language used to store, query, and retrieve information in relational databases. Products mentioned include Microsoft SQL Server and MySQL.

### Time service: NTP

**NTP (Network Time Protocol)** keeps computers' dates and times synchronized with time servers. Time accuracy is important for comparing logs across different systems and for technologies that rely on correct timestamps, including some encryption-related functions.

NTP servers reference a central clock or time source, and NTP clients on Windows, macOS, Linux, and other operating systems periodically contact a configured server to keep the local clock accurate.

### Spam gateway

A **spam gateway** evaluates incoming email and classifies it as legitimate or potentially unsolicited/spam. It may be a cloud service or a separate server, positioned so that mail passes through it before reaching the user's mailbox. It can keep unwanted mail away from the inbox, but filtering is not perfect; legitimate messages can sometimes be misclassified and placed in a spam folder.

### All-in-one security appliance

Organizations may deploy a single appliance at the network perimeter that combines several security and networking functions. Names mentioned include **next-generation firewall (NGFW)**, **Unified Threat Management (UTM)**, and **web security gateway**.

Depending on the appliance, functions may include:

- URL filtering and content inspection.
- Malware inspection of email and real-time network traffic.
- Spam filtering.
- Firewall policy enforcement and intrusion prevention system (IPS) functionality.
- Router and switch interfaces.
- Bandwidth shaping to reduce the impact of selected applications.
- VPN functionality for site-to-site or remote-user connections.
- A CSU/DSU for certain older wide-area-network connections.

These combined functions can reduce the number of separate devices needed, though the supported functions depend on the specific appliance.

### Load balancer

A **load balancer** distributes incoming requests across multiple servers. For example, a web-server farm may contain several web servers behind one load balancer. The load balancer spreads incoming requests across the available servers so that no one server has to handle all of them.

Load balancers can monitor server availability. If a server stops responding, it can be removed from rotation and the remaining servers handle the workload. When the failed server is repaired and becomes healthy again, the load balancer can return it to service. This improves availability and gives technicians time to repair a failed system without necessarily causing a visible outage for users.

### Proxy server

A **proxy server** receives a request from a client and makes the request to another service on the client's behalf. It receives the response, evaluates it, and then returns it to the client if it meets the configured conditions.

Proxies can support security controls, access control, caching, and content scanning. A proxy can operate transparently within the network, so users may not realize that their inbound or outbound requests are being evaluated.

### SCADA and ICS

**SCADA** stands for **Supervisory Control and Data Acquisition**. The lesson also uses **ICS (Industrial Control System)** to refer to this category of industrial control environment. These systems let an organization view, manage, control, and maintain large-scale equipment remotely. Examples include power services, oil and gas operations, and manufacturing.

SCADA/ICS environments can control valuable or safety-critical equipment, so network security is especially important. Organizations often **segment** these systems onto a separate network, limiting access to physical connections or tightly controlled remote-access paths.

### Legacy systems

A **legacy system** is an older system that remains in use. Age alone does not mean that a system is unimportant; it may support a critical business process and may not be easy to replace. Administrators may need to maintain and troubleshoot legacy equipment alongside newer infrastructure.

### Embedded systems

An **embedded system** is a purpose-built device whose operating system is not normally exposed to the user or administrator. Examples include fire alarm systems and time-clock systems. The manufacturer typically supplies the supported management and maintenance tools. These systems may require little routine maintenance, but updates and support can depend heavily on the manufacturer.

### Internet of Things (IoT)

**IoT (Internet of Things)** is a broad category of connected everyday or specialized devices, such as refrigerators, coffee makers, smart speakers, thermostats, heating/cooling controls, doorbells, and garage-door systems.

A security challenge is that a manufacturer may be skilled at building an appliance but less experienced at network security. A compromised IoT device can become a path toward other network resources. Segmenting IoT devices onto their own network limits the reach of a compromise.

## 4. DNS Configuration — CompTIA A+ 220-1201 (2.4)

### DNS as a distributed hierarchy

The **Domain Name System (DNS)** translates names that people can remember into IP addresses that devices can use. A DNS database is **distributed**: portions of it are stored on different servers and networks around the world. Its hierarchy lets a query be directed toward the servers responsible for a particular name.

The lesson describes 13 root-server clusters. These are 13 logical root-server identities, not merely 13 physical computers; the clusters consist of many servers. Root servers direct queries toward the appropriate top-level-domain servers.

### Top-level domains and FQDNs

- **Generic top-level domains (gTLDs):** examples include `.com`, `.org`, and `.net`.
- **Country-code top-level domains (ccTLDs):** examples include `.us` for the United States, `.ca` for Canada, and `.uk` for the United Kingdom. The lesson notes roughly 275 country codes.
- **FQDN (fully qualified domain name):** a complete name identifying a host within a DNS hierarchy, such as `www.professormesser.com`.

Names can be nested to organize resources. For example, a domain may contain `www.professormesser.com` and `mail.professormesser.com`; deeper labels may identify hosts or organizational locations, such as `katie.east.professormesser.com` or `judy.west.professormesser.com`.

### Querying DNS with `dig` and `nslookup`

The lesson demonstrates two command-line tools used to query DNS:

```bash
dig www.professormesser.com
```

`dig` is commonly available on Linux and macOS, and a version can be installed on some Windows systems. Output includes the command/query details, the question sent to the DNS server, and the answer records returned.

In the lesson's example, the query returns **three IP addresses** for `www.professormesser.com`. Multiple addresses can provide redundancy: if one address or server is unavailable, another may still provide the website.

On Windows, the lesson demonstrates:

```text
nslookup professormesser.com
```

This returns the DNS answer for the requested name. For TXT records, the lesson uses:

```text
nslookup -type=txt google.com
```

To query TXT records with `dig`, the example is:

```bash
dig professormesser.com TXT
```

### Resource records (RRs)

DNS answers come from **resource records (RRs)**. Records store information associated with names, including IP addresses, aliases, mail-routing information, and text used for verification or email security.

The lesson displays an SOA record and covers A, AAAA, CNAME, MX, and TXT records. It does not explain the SOA record in detail.

#### A record — IPv4 address

An **A record** maps a hostname to an IPv4 address. Example from the lesson:

| Hostname | Record type | Example address |
|---|---|---|
| `www.professormesser.com` | A | `162.159.246.164` |

When a client asks for the IPv4 address of the hostname, DNS can return the address configured in the A record.

#### AAAA record — IPv6 address

A **AAAA record** (often spoken as “quad A”) maps a hostname to an IPv6 address. The process of adding one resembles adding an A record, but the value is an IPv6 address rather than an IPv4 address.

#### TTL — Time to Live

A DNS record can have a **TTL (Time to Live)** that determines how long a resolver or client can cache the result before it needs to query again. The lesson's web-interface example sets a record's TTL to **15 minutes**.

After that TTL expires, the cached record should no longer be treated as current; the client or resolver can request the record again. A shorter TTL can allow DNS changes to be noticed sooner, though clients may need to re-query more often. The lesson's example explains that a 15-minute TTL helps propagate a changed address within that caching period, subject to the behavior of resolvers and caches.

DNS settings should not be changed casually. An incorrect record can make one or more resources unreachable. Administrators should back up DNS configuration before making changes and retain a way to revert a failed change.

#### CNAME — canonical name/alias

A **CNAME record** gives one name an alias that points to another canonical hostname. For example, `chat.example.com`, `ftp.example.com`, and `www.example.com` could all alias `mail.example.com`.

If the IP address of `mail.example.com` changes, the administrator can update the underlying address record while leaving the aliases unchanged. This simplifies administration when several names refer to one host.

#### MX — Mail Exchanger

An **MX record** identifies the mail server responsible for receiving email for a domain. When another mail server needs to deliver a message to an address such as `james@professormesser.com`, it looks up the domain's MX record to learn the destination mail-server hostname, then performs another lookup to determine that host's IP address.

Example flow described in the lesson:

1. The sending mail server asks DNS where the domain's mail should be delivered.
2. DNS returns an MX target such as `mail.example.com`.
3. The sending mail server resolves the target hostname to an IP address, for example `123.12.41.41` in the lesson's illustration.
4. The sender can then connect to the destination mail server.

Each domain maintains its own MX configuration. A web-based DNS interface may ask for the record/host name, target server name, and TTL.

#### TXT records — text and verification information

**TXT records** store text associated with a domain. They can be used to verify that an organization controls its DNS configuration and to publish information used by email-security systems. The lesson shows a third-party verification record and an SPF record in an example TXT response.

TXT records can be queried with `dig` or `nslookup`, as shown above.

#### DKIM — DomainKeys Identified Mail

**DKIM** uses a public/private key pair to help a recipient validate a message's digital signature.

- The sender's email system signs outgoing messages using its **private key**.
- The public key is published in DNS as a DKIM-related TXT record.
- When a receiving mail server receives a signed message, it retrieves the public key from DNS and validates the signature.
- A valid signature helps the recipient verify that the message's signed content is associated with the system that holds the corresponding private key and has not been altered in a way that invalidates the signature.

The lesson's example configures DKIM-related TXT content through a web interface and uses a **15-minute TTL**. The record's selector/host name is commonly provided by the email service or server.

#### SPF — Sender Policy Framework

**SPF** publishes information about which mail servers are authorized to send mail for a domain. A recipient can compare the sending server with the domain's published SPF policy.

- The domain owner lists legitimate outgoing mail sources in an SPF TXT record.
- A receiving mail server checks whether the message's originating server is authorized by that policy.
- If the origin is not authorized, the message may be suspicious or may come from a third party that is not approved to send for the domain.

Organizations may send email through several systems, such as an internal server and a third-party bulk-mail provider. SPF allows the domain owner to declare the approved sources. In the lesson's interface example, the TXT record host is configured for the domain itself (shown as `@`/all hosts in that interface), with the authorized sending information in the content.

#### DMARC — Domain-based Message Authentication, Reporting, and Conformance

**DMARC** publishes a domain owner's policy for how a recipient should handle messages that claim to come from the domain but fail authentication checks. DMARC works with checks such as SPF and DKIM.

A DMARC policy can tell receiving systems to:

- Allow the message to be delivered (monitoring/acceptance behavior).
- Place it in quarantine, commonly a spam or junk folder.
- Reject it rather than deliver it.

A DMARC record can also specify an address for reports. The reports allow the domain owner to review how many messages passed or failed checks and how recipients handled them. The lesson's illustrated policy asks the recipient to quarantine failing messages and send disposition/reporting information to an address listed in the record.

### DNS administration practices

- A DNS configuration can affect the availability of websites, email, and other services.
- Use tools such as `dig` and `nslookup` to inspect the returned data.
- Understand which record type is being changed and what the target means.
- Back up the DNS configuration before making changes and keep a practical rollback method.
- Consider TTL when planning a record change; caching means a change may not be visible everywhere immediately.

## 5. DHCP — CompTIA A+ 220-1201 (2.4)

### Why DHCP is needed

Before widespread automatic configuration, administrators had to configure each device manually with an IP address, subnet mask, default gateway, DNS server, and other parameters. That may be manageable for a small number of systems, but it becomes difficult when a network has hundreds or thousands of devices.

**DHCP (Dynamic Host Configuration Protocol)** automates the assignment of IP configuration. A DHCP server can run on a dedicated server or be integrated into a small-office/home-office (SOHO) router. A device typically requests a configuration when it joins the network and receives a **lease** for a period of time.

When a lease approaches or reaches its renewal point, the device may renew the lease. If an address is released or a lease is not renewed and expires, that address may return to the available pool so another device can use it.

### DORA: the DHCP address-assignment process

The four-step DHCP process is often remembered as **DORA**:

1. **Discover** — the client looks for available DHCP servers.
2. **Offer** — a DHCP server offers an available IP address and configuration.
3. **Request** — the client requests one of the offered addresses.
4. **Acknowledge** — the server confirms the assignment and lease.

The lesson demonstrates two clients, Sam and Jack, starting without an address. Each needs to complete the process independently to obtain configuration.

#### 1. Discover

When Sam starts, the laptop has no assigned IP address. It broadcasts a DHCP Discover message to locate DHCP servers. The lesson's example shows the packet sent from source IP **`0.0.0.0`**, using **UDP source port 68**. Since the client does not yet have an IP address, it uses a broadcast so devices on the local subnet can receive the request.

#### 2. Offer

The DHCP server receives the Discover message and offers an address that is available in its configured scope. The example server has IP address **`10.10.10.99`**. It sends a DHCP Offer using a local broadcast destination, **`255.255.255.255`**, because the client still has no configured address. If multiple DHCP servers are present, a client may receive multiple offers.

#### 3. Request

The client selects an offer and broadcasts a DHCP Request for the chosen address. In the example, the message is sent from source IP **`0.0.0.0`**, UDP port **68**, to **`255.255.255.255`** on UDP port **67**. The broadcast allows DHCP servers on the subnet to see which offer the client has chosen.

#### 4. Acknowledge

The server acknowledges the assignment. In the example, server **`10.10.10.99`** sends an acknowledgement to the client using a broadcast to **`255.255.255.255`**, with UDP port **68** as the destination. The acknowledgement finalizes the lease so that the address is assigned to Sam rather than another client. Sam's computer is then configured with **`10.10.10.42`** in the lesson's scenario.

The exact packet details can vary according to the client's state and network implementation; these examples illustrate the broadcast-based initial assignment described in the lesson.

### DHCP scopes, pools, exclusions, and options

A **DHCP scope** is the configuration that defines the range of addresses and related settings a server can assign for a network. It may include:

- A range or pool of available IP addresses.
- Excluded addresses that must not be offered dynamically.
- The subnet mask.
- Lease duration.
- Default gateway.
- DNS server addresses.
- Other network configuration options, such as NTP servers or voice-over-IP (VoIP) server information.

A scope may contain one contiguous range, or it can be organized into pools with exclusions or separated ranges. For example, a network might use address ranges associated with `192.168.1.0/24`, `192.168.2.0/24`, or `192.168.3.0/24`, with the DHCP service selecting an appropriate address for the relevant subnet.

Excluded addresses are useful for devices with manually assigned addresses, such as switches, routers, or other infrastructure. If a DHCP server were to assign the same address to a different device, an IP address conflict could occur.

In Windows Server, the DHCP management interface lets administrators create a scope, define the address pool, inspect current leases, create reservations, and configure additional options.

### DHCP reservations

A **DHCP reservation** links a device's **MAC address** to a specific IP address. The device is still configured to use DHCP, but the server consistently gives it the reserved address.

Reservations are useful for devices that should have stable addresses—such as printers, file servers, web servers, routers, or switches—without manually entering IP settings on each device. If the gateway or DNS server information later changes, an administrator can update centralized DHCP settings rather than visiting every system.

Example from the lesson's router configuration:

| Device | Reserved IP address | Result |
|---|---|---|
| Prometheus | `192.168.1.6` | Receives the same address each time it requests a lease. |
| Odyssey | `192.168.1.9` | Receives the same address each time it requests a lease. |

The pool in the example broadly uses `192.168.1.2` through `192.168.1.254`, with the reserved addresses withheld from ordinary dynamic assignment. A reservation is also called a **static DHCP assignment**, **static DHCP**, or **IP reservation** in the lesson.

### DHCP versus manually configured static IP addresses

- **Manual static address:** IP address, subnet mask, gateway, DNS, and other values are typed directly on the device. This is error-prone at scale and makes later network changes more labor-intensive.
- **DHCP reservation:** the device uses DHCP, and the server consistently assigns the configured address based on the device's MAC address. Central changes are easier to manage.
- **Dynamic address:** the server allocates an available address from the pool and leases it to the client.

### APIPA when DHCP is unavailable

If a system is configured for DHCP but cannot contact a DHCP server, some operating systems assign an **APIPA (Automatic Private IP Addressing)** address. The lesson also calls this an IPv4 **link-local** address.

The full block given in the transcript is `169.254.0.0` through `169.254.255.255`; the usable range described in the lesson, after excluding the first and last 256 addresses, is **`169.254.1.0` through `169.254.254.255`**.

An APIPA address permits communication with compatible devices on the same local link/subnet, but it is not a routable substitute for a normal network address. A device using APIPA will usually be unable to communicate outside its local subnet or access the internet through the usual gateway. Seeing an address in this range is a useful clue that DHCP configuration or communication may have failed.

Before assigning a randomly selected APIPA address, the system checks that another device is not already using it. The lesson describes the client sending an **ARP request** asking whether another device is using the candidate address. If no response indicates a conflict, the client can use that address.

## 6. VLANs and VPNs — CompTIA A+ 220-1201 (2.4)

### LANs and broadcast domains

A **LAN (Local Area Network)** is a group of connected devices that share a local network. Devices within the same broadcast domain receive Layer 2 broadcast traffic sent in that domain.

Separate switches, when not joined in a way that combines their broadcast domains, can keep broadcasts isolated. That isolation can help with organization and security, but dedicating a separate physical switch to every small group can waste switch ports, rack space, and power.

### VLANs — logical network separation

A **VLAN (Virtual Local Area Network)** allows an administrator to assign switch interfaces to separate logical LANs on the same physical switch. VLANs create separate broadcast domains without requiring a separate physical switch for every group.

For example, interfaces connected to a “red” VLAN and interfaces connected to a “blue” VLAN can coexist on a single switch. A broadcast sent by a blue-VLAN device is limited to the blue VLAN and is not forwarded as a normal broadcast to the red VLAN.

A single switch can support many VLANs. The lesson uses illustrative labels such as:

- **VLAN 1:** gate room.
- **VLAN 2:** dining room.
- **VLAN 3:** infirmary.

The labels are examples; an organization assigns VLANs according to its own design. VLANs provide logical separation and can improve organization and security while making better use of physical switch equipment.

### Communication between VLANs

Devices in different VLANs are in different broadcast domains and do not automatically communicate with each other merely because they connect to the same physical switch. If cross-VLAN communication is required, it must be routed. Routing can be provided by:

- An external router, or
- A switch that supports routing functionality (a Layer 3/multilayer switch).

The appropriate routing rules and security policy determine which inter-VLAN traffic is permitted.

### VPNs — Virtual Private Networks

A **VPN (Virtual Private Network)** creates a protected communication path over a network that may otherwise be untrusted, such as the internet. The VPN encrypts traffic so that someone who captures the packets cannot simply read the protected communication.

A **VPN concentrator** handles the encryption/decryption and manages many VPN connections. It may be a function built into a firewall or a dedicated appliance, or it may be implemented in software on a server. Operating systems often include VPN client software, although third-party VPN clients are also available.

#### Client-to-site VPN

A **client-to-site VPN** connects a remote user or device to a central organization's network. For example, an employee working from home connects through the internet to the organization's VPN concentrator at the edge of the corporate network.

- Traffic between the remote client and the concentrator is encrypted across the intervening network.
- The concentrator decrypts traffic and forwards it to the appropriate internal resource.
- Traffic returning to the client is protected again for transmission over the VPN.
- The connection may be configured as **always-on**, so it is established when the user starts and logs in to the computer rather than requiring manual initiation each time.

#### Site-to-site VPN

A **site-to-site VPN** securely connects networks at different locations, typically using VPN functionality on network-edge devices. The lesson names site-to-site VPNs as a common use for firewall-based concentrators.

## 7. Network Devices — CompTIA A+ 220-1201 (2.5)

### Router

A **router** connects IP networks or subnets. It examines the destination IP address in a packet and uses a routing table to decide which interface or next hop should receive the packet. Routers can connect different networks, including combinations of Ethernet, wireless, serial, fiber, and copper technologies.

A device that combines switching and routing functions may be called a **Layer 3 switch** or **multilayer switch**, because routing is associated with OSI Layer 3.

### Switch

A **switch** connects wired end devices on a LAN and forwards frames based on destination **MAC addresses**. Switching is often performed in hardware using an **ASIC (Application-Specific Integrated Circuit)**, enabling the device to handle traffic quickly.

Switches may have 24 or 48 ports for a workgroup or hundreds of interfaces in the core of a network. Some switches also support Power over Ethernet (PoE), VLANs, routing, redundancy, and monitoring.

#### Unmanaged versus managed switches

| Feature | Unmanaged switch | Managed switch |
|---|---|---|
| Configuration | Plug-and-play with few or no configuration options | Can be configured and administered |
| VLANs | Typically no per-port VLAN configuration; effectively one logical network for the switch | Can assign interfaces to different VLANs |
| Monitoring/management | Often lacks remote management, SNMP, and switch logging | May support SNMP, logs, remote administration, and advanced configuration |
| Traffic handling | Usually basic connectivity | May support traffic prioritization/quality controls |
| Redundancy | Usually limited | May support resilient designs with multiple switches |
| Port mirroring | Not generally available on basic models | May mirror traffic from a selected interface to a monitoring/security device |
| Cost/use | Lower price for simple connectivity | Better suited to enterprise networks requiring control and monitoring |

**Port mirroring** redirects a copy of traffic from one interface to a monitoring port. It is useful when connecting a protocol analyzer or security-monitoring device.

### Wireless access point

An **access point (AP)** connects wireless clients to a wired network. It is not necessarily a router: a typical AP bridges the wireless network and the wired LAN rather than routing between IP subnets or translating IP addresses.

An AP makes forwarding decisions based on Layer 2 frame information, including destination MAC addresses, and sends a frame to the wireless side or the wired side as appropriate. A wireless router used at home may combine a router, switch, access point, and security features in one enclosure; an enterprise AP may provide only wireless-to-wired bridging.

### Patch panel and punch-down block

In a corporate building, Ethernet runs from desks often terminate in a wiring closet on a punch-down block or patch panel. The permanent cable run remains fixed so that cable management is orderly and the desk-to-closet connection does not need to be moved during routine network changes.

On the patch-panel side, the connections are exposed as ports (commonly RJ45 in the example) that can be linked to switch interfaces using short patch cables. If a desk needs a different switch port or VLAN, a technician can change the patch cable in the closet without disturbing the permanent in-wall cable. Numbered patch-panel ports help identify the destination desk or outlet.

### Firewall and next-generation firewall

A traditional firewall commonly filters network traffic using rules based on TCP/UDP port numbers and access-control lists. A **next-generation firewall (NGFW)** can also identify applications and make policy decisions using the application traffic itself, rather than relying exclusively on port numbers. For example, it may allow ordinary web browsing while blocking a particular remote-access application even if the application does not use a port that the firewall would otherwise block.

Modern firewalls may combine several roles:

- Firewall filtering and access-control enforcement.
- Routing between IP subnets.
- VPN concentrator functions for remote-access or site-to-site VPNs.
- Proxy functionality, inspecting a request and response before allowing data through.
- Multiple interfaces for connecting and controlling many networks.
- Other security features described under [Network Services](#3-network-services--comptia-a-core-1-220-1201-23).

### Power over Ethernet (PoE)

**PoE** allows Ethernet cabling to carry both network data and electrical power. It is useful for devices such as desk phones, wireless APs mounted on ceilings, cameras, and other network-connected equipment because a separate nearby power outlet may not be required.

Two delivery arrangements discussed in the lesson:

- **Endspan:** PoE is supplied directly by a PoE-capable switch.
- **Midspan:** a separate PoE injector is placed between the network connection and the powered device. The injector receives power from an electrical outlet and adds power to the Ethernet link.

Switch ports that support PoE may be marked on the device, and the documentation should be checked to determine which PoE specification and power levels are supported.

| PoE type as described in the lesson | Power/current figure given in the transcript | Typical implication from the lesson |
|---|---|---|
| Original PoE | 15.4 W DC; maximum 350 mA | Suitable for lower-power devices such as phones. |
| PoE+ | 25.5 W DC; maximum 600 mA | Supports higher-power devices such as pan-tilt-zoom cameras. |
| PoE++ | 51 W at 600 mA, or 71.3 W at 960 mA, depending on switch capability | Can power more demanding devices, including laptops in the lesson's example. |

These standards are backward-compatible as described in the lesson, but not upward-compatible: a device that requires PoE++ cannot be powered by a lower-capability PoE or PoE+ connection. Check the exact standards and power budget of both the switch and endpoint before deployment.

### Cable modem and DOCSIS

A **cable modem** provides internet connectivity over the coaxial cable network traditionally used for cable television. The coax connection carries multiple frequency ranges, allowing data, video, and voice services to share the same cable infrastructure. This is an example of **broadband**: multiple frequencies/services share the medium.

**DOCSIS** stands for **Data Over Cable Service Interface Specification**, the standard used to transmit data over a cable provider's network. The lesson notes that cable connections commonly provide 1 Gbps or more in some environments and may be used in homes or businesses.

### DSL

**DSL (Digital Subscriber Line)** carries digital data over the same copper telephone wiring used for analog phone service. **ADSL (Asymmetric Digital Subscriber Line)** is described as a form in which downstream and upstream rates differ; download speed is commonly much higher than upload speed.

The lesson gives an example of **200 Mbps downstream and 20 Mbps upstream**. DSL throughput declines with distance from the telephone company's **central office**. The transcript notes that the central office typically needs to be approximately **10,000 feet or closer** for the described service, and nearer connections tend to offer higher speeds.

### Fiber and ONT

Fiber-optic communication uses light to transmit large amounts of data efficiently and over distances longer than typical copper links. Fiber and its interface/repair equipment can be more expensive than copper, but fiber can provide high throughput for long-distance and wide-area networks. The lesson mentions metropolitan fiber, SONET rings, and multi-wavelength fiber connections as examples.

Fiber can also reach homes and businesses. An **ONT (Optical Network Terminal)** converts an incoming fiber connection into interfaces that can be used by local equipment, such as Ethernet.

The ONT is often at the **demarcation point (demarc)**: the boundary where responsibility transitions between the customer and the service provider. The inside wiring is generally the customer's responsibility, while problems outside the building/network boundary belong to the service provider.

The example ONT includes:

- A fiber connection entering the ONT.
- An **RJ11** interface for voice service, potentially voice over IP.
- An **RJ45** data interface providing Ethernet to a router.
- An **F-connector** for coaxial video service in the illustrated device.

### Network Interface Card (NIC)

A **NIC (Network Interface Card)** provides network connectivity. It may be integrated into a computer's motherboard or installed as a separate expansion card. NICs are available for different speeds and media, including 100 Mbps Ethernet, Gigabit Ethernet over copper, and fiber.

An expansion NIC can add Ethernet connectivity if a motherboard lacks it, or provide additional network interfaces when one already exists. Each network interface has its own **MAC address**, allowing the interface to be individually identified on the local network.

## 8. IPv4 and IPv6 — CompTIA A+ 220-1201 (2.6)

### IPv4 address structure

**IPv4 (Internet Protocol version 4)** uses a **32-bit address**, commonly represented as four decimal numbers separated by periods. For example:

```text
192.168.1.131
```

Each of the four numbers is an **octet** (8 bits, or one byte), so an IPv4 address contains four octets and 32 bits in total. An 8-bit octet can represent values from **0 through 255**.

IPv4 has approximately **4.29 billion** possible address combinations. Public internet communication relies on routable public IP addresses, but the number of available IPv4 addresses is limited compared with the number of connected devices.

### Public and private IPv4 addresses; NAT

Organizations can use private IP addresses internally and use **NAT (Network Address Translation)** at the network boundary to communicate through a public address. Many internal devices can therefore share an external IPv4 address for internet access. Private addresses are used within the private network and are not globally routed across the public internet.

The private IPv4 ranges from **RFC 1918** (Request for Comments 1918) are:

| Private range | Common context noted in the lesson | Approximate address count given in the transcript |
|---|---|---:|
| `10.0.0.0` – `10.255.255.255` | Common in large corporate networks | More than 16 million |
| `172.16.0.0` – `172.31.255.255` | Medium-sized/internal networks | Just over 1 million |
| `192.168.0.0` – `192.168.255.255` | Common in home networks | Just over 65,000 |

### IPv6 address structure

**IPv6 (Internet Protocol version 6)** was designed in part to overcome IPv4 address-space limitations. It uses a **128-bit address**, compared with IPv4's 32 bits, producing an extremely large address space (described in the lesson as approximately **340 undecillion** possible addresses).

IPv6 addresses are usually written in **hexadecimal**, with groups separated by colons. One full example given by the lesson is:

```text
fe80:0000:0000:0000:5d18:0652:cffd:8f52
```

There are eight 16-bit groups, each representing two octets, for a total of 128 bits or 16 bytes. The hexadecimal display makes a very long binary address easier to read and write. IPv6 also allows shortened notation using colons and double-colon compression as seen in the lesson's display example.

DNS is particularly useful with IPv6 because remembering a long address is difficult; users can refer to a name while DNS returns the address.

### IPv6 network prefix and host portion

The lesson explains a common IPv6 arrangement in which:

- The first **64 bits** represent the network prefix.
- The last **64 bits** identify the host/interface within that prefix.
- A **`/64`** is described as the usual default subnet prefix length.

The lesson notes that IPv6's much larger address space changes how subnetting is approached; the examples emphasize the common /64 split rather than detailed subnet arithmetic.

## 9. Assigning IP Addresses — CompTIA A+ 220-1201 (2.6)

### Core IPv4 configuration parameters

A basic IPv4 configuration normally includes:

1. **IP address** — identifies the device's address on the IP network; example `192.168.1.165`.
2. **Subnet mask** — indicates which portion of the configuration identifies the local subnet; example `255.255.255.0`.
3. **Default gateway** — the local router address used when communicating outside the local subnet; example `192.168.1.1`.

The subnet and IP address together determine the local IP subnet. The lesson notes that a subnet mask is not ordinarily sent to a device as an independently discoverable value, so a manual configuration should use values provided by the network administrator.

Other parameters may include DNS servers, NTP servers, VoIP servers, and additional IP configuration options.

### Static and dynamic addressing

A **static IP address** is one that is intended to remain the same. It can be typed manually into a device or provided consistently through a DHCP reservation. Manual configuration requires accuracy: an incorrect address, subnet mask, or gateway can prevent normal communication.

Manual static addressing can be cumbersome to administer across many devices. If the gateway or DNS server address changes, each manually configured device may need to be updated individually. Centralized DHCP reservations reduce this work.

A **dynamic IP address** is allocated from a DHCP pool and leased for a period of time. The address may change as leases expire or devices reconnect, depending on the DHCP configuration.

### APIPA and diagnosing DHCP failure

If a DHCP client cannot contact a DHCP server, it may assign itself an APIPA link-local address in the `169.254.x.x` range. That generally supports only local-link communication, not normal routing outside the subnet. An APIPA address is therefore a troubleshooting clue: inspect whether the client can reach the network and whether the DHCP service is available.

The client checks a randomly selected address using ARP before using it. If no other host responds as already using the address, the client assumes it can use it.

### DHCP reservations for infrastructure

Switches, routers, printers, and servers may require a stable IP address. An administrator can manually configure a static address directly on each device, but the lesson favors DHCP reservations as a more centrally manageable method. A reservation maps a device's MAC address to an IP address; the device remains configured for DHCP but receives the same address on subsequent requests.

## 10. Internet Connection Types — CompTIA A+ 220-1201 (2.7)

### Satellite

Satellite internet can provide connectivity in remote places where terrestrial services are unavailable. The lesson gives a typical example of **100 Mbps download and 5 Mbps upload**, while noting that satellite service can cost more than terrestrial connectivity.

A traditional satellite connection has high latency because the signal travels from Earth to a satellite and back. The lesson describes roughly a quarter-second in each direction, or about half a second for the round trip. Newer low-Earth-orbit services are closer to Earth; the lesson says Starlink advertises approximately **25–60 ms** latency.

Satellite service also requires an unobstructed line of sight. Heavy storms can disrupt the signal; this is known as **rain fade**.

### Fiber

Fiber uses light rather than electrical signaling over copper and can carry large amounts of data over long distances. It is well suited to high-capacity wide-area and metropolitan links, including SONET rings or multi-wavelength fiber connections. Fiber and its equipment can cost more to install and repair than copper, but fiber supports high throughput and distance. Fiber can reach homes directly, with an ONT converting the incoming signal for local equipment.

### Cable broadband

Cable internet uses coaxial cable originally associated with cable television. Multiple frequency ranges can carry different services over the same medium, which is why the lesson describes the technology as **broadband**.

The standard is **DOCSIS (Data Over Cable Service Interface Specification)**. The lesson describes service ranges from approximately **50 Mbps to 1 Gbps and higher**, depending on the network and specification. Cable infrastructure may carry internet, television, and voice.

### DSL/ADSL

**DSL (Digital Subscriber Line)** adds digital data to telephone copper wiring. **ADSL** is asymmetric: download speed is normally higher than upload speed. The lesson gives **200 Mbps down / 20 Mbps up** as an example and notes that rates decline as distance from the telephone-company central office increases. It describes a distance of around **10,000 feet** as an important practical limit.

### Cellular, tethering, and mobile hotspot

Cellular internet uses the same infrastructure as mobile phone service, with a geographical area divided into cells served by antennas.

- **Tethering:** a phone provides its internet connection to one connected device.
- **Mobile hotspot:** the phone shares internet access with multiple devices simultaneously.

Availability and cost may depend on the mobile carrier and plan; the lesson recommends checking with the carrier for supported service and any additional charges.

### WISP — Wireless Internet Service Provider

A **WISP** provides internet connectivity over a wireless link, useful in remote locations where cable or telephone infrastructure is not practical. The customer commonly needs an outdoor antenna to access the provider's network.

The underlying service may use a mesh 802.11 network, a 5G home-internet connection, or another proprietary wireless method. The lesson gives a broad possible speed range of **10 to 1,000 Mbps**, depending on the service.

## 11. Network Types — CompTIA A+ 220-1201 (2.7)

Network types are often categorized by size, distance, purpose, and where the devices are located.

### LAN — Local Area Network

A **LAN** connects devices in a local area, such as a floor, building, or group of nearby buildings. Ethernet and local 802.11 Wi-Fi networks are common examples. LANs usually offer high throughput compared with long-distance connections.

### WAN — Wide Area Network

A **WAN** connects distant locations, potentially across cities, states, or countries. It can use different technologies, including point-to-point serial connections, **MPLS (Multiprotocol Label Switching)**, terrestrial links, or satellite links. WANs commonly have different performance characteristics and more latency than local networks because of the distance and technologies involved.

- **Terrestrial WAN:** uses communication facilities on Earth.
- **Non-terrestrial WAN:** may use satellite communication.

### PAN — Personal Area Network

A **PAN (Personal Area Network)** connects devices close to an individual. Technologies mentioned include Bluetooth, infrared, and NFC. Examples include a Bluetooth headset, phone-to-car audio/hands-free integration, or devices that exchange health/workout information with a smartphone.

### MAN — Metropolitan Area Network

A **MAN (Metropolitan Area Network)** serves a city-sized geographical area. Organizations with multiple locations around one city may use a MAN to connect them. Traditionally, MANs could use proprietary technologies; **Metro Ethernet** is a standardized Ethernet-based approach discussed in the lesson. A city or local government may also deploy its own fiber infrastructure to create a metropolitan network.

### SAN — Storage Area Network

A **SAN (Storage Area Network)** provides high-speed network access to centralized storage. Servers access storage over a dedicated or isolated high-performance network, which can be useful for transferring large data volumes. The lesson describes the storage as appearing much like a local storage device and highlights **block-level access**, which can allow a small portion of a large file to be changed efficiently. SANs commonly use high-speed connections to the rest of the infrastructure.

### WLAN — Wireless Local Area Network

A **WLAN (Wireless LAN)** is a local area network using wireless technology, commonly 802.11. Users can move around an area while remaining connected to network resources. Additional access points can extend coverage through multiple rooms or buildings on a campus.

## 12. An Overview of Memory — CompTIA A+ 220-1201 (3.3)

### What RAM does

**RAM (Random Access Memory)** is temporary, high-speed storage used while the computer runs applications and processes data. Programs and data are loaded from long-term storage into RAM so that the CPU can work with them. Results may later be saved back to a hard drive or SSD.

RAM is **volatile**: when the computer loses power, its contents are lost. It should not be confused with a hard drive or SSD, which are used for long-term, non-volatile storage.

Memory technology and speed affect overall system performance. However, memory modules are not universally interchangeable. The motherboard and memory must be compatible, so check the system or motherboard documentation before upgrading or moving memory between computers.

### DIMM and SO-DIMM

A **DIMM (Dual Inline Memory Module)** is a common removable memory module used in desktops and many larger systems. It has electrical contacts on both sides, with distinct contacts on either side. The lesson describes the memory data width as **64 bits**.

The module makes installation and removal easier than working with individual memory chips. To remove a DIMM, release the retaining clips at the sides of the slot and pull the module out. To install one, align it with the slot and push it into place so the retention mechanism secures it.

A **SO-DIMM (Small Outline Dual Inline Memory Module)** is a smaller version used in laptops and other compact/mobile devices. The lesson describes it as roughly half the size of a full-size DIMM. In many laptop designs, a SO-DIMM slides into the slot at an angle and is then pressed down until the side retainers lock it into place.

### DRAM and SDRAM

Memory chips on a DIMM use **DRAM (Dynamic Random Access Memory)**. RAM is called random access because the system can address a particular location in memory directly rather than progressing sequentially through the medium as it would with tape.

A common form is **SDRAM (Synchronous Dynamic Random Access Memory)**. It is synchronized to a shared clock, which helps the CPU and memory coordinate data movement at a consistent rate.

### Single Data Rate and Double Data Rate

Older memory technologies transferred data once per clock cycle. **DDR (Double Data Rate)** memory transfers data on both the rising and falling portions of the clock cycle, allowing more data to be transferred over the same clock period compared with a single-data-rate approach.

The lesson discusses these DDR generations:

- **DDR3** improved on earlier generations, including capacity and speed.
- **DDR4** increased performance over DDR3.
- **DDR5** increased transfer speed further compared with DDR4.

DDR generations are **not backward-compatible** with one another. A motherboard designed for DDR3 cannot use a DDR4 or DDR5 module, and newer modules cannot simply replace older generations. Memory modules have physical key notches that align with the corresponding slot on the motherboard, preventing an incompatible generation from being installed in the wrong slot. Always confirm the supported generation and specifications for a motherboard before upgrading.

## 13. Storage Devices — CompTIA A+ 220-1201 (3.4)

RAM loses its contents when power is removed, so systems also require non-volatile storage to retain files, applications, and data. The lesson covers hard disk drives, solid-state drives, PCI Express storage, NVMe, SAS, mSATA, M.2, flash memory, and optical media.

### Hard disk drive (HDD)

A **hard disk drive (HDD)** stores data magnetically on rapidly spinning platters. It is a random-access storage device: the drive can seek to a location rather than reading the entire medium sequentially.

Important mechanical components include:

- **Platters:** spinning disks on which data is stored.
- **Spindle:** rotates the platters.
- **Actuator/actuator arm:** moves the read/write assembly into position.
- **Read/write head:** reads data from and writes data to the platter surface.

HDDs contain moving mechanical parts, so a mechanical component can fail. The drive's interior must remain clean; opening the top exposes sensitive components to dust and should not be done casually.

#### Rotational speed and latency

HDD specifications may list rotational speeds such as **5,400, 7,200, 10,000, or 15,000 RPM** (revolutions per minute). After a head reaches the required track, the drive may need to wait for the platter to rotate the desired data underneath the head. Higher spindle speed generally reduces this rotational wait, so a 15,000 RPM drive can provide lower rotational latency than a 5,400 RPM drive.

A drive may contain multiple platters and read/write heads that access the surfaces. The lesson identifies common physical sizes:

- **3.5-inch** drives, commonly used in desktop systems.
- **2.5-inch** drives, commonly used in laptops/mobile systems and some other devices.
- Small solid-state form factors with a width around **22 mm**, used in modern compact systems.

### Solid-state drive (SSD)

An **SSD (Solid-State Drive)** stores data in non-volatile memory and has no moving mechanical parts. Compared with traditional HDDs, SSDs can read and write information much faster, improving overall system throughput when a hard drive is replaced with an SSD.

Early SSDs commonly used a SATA connection. As SSD performance increased, the SATA interface became a bottleneck for some drives.

### SATA and AHCI

**SATA (Serial ATA)** is an interface used for storage devices. The lesson describes SATA Revision 3 as supporting up to **6 Gbit/s**. The related **AHCI (Advanced Host Controller Interface)** standard is used for communication between the storage controller and memory/system.

For faster storage, some SSDs connect directly to the **PCI Express (PCIe)** bus. The transcript gives approximately **64 Gbit/s per lane** as an example of the higher throughput available through PCIe, contrasting it with SATA's 6 Gbit/s limit.

### NVMe

**NVMe (Non-Volatile Memory Express)** is a storage communication protocol designed to support fast, low-latency non-volatile storage over PCIe. It allows SSDs to use PCIe throughput instead of being constrained by the older SATA/AHCI path.

The lesson describes NVMe in an M.2 interface as providing a theoretical transfer rate of approximately **20 Gbit/s** in the example. Actual throughput depends on the device and the link configuration.

### SAS — Serial Attached SCSI

**SAS (Serial Attached SCSI)** is a serial implementation of SCSI storage communication. The lesson gives an example speed of approximately **22.5 Gbit/s**, compared with the 6 Gbit/s associated with SATA Revision 3.

SAS is useful for arrays of hard drives where greater throughput and enterprise-oriented storage connectivity are needed. SAS drives typically have separate data and power connectors. The connectors are similar in general layout to SATA connectors but are different enough to prevent a SATA drive from being inserted into a SAS-only connector, or vice versa.

### mSATA and M.2

- **mSATA (mini-SATA)** reduced the size of the traditional SATA drive interface. The lesson describes it as a transition between conventional SATA drives and the newer M.2 interface.
- **M.2** is a compact interface widely used for SSDs. The drive plugs directly into a motherboard/system-board connector, usually without separate data and power cables, and can use PCIe-based connectivity where supported.

M.2 sockets and drives can differ in supported protocols and physical **keying**. The transcript names B-key and M-key connections and notes that some drives support both keys. The motherboard documentation must be checked to verify compatibility and supported speed/protocol. The physical keying and small retaining screw make M.2 drives straightforward to install or remove when the drive and slot are compatible.

**Important distinction:** M.2 describes a form factor/interface; the supported bus/protocol depends on the particular slot and drive. Check specifications rather than assuming every M.2 drive supports NVMe.

### Flash storage and EEPROM

Flash drives use non-volatile memory. The lesson identifies **EEPROM (Electrically Erasable Programmable Read-Only Memory)** as the underlying technology used in flash-drive storage. Data remains stored when the drive is disconnected from power.

EEPROM-based storage supports a finite number of writes. A drive may eventually reach a point where it can no longer reliably write new information, even if existing data can still be read. Flash drives are convenient but are not ideal as the only archival/backup medium because they have limited write endurance, are small and easy to lose, and may fail. Keep another backup copy in a separate location.

Types of removable flash media named in the lesson include:

- USB flash drives.
- **CompactFlash (CF)** cards.
- **SD (Secure Digital)** cards.
- **miniSD** and **microSD** cards for smaller devices.
- **xD-Picture Card**, used by some older digital cameras.

### Optical storage

Optical media stores information as microscopic changes/bumps on the disc surface, read or written with a laser. Optical drives are slower than HDDs and SSDs, but can store substantial amounts of information in a compact form and have been used for archival storage.

Formats named in the lesson:

- CD-ROM.
- DVD-ROM.
- Blu-ray.

If an older archive is on optical media and the current computer has no internal optical drive, an external optical drive can be connected through USB to read it.

## 14. BIOS and UEFI — CompTIA A+ 220-1201 (3.5)

### BIOS purpose and POST

The **BIOS (Basic Input/Output System)** is firmware that initializes hardware when a computer starts and prepares the system to load an operating system. It runs before the normal operating system interface appears. It is sometimes called the system BIOS or ROM BIOS, although modern systems generally store the firmware in flash memory rather than literal read-only memory.

The startup diagnostic is the **POST (Power-On Self-Test)**. POST checks basic hardware, including the CPU, installed memory, and peripherals such as the keyboard and mouse. If a core component cannot initialize, the system may display an error. POST generally takes only a few seconds.

After POST, the system proceeds to boot the operating system. A **bootloader** may appear, allowing the user to select an operating system; this indicates that the initial firmware checks have completed and the system is ready to begin loading the chosen OS.

### BIOS firmware storage

The BIOS firmware is stored in flash memory on the motherboard. Some motherboards have a main BIOS chip and a backup BIOS chip so that a backup copy may be available if an update fails or the primary firmware is damaged.

### Legacy BIOS versus UEFI

| Characteristic | Legacy BIOS | UEFI BIOS |
|---|---|---|
| Era/use | Older firmware interface, associated with older hardware and systems | Modern firmware interface used by contemporary systems |
| Interface | Often text-based; navigation is commonly via keyboard | Can provide a graphical interface and mouse support |
| Hardware support | May not support some newer hardware/features | Designed to support modern hardware and features |
| Secure Boot | The lesson says this is not available in legacy BIOS | Supports Secure Boot |
| Standard | Traditional legacy firmware approach | **UEFI** stands for Unified Extensible Firmware Interface; the lesson identifies it as a standard created by Intel |

The same general categories of configuration may appear across UEFI implementations, although their exact menus and available options vary by manufacturer and model.

### Entering BIOS/UEFI setup

A system usually enters firmware setup when a specific key is pressed during startup. Common keys noted in the lesson include **Delete**, **F1**, **F2**, or combinations such as **Ctrl+S** or **Ctrl+Alt+S**. The correct key varies by system and should be checked in the manufacturer's instructions.

BIOS/UEFI configuration can also be accessed in some virtual machines:

- Hyper-V and VMware Workstation on Windows may allow entry into the virtual machine's firmware setup.
- VMware Fusion can be used on macOS.
- The lesson notes that VirtualBox does not support the particular virtual BIOS configuration process demonstrated.
- An online UEFI BIOS simulator can provide a way to explore settings without changing a physical computer.

### Windows Fast Startup and accessing firmware settings

Windows 10 and Windows 11 may use **Fast Startup**, which performs a hybrid/partial shutdown to make later startup faster. That can make it difficult to catch the firmware-entry prompt during a normal startup.

The lesson suggests these methods for reaching the firmware setup path:

- Hold **Shift** while choosing **Restart**.
- Open **Settings → Update and Security → Recovery → Advanced Startup → Restart Now** (the path shown in the lesson's Windows interface).
- Use the Windows `msconfig` system-configuration utility to make temporary startup changes where appropriate.
- If other options are unavailable, the lesson describes interrupting the boot process three times so that the next start enters the recovery/complete-startup path.

### Make BIOS changes carefully

A BIOS change can prevent a machine from booting correctly or make it unstable. Before changing settings:

- Understand the setting and the likely impact.
- Record the original value, such as by writing it down or taking a photo of the screen.
- Keep documentation and a way to restore the previous configuration.
- Make sure a backup/recovery approach is available, especially on a production system.

### Common firmware settings

#### Hardware enable/disable

The BIOS/UEFI firmware initializes and exposes hardware to the operating system. If a hardware device or interface is disabled in firmware, the OS may not detect or be able to use it. USB interfaces are an example: firmware may permit specific USB ports or classes of support to be enabled or disabled.

#### Boot order / boot sequence

The BIOS/UEFI configuration determines which device the system attempts to boot from first, second, third, and so on. Possible devices include SATA drives, an M.2 drive, USB storage, and network boot options. To boot from a USB installation drive, for example, the USB device may need to be moved to the top of the priority list. After the intended device, the firmware can try subsequent entries if no usable operating system is found.

#### USB configuration and security example

BIOS setup may allow an administrator to enable or disable individual USB interfaces and control USB support. USB storage is convenient, but removable devices can also introduce malware or enable data exfiltration.

The lesson cites a historical example from **2008**: the U.S. Department of Defense banned USB flash drives on its systems for **15 months** after a USB drive carrying the **SillyFDC worm** infected a computer and then spread to other systems. The lesson describes administrators disabling USB drives through firmware configuration as part of the response.

#### Cooling and fan control

Computers generate heat, especially at the CPU. Fans remove heat from the CPU and move air through the case. Motherboards commonly have temperature sensors and fan controllers; fans often connect directly to motherboard headers such as `CPU FAN1`.

BIOS/UEFI settings may offer different cooling profiles, such as:

- **Best performance:** favors stronger cooling.
- **Best experience:** reduces fan noise.
- **Full speed:** runs all fans at full speed.

The best choice depends on the environment and requirements. A quiet office may favor a quieter profile, while a data center may prioritize cooling.

#### Temperature monitoring

Firmware often provides a hardware-monitoring screen that reports temperatures without requiring the operating system or third-party software to be running. Sensors may monitor the CPU, memory, and other motherboard components. The lesson shows a CPU temperature of approximately **45°C** as an example.

Firmware temperature monitoring can be useful after installing new hardware or when checking whether cooling is functioning properly.

#### Virtualization support

Hardware virtualization features are commonly implemented in the CPU and must sometimes be enabled in firmware. Enabling them can make virtual machines run more efficiently and improve stability. Available settings depend on the processor.

- **Intel Virtualization Technology (VT)** for supported Intel systems.
- **AMD-V** or AMD virtualization; the lesson's example menu uses **AMD Secure Virtual Machine**.

The demonstrated path is under an Advanced/CPU Setup section. Exact labels depend on the BIOS/UEFI implementation.

#### Secure Boot

**Secure Boot** is a UEFI feature designed to prevent untrusted or modified boot components from running. It uses digital-signature validation and trusted keys/certificates when checking software involved in startup.

The lesson describes Secure Boot as checking:

- The operating-system software/boot components against expected trusted signatures.
- The bootloader's digital signature against a trusted certificate.
- The manufacturer/public-key relationship for a BIOS firmware update, preventing an update with an invalid or untrusted signature from overwriting the firmware.

If the signature cannot be validated, Secure Boot can prevent the relevant boot component or firmware update from proceeding. This can affect older operating systems that lack an accepted signature. An administrator may need to disable Secure Boot to run certain older software, then re-enable it when returning to a supported modern OS. Secure Boot options and key management are typically in the firmware's Security section.

#### Boot password and supervisor/BIOS password

Firmware may provide different password controls:

- **Boot password / user password / power-on password:** prompts for a password before the computer will boot into an operating system.
- **Supervisor password / BIOS password:** restricts access to the firmware setup utility, preventing others from changing configuration settings.

These protect different operations. Losing the boot password can prevent normal startup; losing the supervisor password can prevent firmware configuration changes. The lesson says to consult the motherboard manufacturer for the system-specific reset procedure if a password is lost.

### BIOS configuration storage, CMOS, and reset jumper

The BIOS firmware itself and the configuration settings are stored on the motherboard. Modern firmware and configuration are commonly held in **non-volatile flash memory**. The term **CMOS (Complementary Metal-Oxide Semiconductor)** is still encountered in BIOS discussions because older systems stored configuration settings in volatile memory maintained by a motherboard battery.

The lesson distinguishes that older battery-backed arrangement from modern non-volatile flash configuration: simply removing the battery may not reset settings on a modern board. A supported reset may require physical access to the motherboard and use of a reset jumper.

The example motherboard uses a jumper marked **CLRTC**, described as “Clear Real-Time Clock RAM.” A small plastic jumper containing a metal bridge connects two pins and shorts the circuit according to the board's reset procedure. The exact method varies by motherboard, so the system's manufacturer instructions should be followed rather than improvising a reset.

## 15. HSM and TPM — CompTIA A+ 220-1201 (3.5)

### Why cryptographic keys must be protected

Encryption is used to protect data stored on devices and data transmitted across networks. Encryption algorithms and their standards may be public, but the **key** must remain protected. Knowing how a lock or encryption algorithm operates does not provide access without the key needed to unlock or decrypt the information.

When data is encrypted, the system must be able to obtain the correct key later to decrypt it. Therefore, protecting cryptographic keys is a core part of protecting the data itself.

### TPM — Trusted Platform Module

A **TPM (Trusted Platform Module)** is a standardized hardware security component used to protect cryptographic material associated with a particular system. It may be integrated into the motherboard or installed as a separate module, depending on the computer.

The lesson describes TPM capabilities including:

- A cryptographic processor.
- Random-number generation.
- Generation and protection of cryptographic keys.
- Persistent memory containing keys created during manufacture.
- Additional memory for storing keys and other information.
- Security protections intended to prevent unauthorized access to private keys.

The TPM's identity and keys are tied to the individual hardware platform. This helps the computer protect keys in a way that is not as easy to copy to another computer.

### TPM, full-disk encryption, and root of trust

A TPM can be used with **BitLocker** or other full-disk encryption technologies. It helps protect the key material needed to access encrypted data. Removing an encrypted storage drive and placing it in another computer should not, by itself, grant access to the protected files; the required decryption key is protected in association with the original system and its TPM.

The lesson describes the TPM as a **root of trust** because it provides a hardware-associated identity that can help establish confidence in the device. The TPM can also support remote checks that help determine whether a system is the expected device and whether relevant aspects of its state have changed.

The lesson identifies firmware controls for TPM under a Security menu and references **TCG (Trusted Computing Group)**, the organization associated with TPM standards. Depending on the firmware, settings may allow an administrator to enable/disable TPM functionality or clear stored TPM data. Clearing TPM data can affect functions that depend on its keys, so this should only be done with a clear understanding of the consequences and the required recovery material.

### HSM — Hardware Security Module

An **HSM (Hardware Security Module)** is a security system used to protect and manage cryptographic keys at a larger scale. While a TPM is generally associated with one computer, an HSM is commonly used to serve multiple systems across a data center or organization.

HSM uses described in the lesson include:

- Centralized, protected storage or backup of keys used by multiple systems.
- Protecting web-server keys and certificate-authority keys.
- Personal/lightweight HSM devices that can securely hold personal keys and move between computers, including devices used to protect cryptocurrency keys.
- Performing cryptographic work in hardware, which can offload encryption/decryption tasks from application servers.

In a data center, an HSM may be a high-end appliance or a server equipped with specialized cryptographic hardware. It may both protect key material and accelerate cryptographic operations.

### TPM compared with HSM

| Characteristic | TPM | HSM |
|---|---|---|
| Typical scope | One computer/device | Multiple systems or an organization-wide environment |
| Common placement | Often built into or attached to a motherboard | Often a dedicated or specialized appliance/server; personal portable forms also exist |
| Main emphasis | Protecting keys and establishing trust for the individual platform | Centralized protection/management of keys and potentially accelerating cryptographic operations |
| Examples from the lesson | BitLocker or other local full-disk encryption; system identity/root of trust | Web-server keys, certificate-authority keys, central key management, cryptocurrency key protection |

## 16. CPU Features — CompTIA A+ 220-1201 (3.5)

### 32-bit versus 64-bit architecture

A CPU's bitness relates to the width of information it can process and the address space it can reference. A 32-bit address space contains up to **2³²** possible address values, while a 64-bit address space contains up to **2⁶⁴** possible values. The lesson uses this to illustrate why modern 64-bit systems can support a much larger address space than 32-bit systems.

The lesson describes a 32-bit processor as able to reference approximately **4 GB** of memory and contrasts that with the vastly larger theoretical address space of a 64-bit processor. Actual usable memory depends on the CPU, operating system, motherboard, and platform implementation; the theoretical address-space size should not be confused with the amount of RAM physically installed or practically supported.

Software compatibility also matters:

- A **32-bit operating system** needs drivers built for a 32-bit operating system and cannot run programs compiled only for 64-bit systems.
- A **64-bit operating system** needs compatible 64-bit drivers, but can commonly run many 32-bit applications.
- In Windows, the lesson identifies `Program Files (x86)` as the typical location for 32-bit applications and `Program Files` as the typical location for 64-bit applications.

For Intel-compatible architecture terminology, the lesson uses:

- **x86:** commonly used for 32-bit processors/architecture.
- **x64:** commonly used for 64-bit processors/architecture.

### ARM architecture

**ARM** is an architecture developed by ARM Limited and licensed to manufacturers. The lesson expands ARM as **Advanced RISC Machine**. ARM processors are described as power-efficient, producing less heat and using less power while providing strong performance.

ARM processors are widely used in mobile phones and are increasingly found in desktop and laptop computers. The lesson's system-information example is a 64-bit operating system running on an ARM-based processor.

### CPU cores and cache

A CPU package may contain multiple **processor cores**, such as an 8-core or 16-core processor. Multiple cores allow a CPU to execute multiple instruction streams in parallel, increasing the amount of work the system can handle at the same time.

The lesson notes that each core commonly has its own CPU execution resources and cache memory. **Cache** is high-speed memory associated with the processor core and helps keep frequently needed data/instructions close to the CPU, reducing delays compared with repeatedly retrieving them from slower memory.

## 17. Troubleshooting Networks — CompTIA A+ 220-1201 (5.5)

Network troubleshooting is a process of establishing what works, isolating where communication fails, and collecting evidence rather than assuming every slow application is a network problem. Problems can originate in cabling, local configuration, wireless interference, network devices, servers, applications, or authentication.

### Start with the physical link

For a wired Ethernet connection, check the **link light** at the network interface. A link light indicates that a physical connection has been established with the equipment at the other end. If there is no light, the system may not have a working physical link; check cable seating, the cable itself, the connector, and the switch/interface.

### Ping tests in a useful order

The lesson recommends progressing from the local system outward:

1. **Ping loopback:** test `127.0.0.1`. This checks whether the local operating system's IP stack is functioning; it does not test the physical network cable.
2. **Ping the local IP address:** test the address assigned to the computer by DHCP or configured manually. This checks aspects of the local interface/IP configuration.
3. **Ping the default gateway:** find the gateway address in the computer's IP configuration and ping it. This checks whether the computer can communicate with the local router/next hop.
4. **Ping a remote IP address:** test a destination outside the local subnet. The lesson mentions well-known public resolver addresses by the shorthand “Quad 8,” “Quad 9,” and “Quad 1” as possible examples.

This progression helps isolate the likely boundary of the problem. If loopback works but the gateway does not, the problem is likely closer to the local link or local network. If the gateway responds but a remote destination does not, investigate routing, external connectivity, and any relevant filtering.

### Wireless connectivity and interference

Intermittent wireless connectivity can result from poor signal strength, an unsuitable channel, interference, or multipath effects.

Possible troubleshooting actions from the lesson:

- Move closer to the access point to increase received signal strength.
- Try a different Wi-Fi channel or frequency range.
- Allow an access point to select a less-interfered-with channel automatically, or set the channel manually to test alternatives.
- Check whether the AP or client supports a different or external antenna.
- Move the access point to a more central location to improve coverage.
- Consider whether multiple reflected signals are arriving after bouncing off nearby surfaces.

**Multipath interference** occurs when multiple copies of a wireless signal arrive along different paths because the signal reflects off objects or surfaces. Excessive multipath can degrade wireless communication.

Potential interference sources include nearby Wi-Fi networks, fluorescent lights, microwave ovens, cordless telephones, and other high-power sources. In a multi-tenant building, some interference sources may be outside the administrator's control.

### Slow network versus slow computer/application

A user reporting “the network is slow” does not prove that the network is the cause. Other possibilities include:

- High CPU or memory use on the local computer.
- A slow or overloaded application server.
- A database server problem.
- A network link with high utilization, errors, or insufficient throughput.
- Filtering, firewall rules, or access-control lists (ACLs) that affect the traffic.

Useful checks include:

- Ping tests and response-time measurements between points.
- An internet speed test to estimate overall transfer performance.
- Tracing the path/hops toward the destination.
- Checking utilization, error counts, and throughput on each network link.
- Reviewing filtering, firewall, and ACL configurations.
- Capturing packets at multiple points to determine whether delay or loss occurs in the network or in the application/server.

A good internet speed-test result makes a major access-link throughput problem less likely, but it does not prove that every internal link or the destination application is healthy. Packet captures provide detailed evidence of traffic behavior and can help distinguish network delay from application processing time.

### “Limited or no connectivity” and “No internet access”

When Windows reports limited connectivity or no internet access, start by checking the local IP configuration.

- If the system has a valid assigned IP address, test the local gateway and then a remote IP address beyond the gateway.
- If the system has an APIPA address in the `169.254.x.x` range, it may have failed to communicate with DHCP. That address supports local-link communication but does not allow normal routing outside the subnet.
- Continue testing farther through the network until you find the point at which communication fails, then focus troubleshooting there.

### Jitter and real-time applications

**Jitter** measures variation in the timing between arriving data packets/frames. Real-time voice and video traffic needs data to arrive at fairly regular intervals. If the arrival spacing varies significantly, jitter increases.

A stream with low jitter has a relatively steady flow of data. Congestion or errors can create bursts of data followed by gaps. This can result in frozen video, choppy audio, or an unstable voice-over-IP (VoIP) call. Real-time applications are sensitive to delays because missing audio/video cannot simply be replayed at the moment it was needed.

Troubleshooting can include speed tests, checking whether the link has enough throughput, examining network traffic with packet captures, and assessing whether aging routers or switches can handle the demands of modern applications. In some cases, equipment upgrades may be appropriate.

### Port flapping

**Port flapping** occurs when an Ethernet interface repeatedly changes between a link-up and link-down state. The link light appears, disappears, and returns repeatedly.

A common cause is a physical connection problem, such as a damaged cable or connector. Troubleshooting steps include:

1. Replace the patch cable or repair/replace the connector.
2. Move the cable to another switch port to determine whether the problem follows the cable or stays with the original port.
3. If the issue follows the cable, replace the affected cable run. A short patch cable may be easy to replace; a cable spanning a building may require a cabling crew.
4. If the problem remains associated with a particular switch port, investigate the switch interface or related hardware.

### Latency

**Latency** is the delay between a request and its response. Some latency is expected because data must travel to another device, be received and processed, and then receive a response. Latency may be measured in microseconds, seconds, or longer periods depending on the situation and type of system.

To locate latency, compare response times at different hops. Multiple measurements or packet captures from different locations can help estimate the overall delay across the network and distinguish network latency from time added by the application itself.

### Signal-to-noise ratio (SNR)

**SNR (Signal-to-Noise Ratio)** compares the desired wireless signal with background noise/interference. A stronger signal and lower noise produces a higher, more favorable SNR. A signal level close to the noise level—for example, roughly a one-to-one relationship—usually indicates a poor wireless environment and can lead to a poor user experience.

Operating-system or wireless diagnostic tools may display SNR measurements or graphs over time. The measurement can show the impact of interference even when the exact source of noise is unknown.

### Authentication and authorization failures

Not all access problems are caused by the physical network or an application fault. A user may lack the required permissions or need to authenticate again.

Possible situations include:

- The user needs to provide a username, password, or another authentication factor.
- A previous authentication session has timed out and must be refreshed.
- A background service uses stored credentials; because it runs without direct interaction, the user may not see an obvious error when those credentials fail.

A packet capture may show a request followed immediately by a permission-denied response. That is evidence that the connection reached a responding service and that the issue may be authentication/authorization rather than basic connectivity.

### Intermittent connectivity

Intermittent issues occur only sometimes, making them harder to reproduce. Troubleshooting is most effective while the failure is actually happening. If the issue occurs at particular times of day or under particular conditions, use monitoring to capture the conditions and evidence during that period.

Approaches mentioned in the lesson include:

- Run a continuous or repeated ping (the example sends one every second) to track connectivity and response times over time.
- Run a traceroute to a known destination.
- Run speed tests periodically to identify performance changes.
- Keep notes about timing, destinations, observed symptoms, and changes in performance.
- If the issue involves a third-party provider, share evidence and work with that provider to identify the failing segment.
- Review the relevant **SLA (Service Level Agreement)** for the provider's uptime/availability expectations and support response times.

## 18. Additional Clarifications and Source Notes

- The port numbers, Wi-Fi generation labels, PoE figures, internet speed examples, and other numeric values above are retained from the supplied lesson transcript. Real-world options and performance depend on device capabilities, configuration, region, and service-provider plans.
- The lesson discusses DNS commonly using UDP 53, but it does not explore every DNS transport scenario. The port table therefore reflects the lesson's main association rather than an exhaustive DNS specification.
- The transcript names LDAP and LDAPS but only specifies TCP 389 for LDAP. No LDAPS port is added to the common-port table because the lesson does not provide one.
- The transcript shows an SOA DNS record in a configuration example but does not explain it in detail; no expanded SOA definition is invented here.
- The transcript uses the phrase “Security Information and Event Manager” for SIEM; the commonly used expansion is “Security Information and Event Management.”
- The transcript's theoretical CPU address-space figures are illustrative. The memory a particular computer can use is limited by its hardware and software implementation.
