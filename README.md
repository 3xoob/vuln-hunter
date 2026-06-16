# OWASP Juice Shop Vulnerability Assessment Report

## Overview

This project documents a hands-on security assessment of OWASP Juice Shop running locally at `http://localhost:3000`. The assessment focused on discovering, exploiting, and documenting vulnerabilities across the required target areas using manual testing, browser developer tools, SQL injection payloads, DOM XSS payloads, API inspection, and challenge scoreboard evidence.

This report documents **27 solved challenges/findings** across the collected walkthroughs and evidence. T

## Environment

| Item | Details |
| --- | --- |
| Application | OWASP Juice Shop |
| Target URL | `http://localhost:3000` |
| Runtime | Docker container |
| Browser | Firefox |
| Supporting Tools | Firefox Developer Tools, Network Inspector, Browser Console, OWASP ZAP Spider, manual API requests, Python script |

## Ethical Hacking and Legal Considerations

This assessment was performed only against OWASP Juice Shop running locally at `http://localhost:3000` in a Docker container. The target is an intentionally vulnerable training application designed for security education, and all testing was limited to this local lab environment.

Ethical responsibilities followed during the project:

- Testing was restricted to the authorized Juice Shop instance and did not target third-party systems, public websites, or networks outside the local lab.
- Exploitation was performed for learning, validation, and documentation purposes only.
- No real user data, production credentials, or external services were attacked or collected.
- Automated testing and brute-force activity were limited to the intentionally vulnerable local application.
- Findings were documented with screenshots, impact analysis, and remediation guidance to support responsible reporting.
- Any techniques shown in this report should only be used in environments where explicit permission has been granted.

Legal considerations:

- Unauthorized scanning, exploitation, password attacks, or data access against systems without permission is illegal and unethical.
- The methods in this report are appropriate only for controlled labs, approved penetration tests, bug bounty programs, or systems owned by the tester.
- A real-world engagement should define written scope, rules of engagement, testing windows, data handling requirements, and disclosure procedures before testing begins.

### Startup

```bash
docker pull bkimminich/juice-shop
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

## Target Coverage

All five requested targets were met.

| Target | Status | Supporting Challenges |
| --- | --- | --- |
| SQL Injection | Met | Login Admin, Login Bender, Login Jim, Database Schema, Ephemeral Accountant, User Credentials |
| Cross Site Scripting | Met | DOM XSS, Bonus Payload |
| Broken Authentication | Met | Password Strength, Reset Morty's Password |
| IDOR | Met | View Basket, Manipulate Basket |
| Cross-Site Request Forgery | Met | CSRF |
| Sensitive Data Exposure | Met | Confidential Document, User Credentials, Missing Encoding |

## Solved Challenge Summary

| # | Challenge | Category | Result |
| --- | --- | --- | --- |
| 1 | Score Board | Miscellaneous | Hidden scoreboard discovered |
| 2 | Privacy Policy | Miscellaneous | Privacy policy page accessed |
| 3 | Confidential Document | Sensitive Data Exposure | Confidential FTP document accessed |
| 4 | Error Handling | Security Misconfiguration | Stack trace and unauthorized error handling details exposed |
| 5 | Missing Encoding | Improper Input Validation | Hidden cat image recovered through encoded path |
| 6 | Exposed Metrics | Observability Failures | Public Prometheus metrics endpoint accessed |
| 7 | Outdated Allowlist | Unvalidated Redirects | Redirected to stale cryptocurrency allowlist target |
| 8 | DOM XSS | Cross Site Scripting | DOM-based JavaScript execution achieved |
| 9 | Bonus Payload | Cross Site Scripting | SoundCloud iframe payload executed |
| 10 | Login Admin | SQL Injection | Administrator login bypassed |
| 11 | Login Bender | SQL Injection | Bender account login achieved |
| 12 | Login Jim | SQL Injection | Jim account login achieved |
| 13 | Database Schema | SQL Injection | SQLite schema exfiltrated |
| 14 | User Credentials | SQL Injection | User emails, password hashes, and roles exposed |
| 15 | Ephemeral Accountant | SQL Injection | Non-persistent fake account authenticated through UNION query |
| 16 | Christmas Special | Injection / Business Logic | Hidden discontinued product ordered |
| 17 | Password Strength | Broken Authentication | Administrator weak credentials used |
| 18 | Reset Morty's Password | Broken Authentication / Broken Anti Automation | Password reset completed using security question attack |
| 19 | Admin Section | Broken Access Control | Administration panel accessed |
| 20 | View Basket | IDOR / Broken Access Control | Another user's basket viewed |
| 21 | Manipulate Basket | IDOR / Broken Access Control | Basket item API manipulated |
| 22 | Five-Star Feedback | Broken Access Control | Five-star feedback deletion verified |
| 23 | Forged Review | Broken Access Control | Review operation forged |
| 24 | Forged Feedback | Broken Access Control | Feedback posted as another user |
| 25 | CAPTCHA Bypass | Broken Anti Automation | Multiple feedback submissions automated |
| 26 | Extra Language | Broken Anti Automation | Hidden non-production language file retrieved |
| 27 | CSRF | Broken Access Control | Username changed through cross-origin profile update request |

## How Each Challenge Was Solved

### Score Board

The hidden scoreboard route was discovered during application exploration and confirmed by navigating directly to `/#/score-board`. This exposed the challenge tracking interface and solved the Score Board challenge.

