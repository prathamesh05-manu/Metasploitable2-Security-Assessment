#  Security Assessment - Metasploitable2

<p align="center">
  <img src="https://img.shields.io/badge/Project-Cybersecurity%20Assessment-0A66C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Target-Metasploitable%202-CC3333?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-238636?style=for-the-badge" />
</p>

<p align="center">
  <b>A practical security assessment involving reconnaissance, network scanning, vulnerability identification, risk analysis, and remediation.</b>
</p>

---

##  Project Overview

This project presents a structured cybersecurity assessment of a deliberately vulnerable **Metasploitable 2 virtual machine**, conducted using Kali Linux in an isolated virtual lab environment.

The assessment focuses on understanding the security posture of a target system through information gathering, host discovery, port scanning, service enumeration, vulnerability research, and evidence-based security analysis.

Multiple security tools were used to identify exposed services, outdated software, insecure configurations, and potential attack surfaces. The identified weaknesses were documented with supporting evidence, their potential security impacts were assessed, and appropriate remediation measures were recommended.

The project follows a practical vulnerability assessment workflow, emphasizing systematic testing, accurate documentation, and responsible security practices.

##  Project Objectives

- Perform passive reconnaissance and information gathering.
- Identify active hosts and exposed network services.
- Conduct TCP port scanning and service/version detection.
- Enumerate FTP, SMB, and HTTP services.
- Research known vulnerabilities and associated CVEs.
- Investigate additional exposed services and insecure configurations.
- Document findings with technical evidence and security impact.
- Recommend appropriate mitigation and remediation measures.

##  Lab Environment

| Component | Configuration |
|---|---|
| Assessment Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization | VMware Workstation |
| Network Configuration | Host-only Network |
| Target IP Address | `192.168.222.129` |
| Assessment Type | Vulnerability Assessment |

### Tools and Technologies

| Tool | Purpose |
|---|---|
| Nmap | Host discovery, port scanning, service detection, and NSE scripts |
| WHOIS | Domain registration and ownership information |
| DNS Utilities | DNS record enumeration and resolution |
| crt.sh | SSL/TLS certificate and subdomain investigation |
| WhatWeb | Web technology fingerprinting |
| Nikto | Web server security scanning |
| SearchSploit | Known vulnerability and exploit research |
| FTP / SMB Utilities | Service enumeration and configuration analysis |

##  Assessment Methodology

The assessment was performed in multiple phases to ensure systematic coverage of the target environment.

### Phase 1 – Passive Reconnaissance

Initial information gathering was performed using publicly available sources without directly exploiting or modifying the target system.

Activities included:

- WHOIS lookup to examine domain registration information.
- DNS enumeration to identify A, MX, NS, and TXT records.
- Search engine queries to identify publicly indexed resources.
- Certificate transparency investigation using crt.sh.
- Identification of associated subdomains through certificate records.

**Outcome:** Collected domain-related information, DNS records, and publicly visible subdomain references to understand the information exposure associated with the reconnaissance target.

### Phase 2 – Host Discovery and Network Scanning

The isolated lab network was examined to identify active systems and determine the exposed network services of the target.

Activities included:

- Network discovery using Nmap.
- Initial TCP port scanning.
- Comprehensive port enumeration.
- Service and version detection.
- Default NSE script-based enumeration.
- Operating system detection where supported by available responses.

**Outcome:** Identified the target host at `192.168.222.129` and discovered 23 open TCP ports, revealing multiple services requiring further investigation.

### Phase 3 – Service Enumeration and Vulnerability Research

Selected services were examined to identify outdated software, insecure configurations, and known security weaknesses.

**FTP Assessment**
- Investigated the FTP service running on port 21.
- Identified the vsFTPd 2.3.4 version.
- Conducted vulnerability research using SearchSploit.
- Examined the known backdoor vulnerability CVE-2011-2523.

**SMB Assessment**
- Enumerated SMB-related services on ports 139 and 445.
- Examined available service information and configuration details.
- Investigated potential security weaknesses using Nmap scripts.

**Web Server Assessment**
- Identified web technologies using WhatWeb.
- Conducted web server security checks using Nikto.
- Investigated directory indexing and publicly accessible PHP configuration information.

