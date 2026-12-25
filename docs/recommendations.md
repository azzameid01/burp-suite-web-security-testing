# Recommendations

Security measures to protect web applications from the weaknesses found during testing.

**Use parameterized queries (prepared statements).** This is the direct fix for the SQL injection demonstrated in this project. Parameterized queries make the database treat user input as data, never as executable SQL, so a payload like `admin' OR 1=1 --` is handled as a literal string instead of a command.

**Enforce strict input validation.** All user-supplied data from HTTP requests — headers, cookies, and form parameters — should be checked against a strict allow-list before it is processed.

**Test regularly.** Integrate security testing (manual and automated, with tools like Burp Suite) into the software development lifecycle rather than treating it as a one-time step.

**Deploy a Web Application Firewall (WAF).** A WAF adds a layer of defense by detecting and blocking common attack patterns before they reach the application.

**Protect sessions and cookies.** Set secure cookie attributes such as `Secure` and `HttpOnly` so that intercepted traffic is harder to turn into session hijacking.
