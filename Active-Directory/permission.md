# Permissions Reference

## Objective
Document the exact NTFS/share permission level granted by each Domain Local Group, closing the loop between `groups.md` (what the groups are) and `access-matrix.md` (how they're nested) with the specific permission each one actually enforces.

## Permission Levels Used in This Lab

| Level | What it allows |
|---|---|
| **Read** | View/open files, list folder contents — no changes |
| **Read/Write (RW)** | Read, plus create and edit files — cannot delete others' files or change permissions |
| **Modify** | Read/Write, plus delete files/folders — still cannot change NTFS permissions or take ownership |
| **Write-only** | Create/append new files or entries — **cannot read, list, or open existing content** |
| **Full Control** | All of the above, plus change permissions and take ownership — reserved for resource owners only, not granted to any DL group in this design |

## Permission Assignment by Domain Local Group

| Domain Local Group | Resource | Permission Level | Notes |
|---|---|---|---|
| `FIN-MODIFY-DL` | Finance-General | Modify | Standard department access — create/edit/delete, not permission changes |
| `HR-RW-DL` | HR-Normal | Read/Write | HR staff can add/edit records but not delete historical files |
| `IT-MODIFY-DL` | IT-General | Modify | Standard IT department access |
| `MKT-MODIFY-DL` | Marketing-General | Modify | Standard Marketing department access |
| `ITsysadmin-MODIFY-DL` | ITsysadmin | Modify | Elevated — scoped to sysadmin-specific resources only, not domain-wide Full Control |
| `CFO-MODIFY-DL` | CFO-top secret | Modify | Restricted to `CFO_GG` membership only — no department group has any path to this resource |
| `CISO-MODIFY-DL` | CISO-top secret | Modify | Restricted to `CISO_MODIFY_GG` membership only |
| `Transcriptlog-write-DL` | Transcriptlogs | **Write-only** | Deliberately cannot read back existing logs — assigned to service accounts only |
| `ITsysadmin-Transcriptlog-RW-DL` | Transcriptlogs | Read/Write | Sysadmins can review log history; this is the only group with read access to this resource |

## Why No Group Has Full Control
Every DL group in this design stops at **Modify** — none are granted **Full Control**. This is intentional:
- Full Control allows changing NTFS permissions and taking ownership — capabilities that should belong only to a small, separately audited set of data owners/admins, never bundled into a department's routine access group.
- Capping department and even privileged-resource DL groups at Modify means even a fully compromised department account cannot alter who else has access to that resource, limiting the damage a compromised credential can do.

## Why `Transcriptlog-write-DL` Is Write-Only (Not Read/Write)
This is the most deliberate permission choice in the design:
- Service accounts performing automated logging only need to **append** new entries — they never need to read what's already there.
- Granting only Write-only means that if a service account's credentials are compromised, the attacker **cannot read historical log data** through that account — they could at most inject new (fabricated) entries, which is a detectable anomaly, not a silent data exposure.
- Read access to the same `Transcriptlogs` resource is deliberately isolated into a **separate** DL group (`ITsysadmin-Transcriptlog-RW-DL`) restricted to actual sysadmins — read and write are split across two different groups rather than combined into one.

## Relevance to Detection & Investigation
- A permission change (Modify → Full Control, or any grant of Full Control to a DL group) is a **critical alert** — this design has no legitimate reason for any DL group to ever hold Full Control.
- If a service account is ever observed with more than **write-only** access to `Transcriptlogs`, that's a direct deviation from intended design and should be investigated as a possible privilege escalation or misconfiguration.
- When triaging a `Detections/powershell-execution.md` or `Detections/user-created.md` alert, cross-reference which DL group(s) the affected account belongs to — this table tells you exactly what that account could read, write, or delete if compromised.
