# OWASP Juice Shop - Web Application Security Assessment

## Project Overview

This repository contains the security assessment report and findings from testing the **OWASP Juice Shop** web application.

The objective of this task was to perform a basic vulnerability assessment and identify common web application security issues.

## Application Tested

**OWASP Juice Shop**

Official Website:
https://demo.owasp-juice.shop/

Official Repository:
https://github.com/juice-shop/juice-shop

## Testing Scope

The following vulnerabilities were tested:

- Cross-Site Scripting (XSS)
- SQL Injection
- Security Misconfiguration
- Weak Password Storage

## Tools Used

- Google Chrome Developer Tools
- OWASP Juice Shop
- Browser Security Testing Techniques

## Vulnerability Assessment Results

| Vulnerability | Status |
|---|---|
| Cross-Site Scripting (XSS) | ✅ Found |
| SQL Injection | ❌ Not Found |
| Security Misconfiguration | ❌ Not Found |
| Weak Password Storage | ❌ Not Found |

## Findings Summary

### 1. Cross-Site Scripting (XSS)

Status: Found

A JavaScript injection test was performed on input fields. The application accepted malicious scripts, showing that input validation and output encoding need improvement.

**Recommendation:**
- Validate user input
- Sanitize data
- Apply Content Security Policy (CSP)

---

### 2. SQL Injection

Status: Not Found

Basic authentication testing was performed using SQL injection payloads. No unauthorized access or database errors were observed.

**Recommendation:**
- Use prepared statements
- Use parameterized queries

---

### 3. Security Misconfiguration

Status: Not Found

Security headers and application responses were checked.

Observed security headers:

- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN

No sensitive information disclosure was detected.

---

### 4. Weak Password Storage

Status: Not Found

Browser Local Storage and Session Storage were checked for exposed passwords or sensitive authentication data.

No plaintext credentials were found.

**Recommendation:**
- Store passwords using strong hashing algorithms
- Never store plaintext passwords

---

## Project Files
