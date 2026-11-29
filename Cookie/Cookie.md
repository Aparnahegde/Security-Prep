**Cookie**
An HTTP cookie is a small piece of data that a web server asks the browser to store and send back with subsequent HTTP requests.

**Why do we need cookies?**
HTTP is a stateless protocol.This means the server doesn't inherently remember

1. You open a shopping website.
2. You log in.
3. You navigate to your profile.
4. You add a product to your cart.
5. You navigate to checkout.
How does the server know that all these requests belong to the same logged-in user?

Cookies help maintain that state.

Step 1: User logs in

Step 2: Server validates credentials
If credentials are correct, the server creates a session and sends:
**HTTP/1.1 200 OK
Set-Cookie: session_id=abc123xyz;
            Path=/;
            HttpOnly;
            Secure;
            SameSite=Lax**

**Secure** 
The browser sends this cookie only over secure HTTPS connections (with browser-specific secure-context exceptions)

**HttpOnly**
Prevents JavaScript from accessing the cookie through non-HTTP APIs such as document.cookie

**SameSite**
This attribute is particularly important for CSRF protection.It controls when cookies are sent with cross-site requests.

   1.Strict :Cookies are generally not sent on cross-site requests, including cross-site top-level navigation.
   2.Lax :Cookies are generally sent for same-site requests and cross-site top-level navigations using safe methods, such as GET.
   3.None :Allows cookies in cross-site contexts, subject to browser privacy policies and other restrictions.Used in some cross-site integrations and embedded applications.

Strict = Strongest cross-site restriction.
Lax = Allows certain cross-site top-level GET navigations.
None = Allows cross-site cookie sending.
None requires Secure.
SameSite helps prevent CSRF but is not a complete defense.
Same-site ≠ Same-origin.
What is SameSite?

SameSite is an attribute of an HTTP cookie.

Controls when browsers send cookies in cross-site requests.

Helps mitigate Cross-Site Request Forgery (CSRF).

Enforced by the browser.

Syntax:

Set-Cookie: session_id=abc123; SameSite=Lax

2. Same-site vs Cross-site

Same-site:

https://example.com → https://example.com

https://app.example.com → https://api.example.com

Cross-site:

https://example.com → https://google.com

https://example.com → http://example.com

Important:

Same-origin = Same scheme + hostname + port.

Same-site = Same scheme + registrable domain.

Same-site and same-origin are NOT identical.

3. Three SameSite Values

A. SameSite=Strict

Set-Cookie: session=abc; Secure; HttpOnly; SameSite=Strict

Cookies are sent in same-site contexts.

Cookies are withheld on cross-site requests.

Not sent on cross-site top-level navigation.

Provides the strongest cross-site restriction.

May affect usability when users visit through external links.

Example:

User clicks a bank link from an external website.

Browser navigates to bank.com.

Strict cookie is not sent on the initial navigation.

B. SameSite=Lax

Set-Cookie: session=abc; Secure; HttpOnly; SameSite=Lax

Cookies are sent in same-site contexts.

Allows cookies on cross-site top-level navigations using safe methods (typically GET).

Generally blocks cookies on cross-site POST requests.

Generally blocks cookies on cross-site iframe, image and fetch requests.

Provides a balance between security and usability.

Common choice for authentication session cookies.

Example:

External website → bank.com/dashboard using GET = Cookie generally sent.

External website → bank.com/transfer using POST = Cookie generally blocked.

C. SameSite=None

Set-Cookie: session=abc; Secure; HttpOnly; SameSite=None

Allows cookies in cross-site contexts.

Can permit cookies on cross-site GET and POST requests.

Can permit cookies in iframes and embedded applications.

Used for third-party integrations, payment services and certain SSO flows.

Requires Secure in modern browsers.

Third-party cookie restrictions may still block or partition cookies.

Example:

shopping.com embeds payment.com in an iframe.

payment.com needs its session cookie.

SameSite=None permits cross-site cookie sending, subject to browser policies.


Step 3: Browser stores the cookie
Step 4: User accesses the dashboard
**GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123xyz**


**Types of cookies**
**1. Session cookies**
A session cookie is a cookie used to maintain state across multiple HTTP requests, typically by identifying a user's server-side session.
Generally have no Expires or Max-Age.
Usually removed when the browser session ends.
Used for temporary authentication and session state.
Browser session restoration can sometimes restore them.

# Cookies – Complete Security Interview Notes

## 1. How Cookies Work Internally

### What is a cookie?

A cookie is a small piece of data stored by the browser and associated with a website. It helps the server maintain state between HTTP requests.

HTTP is stateless, which means each request is independent. The server does not automatically remember previous requests.

