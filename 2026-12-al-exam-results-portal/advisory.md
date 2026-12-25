# G.C.E. (A/L) 2026 Results Portal: Automated Enumeration & Unencrypted PII Exposure

- **Reporter:** Sithija Ranudh Kuruwitaarachchi
- **Status:** Mitigated (CAPTCHA added on 2026-12-24; no formal reply received as of 2026-12-25)
- **Severity:** High (Automated Enumeration / PII Exposure)
- **Relevant Standards:** CWE-307 (Improper Restriction of Excessive Authentication Attempts), CWE-799 (Improper Control of Interaction Frequency), CWE-319 (Cleartext Transmission of Sensitive Information)
- **Affected Scope:** Legacy Sri Lankan G.C.E. (A/L) 2026 examination results web form (copyright © 2014)

## Summary
A legacy Sri Lankan government examination results portal allowed querying student results using only a single 7-digit numerical index/admission number. Unlike the primary results portal, this legacy endpoint lacked any CAPTCHA or bot-protection challenge, did not enforce visible rate limiting, and was served over plain HTTP instead of HTTPS.

## Potential Impact
Because 7-digit index numbers follow a predictable numerical format, the absence of anti-automation controls allowed automated queries to enumerate records in bulk. This exposed personally identifiable information (PII)—including full legal names and G.C.E. (A/L) 2026 results—for up to 293,774 candidates (226,981 school and 66,793 private candidates). Additionally, serving the form over unencrypted HTTP exposed queries and results in transit.

## Timeline
- **December 21, 2026:** Vulnerability identified via passive observation of the legacy form behavior.
- **December 22, 2026:** Confidential report submitted to **Sri Lanka CERT** under Application Security (*Web/Application Vulnerability Report – Gov*), and email notification sent to the relevant authority.
- **December 22, 2026:** Affected legacy portal taken offline completely.
- **December 24, 2026 (Afternoon):** Portal restored online with **CAPTCHA verification** implemented.
- **December 25, 2026:** No formal acknowledgment or reply received from the relevant authorities.

## Recommended Mitigations
1. **Bot Protection:** Implement CAPTCHA/challenge-response verification on all result-lookup forms *(implemented Dec 24, 2026)*.
2. **Rate Limiting:** Enforce per-IP and session-based rate limits to prevent rapid sequential queries.
3. **Transport Encryption:** Enforce HTTPS with HSTS and redirect all HTTP traffic automatically.
4. **Secondary Identifier (Optional):** Require an additional verification detail (such as NIC number or date of birth) before displaying full legal names and exam results.

## Disclosure Note
This write-up is published strictly for educational and portfolio purposes. No automated scraping code, exploit tools, internal ticket numbers, or student records are included.
