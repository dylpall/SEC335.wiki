## Lecture 1 - Introduction to Ethical Hacking and Passive Reconnaissance

---

## Course Disclaimer and Guidelines

### Academic Integrity and Legal Boundaries
The course teaches offensive security techniques that must be used responsibly and legally:

**Prohibited Activities:**
- Offensive techniques should ONLY be used on:
  - Course-sanctioned systems
  - Personal virtual machines and networks
- **Absolutely forbidden:** Conducting attacks against outside systems
- **Classroom-specific prohibition:** 
  - Do not attempt to "hack" classmates' computers
  - Do not disrupt others' systems or academic work
  - The cyber.local workstation is off-limits for offensive actions (e.g., gaining root access, credential cracking)

**Consequences for Violations:**
- Zero on assignments
- Removal from class
- Course failure (F grade)
- These rules exist to protect everyone's academic performance and maintain a professional learning environment

---

## Developing an Ethical Framework

### Activity 1.1 - Creating Champlain's Ethical Hacking Code

**Group Exercise Structure:**
- Form groups of 3-4 students
- Introduce yourselves
- Designate a notetaker/spokesperson
- Each member contributes one rule
- Example format: "No swimming without a lifeguard on duty"

**Objective:** Establish what constitutes ethical behavior in offensive security practices

### Comparison: EC-Council Ethical Code
The course compares student-generated codes with the industry-standard EC-Council ethical framework to understand professional expectations in the field.

---

## Understanding Penetration Testing

### Official Definition
"A legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure" - Engebretson

**Key Components:**
- **Legal:** Conducted with proper authorization
- **Authorized:** Written permission and documented scope
- **Purpose:** Improve security, not cause harm
- **Methodology:** Systematic approach to finding and exploiting vulnerabilities

---

## Types of Security Assessments

### 1. Vulnerability Scanning/Assessment
**Purpose:** Identify potential vulnerabilities before they're exploited

**Characteristics:**
- Automated or semi-automated scanning
- Identifies weaknesses, misconfigurations, and missing patches
- Does not attempt exploitation
- Focus: Fix potential vulnerabilities

**Pros:**
- Fast and efficient
- Covers broad surface area
- Lower risk to systems
- Can be run regularly

**Cons:**
- High false positive rate
- Doesn't verify exploitability
- May miss complex vulnerabilities
- Requires validation

### 2. Penetration Testing
**Purpose:** Identify and exploit vulnerabilities to verify they're actually exploitable

**Characteristics:**
- Manual testing combined with tools
- Attempts to exploit discovered vulnerabilities
- Proves real-world risk
- **Not trying to evade detection**
- Focus: Fix proven vulnerabilities

**Pros:**
- Verifies exploitability
- Provides proof of impact
- More accurate risk assessment
- Identifies complex attack chains

**Cons:**
- Time-intensive
- More expensive
- Potential for system disruption
- Limited scope/timeframe

### 3. Red Teaming
**Purpose:** Simulate realistic adversary actions

**Characteristics:**
- **Attempts to evade detection**
- Tests detection and response capabilities
- May use social engineering
- Multi-phase, extended operations
- Tests the entire security program

**Pros:**
- Most realistic threat simulation
- Tests people, processes, and technology
- Identifies gaps in detection/response
- Validates security controls

**Cons:**
- Most expensive
- Requires mature security program
- Can be disruptive
- May cause internal confusion

### 4. Adversary Emulation
**Purpose:** Emulate specific threat actors or attack groups

**Characteristics:**
- Uses known Tactics, Techniques, and Procedures (TTPs)
- Mimics specific adversary behavior
- Based on threat intelligence
- Often uses frameworks like MITRE ATT&CK

**Pros:**
- Highly relevant to specific threats
- Validates defenses against known actors
- Intelligence-driven approach

**Cons:**
- Requires deep threat intelligence
- May miss novel attack vectors
- Focused on known threats only

