# Hunt Checklist — CVE-2026-138442 Instance Review (about one hour)

Standalone review checklist for a ServiceNow AI Platform instance that
ran a build below the KB3241765 fixed levels.

> **Read this first — honesty about indicators.** ServiceNow has not
> published the affected component, endpoint, or request pattern for
> CVE-2026-138442, and as of December 29, 2026 neither ServiceNow nor
> CISA had published indicators of compromise. This checklist is
> therefore **not** an IoC sweep. It is a structured review for the
> *effects* an unauthenticated arbitrary-code-execution flaw would
> leave on an instance: new privileged access and new executable code.
> Treat any precise "IoC list" for this CVE from any source with
> suspicion.

**Preserve the Step 2 baseline (build record, configuration export,
logs) before you start.** Any "YES" in the Flag column means: preserve
evidence and escalate to incident response.

Instance: ______________________  Build (family / patch / W): ______________
Admin performing check: ______________________  Date/time: ______________

## 1. Exposure (5 min)

| # | Check | Flag if… |
|---|---|---|
| 1.1 | Build below the KB3241765 fixed list for its family — **including the W number**? | YES — instance was (or is) vulnerable |
| 1.2 | Self-hosted or partner-managed, with no written record of who applied the fix? | YES — assume unpatched until proven |
| 1.3 | Did ServiceNow notify you as an identified affected customer? | YES — follow their instructions first, then complete this sheet |

## 2. Privileged access (20 min)

| # | Check | Flag if… |
|---|---|---|
| 2.1 | User accounts with admin (or equivalent) roles created during the exposure window — every one tied to a named person and a ticket? | Any unexplained account |
| 2.2 | Role assignments added to existing users in the window? | Any unexplained grant |
| 2.3 | ACLs created or loosened in the window? | Any unexplained change |
| 2.4 | API / integration user accounts or credentials created or rotated unexpectedly? | Any hit |

## 3. Executable artifacts (20 min)

| # | Check | Flag if… |
|---|---|---|
| 3.1 | Script includes created or modified in the window that no deployment explains? | Any hit |
| 3.2 | Business rules created or modified in the window? | Any unexplained change |
| 3.3 | Scripted REST APIs created or modified in the window? | Any hit |
| 3.4 | Scheduled jobs / scheduled script executions created or modified in the window? | Any hit |
| 3.5 | Update sets applied outside your normal release process in the window? | Any hit |

## 4. Egress and integrations (15 min)

| # | Check | Flag if… |
|---|---|---|
| 4.1 | Outbound HTTP/REST integrations or MID Server activity you don't recognize? | Any hit |
| 4.2 | New external email, webhook, or notification destinations? | Any hit |
| 4.3 | Log gaps or missing transaction history in the exposure window? | Any gap |

## Verdict

- [ ] **CLEAN** — build confirmed fixed (with W number) and no flags.
      Complete Step 5 of `REMEDIATION.md` and document.
- [ ] **SUSPICIOUS** — one or more flags, none conclusive. Preserve
      evidence, complete the upgrade, and keep the instance under
      heightened review until every flag is explained.
- [ ] **COMPROMISED** — any unexplained admin account, role grant, or
      executable artifact confirmed. Stop. Incident response: preserve
      the instance, engage your IR process (federal agencies: BOD
      26-04 reporting), and treat credentials reachable from the
      instance as exposed. An upgrade alone does not remediate a
      compromised instance.

Signed off by: ______________________  Date: ______________

*Sources: ServiceNow advisory KB3241765; CISA KEV entry for
CVE-2026-138442 (forensic triage required under BOD 26-04). No vendor
IoCs exist for this CVE as of December 29, 2026 — see the note at the
top of this checklist.*
