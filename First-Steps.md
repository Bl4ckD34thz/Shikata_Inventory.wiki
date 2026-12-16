# First Steps

The UI walks you through 6 steps; the "Step N of 6" bar on each screen shows the next one. In short:

1. **Create an account** (*Administration → Accounts*). An account is a customer or project, with its own servers, credentials and logo.
2. **Add a bastion** if your servers are behind a jump host.
3. **Add credentials** (SSH user plus password, key, or key with passphrase). Windows uses its own credentials: see [[Windows Servers]].
4. **Add a vCenter** and click **Test**, then **Sweep**. Within a minute the VMs show up in *VMs in VMware*.
5. In **No access**, select a few VMs and click **Collect**. If that works, run the full collection.
6. Look at the **Dashboard**.

## Bastion: alias or manual

- **Alias**: if `ssh name` already works on the Shikata host (defined in `~/.ssh/config`, with its jumps and keys), type just that name. Shikata cannot answer prompts, so the key must not ask for a passphrase. Keep a session open or use `ssh-agent`.
- **Manual**: host, port, user and key or password of the jump host. For Ansible collection, use a key without a passphrase for now.

The bastion is set on the vCenter **and** on each credential. If you forget it on the vCenter, you get "Connection timed out". If you forget it on a credential, every VM shows as "no network".

## Credentials

You can have several. For each VM, Shikata tries the lowest-priority credential against the first IP, then the second IP, and so on. If none works, it moves to the next credential.
`sudo` is used only to read the machine UUID and the last patch date. If sudo fails, the collection still runs and the UUID is taken from VMware (and marked as such).

## How a server is identified

The unique key is the machine UUID (`/sys/class/dmi/id/product_uuid`). VMware stores the same number with the first three blocks byte-swapped (`423eb3ae-9720-8505-…` ⇄ `aeb33e42-2097-0585-…`), and Shikata understands both forms. A VM that changes name or IP is still the same server and is never duplicated.

## Editing data

Environment, application, owner, status and notes are yours: collection never overwrites them. If you edit a field that comes from the OS, it becomes **pinned** and collection respects it. Use "back to automatic" to undo that.

## Appliances, templates and unmanaged VMs

Some machines will never accept your credential: vendor appliances, templates, or VMs owned by another team. Classify them so they are not retried on every sweep (and do not burn `faillock` attempts):

- **VMware**: in *No access* or *Servers*, select them and choose **Send to… Appliances / Templates**.
- **GCP**: in *VMs in GCP → Inventory*, choose **Send to Unmanaged / GCP Appliances**.

Classification survives later sweeps, and the VMs are excluded from scans and reports. Their data is kept. Use **Return** to undo it.

## Google Cloud

- Add a connection for an **organization** (`organizations/NNN`) or a **project**. Connections must not overlap.
- Authenticate with a Google account (each connection keeps its own session) or a **service account** JSON key (stored encrypted).
- Roles needed: *Cloud Asset Viewer* and *Compute Viewer*, plus *IAP-secured Tunnel User* to scan.
- Shikata lists VMs with Cloud Asset Inventory and enters Linux VMs **through IAP** with an OS credential, running the same read-only playbook.
- Production-like environments (PRD, PRD-DR, PCI) are off by default.
- **faillock protection**: only one password attempt per VM per scan. A VM that rejects the password is not retried for 24 h.
- If your network inspects TLS (`CERTIFICATE_VERIFY_FAILED`), upload the network's root CA to the connection.

## Excel reports

*Servers*, *VMs in VMware* and *VMs in GCP* have **Excel reports** that cover the whole account, regardless of filters:

- **SSH-connected only**: real OS data plus hypervisor data.
- **Global**: every VM with its inventory state and the reason (connected, credential rejected, no network, no IP, powered off, not Linux, classified, not tried).