Cookies help maintain information such as:
- User login sessions
- Shopping cart contents
- User preferences
- Tracking identifiers

### How do cookies work?

Consider an e-commerce application.

**Step 1: User logs in**

The browser sends credentials to the server.

```http
POST /login HTTP/1.1
Host: shop.example.com
Content-Type: application/json

{
  "username": "user1",
  "password": "password123"
}
```

**Step 2: Server validates credentials**

If the credentials are valid, the server creates a session and generates a unique session ID.

**Step 3: Server sends a cookie**

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

**Step 4: Browser stores the cookie**

The browser stores the cookie according to its attributes and scope.

**Step 5: Browser sends the cookie in subsequent requests**

```http
GET /dashboard HTTP/1.1
Host: shop.example.com
Cookie: session_id=abc123
```

**Step 6: Server validates the session**

The server looks up the session ID and identifies the authenticated user.

If the session is valid, the server returns the requested resource.

### Important points

- `Set-Cookie` is used by the server to create or update a cookie.
- `Cookie` is used by the browser to send cookies to the server.
- Browsers automatically attach eligible cookies to requests.
- Cookies have a size limit; they are not intended for storing large amounts of data.
- Cookie attributes are not sent back in the Cookie request header. Only cookie names and values are sent.

---

## 2. Analyze Cookies in HTTP Requests and Responses

As a security engineer, I inspect both the response that sets a cookie and the subsequent requests that send it.

### A. Set-Cookie response header

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

### Cookie attributes

| Attribute | Purpose | Security importance |
|---|---|---|
| Secure | Sends cookie only over HTTPS | Protects against transmission over HTTP |
| HttpOnly | Prevents JavaScript from reading the cookie through APIs such as document.cookie | Reduces cookie theft through XSS |
| SameSite | Controls cookie sending in cross-site contexts | Helps mitigate CSRF |
| Domain | Defines which hosts can receive the cookie | Broad scope can expose cookies to subdomains |
| Path | Restricts the URL paths for which a cookie is sent | Controls cookie delivery, not a security boundary |
| Expires | Defines an absolute expiration date | Controls browser persistence |
| Max-Age | Defines cookie lifetime in seconds | Controls browser persistence |
| Priority | Indicates cookie eviction priority in supporting browsers | Not an authentication security control |
| Partitioned | Enables partitioned cookie storage in supporting browsers | Helps isolate cross-site cookie state |

### B. Cookie request header

Example:

```http
GET /account HTTP/1.1
Host: shop.example.com
Cookie: session_id=abc123; theme=dark
```

Here:
- `session_id` may identify the user's authenticated session.
- `theme` may store the user's display preference.

Notice that Secure, HttpOnly and SameSite are not included in the request header.

### What should I inspect?

1. Is the session cookie protected by Secure?
2. Is HttpOnly enabled?
3. Is SameSite configured appropriately?
4. Is the Domain attribute unnecessarily broad?
5. Is the cookie's lifetime reasonable?
6. Does the cookie contain sensitive information?
7. Does the application generate unpredictable session IDs?
8. Does the server invalidate the session after logout?

---

## 3. Identify Insecure Cookie Configurations

An insecure cookie configuration can expose authentication tokens or increase the risk of session hijacking and CSRF.

### Example 1: Missing Secure attribute

Insecure:

```http
Set-Cookie: session_id=abc123; HttpOnly; SameSite=Lax
```

Problem:

The browser may send this cookie over an HTTP connection if the other cookie-matching conditions are met.

Impact:

An attacker who can observe or intercept unencrypted traffic may steal the session cookie.

Fix:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=Lax
```

### Example 2: Missing HttpOnly attribute

Insecure:

```http
Set-Cookie: session_id=abc123; Secure; SameSite=Lax
```

Problem:

JavaScript running on the page may be able to read the cookie using:

```javascript
document.cookie
```

Impact:

If an attacker exploits XSS, they may steal a JavaScript-accessible session cookie.

Fix:

Add HttpOnly:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=Lax
```

### Example 3: Missing or inappropriate SameSite

Insecure configuration:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=None
```

Problem:

SameSite=None allows cross-site cookie sending when other browser rules permit it. This can increase CSRF exposure.

Fix:

Use SameSite=Lax or Strict when compatible with application functionality, and implement CSRF tokens and Origin validation where appropriate.

Note: SameSite=None requires Secure in modern browsers.

### Example 4: Overly broad Domain

Insecure:

```http
Set-Cookie: session_id=abc123; Domain=example.com; Path=/; Secure; HttpOnly
```

Problem:

The cookie can be sent to eligible subdomains of example.com.

Impact:

A compromised or less-trusted subdomain may create additional exposure.

Fix:

For a host-only cookie, omit Domain:

```http
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

