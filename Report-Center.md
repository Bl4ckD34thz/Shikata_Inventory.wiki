# Report Center

*Reports → Report center* produces a detailed report for each module, plus a **general report** that combines them. It uses the latest valid scan of each server: it **does not log in** to servers or change anything. Every role can use it.

## How to use it

1. **Choose the scope** at the top: platform, datacenter or site, environment, production and application group. The cards and every report use it.
2. **One module:** each card shows its main numbers and the most important finding, with Excel and PDF buttons.
3. **General report:** tick the modules to include, choose the level of detail, and generate the PDF or Excel.

## Formats

| Format | Contents |
|---|---|
| **Executive PDF** | cover, linked index, executive summary with findings from critical to informative, and one chapter per module with charts and tables of up to 25 rows |
| **Full PDF** | the same, with every row; for a large fleet it can be hundreds of pages and take a few minutes |
| **Excel** | cover, index, executive summary and one sheet per table, with filters, color scales and every column that does not fit in the PDF |

## Modules

Linux inventory, Windows servers, compliance, vulnerabilities, obsolescence, accounts and sudo, health checks, discovered software, installed software and policy, post-quantum readiness, application groups, VMware/GCP changes, CIS remediation, and Shikata's own activity.

The inventory module includes a full record per server, with operating system, VMware or GCP data and detected changes. Only the **name** of the credential is included, never its user.

## Good to know

- Reports are **signed**. Check a copy in *Verify document* (see [[Post-Quantum Readiness]]).
- Every download is recorded in the audit log.
- Report text is currently in Spanish, even with the English interface.
- Reports contain hostnames, IPs and findings about your servers: treat them as confidential.
- Patch window reports are separate and are kept in *Patches → Reports*. See [[Patching]].
