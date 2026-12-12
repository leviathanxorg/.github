# Security Policy — Leviathan X

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities.

Instead, report vulnerabilities through one of these private channels:
1. **GitHub Private Vulnerability Reporting (Preferred):** Use the **Security → Advisories → Report a vulnerability** button on the affected repository.
2. **Direct Email:** `admin@leviathanx.org`

### What to Include
- Affected repository, version/commit SHA, or endpoint
- Clear root-cause analysis (CWE class if known) and reproduction steps on local/authorized environments
- Potential impact assessment and any suggested remediation diff

### Response Targets
- **Initial acknowledgment:** within 48 hours
- **Triage & severity assessment:** within 5 business days
- **Coordinated disclosure & credit:** credit given to the reporter upon fix release (and CVE assignment via GitHub CNA where applicable)

## Scope & Safe Harbor
- Only test against local clones or explicitly authorized infrastructure.
- Automated bulk scanning or denial-of-service testing against `leviathanx.org` production services is out of scope.
