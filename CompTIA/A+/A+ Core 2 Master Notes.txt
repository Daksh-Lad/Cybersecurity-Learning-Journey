
# CompTIA A+ Core 2 (220-1202) — Master Notes

> **Source note:** These notes are based on the supplied Professor Messer transcript. Video titles and CompTIA objective numbers are retained where available. A few transcript-era statements are flagged where terminology, version support, or a technical claim may be inaccurate or time-sensitive.

## 1. Operating Systems Overview — Objective 1.1

An **operating system (OS)** is the software layer that connects a computer's hardware to the applications and users that need to use it. It coordinates the CPU, memory, storage, input devices, output devices, and other hardware so that applications can run without each application needing to control the hardware directly.

### 1.1 What an operating system does

- **Hardware coordination:** The OS manages communication between the processor, RAM, storage, keyboard, mouse, display, printer, network adapters, and other devices.
- **Memory management:** Applications need RAM while running. The OS allocates memory, tracks which processes are using it, and may use storage-backed virtual memory or paging when physical RAM is insufficient for the current workload.
- **File management:** The OS provides the structures and tools used to create, open, save, copy, move, rename, and delete files and directories. The file system determines how information is organized on a storage volume.
- **Application platform:** Applications are written for particular operating systems, APIs, and processor architectures. A Windows executable cannot generally be run natively on Linux or macOS merely by copying the file over.
- **Input and output:** The OS receives input from devices such as a keyboard, mouse, touchscreen, or microphone and presents output through a display, speakers, printer, or saved file.
- **System utilities:** The OS includes tools for configuration, monitoring, updates, troubleshooting, and maintenance.

An OS lets a user supply information, have the computer process it, and receive a result while coordinating the underlying resources.

### 1.2 Microsoft Windows

Windows is widely deployed in homes, businesses, and enterprises. Its popularity creates a large ecosystem of supported devices, applications, documentation, technicians, and third-party software.

**Advantages**

- Broad industry and technical support.
- A large range of application choices, including business software, entertainment software, and utilities.
- Multiple editions designed for different environments, from home computers to workstations and enterprise networks.
- Broad hardware support, provided that compatible device drivers are available.

**Limitations and security considerations**

- Because Windows is so widely used, it is an attractive target for attackers. Its large user base also means that many cybersecurity professionals and vendors focus on defending it.
- Hardware compatibility depends partly on manufacturers supplying reliable drivers. Driver quality and long-term support can vary.
- Different Windows editions have different features, management capabilities, and licensing requirements.

The Windows desktop typically provides a workspace with application icons, a Start interface, a taskbar or application launcher, status information, and the Recycle Bin. The exact visual layout varies by version and configuration.

### 1.3 Linux

**Linux** is an open-source operating-system kernel used by many Linux distributions. A distribution packages the kernel with system tools, applications, an installer, and other components. Examples differ in purpose: some distributions focus on servers or particular technical tasks, while others are designed for general desktop use.

**Advantages**

- Many distributions can be used without purchasing an OS licence.
- Open-source development allows a large worldwide community to inspect, improve, package, and support the software.
- Linux runs on a wide range of hardware and is heavily used in servers and data centres.
- The user can choose a distribution that suits their tasks and preferences.

**Limitations**

- Very new hardware may not be fully supported by a particular distribution. Finding a suitable driver can take additional work.
- Support is often community-based rather than provided by one single Linux company. Commercial support exists for particular distributions, but it is not universal to Linux as a whole.
- Different distributions can use different tools, package managers, desktop environments, and configuration methods.

A Linux desktop can resemble Windows or macOS, with icons, a taskbar or dock, search controls, and application launchers. Desktop environments are configurable, so the taskbar may be positioned on a side or along the bottom.

### 1.4 Apple macOS

**macOS** is Apple's desktop operating system and is designed to run on Apple hardware. Apple controls both the operating system and the supported hardware platform, which helps the company test the overall system as an integrated product.

**Advantages**

- Known for usability and a polished graphical interface.
- Hardware and software are designed to work together, helping provide a consistent experience.
- Includes security features integrated with the operating system.

**Limitations**

- macOS is not officially intended to be installed on arbitrary non-Apple PCs.
- Apple hardware can have a higher initial cost than some alternatives.
- Windows generally has a larger desktop user base, so some applications, peripherals, and support resources may be more readily available for Windows.

The macOS desktop provides a workspace, a dock or application-launching area, menu controls, icons, and other familiar graphical elements.

### 1.5 Google ChromeOS

**ChromeOS** was created by Google and is based on the Linux kernel, but its design and interface differ from a traditional desktop Linux distribution. The original emphasis was on using the Chrome browser and web applications, with relatively little local overhead.

- ChromeOS hardware is produced by multiple manufacturers, often in laptop-style systems called Chromebooks.
- Many applications run in a browser or rely on cloud services. Consequently, reliable network connectivity can be important.
- Offline support varies by application. A loss of connectivity can prevent access to cloud-dependent applications or data, but it does not mean every ChromeOS function becomes unusable.

### 1.6 Apple iOS and iPadOS

**iOS** is Apple's mobile operating system for iPhone. **iPadOS** is the related operating system for iPad, with features tailored to larger screens, multitasking, keyboard use, and external displays.

The transcript describes iPadOS features such as Safari in a desktop-style browsing mode, keyboard support, multitasking, and the ability to work with additional displays. Apple's device and OS ecosystem is closed-source in contrast to open-source Linux and Android components.

Apple application development for iOS, iPadOS, and macOS uses Apple's software development tools and SDKs. Apps distributed through Apple's App Store are subject to Apple's review and approval process.

### 1.7 Google Android

**Android** is a mobile operating system based on the Linux kernel and maintained through a broader ecosystem involving Google and the Open Handset Alliance. It is used by many manufacturers, so there is a wide variety of devices and hardware configurations.

Developers can build Android applications using the Android SDK on platforms such as Windows, macOS, and Linux. Applications can be distributed through Google Play and, depending on the device and policies, through other sources.

### 1.8 Updates, end of life, and cross-platform compatibility

- Different OS vendors have different product-support and end-of-life policies. Administrators need to know when a version is supported, when security patches stop, and when migration is required.
- Keeping an OS updated improves reliability and performance and, importantly, delivers security patches for known vulnerabilities.
- Documents, spreadsheets, media, and other data can often move between OSes when they use interoperable file formats.
- Executable applications are different from ordinary data files. A program must be compatible with the target OS and often the CPU architecture as well.
- Web applications are often more portable because they run in a browser, although browser support and network availability still matter.

## 2. File Systems — Objective 1.1

A **file system** defines how an operating system stores, names, locates, reads, and writes files on a partition or volume. During OS installation, storage is partitioned and the partition is formatted with a file system. Formatting establishes the structures the OS uses to organize data.

Some file systems are strongly associated with a particular OS, while others are intended to be portable across devices and operating systems. Cross-platform support can differ between reading and writing and depends on the OS version and installed drivers.

### 2.1 NTFS — New Technology File System

**NTFS** is the standard file system for many Windows installations and is more feature-rich than FAT32.

Features described in the lesson include:

- **Compression:** Files can be stored in a compressed form where supported.
- **File encryption:** NTFS supports features such as Encrypting File System (EFS) on applicable Windows editions.
- **Quotas:** Administrators can manage how much disk space a user consumes.
- **Permissions:** NTFS access control can define which users and groups may read, modify, or otherwise access files and folders.
- **Management features:** NTFS includes functionality suited to general-purpose Windows storage.

Other OSes may be able to read NTFS partitions, and support for writing to NTFS varies. **Transcript caveat:** Do not assume that every modern macOS installation can natively write to NTFS; native support has commonly been read-only, with writing depending on additional software or other arrangements.

### 2.2 ReFS — Resilient File System

**ReFS** is Microsoft's Resilient File System, designed with large-scale and resilient storage in mind, including server environments.

- It is designed to support large data sets and storage arrays.
- Its focus includes integrity checking and resilience against data corruption.
- It can integrate with storage resiliency features and redundant storage configurations.
- The transcript describes ReFS as having self-repair capabilities and ongoing integrity checking, reducing the need to use traditional checking tools for some integrity issues.
- ReFS support depends on the Windows edition, version, and deployment scenario; it is not universally available as a normal desktop file system.

**Transcript correction:** One later spoken reference appears as “FeFS”; the intended file system is **ReFS**. Exact capacity and feature support can change by version, so the transcript's specific capacity figures should be treated as version-specific rather than universal.

### 2.3 FAT and FAT32 — File Allocation Table

**FAT** is an older family of file systems that has supported many systems and removable devices. **FAT32** is a later version commonly associated with broad compatibility.

- A FAT32 volume can be up to approximately **2 TB** under the convention discussed in the lesson.
- An individual FAT32 file is limited to **4 GB** (the maximum size is just under 4 GiB in binary units).
- FAT32's broad compatibility is useful, but its file-size limitation and other constraints make it unsuitable for some modern storage needs.

### 2.4 exFAT — Extended File Allocation Table

**exFAT** was designed by Microsoft with flash storage and removable media in mind.

- It supports individual files larger than FAT32's 4 GB maximum.
- It is useful for flash drives and removable storage shared among Windows, macOS, and Linux systems, subject to OS support.
- It offers a practical compatibility option when a removable drive must carry large files between systems.

### 2.5 ext4 — Fourth Extended File System

**ext4** is a common Linux file system and is also used in some Android storage configurations.

It is one iteration of the extended file-system family and is associated with Linux environments. Actual Android storage arrangements can vary by device and version.

### 2.6 XFS

**XFS** is a high-performance journaling file system used in Linux environments, particularly for large files and large storage systems.

- It is suited to large data workloads and high-throughput environments.
- **Journaling** records planned file-system changes so the file system can recover more reliably after an interruption.
- The transcript highlights low fragmentation and good performance for large amounts of data, including on spinning hard drives.

### 2.7 APFS — Apple File System

**APFS** is Apple's file system for modern macOS, iOS, and iPadOS storage. It was designed with flash and solid-state storage in mind.

Features described in the lesson include:

- Encryption support.
- Snapshots that can make saving and restoring a point-in-time file-system state more efficient.
- Improved data-integrity features.
- Optimization for solid-state drives (SSDs).

**Transcript correction:** The transcript associates APFS with macOS 10.12.4. APFS became the standard file system with macOS High Sierra (10.13); treat the spoken version number as a likely transcription or factual error.

## 3. Installing Operating Systems — Objective 1.2

An OS installation requires a way to start an installer even when the computer does not yet have a functioning OS. Installers therefore boot from removable media, network services, an existing partition, or an image.

### 3.1 Boot and installation sources

#### Bootable USB drive

A bootable USB flash drive contains installation files and boot structures prepared with suitable software. The computer's firmware must support USB booting, and the USB device must be selected in the boot process.

#### PXE network boot

**PXE (Preboot Execution Environment)** allows a computer to start an installation or boot environment over the network rather than from local installation media.

- The network adapter and system firmware must support PXE/network boot.
- The device searches the network for an appropriate boot service/server.
- The remote boot environment can present an installer as though it were a locally available boot source.
- PXE is useful when many computers must be installed without physically visiting each one with a USB drive.

The transcript sometimes renders PXE as “pixie”; the correct abbreviation is **PXE**.

#### Internal or external storage

A bootable internal or external hard drive or SSD can contain OS installation files. External or hot-swappable media can be disconnected and reused on another computer.

#### ISO image

An **ISO image** is a disk-image file representing the contents and structure of optical installation media. It can contain the files required for an OS installation and can be mounted or booted by compatible virtualization software or hardware.

ISOs are commonly used with virtual machines and can be copied to suitable media for booting on physical hardware.

#### Internet or cloud-based installation

Some installers start with a small download and then retrieve additional components from the internet. The transcript mentions this approach for some Linux distributions, macOS recovery installation, and Windows installation or update workflows. It depends on a working network connection and availability of the required services.

#### Installation files on a local partition

Installation files may be copied to a partition on the same computer, then booted from that partition to install the OS onto a separate partition. Care is needed to ensure that the target partition is not the one containing the only copy of the installer files.

#### Multi-boot installation

A **multi-boot system** contains more than one operating system on the same physical computer. The boot process lets the user choose which OS to start. This usually requires separate partitions or another supported arrangement for the operating systems.

### 3.2 Installation types and deployment approaches

#### Clean install

A **clean install** removes the existing OS installation from the target partition and installs a fresh copy. Depending on the selected partitions and formatting actions, existing applications, settings, and user data can be lost. Back up required data before starting.

#### In-place upgrade

An **in-place upgrade** updates an existing OS while retaining compatible applications, user files, accounts, and settings. It is helpful when preserving the existing environment is more important than starting from a clean system. Compatibility still needs to be checked, and an upgrade should not be treated as a substitute for a backup.

#### Image deployment / reimaging

An administrator prepares a reference computer with the desired OS, applications, and configuration, then captures it as an image. The image can be deployed to other systems, helping standardize installations across an organization. Imaging may be combined with automation to reduce manual steps.

An image should be built, tested, and maintained so that it reflects the current approved configuration rather than an outdated or vulnerable baseline.

#### Remote network installation

Installation files can be kept on a network server or shared drive so the technician does not need to carry physical installation media to each workstation. This requires suitable network access and boot/install configuration.

#### Recovery partition

Many systems include a hidden **recovery partition** containing recovery tools or installation-related files. It can help restore a system when external media is unavailable. The exact contents and recovery options depend on the manufacturer and OS configuration.

#### Repair installation

A **repair installation** replaces or repairs OS files while aiming to preserve personal files and documents. It may be used when serious OS problems cannot be resolved with ordinary troubleshooting. It is not a guarantee that all applications or configurations will remain unaffected, so backups remain important.

#### Third-party storage or network drivers

The installation environment may not include a driver for a particular storage controller, network adapter, or other device. The installer may provide a way to load third-party drivers so it can access the required storage or network during installation.

### 3.3 Zero-touch deployment

**Zero-touch deployment** automates much or all of an installation and configuration process, minimizing the number of prompts a user must answer. A company can prepare a deployment process containing settings such as domain connection details, email configuration, applications, and organizational policies.

A user may receive a new laptop, power it on, and allow the scripted deployment to configure the computer before it is used for work. Properly built zero-touch deployment supports geographically distributed users and keeps installations consistent.

### 3.4 Disk partitions and volumes

A **partition** is a logical section of a physical storage drive. Partitions can isolate an OS from data, hold recovery files, or provide separate locations for multiple operating systems. Some systems use several partitions even when the user sees only one main drive in File Explorer.

In Windows terminology, a **volume** is a formatted storage unit that the OS can use. The transcript describes a volume as a formatted partition; technically, a volume can be more complex than one partition in some storage arrangements, but this is the useful introductory distinction for the lesson.