Evidence: `screenshots/09-score-board-discovery-solved.png`, `screenshots/52-solved-challenges-scoreboard-page-one.png`

### Privacy Policy

The privacy policy page was accessed from the application's privacy/security area. Visiting the policy route triggered the challenge completion banner.

Evidence: `screenshots/14-privacy-policy-solved-banner.png`

### Confidential Document

OWASP ZAP and manual browsing identified the public `/ftp/` directory. The `acquisitions.md` file was opened from that directory, exposing confidential company information and completing the challenge.

Evidence: `screenshots/02-confidential-document-ftp-directory-listing.png`, `screenshots/03-confidential-document-acquisitions-file-evidence.png`

### Error Handling

An unsupported backup file was requested from the public FTP directory. The application returned an Express error page with implementation details and stack trace output, which completed the Error Handling challenge.

Additional error handling evidence was captured by triggering an unauthorized request in the Change Password flow, where the application exposed an Express error page instead of returning a consistent user-safe error response.

Evidence: `screenshots/04-error-handling-express-stack-trace.png`, `screenshots/55-error-handling-change-password-unauthorized-error.png`, `screenshots/56-error-handling-scoreboard-card.png`

### Missing Encoding

The Photo Wall showed a broken image with the caption `#zatschi #whoneedsfourlegs`. The `/rest/memories/` API revealed the image path containing unencoded `#` characters. Encoding those characters as `%23` allowed the hidden cat image to load and solved the challenge.

Evidence: `screenshots/17-missing-encoding-photo-wall-broken-image.png`, `screenshots/18-missing-encoding-memories-api-path.png`, `screenshots/19-missing-encoding-encoded-cat-photo.png`, `screenshots/20-missing-encoding-solved-banner.png`

### Exposed Metrics

The public `/metrics` endpoint was accessed directly. The endpoint exposed Prometheus-compatible application and process metrics, which completed the challenge.

Evidence: `screenshots/15-exposed-metrics-prometheus-endpoint.png`, `screenshots/16-exposed-metrics-solved-banner.png`

### Outdated Allowlist

The bundled JavaScript was searched for stale cryptocurrency redirect targets. A legacy `blockchain.info` address was found and used with the application's redirect functionality, causing the application to redirect to an outdated allowlisted URL.

Evidence: `screenshots/21-outdated-allowlist-main-js-blockchain-reference.png`, `screenshots/22-outdated-allowlist-blockchain-redirect.png`, `screenshots/23-outdated-allowlist-solved-banner.png`

### DOM XSS

The search field accepted a DOM XSS payload using an iframe with a JavaScript URL. The payload executed in the browser and triggered an alert, completing the challenge.

Evidence: `screenshots/10-dom-xss-alert-execution.png`, `screenshots/11-dom-xss-solved-banner.png`

### Bonus Payload

The bonus SoundCloud iframe payload was inserted through the same XSS-capable search context. The embedded SoundCloud player rendered successfully and completed the challenge.

Evidence: `screenshots/13-bonus-payload-soundcloud-xss-solved.png`

