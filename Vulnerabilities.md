# Vulnerabilities (CVE)

*Security → Vulnerabilities* lists the security advisories (RHSA) and CVEs pending on each server, with the installed package and the version that fixes it.

## How it works

- **Scan CVE** logs in with the credential you choose, or "automatic" (the one that already worked on each server). **No sudo needed**: it only reads `rpm -qa`, `/etc/os-release` and `uname -r`. Nothing is installed or left on the server.
- Packages are compared against the **official Red Hat OVAL** feed for each version (RHEL 7, 8, 9). If the installed version is lower than the fixed one, the advisory is pending with all its CVEs.
- Module streams (`nodejs:18`, `php:8.1`…) and sibling packages from the same source RPM are handled.
- If a newer kernel is installed but not running, the server is marked **needs reboot** and those advisories are shown as *reboot only*.
- Validated against `dnf updateinfo --security` on a test server: 257 of 257 advisories matched.

## Views

- **Servers**: critical / important / moderate / low counts, CVE count and max CVSS, sorted by risk. Click a server for its advisories, CVE links, "installed → fixed in" packages and a CSV export.
- **Fleet search**: search a CVE (e.g. `CVE-2024-6387`), a package or an RHSA and see which servers have it.

## Feeds

- Feeds are downloaded with `curl` and respect `https_proxy`. If a download fails, the scan continues with the local copy.
- **Offline**: download `rhel-N.oval.xml.bz2` on another machine and upload it in *Vulnerabilities → Sources*.
- **RHEL 7** uses the ELS feed (`rhel-7-els.oval.xml.bz2`), because the regular one was frozen when maintenance ended (July 2024). Applying those newer fixes may require an ELS subscription.
- **Re-evaluate** compares the stored package lists against new feeds without logging in again.

## Limits

- **RHEL 10** has no OVAL yet (Red Hat publishes it only as CSAF/VEX), so its packages are collected and marked *no source*.
- Ubuntu/Debian/SUSE: packages are collected, but there is no feed for them yet.
- Servers on EUS/E4S (fixed minor release) may show advisories already fixed in their channel with a different version.

To fix: use [[Patching]], or run `dnf update --security` or `dnf update --advisory=RHSA-…`, after reviewing with `--assumeno`.
