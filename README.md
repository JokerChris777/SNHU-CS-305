# SNHU-CS-305
SNHU Software Security Portfolio

Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a financial services company that manages sensitive client data, such as personal identification and financial records. The main issue was that the company used outdated software without modern security features. To address this, they needed to update their web applications to support secure data transmission (HTTPS/TLS) and strong input validation. These changes would help prevent data breaches and ensure compliance with regulations.

What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

To find vulnerabilities, it is important to use a systematic method, such as a Static Analysis Security Testing (SAST) tool. The team did well by spotting easy-to-fix issues like hard-coded passwords and weak encryption, for example, replacing MD5 with SHA-256. Secure coding is important because fixing bugs during development costs much less than dealing with a breach later. Good software security protects a company’s reputation and finances. For financial firms, security builds customer trust, and even one data leak can cause legal trouble and lost clients.
Which part of the vulnerability assessment was challenging or helpful to you?

A significant challenge in vulnerability assessment is distinguishing between false positives and genuine threats. One of the most valuable aspects of the process is the dependency check, which identifies vulnerabilities in third-party libraries through Software Composition Analysis (SCA). Although developers may not author these components, they remain responsible for their security.

How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

The best way to secure systems is to use several layers of protection, known as Defense in Depth. I set up secure communication with TLS/SSL, added input checks to stop SQL injection, and used cryptographic hashing for sensitive data. For future projects, I plan to use tools like OWASP Dependency-Check or Snyk to automatically identify vulnerabilities and the OWASP Top 10 list to determine which risks to address first.

How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

To maintain application functionality while enhancing security, I adhered to a structured refactoring workflow. During regression testing, I executed existing functional tests to confirm that the core logic remained unchanged. Following refactoring, I conducted automated scanning using SAST tools to verify that no new vulnerabilities, such as logic flaws or exposed endpoints, were introduced during the process.

What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Going forward, these practices are essential: Use Maven or Gradle to keep libraries updated automatically. For encryption, never create your own solutions; always use trusted libraries like JCA (Java Cryptography Architecture). Make parameterized queries and prepared statements your default coding habit.

Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

If you are preparing a portfolio or getting ready for an interview, consider showing your Vulnerability Assessment Report or a before-and-after code comparison from this project. For the "Before," include the vulnerable code and explain how it could be exploited. For the "After," show your improved, secure code and the build report from a security scanner. This not only highlights your coding skills but also shows your commitment to keeping the organization's assets safe.
