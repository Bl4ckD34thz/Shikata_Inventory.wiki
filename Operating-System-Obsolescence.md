# Operating System Obsolescence

*Security → Obsolescence* shows which servers run an **unsupported operating system**, which ones are **about to expire**, and **why each one is urgent**, based on its vulnerabilities.

It is read-only and **does not log in to any server**. It uses data Shikata already has: the inventory, the last VMware sweep and the last vulnerability scan. The Linux | Windows | All selector applies to the list, charts and reports.

## Support levels

| Level | Meaning |
|---|---|
| **No support at all** | standard and extended support have both ended (or there is no extended support): no new patches |
| **Paid extended support only** | standard support has ended; patches exist only with a paid contract (Red Hat ELS, Microsoft ESU, SUSE LTSS…). **Shikata does not know whether you have one.** |
| **Expiring** | 12 months or less of standard support left |
| **Supported** | more than 12 months left |
| **Unidentified version** | the version is not known precisely enough to look up its dates |

**Old minor release** is a separate warning: the major version is supported, but normal patches are only published for its last minor release (for example, RHEL 8 only on 8.10). Special contracts such as E4S for SAP are not taken into account.

## Urgency

| Urgency | When |
|---|---|
| **Urgent** | obsolete with pending critical advisories, or a production server with no support at all |
| **High** | obsolete with important advisories, never scanned for vulnerabilities, or with no support at all |
| **Medium** | any other obsolete server |
| **Plan** | still supported, but expiring |

"Obsolete" means *no support at all* or *paid extended support only*.

## Charts

- support level of the whole fleet, and servers per version;
- how many servers would be obsolete each year **if nothing is upgraded**;
- the critical CVEs still open on the most obsolete servers.

## Getting accurate results

1. Keep the inventory and the VMware sweep up to date.
2. If an obsolete server shows as not scanned, run a scan in [[Vulnerabilities]]. For Windows, load the Microsoft (MSRC) feed first.
3. Set which servers are production in [[Schedules and Environments]], because it affects urgency.

Powered-on VMs that Shikata cannot log in to yet are also listed, marked *no access*, with the version VMware reports. VMware is sometimes vague ("2016 or later"), and those end up as *unidentified*. Appliances are not counted, because their vendor updates them. Servers that are out of operation are not counted either (see [[Change Monitoring and Integrity]]).

## Reports

The button at the top exports what you are viewing to Excel or PDF. Obsolescence is also a module of the [[Report Center]].

## Where the dates come from

Dates are bundled with Shikata, so no internet is needed. They cover RHEL, CentOS, Oracle Linux, Rocky, AlmaLinux, SLES, Ubuntu, Debian and Windows, and are compared with today's date, so a server changes level on its own.

Vendors do move dates. **Check the vendor's lifecycle page before making a purchase or upgrade decision.** To correct a date, edit the `CICLO` table in [`app/Services/Obsolescencia.php`](https://github.com/Bl4ckD34thz/Shikata_Inventory/blob/main/app/Services/Obsolescencia.php); the file also lists the sources and when they were last reviewed. Corrections are welcome as pull requests.