Common reasons for multiple partitions include:

- A recovery partition used by system recovery tools.
- Separate partitions for Windows and Linux in a multi-boot configuration.
- Separate storage areas for different types of data.

### 3.5 GPT versus MBR partition styles

#### GPT — GUID Partition Table

**GPT** stands for GUID Partition Table; GUID means Globally Unique Identifier.

- GPT is commonly used with modern systems that boot through **UEFI** firmware.
- The transcript describes up to **128 partitions** on a Windows GPT disk under the standard Windows configuration.
- GPT supports disk sizes far beyond the practical limit of legacy MBR. Exact limits depend on OS, sector size, firmware, and implementation.
- GPT does not use the MBR model of one extended partition containing logical drives.

**Transcript-era figure:** The source gives very large GPT capacity numbers and a Windows partition limit of 256 TB. Such limits are implementation- and version-dependent; do not treat them as universal values for every file system or Windows release.

#### MBR — Master Boot Record

**MBR** is the older partitioning scheme found on legacy systems.

- MBR partitions are limited to approximately **2 TB** per disk/partition in the conventional setup discussed in the lesson.
- MBR supports a maximum of **four primary partitions**.
- A primary partition can be used as a bootable partition in a traditional MBR configuration.
- Only one primary partition can be marked active for the traditional MBR boot process at a time.
- If additional partitions are needed, one primary-partition entry can instead be an **extended partition**, which contains multiple **logical drives**. Logical drives in this arrangement are not bootable in the same way as primary partitions.

### 3.6 UEFI, compatibility mode, and Secure Boot

**UEFI** is the modern firmware interface that replaces traditional legacy BIOS functionality. UEFI supports modern boot methods and works with GPT-based system disks. Some systems offer a legacy BIOS compatibility mode for older operating systems or boot media.

The transcript notes that enabling compatibility mode can disable Secure Boot, depending on the firmware configuration. Secure Boot checks trusted signatures in the boot chain. Not all systems or firmware expose identical options, so verify the actual platform settings before changing them.

### 3.7 Partitioning and formatting cautions

Partition creation, deletion, and formatting can make existing data inaccessible or destroy it. Before changing disk layout:

1. Confirm the physical disk and target partition.
2. Check whether useful data or recovery partitions exist.
3. Back up required files and settings.
4. Confirm the correct partition style and intended file system.
5. Avoid deleting or formatting a partition simply because its purpose is not immediately obvious.

During Windows installation, the installer can show available space and existing partitions, allow creation or removal of partitions, and provide an option to load drivers.

### 3.8 Quick format versus full format

**Quick format** creates new file-system structures without performing the full surface-checking and overwrite process described for a full format. It is fast, but it should not be treated as a secure data-erasure method; residual data may be recoverable using suitable tools until overwritten or otherwise securely erased.

**Full format** takes longer. The transcript describes it as writing zeros across the drive and checking the storage more thoroughly. In modern Windows releases, full-format behaviour includes writing zeros to the volume and checking for bad sectors, but this is not the same as every possible secure-erase process for all SSDs and storage devices.

Windows 10 and Windows 11 commonly present quick format as the default in relevant installation or formatting interfaces. The transcript mentions the `diskpart` utility as one way to perform more advanced disk operations.

## 4. Upgrading Windows — Objective 1.2

### 4.1 Upgrade versus install

An **upgrade** updates an existing Windows installation while preserving compatible applications, user accounts, user data, and settings. This is useful on systems with many user profiles, specialized configurations, or applications that would be time-consuming to reinstall.

A **clean installation** starts fresh and removes the selected existing installation and its associated content. It can eliminate old configuration problems, but it creates a greater need to restore applications and user data from backups.

Neither approach is universally best; choose based on the system's condition, compatibility requirements, data-protection needs, and deployment plan.

Before a clean install:

- Back up user files and any application data that must be retained.
- Record application settings or user preferences that may need to be restored.
- Check the target drive and all existing partitions, including hidden or recovery partitions.
- Confirm the desired OS edition, licence information, partition layout, and installation target.
- Verify that required applications and hardware drivers support the intended OS version.

Partitioning and formatting tools are generally included in OS installation environments, so a third-party partitioning tool is not always necessary.

### 4.2 Hardware and application compatibility

Before upgrading, check the target OS's requirements for:

- CPU/processor compatibility.
- Available RAM.
- Free storage space.
- Firmware and security capabilities.
- Required OS features.
- Application and device-driver compatibility.

The Windows **PC Health Check** application was described in the lesson as a way to evaluate a computer's compatibility with Windows 11. The example in the transcript reports that a system has enough RAM and a supported processor but fails the requirements for **TPM 2.0** and **Secure Boot**.

### 4.3 Windows 11 security and firmware requirements discussed in the lesson

- **TPM 2.0 (Trusted Platform Module):** A hardware or firmware-based security component that provides cryptographic functions and protected key storage. Windows uses TPM capabilities for features such as BitLocker and Windows Hello.
- **UEFI firmware:** Windows 11 requires a supported modern firmware configuration.
- **Secure Boot:** Helps ensure that boot components are signed and trusted before they are allowed to run.
- `tpm.msc` opens the TPM Management console in Windows, where details about TPM status and availability can be viewed.
- The **System Information** utility can be used to inspect **Secure Boot State** under System Summary.

If the hardware lacks required capabilities, a software-only change may not be sufficient to make it compatible.

### 4.4 OS lifecycle and updates

Operating-system vendors publish support timelines. During an OS's supported life, users can receive:

- **Quality updates:** Security fixes, bug fixes, and reliability improvements.
- **Feature updates:** New or changed capabilities, released on a vendor-defined schedule.

The transcript describes support periods that can vary by Windows edition and release, with some versions supported for roughly 18–36 months. Exact support depends on the specific product, edition, release, and servicing policy.

**Windows 10 date from the transcript:** Windows 10 Home and Pro reached their stated end of standard support on **October 14, 2025**. Systems still running an unsupported OS are more exposed because newly discovered vulnerabilities may not receive ordinary security fixes. Extended-support arrangements, where available, have separate eligibility and terms.

The transcript refers to Microsoft's **Modern Lifecycle Policy** for lifecycle information. Administrators should check the applicable vendor lifecycle page for the exact edition and version in use.

## 5. An Overview of Windows Editions — Objective 1.3

The transcript focuses on Windows 10 and Windows 11 because both were included in the exam objectives referenced in the lesson. Windows 10 and Windows 11 share many concepts, but available features and support depend on edition, version, CPU architecture, and licensing.

### 5.1 Windows 10 editions

#### Windows 10 Home

Designed primarily for home and consumer use. The transcript describes integration with a Microsoft account, OneDrive-related features, Windows Defender/Defender Antivirus, and Cortana features available during the Windows 10 era.

Limitations discussed in the lesson include no traditional Active Directory domain join, no BitLocker management feature as provided in Pro, no Group Policy management tools intended for domain administration, and Remote Desktop only as a client rather than as a host.

#### Windows 10 Pro

Designed for professional and business use. Compared with Home, the lesson highlights:

- Joining a Windows domain.
- BitLocker full-volume encryption.
- Hosting Remote Desktop sessions.
- Group Policy and additional business management functions.

#### Windows 10 Pro for Workstations

A higher-end edition aimed at demanding workstation workloads. The transcript describes support for up to four physical CPUs, up to 6 TB of RAM, and ReFS-related functionality. The exact capabilities depend on the particular Windows release and hardware limits.

#### Windows 10 Enterprise

Designed for larger organizations and volume-licensing deployment. Features mentioned include:

- **AppLocker:** Administrative control over which applications may run.
- **BranchCache:** Caches content at remote offices to reduce repeated use of a wide-area network (WAN) connection.
- **User Experience (UX) controls:** Administrative options to standardize or limit aspects of the user interface.
- Centralized management and enterprise features.

### 5.2 Windows 10 memory and feature comparisons in the transcript

The transcript's comparison tables give these maximum-memory figures. Treat them as the lesson's edition/version figures, not a universal limit for every current release or hardware platform.

| Windows 10 edition | Domain join | BitLocker | Remote Desktop host | Group Policy management | Maximum RAM stated in transcript |
|---|---|---|---|---|---:|
| Home, 32-bit | No | No | No | No | 4 GB |
| Home, 64-bit | No | No | No | No | 128 GB |
| Pro, 32-bit | Yes | Yes | Yes | Yes | 4 GB |
| Pro, 64-bit | Yes | Yes | Yes | Yes | 2 TB |
| Pro for Workstations, 32-bit | Yes | Yes | Yes | Yes | 4 GB |
| Pro for Workstations, 64-bit | Yes | Yes | Yes | Yes | 6 TB |
| Enterprise, 32-bit | Yes | Yes | Yes | Yes | 4 GB |
| Enterprise, 64-bit | Yes | Yes | Yes | Yes | 6 TB |

The 4 GB limit for 32-bit Windows reflects the address-space limitations discussed in the lesson. Windows 10 Enterprise and Pro for Workstations are described as supporting higher memory ceilings than Windows 10 Pro.

### 5.3 Windows 11

Windows 11 was released in October 2021. The transcript describes a redesigned user interface, a changed Start menu and taskbar, widgets, integration with Microsoft Teams in the release-era experience, Snap Layouts, improved touch interaction for tablet-style devices, and later Windows Copilot functionality. These are release-era details and can change between updates.

Windows 11 does not have a 32-bit x86 edition; it requires a supported 64-bit processor/platform.

#### Windows 11 Home

Designed for consumer use. The lesson describes Microsoft-account integration and the option of a local account depending on setup context. It has more limited central-management functions than Pro and includes **Device Encryption** on supported hardware/configurations. The transcript contrasts Device Encryption with BitLocker and notes that recovery information may be associated with the user's Microsoft account.

#### Windows 11 Pro

Designed for business and professional use. The lesson highlights:

- Domain join and centralized management.
- BitLocker full-volume encryption.
- Hyper-V virtualization capabilities.
- Remote Desktop as both client and host.
- Group Policy management.

#### Windows 11 Enterprise

Designed for large organizations and enterprise licensing. The lesson describes additional management capabilities, including **Mobile Device Management (MDM)** and **Mobile Application Management (MAM)**, and ReFS functionality in supported scenarios.

### 5.4 Windows 11 memory and feature comparison in the transcript

| Windows 11 edition | Domain join | BitLocker | Remote Desktop host | Group Policy management | Maximum RAM stated in transcript |
|---|---|---|---|---|---:|
| Home, 64-bit | No | No full BitLocker management; Device Encryption may be available | No | No | 128 GB |
| Pro, 64-bit | Yes | Yes | Yes | Yes | 2 TB |
| Enterprise, 64-bit | Yes | Yes | Yes | Yes | 6 TB |

There is no 32-bit Windows 11 version in the comparison. Edition and version details can change; check product documentation when making deployment decisions.

### 5.5 Windows N editions

Windows **N editions**, associated with European-market licensing requirements, omit certain built-in media playback and multimedia technologies. The transcript says these components can be added through the **Media Feature Pack** using the Optional Features interface. Exact installation paths vary by Windows version.

## 6. Windows Features for Enterprise Administration — Objective 1.3

### 6.1 Active Directory Domain Services and centralized management

In a business environment, **Active Directory Domain Services (AD DS)** provides a centralized directory for users, computers, groups, and other network resources. It can support authentication, authorization, and policy-based administration at enterprise scale.

A centralized directory helps administrators manage many devices and accounts consistently. Domain information is replicated between domain controllers so that the directory does not depend on only one physical copy of the data.

### 6.2 Windows domains versus workgroups

- A **Windows domain** uses centralized directory services and administration. User and computer accounts can be managed centrally, and domain policies can be applied to groups of systems.
- A **workgroup** is a more decentralized arrangement. Each computer manages its own local accounts and settings rather than relying on a centralized domain database.

Workgroups are common in small home environments; domains are useful where many users and devices require consistent administration.

### 6.3 Standardized user experience

An organization may restrict desktop customization, language settings, software installation, or other settings so that every workstation behaves consistently. Standardization improves manageability and reduces variation when users move between workstations. Home users usually have greater freedom to personalize backgrounds, colors, fonts, and other settings.

### 6.4 Remote Desktop Protocol (RDP)

**Remote Desktop Protocol (RDP)** allows a user or technician to connect to and interact with a remote Windows desktop.

- The **RDP client** is the application that initiates the remote connection. Clients exist for Windows and other platforms such as macOS, Linux, Android, and iOS.
- The remote computer must run an enabled **Remote Desktop service/host** and permit the connection.
- The transcript describes the host capability as available in Windows Pro and Enterprise but not Home editions of Windows 10 and Windows 11.
- Remote access must be properly secured and restricted; enabling remote access does not automatically make a device safe to expose to untrusted networks.

### 6.5 Memory limits by Windows edition

The transcript distinguishes 32-bit and 64-bit Windows and gives edition-specific RAM ceilings. A 32-bit edition in the lesson's comparison supports a maximum of 4 GB. Windows 11 has no 32-bit edition. The transcript lists up to 128 GB for Home, 2 TB for Pro, and 6 TB for Enterprise on the relevant 64-bit Windows versions. These are version-specific product limits, not guarantees that a particular system can physically accept that amount of RAM.

### 6.6 EFS versus BitLocker

- **EFS (Encrypting File System)** encrypts selected files and folders on an NTFS volume. It is more granular than full-volume encryption and is tied to user encryption credentials/certificates. The lesson warns that resetting or losing relevant credentials without a recovery arrangement can make encrypted data inaccessible.
- **BitLocker** provides full-volume or full-disk encryption. It can protect the OS, files, and other data on a volume if the device or drive is lost or stolen. Removing the drive and attaching it to another computer should not expose the encrypted contents without the required recovery material.
- **BitLocker To Go** extends BitLocker protection to supported removable drives such as USB flash drives.

EFS protects selected data; BitLocker protects the volume at rest. They address related but different needs.

### 6.7 Group Policy

**Group Policy** lets administrators define settings that govern how Windows computers and users behave.

- **Local Group Policy Editor:** `gpedit.msc` can be used to configure local policies on an individual device where available.
- **Group Policy Management Console (GPMC):** `gpmc.msc` is used to manage domain Group Policy in an Active Directory environment.
- Policies may control desktop access, settings, user experience, security options, and other OS behaviour.

The transcript describes policy categories for **Computer Configuration** and **User Configuration**, with Administrative Templates providing configurable settings. For example, a policy can hide or disable desktop items for users.

## 7. Task Manager — Objective 1.4

**Task Manager** gives a real-time view of running applications, processes, services, users, and hardware utilization. It is useful for identifying resource bottlenecks and troubleshooting startup or performance problems.

### 7.1 Opening Task Manager

Ways described in the lesson:

