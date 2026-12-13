# Quality Scorecard: sevDesk MCP Server

Generated 2026-12-14 00:25 IST by mcp-harness against a local mock API built from the vendor's OpenAPI spec (no vendor keys used).

**Readiness: 100.0/100**  |  Tests: **101/101 passed**  |  Tools: **22** ({'read': 15, 'write': 5, 'destructive': 2})  |  Annotation coverage: **100.0%**

| Metric | Value |
|---|---|
| Spec | sevdesk API 2.0.0 (openapi-3.0.0, 154 operations, sha256 `1eacc9aa53b4…`) |
| Avg tool definition size (est. tokens) | 216.4 |
| Largest tool definition (est. tokens) | 869 |
| All tool definitions (bytes) | 20839 |

## Score components
| Component | Points |
|---|---|
| tests_pass_rate (40) | 40.0 |
| annotation_coverage (15) | 15.0 |
| schema_compactness (15) | 15.0 |
| description_quality (10) | 10.0 |
| tool_count_in_10_25 (5) | 5 |
| packaging (15) | 15.0 |

## Tests by category
| Category | Passed | Failed |
|---|---|---|
| packaging | 14 | 0 |
| safety | 4 | 0 |
| schema | 24 | 0 |
| invoke | 44 | 0 |
| reliability | 8 | 0 |
| validation | 2 | 0 |
| auth | 2 | 0 |
| transport | 3 | 0 |

