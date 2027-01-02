<p align="center"><a href="https://stratumcc.com/"><img src="docs/images/banner.jpg" alt="Stratum CC web console: every cluster and its health on one page" width="100%"></a></p>

<h1 align="center">Stratum CC</h1>
<p align="center"><b>Self-hosted database orchestration for PostgreSQL, MySQL / MariaDB, MongoDB, Redis / Valkey and SQL Server</b></p>
<p align="center"><a href="https://stratumcc.com/resources/#releases"><img src="https://img.shields.io/badge/release-1.9.240-6d4aff?style=for-the-badge" alt="Latest release"></a> <a href="https://docs.stratumcc.com/"><img src="https://img.shields.io/badge/docs-docs.stratumcc.com-2dd4bf?style=for-the-badge" alt="Documentation"></a> <a href="https://stratumcc.com/"><img src="https://img.shields.io/badge/web-stratumcc.com-1e1b4b?style=for-the-badge" alt="Website"></a></p>
<p align="center"><a href="https://stratumcc.com/">Website</a> · <a href="https://docs.stratumcc.com/">Documentation</a> · <a href="https://download.stratumcc.com/stratum/">Download</a> · <a href="https://demo.stratumcc.com/">Live demo</a> · <a href="https://stratumcc.com/video-guide/">Video guides</a> · <a href="https://github.com/stratumcc/developer-guides">Developer guides</a></p>

Stratum CC deploys, monitors, backs up, fails over and live-migrates database clusters on servers you own. It is one signed Linux program with a web console. It is agentless: it reaches the database servers over SSH and installs nothing else on them. It installs in about a minute, online or fully offline, and sends no data outside your network.

> **Never lose the data: it is the main principle of Stratum CC.** Failover happens only when it cannot lose a confirmed write, backups are verified after they are written, and data directories are moved aside, never deleted, before a rebuild or restore.

## What it manages

| | Database | Topology |
| :---: | --- | --- |
| <img src="docs/images/db-postgres.svg" width="28" alt=""> | **PostgreSQL** 14 to 18, community or Percona | Streaming replication, synchronous standbys, fenced automatic failover |
| <img src="docs/images/db-percona.svg" width="28" alt=""> | **Percona XtraDB Cluster** 8.0 and 8.4 | Galera, single-writer or multi-writer |
| <img src="docs/images/db-mariadb.svg" width="28" alt=""> | **MariaDB Galera** 10.11, 11.4 and 11.8 | Galera, single-writer or multi-writer |
| <img src="docs/images/db-mongodb.svg" width="28" alt=""> | **MongoDB** 7.0 to 9.0: Community, Enterprise, Percona Server | Replica sets |
| <img src="docs/images/db-redis.svg" width="28" alt=""> | **Redis** 8 and **Valkey** 8 | Primary and replicas with Sentinel |
| <img src="docs/images/db-mssql.svg" width="28" alt=""> | **Microsoft SQL Server** 2019, 2022 and 2025 on Linux | Always On availability groups |

Every engine gets deployment or import, monitoring and alarms, automatic failover, verified backups, one HA endpoint (a virtual IP in front of the cluster), live migration and disaster recovery to a second data centre. See [how it works](docs/how-it-works.md).

<p align="center"><img src="docs/images/cluster-failover.svg" alt="Animation: a failover behind one virtual IP; node 1 goes offline, Stratum CC fences it and promotes node 2, traffic follows and node 1 rejoins; 0 confirmed writes lost" width="100%"></p>

<p align="center"><img src="docs/images/dr-failover.svg" alt="Animation: disaster recovery between a main and a DR data centre; the main site is lost and the DR site is promoted" width="100%"></p>

<p align="center"><img src="docs/images/dr-witness.svg" alt="Animation: a witness in a third site confirms that the main data centre is lost; a person clicks one button, the epoch goes up at the witness first and the DR site takes over" width="100%"></p>

<p align="center"><img src="docs/images/dashboard.webp" alt="The Stratum CC dashboard with every cluster, its nodes and open alarms" width="90%"></p>

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/images/deploy.webp" alt="Deploying a new cluster: engine, version, nodes and checks"><br><sub><b>Deploy</b>: pick the engine, version and servers; checks run before anything changes.</sub></td>
<td width="50%"><img src="docs/images/backups.webp" alt="Backups of a cluster with schedules and verification"><br><sub><b>Backups</b>: encrypted, verified after they are written, with schedules and restore.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/ha-endpoint-dialog.webp" alt="Setting up the HA endpoint with two proxies and one virtual IP"><br><sub><b>HA endpoint</b>: two proxies and one virtual IP, installed and watched by Stratum CC.</sub></td>
<td width="50%"><img src="docs/images/live-migration.webp" alt="Live migration with copy progress and lag"><br><sub><b>Live migration</b>: copy progress and lag while applications keep writing.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/dr-tab.webp" alt="The DR tab of a cluster with the main site and the DR site"><br><sub><b>Disaster recovery</b>: the main site and the read-only DR site, with switchover.</sub></td>
<td width="50%"><img src="docs/images/querylog.webp" alt="The query log of a cluster with its storage and archives"><br><sub><b>Query log</b>: who runs which statement, encrypted on your own storage.</sub></td>
</tr>
</table>