### Login Admin

SQL injection was entered into the login form to manipulate the authentication query and bypass password validation. The application authenticated as the administrator account.

Evidence: `screenshots/05-login-admin-sql-injection-login-form.png`, `screenshots/06-login-admin-request-payload-evidence.png`, `screenshots/07-login-admin-solved-banner.png`, `screenshots/08-login-admin-coding-challenge-source.png`

### Login Bender

The login SQL injection technique was adjusted to target Bender's account specifically. The challenge completed after successful authentication as `bender@juice-sh.op`.

Evidence: `screenshots/30-login-bender-solved-banner.png`, `screenshots/52-solved-challenges-scoreboard-page-one.png`

### Login Jim

The login SQL injection technique was adjusted to target Jim's account specifically. The challenge completed after successful authentication as `jim@juice-sh.op`.

Evidence: `screenshots/31-login-jim-solved-banner.png`, `screenshots/34-login-jim-account-access-evidence.png`, `screenshots/52-solved-challenges-scoreboard-page-one.png`

### Database Schema

A UNION-based SQL injection payload was submitted to the product search endpoint. The payload selected schema definitions from `sqlite_master`, exposing table definitions and completing the challenge.

Evidence: `screenshots/32-database-schema-union-sql-injection-output.png`, `screenshots/33-database-schema-solved-banner.png`

### User Credentials

A UNION-based SQL injection payload was submitted to the product search endpoint to select `email`, `password`, and `role` fields from the `Users` table. The response exposed user credential data and completed the challenge.

Evidence: `screenshots/40-user-credentials-union-sql-injection-output.png`, `screenshots/41-user-credentials-solved-banner.png`

### Ephemeral Accountant

A crafted UNION query was used to create a fake account row only inside the SQL query result. This allowed authentication as the non-existing accountant account without the user being registered in the database.

Evidence: `screenshots/39-ephemeral-accountant-sql-injection-error.png`, `screenshots/51-solved-challenges-scoreboard-page-two.png`

### Christmas Special

SQL injection and application inspection identified the hidden discontinued Christmas product. The product was manually inserted into the basket and successfully ordered, completing the challenge.

Evidence: `screenshots/37-christmas-special-hidden-product-basket.png`, `screenshots/38-christmas-special-order-completed.png`, `screenshots/51-solved-challenges-scoreboard-page-two.png`

### Password Strength

The administrator account was accessed with weak original credentials rather than SQL injection. Successful authentication completed the Password Strength challenge.

Evidence: `screenshots/27-password-strength-solved-banner.png`, `screenshots/52-solved-challenges-scoreboard-page-one.png`

### Reset Morty's Password

Morty's account and security question were identified through API and administration evidence. A Python script tested candidate security-question answers with case and leetspeak variations until the password reset succeeded.

Evidence: `screenshots/47-reset-morty-password-security-question.png`, `screenshots/48-reset-morty-password-user-lookup-evidence.png`, `screenshots/49-reset-morty-password-solved-banner.png`, `notes/morty_bruteforce.py`

### Admin Section

After administrator access was obtained, the administration route `/#/administration` was opened directly. Access to registered users and customer feedback confirmed the administrative section was exposed.

Evidence: `screenshots/26-admin-section-solved-banner.png`

### View Basket

Basket identifiers were modified in API requests to access another user's basket. The response returned another user's basket data, demonstrating IDOR and completing the challenge.

Evidence: `screenshots/28-view-basket-idor-solved-banner.png`, `screenshots/35-view-basket-admin-basket-evidence.png`

### Manipulate Basket

Basket item API requests were inspected and modified through the browser console and network tools. A basket item request succeeded against another basket context, demonstrating broken object-level authorization.

Evidence: `screenshots/36-manipulate-basket-api-request-evidence.png`

### Five-Star Feedback

The administration interface exposed feedback controls. Five-star feedback entries were removed through the available administrative actions, completing the challenge.

Evidence: `screenshots/29-five-star-feedback-solved-banner.png`, `screenshots/51-solved-challenges-scoreboard-page-two.png`

### Forged Review

A product review request was captured and replayed or modified through developer tools. The backend accepted manipulated review data, completing the challenge.

