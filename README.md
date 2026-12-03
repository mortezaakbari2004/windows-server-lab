**English** | [فارسی](README.fa.md)

---
# Windows Server Active Directory & Infrastructure Lab

A hands-on virtual lab built on Windows Server 2026 and a Windows client. It covers Active Directory Domain Services, DNS, DHCP, domain join, and Group Policy. This is a self-built lab project, not a production deployment.

## Project Overview

This lab sets up a small Active Directory environment in a virtualized setup. A Windows Server 2025 domain controller (DC01) provides identity, name resolution, and IP address assignment for the `lab.local` domain. A Windows client (CL01) gets its address from DHCP, joins the domain, and signs in with a standard domain user account. A Group Policy Object linked at the top-level OU displays a logon banner on the client.

## Lab Environment & Specifications

| Component | Details |
|---|---|
| Domain name | `lab.local` |
| Domain Controller | DC01 |
| DC01 operating system | Windows Server 2026 |
| DC01 IP address | `192.168.10.10 /24` (static) |
| DC01 default gateway | `192.168.10.1` |
| DC01 DNS server | `127.0.0.1` |
| Client workstation | CL01 |
| CL01 operating system | Windows 10 |
| CL01 IP address | `192.168.10.50` (DHCP lease) |
| CL01 DNS server | `192.168.10.10` |
| Domain user account | `makbari` (standard user) |

## Network Topology

```text
                  192.168.10.0/24
                         |
      +------------------+------------------+
      |                  |                  |
 Gateway            DC01                CL01
 192.168.10.1       192.168.10.10       192.168.10.50 (DHCP)
                    Windows Server      Windows 10
                    2025
                    AD DS / DNS / DHCP
```

## Technologies & Services

| Service | Purpose in this lab |
|---|---|
| Active Directory Domain Services (AD DS) | Centralized identity management for `lab.local` |
| Domain Name System (DNS) | Name resolution for the domain, with forward and reverse lookup zones |
| Dynamic Host Configuration Protocol (DHCP) | Automatic IPv4 address assignment for clients |
| Group Policy | Centralized configuration through a GPO linked to the `Company_HQ` OU |

## Implementation Details

The lab was built in the following order:

1. Configured a static IP address on DC01.
2. Installed the AD DS role through Server Manager.
3. Promoted DC01 to the first domain controller of `lab.local`.
4. Created the OU structure and the `makbari` domain user in Active Directory Users and Computers.
5. Configured the DNS forward and reverse lookup zones.
6. Installed the DHCP role, authorized it in Active Directory, and created and activated the scope.
7. Confirmed that CL01 received a DHCP lease.
8. Joined CL01 to `lab.local` using a domain administrator account and restarted the client.
9. Signed in to CL01 as the standard domain user `lab\makbari` and checked the session with `whoami`.
10. Created `GPO_Security_Banner` and linked it to the `Company_HQ` OU.
11. Moved the CL01 computer account from the default Computers container to the `Workstations` OU.
12. Ran `gpupdate /force` on CL01, restarted the client, and confirmed the banner at the logon screen.

## Active Directory Organizational Structure

The following OU hierarchy was created under the `lab.local` domain:

```text
lab.local
└── Company_HQ
    ├── Departments
    │   └── IT
    ├── Security_Groups
    └── Workstations
```

A domain user account, `makbari`, was created with standard (non-administrative) access.

## DNS Configuration

The DNS Server role runs on DC01. The following were configured:

- Forward Lookup Zone, for resolving host names to IP addresses
- Reverse Lookup Zone, for resolving IP addresses to host names

On DC01, the adapter DNS setting points to the loopback address `127.0.0.1`. Clients use the static IP address of the server, `192.168.10.10`, as their DNS server. CL01 is configured with this address.

## DHCP Configuration

The DHCP Server role runs on DC01 and is authorized in Active Directory.

| Setting | Value |
|---|---|
| Scope range | `192.168.10.50` - `192.168.10.150` |
| Option 003 | Router |
| Option 006 | DNS Servers |
| Scope status | Active |

CL01 received `192.168.10.50` from this scope.

## Domain Join & Authentication

