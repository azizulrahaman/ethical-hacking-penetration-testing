# Ethical Hacking & Penetration Testing

Write-ups from my M.S. in Cybersecurity and Network Administration at Touro University, plus Hack The Box and VulnHub machines I completed in my own lab. Each PDF is my own step-by-step report with screenshots.

**Md Azizul Rahaman** · [Portfolio](https://azizulrahaman.com) · [LinkedIn](https://www.linkedin.com/in/azizulrahaman)

## Hack The Box

| Machine | OS | What I exploited | Write-up |
| --- | --- | --- | --- |
| Blue | Windows | EternalBlue (MS17-010) in SMBv1 | [PDF](02-hackthebox-machines/HTB%20Blue%20machine.pdf) |
| Legacy | Windows | MS08-067 (CVE-2008-4250) in the Windows Server service | [PDF](02-hackthebox-machines/HTB%20Hack%20The%20Box%20Legacy.pdf) |
| Driver | Windows | An SCF file made the target send its NTLM hash to Responder; I cracked it with John the Ripper, logged in with Evil-WinRM, and escalated with PrintNightmare (CVE-2021-1675) | [PDF](02-hackthebox-machines/HTB%20Driver_HackTheBox.pdf) |
| Lame | Linux | Samba 3.0.20 "username map script" remote code execution (CVE-2007-2447) with Metasploit | [PDF](02-hackthebox-machines/HTB%20Mystery%20Box%20Lame.pdf) |
| Cap | Linux | An IDOR flaw exposed a packet capture with a plaintext FTP password; a misconfigured Linux capability on Python gave root | [PDF](02-hackthebox-machines/HTB%20Cap%20Machine.pdf) |
| Sau | Linux | SSRF in Request-Baskets chained into command injection in Maltrail, then a sudo misconfiguration for root | [PDF](02-hackthebox-machines/HTB%20Sau.pdf) |
| Starting Point | Mixed | Beginner machines, including Fawn (anonymous FTP), Dancing, and Redeemer | [PDF](02-hackthebox-machines/HTB%20Starting%20Point%20All%20Machines%2001.pdf) |

## VulnHub

| Machine | What I did | Write-up |
| --- | --- | --- |
| GoldenEye | Web enumeration, a POP3 password attack with Hydra, access to Moodle, and a local privilege escalation exploit (Exploit-DB 37292) for root, all in an isolated VirtualBox network | [PDF](05-virtual-machines-labs/GoldenEye.pdf) |

## Reconnaissance

| Lab | What I did | Report |
| --- | --- | --- |
| DNS lookups | Passive reconnaissance with nslookup, whois, and dig, including reverse DNS lookups | [PDF](05-virtual-machines-labs/DNS%20Lookup.pdf) |
| OSINT investigation | Built a sock-puppet account and tested how much personal information tools such as WhatsMyName, Namechk, and Google dorking can uncover | [PDF](04-osint/OSINT.pdf) |

## Coursework

- [Comparing penetration testing methodologies](01-academic-assignments/Assignment%2002%20-%20Comparing%20Pentesting%20Methodologies.pdf)
- [Compliance requirements and local restrictions](01-academic-assignments/Assignment%2003%20-%20Compliance%20Requirements%20and%20Local%20Restrictions.pdf)

## Tools

Kali Linux · Nmap · Metasploit · Searchsploit · Responder · John the Ripper · Hydra · Evil-WinRM · Wireshark

## Scope

All work was done on Hack The Box, on VulnHub machines in my own isolated lab, or as course assignments. No real systems were attacked.
