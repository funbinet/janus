<p align="center">
  <img src="janus.png" alt="JANUS" width="200"/>
</p>

<h1 align="center">JANUS</h1>

<p align="center">
  <b>Zero-Trust Network Architecture Assessment Suite</b>
</p>

<p align="center">
  <strong>GitHub:</strong> <a href="https://github.com/funbinet">github.com/funbinet</a> •
  <strong>License:</strong> Proprietary
</p>

<p align="center">
  <a href="mailto:funbinet@gmail.com">
    <img src="https://img.shields.io/badge/Contact-Email-blue?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

## Overview

**JANUS** (Zero-Trust Network Architecture Assessment Suite) is a professional-grade
security assessment framework designed to stress-test Zero-Trust implementations.
Built with Python and PyQt6, it provides a unified interface for conducting
comprehensive security assessments across five distinct operational phases.

Named after the Roman god of transitions and duality, JANUS examines both sides
of security boundaries—testing assumptions, validating controls, and quantifying
the true integrity of Zero-Trust architectures.

The application transforms complex multi-tool security workflows into an organized,
phase-based assessment experience with full session persistence, detailed logging,
and professional reporting capabilities.

---

## Core Purpose

JANUS addresses the fundamental challenges in Zero-Trust security validation:

- **Trust Assumptions**: Organizations assume Zero-Trust means "always secure"
- **Policy Gaps**: Conditional access policies often have logical bypass paths
- **Identity Weakness**: Tokens, sessions, and credentials leak in predictable ways
- **Mesh Blindness**: Service-to-service trust relationships are invisible
- **Incomplete Testing**: Traditional pentests don't stress-test ZT-specific controls

JANUS solves these by providing a systematic, phase-based approach to Zero-Trust
assessment with 50 specialized operational modes across 5 phases.

---

## Architecture & Design

### Five-Phase Methodology

| Phase | Codename | Purpose |
|-------|----------|---------|
| **Phase 1** | RECON | Reconnaissance & Target Enumeration |
| **Phase 2** | HARVEST | Identity & Token Extraction |
| **Phase 3** | CARTOGRAPH | Service Mesh & API Mapping |
| **Phase 4** | STRESS | Policy Circumvention Testing |
| **Phase 5** | IMPACT | Blast Radius & Damage Quantification |

### Unified Interface
- **Single Application**: One GUI for all 50 operational modes
- **Session Persistence**: Full session state saved per user
- **Visual Feedback**: Real-time output with animated execution indicators
- **Dual Theme**: Toggle between Green and Blue themes
- **PT Mono Font**: Consistent monospace typography throughout

### Tool Integration
- **5 Tools Per Phase**: 25 total integrated security tools
- **10 Modes Per Tool**: 50 total operational configurations
- **Cross-Phase Data**: Results exportable/importable between modes
- **Parameter Dialogs**: Each mode has dedicated input configuration

---

## Session Management

### User Authentication
- **Assessment Number**: Unique identifier format `JN###` (e.g., JN100, JN102)
- **User Credentials**: Name and password authentication
- **Session Isolation**: Each user's work stored in dedicated directory
- **Auto-Save**: Sessions saved on close, restored on login

### Session Directory Structure
```
~/.janus/
├── sessions/
│   ├── JN100/
│   │   ├── session.json          # Session state
│   │   ├── outputs/              # Execution outputs
│   │   ├── reports/              # Generated reports
│   │   └── imports/              # Cross-phase data
│   ├── JN101/
│   └── JN102/
└── config.json                   # Global configuration
```

---

## Phase 1: RECON (Reconnaissance)

**Goal**: Enumerate targets, discover attack surface, gather intelligence before engagement.

### Tools & Modes

