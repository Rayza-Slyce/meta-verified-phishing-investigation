# Meta Verified Phishing Kit Analysis: Real-Time 2FA Interception & Account Takeover

## Introduction

This investigation began from a suspicious Instagram DM offering a “Meta Verified” badge. What initially looked like a fairly standard phishing attempt quickly revealed itself to be a convincing and capable phishing kit, designed not just to collect credentials, but to capture full account access including 2FA.

My goal was to follow the full attack chain, understand how the data was being handled, and determine whether this was a simple phishing page or a real account takeover mechanism.

---

## Executive Summary

This phishing campaign used a multi-stage flow designed to build trust, collect user data, and ultimately intercept login credentials and two-factor authentication codes.

Through controlled testing using a burner account, virtual machine, and VPN, I observed:

- Personal data collection via a fake Meta form
- Credential harvesting via a fake Facebook login prompt
- Real 2FA codes being triggered from Facebook
- Encrypted data exfiltration via `/api/send-request`
- Victim tracking via a third-party geolocation API

The behaviour observed demonstrates a **real-time account takeover attack**, rather than a basic credential harvesting page.

---

## Scope & Ethics

- Testing performed using a burner Facebook account
- No real credentials were used
- All activity conducted inside a virtual machine
- VPN used throughout to avoid exposing my real IP/location
- No attempt made to access unauthorised systems

The objective was purely to understand the attack and report it responsibly.

---

## Initial Observation

The investigation started with an Instagram DM containing:

- A Meta-branded message
- A PDF attachment
- A shortened link:

```
https://rebrand.ly/tick-new
```

At first glance, this is a familiar phishing pattern. However, the inclusion of a PDF and the overall presentation felt slightly more polished than typical low-effort scams.

That made me curious enough to dig deeper.

**Evidence:**

![Initial DM](images/01_meta_bluetick_insta_dm.png)

![PDF Lure](images/02_meta_pdf.png)

---

## Redirect Chain & First Impressions

Clicking the link triggered a staged flow:

1. A Cloudflare-style “Verifying…” page
2. A reCAPTCHA challenge
3. Redirect to a hosted page on Vercel

```
https://verifytickcheck.vercel.app
```

At this point, things became more interesting.

The use of:
- Cloudflare-style verification
- reCAPTCHA
- a clean hosted frontend

…suggested this wasn’t a basic phishing page. It was designed to feel legitimate and slow the user down just enough to build trust.

**Evidence:**

![Cloudflare Verification](images/03_meta_cloudfare_verification.png)

![reCAPTCHA Stage](images/04_meta_reCaptcha.png)

![Landing Page](images/05_meta_landing_page.png)

---

## Suspicious Behaviour at reCAPTCHA Stage

While stepping through this process with Burp Suite running, I noticed something important:

Triggering the reCAPTCHA resulted in a network request being sent.

That stood out.

A normal CAPTCHA should validate interaction, not immediately generate outbound requests containing data.

This suggested the page may already be tracking or preparing to capture information before any meaningful input.

**Evidence:**

![reCAPTCHA Tracking](images/07_meta_fake_reCaptcha_triggers_tracking_request.png)

---

## Data Collection Form

After passing the verification steps, the page presented a Meta-branded form requesting:

- Name
- Email
- Business email
- Phone number
- Date of birth

At this stage, the intent became clearer.

This wasn’t just about credentials, it was collecting a broader profile of the victim.

That kind of data can be used for:
- account recovery bypass attempts
- identity profiling
- improving success of further attacks

**Evidence:**

![Form Capture](images/09_meta_form.png)

---

## Credential Harvesting

After submitting the form, I was presented with a Facebook-style password prompt.

Here’s where things got interesting.

I entered a completely incorrect password (“gibberish”) — and it was rejected.

I entered the exact same password again — and it was accepted.

That told me everything I needed to know.

There was no real authentication happening.

The page was simply collecting input.

**Evidence:**

![Password Prompt](images/10_meta_fb_password_request.png)

---

## Network Analysis (Key Turning Point)

At this stage, I shifted fully into Burp Suite to understand what was happening behind the scenes.

Every interaction triggered a POST request:

```
POST /api/send-request
Host: verifytickcheck.vercel.app
```

Each request contained a single parameter:

```
"data": "U2FsdGVkX1..."
```

This was the key moment in the investigation.

Instead of sending structured form data, everything was being packaged into a single encoded blob.

That strongly suggested:
- client-side processing
- encryption before transmission

**Evidence:**

![Captured POST Request](images/11_meta_api_send_request._after_password_entry.png)

---

## Encrypted Data Observation

Decoding the captured data revealed:

```
Salted__...
```

This indicates that the data is encrypted (likely AES via a library such as CryptoJS).

At this point, I didn’t attempt full decryption, as that wasn’t necessary to understand intent. Relevant JavaScript files were preserved for potential follow-up analysis to further understand how the data is being encrypted and sent.

The important takeaway was:

> User input is being encrypted and exfiltrated off the page

That confirms deliberate data handling, not accidental logging or debugging behaviour.

**Evidence:**

![Encoded Data](images/14_meta_base64_salted.png)

---

## Victim Tracking

Another request stood out:

```
GET /json
Host: apip.cc
```

This returned:

