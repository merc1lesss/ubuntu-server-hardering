# 01 — Initial Assessment

## Objective
Collect and verify the baseline state of the target virtual machine (`Ubuntu-Server`) before applying any security or configuration changes: OS version, kernel, hardware resources, storage layout, network interfaces, listening sockets, user accounts, privileges, and active system services.

## Initial State

### System & Kernel
- **Hostname:** `Ubuntu-Server`
- **OS:** Ubuntu 26.04.1 LTS (Resolute Raccoon)
- **Architecture:** `x86_64`
- **Kernel:** `Linux 7.0.0-44-generic`
- **Virtualization:** Oracle VirtualBox

### Compute & Memory
- **CPU:** 1 vCPU (guest exposes `Intel Core i5-8250U`)
- **RAM:** ~1.6 GiB
- **Swap:** Not configured
- **CPU Mitigations (`lscpu`):** Guest reports `Retbleed: Vulnerable` and `Spec store bypass: Vulnerable`, along with active mitigations and `Unknown` / `Not affected` entries. Recorded as guest-level baseline for re-evaluation after system updates; no host-level changes applied during inventory.

### Storage & Filesystems
- **Block device (`lsblk`):** `/dev/sda` (`25G`, `VBOX HARDDISK`), optical drive `/dev/sr0` (`1024M`, `VBOX CD-ROM`), plus expected `snapd` squashfs loop mounts (`loop0`–`loop4`).
- **Partitions:**
  - `/dev/sda1` (`1M`)
  - `/dev/sda2` (`25G`, `ext4`, mounted on `/`, ~3.6 GiB used / ~16% capacity at baseline)
- **Partition separation:** No separate `/home`, `/var`, or `/tmp` partitions.
- **Mount options:**
  - `/tmp` is mounted as `tmpfs` with `nosuid,nodev` (`noexec` is **not** set at baseline).
  - `/run` and `/dev/shm` use standard `nosuid,nodev` restrictions.

### Network & DNS
- **Interfaces:**
  - `enp0s3` (`UP`, `10.0.2.15/24`) — VirtualBox NAT
  - `enp0s8` (`UP`, `192.168.56.103/24`) — VirtualBox Host-only network
  - `enp0s9` (`DOWN`) — inactive interface
- **Routing:**
  - Default IPv4 route via `10.0.2.2` (`enp0s3`)
  - Local subnet route `192.168.56.0/24` (`enp0s8`)
- **IPv6:** Enabled on the NAT interface (ULA, link-local addresses, and IPv6 default route present).
- **DNS (`systemd-resolved`):**
  - Upstream VirtualBox DNS proxy: `10.0.2.3`
  - LLMNR: disabled
  - mDNS: disabled
  - DNS-over-TLS: disabled
  - DNSSEC: `no` / unsupported

### Listening Network Sockets (`sudo ss -tulpn`)
| Protocol / State | Local Address:Port | Process | Notes |
| :--- | :--- | :--- | :--- |
| `udp UNCONN` | `127.0.0.1:323`, `[::1]:323` | `chronyd` | NTP bound to loopback only |
| `udp UNCONN` / `tcp LISTEN` | `127.0.0.53%lo:53`, `127.0.0.54:53` | `systemd-resolve` | Local DNS stub listeners on loopback |
| `udp UNCONN` | `10.0.2.15%enp0s3:68`, `192.168.56.103%enp0s8:68` | `systemd-network` | DHCPv4 client listeners |
| `tcp LISTEN` | `0.0.0.0:22`, `[::]:22` | `sshd` / `systemd` | Only externally exposed listening service (socket-activated) |

### Users & Privilege Baseline
- **Interactive accounts (`/etc/passwd`):** `root` (`UID 0`) and `merciless` (`UID 1000`), both with `/bin/bash`.
- **Root account status:** Password locked (`L` in `/etc/shadow`); administrative access is performed via `sudo`.
- **User groups (`merciless`):** `merciless`, `adm`, `cdrom`, `sudo`, `dip`, `plugdev`, `users`, `lxd`.
- **Sudo privileges (`sudo -l`):** `(ALL : ALL) ALL`.

### Services & Packages Baseline
- **Failed systemd units (`systemctl --failed`):** `0 loaded units listed`.
- **Key running / enabled services:** `apparmor`, `chrony`, `cron`, `dbus`, `fwupd`, `getty@tty1`, `ModemManager`, `multipathd`, `networkd-dispatcher`, `polkit`, `rsyslog`, `snapd`, `ssh`, `systemd-journald`, `systemd-logind`, `systemd-networkd`, `systemd-resolved`, `systemd-udevd`, `udisks2`, `unattended-upgrades` (unit present), `upower`.
- **Installed packages noted for later review (`dpkg -l`):** `fwupd` (`2.1.6-3ubuntu4~26.04.1`), `modemmanager` (`1.25.95-1ubuntu1`), `multipath-tools` (`0.14.3-2ubuntu1`), `open-iscsi` (`2.1.11-3ubuntu3.1`), `udisks2` (`2.10.91-1ubuntu2.1`), `lxd-agent-loader` (`0.13ubuntu0`), `lxd-installer` (`14ubuntu0`).

## Risk / Rationale
- **Single-partition layout & `/tmp` without `noexec`:** Lack of separate `/var` or `/tmp` partitions means runaway logs or temporary files can fill `/`, and `/tmp` allows executing binaries unless hardened later.
- **Unrestricted SSH exposure:** `sshd` listens on all IPv4 and IPv6 addresses (`0.0.0.0:22`, `[::]:22`) without host firewall filtering yet.
- **Privileged group membership (`lxd`):** Membership in `lxd` grants effective root-equivalent escalation potential on hosts running LXD and violates least privilege when not required.
- **Unnecessary hardware/storage daemons in VirtualBox:** Services such as `multipathd`, `ModemManager`, `open-iscsi`, `fwupd`, `udisks2`, and `upower` increase attack surface and memory footprint on a 1.6 GiB VM and require verification before disabling.

## Configuration
No system configuration changes were made during this phase.

## Implementation
Read-only inventory commands executed on `Ubuntu-Server`:
- `hostnamectl --static`
- `lscpu`, `free -h`, `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL`, `findmnt`
- `ip -br addr`, `ip route`, `resolvectl status`
- `sudo ss -tulpn`
- `grep -E -v '/(nologin|false|sync)$' /etc/passwd`, `id merciless`, `sudo -l`
- `systemctl list-units --type=service --state=running`, `systemctl list-unit-files --type=service --state=enabled`, `systemctl --failed --no-pager`
- `dpkg -l | grep -E 'multipath-tools|open-iscsi|udisks2|modemmanager|fwupd|lxd'`

## Verification
- Confirmed target machine identity via `hostnamectl --static` (`Ubuntu-Server`) to prevent mixing baseline artifacts with the host workstation.
- Verified zero failed systemd units (`0 loaded units listed`).
- Verified listening TCP/UDP socket surface via `sudo ss -tulpn`.

## Rollback
Not applicable — no system files, services, or packages were modified during Initial Assessment.

## Result
Baseline state of `Ubuntu-Server` is documented and verified. Ready to proceed to package/update verification and incremental hardening phases.
