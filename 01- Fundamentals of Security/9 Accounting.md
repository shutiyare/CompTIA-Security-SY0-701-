# Accounting (Auditing) in Cybersecurity

> **"Authentication answers *Who are you?* Authorization answers *What can you do?* Accounting answers *What did you do?*"**

---

# What is Accounting?

In cybersecurity, **Accounting** (also called **Auditing** or **Logging**) is the process of **tracking, recording, and monitoring all user and system activities**.

It provides a detailed record of **who performed an action, what they did, when they did it, where they did it from, and whether the action succeeded or failed.**

Accounting is the third component of the **AAA Security Model**:

- **Authentication** → Who are you?
- **Authorization** → What are you allowed to do?
- **Accounting** → What did you do?

---

# Simple Definition

> **Accounting is the process of recording all activities performed by authenticated users to create an audit trail for security, compliance, and investigation.**

---

# Real-Life Analogy

Imagine receiving two monthly bank statements.

### Statement 1

```
Total Spent:
$1,000
```

No details.

No dates.

No merchants.

No transaction history.

---

### Statement 2

```
Deposit
Withdrawal
Purchase

Date
Time
Location
Amount
Merchant
```

You can clearly see:

- What happened
- When it happened
- Where it happened
- How much was involved

The second statement provides **accountability and transparency**.

Cybersecurity accounting works exactly the same way.

---

# What Does Accounting Record?

An accounting system may record:

- User logins
- Logouts
- Failed login attempts
- File access
- File creation
- File deletion
- Configuration changes
- Software installation
- Database queries
- Permission changes
- Network connections
- Administrative actions
- Security alerts
- Resource usage
- Unauthorized access attempts

Everything becomes part of an **audit trail**.

---

# Why is Accounting Important?

Accounting provides five major benefits.

---

# 1. Create an Audit Trail

An **audit trail** is a chronological record of every action performed in a system.

It allows administrators to answer questions such as:

- Who deleted the file?
- Who changed the firewall?
- When did the login occur?
- Which IP address was used?
- Which account accessed the database?

Example

```
10:15 AM

User:
Abdullahi

Action:
Deleted Payroll.xlsx

IP:
192.168.1.22

Status:
Success
```

Without accounting, these events would be impossible to reconstruct.

---

# 2. Regulatory Compliance

Many laws and industry standards require organizations to maintain security logs.

Examples include:

- HIPAA (Healthcare)
- PCI DSS (Payment Cards)
- GDPR (European Union)
- ISO/IEC 27001
- SOC 2

Maintaining detailed logs helps organizations demonstrate compliance during audits and investigations.

---

# 3. Digital Forensics

If a cyberattack occurs, logs become the primary source of evidence.

Investigators can determine:

- How the attacker entered
- Which systems were affected
- What data was accessed
- What changes were made
- How long the attacker remained in the environment

Example

```
02:13 AM

Login

↓

Privilege Escalation

↓

Database Access

↓

Sensitive File Download

↓

Logout
```

This timeline helps incident response teams understand and contain the attack.

---

# 4. Resource Optimization

Accounting isn't only for security.

Organizations also use logs to understand resource consumption.

Examples

- CPU usage
- RAM utilization
- Internet bandwidth
- Cloud storage usage
- Database activity
- API usage

Example

```
Department A

Cloud Storage

4 TB

Department B

Cloud Storage

300 GB
```

This information supports better capacity planning and cost optimization.

---

# 5. User Accountability

When users know their actions are being logged, they are more likely to follow organizational policies.

Accounting promotes:

- Responsibility
- Transparency
- Policy compliance
- Insider threat deterrence

Example

An administrator knows every command executed on the production server is recorded.

This discourages unauthorized or careless actions.

---

# What Information Should a Log Contain?

A good security log typically records:

| Field | Example |
|--------|----------|
| Timestamp | 2026-07-14 09:32:18 |
| Username | abdullahi |
| User ID | 1045 |
| Source IP | 192.168.10.15 |
| Device | Laptop-22 |
| Action | Login |
| Resource | Payroll System |
| Result | Success |
| Session ID | A84F39D1 |

The more context recorded, the more valuable the logs become during investigations.

---

# Example Accounting Flow

```
User Login

↓

Authentication

↓

Authorization

↓

User Performs Actions

↓

Accounting Records Everything

↓

Logs Stored

↓

Monitoring & Analysis
```

---

# Common Logging Technologies

Modern organizations use several technologies for accounting and auditing.

---

