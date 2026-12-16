# Shikata Inventory Wiki

> ⚠️ **Beta.** Shikata works and is used daily, but expect rough edges and breaking changes. Try it in a lab before pointing it at production.

**Shikata** is a self-hosted, multi-account web console for teams that run Linux servers, with read-only support for Windows Server. It builds a live server inventory from **VMware vCenter**, **Google Cloud** and **SSH**, and on top of that inventory runs **read-only** security and health checks: CIS compliance (OpenSCAP), vulnerabilities (Red Hat OVAL and Microsoft MSRC), operating system obsolescence, privileged accounts and sudo, SSH post-quantum readiness, health checks, and software and dependency discovery. Two features can change servers, and only when an administrator asks: **Apply CIS** and **Patches**.

It is **agentless** (everything goes over SSH, or WinRM on Windows, and no files are left on the servers) and works **fully offline** (all web libraries are bundled).

## Start here

| If you want to… | Read |
|---|---|
| Install Shikata | [[Installation]] |
| Install it on a real server, step by step (disk, mounts, service user, systemd) | [[Production Install (Step by Step)]] |
| Connect your first vCenter and build the inventory | [[First Steps]] |
| Understand what Shikata does on your servers | [[How Shikata Touches Your Servers]] |
| Watch for VM changes and know who made them | [[Change Monitoring and Integrity]] |
| Measure and apply CIS | [[Compliance (CIS and OpenSCAP)]] |
| Find pending CVEs | [[Vulnerabilities]] |
| Find unsupported operating systems | [[Operating System Obsolescence]] |
| Audit root access and sudo | [[Accounts and Sudo]] |
| Check SSH post-quantum readiness | [[Post-Quantum Readiness]] |
| See what runs where and who talks to whom | [[Discovery and Dependencies]] |
| List installed software and check it against a policy | [[Installed Software]] |
| Check server and cluster health | [[Health Checks]] |
| Add Windows servers | [[Windows Servers]] |
| Get Excel and PDF reports | [[Report Center]] |
| Patch servers and get signed PDF reports | [[Patching]] |
| Automate runs and protect production | [[Schedules and Environments]] |
| Secure the Shikata host itself | [[Security Model]] |
| Fix an error | [[Troubleshooting]] |
| Help the project | [[Contributing]] |

## Links

- Code: https://github.com/Bl4ckD34thz/Shikata_Inventory
- Host requirements: [`docs/REQUIREMENTS.md`](https://github.com/Bl4ckD34thz/Shikata_Inventory/blob/main/docs/REQUIREMENTS.md)
- Report a security problem privately: see [`SECURITY.md`](https://github.com/Bl4ckD34thz/Shikata_Inventory/blob/main/SECURITY.md)
- License: GPL-3.0-or-later
