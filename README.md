# -FUTURE_CS_01
This repository contains a vulnerability assessment conducted using OWASP ZAP. It includes scan results, identified security risks, and recommended fixes for common web application vulnerabilities such as open redirects, CSRF issues, insecure cookies, and missing security headers.
Executive Summary

This repository contains a professional vulnerability assessment conducted on http://www.vulnweb.com/
 as part of a cybersecurity training assignment (2026).

The objective of this assessment was to evaluate the publicly exposed attack surface of the web application using strictly passive, non-intrusive techniques. The testing approach adhered to ethical guidelines and excluded any exploitation, denial-of-service attempts, authentication bypass, or malicious interaction with the target system.

The assessment identified multiple security weaknesses, including configuration issues, outdated components, and missing protective controls, which could increase the application's exposure to cyber threats if deployed in a production environment.

Assessor Information

Name: MUCHARLA SRI HARSHITHA
Program: Cyber Security – Future Interns
Task: Vulnerability Assessment Report (2026)

Scope of Engagement
In Scope

Publicly accessible web pages

HTTP response headers

Cookie configuration analysis

Port and service exposure (passive scan)

Client-side script review

Technology fingerprinting

Out of Scope

Active exploitation

SQL injection attempts

Authentication bypass

Brute-force attacks

Denial-of-Service (DoS)

Any activity that could disrupt services

This engagement followed a strictly read-only methodology.

Tools & Methodology

The assessment was conducted using industry-recognized tools:

Nmap – Port scanning and service identification

OWASP ZAP (Passive Scan Mode) – Web application vulnerability detection

Browser Developer Tools – Header and cookie inspection

WhatWeb / Wappalyzer – Technology stack identification

Testing methodology aligned with basic principles from the OWASP Web Security Testing Guide (WSTG), focusing on passive reconnaissance and configuration review.

 Key Findings Summary
High Risk

Absence of HTTPS encryption (Port 80 only)

Open Redirect vulnerability

Outdated JavaScript library (AngularJS 1.0.6)

Medium Risk

Server version disclosure (nginx 1.19.0)

Missing Anti-CSRF protection

Missing Content Security Policy (CSP)

Missing Anti-Clickjacking headers

Informational

Limited exposed ports (999 filtered ports)

These findings indicate weaknesses in secure configuration, dependency management, and defensive security controls.

Recommended Remediation Actions

To improve the security posture, the following actions are recommended:

Implement HTTPS with SSL/TLS and enforce HTTP → HTTPS redirection.

Enable and configure port 443 securely.

Suppress server version disclosure (server_tokens off;).

Upgrade outdated JavaScript libraries to supported versions.

Implement Anti-CSRF tokens in all state-changing forms.

Configure security headers (CSP, X-Frame-Options).

Apply secure cookie attributes (HttpOnly, Secure, SameSite).

Establish a regular patch management and security review process.
