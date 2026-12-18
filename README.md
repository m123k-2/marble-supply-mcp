# MARBLE.SUPPLY — Portuguese Stone

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-m123k-2-marble-supply-mcp-ac76c208/badge.svg)](https://www.tensorblock.co/mcp/servers/github-m123k-2-marble-supply-mcp-ac76c208)

[Open the catalogue](https://mcp.marble.supply/) · [Português](https://mcp.marble.supply/pt/) · [Suomi](https://mcp.marble.supply/fi/) · [Material data sheets](https://marble.supply/materials/)

Compare slab layouts, estimate net weight and prepare a cut list for a hotel wall, bathroom vanities or restaurant tables. Explore four Portuguese marbles and Lioz limestone. The public catalogue is available in 19 languages.

This repository contains connection instructions and configuration for a hosted MCP service. The server runs at MARBLE.SUPPLY. There is no local software package to install.

## Connect

Choose Streamable HTTP in your MCP client and enter **`https://mcp.marble.supply/mcp`**. No MARBLE.SUPPLY account, API key or authentication header is required. The endpoint accepts MCP requests over HTTP POST. For a browser, use the [interactive setup guide](https://mcp.marble.supply/).

### Codex

```sh
codex mcp add marble_supply --url https://mcp.marble.supply/mcp
```

### Claude Code

```sh
claude mcp add --scope local --transport http marble_supply https://mcp.marble.supply/mcp
```

Start a new session in that project after adding the server.

### Cursor and VS Code with Copilot

For Cursor, merge this entry into `.cursor/mcp.json`. For the VS Code Copilot harness, use the workspace-root `.mcp.json` and add `"type": "http"` to the server entry. Preserve your existing servers. The setup guide has separate copyable examples for [Cursor](https://mcp.marble.supply/#setup-3) and [VS Code](https://mcp.marble.supply/#setup-4).

```json
{
  "mcpServers": {
    "marble_supply": {
      "url": "https://mcp.marble.supply/mcp"
    }
  }
}
```

## Try the [Stone Project Planner](https://mcp.marble.supply/layout/)

> I need 24 round Estremoz Corrente tops, Ø800 mm and 20 mm thick. Each usable slab is 3200 × 1600 mm with a 4 mm cutting gap. Can reducing the diameter by up to 10 mm save a slab? Show both layouts and the remaining clearance.

With those inputs, Ø800 mm yields six tops per slab, or four slabs. At Ø797 mm, eight fit per slab and three slabs suffice. Four diameters plus three gaps take exactly 3200 mm. **There is no spare length.** Try 3199 mm of usable length to see the threshold change.

Open the study link or use the interactive view in a compatible MCP client. Select a layout, check the piece weights and export a CSV or print the study. These estimates compare repeated parts on user-specified usable slabs. Confirm usable dimensions, defects, vein direction and fabrication tolerances with the fabricator before cutting.

## More examples

- Compare Estremoz Corrente and Estremoz Cinzento for a hotel lobby. Link the data sheets and list any missing specifications.
- Estimate the net weight of 120 m² of Ruivina at 20 mm with an 8% allowance. Exclude packaging.
- Prepare a sample request for Pele de Tigre slabs. Give me the Portuguese link to review.

The weight example uses 129.6 m² and a published density of 2,720 kg/m³. The estimated stone weight is 7,050.24 kg before packing. Apply the allowance once.

## Ten read-only tools · v1.3.0

| Tool | Purpose |
| --- | --- |
| `optimize_stone_layout` | Compare cutting layouts, fit, unused area and a permitted design change. Open an editable study and export the selected cut list. |
| `plan_stone_project` | Build a piece schedule, calculate surface area and net weight, and open the project visualizer. |
| `search_marble` | Find stones by name, origin or description. Omit the query to list all five. |
| `get_material_specs` | Read a technical sheet and its source. Missing values remain unknown. |
| `compare_materials` | Compare selected stones using published properties. |
| `get_finishes` | Review published finishes. |
| `calculate_quantity` | Estimate area including a specified allowance. |
| `calculate_weight` | Calculate net stone weight from the stone, area, thickness and allowance. |
| `prepare_sample_request` | Return a sample form link for buyer review. |
| `prepare_quote_request` | Return a quote form link for buyer review. |

Keep contact information out of tool calls. The buyer enters it on the website, reviews the request and decides whether to send it. Confirm suitability, pricing, availability, packaging and delivery with the sales team. Images are illustrations.

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/supply.marble%2Fportuguese-stone/versions/1.3.0) · [Glama](https://glama.ai/mcp/connectors/supply.marble/portuguese-stone) · [Privacy](https://mcp.marble.supply/privacy/) · [Contact sales](https://marble.supply/#contact)
