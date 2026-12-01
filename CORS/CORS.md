https://youtu.be/WWnR4xptSRk?si=FjX17ubAIvz_Yfoa



## 1. What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It is a browser-enforced security mechanism that allows a web application running on one origin to access resources from a different origin based on permissions provided by the server through HTTP response headers.

CORS is built on top of the Same-Origin Policy (SOP).

Example:
- Frontend: https://app.example.com
- Backend API: https://api.example.com

When the frontend requests data from the backend, the browser checks whether the backend allows the frontend origin through CORS headers.

If allowed, JavaScript can access the response. Otherwise, the browser blocks JavaScript from reading the response.

Important: CORS is enforced by browsers, not by the server. It does not prevent direct API requests made using tools such as Burp Suite or curl.

## 2. What is an Origin?

An origin consists of three components:
1. Scheme (HTTP/HTTPS)
2. Hostname (domain)
3. Port

Example: https://example.com:443

Two URLs have the same origin only when all three components match.

Examples:
- https://example.com/page1 and https://example.com/page2 = Same origin.
- http://example.com = Different origin because the scheme is different.
- https://api.example.com = Different origin because the hostname is different.
- https://example.com:8080 = Different origin because the port is different.

## 3. What is Same-Origin Policy (SOP)?

SOP is a browser security mechanism that restricts scripts running on one origin from accessing resources belonging to another origin.

Example:
A website running on https://attacker.com should not be able to freely read sensitive information from https://bank.com.

CORS provides a controlled mechanism for servers to relax these restrictions.

Difference:
- SOP = Restricts cross-origin access.
- CORS = Allows controlled cross-origin access.

## 4. How does CORS work?

Consider this scenario:

Frontend: https://app.example.com
Backend: https://api.example.com

Step 1: The frontend sends an API request.

GET /api/profile HTTP/1.1
Host: api.example.com
Origin: https://app.example.com

Step 2: The server checks the requesting origin.

Step 3: The server responds with CORS headers.

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com"
}

Step 4: The browser checks the Access-Control-Allow-Origin header.

Step 5: If the requesting origin is permitted, JavaScript can access the response. Otherwise, the browser prevents JavaScript from reading it.

## 5. Important CORS HTTP Headers

1. Origin: Identifies the origin making the request.
2. Access-Control-Allow-Origin: Specifies which origin is allowed to access the response.
3. Access-Control-Allow-Methods: Specifies allowed HTTP methods such as GET, POST and PUT.
4. Access-Control-Allow-Headers: Specifies which request headers are permitted.
5. Access-Control-Allow-Credentials: Indicates whether credentialed cross-origin requests are allowed.
6. Access-Control-Expose-Headers: Specifies which response headers JavaScript can access.
7. Access-Control-Max-Age: Specifies how long preflight results can be cached.

Example:

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 3600

## 6. What is a CORS Preflight Request?

A preflight request is an HTTP OPTIONS request sent by the browser before certain cross-origin requests.

It checks whether the server permits the actual request.

Example:

Suppose the frontend wants to send a POST request with JSON data and an Authorization header.

Step 1: Browser sends an OPTIONS request.

OPTIONS /api/transfer HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization, content-type

Step 2: Server responds.

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Authorization, Content-Type

Step 3: The browser validates the response. If permitted, it sends the actual POST request.

Note: Not every cross-origin request triggers preflight. Certain simple requests can be sent directly.

# 7. CORS Vulnerabilities and Misconfigurations

## 7.1 Arbitrary Origin Reflection

What is it?

Arbitrary Origin Reflection occurs when a server blindly accepts the Origin header provided by the client and reflects it in the Access-Control-Allow-Origin response header without properly validating whether the origin is trusted.

Example scenario:

- Legitimate frontend: https://app.example.com
- Attacker website: https://attacker.com
- Backend API: https://api.example.com

Step 1: Attacker sends a request with a malicious Origin.

GET /api/user/profile HTTP/1.1
Host: api.example.com
Origin: https://attacker.com

Step 2: Vulnerable server reflects the supplied origin.

HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://attacker.com
Access-Control-Allow-Credentials: true
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com",
  "account_balance": "50000"
}

Why is this dangerous?

1. The victim is logged into the application.
2. The victim visits the attacker's website.
3. The attacker's JavaScript sends a cross-origin request to the API.
4. The victim's eligible session cookies are included.
5. The server reflects the attacker's origin and allows credentials.
6. The browser permits the attacker's JavaScript to read the response.
7. The attacker may obtain sensitive user information.

Impact:
- Sensitive information disclosure.
- Exposure of account details.
- Unauthorized access to private API responses.

Burp Suite testing:

Original request header:
Origin: https://app.example.com

Modify it to:
Origin: https://attacker.com

Check the response for:

Access-Control-Allow-Origin: https://attacker.com
Access-Control-Allow-Credentials: true

Remediation:
- Maintain an explicit trusted-origin allowlist.
- Never blindly reflect the Origin header.
- Validate scheme, hostname and port.
- Enable credentials only when necessary.

Important: Reflection alone does not prove exploitability. Verify whether an attacker-controlled website can actually read sensitive information through a browser.

## 7.2 Wildcard Origin Misconfiguration

What is it?

A server uses the wildcard (*) in the Access-Control-Allow-Origin header, allowing any origin to read responses that do not require credentials.

Example:

HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json

{
  "message": "Public API data"
}

Why is this dangerous?

Any website can read the response through browser JavaScript.

If an API exposes sensitive information without requiring credentials, it could lead to information disclosure.

Important:
Wildcard origin cannot be combined with Access-Control-Allow-Credentials: true for credentialed browser access.

Remediation:
- Avoid wildcard origins for private APIs.
- Use specific trusted origins.
- Separate public APIs from authenticated APIs.

