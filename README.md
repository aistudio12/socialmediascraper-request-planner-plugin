# SocialMediaScraper request planner

Website: https://socialmediascraper.org/

One Claude Code instruction skill turns a public social-data research question
into a validated JSON request preview. It does not retrieve paid source data.
The plugin contains instructions and metadata, with no scripts or hooks.

## Prerequisites and installation

Configure the separate local MCP adapter as `socialmediascraper` in a compatible
host. Python 3.11+, Git and uv are required. Use this immutable source, which
was exercised with real MCP stdio before submission; no published npm/PyPI
package is assumed:

```json
{
  "mcpServers": {
    "socialmediascraper": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/aistudio12/socialmediascraper-mcp@724ae6103d7f12b5212e3e60ad5399f2b64fd36e", "socialmediascraper-mcp"],
      "env": {
        "SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS": "false",
        "SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD": "0"
      }
    }
  }
}
```

Install the plugin from a local checkout with `claude --plugin-dir /absolute/path/to/this/plugin`.
The included marketplace manifest also describes the single local plugin;
registry acceptance is not claimed by this source tree.

Ask for a YouTube transcript **request plan**, supplying a public URL such as
`https://www.youtube.com/watch?v=jfKfPfyJRdk`. The skill searches operations,
inspects the exact schema and previews a request. This example is not proof
that a transcript exists. A missing URL should produce a request for the URL;
an unsupported private-account or posting task should stop without execution.

## Boundaries

The three tools need no API key. Package installation needs network access;
planning reads a bundled snapshot (197 operations, version 2026-11-23.2).
Prices and availability may change. The source API requires prepaid credits
for live retrieval; each page may be billable. The skill ends before execution.
Local process budgets reset on restart and are not account-wide limits.

The local four-tool adapter is separate from the hosted six-tool OAuth MCP.
No paid-provider retrieval, named-client chat behavior, safety certification or
marketplace approval is implied. Review host tool permissions independently.

See [docs/PRD.md](docs/PRD.md) for scope and acceptance criteria. MIT applies to
this instruction plugin; it does not grant free access to the hosted data API.

Support: https://github.com/aistudio12/socialmediascraper-mcp/issues
Privacy: https://socialmediascraper.org/privacy/
Terms: https://socialmediascraper.org/terms/

## Validation

The Tons of Skills marketplace validator (schema 4.1.0) accepted the eight-field
skill and seven required sections without errors or warnings; its static rubric
reported 98/100. Claude Code CLI native plugin and marketplace manifest checks
also passed. These are schema/static checks, not an LLM behavioral evaluation or
marketplace approval. The recorded preview fixture comes from a real earlier
local protocol call, and no paid data was requested.
