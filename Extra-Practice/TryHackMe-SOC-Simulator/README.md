# 🛡️ TryHackMe SOC Simulator: Introduction to Phishing

> ภาษาไทย: [README-TH.md](README-TH.md)
> Screenshots are in `images/`

## Overview

| Item | Details |
|---|---|
| **Platform** | TryHackMe SOC Simulator |
| **Scenario** | Introduction to Phishing (Easy) |
| **Date** | December 9, 2026 |
| **SIEM** | Splunk Enterprise |
| **Role** | SOC Analyst Tier 1 (L1) |
| **Result** | ✅ Victory! Security breach prevented (all 5 alerts closed) |

**Goal:** Triage every alert in the queue, find all **True Positives**, close **False Positives** correctly, and write a case report for each case.

## Results

| Alert | Type | Verdict | Escalate | Short reason |
|---|---|---|---|---|
| 8814 | Phishing | False Positive | – | Legitimate onboarding email from the HR platform (hrconnex.thm) |
| 8815 | Phishing | **True Positive** | No | Fake Amazon email from `amazon.biz` with a bit.ly short link |
| 8816 | Firewall | **True Positive** | No | User clicked the 8815 link, but the firewall **blocked** it |
| 8817 | Phishing | **True Positive** | **Yes** | Typosquat `m1crosoftsupport.co`, and the firewall **allowed** the connection |
| 8818 | Phishing | False Positive | – | Same email as 8814, sent again as a reminder |

---

## Step 1: Choose a SIEM and start the scenario

I chose **Splunk** because it appears in many SOC job postings and SPL is easy to learn.

![SIEM selection: Splunk, Elastic, Sentinel](images/01_choose_siem.png)

The onboarding screens explain the goal: find all True Positives. Closing False Positives correctly also earns points.

![Onboarding: Find all the true positives](images/02_onboarding.png)

![Dashboard at the start with one alert, 8814](images/03_dashboard.png)

## Step 2: Alert 8814 (onboarding email from hrconnex.thm)

![Alert 8814 details](images/04_alert_8814_hrconnex.png)

| Field | Value |
|---|---|
| Sender | `onboarding@hrconnex.thm` |
| Recipient | `j.garcia@thetrydaily.thm` |
| Subject | Action Required: Finalize Your Onboarding Profile |
| Link | `https://hrconnex.thm/onboarding/15400654060/j.garcia` |

**Observations:** "Action Required" is a common phishing phrase. Several signs point to a legitimate email, though: it addresses the recipient by name, the link is personalized, there is no attachment, and the domain is not a typosquat. **I could not decide yet, so I checked the SIEM first.**

## Step 3: Correlating 8815 and 8816

New alerts kept arriving during the investigation, including **8816 (Firewall, High)**, one minute after 8815.

![Queue with 8816 arriving](images/05_queue_8816_arrives.png)

![8815: fake Amazon email](images/07_alert_8815_amazon_phish.png)

![8816: firewall blocked access to a blacklisted URL](images/06_alert_8816_firewall_blocked.png)

| | 8815 (Email) | 8816 (Firewall) |
|---|---|---|
| Time | 05:10:30 email delivered | 05:11:44 someone tried to open the link |
| URL | `http://bit.ly/3sHkX3da12340` | `http://bit.ly/3sHkX3da12340` ✅ match |
| Result | Delivered to h.harris | Host 10.20.2.17 was **blocked** |

**Phishing signs in 8815:** claims to be Amazon but comes from `amazon.biz`, hides the destination behind a short link, opens with "Dear Customer", and threatens a 48-hour deadline.

> **Lesson:** An email alert and a firewall alert that happen close together and share the same URL are one incident. Close them together in one case report.

## ⚠️ A near mistake: the "Close assigned alerts" button

![Close assigned alerts dialog](images/08_close_all_dialog.png)

**Write case report** closes **every alert you have assigned** with a single verdict. I had 4 alerts assigned at that point. Choosing True Positive would have marked the FP alerts as TP too.

**Fix:** Before writing each report, **unassign (👤−)** unrelated alerts so that only the alerts of that case remain.

## Step 4: Alert 8817 (typosquatting Microsoft)

![8817: email from m1crosoftsupport.co](images/09_alert_8817_m1crosoft.png)

| Real | Fake |
|---|---|
| micro**s**oft.com | m**1**crosoftsupport.**co** |

