# Auto-K Agent Skills

Public agent skills for using Auto-K MCP.

Install the Auto-K MCP skill with the open Skills CLI:

```bash
npx skills add https://github.com/CaliLuke/autok-install --skill auto-k-mcp
```

Install non-interactively for all detected/supported agents:

```bash
npx skills add https://github.com/CaliLuke/autok-install --skill auto-k-mcp --agent '*' -y
```

Install for a specific agent:

```bash
npx skills add https://github.com/CaliLuke/autok-install --skill auto-k-mcp --agent claude-code -y
npx skills add https://github.com/CaliLuke/autok-install --skill auto-k-mcp --agent codex -y
npx skills add https://github.com/CaliLuke/autok-install --skill auto-k-mcp --agent gemini-cli -y
```

This repository does not install or authenticate the Auto-K MCP server. Users should first connect Auto-K MCP from the Auto-K product, then install this skill so their agent knows how to use the connected tools and prompts.
