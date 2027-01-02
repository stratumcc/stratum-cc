A fix for MariaDB DR sites and a stronger Galera stall check. Every existing feature works as before, and databases keep running during the update.

- MariaDB DR: the DR channel no longer carries sequences. A MariaDB defect stops a Galera DR site from applying when a sequence change arrives through asynchronous replication (an application's NEXTVAL was enough). Stratum now keeps every sequence of the main site off the channel and copies each sequence's value to every DR node itself, every 20 seconds and once more in a switchover after the main site is frozen. The copy adds no transaction to the DR site.
- MariaDB DR: tested on our test servers with sequences in use on the main site, a witness failover (3 sequences moved forward by 1,000,000), a rebuild in 20 s and a switchback in 15 s at the first attempt.
- Galera (Percona XtraDB Cluster and MariaDB): a Synced node that stays behind the other nodes for 5 minutes, even with an empty receive queue, is now shown as "replication stalled" with a critical alarm. Before, only a node whose queue grew was caught.
- Documentation: "Counters and sequences" for every DR engine (docs, DR Guide chapter 11, User Guide 13.5), and the MariaDB "Waiting for certification" case in Troubleshooting.

**Download:** [download.stratumcc.com/stratum](https://download.stratumcc.com/stratum/) (the only official source of Stratum CC packages, all signed). The PDF guides of this release are attached below.
