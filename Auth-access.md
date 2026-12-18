# Authentication, Authorization and Access Control

**Domain:** Web Application Security
**Role:** Security Engineer / Application Security Engineer

## 1. AUTHENTICATION

### What is Authentication?

Authentication is the process of verifying the identity of a user, application or system.

It answers the question: **Who are you?**

Example:
When I log in to an application using my username and password, the application verifies my credentials to confirm my identity.

### How does it work?

1. User enters username and password.
2. Browser sends credentials to the server over HTTPS.
3. Server verifies the credentials against stored password hashes.
4. If credentials are valid, the server creates an authenticated session.
5. Server sends a session cookie to the browser.
6. Browser sends that cookie with subsequent requests.

### HTTP Example

Login request:

POST /login HTTP/1.1
Host: example.com
Content-Type: application/json

{
"username": "alice",
"password": "Password123"
}

Successful response:

HTTP/1.1 200 OK
Set-Cookie: sessionid=ABC123; Secure; HttpOnly; SameSite=Lax

### Common Authentication Vulnerabilities

1. Brute Force Attack:
   Attacker repeatedly tries different passwords to gain access.

2. Credential Stuffing:
   Attacker uses previously leaked username and password combinations.

3. Weak Password Policy:
   Application allows easily guessable passwords.

4. Session Hijacking:
   Attacker steals a valid session ID and attempts to use it to access the victim's account.

5. Session Fixation:
   Attacker attempts to make a victim authenticate using a session ID already known to the attacker.

6. Weak Password Reset:
   Attacker exploits insecure password recovery functionality.

7. MFA Bypass:
   Attacker bypasses or abuses multi-factor authentication mechanisms.

### What should a Security Engineer test?

- Check whether login has rate limiting.
- Test invalid login attempts.
- Check password reset functionality.
- Verify MFA enforcement.
- Check session expiration.
- Verify session IDs rotate after successful login.
- Check cookie attributes: Secure, HttpOnly and SameSite.

### Security Recommendations

- Use Argon2id or bcrypt for password hashing.
- Implement MFA.
- Apply rate limiting.
- Use secure session management.
- Regenerate session IDs after authentication.
- Use generic authentication error messages.

### Interview Explanation

"Authentication is the process of verifying a user's identity. For example, when a user enters their username and password, the server validates the credentials and creates an authenticated session. As a Security Engineer, I would test login security, password reset, MFA, brute-force protection and session management."

---

## 2. AUTHORIZATION

### What is Authorization?

Authorization determines what an authenticated user is allowed to access or perform.

It answers the question: **What are you allowed to do?**

Example:
In an application, an administrator can manage all users, whereas a normal customer can access only their permitted features.

### How does it work?

1. User authenticates successfully.
2. Application identifies the user's role and permissions.
3. User requests a resource or performs an action.
4. Server checks whether the user has the required permission.
5. Server allows or denies the request.

### HTTP Example

A normal customer attempts to access an admin endpoint.

GET /admin/dashboard HTTP/1.1
Host: example.com
Cookie: sessionid=user123

Expected response:

HTTP/1.1 403 Forbidden

The user is authenticated but does not have permission to access the admin dashboard.

### Common Authorization Vulnerabilities

1. Horizontal Privilege Escalation:
   A user accesses another user's resources at the same privilege level.

   Example: Alice accesses Bob's profile.

2. Vertical Privilege Escalation:
   A low-privileged user accesses higher-privileged functionality.

   Example: A customer accesses administrator functionality.

3. IDOR (Insecure Direct Object Reference):
   An attacker changes an object identifier and accesses another user's resource without proper authorization.

4. Missing Function-Level Access Control:
   The application fails to check whether a user has permission to execute a particular function.

5. Broken Access Control:
   The application does not correctly enforce access restrictions.

### What should a Security Engineer test?

- Check whether normal users can access admin endpoints.
- Test horizontal and vertical privilege escalation.
- Modify user IDs, account IDs and order IDs.
- Check whether users can access other users' data.
- Verify authorization checks on API endpoints.
- Check whether authorization is enforced on the server side.

### Security Recommendations

- Implement server-side authorization checks.
- Follow the principle of least privilege.
- Verify resource ownership.
- Enforce permissions on every sensitive request.
- Deny access by default.
- Never rely only on frontend restrictions.

### Interview Explanation

"Authorization determines what actions an authenticated user can perform. For example, a customer should not be able to access an admin dashboard. As a Security Engineer, I would test for IDOR, horizontal and vertical privilege escalation, missing function-level authorization and unauthorized API access."

---

## 3. ACCESS CONTROL

### What is Access Control?

Access Control is the mechanism used by an application to enforce authorization policies.

It ensures that users can access only the resources and functionalities they are permitted to use.

It answers the question: **How are permissions enforced?**

### Types of Access Control