## All tests
| Result | Category | Test |
|---|---|---|
| PASS | packaging | pyproject.toml present |
| PASS | packaging | Dockerfile present |
| PASS | packaging | server.json present |
| PASS | packaging | .env.example present |
| PASS | packaging | README.md present |
| PASS | packaging | LICENSE present |
| PASS | packaging | mcpgen.lock.json present |
| PASS | packaging | server.json registry metadata valid |
| PASS | packaging | README has Claude Desktop snippet |
| PASS | packaging | README has Cursor snippet |
| PASS | packaging | README has Windsurf snippet |
| PASS | packaging | README has Docker snippet |
| PASS | packaging | Dockerfile runs non-root HTTP transport w/ healthcheck |
| PASS | packaging | .env.example lists all credential vars |
| PASS | safety | default mode exposes only read-only tools |
| PASS | safety | every default-mode tool has readOnlyHint=true |
| PASS | safety | ENABLE_WRITES exposes writes but not destructive |
| PASS | schema | all manifest tools listed in full mode |
| PASS | schema | tool names unique |
| PASS | schema | sevdesk_list_contacts: name/schema/annotations/description |
| PASS | schema | sevdesk_get_contact: name/schema/annotations/description |
| PASS | schema | sevdesk_get_next_customer_number: name/schema/annotations/description |
| PASS | schema | sevdesk_list_invoices: name/schema/annotations/description |
| PASS | schema | sevdesk_get_invoice: name/schema/annotations/description |
| PASS | schema | sevdesk_list_invoice_positions: name/schema/annotations/description |
| PASS | schema | sevdesk_list_orders: name/schema/annotations/description |
| PASS | schema | sevdesk_list_credit_notes: name/schema/annotations/description |
| PASS | schema | sevdesk_list_vouchers: name/schema/annotations/description |
| PASS | schema | sevdesk_get_voucher: name/schema/annotations/description |
| PASS | schema | sevdesk_list_bank_accounts: name/schema/annotations/description |
| PASS | schema | sevdesk_list_bank_transactions: name/schema/annotations/description |
| PASS | schema | sevdesk_get_bank_account_balance: name/schema/annotations/description |
| PASS | schema | sevdesk_list_products: name/schema/annotations/description |
| PASS | schema | sevdesk_get_product_stock: name/schema/annotations/description |
| PASS | schema | sevdesk_create_contact: name/schema/annotations/description |
| PASS | schema | sevdesk_create_product: name/schema/annotations/description |
| PASS | schema | sevdesk_create_invoice: name/schema/annotations/description |
| PASS | schema | sevdesk_send_invoice_email: name/schema/annotations/description |
| PASS | schema | sevdesk_create_invoice_reminder: name/schema/annotations/description |
| PASS | schema | sevdesk_cancel_invoice: name/schema/annotations/description |
| PASS | schema | sevdesk_delete_contact: name/schema/annotations/description |
| PASS | invoke | sevdesk_list_contacts (required args) -> GET /Contact |
| PASS | invoke | sevdesk_list_contacts (full args) -> GET /Contact |
| PASS | invoke | sevdesk_get_contact (required args) -> GET /Contact/{contactId} |
| PASS | invoke | sevdesk_get_contact (full args) -> GET /Contact/{contactId} |
| PASS | invoke | sevdesk_get_next_customer_number (required args) -> GET /Contact/Factory/getNextCustomerNumber |
| PASS | invoke | sevdesk_get_next_customer_number (full args) -> GET /Contact/Factory/getNextCustomerNumber |
| PASS | invoke | sevdesk_list_invoices (required args) -> GET /Invoice |
| PASS | invoke | sevdesk_list_invoices (full args) -> GET /Invoice |
| PASS | invoke | sevdesk_get_invoice (required args) -> GET /Invoice/{invoiceId} |
| PASS | invoke | sevdesk_get_invoice (full args) -> GET /Invoice/{invoiceId} |
| PASS | invoke | sevdesk_list_invoice_positions (required args) -> GET /Invoice/{invoiceId}/getPositions |
| PASS | invoke | sevdesk_list_invoice_positions (full args) -> GET /Invoice/{invoiceId}/getPositions |
| PASS | invoke | sevdesk_list_orders (required args) -> GET /Order |
| PASS | invoke | sevdesk_list_orders (full args) -> GET /Order |
| PASS | invoke | sevdesk_list_credit_notes (required args) -> GET /CreditNote |
| PASS | invoke | sevdesk_list_credit_notes (full args) -> GET /CreditNote |
| PASS | invoke | sevdesk_list_vouchers (required args) -> GET /Voucher |
| PASS | invoke | sevdesk_list_vouchers (full args) -> GET /Voucher |
| PASS | invoke | sevdesk_get_voucher (required args) -> GET /Voucher/{voucherId} |
| PASS | invoke | sevdesk_get_voucher (full args) -> GET /Voucher/{voucherId} |
| PASS | invoke | sevdesk_list_bank_accounts (required args) -> GET /CheckAccount |
| PASS | invoke | sevdesk_list_bank_accounts (full args) -> GET /CheckAccount |
| PASS | invoke | sevdesk_list_bank_transactions (required args) -> GET /CheckAccountTransaction |
| PASS | invoke | sevdesk_list_bank_transactions (full args) -> GET /CheckAccountTransaction |
| PASS | invoke | sevdesk_get_bank_account_balance (required args) -> GET /CheckAccount/{checkAccountId}/getBalanceAtDate |
| PASS | invoke | sevdesk_get_bank_account_balance (full args) -> GET /CheckAccount/{checkAccountId}/getBalanceAtDate |
| PASS | invoke | sevdesk_list_products (required args) -> GET /Part |
| PASS | invoke | sevdesk_list_products (full args) -> GET /Part |
| PASS | invoke | sevdesk_get_product_stock (required args) -> GET /Part/{partId}/getStock |
| PASS | invoke | sevdesk_get_product_stock (full args) -> GET /Part/{partId}/getStock |
| PASS | invoke | sevdesk_create_contact (required args) -> POST /Contact |
| PASS | invoke | sevdesk_create_contact (full args) -> POST /Contact |
| PASS | invoke | sevdesk_create_product (required args) -> POST /Part |
| PASS | invoke | sevdesk_create_product (full args) -> POST /Part |
| PASS | invoke | sevdesk_create_invoice (required args) -> POST /Invoice/Factory/saveInvoice |
| PASS | invoke | sevdesk_create_invoice (full args) -> POST /Invoice/Factory/saveInvoice |
| PASS | invoke | sevdesk_send_invoice_email (required args) -> POST /Invoice/{invoiceId}/sendViaEmail |
| PASS | invoke | sevdesk_send_invoice_email (full args) -> POST /Invoice/{invoiceId}/sendViaEmail |
| PASS | invoke | sevdesk_create_invoice_reminder (required args) -> POST /Invoice/Factory/createInvoiceReminder |
| PASS | invoke | sevdesk_create_invoice_reminder (full args) -> POST /Invoice/Factory/createInvoiceReminder |
| PASS | invoke | sevdesk_cancel_invoice (required args) -> POST /Invoice/{invoiceId}/cancelInvoice |
| PASS | invoke | sevdesk_cancel_invoice (full args) -> POST /Invoice/{invoiceId}/cancelInvoice |
| PASS | invoke | sevdesk_delete_contact (required args) -> DELETE /Contact/{contactId} |
| PASS | invoke | sevdesk_delete_contact (full args) -> DELETE /Contact/{contactId} |
| PASS | reliability | 429 then success: retried with Retry-After, succeeds |
| PASS | reliability | 503 x2 then success: exponential backoff recovers |
| PASS | reliability | persistent 500: structured upstream_error, retryable, bounded retries |
| PASS | reliability | persistent 429: structured rate_limited error with hint |
| PASS | reliability | 404: structured not_found error, no retry |
| PASS | reliability | non-idempotent write (sevdesk_create_contact) NOT retried on 5xx (no duplicate side effects) |
| PASS | reliability | non-idempotent write retried on 429 (request was rejected) |
| PASS | reliability | slow upstream: request timeout -> structured timeout error |
| PASS | validation | missing required args rejected locally (no upstream call) |
| PASS | validation | unknown args rejected (additionalProperties=false) |
| PASS | auth | bad credentials -> auth_error naming env vars, not retried |
| PASS | auth | missing credentials -> auth_missing before any upstream call |
| PASS | safety | write tool call refused in read-only mode (no upstream call) |
| PASS | transport | HTTP /healthz responds |
| PASS | transport | HTTP /mcp without bearer token -> 401 |
| PASS | transport | Streamable HTTP: initialize + tools/list + tools/call |
