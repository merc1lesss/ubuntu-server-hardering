# 02 — System Updates and Package Management

## Objective
Verify APT repository reachability, check pending or held packages, inspect automatic update configuration (`unattended-upgrades`), and document update risks and rollback procedures for the `Ubuntu-Server` VM without making speculative changes.

## Initial State
- **APT repositories (`sudo apt-get update`):**
  - `http://security.ubuntu.com/ubuntu resolute-security InRelease`
  - `http://es.archive.ubuntu.com/ubuntu resolute InRelease`
  - `http://es.archive.ubuntu.com/ubuntu resolute-updates InRelease`
  - `http://es.archive.ubuntu.com/ubuntu resolute-backports InRelease`
- **Upgradable packages (`apt list --upgradable`):** None at the time of inspection (empty list).
- **Held packages (`apt-mark showhold`):** None (`0` held packages).
- **Automatic updates (`unattended-upgrades`):** Configuration snippets exist in `/etc/apt/apt.conf.d/` (`20auto-upgrades`, `50unattended-upgrades`), while the `unattended-upgrades` package itself was not listed as installed in the checked `dpkg -l` output.
- **Additional installed packages noted during inventory:** `apport`, `apport-core-dump-handler`, `bpfcc-tools`, `bpftool`, `bpftrace`, `crash`, `kdump-tools`, `kexec-tools`, `inetutils-telnet`, `ftp`.

## Risk / Rationale
- **Resource constraints on VM:** The target VM runs with 1 vCPU and ~1.6 GiB RAM without swap. Large batch upgrades—especially kernel (`linux-image-*`), `systemd`, or `openssh-server` updates—can increase memory/CPU pressure or alter service behavior.
- **Unattended upgrades trade-off:** Enabling automatic security updates reduces exposure window for known vulnerabilities, while unattended reboots or service restarts can disrupt active sessions or require post-update verification.
- **Extra debug/network client tools:** Crash reporting, kernel tracing/dump utilities, and legacy client tools (`telnet`, `ftp`) are rarely needed on a minimal hardened server and should be reviewed deliberately rather than removed blindly.

## Configuration
No package installations, removals, or APT configuration edits were performed during this step.

## Implementation
Read-only package and APT inspection commands executed on `Ubuntu-Server`:
- `sudo apt-get update && apt list --upgradable`
- `apt-mark showhold`
- `dpkg -l`
- `ls -la /etc/apt/apt.conf.d/`

## Verification
- Confirmed all four `resolute` repository indexes (`security`, main `resolute`, `updates`, `backports`) loaded cleanly (`Hit:` and `Reading package lists... Done`).
- Confirmed `apt list --upgradable` returned no pending upgrades and `apt-mark showhold` returned no held packages.

## Rollback
- **If a package upgrade causes regressions in future steps:** Pin or downgrade to a specific available package version via `sudo apt-get install <package>=<version>` (or restore a VirtualBox snapshot taken before the upgrade).
- **If a kernel update causes boot issues:** Select the previous working kernel from the GRUB menu at boot.

## Result
APT sources and upgrade state on `Ubuntu-Server` are verified and baseline findings are recorded. No changes were applied to packages or update settings in this phase.
