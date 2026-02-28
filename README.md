# Web Application Security Assessment

Comprehensive security assessment of a web application using Burp Suite as an intercepting proxy.

The analysis focused on identifying common web vulnerabilities and evaluating their security impact.

---

## Tools Used

- Burp Suite (intercepting proxy)
- Kali Linux
- Firefox (manual proxy configuration)

---

## Vulnerabilities Identified

1. Open Redirect
2. Reflected XSS
3. IDOR (Insecure Direct Object Reference)
4. Broken Access Control (profile manipulation)
5. Unauthorized data exposure
6. Insecure session handling visualization
7. Session cookie without Secure flag
8. Debug mode information disclosure
9. Server header information leakage

---

## Technical Findings

### Open Redirect
Manipulation of redirect parameter allowed redirection to external malicious domains.

### Reflected XSS
User-controlled parameter reflected in HTML without sanitization, enabling JavaScript injection.

### IDOR
Modification of resource IDs in intercepted requests allowed unauthorized access to restricted resources.

### Cookie Misconfiguration
Session cookie lacked Secure attribute, allowing potential session hijacking over HTTP.

### Debug Exposure
Application running with DEBUG enabled exposed internal framework configuration.

---

## Security Impact

The vulnerabilities identified affect:

- Confidentiality
- Integrity
- Authentication
- Session management
- User privacy

---

## Mitigation Recommendations

- Strict input validation and sanitization
- Proper backend authorization checks
- Use of UUIDs instead of sequential IDs
- Enforce HTTPS and Secure cookies
- Disable DEBUG in production
- Remove sensitive server headers

---

## Purpose

This project demonstrates practical web security testing, vulnerability identification, exploitation methodology, and mitigation analysis.
