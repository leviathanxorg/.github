# Leviathan X

**Internet Exposure Intelligence, Autonomous AI Agent Tracking, and Defensive Security Tooling.**

- **Platform:** [leviathanx.org](https://leviathanx.org)
- **Remote MCP Server:** `https://api.leviathanx.org/mcp` *(18 defensive tools · Security Grade A on [mcptry.com](https://mcptry.com/servers/io.github.LeviathanXCDN/leviathanx))*
- **Live Telemetry:** [`api.leviathanx.org/stats/summary`](https://api.leviathanx.org/stats/summary) *(36.8M+ indexed hosts · 74.1M+ records · 344K+ exposed Autonomous AI Agents · 71K+ CVEs · 1.8K+ CISA KEVs)*
- **Security & Contact:** `admin@leviathanx.org`

---

## Connect Leviathan X MCP in One Command

Works natively with **Claude Code, Cursor, VS Code, Windsurf, Codex, Gemini CLI, and Antigravity**:

```bash
claude mcp add --transport http leviathanx https://api.leviathanx.org/mcp \
  --header "x-api-key: YOUR_LEVIATHANX_API_KEY"
```

### Core MCP Capabilities (18 Tools)
- **Passive Indexed Exposure (0 target packets):** `get_host_dossier`, `get_host_history`, `batch_triage_hosts`, `search_exposures`, `verify_exposure_drift`
- **Autonomous AI Agent Discovery:** `search_autonomous_ais`
- **CVE & KEV Intelligence:** `list_cves_and_kev`, `lookup_cve`
- **DNS, TLS, CT & Archive Recon (Authorized Scope):** `audit_domain_dns`, `inspect_tls`, `discover_subdomains_ct`, `discover_archived_endpoints`, `check_ip_reputation`, `lookup_rdap`, `github_recon`, `username_osint`, `cidr_calc`, `key_quota_status`

---

## Open-Source Ecosystem

| Project | Description |
|---|---|
| [`LeviathanXMCP`](https://github.com/LeviathanXCDN/LeviathanXMCP) | Official Leviathan X MCP server (`io.github.LeviathanXCDN/leviathanx`) |
| [`leviathan-x-toolkit`](https://github.com/LeviathanXCDN/leviathan-x-toolkit) | Terminal toolkit for Leviathan X exposure data, technology evidence, and DNS/TLS diagnostics |
| [`surfacediff`](https://github.com/LeviathanXCDN/surfacediff) | Immutable content-addressed snapshotting and perimeter delta diffing for external attack surfaces |
| [`homebrew-tap`](https://github.com/LeviathanXCDN/homebrew-tap) | Official Homebrew tap for Leviathan X tooling |
| [`LLM-bullshit`](https://github.com/LeviathanXCDN/LLM-bullshit) | Reproducible benchmark harness for evaluating LLM security-review agents |

---

## Responsible Disclosure

Found a security issue in any Leviathan X repository or service? Please review our [Security Policy](../SECURITY.md) and report privately via GitHub Security Advisories (GHSA) or `admin@leviathanx.org`.
