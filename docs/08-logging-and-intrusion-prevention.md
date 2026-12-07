# 08 — Logging, Auditing and Intrusion Prevention

## Objective
Verify system logging (`systemd-journald` and `rsyslog`) and SSH authentication events on `Ubuntu-Server`, deploy `fail2ban` for the `sshd` jail integrated with `ufw`, and confirm active monitoring without losing SSH access.

## Initial State
- **Logging services:** `systemd-journald` and `rsyslog.service` active (`journalctl --disk-usage` at `56M`).
- **Log files & SSH journal:** `/var/log/auth.log` and `/var/log/syslog` present and active; `journalctl -u ssh` records `ED25519` public-key logins from `192.168.56.1` and `sshd` lifecycle events.
- **Firewall:** `ufw` active with `22/tcp` allowed from `192.168.56.0/24`.

## Risk / Rationale
- **Log availability:** Active `journald` and `rsyslog` ensure authentication and service events are preserved for auditing and incident analysis.
- **Repeated failed attempts:** Integrating `fail2ban` (`backend = systemd`, `banaction = ufw`) automates temporary IP bans after repeated failed SSH attempts (`maxretry = 3`).

## Configuration
Created `/etc/fail2ban/jail.local` enabling `[sshd]` with `bantime = 1h`, `findtime = 10m`, `maxretry = 3`, `banaction = ufw`, and `backend = systemd`.

## Implementation
1. Verified logging services, journal usage, log files, and `ssh` service logs:
   ```bash
   systemctl is-active systemd-journald rsyslog.service
   journalctl --disk-usage
   ls -lh /var/log/auth.log /var/log/syslog
   sudo journalctl -u ssh -n 15 --no-pager
   ```
2. Installed and enabled `fail2ban`:
   ```bash
   sudo apt-get update && sudo apt-get install -y fail2ban
   sudo systemctl enable --now fail2ban
   ```
3. Configured `/etc/fail2ban/jail.local` and checked `sshd` jail status:
   ```bash
   sudo fail2ban-client status sshd
   ```

## Verification
- Confirmed `systemd-journald`, `rsyslog.service`, and `fail2ban` report `active`.
- Confirmed `sudo fail2ban-client status sshd` reports the `sshd` jail active with `systemd` backend.
- Confirmed `sudo ufw status` remains `active` and SSH access from `192.168.56.0/24` works normally.

## Rollback
- Disable `fail2ban`:
  ```bash
  sudo systemctl disable --now fail2ban
  ```
- Remove `/etc/fail2ban/jail.local`:
  ```bash
  sudo rm -f /etc/fail2ban/jail.local
  ```

## Result
System logging is verified and `fail2ban` is active on `Ubuntu-Server` to protect `sshd` alongside `ufw`.