- Press `Ctrl + Alt + Delete`, then select Task Manager.
- Right-click the Windows taskbar and select Task Manager.
- Use `Ctrl + Shift + Esc` to open Task Manager directly.

### 7.2 Services

The **Services** view lists Windows services and lets an administrator start, stop, or restart a service. The separate Services management applet offers additional configuration options. Changing services can affect system functions, so it should be done with a clear understanding of the service's role.

### 7.3 Startup applications

The **Startup** tab lists applications configured to run during startup or sign-in. During troubleshooting, an administrator can disable selected startup applications, restart the system, and test whether the problem remains. Re-enable or test applications in groups to isolate the source of a problem without leaving required software disabled unnecessarily.

The transcript notes that startup-app management formerly existed in System Configuration but is now found in Task Manager on modern Windows versions.

### 7.4 Processes

The **Processes** tab shows foreground applications and background processes. Default columns can include CPU, memory, disk, network, GPU, and other resource use. Columns can be sorted or customized to identify a process consuming disproportionate resources.

### 7.5 Performance

The **Performance** view charts resource use over a recent time window; the transcript describes approximately the last **60 seconds**. Categories may include:

- CPU utilization.
- Memory use.
- Disk activity.
- Network activity and adapter information.
- GPU utilization, where supported.

It helps determine whether slowness is associated with CPU, memory pressure, disk activity, network activity, or another resource.

### 7.6 Users

The **Users** tab shows accounts currently signed in or connected to the device and can show their resource use. In shared or networked environments, other users may connect to resources on a computer even when only one person is physically present. Administrators can disconnect a user when appropriate.

## 8. Microsoft Management Console (MMC) — Objective 1.4

The **Microsoft Management Console** is a framework for building a customized troubleshooting and administration console. Run it with:

```text
mmc.exe
```

MMC initially opens as an empty console. Administrators can add **snap-ins**, which are management utilities displayed inside the console. Use **File → Add/Remove Snap-in** to select tools.

Snap-ins demonstrated or discussed in the lesson include:

- **Computer Management:** A collection of local and remote administration tools.
- **Device Manager:** Inspects hardware devices and driver status.
- **Disk Management:** Views and manages disks, partitions, and volumes.
- **Event Viewer:** Displays event logs for system, application, and security-related activity.
- **Task Scheduler:** Configures scheduled tasks.
- **Performance Monitor:** Tracks performance counters over time.
- Other Windows administrative utilities.

When adding some snap-ins, MMC asks whether to manage the local computer or a different computer on the network. After building a console, save it as an `.msc` console file so it can be reopened with the chosen snap-ins and configuration.

## 9. Additional Windows Tools — Objective 1.4

### 9.1 System Information (`msinfo32.exe`)

**System Information** provides a consolidated read-only view of the computer's configuration.

Major categories include:

- **System Summary:** OS name/version, processor, BIOS/firmware information, boot device, available memory, and other system details.
- **Hardware Resources:** Conflicts or sharing information, Direct Memory Access (DMA), forced hardware, input/output (I/O) resources, Interrupt Requests (IRQs), and memory layout.
- **Components:** Display, sound, network adapter/protocol/Winsock details, storage, disks, and related hardware components.
- **Software Environment:** System drivers, print jobs, services, program groups, running tasks, and related software details.

System Information is useful when troubleshooting an unfamiliar machine because it collects details from multiple areas in one interface. It is primarily an information viewer rather than a tool for changing configuration.

### 9.2 Resource Monitor (`resmon.exe`)

**Resource Monitor** provides detailed, near-real-time information about resource usage. It expands on the views available in Task Manager.

- **CPU:** Processes and services using processor time.
- **Memory:** Memory allocation and usage details.
- **Disk:** Processes using storage and associated disk activity.
- **Network:** Processes and connections using the network.

The overview helps link an individual process to the resource it is consuming.

### 9.3 System Configuration (`msconfig.exe`)

**System Configuration** controls selected startup and diagnostic settings.

- **General:** Choose normal startup, diagnostic startup, or selective startup.
- **Boot:** Select an operating system where multiple installations exist and configure safe boot or other boot options. The transcript mentions disabling the graphical boot display and generating a boot log.
- **Services:** Review services and control how selected services are loaded for troubleshooting.
- **Startup:** On modern Windows versions, this tab directs users to Task Manager for startup-app management.
- **Tools:** Launch other system utilities, such as Event Viewer, Internet Options, Task Manager, and Resource Monitor.

Use configuration changes carefully, because disabling the wrong service or boot item can prevent expected functionality.

### 9.4 Disk Cleanup (`cleanmgr.exe`)

**Disk Cleanup** identifies categories of files that can be removed to free storage space. Categories may include temporary files, temporary internet files, downloaded program files, Recycle Bin contents, Windows error reports, and other cleanup targets.

The interface estimates the space that selected categories will free. Before confirming deletion, inspect the selected categories so required files are not accidentally removed.

### 9.5 Defragmentation and drive optimization

On a traditional spinning hard disk drive (HDD), files can become **fragmented**, meaning their parts are stored in different physical areas. Defragmentation reorganizes fragmented files into more contiguous locations, which can reduce mechanical seek movement and improve access performance.

- Windows offers a graphical drive-optimization interface and a command-line `defrag` utility.
- The lesson shows the utility analysing a drive and displaying an efficiency/fragmentation result before optimization.
- SSDs do not benefit from traditional defragmentation in the same way as HDDs. Windows uses drive-appropriate optimization behaviour for SSDs; do not manually force repeated traditional defragmentation on an SSD as though it were a spinning disk.

Example command structure:

```text
defrag C:
```

The exact supported options depend on the installed Windows version; use `defrag /?` for command help.

### 9.6 Registry Editor (`regedit.exe`)

The **Windows Registry** is a hierarchical database containing configuration settings for Windows, applications, hardware, user profiles, and services. **Registry Editor** (`regedit.exe`) lets authorized users inspect and edit registry keys and values.

Incorrect registry changes can cause application, device, or OS failures. Export or otherwise back up relevant registry keys and make changes only when the intended value and effect are understood. Registry editing is not a routine first step for every troubleshooting problem.


## 10. Windows Command-Line Tools — Objective 1.5

The Windows Command Prompt is useful for administration and troubleshooting. Basic commands generally work with ordinary user permissions, while commands that alter system configuration, manage disks, or make protected changes often require an elevated prompt.

### 10.1 Opening an elevated Command Prompt

Search for `cmd`, then choose **Run as administrator**. The transcript also mentions `Ctrl + Shift + Enter` as a way to launch the selected command with elevated privileges from the search interface. A user must have suitable administrator credentials/rights to perform protected actions.

### 10.2 Getting command help

```text
help
help dir
dir /?
help chkdsk
```

- `help` lists commands available in the Command Prompt.
- `help <command>` displays help for a particular command.
- `<command> /?` is another common way to display usage and options.
- `Ctrl + C` can interrupt certain running console operations or stop displayed output.

### 10.3 Working directories, paths, and folders

A command typically acts on the **current working directory** unless a different path is supplied. The prompt normally displays the current directory.

```text
dir
cd Documents
chdir Documents
cd ..
md Security
mkdir Security
rd "Security 2"
rmdir "Security 2"
```

- `dir` lists files and subdirectories in the current directory or a specified path.
- `cd` and `chdir` change the current directory.
- `cd ..` moves to the parent directory. The two dots represent the directory one level above the current directory.
- `md`/`mkdir` create a directory.
- `rd`/`rmdir` remove a directory; the directory generally must be empty unless additional options are used.
- Pressing `Tab` while typing a path or name can complete it from matching names.

