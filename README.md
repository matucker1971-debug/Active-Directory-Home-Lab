# Active Directory Home Lab

## Project Overview

This project documents the design, configuration, and troubleshooting of a virtual Windows domain environment using Oracle VirtualBox, Windows Server 2022, and Windows 11 Pro.

The purpose of this hands-on lab was to develop practical IT support skills related to Active Directory administration, user and group management, Group Policy, DNS configuration, network connectivity, and common Tier 1 help desk troubleshooting tasks.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | Oracle VirtualBox 7.2.6 |
| Server Operating System | Windows Server 2022 Standard Evaluation |
| Client Operating System | Windows 11 Pro |
| Domain Name | adlab.test |
| NetBIOS Name | ADLAB |
| Domain Controller | DC01 |
| Network Type | NAT Network |
| Network Name | AD-Lab-Network |

## Technologies and Tools

- Windows Server 2022
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management
- PowerShell
- Oracle VirtualBox
- Active Directory Users and Computers

## Project Implementation

### 1. Virtual Machine Setup
- Created Windows Server 2022 and Windows 11 virtual machines.
- Configured the virtual network using VirtualBox.
- Established network connectivity between the virtual machines.

### 2. Active Directory Configuration
- Installed Active Directory Domain Services.
- Promoted Windows Server 2022 to a domain controller.
- Created a new Active Directory domain: `adlab.test`.
- Verified domain and DNS resolution.

### 3. User and Group Management
- Created the Help Desk Users organizational unit.
- Created a test user account.
- Created the Help Desk Support security group.
- Added the test user to the security group.
- Verified group membership and successful domain login.

### 4. Group Policy Configuration
- Created a custom Group Policy Object for account security.
- Configured minimum password length of 12 characters.
- Enabled password complexity requirements.
- Configured password history and expiration settings.
- Set account lockout threshold to 5 failed attempts.
- Configured a 15-minute account lockout duration.
- Refreshed Group Policy on the server and Windows 11 client.
- Verified the effective domain policy.

### 5. Help Desk Troubleshooting Exercises

Completed three troubleshooting scenarios:

**Scenario 1: Locked Active Directory Account**
- Identified a locked user account.
- Used PowerShell to locate the locked account.
- Unlocked the account and verified the result.

**Scenario 2: DNS Configuration Issue**
- Identified an incorrect DNS server configuration on the client.
- Corrected the DNS server address.
- Used `nslookup` to verify DNS resolution.

**Scenario 3: Shared Folder Access Denied**
- Created a shared folder on the domain controller.
- Reviewed share permissions.
- Updated permissions for the Help Desk Support group.
- Verified successful access to the shared folder.

## Skills Demonstrated

- Windows Server administration
- Active Directory user and group management
- Organizational Unit creation
- Group Policy configuration
- Password and account lockout policies
- DNS troubleshooting
- Network configuration and connectivity verification
- Shared folder and permission troubleshooting
- PowerShell command-line administration
- Technical documentation and problem-solving

## Project Documentation and Evidence

The repository includes a detailed project document and screenshots organized by implementation stage. The screenshots provide evidence of the configurations, verification steps, and troubleshooting exercises completed during the lab.
[View Active Directory Home Lab Project Documentation (PDF)](Documentation/Active-Directory-Home-Lab-Project.pdf)

### Screenshot Evidence

- [01 - Initial VM Screenshots](01%20-%20Initial%20VM%20Screenshots/)
- [02 - VM Configuration](02-VM%20Configuration/)
- [03 - AD Lab Network Configuration](03-AD-Lab-Network-Configuration/)
- [04 - Active Directory Setup](04-Active%20Directory%20Setup/)
- [05 - User and Group Management](05-User-and-Group-Management/)
- [06 - Group Policy](06%20-%20Group%20Policy/)
- [07 - Troubleshooting](07%20-%20Troubleshooting/)

## Project Outcome

Successfully built and tested a virtual Active Directory domain environment using Windows Server 2022 and a Windows 11 client.

This project provided hands-on experience with foundational Windows administration and common IT support tasks relevant to Tier 1 Help Desk and IT Support roles.
