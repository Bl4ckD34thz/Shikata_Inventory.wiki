# Contributing

Every issue, idea and pull request counts. The full guide is [`CONTRIBUTING.md`](https://github.com/Bl4ckD34thz/Shikata_Inventory/blob/main/CONTRIBUTING.md).

## Ground rules

- **No real data**: no customer names, hostnames, internal IPs, credentials or proprietary material in code, examples, screenshots or issues. Use names like `web01`/`db01` and documentation IPs (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`).
- **Read-only first**: a new check must not change the target and must not leave files behind (use `/dev/shm` and clean up). Anything that changes a server needs a simulate → canary → apply flow.
- **Offline**: nothing is loaded from a CDN at runtime. Bundle libraries in `public/vendor/` with `bin/librerias.sh`.
- Contributions are accepted under GPL-3.0-or-later.

## Translations

Views are written in Spanish. English is applied at render time from `lang/en.php`, where the key is the Spanish text exactly as it renders (whitespace collapsed) and the value is the English text. To translate something that still shows in Spanish, add a pair there. Help with the user manual (`app/Views/ayuda.php`) is especially welcome.

## Development

```bash
./iniciar.sh 8090                                      # local server
php -l path/to/file.php                                # syntax check
python3 herramientas/sudo-auditor/pruebas/correr.py    # sudo-auditor tests
```

Open an issue before large changes so we can agree on the approach.

## Project layout

```
app/            PHP application (controllers, services, views)
ansible/        read-only playbooks used by the scans
bin/            CLI tools, scheduler, installers
database/       SQLite schema (migrations run automatically)
herramientas/   standalone tools (sudo-auditor)
lang/           UI translations (lang/en.php)
public/         web root and bundled web libraries
storage/        runtime data (created on first run, never committed)
```

## Roadmap

- full English UI, including the manual;
- tests and CI;
- a tested container image and a demo mode;
- Debian/Ubuntu/SUSE checks;
- a custom playbook catalog;
- a REST API;
- more sudo-auditor rules.

Ideas and votes are welcome in the issues.
