## สัปดาห์ที่ 05 — Penetration Testing & Red Team CTF

> English version: [README.md](README.md)

**วันที่:** 28 พฤศจิกายน 2026
**แพลตฟอร์ม:** Kali Linux · VMware Workstation (สภาพแวดล้อม lab ที่วางแผนไว้)
**หลักสูตร:** Workshop Penetration Testing — บทที่ 2–4 (RPCA Cyber Club, คณะนิติวิทยาศาสตร์ โรงเรียนนายร้อยตำรวจ)

> **สถานะ Lab:** สรุปนี้ครอบคลุมเฉพาะเนื้อหาจากเอกสารบรรยาย **ยังไม่ได้ทำ Lab ภาคปฏิบัติ** เนื่องจากไม่มีเครื่อง PC ที่รัน VM ของ lab ได้ (ดู [สถานะ Lab](#สถานะ-lab))

### ภาพรวม

หลังจากสัปดาห์ที่แล้วอยู่ฝั่ง Blue Team กับ Digital Forensics สัปดาห์ที่ห้าย้ายมาฝั่ง Red Team: ผู้โจมตีหาและใช้ช่องโหว่อย่างไร และการทำ penetration test ที่ได้รับอนุญาตเปลี่ยนกระบวนการเดียวกันนี้ให้เป็นประโยชน์กับองค์กรได้อย่างไร

เอกสารแบ่งเป็น 3 ส่วน คือ ทบทวนพื้นฐานเครือข่าย (พอร์ต โปรโตคอล IP และ subnet), ภาพรวมของสาย cybersecurity และภัยคุกคาม และหัวข้อหลักคือกระบวนการ penetration testing ตั้งแต่การเก็บข้อมูลจนถึงการเขียนรายงาน

### แผนผังกระบวนการ Penetration Testing

หัวใจของสัปดาห์นี้ — 6 ขั้นตอน แบ่งเป็น 3 ช่วง: ก่อนเจาะ, เจาะ และหลังเจาะ

![แผนผัง 6 ขั้นตอนของ penetration testing: reconnaissance, scanning, gaining access, maintaining access, covering tracks, reporting](images/pentest-process-flow.svg)

### หัวข้อที่เรียน

#### 1. พื้นฐาน Cybersecurity

- 3 คำที่เกี่ยวข้องกัน: **Cybersecurity** (ปกป้องคน ระบบ และข้อมูล — ทุกหน่วยงาน), **Cybercrime** (อาชญากรรมที่เกี่ยวกับระบบไซเบอร์ — ตำรวจ), **Cyberwarfare** (ปฏิบัติการไซเบอร์ระดับชาติ — ทหาร)
- ในอาชญากรรม ระบบไซเบอร์เป็นได้ทั้งเครื่องมือ เป้าหมาย หรือบริการ (*cyber-as-a-tool / as-a-target / as-a-service*)
- **Red Team** (เชิงรุก ใช้ ethical hacking) กับ **Blue Team** (เชิงรับ — ป้องกัน ตรวจจับ ตอบสนอง)
- ภัยคุกคาม: phishing, scam ทางโซเชียลและหลอกให้รัก, แก๊ง call center, social engineering; malware, ransomware, botnet, DDoS, man-in-the-middle, SQL injection, insider และ supply-chain attack, การโจมตีด้วย AI และระดับรัฐ
- **CIA Triad:** Confidentiality, Integrity, Availability
- การป้องกันตัว: เปิด 2FA, อัปเดตระบบ, ใช้ antivirus/firewall, รหัสผ่านยาว สุ่ม และไม่ซ้ำกัน (16 ตัวขึ้นไป)

#### 2. ทบทวนพื้นฐานเครือข่าย

- OSI (7 ชั้น) เทียบกับ TCP/IP (4 ชั้น): Network Interface → Internet → Transport → Application
- TCP (มีการเชื่อมต่อ เชื่อถือได้) กับ UDP (ไม่มีการเชื่อมต่อ เบาและเร็ว)
- ช่วงพอร์ต: well-known 0–1023, registered 1024–49151, dynamic 49152–65535

| พอร์ต | บริการ | พอร์ต | บริการ |
| --- | --- | --- | --- |
| 20/21 | FTP | 143 | IMAP |
| 22 | SSH | 161 | SNMP |
| 23 | Telnet | 443 | HTTPS |
| 25 | SMTP | 445 | SMB |
| 53 | DNS | 3306 | MySQL |
| 80 | HTTP | 3389 | RDP |
| 110 | POP3 | 8080 | HTTP (alt) |

- IPv4 คลาส A–E, private IP (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), NAT และ IPv6
- Subnetting: prefix ยาวกว่า (/25) มีจำนวน host ต่อวงน้อยกว่า prefix สั้น (/22)

```bash
ip addr                 # ดู interface และ IP (แบบเก่า: ifconfig)
ping 8.8.8.8            # ทดสอบการเชื่อมต่อ
traceroute google.com   # ดูเส้นทางของ packet (Windows: tracert)
dig google.com MX       # สอบถาม DNS (หรือใช้ nslookup)
```

#### 3. ช่องโหว่, CVE และ CVSS

- ช่องโหว่มาจาก **ผู้ผลิต** (ข้อบกพร่องของซอฟต์แวร์/ฮาร์ดแวร์) และจาก **ผู้ใช้** (ตั้งค่าผิด รหัสผ่านอ่อน)
- **CVE** ตั้งรหัสสาธารณะให้แต่ละช่องโหว่ในรูปแบบ `CVE-YYYY-NNNN`
- **CVSS v3.1** ให้คะแนนความรุนแรง 0.0–10.0: Low 0.1–3.9 · Medium 4.0–6.9 · High 7.0–8.9 · Critical 9.0–10.0
- กรณีศึกษา: Heartbleed, Shellshock, Spectre/Meltdown, EternalBlue (WannaCry), Struts2, BlueKeep, Zerologon, Log4Shell — บทเรียนร่วมคือต้องแพตช์ให้ทัน และปิดบริการที่ไม่ได้ใช้

#### 4. Penetration Testing เทียบกับ Vulnerability Assessment

- รูปแบบการทดสอบ: **Black box** (ไม่รู้ข้อมูลระบบ), **Gray box** (รู้บางส่วน), **White box** (รู้ทั้งหมด)

| | Vulnerability Assessment | Penetration Testing |
| --- | --- | --- |
| เป้าหมาย | หาและจัดลำดับจุดอ่อน | พิสูจน์ผลกระทบจริง |
| วิธีการ | สแกนอัตโนมัติเป็นหลัก | อัตโนมัติ + ทดสอบด้วยคน |
| ความลึก | ระดับผิว | เชิงลึก ดูเส้นทางการโจมตี |
| ผลกระทบต่อระบบ | ต่ำ | อาจกระทบ ต้องขออนุญาตและประสานงาน |
| ผลลัพธ์ | รายการช่องโหว่ + ระดับความเสี่ยง | รายงานละเอียดพร้อมหลักฐานและวิธีแก้ |

#### 5. Reconnaissance และ Scanning

| ขั้น | จุดประสงค์ | เครื่องมือที่เรียน |
| --- | --- | --- |
| Passive recon | เก็บข้อมูลโดยไม่แตะเป้าหมาย | Google Dorking, Metagoofil, Wappalyzer, BuiltWith, PublicWWW |
| ข้อมูลโดเมน / IP | ดูโดเมน DNS และเจ้าของ IP | IPVoid, ViewDNS, DNSdumpster, Hurricane Electric BGP Toolkit |
| ค้นหาทั่วอินเทอร์เน็ต | หาอุปกรณ์และบริการที่เปิดออกสู่ภายนอก | Shodan, Censys, ZoomEye |
| Active scanning | เครื่องที่ออนไลน์ พอร์ต บริการ OS | ping / TTL, ARP, Nmap + NSE, Zenmap |
| สแกนช่องโหว่ | หาช่องโหว่ที่รู้จักแล้ว | Nikto, OpenVAS, Nessus |

> ใช้ TTL เดา OS: Linux/Unix มัก 64, Windows 128, อุปกรณ์เครือข่าย 255

#### 6. จากการเจาะระบบถึงการเขียนรายงาน

- **Gaining Access** — ใช้สิ่งที่พบภายในขอบเขตที่ตกลงกันไว้ ฐานข้อมูลและเฟรมเวิร์กที่พูดถึง: Metasploit, Exploit-DB, SearchSploit
- **Maintaining Access** — แนวคิด persistence, privilege escalation และ lateral movement
- **Covering Tracks** — ในการทดสอบที่ได้รับอนุญาต คือการลบเครื่องมือและบัญชีที่สร้างระหว่างทดสอบ แล้วคืนระบบสู่สภาพเดิม และการเข้าใจ anti-forensics ช่วยให้ฝ่ายป้องกันจับได้
- **Reporting** — ขั้นที่สำคัญที่สุด: executive summary, methodology, รายละเอียดช่องโหว่ (ความรุนแรง หลักฐาน ผลกระทบ วิธีแก้), การจัดลำดับความเสี่ยง และข้อเสนอแนะระยะสั้น-ยาว สอดคล้องกับ ISO 27001, NIST และ PCI-DSS

#### 7. การเตรียมสภาพแวดล้อม Lab

- Hypervisor: VMware Workstation Pro (ฟรีสำหรับใช้ส่วนตัว) หรือ VirtualBox
- OS ฝั่งผู้ทดสอบ: Kali Linux แบบ VM สำเร็จรูป
- Network: VMware NAT วง `10.20.30.0/24`
- กติกา CTF ของคอร์ส: ห้ามโจมตีระบบส่ง flag หรือผู้เล่นคนอื่น และห้ามแชร์ flag

---

### สถานะ Lab

ส่วนภาคปฏิบัติของ workshop นี้**ยังไม่ได้ทำ**

เครื่องเป้าหมายของ lab ให้มาเป็นไฟล์ export ของ Hyper-V ซึ่งต้องรันบน Windows PC ที่ใช้ CPU x86 แต่เครื่องที่มีคือ Mac ชิป Apple Silicon ซึ่งรัน Hyper-V หรือ VM แบบ x86 โดยตรงไม่ได้ (ข้อจำกัดเดียวกับที่บันทึกไว้ใน Week 04) จะเพิ่ม write-up แบบละเอียดทีละขั้นไว้ใน `labs/` เมื่อได้รันบนเครื่องที่รองรับแล้ว

### แผน Lab — Red Team Scenario #1

ระบบ CTF ของคอร์ส (Cyber Lab 2026) จัด lab ของ Week 05 ไว้ในชื่อ **Red Team Scenario #1** คือมีเครื่องเป้าหมาย 1 ตัวที่ตั้ง IP ตายตัวไว้ในวง `11.12.13.0/24` แล้วทดสอบจากเครื่อง Kali ตารางด้านล่างจับคู่แต่ละข้อกับทักษะที่ได้ฝึกและขั้นตอนใน pentest ที่มันอยู่ — เป็น **แผนการเรียนรู้ของ lab** ไม่ใช่เฉลยที่ทำเสร็จแล้ว และไม่มีการเปิดเผย flag (กติกาของคอร์สห้ามแชร์)

| โจทย์ | ฝึกทักษะอะไร | ขั้นใน Pentest | แนวคิดหลัก |
| --- | --- | --- | --- |
| Host Hunt | หาเครื่องที่ออนไลน์ในวง แล้วหาพอร์ต TCP ที่เปิด | Scanning | host discovery, port scanning |
| Service Discovery | ระบุบริการและเวอร์ชันที่รันอยู่หลังพอร์ตที่เปิด | Scanning | service/version enumeration |
| Weak Login | เข้าใจว่าทำไมรหัสผ่านอ่อนหรือใช้ซ้ำเป็นช่องทางเข้าได้จริง | Gaining Access | credential weakness |
| Environment Secret | หาข้อมูลลับที่ถูกเก็บไว้ไม่ปลอดภัย (env var, config, history) | Post-Exploitation | sensitive data exposure |
| Root Access | ผู้โจมตีขยับจากบัญชีธรรมดาไปสู่สิทธิ์ที่สูงขึ้นอย่างไร | Maintaining Access | privilege escalation |
| Deleted User | ทำไมร่องรอยของบัญชีที่ถูกลบยังหลงเหลืออยู่ในระบบ | Covering Tracks / Forensics | artifact persistence |

ทำไมชุดนี้เป็นชุดสอนที่ดี: มันเดินตามเส้นทางของผู้โจมตีตั้งแต่ต้นจนจบ — จาก "ในเครือข่ายนี้มีอะไรอยู่บ้าง?" ไปสู่การเข้าถึง ข้อมูลลับ และการยกระดับสิทธิ์ จนถึงร่องรอยที่หลงเหลือ — แต่ละข้อจึงตอกย้ำขั้นตอนหนึ่งใน 6 ขั้นตามแผนผังด้านบน

### สิ่งที่ได้เรียนรู้

- Penetration test ต่างจากการโจมตีที่ **การได้รับอนุญาตและขอบเขต** — เทคนิคเดียวกันถ้าไม่ได้รับอนุญาตก็คือการโจมตี
- เหตุการณ์ดังๆ ส่วนใหญ่มาจาก **ช่องโหว่ที่รู้จักแล้วแต่ไม่ได้แพตช์** การติดตาม CVE/CVSS จึงสำคัญ
- **รายงาน** คือผลงานจริง: ช่องโหว่ที่พบจะมีประโยชน์ก็ต่อเมื่อจัดลำดับความเสี่ยงและมีวิธีแก้ที่ชัดเจน
- พื้นฐานเครือข่ายที่แน่น (พอร์ต โปรโตคอล subnet) คือฐานของทุกขั้นตอนถัดไป
