# How Shikata Touches Your Servers

Shikata is designed to be safe to point at a real fleet. Even so, **test it in a lab first**.

## Read-only by default

Every scan, measurement and review only **reads**. Two features change servers: *Apply CIS* and *Patches*.

*Apply CIS* requires:

- a successful **simulation** of the same profile in the last 7 days,
- a **canary** run before more than one server,
- an automatic **`/etc` backup** before any change,
- for protected environments, a typed confirmation and a change ticket.

*Patches* requires a recent validation, a snapshot (or a note saying why there is none) and, for production, a change number and an authorized schedule. By default it starts with one canary server. See [[Patching]].

## Agentless, no leftovers

- Scripts travel **inside the SSH command or on stdin**. Nothing is copied to the server.
- Temporary files go to `/dev/shm` and are removed at the end.
- *Patches* is the exception while it works: the install runs on the server as a systemd unit with its state in `/run/shikata_parches`, so it survives a dropped connection. That folder is removed at the end.
- On Windows, scripts are read-only PowerShell over OpenSSH or WinRM. See [[Windows Servers]].
- Shikata uses the Python the server already has (2.7, 3.6 or newer).
- Heavy work (for example `oscap`) runs with low CPU and I/O priority.

## Production is protected

Environments marked as *protected* (Production by default) ask for authorization before Shikata logs in. The decision is written to the audit log. See [[Schedules and Environments]].

## Login safety

- Credentials are tried in priority order against each IP.
- On GCP, there is one password attempt per VM per scan, with a 24 h back-off after a rejection.
- Appliances and templates can be classified so they are never retried.
- The post-quantum scan does **not** log in at all.

## Security tools may react

Some EDR products flag scripts sent to an interpreter over SSH as root. **Talk to your security team before scanning a fleet**, and do not try to evade those controls. Optional checks known to trigger this are off by default.

## What each module needs

| Module | Login | sudo |
|---|---|---|
| Inventory collection | yes | optional (UUID, last patch) |
| Software discovery, dependencies | yes | no (optional for process names) |
| Installed software | yes | no |
| Vulnerabilities (CVE) | yes | no (`rpm -qa`, `/etc/os-release`, `uname -r`) |
| Health checks | yes | optional (cluster state, kernel messages) |
| Accounts and sudo | yes | **real root** (reads `/etc/shadow` dates and other users' sudo) |
| CIS / OpenSCAP | yes | **real root** |
| Patches | yes | **real root** |
| Post-quantum readiness | **no** | no |
| Obsolescence, reports | **no** | no |

The sudo column is for Linux. Windows has no sudo; account and CIS checks there need an administrator credential.

"Real root" means sudo that allows a shell. A user with "ALL except shells" does not work, because Ansible escalates with `/bin/sh`.
