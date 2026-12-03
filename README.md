# Cloud Security Assessment — FinTrust Bank Customer Portal

**Project 3.1 · Cloud security case study** · Performed by Toheeb Adigun Gbolahan

> **Scenario:** FinTrust Bank is moving a customer portal to the cloud. The proposed setup ships with administrator access exposed to the internet, a publicly readable storage bucket holding customer data, and a single shared administrator account for the whole team.
>
> **Task:** assess the risks, design a safer cloud architecture, and explain the provider's and the customer's security responsibilities.

## Scope, Method & Limitations

This is an architecture case study based solely on the scenario above, not an assessment of a live FinTrust environment. The method is scenario review → risk identification and prioritisation → target-architecture design → shared-responsibility mapping → control verification planning. The two SVG diagrams are the published design artefacts. No cloud deployment, configuration review, scan, exploit test, or implemented remediation is claimed. Any future validation must occur in an authorised lab or owned cloud account; third-party infrastructure is out of scope.

---

## 1. Executive Summary

The proposed setup contains three critical exposure points that, combined, make a breach a matter of *when*, not *if*: internet-facing administrator access, public customer data storage, and an unaccountable shared admin identity. This report rates each finding, presents a hardened target architecture built on defence-in-depth and least privilege, maps responsibilities under the cloud shared responsibility model, and defines a verification plan to prove every fix works.

---

## 2. Architecture Diagrams

### 2.1 Current state — the proposed (risky) setup

![Current risky architecture](diagrams/current-risky.svg)

Everything sits on one flat network: a portal VM with a public IP and open admin ports, a world-readable storage bucket, a shared admin account — and no logging anywhere.

### 2.2 Target state — hardened architecture

![Hardened target architecture](diagrams/secure-target.svg)

A segmented VPC with a WAF and load balancer as the only public entry point, private app and data subnets, a private encrypted bucket, individual IAM identities with MFA, and full audit logging feeding a SOC.

---

## 3. Risk Assessment — Prioritised Findings

| ID | Finding | Risk | Severity | Business impact |
|----|---------|------|----------|-----------------|
| F-01 | **Public storage bucket** holding customer data | Data breach — customer PII world-readable and downloadable by anyone | 🔴 **Critical** | Regulatory penalties (NDPR/GDPR-class), mass customer data exposure, reputational collapse |
| F-02 | **Administrator access exposed to the internet** (SSH/RDP open on `0.0.0.0/0`) | Brute force, credential stuffing, exploit of unpatched remote-access services | 🔴 **Critical** | Full server takeover → pivot to data and internal systems |
| F-03 | **Shared administrator account** | No attribution, no per-person revocation, password reuse, no MFA | 🟠 **High** | Untraceable malicious or accidental changes; insider actions cannot be investigated; offboarding one person risks locking out everyone |
| F-04 | **Flat network — no segmentation** | One compromised host reaches everything | 🟠 **High** | Lateral movement from app to database with no barrier |
| F-05 | **No logging or monitoring** | No audit trail, no alerting | 🟠 **High** | Breaches go undetected for months; no evidence for incident response or regulators |
| F-06 | **No encryption at rest** | Data readable if storage is accessed or media is seized | 🟡 **Medium** | Compounds F-01; fails data-protection expectations |
| F-07 | **No patching / vulnerability management process** | Known CVEs accumulate on the portal host | 🟡 **Medium** | Rising exploitability over time |

---

## 4. Recommended Fixes

| Finding | Fix |
|---------|-----|
| F-01 | Enable **block public access** at account and bucket level; default-deny bucket policy; access only via the application role or short-lived signed URLs; enable access logging |
| F-02 | Remove public IPs from workloads; admin access only through **SSM Session Manager** or a hardened bastion in a restricted subnet; close `:22`/`:3389` to the internet entirely |
| F-03 | **Individual IAM identities** for every administrator, **MFA enforced**, least-privilege roles, no shared credentials; root/account-owner credentials locked away with hardware MFA |
| F-04 | Segment the VPC into **public (WAF/LB only) → private app tier → private data tier**; security groups allow only the required hop (LB→app, app→DB) |
| F-05 | Enable **audit logging on all API calls**, VPC flow logs, and bucket access logs; route everything to a central log store; alert on public-bucket changes, root/admin usage, and failed-auth spikes |
| F-06 | **Encryption at rest** (KMS-managed keys) for the database and bucket; TLS 1.3 in transit via the load balancer |
| F-07 | Patch via an automated pipeline; scheduled vulnerability scans; IMDSv2 enforced on instances |

---

## 5. Shared Responsibility Model

| Layer | Cloud provider (security **of** the cloud) | FinTrust (security **in** the cloud) |
|-------|--------------------------------------------|-------------------------------------|
| Physical facilities & hardware | ✅ Full responsibility | — |
| Hypervisor & host OS | ✅ Managed and patched | — |
| Network fabric & DDoS backbone | ✅ Core infrastructure | Configures own security groups & segmentation |
| Guest OS, patching, hardening | Offers managed images/tools | ✅ **FinTrust's duty** |
| IAM, credentials, MFA | Provides the IAM service | ✅ **FinTrust's duty** — the shared-account failure is entirely customer-side |
| Data classification & encryption | Provides KMS/encryption features | ✅ **FinTrust's duty** — decides what is encrypted and who can read it |
| Storage bucket exposure | Provides block-public-access guardrails | ✅ **FinTrust's duty** — the public bucket is a customer misconfiguration |
| Logging & monitoring | Provides audit/flow-log services | ✅ **FinTrust's duty** — must enable, centralise, and alert |

**Key lesson:** the provider sells a secure platform; it cannot stop a customer from leaving the door open. All three headline failures in the proposed setup sit on the **customer's side** of the line.

---

## 6. Verification Plan

Every fix ships with a test that proves it:

| Control | Verification test | Pass criteria |
|---------|-------------------|---------------|
| Private bucket | Attempt anonymous read from outside the account; review bucket policy | `AccessDenied` for all anonymous requests; block-public-access = ON |
| No exposed admin access | External port scan of the environment (`nmap -sV` from an outside host) | Only `:443` reachable; `:22`/`:3389` filtered/closed |
| Individual admin identities | Attempt login with any shared credential; audit IAM users | Shared account deleted/disabled; every admin has own identity + MFA = enforced |
| Segmentation | From app tier, attempt direct internet inbound and DB access from unauthorised source | Only LB→app→DB paths succeed; all else denied |
| Encryption | Inspect bucket/DB encryption config | KMS encryption active on all data stores |
| Logging & alerting | Trigger a test event (e.g. simulated public-bucket policy change) | Alert fires and is visible in the central log store within minutes |
| Patching | Run a vulnerability scan post-hardening | No critical/high findings unacknowledged |

These are proposed tests, not recorded results. Re-test after every infrastructure change; full re-assessment quarterly.

---

## 7. Skills Demonstrated

`Cloud security architecture` `Shared responsibility model` `IAM & least privilege` `Network segmentation` `Risk assessment & prioritisation` `Encryption at rest / in transit` `Security logging & alerting` `Technical report writing`

---

📫 **Toheeb Adigun Gbolahan** — teegoldkbs97@gmail.com · [LinkedIn](https://www.linkedin.com/in/toheeb-adigun-a57864380) · Aspiring SOC Analyst
