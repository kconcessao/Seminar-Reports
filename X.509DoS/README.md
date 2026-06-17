# Seminar_Report_X.509DoS
## X.509DoS: Exploiting and Detecting Denial-of-Service Vulnerabilities in Cryptographic Libraries using Crafted X.509 Certificates
### Abstract

This repository contains the Seminar Report based on the original research work by Bing Shi, Wenchao Li, Yuchen Wang, Xiaolong Bai, and Luyi Xing.

**X.509DoS** is a class of Denial-of-Service (DoS) attacks, which arise from parsing of malicious X.509 digital certificates by vulnerable cryptographic libraries in target systems. While cryptographic flaws have received extensive focus in earlier research, resource-exhaustion vulnerabilities during certificate parsing have often been overlooked. 

The authors have analyzed several certificate processing stages, namely **ASN.1 decoding, finite field arithmetic, and X.509 path validation**, to identify vulnerabilities that attackers can exploit to craft malicious X.509 certificates. They highlight **10 DoS risks**, grouped by whether they **exhaust CPU, consume memory, or cause crashes**. 

Their automated tool, ***X.509DoSTool***, determined **18 new vulnerabilities** and identified **12 known CVEs**. The vulnerabilities can arise from failures to detect cycles during path validation, insufficient size constraints in nested ASN.1 objects of the X.509 certificate, and the lack of exit conditions in loops. Their work encourages the community to go beyond standards and textbooks, as these may not guarantee the secure development and use of cryptographic libraries.

> ***Learning Outcome***:
>
> A malicious X.509 certificate can stall the entire system.
>
> As cryptography evolves, research on availability risks must evolve too!

### Reference Links
+ Original Research Paper: https://www.usenix.org/conference/usenixsecurity25/presentation/shi-bing
+ Author's Website: https://www.x509dos.com
+ Github Repository: https://github.com/roadicing/x509dostool
