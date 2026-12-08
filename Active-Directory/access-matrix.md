# Access Matrix — AGDLP Model

## Objective
Document the access control structure implemented in this lab, following Microsoft's recommended **AGDLP** model (Account → Global Group → Domain Local Group → Permission) for assigning permissions in an Active Directory environment.

## What is AGDLP?
AGDLP is Microsoft's best-practice pattern for structuring group-based permissions in AD:

```
A  — Accounts (users) are placed into...
G  — Global Groups (organize users by role/department, domain-wide)
DL — Domain Local Groups (assigned directly to a resource — folder, share, printer)
P  — Permissions (Read, Modify, Full Control — granted to the Domain Local Group)
```

**Why this structure instead of assigning permissions directly to users or a single group type:**
- **Global Groups** define *who* someone is (role/department membership) — portable across the domain.
- **Domain Local Groups** define *what* can be accessed — scoped to a specific resource.
- Separating the two means a user's department never has to be re-mapped to permissions directly: add the Global Group to the Domain Local Group once, and permission changes are managed at the DL level without touching user accounts.
- This is the standard enterprise approach because it scales — thousands of users, dozens of resources, managed through a small number of reusable groups instead of per-user ACL entries.

## Access Chains Implemented

### Finance
```
FIN_N_Modify_GG  →  FIN-MODIFY-DL  →  Finance-General
```
Users with normal Finance access are placed in `FIN_N_Modify_GG` (Global Group). This group is nested inside `FIN-MODIFY-DL` (Domain Local Group), which is granted **Modify** permission on the `Finance-General` resource.

### Human Resources
```
HR_N_Modify_GG  →  HR-RW-DL  →  HR-Normal
```
HR staff are placed in `HR_N_Modify_GG`, nested into `HR-RW-DL` (Read/Write), granting access to the `HR-Normal` resource.

### Information Technology
```
IT_N_Modify_GG  →  IT-MODIFY-DL  →  IT-General
```
Standard IT staff access to `IT-General`, following the same Modify-level pattern.

### Marketing
```
MKT_N_Modify_GG  →  MKT-MODIFY-DL  →  Marketing-General
```
Marketing staff access to shared marketing resources.

### IT System Administration (Privileged)
```
ITsysadmin_GG  →  ITsysadmin-MODIFY-DL  →  ITsysadmin
```
A separate, elevated-privilege chain — sysadmins are kept in their own Global Group rather than mixed into general IT staff, so their elevated access can be audited and controlled independently.

### Executive / Privileged Resources
```
CFO_GG          →  CFO-MODIFY-DL   →  CFO-top secret
CISO_MODIFY_GG  →  CISO-MODIFY-DL  →  CISO-top secret
```
Executive-level resources are isolated into their own access chains, each with a single-purpose Global Group — no shared group membership with general staff, minimizing the blast radius if a lower-privileged account is compromised.

### Transcript Logging (Dual-source access)
```
ITsysadmin_GG              →  ITsysadmin-Transcriptlog-RW-DL  →  Transcriptlogs
Service Accounts / Logging →  Transcriptlog-write-DL          →  Transcriptlogs
```
This resource has **two separate access chains feeding the same target** — sysadmins get Read/Write for review purposes, while service accounts (automated logging processes) are granted a narrower **write-only** path. This is a deliberate separation: a compromised service account should never be able to read or tamper with historical logs, only append new ones.

## Design Principles Reflected in This Matrix
1. **Least privilege** — each department only reaches its own resource; no cross-department Global Group is reused across unrelated DLs.
2. **Privilege separation** — sysadmin, CFO, and CISO chains are isolated from general staff chains entirely.
3. **Service account isolation** — automated/non-human accounts get their own narrower DL group (`Transcriptlog-write-DL`) rather than sharing a group with human administrators.
4. **Auditability** — because each resource has a single dedicated DL group, reviewing "who has access to X" is a matter of listing one group's membership, not cross-referencing multiple overlapping group assignments.

## Relevance to Detection & Investigation
When investigating a **group-modification alert** (see `Detections/group-modification.md`), this matrix is the reference point for determining whether a change is expected:
- A user added to `FIN_N_Modify_GG` outside onboarding → review against HR/ticket records
- Any modification to `CISO_MODIFY_GG` or `CFO_GG` membership → treat as high-priority, since these chains reach top-secret resources
- Any account other than the designated service accounts appearing in `Transcriptlog-write-DL` → investigate immediately, as this breaks the intended write-only isolation
