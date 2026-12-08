# QA & UI Verifier MCP Server

Remote Model Context Protocol (MCP) server powered by headless Chromium and Playwright for automated live web page auditing, SEO metadata inspection, and runtime error detection.

## Features

- **Live HTTP & Render Verification:** Navigates target URLs in a real headless Chromium browser to verify HTTP status codes and page titles.
- **SEO & OpenGraph Auditing:** Checks for missing `metaDescription`, `ogTitle`, and `ogDescription` tags.
- **Runtime Diagnostics:** Captures JavaScript `consoleErrors` and `failedRequests` during page load.

## Connection Setup

Add the following configuration to your MCP client (`.mcp.json`, `claude_desktop_config.json`, or `.cursor/mcp.json`) and replace `YOUR_MCPIZE_API_KEY` with your key from [MCPize](https://mcpize.com):

```json
{
  "mcpServers": {
    "qa-ui-verifier": {
      "type": "http",
      "url": "[https://qa-ui-verifier.mcpize.run](https://qa-ui-verifier.mcpize.run)",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

## Available Tools

### `audit_live_page`

Audits a live web page in headless Chromium and returns HTTP status, SEO metadata, console errors, and failed network requests.

**Parameters:**
- `url` (`string`, required): Full public URL of the web page to audit (e.g., `https://www.example.com`).

**Example Output:**
```json
{
  "url": "[https://www.example.com](https://www.example.com)",
  "status": 200,
  "title": "Example Domain",
  "seo": {
    "metaDescription": "Missing",
    "ogTitle": "Missing",
    "ogDescription": "Missing"
  },
  "consoleErrors": [],
  "failedRequests": []
}
```

## Connection & Testing Notes

- **Transport:** `Streamable HTTP` (legacy `SSE` is not supported).
- **Protocol Version:** `2025-11-25` (default in Glama MCP Gateway) or `2025-03-26` (if connecting manually via MCP Inspector).
- **Authentication:** Sign in directly with **OAuth 2.1** in Glama, or pass a `Bearer` API key in the `Authorization` header.

> **Hosted Access & Examples:** You can get a free-tier API key, copy ready-to-use client configurations, and see sample tool payloads on the [QA & UI Verifier listing on MCPize](https://mcpize.com/mcp/qa-ui-verifier).

## Privacy & Data Handling

Requests are processed ephemerally in an isolated headless Chromium session solely to audit the requested public URL and return diagnostic JSON. No page contents, browsing history, or user credentials are stored, logged, or shared with third parties.

## License

MIT
