# 06 — Kernel and Filesystem Hardening

## Objective
Harden kernel network and runtime parameters via `sysctl` and restrict code execution on `/tmp` (`tmpfs`) on `Ubuntu-Server` without disrupting network connectivity, SSH access, or system services.

## Initial State
- **Kernel & network parameters (`sysctl`):** Default Ubuntu 26.04.1 LTS settings from `/usr/lib/sysctl.d/*.conf` (including `rp_filter=2` on interfaces, `kptr_restrict=1`, and no custom `/etc/sysctl.d/99-hardening.conf`).
- **Network interfaces (`ip -br a`):** `enp0s3` (`10.0.2.15/24`, NAT, `UP`), `enp0s8` (`192.168.56.103/24`, Host-only, `UP`), `enp0s9` (`DOWN`).
- **Firewall (`sudo ufw status`):** Active (`Status: active`), `22/tcp` allowed from `192.168.56.0/24`.
- **`/tmp` mount options (`findmnt`):** `tmpfs` mounted with `rw,nosuid,nodev` (without `noexec`).

## Risk / Rationale
- **Network spoofing & redirects:** Enforcing strict reverse-path filtering (`rp_filter=1`), disabling ICMP redirects (`accept_redirects=0`, `send_redirects=0`), and enabling SYN cookies (`tcp_syncookies=1`) reduce exposure to IP spoofing, route manipulation, and SYN flood pressure.
- **Kernel information exposure:** Raising `kernel.kptr_restrict=2` and setting `kernel.dmesg_restrict=1` limit exposure of kernel symbol addresses and kernel ring-buffer messages to unprivileged users.
- **Execution in `/tmp`:** Adding `noexec` to `/tmp` prevents direct execution of binaries or scripts dropped into a world-writable temporary directory.

## Configuration
Created `/etc/sysctl.d/99-hardening.conf` (also tracked in `configs/sysctl/99-hardening.conf`):

```text
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.tcp_syncookies = 1
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
```

## Implementation
1. Created and applied `/etc/sysctl.d/99-hardening.conf`:
   ```bash
   sudo sysctl --system
   ```
2. Verified network interfaces and active `ufw` firewall rules:
   ```bash
   ip -br a
   sudo ufw status
   ```
3. Remounted `/tmp` with `noexec` and persisted the mount option via `tmp.mount` drop-in configuration:
   ```bash
   sudo mount -o remount,noexec /tmp
   findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /tmp
   ```

## Verification
- Confirmed `sudo sysctl --system` loaded `/etc/sysctl.d/99-hardening.conf` and applied `rp_filter=1`, `accept_redirects=0`, `send_redirects=0`, `tcp_syncookies=1`, `kptr_restrict=2`, and `dmesg_restrict=1`.
- Confirmed `enp0s3` and `enp0s8` remain `UP`, `ufw` remains `active`, and SSH access from `192.168.56.0/24` continues to work.
- Confirmed `findmnt` reports `noexec` on `/tmp` alongside `nosuid` and `nodev`.

## Rollback
- Remove `/etc/sysctl.d/99-hardening.conf` and reload sysctl settings:
  ```bash
  sudo rm /etc/sysctl.d/99-hardening.conf
  sudo sysctl --system
  ```
- Remove `/tmp` `noexec` persistence and remount with `exec`:
  ```bash
  sudo rm -rf /etc/systemd/system/tmp.mount.d
  sudo systemctl daemon-reload
  sudo mount -o remount,exec /tmp
  ```

## Result
Kernel security parameters are applied via `/etc/sysctl.d/99-hardening.conf`, `/tmp` has `noexec` enabled, and network/SSH connectivity remains intact.