### Example 5: Excessive cookie lifetime

Insecure:

```http
Set-Cookie: session_id=abc123; Max-Age=31536000; Secure; HttpOnly
```

Problem:

The browser may retain the cookie for one year.

Impact:

If the cookie is stolen, the attacker may have a longer opportunity to reuse it.

Fix:

Set an appropriate lifetime and enforce idle and absolute expiration on the server.

### Important interview point

Missing cookie attributes do not automatically prove an exploitable vulnerability. I assess the application's context, cookie purpose, attack scenario and actual security impact before reporting a finding.

---

## 4. Cookie-Based Authentication and Session Management

### What is cookie-based authentication?

Cookie-based authentication is a mechanism where the browser stores an authentication-related credential in a cookie and automatically sends it with eligible requests.

There are two common approaches.

### A. Session-based authentication

In session-based authentication, the server stores session information.

Example:

```http
Set-Cookie: session_id=random123; Secure; HttpOnly; SameSite=Lax; Path=/
```

The browser sends:

```http
GET /profile HTTP/1.1
Host: example.com
Cookie: session_id=random123
```

The server looks up `random123` in its session store and identifies the user.

Advantages:
- Easy server-side session revocation.
- Session information remains on the server.
- Suitable for traditional web applications.

### B. JWT-based authentication using cookies

In this approach, the cookie contains a JSON Web Token (JWT).

Example:

```http
Set-Cookie: access_token=eyJhbGciOiJIUzI1NiJ9...; Secure; HttpOnly; SameSite=Lax; Path=/
```

The server validates the JWT signature and checks its claims, such as expiry and issuer.

Advantages:
- Can support stateless token validation.
- Useful in distributed applications.

Security considerations:
- JWTs must be securely signed and validated.
- Do not store sensitive information in readable JWT payloads.
- Plan for token expiry, revocation and rotation.
- A JWT in a cookie is still automatically attached by the browser, so CSRF remains a consideration.

### Session cookie vs Authentication cookie

- A session cookie generally identifies a session.
- An authentication cookie carries a credential used to establish or prove authentication.
- The same cookie can serve both purposes.

There is another meaning of session cookie: a browser-session cookie has no explicit Expires or Max-Age attribute and is generally removed when the browser session ends. This does not necessarily mean the server session has also ended.

### Important session management checks

1. Session ID should be unpredictable.
2. Session ID should rotate after successful login.
3. Session should rotate after privilege changes where appropriate.
4. Logout should invalidate the server-side session.
5. Server should enforce idle and absolute timeouts.
6. Expired or revoked sessions should not be accepted.
7. Password changes and account recovery should trigger appropriate session invalidation.

---

## 5. Find Cookie-Related Vulnerabilities Using Burp Suite

Burp Suite is useful for inspecting cookies, modifying requests and testing session behavior.

### Practical testing workflow

**Step 1: Configure Burp Suite**

- Open Burp Suite.
- Configure the browser to use Burp Proxy.
- Open the target application.
- Log in using a test account.

**Step 2: Intercept the login response**

Look for:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/
```

Inspect the security attributes.

**Step 3: Inspect the authenticated request**

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

Send the request to Repeater.

**Step 4: Test cookie manipulation**

Try the following:

- Remove the session cookie.
- Change the session ID.
- Send an invalid session ID.
- Replay an old session ID.
- Check whether multiple cookies with the same name cause unexpected behavior.

Expected result: invalid or unauthenticated session identifiers should not grant access.

**Step 5: Test session fixation**

- Record the session ID before login.
- Log in.
- Check whether the session ID changes.
- If the same attacker-controlled session identifier remains valid after login, investigate possible session fixation.

**Step 6: Test session invalidation**

- Log in.
- Copy the session cookie.
- Log out.
- Replay the old cookie.
- Verify that the server rejects it.

**Step 7: Test CSRF**

- Identify a state-changing request, such as changing an email address.
- Check whether the application validates a CSRF token.
- Assess Origin or Referer validation.
- Test whether an attacker-controlled cross-site request can perform the action in a real browser.

Important: Burp Repeater does not enforce browser SameSite rules. For SameSite testing, use the browser through Burp Proxy and observe the actual request behavior.

### Burp testing checklist

| Test | Expected secure behavior |
|---|---|
| Remove cookie | Access denied |
| Modify cookie | Access denied |
| Replay after logout | Session rejected |
| Login again | Session ID rotates |
| Inspect attributes | Appropriate flags present |
| Expired session | Access denied |
| Cross-site request | CSRF protection works |

---

## 6. Explain How Attackers Exploit Cookies

### A. Session hijacking

What is it?

An attacker steals a valid session ID and reuses it to impersonate the victim.

Example:

Victim's cookie:

```http
Cookie: session_id=abc123
```

Attacker replays the stolen value:

```http
GET /account HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

