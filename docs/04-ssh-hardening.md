# 04 — SSH Hardening

## Objective
Harden the OpenSSH server (`sshd`) on `Ubuntu-Server` by enforcing key-based authentication, disabling password and interactive authentication, reducing authentication attempt limits, and disabling unnecessary session forwarding features without locking out administrative access.

## Initial State
- **Service exposure (`sudo ss -tulpn`):** `sshd` listening on `0.0.0.0:22` and `[::]:22` via systemd socket activation (`ssh.socket`).
- **Authorized keys (`~/.ssh/authorized_keys`):** Empty / no public keys installed prior to configuration.
- **Default `sshd` settings (`sshd -T` before changes):**
  - `pubkeyauthentication yes`
  - `passwordauthentication yes`
  - `kbdinteractiveauthentication no`
  - `permitrootlogin prohibit-password`
  - `maxauthtries 6`
  - `x11forwarding yes`
  - `allowtcpforwarding yes`
  - `permitemptypasswords no`
  - `permituserenvironment no`

## Risk / Rationale
- **Password authentication exposure:** Leaving `PasswordAuthentication yes` exposes SSH to credential brute-force and password spraying attacks once network access is available.
- **Excessive authentication attempts:** `MaxAuthTries 6` allows multiple guesses per connection; lowering it to `3` tightens per-session authentication attempts alongside OpenSSH's built-in `persourcepenalties`.
- **Unneeded forwarding attack surface:** `X11Forwarding` and `AllowTcpForwarding` are unnecessary for headless server administration and can be abused for pivoting or session hijacking if a session is compromised.
- **Lockout prevention:** Key-based authentication must be installed and verified in a separate session before disabling `PasswordAuthentication`.

## Configuration
Created `/etc/ssh/sshd_config.d/99-hardening.conf` (also tracked in `configs/ssh/99-hardening.conf`):

```text
# SSH daemon hardening overrides for Ubuntu-Server
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
MaxAuthTries 3
X11Forwarding no
AllowTcpForwarding no
```

## Implementation
1. Generated an Ed25519 SSH key pair on the client workstation and installed the public key into `~/.ssh/authorized_keys` on `Ubuntu-Server` with `0700` on `~/.ssh` and `0600` on `authorized_keys`.
2. Verified key-based login in a new SSH session before changing daemon settings.
3. Created `/etc/ssh/sshd_config.d/99-hardening.conf` with the hardened directives.
4. Validated syntax and reloaded the SSH service:
   ```bash
   sudo sshd -t
   sudo systemctl reload ssh
   ```

## Verification
- Checked effective runtime configuration with `sudo sshd -T`:
  - `passwordauthentication no`
  - `kbdinteractiveauthentication no`
  - `pubkeyauthentication yes`
  - `permitrootlogin prohibit-password`
  - `maxauthtries 3`
  - `x11forwarding no`
  - `allowtcpforwarding no`
- Opened a separate SSH session using the Ed25519 key while keeping the existing session active, confirming uninterrupted key-based access and rejection of password-only authentication.

## Rollback
If SSH access issues occur (via an active session or VirtualBox console):
1. Remove or comment out the override file:
   ```bash
   sudo rm /etc/ssh/sshd_config.d/99-hardening.conf
   ```
2. Validate configuration and reload `sshd`:
   ```bash
   sudo sshd -t && sudo systemctl reload ssh
   ```

## Result
`sshd` on `Ubuntu-Server` now enforces key-based authentication only, limits authentication attempts to `3`, and disables X11 and TCP port forwarding.
