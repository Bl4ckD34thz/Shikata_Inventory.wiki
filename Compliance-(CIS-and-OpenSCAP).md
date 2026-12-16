# Compliance (CIS and OpenSCAP)

## Standards

*Security → Standards* lists what Shikata can measure against:

- **CIS Level 1 and Level 2** are built in and measured with **OpenSCAP**.
- **CIS Windows Server Level 1** is a selection of 121 recommendations for member servers (2012 to 2025), measured with read-only PowerShell and an administrator credential. The IDs (`W1.01`…) are Shikata's, not the official CIS numbering. Settings that are not configured are judged by the Windows default. It only measures: fix Windows with Group Policy.
- **Imported standards** (your corporate baseline) are uploaded as a `.zip` with their playbook, catalog and thresholds, or imported from Excel. Each one is independent: its exclusions, thresholds and results do not mix with any other standard's. Proprietary standards are **not** part of this repository ("bring your own").

## OpenSCAP on the servers

Every Linux server you measure or fix with CIS needs `openscap-scanner` and `scap-security-guide`. **Shikata does not install them**; it only tells you who has them.

- **Validate requirements only**: checks `oscap`, the SSG datastream and CIS profile for that RHEL version, free space in `/dev/shm`, and sudo. Nothing is changed.
- **Validate and measure**: runs `oscap xccdf eval` at low priority, brings back the result and the HTML report, then cleans up.

## Results

- **Score = pass ÷ (total − excluded − N/A).** "Review" counts as not passed.
- **Exclusions** remove a control from the score for one server or the whole fleet. Each one records a reason, a ticket, the approver and an optional expiry. An expired exclusion stops counting.
- Filters by site and score band (≥ 90 %, 75–90 %, < 75 %), with averages per site.
- The **Dashboard** shows a gauge per standard against a 90 % goal, a 120-day trend and the 10 lowest servers.

## Apply CIS

*Security → Apply CIS* fixes **Linux** servers with OpenSCAP. You choose which rules to apply.

**Profiles.** The built-in profiles are CIS L1 and L2 **without high-risk rules**. You can create your own from either one: each rule has a toggle, its description and the bash it would run. Saving builds the OpenSCAP tailoring.

**High-risk rules (excluded by default):**
- mount options (`noexec` on `/dev/shm` or `/tmp` breaks some applications);
- firewalld/nftables, `rp_filter` and IP forwarding (they break RAC, clusters and Docker);
- blocking overlayfs, root SSH login and `AllowUsers`;
- crypto-policy, GRUB password, SELinux, immutable audit rules, and package removal.

Turn them on only if you know what runs on the server.

**Flow:**
1. **Simulate**: shows per server what would be fixed, what already passes, and what has no automatic fix.
2. **Canary**: apply to one server. Requires the admin role and typing the confirmation word shown in the dialog (`APPLY` or `APLICAR`).
3. **Batches**: apply to N servers at a time. A failure does not stop the rest of the batch.

**On each server, Apply:**
1. backs up all of `/etc` to Shikata (download restricted to admins, because it contains `/etc/shadow`);
2. runs `oscap xccdf eval --remediate` with your tailoring, which only touches failing rules;
3. validates `sshd -t`, `visudo -c` and `findmnt --verify`; if one fails, it restores that file from the backup and marks the server as *restored*;
4. measures again with the full CIS profile;
5. removes its temporary files. **It does not reboot.** Some changes take effect only after a service or server restart, and the run says so.

**Locks that cannot be skipped from the web UI:**
- no apply without a successful simulation of the same profile in the last 7 days (changing the profile changes its signature);
- no multi-server apply until that profile has passed a canary;
- production needs authorization plus a change ticket, and both are logged.

**Why does the simulated % differ from the % after applying?** The simulation counts against **your profile**, while the measurement afterwards counts against the **full CIS**. The difference is exactly the rules you left out on purpose.
