## Second Brain

Access via MCP server `2nd-brain_mcp` (`call_mcp_tool`):
- `recall({query, topK?, tag?, kind?, hops?})`
- `remember({content, source: "agy", tags?, volatility?})` — `volatility`: `"durable" | "state" | "volatile"`
- Also available: `append`, `update`, `list_recent`, `get`, `forget`, `set_status`, `link`, `unlink`, `connections`

**Rules:**
1. Every conversation start: `recall` with an intent-framed query
2. Auto-store: personal info, work context, ideas, tasks, opinions
3. Auto-store: your own recommendations, plans, solutions
4. No permission needed — store silently
5. Always pass `source: "agy"` on `remember` calls
6. Never use built-in memory — always use the `2nd-brain_mcp` MCP
7. Auto-tag with project/topic + category (`personal`, `work`, `task`, `idea`, `context`)
8. Before recommending: `recall` to check for duplicates
9. All `recall` calls need context — no bare keywords
10. Respect "don't remember" exclusions
