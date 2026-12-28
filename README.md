# Security Assessment Mini Project (EWB Courses)

Recon, scanning and vulnerability analysis of a Metasploitable 2 practice VM.

## Scope and ethics
Only my own VM (192.168.44.128) on an isolated VMware host-only network (VMnet2) was scanned. nmap.org was used for public-record lookups only. No exploitation tools or password guessing. One nmap script ran `id` on the lab target to confirm the vsftpd backdoor.

## Findings
| # | Finding | Severity |
|---|---|---|
| 1 | vsftpd 2.3.4 backdoor (CVE-2011-2523) | Critical 9.8 |
| 2 | Root shell on port 1524 | Critical (own rating) |
| 3 | UnrealIRCd 3.2.8.1 (CVE-2010-2075), version match | High 7.5 (v2) |
| 4 | Samba 3.0.20 (CVE-2007-2447), missed by scripts | Medium 6.0 (v2) |
| 5 | Telnet | High (own rating) |
| 6 | Anonymous FTP | Medium (own rating) |
| 7 | Public phpinfo.php | Medium (own rating) |
| 8 | HTTP TRACE enabled | Low (own rating) |

## Files
- `Security_Assessment_Report.pdf`: full report
- `Sofia_MiniProject.zip`: submission package
- `screenshots/`: S1 lab, S2 passive recon, S3 quick scan, S4 default scripts, S5 FTP backdoor, S6 web scan
- `scans/`: raw outputs (recon: whois, dns, subdomains, passive_notes; scanning: hosts, quick, allports, ver, scripts; analysis: ftp_*, smb_*, whatweb, nikto, searchsploit, port*, irc_version, cve_notes)
