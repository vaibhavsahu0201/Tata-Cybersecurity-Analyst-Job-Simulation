# Tata Cybersecurity Analyst Job Simulation
**Platform:** Forage  
**Completed:** July 20th, 2026  
**Issued by:** Tom Brunskill, Co-Founder of Forage  
**Verification Code:** 6a5d39c44bffa9009b72bfbb  

---

## What This Simulation Covered

This job simulation replicated real tasks performed by a Cybersecurity Analyst at Tata Consultancy Services (TCS). The focus was entirely on **Identity and Access Management (IAM)** — one of the most critical pillars of enterprise security.

---

## Module 1 — Identity and Access Management (IAM) Fundamentals

### What is IAM?
IAM is a framework of policies, processes, and technologies that ensures the **right people have the right access to the right resources at the right time** — and that unauthorized users do not.

### Core IAM Concepts

| Concept | Meaning |
|---|---|
| **Identity** | Who you are — a user, system, or device |
| **Authentication** | Proving who you are (password, MFA, certificate) |
| **Authorization** | What you are allowed to do after authentication |
| **Access Control** | Enforcing authorization rules on resources |
| **Provisioning** | Creating and setting up user accounts and permissions |
| **De-provisioning** | Removing access when no longer needed |
| **Audit / Logging** | Recording who accessed what and when |

### Why IAM Matters
- 80%+ of data breaches involve compromised credentials
- Without IAM — a single stolen password can compromise entire systems
- IAM enforces **least privilege** — users get only what they need, nothing more

### Key IAM Components
```
User Directory       →  Stores identities (Active Directory, LDAP, Okta)
Authentication       →  Verifies identity (passwords, MFA, SSO, biometrics)
Authorization Engine →  Enforces permissions (RBAC, ABAC, ACLs)
Access Governance    →  Reviews and audits who has access to what
```

### Authentication Types
- **Single Factor (SFA)** — password only (weakest)
- **Multi-Factor (MFA)** — password + OTP / biometric / hardware token
- **Single Sign-On (SSO)** — one login grants access to multiple systems
- **Certificate-Based** — uses digital certificates instead of passwords
- **Passwordless** — biometrics, magic links, FIDO2 keys

### Principle of Least Privilege (PoLP)
> Give users the **minimum access** required to perform their job — nothing more.

**Why it matters:**
- Limits blast radius if an account is compromised
- Reduces insider threat risk
- Enforces need-to-know security model

---

## Module 2 — IAM Strategy Assessment

### What is an IAM Strategy?
A structured plan that defines how an organization will manage identities, control access, and respond to access-related risks across its entire environment.

### IAM Strategy Framework

```
1. DISCOVER    →  Identify all users, accounts, systems, and resources
2. DEFINE      →  Set policies — who can access what under which conditions
3. IMPLEMENT   →  Deploy IAM tools and enforce policies
4. MONITOR     →  Continuously audit access logs and detect anomalies
5. REVIEW      →  Periodically review access rights and revoke stale permissions
```

### Common IAM Strategy Problems (What Analysts Look For)

| Problem | Risk | Fix |
|---|---|---|
| Orphan accounts | Ex-employee accounts still active | Automated de-provisioning |
| Over-privileged users | Users have more access than needed | Least privilege enforcement |
| Shared accounts | Multiple people using one login | Individual accounts + MFA |
| No MFA on admin accounts | Critical accounts unprotected | Mandatory MFA for all admins |
| No access reviews | Stale permissions accumulate | Quarterly access certification |
| Weak password policies | Easily guessable credentials | Strong password + MFA policy |

### Access Control Models

**RBAC — Role-Based Access Control**
- Access based on user's role (Manager, Developer, HR)
- Most common in enterprise environments
- Example: All Developers get read access to code repos, only Senior Devs get write

**ABAC — Attribute-Based Access Control**
- Access based on attributes (location, time, device, clearance level)
- More granular than RBAC
- Example: Employee can access payroll only from corporate network during business hours

**DAC — Discretionary Access Control**
- Resource owners control who can access their resources
- Flexible but risky — humans make errors

**MAC — Mandatory Access Control**
- System enforces access based on classification labels
- Used in military/government environments (Top Secret, Confidential)

### IAM Risk Assessment Questions Analysts Ask
```
→ Who has access to this system?
→ Do they still need this access?
→ Is MFA enforced on all critical accounts?
→ Are there any shared or service accounts without owners?
→ When was the last access review conducted?
→ Are privileged accounts (admin/root) separately managed?
→ Is there logging on all access events?
```

---

## Module 3 — Crafting Custom IAM Solutions

### IAM Solution Design Process

