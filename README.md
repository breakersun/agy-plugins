# agy-plugins

Personal collection of [Antigravity (AGY)](https://antigravity.google) plugins.

## Plugins

### `2nd-brain`

Bundles the Second Brain MCP server (`mcp-remote`) and always-on memory rules (`rules/AGENTS.md`). No credentials are stored in this repository — OAuth tokens are cached locally in `~/.mcp-auth/` on first use.

> If you self-host your own instance, edit `plugins/2nd-brain/mcp_config.json` to point at your MCP endpoint.

## Install on a New Machine

Clone the repository and symlink the plugin(s) into `~/.gemini/config/plugins/`:

```bash
git clone git@github.com:breakersun/agy-plugins.git ~/code/agy-plugins
mkdir -p ~/.gemini/config/plugins
ln -sfn ~/code/agy-plugins/plugins/2nd-brain ~/.gemini/config/plugins/2nd-brain
```

Verify:

```bash
agy plugin validate ~/.gemini/config/plugins/2nd-brain --strict
agy plugin list
```

Toggle anytime:

```bash
agy plugin disable 2nd-brain
agy plugin enable 2nd-brain
```