| Tool | Mode | Function |
|------|------|----------|
| **Shodan CLI** | API Query | Search for exposed services by IP/domain |
| | Host Lookup | Detailed host information retrieval |
| | Vuln Search | CVE-based vulnerability queries |
| | Network Scan | Passive network enumeration |
| | Honeypot Check | Detect potential honeypots |
| | Org Search | Organization-based asset discovery |
| | SSL Cert Search | Certificate transparency queries |
| | Favicon Hash | Identify services by favicon hash |
| | Screenshot | Capture service screenshots |
| | Monitor | Continuous monitoring setup |
| **Subfinder** | Passive Enum | Passive subdomain enumeration |
| | Recursive | Multi-level subdomain discovery |
| | Wordlist | Dictionary-based enumeration |
| | Bruteforce | Active subdomain bruteforcing |
| | Provider Specific | Single provider enumeration |
| | Config Mode | Custom resolver configuration |
| | Output JSON | Structured JSON output |
| | Output CSV | Spreadsheet-compatible output |
| | Silent Mode | Minimal output operation |
| | Version Check | Provider API status check |
| **Amass** | Intel | Organization intelligence gathering |
| | Enum Passive | Passive-only enumeration |
| | Enum Active | Active DNS enumeration |
| | Enum Brute | Bruteforce enumeration |
| | Track | Domain change tracking |
| | Viz | Visualization output |
| | DB | Database management |
| | Config | Configuration management |
| | Script | Custom script execution |
| | DNS | Direct DNS queries |
| **theHarvester** | Email Harvest | Email address collection |
| | Subdomain Mode | Subdomain discovery |
| | Virtual Host | Virtual host enumeration |
| | DNS Brute | DNS bruteforcing |
| | Shodan Mode | Shodan integration |
| | DNS TLD | TLD expansion |
| | Screenshot | Target screenshots |
| | Google Dork | Google dorking queries |
| | LinkedIn | LinkedIn OSINT |
| | Full Harvest | Complete enumeration |
| **CTFR** | Cert Search | Certificate transparency lookup |
| | Domain Enum | Domain enumeration from certs |
| | Wildcard | Wildcard certificate analysis |
| | Org Filter | Organization-filtered search |
| | Date Range | Time-bounded searches |
| | Output JSON | JSON export |
| | Output TXT | Plain text export |
| | Verbose | Detailed output mode |
| | Silent | Minimal output mode |
| | API Mode | Direct API interaction |

---

## Phase 2: HARVEST (Identity Extraction)

**Goal**: Extract the digital identity of users—tokens, cookies, credentials, secrets.

### Tools & Modes

| Tool | Mode | Function |
|------|------|----------|
| **Kooky** | Chrome Cookies | Chrome browser cookie extraction |
| | Firefox Cookies | Firefox cookie extraction |
| | Edge Cookies | Edge browser cookies |
| | Safari Cookies | Safari cookie extraction |
| | All Browsers | Multi-browser extraction |
| | Domain Filter | Target-specific cookies |
| | Session Only | Session cookies only |
| | Persistent | Persistent cookies only |
| | JSON Export | Structured cookie output |
| | Netscape Export | Netscape format output |
| **TruffleHog** | Git History | Git commit history scanning |
| | Filesystem | Local filesystem scanning |
| | S3 Bucket | AWS S3 bucket scanning |
| | Docker Image | Container image scanning |
| | Github Org | GitHub organization scan |
| | Gitlab | GitLab repository scan |
| | Verified Only | High-confidence secrets only |
| | Entropy Mode | Entropy-based detection |
| | Regex Mode | Custom regex patterns |
| | JSON Output | Structured JSON output |
| **CloudEnum** | AWS Enum | AWS resource enumeration |
| | Azure Enum | Azure resource discovery |
| | GCP Enum | GCP resource enumeration |
| | Multi-Cloud | All cloud providers |
| | Bucket Hunt | Storage bucket discovery |
| | Keyword Mode | Keyword-based search |
| | Mutation Mode | Permutation enumeration |
| | Wordlist Mode | Custom wordlist scan |
| | Quick Scan | Fast enumeration |
| | Deep Scan | Comprehensive enumeration |
| **ScoutSuite** | AWS Audit | AWS configuration audit |
| | Azure Audit | Azure security audit |
| | GCP Audit | GCP security audit |
| | Multi-Cloud | All providers audit |
| | Local Config | Local credential scraping |
| | HTML Report | HTML report generation |
| | JSON Export | Raw data export |
| | Rule Filter | Specific rule testing |
| | Service Filter | Service-specific audit |
| | Exception Mode | Known exception handling |
| **LaZagne** | All Modules | Complete credential harvest |
| | Browser Module | Browser credentials |
| | Mail Module | Email client credentials |
| | Database Module | Database credentials |
| | Sysadmin Module | Admin tool credentials |
| | Wifi Module | Wireless credentials |
| | Memory Module | Memory credential extraction |
| | Chat Module | Messaging app credentials |
| | Git Module | Git credential extraction |
| | JSON Export | Structured output |

