# Changelog

One line per release. The full release notes are at [stratumcc.com/resources](https://stratumcc.com/resources/#releases).

- **1.9.241** (2027-01-02): Stratum HA is the new name of the HA endpoint, plus fixes for Percona DR sites, Redis DR rebuilds and the witness.
- **1.9.240** (2027-01-02): A fix for MariaDB DR sites and a stronger Galera stall check.
- **1.9.239** (2027-01-01): A witness in a third site, and the isolated DR drill for every engine.
- **1.9.238** (2027-01-01): A cleaner DR tab and a better drill report.
- **1.9.237** (2027-01-01): Prove that a DR site can take over without moving your applications: the new isolated DR drill takes one DR node out, makes it writable on its own behind its own firewall rules, checks it and rebuilds it afterwards.
- **1.9.236** (2027-01-01): After a DR switchover or failover, Stratum can now point applications to the new main site by itself: it moves a DNS name to the new site's address, or calls your own automation with a signed webhook.
- **1.9.235** (2027-01-01): The controller keeps its disk tidy: a restart while the DR standby copy runs no longer leaves a full copy of the controller database behind.
- **1.9.234** (2027-01-01): Node certificates now also name the cluster's HA endpoint, so applications can fully verify the server through the endpoint after any failover, and SQL Server works with ODBC Driver 18.
- **1.9.233** (2027-01-01): PostgreSQL with the query log: every node that copies the data, and every DR site before it takes writes, now loads the pgAudit library, so DDL statements keep working after a switchover, failover or detach.
- **1.9.232** (2027-01-01): Security fixes from a full review of the code, a website search fix, and DR switchovers tested on every database under constant writes.
- **1.9.231** (2027-01-01): A safer rebuild of the old SQL Server site after a DR failover, found by testing SQL Server DR with an application writing all the time.
- **1.9.230** (2026-12-31): Disaster recovery between data centres now covers SQL Server too: SQL Server 2022 and 2025 Enterprise availability groups join PostgreSQL, Percona XtraDB Cluster, MariaDB Galera, MongoDB, Redis and Valkey.
- **1.9.229** (2026-12-31): Two safeguards for the DR standby controller: after a takeover the licence always stays on the new active controller, and a controller's certificate key can now be changed without pairing again.
- **1.9.228** (2026-12-31): Disaster recovery hardened after a full security and data-safety review of every engine: a stopped switchover now recovers by itself, a returning old main site can never disturb the new one, and every DR action is admin-only.
- **1.9.227** (2026-12-31): Disaster recovery between data centres now covers every engine except SQL Server: MariaDB Galera, MongoDB (Percona Server for MongoDB and MongoDB Community), Redis 8 from redis.io and Valkey join PostgreSQL and Percona XtraDB Cluster.
- **1.9.226** (2026-12-31): Multi-cluster disaster recovery between data centres for PostgreSQL and Percona XtraDB Cluster, and a DR standby controller, tested by switching off a whole data centre under load: 0 of 3,067,439 confirmed writes lost.
- **1.9.225** (2026-12-29): SQL Server live migration, HA endpoints for SQL Server, Redis / Valkey and MongoDB, a query log for SQL Server, and Redis Open Source from redis.io, each tested under load.
- **1.9.224** (2026-12-29): Query log for Redis and Valkey: failed logins, refused commands, sensitive commands and logins, recorded without slowing the server.
- **1.9.223** (2026-12-29): MongoDB tested under load like PostgreSQL and Galera, a query log for Percona Server for MongoDB, and fixes found by those tests.
- **1.9.222** (2026-12-29): Safer failover under load, from a new round of crash, network-split and proxy tests with clients writing to every node.
- **1.9.221** (2026-12-29): Safer failover, self-healing replicas and safer live migration, from a full test round with a 45 GB database.
- **1.9.220** (2026-12-28): Safer storage changes for backups and the query log.
- **1.9.219** (2026-12-28): Security release: stronger checks on database connections, backups and sensitive settings.
- **1.9.218** (2026-12-28): Licensing hardening and clearer licence rules.
- **1.9.217** (2026-12-28): A small clarity fix in the HA endpoint dialog, released together with the new free self-hosted deployment guides.
- **1.9.216** (2026-12-28): HA endpoint and time settings fixes found while testing a self-hosted PostgreSQL deployment end to end.
- **1.9.215** (2026-12-28): Recovery fixes found in failover testing on the test servers.
- **1.9.214** (2026-12-28): Amazon Web Services: a virtual IP inside an Amazon VPC, and recovery fixes found in AWS testing.
- **1.9.213** (2026-12-27): Security: moving a licence to another controller needs an approval.
- **1.9.212** (2026-12-27): Security: fixes from a full security review of the controller, installer and console.