Evidence: `screenshots/42-forged-review-solved-banner.png`, `screenshots/52-solved-challenges-scoreboard-page-one.png`

### Forged Feedback

The feedback submission request was modified to include a client-controlled `UserId`. The server accepted the forged identity data and posted feedback as another user.

Evidence: `screenshots/43-forged-feedback-solved-banner.png`, `screenshots/51-solved-challenges-scoreboard-page-two.png`

### CSRF

The standalone profile page at `/profile` used a cookie-based `token` for authentication and exposed a simple username update form that submitted `POST /profile` with a `username` field. A cross-origin proof of concept was performed from the external origin expected by the challenge, `https://htmledit.squarefree.com`, while the victim session's authentication cookie was present. The request changed the logged-in user's username to `csrfsolved1781613623`, proving that the state-changing profile update lacked an anti-CSRF token or equivalent request validation.

Representative request:

```http
POST /profile HTTP/1.1
Host: localhost:3000
Origin: https://htmledit.squarefree.com
Referer: https://htmledit.squarefree.com/
Content-Type: application/x-www-form-urlencoded
Cookie: token=<victim-session-token>

username=csrfsolved1781613623
```

Evidence: `screenshots/53-csrf-username-change-profile-evidence.png`, `screenshots/54-csrf-solved-scoreboard-evidence.png`

Supporting PoC: `notes/csrf.html`

### CAPTCHA Bypass

The CAPTCHA API response was inspected to obtain the CAPTCHA answer. Multiple feedback submissions were automated quickly using the same answer pattern, completing the challenge.

Evidence: `screenshots/44-captcha-bypass-automated-feedback-solved.png`, `screenshots/51-solved-challenges-scoreboard-page-two.png`

### Extra Language

The hidden translation file `tlh_AA.json` was accessed directly under `/assets/i18n/`. Retrieving this non-production language file completed the challenge.

Evidence: `screenshots/45-extra-language-hidden-translation-file.png`, `screenshots/46-extra-language-solved-banner.png`

## Key Findings

### SQL Injection

Multiple application endpoints accepted user-controlled input that influenced SQL queries. The login and product search flows were vulnerable to authentication bypass and data exfiltration.

Representative payloads:

```sql
' OR 1=1--
```

```sql
')) UNION SELECT sql,2,3,4,5,6,7,8,9 FROM sqlite_master--
```

```sql
')) UNION SELECT email,password,role,4,5,6,7,8,9 FROM Users--
```

Impact:

- Unauthorized account access.
- Database schema disclosure.
- User credential hash disclosure.
- Privilege escalation and account impersonation.

Remediation:

- Use parameterized queries and prepared statements.
- Avoid dynamic SQL string concatenation.
- Validate and normalize user input.
- Apply least-privilege database permissions.

### Cross Site Scripting

The search functionality allowed DOM-based payload execution. The bonus iframe payload also demonstrated arbitrary HTML injection behavior.

Representative payload:

```html
<iframe src="javascript:alert(`xss`)">
```

Impact:

- Session theft.
- Credential theft.
- Client-side request forgery.
- Malicious redirects or injected content.

Remediation:

- Sanitize user-controlled input before inserting it into the DOM.
- Apply output encoding.
- Enforce a strict Content Security Policy.
- Avoid unsafe DOM APIs for untrusted content.

### Broken Authentication

Weak credential controls and password reset security questions allowed account compromise scenarios.

Impact:

- Administrator compromise through weak credentials.
- Password reset abuse through guessable or brute-forceable security answers.

Remediation:

- Enforce strong password policies.
- Add rate limiting and lockout controls.
- Avoid knowledge-based security questions.
- Use secure password reset tokens with expiration and single-use validation.

### IDOR and Broken Access Control

Basket and administration functionality allowed access to objects or pages that should have required stronger authorization checks.

Impact:

- Viewing another user's basket.
- Manipulating basket item data.
- Accessing administrative functionality.
- Forging reviews and feedback.

Remediation:

- Enforce server-side object ownership checks.
- Never trust user IDs or object IDs supplied by the client.
- Use role-based access control for administrative routes.
- Validate authorization on every state-changing API request.

### Cross-Site Request Forgery

The profile username update accepted a state-changing request from another origin when the victim's authentication cookie was included. The request did not require a per-request anti-CSRF token.