1. RBAC – Role-Based Access Control
   Permissions are assigned based on user roles.

   Example:
   Admin: Read, Write, Delete.
   Manager: Read, Write.
   Customer: Read.

2. ABAC – Attribute-Based Access Control
   Access decisions depend on attributes such as department, location, user type or resource properties.

   Example:
   An employee can access documents belonging to their department.

3. DAC – Discretionary Access Control
   The resource owner decides who can access the resource.

   Example:
   A document owner shares a file with another user.

4. MAC – Mandatory Access Control
   Access is controlled using centrally enforced security policies and classifications.

   Example:
   Access to confidential documents depends on security clearance.

### Common Access Control Vulnerabilities

- Broken Access Control
- IDOR / BOLA
- Missing authorization checks
- Privilege escalation
- Forced browsing
- Mass assignment
- Unauthorized access to administrative functions

### What should a Security Engineer test?

- Check access permissions for different user roles.
- Test access to restricted endpoints.
- Modify object IDs in requests.
- Test access to other users' resources.
- Check whether hidden frontend buttons can be accessed through direct API requests.
- Verify that permissions are checked on the server side.

### Security Recommendations

- Implement centralized access control.
- Apply the principle of least privilege.
- Validate user permissions on every sensitive request.
- Verify ownership of requested resources.
- Deny access by default.
- Regularly review roles and permissions.

### Interview Explanation

"Access Control is the mechanism that enforces authorization policies. For example, an application should ensure that a customer can access only their own orders. As a Security Engineer, I would test role permissions, object ownership, restricted endpoints and server-side authorization enforcement."

---

## 4. DIFFERENCE BETWEEN AUTHENTICATION, AUTHORIZATION AND ACCESS CONTROL

| Concept        | Meaning                      | Question                  |
| -------------- | ---------------------------- | ------------------------- |
| Authentication | Verifies identity            | Who are you?              |
| Authorization  | Determines permissions       | What can you do?          |
| Access Control | Enforces access restrictions | How is access restricted? |

### Real-World Example

Consider an online banking application.

1. Authentication:
   I log in using my username and password.

2. Authorization:
   The application identifies me as a normal customer.

3. Access Control:
   The application allows me to view my own bank account but prevents me from viewing another customer's account.

---

## 5. BURP SUITE PRACTICAL TESTING

As a Security Engineer, I would use Burp Suite to test authentication and access control.

Testing procedure:

1. Create two test accounts: Alice and Bob.
2. Log in as Alice.
3. Capture requests using Burp Proxy.
4. Send interesting requests to Burp Repeater.
5. Identify parameters such as user_id, account_id and order_id.
6. Modify the object ID to reference Bob's resource.
7. Send the request and analyze the response.
8. Verify whether Alice can access or modify Bob's information.

Expected secure behaviour:
The application should deny unauthorized access.

Important:
A changed ID alone does not prove a vulnerability. Confirm that the resource belongs to another user and that access is not permitted.

---

## 6. IMPORTANT HTTP STATUS CODES

200 OK – Request successful.

302 Found – Redirect.

401 Unauthorized – Authentication is required or has failed.

403 Forbidden – Access is denied due to insufficient permissions.

404 Not Found – Resource not found or deliberately concealed.

---

## 7. IMPORTANT INTERVIEW QUESTIONS

Q1. What is the difference between authentication and authorization?

Answer:
Authentication verifies the identity of a user, whereas authorization determines what resources or actions the authenticated user is allowed to access.

Q2. Can an authenticated user still exploit an authorization vulnerability?

Answer:
Yes. A user can successfully log in but may still access another user's data or administrative functionality if authorization checks are missing or incorrectly implemented.

Q3. What is horizontal privilege escalation?

Answer:
It occurs when a user accesses another user's resources at the same privilege level.

Q4. What is vertical privilege escalation?

Answer:
It occurs when a low-privileged user gains access to functionality or resources belonging to a higher-privileged user.

Q5. What is IDOR?

Answer:
IDOR is a vulnerability in which an application exposes direct object references without properly checking authorization. An attacker may modify an identifier to access another user's data.

Q6. What is RBAC?

Answer:
Role-Based Access Control assigns permissions based on user roles, such as administrator, manager and customer.

Q7. Why should authorization checks happen on the server side?

Answer:
Because frontend restrictions can be bypassed. An attacker can directly send HTTP requests to backend endpoints. Therefore, the server must validate permissions for every protected request.

Q8. What is the principle of least privilege?

Answer:
Users should receive only the minimum permissions required to perform their assigned tasks.

Q9. What is session fixation?

Answer:
It is an attack where an attacker attempts to make a victim authenticate using a session ID already known to the attacker. Regenerating the session ID after authentication helps prevent this.

Q10. What is the difference between 401 and 403?

Answer:
401 indicates an authentication problem, whereas 403 indicates that access is denied due to insufficient permission.

---

