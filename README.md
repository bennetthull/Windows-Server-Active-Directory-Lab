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

## Skills Demonstrated

### Active Directory
- Installed and configured Active Directory Domain Services (AD DS).
- Promoted Windows Server to a domain controller.
- Created and organized Organizational Units (OUs).
- Managed domain user accounts and security group membership.
- Verified domain controller health and directory services.

### DNS and DHCP
- Configured DNS for the Active Directory domain.
- Verified hostname resolution using `nslookup`.
- Installed and configured the DHCP Server role.
- Created and activated a DHCP scope.
- Configured DHCP DNS options and verified client lease information.

### Group Policy
- Used Group Policy Management to configure a drive-mapping policy.
- Configured policy targeting for designated users.
- Verified the mapped network drive on the client.

### File Sharing and Permissions
- Created a network file share.
- Configured share and NTFS permissions.
- Tested access using authorized and restricted accounts.
- Verified successful access and expected access-denied behavior.

### PowerShell and Troubleshooting
- Used PowerShell to inspect network configuration and manage Active Directory objects.
- Queried network adapters and domain information.
- Used `dcdiag` to validate domain controller health.
- Investigated directory service and replication-related diagnostic warnings.

## Featured Screenshots

### Lab Infrastructure

![VirtualBox environment](screenshots/featured/01-virtualbox-environment.png)

![Network configuration](screenshots/featured/02-network-configuration.png)

### Windows Server and Active Directory

![AD DS role installation](screenshots/featured/03-server-roles.png)

![Domain controller deployment](screenshots/featured/04-domain-controller.png)

![DNS validation](screenshots/featured/05-dns-validation.png)

![Active Directory OU structure](screenshots/featured/06-active-directory-structure.png)

![Security group membership](screenshots/featured/07-user-and-group-management.png)

### Group Policy and Administration

![Group Policy drive mapping configuration](screenshots/featured/08-group-policy-management.png)

![File share and NTFS permissions](screenshots/featured/09-powershell-administration.png)

![Domain controller advertising test](screenshots/featured/10-domain-validation.png)

### File Sharing Validation

![Successful network share access](screenshots/featured/11-successful-network-share-access.png)

![Restricted network share access](screenshots/featured/12-restricted-network-share-access.png)

## Project Goals and Takeaways

This lab provided hands-on experience with the deployment and administration of a Windows Server domain environment. It reinforced the relationship between Active Directory, DNS, DHCP, Group Policy, user authentication, and network resource permissions.

It also provided practical troubleshooting experience through configuration testing, PowerShell administration, and domain controller diagnostics.

## Technologies Used

- Windows Server 2025
- Windows 11 Education
- Active Directory Domain Services
- DNS
- DHCP
- Group Policy Management
- PowerShell
- NTFS and Share Permissions
- Oracle VirtualBox
