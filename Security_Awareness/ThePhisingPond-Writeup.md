# The Phishing Pond — TryHackMe Writeup

**Challenge:** The Phishing Pond  
**Category:** Security Awareness  
**Difficulty:** Easy  
**Platform:** TryHackMe  
**Room:** [tryhackme.com/room/thePhishingPond](https://tryhackme.com/room/thePhishingPond)  
**Target OS:** Web-based Game  
**Solver:** zham  

**Flag:** `THM{i_phish_you_not}`

---

## Description

> "Catch the phish before the phish catches you."

An interactive phishing detection training game where you are presented with 10 realistic email scenarios. For each email, you must identify whether it is a phishing attempt or not — and if it is phishing, select the single correct reason why. You have 30 seconds per email and 3 lives. At the end of all 10 levels, the flag is revealed.

---

## Prerequisites

- TryHackMe account
- TryHackMe VPN connected (or use AttackBox)
- A browser to access the web-based game
- Basic knowledge of phishing indicators

---

## Step 1: Start the Machine

From the TryHackMe room page, click **Start Machine** and wait for the virtual environment to initialize. Once the IP is assigned, click the provided URL:
```
https://10-49-159-230.reverse-proxy.cell-prod-ap-south-1b.vm.tryhackme.com/
```

You will be greeted by the **TryPhishMe Training** welcome screen showing:
- Time Limit: 30 seconds per email
- Lives: 3 attempts to succeed
- Scenarios: 10 realistic email examples

Click **BEGIN TRAINING** to start.

---

## Level 1 — Too-Good-To-Be-True Offer
```
From:    Rewards <offers@bigprize.example.net>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: You've been selected! Claim your $2,000 refund now

Congratulations — you've been randomly selected for a refund of $2,000.
To claim, please reply with your full name, address and bank details
so finance can process the payment.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Offers require sensitive personal or banking details`

**Why:** The email asks for full name, address, and bank details — a classic data harvesting tactic. Legitimate companies never request banking information via email. The sender domain `bigprize.example.net` is also not a real company domain.

---

## Level 2 — CEO Fraud / Business Email Compromise (BEC)
```
From:    CEO Office <ceo@tryhackme-support.com>
To:      Finance Team <finance@tryhackme.com>
Subject: Urgent wire transfer — confidential

Team, I need an immediate wire transfer of $25,000 to the account
listed below for a confidential acquisition. Please process this
now and do not circulate.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Impersonates executive and requests urgent wire transfer`

**Why:** The sender uses `tryhackme-support.com` — not the real `tryhackme.com` domain. This is a classic BEC attack where attackers register a lookalike domain to impersonate executives and trick finance teams into transferring money.

---

## Level 3 — Malicious Macro Attachment
```
From:    HR Team <hr@external-hr-provider.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Updated benefits package (open to review)

Please review the attached benefits document. If it appears blank,
enable macros to view the content.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Asks to enable macros in an attachment`

**Why:** "Enable macros to view the content" is one of the most well-known malware delivery techniques. Macros in Office documents can execute arbitrary code silently. The sender domain `external-hr-provider.com` is also not an official company domain.

---

## Level 4 — Credential Harvesting Link
```
From:    IT Helpdesk <it-support@service-update.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Mandatory security re-login required

Dear Peter, due to a system upgrade you must re-enter your username
and password at https://secure-login.example.com within 48 hours
to retain access.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Contains a link to a credential-collecting page`

**Why:** The link points to `secure-login.example.com` — a fake login page designed to steal credentials. The sender domain `service-update.com` is not a real IT helpdesk domain. The 48-hour deadline adds artificial urgency to pressure the victim.

---

## Level 5 — Urgency and Scare Tactics
```
From:    Security Alerts <alerts@bank.example.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: IMMEDIATE ACTION REQUIRED: Account suspension notice

Dear user, your account will be permanently suspended within 24 hours
unless you verify your identity. Please follow the link here to verify
now; failure to act will result in account closure.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Uses urgent scare language to force action`

**Why:** "IMMEDIATE ACTION REQUIRED", "permanently suspended within 24 hours", and "failure to act will result in account closure" are all fear-based pressure tactics. The generic greeting "Dear user" and the fake domain `bank.example.com` confirm this is phishing.

---

## Level 6 — Legitimate Internal Communication
```
From:    Benefits Team <benefits@tryhackme.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Open enrollment information and resources

Hello Peter, open enrollment for benefits starts next month. We've
attached guides and a FAQ page link to help you choose the right plans.
No action required now — this is to help you prepare.
```

**Answer:** ✅ THIS IS NOT PHISHING

**Why:** Sender domain is the legitimate `tryhackme.com`. The email is addressed by name, contains no urgent threats, requests no credentials or sensitive information, and explicitly states "No action required."

---

## Level 7 — Gift Card Scam (Compromised Account)
```
From:    Carlos Mendes <carlos.mendes@partner.example.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Quick favor — can you buy gift cards?

Hey Pete, hope you're well. I'm swamped with back-to-back calls —
can you do me a quick favor? Could you buy $500 in gift cards for
an urgent client need and send me the codes by email?
I'll reimburse you when I'm free.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Unusual request from a normally legitimate contact (compromised account)`

**Why:** Gift card scams are a classic social engineering attack. Asking someone to buy gift cards and send codes via email is untraceable and irreversible. The sender domain `partner.example.com` is not a real company domain.

---

## Level 8 — Fake Payment Invoice
```
From:    Billing <billing@trustedvendor.co>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Overdue Invoice — Pay Immediately

Hello, your account shows an overdue invoice. Click
https://paypel.trustedvendor-example.com/pay/12345
to make a payment.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Payment link points to a suspicious domain`

**Why:** The payment URL contains `paypel` — a deliberate misspelling of "PayPal" — and directs to `trustedvendor-example.com`, a fake domain. This is a classic typosquatting technique to trick victims into entering payment details on a fraudulent site.

---

## Level 9 — Password-Protected Malware ZIP
```
From:    Invoice Team <invoices@vendor-example.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Invoice_9392.zip (password: 1234)

Attached is your invoice for last month's services. Please download
the attached Invoice_9392.zip, extract the enclosed Word document
and enable macros to view the invoice properly.
```

**Answer:** 🚨 THIS IS PHISHING

**Reason:** `Contains an attachment and asks to enable macros`

**Why:** A password-protected ZIP bypasses antivirus scanning since security tools cannot inspect its contents. Once extracted, the Word document asks to enable macros — a classic malware execution chain. The sender domain `vendor-example.com` is also not legitimate.

---

## Level 10 — Legitimate IT Maintenance Notice
```
From:    IT Notices <notices@tryhackme.com>
To:      Peter Smith <peter.smith@tryhackme.com>
Subject: Planned maintenance this weekend

Hi Peter, a reminder that we will have planned infrastructure
maintenance on Saturday between 01:00 and 04:00 UTC. Services may
be intermittently unavailable. Please save your work and report
any unexpected behaviour after the window.
```

**Answer:** ✅ THIS IS NOT PHISHING

**Why:** Sender domain is the legitimate `tryhackme.com`. Addressed by name, no suspicious links or attachments, no credential requests, no urgency or threats. This is a routine informational notice.

---

## All Answers Summary

| Level | Email Type | Answer | Reason |
|-------|-----------|--------|--------|
| 1 | Fake refund offer | 🚨 PHISHING | Requests sensitive banking details |
| 2 | CEO wire transfer fraud | 🚨 PHISHING | Impersonates executive, requests wire transfer |
| 3 | Malicious HR attachment | 🚨 PHISHING | Asks to enable macros in attachment |
| 4 | Fake IT login page | 🚨 PHISHING | Link to credential-collecting page |
| 5 | Bank account suspension | 🚨 PHISHING | Urgent scare language to force action |
| 6 | Benefits enrollment | ✅ NOT PHISHING | Legitimate domain, no requests |
| 7 | Gift card scam | 🚨 PHISHING | Unusual request, compromised account |
| 8 | Fake invoice payment | 🚨 PHISHING | Payment link points to suspicious domain |
| 9 | Password-protected ZIP | 🚨 PHISHING | Attachment asks to enable macros |
| 10 | IT maintenance notice | ✅ NOT PHISHING | Legitimate domain, routine notice |

---

## Flag
```
THM{i_phish_you_not}
```

> Lives remaining: ❤️❤️❤️ (3/3) — Total time: 6m 31s

---

## Attack Chain Summary
```
Start VM → access TryPhishMe game via browser
        ↓
Level 1–5: Identify phishing indicators
 (fake domains, banking requests, macros, fake links, scare tactics)
        ↓
Level 6: Identify legitimate email
 (real domain, no threats, no requests)
        ↓
Level 7–9: Identify advanced phishing
 (gift card scam, typosquatted URL, password-protected malware ZIP)
        ↓
Level 10: Identify legitimate IT notice
 (real domain, routine maintenance, no red flags)
        ↓
Complete all 10 levels → THM{i_phish_you_not}
```

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Browser | Access TryPhishMe training game |
| Eyes 👀 | Read sender domains and email content carefully |

---

## Key Takeaways

1. **Always check the sender domain** — one character difference (e.g. `tryhackme-support.com` vs `tryhackme.com`) reveals a fake
2. **Macros in attachments = malware** — no legitimate company sends documents requiring macros to be enabled
3. **Urgency is a manipulation tactic** — "act within 24 hours or lose access" is designed to bypass rational thinking
4. **Gift card requests are always scams** — no real business pays for anything with emailed gift card codes
5. **Password-protected ZIPs bypass antivirus** — a deliberate technique to smuggle malware past security tools
6. **Typosquatting is subtle** — `paypel` vs `paypal`, always read URLs character by character
7. **Legitimate emails don't ask for credentials** — real IT departments will never ask you to re-enter passwords via an emailed link
8. **Not everything is phishing** — knowing what a legitimate email looks like is just as important as spotting the bad ones
