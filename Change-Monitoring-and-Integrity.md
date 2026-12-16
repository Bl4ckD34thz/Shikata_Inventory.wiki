# Change Monitoring and Integrity

Shikata compares every VMware / GCP sweep with the previous one and reads the **vCenter events** to find out **who** made each change.

## Pieces

1. **Scheduled sweep.** The *Change sweep (VMware + GCP)* schedule type only queries vCenter and Google Cloud and never logs in to servers. It takes one or two minutes, so running it every 1–2 hours is recommended.
2. **Alerts.** *Administration → Change alerts* sends a message per sweep to Teams, a webhook or email, with `[PROD]` on production VMs.
3. **Who did it.** Each sweep reads VM events since the previous sweep (up to 7 days back): create, clone, delete, power on/off, rename, reconfigure, migrate. A VM that was created and deleted between two sweeps still shows up through its delete event.
4. **Moves between vCenters.** A VM that leaves one vCenter and appears in another with the same BIOS UUID or `instanceUuid` is recorded as *moved*, not as *deleted* plus *new*.
5. **Read-only account check.** On every sweep Shikata checks the vCenter account's privileges and warns if it can write. Use a dedicated service account with the built-in **Read-only** role, assigned at the root with *Propagate to children*.
6. **Integrity.** See below.

The bell icon shows the last 7 days of important changes, failed runs and, for admins, integrity problems.

## Change number and note

In *Changes*, the pencil in the *Change / note* column saves the change number (or ticket) and a note for that activity. Operators and administrators can edit it, and everyone can see it. You can search by either one, and both are in the CSV. The sealed change record itself is not modified, and every edit goes to the audit log with the previous text.

## Out of operation

Every sweep compares the inventory with what really exists. Machines that are no longer in operation stop being scanned and stop counting in the dashboard, modules and fleet reports. **Nothing is deleted**: they are in *Servers → Out of operation*, with the reason and the date.

| State | Meaning |
|---|---|
| **Powered off** | off or suspended |
| **To be decommissioned** | off and renamed as retired (for example with `_TBD`), off for more than 15 days, or no longer exists |
| **Decommissioned** | confirmed by a person with a change number; the only state that does not return on its own |

- A machine that is powered on again returns to operation, and Shikata reminds you to measure it.
- A powered-off **production** server is never hidden: it shows in red.
- **Safety lock:** if a sweep fails or is incomplete, no state changes. If it would remove more than 20 servers and more than 10 % of that connection at once, an administrator must review it first.
- Physical servers are not affected, and a state set by hand is respected.

## Cloned or restored VMs

A cloned or restored VM can keep the BIOS UUID of the original. Each one now gets its own inventory record, and the server page warns that the UUID is shared.

## Integrity chain

The audit log, VMware changes, GCP changes and vCenter events carry a **chained seal**:

```
seal(n) = HMAC-SHA256( seal(n-1) + id + record data )
```

The key is derived from `storage/llaves/maestra.key`, which lives outside the database. Editing or deleting a record breaks the chain from that point on, and nobody can re-seal it without the key.

*Administration → Record integrity* recalculates the chain on demand. The scheduler also does it once a day and alerts through every alert channel if something does not match.

What each result means:

| Result | Meaning |
|---|---|
| **Intact** | every seal matches |
| **N record(s) edited: #id…** | the record changed after it was sealed (or follows a deleted one) |
| **Missing (sealed and deleted): #a–#b** | records that had been sealed have disappeared |
| **N id number(s) unused** (grey) | numbering gaps, **not** deleted records (see below) |

### Numbering gaps are not deletions

SQLite `AUTOINCREMENT` can consume an id without storing a row. Before commit `b28cd87`, every sweep re-read some vCenter events that were already stored, and each discarded `INSERT OR IGNORE` used up an id. The integrity page then showed false "Missing (deleted)" ranges.

Since that fix:

- sweeps insert only events that are not stored yet;
- ids that were never sealed are written to the anchor file (`storage/cadena/<table>.ancla`) as **numbering gaps**;
- deleting the **newest** sealed records and then adding new ones is detected as "sealed and deleted". Before, it went unnoticed.

For gaps created before the fix, run once:

```bash
php bin/cadena_huecos.php            # dry run: shows what would be recognised
php bin/cadena_huecos.php --aplicar  # records them and writes the action to the audit log
```

A gap is recognised **only if the record right after it still matches its seal**. If someone had deleted sealed records there, that record would not match, and the gap is rejected.

### Limits

- Whoever holds the master key **and** the database could rebuild the whole chain. To guard against that, send alerts to another system (Teams, email, SIEM).
- IP changes have no vCenter event, so there is no "who" for them.
- Deleting a vCenter or GCP connection deletes its changes too, and that shows up as missing records.
