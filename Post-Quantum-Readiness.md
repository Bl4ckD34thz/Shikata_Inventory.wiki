# Post-Quantum Readiness

A large enough quantum computer could break today's classic SSH key exchange (curve25519, ECDH, Diffie-Hellman). The risk already exists: traffic recorded today could be decrypted later ("harvest now, decrypt later"). The defence is a **hybrid** key exchange, which combines a classic algorithm with a post-quantum one (**ML-KEM-768**, NIST FIPS 203, or sntrup761). If either one breaks, the other still protects the session.

## SSH scan

*Security → Post-quantum readiness*: select servers and click **Review**. You can connect through each credential's bastion, through a fixed bastion, or directly.

Each server comes out as **Hybrid PQ**, **Classic only** or **No answer**, along with:
- its OpenSSH version;
- the key exchange that Shikata's own SSH client negotiates with it;
- the **weak algorithms** it offers (SHA-1, CBC, MD5, 1024-bit DH, `ssh-rsa` signatures).

**It does not log in.** `bin/ssh_pq.py` (standard library only) opens port 22, exchanges banners, reads the server's `KEXINIT` (sent before any authentication) and closes the connection. No user or password is sent, so it does not count towards lockouts, and the server log shows at most one connection closed before authentication.

There is a *Post-quantum readiness* schedule type for weekly tracking. Reports are available in Excel and PDF. GCP VMs (reached through IAP) are not scanned yet.

## Encrypted backups

*Administration → Encrypted backups* saves the database, the keys, `known_hosts` and the configuration:

- The file key comes from **ML-KEM-768 + X25519** through HKDF-SHA256, and the data is encrypted with **XChaCha20-Poly1305**.
- Only the holder of a recipient private key can open a backup, not even someone with access to the Shikata server.
- **New key** downloads the private `.shkkey` once (optionally protected with a passphrase of 12+ characters). Keep two keys, held by different people, off the server.
- Schedule a daily *Encrypted backup*. The last 14 are kept.
- To restore, run `php bin/shikata_pq.php descifrar backup.tgz.shkpq my.shkkey`, then extract it and copy `storage/` and `config/config.php` back with Shikata stopped.
- With OpenSSL older than 3.5, backups use X25519 only and are marked *classic only*.

## Signed reports

Every Excel and PDF that Shikata produces is signed with **ML-DSA-65** (NIST FIPS 204) **and Ed25519**, and Shikata records who downloaded it and when.

- To check a file, upload it in *Security → Verify document*. If not a single byte changed, it shows *Authentic*.
- To check outside Shikata: `php bin/shikata_pq.php verificar report.pdf report.pdf.firma.json`.

## HTTPS

See [[Installation]] → *Serving it to a team* for TLS 1.3 with `X25519MLKEM768`.