A path such as `C:\Users\Professor\Documents` identifies the C: drive and the folder hierarchy below it. In Windows paths, backslashes separate directory names. `C:` identifies a drive; `C:\` refers to the root of that drive.

### 10.4 Check Disk (`chkdsk`)

**Check Disk** examines a volume's file-system structure and can locate certain logical file-system problems.

```text
chkdsk C:
chkdsk C: /f
chkdsk C: /r
```

- `chkdsk` checks a volume and reports its file-system status.
- `/f` attempts to fix detected file-system errors. It may require administrator access.
- `/r` locates bad sectors and attempts to recover readable information; it includes the checks associated with `/f` and can take much longer.
- If the system volume is in use, Windows may offer to schedule the check for the next restart. At startup, the system performs the scheduled scan/repair before completing the normal boot process.

A `chkdsk /r` operation is more time-consuming because it examines the drive more extensively. Do not interpret a file-system check as a complete physical drive-health guarantee.

### 10.5 Formatting a volume (`format`)

The `format` command initializes a volume with a file system and removes the prior file-system contents as part of that operation.

```text
format K:
```

The transcript states that omitting a file-system parameter defaults to FAT32 in the demonstrated situation. Default behaviour can vary by version, media, and command options, so specify the intended file system explicitly when needed and consult `format /?`.

Formatting is destructive. Confirm the drive letter and target before running the command, and maintain backups of any needed data. Administrator access is normally required.

### 10.6 DiskPart (`diskpart`)

**DiskPart** is an advanced disk/partition management utility. Run it from an elevated Command Prompt. It opens an interactive prompt:

```text
diskpart
help
list disk
list partition
list volume
```

`list disk`, `list partition`, and `list volume` show different views of the storage configuration. The transcript's example includes an optical drive, an NTFS system volume, a hidden recovery partition, and a small system partition. DiskPart can also create, select, format, and modify storage structures, so choosing the wrong disk or partition can destroy data.

### 10.7 Copying files (`copy`)

```text
copy report.txt X:
copy /v report.txt X:
copy /v /y report.txt X:
```

- `copy` copies one or more files from a source to a destination.
- `/v` verifies that new files were written correctly.
- `/y` suppresses confirmation prompts when an existing destination file would be overwritten. This is useful in automation, but it removes an interactive safeguard.
- Without `/y`, Windows may ask whether to overwrite an existing destination file. Review that prompt carefully.

### 10.8 Robust Copy (`robocopy`)

**Robocopy** means robust copy and offers more advanced options than `copy`, including copying directory trees and subdirectories, controlling how much network bandwidth is used, and retrying failed operations.

```text
robocopy /?
robocopy <source> <destination> <file-or-pattern>
```

It is useful for large transfers, repeated copy operations, and copying across unreliable or bandwidth-constrained network links. Its extensive options should be reviewed through `robocopy /?` before use.

### 10.9 Host, OS version, and user identity

```text
hostname
winver
whoami
whoami /all
```

- `hostname` displays the computer's network name. Confirming the hostname before issuing administrative commands helps avoid acting on the wrong machine when multiple command windows are open.
- `winver` opens a dialog with Windows version/build information.
- `whoami` displays the current user identity.
- `whoami /all` provides more detailed identity and security information, including the user's Security Identifier (SID), group membership, group attributes, and privileges.

### 10.10 Group Policy command-line tools

```text
gpupdate
gpupdate /force
gpresult /r
```

- `gpupdate` refreshes applicable Group Policy settings.
- `/force` requests a reapplication of policy settings, including settings that may not otherwise need refreshing.
- `gpresult /r` reports a summary of the policy settings applied to a user or computer.
- A policy update may report that the user must sign out or restart before certain settings can apply. This is relevant to changes such as Folder Redirection.

### 10.11 System File Checker (SFC)

The **System File Checker** checks protected Windows system files for corruption or unexpected modification and can attempt to repair damaged files using valid copies available to Windows.

```text
sfc /scannow
```

Run this command from an elevated Command Prompt when Windows system files may be damaged. The scan can take time; review its result to determine whether corruption was found and whether repairs were completed. Detailed servicing and repair records are available in the Component-Based Servicing log:

```text
%windir%\Logs\CBS\CBS.log
```

### 10.12 Command-line safety

- Check the current host with `hostname` and the current account with `whoami` before making significant changes.
- Check help with `/ ?` (without the space in actual usage: `/?`) instead of guessing command syntax.
- Be especially careful with `format` and `diskpart`; they can cause data loss.
- Run elevated commands only when required and with the correct administrative account.

## 11. Windows Network Command-Line Tools — Objective 1.5

### 11.1 IP configuration (`ipconfig`)

`ipconfig` displays TCP/IP configuration for Windows network adapters. It can show IP addresses, subnet masks, default gateways, and DNS information. The transcript uses the output to identify the configured DNS server and then test connectivity to it.

The lesson demonstrates `ipconfig` and `ipconfig /all`:

```text
ipconfig
ipconfig /all
```

- `ipconfig` gives a concise view of the active IP configuration.
- `/all` provides more detailed adapter configuration, including IP addressing, DHCP, and DNS information.

### 11.2 Ping (`ping`)

`ping` tests IP reachability by sending Internet Control Message Protocol (ICMP) Echo Requests and waiting for replies.

```text
ping 192.168.1.155
ping 9.9.9.9
```

A response suggests that the destination is reachable and replying to ICMP. Failure does not automatically prove the destination is down: a firewall or network policy may block ICMP, or the return path may be unavailable. In the lesson, the DNS server address shown by `ipconfig` is used as the ping target to test connectivity.

### 11.3 Network statistics (`netstat`)

`netstat` reports network connections and related statistics. It is available in Windows and other operating systems.

```text
netstat
netstat -a
netstat -b
netstat -n
```

- `-a` displays active connections and listening ports.
- `-b` identifies the executable involved in a connection where supported; it normally requires an elevated prompt.
- `-n` displays numerical addresses and ports rather than attempting name resolution.

The output can include protocol (such as TCP or UDP), local address/port, foreign/remote address/port, and connection state. State examples may include `ESTABLISHED` and `CLOSE_WAIT`. Opening a browser or another network application can cause additional entries to appear. Use the output to relate applications to network activity, not to assume every connection is malicious.

### 11.4 DNS lookup (`nslookup`)

`nslookup` queries the Domain Name System (DNS) to resolve a name to an address or, where supported, inspect DNS records.

```text
nslookup www.professormesser.com
nslookup 9.9.9.9
```

A normal query uses the configured DNS server unless another server is specified. The response can contain multiple IP addresses for a single fully qualified domain name (FQDN), for example because of load distribution or a content-delivery/network configuration. Reverse-lookups may return a name for an IP address when a corresponding record exists.

### 11.5 Network shares and user information (`net`)

The transcript demonstrates `net view`, `net use`, and `net user` as Windows network administration tools.

```text
net view \\cheyenne1
net use H: \\cheyenne1\Schematics
net user rmckay /domain
```

- `net view \\server` lists shares advertised by the server. Common domain-controller shares can include `NETLOGON` and `SYSVOL`; other shares may be created for departmental files.
- `net use` maps a network share to a drive letter. The example maps `\\cheyenne1\Schematics` to `H:`. The mapped drive can then appear in File Explorer.
- `net user <username> /domain` displays domain user-account information such as account status, password-related dates, logon information, home directory or script details, and group membership, subject to permissions and Windows version.

A mapped drive provides a convenient drive-letter path to a shared network resource. Permissions on the share and underlying file system still govern what the user can do.

Windows can hide a share from ordinary browse lists by appending a dollar sign to its share name, for example `ADMIN$`. This is a visibility convention, not an access-control mechanism: someone who knows the share name may still be able to attempt to access it, subject to authentication and permissions. Computer Management → Shared Folders can list the shares configured on a local computer. In File Explorer's Map Network Drive dialog, a user can choose the drive letter, browse or enter the network path, set the drive to reconnect at sign-in, and in supported cases supply different credentials. A mapped drive can later be disconnected from File Explorer.

### 11.6 Traceroute in Windows (`tracert`)

`tracert` identifies intermediate routers between a source and destination by sending probe packets with increasing Time to Live (TTL) values.

```text
tracert 10.10.30.10
tracert 9.9.9.9
```

In IPv4, TTL functions as a hop limit rather than a human-readable time. Each router reduces the TTL. When the TTL expires, the router commonly returns an ICMP Time Exceeded message; the probing system uses these responses to identify the hop. The procedure repeats with increasing TTL values until the destination is reached or the trace stops.

The output typically contains multiple probes per hop, response times, and addresses or names for routers. Firewalls may filter or deprioritize these responses, so a missing hop does not always prove that forwarding has failed. Comparing traces can help identify where a route's behaviour differs from an earlier known-good result.

### 11.7 Combined path analysis (`pathping`)

`pathping` combines a traceroute-style discovery phase with additional probes and statistics for the route's hops.

```text
pathping 8.8.8.8
```

The first phase builds a hop map. The next phase collects round-trip and packet-loss information for the individual hops. The process can take several minutes; the transcript gives an example of approximately 325 seconds for the statistics phase. The results can help locate packet loss or latency, although filtering and rate-limiting by a router can affect the observations.

## 12. Windows Control Panel — Objective 1.6

The **Control Panel** contains traditional Windows configuration applets. Searching for `control` opens it. Its default category view groups related tools; changing the view to Large icons or Small icons exposes the applets alphabetically.

### 12.1 Internet Options

The Internet Options applet provides settings historically associated with Internet Explorer and Windows internet components. Some settings still affect system components or compatibility behaviour even when a user uses another browser.

- **General:** Browser-related settings such as browsing history and appearance.
- **Security:** Security levels for zones such as Internet, Local intranet, Trusted sites, and Restricted sites.
- **Privacy:** Cookie/privacy behaviour and pop-up blocker settings.
- **Content:** Certificate-related settings and AutoComplete behaviour.
- **Connections:** Dial-up or VPN-related settings and LAN/proxy configuration.
- **Programs:** Browser add-ons and default program associations.
- **Advanced:** Detailed options for browser compatibility, protocols, accessibility, and other behaviours.

Under LAN settings, a proxy may be configured automatically or manually. Not every proxy arrangement is configured in this dialog; transparent proxies may operate without end-user proxy settings.

### 12.2 Devices and Printers

**Devices and Printers** provides a user-friendly view of connected and configured devices, including printers, and allows users to open device properties or printing settings without going directly into Device Manager.

### 12.3 Programs and Features

**Programs and Features** lists installed desktop applications and can provide options to uninstall or change them. It may show installation dates and storage details depending on the software installer.

The **Turn Windows features on or off** option enables or disables optional Windows components. The lesson gives Internet Information Services (IIS) Hostable Web Core and Media Features as examples of items that can be selected.

### 12.4 Network and Sharing Center

**Network and Sharing Center** supports basic network troubleshooting and configuration for wired and wireless connections.

- View active network connections and open an adapter's status.
- Open adapter **Properties** to inspect protocols and their settings.
- Select Internet Protocol Version 4 (TCP/IPv4) and view or configure the IP address, subnet mask, DNS servers, and whether addressing is automatic through DHCP.

### 12.5 System and Advanced System Settings

The **System** page provides the Windows edition/version and hardware overview, such as processor and installed RAM. Related links may include domain/workgroup settings, System Protection, and Advanced System Settings.

**System Properties → Advanced** includes Performance settings. The Performance Options dialog provides visual-effects choices and virtual-memory/paging-file configuration. Changing virtual memory affects how Windows uses storage as backing for memory; manual changes should be based on a clear requirement.

### 12.6 Power Options

Power Options lets users select a power plan and control when the display turns off or the system enters sleep. It also contains advanced options for the disk, background settings, sleep, PCI Express, displays, USB power, and laptop lid-close actions.

- **Sleep:** Preserves the current session in RAM and uses some power to keep that memory state available.
- **Hibernate:** Saves session state to storage and powers down more fully, reducing dependence on continued battery power.
- **Fast Startup:** The transcript describes it as a feature that speeds startup by not performing a completely traditional full shutdown of the Windows kernel session. Disable it when a troubleshooting or management requirement calls for a full shutdown path.

Power behaviour depends on device type, firmware, and Windows configuration. For laptops, closing the lid may sleep, hibernate, or take another configured action.

### 12.7 Ease of Access / accessibility tools

The **Ease of Access Center** in the Control Panel offers accessibility features such as:

- Magnifier.
- On-screen keyboard.
- Narrator, which reads screen content aloud.
- High-contrast display options.

These tools improve usability for people who need a different method of interacting with Windows.

### 12.8 Domain/workgroup and printer sharing

System Properties can show or change the computer name and whether the device belongs to a workgroup or domain. Joining a domain requires a supported Windows edition, network access to the domain infrastructure, appropriate credentials, and often a restart.

A locally connected printer can be shared with network users through the printer's Properties → Sharing tab. Once enabled, other users can connect to the shared printer subject to the host's availability and the required permissions/drivers.

## 13. Windows Settings — Objective 1.6

The **Settings** app provides a newer, consistent interface for many Windows configuration areas. Some functions remain in the Control Panel or in legacy tools.

### 13.1 Time and Language

- Set date and time automatically or manually.
- Configure time zone, region, language, and related settings.
- Correct system time is especially important in a domain environment because authentication mechanisms such as Kerberos are time-sensitive.

### 13.2 Windows Update

Windows Update delivers OS patches, fixes, and feature updates. Users can configure automatic updates where permitted and select active hours to reduce the chance of updates interrupting normal work. In managed organizations, update behaviour can be controlled by policy.

### 13.3 Personalization

Personalization settings include desktop background, colours, lock-screen content, and other presentation details. Organizations may restrict these through policy to provide a consistent desktop environment.

### 13.4 Apps and Windows Features

The Apps category supports installing, uninstalling, or changing applications and managing supported optional components/features.

### 13.5 Privacy and Security

This category exposes Windows security features and privacy controls. The transcript mentions access to antivirus, firewall, network protection, application activity, speech-recognition choices, language-sharing settings, and other diagnostics or personalization-related data sharing.

### 13.6 Bluetooth and Devices

Use this category to manage Bluetooth, printers, audio devices, mouse settings, keyboard/typing behaviour, and supported pen or Windows Ink configurations.

### 13.7 Network and Internet

This category contains settings for Ethernet, Wi-Fi, VPNs, proxies, dial-up connections, and other network configuration. Depending on the Windows build, IP settings and DNS server configuration can be edited from the relevant adapter or network properties page.

### 13.8 Gaming and Accounts

The Gaming category provides settings such as Xbox Game Bar and capture functions. Accounts settings support Microsoft/local account details, email/app associations, and sign-in options such as PINs or other supported authentication methods.

## 14. Windows Network Technologies — Objective 1.7

### 14.1 Domains and workgroups

A **domain** centrally manages user identities, computers, and access policies through directory services. A **workgroup** leaves each computer to manage its own local configuration. Domain settings are commonly used in businesses because administrators can manage users and devices from a central infrastructure.

The transcript demonstrates changing a device from a workgroup to an Active Directory domain through system settings. Domain join requires administrator credentials and a network path to the domain infrastructure; after joining, a restart may be required.

### 14.2 Sharing printers and resources

Printer sharing makes a locally installed printer available over the network. Configure the printer's properties, enable sharing, and specify its share name. Client systems still need appropriate permissions and compatible drivers.

### 14.3 Windows Defender Firewall configuration

Windows includes a built-in host firewall. It is intended to remain enabled. Separate profiles can apply to **Domain**, **Private**, and **Public** networks because the risk and trust assumptions differ by connection type.

The Control Panel or Windows Security app can open the main firewall interface. Changes that affect firewall state normally require administrator approval through User Account Control (UAC).

#### Firewall with Advanced Security

The advanced interface offers:

- **Inbound rules:** Define which incoming connections are allowed or blocked.
- **Outbound rules:** Define which outgoing connections are allowed or blocked.
- **Connection security rules:** Configure supported connection-security requirements.
- **Monitoring:** Review firewall activity and configuration.

Rules can be based on an application/program, a port/protocol, a predefined rule, or a custom rule.

#### Example: block inbound HTTP on TCP port 80

The transcript demonstrates creating a custom inbound rule intended to block unencrypted HTTP traffic to a local web server:

1. Open **Windows Defender Firewall with Advanced Security**.
2. Select **Inbound Rules → New Rule**.
3. Choose **Custom**.
4. Select the applicable program or choose all programs.
5. Select protocol **TCP** and local port **80**; leave the remote port unrestricted for this example.
6. Set local and remote IP address scopes as required; the demonstration uses any address.
7. Choose **Block the connection**.
8. Apply the rule to the intended Domain, Private, and/or Public profiles.
9. Give it a descriptive name such as `Block Unencrypted Web Traffic` and finish.

A rule should be scoped to the actual requirement. Blocking TCP port 80 inbound does not, by itself, block every form of web traffic; HTTPS typically uses TCP port 443, and applications may use other ports or transports.

#### Block all incoming connections

Each profile can be configured to block all incoming connections, including connections matching otherwise allowed-app rules. This is useful on an untrusted network where unsolicited inbound access should be restricted. Restore the normal profile configuration after the temporary need has passed.

#### Firewall notifications

Windows Security provides notification settings for firewall/network protection and other security areas. Notifications can alert users when firewall activity or security status changes, depending on configured preferences and policies.

#### Security providers

The Windows Security interface may display the security providers registered on the device, including antivirus or firewall products. A third-party security suite can affect which provider is active, but the status should be checked rather than assuming that installation alone means protection is enabled.

## 15. Windows IP Address Configuration — Objective 1.7

### 15.1 DHCP — Dynamic Host Configuration Protocol

**DHCP** automatically supplies network settings to clients. It reduces manual configuration, especially when a computer moves between networks. DHCP can deliver an IP address and, depending on the configuration, the subnet mask, default gateway, DNS servers, and other options.

### 15.2 APIPA — Automatic Private IP Addressing

If a Windows IPv4 client is configured for automatic addressing but cannot reach a DHCP server, it may self-assign an **APIPA/link-local address**. The lesson gives the range `169.254.1.0` through `169.254.254.255` as the recognisable APIPA range; the commonly reserved link-local block is `169.254.0.0/16`, with address-use exclusions.

An APIPA address generally permits communication only with compatible devices on the same local link. It does not provide ordinary routed internet access. A client showing an APIPA address when it should be using DHCP is a clue to investigate DHCP availability, network connectivity, cabling/Wi-Fi, VLAN, or adapter configuration.

### 15.3 Static IP address and core network settings

A **static IP address** is configured to remain the same rather than being dynamically assigned each time. It can be manually entered on the device or created as a DHCP reservation on the server/router.

The important IPv4 settings are:

- **IP address:** Identifies the interface on the IP network.
- **Subnet mask:** Identifies which portion of the address represents the local network and which portion identifies the host.
- **Default gateway:** The router/interface used to send traffic to destinations outside the local subnet.
- **DNS server:** Resolves domain names to IP addresses and can support other DNS lookups.

### 15.4 DNS — Domain Name System

DNS translates names such as `www.professormesser.com` into IP addresses that computers can use to communicate. This means users can use memorable names rather than having to remember the relevant numerical IP address. A client commonly receives its DNS server address through DHCP, though it can also be configured manually.

### 15.5 Loopback address

The IPv4 loopback address is **127.0.0.1**. More generally, the IPv4 loopback block is `127.0.0.0/8`. A loopback test targets the local machine and helps verify the local IP stack without requiring communication over a physical network.

### 15.6 DHCP redundancy

Home networks often rely on one router that also provides DHCP. In a business, multiple DHCP servers or a redundant service design may be used so that address allocation remains available if a server fails. DHCP redundancy must be configured to avoid conflicting address assignments.

### 15.7 Alternate Configuration in Windows

Windows can be configured to use DHCP normally and a user-defined alternate IPv4 configuration if DHCP is unavailable. The transcript shows this path through Control Panel → Network and Sharing Center → Change adapter settings → adapter Properties → IPv4 Properties.

The example configuration includes an IP address, subnet mask `255.255.255.0`, default gateway `10.1.10.1`, and a DNS resolver such as Quad9. The transcript includes both `10.1.10.102` and `10.1.1.102` in the example wording; these are different subnets, so they should not be treated as interchangeable values. Enter addresses that match the actual local network plan.

## 16. Windows Network Connections — Objective 1.7

### 16.1 Configuring a connection

Windows provides connection setup through Control Panel → Network and Sharing Center and Settings → Network and Internet. Wizards can help configure Ethernet, wireless, VPN, dial-up, and other connection types.

### 16.2 VPN — Virtual Private Network

A **VPN** uses a protected tunnel across a public or otherwise untrusted network to connect a client to a private network or service.

- The **VPN client** runs on the user's computer and establishes the tunnel.
- A **VPN concentrator/gateway** terminates the tunnel and forwards authorised traffic toward corporate resources.
- Traffic is encrypted between the VPN endpoints and decrypted at the appropriate endpoint for use.
- Windows includes a built-in VPN configuration option, although some VPN services require vendor-specific client software.
- A VPN connection can be configured with the address of the VPN gateway (for example, `vpn.example.com`) and a display name.
- A smart card can be used as an additional authentication factor in supported configurations.

A VPN protects data across the tunnel, but it does not automatically make an untrusted endpoint safe; endpoint security, authentication, and access policies still matter.

### 16.3 Wireless connections

To connect to a wireless network, a user usually selects the network/SSID and provides the required authentication information. Enterprise wireless may use per-user authentication rather than a shared password; wireless security is covered further in the Wireless Encryption section.

### 16.4 Wired connections

Ethernet connections are configured through the adapter's properties and network settings. Troubleshooting may involve verifying the adapter is enabled, confirming the IP configuration, checking physical link/cabling, and testing reachability to the gateway or DNS server.

### 16.5 WWAN — Wireless Wide Area Network

**WWAN** is a wide-area wireless connection, commonly provided through cellular services. A mobile broadband adapter or tethered phone can provide internet access where a conventional Wi-Fi/Ethernet network is unavailable.

### 16.6 Proxy servers

A **proxy server** acts as an intermediary between a client and a destination service. A client may send its requests to the proxy, which forwards them and returns the responses. Organizations may use proxies for policy enforcement, monitoring, access control, or caching. Windows provides automatic and manual proxy configuration in network settings; transparent proxies may work without manual client configuration.

### 16.7 Network profiles

Windows classifies network connections into profiles such as Domain, Private, and Public. The profile determines which firewall and discovery/sharing rules apply. A public profile is appropriate for less-trusted networks such as many coffee-shop or hotel Wi-Fi connections; a private profile is intended for a network the user trusts. The actual behaviour depends on configured policy.

### 16.8 Mapping network drives

A mapped drive associates a local drive letter with a network share, allowing users and applications to access shared files using a familiar path.

- File Explorer can map a network location by supplying the server and share path.
- The command line can map a share with `net use`, for example:

```text
net use H: \\cheyenne1\Schematics
```

The user must have network connectivity and sufficient share/file-system permissions. Persistent mappings can be configured to reconnect at sign-in, depending on the interface and options used.

### 16.9 Metered connections

A **metered connection** is a connection where data usage may be limited or charged. Marking a connection as metered can help Windows reduce certain background downloads or activity. This is relevant to cellular and capped data plans, although exact Windows update behaviour depends on OS version and policy.


## 17. Logical Security — Objective 2.1

Logical security uses software settings, identities, policies, and access controls to restrict who or what can use computer resources.

### 17.1 Least privilege

The **principle of least privilege** gives a user, application, or process only the minimum permissions needed to perform its assigned work.

If every user had administrator permissions, malware running under one user's account could inherit broad access and cause greater harm. Least privilege limits the damage an attacker or malfunctioning application can cause and makes access easier to review.

Examples include giving a user read access to a department folder but not permission to delete it, or allowing a standard user to run ordinary applications without giving them permission to install system software.

### 17.2 Zero Trust

**Zero Trust** is a security model in which trust is not granted simply because a device or user is inside the corporate network. Each relevant user, device, application, and request must be evaluated according to identity, policy, and context.

A Zero Trust approach can use:

- Multifactor authentication (MFA).
- Encryption for data in transit and at rest.
- Least-privilege permissions and frequent access review.
- Internal segmentation and firewalls, not just a perimeter firewall.
- Security logging, analytics, and ongoing verification.

The core idea is not to assume that the internal network is automatically safe.

### 17.3 ACL — Access Control List

An **Access Control List (ACL)** is a set of rules that permits or denies access or traffic according to defined criteria.

Network ACL rules may evaluate:

- Source and destination IP addresses.
- TCP or UDP port numbers.
- Protocol type, such as ICMP.
- A combination of criteria.

A matching rule has a disposition, such as **allow** or **deny**. ACLs are often associated with routers and other network devices, but the broader concept also applies to permissions on files and folders. Windows NTFS permissions and Linux file permissions are forms of access control.

## 18. Authentication and Access Controls — Objective 2.1

### 18.1 Multifactor authentication (MFA)

**Authentication** verifies an identity. **Multifactor authentication** requires evidence from at least two different factor categories, which makes it harder for a stolen password alone to be sufficient.

Common factor categories include:

- **Something you know:** Password or PIN.
- **Something you have:** Phone, smart card, or physical hardware token.
- **Something you are:** Biometric characteristic, such as a fingerprint or face.
- **Somewhere you are:** A location signal, such as a GPS-based location.
- **Something you do:** A characteristic action, such as a signature, in systems that use it.

Using two different factors is stronger than asking for two items from the same category. A password and a PIN are both knowledge factors, so they do not alone constitute two-factor authentication in the strict sense.

### 18.2 Email-based verification

A service may email a confirmation link or code to verify that a user can access a submitted email address. Email can also be used for password resets, profile changes, or additional verification. Email verification is convenient, but its security depends on protecting the email account; control of the mailbox may let an attacker complete the same verification process.

### 18.3 Authenticator applications and hardware tokens

An authenticator app on a phone can generate a code for sign-in. A physical token can perform a similar role without relying on a phone. A phone-based app is convenient because users often already carry their devices, and access to the phone or app can add a possession factor.

Token security depends on protecting the device and the seed/secret used to generate codes. Depending on the implementation, the app may itself require device authentication.

### 18.4 SMS authentication

SMS-based authentication sends a one-time code to a registered phone number. The user enters the code along with the usual credentials.

SMS is convenient but vulnerable to issues such as SIM swapping or number porting. An attacker may use social engineering to persuade the mobile provider to transfer a phone number to an attacker-controlled SIM/device, causing messages intended for the legitimate user to be received by the attacker. SMS should not be treated as the strongest possible second factor when safer alternatives are available.

### 18.5 Voice-call authentication

Some systems place a call and speak a verification code to the registered number. This faces similar risks to SMS because the number or call route may be redirected, forwarded, or transferred to an attacker.

### 18.6 TOTP — Time-Based One-Time Password

A **TOTP** is a one-time code generated from a shared secret and the current time. Authenticator applications commonly refresh the displayed number every 30 seconds, although the exact interval is implementation-dependent.

The server and authenticator are provisioned with the same secret and use a time-based algorithm to generate matching codes. When the user submits a code, the server checks whether it is valid for the relevant time window. Codes expire quickly, limiting the usefulness of an intercepted code.

### 18.7 OTP — One-Time Password

An **OTP** is a password/code intended to be used once or for a limited authentication event. It may be generated by an authenticator, delivered through a supported channel, or provided by a hardware token. TOTP is one type of OTP, but not every OTP is time-based; some schemes generate codes using a counter or another mechanism.

### 18.8 SAML — Security Assertion Markup Language

**SAML** is an XML-based standard used to exchange authentication and authorization assertions between an identity provider and a service provider. It is commonly used for browser-based enterprise single sign-on.

In a typical SAML sign-in flow:

1. A user tries to access an application/service provider.
2. The service redirects the user to an identity provider.
3. The identity provider authenticates the user according to its configured method.
4. The identity provider sends a signed SAML assertion or response to the service provider.
5. The service provider validates the response and grants the access allowed by its policy.

SAML lets applications rely on a centralized identity provider rather than maintaining a completely separate password process for every application. Correct certificates, assertion validation, audience/recipient checks, and secure configuration are important to prevent forged or misused assertions.

### 18.9 SSO — Single Sign-On

**Single Sign-On (SSO)** allows a user to authenticate once and then access multiple approved services without repeatedly entering credentials for each one. SAML is one technology that can provide this experience; other protocols and identity systems can also support SSO.

SSO improves usability and can centralize access management. However, the identity provider becomes especially important to protect: compromise of the user's SSO session or identity account may give access to multiple connected services.

### 18.10 JIT — Just-in-Time access

**Just-in-Time (JIT) access** grants elevated privileges only when needed and only for a limited period. Rather than allowing an administrator to operate with high privileges throughout the day, the administrator requests access for a specific task.

The transcript describes a process where:

1. The user requests elevated access through a central system.
2. Additional authentication or approval may be required.
3. Administrative credentials remain in a protected password vault.
4. The system supplies temporary or ephemeral privileged credentials.
5. Those temporary credentials expire or are removed after the approved time window.

This reduces the duration for which powerful privileges are available if a normal account is compromised.

### 18.11 PAM — Privileged Access Management

**Privileged Access Management (PAM)** controls highly privileged accounts such as a Windows administrator account or the Linux `root` account. PAM solutions can store privileged credentials in secure vaults, manage requests and approvals, apply JIT access, automate access, and log/audit administrative activity.

PAM limits unnecessary standing privileges and improves accountability for sensitive administrative actions.

### 18.12 MDM — Mobile Device Management

**Mobile Device Management (MDM)** allows administrators to manage company-owned and personal mobile devices from a central console. It is important in environments where employees use smartphones or tablets to access corporate resources.

MDM can:

- Enforce lock-screen and PIN requirements.
- Configure or restrict apps and device features.
- Apply security policies and monitor compliance.
- Separate work data from personal data through supported work profiles, containers, or similar arrangements.
- Remove corporate data when an employee leaves or when a device is retired, while retaining personal data where the platform and policy support selective removal.
- Remotely wipe a device when necessary; this should be used carefully because a full wipe may erase personal information as well.

### 18.13 DLP — Data Loss Prevention

**Data Loss Prevention (DLP)** identifies sensitive information and enforces policies that limit inappropriate disclosure or transfer. Examples include personal identification information, credit-card numbers, and medical records.

DLP functionality may operate at multiple locations:

- Endpoint clients on laptops and workstations.
- Cloud-based applications or storage.
- Email systems or mail gateways.
- Network security devices such as firewalls.

A DLP policy can allow an approved transfer while blocking or alerting on a transfer that violates policy—for example, sensitive data being sent to an unauthorized external destination.

### 18.14 IAM — Identity and Access Management

**Identity and Access Management (IAM)** manages digital identities and controls what each identity can access over its lifecycle. The identities may belong to employees, customers, contractors, devices, or services.

IAM can provide:

- Identity creation, modification, and removal.
- Authentication, including MFA.
- Authorization and role/permission assignment.
- Access control that gives each identity only the resources needed.
- Auditing and records showing who accessed which resource and when.
- Compliance support where organizations must demonstrate how data is accessed and managed.

IAM is increasingly relevant because applications and data may be hosted across local data centres, mobile devices, and several cloud providers.

### 18.15 Directory services

**Directory services** provide a central repository of information about users, computers, groups, and network resources. They help administrators centralize authentication and authorization, assign access to folders and printers, and manage account changes such as password resets.

Microsoft Active Directory Domain Services is one example. Directory services reduce the need to manage every user and resource independently on every device.

## 19. Microsoft Defender Antivirus — Objective 2.2

### 19.1 Microsoft Defender Antivirus

Windows includes integrated antivirus and anti-malware capability commonly referred to as **Microsoft Defender Antivirus**. The name and placement of the interface can differ between Windows versions. In the Windows Security app, the relevant area is **Virus & threat protection**.

The main purpose is to detect, block, and remediate malicious files or behaviours. Real-time protection should normally remain enabled.

### 19.2 Real-time protection

**Real-time protection** monitors files and activity as they are accessed, downloaded, or used, and checks for threats according to the security engine and its current intelligence. It can detect malware before a downloaded or transferred file is executed.

The transcript shows how to access the controls in Windows Security → Virus & threat protection → Manage settings. Options shown include:

- Real-time protection.
- Cloud-delivered protection.
- Automatic sample submission.
- Tamper protection.
- Controlled folder access.
- Exclusions.

Turning real-time protection off leaves the system more exposed and produces a warning. It should only be disabled temporarily for a justified troubleshooting task and re-enabled immediately afterward. Administrator approval through UAC may be required. In managed environments, policy may prevent users from disabling some protections.

### 19.3 Security intelligence updates

Signature-based detection depends on up-to-date **security intelligence** (also called definitions/signatures). Defender can automatically retrieve updates, and the user can manually select **Check for updates** from the protection-updates area.

The update screen may show a security-intelligence version, when the version was created, and the last update time. Updating improves the ability to recognize newly identified threats. Behavioural and cloud-based methods can supplement signatures, but they do not eliminate the need for current protection intelligence.

## 20. Windows Firewall — Objective 2.2

Windows Defender Firewall is a host-based firewall that controls permitted and blocked network communications to and from a Windows computer. It should generally remain enabled. Administrator permission is needed to change important settings.

### 20.1 Network profiles

The transcript describes three profiles:

- **Domain:** Used when the computer is connected to a recognized domain network.
- **Private:** Intended for networks the user trusts, such as an appropriately configured home or workplace network.
- **Public:** Intended for less-trusted networks, such as hotel or coffee-shop Wi-Fi.

Different rules can apply to each profile. Confirm the active profile rather than assuming that a connected network is private.

### 20.2 Turning the firewall on or off

Use the Windows Security app → Firewall & network protection or the Control Panel firewall interface. The main page displays the available profiles. Selecting a profile shows its firewall state and related options.

Turning the firewall off reduces protection and causes Windows to warn that the device may be vulnerable. It should not be left disabled as a routine workaround for application issues.

### 20.3 Blocking incoming connections

A profile can be set to block all incoming connections, including those matching otherwise allowed-app rules. This provides a stronger inbound restriction when connected to a network that should not initiate connections to the device. It may also prevent legitimate services from working, so apply it intentionally and remove the temporary restriction when no longer required.

### 20.4 Notifications and security status

Windows Security contains notification settings for firewall/network protection and other security areas. Notifications can be enabled or disabled according to user preference and organizational policy. The Security app may also show status from installed security providers; verify that protection is actually active.

### 20.5 Custom inbound rule example

The transcript demonstrates a rule that blocks inbound TCP port 80 for all applicable network profiles. The rule can target a program or all programs, choose TCP/UDP and local ports, set local/remote IP scopes, select allow/block/allow-if-secure, and apply to Domain, Private, and/or Public profiles. The name used in the example is `Block Unencrypted Web Traffic`.

A port-based rule is more specific than simply toggling the entire firewall. Ensure the rule's scope and direction are appropriate for the intended traffic. TCP port 80 is commonly used for HTTP; HTTPS commonly uses TCP port 443, but applications can use other ports.

## 21. Windows Security Settings — Objective 2.2

### 21.1 Local, Microsoft, and domain accounts

- **Local account:** Created and managed on an individual Windows computer. Common for standalone or home systems.
- **Microsoft account:** An online identity managed by Microsoft that can synchronize supported settings and services across devices.
- **Domain account:** Managed by an organization's domain directory, such as Active Directory. It can be used for centrally managed access to corporate resources.

### 21.2 Local Users and Groups

Computer Management → Local Users and Groups displays user accounts and groups defined on a local computer, where the feature is supported.

The transcript discusses:

- **Administrator:** An account/group with extensive system privileges.
- **Guest:** A historically available account intended for limited access; it is often disabled or restricted.
- **Standard user:** The account class normally used for day-to-day work.
- **Administrators group:** Contains accounts with elevated local administrative permissions.
- **Backup Operators and other built-in groups:** Provide selected delegated rights.
- **Power Users:** A legacy group retained for compatibility; it is not generally the normal method for granting modern administrative privilege.

Administrators should avoid performing ordinary daily work with full administrative rights when possible.

### 21.3 Windows authentication methods

Windows may support several sign-in methods, including passwords, PINs, fingerprint readers, facial recognition, and domain-based single sign-on. Availability depends on hardware, OS version, policy, and account type.

### 21.4 Passwordless authentication and Windows Hello

**Passwordless authentication** lets a user sign in without entering a traditional account password at every sign-in. The goal is to avoid weak, reused, or written-down passwords while maintaining strong authentication.

Windows Hello-related methods described in the transcript include:

- Facial recognition.
- Fingerprint recognition.
- Personal Identification Number (PIN).
- Security key.
- Picture password.

A PIN is generally tied to a device rather than simply being the same credential reused on every website. Supported Windows Hello methods may be used after an initial account setup or as the principal sign-in method under the applicable policy.

### 21.5 NTFS permissions

**NTFS permissions** control access to files and folders on an NTFS volume. Administrators can assign permissions to individual accounts or groups. These permissions determine allowed operations, such as reading, writing, modifying, executing, or taking full control, according to the configured access rules.

Permissions on a parent folder can be inherited by child folders and files. A user who accesses the file locally is governed by the applicable file-system permissions.

### 21.6 Share permissions and the effective access rule

A **Windows share** exposes a folder over the network and has its own share-level permissions. Network access to a shared file is limited by both share permissions and NTFS permissions.

For ordinary allow permissions, the effective access is the intersection of what the share allows and what NTFS allows—the user does not gain more access than either layer permits. A deny rule may override otherwise allowed access depending on the explicit rules involved.

Example from the lesson:

- NTFS permissions for `Users\Professor\Documents\Reports` allow the local `Everyone` group full control.
- The share permissions give `Everyone` only read access.
- A user logged on locally may be able to modify the folder under NTFS permissions, but a remote user accessing it through the share is limited to the share's read access.

### 21.7 Explicit and inherited permissions

- **Explicit permissions** are assigned directly to a particular file or folder.
- **Inherited permissions** flow from a parent folder to child folders and files.

Inherited permissions simplify administration. For example, permissions set on a parent `Music` folder can apply to all of its artist subfolders. Administrators can disable inheritance or assign explicit permissions to a child resource where a deliberate exception is required. The effective result depends on the complete permission set, including allow/deny entries and inheritance settings.

The transcript notes that moving a file within the same volume commonly preserves its existing permissions, while copy or move operations across volumes can behave differently. Always verify permissions after moving sensitive data rather than relying on an assumption about inheritance.

### 21.8 Run as administrator

Some tasks require elevated permissions, such as installing software, changing system files, or modifying a Windows service. Even when an account belongs to the Administrators group, Windows may run most applications with a standard token until elevation is explicitly requested.

Right-click the application and select **Run as administrator**. For example, search for `cmd`, then choose the elevated Command Prompt option when administrative commands are needed.

### 21.9 UAC — User Account Control

**User Account Control (UAC)** helps prevent unauthorized changes by prompting before applications carry out actions that require administrative privileges. The prompt asks whether an app may make changes to the device. Depending on the user's permissions and policy, the user may approve the prompt or need to supply administrator credentials.

UAC can be configured at different notification levels. Reducing or disabling prompts weakens the notification layer and should not be used as a casual troubleshooting shortcut.

### 21.10 Full Disk Encryption and BitLocker

**Full Disk Encryption (FDE)** protects information stored on a disk or volume by encrypting it at rest. Windows provides BitLocker on supported editions and configurations.

**BitLocker** encrypts the OS volume and other selected volumes so that removing the drive and attaching it to another computer does not automatically expose its data. Recovery information must be stored safely because it may be needed to recover a legitimate system.

**BitLocker To Go** applies BitLocker protection to supported removable drives, such as USB flash drives.

### 21.11 EFS — Encrypting File System

**EFS** encrypts selected files or folders on an NTFS volume rather than encrypting the entire volume. It is available on supported non-Home Windows editions as described in the transcript and uses user-associated cryptographic material.

The lesson warns that loss of access to the relevant credentials or an administrative password-reset scenario can cause encrypted data to become inaccessible if the appropriate recovery key/certificate has not been preserved. Maintain backups and a tested recovery method for EFS-encrypted data.

## 22. Active Directory — Objective 2.2

**Active Directory Domain Services (AD DS)** is a centralized directory service used in many Windows enterprise networks. It stores information about users, computers, groups, and other resources and supports centralized authentication, authorization, and policy management.

### 22.1 Domain controllers and replication

A **domain controller (DC)** runs AD DS and maintains a copy of the directory database. Active Directory is a distributed directory; changes can replicate among domain controllers so that administration and authentication are not dependent on a single database copy.

The transcript's example domain is `SGC.local`, hosted on a server named `Cheyenne 1`. The names are illustrative. An ordinary device does not become part of a domain simply by connecting to the network; it must be joined with suitable permissions.

### 22.2 Joining a computer to a domain

A Windows computer can be joined through System Properties or Settings, and the process can also be scripted using tools such as PowerShell.

The workflow demonstrated is:

1. Confirm the Windows edition supports domain join; the transcript says Home editions of Windows 10/11 do not support the traditional AD domain-join feature.
2. Open System settings and locate the device's domain/workgroup options.
3. Choose to change from a workgroup to a domain.
4. Enter the domain name and administrator credentials authorized to join the device.
5. Wait for the confirmation that the computer has joined the domain.
6. Restart if prompted.
7. Sign in using a domain account and manage the computer through the domain's tools and policies.

Correct DNS and network connectivity to the domain infrastructure are also essential for a successful join.

### 22.3 Organizational Units (OUs)

An **Organizational Unit (OU)** is a logical container used to organize objects within an Active Directory domain. OUs may represent departments, geographical locations, buildings, teams, or other administrative groupings.

OUs are useful because policies can be linked to particular parts of the directory. For example, the marketing department and accounting department may have different configurations or restrictions. Objects can be moved between OUs when users or devices change roles, which may cause a different set of policies to apply.

### 22.4 Active Directory Users and Computers

The **Active Directory Users and Computers** console lets administrators browse the directory tree and manage users, computers, groups, and OUs. The transcript demonstrates opening it from Server Manager → Tools.

Common user actions include:

- Resetting a password.
- Disabling an account.
- Adding a user to a group.
- Moving a user or computer object to another OU.
- Reviewing the user's group membership and profile settings.

Default containers such as Builtin, Computers, and Domain Controllers may be present alongside organization-created OUs.

### 22.5 Group Policy and policy-based administration

**Group Policy Objects (GPOs)** contain settings that can be applied to users or computers. They are typically linked to a site, domain, or OU. Group Policy provides a way to standardize security and configuration across many devices rather than setting each device manually.

Examples from the lesson include restricting what users can see or change on the desktop, configuring Windows behaviour, and applying organizational settings.

- `gpedit.msc` opens Local Group Policy Editor on supported Windows editions.
- `gpmc.msc` opens Group Policy Management Console for domain-level administration.
- `gpupdate /force` can request a policy refresh. Some settings require sign-out or restart before taking effect.

### 22.6 Logon scripts and mapped drives

A logon script can map shared network resources for users automatically when they sign in. The transcript demonstrates a script creating a mapped drive such as `G:` for a department share. After the user logs out and back in, the network drive appears in File Explorer.

Automating mapped drives helps users reach the correct shared resources without having to map each share manually. The share path and user permissions still need to be correct.

### 22.7 Home folders and profile settings

A network-based **home folder** gives a user a private network location for documents rather than storing everything on a workstation's local disk. Administrators can configure a drive mapping such as `H:` and use a username variable to create a personal path on a file server.

The transcript demonstrates a home-folder path on a server named `Cheyenne 1`, with the username inserted into the path. A network home folder centralizes data and can simplify backup and account management. Its availability depends on network connectivity and correct permissions.

### 22.8 Folder Redirection and Offline Files

**Folder Redirection** changes the storage location used by standard Windows folders such as Documents, so that a folder may reside on a network share instead of the local computer.

The transcript's configuration path is Group Policy Management Editor → User Configuration → Policies → Windows Settings → Folder Redirection. The administrator sets a root UNC path on the file server and configures each user's folder to be created under that location.

After a policy refresh (the transcript uses `gpupdate /force`) and a sign-out/sign-in where necessary, the user's Documents location points to the network share. This centralizes user data and makes backup more straightforward.

**Offline Files** may be used alongside redirection so users can work with a locally cached version while disconnected. When the laptop reconnects, supported changes can synchronize with the network location. Offline caching and synchronization must be planned carefully to avoid conflicts or data loss.

### 22.9 Groups and group membership

Groups simplify access administration. Instead of applying the same permissions to hundreds of users individually, an administrator grants permissions to a group and adds the appropriate users to that group.

Examples include built-in groups such as Account Operators, Backup Operators, Guests, and Performance Log Users, as well as organization-created groups for accounting applications, marketing applications, or Remote Desktop access.

To add a user to a group, the transcript uses the user's Properties → Member Of tab in Active Directory Users and Computers. The user inherits the rights and permissions assigned to the group according to the applicable security configuration.

### 22.10 Sharing a printer

A printer attached to a Windows computer can be shared through printer properties. Open Printer Properties → Sharing, enable sharing, specify a share name if needed, and apply the configuration. Network users can then connect to the shared printer subject to appropriate permissions and driver support.

## 23. Wireless Encryption — Objective 2.3

Wireless signals travel through the air and may be received by nearby devices. Authentication limits who may join the network; encryption protects captured traffic; integrity checking helps detect unauthorized modification.

### 23.1 Message Integrity Check (MIC)

A **Message Integrity Check (MIC)** is an integrity mechanism associated with wireless security that helps determine whether a message has been altered. Integrity protection complements encryption and authentication; it does not replace them.

### 23.2 WEP and WPA history

- **WEP (Wired Equivalent Privacy)** was an early Wi-Fi security method and has serious cryptographic weaknesses. It should not be used.
- **WPA (Wi-Fi Protected Access)** was introduced as an interim improvement to address WEP's shortcomings. The transcript associates early WPA with **TKIP (Temporal Key Integrity Protocol)**, which was intended to work with existing access-point hardware.
- **WPA2** arrived in 2004 and adopted **AES (Advanced Encryption Standard)** with the CCMP mode in standard secure configurations. It provided stronger protection than WEP and the early WPA/TKIP approach.
- **WPA3** was introduced in 2018 and improved wireless security, including stronger modern cryptographic requirements and improvements to the initial key exchange. WPA3 also introduced **Enhanced Open** capability for encryption on compatible open networks.

WPA2 remains common in deployed networks, while WPA3 is available on supported devices. Compatibility and security mode must be considered when configuring an access point.

### 23.3 Open networks and pre-shared keys

An **open** wireless network does not require a shared password to join. Historically, open Wi-Fi has made traffic vulnerable to nearby observers unless higher-layer encryption is used. WPA3 Enhanced Open can provide opportunistic wireless encryption on compatible open networks, but users should still use secure application protocols and be cautious on public networks.

A **Pre-Shared Key (PSK)** is a shared password/passphrase used by devices to join a Wi-Fi network. In a home environment, a single PSK is commonly distributed to trusted users. Because many people share the same secret, revoking one person's access can require changing the shared key and reconfiguring devices.

### 23.4 Enterprise wireless authentication and 802.1X

Enterprise Wi-Fi commonly uses **802.1X**-based authentication with a centralized authentication service, such as a RADIUS server. Each user can authenticate with their own identity rather than every employee sharing the same Wi-Fi password.

This makes it easier to disable one employee's access when that person leaves the organization. Enterprise authentication also supports centralized policy and accounting, according to the organization's configuration.

## 24. Authentication Methods — Objective 2.3

### 24.1 AAA — Authentication, Authorization, and Accounting

**AAA** refers to:

- **Authentication:** Verifying who is connecting.
- **Authorization:** Determining what the authenticated identity is allowed to do.
- **Accounting:** Recording relevant session or activity information for tracking and auditing.

An authentication server can validate credentials for a VPN concentrator, router, switch, firewall, network service, or enterprise wireless network. For example, a remote VPN client sends login information to the VPN gateway; the gateway asks the configured authentication server to validate it; and the gateway grants access according to the result and policy.

### 24.2 RADIUS

**RADIUS** stands for **Remote Authentication Dial-In User Service**. Despite the historic wording, it is used in many modern network environments, not only dial-up access.

A RADIUS server can centralize authentication for network devices and services, including routers, switches, firewalls, VPN concentrators, servers, and 802.1X wireless access. This allows multiple services to rely on one central identity source.

### 24.3 TACACS and TACACS+

**TACACS** stands for **Terminal Access Controller Access-Control System**. The transcript describes its early use for controlling access to dial-up lines and its later association with network equipment.

**TACACS+** is an updated version with additional functionality and detailed responses. It is strongly associated with network-device administration, including Cisco switches and routers. Organizations choose between RADIUS and TACACS+ based on equipment support, existing infrastructure, and their authentication/authorization requirements.

### 24.4 Kerberos

**Kerberos** is a network authentication protocol developed at MIT and used by Windows domain environments. It uses cryptography and a ticket system to provide authentication and support a single-sign-on experience.

At a high level:

1. The user authenticates to the authentication service and obtains a ticket-granting ticket.
2. The user requests a service ticket for a particular network resource.
3. The client presents the appropriate service ticket to that resource.
4. The user can access other services by obtaining the relevant tickets rather than repeatedly submitting a password to every service.

Kerberos supports mutual authentication in appropriate exchanges and helps protect against certain replay and on-path attacks. Time synchronization and correct domain/DNS configuration are important. Non-Windows systems and services may require additional federation or SSO technologies to integrate with the user's broader identity experience.

### 24.5 Choosing an authentication protocol

The protocol used depends on what the client or network service supports and what the organization already operates. A VPN concentrator that supports RADIUS may use the organization's RADIUS server; a Cisco-heavy device-management environment may use TACACS+; a Windows domain typically uses Kerberos for domain authentication.

The transcript also revisits MFA: a user might combine a memorized password with a mobile authenticator, a smart card, a biometric, a location signal, or another supported factor.

## 25. Malware — Objective 2.4

**Malware** is software intended to perform unwanted or harmful actions, such as stealing information, damaging files, spying on users, displaying unwanted advertisements, or allowing remote control. One infection can combine several malware techniques.

A typical infection chain may begin with a software vulnerability, a malicious email link or attachment, a deceptive download, a drive-by download, or a compromised application. After execution, malware may install a persistence mechanism or a remote-access backdoor that lets an attacker return to the device, install additional software, delete files, or change information.

Keeping the OS and applications patched reduces exposure to known vulnerabilities. Users should avoid untrusted downloads, links, and software sources and maintain current anti-malware protections.

### 25.1 Trojan horse

A **Trojan horse** appears to be legitimate or useful software but contains hidden malicious behaviour. A user is tricked into installing and running it, often granting it the same access as the user who launched it.

Trojan software may install a backdoor, steal data, or download further malware. Install only trusted software from reliable sources and use current security tools.

### 25.2 Rootkit

A **rootkit** is designed to conceal malicious activity or maintain privileged access. A rootkit can operate at a low level, potentially hiding itself from normal process listings or antivirus scanners, which makes it difficult to detect and remove.

The lesson discusses UEFI Secure Boot as a defensive measure. Secure Boot validates signatures in the boot chain and can prevent untrusted boot components from loading when correctly configured. **Clarification:** Secure Boot reduces certain bootkit/rootkit risks but does not prevent every rootkit or every form of malware; scanners, patching, integrity controls, and, in severe cases, rebuilding from a trusted source may still be needed.

### 25.3 Virus

A **computer virus** attaches to or infects a host file or program and typically requires execution by a user or another process to spread. It may spread through downloaded programs, networked systems, or removable media such as USB drives. Some viruses are quiet; others consume system resources, slow the machine, or visibly damage files.

Updated signatures and behavioural protection help detect known and suspicious viruses.

### 25.4 Worm

A **worm** can propagate from system to system without requiring a user to manually run each copy in the manner commonly associated with a traditional virus. Worms often exploit vulnerable services or network weaknesses. Reducing exposed services, patching systems, and segmenting networks help limit worm spread.

### 25.5 Spyware and keyloggers

**Spyware** monitors user activity and collects information without proper consent. It may track browsing habits, observe user actions, or report information to an attacker.

A **keylogger** is a type of monitoring software that records typed keystrokes. It may capture URLs, usernames, passwords, messages, and other sensitive text. Some keyloggers also capture mouse activity or screenshots. The transcript demonstrates a remote-access Trojan (RAT) named DarkComet capturing typed text in Notepad; the example is intended to show that apparently ordinary typing can be recorded by malicious software.

### 25.6 Ransomware

**Ransomware** encrypts files or otherwise prevents access to data, then demands payment in exchange for a purported recovery method or decryption key. Modern incidents may also involve data theft and threats to publish the stolen information.

The transcript notes that ransomware may leave the underlying OS running so that the attacker can display instructions while user files remain inaccessible. Recovery may be impossible without a valid key or a clean backup. Do not assume that paying guarantees a working decryptor or that paying is the only recovery option.

Tested offline or otherwise protected backups, patching, least privilege, endpoint protection, and user awareness are central defensive measures.

### 25.7 Boot-sector malware and bootkits

Some malware targets boot-related components so it can execute before the main OS is fully running. A **bootkit** is malware that compromises the boot process. Secure Boot checks signed boot components and can block some tampered bootloaders, provided the firmware and configuration are trustworthy.

### 25.8 Cryptominer / cryptojacking

A **cryptominer** uses CPU or GPU resources to perform cryptocurrency-related calculations. A malicious miner can use a victim's computer without consent, often causing unusually high CPU/GPU use, increased power use, heat, fan activity, or poor performance.

It may run in browser-delivered code or arrive as part of a Trojan or other malware. Security tools can detect known miners and suspicious behaviour; investigate sudden unexplained resource spikes.

### 25.9 Stalkerware

**Stalkerware** is intrusive monitoring software that may track a person's location or activity and report it to another individual. The transcript gives examples such as screenshots, GPS location, microphone access, and camera monitoring. It may be installed by someone known to the victim, making it a serious privacy and safety concern as well as a technical issue.

Use trusted security tools and consider personal safety when investigating suspected stalkerware, especially where the installer may be someone with physical access to the device.

### 25.10 Fileless malware

**Fileless malware** operates primarily in memory or uses legitimate system tools and scripts rather than leaving a conventional malicious executable on disk. A user click may trigger exploitation of a software vulnerability, after which the attacker uses an in-memory script or a legitimate tool such as PowerShell to run commands.

Fileless activity can still steal data, encrypt or delete files, or create persistence through registry or other autorun mechanisms. Because a simple file scan may not find a conventional malicious executable, real-time behavioural monitoring, logging, patching, and endpoint detection are important.

### 25.11 PUPs and adware

A **Potentially Unwanted Program (PUP)** may be installed alongside another application or appear to offer a useful function but behave undesirably. It may show unwanted advertisements, install browser toolbars, change search behaviour, hijack a browser's default search engine, or imitate a utility such as a backup application.

**Adware** displays or delivers advertisements, sometimes deceptively or excessively. Updated anti-malware tools may identify PUPs; careful installation choices and avoiding bundled or untrusted downloads reduce risk. The transcript gives examples of unwanted software names such as Conduit, Spigot, and a program posing as a backup tool called MyPCBackup.

## 26. Anti-malware Tools and Recovery — Objective 2.4

### 26.1 Windows Recovery Environment (WinRE)

The **Windows Recovery Environment (WinRE)** provides recovery options when Windows will not boot correctly or normal desktop access is unavailable. It can be reached by booting from Windows installation media, by using a supported advanced-restart procedure, or through Settings.

The transcript describes these paths:

- Hold **Shift** while choosing Restart to reach recovery options.
- On Windows 10, Settings → Update & Security → Recovery → Advanced Startup → Restart now.
- On Windows 11, Settings → System → Recovery → Advanced startup → Restart now.
- Boot from Windows installation media and choose recovery/troubleshooting options.

WinRE options may include **Continue**, **Use a device**, **Troubleshoot**, **Reset this PC**, **Startup Repair**, update removal, **Startup Settings**, UEFI firmware settings, and **Command Prompt**.

The recovery Command Prompt can provide access to files and tools before the normal Windows environment starts. This makes it powerful for recovery and malware response, but also means destructive commands can cause serious damage. Verify the Windows volume and path carefully; drive letters may differ in WinRE.

### 26.2 Endpoint Detection and Response (EDR)

**EDR** tools monitor endpoint activity and use signatures, behaviour analysis, machine-learning techniques, process monitoring, and other signals to identify suspicious behaviour.

Response capabilities described in the lesson include:

- Stopping a suspicious process.
- Isolating an affected endpoint from the network.
- Quarantining a threat.
- Collecting telemetry for root-cause analysis.
- Rolling back to a previous state in supported systems.

EDR can detect activity that a signature-only scanner might miss and helps investigators determine how an infection began.

### 26.3 MDR and MSSP

**Managed Detection and Response (MDR)** is a service in which a third party helps monitor, investigate, and respond to security threats. It is often delivered by a **Managed Security Service Provider (MSSP)**.

An MSSP can bring specialist staff and experience across multiple customers. The customer still needs appropriate governance, access controls, communication paths, and responsibility boundaries so that the provider can respond effectively.

### 26.4 XDR — Extended Detection and Response

**XDR** extends detection and response beyond a single endpoint by collecting and correlating information from multiple sources, which may include endpoint telemetry, network activity, cloud services, and other security systems. Cross-source correlation can reveal an attack pattern that is less obvious when each device is examined independently.

### 26.5 Email gateways and endpoint firewalls

Email is a common attack path because messages may contain malicious links or attachments. Organizations may route inbound and outbound mail through a **mail gateway** that scans it before forwarding approved messages to an internal mail server or cloud mail service. Cloud-based gateways can use signals gathered across many mail systems to help identify malicious content.

A **personal/host firewall** monitors communications to and from an endpoint and can block unauthorized connections. This is important if malware attempts to contact a command-and-control server or send stolen data outside the organization.

### 26.6 User training and restoration

Technology is not sufficient to stop every socially engineered attack. Security awareness training may include one-to-one training, posters, internal forums, login notices, and intranet documentation. Organizations may run authorized phishing simulations to see whether users recognize suspicious messages and to identify where more training is needed.

### 27.3 Phishing indicators and delivery channels

Potential warning signs include an unfamiliar or misspelled sender domain, a URL that does not match the claimed organization, unexpected requests to confirm an account, unusual typography or formatting, spelling/grammar problems, broken or inconsistent branding, and threats that an account will be blocked unless the recipient responds quickly. These indicators are useful but not conclusive; sophisticated phishing can look polished and use a compromised legitimate account.

The transcript gives an example of a purported email-provider notice sent from an unrelated personal email account, claiming that the recipient must confirm their mailbox within 48 hours. Its confirmation button leads to a convincing but fraudulent login page designed to collect credentials. After credentials are entered, attackers may show an error or redirect the victim to the real site to reduce suspicion. The key risk is that the first submission already sent the credentials to the attacker.

- **Vishing (voice phishing):** A phone call or voicemail pressures a victim to provide money, security details, or account information, sometimes while impersonating a bank or law-enforcement agency. Hang up and contact the organization using a trusted, independently verified number.
- **Smishing (SMS phishing):** A deceptive text message tries to get the recipient to disclose information, pay a fee, or follow a malicious link. Examples include fake toll-payment notices or casual messages from unknown numbers that begin a social-engineering conversation.
- **QR-code phishing:** A public QR code can be replaced or covered by an attacker so that scanning it opens a malicious or fraudulent website. Verify the destination before signing in or entering sensitive information.
- **Spear phishing:** A targeted phishing message crafted for a person or group using information about their work or relationships.
- **Whaling:** A targeted phishing attack against a senior executive or other high-value leader, such as a CEO or CFO. Attackers may research the leadership team through public profiles and other sources because executives can have access to important information or financial authority.

When malware has seriously compromised a system, removing individual files is not always enough to establish that it is clean. The lesson states that the strongest assurance is to wipe/rebuild the machine from a known-good image or restore from a known-good backup. A backup restores only the state preserved by that backup; recent work may be lost if it was not included. Manually installing Windows and applications is usually slower than deploying a tested image.

## 27. Social Engineering — Objective 2.5

**Social engineering** manipulates people into taking actions that undermine security, such as revealing credentials, clicking links, sending money, bypassing procedures, or sharing sensitive data. It works by exploiting trust, urgency, fear, curiosity, authority, or a desire to help.

### 27.1 Phishing and targeted phishing

**Phishing** uses deceptive messages or websites to persuade victims to reveal information or run malicious content. Email is a common delivery channel, but attacks can also use text messages, phone calls, social platforms, or other communication methods.

**Spear phishing** is targeted at a specific person or group. The attacker may research the victim, their position, colleagues, vendors, and ongoing projects to make the message believable. Attacks against executives or people with high-value access can be particularly tailored.

### 27.2 User education and verification

The transcript emphasizes training users to recognize suspicious requests and report them through known IT/security channels. Simulated phishing exercises can reveal whether users click internal test links or submit information and can identify the need for additional training.

When a message requests an unusual action—especially payment, credential disclosure, a change to banking information, or a rushed exception—verify it using a trusted, independent contact method. Do not simply reply to the potentially compromised message or use the phone number supplied in it.

## 28. Denial-of-Service Attacks — Objective 2.5

A **Denial-of-Service (DoS)** attack attempts to make a system, application, or network resource unavailable to legitimate users by exhausting resources or disrupting its ability to respond.

A DoS need not be highly technical. It can result from overwhelming a server with requests, exploiting a software defect, cutting power, causing physical damage, or consuming all available bandwidth. The transcript gives an example of a large download saturating a remote site's limited internet connection. It also describes accidental internal outages: connecting two switches with redundant cables without a functioning Spanning Tree Protocol configuration can create a switching loop, and a broken water supply line can damage a data centre. These examples distinguish the effect—unavailability—from the cause, which may be malicious or accidental.

A **Distributed Denial-of-Service (DDoS)** attack sends attack traffic from many systems, often a compromised **botnet**. The transcript describes a botnet as a large collection of infected machines under a remote operator's control; their owners may be unaware that the devices are being used as “zombies.” It gives a historical example involving the Zeus botnet and a large collection of devices commanded to target one service. The volume and distribution can make filtering more difficult than blocking a single source.

Defensive measures can include traffic filtering, rate limiting, upstream provider assistance, service redundancy, capacity planning, and specialized DDoS protection. Some attacks can be filtered by packet characteristics; others require mitigation at the ISP or a specialized reverse proxy/CDN service such as the Cloudflare example mentioned in the lesson. The exact response depends on whether the attack targets bandwidth, protocol state, application resources, or another bottleneck.

## 29. On-Path Attacks — Objective 2.5

An **on-path attack** occurs when an attacker can position themselves in the communication path between two parties and observe, relay, or potentially modify traffic. It is often called a man-in-the-middle attack in older terminology.

An on-path attacker may attempt to capture credentials or session data, modify messages, or impersonate an endpoint. The transcript discusses several patterns:

- **ARP poisoning/ARP spoofing:** On an IPv4 local subnet, ARP maps an IP address to a MAC address. Normally a laptop broadcasts an ARP request for the router's MAC address, and the router replies; the laptop then caches the IP-to-MAC mapping. Because traditional ARP does not authenticate those replies, an attacker can send a forged ARP response claiming that the router's IP address maps to the attacker's MAC address. The victim may then send traffic to the attacker. If the attacker also poisons the router's ARP cache, traffic can flow through the attacker in both directions, enabling monitoring or modification.
- **On-path browser proxy:** Malware or unwanted proxy software on the endpoint can route browser communication through a local intermediary while web pages continue to look normal to the user. It may capture credentials or session information as the user signs in to a sensitive service.
- **Wireless evil twin:** An attacker creates a rogue access point using the same or a very similar SSID and similar security/captive-portal presentation to a legitimate network. The attacker may position it where users will connect or use a stronger signal to attract devices. If a user connects to the rogue access point, the attacker may observe or manipulate traffic that is not adequately protected.

Encryption with correct certificate validation, strong authentication, secure network configuration, and protection against replay can reduce the risk. A VPN protects traffic between its endpoints, but it does not eliminate every risk at the endpoints themselves. Avoid unknown open networks where possible, verify network names and captive portals, and use application-layer HTTPS with valid certificate checks.

## 30. Zero-Day Attacks — Objective 2.5

A **zero-day vulnerability** is a software flaw for which the affected vendor has had little or no time to provide a fix, or that is not yet publicly known/mitigated. A **zero-day exploit** takes advantage of such a flaw, and a zero-day attack uses it against a target.

Because a patch may not be available when an attack begins, defenders rely on layered controls such as least privilege, network segmentation, application control, endpoint detection, monitoring, and rapid mitigation once the vulnerability becomes known. After a patch is released, the issue may still remain a risk on systems that have not yet been updated.

## 31. Password Attacks — Objective 2.5

Password attacks attempt to obtain or guess passwords, reuse compromised credentials, or trick users into revealing authentication information. Password databases should not store passwords in clear text. Instead, the application should store a suitable password hash and compare the hash of a submitted password during login.

A **cryptographic hash** transforms input into a fixed-length digest. Small input changes usually produce very different digests, and a secure hash is designed to be one-way: it is not supposed to provide a practical method for reconstructing the original password. Hashing is not encryption; encryption is designed to be reversible with the right key.

The transcript demonstrates **SHA-256** as an example of a fixed-length hash. Passwords such as `123456` and `1234567` produce different SHA-256 digests even though the passwords differ by one character, and the resulting digests have the same length. **Additional Clarification:** Fast general-purpose hashes such as plain SHA-256 are not sufficient by themselves for secure password storage. Real password storage should use a password-hashing scheme designed to resist guessing, with salts and appropriate work factors.

On Linux, `/etc/shadow` is a protected file that contains account password-hash information, not ordinary readable passwords. An attacker who obtains it may perform offline password guessing.

Common approaches include:

- **Brute-force attack:** Tries many possible password combinations.
- **Dictionary attack:** Tries words and common password variants.
- **Offline cracking / brute force:** An attacker obtains password hashes and computes candidate hashes locally, comparing each result with the stored hash. This avoids repeatedly submitting guesses to the real login service and can therefore evade online lockout controls. The number of guesses grows rapidly with password length and character-set size. The transcript illustrates trying strings such as `aaaaa`, `aaaab`, and `aaaac` until a candidate matches a stored hash; the demonstrated weak password is `password`.
- **Dictionary attack:** Rather than try every possible character combination, the attacker tries likely words and customized word lists, sometimes with substitutions such as `a` → `@` or `o` → `0`. Common choices such as `password`, `dragon`, `football`, `ninja`, and `letmein` are easy candidates to test. Context-specific word lists can target an organization or industry.
- **Online brute force:** Submits repeated guesses through the live login interface. Account lockout or rate-limiting can make this slower, but lockout behaviour varies and can itself be abused to deny access.
- **Social-engineering/credential phishing:** Tricks the user into supplying their password to a fake service or attacker-controlled page.

Defenses include long unique passwords or passphrases, password managers, MFA, rate limits, secure salted password hashing with an appropriate password-hashing algorithm, detection of reused/compromised credentials, and user awareness. Never store passwords as plain text. Lockout policies must be designed carefully because overly aggressive lockouts can themselves be abused to deny users access.

## 32. Insider Threats — Objective 2.5

An **insider threat** comes from someone with legitimate access—such as an employee, contractor, or partner—whose actions or account can cause harm. The insider may act maliciously, misuse access, or cause damage accidentally. A compromised insider account can produce similar effects even when the legitimate user is unaware.

Risk reduction includes least privilege, separation of duties, access reviews, monitoring and logging, clear acceptable-use policies, data-loss-prevention controls, and timely account removal when a person's role changes or employment ends. Controls should focus on behaviour and access rather than assuming every insider is malicious.

## 33. SQL Injection — Objective 2.5

**SQL injection** occurs when an application incorporates untrusted input into a database query in a way that lets the input alter the query's intended meaning.

An attacker may submit specially crafted values into a login form, search field, URL parameter, or other input point. If the application concatenates that input directly into SQL, the database may interpret it as part of the command rather than as ordinary data. Depending on the application's permissions and database configuration, consequences may include bypassing authentication, reading unauthorized data, changing records, or deleting data.

The transcript demonstrates the concept using the intentionally vulnerable WebGoat training application. A normal test user (`Smith`) submits an employee name and a separate authentication value/TAN. The application shows the expected record. The lesson then enters a crafted value into the employee-name field—conceptually, an expression like `' OR 1=1;--`—and the vulnerable query returns records for many users instead of only the expected record. The example is for understanding the failure mode: untrusted user input changes the SQL logic rather than being handled as data.

