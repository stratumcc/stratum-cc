A witness in a third site, and the isolated DR drill for every engine. Every existing feature works as before, and databases keep running during the update.

- DR witness: a small service on a server in a third place (the same stratum binary, run as "stratum witness") watches the database port of every server of both sites and holds each DR pair's epoch and lease. When the witness and the controller have both lost the main site for the confirmation time (60 s by default) while the DR site answers, a critical alarm says so and the failover becomes one click, without typing the cluster's name. Nothing fails over by itself.
- DR witness safety: a failover records the new epoch at the witness before anything is promoted, and only the controller that holds the pair's lease can do that. A controller that sees a newer epoch at the witness than its own raises a critical alarm and refuses switchover and failover for the pair.
- DR witness set-up: "stratum witness install" makes a hardened systemd service with its own user; "stratum witness code" makes a one-time join code that also pins the witness's key. Joining in the DR tab opens the database port of every server for the witness's address only; Remove closes it again.
- Isolated DR drill for MongoDB (Percona Server for MongoDB and Community), Redis, Valkey and SQL Server: one DR node is taken out of its site, made writable on its own and checked, then rebuilt from its site. Tested: SQL Server writable after 1 s, Valkey and Redis at once, MongoDB after 18 s; nothing missing.
- A failover during a Redis or Valkey drill leaves the drill node running and isolated, so the drill's end makes it a replica again without waiting for a Sentinel restart.
- DR background jobs and failovers of MongoDB, Redis, Valkey and SQL Server pairs leave a node in a drill alone.
- New guide: the DR Witness Guide (PDF), with the install, the join, what the witness protects against and what it does not, and the test results.

**Download:** [download.stratumcc.com/stratum](https://download.stratumcc.com/stratum/) (the only official source of Stratum CC packages, all signed). The PDF guides of this release are attached below.
