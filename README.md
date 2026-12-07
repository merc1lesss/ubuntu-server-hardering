# Ubuntu Server Hardening

A practical Ubuntu Server hardening project focused on system security, configuration management, access control, and security verification.

## Project Overview

This project documents a reproducible process for securing an Ubuntu Server installation on a virtual machine.

The goal is to understand and apply security measures across the operating system, network services, user accounts, filesystem mount options, firewall rules, and logging.

## Scope

- System updates and package management
- User and privilege management
- SSH hardening (`ed25519` keys, disabled password auth, `MaxAuthTries 3`, disabled forwarding)
- Firewall configuration (`ufw` default-deny incoming, SSH restricted to `192.168.56.0/24`)
- Service and `systemd` hardening (disabling unnecessary daemons)
- Filesystem hardening (`/tmp` on `tmpfs` with `noexec`)
- Kernel and network security parameters (`sysctl` via `99-hardening.conf`)
- Logging, auditing, and intrusion prevention (`systemd-journald`, `rsyslog`, `fail2ban`)
- Security verification and rollback procedures

## Methodology

Each hardening stage follows a structured workflow:

1. Assess the initial system state
2. Identify relevant security risks
3. Apply configuration changes
4. Verify the resulting behavior
5. Document potential side effects
6. Define rollback procedures

## Environment

- **OS:** Ubuntu Server 26.04.1 LTS (`Ubuntu-Server`)
- **Hypervisor:** VirtualBox (minimal server installation without a graphical interface)
- **Network:** Dual interfaces — `enp0s3` (NAT) and `enp0s8` (Host-only, `192.168.56.103/24`)

## Documentation & Stages

- [01 - Initial Assessment](docs/01-initial-assessment.md)
- [02 - System Updates and Package Management](docs/02-updates-and-packages.md)
- [03 - User and Privilege Management](docs/03-users-and-privileges.md)
- [04 - SSH Hardening](docs/04-ssh-hardening.md)
- [05 - Network and Firewall (UFW)](docs/05-firewall-ufw.md)
- [06 - Kernel and Filesystem Hardening](docs/06-kernel-filesystem-hardening.md)
- [07 - Service and Attack Surface Reduction](docs/07-service-hardening.md)
- [08 - Logging, Auditing and Intrusion Prevention](docs/08-logging-and-intrusion-prevention.md)

## Status

Baseline hardening (`01`-`08`) and final verification completed; ready for snapshot and further extensions.

---

*Learn by understanding, secure by testing, document by practice.*
