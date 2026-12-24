# IT infrastructure lab

How to build a small office IT environment on one Windows 10 PC: a monitoring server that sends alerts to Telegram, and a Windows domain with central user management.

I worked with this setup during my IT internship at Kamkor Lokomotiv (December 2025 to February 2026). These are general instructions. They contain no company addresses, accounts or settings.

```mermaid
flowchart TB
    subgraph host["Windows 10 PC with Hyper-V"]
        sw["External virtual switch"]
        zbx["Linux VM: Zabbix server"]
        dc["Windows Server VM: domain controller"]
        client["Windows VM: domain client"]
        sw --- zbx
        sw --- dc
        sw --- client
    end
    pc["Monitored Windows PC"] -- "CPU, memory, disk" --> zbx
    zbx -- "alerts" --> tg["Telegram"]
```

## Guides

1. [Zabbix monitoring with Telegram alerts](zabbix-telegram.md)
2. [Active Directory domain and a group policy](active-directory.md)

## Prepare Hyper-V

1. Turn on virtualization (Intel VT-x or AMD-V) in the BIOS or UEFI. Hyper-V needs Windows 10 Pro, Enterprise or Education.
2. Open PowerShell as administrator, run the command below and restart the PC.

   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
   ```

3. In Hyper-V Manager, open **Virtual Switch Manager** and create an **External** switch. Pick the network adapter that the PC uses, and keep "Allow management operating system to share this network adapter" on.
4. Create the virtual machines and connect each one to that switch.

An external switch puts the machines on the same network as the PC. An internal or private switch does not, so the Zabbix server would not be able to reach other computers or Telegram.

## Before you use this at work

This is a lab. A real deployment also needs HTTPS for the Zabbix web page, backups, a second domain controller and permission from whoever runs the network.
