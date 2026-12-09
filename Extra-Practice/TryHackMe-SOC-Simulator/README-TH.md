# 🛡️ TryHackMe SOC Simulator: Introduction to Phishing

> English version: [README.md](README.md)
> รูปภาพอยู่ใน `images/`

## ภาพรวม

| รายการ | รายละเอียด |
|---|---|
| **แพลตฟอร์ม** | TryHackMe SOC Simulator |
| **Scenario** | Introduction to Phishing (ระดับ Easy) |
| **วันที่** | 9 ธันวาคม 2026 |
| **SIEM ที่ใช้** | Splunk Enterprise |
| **บทบาท** | SOC Analyst Tier 1 (L1) |
| **ผลลัพธ์** | ✅ Victory! Security breach prevented (ปิดครบ 5 alert) |

**เป้าหมาย:** คัดแยก (triage) alert ทั้งหมดในคิว หา **True Positive** ให้ครบ ปิด **False Positive** ให้ถูกต้อง และเขียน case report ของแต่ละเคส

## สรุปผล

| Alert | ประเภท | ผล | Escalate | เหตุผลสั้น ๆ |
|---|---|---|---|---|
| 8814 | Phishing | False Positive | – | อีเมล onboarding จริงจากระบบ HR (hrconnex.thm) |
| 8815 | Phishing | **True Positive** | ไม่ | อีเมลปลอมเป็น Amazon จาก `amazon.biz` + ลิงก์ย่อ bit.ly |
| 8816 | Firewall | **True Positive** | ไม่ | ผู้ใช้คลิกลิงก์จาก 8815 แต่ firewall **บล็อก**ไว้ |
| 8817 | Phishing | **True Positive** | **ใช่** | Typosquatting `m1crosoftsupport.co` และ firewall **ปล่อยผ่าน** |
| 8818 | Phishing | False Positive | – | อีเมลเดียวกับ 8814 ส่งซ้ำเป็น reminder |

---

## ขั้นตอนที่ 1: เลือก SIEM และเริ่ม Scenario

เลือก **Splunk** เพราะเป็น SIEM ที่พบบ่อยในประกาศรับสมัครงาน SOC และใช้ภาษา SPL ที่เรียนรู้ง่าย

![หน้าเลือก SIEM: Splunk, Elastic, Sentinel](images/01_choose_siem.png)

หน้า onboarding อธิบายเป้าหมายว่าต้องหา True Positive ให้ครบ และการปิด False Positive ถูกต้องก็ได้คะแนนเพิ่ม

![Onboarding: Find all the true positives](images/02_onboarding.png)

![Dashboard ตอนเริ่ม มี alert 1 ตัวคือ 8814](images/03_dashboard.png)

## ขั้นตอนที่ 2: Alert 8814 (อีเมล onboarding จาก hrconnex.thm)

![รายละเอียด alert 8814](images/04_alert_8814_hrconnex.png)

| ฟิลด์ | ค่า |
|---|---|
| ผู้ส่ง | `onboarding@hrconnex.thm` |
| ผู้รับ | `j.garcia@thetrydaily.thm` |
| หัวข้อ | Action Required: Finalize Your Onboarding Profile |
| ลิงก์ | `https://hrconnex.thm/onboarding/15400654060/j.garcia` |

**ข้อสังเกต:** มีคำว่า "Action Required" ซึ่ง phishing ใช้บ่อย แต่ก็มีสัญญาณว่าเป็นอีเมลจริงหลายข้อ คือเรียกชื่อผู้รับถูกต้อง ลิงก์มีรหัสเฉพาะตัว ไม่มีไฟล์แนบ และโดเมนไม่ได้สะกดเลียนแบบใคร **ยังสรุปไม่ได้ ต้องตรวจ SIEM ก่อน**

## ขั้นตอนที่ 3: เชื่อมโยง 8815 กับ 8816

ระหว่างที่ตรวจ มี alert ใหม่เข้ามาเรื่อย ๆ รวมถึง **8816 (Firewall, High)** ที่เข้ามาห่างจาก 8815 แค่ 1 นาที