---

## Phase 3: CARTOGRAPH (Service Mapping)

**Goal**: Map service mesh topology, API relationships, and trust boundaries.

### Tools & Modes

| Tool | Mode | Function |
|------|------|----------|
| **istioctl** | Proxy Config | Sidecar proxy configuration |
| | Secret Dump | TLS certificate extraction |
| | AuthZ Check | Authorization policy check |
| | Mesh Status | Service mesh health |
| | Envoy Stats | Envoy proxy statistics |
| | Debug Mode | Debug information |
| | Analyze | Configuration analysis |
| | Dashboard | Web dashboard launch |
| | Kiali | Kiali integration |
| | Export | Configuration export |
| **jwt_tool** | Decode | JWT token decoding |
| | Alg None | Algorithm none attack |
| | Key Confusion | RS/HS confusion attack |
| | Null Sig | Null signature test |
| | Crack | Secret key cracking |
| | Forge | Token forging |
| | Inject | Claim injection |
| | Time Attack | Expiration manipulation |
| | Kid Inject | KID header injection |
| | Full Scan | All attack vectors |
| **grpcurl** | List Services | Service enumeration |
| | Describe | Method description |
| | Call Method | Direct method invocation |
| | Reflection | Server reflection query |
| | TLS Mode | TLS connection testing |
| | Insecure | Non-TLS connections |
| | Metadata | Header injection |
| | JSON Input | JSON request body |
| | Proto File | Protobuf file mode |
| | Verbose | Detailed output |
| **step-cli** | Cert Inspect | Certificate inspection |
| | SPIFFE Parse | SPIFFE ID extraction |
| | CA Info | CA chain information |
| | Key Info | Key material analysis |
| | Fingerprint | Certificate fingerprinting |
| | Verify | Certificate validation |
| | Bundle | Certificate bundling |
| | Sign | CSR signing (test) |
| | Renew | Certificate renewal |
| | Revoke | Revocation checking |
| **kube-hunter** | Internal | Internal network scan |
| | Network | Network policy testing |
| | Pod | Pod security assessment |
| | API Server | API server exposure |
| | RBAC | RBAC misconfiguration |
| | Secrets | Secret exposure testing |
| | Container | Container breakout |
| | Active | Active exploitation |
| | Passive | Passive enumeration |
| | Full Hunt | Complete assessment |

---

## Phase 4: STRESS (Policy Testing)

**Goal**: Challenge conditional access, bypass policies, test human factors.

### Tools & Modes