## 1. Syslog

**Syslog** is a standard protocol for collecting and centralizing logs from network devices, servers, firewalls, routers, switches, and applications.

Example sources:

- Linux servers
- Firewalls
- Cisco routers
- Network switches
- Web servers

Benefits

- Centralized logging
- Easier troubleshooting
- Event correlation
- Long-term storage

---

## 2. Network Analyzers

Network analyzers capture and inspect network traffic.

Popular tools include:

- Wireshark
- tcpdump
- Microsoft Network Monitor

They help administrators:

- Troubleshoot network issues
- Detect suspicious traffic
- Analyze protocols
- Investigate incidents

Example

```
Computer A

↓

HTTPS Request

↓

Firewall

↓

Internet
```

Every packet can be captured and analyzed.

---

## 3. SIEM (Security Information and Event Management)

A **SIEM** collects logs from multiple sources, correlates events, detects threats, and generates alerts.

A SIEM can collect logs from:

- Firewalls
- Servers
- Active Directory
- Cloud platforms
- Antivirus
- IDS/IPS
- Applications

It then identifies suspicious patterns.

Example

```
100 Failed Logins

↓

Successful Login

↓

Privilege Escalation

↓

Database Access

↓

High-Severity Alert
```

Popular SIEM solutions include:

- Microsoft Sentinel
- Splunk Enterprise Security
- IBM QRadar
- Google Security Operations (Chronicle)
- Elastic Security
- LogRhythm

---

# Example Log Entry

```
Timestamp:
2026-07-14 09:35:14

User:
abdullahi

Action:
Downloaded

Resource:
Financial_Report.pdf

IP:
192.168.1.25

Status:
Success
```

This provides a complete record of the activity.

---

# AAA Security Model

```
Authentication

↓

Who are you?

↓

Authorization

↓

What are you allowed to do?

↓

Accounting

↓

What did you do?
```

Example

```
Authentication

Username + Password

↓

Authorization

HR Manager

↓

Accounting

09:32

Viewed Employee Salary

Success
```

---

# Best Practices for Accounting

- Enable logging for all critical systems.
- Synchronize system clocks using NTP to ensure accurate timestamps.
- Protect logs from unauthorized modification or deletion.
- Store logs centrally.
- Retain logs according to organizational and regulatory requirements.
- Monitor logs continuously using automated tools.
- Regularly review logs for anomalies and suspicious behavior.
- Limit access to sensitive log data.

---

# Authentication vs Authorization vs Accounting

| Authentication | Authorization | Accounting |
|----------------|---------------|------------|
| Verifies identity | Determines permissions | Records activities |
| Who are you? | What can you do? | What did you do? |
| Login | Access control | Audit logs |
| Password, MFA | RBAC, ABAC | Syslog, SIEM, Audit Trail |

---

# Interview Questions

### What is accounting in cybersecurity?

Accounting is the process of tracking, recording, and monitoring user and system activities to provide accountability, auditing, compliance, and forensic evidence.

---

### Why is accounting important?

Because it provides:

- Audit trails
- Compliance support
- Digital forensic evidence
- Resource monitoring
- User accountability

---

### What is an audit trail?

A chronological record of user and system activities that allows investigators and administrators to determine who performed specific actions and when.

---

### What is SIEM?

Security Information and Event Management (SIEM) is a platform that collects, correlates, analyzes, and monitors security logs from multiple sources to detect threats and support incident response.

---

### What is Syslog?

Syslog is a standard logging protocol used to collect and centralize logs from network devices, servers, and applications.

---

### What is the difference between logging and accounting?

Logging refers to recording individual events, while accounting encompasses the broader process of collecting, storing, analyzing, and using those logs for auditing, compliance, monitoring, and investigations.

---

# Memory Trick

```
Authentication

WHO ARE YOU?

↓

Authorization

WHAT ARE YOU ALLOWED TO DO?

↓

Accounting

WHAT DID YOU DO?
```

Remember:

- **Authentication = Identity**
- **Authorization = Permissions**
- **Accounting = Logs & Auditing**

---

# Key Takeaways

- Accounting (Auditing) records **every significant action** performed by users and systems.
- It creates an **audit trail** for transparency, accountability, and investigations.
- Accounting supports **regulatory compliance**, **digital forensics**, **resource optimization**, and **user accountability**.
- Common technologies include **Syslog**, **SIEM**, and **network analyzers** such as Wireshark.
- Within the **AAA model**, accounting answers the question: **"What did the user do?"**
```