![คิวที่มี 8816 เข้ามา](images/05_queue_8816_arrives.png)

![8815: อีเมลปลอมเป็น Amazon](images/07_alert_8815_amazon_phish.png)

![8816: firewall บล็อกการเข้า URL ใน blacklist](images/06_alert_8816_firewall_blocked.png)

| | 8815 (Email) | 8816 (Firewall) |
|---|---|---|
| เวลา | 05:10:30 อีเมลเข้ากล่อง | 05:11:44 มีคนพยายามเปิดลิงก์ |
| URL | `http://bit.ly/3sHkX3da12340` | `http://bit.ly/3sHkX3da12340` ✅ ตรงกัน |
| ผลลัพธ์ | ส่งถึง h.harris | เครื่อง 10.20.2.17 ถูก **blocked** |

**สัญญาณ phishing ของ 8815:** อ้างว่าเป็น Amazon แต่ส่งจาก `amazon.biz` ใช้ลิงก์ย่อซ่อนปลายทาง ขึ้นต้นว่า "Dear Customer" และขู่ว่าต้องทำภายใน 48 ชั่วโมง

> **บทเรียน:** alert ของอีเมลกับ alert ของ firewall ที่เกิดใกล้กันและใช้ URL เดียวกัน คือเหตุการณ์เดียวกัน ควรปิดรวมใน case report เดียว

## ⚠️ จุดที่เกือบพลาด: ปุ่ม "Close assigned alerts"

![หน้าต่าง Close assigned alerts](images/08_close_all_dialog.png)

ปุ่ม **Write case report** จะปิด**ทุก alert ที่เรารับไว้พร้อมกัน**ด้วยผลเดียว ตอนนั้นรับไว้ 4 ตัว ถ้ากด True Positive ไป alert ที่เป็น FP ก็จะถูกจัดเป็น TP ด้วย

**วิธีแก้:** ก่อนเขียน report ทุกครั้ง ให้ **unassign (👤−)** alert ที่ไม่เกี่ยวข้องออก ให้เหลือเฉพาะ alert ของเคสนั้น

## ขั้นตอนที่ 4: Alert 8817 (Typosquatting เลียนแบบ Microsoft)

![8817: อีเมลจาก m1crosoftsupport.co](images/09_alert_8817_m1crosoft.png)

| ของจริง | ของปลอม |
|---|---|
| micro**s**oft.com | m**1**crosoftsupport.**co** |

- ใช้เลข **1** แทนตัว **i** และ `.co` แทน `.com` (**typosquatting**)
- ลิงก์ไปที่ `/login` เพื่อหลอกเอารหัสผ่าน (**credential harvesting**)
- ใช้ความกลัวกดดัน โดยอ้างว่ามีคนพยายามล็อกอินจาก Lagos, Nigeria

### ตรวจใน Splunk ว่ามีคนคลิกไหม

```spl
index=* m1crosoftsupport.co
```

ค้นครั้งแรกได้ **0 ผลลัพธ์** เพราะ time range เป็น "6 hour window" (real-time) ซึ่งตอนนั้น log ยังโหลดไม่เสร็จ

![Splunk ได้ 0 events](images/10_splunk_zero_results.png)

พอรอให้ข้อมูลโหลดเสร็จแล้วค้นอีกครั้ง เจอ **2 events**

![Splunk เจอ firewall log ที่ Action = allowed](images/11_splunk_m1crosoft_allowed.png)

| เวลา | เหตุการณ์ |
|---|---|
| 05:12:48 | อีเมล phishing ส่งถึง c.allen |
| **05:13:57** | เครื่อง **10.20.2.25** เปิด `https://m1crosoftsupport.co/login` และ firewall ตอบ **`Action: allowed`** |

> **ทำไมต้อง Escalate:** ต่างจาก 8815 เพราะโดเมนนี้ยังไม่อยู่ใน blacklist firewall จึงปล่อยผ่าน ผู้ใช้เข้าถึงหน้าล็อกอินปลอมได้และอาจกรอกรหัสผ่านไปแล้ว งานต่อจากนี้ (รีเซ็ตรหัสผ่าน, revoke session, ตรวจ sign-in log) เกินหน้าที่ของ L1 จึงต้องส่งต่อให้ Tier 2 หรือทีม Incident Response

