# Changelog

Release notes of Stratum CC. The full list is at [stratumcc.com/resources](https://stratumcc.com/resources/#releases).

## 1.9.241 (2027-01-02)

Stratum HA is the new name of the HA endpoint, plus fixes for Percona DR sites, Redis DR rebuilds and the witness. Every existing feature works as before, and databases keep running during the update.

- Stratum HA: the HA endpoint (one virtual IP on two proxies, with routing that follows the writer) is now called Stratum HA in the console, the docs and the guides. Each proxy card shows what its parts do: Health check, Routing (HAProxy) and Address (Keepalived). Only the name changes: running proxies, their services and files are not touched.
- Percona XtraDB Cluster DR: the DR channel now applies with one thread. With several applier threads (the MySQL 8.4 default is 4), a FLUSH PRIVILEGES from the main site never finishes on a Galera node, and everything after it waits while the channel still reports itself running. One thread applies it normally. The controller sets this before every start of the channel, so existing DR sites are covered at once, and their read-only settings file gets it at the next switchover or failover.
- Galera DR rebuild (Percona and MariaDB): a rebuild now makes the site read-only on every node first, before it checks what that site holds. Before, a rebuild that ran before the automatic fence could leave the rebuilt site open for writes. The safety check of the next switchover refused to go on, so nothing was lost, but writes made there existed on that site only. The controller now also closes any node of a DR site that it finds open for writes, instead of only raising the alarm.
- DR alarms (Percona and MariaDB): "Replication lag" warns when the DR site is more than 60 seconds behind, and "DR site stopped applying" (critical) fires when the channel node has applied nothing for 5 minutes while it falls behind. The DR site then shows as degraded. Nothing is lost in that state: what the DR site received stays in its relay log, and the main site keeps it too.
- DR failover: while a failover waits for the DR site to apply what it received, the job now shows what the applier is doing, and points to Troubleshooting when it stays on one statement.
- DR witness: the controller keeps its claim of a new epoch across a restart. Before, a failover that was cancelled, followed by a controller restart, could raise a false "changed by another controller" alarm and lock the pair until the witness was joined again.
- Redis and Valkey: a rebuild no longer stops when a node that was just restarted is still loading its data; it waits and checks again.
- Tested on our test servers: witness failover under confirmed writes with the main site cut off, then rebuild and switchback, on Percona XtraDB Cluster, MongoDB and Redis. Every confirmed write is present on every server afterwards.
- Documentation: "DR site stopped applying" in Troubleshooting.

## 1.9.240 (2027-01-02)

A fix for MariaDB DR sites and a stronger Galera stall check. Every existing feature works as before, and databases keep running during the update.

- MariaDB DR: the DR channel no longer carries sequences. A MariaDB defect stops a Galera DR site from applying when a sequence change arrives through asynchronous replication (an application's NEXTVAL was enough). Stratum now keeps every sequence of the main site off the channel and copies each sequence's value to every DR node itself, every 20 seconds and once more in a switchover after the main site is frozen. The copy adds no transaction to the DR site.
- MariaDB DR: tested on our test servers with sequences in use on the main site, a witness failover (3 sequences moved forward by 1,000,000), a rebuild in 20 s and a switchback in 15 s at the first attempt.
- Galera (Percona XtraDB Cluster and MariaDB): a Synced node that stays behind the other nodes for 5 minutes, even with an empty receive queue, is now shown as "replication stalled" with a critical alarm. Before, only a node whose queue grew was caught.
- Documentation: "Counters and sequences" for every DR engine (docs, DR Guide chapter 11, User Guide 13.5), and the MariaDB "Waiting for certification" case in Troubleshooting.

## 1.9.239 (2027-01-01)

A witness in a third site, and the isolated DR drill for every engine. Every existing feature works as before, and databases keep running during the update.

- DR witness: a small service on a server in a third place (the same stratum binary, run as "stratum witness") watches the database port of every server of both sites and holds each DR pair's epoch and lease. When the witness and the controller have both lost the main site for the confirmation time (60 s by default) while the DR site answers, a critical alarm says so and the failover becomes one click, without typing the cluster's name. Nothing fails over by itself.
- DR witness safety: a failover records the new epoch at the witness before anything is promoted, and only the controller that holds the pair's lease can do that. A controller that sees a newer epoch at the witness than its own raises a critical alarm and refuses switchover and failover for the pair.
- DR witness set-up: "stratum witness install" makes a hardened systemd service with its own user; "stratum witness code" makes a one-time join code that also pins the witness's key. Joining in the DR tab opens the database port of every server for the witness's address only; Remove closes it again.
- Isolated DR drill for MongoDB (Percona Server for MongoDB and Community), Redis, Valkey and SQL Server: one DR node is taken out of its site, made writable on its own and checked, then rebuilt from its site. Tested: SQL Server writable after 1 s, Valkey and Redis at once, MongoDB after 18 s; nothing missing.
- A failover during a Redis or Valkey drill leaves the drill node running and isolated, so the drill's end makes it a replica again without waiting for a Sentinel restart.
- DR background jobs and failovers of MongoDB, Redis, Valkey and SQL Server pairs leave a node in a drill alone.
- New guide: the DR Witness Guide (PDF), with the install, the join, what the witness protects against and what it does not, and the test results.

## 1.9.238 (2027-01-01)

A cleaner DR tab and a better drill report. Every existing feature works as before, and databases keep running during the update.

- DR drill report: the layout of the Stratum CC guides, with your organization name (from Settings) in the header, smaller body text and the brand curves on every printed page.
- DR tab: the DR pair tables line up, the replication age reads in hours and minutes, and empty cards take one line instead of a large picture.
- Applications after a switchover: the DNS update, webhook, both site addresses and the last run are shown as panels across the full width, with the reason of a failure on one line.
- The hooks set-up dialog fits on one screen: four columns, the private CA certificate folded away until needed, shorter hints.
- Licence page: the DR function is named "Multi-cluster DR, standby controller, DR hooks and drills", as all four need it.
- Fixes: the Detach text of a PostgreSQL pair no longer mentions GTIDs; a drill's read check says "1 table" instead of "1 tables".

## 1.9.237 (2027-01-01)

Prove that a DR site can take over without moving your applications: the new isolated DR drill takes one DR node out, makes it writable on its own behind its own firewall rules, checks it and rebuilds it afterwards. Every existing feature works as before, and databases keep running during the update.

- Isolated DR drill for PostgreSQL, Percona XtraDB Cluster and MariaDB DR pairs, on the DR tab (card "DR drill"). Choose a DR node (never the DR leader), a time limit (10 minutes to 24 hours) and optional test clients. The main site, the DR leader and the replication into the DR site are never touched.
- PostgreSQL: the replica is promoted on its own timeline and rewound to the DR leader at the end. Percona and MariaDB: the node leaves its Galera cluster cleanly and runs alone; its saved Galera position is moved aside at once, so it can only come back with a full copy and the drill's writes never reach the cluster.
- Isolation with its own nftables table: the database port (and on Galera the cluster ports) accept only the controller and the listed test clients. Stratum measures how far the node had got and how long the takeover takes, and checks logins, reads and writes (writes only in stratum_drill).
- A printable drill report in the style of the Stratum CC guides, with your organization name, the result, the measured times, a timeline, the checks and sign-off lines (Print / Save as PDF, A4), and the history of earlier drills.
- Safety: the node is in maintenance during the drill; switchover, rebuild and detach wait for it; a failover never waits (the drill node is stopped first and rebuilt from the new main site afterwards); a drill ends by itself at its time limit or after a controller restart. Starting a drill needs the DR licence, ending one never does.
- DR hooks: Test now closes the open hook alarm when every hook works and the name points to the main site. The card "Applications after a switchover" has two equal columns with short values, and a failed DNS update says plainly why (for example "connection refused (is the DNS server running and listening on TCP?)").
- Fixes: on RPM systems the Galera package version was read with the text "package ... is not installed" in front of it; a cluster settings change with allowed client networks was accepted and did nothing (it now says to use Client networks).
- Tested on 1 January 2027 on the test servers: PostgreSQL promoted in 0.2 s and rewound in 14 s (47 GB); Percona back with a full copy in 95 s; MariaDB writable alone after 2 s and back in 46 s; nothing missing in any drill; isolation checked from the test client, the DR site and the main site; a controller restart during a drill; a failover during a Percona drill.

## 1.9.236 (2027-01-01)

After a DR switchover or failover, Stratum can now point applications to the new main site by itself: it moves a DNS name to the new site's address, or calls your own automation with a signed webhook. Every existing feature works as before, and databases keep running during the update.

- DNS update: at the end of every switchover and failover that moves the main site, one name (for example db.example.com) is changed to the new main site's address with a standard dynamic update (RFC 2136) signed with a TSIG key, then read back from the server to check it. Works with BIND, PowerDNS, Knot and Windows DNS with a TSIG-capable setup.
- Webhook: a JSON message signed with HMAC-SHA256 tells your load balancer, scripts or chat which site is now the main site and at what address. Redirects are never followed; a private CA can be added.
- A hook never stops or undoes a switchover or failover: the database is already safe at the new site. Each hook is tried 4 times over about a minute, both at the same time; if one still fails, a critical alarm says exactly what to change by hand.
- DR tab: a new card "Applications after a switchover" to set up, change, test and remove the hooks, with your password. Test changes nothing. Secrets are stored encrypted and never shown again. Setting up hooks for the first time needs the DR licence; existing hooks always run.
- Tested on 1 January 2027 on the test servers with a PostgreSQL DR pair and a real DNS server: in four switchovers the name moved within seconds and every webhook arrived with a valid signature; with the DNS server and the receiver stopped, the switchover still finished, the alarm opened, and it closed at the next successful switchover.

## 1.9.235 (2027-01-01)

The controller keeps its disk tidy: a restart while the DR standby copy runs no longer leaves a full copy of the controller database behind. Every existing feature works as before, and databases keep running during the update.

- Controller copy: the DR standby controller and stratum controller-backup make a working copy of the controller database in a hidden .ctlbackup folder and remove it when the copy is done. When the controller stopped or restarted during a copy, the folder stayed, about the size of the controller database each time. Stratum now removes such folders when it starts and before every new copy, once they are more than an hour old; a copy that is still running is never touched.
- After the update, left-over folders from earlier versions are removed the first time the controller starts.
- Documentation: a new Installation overview page (docs.stratumcc.com/installation) leads through requirements, online or offline installation, checking the download and the first login. The developer guides' sample code is linked from the documentation and the website: github.com/stratumcc/developer-guides.
- Tested on 1 January 2027 on the test controller with 17 clusters: an old left-over folder was removed at start while a fresh one was kept, a full controller backup completed and left no working folder, and every cluster stayed operational.

## 1.9.234 (2027-01-01)

Node certificates now also name the cluster's HA endpoint, so applications can fully verify the server through the endpoint after any failover, and SQL Server works with ODBC Driver 18. New PostgreSQL clusters on Debian and Ubuntu use UTF-8. Every existing feature works as before, and databases keep running during the update.

- TLS, HA endpoint: every node certificate now names the HA endpoint's address and DNS name next to the node's own address. Through the endpoint, an application can check the full name (for example PostgreSQL sslmode=verify-full, MySQL VERIFY_IDENTITY, PHP mysqlnd, the Ruby MongoDB driver) whichever node answers. Before, the check had to skip the host name, and some drivers could not skip it at all.
- SQL Server: the setting HostNameInCertificate named one node, so connections through the endpoint were refused after a failover to another node. It is no longer needed: use Encrypt=Strict with the cluster CA. SQL Server certificates also carry every address as a DNS name, which Microsoft ODBC Driver 18 on Linux needs (PHP sqlsrv, pyodbc, Django, C++ and sqlcmd could not verify the certificate before).
- After the update, and whenever an HA endpoint is added or its address changes, Stratum renews the node certificates within about an hour, from the same CA and one node at a time, without a restart. SQL Server reads its certificate when it starts: run a rolling restart when it suits you. Applications that trust the cluster CA need no change.
- SQL Server: the "restart needed" mark and alarm after a certificate renewal now clear by themselves once SQL Server has started again.
- PostgreSQL on Debian and Ubuntu: new clusters are created with UTF-8 encoding and the C.UTF-8 locale, as on RHEL-based systems. Before, they were created as SQL_ASCII, which stores any bytes without checking them and which some drivers and frameworks refuse. Existing clusters keep their encoding; to move one to UTF-8, deploy a new cluster and use Stratum's live migration.
- Documentation: what happens when a certificate expires and what to do, the names in node certificates, and connecting applications through the HA endpoint with a full certificate check.
- Tested on 1 January 2027 on eight clusters with an HA endpoint (PostgreSQL 18, Percona XtraDB Cluster 8.4 with its DR site, Valkey, Redis, Percona Server for MongoDB and two SQL Server 2025 clusters forming a DR pair): every node received the new certificate; PostgreSQL, Percona, Valkey, Redis and MongoDB loaded it with no restart, and a full name check through each endpoint passed. The SQL Server clusters loaded it with a rolling restart, and the DR link between them reconnected by itself within two minutes.

## 1.9.233 (2027-01-01)

PostgreSQL with the query log: every node that copies the data, and every DR site before it takes writes, now loads the pgAudit library, so DDL statements keep working after a switchover, failover or detach. Every existing feature works as before, and databases keep running during the update.

- PostgreSQL, query log: the query log creates the pgaudit extension, and its event triggers run on every DDL statement. The extension is part of the data, so it reaches every node that copies it, but the library was installed only on the nodes the query log set up. A node added to the cluster later, or the servers of a DR site, served reads and writes normally, but once one of them was a primary every CREATE, ALTER and DROP failed with "could not access file pgaudit". Now a node that copies such data (adding a node, rebuilding one, setting up a DR site) gets the pgAudit package and the library before it starts.
- DR, PostgreSQL: a switchover first checks that every server of the DR site loads pgAudit when the data holds the extension, installs it where it is missing and restarts those standbys one at a time, before anything else changes. If the package cannot be installed, the switchover does not start and says why. A failover or detach does the same but never waits for it: a problem is reported and the DR site takes writes anyway.
- PostgreSQL, adding a node: with the query log on, the new node gets the query log settings as well, so its statements are recorded once it is the primary. Only the new node is restarted for it.
- Console: every item of a cluster's Actions menu has an icon (a plus sign for Add node), and the cluster list on the home page always shows its count and page buttons.
- Website: the home page pictures match the current console: the cluster and node counts inside the status charts, the cluster list's page buttons, and the new PostgreSQL and Galera topology views.
- PostgreSQL, adding a node: the warning about other PostgreSQL versions no longer counts add-on packages of the same version (such as postgresql-18-jit) as another version.
- Query logging itself is unchanged: on servers that the query log does not cover, pgAudit is loaded but logs nothing.
- Documentation: the new DR Operations Guide (PDF) covers detaching a DR site and setting it up again, how long the first copy of a large database takes and what it costs production, and how to test the DR standby controller and switch back.
- Tested on 1 January 2027 with an application writing all the time: a PostgreSQL DR switchover to the DR site and back, where the DR servers get pgAudit before the switchover and DDL works on the new main site, then a detach and a new DR setup with 47 GB, where every DR server loads pgAudit right after its copy, and adding an empty server to a 47 GB PostgreSQL cluster (the copy takes 7 minutes, the whole job 8 minutes; the new node gets pgAudit and the query log settings). No confirmed write is lost.

## 1.9.232 (2027-01-01)

Security fixes from a full review of the code, a website search fix, and DR switchovers tested on every database under constant writes. Every existing feature works as before, and databases keep running during the update.

- Security: Retry runs a failed job again only after the same checks as its first start. A job that would change a DR site (a restore, opening a node for writes, a new database, moving the writer, a migration into the cluster) is checked again when it starts and stops before it changes anything if the cluster has become a DR site or is in a switchover. Retrying a job that needs the administrator role asks for your password.
- Security: removing a cluster from the controller asks for your password. The window now says that the cluster's backup encryption key is forgotten too, and to copy it first when the cluster has encrypted backups or query log archives.
- Security: a stored SSH password is sent without a password check only to a node on its cluster's SSH port. Testing it against another port of a node, or choosing that port for the controller's own access, asks for your password.
- DR, PostgreSQL: right after the promotion in a switchover, synchronous replication on the new primary names its own site's standbys. Before, a value the promoted server kept from an earlier role could name servers that never connect to it, and commits waited until the end of the switchover (33 s in a test; 1.1 s now).
- DR, Redis and Valkey: after a Sentinel failover inside the main site, the DR leader kept copying from the old primary (now a replica), so the data still arrived but a switchover was refused. Stratum now points the DR leader at the new primary within about a minute, with a partial resynchronisation.
- DR, SQL Server: the guide explains that a switchover is abandoned, with nothing lost, when a transaction in flight leaves the sites one log block apart; running it again passes.
- Website: the search window closes only with its Esc button or the Esc key, not with a click outside it.
- Tested on 1 January 2027 with an application writing all the time: a DR switchover to the DR site and back home for PostgreSQL, Percona XtraDB Cluster, MariaDB, Percona Server for MongoDB, MongoDB, Valkey, Redis and SQL Server. None of 47,986 confirmed writes is lost, writes pause about 1 s in a PostgreSQL, Redis or SQL Server switchover, and every DR server refuses writes while it is a DR site.

## 1.9.231 (2027-01-01)

A safer rebuild of the old SQL Server site after a DR failover, found by testing SQL Server DR with an application writing all the time. Every existing feature works as before, and databases keep running during the update.

- Fix: a SQL Server rebuild could fail with error 945 when the old site's servers started again, reconnected to the new main site and were interrupted while rolling back. The old site's own group could also take writes for a few seconds while the groups were removed. Now every server of the old site is stopped and its files are copied aside first, the new main site drops the distributed group before any of them starts, and each server is emptied while SQL Server listens on 127.0.0.1 only, so nothing can write to it. If a step fails, the server is stopped and fenced again, and Rebuild can run once more.
- A rejoin snapshot on a server that is rebuilt becomes a checked backup file in the saved folder: the whole database when its source opens, every table and row otherwise. A snapshot SQL Server cannot read (its source is still restoring) is named in the job with the saved folder that holds its files.
- Tested on 1 January 2027 with an application writing all the time: setup, a switchover there and back, a failover with the main site cut off, a rebuild and the switch home. None of 75,914 confirmed writes is lost, writes pause 1.5 s in a switchover, and an application login reaches every DR server with the setup.
- Guides: the DR Guide (PDF), the documentation and the website's SQL Server DR section have the new rebuild steps and the results.

## 1.9.230 (2026-12-31)

Disaster recovery between data centres now covers SQL Server too: SQL Server 2022 and 2025 Enterprise availability groups join PostgreSQL, Percona XtraDB Cluster, MariaDB Galera, MongoDB, Redis and Valkey. Every existing feature works as before, and databases keep running during the update.

- SQL Server DR: a distributed availability group joins the main cluster's availability group and the DR cluster's own one. The DR primary forwards every change to the other DR replicas, which answer reads and refuse writes. Setup gives the DR site the main site's endpoint certificate, seeds every database automatically and copies the logins of the databases' users with the same SID and password hash; they are checked again every hour.
- SQL Server switchover: commits wait for the DR site until both sites are synchronized, the main site stops taking writes, Stratum compares the last hardened log position of every database on both sites, then the DR site takes the primary role. About 15 seconds in our tests. A switchover stopped halfway (controller restart) is finished or undone by itself from the live roles.
- SQL Server failover: fences every main-site server it can still reach, closes the link to the old site and promotes the DR site. A server of the old site that comes back still taking writes is stopped by the monitor within seconds. Rebuild copies its database files aside cold in /var/lib/stratum-dr-saved before it seeds it again.
- A planned or forced promote inside the main site moves the distributed availability group to the new primary within a minute.
- Fix: long SQL Server statements (an availability group join, a role change) no longer stop at the client's 10-second read timeout while the server keeps working.
- Fix: Rejoin of a fenced former SQL Server primary retries the secondary role for up to five minutes when SQL Server still refuses it right after its group was taken offline.
- Guides: the DR Guide (PDF), the Disaster recovery and SQL Server pages of the documentation and the website's step-by-step engine section cover SQL Server.

## 1.9.229 (2026-12-31)

Two safeguards for the DR standby controller: after a takeover the licence always stays on the new active controller, and a controller's certificate key can now be changed without pairing again. Every existing feature works as before, and databases keep running during the update.

- Licence after a takeover: the new active controller confirms its licence twice at once (retried every five minutes until the activation service answers). If the former controller still runs and confirms, it is the copy that loses the licence within hours, never the new one. Databases are never affected.
- Closed networks (licence file, no internet): nothing can notice two controllers, so the former active controller must stay stopped when its data centre comes back, or be paired as the new standby. The guides say so.
- Settings > DR standby > Change the controller key: a new private key and certificate for the controller's web address. A paired controller (active or standby) is told the new key first over the connection it already trusts and keeps working without pairing again; if it cannot be reached, nothing changes. The old key is deleted. Change it once a year, or at once if a copy may have leaked.

## 1.9.228 (2026-12-31)

Disaster recovery hardened after a full security and data-safety review of every engine: a stopped switchover now recovers by itself, a returning old main site can never disturb the new one, and every DR action is admin-only. Every existing feature works as before, and databases keep running during the update.

- A switchover stopped by a controller restart, a lost connection or a cancel is finished or undone from the live state on every engine (PostgreSQL, Percona, MariaDB, MongoDB, Redis, Valkey): the monitor does it by itself after three quiet minutes, nothing is lost either way, and an alarm says what happened. A stopped failover raises a critical alarm instead.
- Redis and Valkey: DR servers announce a never-routed address to the main site, so its Sentinels can never reach them; after a failover the new site also closes its firewall to the old one. Pairs made by an older version are brought over by themselves.
- Galera failover waits until the DR site has applied everything it received (it never discards a relay log), and a switchover freeze refuses when a member the controller cannot reach could still take writes.
- Galera start guards compare epochs (a small table stratum_dr.epoch replicates them), MariaDB accounts that can write while read-only are locked during a switchover and unlocked after, and the DR replication account is limited to the nodes' addresses.
- PostgreSQL: DR peers rewind with a dedicated non-superuser login, start-guard marks live in a root-only folder, a failover run again continues with an already promoted node, and DR needs verified TLS.
- After a failover, ids move forward by at least a million or a tenth of their value, never past a column's or sequence's largest value.
- Standby controller: a takeover is refused while anything answers at the active controller's address, and a takeover never applies service settings from the copy.
- Every DR job needs the admin role to retry or cancel; DR actions are started again from the DR tab, and both clusters of a pair are reserved while one runs (a failover is never blocked by a job on the lost site).
- Detach closes the firewall to the other site on every engine and removes the DR logins; release re-reads the pair before it opens a node.

## 1.9.227 (2026-12-31)

Disaster recovery between data centres now covers every engine except SQL Server: MariaDB Galera, MongoDB (Percona Server for MongoDB and MongoDB Community), Redis 8 from redis.io and Valkey join PostgreSQL and Percona XtraDB Cluster. Every existing feature works as before, and databases keep running during the update.

- MariaDB Galera DR: one GTID replication channel from a source node of the main cluster into the DR leader, with a GTID domain per site and strict GTID mode on the receiving side. Setup turns on the binary log and Galera GTIDs with a rolling restart when they are off, one node at a time.
- MariaDB failover and rebuild: sequences move forward with SETVAL, the promoted site numbers on after its history, and transactions only the lost site had are saved as SQL in /var/lib/stratum-dr-saved.
- MongoDB DR (Percona Server for MongoDB and MongoDB Community): the replica set is stretched over both data centres with hidden, non-voting DR members that are never elected. Switchover moves the votes in seconds; failover is a forced reconfiguration confirmed by typing the main cluster's name. Rebuild keeps the old data in a folder beside it.
- Redis and Valkey DR: the DR site's leader copies the main primary over TLS, the other DR servers copy the leader, and no Sentinel can promote a DR server. Switchover locks the main primary until the DR leader has every byte; the monitor stops and fences an old-site server that still takes writes when it comes back; rebuild copies each dataset aside first.
- DR detach for Redis and Valkey: the main site's Sentinels stop watching before the DR leader becomes a primary, and watch only the main servers afterwards.
- PostgreSQL and Galera DR: an old main-site node that comes back writable after a failover (cut off rather than stopped) is fenced by the monitor.
- HA endpoint: the proxies of a Redis or MongoDB DR site count as a ready standby.
- Fix: a Reconfigure of Redis or Valkey kept only the default user, so the HA endpoint's monitoring login was lost. Every ACL user Stratum did not create is kept now.
- Fix: Redis and Valkey configure on AlmaLinux 10 stopped when the packaged configuration had no modules.
- Fix: Redis and Valkey configure restores the SELinux labels of the data and log folders, so a recreated folder no longer keeps the server from starting.
- Fix: deploying MariaDB Galera on AlmaLinux treated the empty test database the package creates as user data.
- Dashboard: clusters in pages of 10, interactive donuts, and plain hyphens instead of long dashes in the console and messages.
- Guides: the DR Guide (PDF) and the Disaster recovery page of the documentation cover every engine, the website has a step-by-step section per engine, and chapter 13 of the release test report has the results.

## 1.9.226 (2026-12-31)

Multi-cluster disaster recovery between data centres for PostgreSQL and Percona XtraDB Cluster, and a DR standby controller, tested by switching off a whole data centre under load: 0 of 3,067,439 confirmed writes lost. Every existing feature works as before, and databases keep running during the update.

- Multi-cluster DR: a second cluster in a second data centre follows a PostgreSQL 14 to 18 or Percona XtraDB Cluster 8.0 / 8.4 cluster over TLS replication (streaming into the DR leader, or a GTID channel), read-only, from the new DR tab of the cluster.
- DR switchover: moves production to the other site without losing a transaction; writes stop, the DR site applies everything, then the roles swap and the old main site follows.
- DR failover: for a lost main site, started from the DR side with the main cluster's name typed. The old site is fenced wherever it answers and marked stale; sequences and AUTO_INCREMENT counters move forward so new rows never reuse an id.
- Epochs and start guards: every node knows its site's epoch; a returning old main site starts read-only (or not at all) and never takes writes until it is rebuilt.
- DR rebuild: the old site follows again by rewind or GTID when it can, otherwise by a fresh copy with the previous data directory kept aside. Percona transactions only the lost site had are saved as SQL in /var/lib/stratum-dr-saved.
- DR standby controller (Settings > DR standby): a second controller in the DR site fetches an encrypted, verified copy of this one every 5 to 30 minutes over HTTPS. Take over in about three minutes when the active controller is lost; fail back the same way. A takeover is refused while the active controller answers.
- The standby needs no licence of its own: a takeover carries the licence, and a replaced controller stops using it. Setting up DR and pairing a standby are licensed functions (included in the 30-day test); existing pairs, switchover, failover and takeover work in every licence state.
- After a takeover with the main site lost, the controller adds its own accounts on a read-only Percona DR site, so the failover is not blocked; a failover that stopped at its promotion continues when run again.
- Guides: a public DR Guide (PDF), a Disaster recovery page in the documentation, and chapter 12 of the release test report with the full data-centre drill.

## 1.9.225 (2026-12-29)

SQL Server live migration, HA endpoints for SQL Server, Redis / Valkey and MongoDB, a query log for SQL Server, and Redis Open Source from redis.io, each tested under load. Every existing feature works as before, and databases keep running during the update.

- SQL Server: live migration from another SQL Server cluster this controller manages, with log shipping from the old cluster's own backups: a full backup restored WITH NORECOVERY, then a log backup every minute applied in order. The switch-over checks that both sides stop at the same log sequence number and compares every table's row count. The old cluster keeps its data read-only, and its backup chain stays intact. SQL logins are copied with the same SID and password.
- HA endpoint (load balancer) for SQL Server availability groups, Redis / Valkey with Sentinel and MongoDB replica sets: one virtual IP that always leads to the one writable member. If two members report themselves the writer, the proxies route to neither. The monitoring logins see no data (SQL Server: VIEW SERVER STATE; Redis: ROLE and PING only; MongoDB: no login).
- HA endpoint: Review plan refuses a member whose recorded host name the proxies cannot resolve, and says how to fix it.
- SQL Server: query log from SQL Server Audit, asynchronous and set to continue on failure, so a statement never waits for it. Records are sealed, encrypted and checksum-chained like those of the other databases.
- SQL Server: choosing the edition or entering a product key is clearer, with a card for each edition and what it costs.
- SQL Server: planned switchover follows Microsoft's procedure; a former primary rejoins by itself, and joining a node retries when the availability group is still settling.
- SQL Server: an availability group with no database yet is no longer shown as degraded.
- Redis Open Source 8 from redis.io can be deployed: its signing key is checked before anything is installed, and OS updates bring newer 8.x releases, never Redis 9. Stratum never replaces Redis or Valkey that is already installed.
- Redis / Valkey: after a promotion, the former primary follows the new one within seconds, instead of up to 20 seconds as a second primary.
- Redis / Valkey: Stratum's service drop-in restarts a crashed Redis or Valkey by itself (Restart=on-failure), also where the distribution's unit does not.
- Redis / Valkey: an unreachable former primary is no longer shown as a second primary after Sentinel has promoted another node.
- MySQL / MariaDB migration: Check source names the privilege needed to make the old server read-only at the switch-over. On MariaDB 10.11 and newer that is READ_ONLY ADMIN, because SUPER no longer includes it.
- Deploy wizard: each distribution shows what it is, where it is installed from and its licence. The topology view lays out clusters of any size evenly.

## 1.9.224 (2026-12-29)

Query log for Redis and Valkey: failed logins, refused commands, sensitive commands and logins, recorded without slowing the server. Every existing feature works as before, and databases keep running during the update.

- Redis / Valkey: the query log can be turned on. Redis and Valkey have no audit log, so a small Stratum service on each node asks the local server every 5 seconds for its ACL log, client list and command counters, and records failed logins, commands the ACL refused, sensitive commands (FLUSHALL, FLUSHDB, CONFIG SET, ACL changes, modules, functions) and new connections, with user and client address. The server is not changed or restarted.
- Redis / Valkey: the service runs at the lowest priority, capped at 10% of one CPU core and 64 MB; in tests it used about 1% of one core and the server's throughput was the same with it on and off. With many clients connected it lists them less often, so the server never pauses for it.
- Redis / Valkey: repeats are counted, not listed. A connection pool is one record ("20 connections"); the same login, failed login or refused command from the same source again is written as one summary when its window is over (10 minutes for logins, 5 for failures), so the files stay small.
- Redis / Valkey: the records are sealed, encrypted, checksum-chained, collected to your storage and searched like those of the other databases. Reads and writes of single keys are not recorded.
- Stratum's own connections to Redis and Valkey now carry the name stratum-controller, so the query log can leave them out.

## 1.9.223 (2026-12-29)

MongoDB tested under load like PostgreSQL and Galera, a query log for Percona Server for MongoDB, and fixes found by those tests. Every existing feature works as before, and databases keep running during the update.

- MongoDB: the query log now works on Percona Server for MongoDB (free), with the same search, export, encryption and checksum chain as the other databases. Turning it on restarts the members one at a time, the primary last. MongoDB Community has no audit log, so it has no query log.
- MongoDB: adding, removing or promoting a member, and the rejoin after a data file restore, work again; MongoDB refused the replica set change because a time limit was sent twice.
- MongoDB: Resync adds a member back to the replica set when a restore left it out of the configuration.
- MongoDB: Percona's usage telemetry is switched off on Percona Server for MongoDB nodes, as on Percona XtraDB Cluster.
- Query log: a search now reads the newest records of a node whose open log file is large, for every database.
- Deploy wizard: PostgreSQL is selected first, and the databases are listed as PostgreSQL, MySQL / MariaDB Galera, MongoDB, Redis / Valkey, SQL Server; MongoDB Community stays the first MongoDB choice.
- The Failover Guide adds the Failover assistant and the MongoDB tests, and the Multi-Writer Guide adds MongoDB: 417,288 confirmed writes through 16 failure and switchover scenarios, 0 lost.

## 1.9.222 (2026-12-29)

Safer failover under load, from a new round of crash, network-split and proxy tests with clients writing to every node. Every existing feature works as before, and databases keep running during the update.

- PostgreSQL: a former primary that comes back writable after a failover (for example when its network returns) is now stopped within seconds, also while another job of the cluster runs. Before, the stop could wait behind a long repair, and the HA address refused writes meanwhile.
- PostgreSQL: after a failover, a replica whose replication slot was invalidated earlier now streams again through a new slot instead of being copied again in full; writes resume sooner after the promotion.
- Galera: state-transfer settings are aligned on every member before a node starts, so a node configured by an older version no longer blocks a crashed node from rejoining.
- Galera: when two of three nodes fail at once, cluster recovery reads the state of nodes that are still starting from their log and restarts them quickly, instead of waiting for the next attempt 10 minutes later.
- New public Failover Guide and Multi-Writer Guide (PDF), with measured results, a checklist for incidents and failover drills: stratumcc.com/failover and stratumcc.com/multi-write.

## 1.9.221 (2026-12-29)

Safer failover, self-healing replicas and safer live migration, from a full test round with a 45 GB database. Every existing feature works as before, and databases keep running during the update.

- Live migration switch-over: Stratum now refuses, with nothing changed, when a per-database or per-login setting would keep the old PostgreSQL server writable after the switch-over (Check source reports it too, with the command that fixes it). Such writes would otherwise stay on the old server.
- Live migration switch-over: the row count of every table is compared by default, now also for tables with hundreds of millions of rows (no 60 s limit). For a very large database the administrator can skip the count for one switch-over; the log says so.
- PostgreSQL: a replica that fell so far behind that PostgreSQL invalidated its replication slot is now rebuilt automatically (the rebuild used to fail on the old slot).
- Failover: Galera re-reads node positions before starting the cluster, Redis / Valkey keeps the old primary's writes paused until it really follows the new one, and PostgreSQL refuses an automatic failover it cannot prove safe.
- Controller: running jobs get time to finish on a stop or update; jobs of one cluster run in order; storage writes are flushed to disk before old copies are removed.
- Migration progress shows copied bytes; after a stopped switch-over the console says the old server stays read-only and how to reopen it.

## 1.9.220 (2026-12-28)

Safer storage changes for backups and the query log. Every existing feature works as before, and databases keep running during the update.

- A storage is added only after its connection test passes (write, read back and delete a test file): a wrong address, a missing bucket or a wrong key is refused. A storage that holds backups or query log files cannot be pointed elsewhere or removed.
- Changing a cluster's query log storage first keeps the current storage as a readable archive, then switches. Choose to keep the old files where they are, or move them: a background job copies and verifies each file, then removes the old copy, and collection never waits for it.
- The cluster's own query log folder on an earlier storage can be added as an archive with nothing to paste; search, verify and export read it with the current files.
- A cluster's lists show its own backups and query log folders; those of the controller's other clusters only on request.

## 1.9.219 (2026-12-28)

Security release: stronger checks on database connections, backups and sensitive settings. Every existing feature works as before, and databases keep running during the update.

- Imported clusters with Encrypted TLS remember each node's certificate and refuse a different one before logging in; a changed certificate raises an alarm, and an administrator can accept a renewed one.
- Live migrations from PostgreSQL, MongoDB and Redis in Require mode pin the old server's certificate, as MySQL and MariaDB migrations already did.
- Encrypted backups carry an HMAC made with the backup key, checked when the backup is verified and before a restore changes anything. Older backups still restore.
- Changing the update download address, adding a webhook or a new alert recipient asks for your password.
- Turning two-factor sign-in on or off signs out your other sessions; editing a user no longer clears a sign-in lockout (Unlock does).
- Passwords can no longer appear in job logs when a database tool reports an error.

## 1.9.218 (2026-12-28)

Licensing hardening and clearer licence rules. Every licence issued before keeps working, older controllers keep working, and nothing in licensing ever stops a database.

- Licence limits now hold in every case: adding nodes or clusters, and retrying a failed job, check the licence the same way as starting the work.
- Two running copies of one controller (a cloned virtual machine, or a backup restored next to a controller that still runs) can no longer share one licence: the licence stays on one copy, and the other stops using it within a few hours and says so.
- Licence time: dates count from the activation, in the activation service's time. Changing the server's time zone or clock gains nothing; a clock that runs ahead does no lasting harm once corrected.
- Nodes added during the 30-day test count only for the test; after it, the free edition's size or the licence applies.
- After a licence ends, normal updates continue as long as the controller stays within the free edition (1 cluster, 3 nodes); security updates always install.
- Unchanged: databases keep running during the update, restore is never locked, no backup is ever deleted, and every existing feature works as before.

## 1.9.217 (2026-12-28)

A small clarity fix in the HA endpoint dialog, released together with the new free self-hosted deployment guides.

- HA endpoint (PostgreSQL): the option "Allow logins from the proxies" now says what it really writes to pg_hba.conf: application users may log in through the proxies with scram-sha-256, while the cluster administrator stays refused there (as it already was since 1.9.216). The rules themselves have not changed.
- New: two free, tested PDF guides at https://stratumcc.com/self-hosted/ take you from an empty virtual machine to a highly available PostgreSQL cluster on your own servers, and add one always-on address with HAProxy and Keepalived. They include checklists, placement across hypervisor hosts and measured failover, recovery and migration results.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.

## 1.9.216 (2026-12-28)

HA endpoint and time settings fixes found while testing a self-hosted PostgreSQL deployment end to end.

- HA endpoint: Review plan no longer refuses the endpoint when the proxies cannot yet reach the database port only because the nodes' own ufw or firewalld has no rule for them. Applying adds those rules (as it always did), so the plan now lists them as steps with a warning. It still refuses when something else is in the way: routing, a ufw rule that denies the port, nothing listening on the port, or firewall management turned off for the cluster. Before, a cluster deployed with restricted client networks (the secure default) could not get an HA endpoint without opening the port by hand.
- HA endpoint: removing a PostgreSQL endpoint now also removes the proxies' firewall rules for the database port on the nodes (Galera already did). A node added or rebuilt later now lets the endpoint's proxies in, like the nodes that were there when the endpoint was applied.
- Settings > Time zone: the HA endpoint proxies now get the same time zone and clock synchronisation as the controller and the nodes, so failover timelines line up in every log. A server entered by host name in one cluster and by address in another is changed and counted once.
- Deploy: a server entered twice under different addresses (same machine and boot) is refused before anything is installed; cloned virtual machines that share a machine id get a warning with the commands to give each its own.
- Job logs: a copied log line keeps a space between the host and the message.
- Tested on Ubuntu 24.04 VMs with PostgreSQL 18 (TLS, synchronous replication) and two HAProxy/Keepalived proxies: deploy, HA endpoint, planned switchover, rolling update, proxy loss, primary loss with automatic failover (no acknowledged write lost), service crash recovery and a live migration.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.

## 1.9.215 (2026-12-28)

Recovery fixes found in failover testing on the test servers.

- Alarms: a condition that stays true (for example "Short oplog window" on MongoDB, "Multiple primaries", or SQL Server databases outside the availability group) now keeps one open alarm. Before, a new alarm and a new notification were created on every check: 960 in under three hours on one cluster.
- PostgreSQL: an automatic failover that was refused as unsafe no longer delays the next one by 10 minutes. Once the primary came back and ran for a minute, a new failure of the primary is handled at once. A failover that did promote a replica keeps its full 10-minute pause, so failovers cannot repeat in a loop.
- Settings > Time: when synchronisation sets a node's clock by 2 seconds or more, the job logs it and restarts Redis/Valkey Sentinel on that node. Before, a clock set back by minutes left Sentinel unable to fail over (tested: set back 391 s, no failover; with this release 8 s).
- Tested on AlmaLinux 10 with PostgreSQL 18, Percona XtraDB Cluster 8.4, Valkey 8.1 and Percona Server for MongoDB 8.0: backup and restore on every engine, loss of a whole node, failover and rejoin. The PostgreSQL change is covered by automated tests.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.

## 1.9.214 (2026-12-28)

Amazon Web Services: a virtual IP inside an Amazon VPC, and recovery fixes found in AWS testing.

- HA endpoint: new option "The proxies are EC2 instances in an Amazon VPC (AWS)". An Amazon VPC ignores the usual address announcements, so the proxy that takes over also assigns the virtual IP to its own network interface with the EC2 API. Both proxies need an IAM role that allows ec2:AssignPrivateIpAddresses. Review plan checks each proxy's Region, interface and role, and confirms the permission with a dry run, before anything changes. Endpoints without this option work exactly as before.
- Galera: when every node of a cluster was shut down cleanly (for example all instances stopped), the cluster is now bootstrapped from the most advanced node once the hosts answer again and the 5-minute grace has passed. Before, the controller kept waiting for the databases to start by themselves, which Galera does not do after a clean shutdown.
- PostgreSQL: after a failover, the former primary rejoins as a replica as soon as its host is back. Before, a rejoin could be tried while the host was still off and then waited 10 minutes for the next attempt.
- PostgreSQL: while the primary's host stays powered off, the restart attempt is no longer repeated every 10 minutes; it is tried again when the host answers.
- Storage: sizes of 1 TB and more are shown in TB or PB (an Amazon EFS share showed its free space as 8589934592.0 GB).
- Tested on AWS: PostgreSQL 18, MariaDB Galera 11.4 and Redis on Ubuntu 24.04, with failover, backups to Amazon S3 (and Amazon EFS) and restore, and the controller on Amazon Linux 2023. Amazon Linux 2023 is supported for the controller; use Ubuntu 24.04 LTS or AlmaLinux / Rocky Linux 9 for database nodes.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.

## 1.9.213 (2026-12-27)

Security: moving a licence to another controller needs an approval.

- Licence: the licence key alone no longer takes a licence away from a controller that is in use. When another controller asks for it, the move waits for an approval: an administrator of the controller that has the licence allows or refuses it under Settings > Licence (with password and two-factor code), or the licence contact approves it with a link Stratum CC sends by e-mail.
- Licence: the controller that has the licence shows a waiting request within an hour, with an alarm. A request nobody in your team made means someone else has your key: refuse it and ask support for a new key.
- Licence: a controller that is switched off or gone is still replaced without help: the licence moves when its confirmation ends (at most 7 days), or support moves it sooner. A controller restored from its controller backup keeps its licence, as before.
- Licence: after a move, the old controller keeps taking backups for 7 more days, so the databases are never without backups while the new controller takes over.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.

## 1.9.212 (2026-12-27)

Security: fixes from a full security review of the controller, installer and console.

- Installer: the online installer (install-stratum.sh) no longer installs when the server cannot check the release signature (no OpenSSL 3). Every supported Linux release has OpenSSL 3. To accept a checksum-only check on purpose, run it with --no-signature-check.
- Installer: running install-stratum.sh or install.sh again never installs an older version than the one installed, so an old release cannot be slipped in. Going back on purpose needs --allow-downgrade. The in-app updater already refused this.
- Jobs: cancelling a job that only an administrator may start (restore, upgrade, migration switch, HA endpoint changes and similar) now needs the admin role, so it cannot be stopped halfway by an operator. Operators can still cancel their own kinds of jobs, such as backups.
- Reports: operators can e-mail reports to console users and to the e-mail alert recipients set in Settings. Sending a report or a report schedule to any other address needs an administrator. Existing schedules keep their recipients.
- Console: password fields tell the browser what they are, so a saved sign-in password is no longer filled into the sudo password field.
- Unchanged: databases keep running during the update, no settings change, and every existing feature works as before.
