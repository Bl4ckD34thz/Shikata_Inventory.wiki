# Installation

Shikata runs on one Linux host. Nothing is installed on the servers it inspects.

## Requirements (summary)

| Component | Notes |
|---|---|
| PHP 8.2+ CLI | extensions `pdo_sqlite sqlite3 mbstring curl openssl sodium zip fileinfo posix iconv xml dom` (tested on 8.4) |
| Python 3.12+ with `venv` | for Ansible and PDF reports, installed inside the project (`.venv`); the system Python is not touched |
| OpenSSH client, `curl`, `openssl`, `cron` | `cron` runs the scheduler every minute |
| Optional | `sshpass` (password SSH), OpenSSL 3.5+ (post-quantum crypto), Google Cloud SDK (GCP) |

You do **not** need Node.js, Composer, an external database or an application server.
Full sizing, distributions and network ports: [`docs/REQUIREMENTS.md`](https://github.com/Bl4ckD34thz/Shikata_Inventory/blob/main/docs/REQUIREMENTS.md).

| Fleet size | vCPU | RAM | Free disk |
|---|---|---|---|
| Lab / up to ~100 servers | 2 | 4 GB | 10 GB |
| ~100–1,000 servers | 4 | 8 GB | 20 GB |
| 1,000+ servers | 8 | 16 GB | 40 GB+ |

## Native install

```bash
git clone https://github.com/Bl4ckD34thz/Shikata_Inventory.git && cd Shikata_Inventory
bin/instalar_ansible.sh        # creates .venv with ansible-core + fpdf2
bin/librerias.sh verificar     # offline check that nothing is missing
./iniciar.sh                   # http://localhost:8090 (listens on 127.0.0.1 only)
```

On RHEL/Rocky/Alma 8.10 or 9.4+: `dnf install python3.12`, then `PYTHON=python3.12 bin/instalar_ansible.sh`.

Open `http://localhost:8090`. The first visit asks you to **create the administrator account**.

### Scheduler

Scheduled runs need `bin/programador.php` every minute, from the crontab of the user that runs Shikata:

```
* * * * * /usr/bin/php /path/to/Shikata_Inventory/bin/programador.php >> /path/to/Shikata_Inventory/storage/programador.log 2>&1
```

The *Schedules* page warns you if the scheduler is not running and shows the exact line.

## Docker (example)

```bash
docker compose up -d --build     # http://localhost:8090
```

Data lives in the `shikata-storage` volume. The port is published on `127.0.0.1` only. The Docker setup is an example and has not been tested on every platform.

## Offline install

1. On a machine **with** internet, running the same OS and Python version as the target, run `bin/librerias.sh wheels`. It downloads all the Python packages into `vendor/wheels/`.
2. Copy the project to the offline host and run `bin/instalar_ansible.sh`. It installs from `vendor/wheels/` without using the network.
3. Install PHP, Python and `sshpass` from your local mirror.

The only features that need internet are the Red Hat CVE feeds (these can also be uploaded by hand) and Google Cloud.

## Serving it to a team

The built-in server (`php -S`) is for a single local user. For a team, put Shikata behind **nginx or Apache with HTTPS**. To also get a hybrid post-quantum TLS key exchange, use OpenSSL 3.5+ and the `X25519MLKEM768` group:

```nginx
ssl_protocols TLSv1.3;
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
location / { proxy_pass http://127.0.0.1:8090; proxy_set_header Host $host;
             proxy_set_header X-Forwarded-Proto https; proxy_read_timeout 600s; }
```

```apache
SSLProtocol -all +TLSv1.3
SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:prime256v1
ProxyPass / http://127.0.0.1:8090/ timeout=600
```

Run Shikata under a **dedicated, unprivileged user**. For a complete server install (own disk, LVM, mount options, `nologin` service user, SELinux, systemd), follow [[Production Install (Step by Step)]]. See also [[Security Model]].

## Keeping libraries up to date

| Part | Declared in | Lock | Audit |
|---|---|---|---|
| Web (JS/CSS/fonts) | `package.json` | `package-lock.json`, `public/vendor/VERSIONES.json` | `npm audit` |
| Python | `requirements/*.txt` | pinned `==` versions | `pip-audit` |
| PHP | no third-party libraries | – | – |

```bash
bin/librerias.sh revisar      # vulnerabilities and new versions (needs internet)
bin/librerias.sh actualizar   # patch/minor upgrades, copy to public/vendor/, re-check
bin/librerias.sh verificar    # offline integrity check (SHA-256 of bundled libraries)
```