| Tool | Mode | Function |
|------|------|----------|
| **Curl** | Header Spoof | X-Forwarded-For injection |
| | Method Override | HTTP method override |
| | Host Header | Host header injection |
| | CORS Test | CORS policy testing |
| | Cache Poison | Cache poisoning test |
| | Verb Tamper | HTTP verb tampering |
| | Cookie Inject | Cookie injection |
| | Auth Bypass | Authentication bypass |
| | Path Traverse | Path traversal testing |
| | Full Request | Complete request control |
| **ModHeader** | User-Agent | User-Agent manipulation |
| | Referer Spoof | Referer header spoofing |
| | Origin Spoof | Origin header spoofing |
| | Device Clone | Device fingerprint cloning |
| | OS Spoof | Operating system spoofing |
| | Browser Clone | Browser identity cloning |
| | Mobile Spoof | Mobile device emulation |
| | Bot Bypass | Bot detection bypass |
| | WAF Evasion | WAF header evasion |
| | Custom Headers | Arbitrary header injection |
| **Nuclei** | CVE Scan | Known CVE testing |
| | Misconfig | Misconfiguration detection |
| | Default Creds | Default credential testing |
| | Tech Detect | Technology fingerprinting |
| | Exposure | Exposure detection |
| | Fuzzing | Template-based fuzzing |
| | Workflow | Multi-step workflows |
| | Headless | Browser-based testing |
| | Custom Template | Custom template execution |
| | Full Scan | Complete template scan |
| **Burp CLI** | Passive Scan | Passive vulnerability scan |
| | Active Scan | Active scanning |
| | API Scan | API endpoint testing |
| | Auth Test | Authentication testing |
| | Session Test | Session handling |
| | Crawl | Site crawling |
| | Fuzz | Parameter fuzzing |
| | OAST | Out-of-band testing |
| | Report Gen | Report generation |
| | Config Export | Configuration export |
| **SSRFmap** | Internal Scan | Internal network SSRF |
| | Cloud Meta | Cloud metadata access |
| | Port Scan | Internal port scanning |
| | File Read | Local file reading |
| | AWS Creds | AWS credential theft |
| | GCP Creds | GCP credential theft |
| | Azure Creds | Azure credential theft |
| | Redis Exploit | Redis interaction |
| | Gopher | Gopher protocol SSRF |
| | Full Auto | Automated exploitation |

---

## Phase 5: IMPACT (Damage Assessment)

**Goal**: Quantify blast radius, visualize attack paths, generate reports.

### Tools & Modes

| Tool | Mode | Function |
|------|------|----------|
| **NetworkX** | Path Graph | Attack path visualization |
| | Trust Map | Trust relationship mapping |
| | Blast Radius | Impact radius calculation |
| | Centrality | Critical node identification |
| | Clustering | Asset clustering |
| | Export GEXF | Gephi-compatible export |
| | Export JSON | JSON graph export |
| | Export PNG | Image export |
| | Interactive | Interactive visualization |
| | Metrics | Graph metrics calculation |
| **BloodHound** | DCSync Path | Domain controller paths |
| | DA Path | Domain Admin paths |
| | Kerberoast | Kerberoastable accounts |
| | ASREProast | AS-REP roastable accounts |
| | Delegation | Delegation abuse paths |
| | Session Enum | Session enumeration |
| | ACL Analysis | ACL abuse paths |
| | Group Enum | Group membership analysis |
| | Trust Enum | Domain trust analysis |
| | Full Collect | Complete data collection |
| **ScoreEngine** | ZT Score | Zero-Trust integrity score |
| | Risk Matrix | Risk quantification |
| | Control Gaps | Control gap analysis |
| | Compliance | Compliance mapping |
| | Trend Analysis | Historical trending |
| | Benchmark | Industry benchmarking |
| | Custom Metrics | Custom metric definition |
| | Weight Config | Score weighting |
| | Threshold Set | Threshold configuration |
| | Export Report | Report generation |
| **ReportGen** | Executive | Executive summary |
| | Technical | Technical findings |
| | Remediation | Remediation guidance |
| | Evidence | Evidence compilation |
| | Timeline | Attack timeline |
| | Risk Register | Risk register export |
| | Markdown | Markdown output |
| | PDF Export | PDF generation |
| | HTML Export | HTML report |
| | Custom Template | Custom templating |
| **ExfilAnalyzer** | Data Volume | Data volume assessment |
| | Sensitivity | Data sensitivity scoring |
| | Compliance Impact | Regulatory impact |
| | Financial | Financial damage estimate |
| | Reputation | Reputational impact |
| | Recovery Cost | Recovery cost estimate |
| | Legal Exposure | Legal risk assessment |
| | Timeline | Breach timeline |
| | Attribution | Attribution indicators |
| | Full Report | Complete analysis |