**Outcome:** Identified software-related vulnerabilities and web server misconfigurations, which were documented for further risk assessment.

### Phase 4 – Additional Service Investigation

Additional exposed services were investigated as part of the assessment challenge.

The selected services were:

- **Port 1524 – Root Bind Shell:** Investigated the service identified by Nmap as a Metasploitable root shell.
- **Port 23 – Telnet:** Examined the availability of an unencrypted remote access service.
- **Port 2049 – NFS:** Investigated exported network file system directories and their access configuration.

**Outcome:** Identified additional security concerns involving exposed privileged access, insecure remote communication, and potentially over-permissive NFS exports.

---

##  Security Findings and Vulnerability Assessment

The assessment resulted in six documented security findings.

| ID | Identified Finding | Affected Service | Classification |
|---|---|---|---|
| F-01 | vsFTPd 2.3.4 Backdoor Vulnerability | FTP – 21 | CVE-2011-2523 |
| F-02 | Directory Indexing Enabled | HTTP – 80 | CWE-548 |
| F-03 | PHP Configuration Information Disclosure | HTTP – 80 | CWE-200 |
| F-04 | Exposed Root Bind Shell | 1524 | Insecure Service Exposure |
| F-05 | NFS Root Directory Exported to All Hosts | NFS – 2049 | Insecure Configuration |
| F-06 | Unencrypted Telnet Communication | Telnet – 23 | Cleartext Communication |

### F-01 – vsFTPd 2.3.4 Backdoor Vulnerability

**Severity:** Critical  
**CVE:** CVE-2011-2523  
**CVSS v3.1:** 9.8

The FTP service running on port 21 was identified as vsFTPd 2.3.4. Further vulnerability research identified a known backdoor vulnerability associated with this software version.

**Security Impact:** The vulnerability can potentially allow unauthorized remote command execution and compromise of the affected system.

**Recommended Remediation:**
- Replace the vulnerable FTP software with a secure, maintained version.
- Disable unnecessary FTP services.
- Restrict access to file transfer services.
- Monitor network activity for suspicious connections.

### F-02 – Directory Indexing Enabled

**Severity:** Configuration Weakness  
**CWE:** CWE-548

The web server exposed directory listings in locations including `/icons/`, `/doc/`, and `/test/`.

**Security Impact:** Directory indexing can disclose filenames, directory structures, and potentially sensitive resources that should not be publicly accessible.

**Recommended Remediation:**
- Disable directory listing in the web server configuration.
- Restrict access to sensitive directories.
- Review publicly accessible files and directories.

### F-03 – PHP Configuration Information Disclosure

**Severity:** Information Disclosure  
**CWE:** CWE-200

The publicly accessible `/phpinfo.php` page exposed PHP configuration and environment information.

**Security Impact:** Configuration details may assist an attacker in understanding the server environment and identifying additional weaknesses.

**Recommended Remediation:**
- Remove publicly accessible phpinfo pages from production systems.
- Restrict administrative and diagnostic resources.
- Review exposed configuration information.

### F-04 – Exposed Root Bind Shell

**Severity:** High-Risk Service Exposure  
**Affected Port:** 1524

Nmap service detection identified a bind shell associated with a Metasploitable root shell on port 1524.

**Security Impact:** An exposed privileged shell can create a serious unauthorized access risk if reachable by an attacker.

**Recommended Remediation:**
- Disable and remove unnecessary bind shell services.
- Restrict network access using firewall rules.
- Monitor exposed ports and privileged services.

### F-05 – NFS Root Directory Exported to All Hosts

**Severity:** High-Risk Configuration Weakness  
**Affected Port:** 2049

NFS enumeration using `showmount` identified the root directory (`/`) as an exported resource available to all hosts (`*`).

**Security Impact:** An overly broad export configuration may expose sensitive filesystem resources to unauthorized clients.

**Assessment Limitation:** The enumeration confirmed the export configuration but did not independently establish read or write access to the exported filesystem.

**Recommended Remediation:**
- Restrict NFS exports to trusted client systems.
- Avoid exporting the root filesystem.
- Apply appropriate access controls and permissions.
- Review NFS configuration regularly.

### F-06 – Unencrypted Telnet Communication

**Severity:** Security Configuration Weakness  
**Affected Port:** 23