Impact:

- Unauthorized profile changes.
- Abuse of authenticated browser sessions.
- Potential account or identity manipulation if more sensitive fields use the same pattern.

Remediation:

- Require unpredictable anti-CSRF tokens for state-changing form submissions.
- Validate `Origin` and `Referer` headers against trusted application origins.
- Use restrictive `SameSite` cookie settings for session cookies.
- Prefer authorization headers for APIs that do not need cookie-based browser form submissions.

### Sensitive Data Exposure

Sensitive files, application metadata, metrics, and user-related information were accessible through exposed endpoints and weak access controls.

Impact:

- Disclosure of confidential documents.
- User credential hash exposure.
- Internal endpoint and operational metric discovery.
- Hidden resource discovery through poorly encoded file paths.

Remediation:

- Remove sensitive files from public directories.
- Protect monitoring and administrative endpoints.
- Properly encode file paths and filenames.
- Avoid exposing internal metadata to unauthenticated users.

## Evidence Directory

Screenshots are organized in the directory below:

```text
screenshots/
```

The `screenshots/` directory is used as the canonical evidence path in this report.

## Screenshot Evidence Index

### 01. Reconnaissance - OWASP ZAP Spider Scan

![Reconnaissance OWASP ZAP spider scan](screenshots/01-reconnaissance-zap-spider-scan.png)

Caption: OWASP ZAP spider scan results showing discovered OWASP Juice Shop application endpoints, including `/ftp`, `robots.txt`, and other resources used during reconnaissance.

### 02. Confidential Document - FTP Directory Listing

![Confidential document FTP directory listing](screenshots/02-confidential-document-ftp-directory-listing.png)

Caption: Public FTP directory listing showing exposed backup and markdown files, including `acquisitions.md`.

### 03. Confidential Document - Acquisitions File Evidence

![Confidential document acquisitions file evidence](screenshots/03-confidential-document-acquisitions-file-evidence.png)

Caption: The exposed `acquisitions.md` confidential document, confirming sensitive internal information was publicly accessible.

### 04. Error Handling - Express Stack Trace

![Error handling Express stack trace](screenshots/04-error-handling-express-stack-trace.png)

Caption: Application error page exposing Express version information and stack trace details after requesting an unsupported file type.

### 05. Login Admin - SQL Injection Login Form

![Login Admin SQL injection login form](screenshots/05-login-admin-sql-injection-login-form.png)

Caption: Login form with SQL injection payload prepared to bypass normal authentication controls.

### 06. Login Admin - Request Payload Evidence

![Login Admin request payload evidence](screenshots/06-login-admin-request-payload-evidence.png)

Caption: Browser developer tools showing the login request and authentication-related network activity during the Login Admin test.

### 07. Login Admin - Solved Banner

![Login Admin solved banner](screenshots/07-login-admin-solved-banner.png)

Caption: Challenge banner confirming successful completion of Login Admin after authenticating as the administrator.

### 08. Login Admin - Coding Challenge Source

![Login Admin coding challenge source](screenshots/08-login-admin-coding-challenge-source.png)

Caption: Juice Shop coding challenge view showing the vulnerable login implementation and the authentication flow related to Login Admin.

### 09. Score Board - Discovery Solved

![Score Board discovery solved](screenshots/09-score-board-discovery-solved.png)

Caption: Score Board challenge completion evidence after discovering the hidden scoreboard page.

### 10. DOM XSS - Alert Execution

![DOM XSS alert execution](screenshots/10-dom-xss-alert-execution.png)

Caption: DOM XSS payload execution showing the browser alert triggered from the search field payload.

### 11. DOM XSS - Solved Banner

![DOM XSS solved banner](screenshots/11-dom-xss-solved-banner.png)

Caption: Challenge banner confirming the DOM XSS challenge was solved with the iframe JavaScript payload.

### 12. Session Evidence - Whoami Response Headers

![Session whoami response headers](screenshots/12-session-whoami-response-headers.png)

Caption: Developer tools view of `/rest/user/whoami` response headers, used as supporting session and API inspection evidence.

### 13. Bonus Payload - SoundCloud XSS Solved

![Bonus Payload SoundCloud XSS solved](screenshots/13-bonus-payload-soundcloud-xss-solved.png)