## 7.3 Null Origin Misconfiguration

What is it?

Some browser contexts generate an Origin value of null. This can happen in certain sandboxed or opaque-origin contexts.

If an application explicitly trusts the null origin, an attacker may be able to exploit these contexts to access sensitive API responses.

Example request:

GET /api/user/data HTTP/1.1
Host: api.example.com
Origin: null

Vulnerable response:

HTTP/1.1 200 OK
Access-Control-Allow-Origin: null
Access-Control-Allow-Credentials: true

{
  "email": "john@example.com",
  "user_id": "12345"
}

Why is this dangerous?

If sensitive API responses are accessible to untrusted null-origin contexts, an attacker may be able to read private information.

Remediation:
- Avoid trusting null origins for sensitive resources.
- Use explicit origin allowlists.
- Validate requests from trusted origins.

## 7.4 Insecure Origin Whitelisting

What is it?

This occurs when a server uses weak origin validation, such as substring matching instead of exact origin validation.

Example:

The server intends to trust:

https://example.com

But the developer uses logic similar to:

if "example.com" in origin:
    allow_origin(origin)

An attacker can use:

https://example.com.attacker.com

The weak validation may incorrectly accept this attacker-controlled origin.

Why is this dangerous?

An attacker-controlled website may be treated as a trusted origin and potentially read sensitive API responses.

Remediation:
- Use exact origin matching.
- Validate the complete scheme, hostname and port.
- Never use substring matching for security decisions.

## 7.5 Improper Credential Handling

What is it?

This occurs when an application unnecessarily allows cross-origin requests with credentials.

Credentials may include:
- Session cookies.
- HTTP authentication.
- Client certificates.

Example response:

Access-Control-Allow-Origin: https://attacker.com
Access-Control-Allow-Credentials: true

If the origin is attacker-controlled and the server exposes sensitive responses, this can result in credentialed cross-origin data exposure.

Remediation:
- Enable credential support only when required.
- Restrict trusted origins.
- Configure cookies securely.
- Use appropriate SameSite cookie settings.

# 8. How to Test CORS Using Burp Suite

Practical security testing workflow:

Step 1: Open the target application and log in using an authorized test account.

Step 2: Open Burp Suite → Proxy → HTTP History.

Step 3: Identify API endpoints that return sensitive information.

Example request:

GET /api/user/profile HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Cookie: session=abc123

Step 4: Send the request to Repeater.

Step 5: Modify the Origin header.

Origin: https://attacker.com

Step 6: Inspect the response.

Look for:

Access-Control-Allow-Origin: https://attacker.com
Access-Control-Allow-Credentials: true

Step 7: Test other Origin values.

Origin: null

Origin: https://example.com.attacker.com

Origin: https://random-site.com

Step 8: Verify whether the application exposes sensitive information to an untrusted origin.

Important: Burp Repeater does not enforce browser CORS restrictions. A browser-based proof of concept is required to confirm whether JavaScript running on an untrusted origin can actually read the response.

# 9. CORS Security Testing Checklist

- Identify cross-origin API endpoints.
- Check the Access-Control-Allow-Origin header.
- Test arbitrary Origin reflection.
- Test null Origin.
- Test wildcard origin.
- Test insecure subdomain validation.
- Check Access-Control-Allow-Credentials.
- Check allowed HTTP methods.
- Check allowed request headers.
- Identify sensitive API responses.
- Verify browser-based exploitability.
- Document the security impact.
- Recommend secure origin validation.

# 10. CORS vs SOP vs CSRF

SOP (Same-Origin Policy):
Restricts cross-origin access between documents and scripts.

CORS (Cross-Origin Resource Sharing):
Allows controlled cross-origin access based on server permissions.

CSRF (Cross-Site Request Forgery):
Tricks an authenticated user's browser into sending an unwanted request.

Remember:
- SOP = Restriction.
- CORS = Controlled permission.
- CSRF = Unauthorized action using a victim's authenticated session.

CORS is not a replacement for CSRF protection.

# 11. Interview Questions and Answers

Q1. What is CORS?

CORS stands for Cross-Origin Resource Sharing. It is a browser-enforced security mechanism that controls whether a web application from one origin can access resources from another origin. It works using HTTP response headers.

Q2. What is arbitrary origin reflection?

It is a CORS misconfiguration where the server blindly reflects the Origin header supplied by the client without validating whether the origin is trusted. If credentials are allowed, this can expose sensitive API responses to attacker-controlled websites.

Q3. Is CORS enforced by the browser or server?

CORS is enforced by the browser. The server provides the necessary CORS response headers, and the browser decides whether JavaScript can access the response.

Q4. What is a preflight request?

A preflight request is an OPTIONS request sent by the browser before certain cross-origin requests to check whether the server permits the requested method and headers.

Q5. Can CORS bypass authentication?

No. CORS does not bypass authentication directly. However, a CORS misconfiguration can allow an attacker-controlled website to read sensitive responses using an already authenticated victim's browser session.

Q6. Is wildcard origin always a vulnerability?

No. Wildcard origin can be acceptable for intentionally public, non-sensitive resources. It becomes a security concern when it exposes sensitive information or private API functionality.

Q7. How do you test CORS vulnerabilities?

I use Burp Suite to intercept API requests, modify the Origin header and inspect CORS response headers. I test arbitrary origins, null origins, wildcard configurations and insecure origin validation. I then verify whether sensitive information can actually be read by JavaScript running on an untrusted origin.

Q8. Does CORS prevent CSRF?

No. CORS and CSRF address different security concerns. CORS controls whether JavaScript can read cross-origin responses, whereas CSRF protection prevents unauthorized actions performed through a victim's authenticated session.


