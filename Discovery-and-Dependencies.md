# Discovery and Dependencies

## Software discovery

*Discovery → Discovered software* finds what runs on, and what is installed on, each server:

- application servers: Tomcat, JBoss/WildFly, WebSphere, Liberty, WebLogic;
- web servers: Apache, IBM HTTP Server, Nginx;
- databases: Oracle, Db2, PostgreSQL, MySQL/MariaDB, HANA, MongoDB, Redis;
- SAP instances;
- messaging: Kafka, ActiveMQ, IBM MQ, RabbitMQ;
- schedulers, containers and clusters;
- monitoring, security and backup agents;
- the Java versions in use.

Anything it does not recognise is listed as *unclassified*, so nothing slips through.

- **Read-only, no sudo.** The discoverer travels inside the SSH command. It reads `/proc`, the package list and version files, and runs only `--version` on what it finds.
- Anything that looks like a password on a command line is **masked on the server** before it leaves.
- Without sudo, some data cannot be read (for example a private `server.xml`); that column is left empty.
- Each run is compared with the previous one: what appeared and what disappeared.
- Reports in Excel or PDF: the software inventory (without agents), the full discovery, or agents only.

For the complete list of packages and programs, and an allowed / disallowed policy, see [[Installed Software]].

Both discovery and dependencies also run on Windows, with PowerShell. See [[Windows Servers]].

## Application dependencies

*Discovery → Application dependencies* answers **who talks to whom, on which port, and with which service**. Some examples:
- "the app on A calls the RFC gateway on B on port 3300";
- "these 6 servers mount NFS from C".

Use it before reboots, patch windows, decommissions and migrations.

- **How it is collected (read-only):** `ss` runs several times on each server, every 30 s, capturing established TCP connections and listening ports. Only addresses, ports and process names are read, **never traffic content**.
- **Direction:** if the local port is listening, someone is consuming a service on this server (inbound). Otherwise this server is the client (outbound).
- **Enrichment:** each IP is matched against the inventory, and each port against what *Software discovery* saw listening there. You get "application server · gateway 00" instead of "port 3300".
- **Accumulation:** each run adds to what is already there, recording first seen, last seen and how many snapshots saw it. Schedule it several times a day for one or two weeks to catch nightly batches and hourly interfaces.
- **Views:**
  - a communication map, with animated flow arrows and thicker lines for flows seen more often;
  - a flow table you can export to CSV;
  - **impact analysis** per server: who depends on it, and what it depends on.

**Limits:** behind a load balancer or NAT you see the balancer's IP. Only traffic through the scanned servers is visible, and UDP is not recorded.

## Relationship map

*Inventory → Relationship map* is a force-directed graph built from data Shikata already has; it does not connect to any server. Views:

- **Infrastructure**: site → vSphere cluster → ESX host → server.
- **Clusters**: nodes and the ESX host each one runs on. If two nodes of the same cluster sit on the same ESX host, that host is a single point of failure.
- **Software**: each discovered product linked to the servers where it runs.
- **Applications**: each application group with its servers.

Nodes can be coloured by type, by worst vulnerability or by last health check. There is also a table view for accessibility and a full-screen mode.

## Application groups

*Inventory → Application groups* gathers the servers that make up one application (web, app, DB…). Each group gets combined compliance, CVE, software and health tabs, a one-click scan of its members, and an Excel report.
