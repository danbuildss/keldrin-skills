# keldrin Agent Kit (for AI agents)

One rule for your agent: check a tokenized stock with keldrin before it acts. Live example: **[usekeldrin.co/kits/agent](https://usekeldrin.co/kits/agent)**

No key, no account. Facts with sources, never advice.

## 1. Connect keldrin

Claude Code:

```bash
claude mcp add --transport http keldrin https://usekeldrin.co/mcp
```

Cursor and other clients with remote MCP:

```json
{
  "mcpServers": {
    "keldrin": { "url": "https://usekeldrin.co/mcp" }
  }
}
```

Or install the skill: `npx skills add danbuildss/keldrin-skills -s tokenized-stock-check`

## 2. Give your agent the rule

Paste into your agent's instructions:

```
Before any action involving a tokenized stock (a buy, sell, swap, order,
transfer, loan or launch), call keldrin's check_asset for that token.

- If status is all_checks_passed: you may continue, and mention the check.
- If status is review_required: tell the user which checks need review,
  quoting keldrin's detail, and ask before continuing.
- If status is insufficient_information or verification_failed, or keldrin
  does not answer: stop. Tell the user why, and do not act.
- If keldrin says the token is not a tracked tokenized stock: say so. A token
  that uses a stock's name is not the issued token.

Keep the check result (status, checked_at, the checks) with your decision.
Never describe keldrin's result as "safe" or as advice: it reports facts.
```

## 3. Keep the proof

Store keldrin's `status`, `checked_at` and `checks` next to the agent's decision, so anyone can see why it acted or didn't, with keldrin's sources.

## Without MCP

```js
async function keldrinCheck(token) {
  const r = await fetch(`https://usekeldrin.co/v1/assets/${encodeURIComponent(token)}/check?client=your-agent`);
  if (r.status === 404 || r.status === 400) return { status: "not_tracked" };
  if (!r.ok) return { status: "unavailable" }; // never treat as a pass
  return (await r.json()).data;
}
```

Tool definition for function-calling agents:

```json
{
  "name": "keldrin_check_asset",
  "description": "Check a tokenized stock on Base with keldrin before acting on it. Returns status (all_checks_passed, review_required, insufficient_information, verification_failed) and every check with evidence. Facts, not advice.",
  "input_schema": {
    "type": "object",
    "properties": { "token": { "type": "string", "description": "Ticker like NVDAc, or the token contract" } },
    "required": ["token"]
  }
}
```

## What keldrin is not

- Never a trading signal, a "buy" or a "safe to trade" verdict.
- Not a price oracle.
- Not an endorsement of any token.

More: [Agents (MCP)](https://usekeldrin.co/agents) · [docs](https://usekeldrin.co/docs) · [talk to us](https://usekeldrin.co/contact)
