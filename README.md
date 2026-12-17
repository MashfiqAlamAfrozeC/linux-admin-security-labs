# Linux Administration, Networking, Security & Scripting Labs
Hands-on coursework and virtualized lab documentation completed on **Fedora Linux 45** (`192.168.111.132`), **Ubuntu 26.04.1 LTS** (`192.168.111.133`), and **Windows 11** host environments as part of my M.S. in Cybersecurity program at Hilbert College.

---

## 1. Security Hardening, Firewalls & Privilege Escalation
- **Firewall Management (`iptables`, `nftables`, `ufw`):** Inspected default chains (`ACCEPT`), enforced a default-deny `INPUT` policy (`DROP`), verified HTTP blocking (`ERR_CONNECTION_TIMED_OUT`), allowed specific host/subnet traffic, audited `nft list ruleset`, and configured `ufw` rules for SSH (`22/tcp`), HTTP (`80/tcp`), FTP (`21/tcp`), and NFS (`2049`).
- **Port Auditing & Service Enumeration (`nmap`):** Installed `nmap` on Ubuntu and ran local TCP connect scans (`nmap -sT 127.0.0.1`) to identify exposed services (`631/tcp` IPP via `/etc/services`, plus `139/tcp` and `445/tcp` after starting `smbd`).
- **Least-Privilege Access Control (`sudoers`):** Created a standard account (`regularuser`), audited `%admin` and `%sudo` defaults, and used `visudo` to restrict root execution exclusively to `/usr/bin/touch`, verifying root ownership inheritance (`EUID 0`).

## 2. Storage, Partitioning, LVM, Filesystems & Disk Quotas
- **Device Nodes & Removable Media:** Analyzed character vs. block devices in `/dev` and `/proc/devices`, removed and recreated `/dev/tty6` with `mknod /dev/tty6 c 4 6`, and mounted/unmounted ISO media (`/dev/sr0`, `iso9660`) while resolving `target is busy` locks via `fuser`.
- **GPT/MBR Partitioning, ext4 & XFS:** Partitioned NVMe virtual disks with `fdisk` and `cfdisk`, formatted `ext4` and `xfs` filesystems, configured persistent `/etc/fstab` mounts by device/UUID, and compared `e2fsck` vs. `xfs_repair`.
- **LVM Provisioning & Online Resizing:** Created physical volumes (`pvcreate`), volume group `vg00` (`vgcreate`/`vgextend`), and logical volume `newdata` (`lvcreate`), then expanded the volume online with `lvextend -r`.
- **Filesystem Diagnostics, Disk Quotas & Multi-FS Labs:** Ran `df -i`, `e2fsck -f/-c`, and `tune2fs`; configured `usrquota`/`grpquota` with `quotacheck`, `quotaon`, `edquota`, and `repquota` (block/inode soft & hard limits + 5-day grace period); mounted USB (`vfat` with `noauto,user`) and `exfat` volumes by label/UUID; and compared `ext4`, `XFS`, `Btrfs`, and `ZFS`.

## 3. Process Management, Scheduling & Performance Monitoring
- **Process Trees, Signals & Priorities:** Audited `ps -ef`/`ps -el` trees (`systemd` PID 1, `kthreadd` PID 2, states, nice values), managed background jobs (`jobs`, `fg`, `kill %`, `killall`), compared `SIGINT`/`SIGQUIT`/`SIGTERM` vs. `SIGKILL` (`kill -9`), adjusted priorities with `nice`/`renice`, and monitored tasks with `top` and `htop`.
- **Task Scheduling & `/proc` Inspection:** Scheduled one-off jobs with `at`, managed recurring `crontab` entries, audited `/etc/cron.daily` and `/etc/cron.d/0hourly`, and inspected `/proc/meminfo`, `/proc/swaps`, and `/proc/1/status`.
- **CPU, Disk I/O & Load Baselines:** Installed `sysstat` and enabled collection timers; benchmarked baseline vs. load metrics with `mpstat`, `iostat`, `pidstat`, `sar -q`, `sar -W`, `free`, `vmstat`, `uptime`, `iotop-c`, and `ioping`.

