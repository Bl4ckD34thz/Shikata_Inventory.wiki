# Production Install (Step by Step)

This page is for someone installing Shikata on a real server for the first time. It explains **every** step and **why** it is done that way, so you can adapt it without breaking anything.

The reference setup:

| What | Where | Owner / mode | Why |
|---|---|---|---|
| Code, Python venvs, PHP extension | `/opt/shikata` (own filesystem, 5 GB) | `root:shikata` `0750` | The app can **read** its code but cannot **change** it. A compromised web request cannot rewrite PHP files. |
| Data (database, keys, logs, reports) | `/var/lib/shikata` (own filesystem, the rest of the disk) | `shikata:shikata` `0700` | Only the service user can see the data. A full data disk does not fill `/` or `/var`. |
| Service user | `shikata`, shell `/sbin/nologin` | system account | Nobody can log in as it, it never expires, it has no sudo. |
| Web | `php -S 127.0.0.1:8090` under systemd | – | Listens on localhost only: no new firewall port. Reach it with an SSH tunnel or a reverse proxy. |
| Scheduler | second systemd unit, every 60 s | – | No crontab needed (the `shikata` user cannot log in to edit one anyway). |

Tested on RHEL 9 with SELinux **Enforcing**. Rocky/Alma 9 are the same. Run everything as `root` unless the step says otherwise.

> **Before you start:** take a VM snapshot or backup if your change process asks for one, and write down the output of each `verify` block. If a step fails, stop and fix it; do not continue "to see what happens".

---

## Step 1 – Add a dedicated disk

Ask for a new virtual disk (100 GB is comfortable for 1,000+ servers; see the sizing table in [[Installation]]). Use a **separate disk**, not free space on the OS disk, so it can be grown, moved or removed without touching the OS.

Find it **carefully**. The wrong disk here destroys data.

```bash
lsblk -o NAME,SIZE,TYPE,HCTL,MOUNTPOINTS      # the new disk has no partitions and no mountpoint
wipefs -n /dev/sdX                            # must print NOTHING (no old signatures)
pvs /dev/sdX                                  # must say it is not a PV
ls /sys/block/sdX/holders                     # must be empty
```

On VMware, match the `HCTL` column (e.g. `0:0:10:0` = SCSI 0:10) with the *SCSI controller/unit* shown in vCenter for the new disk. **Do not trust the "Hard disk N" number**: it does not always match the Linux order.

## Step 2 – LVM: one volume group, two logical volumes

```bash
D=/dev/sdX
pvcreate $D
vgcreate vg_shikata $D
lvcreate -n lv_shikata_app  -L 5G       vg_shikata
lvcreate -n lv_shikata_data -l 100%FREE vg_shikata
mkfs.xfs -L shk_app  /dev/vg_shikata/lv_shikata_app
mkfs.xfs -L shk_data /dev/vg_shikata/lv_shikata_data
```

Why two volumes:

- **app (5 GB)** holds code + `.venv` (Ansible) + optional Google Cloud SDK. About 2 GB is used; 5 GB leaves room for upgrades.
- **data (rest)** holds the SQLite database, run outputs, reports and logs. It is the only part that grows.

Why LVM: you can grow data later with `lvextend -r -L +20G vg_shikata/lv_shikata_data` (the `-r` grows XFS online, no downtime). XFS can grow but **cannot shrink**, so start small if unsure and grow later.

> If you use RHEL 9's `lvmdevices` (devices file), `pvcreate` adds the disk automatically. Check with `lvmdevices`.

## Step 3 – Mount points and mount options

```bash
mkdir -p /opt/shikata /var/lib/shikata
cp -p /etc/fstab /etc/fstab.bak.$(date +%F)
cat >> /etc/fstab <<'EOF'
/dev/mapper/vg_shikata-lv_shikata_app   /opt/shikata      xfs  defaults,nodev,nosuid          0 0
/dev/mapper/vg_shikata-lv_shikata_data  /var/lib/shikata  xfs  defaults,nodev,nosuid,noatime  0 0
EOF
systemctl daemon-reload
findmnt --verify          # must end with "0 parse errors, 0 errors"
mount /opt/shikata
mount /var/lib/shikata
```

What each option does:

| Option | Meaning | Why here |
|---|---|---|
| `nodev` | device files on this FS are ignored | nobody should ever create `/dev`-like files in app or data |
| `nosuid` | setuid/setgid bits are ignored | a file dropped here can never run as root |
| `noatime` | do not write the "last read" time on every read | the database and logs are read all the time; saves disk writes |
| *no* `noexec` | – | the app runs its own scripts from `/opt/shikata/bin`, and the VMware collector writes a short-lived helper script under `storage/tmp`. With `noexec` those fail. |