CL01 was joined to the `lab.local` domain using a domain administrator account. After the restart, CL01 was signed in with the standard domain user `lab\makbari`. The signed-in user was checked with `whoami`:

```cmd
whoami
```

Output: `lab\makbari`

## Group Policy Configuration

A GPO named `GPO_Security_Banner` was created and linked to the `Company_HQ` OU. By default, a computer that joins the domain is placed in the Computers container, which is not part of the `Company_HQ` OU structure. The CL01 computer account was therefore moved to the `Workstations` OU, a child of `Company_HQ`, so that it inherits the policy.

The GPO configures two Interactive Logon settings to show an authorized-use warning at sign-in:

- Interactive logon: Message title for users attempting to log on, set to `"Company Lab Security Notice"` (entered with the quotation marks, as shown in the screenshot)
- Interactive logon: Message text for users attempting to log on

These are computer-level settings, so CL01 was restarted after the policy refresh:

```cmd
gpupdate /force
```

After the restart, the banner was displayed at the logon screen.

## Verification & Screenshots

All screenshots are stored in the `screenshots/` folder.

### Domain Controller Setup

![DC01 static IP configuration](screenshots/01-server-static-ip.png)
*Figure 1. Network adapter settings on DC01 with the static IP address.*

![AD DS role installation](screenshots/02-adds-role-installation.png)
*Figure 2. Installation of the Active Directory Domain Services role in Server Manager.*

![Domain controller promotion](screenshots/03-domain-promotion-configuration.png)
*Figure 3. Promotion of DC01 as the first domain controller of `lab.local`.*

### Active Directory Objects

![OU structure in ADUC](screenshots/04-aduc-ou-structure.png)
*Figure 4. The `Company_HQ` OU hierarchy and security groups in Active Directory Users and Computers.*

![Domain user account](screenshots/05-aduc-user-created.png)
*Figure 5. The `makbari` user account created in Active Directory.*

### DNS

![DNS zones](screenshots/06-dns-zones-configured.png)
*Figure 6. DNS zones and records for the `lab.local` domain.*

### DHCP

![DHCP role installed](screenshots/07-dhcp-role-installed.png)
*Figure 7. DHCP role installation and authorization.*

![DHCP scope configuration](screenshots/08-dhcp-scope-configured.png)
*Figure 8. DHCP scope for the range `192.168.10.50` - `192.168.10.150`.*

![DHCP scope active](screenshots/09-dhcp-scope-active.png)
*Figure 9. Active DHCP scope with the configured scope options.*

### Client Configuration

![Client DHCP lease](screenshots/10-client-dhcp-lease.png)
*Figure 10. CL01 with an IP address assigned automatically by DHCP.*

![Client domain join](screenshots/11-client-domain-joined.png)
*Figure 11. Confirmation message that CL01 joined the `lab.local` domain.*

![Domain login verification](screenshots/12-client-domain-login-verified.png)
*Figure 12. Sign-in as `makbari` and `whoami` output on CL01.*

### Group Policy

![GPO applied](screenshots/13-gpo-applied-verified.png)
*Figure 13. The security banner from `GPO_Security_Banner` displayed at the CL01 logon screen.*

## Skills Demonstrated

- Installing and configuring Active Directory Domain Services on Windows Server
- Promoting a server to a domain controller
- Creating an Organizational Unit structure
- Creating domain user accounts
- Configuring DNS forward and reverse lookup zones
- Installing, authorizing, and configuring a DHCP server with a scope and scope options
- Joining a Windows client to a domain and moving its computer account to an OU
- Creating and linking a Group Policy Object and confirming it on a client
- Using `whoami` and `gpupdate /force` for basic client-side checks
- Documenting a lab environment with configuration details and screenshots

## Project Objectives

- Build a working Active Directory environment from scratch in a virtual lab
- Gain hands-on practice with core Windows Server infrastructure services
- Understand how AD DS, DNS, and DHCP depend on each other
- Practice domain join and user sign-in from a client workstation
- Apply a centralized security policy through Group Policy and confirm it on a client- Apply a centralized security policy through Group Policy and confirm it on a client
