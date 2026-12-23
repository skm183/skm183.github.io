---
title: "The HC Files"
date: "23-12-2026"
excerpt: "Hacking IITK's health portal"
category: "CYBERSEC"
readTime: "8 min"
---

> **TL;DR** No passwords, no bruteforce, just the victim's roll number to takeover their HCPS account. Add the recent institute-wide health checkup dump of about 8k students, cross-user IDORs on medical booklets, and HC staff, practitioners' PII to put a cherry on top. Everything is now patched and verified in production.

If you're reading from IITK, you probably remember the recent health checkup conducted across all the batches. But only a few know about the new health portal, **HCPS**, which was launched shortly after. One of our coordinators suggested me to have a look at it, like from a security perspective. So one night I started poking around and soon I found a way to log into literally anyone's account.

---

# Mass Account Takeover

So when the new portal was out, it had a convenient login flow. Just log into the OA portal using your regular credentials and click a button to directly get into the HCPS portal. No new passwords to remember.

Now the OA and HCPS are running on different servers, so how do they communicate this information? Well there's a hidden HTML form on the OA which your browser automatically submits to HCPS portal on your behalf:
```html
<form id='hiddenForm' action='https://hcpsapi.iitk.ac.in:8180/hcapi/redirect' method='post'>
  <input type='hidden' name='x_key' value='<64-hex-static-secret>'>
  <input type='hidden' name='master_key' value='250630'>
  <input type='hidden' name='ip_key' value='172.31.1.20'>
</form>
```
The HCPS server takes those three fields and hands back a one-time `auth_token`, which it immediately exchanges for a full login session.

Let's look at those three fields:
* `x_key` was a static 64-character secret, which was also sitting right inside the public frontend JavaScript bundle.
* `ip_key` was a hardcoded internal IP address. I don't really get the point of passing the client's IP as a form field when the server could just read the actual source IP of the connection. Either way, it wasn't even being used, even empty `ip_key=` worked, so it looks like an IP check they wanted to build but left unfinished.
* `master_key`, though sounds like some high-security cryptographic key, was literally just my roll number in plaintext.

Anyway so key takeaway is that **only the roll number as the master key identifies you**. There was no cryptographic signature, no timestamp, and no link back to an active OA session. So... what if I just changed the roll number?

There's a command line utility called `cURL` which lets you send raw HTTP requests without a browser, it's every developer's and hacker's favourite tool.
With my roommate's explicit consent, I entered his roll number and sent the request:
```bash
curl -I 'https://hcpsapi.iitk.ac.in:8180/api/hcapi/redirect?x_key=<STATIC_X_KEY>&master_key=250633&ip_key='
```
Due to the form's design, as mentioned above, the HCPS server had no way to distinguish my raw `cURL` request apart from a legitimate browser redirect coming from OA.

So it had to work, and it worked. 

It gave me the token,  which I exchanged for his full session tokens. Drop those tokens into a browser's `sessionStorage`, and you have the entire UI in front of you: appointments, prescriptions, reports, everything. Complete account takeover.

There were no new login alerts, making a breach practically impossible to detect. ALso no rate limits or CAPTCHAs, so a single script could have sequentially enumerated roll numbers across batches and harvested entire data in minutes.

This is why those "annoying" CAPTCHAs are important. Or 2FA OTP verification which feels like unnecessary waste of time. 2FA could have easily prevented this completely,CAPTCHA or rate limiting can stop the scripts. With none of those defenses, it's basically a massacre, nothing you could do to log the attacker out.

The only relieving thing was that **this site was only available through the IITK campus LAN**, so no outsider on the internet could have pulled this off.

*Later the dev team told me that `master_key` also accepted the employee ID or something, so even the professors' and staff accounts could have been compromised!*

# Broken Access Control

Now even if there was no account takeover, there was still a way to access another user's data. For that let's first understand the difference between often interchangeably used words: `authorization` and `authentication`
- **Authentication** only checks if you are logged in (and whether your session is valid).
- **Authorization** checks what you are allowed to touch once logged in. User A should only see User A's records, while an admin might see everyone's.


## Horizontal Privilege Escalation
So the portal checked for authentication, when I tried accessing my data without my session cookies, it correctly threw `401 unauthorized`.

So my session proved I was logged in. What happened if I stayed logged into my own account, kept my own tokens, and simply swapped my UUID for someone else's?

