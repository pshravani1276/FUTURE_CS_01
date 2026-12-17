# Web Application Security Assessment — OWASP Juice Shop

A web application security assessment of **OWASP Juice Shop**, an intentionally vulnerable application designed for security training and testing. This project documents an OWASP ZAP scan, summarizes the alerts observed, and recommends practical remediation steps.

> **Scope and authorization:** Testing was performed against the OWASP Juice Shop training application. Do not run security scans against systems without explicit authorization.

## Project objective

The objective was to identify common web security weaknesses and configuration issues using an industry-standard dynamic application security testing (DAST) tool, then communicate the findings in a concise assessment report.

## Tools and methodology

- **Primary tool:** OWASP ZAP (Zed Attack Proxy)
- **Testing approach:** Automated and passive scanning
- **Reference framework:** OWASP Top 10 (2021)
- **Areas observed:** HTTP security headers, cross-domain configuration, third-party script inclusion, server responses, cache directives, and information disclosure

Automated scanner alerts are indicators for investigation. They should be manually validated and contextualized before being treated as confirmed exploitable vulnerabilities.

## Assessment summary

The scan reported **9 alerts**, with findings ranging from Low to Medium risk, alongside informational observations.

| Alert observed | Reported severity / type |
|---|---|
| Content Security Policy (CSP) Header Not Set | Medium |
| Cross-Domain Misconfiguration | Review required |
| Cross-Domain JavaScript Source File Inclusion | Low |
| Server Leaks Version Information | Review required |
| Strict-Transport-Security Header Not Set | Review required |
| Timestamp Disclosure — Unix | Review required |
| Information Disclosure — Suspicious Comments | Review required |
| Modern Web Application | Informational |
| Re-examine Cache-control Directives | Review required |

Severity labels above reflect the project scan notes; confirm each alert in the original ZAP report and target configuration before assigning a final risk rating.

## Selected findings and recommendations

### 1. Content Security Policy (CSP) header not set

- **Reported risk:** Medium
- **OWASP category:** A05:2021 — Security Misconfiguration
- **Why it matters:** Without a CSP, the browser has fewer restrictions on which sources may load scripts, styles, and other resources. This can increase the impact of certain injection attacks.
- **Recommendation:** Define a restrictive Content-Security-Policy based on the application's required resources. Start with report-only mode, review violations, then enforce the policy.

### 2. Cross-domain JavaScript source inclusion

- **Reported risk:** Low
- **OWASP category:** A05:2021 — Security Misconfiguration
- **Why it matters:** Loading executable scripts from third-party sources introduces a dependency on those providers and their delivery infrastructure.
- **Recommendation:** Minimize third-party scripts, use Subresource Integrity (SRI) where supported, and restrict permitted script sources through CSP.

### 3. Server version information disclosure

- **Why it matters:** Detailed server version banners can help an attacker identify potentially outdated components.
- **Recommendation:** Reduce unnecessary version details in HTTP response headers and error pages, and keep server components patched.

### 4. HTTP Strict Transport Security (HSTS) header not set

- **Why it matters:** Browsers may not be instructed to prefer HTTPS for future connections.
- **Recommendation:** For production sites served entirely over HTTPS, configure an appropriate Strict-Transport-Security policy after validating HTTPS coverage and subdomain readiness.

## Prioritized improvement plan

1. Review and implement a suitable Content Security Policy.
2. Ensure HTTPS is correctly configured and enable HSTS where appropriate.
3. Reduce unnecessary server-version disclosure.
4. Review third-party JavaScript dependencies and add SRI where feasible.
5. Inspect cache-control behavior and remove unintended comments or timestamp disclosures.
6. Manually validate scanner alerts and document evidence, affected URLs, impact, and remediation verification.

## Report

The repository includes the assessment report:

- [FUTURE_CS_01.pdf](./FUTURE_CS_01.pdf)

## Skills demonstrated

- Web application security testing
- OWASP Top 10 awareness
- OWASP ZAP scanning and alert interpretation
- Security-header assessment
- Vulnerability documentation and remediation recommendations

## Project details

- **Project:** Web Application Security Testing
- **Target:** OWASP Juice Shop (training application)
- **Tool:** OWASP ZAP
- **Assessment date in report:** January 8, 2026

---

This is a learning and assessment project, not a certification of the target's security or a claim that every automated alert was manually exploited or independently verified.