## ขั้นตอนที่ 5: ภาพรวมจาก Firewall log

**ดูเฉพาะที่ถูกบล็อก:**

```spl
index=* datasource=firewall Action=blocked
```

![มีรายการ blocked แค่ 1 รายการ คือ bit.ly จาก 8816](images/12_splunk_firewall_blocked.png)

**ดูเฉพาะที่ผ่านไปได้:** มี 41 events ส่วนใหญ่เป็นการใช้งานปกติ

```spl
index=* datasource=firewall Action=allowed
```

![41 events ที่ allowed](images/13_splunk_firewall_allowed.png)

**ตัดเว็บที่รู้ว่าปกติออก แล้วแสดงเป็นตาราง:**

```spl
index=* datasource=firewall Action=allowed NOT (google OR hubspot OR microsoft.com)
| table _time, SourceIP, URL
```

![ตารางหลังกรอง: เหลือแต่ระบบภายใน *.thetrydaily.thm และเว็บที่ใช้ทำงาน](images/14_splunk_allowed_filtered.png)

**ผล:** ไม่มีการเชื่อมต่อไปที่ `hrconnex.thm` เลย ซึ่งสนับสนุนว่า 8814 เป็น FP ส่วนรายการที่เหลือเป็นระบบภายใน (`*.thetrydaily.thm`), Office 365, Adobe, Asana และเว็บข่าวในอุตสาหกรรม (บริษัทนี้ขายหมวก)

## ขั้นตอนที่ 6: Alert 8818 (อีเมลซ้ำของ 8814)

![8818: อีเมลเดียวกับ 8814](images/15_alert_8818_duplicate.png)

ผู้ส่ง ผู้รับ หัวข้อ และลิงก์เหมือน 8814 ทุกอย่าง ต่างกันแค่เวลา (05:13:16) เป็นอีเมลเตือนที่ระบบ onboarding ส่งซ้ำ จึงปิด **8814 + 8818 เป็น False Positive ในเคสเดียวกัน**

## ขั้นตอนที่ 7: เขียน Case Report

แบบฟอร์ม True Positive มีหัวข้อให้กรอก: Time of activity, Affected Entities, Reason for TP, Reason for Escalation, Remediation และ Attack Indicators

![ฟอร์ม report ของ True Positive พร้อมคำถาม escalation](images/16_report_form_tp.png)

<details>
<summary><b>ตัวอย่าง report ของ 8817 (TP + Escalate)</b></summary>

```
Time of activity:
05:12:48 email received; 05:13:57 user accessed phishing URL (12/09/2026)

List of Affected Entities:
c.allen@thetrydaily.thm, host 10.20.2.25

Reason for Classifying as True Positive:
Typosquatted domain m1crosoftsupport.co impersonates Microsoft and leads to a fake login page. SIEM shows host 10.20.2.25 accessed it.

Reason for Escalating the Alert:
Firewall ALLOWED the connection; user's credentials may be compromised.

Recommended Remediation Actions:
Reset c.allen's password and revoke sessions, check sign-in logs, block the domain/IP, purge the email.

List of Attack Indicators:
no-reply@m1crosoftsupport.co, https://m1crosoftsupport.co/login, 45.148.10.131
```
</details>

<details>
<summary><b>ตัวอย่าง report ของ 8815 + 8816 (TP, ไม่ต้อง escalate)</b></summary>

```
Time of activity:
12/09/2026 05:10:30 phishing email received; 05:11:44 user attempted to open the link, blocked by firewall

List of Affected Entities:
h.harris@thetrydaily.thm, host 10.20.2.17

Reason for Classifying as True Positive:
Email impersonates Amazon from a fake domain (amazon.biz), uses urgency and a shortened bit.ly link to hide the destination. SIEM confirms host 10.20.2.17 tried to access this URL, which is on the organization's blacklist (alert 8816).

Reason for Escalating the Alert:
Not required. The firewall BLOCKED the connection (Rule: Blocked Websites), so the user never reached the malicious site.

Recommended Remediation Actions:
Block sender domain amazon.biz, purge the email from all mailboxes, phishing awareness for h.harris.

List of Attack Indicators:
urgents@amazon.biz, http://bit.ly/3sHkX3da12340, 67.199.248.11
```
</details>

