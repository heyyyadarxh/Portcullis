# Portcullis — Network & Vulnerability Assessment Workbench

**Portcullis** is a defensive network and web application vulnerability scanner mini-project built to demonstrate core penetration testing, reconnaissance, configuration auditing, and vulnerability reporting concepts in a safe, browser-based workbench.

> **Created by Adarsh Kumar Ray**

---

## Key Features

- **Live Host Discovery (Sandboxed Lab Subnet):** Sweep the virtual `10.10.20.0/24` lab subnet to enumerate active hosts with IP addresses, hostnames, OS fingerprints, latency metrics, and open service counts.
- **Configurable Port Range & Timeout Scanning:** Define custom start/end port ranges (or quick presets like `1–1024`, `1–10000`, `1–65535`) and per-port socket timeout intervals (`500 ms`, `1000 ms`, `2000 ms`) to audit open ports and differentiate risky public bindings (`0.0.0.0`) from isolated loopback bindings (`127.0.0.1`).
- **Service Banner Grabbing & Signature Matching:** Capture service banners for open ports and match them against an editable `vulnbanners`-style signature list (e.g., `vsFTPd 2.3.4`, `Apache/2.4.49`, `OpenSSH_7.9`, `Linux telnetd`, `Redis 6.0.9`).
- **Web Header & Configuration Hardening Audit:** Inspect HTTP response headers and server configuration excerpts (`nginx.conf`, `.env`) for missing security headers (`Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`), insecure cookies, permissive CORS, deprecated TLS protocols, directory indexing, and active debug flags.
- **Outdated Software & CVE Detection:** Parse `package.json`, `requirements.txt`, HTTP `Server`/`X-Powered-By` headers, port banners, and plain software inventories using semantic version checks against curated minimum patched baselines and representative CVEs.
- **Findings Explorer & Remediation Triage:** Search and filter findings by severity (`Critical`, `High`, `Medium`, `Low`) and category (`Open Ports`, `Banner Match`, `Weak Config`, `Outdated Software`), inspect matched evidence, copy defensive remediation snippets, and track triage status (`Open`, `Reviewed`, `Remediated`).
- **Exportable Vulnerability Reports:** Generate executive and technical vulnerability reports with posture grades (`A`–`F`), severity distribution breakdowns, open port/banner inventories, software tables, and one-click export to **Markdown (`.md`)**, **JSON (`.json`)**, clipboard, or **Print**.
- **Rule & CVE Reference Library + Local Scan History:** Browse all scanner heuristics transparently and compare archived assessments stored locally in `localStorage`.

---

## Sandboxed Lab Targets

Portcullis includes four self-contained virtual targets on `10.10.20.0/24`:

| Hostname | IP Address | OS Fingerprint | Focus Scenario |
| :--- | :--- | :--- | :--- |
| `shop-staging.internal` | `10.10.20.14` | Ubuntu 20.04 LTS | Exposed Redis/MySQL, permissive CORS, missing CSP/HSTS, outdated packages |
| `erp-legacy.corp` | `10.10.20.22` | CentOS 7.9 | Telnet/FTP/SMB/RDP exposure, `vsFTPd 2.3.4`, Apache `2.4.49`, PHP `7.4`, debug flags |
| `api-v2.staging.local` | `10.10.20.31` | Debian 11 | Unauthenticated Docker API (`2375`), MongoDB/Elasticsearch exposure, weak CSP |
| `prod-gateway.example` | `10.10.20.50` | Ubuntu 24.04 LTS | Hardened reference architecture (Grade A baseline) |

You can also switch to **Custom Artifact Audit** mode to paste your own `ss -tulpn` / `netstat` / port outputs, `curl -I` headers, server configs, and `package.json` / `requirements.txt` manifests for local client-side analysis.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4 (`Plus Jakarta Sans`, `Public Sans`, `JetBrains Mono`)
- **Icons:** Lucide React
- **Persistence:** Client-side `localStorage` (no external network requests or active remote probing)

---

## Project Structure

```text
├── index.html
├── package.json
├── src/
│   ├── App.tsx                       # Main workspace shell, routing, and scan pipeline state
│   ├── index.css                     # Tailwind v4 tokens, typography, and print styles
│   ├── types/
│   │   └── scanner.ts                # Core TypeScript types for scans, findings, and reports
│   ├── data/
│   │   ├── knowledgeBase.ts          # Risky port rules, software CVE thresholds, HTTP baselines
│   │   └── labTargets.ts             # Virtual 10.10.20.0/24 subnet hosts and banner signatures
│   ├── engine/
│   │   └── scannerEngine.ts          # Parsers, semver/CVE matcher, banner matcher, Markdown generator
│   └── components/
│       ├── Sidebar.tsx               # Navigation sidebar and active target summary
│       ├── ScannerWorkbench.tsx      # Host discovery, artifact editors, port range & timeout controls
│       ├── FindingsExplorer.tsx      # Filterable findings table and inline remediation inspector
│       ├── ReportView.tsx            # Printable & exportable (.md / .json) assessment report
│       ├── KnowledgeBaseView.tsx     # Searchable reference of scanner rules and CVEs
│       └── HistoryView.tsx           # Local assessment history archive
```

---

## Getting Started

```bash
# Install dependencies
npm install

# Start the development server on http://localhost:3000
npm run dev

# Type-check the codebase
npm run lint

# Create a production build
npm run build
```

---

## Ethical & Defensive Scope

Portcullis runs entirely client-side on sandboxed lab snapshots and user-supplied diagnostic text. It does not transmit active probes to external networks and is intended solely for defensive security auditing, configuration hardening, and cybersecurity education.
