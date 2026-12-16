# Schedules and Environments

## Schedules

*Automation → Schedules → New schedule* runs read-only jobs on a cron-like timetable:
- full inventory (VMware, GCP and OS);
- change sweep;
- health check;
- software discovery, installed software and dependencies;
- compliance measurement;
- accounts and sudo;
- CVE scan;
- post-quantum readiness;
- encrypted backup.

You choose:
- **when** (quick buttons or `min hour day month weekday`; the next 5 run times are shown);
- **which servers** (all, by site, by environment, or a list);
- **with which credential**.

Rules:
- Including production requires ticking *Include production* and confirming authorization. Every run is logged.
- There is **one run at a time per account**. A schedule that collides with another run waits until it finishes (for up to 6 h; after that it is skipped, and the log says so).
- If the host was off, missed runs do not pile up: the job runs at its next scheduled time.
- The scheduler is `bin/programador.php`, run every minute from cron (see [[Installation]]).

## Environments

*Administration → Environments* decides what counts as production. **Protected** environments (Production by default) ask for authorization before Shikata logs in for CVE, accounts and sudo, compliance and Apply CIS.

How a server gets its environment:

| Source | How |
|---|---|
| VMware | an environment for the whole vCenter, overridden per datacenter or cluster |
| Google Cloud | derived from the project name (`prd`, `qas`, `dev`, `sbx`…), with mappings and per-project overrides |
| Name patterns | regexes such as `-perf` → Performance or `^sbx-` → Sandbox, tried in order |
| Per server | set by hand (e.g. a clone that carries a production name); "remove override" returns it to the rules |

If a change would **remove protection** from servers, Shikata shows the list and saves nothing until you confirm. The change is logged.

## Accounts and roles

- **Administrator**: all accounts, users, audit log.
- **Operator**: configures connections, launches runs and edits the inventory in their own accounts.
- **Read-only**: views the inventory of their accounts.

*Administration → Users and roles* also shows who is connected right now.
