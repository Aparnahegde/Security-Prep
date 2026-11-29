## What is a Proxy Server?

A **proxy server** is an intermediary server between a client (such as a browser) and a destination server. It receives requests from the client, forwards them to the destination server and returns the response to the client.

Instead of communicating directly with the destination server, the client communicates through the proxy server.

### How does a Proxy Work?

1. A user sends a request from their browser.
2. The request reaches the proxy server.
3. The proxy forwards the request to the destination server.
4. The destination server processes the request and sends a response to the proxy.
5. The proxy forwards the response back to the user.

### Why do we use a Proxy?

- **Privacy:** Can hide the client's IP address from the destination server.
- **Access Control:** Restricts access to certain websites or resources.
- **Monitoring:** Allows organizations to monitor network traffic.
- **Caching:** Stores frequently requested content to improve performance.
- **Security:** Can inspect and filter incoming and outgoing traffic.

### Types of Proxy

**1. Forward Proxy**

A forward proxy sits between the client and the internet. It forwards client requests to external servers.

Example: An organization uses a proxy to control which websites employees can access.

**2. Reverse Proxy**

A reverse proxy sits between clients and backend servers. It receives client requests and forwards them to the appropriate backend server.

Example: Nginx acts as a reverse proxy and forwards incoming requests to application servers.

### Security Engineer's Perspective

As a security engineer, I use proxies to:

- Inspect HTTP and HTTPS traffic.
- Identify sensitive information exposed in requests and responses.
- Analyze authentication and session cookies.
- Identify insecure headers and configurations.
- Test application vulnerabilities.
- Monitor and filter suspicious traffic.

For example, Burp Suite acts as an intercepting proxy. It sits between the browser and the web application, allowing security testers to inspect and modify HTTP requests and responses.

### Conclusion

A proxy acts as an intermediary between two systems. It can provide privacy, access control, traffic monitoring, caching and security depending on its type and configuration.



## Web Server vs Application Server

A **web server** is responsible for handling HTTP/HTTPS requests from clients and serving web content, mainly static resources such as HTML, CSS, JavaScript and images.

An **application server** is responsible for executing business logic, processing dynamic requests, handling application functionality and interacting with databases.

**Examples of Web Servers:**
- Apache HTTP Server
- Nginx
- Microsoft IIS

**Examples of Application Servers:**
- Apache Tomcat
- JBoss/WildFly
- Oracle WebLogic
- IBM WebSphere

### How do they work together?

For example, consider an online banking application.

1. When a user opens the website, the browser sends an HTTP request to the web server.
2. The web server handles the incoming request.
3. If the request is for static content, the web server serves it directly.
4. If the request requires dynamic processing, the web server forwards it to the application server.
5. The application server executes the business logic, validates user input, performs authentication and communicates with the database.
6. It generates the response and sends it back through the web server to the client.

### Security Engineer's Perspective

As a security engineer, I focus on different security aspects at both layers.

**Web Server Security:**
- Check for outdated server versions and known CVEs.
- Identify information disclosure through HTTP response headers.
- Verify TLS configuration and supported protocols.
- Check security headers such as HSTS, CSP and X-Content-Type-Options.
- Identify directory listing and exposed sensitive files.
- Check for HTTP request smuggling and server misconfigurations.

**Application Server Security:**
- Test authentication and authorization mechanisms.
- Identify SQL injection and command injection vulnerabilities.
- Check session management and cookie configurations.
- Test for insecure deserialization.
- Identify broken access control and IDOR vulnerabilities.
- Check exposed administrative interfaces and default credentials.
- Verify application dependencies and server configurations.

### Conclusion

The main difference is that a web server primarily handles HTTP communication and serves web content, whereas an application server executes application logic and processes dynamic requests.

Both are important from a security perspective because vulnerabilities in either layer can affect the security of the entire application.
