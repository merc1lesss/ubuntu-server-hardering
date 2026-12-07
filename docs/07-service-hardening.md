# 07 — Service and Attack Surface Reduction

## Objective
Audit active background services and listening network sockets on `Ubuntu-Server`, disable non-essential daemons for a virtualized server workload, and verify that SSH, networking, and firewall rules remain intact.

## Initial State
- **Listening sockets (`ss -tulpn`):**
  - TCP `22` (`sshd`) on `0.0.0.0` and `[::]`.
  - TCP/UDP `53` (`systemd-resolved`) on `127.0.0.53` and `127.0.0.54`.
  - UDP `68` (DHCP client) on `enp0s3` (`10.0.2.15`) and `enp0s8` (`192.168.56.103`).
  - UDP `323` (`chrony`) on `127.0.0.1` and `[::1]`.
- **Running services (`systemctl list-units --type=service --state=running`):** Included core OS/network/logging/SSH services alongside extra background daemons such as `ModemManager`, `multipathd`, `udisks2`, `packagekit`, `fwupd`, and `upower`.

## Risk / Rationale
- **Unneeded background daemons:** Services such as `ModemManager`, `multipathd`, `udisks2`, `upower`, `fwupd`, and `packagekit` are typically unnecessary on a headless VirtualBox server and increase memory overhead and attack surface.
- **Preserving core functionality:** Essential daemons (`ssh`, `systemd-networkd`, `systemd-resolved`, `chrony`, `rsyslog`, `systemd-journald`, `cron`, `unattended-upgrades`) must remain active so remote access, name resolution, time sync, and logging continue working.

## Configuration
Disabled non-essential services (`ModemManager`, `multipathd`, `udisks2`, `packagekit`, `fwupd`, `upower`) via `systemctl disable --now` while keeping core system and network services enabled.

## Implementation
1. Inspected running services and listening sockets:
   ```bash
   systemctl list-units --type=service --state=running --no-pager
   ss -tulpn
   ```
2. Disabled non-essential daemons and checked their states:
   ```bash
   for svc in ModemManager multipathd udisks2 packagekit fwupd upower; do
     sudo systemctl disable --now "$svc" 2>/dev/null || true
     systemctl is-enabled "$svc" 2>/dev/null || true
     systemctl is-active "$svc" 2>/dev/null || true
   done
   ```

## Verification
- Confirmed disabled services report `inactive` and are no longer in `systemctl list-units --type=service --state=running`.
- Confirmed `ss -tulpn` still shows only expected sockets (`sshd` on port `22`, `systemd-resolved` on loopback `53`, DHCP `68`, `chrony` loopback `323`) and `sudo ufw status` remains `active`.

## Rollback
- Re-enable a service if needed:
  ```bash
  sudo systemctl unmask <service_name> 2>/dev/null || true
  sudo systemctl enable --now <service_name>
  ```

## Result
Non-essential background services on `Ubuntu-Server` have been disabled while preserving SSH, firewall, logging, and network services.
