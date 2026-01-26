Web Application Security Assessment - OWASP Juice Shop
🛡️ Executive Summary
This project outlines a comprehensive security posture assessment of the OWASP Juice Shop web application. The primary goal was to identify potential security flaws, including misconfigurations, information disclosure, and authentication weaknesses, using industry-standard automated scanning tools.

The assessment identified 9 security alerts, ranging from Low to Medium risk.

🛠️ Methodology
The security testing followed the OWASP Top 10 standard to ensure a thorough evaluation of common web vulnerabilities.


Primary Tool: OWASP ZAP (Zed Attack Proxy).


Scanning Mode: Automated and Passive Scanning.


Testing Scope: Evaluation of HTTP headers, cross-domain configurations, and server responses.

🔍 Key Findings
The automated scan generated the following alerts:


Content Security Policy (CSP) Header Not Set (Medium Risk) 


Cross-Domain Misconfiguration 


Cross-Domain JavaScript Source File Inclusion (Low Risk) 


Server Leaks Version Information 


Strict-Transport-Security Header Not Set 


Timestamp Disclosure - Unix 


Information Disclosure - Suspicious Comments 


Modern Web Application (Informational) 


Re-examine Cache-control Directives 

📋 Detailed Vulnerability Analysis
1. Content Security Policy (CSP) Header Not Set

Risk Level: Medium 


Category: A05:2021 - Security Misconfiguration 


Impact: Increases vulnerability to Cross-Site Scripting (XSS) and Clickjacking as the browser lacks instructions on trusted content sources.


Remediation: Define and implement a Content-Security-Policy HTTP header that allows only trusted sources.

2. Cross-Domain JavaScript Source File Inclusion

Risk Level: Low 


Category: A05:2021 - Security Misconfiguration 


Impact: If a third-party domain (e.g., cdnjs.cloudflare.com) is compromised, attackers could inject malicious code leading to data theft or XSS.


Remediation: - Use Subresource Integrity (SRI) attributes to match cryptographic hashes.

Implement a strict CSP to restrict script-serving domains.

🚀 Recommendations
To improve the security posture of the application, the following actions are prioritized:


Priority 1: Implement a robust Content Security Policy (CSP).


Priority 2: Mask server version information to prevent targeted software vulnerability attacks.


Priority 3: Utilize SRI hashes for all third-party JavaScript inclusions.


Intern: Shravani Suresh Patil 


Date: January 8, 2026 


Project: Web Application Security Testing
