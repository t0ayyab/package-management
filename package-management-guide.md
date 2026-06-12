# Package Management Guide

**Date:** 2026-06-13
**Project:** 12 – Package Management
**Certification Objective:** CompTIA A+ 220-1202 1.6 / Linux+ XK0-006 1.2

---

## Project Overview

This project focused on Linux package management using `apt` and `dpkg`. I practiced updating package lists, checking upgradeable packages, installing security tools, verifying installed tools, and checking package information.

Package management is important in cybersecurity because most Linux security tools are installed, updated, and removed through package managers.

---

## What is Package Management?

Package management is the process of installing, updating, removing, and checking software on a Linux system.

A package manager helps with:

* Installing software
* Removing software
* Updating tools
* Managing dependencies
* Checking installed packages
* Keeping security tools up to date

---

## apt vs dpkg

| Tool   | Meaning                | Purpose                                                                        |
| ------ | ---------------------- | ------------------------------------------------------------------------------ |
| `apt`  | Advanced Package Tool  | Installs, updates, removes packages and handles dependencies                   |
| `dpkg` | Debian Package Manager | Installs and lists `.deb` packages but does not automatically fix dependencies |

Simple difference:

```text
apt = easier and handles dependencies
dpkg = lower-level package tool
```

---

## Commands Practiced

| Command                            | Purpose                                 |
| ---------------------------------- | --------------------------------------- |
| `sudo apt update`                  | Updates package lists from repositories |
| `apt list --upgradable`            | Shows packages that can be upgraded     |
| `sudo apt install package-name -y` | Installs a package                      |
| `dpkg -l`                          | Lists installed packages                |
| `which command-name`               | Shows where a command is installed      |
| `package --version`                | Shows installed tool version            |

---

## Tools Installed

The following five security/admin tools were installed:

```bash
sudo apt install nmap ufw fail2ban htop git -y
```

| Tool       | Purpose                                       |
| ---------- | --------------------------------------------- |
| `nmap`     | Network scanning and port discovery           |
| `ufw`      | Simple firewall management                    |
| `fail2ban` | Blocks repeated failed login attempts         |
| `htop`     | Interactive process and resource monitor      |
| `git`      | Version control and GitHub project management |

---

## Version Verification

The tools were verified using:

```bash
nmap --version
ufw --version
fail2ban-client --version
htop --version
git --version
```

Observed results:

| Tool       | Version / Status           |
| ---------- | -------------------------- |
| `nmap`     | Nmap 7.98                  |
| `ufw`      | UFW 0.36.2                 |
| `fail2ban` | Fail2Ban v1.1.0            |
| `htop`     | htop 3.4.1                 |
| `git`      | Git installed successfully |

---

## Package Verification with dpkg

Installed packages were checked using:

```bash
dpkg -l | grep -E "nmap|ufw|fail2ban|htop|git"
```

This confirmed that the tools were installed on the system.

Important packages shown included:

* `nmap`
* `nmap-common`
* `ufw`
* `fail2ban`
* `htop`
* `git`
* `git-man`

---

## Command Location Verification

The command locations were checked using:

```bash
which nmap ufw fail2ban-client htop git
```

Results:

```text
/usr/bin/nmap
/usr/sbin/ufw
/usr/bin/fail2ban-client
/usr/bin/htop
/usr/bin/git
```

This confirms the tools are installed and available in the system path.

---

## Security Tool Notes

### nmap

`nmap` is used for scanning networks and discovering open ports. It is one of the most important tools for network security and penetration testing.

Example use:

```bash
nmap 127.0.0.1
```

---

### ufw

`ufw` stands for Uncomplicated Firewall. It is used to manage firewall rules easily.

Important note:

```text
UFW was installed but not enabled in this WSL2 lab.
```

This is safer because firewall behavior inside WSL2 can be different from a full Linux server.

---

### fail2ban

`fail2ban` helps protect services like SSH by blocking IP addresses after repeated failed login attempts.

This is useful against brute-force attacks.

---

### htop

`htop` is an interactive process viewer. It helps monitor CPU, memory, and running processes.

This is useful for system troubleshooting.

---

### git

`git` is used for version control. It helps track project changes and push work to GitHub.

This is important for building a cybersecurity portfolio.

---

## Basic Package Management Workflow

```text
1. Update package list
2. Install required tool
3. Verify tool version
4. Check package using dpkg
5. Confirm command path using which
6. Document results
```

Example:

```bash
sudo apt update
sudo apt install nmap -y
nmap --version
dpkg -l | grep nmap
which nmap
```

---

## What I Learned

In this project, I learned how Linux package management works using `apt` and `dpkg`. I installed five useful security and administration tools and verified them using version commands, package listing, and command path checks.

This project is important because cybersecurity work depends heavily on installing, updating, verifying, and managing tools correctly on Linux systems.