The target system exposed a Telnet service, which does not provide encryption for communication.

**Security Impact:** Credentials and session information transmitted through Telnet may be exposed to network interception.

**Recommended Remediation:**
- Disable Telnet where it is not required.
- Replace Telnet with SSH.
- Restrict remote administrative access to trusted networks.

---

##  Assessment Summary

| Assessment Metric | Result |
|---|---|
| Target Hosts Identified | 1 assessment target |
| Open TCP Ports | 23 |
| Documented Security Findings | 6 |
| Critical CVE Identified | 1 |
| Challenge Services Investigated | 3 |
| Primary Assessment Platform | Kali Linux |

### Recommended Remediation Priority

1. **Critical:** Address the vsFTPd 2.3.4 backdoor vulnerability.
2. **High:** Remove the exposed root bind shell.
3. **High:** Restrict the NFS root directory export.
4. **Medium:** Replace unencrypted Telnet with SSH.
5. **Medium:** Restrict public access to PHP configuration information.
6. **Medium:** Disable unnecessary web directory indexing.

*Priorities represent the recommended remediation order for the identified lab findings, not independently assigned CVSS scores.*

##  Project Documentation & Resources

Explore the complete project documentation and supporting assessment evidence through the sections below.

| Resource | Description | Access |
|---|---|---|
|  **Project Report** | Complete security assessment report, findings, and remediation recommendations. | [View Report (PDF)](Project%20Report/Project%20Report%20%E2%80%93%20Security%20Assessment.pdf) |
|  **Screenshots** | Six screenshots documenting practical assessment activities and results. | [View Screenshots](Screenshots/) |
| **Technical Evidence** | Scan outputs, service enumeration results, and vulnerability analysis files. | [Explore Evidence](Evidence/) |
### Evidence Categories

| Category | Supporting Files |
|---|---|
| Network Scanning | `quick.txt`, `allports.txt`, `ver.txt`, `scripts.txt` |
| Reconnaissance | `whois.txt`, `dns-enumeration.txt` |
| FTP Assessment | `ftp_anon.txt`, `ftp_vuln.txt` |
| SMB Assessment | `smb_os.txt`, `smb_vuln.txt` |
| Web Assessment | `whatweb.txt`, `nikto.txt`, `web_findings.txt` |
| Vulnerability Research | `searchsploit_ftp.txt`, `searchsploit_apache.txt`, `searchsploit_samba.txt` |
| Additional Services | `challenge_1524.txt`, `challenge_telnet.txt`, `challenge_nfs.txt`, `challenge_findings.txt` |
| Consolidated Findings | `vulnerability_findings.txt`, `Task_4_findings` |
### Repository Documentation

- [Project Report Overview](Project%20Report/README.md)
- [Screenshot Documentation](Screenshots/README.md)
- [Technical Evidence Index](Evidence/README.md)


##  Key Learning Outcomes

Through this project, practical experience was gained in:

- Conducting structured reconnaissance and information gathering.
- Understanding network discovery and port scanning techniques.
- Identifying exposed services and outdated software.
- Performing service enumeration and vulnerability research.
- Interpreting scan results and security classifications.
- Understanding CVE, CVSS, and CWE references.
- Assessing security misconfigurations and potential impacts.
- Preparing evidence-based vulnerability reports.
- Recommending practical remediation measures.

##  Conclusion

This project demonstrates a structured approach to identifying and assessing security weaknesses in a deliberately vulnerable system.

By combining reconnaissance, network scanning, service enumeration, vulnerability research, and risk analysis, the assessment identified multiple weaknesses involving outdated software, exposed services, information disclosure, and insecure configurations.

The findings were documented with supporting evidence and remediation recommendations, providing practical exposure to the vulnerability assessment process and foundational cybersecurity testing methodologies.

---

##  Disclaimer

This project was conducted strictly for educational purposes in an isolated virtual lab environment using Metasploitable 2.

All testing was performed against the intentionally vulnerable lab target. The techniques and tools documented here should only be used on systems for which explicit authorization has been granted.

---

<p align="center">
  <b>Cybersecurity Mini Project | Vulnerability Assessment | Kali Linux</b>
  <br/>
  <sub>Documenting weaknesses. Understanding risks. Improving security.</sub>
</p>