Use `/dev/mapper/...` names (or `LABEL=shk_app`) in fstab, **never** `/dev/sdX`: disk letters can change after a reboot.

**Always run `findmnt --verify` before rebooting.** A typo in fstab can leave the server in emergency mode at boot.

> Tip: add `nofail` to both lines if you prefer the server to boot even if this disk is missing. Shikata simply will not start.

## Step 4 – The service user (`nologin`)

```bash
useradd -r -U -M -d /var/lib/shikata -s /sbin/nologin -c "Shikata app" shikata
chage -I -1 -M -1 -E -1 shikata
```

| Flag | Meaning |
|---|---|
| `-r` | system account (UID below 1000, no aging by default, not shown on login screens) |
| `-U` | create a group with the same name |
| `-M` | do not create the home now (it is the data mount, created in the next step) |
| `-d /var/lib/shikata` | home = data disk. SSH keys (`~/.ssh`), Ansible temp (`~/.ansible`) and settings live with the data |
| `-s /sbin/nologin` | **nobody can log in as `shikata`**, not by SSH, not by `su`. systemd can still start processes as this user, which is all we need. |
| `chage -I -1 -M -1 -E -1` | password and account **never expire**. Many hardened servers (CIS) expire accounts after N days. If that happens, the service stops working on a random day months later. |

The account has **no password** (locked `!!` in `/etc/shadow`) and **no sudo**. It does not need either: Shikata connects to *other* servers with its own SSH keys or credentials that you enter in the UI.

How to run a command as `shikata` when you need to (because of `nologin`, `su - shikata` does not work):

```bash
runuser -u shikata -- bash -c 'cd /opt/shikata && HOME=/var/lib/shikata PHP_INI_SCAN_DIR=:/opt/shikata/php/conf.d php bin/...'
```

> On hosts where root's sudo is limited (EPM/CyberArk, custom sudoers), `sudo -u shikata` may be refused even for root. `runuser` always works for root.

## Step 5 – Ownership, permissions and SELinux

```bash
chown root:shikata    /opt/shikata;     chmod 0750 /opt/shikata
chown shikata:shikata /var/lib/shikata; chmod 0700 /var/lib/shikata
restorecon -RF /opt/shikata /var/lib/shikata
```

Verify:

```bash
findmnt -no TARGET,SOURCE,OPTIONS /opt/shikata /var/lib/shikata
ls -ldZ /opt/shikata /var/lib/shikata
#  drwxr-x---. root    shikata system_u:object_r:usr_t:s0     /opt/shikata
#  drwx------. shikata shikata system_u:object_r:var_lib_t:s0 /var/lib/shikata
id shikata; chage -l shikata
```

`restorecon` gives the files the SELinux label the policy expects for that path (`usr_t` under `/opt`, `var_lib_t` under `/var/lib`). **Do not disable SELinux** for Shikata; it is not needed.

## Step 6 – Packages

```bash
dnf module enable -y php:8.4        # RHEL 9 ships PHP 8.0 by default; Shikata needs 8.2+
dnf --assumeno install php-cli php-pdo php-mbstring php-xml php-pecl-zip php-process python3.12 sshpass
```

**Read the `--assumeno` output first.** It must only say *Installing*. If it says *Upgrading*, *Downgrading* or *Removing*, stop and find out why: on a production server an unexpected upgrade is a change you did not plan. When it is clean, run the same command with `-y` and write down the transaction ID (`dnf history`) so you can undo it with `dnf history undo <id>`.

`sshpass` is only needed if you will connect to servers with a password instead of keys.

### The `sodium` extension (encryption of stored secrets)

RHEL does not ship `php-sodium`. Two options:

1. **EPEL** (if allowed in your company): `dnf install php-sodium` together with `libsodium`.
2. **Build it once** on a *development* machine with the same OS and PHP version, then copy only the `.so`:
   ```bash
   # on the build machine (dev, never production): php-devel, gcc, make, libsodium-devel installed
   phpize && ./configure --with-sodium && make        # inside ext/sodium of the PHP 8.4 source
   ```
   On the production server, load it **without touching `/usr`**:
   ```bash
   install -d -m 0750 /opt/shikata/php/conf.d
   install -m 0755 sodium.so /opt/shikata/php/sodium.so
   echo "extension=/opt/shikata/php/sodium.so" > /opt/shikata/php/conf.d/20-sodium.ini
   export PHP_INI_SCAN_DIR=:/opt/shikata/php/conf.d    # leading ':' = keep the system dirs AND add this one
   php -m | grep -i sodium
   ```
   You still need the runtime library `libsodium` (EPEL, verify its GPG signature) on the server.

