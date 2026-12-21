# sevDesk MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shipofficial-sevdesk-mcp-b0032ffb/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shipofficial-sevdesk-mcp-b0032ffb)
[![shipofficial/sevdesk-mcp MCP server](https://glama.ai/mcp/servers/shipofficial/sevdesk-mcp/badges/score.svg)](https://glama.ai/mcp/servers/shipofficial/sevdesk-mcp)

> Unofficial demo server. Not affiliated with or endorsed by sevDesk GmbH.

Curated [Model Context Protocol](https://modelcontextprotocol.io) server for the sevDesk API: **22 task-level tools** (from 154 raw API operations), compact schemas, safety annotations on every tool, retries with backoff, and structured errors an agent can act on.

**Safe by default:** the server starts read-only. Set `SEVDESK_ENABLE_WRITES=1` to expose write tools, and additionally `SEVDESK_ENABLE_DESTRUCTIVE=1` for destructive ones.

## Tools
| Tool | Tier | What it does |
|---|---|---|
| `sevdesk_list_contacts` | read | List customers and suppliers |
| `sevdesk_get_contact` | read | Get one contact by id with name, category, addresses, customer number and payment defaults |
| `sevdesk_get_next_customer_number` | read | Get the next free customer number for creating a new contact. |
| `sevdesk_list_invoices` | read | List invoices filtered by status, invoice number, date range or contact id |
| `sevdesk_get_invoice` | read | Get one invoice by id with totals, status, dates, tax rule and contact. |
| `sevdesk_list_invoice_positions` | read | List the line items (positions) of one invoice with quantity, price, tax rate and name. |
| `sevdesk_list_orders` | read | List orders and offers filtered by status, order number, date range or contact id. |
| `sevdesk_list_credit_notes` | read | List credit notes filtered by status, number, date range or contact id. |
| `sevdesk_list_vouchers` | read | List bookkeeping vouchers (receipts), filtered by status, credit/debit, text, date range o |
| `sevdesk_get_voucher` | read | Get one bookkeeping voucher (receipt) by id with amounts, tax and supplier. |
| `sevdesk_list_bank_accounts` | read | List bank and cash accounts (check accounts) connected to sevDesk, with balances. |
| `sevdesk_list_bank_transactions` | read | List bank transactions filtered by bank account, booked status, date range, payee or credi |
| `sevdesk_get_bank_account_balance` | read | Get the balance of one bank account on a given date. |
| `sevdesk_list_products` | read | List products and services (parts), searchable by part number or name. |
| `sevdesk_get_product_stock` | read | Get the current stock quantity of one product by id. |
| `sevdesk_create_contact` | write | Create a customer or supplier |
| `sevdesk_create_product` | write | Create a product or service with name, part number, unit, tax rate and net or gross price |
| `sevdesk_create_invoice` | write | Create an invoice with line items for a contact |
| `sevdesk_send_invoice_email` | write | Email an invoice PDF to a recipient (also marks a draft as sent) |
| `sevdesk_create_invoice_reminder` | write | Create a dunning reminder (Mahnung) for an overdue invoice and raise its dunning level |
| `sevdesk_cancel_invoice` | destructive | Cancel an open invoice by issuing a cancellation invoice (Stornorechnung) |
| `sevdesk_delete_contact` | destructive | Permanently delete a contact |

## Install

### Claude Desktop
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "sevdesk-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/sevdesk-mcp",
        "sevdesk-mcp"
      ],
      "env": {
        "SEVDESK_API_TOKEN": "..."
      }
    }
  }
}
```

### Cursor
Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "sevdesk-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/sevdesk-mcp",
        "sevdesk-mcp"
      ],
      "env": {
        "SEVDESK_API_TOKEN": "..."
      }
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "sevdesk-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/sevdesk-mcp",
        "sevdesk-mcp"
      ],
      "env": {
        "SEVDESK_API_TOKEN": "..."
      }
    }
  }
}
```

### Remote (Streamable HTTP) / Docker
```bash
docker build -t sevdesk-mcp . && docker run -p 8000:8000 --env-file .env sevdesk-mcp
# MCP endpoint: http://localhost:8000/mcp   health: /healthz
```
Or locally: `sevdesk-mcp --transport http --port 8000`.

## Configuration
| Variable | Purpose |
|---|---|
| `SEVDESK_API_TOKEN` | apiKey credential |
| `SEVDESK_BASE_URL` | Override API base URL (default https://my.sevdesk.de/api/v1) |
| `SEVDESK_ENABLE_WRITES` | 1 = expose write tools (default 0: read-only) |
| `SEVDESK_ENABLE_DESTRUCTIVE` | 1 = also expose destructive tools (requires ENABLE_WRITES=1) |
| `SEVDESK_TIMEOUT_S` | Upstream request timeout seconds (default 30) |
| `SEVDESK_MAX_RETRIES` | Retries on 429/5xx with exponential backoff (default 3) |
| `SEVDESK_RATE_LIMIT_RPS` | Client-side rate limit (default off) |
| `SEVDESK_HTTP_BEARER_TOKEN` | HTTP mode: require this bearer token from MCP clients |
| `SEVDESK_CREDENTIAL_PASSTHROUGH` | HTTP mode: 1 = read upstream creds per request from X-Upstream-<ENV-NAME> headers |

## Reliability
- Exponential backoff with jitter on 429/5xx, honoring `Retry-After`; non-idempotent writes are only retried on 429.
- Request timeouts, optional client-side rate limit, response pruning (nulls removed, long lists capped, size limit).
- Errors are returned as JSON: `{"error": {"type", "message", "status", "hint", "retryable"}}`.

## Provenance
Generated by mcpgen 0.1.0 from spec `sevdesk API` v2.0.0 (sha256 `1eacc9aa53b4…`). See `QUALITY.md` for the latest test scorecard.

## Development and tests

```bash
pip install -e . pytest pyyaml
pytest -q tests                                   # smoke test
PYTHONPATH=. python harness/run.py --server-dir . --spec spec/openapi.yaml --out reports   # full mock-API harness + scorecard
```

The harness starts a local mock API generated from the pinned OpenAPI spec snapshot in `spec/`, drives this server over
stdio and Streamable HTTP, invokes every tool, and checks safety, schema and packaging rules. It uses no vendor keys.
`harness/`, `mcpgen/` and `monitor/specdiff.py` are the ShipOfficial toolchain (see https://github.com/shipofficial/mcpgen).
CI (`.github/workflows/ci.yml`) runs the same checks on Python 3.11-3.13.

## Glama listing

This server is listed on Glama: [shipofficial/sevdesk-mcp on Glama](https://glama.ai/mcp/servers/shipofficial/sevdesk-mcp). The listing shows the server's tools and its Glama quality score, and lets you test the server online with [MCP Inspector](https://glama.ai/mcp/inspector). The hosted remote endpoint is listed as a Glama connector: [dev.shipofficial/sevdesk](https://glama.ai/mcp/connectors/dev.shipofficial/sevdesk).

## Maintainer
Maintained by [ShipOfficial](https://shipofficial.dev) · repository: https://github.com/shipofficial/sevdesk-mcp · registry name: `dev.shipofficial/sevdesk` · hosted endpoint: `https://mcp.shipofficial.dev/sevdesk/mcp`