---

## User Interface

### Main Window Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│ [☠]                    [ JANUS LOGO | JANUS ]           [JN100][🎨] │
├─────────────────────────────────────────────────────────────────────┤
│  [ RECON ]  [ HARVEST ]  [ CARTOGRAPH ]  [ STRESS ]  [ IMPACT ]    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│                         OUTPUT DISPLAY                              │
│                                                                     │
│    ┌─────────────────────────────────────────────────────────┐     │
│    │                                                         │     │
│    │  [Phase: RECON] [Mode: Shodan API Query]               │     │
│    │  ─────────────────────────────────────────────────      │     │
│    │  > Executing query: org:"Target Corp"                   │     │
│    │  > Found 247 hosts...                                   │     │
│    │  > Processing results...                                │     │
│    │                                                         │     │
│    └─────────────────────────────────────────────────────────┘     │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│ [HELP] [TERMINAL] [SAVE] [REPORTS] [SUDO: OFF] [CLOSE]             │
└─────────────────────────────────────────────────────────────────────┘
```

### Mode Dialog Layout

```
┌─────────────────────────────────────────────────┐
│              [ MODE TITLE ]                      │
├─────────────────────────────────────────────────┤
│                                                 │
│  Target Domain: [________________________]      │
│                                                 │
│  API Key:       [________________________]      │
│                                                 │
│  Output Format: [JSON ▼]                        │
│                                                 │
│  [ ] Include subdomains                         │
│  [ ] Verbose output                             │
│                                                 │
│  Import From:   [Select Previous Result ▼]      │
│                                                 │
├─────────────────────────────────────────────────┤
│ [CLOSE]           [EXECUTE]              [HELP] │
└─────────────────────────────────────────────────┘
```

### Theme Options
- **Green Theme** (Default): Classic security tool aesthetic
- **Blue Theme**: Alternative professional appearance

---

## Cross-Phase Data Transfer

### Export Format
Results from each mode are saved in standardized JSON format:

```json
{
  "phase": "RECON",
  "tool": "Subfinder",
  "mode": "Passive Enum",
  "timestamp": "2026-02-03T14:30:00Z",
  "assessment_id": "JN100",
  "parameters": {
    "domain": "target.com",
    "recursive": true
  },
  "results": {
    "type": "subdomain_list",
    "count": 147,
    "data": ["sub1.target.com", "sub2.target.com", "..."]
  },
  "exportable_fields": ["data"]
}
```

### Import Capability
Any mode can import results from compatible previous executions:
- Domain lists → Target inputs
- Token strings → Authentication headers
- IP addresses → Scan targets
- Credentials → Auth testing
- Certificates → Validation inputs

---

## Terminal Integration

JANUS includes a built-in terminal emulator:
- Full shell access within the application
- Command history persistence
- Copy/paste support
- Output capture to session logs
- Sudo elevation support

---

## Reports System

### Report Types
- **Auto-Generated**: Automatic documentation of each execution
- **Manual Entries**: User annotations and notes
- **Compiled Reports**: Multi-phase aggregated reports

### Report Viewing
- Browse all saved outputs
- Search and filter by phase/tool/mode
- Edit existing reports
- Export in multiple formats

---

## Requirements

### System Requirements
- **Operating System**: Linux (Debian/Ubuntu/Kali recommended)
- **Python Version**: 3.10 or higher
- **Memory**: 1GB RAM minimum
- **Storage**: 500MB free space
- **Display**: 1280x720 minimum resolution

### Python Dependencies
```
PyQt6>=6.4.0
networkx>=3.0
jinja2>=3.0
weasyprint>=58.0
pyyaml>=6.0
cryptography>=40.0
requests>=2.28
```

### External Tool Dependencies
Phase-specific tools must be installed separately. JANUS provides
installation guidance within the Help system.

---

## Installation

### Quick Install
```bash
# Clone the repository
git clone https://github.com/funbinet/janus.git
cd janus

