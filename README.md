# rhel10-linux-server-hardening
RHEL 10 server hardening project focused on Linux security, system administration, access control, SELinux, firewalld, SSH, and monitoring.
# RHEL 10 Secure Linux Server Hardening

A hands-on Linux server hardening project performed on **Red Hat Enterprise Linux 10.2** in a VMware virtual machine.

The goal of this project was to reduce the server's attack surface, strengthen authentication, enforce security controls, monitor critical system files, remove unnecessary services, and verify the final security posture.

---

## 📌 Project Overview

| Item               | Details                       |
| ------------------ | ----------------------------- |
| Operating System   | Red Hat Enterprise Linux 10.2 |
| Hostname           | `secure01.example.com`        |
| Platform           | VMware                        |
| Architecture       | x86_64                        |
| Network Interface  | `ens160`                      |
| IPv4 Address       | `192.168.0.117/24`            |
| Security Framework | SELinux                       |
| Firewall           | firewalld                     |
| Auditing           | auditd                        |
| Automatic Updates  | dnf-automatic                 |
| SSH Authentication | SSH public key                |

---

## 🎯 Objectives

The main objectives of this project were:

* Harden SSH access
* Prevent direct root login over SSH
* Disable password-based SSH authentication
* Implement SSH key authentication
* Configure and verify firewalld
* Keep SELinux in enforcing mode
* Remove unnecessary services
* Reduce exposed network ports
* Configure automatic package updates
* Implement audit rules for critical system files
* Review account and password security
* Verify SUID/SGID files
* Perform final security validation

---

# 🔐 Security Hardening Performed

## 1. SSH Hardening

SSH was hardened to prevent insecure remote authentication.

### Configuration

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

### Result

* Direct root SSH login disabled
* Password-based SSH authentication disabled
* Public-key authentication enabled
* SSH key login successfully tested

Verification:

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

Expected result:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
```

---

# 🔥 2. Firewall Configuration

`firewalld` was enabled and configured to allow only required services.

Final allowed services:

```text
ssh
dhcpv6-client
```

Verification:

```bash
sudo firewall-cmd --list-all
```

The firewall was verified to be active:

```bash
systemctl is-active firewalld
```

Result:

```text
active
```

---

# 🛡️ 3. SELinux

SELinux was verified to be enabled and enforcing.

Verification:

```bash
getenforce
```

Result:

```text
Enforcing
```

SELinux audit events were also checked:

```bash
sudo ausearch -m AVC,USER_AVC -ts today
```

Result during testing:

```text
<no matches>
```

---

# 🚫 4. Unnecessary Service Hardening

Unnecessary services increase the attack surface of a server.

The following services were disabled because they were not required for this server:

### NFS/RPC

```text
rpcbind
rpc-statd
```

### Service discovery

```text
avahi-daemon
```

### Printing

```text
cups
```

Verification:

```bash
systemctl is-enabled rpcbind avahi-daemon cups
```

Final state:

```text
disabled
disabled
disabled
```

---

# 🌐 5. Network Attack Surface Reduction

The server's listening ports were reviewed using:

```bash
sudo ss -tulpn
```

Initially, several RPC/NFS-related services were listening.

After hardening, the final externally listening service was:

```text
22/tcp → sshd
```

Chrony remained bound only to localhost:

```text
127.0.0.1:323
[::1]:323
```

Final result:

```text
SSH      → externally accessible
Chrony   → localhost only
RPC      → removed
Avahi    → removed
CUPS     → removed
```

---

# 🔄 6. Automatic Updates

`dnf-automatic` was configured for automatic package installation.

Verification:

```bash
systemctl is-enabled dnf-automatic-install.timer
systemctl is-active dnf-automatic-install.timer
```

Final state:

```text
enabled
active
```

This helps keep the server updated without requiring manual execution of every update.

---

# 📝 7. Auditd Configuration

`auditd` was configured to monitor critical authentication and privilege-related files.

Rules:

```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k privilege
```

These rules monitor:

* `/etc/passwd` → user/account information
* `/etc/shadow` → password/account authentication information
* `/etc/sudoers` → privilege escalation configuration

Verification:

```bash
sudo auditctl -l
```

---

# 👤 8. Account Security

Password aging was reviewed using:

```bash
sudo grep -E '^(PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE)' /etc/login.defs
```

Configured values:

```text
PASS_MAX_DAYS  45
PASS_MIN_DAYS   0
PASS_WARN_AGE   5
```

The `admin` account was also verified:

```bash
sudo chage -l admin
```

### UID 0 Audit

The server was checked for accounts with UID 0:

```bash
awk -F: '$3 == 0 {print $1 ":" $3 ":" $7}' /etc/passwd
```

Result:

```text
root:0:/bin/bash
```

Only `root` has UID 0.

---

# 🔎 9. Empty Password Check

The server was checked for accounts with empty password fields.

No empty-password accounts were found.

This reduces the risk of unauthenticated local account access.

---

# 🚨 10. Failed Login Review

Failed login attempts were checked using:

```bash
sudo lastb -n 10
```

No failed login entries were displayed during the check.

---

# 🔑 11. SUID/SGID Review

SUID and SGID executables were enumerated using:

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -ls 2>/dev/null
```