**Additional Clarification:** Defensive practices include parameterized queries/prepared statements, safe query APIs, input validation, least-privilege database accounts, careful error handling, and security testing. Input validation is useful, but it should not be the only defence against injection; parameterization is a central safeguard.

## 34. Cross-Site Scripting (XSS) — Objective 2.5

**Cross-Site Scripting (XSS)** is a web application vulnerability in which an attacker causes malicious script—often JavaScript—to execute in another user's browser in the security context of a trusted site. This can expose information available to the page or session, alter page behaviour, or take actions as the signed-in user where browser and application protections permit.

### 34.1 Reflected XSS

In a **reflected XSS** attack, malicious input is delivered to a web application and reflected in the response without being handled safely. A victim may be tricked into opening a crafted URL or submitting input. The malicious script runs as part of the response viewed by that victim.

### 34.2 Stored/persistent XSS

In a **stored XSS** attack, the malicious script is saved by the application—for example in a comment, social-media post, profile field, or other content—and executes when users later visit the affected page. Because the content is persisted, multiple visitors can be affected, potentially without each visitor receiving a separate malicious link.

### 34.3 Potential impact and prevention

The transcript demonstrates a script designed to expose browser session information and explains that an attacker who obtains an authenticated session token may act as the user. The real impact depends on cookie protections, session design, browser policies, and the application's controls.

