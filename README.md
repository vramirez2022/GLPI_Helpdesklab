# GLPI Helpdesk & IT Asset Management Lab

## Project Overview

This project demonstrates the deployment and configuration of a functional IT helpdesk environment using GLPI 12.0.3, Windows Server 2022, Active Directory, and Fedora Linux.

The lab simulates a small business IT support environment, including user account management, helpdesk ticket resolution, and automated hardware and software inventory.

## Technologies Used

| Technology          | Purpose                       |
| ------------------- | ----------------------------- |
| Windows Server 2022 | Server infrastructure         |
| Active Directory    | Domain and user management    |
| GLPI 12.0.3         | Helpdesk and asset management |
| Apache 2.4          | Web server                    |
| PHP 8.6             | GLPI application environment  |
| MariaDB 12.3        | Database                      |
| Fedora 44           | Linux inventory client        |
| GLPI Agent 1.22     | Automated asset inventory     |
| OAuth 2.0           | Agent authentication          |
| Hyper-V             | Virtualization platform       |

## Lab Environment

- Domain: helpdesklab.local
- Domain Controller: Windows Server 2022
- Helpdesk platform: GLPI 12.0.3
- Inventory client: Fedora 44
- Virtualization: Microsoft Hyper-V

## Project Implementation

### 1. Server Infrastructure

- Deployed Windows Server 2022.
- Installed and configured Apache, PHP, and MariaDB.
- Installed GLPI 12.0.3.
- Configured Active Directory Domain Services.
- Created the helpdesklab.local domain.

### 2. Active Directory & User Management

- Created employee accounts.
- Configured account lockout policies.
- Tested account lockout and account recovery.
- Configured user and technician roles in GLPI.

### 3. Helpdesk Ticket Management

Created and resolved five simulated IT support incidents:

| Category       | Support Scenario                 |
| -------------- | -------------------------------- |
| Network        | Office Wi-Fi connectivity        |
| Software       | Microsoft Word application issue |
| Account Access | Locked employee account          |
| Hardware       | Laptop power issue               |
| Printers       | Office printer offline           |

Each ticket included troubleshooting activities, documented solutions, and closure.

### 4. Automated Asset Inventory

Installed GLPI Agent 1.22 on Fedora 44.

Implementation included:

- Installing the agent and required dependencies.
- Configuring communication with the GLPI server.
- Enabling inventory authentication.
- Configuring OAuth client credentials.
- Resolving network connectivity and firewall issues.
- Successfully submitting Fedora hardware and software inventory.

GLPI successfully registered Fedora as a computer asset and collected its hardware and software information.

## Troubleshooting Experience

During implementation, I resolved several technical challenges:

- Missing Perl dependencies during GLPI Agent installation.
- Apache connectivity blocked by Windows Defender Firewall.
- HTTP communication failures between virtual machines.
- GLPI OAuth authentication errors.
- Incorrect OAuth grant configuration.
- Successful validation of agent-to-server inventory communication.

## Project Results

The completed lab demonstrates practical experience with:

- Windows Server administration.
- Active Directory user and account management.
- Helpdesk ticket creation and resolution.
- IT asset management.
- Linux administration.
- Network troubleshooting.
- Firewall configuration.
- OAuth authentication.
- Automated hardware and software inventory.

## Screenshots

Screenshots documenting the implementation and results will be added here.

![Active Directory users and domain](02-Active-Directory/user-account.png)

![Account Lockout Policy](02-Active-Directory/account-lockout-policy.png)

![GLPI Users](03-User-Management/glpi-users.png)

![Technician Profile](03-User-Management/technician-profile.png)

![Closed Tickets](04-Ticket-Management/closed-tickets.png)

![Fedora Asset Inventory](05-Asset-Inventory/fedora-asset.png)

![GLPI Agent Running](05-Asset-Inventory/glpi-agent-running.png)

Planned evidence:

- GLPI dashboard.
- Active Directory users and domain.
- Helpdesk ticket management.
- Resolved support tickets.
- Fedora asset inventory.
- Fedora software inventory.

## Conclusion

This project provided hands-on experience building and managing a simulated IT support environment. It demonstrates the ability to deploy infrastructure, administer user accounts, troubleshoot technical issues, manage support tickets, and automate IT asset discovery.

**Skills demonstrated:** IT Support | Systems Administration | Active Directory | Linux | Helpdesk Operations | IT Asset Management | Network Troubleshooting
