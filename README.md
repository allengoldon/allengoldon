# DevPulse Labs — Production MCP Servers, Apify Data Actors & Zero-Upload Tools

> **Zero-browser public intelligence for AI agents, and 100% client-side utilities for operators.**  
> Built with standard-library Python, SSRF-hardened networking, strict zero-PII boundaries, and browser-only Web/Canvas execution.

[![Apify Store Publisher](https://img.shields.io/badge/Apify_Store-devpulse__labs-00A854?style=flat-square)](https://apify.com/devpulse_labs)
[![MCP Compatible](https://img.shields.io/badge/Protocol-MCP_JSON--RPC_2.0-2563EB?style=flat-square)](https://modelcontextprotocol.io/)
[![Gumroad Storefront](https://img.shields.io/badge/Gumroad-DevPulse_Labs-FF90E8?style=flat-square)](https://havsoul.gumroad.com/)
[![Privacy First](https://img.shields.io/badge/Web_Tools-Zero_Upload-0F766E?style=flat-square)](https://allengoldon.github.io/zeroupload-micro-tools/)
[![GEO Suite](https://img.shields.io/badge/GEO_Tools-llms.txt_%26_AI_Bots-1D4ED8?style=flat-square)](https://allengoldon.github.io/llms-txt-geo-tools/)

---

## 1. Apify Actors & Model Context Protocol (MCP) Servers (11 Tools)

Every server below ships with `glama.json` verification metadata and runs as a **zero-dependency JSON-RPC 2.0 stdio MCP Server** for **Claude Desktop**, **Cursor**, **Windsurf**, and **n8n**. Eight are live today as **pay-per-event Apify Actors** (with one-click Hosted Cloud MCP endpoints); three additional open-source MCP servers are ready locally while Apify Store listings complete rollout.

| # | MCP Server & Source | Apify Store & Hosted MCP | Exposed MCP Tools | Official Public Data Sources |
| --- | --- | --- | --- | --- |
| 1 | [**API Changelog & Breaking Monitor**](https://github.com/allengoldon/api-changelog-breaking-monitor) | [Apify Store](https://apify.com/devpulse_labs/api-changelog-breaking-monitor) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/api-changelog-breaking-monitor) | `diff_openapi_specs`, `check_api_changelogs` | OpenAPI/Swagger specs, GitHub Releases, RSS/Atom, HTML changelogs |
| 2 | [**R&D Topic Radar MCP**](https://github.com/allengoldon/rd-topic-radar-mcp) | [Apify Store](https://apify.com/devpulse_labs/rd-topic-radar-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/rd-topic-radar-mcp) | `search_rd_topic`, `get_source_coverage`, `estimate_ppe_cost` | arXiv Atom API, GitHub Search/Releases, OpenAlex Works API |
| 3 | [**Global Gov Tender & Procurement Radar**](https://github.com/allengoldon/global-tender-radar-mcp) | [Apify Store](https://apify.com/devpulse_labs/global-tender-radar-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/global-tender-radar-mcp) | `search_global_tenders`, `get_tender_brief`, `list_supported_sources` | UK Find a Tender Service (OCDS), World Bank Procurement Notices |
| 4 | [**AI Site Readiness (`llms.txt`) & SEO Auditor**](https://github.com/allengoldon/ai-site-seo-llms-audit-mcp) | [Apify Store](https://apify.com/devpulse_labs/ai-site-seo-llms-audit-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/ai-site-seo-llms-audit-mcp) | `audit_site_readiness`, `check_ai_crawler_policy`, `get_audit_report_markdown` | `/llms.txt`, `/robots.txt`, XML Sitemaps, HTML/JSON-LD, TLS Socket |
| 5 | [**US Startup Funding (Form D) & 8-K Radar**](https://github.com/allengoldon/us-startup-funding-radar-mcp) | [Apify Store](https://apify.com/devpulse_labs/us-startup-funding-radar-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/us-startup-funding-radar-mcp) | `search_us_funding_signals`, `get_funding_radar_brief`, `list_supported_sources` | SEC EDGAR EFTS, Submissions JSON, Form D XML (`sec.gov`) |
| 6 | [**npm & PyPI Supply Chain & OSV Intel**](https://github.com/allengoldon/package-supply-chain-intel-mcp) | [Apify Store](https://apify.com/devpulse_labs/package-supply-chain-intel-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/package-supply-chain-intel-mcp) | `audit_package_supply_chain`, `get_package_health_brief`, `list_supported_registries` | npm Registry, npm Downloads, PyPI JSON, OSV.dev Vulnerability API |
| 7 | [**Hacker News & Show HN Signal Radar**](https://github.com/allengoldon/hn-signal-radar-mcp) | [Apify Store](https://apify.com/devpulse_labs/hn-signal-radar-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/hn-signal-radar-mcp) | `scan_hn_signals`, `get_hn_trend_brief`, `list_hn_sources_and_taxonomy` | Algolia Hacker News Search API v1 (`hn.algolia.com/api/v1`) |
| 8 | [**OFAC Sanctions & Trade KYB Radar**](https://github.com/allengoldon/ofac-sanctions-kyb-radar-mcp) | [Apify Store](https://apify.com/devpulse_labs/ofac-sanctions-kyb-radar-mcp) · [Hosted MCP](https://mcp.apify.com/?actors=devpulse_labs/ofac-sanctions-kyb-radar-mcp) | `screen_entities`, `generate_compliance_audit_brief`, `list_supported_sources` | US Treasury OFAC SDN & Non-SDN, US Trade.gov Consolidated Screening List |
| 9 | [**Domain TLS/SSL, DoH DNS & Security Headers Radar**](https://github.com/allengoldon/domain-tls-dns-security-mcp) | [DevPulse Labs Store](https://apify.com/devpulse_labs) *(Store listing pending; stdio ready)* | `audit_domains`, `generate_security_posture_brief`, `list_security_checks` | Direct SNI TLS Sockets, Cloudflare/Google DoH (`SPF`/`DMARC`/`DKIM`/`BIMI`/`CAA`), HTTPS Security Headers |
| 10 | [**CISA KEV & NIST NVD CVE Radar**](https://github.com/allengoldon/cisa-kev-nvd-radar-mcp) | [DevPulse Labs Store](https://apify.com/devpulse_labs) *(Store listing pending; stdio ready)* | `search_kev_nvd_vulnerabilities`, `lookup_cve_intelligence`, `get_kev_security_brief`, `list_intel_sources` | CISA Known Exploited Vulnerabilities (KEV) Catalog, NIST NVD CVE 2.0 API |
| 11 | [**ClinicalTrials.gov v2 & OpenFDA Biotech Radar**](https://github.com/allengoldon/clinical-trials-biotech-radar-mcp) | [DevPulse Labs Store](https://apify.com/devpulse_labs) *(Store listing pending; stdio ready)* | `search_clinical_trials`, `lookup_nct_trial_intel`, `lookup_fda_drug_approvals`, `get_clinical_trials_brief`, `list_intel_sources` | NIH ClinicalTrials.gov API v2, FDA OpenFDA Drugs@FDA API |

---

## 2. Quick Connect: Claude Desktop & Cursor MCP JSON

### Option A — Hosted Cloud MCP via Apify (8 Live Store Actors, Zero Local Python Setup)

Connect any of the 8 live Apify Store Actors directly in **Claude Desktop** (`claude_desktop_config.json`) or **Cursor** (`.cursor/mcp.json`) using Apify's official MCP bridge (`https://mcp.apify.com`) with your Apify API token:

```json
{
  "mcpServers": {
    "devpulse-apify-actors": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "devpulse_labs/api-changelog-breaking-monitor,devpulse_labs/rd-topic-radar-mcp,devpulse_labs/global-tender-radar-mcp,devpulse_labs/ai-site-seo-llms-audit-mcp,devpulse_labs/us-startup-funding-radar-mcp,devpulse_labs/package-supply-chain-intel-mcp,devpulse_labs/hn-signal-radar-mcp,devpulse_labs/ofac-sanctions-kyb-radar-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Option B — Local Zero-Dependency Stdio MCP (All 11 Servers, No API Keys Required)

Clone any repository and wire it directly into `claude_desktop_config.json` or `.cursor/mcp.json` using Python 3 standard library only:

```json
{
  "mcpServers": {
    "api-changelog-breaking-monitor": {
      "command": "python3",
      "args": ["-m", "src.mcp_server"],
      "cwd": "/path/to/api-changelog-breaking-monitor"
    },
    "rd-topic-radar": {
      "command": "python3",
      "args": ["-m", "src.mcp_server"],
      "cwd": "/path/to/rd-topic-radar-mcp"
    },
    "global-tender-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/global-tender-radar-mcp"
    },
    "ai-site-seo-llms-audit": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/ai-site-seo-llms-audit-mcp"
    },
    "us-startup-funding-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/us-startup-funding-radar-mcp"
    },
    "package-supply-chain-intel": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/package-supply-chain-intel-mcp"
    },
    "hn-signal-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/hn-signal-radar-mcp"
    },
    "ofac-sanctions-kyb-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/ofac-sanctions-kyb-radar-mcp"
    },
    "domain-tls-dns-security": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/domain-tls-dns-security-mcp"
    },
    "cisa-kev-nvd-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/cisa-kev-nvd-radar-mcp"
    },
    "clinical-trials-biotech-radar": {
      "command": "python3",
      "args": ["-B", "-m", "src.main", "--mcp"],
      "cwd": "/path/to/clinical-trials-biotech-radar-mcp"
    }
  }
}
```

---

## 3. Production Kits, Automation Packs & Offline Tools (5 Gumroad Products)

| Product | Pricing | What It Solves | Access |
| --- | --- | --- | --- |
| [**OpsGuard Automation Pack (n8n & Make)**](https://havsoul.gumroad.com/l/opsguard-automation-pack) | `$29 / $49 / $79` one-time | 8 production-grade blueprints for invoice/payout reconciliation, lead deduplication & ICP routing, uptime/SSL anti-flap alerting, and AI Ops PII redaction + USD budget caps (with Python CLI validator). | [Get on Gumroad](https://havsoul.gumroad.com/l/opsguard-automation-pack) |
| [**Local CSV & Invoice Instant Auditor Pro**](https://havsoul.gumroad.com/l/local-csv-invoice-auditor-pro) | One-time Pro license | 100% offline auditing for supplier invoices, Shopify/Stripe payouts, and bank CSVs — flags duplicate rows, column mismatches, negative anomalies, and formula injection without uploading files. | [Get on Gumroad](https://havsoul.gumroad.com/l/local-csv-invoice-auditor-pro) |
| [**MCP Server & AI Agent Guardrail Production Starter Kit**](https://havsoul.gumroad.com/l/mcp-production-starter-kit) | `$29` Starter / `$49` Pro | 5 standalone Python (3.9+ stdlib) and TypeScript (Node 18+ ESM) `stdio` + Streamable HTTP MCP server templates with SSRF DNS/redirect defense, token-bucket rate limiting, prompt-injection quarantine, and micro-USD budget circuit breakers. | [Get on Gumroad](https://havsoul.gumroad.com/l/mcp-production-starter-kit) |
| [**Web Table & Docs Clipper Pro**](https://havsoul.gumroad.com/l/web-table-docs-clipper-pro) | `$19` Personal / `$49` Team | 100% offline Chrome MV3 extension (`connect-src 'none'`) turning complex HTML tables (`colspan`/`rowspan`) & docs into GFM Markdown, deduplicated JSON, and Excel-safe UTF-8 BOM CSV (EN/JA/DE). | [Get on Gumroad](https://havsoul.gumroad.com/l/web-table-docs-clipper-pro) |
| [**AI Search GEO/SEO Agency Delivery Kit**](https://havsoul.gumroad.com/l/ai-geo-audit-agency-kit) | `$29` Solo / `$59` Agency | Zero-dependency Python 3.9+ SSRF-hardened AI-GEO/SEO/TLS CLI auditor (`0–100` scoring), white-label print/PDF HTML & Markdown client reports, `llms.txt` & 14-bot `robots.txt` patchers, batch CSV, GitHub Actions monitor, and agency proposal pack. | [Get on Gumroad](https://havsoul.gumroad.com/l/ai-geo-audit-agency-kit) |

---

## 4. Zero-Upload Privacy-First Free Web Suites (6 Live Sites)

All 6 static sites run **100% locally in browser memory** (`connect-src 'none'`, zero external CDNs, zero analytics trackers):

1. [**DevPulse Tools**](https://allengoldon.github.io/devpulse-tools/) ([Source](https://github.com/allengoldon/devpulse-tools)) — E-commerce margin/VAT calculator (EN/JA/DE), CSV/TSV/JSON/Markdown table converter, local CSV quick auditor, and POSIX Cron & Regex lab.
2. [**ZeroUpload Micro-Tools Hub**](https://allengoldon.github.io/zeroupload-micro-tools/) ([Source](https://github.com/allengoldon/zeroupload-micro-tools)) — 6 client-side suites: JSON/CSV/Diff, Cron simulator, Regex extractor, HTML5 Canvas Image/EXIF compressor, pure-JS PDF 1.4 builder/inspector, and Units/Timestamp/JWT decoder.
3. [**MarginLedger Tools**](https://allengoldon.github.io/marginledger-tools/) ([Source](https://github.com/allengoldon/marginledger-tools)) — Multilingual (EN/JP/DE/ES) cross-border landed cost, import VAT/duty, dimensional weight/CBM optimizer, Amazon FBA/Shopify net margin & break-even ROAS, and multi-currency SKU matrix.
4. [**JP & DE Freelance Tax & Invoice Tools**](https://allengoldon.github.io/jp-de-freelance-tools/) ([Source](https://github.com/allengoldon/jp-de-freelance-tools)) — Japanese Qualified Invoice (T-number validation, 10%/8% tax breakdown, withholding, Denshi Chobo filenames) and German §19 UStG / MwSt / USt-IdNr. / IBAN / XRechnung compliance utilities.
5. [**DevPulse Extension Privacy Hub**](https://allengoldon.github.io/devpulse-privacy-pages/) ([Source](https://github.com/allengoldon/devpulse-privacy-pages)) — Zero-telemetry privacy policy documentation for DevPulse Labs local-first Chrome extensions.
6. [**DevPulse GEO Tools (`llms.txt`, AI `robots.txt` & Schema.org)**](https://allengoldon.github.io/llms-txt-geo-tools/) ([Source](https://github.com/allengoldon/llms-txt-geo-tools)) — Zero-upload `llms.txt` & `llms-full.txt` generator + SPA Soft-404 validator, 14 AI crawlers `robots.txt` policy builder & diff comparator, and Schema.org JSON-LD (`SoftwareApplication`, `FAQPage`, `Organization`, `@graph`) validator.

---

## Security & Data Boundaries

- **Zero-PII Extraction:** All public-data MCP servers exclude personal contact fields and scrub embedded emails/phone numbers.
- **SSRF-Hardened Networking:** Every HTTP client and TLS socket enforces public-IP DNS pinning and blocks loopback, private RFC 1918, link-local, and cloud IMDS (`169.254.169.254`) addresses.
- **Zero Server Uploads:** Every web utility and Chrome extension runs strictly client-side inside your browser tab.
