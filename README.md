# RHEL 10 Secure Linux Server Hardening

A hands-on **Linux server hardening project** performed on RHEL 10.2 in VMware.

## 🔐 What I Implemented

* Hardened SSH

  * Disabled root SSH login
  * Disabled password authentication
  * Enabled SSH key authentication
* Configured `firewalld`
* Enabled SELinux enforcing mode
* Disabled unnecessary services:

  * `rpcbind`
  * `rpc-statd`
  * `avahi-daemon`
  * `cups`
* Configured automatic updates using `dnf-automatic`
* Configured `auditd` to monitor:

  * `/etc/passwd`
  * `/etc/shadow`
  * `/etc/sudoers`
* Reviewed password policies, UID 0 accounts, SUID/SGID files, and failed logins
* Performed final network and security verification

## 🧪 Final Security Status

```text
SSH Root Login       → Disabled
SSH Password Login   → Disabled
SSH Key Login        → Enabled
SELinux              → Enforcing
Firewall             → Active
Auditd               → Active
Automatic Updates    → Enabled
Unnecessary Services → Disabled
```

## 🛠️ Tools & Technologies

`RHEL 10` `SSH` `firewalld` `SELinux` `auditd` `systemd` `dnf` `Bash` `VMware`

## 👨‍💻 Author

**Koustav Parui**

Linux Administration | Cybersecurity | VAPT
