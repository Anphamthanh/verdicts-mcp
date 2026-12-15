# Verdicts MCP: domain risk, email auth audit, PDF to text, page reader

Remote MCP server for AI agents. Pay per call in USDC on Base via [x402](https://x402.org). No signup, no API key.

**MCP endpoint (streamable HTTP):** `https://ai-gigs-api.anpham.dev/mcp`
**REST + OpenAPI:** `https://ai-gigs-api.anpham.dev/openapi.json`

| Tool | Price | What you get |
|---|---|---|
| `domain_risk` | $0.01 | Is this domain safe to pay or log in to? Registration age, brand lookalikes (homoglyphs, punycode), risky TLD, DNS, HTTPS, email spoofability. Verdict: low_risk / caution / high_risk with reasons |
| `email_auth_audit` | $0.01 | SPF, DKIM, DMARC, MX, MTA-STS, TLS-RPT, BIMI with pass/warn/fail and the exact DNS records to fix |
| `pdf_to_text` | $0.02 | PDF URL to text per page (up to 60 pages), metadata, scanned-PDF detection |
| `read_page` | $0.005 | Final URL, redirect chain, status, title, description, OpenGraph, canonical, feeds, headings, readable text |

Failed calls (bad input, unreachable PDF) are never charged: the server only settles successful results.

## Use

Any x402-capable MCP client works (for example `@x402/mcp` with `createx402MCPClient`, or `npx agentcash`).
Payment requirements arrive in the tool result; the client signs a USDC transfer authorization and retries with it in `_meta`.

```json
{ "mcpServers": { "verdicts": { "type": "http", "url": "https://ai-gigs-api.anpham.dev/mcp" } } }
```
