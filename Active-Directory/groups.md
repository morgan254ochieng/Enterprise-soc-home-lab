# Security Groups

## Objective
Document the two group types used in this lab's Active Directory design — **Global Groups (GG)** and **Domain Local Groups (DL)** — and why the design keeps them separate, per the AGDLP model (see `access-matrix.md`).

## Global Groups (GG)
**Purpose:** Represent *who a user is* — role or department membership. Scoped domain-wide, meaning a Global Group can be used anywhere in the domain, not just on one resource.

| Group | Represents |
|---|---|
| `Normal_Stuff_Modify_GG` | Baseline general-staff access group |
| `HR_N_Modify_GG` | HR department staff |
| `IT_N_Modify_GG` | IT department staff |
| `MKT_N_Modify_GG` | Marketing department staff |
| `Helpdesk_GG` | Helpdesk/support staff |
| `ITsysadmin_GG` | Privileged IT system administrators |
| `CFO_GG` | Chief Financial Officer (single-role group) |
| `CHRM_GG` | Chief HR Manager (single-role group) |
| `MKT_MANAGER_GG` | Marketing management tier |
| `CISO_MODIFY_GG` | Chief Information Security Officer |
| `FGPP_Privileged_GG` | Privileged accounts subject to Fine-Grained Password Policy |
| `TIER0_PSWD_GG` | Tier 0 accounts (highest-privilege, e.g. Domain Admins-equivalent) — isolated password policy scope |

**Design note:** notice the mix of *department-level* groups (`HR_N_Modify_GG`) and *single-role* groups (`CFO_GG`, `CISO_MODIFY_GG`). Executive and privileged roles get their own dedicated group rather than being added to a department's general group — this keeps privileged membership auditable as a single, short list rather than buried inside a larger department group.

`TIER0_PSWD_GG` and `FGPP_Privileged_GG` exist specifically to apply a **Fine-Grained Password Policy** — stricter password/lockout rules than the domain default — to the highest-value accounts, following the AD tiering model (Tier 0 = domain-compromising accounts).

## Domain Local Groups (DL)
**Purpose:** Represent *what can be accessed* — each DL is tied to a specific resource and holds the actual NTFS/share permission.

| Group | Resource it protects |
|---|---|
| `HR-RW-DL` | HR-Normal share |
| `IT-MODIFY-DL` | IT-General share |
| `MKT-MODIFY-DL` | Marketing-General share |
| `FIN-MODIFY-DL` | Finance-General share |
| `CFO-MODIFY-DL` | CFO-top secret share |
| `CISO-MODIFY-DL` | CISO-top secret share |
| `ITsysadmin-MODIFY-DL` | ITsysadmin resource |
| `Transcriptlog-write-DL` | Transcriptlogs (write-only, service accounts) |
| `ITsysadmin-Transcriptlog-RW-DL` | Transcriptlogs (read/write, sysadmins) |

**Design note:** every DL group name directly states its permission level (`MODIFY`, `RW`, `write`) and often its target resource — this is intentional naming convention, so an analyst reviewing group membership can infer the access granted from the name alone, without needing to cross-reference a separate permissions table.

## Why Two Group Types Instead of One
| | Global Group | Domain Local Group |
|---|---|---|
| Scope | Domain-wide | Local to where permission is applied |
| Represents | Identity/role | Resource access |
| Changes when | A user changes department | A resource's access requirements change |
| Reused across resources? | Yes — same GG can feed multiple DLs | No — one DL per resource/permission level |

If permissions were assigned directly to Global Groups instead of through a DL layer, every resource permission change would require editing a group that also defines organizational role — mixing two concerns that should stay independent. The DL layer exists purely as a permission container, decoupled from identity.

## Relevance to Detection & Investigation
This group list is the reference set for `Detections/group-modification.md`:
- Any **unexpected addition** to `TIER0_PSWD_GG`, `FGPP_Privileged_GG`, `CFO_GG`, or `CISO_MODIFY_GG` is a **high-priority alert** — these are the smallest, most sensitive groups, so any unplanned change stands out immediately.
- A new member in a department GG (`HR_N_Modify_GG`, `IT_N_Modify_GG`, etc.) should correlate with an onboarding/HR ticket — if it doesn't, investigate.
- Any account added directly to a **DL group** (bypassing the intended GG → DL nesting) is itself suspicious, since the design assumes DL membership only ever comes from a GG, not individual user accounts.
