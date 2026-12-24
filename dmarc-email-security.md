# DMARC & SPF Email Anti-Spoofing Hardening Guide

**Prepared by Vanguardis Vault Security Research Team**

## Why This Matters
Without a strict **DMARC (`Domain-based Message Authentication, Reporting, and Conformance`)** policy, attackers can send fraudulent emails pretending to be your CEO, finance team, or domain (`@yourdomain.com`)—leading to Business Email Compromise (BEC), phishing losses, and damaged domain deliverability.

---

## Step 1: Audit Your Existing DNS Records
Check your domain's TXT records for:
1. **SPF (`v=spf1 ...`)**: Lists authorized mail servers allowed to send email on your behalf.
2. **DKIM (`selector._domainkey`)**: Cryptographically signs outgoing emails so recipients know they were not altered.
3. **DMARC (`_https://yourdomain.com`)**: Instructs receiving mail servers (Google Workspace, Microsoft 365) what to do when SPF or DKIM fails.

---

## Step 2: Safe Rollout DNS Records

### 1. Start in Monitoring Mode (`p=none`) — Zero Impact on Email Delivery
Add a **TXT** record at your DNS provider (Cloudflare, Namecheap, GoDaddy, Route53):
* **Host / Name:** `_dmarc`
* **Type:** `TXT`
* **Value:**
  ```text
  v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com; fo=1
  ```

### 2. Move to Quarantine (`p=quarantine`) After 7–14 Days
Once reports confirm all legitimate tools (Google Workspace, Microsoft 365, CRM, newsletter tools) pass SPF/DKIM:
* **Value:**
  ```text
  v=DMARC1; p=quarantine; pct=100; rua=mailto:dmarc-reports@yourdomain.com; adkim=r; aspf=r
  ```

### 3. Enforce Full Protection (`p=reject`)
Blocks spoofed emails completely before they ever reach an inbox:
* **Value:**
  ```text
  v=DMARC1; p=reject; pct=100; rua=mailto:dmarc-reports@yourdomain.com; adkim=s; aspf=s
  ```

---

## Need a Manual Domain & Web Perimeter Audit?
Contact **Vanguardis Vault** for a full, non-intrusive web application and email attack surface review.
