# Vulnerability Assessment Analyst: Penetration Testing Fundamentals

A 5-hour live virtual class by Dean Bushmiller (Expanding Security) on O'Reilly.

You are new to penetration testing, not to security. For five hours you test one company, EXPSEC, from first look to final report, using only:

- **a browser,**
- **the class wiki:** https://github.com/deanbushmiller/Vuln-Assessment-Analyst/wiki
- **your own copy of the 2027 artifact sheet** (link on the wiki's [Start here](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/wiki/Start-Here) page).

No Kali, no VPN, no installs. When a step needs a terminal (scanning, exploiting), Dean demonstrates it and you analyse the output, which is saved in this repo.

## The day

| Block | Time | Title | Lab |
|---|---|---|---|
| 1 | 0:00 | You're hired | 00 Sign the contract · 01 First look |
| 2 | 0:30 | Footprint the target | 02 Footprint with a browser |
| 3 | 1:00 | Meet the employees | 03 Who works here? |
| 4 | 1:30 | Think like a bad password | 04 Think like a bad password |
| 5 | 2:00 | Is anyone there? | 05 Is anyone there? |
| 6 | 2:30 | Knock knock | 06 Knock knock |
| 7 | 3:00 | What can I do now? | 07 What can I do now? |
| 8 | 3:30 | Scan like you mean it | 08 Read the scans |
| 9 | 4:00 | Which hole matters most? | 09 CVE hunt |
| 10 | 4:30 | AI changed the game; tell the client | 10 Tell the client |
| | 4:55 | Your next 30 days | |

25 minutes on, 5 minutes off. Every lab ends with "How well did you do?": you check your sheet against the lab's Done when list.

## Rules of engagement

Only https://expsec.us, the 15 mailboxes on its company directory and the EXPSEC Discord support server (read only) are in scope, and only in the ways each lab describes. Other students, denial of service, automated login tools, AWS infrastructure, real people and every other site are out of scope. Full rules: [Lab 00](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/wiki/Lab-00-Sign-the-Contract).

## What's in this repo

| Path | What it is |
|---|---|
| [`ARTIFACTS/LAB-ART-scan-A-metasploit-services.pdf`](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/blob/master/ARTIFACTS/LAB-ART-scan-A-metasploit-services.pdf) | Scan A for Lab 08: the Metasploit `services` table |
| [`ARTIFACTS/LAB-ART-scan-B-nmap-sS-A-full.pdf`](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/blob/master/ARTIFACTS/LAB-ART-scan-B-nmap-sS-A-full.pdf) | Scan B for Lab 08: full `nmap -sS -A` of 10.0.0.10 and 10.0.0.21 |
| [`ARTIFACTS/LAB-ART-CVE-report-10.0.0.10.pdf`](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/blob/master/ARTIFACTS/LAB-ART-CVE-report-10.0.0.10.pdf), [`…10.0.0.21.pdf`](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/blob/master/ARTIFACTS/LAB-ART-CVE-report-10.0.0.21.pdf) | Scan C (optional): Greenbone/OpenVAS reports |
| [`ARCHIVE/Logs/`](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/tree/master/ARCHIVE/Logs) | Archived: Windows event logs from 10.0.0.21, from earlier classes. Not used in the 2027 class. |

## After class

Start with [Your next 30 days](https://github.com/deanbushmiller/Vuln-Assessment-Analyst/wiki/Your-Next-30-Days). Want to run the scans and exploits yourself? That's the CEH bootcamp: https://github.com/deanbushmiller/CEH-bootcamp