---

## Testing Methodologies

### Transparent Box Testing (White Box/Open Box)

**Definition:** Testers have knowledge of target systems and networks

**Characteristics:**
- Receive documentation from administrators
- May include:
  - Network diagrams
  - System configurations
  - Source code access
  - Credentials
- Collaborative with IT staff

**Pros:**
- More thorough testing
- Efficient use of time
- Can test specific components deeply
- Better for compliance testing
- Identifies more vulnerabilities

**Cons:**
- Doesn't simulate real attacker
- May miss weaknesses an outsider would find
- Requires trust and cooperation
- Can create bias in testing

### Opaque Box Testing (Black Box/Closed Box)

**Definition:** Testers have no knowledge of target systems

**Characteristics:**
- No prior information provided
- Simulates external attacker perspective
- Must discover everything through reconnaissance
- More realistic attack simulation

**Pros:**
- Most realistic external threat simulation
- Unbiased approach
- Tests external-facing security posture
- Identifies information leakage

**Cons:**
- Time-consuming
- May miss internal vulnerabilities
- Less comprehensive
- Can waste time on false paths
- More expensive per finding

### Hybrid Approach (Gray Box)
Many organizations use a middle ground, providing limited information to balance realism with thoroughness.

---

## Penetration Testing vs. Malicious Attacks

### Critical Differences

**Penetration Testing:**
- Legal authorization obtained
- Defined scope and rules of engagement
- Goal: Improve security
- Documented and reported findings
- Time-limited engagement
- Communication with stakeholders
- Responsible disclosure
- Minimize business disruption

**Malicious Attack:**
- No authorization (illegal)
- No boundaries or limitations
- Goal: Theft, disruption, or damage
- Conceals activities
- Ongoing threat
- No communication or coordination
- Exploits for personal gain
- Maximizes damage/profit

---

## Rules of Engagement (RoE)

### Why Rules of Engagement Matter

**Protection for Testers:**
- Legal protection from prosecution
- Clear boundaries for activities
- Documentation of authorization
- Professional liability coverage

**Protection for Organization:**
- Limits scope to prevent disruption
- Defines acceptable risk levels
- Ensures business continuity
- Manages legal exposure

### Scope Definition Elements
- Target systems and networks
- Testing windows/timeframes
- Prohibited activities
- Communication protocols
- Escalation procedures
- Data handling requirements
- Emergency contacts

### What Can Go Wrong Without Proper Scope?

**Potential Issues:**
- System outages or data loss
- Legal liability for testers
- Breach of customer agreements
- Regulatory violations
- Damage to business relationships
- Financial losses
- Reputation damage
- Criminal prosecution

**Real-World Example Scenarios:**
- Testing production instead of staging environment
- Causing denial of service on critical systems
- Accessing out-of-scope third-party systems
- Triggering incident response unnecessarily
- Data exfiltration violations

---

## The Five Phases of Penetration Testing

### Phase 1: Reconnaissance
**Objective:** Identify potential targets and gather information

**Key Point:** No direct interaction with target environment yet!

**Activities:**
- OSINT gathering
- Public record searches
- Social media research
- DNS enumeration
- Domain registration lookups

**Deliverables:**
- Target list
- Network diagrams
- Organizational charts
- Technology stack identification

### Phase 2: Scanning
**Objective:** Discover live hosts and identify vulnerabilities

**Activities:**
- Scan for live hosts (servers, workstations, network devices)
- Port scanning
- Service enumeration
- Web application discovery
- Database identification
- Identify potential vulnerabilities:
  - Misconfigurations
  - Missing patches
  - Weak authentication (password spraying)
  - Default credentials

**Deliverables:**
- Live host inventory
- Service version information
- Vulnerability list
- Attack surface map

### Phase 3: Exploitation
**Objective:** Attempt to exploit vulnerabilities discovered in scanning

