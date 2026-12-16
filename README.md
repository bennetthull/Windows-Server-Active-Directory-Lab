# Windows Server 2025 — Active Directory Home Lab

A hands-on Windows Server 2025 home lab built in Oracle VirtualBox to develop practical skills in Windows Server administration, Active Directory, DNS, DHCP, Group Policy, PowerShell, and network file sharing.

## Project Overview

This project involved building and configuring a small Windows domain environment from the ground up. A Windows Server 2025 virtual machine was deployed as a domain controller, with a Windows 11 client used to test domain services, network connectivity, authentication, and resource access.

The lab was designed to simulate foundational tasks performed by IT support technicians and junior systems administrators in a Windows-based business environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Education |
| Domain Controller | DC01 |
| Domain | lab.local |
| Client Computer | Client01 |
| Server IP | 192.168.10.10 |
| Client IP | 192.168.10.100 |
| Virtual Network | Internal Network (labnet) |

The server uses separate NAT and internal network adapters. The internal network provides communication between the domain controller and client.

## Featured Technical Work

### 1. Virtual Infrastructure and Network Configuration

**01 — VirtualBox Environment**

![VirtualBox environment](screenshots/featured/01-virtualbox-environment.png)

The lab environment was built using Oracle VirtualBox, with separate virtual machines for the Windows Server and Windows 11 client. This provided an isolated environment for deploying and testing domain infrastructure.

**02 — Server Network Configuration**

![Network configuration](screenshots/featured/02-network-configuration.png)

Configured separate NAT and internal network adapters on the server. The internal adapter uses a static IP address of `192.168.10.10`, allowing the server to communicate with the client over the isolated lab network.

### 2. Windows Server and Active Directory

**03 — Active Directory Domain Services Installation**

![AD DS role installation](screenshots/featured/03-server-roles.png)

Installed the Active Directory Domain Services (AD DS) server role. This prepared the server for promotion to a domain controller and deployment of the `lab.local` domain.

**04 — Domain Controller Deployment**

![Domain controller deployment](screenshots/featured/04-domain-controller.png)

Promoted DC01 to a domain controller and established the `lab.local` Active Directory domain. This created the centralized directory environment used for managing domain identities and resources.

**05 — DNS Name Resolution**

![DNS validation](screenshots/featured/05-dns-validation.png)

Used `nslookup` to verify DNS resolution for `dc01.lab.local`. The hostname successfully resolved to `192.168.10.10`, confirming that the client could locate the domain controller through DNS.

**06 — Active Directory Organizational Units**

![Active Directory OU structure](screenshots/featured/06-active-directory-structure.png)

Created and organized Organizational Units (OUs) within Active Directory. OUs provide a structured way to organize users and computers and support administrative delegation and Group Policy application.

**07 — Security Group Management**

![Security group membership](screenshots/featured/07-user-and-group-management.png)

Created and managed Active Directory security group membership. Security groups provide a centralized way to assign permissions to multiple users instead of configuring access individually.

### 3. Group Policy and Resource Administration

**08 — Group Policy Drive Mapping**

![Group Policy drive mapping configuration](screenshots/featured/08-group-policy-management.png)

Configured a Group Policy drive-mapping preference through Group Policy Management. This demonstrates how administrators can centrally configure network resources for targeted users.

**09 — Network Share and NTFS Permissions**

![File share and NTFS permissions](screenshots/featured/09-powershell-administration.png)

Configured a network file share and its associated NTFS permissions. This demonstrates the relationship between shared-folder access and file-system permissions when controlling access to network resources.

**10 — Domain Controller Health Validation**

![Domain controller advertising test](screenshots/featured/10-domain-validation.png)

Used the `dcdiag` diagnostic utility to validate domain controller health. DC01 successfully passed the Advertising test, verifying that it was advertising itself as a domain controller.

### 4. File Sharing and Access Control Testing

**11 — Successful Network Share Access**

![Successful network share access](screenshots/featured/11-successful-network-share-access.png)

Tested access to the network share using an authorized domain account. Successful access confirmed that the configured permissions allowed the intended user to reach the shared resource.

**12 — Restricted Network Share Access**

![Restricted network share access](screenshots/featured/12-restricted-network-share-access.png)

Tested access using an account without the required permissions. Access was denied as expected, demonstrating that the configured access controls restricted unauthorized users.

## Additional Skills and Administration

Beyond the featured screenshots, the lab included:

- DHCP Server role installation and scope configuration.
- DHCP DNS option configuration and client lease verification.
- PowerShell-based network and Active Directory administration.
- Active Directory computer-account organization.
- Group Policy user targeting.
- Domain user authentication testing.
- FSMO role inspection and domain controller diagnostics.
- Client-side verification of automatically mapped network drives.

Additional screenshots and supporting evidence are organized in the `screenshots/additional/` directory.

## Technologies Used

- Windows Server 2025
- Windows 11 Education
- Oracle VirtualBox
- Active Directory Domain Services
- DNS
- DHCP
- Group Policy Management
- PowerShell
- NTFS and Share Permissions
- `dcdiag` and `nslookup`

## Project Takeaways

Building this environment provided hands-on experience deploying and administering a Windows domain from the ground up. It reinforced how Active Directory, DNS, DHCP, Group Policy, authentication, and file permissions work together in a managed network environment.

The project also provided practical experience with configuration validation, PowerShell administration, and troubleshooting. These are skills directly applicable to entry-level IT support and junior systems administration roles.
