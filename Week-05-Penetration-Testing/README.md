## Week 05 — Penetration Testing & Red Team CTF

> Thai version: [README-TH.md](README-TH.md)

**Date:** November 28, 2026
**Platform:** Kali Linux · VMware Workstation (planned lab environment)
**Course:** Penetration Testing workshop — Chapters 2–4 (RPCA Cyber Club, Faculty of Forensic Science, Royal Police Cadet Academy)

> **Lab status:** This write-up covers the lecture material only. The hands-on lab has **not been completed yet** because I did not have a compatible PC to run the lab VM (see [Lab Status](#lab-status)).

### Overview

After a week on the Blue Team side with digital forensics, the fifth week moved to the Red Team side: how attackers find and use weaknesses, and how an authorized penetration test turns that same process into something an organization can learn from.

The workshop material came in three parts — a refresher on computer networks (ports, protocols, IP addressing and subnetting), an introduction to the cybersecurity field and its threat landscape, and the main topic: the penetration testing process from reconnaissance to the final report.

### Penetration Testing Process

The core model for the week — six stages grouped into pre-exploitation, exploitation and post-exploitation:

![Penetration testing six-stage process: reconnaissance, scanning, gaining access, maintaining access, covering tracks, reporting](images/pentest-process-flow.svg)

### Topics Covered

#### 1. Cybersecurity Foundations

- Three related terms: **Cybersecurity** (protecting people, systems and data — every organization), **Cybercrime** (crimes involving cyber systems — police), **Cyberwarfare** (nation-level cyber operations — military)
- Cyber systems in crime can be the tool, the target, or the service (*cyber-as-a-tool / as-a-target / as-a-service*)
- **Red Team** (offensive, proactive ethical hacking) vs **Blue Team** (defensive — prevention, detection, response)
- Threat landscape: phishing, social-media and romance scams, call-center scams, social engineering; malware, ransomware, botnets, DDoS, man-in-the-middle, SQL injection, insider and supply-chain attacks, AI-powered and nation-state attacks
- **CIA Triad:** Confidentiality, Integrity, Availability
- Personal hygiene: 2FA, patching, antivirus/firewall, long random and unique passwords (16+ characters)

#### 2. Computer Networks Refresher

- OSI (7 layers) vs TCP/IP (4 layers): Network Interface → Internet → Transport → Application
- TCP (connection-oriented, reliable) vs UDP (connectionless, low overhead)
- Port ranges: well-known 0–1023, registered 1024–49151, dynamic 49152–65535

| Port | Service | Port | Service |
| --- | --- | --- | --- |
| 20/21 | FTP | 143 | IMAP |
| 22 | SSH | 161 | SNMP |
| 23 | Telnet | 443 | HTTPS |
| 25 | SMTP | 445 | SMB |
| 53 | DNS | 3306 | MySQL |
| 80 | HTTP | 3389 | RDP |
| 110 | POP3 | 8080 | HTTP (alt) |

- IPv4 classes A–E, private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), NAT and IPv6
- Subnetting: a longer prefix (/25) means fewer hosts per network than a shorter one (/22)

```bash
ip addr                 # interfaces and IP addresses (older: ifconfig)
ping 8.8.8.8            # connectivity test
traceroute google.com   # path packets take (Windows: tracert)
dig google.com MX       # DNS lookup (also: nslookup)
```

#### 3. Vulnerabilities, CVE & CVSS

- Vulnerabilities come from **vendors** (software/hardware flaws) and from **users** (misconfiguration, weak credentials)
- **CVE** gives each vulnerability a public ID in the form `CVE-YYYY-NNNN`
- **CVSS v3.1** scores severity from 0.0 to 10.0: Low 0.1–3.9 · Medium 4.0–6.9 · High 7.0–8.9 · Critical 9.0–10.0
- Case studies: Heartbleed, Shellshock, Spectre/Meltdown, EternalBlue (WannaCry), Struts2, BlueKeep, Zerologon, Log4Shell — the shared lesson is timely patching and disabling unused services

#### 4. Penetration Testing vs Vulnerability Assessment

- Testing approaches: **Black box** (no prior knowledge), **Gray box** (partial), **White box** (full knowledge)

| | Vulnerability Assessment | Penetration Testing |
| --- | --- | --- |
| Goal | List and rank weaknesses | Prove real-world impact |
| Method | Mostly automated scanning | Automated + manual testing |
| Depth | Surface-level | In-depth, attack paths |
| Disruption | Low | Possible — needs permission and coordination |
| Output | Vulnerability list with risk ratings | Detailed report with evidence and fixes |

#### 5. Reconnaissance & Scanning

| Stage | Purpose | Tools covered |
| --- | --- | --- |
| Passive recon | Gather info without touching the target | Google Dorking, Metagoofil, Wappalyzer, BuiltWith, PublicWWW |
| Domain / IP intel | Map domains, DNS and IP ownership | IPVoid, ViewDNS, DNSdumpster, Hurricane Electric BGP Toolkit |
| Internet-wide search | Find exposed devices and services | Shodan, Censys, ZoomEye |
| Active scanning | Live hosts, ports, services, OS | ping / TTL, ARP, Nmap + NSE, Zenmap |
| Vulnerability scanning | Known weaknesses | Nikto, OpenVAS, Nessus |

> TTL as an OS hint: Linux/Unix usually 64, Windows 128, network devices 255.

#### 6. Exploitation to Reporting

- **Gaining Access** — using findings within the agreed scope; exploit databases and frameworks (Metasploit, Exploit-DB, SearchSploit)
- **Maintaining Access** — persistence, privilege escalation and lateral movement as concepts
- **Covering Tracks** — in an authorized test this means removing every tool and account created during testing and restoring the system; understanding anti-forensics helps defenders spot it
- **Reporting** — the most important stage: executive summary, methodology, detailed findings (severity, evidence, impact, fix), risk prioritization, and short- and long-term recommendations aligned with ISO 27001, NIST and PCI-DSS

#### 7. Lab Environment Setup

- Hypervisor: VMware Workstation Pro (free for personal use) or VirtualBox
- Attacker OS: Kali Linux pre-built VM image
- Network: VMware NAT network on `10.20.30.0/24`
- CTF rules for the course platform: do not attack the scoring system or other players, and do not share flags

---

### Lab Status

The hands-on part of this workshop was **not completed**.

The lab target was provided as a Hyper-V virtual machine export, which needs a Windows PC with an x86 CPU. My only machine is an Apple Silicon Mac, which cannot run Hyper-V or x86 lab VMs natively (the same limitation noted in Week 04). I will add a full step-by-step write-up to `labs/` once I have run it on a compatible PC.

### Planned Lab — Red Team Scenario #1

The course CTF platform (Cyber Lab 2026) presents the Week 05 lab as **Red Team Scenario #1**: a single target VM with a static IP in a `11.12.13.0/24` network, worked from a Kali attacker VM. The table below maps each exercise to the skill it builds and the stage of the penetration-testing process it belongs to — this is the lab's **learning plan**, not a solved write-up. Flags are not reproduced here (the course rules forbid sharing them).

| Exercise | Skill it builds | Pentest stage | Core concept |
| --- | --- | --- | --- |
| Host Hunt | Finding a live host on a subnet, then enumerating its open TCP ports | Scanning | Host discovery and port scanning |
| Service Discovery | Identifying which service and version runs behind each open port | Scanning | Service and version enumeration |
| Weak Login | Understanding why weak or reused credentials are a real entry point | Gaining Access | Credential weakness |
| Environment Secret | Finding secrets left in insecure places (env vars, config, history) | Post-Exploitation | Sensitive data exposure |
| Root Access | How an attacker moves from a normal account to higher privileges | Maintaining Access | Privilege escalation |
| Deleted User | Why traces of a removed account can still remain on a system | Covering Tracks / Forensics | Artifact persistence |

Why this scenario is a good teaching set: it walks the attacker's path end to end — from "what is even on this network?" through access, secrets and escalation, to the forensic traces left behind — so each exercise reinforces one stage of the six-stage process in the diagram above.

### Key Takeaways

- A penetration test is defined by **permission and scope** — the same techniques without authorization are an attack.
- Most well-known incidents trace back to **unpatched, known vulnerabilities**, which is why CVE/CVSS tracking matters.
- The **report** is the real deliverable: findings only help if they are ranked by risk and paired with clear fixes.
- Solid networking basics (ports, protocols, subnets) are the foundation for every later stage.
