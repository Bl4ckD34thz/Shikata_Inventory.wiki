# Security Model

## Secrets

- Passwords, keys and passphrases are stored **encrypted (libsodium)** with a master key **outside the database** (`storage/llaves/maestra.key`). They are never shown again. If that key is lost, the secrets must be entered again.
- Keys are written for a moment to a private temporary file and removed after each run.
- Everything Shikata creates is private to its user (`umask 077`): database, keys, logs and backups.

## Web application

Reviewed with real attack tests (stored and reflected XSS on every page, cross-account access, per-role permissions, CSRF):

- **Login**: modern password hashing and complexity rules. 5 failures lock the user for 15 min, and 20 failures from one IP within 15 min throttle that IP. The error message never reveals whether a user exists.
- **Sessions**: HttpOnly and SameSite cookies (Secure over HTTPS) in strict mode, with a new session ID at login and after a password change. Sessions expire after 2 h idle or 12 h total. Changing a password closes that user's other sessions.
- **Authorization**: every route requires its role, and every query is filtered by the active account (changing `?id=` does not leak data from another account). CSRF tokens on every form.
- **Headers**: a strict Content-Security-Policy (nothing loaded from other sites, no framing), `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, and HSTS over HTTPS. The PHP version is hidden, and errors never appear on the page.
- **Ansible**: passwords and usernames go into the inventory marked `!unsafe`, so a password containing `{{ … }}` cannot run commands on the Shikata host. Commands are launched without a shell.
- **Uploads**: images are validated by content. Zips are checked for `..` paths, symlinks and decompression bombs. Importing standards (which contain playbooks) is admin-only.
- **Exports**: CSV cells that start with `= + - @` are neutralised, and Excel cells are written as text.
- **Audit log**: every create, change, run and login is logged and sealed (see [[Change Monitoring and Integrity]]).

## Single sign-on (OpenID Connect)

*Administration → Single sign-on* (off by default) works with Entra ID, Okta, Google Workspace, Keycloak, Authentik and others.

- Authorization code flow with **PKCE, state and nonce**. Tokens are validated against the provider's keys (RS256/384/512, ES256/384; never `none` or HS*), plus issuer, audience, expiry and nonce.
- Roles come from **provider groups** at every login (the highest one wins). A user without a matching group cannot log in, unless you set a default role.
- SSO never takes over an existing **local** user with the same name.
- Keep at least one local administrator for emergencies.
- The redirect URI is `https://<your-shikata>/sso/regreso`, and HTTPS is required.

## Hardening the host

- Keep the built-in server on `127.0.0.1`, and use nginx/Apache with HTTPS for a team.
- Run Shikata as a dedicated, unprivileged user. **Whoever controls that user has the master key.**
- Use dedicated, least-privilege SSH accounts, and prefer keys with passphrases.
- Make encrypted backups and keep the private keys off the server.
- Send alerts to another system so that tampering is visible even to someone who holds the key.

Report vulnerabilities privately: *Security → Report a vulnerability* on the repository.
