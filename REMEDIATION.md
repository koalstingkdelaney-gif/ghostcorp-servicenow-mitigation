# Remediation Runbook — CVE-2026-138442 (ServiceNow AI Platform)

**Order matters.** Do these five steps in sequence. For hosted
instances the upgrade may already be done — the hunt and the
verification are still yours.

Applies to: ServiceNow AI Platform instances on Zurich, Australia,
Brazil (and Yokohama — see the README note) below the fixed builds in
advisory **KB3241765**.
Fix: a fixed build from KB3241765. **No workaround exists.**

---

## Step 1 — CONFIRM: establish exactly what you run and who patches it

There is no network-level mitigation for this flaw — ServiceNow
offers no workaround — so this step replaces "close the exposure"
with establishing the facts the rest of the runbook depends on.

- [ ] For **every** instance (production, sub-production, and any
      partner-managed instance): record the release family, patch
      level, **and week (W) number** of the build.
- [ ] Classify each instance: ServiceNow-hosted, self-hosted, or
      partner-managed.
- [ ] For partner-managed instances, get written confirmation of who
      is responsible for applying the KB3241765 builds. Do not assume.
- [ ] Compare each build against the fixed list:
  - Zurich: Patch 12/12m/12a/12b/13 at **W46+**
  - Australia: Patch 5a/5b/6/6m/7/7m/8 at **W46+**; also 5c, 8m, 9, 9m
  - Brazil: Patch 2 at **W46+**; also 2m, 3
  - Anything below = vulnerable. A Patch-12 build before W46 is
    vulnerable despite what the CVE summary implies.
- [ ] Any self-hosted or partner-managed instance below a fixed build
      is treated as **urgent**: CISA's federal deadline was
      December 25, 2026, and exploitation was detected before the fix
      shipped.

## Step 2 — COPY: preserve evidence BEFORE upgrading

- [ ] Export or record the instance's current build and configuration
      state, including: user accounts and roles, ACLs, script
      includes, business rules, scripted REST APIs, and scheduled jobs.
- [ ] Preserve available instance logs and transaction records for the
      whole period the instance ran a vulnerable build.
- [ ] Store copies outside the instance. This is your baseline for
      Step 5.

## Step 3 — HUNT: structured instance review

**Honesty note first:** as of December 29, 2026, ServiceNow and CISA
have published **no indicators of compromise** for this CVE, and
ServiceNow has not disclosed which component or request pattern is
involved. Anyone selling you a precise IoC list for this flaw is
guessing. What you can do — and what CISA's forensic-triage
requirement expects — is a structured review for the *effects* an
unauthenticated code-execution flaw would leave. Work
`hunt-checklist.md`:

- [ ] New or modified **administrative users and roles** in the
      exposure window.
- [ ] New or changed **script includes, business rules, scripted REST
      APIs, and scheduled jobs** — the places executable code lives on
      an instance.
- [ ] **ACL changes** that widen access.
- [ ] Outbound connections or integrations you don't recognize.
- [ ] If ServiceNow notified you as an identified affected customer,
      follow their notification's instructions first — they have
      information this kit does not.

**If you find signs of compromise:** preserve the instance state and
engage your incident-response process (federal agencies: report per
BOD 26-04 and your agency's IR plan). An upgrade on a compromised
instance does not close the incident.

## Step 4 — PATCH: upgrade to a fixed build

- [ ] **Hosted:** confirm ServiceNow has applied the update to your
      instance (November Patching Program customers received Zurich
      Patch 12a W48 / Australia Patch 5b W48 or later). Record the
      resulting build — do not take "hosted" on faith.
- [ ] **Self-hosted / partner-managed:** schedule and apply a fixed
      build from KB3241765 for your release family, including the W46
      (or later) week build where the advisory requires it.
- [ ] Apply the same builds to sub-production instances — they run the
      same platform code and are reachable targets.
- [ ] Remember the same upgrade also closes the advisory's companion
      flaws, including CVE-2026-129922 (XSS, 8.7).

## Step 5 — VERIFY: prove the build, then re-check the instance

- [ ] Read the build off every instance and confirm family + patch +
      **W number** meet or exceed the KB3241765 fixed list. "Patch
      12" alone is not a pass.
- [ ] Diff users/roles, ACLs, and executable artifacts (script
      includes, business rules, scripted APIs, scheduled jobs) against
      the Step 2 baseline. Investigate **every** delta in the exposure
      window.
- [ ] Confirm no unexplained outbound integrations appeared.
- [ ] If anything is unexplained, escalate to incident response before
      returning the instance to full trust.
- [ ] Document: instances, before/after builds, who applied them,
      hunt outcome, deltas found and resolved. Federal agencies:
      retain this record for BOD 26-04 compliance reporting (the KEV
      due date was December 25, 2026 — late remediation still needs
      the triage).

---

## Quick reference

| Item | Value |
|---|---|
| CVE | CVE-2026-138442 (CVSS 4.0 9.3 vendor; CWE-470) |
| Vendor advisory | KB3241765 (Dec 17, 2026; updated Dec 22, 2026) |
| Affected | AI Platform instances below the KB3241765 fixed builds |
| Fixed builds | Zurich P12-family W46+; Australia P5a–P9 set (see README); Brazil P2 W46+/2m/3 |
| Trap reading | "Before Zurich Patch 12" — Patch 12 **before W46 is still vulnerable** |
| Workaround | **None** — upgrade is the only fix |
| Exploitation | Limited exploitation detected by ServiceNow before remediation; affected customers notified |
| CISA KEV | Added Dec 22, 2026; federal due date Dec 25, 2026; forensic triage required |
| Published IoCs | **None** from ServiceNow or CISA as of Dec 29, 2026 |
