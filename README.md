## Ansible role Patroni

This role allows to deploy this architecture :
![patroni_architecture](img/architecture.png)

This architecture provides the ability to distribute the load on reading. This also allows us to scale out the cluster (with read-only replicas).

* **Port 5000** (read / write) master ;
* **Port 5001** (read only) all replicas ;

The `synchronous_mode` is set to `true` :
* **Port 5002** (read only) synchronous replica only ;
* **Port 5003** (read only) asynchronous replicas only ;

### Components of high availability

* **Patroni** is a template for you to create your own customized, high-availability solution using Python and - for maximum accessibility - a distributed configuration store like ZooKeeper, etcd, Consul or Kubernetes. Used for automate the management of PostgreSQL instances and auto failover ;
* **etcd** is a distributed reliable key-value store for the most critical data of a distributed system. etcd is written in Go and uses the Raft consensus algorithm to manage a highly-available replicated log. It is used by Patroni to store information about the status of the cluster and PostgreSQL configuration parameters ;

### Components of load balancing

* **HAProxy** is a free, very fast and reliable solution offering high availability, load balancing, and proxying for TCP and HTTP-based applications ;
* **confd** manage local application configuration files using templates and data from etcd or consul. Used to automate HAProxy configuration file management ;
* **Keepalived** provides a virtual high-available IP address (VIP) and single entry point for databases access. Implementing VRRP (Virtual Router Redundancy Protocol) for Linux. In our configuration keepalived checks the status of the HAProxy service and in case of a failure delegates the VIP to another server in the cluster ;
* **PgBouncer** is a connection pooler for PostgreSQL ;

### Ports list

List of TCP ports open for the database cluster :
* **PostgreSQL :** 5432
* **PGBouncer :** 6432
* **Patroni REST API :** 8008
* **etcd :** 2379, 2380
* **HAProxy master read/write :** 5000
* **HAProxy replicas read only :** 5001
* **HAProxy synchronous replicas only :** 5002
* **HAProxy asynchronous replicas only :** 5003
* **HAProxy statistics :** 7000

### Huge pages

Without huge pages, every PostgreSQL backend builds its own page tables (4 kB pages) for the part of `shared_buffers` it reads. With many connections, `PageTables` grows until the RAM is saturated. The role therefore reserves huge pages (`vm.nr_hugepages`, 2 MB each by default on x86_64) for PostgreSQL.

| Variable | Default | Description |
| --- | --- | --- |
| `hugepages_set` | `true` | Reserve huge pages |
| `hugepages_count` | computed from `shared_buffers` (+ 6 % + 256 MB) and from the lock table (`max_connections`, `max_prepared_transactions`, `max_locks_per_transaction`) | Number of pages, in the default huge page size of the kernel (`Hugepagesize` in `/proc/meminfo`). Override it if one of these parameters differs in the Patroni dynamic configuration from `postgresql_parameters`, or if an extension needs a lot of shared memory |
| `hugepages_sysctl_file` | `/etc/sysctl.d/40-hugepages.conf` | Persistent configuration |

* **Patroni and PostgreSQL stopped (new node):** pages are reserved before Patroni starts. The role fails if the kernel cannot provide all of them ;
* **Patroni or PostgreSQL running (existing node):** only the sysctl file is written, because Patroni may restart PostgreSQL at any time. A warning is displayed while PostgreSQL runs without huge pages.

To convert an existing cluster, process the replicas one by one, then switch over and convert the former leader. **Never reserve huge pages while PostgreSQL is running**, on the leader or on a replica: `shared_buffers` would be held twice in RAM.

1. Check with `patronictl list` that the node is not the leader. If it is a `Sync Standby`, set `nosync: true` in the `tags` of `/etc/patroni/patroni.yml`, run `systemctl reload patroni` and wait for it to become `Replica` ;
2. `systemctl stop patroni`, then check that PostgreSQL is stopped too: `sudo -u postgres /usr/lib/postgresql/<version>/bin/pg_ctl status -D <data_dir>` must report `no server running`. Do not continue otherwise (Patroni leaves PostgreSQL running if the cluster is paused) ;
3. `sysctl -p /etc/sysctl.d/40-hugepages.conf`, then check that `HugePages_Total` in `/proc/meminfo` matches the requested value (`sysctl` reports no error on a partial reservation). If it is lower, reboot the node: the pages are reserved at boot, and Patroni starts by itself ;
4. Check that `CommitLimit - Committed_AS` in `/proc/meminfo` leaves enough room for the PostgreSQL backends ;
5. `systemctl start patroni`, then check with `patronictl list` that the node is back and streaming ;
6. Check that PostgreSQL uses huge pages: `grep -cE '^VmFlags:.* ht( |$)' /proc/$(head -1 <data_dir>/postmaster.pid)/smaps` (as root) must not return 0, which means a silent fallback to 4 kB pages ;
7. Set `nosync` back to `false` and reload Patroni.

Once every node is converted, `huge_pages` can be set to `on` with `patronictl edit-config` (applied at the next restart): PostgreSQL then refuses to start instead of falling back to 4 kB pages.
