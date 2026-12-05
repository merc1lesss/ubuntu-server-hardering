# 05 — Network and Firewall (UFW)

## Objective
Enable and configure Uncomplicated Firewall (`ufw`) on `Ubuntu-Server` with a default-deny incoming policy, restrict SSH administration access to the local VirtualBox Host-only subnet (`192.168.56.0/24`), and verify active rules without losing connectivity.

## Initial State
- **Firewall status (`sudo ufw status verbose`):** `Status: inactive`.
- **Network interfaces (`enp0s3` / `enp0s8`):** `enp0s3` (`10.0.2.15/24`, NAT) and `enp0s8` (`192.168.56.103/24`, Host-only).
- **Listening SSH service:** `sshd` on port `22/tcp` (`0.0.0.0:22` and `[::]:22`).

## Risk / Rationale
- **Unfiltered incoming traffic:** With UFW inactive, any reachable port or newly started service lacks a host-level default-deny boundary.
- **Lockout prevention:** Allowing SSH prior to enabling UFW prevents accidental disconnection of active or new administrative sessions.
- **Scoping SSH source addresses:** Limiting port `22/tcp` to `192.168.56.0/24` (`enp0s8`) avoids leaving SSH open to `Anywhere` across interfaces.

## Configuration
- Default policies: `deny (incoming)`, `allow (outgoing)`, `disabled (routed)`.
- Logging: `on (low)`.
- Allowed inbound rule: `22/tcp` from `192.168.56.0/24` (`ALLOW IN`).

## Implementation
1. Allowed SSH before activating UFW:
   ```bash
   sudo ufw allow OpenSSH
   ```
2. Enabled UFW and checked verbose status:
   ```bash
   sudo ufw enable
   sudo ufw status verbose
   ```
3. Added a subnet-scoped rule for SSH from `192.168.56.0/24` and removed broad `Anywhere` rules:
   ```bash
   sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
   sudo ufw status numbered
   sudo ufw delete 1
   sudo ufw status numbered
   sudo ufw delete 2
   ```

## Verification
- Verified `sudo ufw status verbose` reports `Status: active`, `Logging: on (low)`, and default policies `deny (incoming)`, `allow (outgoing)`, `disabled (routed)`.
- Verified inbound SSH access (`22/tcp`) is scoped to `192.168.56.0/24` without leftover broad `Anywhere` rules.

## Rollback
- Disable UFW temporarily:
  ```bash
  sudo ufw disable
  ```
- Reset all UFW rules back to defaults:
  ```bash
  sudo ufw reset
  ```

## Result
`ufw` is active on `Ubuntu-Server` with default-deny incoming filtering and SSH access restricted to `192.168.56.0/24`.