The transcript recommends caution with untrusted links, keeping browsers and applications updated, and using reputable security protections. **Additional Clarification:** Application developers can reduce XSS risk through context-aware output encoding/escaping, safe handling of untrusted HTML, and by avoiding unsafe insertion of user-controlled content into script or page contexts. Secure cookie settings such as `HttpOnly`, `Secure`, and appropriate `SameSite` attributes, plus a Content Security Policy (CSP), can provide defence in depth; they do not replace fixing vulnerable application code.

Disabling JavaScript entirely may break many modern sites and is not a substitute for correcting a vulnerable application. The Subaru example in the lesson illustrates the risk of session tokens that do not expire or are otherwise inadequately protected: a researcher identified an XSS vulnerability and the vendor addressed it; the transcript says it was not exploited by attackers.

## 35. Business Email Compromise (BEC) — Objective 2.5

**Business Email Compromise (BEC)** is a targeted social-engineering attack in which an attacker impersonates or compromises a trusted business email identity to influence someone into transferring money, changing account details, buying items, or disclosing sensitive information.

### 35.1 Common scenarios

- **Real-estate wire fraud:** A victim receives a convincing email that appears to come from a title/closing company and provides fraudulent wire-transfer instructions. The victim sends money to the attacker rather than the legitimate recipient.
- **Executive impersonation:** An employee receives a message apparently from the CEO asking them to buy gift cards for employee rewards and send the codes to the supposed executive. The real recipient is an attacker.
- **Payroll/direct-deposit change:** An attacker uses an impersonated or compromised email account to request that payroll change an employee's bank details, redirecting wages to the attacker's account.
- **Vendor compromise:** A legitimate vendor's email account is compromised, allowing the attacker to send believable messages from a trusted address.
- **Lookalike domains:** An attacker registers a domain that resembles a legitimate sender's domain, such as a subtle misspelling, hoping the recipient will not notice.

