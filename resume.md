---
layout: default
title: Resume
---

<div class="page-header-image">
    <img src="{{ '/assets/images/professional-banner.png' | relative_url }}" alt="Professional Resume" class="header-banner">
    <div class="header-overlay"></div>
</div>

<div class="resume-download">
    <a href="{{ '/assets/documents/Michael_Elizarov_CV.pdf' | relative_url }}" class="download-button" download>
        <svg class="download-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="7 10 12 15 17 10"></polyline>
            <line x1="12" y1="15" x2="12" y2="3"></line>
        </svg>
        Download PDF Version
    </a>
</div>

# 👨‍💻 Michael Elizarov
**SIEM Engineer | Detection Engineer | Threat Hunter | CTI Analyst | Incident Responder | Instructor**

---

## 📞 Contact Information

- **Phone:** +972-50-590-5990
- **Email:** [michaelelizarov15@gmail.com](mailto:michaelelizarov15@gmail.com)
- **LinkedIn:** [michael-elizarov](https://linkedin.com/in/michael-elizarov)
- **GitHub:** [michaelelizarov](https://github.com/michaelelizarov)
- **YouTube:** [@DataDevOps](https://youtube.com/@DataDevOps)
- **Credly:** [michael-elizarov](https://credly.com/users/michael-elizarov)

---

## 🗣️ Languages

- **Hebrew:** Native
- **English:** Professional working proficiency

---

## 💼 Professional Summary

Cybersecurity researcher and technical intelligence analyst with **10+ years of experience** in governmental and military organizations, specializing in vulnerability research, threat analysis, and enterprise SIEM management. Expert in daily CVE tracking, exploit/POC code analysis, and building automated systems for vulnerability research. Proven experience managing MSSP for **60 governmental entities** with **15TB daily data volume**, implementing AI/ML models for threat detection, and developing **hundreds of detections** mapped to MITRE ATT&CK. Experienced in Red Team operations, penetration testing, malware analysis, and reverse engineering.

---

## 🔬 Cyber Research & Technical Intelligence

### 🐛 **Vulnerability & Threat Research:**
- **Daily tracking** of new CVEs, security bulletins, and exploit POCs from diverse sources (NVD, CISA, GitHub, Twitter/X, threat intel feeds)
- **In-depth analysis** of **hundreds of CVEs** and POCs, including understanding vulnerability impacts, attack vectors, and detection/mitigation strategies
- **Developed automated system** for CVE collection, processing, and enrichment from NVD and CISA, with integration to SIEM and ServiceNow
- **Execution and analysis of POCs** in lab environments (weekly/monthly), including adaptation and extension of existing exploits
- **Built research labs** (VMware Workstation, Docker) with vulnerable environments for practice (DVWA, Metasploitable, custom setups)
- **Consumption of technical intelligence** from open-source (MISP, AlienVault OTX), commercial (Recorded Future, CrowdStrike), and governmental sources (CERT-IL, US-CERT, CYMON)

### 🦠 **Malware Analysis & Reverse Engineering:**
- **Static and dynamic analysis** of **5-10 malware samples** as part of research projects and advanced training
- Tools used: **Sysinternals Suite, PEStudio, CFF Explorer, Binary Ninja, Volatility, WinDbg**
- **Analysis of executables** (PE/ELF), identifying obfuscation techniques, and mapping IOCs
- **Dynamic analysis** with Process Monitor, Procmon, and Wireshark during malware execution
- **Writing YARA rules** for specific malware families

### 🌐 **Protocol Research:**
- **Identifying malicious protocol usage:** C2 over DNS, data exfiltration over HTTP, anomalous SMB/RDP traffic
- **Analysis of suspicious packet captures** with Wireshark and Zeek
- **Writing Zeek/Suricata signatures** for identifying unique attack patterns
- **Analysis of encrypted protocols:** TLS inspection, certificate analysis, SSL/TLS anomaly detection

### 🤖 **Big Data Analytics & AI/ML:**
- **Management and analysis** of **15TB daily data** from enterprise SIEM systems with **300+ data sources**
- **Implementation of ML/AI models** (Splunk MLTK) for anomaly detection and abnormal behavior: supervised/unsupervised learning, behavioral analytics, malware classification
- **Advanced threat detection** using anomaly detection, with proven success in catching threats missed by regular detections
- **Development of complex queries** combining correlation, aggregation, statistical analysis, and threat pattern identification

---

## 🛠️ Tool Development & Automation

### ⚙️ **Research & Security Automation:**
- **Developed dozens of tools** in Python, PowerShell, Bash for vulnerability tracking, exploit analysis, IOC enrichment, and research statistics
- **Automated IOC Enrichment system** integrating VirusTotal, AbuseIPDB, MISP, and internal databases, processed **tens of thousands of IOCs**
- **ServiceNow integration** for automated triage, ticketing, and workflow management
- **Deep Reconnaissance Automation Tool** (GitHub): production-ready Python framework for comprehensive security assessments with **40+ industry tools**
- **Development of supporting systems** for advanced research and Big Data pipelines for extracting insights from technical intelligence

---

## 🎯 Detection Engineering & Threat Hunting

### 🔍 **Building Detections:**
- **Writing and implementing hundreds of detections** mapped to MITRE ATT&CK in KQL, SPL, and SQL
- **60% signature-based detections** and **40% behavioral/advanced detections** for identifying sophisticated attack techniques
- **Zero-day and emerging threat detection** in real-time, with documented success stories of catching APTs and malicious campaigns
- **Integration of threat intelligence** into detection development process

### 🎣 **Threat Hunting:**
- **Conducting proactive threat hunts** (hypothesis-driven, IOC-driven, behavioral hunting)
- **Identifying threats missed by automated detections**, including lateral movement, persistence mechanisms, and data exfiltration
- **Extracting research insights** from technical intelligence to improve coverage and identify blind spots

---

## 🔴 Offensive Security & Red Teaming

### ⚔️ **Offensive Experience:**
- **Advanced training** in Red Team Expert (480 hours, ThinkCyber international certifications) - **in progress**
- **Conducting offensive reconnaissance** and attack simulations to validate detection coverage
- **Experience in Active Directory attacks:** Kerberoasting, Pass-the-Hash, Golden Ticket, lateral movement
- **Using C2 frameworks:** Metasploit, Empire, including automation of attack chains
- **Application penetration testing:** Web application exploitation (similar to Mr. Robot machine), vulnerability assessment
- **Building attack labs** for practice and complete attack simulations: recon → initial access → privilege escalation → lateral movement

---

## 💼 Professional Experience

### 🏢 **2018 – Present: National Digital Directorate**
**Role: Enterprise SIEM Manager, Detection Engineer & Red Team | Team Lead (3 team members)**

#### 🛡️ **Leading Enterprise SIEM – MSSP for 60 Governmental Entities:**
- **Architecture and management** of enterprise SIEM system in multi-cloud environments (AWS, GCP) with **300+ data sources** and **15TB daily data**
- **24/7 monitoring**, threat detection, and alert management for 60 government ministries, full MSSP scope
- **Participation in incident response** for critical incidents, including APT attacks, ransomware, and data breaches
- **Development of playbooks/runbooks** for SOAR system and automation of response processes

#### 🔬 **Vulnerability & Threat Research:**
- **Daily tracking** of new CVEs, exploit POC analysis, and understanding vulnerability impacts on the organization
- **Building automation systems** for CVE collection, enrichment, and integration with detection and patching processes
- **Consumption of technical intelligence** from governmental (CERT-IL, CYMON) and open sources to advance defenses
- **Writing reports and recommendations** for ministries based on research findings and threat analyses

#### 🎯 **Detection Engineering & Threat Hunting:**
- **Development of hundreds of detections** mapped to MITRE ATT&CK for cyber and fraud detection
- **Proactive threat hunting** with successful identification of threats missed by automated alerts
- **Implementation of ML/AI models** for detection anomalies, with proven success in identifying APT campaigns

#### 💻 **Development & Automation:**
- **Building tools in Python, PowerShell, Bash** for vulnerability research, IOC enrichment, and code analysis
- **IOC Enrichment system** with ServiceNow integration, processed tens of thousands of IOCs
- **Cloud integrations:** AWS CloudTrail, GCP Security Command Center, GuardDuty

#### ⚔️ **Offensive Security:**
- **Offensive reconnaissance** and attack simulations to validate detections
- **Exploitation testing** to validate coverage and identify vulnerabilities

---

### 🎓 **2025: John Bryce College**
**Role: Cybersecurity Defense Instructor (Adjunct)**

- **Teaching Cyber Defense course** for **one year** to **20-30 students**
- **Topics:** Communication protocols, Windows/Linux internals, malware analysis, detection engineering, Red Team methodologies
- **Building hands-on exercises:**
  - **Attack Lab:** Web application exploitation (Mr. Robot-style machine) with complete stages (recon → exploitation)
  - **Forensics Lab:** Investigating logs from ransomware and APT incidents with diverse data sources
- **Preparing course materials:** Presentations, vulnerable environments, offensive-to-defensive methodology

---

### ✈️ **2014 – 2017: Israeli Air Force**
**Role: Network Manager & Team Lead | Technical Intelligence Unit (High Classification)**

- **Management of secured network infrastructure and servers** in classified systems
- **Experience in SIGINT systems** and network security monitoring
- **Working with classified threat intelligence** and coordinating with security teams
- **Managing technical team** and leading critical projects

---

## 🎓 Education & Professional Training

### 🎓 **Academic Education:**
- **2021 – 2024:** Bachelor's Degree (B.A.), Information Systems Management – Jerusalem Academic Center

### 📚 **Advanced Training (2018-2025):**

#### 🦠 **Malware Analysis & Reverse Engineering:**
- **TrainSec:** Windows Internals Master (70 hours) + EDR Internals, Research & Development (40 hours)
- **TrainSec:** Malware Analysis on Steroids (17 hours) + Malware Analysis and Development (24 hours)

#### 🔴 **Red Team & Offensive Security:**
- **John Bryce:** Red Team Expert (480 hours, 5 ThinkCyber international certifications) – **in progress**

#### ☁️ **Cloud & SIEM:**
- **Fast Lane:** Logging/Monitoring in Google Cloud (40 hours) + Chronicle Fundamentals (40 hours)
- **Fast Lane:** Networking in Google Cloud (40 hours) + Managing Google Cloud's Apigee API (40 hours)
- **TeraSky:** The Complete Data Analytics using Splunk (55 hours)
- **Sela:** Azure & Big Data (40 hours) + Elasticsearch (20 hours)

#### 💻 **Automation & Development:**
- **John Bryce:** Windows PowerShell (40 hours) + Windows PowerShell Part 2 (40 hours)
- **Yaniv Arad:** Full Stack Development (40 hours)

#### 🏗️ **Infrastructure & Management:**
- **TeraSky:** Kubernetes (42 hours)
- **John Bryce:** Linux Fundamentals and Basic Administration (40 hours)
- **College of Management:** Network Administration – MCP/MCSA/MCSE (800 hours)

#### 🔒 **Information Security:**
- **John Bryce:** Cyber Security Defender (425 hours, 2016-2017)
- **Cloud Security Alliance:** Cloud Security Knowledge (self-study)

---

## 💻 Technical Skills

### 💻 **Programming & Scripting Languages:**
- **KQL, SPL, SQL** (Advanced level – writing complex queries)
- **Python, PowerShell, Bash** (Tool development and automation)
- **C#, .NET, Batch** (Basic-intermediate level)

### 📊 **SIEM & Big Data Systems:**
- **Splunk** (Enterprise Security, MLTK, dashboards, alerts)
- **Chronicle** (Google Security Operations)
- **Elasticsearch, Kibana**

### ☁️ **Infrastructure & Cloud:**
- **AWS:** CloudTrail, GuardDuty, Security Hub, EC2, S3, IAM
- **GCP:** Security Command Center, Cloud Logging, Cloud Monitoring
- **Kubernetes, Docker, VMware, Proxmox**

### 🔧 **Security & Research Tools:**
- **Offensive:** Metasploit, Burp Suite, Empire, Reconnaissance frameworks
- **Detection:** Velociraptor, Sysmon, Auditd, Zeek (Bro), Suricata
- **Malware Analysis:** Sysinternals Suite, PEStudio, CFF Explorer, Binary Ninja, IDA (basic), Volatility, WinDbg
- **Forensics:** FTK, Scalpel, bulk_extractor, Autopsy
- **YARA, Sigma, MITRE ATT&CK**

### 🌐 **Protocols & Operating Systems:**
- **OS:** Windows Internals (advanced), Linux (advanced)
- **Protocols:** HTTP/S, SMB, RDP, DNS, TLS, and packet-level traffic analysis

---

## 🏆 Professional & Community Activity

### 👥 **Managing Splunk Israel Community:**
- **Manager of "Splunk Israel" group** with **800+ members**
- **Organizing 2-3 meetups** with presentations on detection engineering, threat hunting, and SIEM automation
- **Delivering technical talks** on SIEM engineering and threat intelligence topics

### 📺 **YouTube Channel – DataDevOps:**
- **8 technical videos** on Splunk engineering
- **20 subscribers, ~50 views per video**
- Content: Technical walkthroughs, advanced labs, best practices

### 💻 **GitHub:**
- **Deep Reconnaissance Automation Tool:** Production-ready Python framework with 40+ tools for comprehensive security assessments
- Additional tools for automation, IOC enrichment, and SIEM queries

### 🏆 **Bug Bounty & CTF:**
- **Reporting vulnerabilities** to companies and organizations through responsible disclosure
- **Participation in CTF competitions**

---

## 📜 Certifications

- **Red Team Expert** – ThinkCyber (5 international certifications, in progress)
- **Cyber Security Defender** – John Bryce
- **MCP/MCSA/MCSE** – Microsoft Network Administration
- **Windows Internals Master, EDR Internals, Malware Analysis** – TrainSec
- **Chronicle Fundamentals, GCP Logging/Monitoring** – Fast Lane

<div class="certifications-badge">
    <p>View detailed certifications and training on <a href="https://linkedin.com/in/michael-elizarov" target="_blank">LinkedIn</a> | <a href="https://credly.com/users/michael-elizarov" target="_blank">Credly</a></p>
</div>

---

## 🌟 Unique Strengths

✅ **10+ years of experience** in governmental and military organizations with high security clearance  
✅ **Active vulnerability research:** Daily CVE tracking, POC analysis, lab building  
✅ **Full MSSP experience** for 60 governmental entities with 15TB/day  
✅ **Tool development & automation:** Dozens of tools in Python/PowerShell for research and security  
✅ **AI/ML in SIEM:** Implementing models for threat detection with proven success  
✅ **Detection Engineering:** Hundreds of detections mapped to MITRE ATT&CK  
✅ **Threat Hunting:** Proactive hunts with identification of APTs and advanced campaigns  
✅ **Offensive mindset:** Red Team training, attack simulations, exploitation testing  
✅ **Teaching:** Instructor at John Bryce, building offensive and forensic labs  
✅ **Community leadership:** Managing Splunk Israel (800+ members), meetups and presentations

---

## 📧 Contact

For professional inquiries, please visit my [contact page]({{ '/contact' | relative_url }}) or reach out via [LinkedIn](https://linkedin.com/in/michael-elizarov).

