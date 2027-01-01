# Install Stratum CC

Full guide with copy buttons: [online installation](https://docs.stratumcc.com/online-installation) · [offline installation](https://docs.stratumcc.com/offline-installation) · [installer options](https://docs.stratumcc.com/installer-options)

## Requirements

| | |
| --- | --- |
| Controller | 64-bit Linux with systemd: Ubuntu 20.04+, Debian 11+, RHEL / Rocky / Alma / Oracle 8+, Fedora, Amazon Linux, SUSE 15+ |
| Database nodes | RHEL / Rocky / Alma / Oracle / CentOS Stream 8 to 10, Debian 11 to 13, Ubuntu 18.04 to 26.04 LTS |
| Recommended for nodes | A supported LTS release, the same on every node: Ubuntu 22.04, 24.04 or 26.04, Debian 12 or 13, RHEL-compatible 9 or 10 |
| Hardware | x86_64 or ARM64, 2 GB RAM, 2 GB free disk |
| Access | A user with sudo; TCP 9443 from your browser to the controller; SSH (22) and the database ports from the controller to the nodes |

Use a dedicated server for the controller, not one of the database nodes.

## Online install

**wget**

```bash
wget https://download.stratumcc.com/stratum/install-stratum.sh https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print: install-stratum.sh: OK
sudo bash install-stratum.sh
```

**curl**

```bash
curl -fsSL --remote-name-all https://download.stratumcc.com/stratum/install-stratum.sh https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print: install-stratum.sh: OK
sudo bash install-stratum.sh
```

The installer downloads the release for your architecture, checks its signature and checksum, installs the service and prints a **setup token**.

## First sign-in

1. Open `https://SERVER-IP:9443` (the controller's address or host name).
2. Check the certificate fingerprint the installer printed before you accept the browser warning.
3. Enter the setup token and create the first administrator.
4. Back up `/var/lib/stratum/master.key` to safe storage away from the controller.

## Offline install

On a computer with internet (use `arm64` instead of `amd64` if `uname -m` prints `aarch64` on the controller):

```bash
V=$(curl -fsS https://download.stratumcc.com/stratum/latest.txt)
curl -fsSL --remote-name-all https://download.stratumcc.com/stratum/stratum-$V-linux-amd64.tar.gz https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print OK
```

Copy the `.tar.gz` to the controller, then:

```bash
tar -xzf stratum-*-linux-amd64.tar.gz
cd stratum-*-linux-amd64
sudo bash install.sh
```

## Check the release signature yourself

Every release is signed with the Stratum CC release key (Ed25519). The installer and the updater check it automatically. To check it by hand with OpenSSL 3:

```bash
curl -fsSL --remote-name-all https://download.stratumcc.com/stratum/SHA256SUMS https://download.stratumcc.com/stratum/SHA256SUMS.sig
printf -- '-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEAwUMt56/jFG5FAJm14SW9OJNj856vtBq1lw0Jlwkm4a0=\n-----END PUBLIC KEY-----\n' > stratum-release.pem
base64 -d SHA256SUMS.sig > SHA256SUMS.sig.bin
openssl pkeyutl -verify -pubin -inkey stratum-release.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig.bin
```

It must print `Signature Verified Successfully`. If it prints anything else, do not install the files.

## Installer options

| Option | |
| --- | --- |
| `--bind IP` | Serve the web console on this address only (default: every address) |
| `--port N` | HTTPS port (default 9443) |
| `--no-packages` | Never run the package manager; only check what is installed |
| `--no-firewall` | Do not open the port in firewalld or ufw |
| `--version X` | Online only: install this release instead of the latest |
| `--download-only` | Online only: download and verify the offline bundle only |

## Update

- **Web console:** Settings > Updates > Update. Patch releases can install by themselves at night.
- **Command line:** `sudo stratum update -check`, then `sudo stratum update`.
- **Offline:** unpack the new bundle and run `sudo bash install.sh` again.

Every update copies the controller's database first and rolls back by itself if the new version does not start. The databases keep running during an update.

## Everyday commands

```bash
systemctl status stratum --no-pager          # service status
sudo journalctl -u stratum -n 50 --no-pager  # latest log lines
sudo cat /var/lib/stratum/setup-token        # setup token, until the first administrator exists
```

## Uninstall

Removing the controller does not stop the database clusters; they keep running.

```bash
sudo systemctl disable --now stratum stratum-update.path
sudo rm -f /etc/systemd/system/stratum.service /etc/systemd/system/stratum-update.* /usr/local/bin/stratum /usr/local/bin/stratum.prev /usr/bin/stratum
sudo systemctl daemon-reload
```

To delete every controller setting and stored secret as well: `sudo rm -rf /var/lib/stratum /var/lib/stratum-update /etc/stratum /opt/stratum && sudo userdel stratum`.
