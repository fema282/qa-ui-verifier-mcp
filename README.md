# QA & UI Verifier MCP Server

Automated visual, responsive, and accessibility UI auditing server powered by Playwright and the Model Context Protocol (MCP).

## Features

- **Visual Inspection:** Captures full-page or viewport screenshots to detect layout shifts, overlapping elements, and rendering bugs.
- **Responsive Testing:** Validates UI behavior across desktop, tablet, and mobile viewports.
- **Accessibility Auditing:** Checks semantic structure, contrast issues, missing alt attributes, and ARIA compliance.

## Connection Setup

Add the following configuration to your MCP client (`claude_desktop_config.json`, `.cursor/mcp.json`, or VS Code MCP settings) using your MCPize API key:

```json
{
  "mcpServers": {
    "qa-ui-verifier": {
      "url": "[https://qa-ui-verifier.mcpize.run](https://qa-ui-verifier.mcpize.run)",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

## Available Tools

### `audit_ui` (update with your exact tool name)
Runs a comprehensive UI, responsive, and accessibility audit on a target URL.

**Parameters:**
- `url` *(string, required)*: Public URL of the web page to audit.
- `viewport` *(string, optional)*: Target screen preset (`desktop`, `tablet`, `mobile`).

## License

MIT
