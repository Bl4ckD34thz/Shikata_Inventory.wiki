# Health Checks

*Health → Health check*: select servers and click **Check health**.

## Server checks

- CPU, I/O wait, load, available memory, swap, the OOM killer, and disk or hardware errors in the last 24 h;
- space and inodes on every filesystem, and filesystems the kernel turned **read-only**;
- `/etc/fstab` entries that are not mounted, and network mounts that do not answer;
- time sync (chrony/ntpd);
- failed systemd units and pending reboots;
- the gateway (ping, or ARP if ICMP is filtered), name resolution, and zombie or D-state processes.

## Windows

The general check also runs on Windows with the same thresholds: CPU, memory, page file, disks, time sync, stopped automatic services, pending reboot, disk errors and unexpected shutdowns in the last 24 h, network adapters, gateway and name resolution. Failover Cluster is not checked yet.

## Cluster checks

- **Pacemaker / Corosync:**
  - services, quorum, the DC, and nodes online, offline, standby or UNCLEAN;
  - failed and stopped resources (resources disabled on purpose do not count) and failed actions;
  - **fencing** (STONITH disabled, no device, or device down);
  - maintenance mode, constraints left by `pcs resource move/ban`, and corosync links.
- **Oracle RAC**: clusterware, nodes, and resources outside their target state.
- **Veritas VCS**: systems and service groups.

*Health → Cluster health check* has one button per cluster and one for all clusters.

## Results

- Each run is compared with the previous one, showing what got worse and what improved.
- Excel or PDF reports for servers or clusters.
- Thresholds (85/95 % disk, 10/5 % free memory, 50/80 % swap…) can be changed in the configuration (`salud_umbrales`).
- Read-only. With sudo (if the credential has it), you also get cluster state and kernel messages. If sudo fails, the check is repeated without sudo, and anything it could not read is marked as *no permission*.
