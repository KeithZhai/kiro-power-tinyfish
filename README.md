# TinyFish power for Kiro

A [Kiro power](https://kiro.dev/docs/powers) in the [Agent Plugins](https://agent-plugins.org/) format. It adds the hosted TinyFish MCP server (`https://agent.tinyfish.ai/mcp`) with OAuth sign-in, plus a short guide that tells the agent when to search, when to fetch and when to run a web agent.

## Install

In Kiro, open the Powers panel, choose **Add Custom Power**, then **Import power from GitHub**, and give it this repository:

```
https://github.com/KeithZhai/kiro-power-tinyfish
```

The first TinyFish tool call opens a browser to sign in.

## Files

- `plugin.json`: the manifest (name, description, activation keywords)
- `mcp.json`: the TinyFish MCP server
- `dev.kiro/INSTRUCTIONS.md`: the guide Kiro gives the agent when the power activates

## Privacy and support

- Privacy policy: https://www.tinyfish.ai/privacy-policy
- Support: support@tinyfish.io, or open an issue at https://github.com/tinyfish-io/tinyfish-cookbook/issues
- Docs: https://docs.tinyfish.ai/mcp-integration