Impact:
- Unauthorized account access.
- Exposure of personal information.
- Unauthorized transactions.

Prevention:
- HTTPS and Secure cookies.
- HttpOnly.
- Session rotation.
- Server-side expiry and revocation.

### B. Session fixation

What is it?

An attacker causes a victim to authenticate using a session identifier known to the attacker.

Attack flow:

1. Attacker obtains or sets a session identifier.
2. Attacker tricks the victim into using that session.
3. Victim logs in.
4. If the application does not rotate the session ID, the attacker may reuse it.

Prevention:
- Generate a new session ID after authentication.
- Reject attacker-controlled session identifiers.
- Use secure session management.

### C. Cross-Site Request Forgery (CSRF)

What is it?

An attacker tricks an authenticated victim's browser into sending an unwanted request to a trusted website.

Example:

The victim is logged in to a banking application. An attacker tricks the victim into visiting a malicious website that submits a money-transfer request.

Because browsers automatically attach eligible cookies, the application may receive the victim's authentication cookie.

Prevention:
- CSRF tokens.
- SameSite cookies.
- Origin and Referer validation.
- Re-authentication for sensitive actions.
- Do not use GET for state-changing operations.

### D. XSS-based cookie theft

What is it?

An attacker injects JavaScript into a trusted website.

If the authentication cookie is not HttpOnly, the injected JavaScript may read it.

Example:

```javascript
document.cookie
```

Impact:
- Session theft.
- Account takeover.

Prevention:
- HttpOnly.
- Context-aware output encoding.
- Input validation where appropriate.
- Content Security Policy.
- Secure development practices.

Remember: HttpOnly stops direct JavaScript access to the cookie, but XSS can still perform actions as the victim.

### E. Cookie tossing

What is it?

An attacker-controlled or compromised subdomain sets a cookie with the same name as a legitimate application cookie, potentially creating duplicate cookies.

Example:

A trusted application uses:

```http
Set-Cookie: session_id=legitimate
```

A compromised subdomain attempts to set:

```http
Set-Cookie: session_id=attacker_value; Domain=example.com; Path=/
```

Depending on cookie scope and server parsing behavior, duplicate cookie names can create ambiguity.

Prevention:
- Use host-only cookies.
- Prefer the `__Host-` prefix for sensitive cookies where supported.
- Avoid ambiguous duplicate cookie names.
- Parse cookies safely on the server.

---

## 7. Recommend Secure Cookie Configurations

### Recommended session cookie

```http
Set-Cookie: __Host-session=random_secure_value; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

### Why use these attributes?

| Attribute | Reason |
|---|---|
| `__Host-` | Enforces host-only cookie restrictions in supporting browsers |
| `Secure` | Sends cookie only over HTTPS |
| `HttpOnly` | Prevents direct JavaScript access |
| `SameSite=Lax` | Reduces CSRF exposure while allowing common navigation flows |
| `Path=/` | Makes the cookie available throughout the host |
| `Max-Age=1800` | Sets a 30-minute browser lifetime |

The `__Host-` prefix requires:
- Secure attribute.
- Path=/.
- No Domain attribute.

### Additional server-side protections

- Use cryptographically secure random session IDs.
- Rotate session IDs after login.
- Invalidate sessions on logout.
- Enforce session expiry on the server.
- Use CSRF tokens for state-changing operations.
- Never store passwords or sensitive personal data directly in cookies.
- Avoid logging session tokens.
- Apply appropriate access control on every protected endpoint.

Note: Cookie expiry in the browser does not automatically invalidate a server-side session. The server must enforce expiry and revocation independently.

---

## 8. Understand Browser Behavior and Modern Cookie Standards

### A. SameSite cookies

SameSite controls whether a browser sends a cookie in cross-site request contexts.

There are three main values.

**SameSite=Strict**

- Cookie is generally sent only in same-site contexts.
- Not sent on an initial cross-site navigation.
- Provides stronger CSRF mitigation but may affect user experience.

Example:

A user clicks a link from an external website to open their account. The initial request generally does not include a Strict cookie.

**SameSite=Lax**

- Cookie is sent in same-site contexts.
- Generally allows cross-site top-level navigation using safe methods such as GET.
- Generally blocks cross-site POST requests and cross-site subresource requests.

Example:

A user clicks a link from another website to open an application. The Lax cookie is generally included in the top-level GET navigation.

**SameSite=None**

- Allows cross-site cookie sending when other browser policies permit it.
- Requires Secure in modern browsers.
- Often used for cross-site embedded or federated flows.

Example:

An application embedded in another site may need cross-site cookie behavior.

Important: Browser privacy protections may still block or partition third-party cookies even when SameSite=None is configured.

### B. Same-site vs Same-origin

These concepts are different.

**Same-origin:** Requires the same scheme, hostname and port.

**Same-site:** Generally depends on the scheme and registrable domain.

Example:

- `https://app.example.com`
- `https://api.example.com`

