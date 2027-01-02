# How Stratum CC works

<p align="center"><img src="images/self-hosted-ha-architecture.svg" alt="A Stratum CC controller, two HA proxies with one virtual IP, and a three-node database cluster" width="90%"></p>

## The controller

Stratum CC is one signed program on one Linux server, the **controller**. It serves the web console over HTTPS, keeps its own small database and runs every task as a **job** with a full log. Secrets (database passwords, SSH keys) are stored encrypted with AES-256-GCM under a master key that never leaves the controller.

The controller is **agentless**. It reaches every database server over SSH with a key you give it, runs each step there, and checks the result before it goes on. Nothing is left running on the database servers except the database itself and its standard tools.

If the controller stops, **the databases keep working**: replication, the HA endpoint and the applications do not depend on it. When it comes back it picks up where it was. A standby controller in a second data centre can take over its role.

## A cluster

For each cluster Stratum CC:

1. **checks** the servers first (operating system, disk, ports, packages, time) and stops before changing anything if a check fails;
2. **installs** the database from the vendor's own packages, in the version you choose;
3. creates a **certificate authority for the cluster** and a certificate for each node, so every connection between nodes and from applications uses verified TLS;
4. sets up **replication** with the engine's own method: streaming replication, Galera, replica sets, Sentinel or availability groups;
5. starts **monitoring**: every node, replication lag, disk, certificates and the engine's own health, with alarms by e-mail, Teams, Slack and other channels.

Existing clusters can be **imported** instead of deployed.

## Failover: never lose a confirmed write

<p align="center"><img src="images/cluster-failover.svg" alt="Animation of a failover with no confirmed write lost" width="100%"></p>

When the writable node fails, Stratum CC does not simply take the next node. It compares how far each member got, **fences** the old writer so it cannot accept writes again, and promotes the member that holds every confirmed write. If no member can be proven safe, it waits and tells you why instead of guessing. The [Failover Guide](https://stratumcc.com/assets/docs/stratum-cc-failover-guide.pdf) explains every rule.

## One address for applications: the HA endpoint

Two small proxy servers run HAProxy and Keepalived and share one **virtual IP**. A checker on each proxy asks every database node once a second which one takes writes, and HAProxy sends each connection there. After a failover the same address leads to the new writer within seconds. Applications keep one connection string that never changes. Node certificates also name this address, so clients can check the full certificate through it.

## Backups and restore

Backups use each engine's own tools, are encrypted, get a checksum and are **verified after they are written**. They can be kept on the controller, on SSH storage or on S3-compatible object storage. Point-in-time restore is available where the engine supports it. A restore never overwrites a data directory: the old one is moved aside first.

## Live migration

An existing database (a single server or another cluster) is copied into a new highly available cluster while applications keep writing to the old one. Stratum CC then keeps the two in step and switches over in seconds when you choose, after checking that nothing is missing.

## Disaster recovery

<p align="center"><img src="images/dr-failover.svg" alt="Animation of a DR site taking over after the main data centre is lost" width="100%"></p>

A read-only **DR site** in a second data centre follows the main cluster over TLS with the engine's own replication. A planned switchover moves the main role without losing data; a failover promotes the DR site when the main data centre is lost. A standby controller keeps the configuration and the licence safe.

### Witness in a third site

<p align="center"><img src="images/dr-witness.svg" alt="Animation: a witness in a third site confirms that the main data centre is lost; a person clicks one button and the DR site takes over" width="100%"></p>

**Two data centres provide redundancy. A third witness provides independent confirmation. Together, they add another layer of confidence to disaster recovery failover.**

A small **witness** on a server in a third place (the same signed program, run as `stratum witness`) opens a connection to the database port of every server of both sites every 5 seconds and holds each DR pair's epoch and lease. When the witness and the controller have both lost the main site for the confirmation time (60 seconds by default) while the DR site answers, a critical alarm says so and the failover becomes one click, with no name to type. The epoch goes up at the witness before anything is promoted, so only one controller can ever fail a pair over. Nothing fails over by itself. [DR Witness Guide (PDF)](https://stratumcc.com/assets/docs/stratum-cc-dr-witness-guide.pdf)

## Audit

- **Activity log:** every sign-in and change in Stratum CC, with the old and new value, signed with HMAC-SHA256 and chained.
- **Query log:** who runs which statement on a cluster, written to your own storage, encrypted, with a SHA-256 checksum chain. The database never waits for the log.

## Security

- Verified TLS everywhere, a CA per cluster, automatic certificate renewal without restarts where the engine allows it.
- Two-factor sign-in, admin / operator / viewer roles.
- Releases and updates signed with Ed25519; the installer and the updater refuse anything else.
- No data sent outside your network. The optional update check sends only a daily code, never an identifier.

Read more in the [documentation](https://docs.stratumcc.com/) and on the [security page](https://stratumcc.com/security/).