```
Step 1: Understand the business requirement
         What systems need protecting? Who needs access?

Step 2: Map the current state
         Document existing accounts, roles, permissions

Step 3: Identify gaps
         What is missing? Over-privileged? No MFA? Orphan accounts?

Step 4: Design the target state
         Define roles, policies, authentication requirements

Step 5: Choose IAM tools
         On-prem (AD), Cloud (Azure AD, Okta, AWS IAM), Hybrid

Step 6: Implementation plan
         Phased rollout — least disruptive, most critical first

Step 7: Test and validate
         Verify access works correctly, no privilege escalation possible

Step 8: Monitor and maintain
         Ongoing audit, quarterly reviews, automated alerts
```

### Common IAM Tools in Enterprise

| Tool | Type | Use Case |
|---|---|---|
| Microsoft Active Directory | On-premises | Windows enterprise identity management |
| Azure Active Directory | Cloud | Microsoft 365, Azure cloud IAM |
| Okta | Cloud | SSO + MFA for SaaS applications |
| AWS IAM | Cloud | Access control for AWS services |
| CyberArk | PAM | Privileged account management |
| SailPoint | IGA | Identity governance and access reviews |
| BeyondTrust | PAM | Privileged access + session monitoring |

### Privileged Access Management (PAM)
PAM is a subset of IAM focused specifically on **admin and root-level accounts**.

Why PAM matters:
- Admin accounts are primary targets for attackers
- Compromise of one admin account = full system takeover
- PAM tools vault credentials, record sessions, enforce just-in-time access

PAM Key Controls:
```
→ Vault admin passwords — no human memorizes them
→ Just-in-time (JIT) access — temporary elevated access only when needed
→ Session recording — every admin action is logged and recorded
→ MFA on every privileged login — no exceptions
```

---

## Module 4 — Platform Integration

### What is IAM Platform Integration?
Connecting the IAM system to all organizational platforms so that identity and access policies are enforced consistently everywhere.

### Integration Types

**Directory Integration**
- Connect all systems to a central identity source (AD / LDAP / Okta)
- When a user is created or removed — it propagates everywhere automatically

**SSO Integration**
- One login → access to all connected applications
- Protocols: SAML 2.0, OAuth 2.0, OpenID Connect (OIDC)

**SCIM (System for Cross-domain Identity Management)**
- Automates user provisioning/de-provisioning across platforms
- When HR creates an employee record → SCIM automatically creates accounts in all systems

**API-Based Integration**
- Custom applications connect to IAM via REST APIs
- Enables modern cloud-native identity flows

### Integration Challenge: De-provisioning
One of the **biggest IAM failures** in organizations:

```
Employee leaves company
→ HR removes from HR system
→ But Active Directory account still active
→ Email account still active
→ AWS IAM access still active
→ SaaS tools still accessible

= ORPHAN ACCOUNTS = serious security risk
```

Solution: Automated de-provisioning triggered by HR system changes.

### Zero Trust and IAM
**Zero Trust principle:** Never trust, always verify — even inside the network.

IAM is the foundation of Zero Trust:
```
→ Every access request is authenticated
→ Every access request is authorized
→ Least privilege is enforced always
→ Access is continuously monitored
→ Context is evaluated — device, location, behavior
```

---

## Key Takeaways — Security Analyst Perspective

```
1. IAM is not just an IT tool — it's a business risk management framework
2. Most breaches start with identity compromise — IAM directly reduces this
3. Least privilege + MFA are the two highest-impact controls in any environment
4. De-provisioning is as important as provisioning — orphan accounts are silent risks
5. IAM strategy must be continuously reviewed — access rights drift over time
6. Privileged accounts need special treatment — PAM is non-negotiable in enterprise
7. Zero Trust starts with identity — IAM is the enforcement point
```

---

## How This Connects to Web Application Security (WAHH Context)

Since you are studying WAHH alongside this:

| IAM Concept | WAHH Equivalent |
|---|---|
| Authentication | Chapter 6 — Authentication attacks |
| Authorization / RBAC | Chapter 2 — Access Control |
| Session tokens | Chapter 2 — Session Management |
| Least Privilege | Core Defense Mechanism |
| Audit Logging | Chapter 2 — Audit and Logging |
| Privileged accounts | High-value targets in web app pentests |

IAM weaknesses you can test during web app pentests:
```
→ IDOR (Insecure Direct Object Reference) = broken authorization
→ Privilege escalation = broken RBAC implementation
→ Session fixation = broken authentication lifecycle
→ Missing MFA on admin panels = IAM gap
→ Verbose error messages revealing account existence = enumeration risk
```

---

## Certificate Details

```
Name        :  Vaibhav Sahu
Program     :  Cybersecurity Analyst Job Simulation
Company     :  Tata Consultancy Services (TCS) via Forage
Completed   :  July 20th, 2026
Issued by   :  Tom Brunskill, Co-Founder of Forage
Enrolment   :  6a5d39c44bffa9009b72bfbb
User Code   :  mxXBxFsSiSJjSwCLt
Verify at   :  https://forage-uploads-prod.s3.amazonaws.com/completion-certificates/
```

---

*Notes by Vaibhav Ramlakhan Sahu | BCA Cybersecurity | github.com/vaibhavsahu0201*