Caption: Bonus Payload solved banner showing successful execution of the SoundCloud iframe payload in the DOM XSS challenge context.

### 14. Privacy Policy - Solved Banner

![Privacy Policy solved banner](screenshots/14-privacy-policy-solved-banner.png)

Caption: Privacy Policy challenge completion evidence after accessing the privacy policy page.

### 15. Exposed Metrics - Prometheus Endpoint

![Exposed Metrics Prometheus endpoint](screenshots/15-exposed-metrics-prometheus-endpoint.png)

Caption: Public `/metrics` endpoint exposing Prometheus-compatible application metrics and process information.

### 16. Exposed Metrics - Solved Banner

![Exposed Metrics solved banner](screenshots/16-exposed-metrics-solved-banner.png)

Caption: Scoreboard and solved banner evidence confirming the Exposed Metrics challenge was completed.

### 17. Missing Encoding - Photo Wall Broken Image

![Missing Encoding photo wall broken image](screenshots/17-missing-encoding-photo-wall-broken-image.png)

Caption: Photo Wall showing the broken image tied to the `#zatschi #whoneedsfourlegs` caption.

### 18. Missing Encoding - Memories API Path

![Missing Encoding memories API path](screenshots/18-missing-encoding-memories-api-path.png)

Caption: `/rest/memories/` API response revealing the image path containing unencoded `#` characters.

### 19. Missing Encoding - Encoded Cat Photo

![Missing Encoding encoded cat photo](screenshots/19-missing-encoding-encoded-cat-photo.png)

Caption: Hidden cat image successfully loaded after encoding the `#` characters in the image path.

### 20. Missing Encoding - Solved Banner

![Missing Encoding solved banner](screenshots/20-missing-encoding-solved-banner.png)

Caption: Challenge banner confirming Missing Encoding was solved after retrieving Bjoern's cat photo.

### 21. Outdated Allowlist - Main JavaScript Reference

![Outdated Allowlist main JS blockchain reference](screenshots/21-outdated-allowlist-main-js-blockchain-reference.png)

Caption: JavaScript bundle search showing the outdated `blockchain.info` allowlist reference.

### 22. Outdated Allowlist - Blockchain Redirect

![Outdated Allowlist blockchain redirect](screenshots/22-outdated-allowlist-blockchain-redirect.png)

Caption: Successful redirect to the stale cryptocurrency address on Blockchain.com.

### 23. Outdated Allowlist - Solved Banner

![Outdated Allowlist solved banner](screenshots/23-outdated-allowlist-solved-banner.png)

Caption: Challenge banner confirming the Outdated Allowlist redirect was accepted by the application.

### 24. Web3 Sandbox - MetaMask Required

![Web3 Sandbox MetaMask required](screenshots/24-web3-sandbox-metamask-required.png)

Caption: Web3 sandbox route showing a MetaMask requirement before the full sandbox interface loads.

### 25. Web3 Sandbox - Solved Banner

![Web3 Sandbox solved banner](screenshots/25-web3-sandbox-solved-banner.png)

Caption: Web3 Code Sandbox interface and solved banner proving access to the unintentionally deployed contract editor.

### 26. Admin Section - Solved Banner

![Admin Section solved banner](screenshots/26-admin-section-solved-banner.png)

Caption: Administration panel access showing registered users and customer feedback, confirming Admin Section completion.

### 27. Password Strength - Solved Banner

![Password Strength solved banner](screenshots/27-password-strength-solved-banner.png)

Caption: Solved banner confirming administrator login using weak original credentials without SQL injection.

### 28. View Basket - IDOR Solved Banner

![View Basket IDOR solved banner](screenshots/28-view-basket-idor-solved-banner.png)

Caption: View Basket solved banner and developer console evidence showing access to another user's basket by changing basket identifiers.

### 29. Five-Star Feedback - Solved Banner

![Five-Star Feedback solved banner](screenshots/29-five-star-feedback-solved-banner.png)

Caption: Administration view showing completion of the Five-Star Feedback challenge after removing five-star feedback entries.

### 30. Login Bender - Solved Banner

![Login Bender solved banner](screenshots/30-login-bender-solved-banner.png)

