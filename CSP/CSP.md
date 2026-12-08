CONTENT SECURITY POLICY (CSP) – APPLICATION SECURITY NOTES

1. What is Content Security Policy (CSP)?

Content Security Policy (CSP) is a browser security mechanism that helps protect web applications against Cross-Site Scripting (XSS), malicious script injection and other content injection attacks.

It allows website owners to define trusted sources from which browsers can load or execute resources such as JavaScript, CSS, images, fonts and other content.

CSP is generally implemented using the HTTP response header:

Content-Security-Policy

Example:

Content-Security-Policy: default-src 'self'

This tells the browser to allow resources from the same origin by default, unless a more specific directive overrides it.

Important:

CSP is defined by the server.

CSP is enforced by the browser.

CSP is a defence-in-depth security mechanism.

CSP does not completely prevent XSS or replace input validation and output encoding.

2. Why do we need CSP?

Consider a website vulnerable to Stored XSS.

An attacker submits the following input:

<script>alert('XSS')</script>

If the application stores and displays this input without proper output encoding, the browser may execute the injected JavaScript.

CSP provides an additional security layer by restricting which scripts are allowed to execute.

For example, if a website allows scripts only from its own origin, scripts from unauthorized external sources can be blocked.

Security impact:

Helps mitigate XSS.

Restricts unauthorized script execution.

Controls external resource loading.

Reduces the impact of certain content injection attacks.

Provides visibility into policy violations through reporting.

3. How does CSP work?

Browser sends an HTTP request to the website.

Server processes the request.

Server sends an HTTP response containing HTML and a CSP header.

Browser reads and processes the CSP policy.

Browser checks resource loading and execution against the policy.

If a resource violates the policy, the browser blocks it.

The browser can report the violation through DevTools or configured reporting endpoints.

Important: The server defines the policy, but the browser enforces it.

4. How to implement CSP?

CSP can be implemented mainly through two methods.

A. HTTP Response Header

This is the recommended method for most applications.

Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none';

B. HTML Meta Tag

CSP can also be configured through an HTML meta tag.

<meta http-equiv="Content-Security-Policy"
content="default-src 'self'; script-src 'self'">

Important:

HTTP response headers are generally preferred.

Meta-based CSP has limitations.

Directives such as frame-ancestors and report-uri cannot be enforced through a meta element.

Meta policies apply only after the browser processes the element.
