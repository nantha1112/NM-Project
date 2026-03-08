# Network Management Cybersecurity Project

## Project Title

Replace and modernize legacy VPN architectures with a cloud-native Zscaler Zero Trust solution to reduce attack surface and lateral movement.

---

## Project Overview

This project focuses on improving network security by replacing traditional VPN architecture with a modern **Zero Trust security model using Zscaler**.

Traditional VPN solutions allow users to connect directly to the internal network after authentication. This creates security risks such as large attack surfaces and lateral movement inside the network.

The **Zero Trust model** verifies every user and device before granting access to applications.

This project demonstrates:

* Web application vulnerability analysis
* Vulnerability scanning using Nessus
* Concept of Zscaler Zero Trust architecture

---

## Project Stages

### Stage 1 – Web Vulnerability Analysis

In this stage we analyze web application vulnerabilities using a practice vulnerable website.

Practice website used:
http://www.itsecgames.com

Using browser developer tools and OWASP Top 10 guidelines we identified several vulnerabilities such as:

* Missing security headers
* Invalid certificate configuration
* API vulnerabilities
* TLS protocol issues
* Denial of service risks

These vulnerabilities were documented with description, business impact, and recommended security solutions.

---

### Stage 2 – Vulnerability Scanning Using Nessus

In this stage we used the **Nessus vulnerability scanning tool** to identify security weaknesses in a target server.

Target website:
http://testfire.net

Target IP address:
65.61.137.117

Example vulnerabilities detected:

* TLS Version 1.0 Protocol Detection
* TLS Version 1.1 Deprecated
* Weak SSL encryption
* Missing HSTS security header
* HTTP server information disclosure

---

### Stage 3 – Zscaler Zero Trust Architecture

This stage explains the **Zero Trust security model using Zscaler Private Access (ZPA)**.

Traditional VPN security models allow users to access the entire internal network after login.

Zero Trust follows the principle:

**Never Trust, Always Verify**

In this model:

* User identity is verified
* Device security posture is checked
* Access policies are applied

Users are connected **only to the specific application they need**, not the entire network.

---

## Tools and Technologies Used

* Browser Developer Tools
* OWASP Top 10 Security Guidelines
* Nessus Vulnerability Scanner
* Zscaler Zero Trust Architecture
* Network Security Concepts

---

## Team Members

| S.No | Name                         | College                                                 | Contact                                                                 |
| ---- | ---------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1    | Nanthakumar C (2326J1871) | Bharathidasan College of Arts and Science – Ellispettai | [nanthakumar5856@gmail.com](mailto:nanthakumar5856@gmail.com)   |
| 2    | Bharani R (2326J1842)      | Bharathidasan College of Arts and Science – Ellispettai | [bharanir798@gmail.com](mailto:bharanir798@gmail.com)           |
| 3    | Gowrishankar S (2326J1851)   | Bharathidasan College of Arts and Science – Ellispettai | [gowridineshdineshgowri@gmail.com](mailto:gowridineshdineshgowri@gmail.com) |
| 4    | KESAVAN P K (2326J1856)      | Bharathidasan College of Arts and Science – Ellispettai | [pkkesavanvkannan@gmail.com](mailto:pkkesavanvkannan@gmail.com) |
| 5    | YUGESWARAN S (2326J1887)      | Bharathidasan College of Arts and Science – Ellispettai | [yugeshyugesh394@gmail.com](mailto:yugeshyugesh394@gmail.com) |

---

## Conclusion

This project helps in understanding web application vulnerabilities, vulnerability scanning techniques, and modern Zero Trust network security architecture.

By replacing legacy VPN infrastructure with Zscaler Zero Trust architecture, organizations can significantly improve network security and reduce cyber threats.
