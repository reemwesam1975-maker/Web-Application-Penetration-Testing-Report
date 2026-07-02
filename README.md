# Web Application Penetration Testing Report

## 📌 Executive Summary
This repository contains a comprehensive penetration testing report conducted on a target web application to identify and mitigate critical security vulnerabilities, ranging from misconfigurations to critical Remote Command Execution (RCE).

## 🛠️ Tools & Methodology Used
* **Information Gathering & Port Scanning:** Nmap
* **Vulnerability Scanning:** Nikto v2.5.0
* **Analysis & Exploitation:** Manual verification of path traversal and web shells.

## 🚨 Key Findings & Discovered Vulnerabilities
1. **Remote Command Execution (RCE):** Critical execution flaws via backdoor files.
2. **PHP Backdoors Detected:** Discovered web shells hidden within application paths (e.g., WordPress themes/assets).
3. **Directory Traversal (///etc/hosts):** Path traversal flaw allowing unauthorized system file reads.
4. **Missing Security Headers:** Absence of `X-Frame-Options` and `X-Content-Type-Options` (Clickjacking & MIME sniffing risks).
5. **Information Disclosure:** Server-status exposure and ETags information leakage (CVE-2003-1418).

## 🔒 Remediation Applied
* Implemented proper Apache configuration fixes (disabling ETags, restricting `/server-status`).
* Added secure response headers (`SAMEORIGIN`, `nosniff`).
* Removed malicious web shells and recommended source code input validation.

## 📂 Repository Contents
* `Penetration_Test_Report.pdf`: The full technical assessment and detailed remediation guide.