`PHP_INI_SCAN_DIR` with the leading `:` is the trick: PHP keeps reading `/etc/php.d` **and** adds our directory. Every command and both systemd units below set it.

Check that nothing is missing:

```bash
for e in pdo_sqlite sqlite3 mbstring curl openssl sodium zip fileinfo posix iconv xml dom; do
  php -m | grep -qix $e || echo "MISSING: $e"; done
```

## Step 7 – Install the application

```bash
cd /opt/shikata
git clone https://github.com/Bl4ckD34thz/Shikata_Inventory.git .     # or extract a release tarball

# data lives on the data disk; the app sees it as ./storage
install -d -o shikata -g shikata -m 0700 /var/lib/shikata/storage
ln -sfn /var/lib/shikata/storage /opt/shikata/storage

# Python + Ansible inside the project (.venv); the system Python is not touched
PYTHON=python3.12 bin/instalar_ansible.sh

# code read-only for the app
chown -R root:shikata /opt/shikata
chmod -R u=rwX,g=rX,o= /opt/shikata
restorecon -RF /opt/shikata /var/lib/shikata

# offline check, run as the service user
runuser -u shikata -- env HOME=/var/lib/shikata PHP_INI_SCAN_DIR=:/opt/shikata/php/conf.d \
  bash -c 'cd /opt/shikata && bin/librerias.sh verificar'
```

- `chmod -R u=rwX,g=rX,o=` = root can write, the `shikata` group can only read (and enter directories), others nothing. The capital `X` adds execute only to directories and files that are already executable.
- If the server has no internet, follow *Offline install* in [[Installation]] (wheels in `vendor/wheels/`).
- **Google Cloud (optional):** extract the SDK into `/opt/shikata/google-cloud-sdk` and set its **full path** in `config/config.php` (`'gcloud' => '/opt/shikata/google-cloud-sdk/bin/gcloud'`). Do not point it to the user's home: the home is writable by the app, the code directory is not.

## Step 8 – systemd services

`/etc/systemd/system/shikata.service`:

```ini
[Unit]
Description=Shikata - 127.0.0.1:8090
After=network-online.target
Wants=network-online.target

[Service]
User=shikata
Group=shikata
WorkingDirectory=/opt/shikata
Environment=HOME=/var/lib/shikata PHP_INI_SCAN_DIR=:/opt/shikata/php/conf.d PATH=/opt/shikata/google-cloud-sdk/bin:/usr/local/bin:/usr/bin:/bin PHP_CLI_SERVER_WORKERS=4
UMask=0077
ExecStart=/usr/bin/php -d upload_max_filesize=2M -d post_max_size=8M -d memory_limit=512M -S 127.0.0.1:8090 -t public public/index.php
KillMode=process
Restart=on-failure
RestartSec=5
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=full
ProtectHome=yes

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/shikata-programador.service` (the scheduler):

```ini
[Unit]
Description=Shikata scheduler (bin/programador.php every 60 s)
After=shikata.service

[Service]
User=shikata
Group=shikata
WorkingDirectory=/opt/shikata
Environment=HOME=/var/lib/shikata PHP_INI_SCAN_DIR=:/opt/shikata/php/conf.d PATH=/opt/shikata/google-cloud-sdk/bin:/usr/local/bin:/usr/bin:/bin
UMask=0077
ExecStart=/bin/bash -c 'while :; do /usr/bin/php bin/programador.php >> storage/programador.log 2>&1 || true; sleep 60; done'
KillMode=process
Restart=always
RestartSec=10
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=full
ProtectHome=yes

[Install]
WantedBy=multi-user.target
```

What the less obvious lines do:

| Line | Why |
|---|---|
| `User=shikata` | this is how a `nologin` user runs a service: systemd starts the process directly, no login shell is involved |
| `Environment=HOME=...` | `nologin` users get no login environment; without `HOME`, SSH and Ansible look for keys in the wrong place |
| `PHP_CLI_SERVER_WORKERS=4` | the built-in server answers 4 requests in parallel instead of 1 |
| `UMask=0077` | every file the app creates (reports, keys, outputs) is private to `shikata` |
| `KillMode=process` | a restart stops the web server only. Runs that are already in progress (launched with `setsid`) keep going and finish |
| `NoNewPrivileges=yes` | nothing started by the app can gain privileges (setuid, file capabilities) |
| `PrivateTmp=yes` | the service gets its own `/tmp`, invisible to other users |
| `ProtectSystem=full` / `ProtectHome=yes` | `/usr`, `/boot`, `/etc` are read-only for the service; `/home` and `/root` are invisible |

