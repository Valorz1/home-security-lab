# Assessment Methodology

## Scope

Only the two VMs on the isolated lab network described in [lab-setup.md](lab-setup.md).

## Scanner

Nessus Essentials 10.12.7, local scanner on the Windows host.

## Scans

| Scan | Target | Policy | Credentials | Date | Duration | Evidence |
|---|---|---|---|---|---|---|
| Metasploitable2 - Initial Unauthenticated | `192.168.56.101` | Basic Network Scan, all ports, CVSS v3.0 severity base | None | 16 Dec 2026 | 21 min | [`evidence/nessus/`](../evidence/nessus/) |
| UbuntuServer - Initial Unauthenticated | `192.168.56.102` | Basic Network Scan, all ports, CVSS v3.0 severity base | None | 16 Dec 2026 | 9 min | [screenshot](../evidence/nessus/ubuntuserver-01-findings.png) |
| UbuntuServer - rerun after hardening | `192.168.56.102` | Same saved scan, unchanged | None | 16 Dec 2026 | 9 min | [`evidence/final-scan/`](../evidence/final-scan/) |

## Evidence handling

Nessus Essentials does not allow report export. Results were captured as screenshots and transcribed by hand into [a spreadsheet](../evidence/nessus/Metasploitable2-Nessus-Findings.xlsx). The screenshots are the primary evidence.

## Limitations

- **Delayed plugin feed.** The Essentials plugin feed is on a 30-day delay, so checks for recently disclosed vulnerabilities may be missing.
- **vsftpd was reported as Info only.** Nessus detected the service but this scan did not flag it as a vulnerability. Metasploitable 2 is known to ship vsftpd 2.3.4, a release associated with a backdoor (CVE-2011-2523). This has not been verified in this assessment, and the absence of a finding must not be read as the service being safe.
- **Unauthenticated scan.** Results reflect what is visible from the network. Missing patches and local misconfigurations are largely not assessed.
- **Grouped results.** Nessus groups some findings as "Multiple Issues". These groups have not been expanded, so the 69 rows are not 69 individual vulnerabilities and per-severity row counts may understate the true totals.
- **Manual transcription.** The spreadsheet was typed up from screenshots and may contain transcription errors. Its remediation column is general guidance and is not Nessus output.
