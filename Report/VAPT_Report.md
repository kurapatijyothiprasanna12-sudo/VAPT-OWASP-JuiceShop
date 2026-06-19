# Vulnerability Assessment and Penetration Testing (VAPT) Report

## Project Information

**Project Title:** Vulnerability Assessment and Penetration Testing of OWASP Juice Shop

**Assessor:** Your Name

**Platform:** Kali Linux

**Target Application:** OWASP Juice Shop

**Assessment Date:** (Enter Date)

---

# 1. Executive Summary

A Vulnerability Assessment and Penetration Testing (VAPT) exercise was conducted against the OWASP Juice Shop web application hosted locally within a controlled laboratory environment. The assessment aimed to identify security weaknesses, analyze risks, and recommend mitigation measures.

The assessment included reconnaissance, service enumeration, web application analysis, vulnerability identification, and security review using Kali Linux security tools.

---

# 2. Scope

Target: OWASP Juice Shop

URL: http://localhost:3000

Environment: Local Lab Environment

---

# 3. Tools Used

* Kali Linux
* Nmap
* Burp Suite
* Docker
* OWASP Juice Shop

---

# 4. Methodology

1. Information Gathering
2. Service Enumeration
3. Vulnerability Identification
4. Security Analysis
5. Risk Assessment
6. Reporting

---

# 5. Findings
## Finding 1: Open Web Service Port

### Severity

Low

### Description

Nmap reconnaissance identified TCP port 3000 open on the target host. The port hosts the OWASP Juice Shop web application.

### Evidence

Nmap scan output showed:

Port 3000/tcp open.

### Impact

Exposed services may provide attackers with information regarding available applications and services.

### Recommendation

Limit unnecessary exposed services and implement network access controls where appropriate.
## Finding 2: Missing HTTP Security Headers

### Severity

Medium

### Description

During HTTP response analysis using Burp Suite, several recommended security headers were absent from server responses.

Headers reviewed include:

* Content-Security-Policy (CSP)
* X-Frame-Options
* Strict-Transport-Security (HSTS)

### Impact

Missing security headers can increase exposure to attacks such as Cross-Site Scripting (XSS), Clickjacking, and protocol downgrade attacks.

### Recommendation

Implement the following headers:

* Content-Security-Policy
* X-Frame-Options
* Strict-Transport-Security
* X-Content-Type-Options
# Evidence Collected

## Screenshot 1

OWASP Juice Shop Homepage

Description:
Verified successful deployment of OWASP Juice Shop on localhost:3000.

---

## Screenshot 2

Nmap Basic Scan

Command:
nmap localhost

Description:
Identified open TCP ports on the target application.

---

## Screenshot 3

Nmap Service Detection

Command:
nmap -sV localhost

Description:
Performed service and version detection on identified services.

---

## Screenshot 4

Nmap Aggressive Scan

Command:
nmap -A localhost

Description:
Performed advanced reconnaissance including service detection and NSE script execution.

---

## Screenshot 5

Burp Suite HTTP History

Description:
Captured and analyzed HTTP requests and responses between client and web application.
# Conclusion

A Vulnerability Assessment and Penetration Testing (VAPT) exercise was successfully conducted on the OWASP Juice Shop application using Kali Linux.

The assessment involved reconnaissance using Nmap, HTTP traffic analysis using Burp Suite, and identification of security weaknesses. Multiple findings were documented, including exposed web services and missing security headers.

The project provided practical experience in vulnerability assessment, web application security testing, traffic interception, and report writing. Appropriate recommendations have been provided to mitigate the identified risks and improve the overall security posture of the application.