Log rotation, `/etc/logrotate.d/shikata`:

```
/var/lib/shikata/storage/programador.log /var/lib/shikata/storage/servidor.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
    copytruncate
    su shikata shikata
}
```

`su shikata shikata` is required because the directory is `0700` and owned by `shikata`; without it logrotate refuses to rotate. Test with `logrotate -d /etc/logrotate.d/shikata` (dry run). **Never** force a single file with `logrotate -f` on a production box; test it with `-d`.

Start everything:

```bash
chmod 0644 /etc/systemd/system/shikata*.service /etc/logrotate.d/shikata
restorecon -F /etc/systemd/system/shikata*.service /etc/logrotate.d/shikata
systemctl daemon-reload
systemctl enable --now shikata shikata-programador
```

Verify:

```bash
systemctl is-active shikata shikata-programador          # active active
ss -ltnp | grep 8090                                     # 127.0.0.1:8090 only, never 0.0.0.0
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8090/    # 302 (redirect to the login/install page)
systemctl restart shikata; sleep 4
pgrep -u shikata -f -- '-S 127.0.0.1:8090' | wc -l       # 5 = 1 master + 4 workers (more = orphan workers left by a previous restart)
```

`enable` makes both services **start by themselves after a reboot**. Test it once during your change window: reboot and run the verify block again.

## Step 9 – First access

The service only listens on localhost. From your workstation:

```bash
ssh -L 8090:127.0.0.1:8090 you@shikata-host
```

Open `http://localhost:8090`. The first visit goes to `/instalar`: **create the administrator account**. Then follow [[First Steps]].

For a team, put nginx/Apache with HTTPS in front (see *Serving it to a team* in [[Installation]]). If you do and SELinux is enforcing, allow the proxy to connect: `setsebool -P httpd_can_network_connect 1`.

## Step 10 – SSH keys for the `shikata` user

Shikata connects to your servers as a normal SSH client. The keys belong to `shikata`, in `/var/lib/shikata/.ssh` (`0700`, files `0600`):

```bash
runuser -u shikata -- ssh-keygen -t ed25519 -f /var/lib/shikata/.ssh/id_ed25519 -N '' -C "shikata@$(hostname -s)"
```

Distribute the public key to the target servers with your usual process, ideally restricted with `from="<shikata host IP>"` in `authorized_keys`. What Shikata runs on each server is described in [[How Shikata Touches Your Servers]].

If you need a jump host, put it in `/var/lib/shikata/.ssh/config` (`ProxyJump` or `ProxyCommand`). The app reads it because `HOME` points there.

---

## Day-2 operations

| Task | Command |
|---|---|
| Logs of the web service | `journalctl -u shikata -f` |
| Scheduler log | `tail -f /var/lib/shikata/storage/programador.log` |
| Grow the data disk | `lvextend -r -L +20G vg_shikata/lv_shikata_data` (online) |
| Upgrade the app | back up `/opt/shikata`, replace the code, re-run the `chown/chmod/restorecon` of step 7, `systemctl restart shikata` (runs in progress are not interrupted) |
| Backup | stop nothing; copy the database with `sqlite3 storage/atalaya.db "VACUUM INTO '/path/backup.db'"`, plus `storage/llaves/` (**without the key, encrypted data cannot be read**) and `storage/cadena/` |
| Run a CLI script by hand | `runuser -u shikata -- ...` (step 4). If the script uses `/tmp`, run it inside the service namespace: `nsenter -t $(systemctl show -p MainPID --value shikata-programador) -m -- runuser -u shikata -- ...` (because of `PrivateTmp`) |

> File integrity tools (AIDE, Tripwire) that watch `/opt` will report every app upgrade. That is expected; update their baseline after each upgrade.

## Uninstall (reverse order)

```bash
systemctl disable --now shikata shikata-programador
rm /etc/systemd/system/shikata*.service /etc/logrotate.d/shikata; systemctl daemon-reload
# back up /var/lib/shikata first if you want to keep the data
umount /opt/shikata /var/lib/shikata
# remove the two vg_shikata lines from /etc/fstab, then: systemctl daemon-reload; findmnt --verify
lvremove vg_shikata/lv_shikata_app vg_shikata/lv_shikata_data; vgremove vg_shikata; pvremove /dev/sdX
userdel shikata
dnf history undo <transaction id from step 6>
```
