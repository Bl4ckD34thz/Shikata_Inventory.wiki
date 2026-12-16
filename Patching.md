# Patching

> ⚠️ **Beta, and it changes servers.** It targets the RHEL family (yum/dnf). Real installs and reboots have been exercised mostly on RHEL 8 so far. Start with one non-production server you can restore.

*Automation → Patches* runs an update window from start to finish: validate, snapshot, download, install, reboot, compare and report.

## Create a window

Give it a name, a change number and a start/end time, then add servers by searching the inventory, pasting a list or choosing an application group. The search filters by version and environment, and can sort by the longest time without patches or without a reboot.

Options: security updates only, skip packages with conflicts, and packages that must not be updated (`java-* tomcat*`). If you change these options, validate and download again.

## Steps

Select servers in the window and use the button for each step.

| Step | What it does | Changes the server? |
|---|---|---|
| **Validate** | Subscription and repositories, disk space, conflicts, packages that would be removed, cluster, fstab and kernel. A red block prevents patching. Valid for 3 days. | no |
| **Take snapshot** | One per VM, without memory, after confirming by UUID that it is the right VM. | no (changes vCenter) |
| **Download patches** (optional) | Downloads packages without installing them; the install then uses exactly those packages. *Schedule download* does it before the window opens. | downloads only |
| **Patch** | Installs in batches. By default it starts with a single server (canary) and stops if one fails. It does not reboot. | **yes** |
| **Reboot** | Checks the new kernel, fstab and cluster first. When the server returns, compares its configuration with the one saved before patching. | **yes** |
| **Verify** | Repeats the comparison at any time, for example once the applications are up. | no |

The comparison covers mounts, fstab, LVM, swap, network, routes, DNS, ports, services, users, kernel parameters and files in `/etc`.

**Snapshots by hand.** For physical servers, Google Cloud VMs or a read-only vCenter account, use the manual note to record the snapshot taken elsewhere, or why there is none. Shikata warns about snapshots older than 3 days that have not been deleted.

> Change monitoring recommends a **read-only** vCenter account. Taking snapshots from Shikata needs an account with snapshot privileges, so decide which trade-off you prefer.

## Safety locks

- Snapshot, patch, reboot and snapshot deletion are **administrator only**.
- With production servers, the window needs a change number and a schedule, and patching and rebooting only work inside that schedule.
- The log keeps who did what, under which change, and which packages changed on each server.

## If something gets stuck

- **The connection drops or Shikata restarts.** The install runs on the server as a systemd unit, so it continues. Shikata checks again every 10 minutes for up to 6 hours, then marks it as stuck and sends an alert. *Check if it finished* recovers the result by hand.
- **No progress.** After 30 minutes without movement *before* installing (repository or network), it stops by itself and nothing has changed. Once packages are being installed it is **never cut**, because that would damage the package database.
- **Diagnostics** (read-only) shows the phase, processes, end of the log, disk, load and kernel errors.
- **Stop the task** (administrator) only stops it if the install has not begun.
- **The server does not come back.** It is shown in red, Shikata keeps looking for it, and an alert is sent. Use its console or restore the snapshot.

A window cannot be closed until the result of every server is known.

The automatic checks and scheduled downloads need the scheduler (`bin/programador.php`); see [[Schedules and Environments]].

## PDF reports

A report is produced when the window is closed, or at any time with *Generate PDF report*. Generate it **after rebooting and verifying**; if steps are missing it is marked as preliminary.

It contains a summary and timeline and, for each server, the configuration before and after, post-patch checks, fixed vulnerabilities, command evidence, the end of the install output and the packages that changed. The PDF itself is currently in Spanish.

### Your own branding

The default template is neutral. In *Patches → Reports → Format*, an administrator sets the company, customer, color and footer for the account, plus words whose lines must not be printed (for example administration accounts or jump hosts). The report states how many lines were left out. Changes apply to new reports only.

### Authenticity and storage

- Each PDF has a report number, a SHA-256 hash and an ML-DSA-65 + Ed25519 signature. Upload a copy in *Verify document* to check it: a single different byte makes it invalid.
- Files are kept in `storage/reportes`, read-only and **encrypted at rest** (XChaCha20-Poly1305). From the web they open as normal PDFs. All of them are checked once a day.
- The key comes from `storage/llaves/maestra.key`. **If you lose it, the reports cannot be opened.**
- `storage/reportes` is **not** in Shikata's database backup: back it up separately. A dedicated filesystem is a good idea.
- Encryption does not protect against an administrator of the Shikata host, or a full copy of that machine, because the key is there too.

To open a report on the Shikata host, as the Shikata user:

```bash
php bin/reportes_parches.php abrir REPORT_NUMBER output.pdf
```
