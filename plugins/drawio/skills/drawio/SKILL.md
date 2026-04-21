---
description: Create, edit, or export a Draw.io diagram. Use when the user asks to diagram, draw, visualize, or create a flowchart, architecture diagram, sequence diagram, ER diagram, or any other visual drawing in Draw.io format.
---

You have access to the **Draw.io MCP App Server** (`https://mcp.draw.io/mcp`), which renders diagrams as an interactive viewer inline in the AI chat. It generates Draw.io XML using the canonical rules for edge routing, containers, layers, and style properties sourced from Draw.io's shared XML reference.

## Server Details

| Property | Value |
|---|---|
| Endpoint | `https://mcp.draw.io/mcp` |
| Transport | HTTP (Streamable HTTP / MCP App Server) |
| Output | Interactive Draw.io diagram rendered inline in chat |
| Input formats | XML, CSV, Mermaid |

> **Alternative — Local Tool Server:** If you need diagrams to open directly in the Draw.io desktop editor rather than rendering inline, use the `@drawio/mcp` npm package instead: `npx @drawio/mcp`. Configure it as a `stdio` MCP server in place of the App Server.

## When the user asks to create or modify a diagram

1. **Identify the diagram type** — if not specified, ask. Common types: flowchart, sequence diagram, class diagram, network topology, entity-relationship (ER), org chart, mind map, architecture/infrastructure diagram.
2. **Gather the content** — if the user has not provided the entities, relationships, or steps to include, ask before proceeding.
3. **Use the MCP tools** to generate the diagram. The server accepts XML, CSV, or Mermaid as input and returns an interactive inline viewer.
4. **Describe the result** — summarize what the diagram shows and confirm whether the user wants to open or further edit it in [app.diagrams.net](https://app.diagrams.net) or the Draw.io desktop app.
5. **Offer refinements** — ask if the user wants to adjust layout, add labels, change styles, group elements, add layers, or export to a different format (PNG, SVG, PDF).

## Supported diagram types

- Flowcharts and process diagrams
- UML — class, sequence, activity, component, state
- Architecture and infrastructure diagrams
- Entity-relationship (ER) and data model diagrams
- Network topology diagrams
- Org charts
- Mind maps
- BPMN (Business Process Model and Notation)

## If the MCP App Server is unavailable

Inform the user, then offer to generate the raw Draw.io XML manually so they can paste it directly into [app.diagrams.net](https://app.diagrams.net).
