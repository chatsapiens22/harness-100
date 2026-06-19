---
name: threat-modeling
description: "A guide to threat-modeling methodologies such as STRIDE, DREAD, and Attack Tree, and to building threat identification, evaluation, and response strategies. Use this skill for system threat analysis — 'STRIDE', 'DREAD', 'threat modeling', 'attack tree', 'attack surface', 'threat identification', 'security design'. It strengthens the threat-analysis capabilities of security-consultant and pentest-reporter. However, actual penetration-test execution and CVE scanning are out of scope for this skill."
---

# Threat Modeling — Threat-Modeling Methodology Guide

A framework for systematically identifying and evaluating a system's security threats.

## STRIDE Threat Classification

| Threat | Description | Security property | Response pattern |
|------|------|----------|----------|
| **S**poofing | Identity spoofing | Authentication | MFA, certificates |
| **T**ampering | Data tampering | Integrity | HMAC, digital signatures, checksums |
| **R**epudiation | Denying actions | Non-repudiation | Audit logs, timestamps |
| **I**nformation Disclosure | Information leakage | Confidentiality | Encryption, access control |
| **D**enial of Service | Denial of service | Availability | Rate limiting, auto-scaling |
| **E**levation of Privilege | Privilege escalation | Authorization | RBAC, least-privilege principle |

## STRIDE Application Procedure

### Step 1: System decomposition (build a DFD)

```
┌────────┐    HTTPS     ┌──────────┐    SQL     ┌─────────┐
│ Browser │ ──────────→ │ Web App  │ ────────→ │   DB    │
│(external)   │ ←────────── │(Trust    │ ←──────── │(Trust   │
└────────┘             │ Boundary)│           │Boundary)│
                       └────┬─────┘           └─────────┘
                            │ REST API
                            ▼
                       ┌──────────┐
                       │ External PG  │
                       │(external)    │
                       └──────────┘

Threats arise at the Trust Boundaries.
```

### Step 2: STRIDE analysis per element

```markdown
## Browser → Web App (HTTPS)
| Threat | Scenario | Severity | Response |
|------|---------|--------|------|
| S | Session hijacking | High | HttpOnly, Secure cookies |
| T | Man-in-the-middle attack | High | TLS 1.3, HSTS |
| R | Anonymous requests | Medium | Request logging, auth required |
| I | Eavesdropping in transit | High | TLS |
| D | DDoS | High | WAF, Rate Limiting |
| E | Admin API access | High | Role-based access control |
```

## DREAD Risk Assessment

```
Rate each item 1~10:

D (Damage): Damage scale
R (Reproducibility): Ease of reproduction
E (Exploitability): Ease of attack
A (Affected Users): Ratio of affected users
D (Discoverability): Ease of discovery

Severity = (D + R + E + A + D) / 5

Levels:
├── 8~10: Critical (respond immediately)
├── 5~7: High (planned fix)
├── 3~4: Medium (monitor)
└── 1~2: Low (accept)
```

### Example evaluation

```
Threat: SQL Injection in Login API
├── Damage: 9 (full DB takeover possible)
├── Reproducibility: 8 (automation tools exist)
├── Exploitability: 7 (many public PoCs)
├── Affected Users: 10 (all users)
├── Discoverability: 9 (found by automated scanners)
└── Severity: (9+8+7+10+9)/5 = 8.6 → Critical
```

## Attack Tree

```
Goal: Obtain administrator privileges
├── OR: Authentication bypass
│   ├── AND: SQL Injection + weak password hash
│   ├── Session hijacking
│   │   ├── OR: Steal cookie via XSS
│   │   └── OR: Network sniffing (HTTP)
│   └── Default admin account
├── OR: Privilege escalation
│   ├── IDOR (direct call to admin API)
│   ├── JWT tampering (role field)
│   └── API Gateway bypass
└── OR: Social engineering
    ├── Phishing the administrator
    └── Insider collusion
```

## Attack-Surface Analysis

### Web application attack surface

| Surface | Element | Review items |
|------|------|----------|
| **External API** | REST/GraphQL endpoints | Authentication, authorization, input validation |
| **Authentication** | Login, tokens, sessions | Brute force, session management |
| **File upload** | Profile, attachments | File-type validation, path traversal |
| **Third-party integrations** | OAuth, Webhook, API | SSRF, token exposure |
| **Admin interface** | Admin panel, API | Access control, network segregation |
| **Data storage** | DB, cache, logs | Encryption, access control |

## Threat-Modeling Report Template

```markdown
# Threat-Modeling Report

## System Overview
- Architecture diagram (DFD)
- Trust-boundary identification

## Threat List
| ID | STRIDE | Threat scenario | DREAD score | Current response | Residual risk |
|----|--------|-------------|-----------|----------|----------|
| T1 | S | Session hijacking | 7.2 | HttpOnly cookie | Medium |
| T2 | I | SQL Injection | 8.6 | Parameterized queries | Low |

## Attack-Surface Summary
## Prioritized Response Plan
## Residual-Risk Acceptance List
```
