# Important Topics - A+ Cybersecurity Foundations

## 1. Operating System Fundamentals

An operating system manages hardware and provides the environment for applications, processes, memory, files, devices, users, and system resources. It enforces permissions, runs security controls, manages network connections, and records system activity.

Compromised systems may have unauthorised file access, processes, configuration changes, persistence mechanisms, elevated privileges, or disabled security protections.

### Filesystems

| Filesystem | Relevance |
|---|---|
| NTFS | Windows filesystem supporting permissions and security features |
| FAT32 | Widely compatible but lacks NTFS permissions |
| exFAT | Removable storage and large-file compatibility |
| ext4 | Common Linux filesystem |
| APFS | Apple's modern filesystem |

A file extension indicates a possible file type but does not prove safety. Processes are running program instances, while services run in the background. Malware may use startup mechanisms or services to maintain persistence.

Windows security and investigation tools include Task Manager, System Information, Resource Monitor, Registry Editor, Windows Defender Firewall, Local Users and Groups, and Group Policy.

## 2. Authentication and Access Control

Authentication verifies identity, authorisation determines permitted actions, and accounting records relevant activity. Together these form AAA.

Use least privilege: users and processes should receive only the permissions required for legitimate tasks. Standard accounts are for routine work; administrator accounts perform privileged operations.

NTFS access control lists specify file and folder permissions such as read, write, execute, modify, and full control. Explicit permissions are assigned directly, while inherited permissions come from a parent object.

Windows User Account Control requests approval or credentials before elevated operations. Multifactor authentication combines different factors: knowledge, possession, and biometric characteristics.

SSO allows one authentication to access multiple systems. IAM manages identities and access centrally. Zero Trust does not automatically trust a user or device because it is on an internal network. Just-in-Time access grants elevated privileges only when needed, and Privileged Access Management protects powerful accounts.

## 3. Malware and Social Engineering

Malware includes trojans, viruses, worms, ransomware, spyware, keyloggers, rootkits, bootkits, fileless malware, cryptominers, adware, PUPs, and stalkerware.

Warning signs include unusual resource use, unknown processes or startup items, unexpected network connections, disabled security software, unauthorised changes, pop-ups, browser changes, inaccessible files, and instability. A warning sign alone does not prove compromise.

Social engineering manipulates people into sharing information or granting access. Phishing uses deceptive messages or websites. Spear phishing is targeted, Business Email Compromise uses impersonation or account compromise for fraud, and pretexting creates a fabricated scenario.

Other concepts include denial of service, on-path attacks, zero-day exploits, password attacks, insider threats, and supply-chain attacks.

SQL injection improperly incorporates untrusted input into database queries. Cross-Site Scripting injects client-side content that executes in another user's browser.

## 4. System Security and Hardening

Patching applies fixes for vulnerabilities or security defects. A complete patching process identifies affected systems, tests updates where appropriate, deploys them, verifies installation, and maintains recovery plans.

Hardening reduces unnecessary functionality and exposure. Examples include disabling unnecessary services, using standard accounts, patching systems, configuring firewalls, restricting administrative privileges, protecting data, and reviewing configurations.

Windows Defender Firewall filters inbound and outbound traffic using rules based on ports, protocols, and other criteria. Endpoint protection on individual devices includes antivirus, EDR, XDR, MDR, and MSSP services.

UEFI initialises the platform, Secure Boot validates authorised boot components, and a TPM provides hardware-backed security capabilities. BitLocker encrypts volumes, while EFS encrypts selected files and folders.

Windows network profiles such as Domain, Private, and Public apply firewall configurations based on the network context. Unsupported systems may require replacement, isolation, or compensating controls.

## 5. Networking Foundations

IP addresses identify network interfaces at the IP layer; MAC addresses identify local-network interfaces. Routers forward packets between networks, switches forward frames locally, access points connect wireless clients, NICs provide connectivity, and firewalls enforce traffic rules.

Private IPv4 ranges are 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16. NAT translates addresses between network contexts. DHCP assigns IP configuration through Discover, Offer, Request, and Acknowledge. A 169.254.0.0/16 APIPA address indicates the lack of normal DHCP configuration and normally provides only local-link connectivity.

