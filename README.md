# FUTURE_CS_01

# Vulnerability Assessment Report

---

## Overview

This repository contains a Vulnerability Assessment Report created as part of an internship and learning task. The assessment was conducted on a public demo website using a strictly read-only approach to identify visible security weaknesses and document them in a clear and professional manner.

The final report is exported as a PDF and includes supporting screenshots and tool outputs.

---

## Target Website

- Public test website  
- Assessment Type: Read-only vulnerability assessment  

---

## Tools Used

- Nmap – Used to identify exposed services and open ports  
- OWASP ZAP – Used to scan the web application for security issues using passive scanning  
- Browser Developer Tools – Used to inspect HTTP headers and cookies  
- WhatWeb / Wappalyzer – Used for technology identification  

---

## Key Findings

- No HTTPS enabled  
- Server version disclosure  
- Missing security headers  
- Absence of CSRF protection  
- Insecure cookie configuration  
- Outdated JavaScript libraries  

---

## Repository Contents

- Report.pdf  
- Evidence folder (Screenshots and tool outputs)  
- README.md  

---

## Disclaimer

This project was completed for educational purposes only on a public test environment. No exploitation, disruption, or unauthorized access was performed.
Establish a regular patch management and security review process.