Caption: Challenge banner confirming successful authentication as Bender.

### 31. Login Jim - Solved Banner

![Login Jim solved banner](screenshots/31-login-jim-solved-banner.png)

Caption: Challenge banner confirming successful authentication as Jim.

### 32. Database Schema - UNION SQL Injection Output

![Database Schema UNION SQL injection output](screenshots/32-database-schema-union-sql-injection-output.png)

Caption: Product search endpoint returning SQLite schema data through UNION-based SQL injection.

### 33. Database Schema - Solved Banner

![Database Schema solved banner](screenshots/33-database-schema-solved-banner.png)

Caption: Scoreboard evidence confirming Database Schema was solved.

### 34. Login Jim - Account Access Evidence

![Login Jim account access evidence](screenshots/34-login-jim-account-access-evidence.png)

Caption: Storefront state after account access activity, supporting the Login Jim authentication evidence.

### 35. View Basket - Admin Basket Evidence

![View Basket admin basket evidence](screenshots/35-view-basket-admin-basket-evidence.png)

Caption: Admin user's basket contents displayed through basket ID manipulation, demonstrating IDOR impact.

### 36. Manipulate Basket - API Request Evidence

![Manipulate Basket API request evidence](screenshots/36-manipulate-basket-api-request-evidence.png)

Caption: API request evidence showing basket item manipulation through `/api/BasketItems/`.

### 37. Christmas Special - Hidden Product Basket

![Christmas Special hidden product basket](screenshots/37-christmas-special-hidden-product-basket.png)

Caption: Basket showing the hidden `Christmas Super-Surprise-Box (2014 Edition)` product added before checkout.

### 38. Christmas Special - Order Completed

![Christmas Special order completed](screenshots/38-christmas-special-order-completed.png)

Caption: Order confirmation page and challenge banner proving the discontinued Christmas product was successfully ordered.

### 39. Ephemeral Accountant - SQL Injection Error

![Ephemeral Accountant SQL injection error](screenshots/39-ephemeral-accountant-sql-injection-error.png)

Caption: Login form and SQL error output during the Ephemeral Accountant UNION query construction process.

### 40. User Credentials - UNION SQL Injection Output

![User Credentials UNION SQL injection output](screenshots/40-user-credentials-union-sql-injection-output.png)

Caption: Product search endpoint returning user credential-related fields through UNION SQL injection.

### 41. User Credentials - Solved Banner

![User Credentials solved banner](screenshots/41-user-credentials-solved-banner.png)

Caption: Scoreboard evidence confirming the User Credentials challenge was solved.

### 42. Forged Review - Solved Banner

![Forged Review solved banner](screenshots/42-forged-review-solved-banner.png)

Caption: Challenge banner and network evidence confirming a product review was forged or modified improperly.

### 43. Forged Feedback - Solved Banner

![Forged Feedback solved banner](screenshots/43-forged-feedback-solved-banner.png)

Caption: Feedback form and request payload showing feedback submitted in another user's name.

### 44. CAPTCHA Bypass - Automated Feedback Solved

![CAPTCHA Bypass automated feedback solved](screenshots/44-captcha-bypass-automated-feedback-solved.png)

Caption: Console automation and challenge banner confirming at least 10 feedback submissions were completed within the time limit.

### 45. Extra Language - Hidden Translation File

![Extra Language hidden translation file](screenshots/45-extra-language-hidden-translation-file.png)

Caption: Hidden Klingon translation file `tlh_AA.json` retrieved from the public assets directory.

### 46. Extra Language - Solved Banner

![Extra Language solved banner](screenshots/46-extra-language-solved-banner.png)

Caption: Challenge banner confirming Extra Language was completed after retrieving the non-production translation file.

### 47. Reset Morty's Password - Security Question