## Install

Use a dedicated 64-bit Linux server with systemd (x86_64 or ARM64, 2 GB RAM, 2 GB free disk), not one of the database servers. The full guide is in [docs/install.md](docs/install.md).

**With wget**

```bash
wget https://download.stratumcc.com/stratum/install-stratum.sh https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print: install-stratum.sh: OK
sudo bash install-stratum.sh
```

**With curl**

```bash
curl -fsSL --remote-name-all https://download.stratumcc.com/stratum/install-stratum.sh https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print: install-stratum.sh: OK
sudo bash install-stratum.sh
```

Then open `https://SERVER-IP:9443`, enter the setup token the installer prints and create the first administrator.

> [!IMPORTANT]
> Back up `/var/lib/stratum/master.key` to safe storage away from the controller. Stored passwords and SSH keys cannot be decrypted without it.

Offline installation, signature checks, updates and installer options: [docs/install.md](docs/install.md).

## Guides

| Guide | |
| --- | --- |
| [User Guide](https://stratumcc.com/assets/docs/stratum-cc-user-guide.pdf) (PDF) | Every screen and task of the web console, from the first sign-in to backups and failover. |
| [Self-Hosted Guide](https://stratumcc.com/assets/docs/stratum-cc-self-hosted-guide.pdf) (PDF) | From an empty virtual machine to a three-node PostgreSQL cluster with TLS and automatic failover. |
| [Self-Hosted HA Guide](https://stratumcc.com/assets/docs/stratum-cc-self-hosted-ha-guide.pdf) (PDF) | Two proxy VMs share one virtual IP in front of the cluster; Stratum CC installs and watches them. |
| [AWS VPC Deployment Guide](https://stratumcc.com/assets/docs/stratum-cc-aws-vpc-guide.pdf) (PDF) | A private VPC in three Availability Zones with an HA virtual IP for applications. |
| [AWS EC2 Guide](https://stratumcc.com/assets/docs/stratum-cc-aws-ec2-guide.pdf) (PDF) | The quickest start on AWS: a controller and three PostgreSQL nodes on plain EC2 instances. |
| [Failover Guide](https://stratumcc.com/assets/docs/stratum-cc-failover-guide.pdf) (PDF) | How Stratum CC chooses the safest member and what applications see during a failover. |
| [Multi-Writer Guide](https://stratumcc.com/assets/docs/stratum-cc-multi-writer-guide.pdf) (PDF) | When writing to every Galera node is safe, and how the HA endpoint routes writes. |
| [Disaster Recovery Guide](https://stratumcc.com/assets/docs/stratum-cc-dr-guide.pdf) (PDF) | A DR site in a second data centre for every engine, with a standby controller. |
| [DR Operations Guide](https://stratumcc.com/assets/docs/stratum-cc-dr-operations-guide.pdf) (PDF) | Switchover, failover, detach and set up again, step by step. |
| [DR Hooks Guide](https://stratumcc.com/assets/docs/stratum-cc-dr-hooks-guide.pdf) (PDF) | After a switchover or failover, a DNS update and a signed webhook point applications to the new site. |
| [DR Witness Guide](https://stratumcc.com/assets/docs/stratum-cc-dr-witness-guide.pdf) (PDF) | A witness in a third site confirms that the main site is lost, and the failover becomes one click. |
| [Test Report](https://stratumcc.com/assets/docs/stratum-cc-test-report.pdf) (PDF) | Failover, crash and live migration tests on every engine, with every number. |
| [Developer guides](https://github.com/stratumcc/developer-guides) | Connect applications in nine languages: verified TLS, the HA endpoint, retries that never write twice |

The PDFs are also attached to each [release](https://github.com/stratumcc/stratum-cc/releases) of this repository. Every guide, documentation page and release note is searchable at [stratumcc.com/resources](https://stratumcc.com/resources/).

## Editions

- **Free edition:** one cluster of up to three database nodes, no time limit, every update.
- **30-day test:** every function, then back to the free edition without deleting anything.
- **Subscription:** more clusters and nodes, on request through [the contact page](https://stratumcc.com/contact/).

Databases, failover and restore never depend on the licence.

## About this repository

This repository holds the public documentation, images and guides of Stratum CC. The application itself is proprietary and its source code is not published. Download Stratum CC only from [download.stratumcc.com/stratum](https://download.stratumcc.com/stratum/); every release there is signed.

- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Report a security issue: [SECURITY.md](SECURITY.md)
- Help and support: [SUPPORT.md](SUPPORT.md)

---

<p align="center"><a href="https://stratumcc.com/">Website</a> · <a href="https://docs.stratumcc.com/">Documentation</a> · <a href="https://download.stratumcc.com/stratum/">Downloads</a> · <a href="https://stratumcc.com/developers-guide/">Developer guides</a> · <a href="https://stratumcc.com/contact/">Contact</a></p>
