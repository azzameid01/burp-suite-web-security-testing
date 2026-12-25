# Web Application Security Testing with Burp Suite

Course project for IS1489 (Information Security), College of Computer and Information Sciences, IMSIU. Built by a team of four.

> **Note — education and defensive testing only.** This project was carried out in a controlled lab against a deliberately vulnerable practice application, to learn how web attacks work and how to prevent them. Never test a system you do not own or have written permission to test.

## Goal

Study and demonstrate the main features of Burp Suite and show how they are used to analyze the security of a web application, then recommend ways to fix the weaknesses found.

## What is Burp Suite

Burp Suite is a web application security testing platform from PortSwigger. It sits as a proxy between the browser and the target website, so the tester can intercept, inspect, and modify the HTTP/HTTPS traffic between them. It is one of the most common tools in penetration testing and vulnerability assessment.

Key features used in this project:

- **Proxy** — intercepts requests and responses between the browser and the server so they can be inspected.
- **Repeater** — resends and modifies a captured request to see how the server responds.
- **Intruder** and **Target** — support automated testing and mapping of the application (background features of the tool).

## Methodology

Burp Suite Community Edition was installed on Windows and the browser's proxy settings were pointed through it, so all web traffic passed through the tool. Testing was carried out against **AltoroMutual (demo.testfire.net)**, a deliberately vulnerable demo banking application published by HCL for security-testing practice — not a real website. The Proxy feature was used to intercept HTTP/HTTPS requests and examine their headers, cookies, and parameters. The Repeater feature was then used to resend and modify requests and observe the server's responses. SQL injection was explored further against **PortSwigger's Web Security Academy** labs — an official, legal training environment — using Repeater, Intruder, and Decoder. Each step was documented with screenshots.

## Key finding

Using Repeater, a login request was modified so that the `uid` parameter carried a classic SQL injection payload (`admin' OR 1=1 --`). The server answered with an HTTP 302 redirect, meaning the database accepted the altered query and logged the session in. Rendering that response in the browser confirmed access to the application's internal dashboard **without a valid password** — a SQL injection authentication bypass.

This is a well-known textbook vulnerability. It is included here to show why the prevention steps below matter.

## Screenshots

Captured during testing against the AltoroMutual demo site.

**1. Proxy intercepting the login request** — the login POST is paused in the Proxy before it reaches the server, showing the parameters in transit.

![Proxy intercepting the login request](images/01-proxy-intercept-login.png)

**2. Inspecting the intercepted request** — the same captured login request with its parameters and cookies visible in the Proxy.

![Inspecting the intercepted request](images/02-proxy-intercept-login.png)

**3. Repeater — resending and inspecting a request** — a request is resent through Repeater and the server's response is examined side by side.

![Repeater request and response](images/03-repeater-request-response.png)

**4. Authenticated dashboard** — the AltoroMutual account dashboard reached during the session.

![Authenticated dashboard](images/04-authenticated-dashboard.png)

### SQL injection testing (PortSwigger Web Security Academy)

**5. Decoder — encoding a payload** — Burp's Decoder used to encode and decode a SQL injection payload (`' OR 1=1--`).

![Decoder encoding a payload](images/05-decoder-payload-encoding.png)

**6. Intruder — testing multiple payloads** — a set of SQL injection payloads is sent automatically; the differing status codes and response lengths show which payloads change how the query behaves.

![Intruder SQL injection attack](images/06-intruder-sqli-attack.png)

**7. Repeater — confirming the injection** — injecting `category=Pets' OR 1=1--` into the filter parameter returns the full product list, confirming the SQL injection. (Session cookie redacted.)

![Repeater SQL injection in the filter parameter](images/07-repeater-sqli-filter.png)

**8. Proxy history — the vulnerable lab** — requests captured while testing the SQL injection lab. (Session cookies redacted.)

![Proxy history of the SQL injection lab](images/08-proxy-history-sqli-lab.png)

## Recommendations

See [docs/recommendations.md](docs/recommendations.md). In short: use parameterized queries (prepared statements), validate all user input against an allow-list, run regular security testing as part of the development lifecycle, deploy a Web Application Firewall, and set secure cookie attributes (`Secure`, `HttpOnly`).

## References

- PortSwigger, *Burp Suite Documentation* — https://portswigger.net/burp/documentation
- OWASP, *SQL Injection Prevention Cheat Sheet* — https://cheatsheetseries.owasp.org/
- W. Stallings and L. Brown, *Computer Security: Principles and Practice*, 5th ed., Pearson, 2022.
- M. Shema, *Hacking Web Apps*, Syngress, 2012.