## 4. Linux Networking, DNS, Routing & Remote Access
- **IP Configuration (`nmcli`, `ip addr`, `ifconfig`, `netplan`):** Configured static IPv4 (`192.168.152.150/24`) in Fedora NetworkManager, verified `.nmconnection` profiles, tested ICMP/interface stats (`ping`, `netstat -i`), and audited Ubuntu Netplan YAML files.
- **Name Resolution & DNS Diagnostics (`host`, `resolvectl`, `nslookup`, `dig`):** Set persistent hostname (`fedora.class.com`), audited `/etc/resolv.conf` (`127.0.0.53` stub) and `/etc/nsswitch.conf`, configured `/etc/hosts` overrides, and analyzed DNS headers/TTLs with `dig`.
- **Routing & Path Diagnostics (`ip route`, `route -n`, `traceroute`, `tracepath`, `mtr`):** Added a static route (`1.0.0.0/8`), traced path MTU/packet loss with `mtr`, and checked kernel forwarding flags in `/proc/sys/net/`.
- **Remote Administration (SSH & Telnet):** Configured and compared `telnet-server` vs. `OpenSSH` (`sshd`), verified SSH banners via `nc`, tested X11 forwarding (`ssh -X`), generated RSA keys (`ssh-keygen`/`ssh-copy-id`) for passwordless login, transferred remote files, and tested PuTTY from Windows 11.

## 5. Network Services & Server Administration
- **DHCP (`dhcpd`):** Configured the `192.168.111.0/24` subnet/range in `/etc/dhcp/dhcpd.conf`, allowed DHCP via `firewalld`, and audited startup/lease logs with `journalctl`.
- **NTP Time Sync (`chrony`, `ntpsec`, `ntpq`):** Configured Fedora (`chronyd`) as a local NTP server for `192.168.111.0/24`, pointed Ubuntu (`ntpsec`) to it as a client, verified stratum-3 sync (`ntpq -p`, `chronyc clients`), and restored clean backup configs.
- **Apache Web Server (`httpd`) & Permissions:** Validated `httpd.conf` (`apachectl configtest`), deployed `/var/www/html/index.html`, tested with `curl`/`ab`/access logs, allowed HTTP via `firewalld`, and demonstrated least-privilege troubleshooting (`chmod 640` → `403 Forbidden` → `chgrp apache`).
- **Samba (SMB) & Postfix (SMTP):** Configured `[homes]`/`[etc]` Samba shares (`testparm`, `smbpasswd`, Windows `net use`); deployed `postfix` + `mailutils`, configured `/etc/aliases` (`newaliases`), and verified SMTP capabilities (`EHLO localhost`, `250-8BITMIME`) via `telnet localhost 25`.

## 6. Bash Shell Scripting, Redirection, Perl & C Programming
- **I/O Redirection, Pipelines & Environment:** Configured `stdout`/`stderr` redirection (`>`, `2>`, `2>&1`, `>>`, `<<EOF`), built `grep | tr | sort | tee | wc | sed | awk` pipelines, customized `PS1`, `export`, aliases, and `.bash_profile`, and tested `test` (`[ ]`) conditionals and startup scripts (`copyfile.sh`, `oracle_backup.sh`).
- **Bash Admin Scripts:** Built and executed `myscript`, `diskconfig.sh` (hostname-based storage reports), `dirbackup.sh` (positional, interactive, and date-stamped `tar.gz` backups), and `familydatabase.sh` (interactive `while`/`case` menu with `grep`).
- **Perl Scripting:** `perlread1.pl` (`$ARGV[0]` line counter), `perlread2.pl` (internal `FILEIN` filehandle reader), and `perlsort1.pl` (array `sort`).
- **C Programming (`gcc`):** `inches.c` (unit conversion), `radius.c` (circle area with `if-else`), and `rain.c` (`for`-loop accumulator).

## 7. Core Linux CLI, Filesystem Navigation & Editing
- **Navigation, Metadata & Binary Diagnostics:** Mastered absolute vs. relative paths, BASH Tab completion, `ls` options (`-a`, `-F`, `-R`, `-l`, `-i`, `-ld`), `tree`, `file`, `stat`, `cat`/`tac`/`head`/`tail`/`od`, `strings` on compiled ELF binaries, and modal editing in `vi`/`vim`.
- **Wildcards, Linking & Shell Customization:** Applied globbing metacharacters (`*`, `?`, `[13]`, `[!1-3]`), created hard links vs. symbolic links (`ln`, `ln -s`, inode verification), searched files with `locate`/`updatedb`/`find`/`which`/`whereis`, and customized `.bashrc`/`.profile` aliases and variables.