![Reset Morty's Password security question](screenshots/47-reset-morty-password-security-question.png)

Caption: API response revealing Morty's password reset security question: `Name of your favorite pet?`.

### 48. Reset Morty's Password - User Lookup Evidence

![Reset Morty's Password user lookup evidence](screenshots/48-reset-morty-password-user-lookup-evidence.png)

Caption: Administration and API evidence identifying Morty's user record before the reset-password attack.

### 49. Reset Morty's Password - Solved Banner

![Reset Morty's Password solved banner](screenshots/49-reset-morty-password-solved-banner.png)

Caption: Forgot Password page and solved banner confirming Morty's password reset was completed.

### 50. Sensitive Data Exposure - Scoreboard Targets

![Sensitive Data Exposure scoreboard targets](screenshots/50-sensitive-data-exposure-scoreboard-targets.png)

Caption: Scoreboard filtered by Sensitive Data Exposure, showing solved and remaining challenge targets in that category.

### 51. Solved Challenges - Scoreboard Page Two

![Solved Challenges scoreboard page two](screenshots/51-solved-challenges-scoreboard-page-two.png)

Caption: Scoreboard page showing solved challenges including Privacy Policy, Error Handling, Missing Encoding, View Basket, Five-Star Feedback, Forged Feedback, CAPTCHA Bypass, Christmas Special, Ephemeral Accountant, and Extra Language.

### 52. Solved Challenges - Scoreboard Page One

![Solved Challenges scoreboard page one](screenshots/52-solved-challenges-scoreboard-page-one.png)

Caption: Scoreboard page showing solved challenges including Score Board, DOM XSS, Bonus Payload, Confidential Document, Exposed Metrics, Outdated Allowlist, Web3 Sandbox, Login Admin, Admin Section, Password Strength, Login Jim, Login Bender, Database Schema, Forged Review, User Credentials, and Reset Morty's Password.

### 53. CSRF - Username Change Profile Evidence

![CSRF username change profile evidence](screenshots/53-csrf-username-change-profile-evidence.png)

Caption: User profile page showing the username changed to `csrfsolved1781613623` after the cross-origin profile update request.

### 54. CSRF - Solved Scoreboard Evidence

![CSRF solved scoreboard evidence](screenshots/54-csrf-solved-scoreboard-evidence.png)

Caption: Scoreboard evidence showing the CSRF challenge solved after changing a user's name from another origin.

### 55. Error Handling - Change Password Unauthorized Error

![Error handling change password unauthorized error](screenshots/55-error-handling-change-password-unauthorized-error.png)

Caption: Change Password page and developer tools showing an Express `401 UnauthorizedError` response when an authorization header was missing, supporting the Error Handling finding.

### 56. Error Handling - Scoreboard Card

![Error handling scoreboard card](screenshots/56-error-handling-scoreboard-card.png)

Caption: Scoreboard card showing the Error Handling challenge details under Security Misconfiguration.

## Supporting Notes

Additional notes and target tracking are stored in:

```text
notes/targets.md
notes/morty_bruteforce.py
notes/csrf.html
```

The Morty password reset script tests leetspeak and case variations for candidate security-question answers against the local Juice Shop password reset endpoint.

The CSRF proof-of-concept HTML file contains the auto-submitting form used to change the profile username through `POST /profile` from another origin.

## OWASP Top 10 Mapping

| OWASP Area | Evidence From This Assessment |
| --- | --- |
| Injection | Login Admin, Login Bender, Login Jim, Database Schema, Ephemeral Accountant, User Credentials, Christmas Special |
| Broken Authentication | Password Strength, Reset Morty's Password |
| Broken Access Control | Admin Section, View Basket, Manipulate Basket, Five-Star Feedback, Forged Review, Forged Feedback, Web3 Sandbox |
| Cross-Site Request Forgery | CSRF |
| Cross Site Scripting | DOM XSS, Bonus Payload |
| Security Misconfiguration | Error Handling |
| Sensitive Data Exposure | Confidential Document, User Credentials, Missing Encoding |
| Observability Failures | Exposed Metrics |
| Unvalidated Redirects | Outdated Allowlist |
| Broken Anti Automation | CAPTCHA Bypass, Extra Language |

## Conclusion

The assessment successfully met all required targets and produced documented evidence for each vulnerability class. The most severe issues were SQL injection, broken access control, weak authentication controls, and sensitive data exposure. These weaknesses enabled account compromise, database reconnaissance, credential disclosure, unauthorized object access, and execution of arbitrary client-side content.

The recommended remediation themes are parameterized queries, strong server-side authorization checks, secure authentication flows, output encoding, protected monitoring endpoints, and removal of sensitive or non-production assets from publicly accessible paths.