These are different origins but generally same-site.

This distinction matters because SameSite cookies do not provide complete protection against attacks originating from a compromised sibling subdomain.

### C. First-party vs Third-party cookies

**First-party cookie:**

A cookie associated with the website the user is directly visiting.

Example: A session cookie set by `shop.example.com` while visiting that website.

**Third-party cookie:**

A cookie used in a third-party context, such as a tracker or embedded service from another site.

Modern browsers increasingly restrict third-party cookies through blocking or partitioning mechanisms.

### D. Cookie prefixes

**`__Secure-`**

Requires the Secure attribute in supporting browsers.

**`__Host-`**

Requires:
- Secure
- Path=/
- No Domain attribute

It helps prevent subdomains from setting a competing parent-domain cookie with the same prefixed name.

### E. Partitioned cookies (CHIPS)

CHIPS stands for Cookies Having Independent Partitioned State.

It allows a cookie to be partitioned by the top-level site, helping prevent a third party from sharing the same cookie state across unrelated websites.

Example:

An embedded payment provider can have separate cookie state when embedded on different websites.

A typical example:

```http
Set-Cookie: widget_session=abc123; Secure; SameSite=None; Partitioned
```

Browser support and privacy behavior can vary.

---

## 9. Practical Interview Scenario

**Interviewer:** You are testing an e-commerce website. How will you assess cookie security?

**Answer:**

First, I log in to the application through Burp Suite and inspect the login response. I look for the Set-Cookie header and review Secure, HttpOnly, SameSite, Domain, Path and expiry attributes.

Next, I inspect authenticated requests to understand how the application uses the cookie. I test whether removing or modifying the session ID prevents access.

I also test session fixation by checking whether the session ID changes after login. I verify session invalidation by logging out and replaying the old cookie.

Then I assess CSRF protection by checking SameSite configuration, CSRF tokens and Origin validation. I also review whether XSS could expose the session cookie.

Finally, I recommend Secure, HttpOnly and an appropriate SameSite value, host-only cookie scope, session rotation, server-side expiration and logout invalidation.

I report confirmed security impact rather than treating every missing cookie attribute as an exploitable vulnerability.

---

## 10. Quick Revision Before Interview

| Topic | Key point |
|---|---|
| Cookie | Maintains state between HTTP requests |
| Set-Cookie | Server creates or updates a cookie |
| Cookie header | Browser sends eligible cookies |
| Secure | HTTPS only |
| HttpOnly | Prevents direct JavaScript access |
| SameSite | Controls cross-site cookie sending |
| Domain | Controls eligible hosts |
| Path | Controls eligible URL paths |
| Session hijacking | Attacker reuses stolen session |
| Session fixation | Victim authenticates with attacker-known session |
| CSRF | Attacker tricks browser into sending an authenticated request |
| XSS cookie theft | JavaScript reads a cookie without HttpOnly |
| Cookie tossing | Duplicate or competing cookies create ambiguity |
| Burp Proxy | Intercept and inspect HTTP traffic |
| Burp Repeater | Modify and replay requests |
| Session rotation | Generate a new session ID after authentication |
| Session invalidation | Reject old sessions after logout or revocation |
| CHIPS | Partitioned cookie storage |

## 11. Six-Step Interview Answer Framework

For any cookie-related security question, structure your answer like this:

1. **What is it?** – Define the concept.
2. **How does it work?** – Explain the browser-server flow.
3. **Show an HTTP example.** – Demonstrate the request or response.
4. **How would an attacker exploit it?** – Explain the attack scenario and impact.
5. **How would you test it?** – Explain the practical Burp Suite workflow.
6. **How would you fix it?** – Recommend secure configuration and server-side controls.

**Final tip:** Don't just memorize cookie attributes. Be ready to explain what happens in the browser, what the server validates, what an attacker can achieve, and how you would prove the issue during a security assessment.

**2 authentication cookie**
cookie that carries or represents authentication credentials used by an application to establish the user's authenticated identity.

