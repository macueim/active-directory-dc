# Windows Active Directory Project

## Table of Contents
1. [Overall Architecture](#overall-architecture)
2. [Project Instructions](#project-instructions)
3. [Implementation Plan](#implementation-plan)
4. [Active Directory Concepts](#active-directory-concepts)
5. [License](#license)

---

## Overall Architecture

![alt text](images/overall_arch.png)

---

## Project Instructions

### Prerequisites

Before starting, prepare the following equipment and software:

- Oracle VirtualBox (with Extension Pack)
- Windows Server 2019 ISO file
- Windows 11 ISO file

**Downloads:**
- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Windows 11 ISO](https://www.microsoft.com/en-us/software-download/windows11)
- [Windows Server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019)

---

## Implementation Plan

### Part I: Lab Environment Setup

![alt text](images/impl_plan.png)

#### Virtualization Configuration

**Domain Controller (DC) - Windows Server 2019**
- **Adapter 1 (NAT):** Obtains IP address automatically from router
- **Adapter 2 (Internal Network):** Internal-only communication with static IP configuration
- **Bidirectional Features:** Clipboard and drag-drop enabled

> ⚠️ **Important:** Capture screenshots of all installed guest operating systems for backup and documentation.

---

### Part II: Domain Controller Configuration

#### 1. Windows Server Installation

1. Attach Windows Server 2019 ISO to the virtual machine
2. Select **Windows Server 2019 Standard Evaluation (Desktop Experience), 64-bit**
3. Perform custom installation on new virtual disk
4. Set Administrator password (e.g., `Password1`)
5. Press Ctrl + Alt + Del to sign in

#### 2. Guest Additions Installation

1. Navigate to **Devices** → **Insert Guest Additions CD Image** (VirtualBox menu)
2. Run the appropriate installer from the mounted drive:
   ```
   VBoxWindowsAdditions-amd64.exe
   ```

#### 3. Network Configuration - Internal NIC

**Static IP Settings:**
- **IP Address:** 172.16.0.1
- **Subnet Mask:** 255.255.255.0
- **Default Gateway:** (Leave empty - internal only)
- **DNS Server:** 172.16.0.1 (points to itself for AD services)

![alt text](images/setup_net_IP_Subnet.png)
![alt text](images/setup_DNS.png)

#### 4. Rename Server to "DC"

1. Open **Start Menu** → Right-click **System** → **System Settings**
2. Select **Rename this PC**
3. Enter hostname: `DC`
4. Restart the server

#### 5. Install Active Directory Domain Services (AD DS)

1. Open **Server Manager**
2. Select **Add Roles and Features**
3. Install the following roles:
   - Active Directory Domain Services (AD DS)
   - DHCP Server
   - DNS
   - Remote Access Service (RAS/NAT)

![alt text](images/server_manager.png)
![alt text](images/add_roless_features.png)

#### 6. Promote to Domain Controller

1. Create new forest with:
   - **Root Domain Name:** `mydomain.com` (or `macdit.com`)
   - **DSRM Password:** `Password1`
2. Restart the server
3. Sign in with built-in Administrator account

---

### Part III: Create Administrative Accounts

#### Create _ADMINS Organizational Unit (OU)

1. Open **Windows Administrative Tools** → **Active Directory Users and Computers**
2. Create new OU named `_ADMINS`

![alt text](images/new_OU.png)

#### Create Admin Account

Create user with naming convention: `a-[FirstInitial][LastName]`

**Example:**
- **Name:** Macuei Mathiang
- **Username:** `a-mmathiang`
- **Password:** `Password1`

![alt text](images/new_user_object.png)
![alt text](images/confirm_password.png)

#### Add to Domain Admins Group

1. Right-click the new admin account
2. Select **Properties**
3. Add to **Domain Admins** group

![alt text](images/_ADMINS_verification.png)

#### Verify New Admin Login

Test the account by signing out and logging back in:
- **Username:** `a-mmathiang`
- **Password:** `Password1`

---

### Part IV: Configure RAS/NAT

**Purpose:** Enable external connectivity (RAS) and IP translation (NAT) for internal hosts

1. Open **Server Manager** → **Add Roles and Features**
2. Select **Remote Access** and **Routing**
3. Ensure **DirectAccess and VPN (RAS)** is selected
4. Go to **Tools** → **Routing and Remote Access**
5. Right-click your server **(DC (local))** → **Configure and Enable Routing and Remote Access**
6. Select **NAT** option
7. Choose **INTERNET** network adapter

![alt text](images/RAS_NAT_creation.png)

---

### Part V: Configure DHCP Server

**Purpose:** Automatically assign IP addresses to internal devices

#### Install DHCP Role

1. Open **Server Manager** → **Add Roles and Features**
2. Select and install **DHCP Server**

#### Create DHCP Scope

1. Go to **Tools** → **DHCP**
2. Expand **IPv4**
3. Create new scope with these settings:
   - **IP Range:** 172.16.0.100–200
   - **Subnet Mask:** 255.255.255.0
   - **Default Gateway:** 172.16.0.1
   - **DNS Server:** 172.16.0.1

![alt text](images/DHCP_config.png)
![alt text](images/DHCP_config_impl.png)

#### Set Lease Duration

![alt text](images/dhcp_lease_duration1.png)
![alt text](images/dhcp_lease_duration2.png)

#### Authorize DHCP Server

1. Right-click **DC.mydomain.com** in DHCP console
2. Select **Authorize**

![alt text](images/add_router.png)

---

### Part VI: Create 1000+ User Accounts (Automation)

1. Download PowerShell script (add your full name at the top)
2. Open **Windows PowerShell ISE** as **Administrator**
3. Remove execution restrictions:
   ```powershell
   Set-ExecutionPolicy unrestricted
   ```
4. Navigate to script folder and run it
5. Verify all accounts were created in Active Directory

---

### Part VII: Disable IE Enhanced Security

1. Open **Server Manager** → **Configure this local server**
2. Set **IE Enhanced Security Configuration** to **OFF**

---

## Implementation Plan: Windows 11 Client Setup

### Part I: Client Installation

#### VM Configuration

- **VM Name:** CLIENT1
- **OS:** Windows 11 Professional (required for domain join)
- **Processors:** 4 CPUs
- **Memory:** 2048 MB (2 GB)
- **Network:** Internal Network

#### Installation Steps

1. Attach Windows 11 Professional ISO
2. During setup:
   - **Username:** `user`
   - **Password:** Leave blank
3. If prompted for Microsoft Account, select **Domain join instead**

![alt text](images/client1_host.png)

---

### Part II: Join Client to Domain

#### 1. Verify Network Connectivity

Run:
```cmd
ipconfig /renew
ping mydomain.com
hostname
```

![alt text](images/ipconfig_renew.png)

Expected default gateway: `172.16.0.1`

#### 2. Rename PC and Join Domain

1. Right-click **This PC** → **System**
2. Select **Rename this PC (advanced)**
3. Click **Change**
4. **Computer name:** `CLIENT`
5. **Domain:** `mydomain.com`

![alt text](images/Rename_PC_add_DNS.png)

#### 3. Provide Admin Credentials

When prompted, use your admin account:
- **Username:** `a-mmathiang`
- **Password:** `Password1`

#### 4. Restart and Verify

Restart CLIENT and confirm successful domain join.

---

### Part III: Verification

#### Check DHCP Lease

On Domain Controller:
1. Open **DHCP** → **Scope [172.16.0.0]** → **Address Leases**
2. Verify CLIENT appears with assigned IP

![alt text](images/dhcp_IP_addresses_scope.png)

#### Verify Computer in Active Directory

On Domain Controller:
1. **Start** → **Windows Administrative Tools** → **Active Directory Users and Computers**
2. Navigate to **Computers**
3. Verify CLIENT appears in the domain

#### Test User Login

Sign in to CLIENT with any user account from the domain:
- **Username:** `jmacuei`
- **Password:** `Password1`
- **Domain:** `mydomain`

---

## Active Directory Concepts

### Top 10 Concepts Every New Admin Must Know

#### 1. **Domains**
Core security boundary; logical grouping of users, computers, and resources sharing a common database and policies.

#### 2. **Domain Controllers (DCs)**
Servers storing AD database copies; handle authentication, authorization, and directory lookups.

#### 3. **Active Directory Schema**
Defines AD structure: object types (users, groups, computers) and their possible attributes.

#### 4. **Organizational Units (OUs)**
Logical containers for organizing objects; enable delegation of control and Group Policy application.

#### 5. **Group Policy Objects (GPOs)**
Rules controlling user and computer settings domain-wide (password policies, security restrictions, etc.).

#### 6. **Users, Groups, and Computers**
Core AD objects:
- **Users:** Represent people
- **Computers:** Represent machines joined to domain
- **Groups:** Bundle users/computers for simplified permissions

#### 7. **Authentication & Kerberos**
Kerberos-based authentication provides secure, ticket-based access without constantly transmitting passwords.

#### 8. **DNS Integration**
AD depends on DNS. DCs register service records; clients use DNS to locate DCs.

#### 9. **FSMO Roles**
Flexible Single Master Operations; special tasks assigned to specific DCs (schema master, RID master) ensuring consistency.

#### 10. **Replication**
Multi-master replication keeps all DCs synchronized; understanding topology, schedules, and troubleshooting is essential.

---

## Domain Controller Architecture (Summary)

```
DC (mydomain.com)
├── Users Directory
│   ├── Administrator accounts
│   ├── Service accounts
│   └── Regular user accounts (1000+)
├── Computers
│   ├── Domain Controllers
│   └── Client machines (CLIENT1, etc.)
└── Organizational Units
    ├── _ADMINS
    ├── Engineering
    ├── Human Resources
    └── Sales
```

---

## License

This project is part of my ongoing effort to build my SOC Analyst skill set.