![ปิด alert แรกสำเร็จ](images/17_first_alert_closed.png)

แบบฟอร์ม False Positive มีแค่ 3 หัวข้อ: Time of Activity, Related Entities และ Reason for FP

![ฟอร์ม report ของ False Positive](images/18_report_form_fp.png)

<details>
<summary><b>ตัวอย่าง report ของ 8814 + 8818 (FP)</b></summary>

```
Time of Activity:
12/09/2026 05:07:17 and 05:13:16 – the same onboarding email delivered twice

List of Related Entities:
- Sender: onboarding@hrconnex.thm
- Recipient: j.garcia@thetrydaily.thm (new employee)
- URL: https://hrconnex.thm/onboarding/15400654060/j.garcia

Reason for Classifying as False Positive:
This is a legitimate onboarding email from the company's HR platform, sent twice as a reminder. It addresses the recipient by name, contains a personalized onboarding link, and has no attachment. The domain is not a typosquat and not on the blacklist. SIEM firewall logs show no connections to hrconnex.thm (no blocked or suspicious activity). The alert fired only because the email contains an external link. No further action required.
```
</details>

## ผลลัพธ์

![Victory! Security breach prevented](images/19_scenario_complete.png)

---

## บทเรียนสำคัญ

1. **เมื่อไหร่ต้อง Escalate**

   | สถานการณ์ | Escalate? |
   |---|---|
   | อีเมลอันตราย แต่ไม่มีใครคลิก | ❌ |
   | คลิกแล้ว แต่ firewall **บล็อก** (8815) | ❌ |
   | คลิกแล้ว และ firewall **ปล่อยผ่าน** (8817) | ✅ |

2. **Blacklist กันได้แค่ภัยที่รู้จักอยู่แล้ว** โดเมน phishing ใหม่อย่าง m1crosoftsupport.co หลุดผ่าน firewall ได้ การค้นใน SIEM ต่อจึงจำเป็นเสมอ
3. **ใช้เวลาและ URL เป็นตัวเชื่อม alert จากคนละแหล่ง** (email ↔ firewall)
4. **Unassign alert ที่ไม่เกี่ยวข้องก่อนเขียน report** เพราะระบบปิดทุก alert ที่เรารับไว้พร้อมกัน
5. **ใน Splunk ถ้าผลเป็น 0 ให้ตรวจ time range ก่อน** อย่าเพิ่งสรุปว่าไม่มีข้อมูล
6. **ลักษณะของ phishing:** โดเมนสะกดเลียนแบบ (typosquatting), ลิงก์ย่อ, คำขึ้นต้นแบบกว้าง ๆ ("Dear Customer"), การเร่งรัดหรือขู่ และลิงก์ไปหน้า `/login`

## คำศัพท์

| คำ | ความหมาย |
|---|---|
| Triage | คัดแยกว่า alert ไหนเป็นภัยจริง และควรจัดการก่อนหลังยังไง |
| True Positive (TP) | alert ที่เป็นภัยจริง |
| False Positive (FP) | alert ที่ระบบเตือน แต่ไม่ใช่ภัยจริง |
| Typosquatting | จดโดเมนที่สะกดคล้ายของจริงเพื่อหลอกผู้ใช้ |
| Credential harvesting | การหลอกเอาชื่อผู้ใช้และรหัสผ่าน |
| Escalate | ส่งเรื่องต่อให้ Tier 2 หรือทีม IR |
| IOC | Indicator of Compromise: ร่องรอยของการโจมตี เช่น โดเมน IP หรือ URL |
| Dwell time | เวลาที่ alert รอในคิวก่อนมีคนรับไปตรวจ |
