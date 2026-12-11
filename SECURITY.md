# Security Policy

**SAFRA Innovations Pvt Ltd** treats the security and integrity of **SAFRA SpeedTest Pro** (`safra-speedtest-pro`) with the highest priority. We appreciate the efforts of security researchers and the open-source community in helping us identify and remediate vulnerabilities responsibly.

---

## Supported Versions

Security patches and backported fixes are actively maintained for the following release branches:

| Version | Status | Support Level |
| ------- | ------------------ | ---------------------------------------------- |
| 5.1.x   | :white_check_mark: | Active support (security & critical bug fixes) |
| 5.0.x   | :x:                | End of life — upgrade to `5.1.x`               |
| 4.0.x   | :white_check_mark: | Security fixes only (LTS)                      |
| < 4.0   | :x:                | Unsupported                                    |

---

## Scope & Attack Surface

### In Scope
* Core application source code, scripts, and configuration templates within `Rashidmhmd373/safra-speedtest-pro`.
* Authentication, session handling, input sanitization, and API/endpoint request validation.
* Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), Remote Code Execution (RCE), SQL/NoSQL injection, and privilege escalation flaws.
* Sensitive data exposure or insecure cryptographic implementations.

### Out of Scope
* Denial of Service (DoS / DDoS) or volumetric bandwidth exhaustion against speed-test endpoints.
* Automated vulnerability scanner outputs without a verified proof of concept (PoC).
* Social engineering, phishing, or physical attacks against SAFRA Innovations personnel or infrastructure.
* Issues present solely in unsupported versions (`< 4.0` or `5.0.x`) or unpatched third-party environments.

---

## Reporting a Vulnerability

**Do not disclose security vulnerabilities via public GitHub issues, pull requests, or discussions.**

Please submit all vulnerability reports privately through one of the official channels below, addressed to **Rashid Mahmood (SAFRA Innovations Pvt Ltd)**:

* **GitHub Private Vulnerability Reporting:** Use the **Report a vulnerability** button under the repository's **Security** tab (recommended).
* **Official Portal:** https://safrainnovations.com
* **Direct Security Contact (Phone / WhatsApp):** +923003960234

### Required Report Details
To help us triage and reproduce the issue rapidly, please include:
1. **Vulnerability Classification:** (e.g., XSS, SSRF, Authentication Bypass, IDOR) and affected component/file path.
2. **Affected Version(s):** Specific release tag or commit hash.
3. **Reproduction Steps:** Clear, step-by-step instructions or a minimal Proof of Concept (PoC) script/payload.
4. **Impact Assessment:** Potential security impact and exploitation prerequisites.
5. **Suggested Remediation:** Optional patch or mitigation recommendations.

---

## Response & Remediation SLA

We evaluate severity using the **CVSS v3.1** standard and adhere to the following target response timelines:

| Severity (CVSS v3.1) | Initial Acknowledgment | Triage & Confirmation | Target Patch Release |
| -------------------- | ---------------------- | --------------------- | -------------------- |
| **Critical (9.0–10.0)** | Within 24 hours     | Within 48 hours       | 3–7 business days    |
| **High (7.0–8.9)**      | Within 48 hours     | Within 3 business days| 7–14 business days   |
| **Medium (4.0–6.9)**    | Within 48 hours     | Within 5 business days| Next scheduled minor release |
| **Low (0.1–3.9)**       | Within 72 hours     | Within 7 business days| Future maintenance release |

Progress updates will be communicated at least once every **7 days** until resolution.

---

## Coordinated Disclosure & Safe Harbor

* **Coordinated Disclosure:** We request that reporters observe a **90-day coordinated disclosure window** (or until an official patch is published, whichever comes first) before sharing details publicly. Credit will be attributed in the release notes unless anonymity is requested.
* **Safe Harbor:** SAFRA Innovations Pvt Ltd will not pursue legal action against researchers who conduct good-faith security testing in compliance with this policy, avoid accessing or modifying user data beyond what is strictly necessary to demonstrate the vulnerability, and refrain from disrupting service availability.
