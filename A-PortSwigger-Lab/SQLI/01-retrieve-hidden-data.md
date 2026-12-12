# SQL Injection – Retrieval of Hidden Data

**What is this lab?**  
A PortSwigger Apprentice lab demonstrating SQL Injection in a product category filter.

**What is available?**
- GET endpoint: `/filter`
- Vulnerable parameter: `category`
- Database table: `products`
- Hidden records: Unreleased products (`released = 0`)

**What is exploited?**  
The attacker manipulates the `category` parameter to bypass the original SQL filtering condition and retrieve unreleased products.

**Proof of Concept (PoC)**

```sql
'+OR+1=1--
``
before`
<img width="1213" height="579" alt="Screenshot from 2026-12-12 11-58-18" src="https://github.com/user-attachments/assets/b01efb62-2d75-4a58-809a-2c578a0f339c" />

after 
<img width="1270" height="854" alt="Screenshot from 2026-12-12 11-57-25" src="https://github.com/user-attachments/assets/d74b5471-28d8-494e-b0b0-451e807ba956" />

**Result:** The injected condition bypasses the intended filter, allowing hidden products to appear.

**Lab Link:**  
https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data