**Activities:**
- Exploit development or selection
- Privilege escalation attempts
- Authentication bypass
- Code execution
- Service compromise

**Considerations:**
- Test in controlled manner
- Document success/failure
- Maintain evidence
- Minimize system impact

### Phase 4: Post-Exploitation & Maintaining Access
**Objective:** Demonstrate impact and persistence capabilities

**Activities:**
- Maintain persistence mechanisms
- Lateral movement (pivoting)
- Privilege escalation
- Data access demonstration
- Credential harvesting
- Document sensitive data locations

**Strategic Goals:**
- Show full impact of compromise
- Demonstrate attack paths
- Identify crown jewels
- Test detection capabilities

### Phase 5: Reporting
**Critical Difference:** This is what separates testers from attackers!

**Report Components:**
- Executive summary (business impact)
- Technical findings (detailed vulnerabilities)
- Evidence and proof of concepts
- Risk ratings
- Remediation recommendations
- Timeline of activities

**Reporting Best Practices:**
- Clear and actionable recommendations
- Prioritized findings
- Business context for technical issues
- Reproduction steps
- Remediation verification testing

---

## Deep Dive: Reconnaissance (Phase 1)

### Active vs. Passive Reconnaissance

**Passive Reconnaissance:**
- Uses Open-Source Intelligence (OSINT)
- Publicly available information only
- No direct interaction with target
- Legal without authorization
- Lower risk of detection
- Examples: Google searches, public records, social media

**Active Reconnaissance:**
- Direct interaction with target systems
- Examples: Port scanning, DNS queries, web crawling
- **Requires permission if going beyond public access**
- Higher risk of detection
- Generates logs and alerts
- May trigger security controls

### Goals of Reconnaissance

**1. Network Information**
- IP address ranges
- CIDR blocks
- Domain names
- Subdomain enumeration
- Network topology

**2. Systems**
- Server names and IP addresses
- Operating systems
- Network devices
- Cloud infrastructure

**3. Web Applications**
- Public-facing applications
- Content Management Systems
- Web frameworks
- API endpoints

**4. Security Tools**
- Firewall presence and type
- Intrusion Detection Systems (IDS)
- Intrusion Prevention Systems (IPS)
- Endpoint security solutions
- Web Application Firewalls (WAF)

**5. People**
- Leadership team
- System administrators
- Network engineers
- Security team
- Developers
- Email formats
- Phone extensions

**6. Partners and Vendors**
- Third-party vendors
- Hosting providers
- Cloud service providers
- Supply chain relationships
- Business partnerships

---

## Passive Reconnaissance Sources

### Domain Registration Intelligence

**ICANN (Internet Corporation for Assigned Names and Numbers):**
- Central authority for domain registration
- Public WHOIS database
- Information available:
  - Contact names
  - Physical addresses
  - Email addresses
  - Phone numbers
  - Nameserver information
  - Registration dates
  - Registrar details

**Note:** Privacy protection services may obscure this information

### IP Address Registration

**IANA (Internet Assigned Numbers Authority):**
Regional Internet Registries (RIRs):

1. **AfriNIC** - Africa
   - Covers African continent
   - Regional IP allocations

2. **APNIC** - Asia/Pacific
   - Covers Asia-Pacific region
   - Largest user base

3. **ARIN** - North America
   - United States, Canada, Caribbean
   - Extensive WHOIS data

4. **LACNIC** - Latin America and Caribbean
   - Central/South America
   - Caribbean islands

5. **RIPE** - Europe, Middle East, Central Asia
   - European allocations
   - Detailed registration data

**Information Available:**
- Organization name
- Administrative contacts
- Technical contacts
- IP address ranges
- Network topology hints

### Google Dorking (Google Hacking)

**Definition:** Advanced Google search techniques to find sensitive information

**Resource:** Offensive Security's Google Hacking Database (GHDB)

