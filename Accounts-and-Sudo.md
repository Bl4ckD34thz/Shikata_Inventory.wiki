# Accounts and Sudo

*Security → Accounts and sudo* reports **privileged accounts** (who reaches root or can escalate), accounts and passwords that are **expired or about to expire**, and whether **sudo** meets your policy.

## Review access

- Choose a user with **real root**: `/etc/shadow` and other users' sudo rules are readable only by root. Production asks for authorization.
- Per account it collects: `sudo -l` (if that hangs or fails, the sudoers files are evaluated instead), groups, SSH keys, last login and the `/etc/shadow` **dates**. Passwords are **never read or stored**; from shadow Shikata only keeps whether the account is active, locked or empty, plus the dates.
- Per server it also collects: sudo version, `visudo -c`, `PermitRootLogin`, `su` restricted to wheel, secondary logging, and any privilege-management agent.

## Classification

- **Reaches root**: `ALL`, a shell, or `su` to root.
- **Can escalate**: root commands that can open a shell or write any file (editors, interpreters, `systemctl`, `find`, `tar`…).
- Each account is compared with its **expected role** (set by an admin per account or by pattern, e.g. `^svc-`), which gives a severity:
  - **Critical**: a non-root UID 0, no password, or escalation that should not be there;
  - **High**, **Medium**;
  - **Review**: no role defined;
  - **OK**.

  Saving the expected roles reclassifies the latest scans without logging in again.

## Authorized accounts

Some accounts are allowed to have root. An admin selects them in **Privileged accounts** and clicks **Authorize**, or adds them by name in the **Authorized** tab.

- Each permission has a reason, an optional ticket and an expiry (one year by default; empty means no expiry). It covers specific servers or all of them, and either full root or only limited commands.
- Authorized accounts leave the general list, the counters, the dashboard and the findings. They have their own tab and their own section in the reports.
- When a permission expires or is removed, the account returns to the general list on its own. Every change is kept in the audit log.
- Still reported even if authorized: an account with no password, another account with UID 0, the Windows Guest account, and an account authorized only for limited commands that already reaches full root.
- They still appear in **Expiring**, and a permission never changes anything on the servers.

## Windows

On Windows, privilege means belonging to privileged local groups, which are recognised by SID in any language. *Administrators* counts as full access; *Backup*, *Server*, *Account* and *Print Operators* and *Hyper-V Administrators* can escalate. Domain groups inside them are listed too. It also shows password age, UAC, RDP and NLA, LAPS, WDigest and the password policy. sudo-auditor is Linux only.

## sudo-auditor

[`herramientas/sudo-auditor/`](https://github.com/Bl4ckD34thz/Shikata_Inventory/tree/main/herramientas/sudo-auditor) is a standalone, read-only sudoers auditor written from scratch (GPL-3.0). It is a single Python file, works with Python 2.7 and 3, and uses only the standard library.

- It reads `/etc/sudoers`, `/etc/sudoers.d/*` and every `#include`, and understands aliases, `Defaults`, tags and runas users.
- It checks every rule against **20 controls** and embeds **GTFOBins** data (455 programs), so it needs no internet.
- It finds: `NOPASSWD: ALL`; blacklists (`ALL, !/bin/su`) that can be bypassed by copying the binary; wildcards; commands without a full path; scripts that other users can modify; `env_keep` with `LD_PRELOAD`; and sudoers files with bad permissions or that sudo ignores.
- It measures compliance against **your policy**: who may have full root, which `Defaults` are mandatory, and approved exceptions with their reason.

```bash
sudo python3 sudo_shikata_auditor.py                     # text report
sudo python3 sudo_shikata_auditor.py --json              # or --csv findings.csv
sudo python3 sudo_shikata_auditor.py --politica my_policy.json
python3 sudo_shikata_auditor.py --raiz /copy             # audit a copy (folder with etc/sudoers), no root
ssh srv 'sudo python3 - --json' < sudo_shikata_auditor.py   # nothing copied to the server
```

Exit code: `0` compliant · `1` not compliant · `2` could not check.

Inside Shikata it is **off by default**. In one test, some servers stopped answering SSH after it ran, possibly because a security control watches Python code sent over stdin as root. **Get your security team's OK first, and do not try to evade that control.**

## Read-only

This module never changes accounts, passwords or sudo. Fixing what it finds (removing a `NOPASSWD ALL`, renewing an expiry) is done separately: in non-production with simulate → canary → batches, and in production through change control.
