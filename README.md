```markdown
# OWASP Juice Shop — ZAP Scan Evidence

This repository contains a small hands-on lab showing how to run OWASP Juice Shop (an intentionally vulnerable web application) and OWASP ZAP (a proxy & scanner) to learn basic web security testing. The repo contains scan artifacts and a documented finding used for learning / portfolio purposes.

IMPORTANT: This repository contains only learning artifacts for a local lab. Do NOT run automated scans against third-party websites — only scan systems you own or have permission to test.

Status
- Date: 2025-11-06
- Primary finding documented: Content-Security-Policy (CSP) header not set
- Evidence captured: ZAP report, screenshot of alert, saved HTTP request/response, server logs

Prerequisites
- Docker & Docker Compose installed
- OWASP ZAP Desktop (installed on your host) — used to capture HTTP requests/responses
- Git (for cloning this repo)

Quick start (reproduce locally)
1. Clone the repo:
   git clone https://github.com/Arashi20/OWASP_Juice_Shop_ZAP_Training.git
   cd OWASP_Juice_Shop_ZAP_Training

2. Start the lab:
   docker compose up -d

3. Launch OWASP ZAP Desktop and use Quick Start → Launch Browser → target: http://localhost:3000  
   (Alternatively use Firefox with proxy settings pointing to ZAP, or launch Chrome with the proxy flag.)

4. Browse the Juice Shop to allow ZAP to capture traffic. Run Quick Start → Automated Scan → Attack to reproduce the scan used to generate the attached report.

What’s in this repository
- FINDING-CSP.md — documented finding, reproduction steps and remediation (primary artifact)
- reports/zap-report.pdf — the full ZAP report (automated scan)
- evidence/request-1177-csp.txt — saved raw HTTP request & response used as proof (open and inspect Response headers)
- evidence/logs-1177-full.txt — supporting server logs captured from container
- screenshots/zap-alert-row-1177.png — screenshot showing the ZAP alert and History entry

How to verify the CSP finding
- Open `evidence/request-1177-csp.txt` in VS Code.
- Scroll to the response headers section and confirm there is no `Content-Security-Policy` header listed.
- Optionally open `reports/zap-report.pdf` and navigate to the “Content Security Policy (CSP) Header Not Set” alert for ZAP’s automated evidence.

Suggested improvements (future work)
- Reproduce logs with live streaming to produce a tight request/response ↔ server log correlation snippet (currently saved as full logs).
- Add automatic sanitization script for evidence files.
- Add a small GitHub Actions workflow that validates repo layout or runs a basic linter.

```