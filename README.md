# Security Research

Adapted and fixed public exploits for use in authorized penetration testing and lab environments.

## Index

| CVE | Application | Type | Platform | EDB | Script Updated |
|-----|-------------|------|----------|-----|---------------|
| [CVE-2004-2466](vulnerabilities/EasyChatServer/) | Easy Chat Server 1.0–3.1 | Remote Stack BOF (SEH) | Windows | [50999](https://www.exploit-db.com/exploits/50999) | 2026-12-30 |
| [CVE-2018-1000094](vulnerabilities/CMSMadeSimple/) | CMS Made Simple 2.2.5 | Authenticated RCE (file upload) | Linux/Windows | [44976](https://www.exploit-db.com/exploits/44976) | 2026-12-30 |
| [CVE-2019-9194](vulnerabilities/elFinder/) | elFinder ≤ 2.1.47 | Command Injection (image rename) | Linux | [46481](https://www.exploit-db.com/exploits/46481) | 2026-12-30 |
| [CVE-2012-0056](vulnerabilities/pesc/LinKernel_Root/) | Linux Kernel < 3.2.2 | Local Root (mempodipper) | Linux | [35161](https://www.exploit-db.com/exploits/35161) | 2020-09-23 |
| [CVE-2011-2005](vulnerabilities/pesc/WinKernel_System/) | Windows Afd.sys (MS11-080) | Local SYSTEM | Windows XP/2003 | [18176](https://www.exploit-db.com/exploits/18176) | 2020-09-23 |
| — | Apache mod_ssl < 2.8.7 | Remote Buffer Overflow | Linux | [764](https://www.exploit-db.com/exploits/764) | 2020-09-17 |

## Structure

```
vulnerabilities/
├── EasyChatServer/     CVE-2004-2466    — Windows SEH BOF via username field
├── CMSMadeSimple/      CVE-2018-1000094 — Authenticated RCE via FileManager upload
├── elFinder/           CVE-2019-9194    — Command injection via image filename
├── pesc/               Privilege escalation (Linux kernel + Windows service)
└── Apache-mod_ssl/     OpenFuck         — Remote BOF (legacy, requires libssl-dev fix)
```

Each folder contains the adapted script and a `README.md` with the vulnerability details, modifications made, and usage.