- IP address
- Country
- Region
- City
- ISP

Because I was using a VPN, the location resolved to the VPN endpoint rather than my real location.

This confirmed that the page is actively fingerprinting visitors.

**Evidence:**

![Geolocation Tracking](images/08_meta_geolocation.png)

---

## 2FA Interception

After submitting credentials, I was prompted to enter a 2FA code.

Shortly after, a **real Facebook 2FA code** was sent to the associated email account.

This was a critical moment.

It confirmed that:
- The attacker was attempting a real login
- The phishing page was acting as a relay

**Evidence:**

![2FA Prompt](images/12_meta_2fa_code_request.png)

![Real Facebook Code](images/15_meta_real_code_from_fb.png)

---

## Confirming the Attack Flow

Entering a code (even an incorrect one) triggered another POST request:

```
POST /api/send-request
```

At this point, the full attack flow became clear:

1. Victim enters credentials
2. Attacker attempts login
3. Facebook sends real 2FA code
4. Victim enters code into phishing page
5. Code is sent to attacker

This is not theoretical — it is a functioning account takeover process.

**Evidence:**

![2FA POST Request](images/13_meta_api_send_request_after_code_entry.png)

---

## Anti-Analysis Behaviour

While attempting to dig deeper using browser developer tools, I encountered:

- Forced redirects
- DevTools being blocked or disrupted

This suggests the phishing kit includes anti-analysis measures to prevent inspection of its underlying logic.

That aligns with the overall quality of the kit — this is not a basic setup.

---

## Indicators of Compromise (IOCs)

**Domains:**
- rebrand.ly/tick-new
- verifytickcheck.vercel.app/required
- apip.cc (legitimate geolocation API used for victim tracking)

**Endpoints:**
- /api/send-request
- /json

**Techniques Observed:**
- Credential harvesting
- 2FA interception
- Client-side encryption
- Victim fingerprinting
- Anti-analysis protections

---

## Infrastructure Analysis (Passive Intelligence)

I performed passive infrastructure analysis using urlscan.io to understand how the phishing kit was hosted and supported externally.

Key observations:

- The domain `verifytickcheck.vercel.app` resolved to infrastructure associated with **Amazon (AS16509)**
- Additional communication was observed with an IP linked to **Hetzner (AS24940)**, a cloud hosting provider. This suggests the phishing kit may be using separate backend infrastructure to process or store exfiltrated data.
- The scan showed **2 IPs across 2 countries**, indicating distributed backend infrastructure
- This was the **first recorded scan of the domain**, suggesting newly deployed or low-visibility infrastructure

These findings support the earlier network analysis, reinforcing that the phishing kit was not a simple static page but part of an active backend system capable of handling and processing victim data.

**Evidence:**

![urlscan Summary](images/19_urlscan_summary.png)

![urlscan Infrastructure](images/20_urlscan_infrastructure.png)

---

## Outcome

Abuse reports were submitted to:

- Rebrandly (link distribution)
- Vercel (hosting provider)
- URLScan.io (public threat visibility)
- Netcraft, Google Safe Browsing, Microsoft (to support wider detection and blocking.)

Following responsible disclosure, the primary phishing infrastructure was classified as malicious by Netcraft. The associated delivery link (Rebrandly) is now unavailable, Google Chrome presents a malicious site warning, and the Vercel-hosted deployment is no longer accessible.

This confirms full takedown of this campaign. 

![Threat Intel Classification](images/21_report_outcome.png)

![Delivery Link Unavailable](images/22_takedown_confirmed.png)

Whilst this was a satisfying result, this phishing kit will likely be reused across multiple instances. Going forward, I will remain attentive to similar deployments by monitoring for consistent behavioural indicators such as API endpoints, encryption patterns, and hosting infrastructure identified during this investigation.  

---

## Detection & Future Monitoring

Given the likelihood of this phishing kit being reused, several behavioural indicators were identified that can support detection of future instances.

Key indicators include:

- `/api/send-request` endpoint used for data exfiltration  
- Encrypted payloads beginning with `U2FsdGVkX1` (CryptoJS salted format)  
- Use of `apip.cc/json` for IP geolocation  
- Hosting on `*.vercel.app` domains  

These indicators can be used to proactively search for similar deployments. Example queries include:

- "api/send-request"  
- "U2FsdGVkX1"  
- "apip.cc/json"  
- site:vercel.app "Meta Verified"  

Monitoring platforms such as URLScan.io can be used to identify potential matches and investigate new instances of this phishing kit.

## Lessons Learned

This investigation reinforced a few key points:

- Watching network traffic is often more valuable than analysing page content
- Encryption in client-side traffic is a strong indicator of intentional data handling
- Modern phishing kits can replicate legitimate workflows surprisingly well
- Multi-stage flows (verification → form → login → 2FA) are increasingly common
- Controlled environments (VM + VPN) are essential when analysing live threats

---

## Final Thoughts

What started as a fairly typical phishing message turned out to be a well-structured attack chain capable of full account takeover.

The combination of:
- realistic UI
- staged interaction
- encrypted data handling
- real-time 2FA interception

…shows a level of effort that goes beyond basic phishing kits.

All findings were derived from observable behaviour and captured traffic, following a practical, investigation-led approach.