DNS resolves names to addresses and stores resource records. A records use IPv4, AAAA records use IPv6, CNAME aliases a name, MX identifies mail servers, and TXT stores text such as verification and email-security data.

SPF identifies authorised mail servers, DKIM validates signed messages, and DMARC defines handling and reporting for domain authentication failures.

TCP provides ordered, reliable transport. UDP is connectionless and does not provide TCP's delivery guarantees. SSH should replace Telnet for remote administration, HTTPS should replace unencrypted HTTP where possible, and RDP and SMB should be restricted.

VLANs separate logical network areas, and segmentation reduces unnecessary communication and limits the impact of compromise. VPNs protect communication across untrusted networks. A client-to-site VPN connects remote users, while a site-to-site VPN connects networks.

Wireless security requires strong authentication and encryption. WPA2 and WPA3 are secure standards; WEP is obsolete. Enterprise wireless commonly uses 802.1X authentication.

Centralised logging uses systems such as Syslog. SIEM platforms collect and analyse events across sources. NTP synchronises clocks so events can be correlated accurately.

## 6. Investigation and Troubleshooting Commands

- ipconfig: displays Windows network configuration; ipconfig /all includes adapter, DHCP, DNS, and MAC information.
- ping: tests basic IP reachability with ICMP Echo.
- tracert: shows route hops toward a destination.
- nslookup: queries DNS records.
- netstat -ano: shows connections, listening ports, and process identifiers.
- tasklist: lists running Windows processes.
- systeminfo: displays detailed system and operating-system configuration.
- whoami /groups: identifies the current user and group memberships.
- sfc /scannow: checks protected Windows system files.
- chkdsk C:: checks and may repair certain volume or filesystem problems.
- dig: queries DNS information on Linux, macOS, or systems where it is installed.

Administrative commands can change configuration or destroy data. Understand a command, inspect its documentation, confirm privileges, and prefer read-only investigation before making changes.

## 7. Data Protection and Incident Handling

The CIA triad is Confidentiality, Integrity, and Availability.

Encryption protects stored data and selected files, but it does not replace access controls or prevent compromise of an already authenticated session.

Backups must be frequent enough, protected, isolated where appropriate, tested, and tied to recovery priorities.

Incident handling generally follows: identify, contain, investigate, eradicate, recover, and review. Avoid unnecessary cleanup that could destroy evidence during a serious incident.

Removable media can introduce malware or expose data. Use approved scanning procedures, isolate suspicious devices, and follow organisational reporting procedures.

## 8. Hardware and Virtualisation Security

Firmware operates before the operating system and participates in startup. Firmware updates should come from trusted sources.

Virtual machines are useful for isolated labs but share risks through network settings, shared folders, clipboard integration, mounted devices, and hypervisor configuration. Vulnerable systems should remain in authorised, isolated environments.

Deleting files or formatting drives does not guarantee that data is unrecoverable. Secure disposal depends on storage technology and sensitivity.

## 9. Core Distinctions

| Concept A | Concept B | Key distinction |
|---|---|---|
| Authentication | Authorisation | Identity verification differs from permitted actions |
| Administrator | Standard account | Administrative privileges increase compromise impact |
| Process | Service | A process is running program code; a service is a background component |
| Antivirus | EDR | Antivirus focuses on malware; EDR adds behavioural detection and response |
| IP address | MAC address | IP identifies network-layer communication; MAC identifies local-link delivery |
| Switch | Router | Switches forward frames locally; routers forward packets between networks |
| DNS | DHCP | DNS resolves names; DHCP assigns network configuration |
| Firewall | Antivirus | Firewalls control network traffic; antivirus detects malicious software |
| VLAN | VPN | VLANs logically separate networks; VPNs protect communication paths |
| BitLocker | EFS | BitLocker protects volumes; EFS protects selected files |
| Vulnerability | Threat | A vulnerability is a weakness; a threat is a potential cause of harm |
| Logging | SIEM | Logging records events; SIEM correlates and analyses events |
| Secure Boot | TPM | Secure Boot validates boot components; TPM provides hardware-backed security |
| Open port | Vulnerable service | An open port is not proof of a vulnerability |

