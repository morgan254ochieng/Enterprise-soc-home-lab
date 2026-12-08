# OU Structure

## Objective
Document the Organizational Unit (OU) design used in this lab's Active Directory — how objects are organized, and why this structure supports both administration and security.

## What is an OU?
An **Organizational Unit** is a container inside Active Directory used to group users, computers, and groups for the purpose of:
- Applying **Group Policy Objects (GPOs)** to a specific subset of the domain
- **Delegating administrative control** (e.g. letting a department's helpdesk manage only their own department's accounts)
- Keeping the directory organized and reflecting the real organizational structure

OUs are a management/administrative boundary — they are **not** a security boundary by themselves (that's what the Global/Domain Local groups in `groups.md` and `access-matrix.md` handle). OUs control *where GPOs apply and who can administer what*; groups control *what resources someone can access*.

## Structure Implemented

```
Departments
├── FINANCE-DEP
├── IT-DEP
├── SALES&MARKETING-DEP
├── HUMAN RESOURCE-DEP
└── PRIVILEGED USER ACCOUNTS

COMPUTERS OU
PRIVILEGED GROUPS
SECURITY GROUP
```

### Departments (parent OU)
Each department sits as its own child OU under `Departments`:
- `FINANCE-DEP`
- `IT-DEP`
- `SALES&MARKETING-DEP`
- `HUMAN RESOURCE-DEP`
- `PRIVILEGED USER ACCOUNTS`

**Why department-based separation:** GPOs (e.g. software restrictions, login scripts, security settings) are typically department-specific. Placing each department in its own OU means a GPO can be linked once at the department level and apply only to that department's users — no manual per-user policy assignment needed.

**`PRIVILEGED USER ACCOUNTS` is deliberately separated** from the four business departments. Privileged accounts (admins, service accounts, executives) are kept out of general department OUs so that:
- Stricter GPOs (e.g. tighter password policy, restricted logon hours, enhanced auditing) can be applied to this OU alone without affecting regular staff
- Delegated department admins cannot accidentally manage privileged accounts, since those admins are typically only delegated control over their own department's OU

### COMPUTERS OU
A separate top-level OU for computer objects, kept apart from user OUs. This allows computer-targeted GPOs (e.g. BitLocker, firewall rules, software deployment) to be managed independently of user-targeted GPOs (e.g. password policy, folder redirection) — since computers and users often need very different policy sets.

### PRIVILEGED GROUPS
A dedicated OU for holding the privileged **security groups** themselves (e.g. `CFO_GG`, `CISO_MODIFY_GG`, `TIER0_PSWD_GG` from `groups.md`) — separate from where regular department-level groups live. This supports **delegation boundaries**: an IT helpdesk admin delegated rights over general OUs does not get implicit rights to modify membership of privileged groups, since those group objects live in a completely separate, more tightly controlled OU.

### SECURITY GROUP
Holds the standard department-level and resource-access groups (the Domain Local and general Global Groups not classified as privileged).

## Design Principles Reflected
1. **Separation of privileged vs. standard objects** — both for user accounts (`PRIVILEGED USER ACCOUNTS` OU) and for the groups themselves (`PRIVILEGED GROUPS` OU). This is a deliberate two-layer isolation, not just one.
2. **Users and computers in separate OU trees** — enables independent GPO targeting for each object type.
3. **Department-aligned structure** — mirrors the real organizational chart, simplifying both GPO application and future delegation of administrative rights.
4. **Delegation-ready design** — the structure assumes that in a larger environment, each department OU could be delegated to that department's own junior admin/helpdesk, without exposing privileged accounts or groups to that delegation.

## Relevance to Detection & Investigation
- An account **unexpectedly created inside, or moved into, `PRIVILEGED USER ACCOUNTS`** is a high-priority indicator — see `Detections/user-created.md`.
- A GPO change linked at the `PRIVILEGED USER ACCOUNTS` or `PRIVILEGED GROUPS` OU level affects only the highest-value accounts — any unplanned GPO modification here should be treated as critical.
- Object placement (which OU an account/group lives in) is a quick way to classify the blast radius of any alert involving that object — a compromised account in a department OU is lower severity than the same alert involving an account inside the privileged OU.
