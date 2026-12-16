# Initial Findings Summary

Two unauthenticated Nessus scans, run on 16 December 2026 with the same policy (Basic Network Scan, all ports, CVSS v3.0 severity base). Neither system was hardened or patched for this assessment before it was scanned. See [methodology](../documentation/methodology.md).

## Comparison

Counts are **rows in the Nessus results list**. Nessus groups some plugins into one row, so these are not counts of individual vulnerabilities.

| Severity | Metasploitable 2 (`.101`) | Ubuntu Server 26.04.1 (`.102`) |
|---|---:|---:|
| Critical | 5 | 0 |
| High | 3 | 0 |
| Medium | 5 | 1 |
| Low | 2 | 0 |
| Mixed (grouped, several severities) | 8 | 0 |
| Info | 46 | 19 |

Evidence: [Metasploitable screenshots](../evidence/nessus/) and [spreadsheet](../evidence/nessus/Metasploitable2-Nessus-Findings.xlsx), [Ubuntu screenshot](../evidence/nessus/ubuntuserver-01-findings.png).

## Priority findings: Metasploitable 2

Ordered by how directly an attacker could use the finding, not by CVSS alone.

| Priority | Finding | Severity / CVSS | Why it is here | Remediation |
|---:|---|---|---|---|
| 1 | Bind Shell Backdoor Detection | Critical / 9.8 | Indicates a shell is already listening for connections. This is a possible existing compromise, not just a weakness. | Isolate the host, investigate, rebuild from a trusted image. |
| 2 | VNC Server 'password' Password | Critical / 10.0 (asterisked in Nessus) | A guessable password on a remote desktop service. Little skill is needed to use it. | Disable VNC, or set a strong password and restrict who can connect. |
| 3 | Ubuntu 8.04 end of life | Critical / 10.0 | The OS no longer receives standard security updates, so fixing individual findings will not make it safe. | Migrate to a supported LTS release. |
| 4 | NFS Shares World Readable | High / 7.5 | Files may be readable by other machines on the network without authorisation. | Restrict exports to named hosts or disable NFS. |
| 5 | rlogin Service Detection | High / 7.5 (asterisked in Nessus) | Legacy remote login with weak, host-based trust and no encryption. | Disable rlogin and use SSH with keys. |
| 6 | Samba Badlock Vulnerability | High / 7.5, EPSS 0.37 | Known flaw in file-sharing authentication. Exploitation generally needs a man-in-the-middle position, which lowers its priority here. | Upgrade Samba. |

## Findings: Ubuntu Server

| Finding | Severity / CVSS | Assessment | Proposed action |
|---|---|---|---|
| ICMP Timestamp Request Remote Date Disclosure | Medium / 4.0, VPR 3.2, EPSS 0.32 | The host reveals its clock time. Low practical risk on its own, despite the Medium label. The same finding appears on Metasploitable. | Block ICMP timestamp requests in the host firewall during Phase 4, then rescan to verify. |

The remaining visible results are informational, including OpenSSH and service detection.

## Interpretation

- Metasploitable 2 should not be remediated in place for real use. It has a possible backdoor and an end-of-life OS, so the correct response is isolation and replacement.
- Ubuntu shows a small network-visible attack surface. **This does not show that it is securely configured**: an unauthenticated scan largely cannot see missing patches, SSH policy or local settings.
- Hardening Ubuntu is therefore unlikely to produce a large drop in Nessus findings. Phase 4 will also be verified with direct configuration checks.

## Limitations of this summary

- No finding was manually exploited or independently validated.
- vsftpd was reported as Info only and remains unverified (see methodology).
- Grouped "Multiple Issues" rows are not broken down, so Metasploitable's per-severity counts may understate the true totals.
- For Ubuntu, the total of 20 rows was confirmed later from the scan history ([screenshot](../evidence/final-scan/ubuntuserver-04-before-findings.png)). The expanded groups and the open port number for this first run were not captured.
- The Essentials plugin feed is delayed by 30 days.
