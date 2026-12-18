# DVWA-web-application-Testing
PROJECT OVERVIEW
This project demonstrates a practical web application security assessment conducted against Damn Vulnerable Web Application (DVWA), an intentionally vulnerable web application designed for security training and testing. I will use Burp Suite Community Edition to intercept, inspect, modify and analyze HTTP requests and responses. The main objective is to understand common web application vulnerabilities, evaluate their potential security impact, document evidence and recommend appropriate measures. testing is performed in an authorized DVWA training environment.

PROBLEM STATEMENT
Web applications are frequently exposed to security threats due to inadequate input validation, weak authentication mechanisms, insecure session management and improper handling of user requests.
These weaknesses can expose sensitive information, compromise user accounts and allow unauthorized access to application resources.
This project uses DVWA as a controlled environment to investigate common web application vulnerabilities and evaluate how different security configurations affect application security.

PROJECT OBJECTIVES
Configuration of Burp Suite as an intercepting proxy. Capturing and analyzing HTTP requests and responses. Identifying common web application vulnerabilities. Evaluating authentication and session management. Test input validation and injection vulnerabilities. Examining file handling and access control mechanisms. Evaluate security configurations and HTTP headers. Compare vulnerability behavior across DVWA security levels. Document security findings and recommended remediation.

TESTING ENVIRONMENT
kali linux- penetration testing workstation
Burp Suite Community Edition- HTTP interception and analysis
Damn Vulnerability Web Application- my target
Firefox-browser based testing
Github-project documentation and evidence management

VULNERABILITIES TESTED
SQL injection
XSS reflected
XSS stored
Brute Force attack
File upload 

ENVIRONMENT PREPARATION
Set up the DVWA application.
Access the application through the local browser.
Configure the testing environment.

Phase 2: SECURITY CONFIGURATION
Select Low security level.
Repeat the assessment under Medium security.
Repeat the assessment under High security.

Phase 3: VULNERABILITY ASSESSMENT
Identify vulnerable application modules.
Examine HTTP requests and responses.
Test application input handling.

Observe application behaviour under different security levels.

Phase 4: FINDINGS
Under low security DVWA was very vulnerable
Under medium securty DVWA was just vulnerable although the HTTP request were many being sent to burp
Under high security the tests were being restricted and was unable to find vulnerabilities
the vulnerabilities detected under low and medium security were : SQL injection,Command Injection,Cross-site-scripting (stored and reflected),file upload,bruteforce

Phase 5: Recommendations

Propose appropriate remediation measures.

Identify improvements to application security.

Document the final assessment.


