# vulnerability assessment


Customer and needs

Artemis Financial is a financial consultancy firm that draws retirement plans, investment plans and insurance. The company needed to make its activities more contemporary and defend itself against the external hacking hazard to its RESTful web API. The principal security objectives were the uproarious of delicate financial information, the aim to discover flaws in the application and dependencies, and adhere to postulates of secure communication.

Client Needs Interpretation

Encryption of communications is key to client confidence and regulatory compliance. Artemis Financial is likely to make international financial deals and secure protocols become all the more important. External security threats refer to SQL injection, cross-site, and the man-in-the-middle attacks. The requirements resulting out of modernization included updating the libraries used in open-source, securing the API, and ensuring the use of latest encryption standards.

Areas of Security Reviewed

Based on Vulnerability Assessment Process Flow Diagram, I determined and explained the following areas of security:

Authorization and authentication

Dependencies and third party libraries

Data in transit

Input validation

Configuration management

Manual Review Results

I examined Project One Code Base manually and found vulnerabilities using hardcoded credentials, outdated protocols under SSL/TLS protocols, lack of input validation and poor error handlers that revealed stack traces. There were seven issues that were recorded with their places and possible effects.

Static Testing Results

The dependency-check plugin of the Maven framework was incorporated and used against the code base. It showed some old dependencies, and known CVEs. Each vulnerability was captured giving its vulnerability code, a description, and suggested remedying steps.

Mitigation Plan

A plan was drafted on how to resolve the vulnerabilities based on the manual review and the static testing. Measures laid out were replacing compromised encryption programs with AES-256 or SHA-256, updating libraries to more secure versions, validation of all inputs, enforcing the use of HTTPS/TLS 1.3 and error handling.

Supplies, Instrumentation and Best Methods
Maven dependency-check plugin, OWASP Top 10, Eclipse, and Java were used to conduct a static analysis of the code, and review this code. Industry best practices including secure defaults, defense in depth, and frequent patching have been used to develop the mitigation plan.

The value to the future employers

This project proved that I can review and analyze codes on vulnerabilities, apply automated security testing tool, and come up with effective plans to fix the vulnerabilities. It demonstrates my expertise in securing codes, security vulnerability testing, and implementation of best practices in software development and the information security profession.

Repository Link

(https://github.com/Froyli)


