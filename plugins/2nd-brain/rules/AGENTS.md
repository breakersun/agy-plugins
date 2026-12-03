## Second Brain

Access via MCP server `2nd-brain_mcp` (`call_mcp_tool`): `remember`, `recall`, `list_recent`, `update`, `forget` (also `append`, `get`, `set_status`, `link`, `unlink`, `connections`).

**Rules:**
1. Every conversation start: `recall` with an intent-framed query
2. Auto-store: personal info, work context, ideas, tasks, opinions
3. Auto-store: your own recommendations, plans, solutions
4. No permission needed — store silently
5. Never use built-in memory — always use the `2nd-brain` MCP
6. Auto-tag with project/topic + category (`personal`, `work`, `task`, `idea`, `context`)
7. Before recommending: `recall` to check for duplicates
8. All `recall` calls need context — no bare keywords
9. Respect "don't remember" exclusions
