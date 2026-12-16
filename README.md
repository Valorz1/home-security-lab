# Home Security Lab: Scan, Report, Harden

I built an isolated lab, scanned two Linux servers for vulnerabilities, wrote up the risks, hardened one server with Ansible and rescanned it to check the result.

**Start here:** [Vulnerability assessment report (PDF, 3 pages)](reports/vulnerability-assessment-report.pdf)

## 1. Project overview

The lab has two targets: **Metasploitable 2**, an intentionally vulnerable machine, and **Ubuntu Server 26.04.1 LTS**, a current server. Comparing them shows the difference between a system that needs to be replaced and one that needs to be hardened.

Everything was run against my own virtual machines. Do not scan or test systems you are not authorised to test.

## 2. Project objectives

- Build a lab where a vulnerable machine cannot reach the internet or my home network, and prove it
- Find vulnerabilities with Nessus and prioritise them by practical risk
- Write an audit report that an IT manager could act on
- Harden a Linux server with a repeatable, idempotent Ansible playbook
- Verify the changes with evidence, and be honest about what was not tested

## 3. Technologies and tools

| Tool | Used for |
|---|---|
| Oracle VirtualBox 7.2 | Virtual machines and host-only networking |
| Ubuntu Server 26.04.1 LTS | Server to be hardened |
| Metasploitable 2 | Intentionally vulnerable target |
| Nessus Essentials 10.12.7 | Vulnerability scanning |
| Ansible (core 2.20, run from WSL 2) | Automated hardening |
| UFW, OpenSSH | Host firewall and remote administration |
| Git and GitHub | Feature branches and Pull Requests for each phase |

## 4. Lab architecture

![Network topology: a Windows host connected to Ubuntu Server and Metasploitable 2 over a host-only network](diagrams/network-topology.png)

Metasploitable has a single host-only adapter. Ubuntu also has a NAT adapter for updates. Metasploitable can reach the Windows host, so it is powered off when not in use.

## 5. Installation and setup

Full details are in [documentation/lab-setup.md](documentation/lab-setup.md). In short:

1. Create both VMs in VirtualBox on a host-only network. Set Metasploitable to host-only **before its first boot**.
2. Verify isolation from inside Metasploitable ([evidence](evidence/lab-setup/metasploitable-isolation.png)).
3. Install Nessus Essentials on the host.
4. Install Ansible in WSL or on Linux, create an SSH key and confirm you can log in to the Ubuntu VM with it.
5. Edit `ansible/inventory.ini` and the variables at the top of `ansible/harden-ubuntu.yml` for your user, network and key.
6. Take a snapshot, then dry-run before applying:

```bash
cd ansible
export ANSIBLE_CONFIG=$PWD/ansible.cfg
ansible-playbook harden-ubuntu.yml --check --diff -K   # preview
ansible-playbook harden-ubuntu.yml -K                  # apply
```

> **Warning:** the playbook disables SSH password login and enables a firewall. Run it only on a lab machine, after testing key login and taking a snapshot.

## 6. Assessment methodology

1. Scan each VM with the same policy: Basic Network Scan, all ports, no credentials.
2. Record the results and prioritise findings by how directly an attacker could use them, with CVSS as one input.
3. Report the risks and recommended remediation.
4. Harden Ubuntu, then verify on the server, from outside it and by relaunching the identical scan.

More detail, including limitations: [documentation/methodology.md](documentation/methodology.md).

## 7. Key findings

Initial scans. Counts are rows in the Nessus results list, and one row can group several plugins.

| Severity | Metasploitable 2 | Ubuntu Server |
|---|---:|---:|
| Critical | 5 | 0 |
| High | 3 | 0 |
| Medium | 5 | 1 |
| Low | 2 | 0 |
| Mixed (grouped) | 8 | 0 |
| Info | 46 | 19 |
| **Total rows** | **69** | **20** |

The top three risks, all on Metasploitable:

1. **A probable bind shell backdoor** (Critical, 9.8). Ranked first, above findings scored 10.0, because an attacker may already have a way in.
2. **VNC with the password `password`** (Critical, 10.0). Full remote access for very little effort.
3. **Ubuntu 8.04, end of life** (Critical, 10.0). Patching individual findings would not make this system safe.

See the [findings summary](reports/findings-summary.md) and the [full report](reports/vulnerability-assessment-report.pdf).

## 8. Ansible hardening implementation

[`ansible/harden-ubuntu.yml`](ansible/harden-ubuntu.yml) checks it is safe to continue, then:

| Control | Reason | How it was verified |
|---|---|---|
| Upgrade packages | Close known vulnerabilities | [Playbook run](evidence/hardening-verification/01-first-run.txt) |
| UFW default deny, SSH from lab network only | Reduce what can be reached | [Connection tests from the host](evidence/hardening-verification/02-external-checks.txt) |
| Key-only SSH | Remove password guessing as a way in | [Password login attempt, refused](evidence/hardening-verification/02-external-checks.txt) |
| No root SSH login | Administrators log in as themselves and use `sudo` | [Effective config assertion](evidence/hardening-verification/01-first-run.txt) |
| Disable ModemManager | Not needed on this VM | [Service run](evidence/hardening-verification/03-service-run.txt) |
| AppArmor, UFW, unattended upgrades enabled | Keep protections on after a restart | [Check after reboot](evidence/hardening-verification/05-after-reboot.txt) |

A second run of the playbook reported [`changed=0`](evidence/hardening-verification/04-idempotency-run.txt), confirming it is idempotent.

## 9. Before-and-after comparison

Ubuntu Server, same saved Nessus scan relaunched without changes.

| Metric | Before | After |
|---|---:|---:|
| Critical findings | 0 | 0 |
| High findings | 0 | 0 |
| Medium findings | 1 | **0** |
| Low findings | 0 | 0 |
| Informational rows | 19 | 19 |
| **Total rows** | **20** | **19** |

The ICMP Timestamp Disclosure finding was resolved. The drop is small because a fresh Ubuntu Server already exposes very little, and an unauthenticated scan cannot see most of the hardening. Key-only SSH and the firewall policy were therefore verified directly.

What remains and why: [documentation/remediation-notes.md](documentation/remediation-notes.md).

## 10. Lessons learned

What surprised me most was how much I learned by having to type the commands myself. I had to work out what each tool was actually for, not just follow steps.

I also kept getting things wrong, mostly running a command in the wrong terminal (Windows PowerShell, the Ubuntu VM and WSL all look similar) and typing the wrong password at a hidden prompt. Each mistake taught me to check which machine I was on before running anything, and to take a snapshot and keep a spare session open before changing anything risky like SSH or the firewall. By the end, the steps felt much easier than at the start.

## 11. Future improvements

1. **Run an authenticated scan.** This is the biggest gap. Giving Nessus a login on the Ubuntu VM would let it assess patches and configuration, and show more of the real before-and-after improvement.
2. **Run a CIS benchmark check** with a tool such as Lynis or OpenSCAP, before and after Ansible.
3. **Fix a few of Metasploitable's Critical findings safely** and rescan, to see what fixing one takes.
4. **Learn to read logs**, starting with `/var/log/auth.log` during a failed SSH login, and try fail2ban.
5. **Lint the playbook automatically** with ansible-lint.
6. **Build wider skills** with CompTIA Security+ and the TryHackMe or Hack The Box beginner paths.

---

*Built as a learning project with AI assistance (Claude Code) for guidance, drafting and review.*
