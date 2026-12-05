# Carbon Node UK — Remote MCP Server (`https://carbonnode.co.uk/mcp`)

Official public documentation, client configuration snippets, and `server.json` manifest for the **Carbon Node UK Remote MCP Server**.

> **What is Carbon Node UK?**
> Carbon Node Ltd (England & Wales No. `17191728`) provides a deterministic, 100% UK-hosted (Microsoft Azure `UK South` & `UK West`) greenhouse gas calculation engine backed by official **UK Government DESNZ/DEFRA Conversion Factors (2020–2026)** and **UK SIC 2007** spend multipliers.
>
> - **MCP Endpoint (API Key — Streamable HTTP):** `https://carbonnode.co.uk/mcp`
> - **MCP OAuth 2.1 Endpoint (Claude Connectors / ChatGPT / Copilot Studio):** `https://carbonnode.co.uk/mcp/oauth` *(RFC 9728 + RFC 8414 + RFC 7591 DCR + PKCE S256)*
> - **Documentation & Examples:** https://carbonnode.co.uk/Mcp-Server
> - **Traceable Factor Catalog:** https://carbonnode.co.uk/Catalog
> - **Free Manual Web GHG Calculator:** https://carbonnode.co.uk/Calculator
> - **API Keys & Plans:** https://carbonnode.co.uk/Subscription/Plans *(Remote MCP requires an active **Pro £99/mo** or **Enterprise** subscription)*

---

## Capabilities Exposed via MCP

### 8 Deterministic & AI-Assisted Tools
1. **`evaluate_uk_ghg_report`** — Runs the full 5-section UK GHG Protocol, UK SRS S2, SECR & Cabinet Office PPN 06/21 reporting engine (Dual Scope 2 Location vs REGO Market-based, auto-linked Scope 3 T&D/WTT, Outside-of-Scopes biogenic CO₂, ONS CPI-deflated UK SIC 2007 spend, 15-category Scope 3 matrix, SECR kWh reconciliation, intensity ratios, SBTi 1.5°C check, separated carbon credits, and deterministic Markdown + JSON + `.json` web import).
2. **`get_uk_report_presets`** — Returns curated UK DESNZ & UK SIC 2007 presets, Scope 2 `market_instrument` options (`rego-100`, `ppa-renewable`, `supplier-specific`, `uk-residual`, `onsite-solar`), PPN 06/21 core category IDs, and an optional demo template.
3. **`search_uk_factors`** — Searches UK DESNZ 2020–2026 factors by keyword, UK supplier hint, scope, or unit of measure (`uom`), returning permanent `carbonnode.co.uk/Catalog` URLs and biogenic companions.
4. **`convert_uk_units`** — Deterministic UK unit converter (`miles↔km`, UK imperial `gallons↔litres`, `therms/MWh/GJ/m3_gas↔kWh` using UK DESNZ natural gas gross CV `11.1148`, mass, area).
5. **`calculate_emission`** — Single activity calculation (`quantity × pinned UK DESNZ factor`) with `kg_co2e`, `t_co2e`, and catalog provenance.
6. **`calculate_batch`** — Batch calculation for 1–100 activity lines with Scope 1/2/3 rollups and per-line catalog URLs.
7. **`calculate_uk_sic_spend`** — Maps procurement descriptions or 2-digit UK SIC 2007 codes (110 UK DEFRA multipliers) with optional ONS CPI deflation to compute Scope 3 Category 1 `kg_co2e` & `t_co2e`.
8. **`smart_lookup_factor`** — Optional AI-assisted factor disambiguation when keyword search needs natural-language matching.

### 3 Read-Only Resources (0 Quota Cost)
- `carbonnode://guides/uk-reporting-standards`
- `carbonnode://guides/supported-units-and-tiers`
- `carbonnode://catalog/summary`

### 5 Workflow Prompts (0 Quota Cost)
- `generate-uk-ghg-disclosure-report`
- `audit-utility-or-fuel-invoice`
- `ppn-06-21-carbon-reduction-plan`
- `screen-trial-balance-spend`
- `compare-transport-or-procurement-options`

---

## Quickstart Client Configurations

Replace `YOUR_CARBONNODE_API_KEY` with your active **Pro** or **Enterprise** key from https://carbonnode.co.uk/Dashboard/ApiKeys.

### Google Antigravity (`mcp_config.json`)
See [`examples/antigravity.mcp_config.json`](./examples/antigravity.mcp_config.json):
```json
{
  "mcpServers": {
    "carbonnode-uk": {
      "serverUrl": "https://carbonnode.co.uk/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CARBONNODE_API_KEY"
      }
    }
  }
}
```

### Cursor / VS Code Copilot / Windsurf (`mcp.json`)
See [`examples/cursor-vscode.mcp.json`](./examples/cursor-vscode.mcp.json):
```json
{
  "servers": {
    "carbonnode-uk": {
      "type": "http",
      "url": "https://carbonnode.co.uk/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CARBONNODE_API_KEY"
      }
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add --transport http carbonnode-uk https://carbonnode.co.uk/mcp \
  --header "Authorization: Bearer YOUR_CARBONNODE_API_KEY"
```

### Claude Desktop (`claude_desktop_config.json`)
See [`examples/claude-desktop.json`](./examples/claude-desktop.json):
```json
{
  "mcpServers": {
    "carbonnode-uk": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://carbonnode.co.uk/mcp",
        "--header", "Authorization:Bearer YOUR_CARBONNODE_API_KEY"
      ]
    }
  }
}
```

### Microsoft Copilot Studio / n8n / LangGraph
Point your Streamable HTTP MCP connector to `https://carbonnode.co.uk/mcp` with either `Authorization: Bearer YOUR_CARBONNODE_API_KEY` or `Ocp-Apim-Subscription-Key: YOUR_CARBONNODE_API_KEY`.

---

## Licence & Attribution
- Documentation & configuration snippets in this repository are licensed under the [MIT License](./LICENSE).
- Contains UK public sector information (DESNZ / Defra GHG Conversion Factors) licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
