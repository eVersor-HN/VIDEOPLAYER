# Security Policy

FindAFrameInterpolation (FAFI) is closed-source, proprietary software published by
**eVersor-HN**. This document states how to report a security problem, what is in scope, and
what you can expect in return.

---

## Supported versions

Only the **latest published release** is supported. Fixes are delivered in a new release, never
as a patch to an older build. Before reporting, confirm the issue is present in the current
version from the canonical repository.

| Version | Supported |
|---------|-----------|
| Latest release | ✅ |
| Any earlier release | ❌ |

---

## Reporting a vulnerability

Use **GitHub private vulnerability reporting** on the canonical repository:

**https://github.com/eVersor-HN/FindAFrameInterpolation/security/advisories/new**

This keeps the report private until a fix is published.

**Do not open a public issue for a security problem.** Public issues are appropriate for
ordinary bugs only.

Please include:

- affected version and platform (Windows build or Android APK)
- what happens, and what you expected instead
- the steps that reproduce it reliably
- the impact you believe it has
- any sample file or URL required to trigger it, if it can be shared safely

Reports written from **observed behaviour** — what the application does when you run it — are
welcome without restriction. Note that the licence restricts reverse engineering, decompilation
and disassembly; nothing in this policy grants an exception to that, and a report is not
required to contain such material to be taken seriously.

---

## What to expect

FAFI is maintained by one person. Handling is best-effort, without a service-level guarantee:

- **Acknowledgement:** within a few days.
- **Assessment:** you will be told whether the issue is accepted, and roughly what happens next.
- **Fix:** shipped in a release. The change appears in `CHANGELOG.md` in user-facing terms.
- **Credit:** on request, and only with your agreement.

There is **no bug bounty**. Nothing is paid for reports.

---

## Scope

**In scope**

- Memory-safety or crash conditions reachable through media files, subtitle files or stream URLs
- Anything that causes the application to act outside its documented network behaviour
- Privilege or path handling in the Windows installer or the per-user installation directory
- Android permission or data-handling behaviour that contradicts what the documentation states

**Out of scope**

- Findings that require a modified build, a debugger-attached process, or an altered installation
- Issues in components you supply yourself (external export or URL-resolving tools)
- Issues in third-party libraries, unless FAFI's use of them is what creates the exposure —
  report those upstream
- Missing hardening that has no demonstrated impact
- Reports produced solely by an automated scanner, without a working reproduction

---

## Authenticity

Every official release publishes the **SHA-256** checksum of each downloadable file. Verify your
download against the value in the corresponding release before running or installing it.

Official binaries exist **only** on the Releases page of the canonical repository. A build from
any other source is not authorised and is not covered by these checksums.

If you encounter a build distributed as FAFI whose checksum does not match any published release,
report it through the private channel above. Do not run it.

---

## Privacy boundaries

The behaviour this policy assumes is documented in
[`README.md`](README.md) under *Limitations, security & privacy*: the Windows player makes no
connection you did not trigger, and the Android app holds no internet permission at all. A
discrepancy between that description and actual behaviour is a valid security report.
