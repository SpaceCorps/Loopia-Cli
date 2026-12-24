# Loopia CLI: domains and DNS records from your terminal

[![Loopia CLI: domains and DNS records from your terminal](docs/og-image.png)](https://spacecorps.github.io/Loopia-Cli/)

[![Release](https://img.shields.io/github/v/release/SpaceCorps/Loopia-Cli?color=blue&label=version)](https://github.com/SpaceCorps/Loopia-Cli/releases/latest)
[![CI](https://github.com/SpaceCorps/Loopia-Cli/actions/workflows/ci.yml/badge.svg)](https://github.com/SpaceCorps/Loopia-Cli/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-success)](https://spacecorps.github.io/Loopia-Cli/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Loopia CLI** is a command-line client for the [Loopia](https://www.loopia.se) XML-RPC API (`https://api.loopia.se/RPCSERV`). Manage domains, subdomains, DNS zone records, invoices and reseller accounts from a shell, a script or an AI agent. It is one native Rust binary with YAML or JSON output.

[Install](#installation) · [Quickstart](#quickstart) · [Commands](#command-reference) · [Documentation](https://spacecorps.github.io/Loopia-Cli/) · [AI agent guide](https://spacecorps.github.io/Loopia-Cli/llms.txt)

---

## Highlights

- ⚡ **Single Native Binary**: Written in Rust, with no .NET, Node.js or Python runtime to install.
- 🔐 **OS Keystore Integration**: `loopia login` prompts securely and stores API passwords in native OS vaults (macOS Keychain, Linux Secret Service / Keyutils, Windows DPAPI).
- 🌐 **Complete XML-RPC Surface**: Full management of domains, subdomains, DNS zone records (A, AAAA, CNAME, TXT, MX, etc.), invoices/billing, and reseller operations.
- 🤖 **AI Agent Native**: Machine-readable `--json` output, standardized error envelopes with stable exit codes (0–7), and built-in `loopia agent-readme`.
- 🏢 **Multi-Account & Reseller First**: Switch accounts with `-a <name>` or `LOOPIA_ACCOUNT`, or manage sub-clients using `--customer-number`.

---

## Installation

### Using Cargo

```bash
cargo install --git https://github.com/SpaceCorps/Loopia-Cli --locked
```

### Pre-built Standalone Binaries

Download standalone binary archives directly from the [GitHub Releases](https://github.com/SpaceCorps/Loopia-Cli/releases/latest) page:

| Platform | Architecture | Binary Package |
|:---|:---|:---|
| **macOS** | Apple Silicon (`aarch64`) | [`loopia-v1.0.0-aarch64-apple-darwin.tar.gz`](https://github.com/SpaceCorps/Loopia-Cli/releases/download/v1.0.0/loopia-v1.0.0-aarch64-apple-darwin.tar.gz) |
| **macOS** | Intel (`x86_64`) | [`loopia-v1.0.0-x86_64-apple-darwin.tar.gz`](https://github.com/SpaceCorps/Loopia-Cli/releases/download/v1.0.0/loopia-v1.0.0-x86_64-apple-darwin.tar.gz) |
| **Linux** | x86_64 (musl static) | [`loopia-v1.0.0-x86_64-unknown-linux-musl.tar.gz`](https://github.com/SpaceCorps/Loopia-Cli/releases/download/v1.0.0/loopia-v1.0.0-x86_64-unknown-linux-musl.tar.gz) |
| **Windows**| x64 (MSVC) | [`loopia-v1.0.0-x86_64-pc-windows-msvc.zip`](https://github.com/SpaceCorps/Loopia-Cli/releases/download/v1.0.0/loopia-v1.0.0-x86_64-pc-windows-msvc.zip) |

---

## Quickstart

### 1. Authenticate

Create a LoopiaAPI user in the Loopia customer zone (its name ends in `@loopiaapi`), then save its credentials to the OS vault:

```bash
# Interactive login (saved under default account)
loopia login --username user@loopiaapi

# Login to a named account
loopia login production --username prod@loopiaapi

# Headless / CI pipeline login (reads password from stdin without shell history trace)
echo "$LOOPIA_API_PASSWORD" | loopia login ci --username user@loopiaapi --password-stdin
```

### 2. Inspect Domains & Subdomains

```bash
# List all registered domains in your account
loopia domains list

# Check domain availability
loopia domains check --domain example.com

# List subdomains for a domain
loopia subdomains list --domain example.com

# Add a new subdomain
loopia subdomains add --domain example.com --subdomain api
```

### 3. Manage DNS Zone Records

```bash
# List all DNS records for a subdomain
loopia records list --domain example.com --subdomain www

# Add an A record
loopia records add --domain example.com --subdomain @ --type A --rdata 192.0.2.1 --ttl 3600

# Add a TXT verification record
loopia records add --domain example.com --subdomain @ --type TXT --rdata "v=spf1 include:_spf.loopia.se ~all" --ttl 3600

# Update an existing record
loopia records update --domain example.com --subdomain @ --record-id 12345 --type A --rdata 192.0.2.2 --ttl 300

# Remove a record
loopia records remove --domain example.com --subdomain @ --record-id 12345
```

### 4. Billing & Invoices

```bash
# List all unpaid invoices
loopia billing unpaid-invoices

# Inspect an invoice
loopia billing invoice --reference-no 12345678

# Pay an invoice using account credit balance
loopia billing pay-invoice --reference-no 12345678
```

---

## Command Reference

Every command that accesses the API accepts `--account <name>` (short `-a <name>`). Reseller commands accept `--customer-number <id>`.

### Authentication & Accounts

| Command | Description |
|:---|:---|
| `loopia login [name]` | Authenticate with username and password; stores password in OS vault |
| `loopia accounts list [--paths]` | List stored accounts (`--paths` shows where and how they are stored) |
| `loopia accounts test <name>` | Test an account's credentials against the API |
| `loopia accounts add <name> [--default]` | Store an account; `--default` uses it when no `--account` is given |
| `loopia accounts remove <name>` | Remove an account and purge its credentials from the local vault |

### Domains & Subdomains

| Command | Description |
|:---|:---|
| `loopia domains list` | List all registered domains |
| `loopia domains get --domain <domain>` | Get detailed status and expiration for a domain |
| `loopia domains check --domain <domain>` | Check if a domain is available for registration |
| `loopia domains order --domain <domain> --accept-terms` | Register a new domain |
| `loopia domains transfer --domain <domain> --auth-code <code>` | Transfer a domain to Loopia |
| `loopia domains nameservers --domain <domain> --nameserver <ns>` | Set a domain's name servers (repeat `--nameserver`) |
| `loopia subdomains list --domain <domain>` | List subdomains for a domain |
| `loopia subdomains add --domain <domain> --subdomain <subdomain>` | Create a new subdomain |
| `loopia subdomains remove --domain <domain> --subdomain <subdomain>` | Delete a subdomain and its DNS records |

### DNS Zone Records

| Command | Description |
|:---|:---|
| `loopia records list --domain <domain> --subdomain <subdomain>` | List all DNS records for a subdomain |
| `loopia records add --domain <domain> --subdomain <subdomain> --type <t> --rdata <v> [--ttl <s>] [--priority <p>]` | Add a DNS record (A, AAAA, CNAME, TXT, MX, SRV, etc.) |
| `loopia records update --domain <domain> --subdomain <subdomain> --record-id <id> --type <t> --rdata <v> [--ttl <s>] [--priority <p>]` | Update an existing DNS record |
| `loopia records remove --domain <domain> --subdomain <subdomain> --record-id <id>` | Delete a DNS record |

### Billing & Invoices

| Command | Description |
|:---|:---|
| `loopia billing credits` | Show the LoopiaPrePAID balance |
| `loopia billing unpaid-invoices` | List all unpaid invoices |
| `loopia billing invoice --reference-no <ref>` | Get details and line items for an invoice |
| `loopia billing pay-invoice --reference-no <ref>` | Pay an unpaid invoice using prepaid account credits |

### Reseller Operations

| Command | Description |
|:---|:---|
| `loopia reseller customers` | List all sub-customers managed by this reseller account |
| `loopia reseller create-account` | Create a Loopia account for a customer (see `--help` for the contact fields) |
| `loopia reseller order-status --order-reference <ref>` | Get the status of an account creation order |
| `loopia reseller transfer-credits --from <customer> --to <customer> --amount <n> [--currency SEK]` | Transfer credits between accounts |

### Agent & Discovery

| Command | Description |
|:---|:---|
| `loopia agent-readme` | Output comprehensive Markdown agent guidance manual |
| `loopia agent-readme --json` | Output machine-readable JSON agent schema, tools, and error codes |

---

## Output Formats & AI Agent Readiness

Commands format stdout as clean YAML by default. Pass `--json` when parsing outputs with `jq`, Python, or LLM tool-calling loops:

```bash
# Extract domain names with jq
loopia domains list --json | jq -r '.[].domain'
```

### Machine-Readable Error Envelopes

All errors are output to `stderr` as structured JSON/YAML envelopes with stable exit codes:

```json
{
  "error": "Authentication failed for user user@loopiaapi (AUTH_ERROR)",
  "code": "auth_required",
  "remediation": "Verify your credentials or re-run 'loopia login'."
}
```

| Exit Code | Error Symbol | Handling Directive |
|:---|:---|:---|
| `0` | `ok` | Command completed successfully |
| `1` | `error` | General failure or API returned an error status |
| `2` | `network` | Network connectivity or HTTP timeout failure; retry with exponential backoff |
| `3` | `auth_required` | Unauthenticated or invalid credentials; surface remediation to user |
| `4` | `not_found` | Resource (domain, subdomain, record, invoice) does not exist; do not retry |
| `5` | `rate_limited` | API rate limit reached; back off before retrying |
| `6` | `invalid_input` | Parameter validation failed; fix input parameters before retrying |
| `7` | `no_account` | Requested account not found in configuration or keystore |

### Agent Manuals

Inspect built-in agent guides directly from the CLI:

```bash
loopia agent-readme          # Human-readable markdown guide
loopia agent-readme --json   # Machine-readable rules and schemas
```

For web-based LLMs and crawlers, refer to [llms.txt](https://spacecorps.github.io/Loopia-Cli/llms.txt) and [llms-full.txt](https://spacecorps.github.io/Loopia-Cli/llms-full.txt).

---

## Configuration & Environment Variables

| Variable | Description | Default |
|:---|:---|:---|
| `LOOPIA_CONFIG_DIR` | Custom directory path for `config.yaml` | `~/.config/loopia` (or OS equivalent) |
| `LOOPIA_SECRET_STORE` | Force specific credential store: `keychain`, `libsecret`, `dpapi`, `plaintext` | Auto-detected |
| `LOOPIA_ALLOW_PLAINTEXT_STORE` | Set to `1` to allow a chmod 0600 file store on headless Linux without DBus | `0` |
| `LOOPIA_API_ENDPOINT` | Override the XML-RPC endpoint URL (useful for mock testing) | `https://api.loopia.se/RPCSERV` |
| `LOOPIA_ACCOUNT` | Account to use when `-a` is not given | The stored default account |
| `LOOPIA_API_USERNAME` | LoopiaAPI username, used when no stored account applies | None |
| `LOOPIA_API_PASSWORD` | LoopiaAPI password, used when no stored account applies | None |
| `LOOPIA_CUSTOMER_NUMBER` | Default reseller customer number | None |

---

## More SpaceCorps tools

| Tool | What it does |
|:---|:---|
| [Cloudflare CLI](https://github.com/SpaceCorps/Cloudflare-Cli) | DNS, zones, page rules and cache purge on the Cloudflare v4 API. |
| [Spaceship CLI](https://github.com/SpaceCorps/Spaceship-Cli) | Domains, DNS and hosting at the Spaceship registrar. |
| [Namecheap CLI](https://github.com/SpaceCorps/namecheap-cli) | Domain availability, DNS management and account administration. |
| [Sliplane CLI](https://github.com/SpaceCorps/Sliplane-Cli) | Deploy and manage services on Sliplane cloud hosting. |

See [all SpaceCorps repositories](https://github.com/SpaceCorps). Built by [SpaceCorps](https://spacecorps.tech), the team behind the [Space3d](https://github.com/SpaceCorps/Space3d) game engine and the space MMO [SpaceCorps 2027](https://play.spacecorps.tech/).

---

## Contributing & License

Contributions are welcome! Please submit issues and pull requests to [SpaceCorps/Loopia-Cli](https://github.com/SpaceCorps/Loopia-Cli).

Licensed under the [MIT License](LICENSE).
