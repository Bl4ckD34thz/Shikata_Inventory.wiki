# Installed Software

*Discovery → Installed software* lists everything installed on each server, Linux and Windows, and compares it with the account's software policy.

*Discovered software* tells you what **runs** (see [[Discovery and Dependencies]]). This page covers everything **installed**, whether it runs or not.

## How to use it

1. **Scan.** Select servers and start a software scan, or leave it in *Automation → Schedules*.
2. **Define the policy.** In *Policy*, an administrator adds allowed or disallowed rules by name, by publisher or both. You can paste a list, one name per line, and `*` matches any text. Suggested rules are available as a starting point. If two rules conflict, **disallowed wins**.
3. **Decide the rest.** Anything no rule covers is shown as **to review**. In *Catalog* each product appears once, so you can select several and allow or disallow them together.
4. **Exceptions.** If a server really needs something disallowed, open the server and add an exception with a reason and an expiry date (one year at most). When it expires, the software shows as disallowed again.
5. **Changes.** From the second scan on, *Changes* shows what was installed, removed or changed version.

## Reports

Disallowed software, software to review, full inventory and changes in the last 30 days, as Excel, PDF or CSV, for the fleet or one server. For a large fleet, download the detail as CSV. It is also a chapter of the *Report center*.

## How it is collected

- **Read-only and without sudo.**
- **Linux:** RPM or DEB packages, snap and flatpak.
- **Windows:** the registry's list of installed programs, and server roles. It does not use `Win32_Product`, which can trigger MSI repairs.

## Limits

- The policy only classifies and reports. **Shikata does not block or uninstall anything.**
- A program copied by hand, with no installer or package, is not listed. On Linux, applications in their own folders (such as `/opt`) are added if the server already has *Discovered software* data.
- On Windows, software installed for a single user is visible only while that user has a session open.
- The publisher is whatever the package itself declares.
