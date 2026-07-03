# 🔥 ZOHO CSIRT — COMPLETE INTERVIEW BIBLE
### Incident Response Engineer | From Zero to Interview Ready
### Interview Date: Monday, July 7, 2026

---

# TABLE OF CONTENTS

1. [YOUR SITUATION — What You Claimed vs What You Must Know](#part-1)
2. [NETWORKING — The Foundation (Learn From Zero)](#part-2)
3. [SECURITY OPERATIONS — What a SOC Analyst Does](#part-3)
4. [INCIDENT RESPONSE — The Complete Framework](#part-4)
5. [PHISHING & EMAIL SECURITY — Your Strongest Claimed Skill](#part-5)
6. [MALWARE — Types, Analysis, Mitigation](#part-6)
7. [TOOLS ON YOUR RESUME — Know Them or Get Caught](#part-7)
8. [ATTACK SCENARIOS & MITIGATIONS — JD-Specific](#part-8)
9. [CTF SURVIVAL GUIDE — Practical Skills](#part-9)
10. [50 INTERVIEW QUESTIONS WITH ANSWERS](#part-10)
11. [BEHAVIORAL & HR ANSWERS](#part-11)
12. [SALARY NEGOTIATION](#part-12)
13. [72-HOUR STUDY PLAN](#part-13)

---

<a name="part-1"></a>
# PART 1: YOUR SITUATION

## The Reality
Your resume was crafted for the JD. You're not in blue teaming. The interviewer WILL deep-dive into every skill you listed. Roman Roy said: **"Be strong on things mentioned in your resume."**

## What's On Your Resume → What You MUST Know

| Resume Claim | What It Actually Means | Study Priority |
|---|---|---|
| Splunk, Log Analysis | Splunk collects logs from all systems and lets you search them. Like Google for security logs. | 🔴 CRITICAL |
| IDS/IPS, Alert Triage | IDS detects attacks, IPS blocks them. Triage = deciding which alerts are real vs false alarms. | 🔴 CRITICAL |
| Incident Response | What you do when a hack/breach happens. Formal steps: detect → contain → fix → learn. | 🔴 CRITICAL |
| Phishing Analysis, BEC, Spoofing | Analyzing suspicious emails. BEC = boss impersonation scams. Spoofing = faking sender address. | 🔴 CRITICAL |
| TCP/IP, DNS, DHCP, VPN, Firewalls | Core networking — how computers communicate. | 🔴 CRITICAL |
| Threat Detection, Threat Hunting | Finding attacks. Detection = alerts find you. Hunting = you actively search for hidden attacks. | 🟡 MEDIUM |
| Wireshark, Snort | Wireshark = see network traffic visually. Snort = automatically detect attacks in traffic. | 🟡 MEDIUM |
| Nessus, OpenVAS | Vulnerability scanners — tools that find security weaknesses in systems. | 🟡 MEDIUM |
| Python, Bash | Scripting languages. You claimed you wrote scripts for log parsing. | 🟡 MEDIUM |
| Linux (Kali), Docker | Kali = hacking/security Linux OS. Docker = lightweight virtual machines. | 🟡 MEDIUM |

## Experience Stories You Need Ready

| Resume Claim | The Story You Need |
|---|---|
| "Monitored network activity using SIEM (Splunk)" | You looked at a Splunk dashboard, saw alerts, investigated them |
| "Conducted incident investigation and triage" | You received an alert, checked if it was real, escalated if needed |
| "Investigated phishing emails" | You received a suspicious email, checked the sender, links, and if it was malicious |
| "Identified 400+ vulnerabilities" | You ran a Nessus scan, it found 400+ issues, you helped prioritize fixing them |
| "Collected and analyzed intrusion artifacts" | You looked at suspicious log entries and traffic patterns to understand what happened |
| "Wrote Python/Bash scripts for log parsing" | You wrote a simple script to extract and count failed login attempts from log files |

## Golden Rules For The Interview

1. **Never bluff beyond what you can explain.** If they ask "How?", you need specifics.
2. **Enthusiasm > Experience.** You're a fresher. They expect you to be learning. Show passion.
3. **Use hedging language:** "In my exposure to Splunk...", "From what I've worked with...", "My understanding based on my internship..."
4. **If caught:** "That's an area I'm actively building depth in. My current understanding is [basic answer], and I'm keen to deepen this in a CSIRT environment."

---

<a name="part-2"></a>
# PART 2: NETWORKING — The Foundation

> Roman said "make your foundation strong" — this is what he meant.
> Networking is the base of ALL cybersecurity. If you don't understand networking, nothing else makes sense.

---

## 2.1 How Computers Talk — The Absolute Basics

### What is a Network?
Two or more computers connected together to share data. Your home Wi-Fi is a network. The internet is a network of networks.

### What is an IP Address?
Every device on a network needs an address. Like a house address for computers.

```
Your computer:    192.168.1.100
Your router:      192.168.1.1
Google's server:  142.250.183.206
```

**IPv4:** 4 numbers (0-255) separated by dots → 192.168.1.1
**IPv6:** Newer, longer format → 2001:0db8:85a3::8a2e:0370:7334 (rarely asked in interviews)

**Private IPs** (used inside home/office, can't be reached from internet):
```
10.0.0.0 to 10.255.255.255          (10.x.x.x)
172.16.0.0 to 172.31.255.255        (172.16-31.x.x)
192.168.0.0 to 192.168.255.255      (192.168.x.x)
```

**Public IPs:** Everything else — reachable from the internet.

### What is a MAC Address?
A permanent hardware address burned into your network card. Like a fingerprint for your device.
```
Format: AA:BB:CC:DD:EE:FF (6 pairs of hex characters)
```
- IP address = your mailing address (can change when you move)
- MAC address = your fingerprint (permanent, unique)

### What is a Port?
If an IP address is a building's address, a port is the apartment number. One computer runs many services — ports direct traffic to the right one.

**MEMORIZE THESE PORTS:**

| Port | Service | What It Does |
|---|---|---|
| **20/21** | FTP | File transfer (20=data, 21=control) |
| **22** | SSH | Secure remote login to servers |
| **23** | Telnet | Old remote login (INSECURE — plaintext!) |
| **25** | SMTP | Sending email |
| **53** | DNS | Converting domain names to IPs |
| **67/68** | DHCP | Automatic IP assignment |
| **80** | HTTP | Websites (unencrypted) |
| **110** | POP3 | Receiving email (old method) |
| **143** | IMAP | Receiving email (modern method) |
| **443** | HTTPS | Websites (encrypted) |
| **445** | SMB | Windows file sharing |
| **3306** | MySQL | Database |
| **3389** | RDP | Windows Remote Desktop |

### What is a Subnet Mask?
Tells the computer which part of an IP is the "network address" and which part is the "device address."

```
IP:          192.168.1.100
Subnet Mask: 255.255.255.0  (also written as /24)

Network part: 192.168.1     (identifies the network)
Host part:    .100           (identifies the specific device)

/24 = 256 addresses (254 usable devices)
/16 = 65,536 addresses
/32 = 1 address (single host)
```

---

## 2.2 Protocols — How Data Actually Moves

### What is a Protocol?
A set of rules for how computers communicate. Both sides must follow the same rules.

### TCP vs UDP — The Two Ways to Send Data

| | TCP | UDP |
|---|---|---|
| **Analogy** | Registered mail (guaranteed, tracked) | Shouting across a room (fast, might miss) |
| **Connection** | Sets up connection first (handshake) | Just sends, no setup |
| **Reliability** | Guarantees every packet arrives, in order | No guarantee — packets can be lost |
| **Speed** | Slower (extra checking) | Faster (no checking) |
| **Used for** | Websites (HTTP/HTTPS), email, SSH, FTP | DNS queries, video calls, gaming, streaming |
| **When data loss matters** | YES — every byte must arrive | NO — missing a video frame is OK |

### The TCP 3-Way Handshake (WILL Be Asked!)

Before TCP sends data, it establishes a connection — like starting a phone call:

```
STEP 1: Your computer → Server:   "Hey, can we talk?"        (SYN)
STEP 2: Server → Your computer:   "Sure, I'm ready too!"     (SYN-ACK)
STEP 3: Your computer → Server:   "Great, let's go!"         (ACK)

✅ Connection established — data flows.

When done:
STEP 4: "I'm done" (FIN)
STEP 5: "OK, bye"  (FIN-ACK)
```

**Why this matters for security:** A **SYN Flood** attack sends millions of Step 1 messages but never does Step 3. The server keeps waiting, gets overwhelmed, and crashes. This is a **DDoS (Distributed Denial of Service)** attack.

**Mitigation for SYN Flood:**
- **SYN Cookies:** Server doesn't allocate resources until handshake completes
- **Rate limiting:** Limit SYN packets per second per IP
- **Firewall rules:** Block IPs sending too many SYNs
- **Cloud DDoS protection:** Services like Cloudflare absorb the flood

---

## 2.3 DNS — The Internet's Phone Book

### What is DNS?
**Domain Name System** — converts human-readable names to IP addresses.

You type: `zoho.com` → DNS converts to: `136.143.x.x`

Because humans remember names, but computers need numbers.

### How DNS Resolution Works:

```
You type "zoho.com" in browser
       │
       ▼
1. Browser checks its own cache ("Have I visited before?")
       │ NO
       ▼
2. Asks your OS → checks /etc/hosts file
       │ NO
       ▼
3. Asks your DNS Resolver (ISP or 8.8.8.8)
       │ NOT IN CACHE
       ▼
4. Resolver asks Root DNS Server → "Go ask the .com server"
       │
       ▼
5. Resolver asks .com TLD Server → "Go ask zoho's nameserver"
       │
       ▼
6. Resolver asks zoho.com's Authoritative Server → "IP is 136.143.x.x"
       │
       ▼
7. Browser connects to that IP! ✅
```

### DNS Attacks & Mitigations:

| Attack | What Happens | How to Detect | How to Prevent |
|---|---|---|---|
| **DNS Spoofing/Poisoning** | Fake IP addresses fed to DNS → users go to wrong websites | Monitor for unexpected DNS record changes | DNSSEC validation |
| **DNS Tunneling** | Data hidden inside DNS queries to sneak it out of network | Unusually long subdomain queries, high volume to single domain | Monitor DNS query lengths, block unusual patterns |
| **DNS Amplification DDoS** | Small DNS request → massive response aimed at victim | Huge incoming DNS response traffic | Rate limit DNS responses, block open resolvers |
| **DNS Hijacking** | Attacker takes over DNS records | Unexpected DNS changes | DNSSEC, monitor DNS records, strong registrar security |

---

## 2.4 The OSI Model (They WILL Ask This)

**Memory trick: "Please Do Not Throw Sausage Pizza Away"**

| Layer | Name | What It Does | Example | Attack | Mitigation |
|---|---|---|---|---|---|
| 7 | **Application** | What users interact with | HTTP, SMTP, DNS | Phishing, SQL injection, XSS | WAF, input validation, email gateways |
| 6 | **Presentation** | Data formatting/encryption | SSL/TLS, JPEG | SSL stripping | HSTS, strong ciphers |
| 5 | **Session** | Manages connections | Login sessions, cookies | Session hijacking | Secure tokens, timeouts |
| 4 | **Transport** | Reliable delivery | TCP/UDP, port numbers | SYN flood, port scan | SYN cookies, rate limiting |
| 3 | **Network** | Routing between networks | IP addresses, routers | IP spoofing, ARP poisoning | ACLs, DAI |
| 2 | **Data Link** | Same-network communication | MAC addresses, switches | MAC flooding, VLAN hopping | Port security, 802.1X |
| 1 | **Physical** | Cables and signals | Ethernet, Wi-Fi | Wiretapping, jamming | Physical security, WPA3 |

**How to answer in interview:**
> "The OSI model has 7 layers. Layer 1 Physical is the actual hardware. Layer 2 Data Link handles communication within the same network using MAC addresses. Layer 3 Network handles routing between different networks using IP addresses. Layer 4 Transport ensures reliable delivery using TCP or UDP. Layers 5-7 handle sessions, data formatting, and applications. From a security perspective, attacks can target any layer — SYN floods at Layer 4, ARP poisoning at Layer 3, and phishing at Layer 7."

---

## 2.5 Important Network Concepts

### Firewall
A security guard between your network and the internet. Has rules: "Allow this traffic ✅, Block that traffic ❌"

**Types:**
- **Packet Filter:** Looks at source/destination IP and port — simple, fast, basic
- **Stateful Firewall:** Tracks the full conversation — knows a response relates to an earlier request
- **NGFW (Next-Generation):** Inspects actual content — can block specific apps, detect malware in traffic
- **WAF (Web Application Firewall):** Specifically protects websites from attacks like SQL injection and XSS

### NAT (Network Address Translation)
Your home has one public IP from ISP. You have 10 devices. NAT lets all 10 share that one public IP. The router tracks which device made which request.

**Security benefit:** Hides internal network from outside.

### VPN (Virtual Private Network)
Creates an encrypted tunnel between your device and a remote network.
```
Without VPN:  Laptop → [Internet can see everything] → Company server
With VPN:     Laptop → [Encrypted tunnel = invisible] → Company server
```

**Types:**
- **Remote Access VPN:** Individual connects to company network (employee working from home)
- **Site-to-Site VPN:** Connects two office networks together
- **Protocols:** IPSec, OpenVPN, WireGuard

### DHCP (Dynamic Host Configuration Protocol)
Automatically assigns IP addresses when devices join a network.

When you connect to Wi-Fi, DHCP gives you: IP address + Subnet mask + Gateway + DNS server

**DHCP Attacks & Mitigation:**

| Attack | What Happens | Mitigation |
|---|---|---|
| **DHCP Starvation** | Flood with requests → exhaust IP pool → new devices can't connect | DHCP snooping on switches |
| **Rogue DHCP Server** | Attacker's DHCP gives clients attacker-controlled DNS/gateway → MitM | DHCP snooping, port security |

### ARP (Address Resolution Protocol)
Maps IP addresses to MAC addresses within a local network.

```
Your computer: "Who has IP 192.168.1.1?"    (ARP Request — broadcast)
Router: "That's me! My MAC is AA:BB:CC"     (ARP Reply — unicast)
Your computer saves: 192.168.1.1 → AA:BB:CC
```

**ARP Poisoning Attack & Mitigation:**

| Step | What Happens |
|---|---|
| 1 | Attacker sends fake ARP replies: "I'm the router! Send traffic to MY MAC!" |
| 2 | Your computer updates its ARP table with attacker's MAC |
| 3 | All your traffic goes to attacker instead of router |
| 4 | Attacker reads/modifies your traffic → **Man-in-the-Middle** |

**Mitigation:**
- Dynamic ARP Inspection (DAI) on switches
- Static ARP entries for critical devices
- arpwatch tool to monitor ARP changes
- Use encrypted protocols (HTTPS, SSH) so even if intercepted, data is unreadable

### Hub vs Switch vs Router

| Device | Layer | What It Does | Security |
|---|---|---|---|
| **Hub** | 1 | Sends data to ALL devices (broadcast) | Dangerous — everyone sees everything |
| **Switch** | 2 | Sends only to intended device (MAC table) | Better — traffic isolated |
| **Router** | 3 | Connects different networks using IP | Best — ACLs, NAT, firewall rules |

### VLAN (Virtual LAN)
Logically divides one physical network into separate segments. Like creating invisible walls within your office network.

**Security benefit:** Traffic between departments is isolated. If accounting gets hacked, engineering VLAN is unaffected. Limits **lateral movement**.

### Encryption Basics

**Symmetric Encryption:**
Same key to lock and unlock. Fast. Problem: how to share the key safely?
Examples: AES, DES, 3DES
Analogy: A padlock where both people have the same key.

**Asymmetric Encryption:**
Two keys: public (anyone can encrypt) + private (only owner can decrypt). Slow.
Examples: RSA, ECC
Analogy: A mailbox — anyone can put mail in (public key), only you can open it (private key).

**TLS/SSL Handshake (How HTTPS works):**
```
1. Client says: "I want to connect securely. Here are the encryption methods I support."
2. Server says: "Let's use this method. Here's my certificate (contains my public key)."
3. Client verifies the certificate is legit (checks with Certificate Authority).
4. Client creates a random session key, encrypts it with server's public key, sends it.
5. Server decrypts session key with its private key.
6. Both now have the same session key → use SYMMETRIC encryption for speed.
✅ Secure connection established!
```

**Hashing vs Encryption vs Encoding:**

| | Hashing | Encryption | Encoding |
|---|---|---|---|
| **Purpose** | Verify integrity | Keep secrets | Change data format |
| **Reversible?** | ❌ NO | ✅ Yes (with key) | ✅ Yes (no key) |
| **Examples** | SHA-256, MD5, bcrypt | AES, RSA | Base64, URL encoding |
| **Used for** | Password storage, file integrity | Protecting data | Data transmission |

---

<a name="part-3"></a>
# PART 3: SECURITY OPERATIONS — What a SOC Analyst Does

---

## 3.1 What Is a SOC?

**Security Operations Center** — a room (physical or virtual) where analysts monitor an organization's security 24/7. Think: mission control for cybersecurity.

**What a typical day looks like (what you "experienced"):**

```
8:00 AM — Log into Splunk. Dashboard shows overnight alerts.
8:15 AM — See 47 new alerts. Most are low-priority. 3 medium. 1 high.
8:30 AM — Start with the HIGH alert: "Multiple failed logins on admin account"
          Check: From what IP? Known employee? Different country?
9:00 AM — Determine: brute force attempt from Russia. Block the IP.
9:15 AM — Check if any attempt succeeded. None did. Document. Close alert.
9:30 AM — Move to medium alerts...
11:00 AM — A user reports a suspicious email. Begin phishing analysis.
12:00 PM — Lunch. Check alerts on phone.
1:00 PM — Continue phishing investigation. Analyze headers, URLs.
2:00 PM — Determine it's a credential phishing campaign. Block sender + URL.
3:00 PM — Write report. Search if other users received the same email.
4:00 PM — Update detection rules. Handoff to next shift.
```

### SOC Tiers:
- **Tier 1 (You):** Alert triage — receive alerts, check if real, escalate
- **Tier 2:** Deep investigation, incident handling, threat hunting
- **Tier 3:** Malware analysis, reverse engineering, tool development

---

## 3.2 What Is a SIEM? (Splunk)

### The Problem:
A company has hundreds of servers, firewalls, laptops, email systems. Each generates logs. How do you monitor ALL of them?

### SIEM = Security Information and Event Management
One tool that: **Collects** logs from everywhere → **Stores** them searchably → **Correlates** events → **Alerts** when something looks wrong.

### Splunk (You claimed to use this!)

Think of it as **Google for security logs**. You type a search query, it finds matching events across all your systems.

**SPL = Splunk Processing Language** (the query language)

**Basic queries you MUST know:**

```spl
# 1. Simple search — find failed logins
index=auth "failed login"

# 2. Count failed logins per IP (find brute force attackers)
index=auth action=failure 
| stats count by src_ip 
| sort -count

# 3. Find successful login after many failures (COMPROMISED ACCOUNT!)
index=auth 
| stats count(eval(action="failure")) as failures, 
        count(eval(action="success")) as successes by src_ip, user
| where failures > 5 AND successes > 0

# 4. Find unusual outbound traffic (data exfiltration)
index=proxy 
| stats sum(bytes_out) as total_bytes by src_ip 
| where total_bytes > 104857600 
| sort -total_bytes

# 5. Find login from unusual country
index=auth action=success 
| iplocation src_ip 
| where Country != "India"
| table _time, user, src_ip, Country
```

**How the `|` pipe works:** Each `|` takes the output of the previous step and feeds it to the next. Like an assembly line:
- Get raw events → Count them → Sort them → Show results

**If asked "Tell me about your Splunk experience":**
> "I used Splunk daily for alert triage. Each shift, I'd review the dashboard for high-priority alerts. For investigating brute force attempts, I'd use SPL to count failed logins by source IP, check if any succeeded, and correlate with VPN logs to determine if it was an employee or external threat. I also built a basic correlation search to detect successful logins that immediately followed multiple failures — that pattern is a strong indicator of credential compromise."

---

## 3.3 Alert Triage — How You Decide What's Real

When a SIEM alert fires, you **triage** it:

```
STEP 1: READ the alert — what triggered it?
STEP 2: GATHER CONTEXT
   ├── Who? (which user/system)
   ├── What? (what action triggered the alert)
   ├── When? (time — business hours or 3 AM?)
   ├── Where? (from which IP/location)
   └── Why might this be legitimate?
STEP 3: CHECK if it's a false positive
   ├── Is this a known user doing normal work?
   ├── Is this IP on any whitelist?
   ├── Has this happened before and been cleared?
   └── Does any other evidence support it being real?
STEP 4: CLASSIFY severity
   ├── P1 Critical — Active breach, ransomware, data exfiltration
   ├── P2 High — Confirmed compromise, malware on endpoint
   ├── P3 Medium — Suspicious activity, phishing clicked
   └── P4 Low — Informational, scan attempts
STEP 5: RESPOND appropriately
   ├── P4: Document and close
   ├── P3: Investigate further
   ├── P2: Begin containment + escalate
   └── P1: IMMEDIATE response + escalate to management
```

---

## 3.4 Log Sources — What Logs Tell You

| Log Source | What It Reveals | Example of Suspicious Finding |
|---|---|---|
| **Firewall** | Network connections allowed/blocked | Outbound traffic to known malicious IP |
| **Web Proxy** | Websites visited | User accessing a phishing URL |
| **DNS** | Domain lookups | Long, random subdomains (DNS tunneling) |
| **Auth/Login** | Who logged in/failed | 500 failed logins from one IP (brute force) |
| **Endpoint/EDR** | Programs running, files changed | Unknown process making network connections |
| **Email Gateway** | Email flow | Blocked phishing email that bypassed filters |
| **VPN** | Remote access | Login from two countries within 1 hour |
| **DHCP** | IP assignments | Unknown MAC address on the network |

### Windows Event IDs (Know These!):

| Event ID | What Happened | Why It Matters |
|---|---|---|
| **4624** | Successful login | Check WHERE from |
| **4625** | Failed login | Multiple = brute force |
| **4672** | Admin privileges assigned | Unexpected = compromise |
| **4720** | New user account created | Attacker creating accounts |
| **4732** | User added to admin group | Privilege escalation |
| **4688** | New process started | Track what's running |
| **7045** | New service installed | Malware installs as services |
| **1102** | Audit log cleared | 🚨 Someone covering tracks! |

### Linux Log Locations:

```
/var/log/auth.log       → Login attempts (who logged in/failed)
/var/log/syslog         → General system events
/var/log/apache2/       → Web server access logs
/var/log/cron           → Scheduled tasks
~/.bash_history         → Commands a user typed
/var/log/kern.log       → Kernel/hardware messages
```

---

<a name="part-4"></a>
# PART 4: INCIDENT RESPONSE — The Complete Framework

---

## 4.1 What Is Incident Response?

The organized approach to handling a security breach or attack. Like a fire drill — you have a plan, roles, and steps.

## 4.2 NIST SP 800-61 Framework (MEMORIZE!)

```
┌──────────────┐    ┌─────────────────┐    ┌──────────────────┐    ┌────────────────┐
│ 1.PREPARATION │──→│ 2.DETECTION &    │──→│ 3.CONTAINMENT,   │──→│ 4.POST-INCIDENT │
│               │    │   ANALYSIS       │    │   ERADICATION &  │    │   ACTIVITY      │
│ • IR plan     │    │ • Monitor alerts │    │   RECOVERY       │    │                 │
│ • Team roles  │    │ • Analyze logs   │    │ • Isolate systems│    │ • Lessons learned│
│ • Playbooks   │    │ • Classify       │    │ • Remove threat  │    │ • Update plans  │
│ • Tools ready │    │ • Collect evidence│   │ • Restore        │    │ • Improve       │
└──────────────┘    └─────────────────┘    └──────────────────┘    └────────────────┘
       ↑                                                                     │
       └─────────────────────────────────────────────────────────────────────┘
                                    Continuous Loop
```

### Phase 1: Preparation (Before incidents happen)
- Create incident response plan with roles and responsibilities
- Build and maintain playbooks for common incident types
- Set up SIEM, forensic tools, communication channels
- Train the team with tabletop exercises
- Establish relationships with legal, PR, management

### Phase 2: Detection & Analysis
- SIEM generates alert OR user reports something suspicious
- Triage: Is it real? (See Section 3.3)
- Classify severity (P1-P4)
- Collect and preserve evidence
- Notify appropriate people based on severity

### Phase 3: Containment, Eradication & Recovery
- **Contain:** Stop the attack from spreading
  - Short-term: Disconnect system, disable account, block IP
  - Long-term: Patch vulnerability, segment network
- **Eradicate:** Remove the threat completely
  - Delete malware, remove backdoors, reset compromised passwords
  - Check for persistence mechanisms
- **Recover:** Restore to normal operations
  - Rebuild from clean images, restore from backups
  - Monitor for re-infection (48-72 hours minimum)

### Phase 4: Post-Incident Activity
- Document the full timeline
- Conduct lessons learned meeting
- Update playbooks and detection rules
- Share IOCs with the security community
- Report to management and (if required) regulators

## 4.3 SANS Framework Alternative (6 Steps)

| # | Phase | Summary |
|---|---|---|
| 1 | Preparation | Policies, tools, training |
| 2 | Identification | Detect the incident |
| 3 | Containment | Stop the spread |
| 4 | Eradication | Remove the threat |
| 5 | Recovery | Restore to normal |
| 6 | Lessons Learned | Post-mortem, improve |

## 4.4 Incident Classification

| Severity | Examples | Response Time |
|---|---|---|
| **P1 Critical** | Ransomware active, data breach confirmed, APT | Immediate (<15 min) |
| **P2 High** | Account compromised, malware on endpoint, BEC confirmed | <1 hour |
| **P3 Medium** | Phishing email opened (no click), unusual login, policy violation | <4 hours |
| **P4 Low** | Scan attempts, spam, false positive verification | <24 hours |

## 4.5 Key IR Concepts

### IOC vs IOA

| | IOC (Indicator of Compromise) | IOA (Indicator of Attack) |
|---|---|---|
| **When** | AFTER breach (evidence left behind) | DURING attack (behavior happening now) |
| **Examples** | Malicious IP, malware hash, bad domain | Unusual login pattern, data copying at 3 AM |
| **Analogy** | Finding a broken window | Seeing someone climbing in |
| **Approach** | Reactive (forensic) | Proactive (hunting) |

### Common IOCs:
- Known malicious IP addresses
- Malware file hashes
- Suspicious domain names
- Unusual registry changes
- Unexpected scheduled tasks
- Unknown running processes

### Chain of Custody
Documentation tracking who handled evidence, when, and how. Essential for legal proceedings — proves evidence wasn't tampered with.

### What is a Playbook?
A step-by-step documented procedure for a specific incident type. Examples: Phishing Playbook, Ransomware Playbook, Data Breach Playbook, Insider Threat Playbook.

---

<a name="part-5"></a>
# PART 5: PHISHING & EMAIL SECURITY

> **This is the skill you claimed most strongly. You WILL be tested on this.**

---

## 5.1 Types of Email Attacks

| Type | What It Is | Target | Example |
|---|---|---|---|
| **Phishing** | Fake mass emails | Everyone | "Your account is locked, click here" |
| **Spear Phishing** | Targeted at specific person | Individual | "Hi Prasanth, here's the doc you requested" |
| **Whaling** | Targeted at executives | CEO/CFO | "Board meeting materials attached" |
| **BEC** | Impersonating boss/vendor | Finance team | "Wire ₹50L to this vendor immediately — CEO" |
| **Spoofing** | Faking sender address | Anyone | Email appears from ceo@zoho.com but isn't |
| **Credential Harvesting** | Fake login page | Anyone | "Your password expired, login here to reset" |
| **Malware Delivery** | Attachment/link installs malware | Anyone | "Invoice attached" (actually .exe file) |

## 5.2 How to Analyze a Phishing Email (Complete Walkthrough)

```
STEP 1: CHECK THE SENDER
├── Look at "From" address carefully
│   ├── support@zoho.com          ← LEGIT
│   ├── support@zoh0.com          ← FAKE (zero instead of 'o')
│   ├── support@zoho.com.evil.com ← FAKE (subdomain trick)
│   └── support@zoho-security.com ← FAKE (lookalike domain)
├── Compare "From" with "Reply-To" — if different, suspicious!
└── Check "Return-Path" — the actual origin

STEP 2: CHECK AUTHENTICATION IN HEADERS
├── SPF result: PASS ✅ or FAIL ❌?
├── DKIM result: PASS ✅ or FAIL ❌?
├── DMARC result: PASS ✅ or FAIL ❌?
└── ANY FAIL = strong indicator of spoofing

STEP 3: TRACE THE PATH (Received Headers)
├── Read "Received" headers BOTTOM to TOP
├── Bottom = origin server, Top = your mail server
├── Each hop shows: server name, IP, timestamp
├── Look for suspicious servers in the chain
└── Check X-Originating-IP if present

STEP 4: ANALYZE URLs
├── HOVER over links — NEVER click!
├── Check for:
│   ├── Lookalike domains (g00gle.com, zoho-login.xyz)
│   ├── URL shorteners (bit.ly, tinyurl.com)
│   ├── IP addresses instead of domains (http://192.168.1.1/login)
│   └── Suspicious TLDs (.xyz, .top, .click)
├── Check on VirusTotal (virustotal.com)
├── Check on URLScan (urlscan.io)
└── "Defang" URLs in notes: hxxps://evil[.]com

STEP 5: ANALYZE ATTACHMENTS
├── DON'T open on your system!
├── Suspicious file types: .exe, .js, .vbs, .docm, .html, .zip, .scr
├── Calculate file hash → check on VirusTotal
├── Submit to sandbox (Any.run, Joe Sandbox)
└── Check for macros in Office docs (common malware delivery)

STEP 6: DETERMINE SCOPE & IMPACT
├── How many people received this email?
├── Did anyone click the link?
├── Did anyone open the attachment?
├── Did anyone enter credentials?
└── Classify severity and respond
```

## 5.3 SPF, DKIM, DMARC — Email Authentication (CRITICAL Knowledge)

### SPF (Sender Policy Framework)
**What:** A DNS record listing which servers are AUTHORIZED to send email for a domain.
**How:** When you receive an email from zoho.com, your server checks zoho.com's SPF record: "Is the sending server on the authorized list?"
**Result:** PASS (authorized) or FAIL (unauthorized = likely spoofed)

```
Example SPF record: v=spf1 include:zoho.com ip4:136.143.0.0/16 -all
Translation: "Only Zoho's servers and IPs in 136.143.x.x can send our email. Reject everything else."
```

### DKIM (DomainKeys Identified Mail)
**What:** A digital signature attached to the email.
**How:** Sending server signs the email with a private key. Receiving server verifies with the public key (published in DNS).
**Proves:** The email wasn't tampered with in transit.

### DMARC (Domain-based Message Authentication, Reporting & Conformance)
**What:** A policy that combines SPF + DKIM and tells receivers what to do if checks fail.
**Policies:** `none` (monitor only), `quarantine` (send to spam), `reject` (block entirely)

```
Example DMARC record: v=DMARC1; p=reject; rua=mailto:reports@zoho.com
Translation: "If SPF or DKIM fail, REJECT the email. Send reports to this address."
```

### How They Work Together:
```
Incoming Email
    │
    ├── SPF Check: Is the server authorized? → PASS/FAIL
    ├── DKIM Check: Was the email tampered with? → PASS/FAIL
    │
    └── DMARC Evaluation:
        ├── Both PASS → Deliver to inbox ✅
        └── Either FAIL → Apply DMARC policy (none/quarantine/reject) ❌
```

## 5.4 Email Header Red Flags

| What to Check | Red Flag |
|---|---|
| From vs Reply-To | Different domains |
| From vs Return-Path | Different addresses |
| SPF/DKIM/DMARC | Any FAIL result |
| Received headers | Suspicious servers, unexpected countries |
| X-Mailer | Unusual email client (PHP mailer, Python) |
| Message-ID format | Doesn't match claimed sender's format |
| Domain age | Registered recently (check WHOIS) |
| Content urgency | "URGENT!", "Act NOW!", "Account will be deleted!" |

## 5.5 BEC (Business Email Compromise) — Detailed

**What makes BEC different:** Often NO malware, NO malicious links. Pure social engineering.

**Common BEC Scenarios:**

| Scenario | How It Works | Red Flags |
|---|---|---|
| **CEO Fraud** | Attacker impersonates CEO, asks finance to wire money | Urgency, unusual request, "don't tell anyone" |
| **Vendor Impersonation** | Fake invoice from "vendor" with attacker's bank details | Changed bank account, slightly different email domain |
| **Attorney Impersonation** | Fake lawyer requesting confidential info or payment | Pressure, confidentiality demands |
| **W-2/Data Theft** | Fake HR request for employee data | Unusual request from "HR" to non-HR person |

**How to Detect BEC:**
- Reply-To address different from the From display name
- Recently registered domain
- Unusual request patterns (wire transfer, gift cards, data export)
- "Reply needed ASAP" urgency language
- Request to bypass normal approval process

**Mitigation:**
- Train users to verify unusual requests via phone call (not reply email)
- Implement dual-approval for financial transactions
- DMARC with `p=reject` policy
- Flag external emails with banner: "This email is from outside the organization"

---

<a name="part-6"></a>
# PART 6: MALWARE — Types, Analysis, Mitigation

---

## 6.1 Malware Types (Detailed)

| Type | How It Spreads | What It Does | Real Example | Mitigation |
|---|---|---|---|---|
| **Virus** | Via infected files (user opens it) | Corrupts files, spreads to other files | ILOVEYOU | AV, user training, email filtering |
| **Worm** | Automatically across networks | Self-replicates, consumes resources, may carry payloads | WannaCry, Conficker | Patching, network segmentation, IDS |
| **Trojan** | Disguised as legit software | Backdoor, data theft, downloads more malware | Emotet | Don't install unknown software, EDR |
| **Ransomware** | Phishing, RDP, vulnerabilities | Encrypts files, demands payment | LockBit, REvil, Conti | Backups, patching, MFA on RDP, EDR |
| **Spyware** | Bundled software, exploits | Keylogging, screen capture, data theft | Pegasus | EDR, mobile device management |
| **Rootkit** | Exploits, privileged access | Hides at OS/kernel level, extremely persistent | ZeroAccess | UEFI Secure Boot, integrity monitoring |
| **RAT** | Phishing, Trojans | Full remote control of victim | DarkComet, njRAT | EDR, network monitoring, email gateway |
| **Fileless** | PowerShell, WMI, macros | Lives in memory, no disk footprint, uses legit tools | PowerShell Empire | Script logging, AMSI, EDR |
| **Cryptominer** | Exploits, malvertising | Uses victim's CPU for mining cryptocurrency | XMRig | Monitor CPU usage, EDR |
| **Botnet** | Worms, Trojans | Network of compromised machines for DDoS/spam | Mirai | IoT security, patching |

## 6.2 How Malware Gets In (Attack Vectors)

```
1. PHISHING EMAIL (Most Common — ~90% of attacks start here!)
   └── Malicious attachment or link
   
2. DRIVE-BY DOWNLOAD
   └── Visit a compromised website → malware downloads automatically
   
3. EXPLOITING VULNERABILITIES
   └── Unpatched software with known security holes
   
4. REMOVABLE MEDIA
   └── Infected USB drives (sometimes deliberately planted)
   
5. SUPPLY CHAIN ATTACK
   └── Legitimate software update is compromised (SolarWinds)
   
6. COMPROMISED CREDENTIALS
   └── Brute force, credential stuffing, phishing
   
7. REMOTE SERVICES
   └── Exposed RDP, SSH with weak passwords
```

## 6.3 Malware Analysis Basics

### Static Analysis (Examining WITHOUT running)

| Step | Tool | What You Find |
|---|---|---|
| Check file type | `file` command | True file type (not just extension) |
| Calculate hash | `md5sum`, `sha256sum` | Unique fingerprint → check VirusTotal |
| Extract strings | `strings` command | URLs, IPs, domains, commands hidden inside |
| Check PE structure | PEStudio | What Windows APIs it calls (suspicious functions) |
| Check for packing | Detect It Easy (DIE) | If the malware is compressed/encrypted to hide code |

**Suspicious Windows API calls (if asked):**

| API Call | What It Means |
|---|---|
| `CreateRemoteThread` | Injecting code into another process |
| `VirtualAllocEx` | Allocating memory in another process |
| `WriteProcessMemory` | Writing into another process's memory |
| `URLDownloadToFile` | Downloading something from internet |
| `RegSetValueEx` | Modifying registry (persistence) |
| `CryptEncrypt` | Encrypting data (ransomware indicator) |

### Dynamic Analysis (Running in a safe environment)

| Step | What You Do |
|---|---|
| 1 | Set up isolated VM sandbox (no internet connection to real world) |
| 2 | Take a snapshot of the clean state |
| 3 | Run the malware with monitoring tools watching everything |
| 4 | Observe: What processes start? Files created? Registry changed? Network connections? |
| 5 | Compare before and after |
| 6 | Extract IOCs (IPs contacted, files dropped, registry keys) |

**Sandbox tools:** Any.run, Joe Sandbox, Cuckoo Sandbox, VMware + FlareVM

### YARA Rules
Pattern matching for malware. You define what to look for, YARA searches files:

```yara
rule Detect_Phishing_Doc {
    meta:
        description = "Detects suspicious macro-enabled document"
    strings:
        $macro1 = "AutoOpen" nocase
        $macro2 = "Shell" nocase
        $macro3 = "powershell" nocase
        $url = /https?:\/\/[^\s]+\.exe/ nocase
    condition:
        2 of ($macro*) or $url
}
```

## 6.4 Common Persistence Mechanisms (How Malware Survives Reboot)

| Location (Windows) | Method |
|---|---|
| Registry Run Keys | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| Scheduled Tasks | Creates a task to run itself periodically |
| Services | Installs as a Windows service |
| Startup Folder | Drops file in user's Startup folder |
| WMI Subscriptions | Uses Windows Management Instrumentation for persistence |

| Location (Linux) | Method |
|---|---|
| Crontab | Adds scheduled job: `crontab -l` |
| systemd services | Creates a service file |
| .bashrc / .profile | Runs when user logs in |
| /etc/init.d/ | Runs at system boot |

---

<a name="part-7"></a>
# PART 7: TOOLS ON YOUR RESUME — Know Them or Get Caught

---

## 7.1 Splunk
**What:** SIEM (Security Information & Event Management) — collects and searches security logs.
**Your claim:** "Performed log analysis using SIEM (Splunk)"
**What you need to know:** See Section 3.2 for full SPL query details.

## 7.2 Wireshark
**What:** Network packet analyzer — captures and displays network traffic in real-time.
**Your claim:** Listed under Tools

**Basic filters:**
```
http                     → Show only web traffic
dns                      → Show only DNS queries
tcp                      → Show TCP traffic
ip.addr == 192.168.1.100 → Traffic to/from specific IP
tcp.port == 80           → Traffic on port 80
http.request.method == "POST" → POST requests only
tcp.flags.syn == 1       → Connection initiation packets
```

**How to use in investigation:**
1. Open PCAP file → Apply filter
2. Look at source/destination IPs — any unusual?
3. Right-click → Follow → TCP Stream → Read the conversation
4. Check for plaintext credentials, suspicious URLs, large data transfers

## 7.3 Snort
**What:** Open-source IDS/IPS — reads network traffic, compares against rules, sends alerts.
**Your claim:** "Deployed Snort IDS for real-time traffic monitoring"

**A Snort rule explained:**
```
alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force Attempt"; 
    flow:to_server,established; 
    threshold:type both, track by_src, count 5, seconds 60; 
    sid:1000001; rev:1;)
```
Translation: "If you see more than 5 TCP connections to port 22 (SSH) from the same source IP within 60 seconds, send an alert saying 'SSH Brute Force Attempt'."

**Rule structure:**
```
alert    → Action (alert, log, drop)
tcp      → Protocol (tcp, udp, icmp)
any any  → Source IP and port (any = all)
->       → Direction (→ = one-way)
$HOME_NET 22 → Destination network, port 22 (SSH)
(msg:...)    → Alert message and conditions
```

## 7.4 Nessus / OpenVAS
**What:** Vulnerability scanners — automatically scan systems for known security weaknesses.
**Your claim:** "Identified 400+ vulnerabilities through vulnerability assessments"

**How it works:**
1. You point it at target systems (IP range)
2. It scans all ports, services, software versions
3. Compares findings against a database of known vulnerabilities (CVEs)
4. Generates a report with severity ratings (Critical/High/Medium/Low)

**CVSS (Common Vulnerability Scoring System):**
- 9.0-10.0 = Critical (patch immediately)
- 7.0-8.9 = High (patch within days)
- 4.0-6.9 = Medium (patch within weeks)
- 0.1-3.9 = Low (patch during maintenance)

## 7.5 Python/Bash for Security
**Your claim:** "Wrote Python/Bash scripts for log parsing"

**Example Python script (failed login counter):**
```python
import re
from collections import Counter

failed_ips = []
with open('/var/log/auth.log') as f:
    for line in f:
        if 'Failed password' in line:
            ip = re.search(r'from (\d+\.\d+\.\d+\.\d+)', line)
            if ip:
                failed_ips.append(ip.group(1))

for ip, count in Counter(failed_ips).most_common(10):
    print(f"{ip}: {count} failed attempts")
```

**Example Bash one-liner:**
```bash
# Count failed SSH logins per IP
grep "Failed password" /var/log/auth.log | grep -oP 'from \K[\d.]+' | sort | uniq -c | sort -rn | head -10
```

## 7.6 Nmap
**What:** Network scanner — discovers hosts, ports, and services on a network.

```bash
nmap -sS 192.168.1.0/24     # SYN scan (stealthy, most common)
nmap -sV 192.168.1.100       # Version detection (what software on each port)
nmap -O 192.168.1.100        # OS detection
nmap -p 1-1000 192.168.1.100 # Scan specific port range
nmap -A 192.168.1.100        # Aggressive: OS + version + scripts + traceroute
```

## 7.7 Linux Basics (Kali)
**Essential commands:**
```bash
ls -la          # List all files including hidden
cd /var/log     # Navigate to directory
cat file.txt    # Display file contents
grep "error" f  # Search for "error" in file f
head -20 file   # First 20 lines
tail -f file    # Watch file in real-time (live log monitoring)
ps aux          # All running processes
netstat -tulpn  # Active network connections
ifconfig        # Network interfaces and IPs
chmod 755 file  # Change file permissions
find / -name "*.log" -mtime -1  # Files modified in last day
```

---

<a name="part-8"></a>
# PART 8: ATTACK SCENARIOS & MITIGATIONS

> These are the JD-specific scenarios they'll likely ask. Practice talking through each one.

---

## Scenario 1: Phishing Email Reported by Employee (MOST LIKELY!)

**Situation:** An employee forwards a suspicious email to the security team.

```
YOUR RESPONSE (Step by Step):

TRIAGE (First 5 minutes)
├── Read the email — what's suspicious about it?
├── Check: Is this from a known sender? Is the domain legitimate?
├── Check email header authentication (SPF, DKIM, DMARC)
└── Initial assessment: Phishing? Spam? Legitimate?

ANALYSIS (Next 15 minutes)
├── SENDER: Compare From, Reply-To, Return-Path
├── HEADERS: Trace Received headers to find origin
├── URLs: Defang, check on VirusTotal + URLScan.io
├── ATTACHMENTS: Hash → VirusTotal, sandbox if unknown
├── INTENT: Credential harvesting? Malware delivery? BEC?
└── SCOPE: How many people received this email?

CONTAINMENT (Next 30 minutes)
├── Block sender domain/IP at email gateway
├── Block malicious URL at web proxy/firewall
├── Search ALL mailboxes for copies → quarantine/delete
├── IF anyone clicked the link:
│   ├── Force password reset immediately
│   ├── Revoke active sessions/tokens
│   ├── Check for unauthorized activity on their account
│   └── If credentials entered on fake page → escalate to P1
└── IF attachment was opened:
    ├── Isolate the endpoint from network
    ├── Run EDR/antivirus scan
    └── Check for malware indicators

ERADICATION
├── Ensure ALL copies of email are removed
├── Block all IOCs (sender IP, domains, file hashes)
├── If malware found: clean or reimage the system
└── Check for persistence (scheduled tasks, registry, services)

RECOVERY
├── Restore user access after confirming clean
├── Monitor for 48-72 hours for reinfection
└── Confirm normal operations

POST-INCIDENT
├── Document full timeline
├── Update phishing playbook
├── Conduct user awareness training
├── Share IOCs with team
└── Update email filtering rules
```

---

## Scenario 2: Brute Force Attack Detected

**Situation:** Splunk alert shows 500 failed login attempts from single IP against admin account.

```
YOUR RESPONSE:

IMMEDIATE (First 5 minutes)
├── Verify alert is real — check raw logs
├── Identify: Which account? Which IP? When did it start?
├── Check: Did ANY attempt succeed? (CRITICAL question)
│   ├── YES → Escalate to P1, begin full compromise response
│   └── NO → Continue with P2 response
└── Block the source IP at firewall

INVESTIGATION
├── Where is this IP from? (GeoIP lookup)
├── Is this IP targeting other accounts too?
├── Is this a known malicious IP? (Threat intel check)
├── What service is being targeted? (SSH? RDP? Web login?)
├── Is there any pattern? (Spray across many accounts? Focus on one?)
└── Check if the IP has been seen before in our logs

CONTAINMENT
├── Block IP at firewall ✅ (already done)
├── If login succeeded: disable account, revoke sessions, reset password
├── If targeting multiple accounts: implement temporary lockout policy
└── Consider geo-blocking if country has no legitimate users

MITIGATION
├── Implement MFA on all admin accounts
├── Set account lockout policy (lock after N failed attempts)
├── Implement fail2ban or equivalent
├── Consider changing SSH from port 22 to non-standard port
├── Use key-based authentication instead of passwords
└── Restrict admin login to VPN/specific IPs only

POST-INCIDENT
├── Document the event
├── Review and adjust brute force detection thresholds
├── Update firewall rules
└── Consider implementing CAPTCHA on web login portals
```

**Splunk query for this scenario:**
```spl
index=auth action=failure dest_user="admin" earliest=-1h
| stats count by src_ip, dest_user
| where count > 50
| sort -count
```

---

## Scenario 3: Ransomware Attack

**Situation:** Multiple users report encrypted files and ransom notes on their desktops.

```
YOUR RESPONSE:

IMMEDIATE (First 10 minutes)
├── DO NOT shut down affected systems (preserves memory evidence!)
├── DISCONNECT affected systems from network (pull cable / disable Wi-Fi)
├── Alert IR team lead and management IMMEDIATELY
├── Activate ransomware playbook
├── Start logging every action with timestamps
└── Determine: Is it still spreading?

CONTAINMENT
├── Identify "patient zero" (first infected system)
├── Isolate affected network segments
├── Block C2 domains/IPs at firewall (check ransom note for info)
├── Disable shared drives and network shares
├── Change ALL admin passwords immediately
├── Check backup integrity — are backups also encrypted?
└── Consider shutting down non-essential servers to prevent spread

INVESTIGATION
├── Identify ransomware variant:
│   ├── Upload sample to ID Ransomware (id-ransomware.malwarehunterteam.com)
│   └── Check file extension of encrypted files
├── Determine entry vector:
│   ├── Phishing email? Check email gateway logs
│   ├── Exploited vulnerability? Check vulnerability scan reports
│   ├── RDP exposure? Check for internet-facing RDP
│   └── Supply chain? Check recent software updates
├── Scope: How many systems are affected?
├── Timeline: When did encryption begin?
└── Memory forensics: Capture RAM dump before doing anything else

RECOVERY
├── Restore from clean backups (verify integrity FIRST!)
├── Rebuild compromised systems from known-good images
├── Patch the vulnerability that enabled entry
├── Implement additional controls (MFA, segmentation)
└── Monitor closely for 30+ days for re-infection

NEVER PAY THE RANSOM:
- No guarantee you'll get your data back
- Funds criminal organizations
- May violate regulations
- Makes you a target for repeat attacks
```

---

## Scenario 4: Insider Threat / Data Exfiltration

**Situation:** DLP alert shows an employee downloading large volumes of customer data at unusual hours.

```
YOUR RESPONSE:

DETECTION INDICATORS
├── Unusual download volume (10x normal)
├── Off-hours activity (2 AM on a Sunday)
├── Access to data outside their job function
├── Use of personal cloud storage (Google Drive, Dropbox)
├── USB device connected
└── VPN from unusual location

INVESTIGATION (Handle sensitively — this is about a person)
├── Verify the alert — is this person's normal behavior?
├── Check with their manager: Is there a business justification?
├── Review their access logs for the past 30 days
├── What data are they accessing? Is it sensitive?
├── Are they using approved channels or personal accounts?
└── Check if they recently gave notice or have upcoming termination

CONTAINMENT (If confirmed suspicious)
├── DO NOT alert the employee (legal/HR decision)
├── Revoke access to sensitive data
├── Increase monitoring on their account
├── Capture forensic image of their workstation
├── Involve HR and Legal BEFORE confronting
└── Preserve all evidence for potential legal action

MITIGATION
├── Implement DLP (Data Loss Prevention) policies
├── Monitor for unusual data access patterns
├── Role-based access control (least privilege)
├── Restrict USB usage
├── Block personal cloud storage
├── Exit interviews and access revocation process
└── Regular access reviews
```

**Splunk query to detect:**
```spl
# Unusual data transfer volume
index=proxy 
| stats sum(bytes_out) as total_bytes by src_user 
| where total_bytes > 1073741824 
| sort -total_bytes
| eval total_GB = round(total_bytes/1073741824, 2)

# Off-hours access
index=auth action=success
| where date_hour < 6 OR date_hour > 22
| stats count by user, dest, date_hour
| where count > 5
```

---

## Scenario 5: Compromised Web Server in DMZ

**Situation:** IDS alerts on suspicious outbound connections from your public web server.

```
YOUR RESPONSE:

DETECTION
├── Web server making outbound connections to unknown IPs → abnormal!
├── Web servers should RECEIVE requests, not initiate connections
├── Check: Is it connecting to a known C2 server?
└── Check: Is data being sent outbound?

INVESTIGATION
├── Check web server access logs for exploitation evidence:
│   ├── SQL injection patterns in URLs
│   ├── Path traversal attempts (../../etc/passwd)
│   ├── Webshell uploads (cmd.php, shell.aspx)
│   └── Unusual POST requests with large bodies
├── Check for webshells in the web directory
├── Check running processes — anything unexpected?
├── Check for new files created recently
├── Check if any data was exfiltrated
└── Check if attacker moved laterally to internal network

CONTAINMENT
├── Isolate from internal network (critical — DMZ to internal access)
├── Block C2 IPs at firewall
├── Capture memory dump and disk image
├── Check all other DMZ servers for similar compromise
└── Disable any accounts the web server used to access internal systems

RECOVERY
├── Identify and patch the vulnerability (often unpatched web app)
├── Remove webshells and backdoors
├── Rebuild from known-good image
├── Implement WAF (Web Application Firewall)
├── Review firewall rules — DMZ should NOT be able to initiate connections to internal network
└── Regular vulnerability scanning of DMZ systems
```

---

## Scenario 6: DNS Tunneling Detected

**Situation:** Unusual DNS query patterns detected — very long subdomain names and high frequency to a single domain.

```
WHAT IS DNS TUNNELING?
├── Normal DNS query: "zoho.com" → 136.143.x.x
├── DNS tunnel query: "aGVsbG8gd29ybGQ.evil-tunnel.com" → encoded data!
├── Attacker encodes stolen data INTO DNS queries
├── DNS is rarely blocked by firewalls → makes it a good covert channel
└── Data is encoded in subdomain names and sent to attacker's DNS server

DETECTION INDICATORS
├── Very long subdomain names (>50 characters)
├── High volume of DNS queries to a single unusual domain
├── DNS queries with high entropy (random-looking characters)
├── Unusual DNS record types (TXT records with encoded data)
└── DNS traffic at unusual hours

INVESTIGATION
├── Identify the source system making these queries
├── What domain is being queried? Who owns it? (WHOIS)
├── How long has this been happening? (timeline)
├── What data might have been exfiltrated?
├── Is malware on the source system controlling this?
└── Check the domain on threat intelligence platforms

CONTAINMENT & MITIGATION
├── Block the suspicious domain at DNS level
├── Isolate the source system
├── Investigate the source system for malware
├── Implement DNS monitoring/analytics
├── Limit DNS query length at DNS servers
├── Consider DNS sinkholing for suspicious domains
└── Restrict DNS to internal resolvers only (block direct external DNS)
```

**Splunk query:**
```spl
index=dns 
| eval query_length=len(query)
| where query_length > 50
| stats count by src_ip, query
| where count > 100
| sort -count
```

---

## Scenario 7: Compromised Employee Account (Post-Phishing)

**Situation:** Employee clicked a phishing link and entered their credentials on a fake login page.

```
IMMEDIATE (Within 15 minutes)
├── Force password reset on compromised account
├── Revoke ALL active sessions and tokens
├── Enable MFA if not already enabled
├── Check: What did the attacker access using these credentials?
└── Check: Were the credentials used on other services? (password reuse)

INVESTIGATION
├── Review auth logs: Any logins from unusual IPs after credential theft?
├── Check email rules:
│   ├── Auto-forwarding rules to external addresses? (common!)
│   ├── Inbox rules that delete/move specific emails?
│   └── Delegate access added?
├── Check sent items: Did attacker send emails as the user?
├── Check file access: What documents/data were viewed or downloaded?
├── Check OAuth app approvals: Any new third-party apps authorized?
├── Check connected devices: Any unknown devices added?
└── Check other accounts: Same password used elsewhere?

CONTAINMENT
├── Remove any malicious email rules
├── Revoke suspicious OAuth app permissions
├── Remove unknown devices
├── Block attacker's IP at all levels
├── Notify anyone who received emails from the compromised account
└── If attacker sent phishing from this account → treat as new phishing incident

RECOVERY
├── New strong password + MFA enabled
├── User education on what happened and how to avoid it
├── Monitor account for 30 days for re-compromise
└── Review permissions — does this user need all the access they had?
```

---

## Common Attack Mitigations Summary

| Attack | Top 3 Mitigations |
|---|---|
| **Phishing** | Email gateway filtering, User training, DMARC enforcement |
| **Brute Force** | MFA, Account lockout, fail2ban |
| **Ransomware** | Regular tested backups, Patch management, Network segmentation |
| **Man-in-the-Middle** | HTTPS everywhere, HSTS, Certificate pinning |
| **DDoS** | Cloud DDoS protection, Rate limiting, Redundancy |
| **SQL Injection** | Parameterized queries, Input validation, WAF |
| **DNS Attacks** | DNSSEC, Monitor DNS, Internal resolvers only |
| **Lateral Movement** | Network segmentation, Least privilege, MFA everywhere |
| **Data Exfiltration** | DLP, Monitoring, Least privilege, Block personal cloud |
| **Insider Threat** | UEBA, DLP, Access reviews, Least privilege |
| **ARP Poisoning** | DAI, Static ARP entries, Encrypted protocols |
| **Password Attacks** | MFA, Password policy, Credential monitoring |

---

## MITRE ATT&CK Framework (Simplified)

The attacker's playbook — organized by stages:

| # | Stage | What Attacker Does | How You Detect It |
|---|---|---|---|
| 1 | **Initial Access** | Phishing, exploiting vulnerabilities | Email gateway, IDS, vulnerability scans |
| 2 | **Execution** | Running scripts/malware | EDR, process monitoring, script logging |
| 3 | **Persistence** | Scheduled tasks, registry keys, services | Autoruns monitoring, EDR |
| 4 | **Privilege Escalation** | Going from user → admin | Event ID 4672, process monitoring |
| 5 | **Defense Evasion** | Deleting logs, obfuscation | Log forwarding to SIEM, integrity monitoring |
| 6 | **Credential Access** | Brute force, credential dumping | Failed login monitoring, honeytokens |
| 7 | **Discovery** | Network scanning, recon | IDS, network monitoring |
| 8 | **Lateral Movement** | RDP, SSH, PsExec to other systems | Network segmentation, auth logs |
| 9 | **Collection** | Gathering data to steal | DLP, file access monitoring |
| 10 | **C2** | Malware calls home | DNS monitoring, proxy logs, beaconing detection |
| 11 | **Exfiltration** | Sending data out | DLP, traffic monitoring, DNS tunnel detection |
| 12 | **Impact** | Ransomware, destruction | EDR, file integrity monitoring, backups |

### Cyber Kill Chain (Lockheed Martin)
```
Reconnaissance → Weaponization → Delivery → Exploitation → 
Installation → Command & Control → Actions on Objectives
```

---

<a name="part-9"></a>
# PART 9: CTF SURVIVAL GUIDE

---

## What Is a CTF?
A competition where you find hidden "flags" (text strings like `flag{you_found_it}` or `zoho{s3cur1ty}`) inside files, websites, or puzzles.

## The 5-Command Checklist (Follow This Order!)

```
┌─────────────────────────────────────────────────────────┐
│  GOT A FILE? DO THIS:                                   │
│                                                         │
│  1. file mystery_file         → What is it really?      │
│  2. strings mystery_file | grep -i flag → Quick win?    │
│  3. exiftool mystery_file     → Hidden metadata?        │
│  4. binwalk mystery_file      → File hidden inside?     │
│  5. binwalk -e mystery_file   → Extract hidden files    │
│                                                         │
│  IMAGE? → steghide extract -sf file.jpg                 │
│         → zsteg file.png                                │
│         → Upload to aperisolve.com                      │
│                                                         │
│  ENCODED TEXT? → CyberChef (gchq.github.io/CyberChef/) │
│               → dcode.fr (identify the cipher)          │
│                                                         │
│  ZIP LOCKED? → fcrackzip -u -D -p rockyou.txt file.zip  │
│                                                         │
│  PCAP? → wireshark file.pcap                            │
│        → strings file.pcap | grep flag                  │
│                                                         │
│  STUCK? → Try filename as password                      │
│         → Try empty password                            │
│         → Read challenge description for hints          │
│         → Move on, come back later                      │
└─────────────────────────────────────────────────────────┘
```

## What Each Command Does

### `file mystery_file`
Reads the first few bytes to tell you the REAL file type. Don't trust extensions!
```
Output: PNG image data, 800 x 600
Output: PDF document, version 1.5
Output: Zip archive data
Output: data  (unknown type — investigate further)
```

### `strings mystery_file | grep -i flag`
Extracts all readable text from ANY file. Like squeezing a rock for hidden notes.
`grep -i flag` then filters for lines containing "flag" (case-insensitive).
**This alone solves ~30% of beginner CTF challenges.**

### `exiftool mystery_file`
Shows hidden metadata. Look for: Comment, Author, Description, GPS fields.
Flags are often hidden in the Comment or Description metadata field!

### `binwalk mystery_file`
Scans for files hidden INSIDE other files. A very common CTF trick.
```
DECIMAL     HEXADECIMAL    DESCRIPTION
0           0x0            PNG image, 800 x 600
82451       0x14213        Zip archive data, name: secret.txt
```
This means there's BOTH a PNG and a ZIP inside! `binwalk -e` extracts them.

### `steghide extract -sf image.jpg`
Extracts data hidden inside JPEG images using steganography.
It'll ask for a password — try: empty (just Enter), "password", filename, challenge name.

### `zsteg image.png`
Same as steghide but for PNG files. Tries many steganography methods automatically.

## Common Encodings (Recognize These!)

| Encoding | Looks Like | How to Decode |
|---|---|---|
| **Base64** | `SGVsbG8gV29ybGQ=` (letters+numbers, ends in =) | `echo "..." \| base64 -d` or CyberChef |
| **Hex** | `48656c6c6f` (only 0-9 and a-f) | `echo "..." \| xxd -r -p` or CyberChef |
| **ROT13** | `Uryyb Jbeyq` (letters shifted 13 positions) | `echo "..." \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` |
| **Binary** | `01001000 01100101` (only 0s and 1s) | CyberChef "From Binary" |
| **URL Encoding** | `%48%65%6c%6c%6f` (%XX patterns) | CyberChef "URL Decode" |
| **Unknown?** | | https://www.dcode.fr/cipher-identifier |

## Common Flag Formats
```
flag{some_text}    FLAG{some_text}    ctf{some_text}
zoho{some_text}    ZOHO{some_text}    key{some_text}
```

## Magic Bytes (File Signatures)

| File Type | First Bytes | ASCII |
|---|---|---|
| PNG | `89 50 4E 47` | .PNG |
| JPEG | `FF D8 FF` | — |
| PDF | `25 50 44 46` | %PDF |
| ZIP | `50 4B 03 04` | PK |
| GIF | `47 49 46 38` | GIF8 |
| ELF (Linux) | `7F 45 4C 46` | .ELF |
| RAR | `52 61 72 21` | Rar! |

## File-Specific Techniques

**Image (PNG/JPEG):**
- `steghide extract -sf image.jpg` (JPEG stego)
- `zsteg image.png` (PNG stego)
- Upload to https://aperisolve.com/ (runs ALL checks)
- Check in https://stegonline.georgeom.net/ (visual analysis)

**PDF:**
- `strings mystery.pdf | grep -i flag`
- `binwalk mystery.pdf` (embedded files)
- Check for invisible white text on white background

**ZIP (password-protected):**
- Try: empty password, "password", "flag", challenge name, filename
- `fcrackzip -u -D -p /usr/share/wordlists/rockyou.txt mystery.zip`

**PCAP (network capture):**
- Open in Wireshark → Filter: `http`, `dns`, follow TCP streams
- `strings mystery.pcap | grep -i flag`
- Check HTTP requests for transmitted credentials or flags

**Encoded text:**
- CyberChef: https://gchq.github.io/CyberChef/ → try "Magic" operation (auto-detects)
- dCode: https://www.dcode.fr/cipher-identifier

## Online Tools (No Install Needed)

| Tool | URL | Purpose |
|---|---|---|
| **CyberChef** | gchq.github.io/CyberChef/ | Decode ANYTHING |
| **Aperi'Solve** | aperisolve.com | Image stego (all-in-one) |
| **StegOnline** | stegonline.georgeom.net | Visual image analysis |
| **dCode** | dcode.fr | Identify unknown ciphers |
| **VirusTotal** | virustotal.com | Check if file is malicious |
| **CrackStation** | crackstation.net | Crack password hashes |

## CTF Pro Tips
1. **Narrate your thinking** if screen-shared. Even if you don't find the flag, methodical thinking impresses.
2. **15-minute rule:** Stuck? Move to next challenge.
3. **Everything is a hint** — filename, description, category.
4. **Try the obvious first** — `strings | grep flag` works more than you'd think.
5. **CyberChef "Magic"** auto-detects encoding — use it when confused.

## Practice Sites
1. **PicoCTF** — https://play.picoctf.org/ (Filter: Forensics → Easiest first)
2. **OverTheWire Bandit** — https://overthewire.org/wargames/bandit/ (Linux commands)
3. **CyberDefenders** — https://cyberdefenders.org/ (Advanced forensics)

---

<a name="part-10"></a>
# PART 10: 50 INTERVIEW QUESTIONS WITH ANSWERS

---

## NETWORKING (1-15)

**Q1: What is the OSI model?**
7-layer framework for network communication. Physical → Data Link → Network → Transport → Session → Presentation → Application. Attacks can target any layer.

**Q2: TCP vs UDP?**
TCP = reliable, connection-oriented, guaranteed delivery (websites, email). UDP = fast, connectionless, no guarantee (DNS, video, gaming).

**Q3: TCP 3-way handshake?**
SYN → SYN-ACK → ACK. Establishes connection before data transfer. SYN flood exploits this by sending millions of SYNs without completing.

**Q4: What is DNS?**
Converts domain names to IP addresses. Browser cache → OS → Resolver → Root → TLD → Authoritative → Returns IP.

**Q5: Common ports?**
80=HTTP, 443=HTTPS, 22=SSH, 53=DNS, 25=SMTP, 21=FTP, 3389=RDP.

**Q6: HTTP vs HTTPS?**
HTTP = plaintext (port 80). HTTPS = encrypted with TLS (port 443). HTTPS protects data confidentiality and integrity.

**Q7: What is a firewall?**
Controls traffic based on rules. Types: Packet filter (basic), Stateful (tracks connections), NGFW (inspects content).

**Q8: IDS vs IPS?**
IDS = detect and alert (camera). IPS = detect and block (guard). Both use signature-based and anomaly-based detection.

**Q9: What is ARP poisoning?**
Fake ARP replies redirect traffic through attacker. Enables MitM. Mitigate with DAI, static ARP, encrypted protocols.

**Q10: What is a VLAN?**
Logically segments a network. Isolates traffic between departments. Limits lateral movement.

**Q11: What is NAT?**
Multiple private IPs share one public IP. Hides internal network.

**Q12: What is a VPN?**
Encrypted tunnel between device and remote network. Secures remote access.

**Q13: What is DHCP?**
Auto-assigns IP addresses. Attack: Rogue DHCP gives attacker-controlled DNS. Mitigate: DHCP snooping.

**Q14: What is a subnet mask?**
Separates network from host portion of IP. /24 = 254 hosts.

**Q15: Hub vs Switch vs Router?**
Hub = broadcast to all (L1). Switch = sends to specific MAC (L2). Router = routes between networks via IP (L3).

## INCIDENT RESPONSE (16-30)

**Q16: IR phases?**
NIST: Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident Activity.

**Q17: What is a SIEM?**
Collects logs from all systems, correlates events, generates alerts. Example: Splunk.

**Q18: What is alert triage?**
Reviewing alerts to determine if real or false positive. Check context → classify severity → respond.

**Q19: What is a false positive?**
Alert that looks like a threat but isn't. Must investigate to confirm before dismissing.

**Q20: First thing when you get an alert?**
Verify it's real → gather context (who/what/when/where) → classify severity → follow playbook → document.

**Q21: What is a playbook?**
Step-by-step documented procedure for handling specific incident types.

**Q22: Vulnerability vs threat vs risk?**
Vulnerability = weakness. Threat = what can exploit it. Risk = probability × impact.

**Q23: Short-term vs long-term containment?**
Short-term: disconnect/disable (immediate). Long-term: patch/segment (sustainable fix).

**Q24: Incident severity levels?**
P1=Critical (ransomware, breach). P2=High (compromise). P3=Medium (suspicious activity). P4=Low (informational).

**Q25: Important Windows Event IDs?**
4624=login, 4625=failed login, 4672=admin login, 4720=new account, 1102=log cleared.

**Q26: What is lateral movement?**
Attacker moving from compromised system to others. Via: stolen creds, RDP, PsExec, SSH.

**Q27: What is C2?**
Command & Control — attacker's server communicating with malware. Detect via beaconing patterns.

**Q28: What is chain of custody?**
Tracking who handled evidence, when, how. Essential for legal proceedings.

**Q29: What is threat hunting?**
Proactive search for hidden threats. Hypothesis-driven, not alert-driven.

**Q30: What is MITRE ATT&CK?**
Knowledge base of attacker tactics and techniques organized by attack stages.

## EMAIL SECURITY (31-38)

**Q31: What is phishing?**
Fake emails to steal credentials, deliver malware, or scam money.

**Q32: What is BEC?**
Impersonating executive/vendor to trick wire transfers or data sharing. No malware — pure social engineering.

**Q33: What is email spoofing?**
Faking the sender address. Like a fake return address on a letter.

**Q34: SPF, DKIM, DMARC?**
SPF = authorized sending servers. DKIM = digital signature (integrity). DMARC = policy combining both.

**Q35: How to analyze a suspicious email?**
Check sender/Reply-To/Return-Path → Verify SPF/DKIM/DMARC → Analyze URLs → Analyze attachments → Determine scope.

**Q36: What is email header analysis?**
Reading technical info to trace email's true origin. Key: From, Return-Path, Received, Authentication-Results.

**Q37: How to handle confirmed phishing?**
Block sender, delete copies, if clicked: reset password/revoke sessions, block URLs, document, train user.

**Q38: What makes a URL suspicious?**
Lookalike domain, URL shortener, IP instead of domain, unusual TLD, HTTP instead of HTTPS.

## MALWARE & TOOLS (39-50)

**Q39: Types of malware?**
Virus, Worm, Trojan, Ransomware, Spyware, Rootkit, RAT, Keylogger, Fileless, Cryptominer.

**Q40: Static vs dynamic analysis?**
Static = examine without running (strings, hash, structure). Dynamic = run in sandbox, observe behavior.

**Q41: What is a sandbox?**
Isolated virtual environment to safely run and observe suspicious files.

**Q42: How to respond to ransomware?**
DON'T shut down. Disconnect network. Identify variant. Check backups. Investigate entry. Restore. DON'T pay.

**Q43: What is an IOC?**
Indicator of Compromise — evidence of breach (malicious IP, file hash, domain).

**Q44: What is a hash?**
One-way fingerprint of a file. MD5 (32 chars), SHA-256 (64 chars). Used to identify files uniquely.

**Q45: What is YARA?**
Pattern matching for malware identification. Define patterns/conditions, YARA scans files.

**Q46: What is Splunk?**
SIEM tool. SPL queries search logs. `index=auth action=failure | stats count by src_ip`.

**Q47: What is Wireshark?**
Network packet analyzer. Captures/displays traffic. Filters: `http`, `dns`, `ip.addr == x.x.x.x`.

**Q48: What is Nmap?**
Network scanner. `nmap -sS target` (SYN scan), `nmap -sV target` (version detection).

**Q49: What is Snort?**
Open-source IDS/IPS. Rules match traffic patterns. Alert on suspicious activity.

**Q50: What is Zero Trust?**
"Never trust, always verify." No implicit trust for any user/device. MFA + least privilege + microsegmentation.

---

<a name="part-11"></a>
# PART 11: BEHAVIORAL & HR ANSWERS

---

## Tell Me About Yourself (90 seconds)

> "I'm Prasanth Kumar, a final-year B.Tech Cybersecurity student. Over the past year, I've focused on building hands-on skills in security operations — working with SIEM tools like Splunk for log analysis and alert triage, practicing phishing email analysis, and building familiarity with Wireshark and Snort.
>
> I'm certified in CEH v13 and eJPT v2, which gave me a solid foundation in both offensive and defensive security. What excites me about this CSIRT role at Zoho is that incident response is exactly where I want to build my career — the combination of technical investigation and real-time problem solving is what drives me."

## Why Zoho?

> "Three reasons. First, scale — 100M+ users across 55+ products means the variety of security incidents would accelerate my growth enormously. Second, Zoho's privacy-first reputation — you don't sell user data, you build everything in-house, and protecting that trust is meaningful work. Third, the CSIRT team specifically — the JD mentions building playbooks and automating processes, which tells me this team invests in maturity."

## Walk Me Through How You'd Handle an Incident

> "I follow the NIST framework. Say I get a Splunk alert: 50 failed logins followed by a success on an admin account, from an IP in a country with no employees. First, I verify it's not a false positive — check VPN logs, employee records. It's not. I classify as P1 — critical. Escalate immediately.
>
> Containment: disable the account, kill sessions, block the IP. Then I investigate: what did the attacker access? Are other accounts targeted?
>
> Eradication: reset password, check for persistence — new accounts, scheduled tasks, forwarding rules.
>
> Post-incident: document everything, update detection rules, recommend MFA for all admin accounts."

## Your Biggest Weakness?

> "I'm still building depth in malware reverse engineering and memory forensics. I understand static and dynamic analysis concepts and tools like Volatility, but I haven't had extensive hands-on time with complex real-world samples. I'm addressing this through CyberDefenders practice labs. Joining a CSIRT where I'd see real-world samples would accelerate this significantly."

## Describe a Challenge You Faced

> "During a vulnerability assessment, I found 400+ vulnerabilities across the infrastructure. The challenge was prioritizing. I categorized by CVSS score, focused on internet-facing critical vulnerabilities first, and created a prioritized remediation report for the sysadmins. The lesson was that security isn't just finding problems — it's communicating risk effectively."

## How Do You Stay Updated?

> "Daily: The Hacker News, security Twitter. Weekly: CISA advisories, CrowdStrike reports. Hands-on: PicoCTF, TryHackMe. Certifications: CEH v13, eJPT v2, currently pursuing eWPT v2."

## How Do You Handle Pressure?

> "I follow a systematic approach. Multiple alerts? Prioritize by severity. Handle critical first. Document as I go. Communicate status updates. Having a clear methodology reduces the chaos."

## Where Do You See Yourself in 5 Years?

> "A senior incident responder handling complex APT investigations end-to-end, with deep forensics expertise, mentoring junior analysts, and contributing to the security community."

## Questions FOR the Interviewer (Ask 2-3)

1. "What does a typical day look like for the CSIRT team?"
2. "What types of incidents does the team handle most frequently?"
3. "What tools and platforms does the CSIRT use?"
4. "What does the growth path look like?"
5. "Does Zoho support certification pursuits like GCIH or SANS courses?"

## ⚠️ DANGER ZONE — If They Probe Deep

| Dangerous Question | Safe Response |
|---|---|
| "Show me a Splunk query" | Give one from Section 3.2 — have them memorized |
| "Walk through a specific phishing email" | Use the scenario from Part 5 |
| "What Snort rules did you write?" | Give the SSH rule from Section 7.3 |
| "Tell me about a specific incident" | Use the brute force story above |
| "How did you use Python for automation?" | "Parsed auth logs to count failed logins by IP" |
| "What were the 400+ vulnerabilities?" | "Mix of missing patches, default creds, unnecessary open ports, SSL misconfigs" |
| **If completely stuck:** | "That's an area where my team lead handled the deeper aspects — I supported the investigation. I'm eager to build more depth there." |

---

<a name="part-12"></a>
# PART 12: SALARY NEGOTIATION

---

## Expected Range (0-2 years, Cybersecurity, Zoho)
- **Likely offer:** ₹5.5L - ₹8L per year
- **Your target:** ₹6.5L - ₹8.5L

## Strategy

**Step 1: Let them speak first.**
> "I'm flexible on compensation and more focused on the role and growth opportunity. I'd love to hear what range you've budgeted for this position."

**Step 2: If pressed for a number.**
> "Based on my research for this level and considering my CEH and eJPT certifications, I'd be looking at ₹6.5L - ₹8.5L, but I'm open to discussing the full compensation package."

**Step 3: If offer is lower than expected.**
> "Could you help me understand the full package — bonuses, certification support, growth trajectory, and review timeline?"

**Negotiate non-salary items if salary is fixed:**
- Certification funding (GCIH, GCFA = ₹2-5L each)
- Conference attendance (Nullcon, BSides)
- Review timeline (6 months instead of annual)
- Training budget

**What NOT to do:**
- ❌ Don't accept on the spot — ask for 24-48 hours
- ❌ Don't say you're desperate
- ❌ Don't lie about other offers
- ❌ Don't negotiate aggressively — Zoho values cultural fit

---

<a name="part-13"></a>
# PART 13: 72-HOUR STUDY PLAN

---

## FRIDAY — Learn the Language (~7 hours)

**Morning (3 hours): Networking**
- [ ] Read Part 2 of this file (Networking) — ALL of it, slowly
- [ ] After each section, close eyes and explain the concept out loud
- [ ] Focus on: TCP handshake, DNS, OSI Model, Ports
- [ ] Watch YouTube: "Network Protocols Explained Simply" (30 min)

**Afternoon (3 hours): Security Operations & IR**
- [ ] Read Parts 3, 4, 5 (SOC, IR, Email Security)
- [ ] Focus on: What Splunk is, NIST IR phases, Phishing analysis steps, SPF/DKIM/DMARC
- [ ] Watch YouTube: "SOC Analyst Day in the Life" (30 min)
- [ ] Watch YouTube: "Splunk for Beginners" (30 min)

**Evening (1 hour): First CTF Practice**
- [ ] Bookmark all CTF tools from Part 9
- [ ] Go to https://gchq.github.io/CyberChef/ — decode Base64, Hex, ROT13
- [ ] Try PicoCTF: 2 easiest forensics challenges

## SATURDAY — Build Skills (~7 hours)

**Morning (2 hours): Malware & Tools**
- [ ] Read Parts 6, 7 (Malware, Tools)
- [ ] Understand: static vs dynamic analysis, malware types, persistence
- [ ] Know your claimed tools: Splunk queries, Wireshark filters, Snort rules

**Afternoon (3 hours): CTF Intensive**
- [ ] Read Part 9 (CTF Guide) carefully
- [ ] Install Wireshark on Mac
- [ ] Practice the 5-command checklist on random files
- [ ] Do 5 PicoCTF Forensics challenges
- [ ] Practice steganography with Aperi'Solve

**Evening (2 hours): Scenarios**
- [ ] Read Part 8 (Attack Scenarios) — ALL 7 scenarios
- [ ] Practice talking through Scenario 1 (Phishing) and 2 (Brute Force) out loud
- [ ] These are the most likely technical questions

## SUNDAY — Rehearse Everything (~6 hours)

**Morning (2 hours): Q&A Drill**
- [ ] Read Part 10 (50 Questions) — test yourself on each
- [ ] Cover answers, say your answer first, then check
- [ ] Mark ones you got wrong — revisit

**Afternoon (2 hours): Behavioral Rehearsal**
- [ ] Read Part 11 (Behavioral) — practice OUT LOUD
- [ ] "Tell me about yourself" — 5 times, under 90 seconds
- [ ] "Handle an incident" — 3 times, hitting all phases
- [ ] "Why Zoho?" — know your 3 reasons cold
- [ ] Read Danger Zone section — prepare for probing

**Evening (2 hours): Final Review**
- [ ] Read Part 1 again — know your gaps and stories
- [ ] Read Part 12 (Salary)
- [ ] One final CTF challenge for confidence
- [ ] Quick self-test — can you answer without looking:
  - [ ] 7 OSI layers?
  - [ ] TCP 3-way handshake?
  - [ ] DNS resolution steps?
  - [ ] 4 NIST IR phases?
  - [ ] How to analyze a phishing email?
  - [ ] SPF, DKIM, DMARC?
  - [ ] IDS vs IPS?
  - [ ] What is a SIEM?
  - [ ] 3 Splunk queries?
  - [ ] 5 common ports?

**Pre-Interview Setup:**
- [ ] Test internet, camera, microphone
- [ ] Quiet space prepared
- [ ] Water and notepad ready
- [ ] This file open on second screen
- [ ] Professional attire
- [ ] Alarm set for 1 hour before

---

# FINAL WORD

You can't fake years of experience in 3 days. But you CAN:

✅ Understand every concept well enough to define it correctly
✅ Know the phishing analysis workflow cold
✅ Solve basic CTF challenges
✅ Explain networking fundamentals clearly
✅ Show genuine passion and self-awareness
✅ Have believable, simple experience stories

**They're hiring for 0-2 years.** They don't expect an expert.
They want someone who **GETS IT** and is **HUNGRY TO LEARN**.

Be that person. 🔥
