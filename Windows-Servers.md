# Windows Servers

Shikata collects Windows servers much like Linux: powered-on Windows VMs from VMware, and machines added by IP and marked as Windows. Everything is **read-only PowerShell**, with no agent.

A **Linux | Windows | All** selector on the dashboard, the inventory and each section decides which servers the lists, numbers, charts and reports use.

## Connection

1. **OpenSSH** (port 22) is tried first.
2. If port 22 is closed or does not answer on that IP, **WinRM** (port 5985, NTLM with message encryption) is tried.

*No access* shows what happened with each one.

- WinRM needs `pywinrm` in Ansible's Python; `bin/instalar_ansible.sh` installs it. Without it, only OpenSSH is used.
- If the Windows credential has a bastion, WinRM goes through an SSH tunnel. That bastion must be an alias or use a key without a passphrase.

## Credentials

In *Connections*, create a credential with *System: Windows*. The user can be local or from a domain: `user`, `DOMAIN\user` or `user@domain`. There is no sudo.

To avoid locking accounts:

- Windows credentials are only tried on Windows, and Linux ones only on Linux;
- a credential is tried on 3 machines first, and is not used on the rest if all 3 reject it;
- if a machine rejects it on one IP, its other IPs are not tried.

## What works on Windows

| Module | On Windows |
|---|---|
| Inventory | name, domain, IPs, version and build, CPU, RAM, page file, last reboot, latest hotfix, hardware, UUID |
| Discovered software | services, programs, roles, listening ports and processes, plus SQL Server, .NET, IIS, and roles such as Active Directory, DNS and DHCP |
| [[Installed Software]] | registry programs and roles, against your policy |
| Application dependencies | `Get-NetTCPConnection` (`netstat -ano` on old versions) |
| Health check | CPU, memory, disks, time, stopped automatic services, pending reboot, disk errors and unexpected shutdowns, network |
| Accounts | members of privileged local groups, password age, UAC, RDP/NLA, LAPS, WDigest |
| [[Vulnerabilities]] | pending Microsoft updates (KB) and their CVEs |
| Compliance | 121 recommendations selected from CIS Windows Server Level 1 (measure only) |
| Post-quantum readiness | the OpenSSH service, if there is one |
| [[Operating System Obsolescence]] | yes |

## Not available on Windows

- OpenSCAP, Apply CIS and imported Linux standards. Fix Windows settings with Group Policy.
- [[Patching]].
- Failover Cluster health checks.
- CVEs of products installed separately (SQL Server, Exchange, browsers…).
- Windows VMs in Google Cloud.

Linux-only modules skip Windows servers and say so; they never send them a playbook.