The output was reviewed to identify privileged executables that could potentially increase local privilege-escalation risk.

---

# 📁 12. Critical File Permissions

Permissions and ownership of critical authentication files were reviewed:

```bash
ls -l /etc/passwd /etc/shadow /etc/group /etc/sudoers
```

Final permissions included:

```text
/etc/passwd   644 root:root
/etc/group    644 root:root
/etc/shadow   000 root:root
/etc/sudoers  440 root:root
```

---

# 📊 Final Security Verification

The final server state was verified using multiple tools.

### SSH

```text
PermitRootLogin       no
PasswordAuthentication no
PubkeyAuthentication  yes
```

### SELinux

```text
Enforcing
```

### Firewall

```text
ssh
dhcpv6-client
```

### Core Security Services

```text
sshd      active
firewalld active
auditd    active
```

### Automatic Updates

```text
dnf-automatic-install.timer
enabled
active
```

### Disabled Services

```text
rpcbind      disabled
avahi-daemon disabled
cups         disabled
```

---

# 🧪 Key Commands Used

```bash
ss -tulpn
systemctl
firewall-cmd
sshd -T
getenforce
sestatus
ausearch
auditctl
find
ls -l
stat
chage
lastb
dnf
rpm
rpcinfo
```

---

# 🏗️ Skills Demonstrated

This project demonstrates practical experience with:

* RHEL 10 administration
* Linux system hardening
* SSH security
* firewalld
* SELinux
* systemd
* auditd
* User and password management
* File permissions
* SUID/SGID auditing
* Network service enumeration
* Service management
* Package management
* Security verification
* Attack-surface reduction

---

# 📸 Evidence

Screenshots and command outputs are stored in the `screenshots/` and `evidence/` directories.

Recommended evidence:

1. SSH hardening
2. Firewall configuration
3. SELinux enforcing
4. Audit rules
5. Disabled services
6. Final listening ports
7. Automatic update timer
8. Account security checks

---

# 🚀 Future Improvements

Possible future enhancements include:

* Centralized logging
* Fail2ban or equivalent SSH protection
* SSH connection rate limiting
* File Integrity Monitoring
* Centralized audit log collection
* Lynis security auditing
* OpenSCAP compliance scanning
* Automated hardening scripts
* CIS benchmark comparison
* Security monitoring with Wazuh

---

# 👨‍💻 Author

**Koustav Parui**

Linux Administration 

---

## Disclaimer

This project was performed in a controlled virtual-machine environment for learning, administration, and security-hardening purposes.
