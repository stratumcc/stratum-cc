The controller keeps its disk tidy: a restart while the DR standby copy runs no longer leaves a full copy of the controller database behind. Every existing feature works as before, and databases keep running during the update.

- Controller copy: the DR standby controller and stratum controller-backup make a working copy of the controller database in a hidden .ctlbackup folder and remove it when the copy is done. When the controller stopped or restarted during a copy, the folder stayed, about the size of the controller database each time. Stratum now removes such folders when it starts and before every new copy, once they are more than an hour old; a copy that is still running is never touched.
- After the update, left-over folders from earlier versions are removed the first time the controller starts.
- Documentation: a new Installation overview page (docs.stratumcc.com/installation) leads through requirements, online or offline installation, checking the download and the first login. The developer guides' sample code is linked from the documentation and the website: github.com/stratumcc/developer-guides.
- Tested on 1 January 2027 on the test controller with 17 clusters: an old left-over folder was removed at start while a fresh one was kept, a full controller backup completed and left no working folder, and every cluster stayed operational.

**Download:** [download.stratumcc.com/stratum](https://download.stratumcc.com/stratum/) (the only official source of Stratum CC packages, all signed). The PDF guides of this release are attached below.