**Common Operators:**
- `site:` - Limit to specific domain
- `filetype:` - Find specific file types
- `intitle:` - Search page titles
- `inurl:` - Search URLs
- `intext:` - Search page content
- `-` - Exclude terms
- `"exact phrase"` - Exact match

**Example Searches:**
- `site:company.com filetype:pdf` - Find PDF documents
- `site:company.com intitle:"index of"` - Directory listings
- `site:company.com inurl:admin` - Admin pages
- `site:company.com filetype:xls "password"` - Potential credentials

**Security Implications:**
- Exposed configuration files
- Backup files
- Credential leaks
- Internal documentation
- Error messages revealing system info

### Shodan - The Search Engine for Servers

**What is Shodan:**
- Search engine for Internet-connected devices
- Scans entire IPv4 space
- Indexes banners and service information

**What Can Be Found:**
- Industrial Control Systems (ICS)
- SCADA systems
- Webcams
- Routers and switches
- Database servers
- Default credentials
- Vulnerable services

**Search Capabilities:**
- Filter by port
- Filter by location
- Filter by organization
- Service version detection
- SSL certificate information

---

## Passive Reconnaissance Tools

### theHarvester

**Description:** Command-line tool for gathering emails, subdomains, IPs, and URLs

**Key Features:**
- Queries multiple search engines simultaneously
- DNS enumeration capabilities
- Shodan integration
- Can search:
  - Google
  - Bing
  - LinkedIn
  - Twitter
  - DNS records

**Installation Note:**
- Included in Kali Linux
- Included version may have issues
- **Best practice:** Pull latest version from GitHub

**Basic Usage:**
```bash
theHarvester -d target.com -b google
theHarvester -d target.com -b all
```

**Output:**
- Email addresses
- Subdomains
- Virtual hosts
- Employee names
- IP addresses

### Netcraft

**Description:** Web-based service providing technical reports on websites

**Information Provided:**
- Hosting provider
- Server technology
- Operating system
- Network information
- Site uptime history
- Technology changes over time
- SSL/TLS certificate information
- Hosting history

**Use Cases:**
- Technology stack identification
- Historical site analysis
- Infrastructure mapping
- Hosting provider identification

### Metagoofil

**Description:** Kali utility for extracting metadata from public documents

**Supported File Types:**
- PDF documents
- Microsoft Office files (doc, docx, ppt, pptx, xls, xlsx)
- OpenOffice documents

**Metadata Extracted:**
- Author names
- Software versions
- File paths (can reveal internal structure)
- Creation/modification dates
- Email addresses
- Usernames
- Computer names

**Security Significance:**
- Internal naming conventions
- User accounts
- Software versions (potential vulnerabilities)
- Network paths
- Organizational structure

**Basic Usage:**
```bash
metagoofil -d target.com -t pdf -l 100 -n 25
```

---

## DNS Reconnaissance

### Importance of DNS Intelligence

**Why DNS Matters:**
- Name-to-IP mapping reveals systems
- Subdomain enumeration expands attack surface
- Mail server information
- Name server details
- Technology stack clues

**Phase 2 Preparation:**
DNS reconnaissance identifies specific systems to target during scanning phase

### Command-Line Tools

**nslookup:**
- Basic DNS queries
- Interactive mode available
- Record type specification
- Name server selection

**Example Usage:**
```bash
nslookup target.com
nslookup -type=mx target.com
nslookup -type=ns target.com
```

**dig (Domain Information Groper):**
- More detailed output than nslookup
- Better for scripting
- Multiple query types
- Zone transfer attempts

**Example Usage:**
```bash
dig target.com
dig target.com MX
dig target.com ANY
dig @nameserver target.com axfr  # Zone transfer attempt
```

### dnsrecon

**Description:** Streamlined DNS enumeration tool included in Kali

**Important Note:** Pull down latest version from GitHub for best results