# Install Python dependencies
pip3 install -r requirements.txt

# Run JANUS
python3 janus.py
```

### First Launch
1. Launch JANUS: `python3 janus.py`
2. Enter your name in the authentication dialog
3. Create an assessment number (format: JN###)
4. Set a password
5. Click Authenticate

---

## Usage

### Starting an Assessment
1. Launch JANUS and authenticate
2. Click a phase button (RECON, HARVEST, etc.)
3. Select a mode from the dropdown menu
4. Configure parameters in the mode dialog
5. Click EXECUTE to run the mode
6. View results in the output display

### Saving Work
- **Auto-Save**: Sessions auto-save on close
- **Manual Save**: Click SAVE button anytime
- **Reports**: Access saved results via REPORTS button

### Cross-Phase Workflow
1. Complete RECON phase modes
2. Import discovered targets into HARVEST modes
3. Use harvested tokens in CARTOGRAPH modes
4. Apply findings to STRESS test modes
5. Aggregate everything in IMPACT analysis

---

## Security Considerations

### Authorized Use Only
JANUS is designed for authorized security assessments only.
Users are responsible for obtaining proper authorization before
conducting any security testing activities.

### Session Security
- Passwords stored using secure hashing
- Session data encrypted at rest
- Auto-logout on extended inactivity

### Evidence Handling
- All outputs timestamped and attributed
- Chain of custody maintained in logs
- Export capabilities for legal proceedings

---

## Author Information

**funbinet** is a cybersecurity specialist currently pursuing a Computer Science
degree at Chuka University. With expertise in offensive security, Zero-Trust
architecture assessment, and security tool development, funbinet creates
comprehensive security solutions that advance the field of security validation.

### Background
- **Education**: Computer Science student at Chuka University
- **Specialization**: Offensive Security, Zero-Trust, Tool Development
- **Experience**: Developing security assessment frameworks
- **Philosophy**: "Trust nothing, verify everything"

### Projects
- **JANUS**: Zero-Trust assessment suite
- **STICH**: Code obfuscation and packaging tool
- **SCHUT**: Secure VPN + Tor connection manager
- **LEVIATHAN**: Penetration testing framework

### Contact
- **Email**: funbinet@gmail.com
- **GitHub**: https://github.com/funbinet

---

## License

### Proprietary Software License

Copyright (c) 2026 funbinet

All rights reserved.

This software is the property of funbinet and is protected by copyright laws
and international copyright treaties. No part of this software may be reproduced,
distributed, or transmitted in any form or by any means, including photocopying,
recording, or other electronic or mechanical methods, without the prior written
permission of funbinet.

### Restrictions:

1. **No Redistribution**: You may not redistribute this software to any third party.
2. **No Modification**: You may not modify, adapt, reverse engineer, or decompile.
3. **No Commercial Use**: Commercial use prohibited without explicit license.
4. **Authorized Use**: May only be used for authorized security assessments.
5. **No Transfer**: License is non-transferable.

### Limited License:

A limited, non-exclusive, non-transferable license is granted to the original
licensee for authorized security assessment purposes only. This license is
subject to all terms and conditions of this agreement.

### Disclaimer:

This software is provided "as is" without warranty of any kind. funbinet shall
not be liable for any damages arising from the use of this software. Users are
solely responsible for ensuring authorized use and legal compliance.

### Source Code Access

The source code for JANUS is proprietary. For licensing inquiries, contact
the author directly at funbinet@gmail.com.

---

<p align="center">
  <b>JANUS</b> — Zero-Trust Network Architecture Assessment Suite
  <br>
  <small>© 2026 funbinet • Proprietary Software • All Rights Reserved</small>
</p>