```bash
curl -sk -o target_booklet.pdf \
  -H "Authorization: Bearer <OWN_JWT>" \
  -H "X-Auth-Session-Id: <OWN_SESSION_ID>" \
  -H "X-Auth-Session-Key: <OWN_SESSION_KEY>" \
  'https://hcpsapi.iitk.ac.in:8180/api/patient/booklet/download/?id=<TARGET_PATIENT_UUID>'
```
It downloaded his entire health booklet PDF. (In case you didn't know, the physical health booklets are now generated digitally on the portal)

It enforced authentication but not authorization.

The backend verified **who** I was, but forgot to check **whether that booklet belonged to me**. We call this **Horizontal Privilege Escalation** (or an `IDOR`), you aren't gaining admin powers, just moving sideways into another regular user's data at the exact same privilege level. Again, with zero rate limits, nothing stopped someone from scripting bulk downloads.

## Vertical Privilege Escalation
By contrast, **Vertical Privilege Escalation** is when a normal user (here, a `patient`) accesses functionality or data meant strictly for higher-privilege roles like doctors or the HC admins.
In the frontend src, I was able to find some other API endpoints that were never shown in the student UI, and the backend forgot to lock them down for the `patient` role.

### Recent Health Checkup Bulk data
* **`GET /api/annual-exam/analytics/export/`**
One `GET` request dumped **8,192 rows** (~7.8 MB of JSON) covering the recently conducted annual health checkups across every batch on campus; health ratings, family history (diabetes, hypertension, cancer, psychiatric conditions), lifestyle flags (smoking, alcohol, daily internet use), etc.
This had a flag, `?anonymize`, by default set to true, it hid the roll numbers, but funny enough, it still contained room numbers, hall, age, gender, etc. which could easily identify one. And setting it to false gave the **8,186 unique roll numbers** anyway.

### HC Staff and Practitioners PII

* **`GET /api/practitioner/` (Authenticated):** Returned **217 staff records** with personal mobile numbers, emails (non-iitk personal gmail/yahoo addresses), DOBs, internal login `userid` values, and a `byPassMFA` flag.
* **`GET /api/searchAPI/doSearch/` (Unauthenticated):** Served 17 OPD staff records with names and contact fields to completely anonymous callers.


All of these endpoints were clearly meant for HC admins, a classic reminder that hiding a button in the frontend UI is never access control. This class is actually ranked #1 in [OWASP Top 10:2025](https://top10.owasp.org/2025/).

# Aftermath
I sent detailed proof-of-concept reports to OA, Health Compass, and the campus cybersecurity team. What followed was a round of patches, re-testing, and a few bypasses along the way. Health Compass quickly fixed the standalone IDORs, bulk export, and staff directories, while the SSO fix took longer because it required coordinating changes across both OA and Health Compass.

In production today, the old `/hcapi/redirect` route is completely dead (`410 Gone`). Clicking the OA card now generates a server-side `POST` form carrying a **32-byte single-use token**, **383 bytes of encrypted identity ciphertext**, and a **256-byte RSA signature**, instead of just roll numbers and static keys. The broken authorization checks are enforced server-side, backed by rate limiting as defense in depth.

| Event | Date |
| :--- | :--- |
| **Initial Report (Mass ATO & Patient IDORs)** | October 4, 2026 |
| **Follow-Up Report (Bulk Health Export & Staff Directories)** | October 6, 2026 |
| **Patch Verification & Bypass Report** | October 20, 2026 |
| **Escalated Pending SSO Deployment to DDIA** | November 24, 2026 |
| **Escalated to Director** | December 10, 2026 |
| **Cryptographic SSO Handoff Deployed & Verified in Prod** | December 12, 2026 |

With the growing usage of AI agents to ship code faster, we're also seeing more basic auth and logic bugs slip straight into production. Writing code is cheaper than ever, which makes understanding what you're shipping, and verifying the security boundaries, more important than ever.

None of these attacks required exotic zero-days or memory corruption, just reading the traffic the browser was already sending carefully was enough.

I thank Health Compass, OA, cybersecurity team and campus administration for fixing these issues. And of course my roommate for giving the consent to use his account for cross-user tests.

No other accounts were touched, all the data acquired during the testing was immediately deleted after reporting.

Stay alert, stay ethical and happy hacking.