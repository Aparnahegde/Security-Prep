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

**2 authentication cookie**
cookie that carries or represents authentication credentials used by an application to establish the user's authenticated identity.