**Capabilities:**
- Standard DNS queries
- Zone transfer attempts
- Subdomain brute forcing
- Reverse lookup
- Cache snooping
- TLD expansion

**Enumeration Types:**
- Standard record enumeration (A, AAAA, NS, MX, etc.)
- Zone transfer testing
- Subdomain brute force
- Domain cache lookup
- Google search enumeration

### MXToolbox

**Description:** Comprehensive online DNS and email intelligence tool

**Features Available:**
- Email service provider identification
- DNS record lookups (all types)
- WHOIS information
- Blacklist checking
- Email deliverability testing
- Network diagnostics

**Use Cases:**
- Email infrastructure mapping
- DNS configuration analysis
- Mail server identification
- Domain validation
- Spam reputation checking

---

## Important Notes on Tools

### Trust and Tool Sources

**Trusted Sources:**
- **Kali Linux repository:** Curated by Offensive Security
- **Offensive Security:** Excellent reputation in security community
- **Official tool repositories:** GitHub releases, official websites

**Exercise Extreme Caution:**
- Compiled binaries from unknown sources
- Code from untrusted websites
- Tools without source code
- Executables without verification
- Random forum downloads

**Best Practices:**
- Verify tool authenticity
- Check digital signatures
- Review source code when possible
- Use official repositories
- Read community reviews
- Understand tool author's reputation

### Kali Linux Considerations

**Known Issues:**
- Some tools are outdated
- Missing dependencies in some packages
- Version mismatches
- Configuration issues

**Solutions:**
- Pull latest versions from GitHub
- Check tool documentation
- Update manually when needed
- Verify dependencies

**Security Warning:**
- Kali is **not suitable** for daily desktop computing
- Run Kali in a high-powered virtual machine
- Isolate from personal/work networks
- Use snapshots for clean states

### Tool Knowledge and Methodology

**Anti-Patterns to Avoid:**
- Running tools arbitrarily without understanding
- No research into tool options
- Ignoring potential pitfalls
- Not understanding backend operations
- "Script kiddie" mentality

**Recipe for Self-Inflicted Wounds:**
- Blindly running commands
- No understanding of tool impact
- Ignoring warnings and errors
- Not reading documentation

**Recommended Approach:**

1. **Focus on Manual Techniques First:**
   - Understand underlying concepts
   - Learn what tools actually do
   - Grasp protocol behaviors
   - Manual reconnaissance skills

2. **Research Before Running:**
   - Read tool documentation
   - Understand command options
   - Know potential side effects
   - Review examples

3. **Gradual Automation:**
   - Start with manual methods
   - Understand processes thoroughly
   - Automate repetitive tasks
   - Consider writing custom tools

4. **Professional Development:**
   - Build deep knowledge
   - Understand "why" not just "how"
   - Develop troubleshooting skills
   - Create your own automation scripts

---

## Practical Exercise

### Activity 1.2 - Passive Reconnaissance

**Group Structure:**
- Break into groups of 2-3 people
- Collaborative research exercise
- Time limit: ~30 minutes

**Target Selection Guidelines:**

**Ideal Target:**
- Medium-sized company or organization
- Vermont-based would be interesting (local context)

**Avoid:**
- Champlain College (too easy, potential conflicts)
- Non-profit organizations (ethical considerations)
- Extremely large corporations (too much data)
- Very small businesses (limited public data)

**Research Objectives:**
Apply passive reconnaissance techniques learned:
- Domain registration lookups
- Google dorking
- DNS enumeration
- Social media research
- Public document analysis
- Employee identification
- Technology stack identification

**Expected Deliverables:**
- Target network information
- Identified systems and services
- Personnel information
- Technology stack
- Security tools (if identifiable)
- Partner/vendor relationships
- Potential attack surfaces

**Learning Outcomes:**
- Practical application of OSINT techniques
- Understanding information availability
- Recognizing security implications
- Collaborative investigation skills
- Documentation practices

---
