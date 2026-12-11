# Troubleshooting

Network errors are shown with a plain message in the run summary, the bell, *Connections* and the dashboard. The original text is kept: it appears in the run log as "↳ technical detail", and in *Connections* when you hover over the error.

## Connections

| Message | What happened | What to do |
|---|---|---|
| "the secure connection (SSL) was cut" · `UNEXPECTED_EOF_WHILE_READING` | something in the middle (firewall, proxy, balancer) closed the HTTPS handshake, or vCenter was restarting | usually transient, and the next sweep retries; if it repeats, check the bastion or route |
| `urlopen error … Connection timed out` | vCenter is unreachable | edit the vCenter, set the bastion, check host and port |
| Could not open the tunnel through the bastion | SSH to the jump host failed | alias: test `ssh alias` on the Shikata host; manual: check user, key and passphrase |
| vCenter rejected the login | wrong vCenter user or password | edit the vCenter and re-enter the password |
| "no network" in *No access* | that IP does not answer on port 22 | missing bastion on the credential? firewall? |
| "credential rejected" | user, password or key not valid on that server | add another credential as a fallback |
| "sudo failed" | logged in, but sudo asked for another password or is not allowed | set the sudo password on the credential; the inventory was still collected |
| A Linux VM missing from *No access* | it is powered off, a template, or VMware reports no IP (no VMware Tools) | check it in *VMs in VMware* |

## Google Cloud

| Message | What happened | What to do |
|---|---|---|
| `SSLError` / `CERTIFICATE_VERIFY_FAILED` | the network inspects TLS | upload the network's root CA on the GCP connection |
| "gcloud session expired" / *Reauthentication required* | the organization policy expired the session | click *Sign in* on the connection, or use a service account |
| "Password rejected" | the VM does not have the credential's current password, or accepts keys only | see the *Scan* column; it retries after 24 h, or use "…and retry rejected" |
| "No IAP connection" / *Connection closed* | the tunnel opens but port 22 does not answer | sshd down, or the project firewall lacks the IAP range `35.235.240.0/20` |

## Compliance and Ansible

| Symptom | Cause | Fix |
|---|---|---|
| A server is skipped as "cannot escalate" | the user has sudo "ALL except shells"; Ansible escalates with `/bin/sh` | use a credential with real root |
| One slow `sudo` drops the whole server's measurement | sudo prompt slower than the Ansible timeout (sssd/LDAP) | since `1a85c61` the sudo prompt wait is 60 s (configurable) |
| A task times out on very large filesystems | a filesystem-wide search did not finish in time | each task has a time limit (default 15 min) so one server cannot block a run |

## Integrity page shows "Missing (deleted)" but nobody deleted anything

These are almost certainly **numbering gaps** left by older versions. If the page shows **0 edited** records, run `php bin/cadena_huecos.php` (a dry run), then `--aplicar`. See [[Change Monitoring and Integrity]].

## Still stuck?

Open an issue with the message, what you expected, and the relevant part of the run log. **Remove hostnames, IPs and any customer data first.**
