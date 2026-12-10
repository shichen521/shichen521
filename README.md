# shichen521

Detection engineering and security tooling, built and tested in a home lab.

## Public projects

- **[detection-notes](https://github.com/shichen521/detection-notes)** — field notes on Kerberos abuse detection (Kerberoasting, silver ticket, S4U2Self, delegation, DCSync) and SigmaHQ validation; 7 articles, plus a locally validated DCSync Sigma rule draft. [v1.3.0](https://github.com/shichen521/detection-notes/releases/tag/v1.3.0)
- **[k8s-audit-detections](https://github.com/shichen521/k8s-audit-detections)** — Kubernetes audit-log detections, the audit policy they need, and an offline policy simulator/fuzzer with 22 pytest cases. [v1.0.1](https://github.com/shichen521/k8s-audit-detections/releases/tag/v1.0.1)
- **[pe-triage](https://github.com/shichen521/pe-triage)** — PE triage: entropy, RWX sections, imports, TLS callbacks; plus [@wonzt/pe-info](https://www.npmjs.com/package/@wonzt/pe-info) on npm.
- **[semgrep-csharp-rules](https://github.com/shichen521/semgrep-csharp-rules)** — C#/ASP.NET Semgrep rules with positive and negative tests.
- **[security-learning-notes](https://github.com/shichen521/security-learning-notes)** — reproducible security engineering notes (Chinese). [v1.1.0](https://github.com/shichen521/security-learning-notes/releases/tag/v1.1.0)
- **[sast-fp-triage](https://github.com/shichen521/sast-fp-triage)** — cutting 929 SAST findings to 21 without hiding the survivors.
- **[pe-triage-cli](https://github.com/shichen521/pe-triage-cli)** — companion CLI for the pe-triage method.
- **[http-smuggling-tecl-lab](https://github.com/shichen521/http-smuggling-tecl-lab)** — TE.CL request-smuggling lab and detection notes.
- **[go-symbol-recovery](https://github.com/shichen521/go-symbol-recovery)** — recovering Go symbols from stripped binaries.
- **[csharp-audit-playbook](https://github.com/shichen521/csharp-audit-playbook)** — a short, actionable C#/ASP.NET audit playbook.
- **[windows-dc-lab-chains](https://github.com/shichen521/windows-dc-lab-chains)** — 17-recorded-lecture series on Windows/AD attack chains. [v0.3.0](https://github.com/shichen521/windows-dc-lab-chains/releases/tag/v0.3.0)

## Upstream work

- SigmaHQ rule PRs: [#6732](https://github.com/SigmaHQ/sigma/pull/6732), [#6736](https://github.com/SigmaHQ/sigma/pull/6736), [#6739](https://github.com/SigmaHQ/sigma/pull/6739).
- OWASP CheatSheetSeries: [#3191](https://github.com/OWASP/CheatSheetSeries/pull/3191) (Kubernetes node-proxy access, anonymous-auth, RBAC/audit guidance); issue [#3182](https://github.com/OWASP/CheatSheetSeries/issues/3182).
- PayloadsAllTheThings: [#881](https://github.com/swisskyrepo/PayloadsAllTheThings/pull/881) (TE.CL precision note).

Lab-only work: everything here is tested against systems I own. No live targeting, no credentials, no customer data.
