# Secure TrueNAS Home NAS Deployment

**Project 01 | Home Lab Portfolio**  
**Initial Deployment:** July 2026  
**Power Management Expansion:** August 2026  
**Focus Areas:** Storage Administration · Networking · Access Management · Infrastructure Security

---

## Project Overview

This project focused on repurposing a Dell OptiPlex 780 into a secure, centralized network-attached storage (NAS) server using TrueNAS Community Edition.

My objective was to establish a functional storage environment that provided redundant storage, data encryption, centralized file sharing, granular access controls, cross-platform accessibility, and secure remote connectivity.

I designed a simulated household environment to develop practical experience with local identity administration, group-based permissions, and centralized storage management.

Following the initial deployment in July 2026, I expanded the infrastructure in August 2026 to address operational power consumption through an on-demand remote power management solution using a Raspberry Pi 3.

This project serves as the foundation of my progressively expanding home lab infrastructure.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Hardware Specifications](#hardware-specifications)
- [Technologies Used](#technologies-used)
- [Phase 1: Hardware and Storage Deployment](#phase-1-hardware-and-storage-deployment)
- [Phase 2: Network and Access Management](#phase-2-network-and-access-management)
- [Phase 3: Secure Remote Access and Validation](#phase-3-secure-remote-access-and-validation)
- [Phase 4: Power Management Expansion](#phase-4-power-management-expansion)
- [Challenges and Troubleshooting](#challenges-and-troubleshooting)
- [Testing and Validation](#testing-and-validation)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Conclusion](#project-conclusion)
- [Infrastructure Expansion](#infrastructure-expansion)

---

## Project Objectives

- Repurpose existing computer hardware into a dedicated NAS server.
- Implement redundant storage with single-drive fault tolerance.
- Protect stored data through encryption.
- Establish persistent network connectivity.
- Implement centralized SMB file sharing.
- Configure local user accounts and group-based access controls.
- Implement dataset-level ACLs and permission inheritance.
- Apply the principle of least privilege.
- Validate file access across Windows and iOS devices.
- Enable secure remote access without public SMB port forwarding.
- Reduce unnecessary NAS operating time through on-demand remote power management.

---

## Infrastructure Architecture

The infrastructure consists of a dedicated TrueNAS server, an external three-drive storage enclosure, local and remote client devices, and an always-on Raspberry Pi responsible for remote power management.

Tailscale provides encrypted remote connectivity, while SMB provides authenticated access to network file shares.

The Raspberry Pi communicates with the NAS over the local network using Wake-on-LAN for remote startup and authenticated HTTPS API requests for remote shutdown.

The original NAS deployment operated as a standalone storage environment using local identities and groups.

**Architecture Documentation**

[View Infrastructure Architecture Diagram (PDF)](diagrams/TrueNAS-Infrastructure-Architecture.pdf)

---

## Hardware Specifications

### 🖥️ Primary NAS Server

**Dell OptiPlex 780**

Dedicated network-attached storage server running TrueNAS Community Edition.

### 💾 Storage Subsystem

**Hitachi Ultrastar A7K1000**

3 × 1 TB drives · 7,200 RPM · SATA II

Connected through a three-bay USB 3.0 storage enclosure.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Raw Capacity</strong><br>
      <h3>3 TB</h3>
    </td>
    <td align="center" width="50%">
      <strong>Usable Capacity</strong><br>
      <h3>~1.75 TiB</h3>
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Redundancy</strong><br>
      <h3>RAID-Z1</h3>
    </td>
    <td align="center">
      <strong>Encryption</strong><br>
      <h3>AES-256-GCM</h3>
    </td>
  </tr>
</table>

### 🔌 Power Management Host

**Raspberry Pi 3**

Dedicated, always-on remote power management host running Raspberry Pi OS.

| Operating Mode | Estimated Power Consumption |
|:---:|:---:|
| Always-on | ~2 W idle (estimated)|

---

## Technologies Used

| Technology | Purpose |
|:---|:---|
| TrueNAS Community Edition | NAS operating system and administration |
| ZFS | Storage and filesystem management |
| RAID-Z1 | Storage redundancy |
| AES-256-GCM | Data-at-rest encryption |
| SMB | Network file sharing |
| ACLs | Granular filesystem access control |
| TCP/IP | Network connectivity |
| Tailscale | Encrypted remote connectivity |
| Raspberry Pi OS | Power management host operating system |
| Wake-on-LAN | Remote system startup |
| REST API | Remote system shutdown |
| HTTPS | Encrypted API communication |
| Flask | AI-generated power management interface |
| systemd | Application service management |
| SSH | Remote administration and troubleshooting |
| Cron | Experimental inactivity-based shutdown |
| Windows | Desktop client validation |
| iOS | Mobile client validation |

---

## Phase 1: Hardware and Storage Deployment

### Hardware Preparation

I researched NAS-compatible operating systems and identified suitable hardware for the deployment.

I sourced three matching Hitachi Ultrastar A7K1000 hard drives and a three-bay USB 3.0 storage enclosure. Matching drive specifications provided consistent capacity and performance characteristics throughout the storage array.

I removed the existing Linux installation from the Dell OptiPlex 780 to repurpose the computer as a dedicated NAS server.

### Operating System Deployment

OpenMediaVault was initially selected as the NAS operating system. However, an unresolved authentication issue prevented reliable access to its management interface.

After troubleshooting the issue, I transitioned to TrueNAS Community Edition.

I also encountered difficulties with the initial bootable installation media. After changing the installation media creation utility, I successfully booted the installer and completed the TrueNAS installation.

I then accessed its web-based management interface to configure the storage environment.

### Storage Pool Configuration

I configured a three-drive ZFS RAID-Z1 storage pool.

RAID-Z1 distributes data and parity across participating drives, allowing the storage pool to tolerate the failure of a single drive.

Storage redundancy was implemented through ZFS rather than hardware RAID.

The resulting storage pool provided approximately 1.75 TiB of reported usable capacity.

### Storage Encryption

I enabled AES-256-GCM encryption to protect stored data at rest and securely retained the associated recovery key.

### Storage Health Validation

I reviewed the storage pool and individual disk health information following configuration.

The reported health checks showed no errors at the time of validation.

---

## Phase 2: Network and Access Management

### Static IP Configuration

I configured a static IPv4 address to ensure consistent access to the NAS and its SMB file shares.

During configuration, I identified an overlap between the initially selected static address and the router's DHCP allocation range.

I corrected the addressing configuration and subsequently verified its persistence following a system reboot.

### Identity and Access Management Design

I designed a simulated household storage environment to develop practical experience with local identity administration, group-based permissions, and centralized file sharing.

<table>
  <tr>
    <td align="center" width="33%">
      <h2>8</h2>
      Local Users
    </td>
    <td align="center" width="33%">
      <h2>4</h2>
      Shared-Access Groups
    </td>
    <td align="center" width="33%">
      <h2>7</h2>
      Storage Datasets
    </td>
  </tr>
</table>

Family relationships were used to model different access requirements within the simulated environment.

Each user received individual SMB credentials. Ordinary users were not granted SSH or system administration privileges.

Administrative access remained separate from ordinary file-sharing access.

### User and Group Administration

Four shared-access groups were created to simplify permission administration and organize users according to their storage access requirements.

| Group | Membership | Purpose |
|:---|:---:|:---|
| Family | 8 users | Family-wide shared storage |
| Parents | 2 users | Shared parental storage |
| Siblings | 2 users | Shared sibling storage |
| Relatives | 4 users | Shared relative storage |

These groups supplemented the default individual primary groups associated with each local user account.

### Group Membership Structure

| Simulated User | Family | Parents | Siblings | Relatives |
|:---|:---:|:---:|:---:|:---:|
| Primary User | ✓ | — | ✓ | — |
| Sibling | ✓ | — | ✓ | — |
| Mother | ✓ | ✓ | — | — |
| Father | ✓ | ✓ | — | — |
| Grandmother | ✓ | — | — | ✓ |
| Grandfather | ✓ | — | — | ✓ |
| Aunt | ✓ | — | — | ✓ |
| Uncle | ✓ | — | — | ✓ |

**Legend:** ✓ = Group membership · — = Not a member

All eight users belonged to the Family group, while additional group memberships determined access to restricted shared storage resources.

### Dataset Organization

I created seven separate datasets directly beneath the ZFS storage pool using the SMB dataset preset.

The dataset structure accommodated both individual and shared storage requirements.

```text
ZFS Storage Pool
│
├── Family Shared Storage
├── Dad Stuff
├── Mom Stuff
├── Mom and Dad Shared Stuff
├── Sibling Stuff
├── Shared Sibling Stuff
└── Relative Stuff
```

### Access Control Implementation

I implemented dataset-level access control lists (ACLs) to enforce individual and group-based storage restrictions.

The access management model incorporated:

- Individual user authentication.
- Group-based authorization.
- Parent-path traversal.
- Dataset-level access restrictions.
- Permission inheritance.
- Separation of administrative and ordinary user privileges.

This approach simplified permission administration while enforcing the principle of least privilege.

### Parent-Path Traversal

An important consideration during permission configuration was allowing users to navigate through the parent storage path without granting unrestricted access to the storage pool.

The parent-level access model provided the Family group with Traverse/Execute permissions, allowing all eight users to navigate through the parent path to their authorized datasets.

Traverse permissions permit navigation through a directory without independently granting permission to list, read, modify, or create content within that directory.

The intended parent-level permission was limited to the storage pool root and did not inherit across the underlying datasets.

Dataset-level ACLs independently controlled access to individual and shared storage resources.

| Resource | Authorized Principal | Intended Permission | Scope |
|:---|:---|:---|:---|
| Storage Pool Root | Family | Traverse/Execute only | Parent only |
| Shared Datasets | Assigned groups | Modify | Dataset and inherited content |
| Personal Datasets | Assigned users | Private read/write | Owner-restricted |

This layered access model allowed users to reach authorized storage resources without granting unrestricted access to the parent storage pool.

### Dataset Permission Structure

Shared datasets were assigned group-based Modify permissions, while personal datasets were restricted to their assigned users.

| Dataset | Authorized Principal | Intended Access |
|:---|:---|:---|
| Family Shared Storage | Family | Allow · Modify · Inherit |
| Dad Stuff | Father | Private read/write |
| Mom Stuff | Mother | Private read/write |
| Mom and Dad Shared Stuff | Parents | Allow · Modify · Inherit |
| Sibling Stuff | Sibling | Private read/write |
| Shared Sibling Stuff | Siblings | Allow · Modify · Inherit |
| Relative Stuff | Relatives | Allow · Modify · Inherit |

### Modify Permissions and Inheritance

Modify-level permissions allowed authorized users to perform routine file operations within their assigned storage resources, including:

- Reading and listing content.
- Creating files and directories.
- Writing and editing files.
- Deleting authorized content.
- Traversing directories.

Modify permissions did not independently grant Full Control or ACL administration rights.

Permission inheritance extended the corresponding group-based access model to newly created files and subdirectories.

Personal datasets were restricted to their assigned users with owner-only read/write access.

### Effective Access Matrix

The following matrix illustrates the intended access model for ordinary users. Administrative access and overrides are excluded.

| User | Family Shared | Dad Private | Mom Private | Parents Shared | Sibling Private | Siblings Shared | Relatives Shared |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Primary User | ✓ | — | — | — | — | ✓ | — |
| Sibling | ✓ | — | — | — | ✓ | ✓ | — |
| Mother | ✓ | — | ✓ | ✓ | — | — | — |
| Father | ✓ | ✓ | — | ✓ | — | — | — |
| Grandmother | ✓ | — | — | — | — | — | ✓ |
| Grandfather | ✓ | — | — | — | — | — | ✓ |
| Aunt | ✓ | — | — | — | — | — | ✓ |
| Uncle | ✓ | — | — | — | — | — | ✓ |

**Legend:** ✓ = Authorized access · — = No authorized access

This access model demonstrated the principle of least privilege by limiting ordinary users to storage resources associated with their individual identities and group memberships.

### Initial SMB Testing

I configured SMB file sharing and tested access from two separate mobile devices using different local user accounts.

Both accounts successfully authenticated and uploaded files to their authorized storage locations.

---

## Phase 3: Secure Remote Access and Validation

### Windows SMB Connectivity

I connected to the NAS from a Windows laptop using SMB.

Testing confirmed that I could:

- Authenticate using an authorized local user account.
- Browse permitted network file shares.
- Access assigned storage resources.
- Retrieve a previously uploaded test file.
- Transfer files successfully.

### Permission Validation

I reviewed user accounts, group memberships, and dataset permissions to confirm that the intended access restrictions were applied.

Additional access-control testing was performed across the remaining datasets to validate authorized access and storage restrictions.

### Network Configuration Persistence

I rebooted the NAS and verified that the configured static IP address remained applied.

### Secure Remote Access

I installed and configured Tailscale on the NAS and client devices to establish encrypted remote connectivity without configuring public SMB port forwarding.

### Remote Access Validation

I tested connectivity from outside my home network and successfully validated the remote-access process:

1. Device authentication.
2. Encrypted Tailscale connectivity.
3. NAS reachability.
4. SMB user authentication.
5. Authorized file-share access.
6. Successful file transfers.

Direct access to the private LAN address was unavailable from the external connection without the VPN, while authenticated SMB access through Tailscale was successful.

The NAS was now accessible both locally and remotely through authenticated connections.

---

## Phase 4: Power Management Expansion

### Operational Challenge

Although the NAS was fully functional, continuous operation introduced concerns regarding unnecessary power consumption.

Because the infrastructure was designed for on-demand access, maintaining continuous operation was not necessary.

I explored methods of reducing unnecessary operating time while retaining remote accessibility.

### Power Management Design Evolution

The initial strategy focused on automatically shutting down the NAS following periods of inactivity.

Several approaches were explored, including:

- Cron-based inactivity detection.
- SMB connection monitoring.
- Idle-state tracking.
- Privileged shutdown commands.
- SSH-based remote command execution.

However, permission limitations, authentication issues, and inconsistent automated execution prevented the original approach from becoming reliable.

Rather than continuing with an unreliable implementation, I pivoted to an on-demand remote power management solution.

<p align="center">
  <img src="diagrams/B5E0F097-EA67-42E3-BF92-25C42FF75BE8.png" width="750" alt="Power Management Design Evolution">
</p>

The revised approach addressed the original operational objective without depending on automatic inactivity detection.

### Raspberry Pi Deployment

I introduced a Raspberry Pi 3 running Raspberry Pi OS as a dedicated, always-on power management host.

The Raspberry Pi was connected to the local network and configured with Tailscale, allowing it to remain remotely accessible while the NAS was powered down.

<p align="center">
  <img src="screenshots/IMG_4957.png" width="450" alt="Raspberry Pi physical deployment">
</p>

<p align="center">
  <em>Figure 1: Raspberry Pi 3 deployed as the dedicated power management host.</em>
</p>

### Operating Environment

The Raspberry Pi provided the operating environment for the remote power management solution.

<p align="center">
  <img src="screenshots/IMG_4958.png" width="650" alt="Raspberry Pi desktop environment">
</p>

<p align="center">
  <em>Figure 2: Raspberry Pi desktop environment during deployment. A low-voltage warning is visible in the original photograph.</em>
</p>

### AI-Generated Web Interface

A lightweight Flask web application and supporting scripts were generated entirely by AI to provide a browser-based interface for remotely controlling the NAS.

The interface provided two primary functions:

- Wake the NAS remotely.
- Shut down the NAS remotely.

The application was configured as a systemd service to automatically start on the Raspberry Pi.

My contributions included infrastructure planning, configuration, deployment, integration, troubleshooting, and functional validation.

### Remote Startup: Wake-on-LAN

I configured the Dell OptiPlex to support Wake-on-LAN and configured the Raspberry Pi to transmit Wake-on-LAN magic packets over the local network.

This allowed the NAS to be powered on remotely through the web interface while the Raspberry Pi remained continuously available.

I tested the functionality multiple times, including from outside my home network.

<p align="center">
  <img src="screenshots/IMG_4959.png" width="750" alt="NAS startup validation">
</p>

<p align="center">
  <em>Figure 3: Dell OptiPlex 780 progressing through its boot sequence during remote startup testing.</em>
</p>

### System Availability Validation

Following startup, I verified that the TrueNAS management interface became accessible.

<p align="center">
  <img src="screenshots/IMG_4960.png" width="750" alt="NAS online status">
</p>

<p align="center">
  <em>Figure 4: TrueNAS management interface available following successful remote startup.</em>
</p>

### Remote Shutdown: TrueNAS REST API

Following unsuccessful attempts to establish reliable automated shutdown through SSH and scheduled inactivity detection, I transitioned to the TrueNAS REST API.

I generated an API credential through the TrueNAS management interface and configured the Flask application to communicate with the API through authenticated HTTPS requests.

After troubleshooting the request configuration and payload format, the application successfully initiated a clean system shutdown.

I allowed the NAS to complete its startup and initialization process before initiating shutdown.

Repeated testing confirmed that the NAS physically powered down following remotely initiated shutdown requests, rather than relying solely on the application's confirmation message.

<p align="center">
  <img src="screenshots/IMG_4961.png" width="750" alt="NAS shutdown validation">
</p>

<p align="center">
  <em>Figure 5: NAS following the documented remote shutdown test.</em>
</p>

### Final Power Management Workflow

<p align="center">
  <img src="diagrams/8BFBE23A-636A-4ACC-8CAF-BCB47E539018.png" width="750" alt="Final Power Management Workflow">
</p>

The Raspberry Pi remained available while the NAS was powered down, allowing subsequent remote startup requests.

The final implementation provided manual, on-demand remote power management rather than automatic inactivity-based shutdown.

---

## Challenges and Troubleshooting

### Issue 1: OpenMediaVault Authentication Failure

**Problem:** An unresolved login issue prevented reliable management access.

**Resolution:** Transitioned to TrueNAS Community Edition and successfully established access to its management interface.

### Issue 2: Bootable Installation Media

**Problem:** The initial installation media did not successfully boot the TrueNAS installer.

**Resolution:** Changed the installation media creation utility and successfully completed installation.

### Issue 3: Static IP Address and DHCP Overlap

**Problem:** The initially selected static IP address overlapped with the router's DHCP allocation range.

**Resolution:** Corrected the addressing configuration and verified persistence following a system reboot.

### Issue 4: Parent-Path Traversal and Dataset Access

**Problem:** Users needed to navigate through the parent storage path without receiving unrestricted access to the storage pool.

**Resolution:** Addressed parent-path traversal requirements while maintaining dataset-specific access restrictions. The access model combined parent-only traversal permissions with individual and group-based dataset ACLs.

### Issue 5: Automated Inactivity-Based Shutdown

**Problem:** Experimental cron-based shutdown encountered Linux permission issues, privileged execution limitations, and unreliable inactivity detection.

**Resolution:** Discontinued the unreliable automatic inactivity-based approach in favor of manually initiated remote shutdown.

### Issue 6: SSH-Based Remote Shutdown

**Problem:** Remote SSH-based shutdown encountered authentication and automated execution issues.

Manually issuing a privileged shutdown command through the TrueNAS web shell was successful, but remote SSH execution did not provide consistently reliable results.

**Resolution:** Transitioned to the TrueNAS REST API.

### Issue 7: API Request Configuration

**Problem:** Initial API requests required adjustments to the communication protocol and request payload.

**Resolution:** Configured authenticated HTTPS requests, corrected the request payload, and verified successful remote shutdown through repeated physical validation.

### Issue 8: Independent Storage Enclosure Power

**Problem:** The external storage enclosure uses an independent power supply and manual power switch. Remote shutdown of the NAS host does not automatically remove power from the enclosure.

**Outcome:** Independent enclosure power management was identified as a future improvement. A remotely controlled smart plug was considered.

---

## Testing and Validation

### Storage and Network Validation

| Validation Test | Result |
|:---|:---:|
| TrueNAS installation | ✅ Passed |
| Storage pool configuration | ✅ Passed |
| Storage health checks | ✅ Passed |
| Storage encryption configuration | ✅ Passed |
| Static IP configuration | ✅ Passed |
| Static IP persistence after reboot | ✅ Passed |

### Identity and File-Sharing Validation

| Validation Test | Result |
|:---|:---:|
| Individual user authentication | ✅ Passed |
| Group membership review | ✅ Passed |
| Group-based access control | ✅ Passed |
| Dataset permission validation | ✅ Passed |
| Windows SMB connectivity | ✅ Passed |
| iOS SMB connectivity | ✅ Passed |
| File transfer testing | ✅ Passed |
| External Tailscale connectivity | ✅ Passed |
| Remote SMB access | ✅ Passed |

### Power Management Validation

| Validation Test | Result |
|:---|:---:|
| Remote access to Raspberry Pi | ✅ Passed |
| Wake-on-LAN startup | ✅ Passed |
| Repeated remote startup | ✅ Passed |
| Authenticated API shutdown | ✅ Passed |
| Repeated remote shutdown | ✅ Passed |
| Physical shutdown confirmation | ✅ Passed |
| Automatic inactivity-based shutdown | Discontinued |
| Independent enclosure power management | Future improvement |

Testing results reflect project-level functional validation.

Single-drive fault tolerance was provided by the configured RAID-Z1 storage design.

Photographic documentation was captured primarily during the final power management expansion.

---

## Security Considerations

Security was incorporated throughout the deployment through the following measures:

- AES-256-GCM encryption for stored data.
- Secure retention of encryption recovery material.
- Individual user authentication.
- Separation of administrative and file-sharing access.
- Group-based access management.
- Dataset-level ACL restrictions.
- Least-privilege access design.
- Parent-path traversal without unrestricted parent-level access.
- Permission inheritance for authorized shared storage.
- Encrypted remote connectivity through Tailscale.
- Avoidance of public SMB port forwarding.
- Authenticated HTTPS API communication.

### API Security Considerations

Certificate verification was bypassed during experimental API testing involving a self-signed certificate.

Proper certificate validation would be required in a hardened implementation.

### Storage Redundancy and Backup

RAID-Z1 provides storage redundancy but does not replace an independent backup strategy.

### Sensitive Information

Credentials, encryption recovery keys, API credentials, and private network identifiers are intentionally excluded from the written documentation.

---

## Future Improvements

- Independent remote power management for the external storage enclosure.
- Further investigation of reliable automated inactivity-based shutdown.
- Proper certificate validation for API communication.
- Improved monitoring and operational alerting.
- Measurement of actual power consumption and energy savings.
- Implementation of an independent backup solution.
- Investigation of the Raspberry Pi low-voltage warning.

Any future independent power control for the external storage enclosure would need to occur only after a clean NAS shutdown.

---

## Skills Demonstrated

### Infrastructure and Storage

- Physical hardware deployment and repurposing
- NAS installation and administration
- Bootable installation media creation and troubleshooting
- ZFS storage configuration
- RAID and storage redundancy concepts
- Data-at-rest encryption
- Storage health validation

### Networking and Security

- TCP/IP network configuration
- Static IP address management
- DHCP addressing considerations
- SMB file-sharing configuration
- Cross-platform connectivity testing
- Secure remote access implementation
- VPN-based connectivity
- Least-privilege access design

### Identity and Access Management

- Local user administration
- Group-based access management
- Dataset organization
- ACL configuration
- Parent-path traversal
- Permission inheritance
- Individual and shared storage authorization
- Access-control validation

### Systems Administration and Integration

- Linux-based infrastructure integration
- Raspberry Pi deployment and configuration
- Service management
- Wake-on-LAN configuration
- API authentication and integration
- Integration of AI-generated application components
- Operational power management

### Technical Troubleshooting

- Operating system deployment troubleshooting
- Network addressing troubleshooting
- Filesystem permission troubleshooting
- Authentication troubleshooting
- API request configuration
- Iterative infrastructure design
- Functional testing and validation
- Technical documentation

---

## Project Conclusion

This project successfully transformed existing computer hardware into a functional, encrypted, redundant, and remotely accessible NAS infrastructure.

The original deployment established centralized storage, encryption, granular access controls, and cross-platform file sharing within a simulated household environment consisting of eight local users, four shared-access groups, and seven storage datasets.

The access management implementation strengthened my understanding of individual authentication, group-based authorization, filesystem permissions, parent-path traversal, permission inheritance, and the principle of least privilege.

The subsequent power management expansion demonstrated an iterative approach to infrastructure troubleshooting.

When automatic inactivity-based shutdown proved unreliable, I adapted the design to implement and validate on-demand remote startup and shutdown through a Raspberry Pi, Tailscale, Wake-on-LAN, and the TrueNAS REST API.

Beyond the technical implementation, this project strengthened my understanding of infrastructure administration, storage management, network security, systems integration, and systematic troubleshooting.

The functional objectives within the revised project scope were successfully implemented and validated.

---

## Infrastructure Expansion

This project represents the first stage of my progressively expanding home lab infrastructure.

The next project, **Backrooms.local Small Office Project | Active Directory Home Lab**, builds upon this foundation by introducing centralized domain authentication, directory services, Group Policy, and domain-integrated file sharing.

Subsequent projects further expand the environment through Linux server administration and hybrid cloud identity and access management.

---

<p align="center">
  <a href="https://github.com/whoami-tylerjackson01/Backrooms.local-Small-Office-AD-Home-Lab">Next Project: Backrooms.local Small Office AD Home Lab ➡</a><br>
  <a href="https://github.com/whoami-tylerjackson01/whoami-tylerjackson01/blob/main/README.md">Return to Main Portfolio
  </a>
</p>
