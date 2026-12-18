# AIGapChecker MCP Server

[![AIGapChecker MCP connector](https://glama.ai/mcp/connectors/io.github.aigapchecker-ai/aigapchecker-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.aigapchecker-ai/aigapchecker-mcp)

Official documentation and client setup guide for the **AIGapChecker Remote MCP Server** (`https://aigapchecker.com/mcp`).

> **What is AIGapChecker?**
> AIGapChecker at [aigapchecker.com](https://aigapchecker.com) is an independent AI search visibility and citation gap checker that audits how **ChatGPT Web Search**, **Perplexity**, and **Google AI Overviews** recommend brands, reveals the exact competitor and third-party URLs AI cites, and builds a factual missing-page blueprint for your site — **not an AI text or plagiarism detector**.

- **Try a free live check (no signup, no credit card)**: [aigapchecker.com/ai-visibility-audit](https://aigapchecker.com/ai-visibility-audit)
- **Free `/llms.txt` generator & AI crawler check**: [aigapchecker.com/llms-txt-generator](https://aigapchecker.com/llms-txt-generator)
- **MCP Server documentation**: [aigapchecker.com/mcp](https://aigapchecker.com/mcp)
- **Pricing (USD)**: [aigapchecker.com/pricing](https://aigapchecker.com/pricing)

---

## Overview

AIGapChecker exposes a **Remote Streamable HTTP MCP server** so you can inspect AI citation gaps and verify content fixes directly inside **Claude Code**, **Codex**, **Cursor**, or **VS Code** without switching tabs.

| Property | Value |
|---|---|
| **Transport** | Remote Streamable HTTP (`https`) |
| **Endpoint** | `https://aigapchecker.com/mcp` |
| **Authentication** | Personal Bearer Token (`Authorization: Bearer agc_...`) |
| **Free / 7-Day Trial Access** | 3 read-only tools (`get_project_overview`, `get_prompt_results`, `get_citation_gaps`), no credit card required |
| **Paid Access (Starter $39/mo+)** | All 4 tools including rate-limited `trigger_live_recheck` (Starter: 10/hr, Pro: 30/hr, Agency: 60/hr) |

---

## Prerequisites

1. Run a free no-signup check at [https://aigapchecker.com](https://aigapchecker.com) or sign in to start a **7-day free Pro trial** (no credit card required; automatically reverts to Free after 7 days).
2. Open your signed-in workspace and issue a personal Bearer token (`agc_...`).
3. Store the token in your local environment or secret manager. **Never commit your `agc_` token to git.**

---

## Client Configuration Examples

### 1. Claude Code (`.mcp.json` or CLI)

Add to your project `.mcp.json` (or user config):

```json
{
  "mcpServers": {
    "aigapchecker": {
      "type": "http",
      "url": "https://aigapchecker.com/mcp",
      "headers": {
        "Authorization": "Bearer ${AIGAPCHECKER_TOKEN}"
      }
    }
  }
}
```

Or register via CLI:

```bash
claude mcp add --transport http aigapchecker https://aigapchecker.com/mcp \
  --header "Authorization: Bearer $AIGAPCHECKER_TOKEN"
```

### 2. Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "aigapchecker": {
      "url": "https://aigapchecker.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_AGC_TOKEN>"
      }
    }
  }
}
```

### 3. OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.aigapchecker]
url = "https://aigapchecker.com/mcp"
bearer_token_env_var = "AIGAPCHECKER_TOKEN"
```

Export the environment variable in your shell before launching Codex:

```bash
export AIGAPCHECKER_TOKEN="agc_your_token_here"
```

### 4. VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "aigapchecker": {
      "type": "http",
      "url": "https://aigapchecker.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:aigapcheckerToken}"
      }
    }
  },
  "inputs": [
    {
      "id": "aigapcheckerToken",
      "type": "promptString",
      "description": "AIGapChecker Personal Bearer Token (agc_...)",
      "password": true
    }
  ]
}
```

---

## Tool Reference (4 MCP Tools)

### 1. `get_project_overview`
- **Access**: Read-only (Signed-in Free, 7-day Pro Trial, and Paid plans)
- **Purpose**: List tracked sites or inspect the latest visibility verdicts and prompt totals for a specific project.
- **Example input**:
  ```json
  { "project_id": "site_42" }
  ```
- **Sample response excerpt**:
  ```json
  {
    "project": { "id": "site_42", "domain": "acmecloud.example" },
    "totals": { "prompts": 42, "scannedPrompts": 37 }
  }
  ```

### 2. `get_prompt_results`
- **Access**: Read-only (Signed-in Free, 7-day Pro Trial, and Paid plans)
- **Purpose**: Read the latest answers, mention verdicts, supporting sentences, and cited URLs across ChatGPT Web Search, Perplexity, and Google AI Overviews for a tracked prompt.
- **Example input**:
  ```json
  { "project_id": "site_42", "prompt_id": "q_07" }
  ```
- **Sample response excerpt**:
  ```json
  {
    "engines": [
      {
        "engine": "perplexity",
        "verdict": "absent",
        "answerExcerpt": "VaultMesh publishes a SOC 2 report."
      }
    ]
  }
  ```

### 3. `get_citation_gaps`
- **Access**: Read-only (Signed-in Free, 7-day Pro Trial, and Paid plans)
- **Purpose**: Identify the exact competitor pages and third-party sources cited when your domain was missing from AI recommendations.
- **Example input**:
  ```json
  { "project_id": "site_42", "prompt_id": "q_07" }
  ```
- **Sample response excerpt**:
  ```json
  {
    "missingSources": [
      {
        "url": "https://vaultmesh.example/security-compliance",
        "citedBy": ["perplexity"]
      }
    ]
  }
  ```

### 4. `trigger_live_recheck`
- **Access**: Metered write — Paid plans only (Starter `$39/mo`: 10/hr; Pro `$99/mo`: 30/hr; Agency `$249/mo`: 60/hr)
- **Purpose**: Queue a fresh live 3-engine check after you publish page or documentation fixes. Consumes 1 recheck from your monthly or top-up balance; read the finished output with `get_prompt_results`.
- **Example input**:
  ```json
  { "project_id": "site_42", "prompt_id": "q_07" }
  ```
- **Sample response excerpt**:
  ```json
  {
    "scan": {
      "id": "scan_08",
      "status": "queued",
      "projectId": "site_42",
      "promptId": "q_07"
    }
  }
  ```

---

## Starter Agent Prompt (Safe Read-Only Workflow)

Paste this prompt into Claude Code, Cursor, or Codex after connecting:

> Inspect my tracked projects on `https://aigapchecker.com/mcp` using `get_project_overview`. Ask which project to inspect, then call `get_citation_gaps` and `get_prompt_results` to summarize which competitor pages and third-party domains AI engines cite instead of my site. Draft factual documentation improvements grounded strictly in my existing repository facts. Do not run `trigger_live_recheck` until I approve and publish.

---

## Boundaries & Privacy

- **Not an AI text or plagiarism detector**: AIGapChecker measures AI search brand visibility and citation gaps.
- **No raw SERP resale**: The MCP server exposes structured citation verdicts and gap summaries, not raw upstream search feeds.
- **No ranking guarantees**: Snapshots reflect live unpersonalized web-search answers at check time.
- **Private reports stay private**: Individual `/report/*` pages and `/app/*` dashboards return `X-Robots-Tag: noindex, nofollow, noarchive`.

## Support

- Website: [https://aigapchecker.com](https://aigapchecker.com)
- Support & factual corrections: `support@aigapchecker.com`
- Repository scope: Documentation-only repository for the hosted remote MCP server.

## Glama MCP Listing

Browse AIGapChecker's tool definitions, quality score, and endpoint health on Glama, or test the remote server in your browser with [MCP Inspector](https://glama.ai/mcp/inspector):

- **Glama Connector**: [https://glama.ai/mcp/connectors/io.github.aigapchecker-ai/aigapchecker-mcp](https://glama.ai/mcp/connectors/io.github.aigapchecker-ai/aigapchecker-mcp)

## License

MIT