- The digit **1** replaces the letter **i**, and `.co` replaces `.com` (**typosquatting**).
- The link goes to `/login` to steal passwords (**credential harvesting**).
- It uses fear: a fake sign-in attempt from Lagos, Nigeria.

### Did anyone click? Checking Splunk

```spl
index=* m1crosoftsupport.co
```

The first search returned **0 results**. The time range was a "6 hour window" (real-time), and the logs had not finished loading.

![Splunk returns 0 events](images/10_splunk_zero_results.png)

After the data loaded, the same search returned **2 events**:

![Splunk finds a firewall log with Action = allowed](images/11_splunk_m1crosoft_allowed.png)

| Time | Event |
|---|---|
| 05:12:48 | Phishing email delivered to c.allen |
| **05:13:57** | Host **10.20.2.25** opened `https://m1crosoftsupport.co/login`, and the firewall returned **`Action: allowed`** |

> **Why escalate:** Unlike 8815, this domain was not on the blacklist, so the firewall let it through. The user reached the fake login page and may have entered their password. The next steps (password reset, session revocation, sign-in log review) go beyond L1 work, so the case goes to Tier 2 or Incident Response.

## Step 5: Firewall log overview

**Blocked connections only:**

```spl
index=* datasource=firewall Action=blocked
```

![Only one blocked event: the bit.ly link from 8816](images/12_splunk_firewall_blocked.png)

**Allowed connections:** 41 events, mostly normal activity.

```spl
index=* datasource=firewall Action=allowed
```

![41 allowed events](images/13_splunk_firewall_allowed.png)

**Filter out known-good sites and show a table:**

```spl
index=* datasource=firewall Action=allowed NOT (google OR hubspot OR microsoft.com)
| table _time, SourceIP, URL
```

![Filtered table: internal *.thetrydaily.thm systems and work sites](images/14_splunk_allowed_filtered.png)

**Result:** There were no connections to `hrconnex.thm`, which supports 8814 being an FP. The remaining entries are internal systems (`*.thetrydaily.thm`), Office 365, Adobe, Asana and industry news sites (the company sells hats).

## Step 6: Alert 8818 (duplicate of 8814)

![8818: same email as 8814](images/15_alert_8818_duplicate.png)

Sender, recipient, subject and link all match 8814. Only the time differs (05:13:16). It is a reminder email sent again by the onboarding system, so **8814 + 8818 were closed together as one False Positive case.**

## Step 7: Writing the case reports

The True Positive form has sections for Time of activity, Affected Entities, Reason for TP, Reason for Escalation, Remediation and Attack Indicators.

![True Positive report form with the escalation question](images/16_report_form_tp.png)

<details>
<summary><b>Report for 8817 (TP + Escalate)</b></summary>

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
<summary><b>Report for 8815 + 8816 (TP, no escalation)</b></summary>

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

![First alert closed](images/17_first_alert_closed.png)

The False Positive form has only three sections: Time of Activity, Related Entities and Reason for FP.

![False Positive report form](images/18_report_form_fp.png)

<details>
<summary><b>Report for 8814 + 8818 (FP)</b></summary>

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

## Outcome

![Victory! Security breach prevented](images/19_scenario_complete.png)

---

## Key Takeaways

1. **When to escalate**

   | Situation | Escalate? |
   |---|---|
   | Malicious email, nobody clicked | ❌ |
   | Clicked, but the firewall **blocked** it (8815) | ❌ |
   | Clicked, and the firewall **allowed** it (8817) | ✅ |

2. **A blacklist only stops known threats.** A new phishing domain like m1crosoftsupport.co gets through the firewall, so a SIEM search is always needed.
3. **Use time and URL to link alerts from different sources** (email ↔ firewall).
4. **Unassign unrelated alerts before writing a report**, because the platform closes all assigned alerts at once.
5. **In Splunk, check the time range before trusting 0 results.**
6. **Phishing red flags:** typosquatted domains, short links, generic greetings ("Dear Customer"), urgency or threats, and links to `/login` pages.

## Glossary

| Term | Meaning |
|---|---|
| Triage | Sorting alerts by whether they are real threats and how urgently to handle them |
| True Positive (TP) | An alert for a real threat |
| False Positive (FP) | An alert that fired but is not a real threat |
| Typosquatting | Registering a look-alike domain to fool users |
| Credential harvesting | Tricking users into giving up usernames and passwords |
| Escalate | Handing the case to Tier 2 or the IR team |
| IOC | Indicator of Compromise: evidence of an attack, such as a domain, IP or URL |
| Dwell time | How long an alert waits in the queue before someone picks it up |
