# TinyFish

This power connects Kiro to the hosted TinyFish MCP server at `https://agent.tinyfish.ai/mcp`. It gives the agent three ways to work with the web: search it, read pages, and act on sites in a real browser.

## Sign-in

The first time a TinyFish tool runs, Kiro opens a browser to sign in to TinyFish (OAuth). Nothing else to configure. To use an API key instead, see https://docs.tinyfish.ai/mcp-integration.

## Which tool to use

| You need | Tool |
| --- | --- |
| Pages about a topic, news, or research papers | `search` |
| The content of URLs you already have (up to 10 per call) | `fetch_content` |
| Something done on a site: a form, a login, a multi-step flow, data that only shows after clicking | `run_web_automation` (or `run_web_automation_async`, then poll `get_run`) |

When reading a page is enough, use `fetch_content`. It is faster than a web agent run.

## Things to get right

- `search`: `include_domains` and `exclude_domains` are one comma-separated string. `page` starts at 0. `domain_type` is `web`, `news` or `research_paper`.
- `fetch_content`: one URL can fail while the others succeed. Read the `errors` array as well as `results`.
- `run_web_automation`: `COMPLETED` means the run finished, not that the goal was met. Ask for a `status` and `reason` field in the result and check them.

## Reference

- Tools: https://docs.tinyfish.ai/mcp-integration/tools
- Docs: https://docs.tinyfish.ai
