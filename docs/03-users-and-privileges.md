# 03 — User and Privilege Management

## Objective
Audit interactive user accounts, `sudo` privileges, default `umask`, password aging settings, and supplementary group memberships on `Ubuntu-Server`, then remove unnecessary high-privilege group access (`lxd`) in accordance with the principle of least privilege.

## Initial State
- **Interactive login accounts (`/etc/passwd`):**
  - `root` (`UID 0`, `/bin/bash`) — password locked (`L` in `/etc/shadow`).
  - `merciless` (`UID 1000`, `/bin/bash`) — primary administrative user.
  - No unauthorized or extra human accounts with `UID >= 1000`.
- **Sudo configuration:**
  - `sudo -l` for `merciless`: `(ALL : ALL) ALL` (password-authenticated `sudo`).
  - `/etc/sudoers.d/`: no custom drop-in rules added beyond system defaults.
- **Default file creation mask (`umask`):** `0002` (standard Ubuntu user default).
- **Password aging (`chage -l merciless`):** Password aging enabled with no forced expiration lockout on the primary admin account.
- **Supplementary groups (`id merciless`):** `merciless`, `adm`, `cdrom`, `sudo`, `dip`, `plugdev`, `users`, `lxd`.

## Risk / Rationale
- **Privileged `lxd` group membership:** Membership in the `lxd` group allows interacting with the local LXD daemon socket, which enables mounting host filesystems into privileged containers and escalating privileges to `root` without `sudo` password verification. Because LXD is not used in this hardened server baseline, keeping `merciless` in `lxd` violates least privilege.
- **Preserving administrative access:** `merciless` remains in `sudo` (and `adm` for log inspection) while `root` stays locked, ensuring administrative recovery remains available without direct root logins.

## Configuration
Removed `merciless` from the `lxd` supplementary group in `/etc/group` and `/etc/gshadow`.

## Implementation
1. Audited user accounts, `sudo` rights, `umask`, and group memberships:
   ```bash
   grep -E -v '/(nologin|false|sync)$' /etc/passwd
   sudo passwd -S root
   id merciless
   sudo -l
   umask
   chage -l merciless
   ```
2. Removed `merciless` from the `lxd` group:
   ```bash
   sudo gpasswd -d merciless lxd
   ```

## Verification
- Verified group membership in system databases immediately after removal:
  ```bash
  getent group lxd
  id merciless
  ```
- Confirmed `merciless` is no longer listed in `lxd` (note: active login sessions reflect updated supplementary groups on next login / `newgrp`).
- Verified `sudo` access for `merciless` remains intact (`(ALL : ALL) ALL`).

## Rollback
If LXD administration is ever required for this user in the future, re-add the group membership and start a new login session:
```bash
sudo usermod -aG lxd merciless
```

## Result
Interactive accounts and `sudo` privileges are audited, and unnecessary privilege escalation exposure via the `lxd` group has been removed from `merciless`.
