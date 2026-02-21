# Web Application Security Testing using OWASP DVWA

## Project Overview
This project demonstrates web application security testing using DVWA (Damn Vulnerable Web Application). The objective is to identify common vulnerabilities such as SQL Injection and Cross-Site Scripting (XSS) and understand how they affect web application security.

## Tools Used
- XAMPP (Apache, MySQL)
- DVWA (Damn Vulnerable Web Application)
- Web Browser (Google Chrome)
- Windows Operating System

## Vulnerability 1: SQL Injection

### Description
SQL Injection is a vulnerability that allows attackers to manipulate database queries by injecting malicious SQL code into input fields.

### Test Input Used
' OR '1'='1

### Result
The application displayed multiple user records without proper authentication. This confirms that the application is vulnerable to SQL Injection.

### Proof
Screenshot saved in screenshots/sql-injection.png

### Mitigation
- Use prepared statements
- Validate user input
- Use parameterized queries
- Avoid direct database query concatenation

---

## Vulnerability 2: Cross-Site Scripting (XSS)

### Description
Cross-Site Scripting (XSS) allows attackers to inject malicious scripts into web pages, which can execute in the victim’s browser.

### Test Input Used
<script>alert("XSS")</script>

### Result
A popup alert appeared in the browser, proving that the application is vulnerable to XSS.

### Proof
Screenshot saved in screenshots/xss.png

### Mitigation
- Validate user input
- Encode output data
- Use secure coding practices
- Implement input sanitization

---

## Conclusion
This project successfully demonstrated basic web application security testing using DVWA. It showed how SQL Injection and XSS vulnerabilities can be exploited and highlighted the importance of secure coding practices to prevent such attacks.

## Author
Shiny Harshika Gandham