### 35.2 How a BEC attack develops

The attacker identifies a target using company information or social media, learns about the target's role and relationships, and develops a believable communication context. The attacker may exchange ordinary small-talk or project-related messages to build trust before sending the fraudulent request. If successful, the attacker may repeat the tactic against the same victim or other employees.

Spear phishing is common because the attacker needs a person who can transfer money or access valuable information. Accounting/payroll teams and employees involved with purchasing or vendors may need targeted training.

### 35.3 Prevention and response

- Verify payment instructions and bank-detail changes by calling a known, trusted number or using another independent channel.
- Confirm unusual executive requests with the executive or an established assistant/contact.
- Treat urgency, secrecy, and pressure to bypass normal procedures as warning signs.
- Inspect sender domains, reply-to fields, and unusual language, but do not rely on spelling errors alone—highly convincing messages may contain few obvious clues.
- Report suspected BEC quickly to IT/security, finance, and the relevant financial institution so that attempted transfers may be stopped or recalled.
- Use MFA, protect mailboxes, and apply appropriate email filtering and account monitoring.

A single independent verification call can stop a fraudulent transaction that appears convincing in the inbox.

## 36. Supply Chain Attacks — Objective 2.5

A **supply chain attack** compromises a supplier, service provider, development process, hardware component, or software update in order to reach downstream organizations that trust that supplier or product.

