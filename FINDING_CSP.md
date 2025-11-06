# Finding: Content Security Policy (CSP) Header Not Set

Severity: Medium  
Source: ZAP automated scan (report: `reports/zap-report.pdf`)

Summary
- OWASP ZAP reported that the Content-Security-Policy header is not present on responses from `http://localhost:3000`. Without CSP, the application is more exposed to cross-site scripting (XSS) and content-injection attacks.

Evidence (local files)
- Full ZAP report (PDF): `reports/zap-report.pdf`  
- Screenshot showing the alert + history row: `screenshots/zap-alert-row-1177.png`  
- Saved HTTP request & response (raw): `evidence/request-1177-csp.txt`  
- Server logs capture (full): `evidence/logs-1177-full.txt`

Observed behaviour
- The saved response in `evidence/request-1177-csp.txt` does not include a `Content-Security-Policy` header (verify by opening the saved response headers).
- Server logs show how the app processed scanner requests (example messages include file upload verification errors and authorization checks), saved in `evidence/logs-1177-full.txt`.

Reproduction steps (exact)
1. Start the lab:
   - `docker compose up -d`
2. Launch OWASP ZAP Desktop → Quick Start → Launch Browser (target `http://localhost:3000`)
3. Browse the app so ZAP records traffic, then run Quick Start → Automated Scan → Attack
4. In ZAP → Alerts → click "Content Security Policy (CSP) Header Not Set"
5. In the Alert detail click the evidence link (or open History and find the matching request by timestamp)
6. Save the request/response: History → right‑click → Save Message → `evidence/request-<ID>-csp.txt`
7. Save server logs (example):
   - `docker logs --tail 500 <container-id> > evidence/logs-1177-full.txt`  
   - (Or stream while reproducing for tighter correlation — see next steps)

Suggested remediation
- Add an appropriate Content-Security-Policy header. Example starter policy:
  - `Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.example.com; object-src 'none'; frame-ancestors 'none';`
- Deploy in report-only mode (`Content-Security-Policy-Report-Only`) initially while tuning.
- Also add other security headers: `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and a frame policy (`X-Frame-Options: DENY` or CSP `frame-ancestors`).
- Avoid exposing stack traces in production responses; handle exceptions gracefully.

Notes & limitations
- Juice Shop is intentionally insecure for learning; some findings are expected.
- ZAP’s report demonstrates the missing header; server logs are supporting evidence showing how the app handled scanner traffic.
- If you want stronger log correlation, reproduce the request while streaming logs (instructions below).