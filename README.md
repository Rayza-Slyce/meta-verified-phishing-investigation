# Meta Verified Phishing Campaign Investigation

## Executive Summary

This investigation analysed a phishing campaign impersonating Meta’s “Verified Badge” process, delivered via a shortened Rebrandly link and hosted on Vercel infrastructure.

The campaign used a structured multi-stage flow to:

- Build trust using Meta branding and a PDF document  
- Introduce friction via verification steps (Cloudflare-style check and reCAPTCHA)  
- Harvest credentials via a fake login prompt  
- Capture 2FA codes in real time  

Network traffic confirmed that user data was encrypted client-side and transmitted to an attacker-controlled endpoint via `/api/send-request`.

This represents an active account takeover mechanism rather than a simple phishing page.

---

## Scope & Ethics

- All testing conducted using a controlled burner accounts (Facebook, Gmail)  
- Testing performed within a virtual machine environment  
- VPN used during interaction to avoid exposing real IP/location  
- No real credentials were used  
- No attempt made to access unauthorised systems  
- Objective was to analyse attacker behaviour and report abuse responsibly  

---

## Initial Observation

The investigation began with an Instagram DM containing:

- A Meta-themed verification message  
- A PDF attachment titled “Blue Tick Verification Notification”  
- A shortened link:

```
https://rebrand.ly/tick-new
```

**Evidence:**

![Initial DM](images/01_meta_bluetick_insta_dm.png)

![PDF Lure](images/02_meta_pdf.png)

---

## Redirect Chain & Landing Flow

Clicking the link triggered the following sequence:

1. Cloudflare-style “Verifying…” page  
2. reCAPTCHA challenge  
3. Redirect to:
```
https://verifytickcheck.vercel.app
```

**Evidence:**

![Cloudflare Verification](images/03_meta_cloudfare_verification.png)

![reCAPTCHA Stage](images/04_meta_reCaptcha.png)

![Landing Page](images/05_meta_landing_page.png)

### Key Observation

Although visually convincing, the reCAPTCHA stage did not behave like a standard verification mechanism. Later network activity suggests it functions as a gating or tracking step rather than genuine bot protection.

---

## Application Form (Data Collection Stage 1)

The landing page presented a Meta-branded form requesting:

- Full name  
- Email  
- Business email  
- Phone number  
- Date of birth  
- Additional notes  

**Evidence:**

![Form Capture](images/09_meta_form.png)

---

## Credential Harvesting (Stage 2)

After submitting the form, a Facebook-style password prompt appeared.

### Key Finding

- An incorrect password (“gibberish”) was accepted after repeated entry  
- No validation appeared to occur  

This indicates:

> The page is collecting input rather than authenticating credentials  

**Evidence:**

![Password Prompt](images/10_meta_fb_password_request.png)

---

## Network Analysis (Core Evidence)

Using Burp Suite, POST requests were observed immediately after form and password submission:

```
POST /api/send-request
Host: verifytickcheck.vercel.app
```

Each request contained:

```
"data": "U2FsdGVkX1..."
```

**Evidence:**

![Captured POST Request](images/11_meta_api_send_request_after_password_entry.png)

---

## Data Handling Observation

- The captured data is Base64 encoded  
- Decoding reveals:
```
Salted__...
```

This strongly indicates encrypted data, likely using AES-based methods.

**Evidence:**

![Encoded Data](images/14_meta_base64_salted.png)

---

## Victim Tracking Behaviour

A request was observed to:

```
GET /json
Host: apip.cc
```

This returned:

- IP address  
- Geographic location  
- ISP details  

### VPN-Controlled Observation

During testing, a VPN was used, resulting in the location resolving to the United States rather than my real location.

**Evidence:**

![Geolocation Tracking](images/08_meta_geolocation.png)

---

## 2FA Interception (Stage 3)

After entering a password:

- A legitimate Facebook 2FA code was sent  
- The phishing page prompted the user to enter the code  

**Evidence:**

![2FA Prompt](images/12_meta_2fa_code_request.png)

![Real Facebook Code](images/15_meta_real_code_from_fb.png)

---

## Network Confirmation of 2FA Capture

Entering a code triggered another request:

```
POST /api/send-request
```

**Evidence:**

![2FA POST Request](images/13_meta_api_send_request_after_code_entry.png)

---

## Critical Conclusion

This confirms a real-time account takeover attack:

1. Victim enters credentials  
2. Attacker attempts login  
3. Facebook sends legitimate 2FA code  
4. Victim enters code into phishing page  
5. Code is forwarded to attacker  

---

## Anti-Analysis Behaviour

During further testing:

- Accessing browser developer tools caused forced redirects or session disruption  
- Behaviour consistent with DevTools detection scripts  

### Interpretation

This indicates deliberate anti-analysis measures embedded within the phishing kit.

---

## Indicators of Compromise (IOCs)

**Domains:**
- rebrand.ly  
- verifytickcheck.vercel.app  
- apip.cc  

**Endpoints:**
- /api/send-request  
- /json  

**Techniques:**
- Credential harvesting  
- 2FA interception  
- Client-side encryption  
- Victim fingerprinting  
- Anti-analysis protections  

---

## Outcome

Abuse reports were submitted to:

- Rebrandly (malicious link distribution)  
- Vercel (phishing hosting infrastructure)  

---

## Lessons Learned

- Monitoring network requests provides the clearest evidence of malicious behaviour  
- Encryption does not hide intent — it highlights it  
- Multi-stage phishing flows often combine trust-building, friction, and urgency  
- Modern phishing kits may include:
  - encryption  
  - victim tracking  
  - anti-analysis measures  
- Controlled environments (e.g. VPN usage) are important when investigating live threats  

---

## Final Thoughts

This investigation revealed a structured and capable phishing kit designed to:

- convincingly impersonate legitimate services  
- harvest credentials and 2FA codes  
- evade basic analysis techniques  

All conclusions were derived from observable behaviour and captured network traffic, reflecting a practical, evidence-led investigative approach.