Organizations depend on many providers: network and utility services, payroll companies, cleaning contractors, HVAC vendors, software developers, hardware manufacturers, and more. A provider may have access to a customer network or portal; if the provider is compromised, that access can become an attack path into the customer environment.

### 36.1 Third-party and vendor risk

Organizations may require suppliers to meet security standards and allow security audits. They should restrict vendor access to the systems and data required for the vendor's work, segment vendor access from sensitive internal services, and monitor vendor accounts and remote connections.

### 36.2 Target retail breach example

The transcript describes the 2013 Target breach as a vendor-related compromise. An HVAC provider was infected through a malicious email, and attackers obtained VPN credentials associated with that provider. Those credentials were used to access Target's vendor resources. At the time, network segmentation was insufficient to isolate the vendor network from point-of-sale systems; the attackers reached POS terminals and collected payment-card data. The incident illustrates that a trusted supplier can become a route into a customer's environment and that segmentation limits how far a compromise can spread.

### 36.3 Hardware, software, and updates

Supply-chain risks include counterfeit or modified network hardware, compromised software dependencies, malicious code inserted into open-source or commercial software, and untrusted updates. Code signing can help verify provenance and integrity, but it is not a complete guarantee if the signing or build process itself is compromised.

### 36.4 SolarWinds Orion example

The transcript describes the SolarWinds Orion compromise: malicious code was inserted into software during the vendor's development/build process before the software was digitally signed and distributed. The compromise affected many customers, including large companies and government organizations. The transcript gives March and June 2020 for malicious code additions and December 2020 for discovery. The incident demonstrates why a signed update from a trusted vendor can still be dangerous if the vendor's build or delivery chain is compromised.

Controls include supplier assessment, limited privileges, segmentation, secure development and build pipelines, verification of updates, monitoring for unusual behaviour, and incident-response processes that account for third-party compromise.

## 37. Security Vulnerabilities and Secure Operations — Objective 2.5

### 37.1 Standard Operating Environment (SOE)

A **Standard Operating Environment (SOE)** is a standardized and approved baseline for organizational devices. It typically specifies supported hardware, OS versions, applications, configurations, and required security controls. Standardization makes systems easier to update, manage, troubleshoot, and secure.

A device that falls outside the approved configuration is **non-compliant**. It may have unapproved software, missing patches, unsupported hardware, or weaker settings, creating a path for attackers.

### 37.2 Compliance monitoring

Organizations may use a combination of controls to find or prevent non-compliant devices:

- Active Directory and Group Policy to enforce configuration settings.
- Next-generation firewalls and application controls to monitor or restrict network traffic and application use.
- Network discovery and security scans to identify devices that should not be present.
- Device-management and endpoint security tools to check patch state and other configuration requirements.

A device should be checked against the organization's approved baseline before being allowed to access sensitive resources.

### 37.3 Patching and Patch Tuesday

Unpatched systems may retain known vulnerabilities that attackers can exploit. The transcript describes **Microsoft Patch Tuesday** as the second Tuesday of each month, when Microsoft commonly publishes updates. Release schedules and emergency updates can vary.

When a patch is released, defenders must evaluate and deploy it while attackers may study the fix and develop exploits. Large organizations need a repeatable process to test, prioritize, deploy, and verify updates across hundreds or thousands of endpoints. Missing even one device may leave a gap in the security posture.

A typical patch-management workflow includes:

1. Inventory the devices, applications, and OS versions in scope.
2. Review the update and its security impact.
3. Test against a representative set of systems and business applications.
4. Prioritize based on severity, exposure, exploitability, and operational risk.
5. Deploy promptly through a managed mechanism.
6. Confirm success and identify systems that missed the update.
7. Monitor for issues and improve the process.

### 37.4 Troubleshooting without leaving systems insecure

Some legitimate troubleshooting tasks may require temporarily disabling antivirus or a firewall to identify whether it contributes to a problem. This should be a controlled, time-limited measure—not the default solution for compatibility problems.

After testing, restore the original protection or implement an automated process that re-enables it. Longer-term, investigate the root cause so the application and security controls can coexist. Leaving protection off after troubleshooting creates avoidable exposure.

### 37.5 End of Life (EOL) and End of Service Life (EOSL)

The transcript distinguishes:

- **End of Life (EOL):** A product has reached a lifecycle milestone; the vendor may stop selling it while some support or updates continue for a defined period.
- **End of Service Life (EOSL):** The vendor no longer provides ordinary support or updates, making it unlikely that newly discovered security vulnerabilities will receive fixes.

Exact terminology varies between vendors, so use the actual lifecycle policy for the relevant OS or product. Some large customers may have access to paid extended support, but this is not universal. Systems without security support should be replaced or isolated according to organizational risk requirements.

### 37.6 BYOD and mobile device risk

**BYOD (Bring Your Own Device)** means an employee uses a personally owned device for work. This creates a shared environment containing personal and corporate data, which must be handled without unnecessarily exposing either side.

MDM or related management controls can apply required security settings, restrict permitted applications, monitor compliance, separate work data, and remove corporate data when the employee leaves or the device is retired. The transcript also notes remote wipe capability; administrators must distinguish a selective corporate-data wipe from a full-device wipe and apply the organization's policy appropriately.

### 37.7 Final security operations principles

- Keep operating systems, applications, drivers, and anti-malware protection updated.
- Use approved and supported systems, and find devices that are outside the standard environment.
- Apply least privilege, MFA, access reviews, and sensible network segmentation.
- Verify high-risk requests through trusted channels.
- Maintain backups and known-good system images, and test recovery procedures.
- Keep security controls enabled; if a control is disabled temporarily for troubleshooting, restore it immediately.
- Track vendor support dates and plan migrations before systems become unsupported.
- Treat suppliers, updates, and external services as part of the overall attack surface.

## 38. Transcript Accuracy and Context Notes

These notes preserve the instructional content while flagging the main places where the transcript itself appears to use a transcription error, an overly broad claim, or a version-dependent statement:

- **PXE** is the correct expansion for Preboot Execution Environment; “pixie” is a pronunciation, not the spelling of the acronym.
- **ReFS** means Resilient File System. The transcript once renders it as “FeFS.”
- **APFS** became the standard file system with macOS High Sierra (10.13); the transcript's `10.12.4` reference appears incorrect.
- NTFS read/write support varies by OS and installed software. Native macOS NTFS support should not be assumed to include writing.
- UEFI Secure Boot helps protect the boot process but does not by itself eliminate all rootkits or malware.
- Capacity ceilings, edition features, Windows lifecycle details, interface paths, and application names change by Windows version and licence. Treat explicit limits in the lesson as the figures taught in the transcript, not universal limits for all releases.
- The Windows 10 support date given in the lesson is **October 14, 2025** for the ordinary Home/Pro support timeline referenced there. Confirm the exact support status for any particular edition and extended-support arrangement before making a deployment decision.
- In the alternate IPv4 configuration example, `10.1.10.102` and `10.1.1.102` are different addresses; the correct value must match the subnet actually in use.
- A full format is not equivalent to every type of secure erase for every device. Use a storage-device-appropriate secure sanitization method when data confidentiality requires it.
