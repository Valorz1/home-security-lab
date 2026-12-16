# Remediation Notes: Ubuntu Server

Hardening was applied with [`ansible/harden-ubuntu.yml`](../ansible/harden-ubuntu.yml) on 16 December 2026, then verified on the server, from outside it and with a repeat Nessus scan.

## Before and after

Same saved Nessus scan, relaunched without changes: Basic Network Scan, all ports, no credentials, against `192.168.56.102`.

| Metric | Before (18:16) | After (20:00) |
|---|---:|---:|
| Critical findings | 0 | 0 |
| High findings | 0 | 0 |
| Medium findings | 1 | 0 |
| Low findings | 0 | 0 |
| Informational rows | 19 | 19 |
| **Total rows** | **20** | **19** |
| Open TCP ports reported | 1 row in SYN scanner (port detail not captured) | 22 only |
| Scan duration | 9 min | 9 min |

Counts are rows in the Nessus results list; a row can group several plugins.

Evidence: [both runs](../evidence/final-scan/ubuntuserver-01-history-both-runs.png), [before](../evidence/final-scan/ubuntuserver-04-before-findings.png) ([remaining rows](../evidence/nessus/ubuntuserver-01-findings.png)), [after](../evidence/final-scan/ubuntuserver-02-after-findings.png), [open ports after](../evidence/final-scan/ubuntuserver-03-after-open-ports.png).

## What changed in the scan

- **Resolved:** ICMP Timestamp Request Remote Date Disclosure (Medium, CVSS 4.0). It was present before and is absent after. This is consistent with UFW's default-deny policy dropping ICMP types that are not explicitly allowed.
- **Also changed:** the "SSH (Multiple Issues)" group in the Service detection family held two Info plugins before. After, that family shows a single SSH row, "SSH Server Type and Version Information". The plugin that no longer appears was not identified, so no claim is made about it.

## Controls verified outside Nessus

An unauthenticated scan shows little or nothing about most of these, so they were checked directly.

| Control | Verified by | Evidence |
|---|---|---|
| Password and keyboard-interactive SSH logins refused | Login attempts from the host | [external checks](../evidence/hardening-verification/02-external-checks.txt) |
| Root SSH login without a key refused; `PermitRootLogin no` in effect | Login attempt and `sshd -T` assertion | [external checks](../evidence/hardening-verification/02-external-checks.txt), [first run](../evidence/hardening-verification/01-first-run.txt) |
| Unallowed ports dropped (tested 80, 8080) | TCP connection attempts from the host | [external checks](../evidence/hardening-verification/02-external-checks.txt) |
| ModemManager disabled | Playbook run and post-reboot check | [service run](../evidence/hardening-verification/03-service-run.txt) |
| Playbook is idempotent | Second run reported `changed=0` | [idempotency run](../evidence/hardening-verification/04-idempotency-run.txt) |
| Firewall and security services survive a reboot | Checked after restart | [after reboot](../evidence/hardening-verification/05-after-reboot.txt) |

## What remains, and why

- **SSH is open on 22/tcp.** Intended: it is how the server is administered. It is restricted to the lab network and key authentication.
- **19 Informational rows.** These are detection results such as OS identification and the SSH version. Removing them by breaking or disguising a needed service would not be a meaningful security gain.
- **"OS Security Patch Assessment Not Available" and "No Credentials Provided".** Expected for an unauthenticated scan. Patch level has not been assessed by Nessus.
- **The NAT adapter is still attached**, so the VM can reach the internet for updates. Outbound traffic is allowed by design.
- **Other services were left enabled** (for example `snapd`, `multipathd`, `open-vm-tools`). Only ModemManager could be justified for removal without further dependency testing.

## Limitations

- The scanner runs from inside the allowed network, so the scan does not test what a host outside `192.168.56.0/24` would see.
- One rescan was run on one day, with a 30-day delayed plugin feed.
- No authenticated scan or CIS benchmark was performed.
