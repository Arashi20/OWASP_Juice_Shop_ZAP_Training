# OWASP Juice Shop + ZAP — quick local lab

A small hands-on project to run OWASP Juice Shop (an intentionally vulnerable web app) and OWASP ZAP (free proxy/scanner) to learn basic web security concepts.

TL;DR
- Requirements: Docker Desktop (with docker compose) and OWASP ZAP Desktop installed.
- Start lab: `docker compose up -d`
- Juice Shop: http://localhost:3000
- Use ZAP Desktop → Quick Start → Launch Browser to capture and scan traffic.

Requirements
- Docker Desktop (Windows/macOS/Linux). Docker Compose comes with Docker Desktop.
- OWASP ZAP Desktop (download from https://www.zaproxy.org/download/).
- A browser (Chrome or Firefox).
- Optional: Git and VS Code for editing the project files.

Quick start (exact commands)
1. Open a terminal in the project folder (where docker-compose.yml is).
2. Validate the compose file (optional):
   - docker compose config
3. Start Juice Shop:
   - docker compose up -d
4. Confirm container is running:
   - docker compose ps
   - or docker ps
5. Open Juice Shop in your browser:
   - http://localhost:3000


Use ZAP Desktop (recommended)
1. Start OWASP Zap Desktop
2. Go to Quick start -> Manual explore -> Paste your localhost URL -> Launch browser in Chrome or Firefox. Now this browser session is configured through ZAP
3. Scroll through the webapp for a bit to get familiar with the pages etc. In ZAP application on the left panel you can see the site history
4. Now go back to Quick start -> Automated Scan -> link to attack is your localhost 
5. Use the traditional spider and click on attack. Now a lot of pages will open and close automatically (the spider crawled links and the scanner tried payloads).
6. Open the history tab in the lower pane. Here you can find all the server logs.
7. Click on any of the entries and in the right pane click Request. Now you can see the full HTTP Request 
8. With the response tab you can see the full response, in case of 500 erros you will find the entire error message which you could use as evidence later. 
9. Correlate the error by going to VScode, open a new powershell terminal and run docker compose logs --tail 200 juice-shop
10. 

How to restrict ZAP so it only scans Juice Shop (And not the other domains and APIs, etc.):
1. Click on the localhost in the site tree
2. Right‑click the http://localhost:3000 node in the Sites tree → Include in Context → Default Context.
Then when you run Active Scan choose the option “Scan only in-scope”.


Create a ZAP Report of your findings
1. Top pane -> Report -> Generate Report -> Choose the context (which sites to include) -> Pick the template (JSON, HTML, PDF, etc.)
2. Now a neat report will be automatically generated. 
3. My example report can be found in the folder "reports"




# Finding: Content Security Policy (CSP) Header Not Set

Severity: Medium
Source: ZAP automated scan (report saved as `reports/ZAP-Report-localhost.pdf`)

What I found
- ZAP reported "Content Security Policy (CSP) Header Not Set" on `http://localhost:3000`.
- Instances: multiple (see ZAP report).
- Why it matters: Without a CSP, the application is more susceptible to cross-site scripting (XSS) and content injection attacks. CSP provides a blunt but effective control by restricting sources for scripts, styles, frames, and other resources.

Evidence
- ZAP report: `reports/ZAP-Report-localhost.pdf`
- Saved HTTP request/response: `evidence/request-1177-csp.txt.raw`
- Screenshot: CSP_Medium_Alert.png
- Server logs capture (full): `evidence/logs-1177-full.txt`

Observed behaviour
- The saved response in `evidence/request-1177-csp.txt` does not include a `Content-Security-Policy` header (verify by opening the saved response headers).
- Server logs show how the app processed scanner requests (example messages include file upload verification errors and authorization checks), saved in `evidence/logs-1177-full.txt`.

Reproduction Findings
1. Paste this in Powershell terminal for capturing live logs: docker compose logs -f juice-shop > .\evidence\logs-1177-live.txt
2. Go to ZAP, check history and find the request you had saved. 
3. Right-click the request and hit open/resend.
4. in this new window, hit send. 
5. 









Suggested remediation
- Add a server header with an appropriate Content-Security-Policy, e.g.:
  - `Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.example.com; object-src 'none'; frame-ancestors 'none';`
- Start with a conservative policy in report/monitor-only mode if the app relies on inline scripts or many external domains, iterate to a stricter policy over time.
- Use CSP with other headers like `X-Content-Type-Options: nosniff` and proper cookie flags (`Secure`, `HttpOnly`, `SameSite`) to strengthen defenses.

Notes & limitations
- Juice Shop is intentionally vulnerable; some findings are expected for learning. ZAP can produce false positives — always verify evidence manually and consult server logs when possible.










