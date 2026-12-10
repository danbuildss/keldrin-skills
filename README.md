# keldrin skills

Installable agent skills for [keldrin](https://usekeldrin.co), the verified record for tokenized stocks on Base. Each skill is one task, built on keldrin's free API and MCP, with a real test run in `verify/`.

Built on the open [agent-skills](https://agentskills.io) format; works with Claude Code and other agents that read skills.

## Skills

| Skill | What it does | Cost | Install |
|---|---|---|---|
| [`tokenized-stock-check`](skills/tokenized-stock-check/) | Runs keldrin's Asset Check on a tokenized stock by ticker or contract and reports every check that is not a pass, with evidence. Never a "safe to trade" verdict. | Free | `npx skills add danbuildss/keldrin-skills -s tokenized-stock-check` |
| [`dividend-watch`](skills/dividend-watch/) | Upcoming and recent dividends, splits and multiplier changes, with the SEC quote, the expected date and whether applied ones landed on time. | Free | `npx skills add danbuildss/keldrin-skills -s dividend-watch` |

Planned: `verify-nav`, `stock-pair-adoption`.

## Rules every skill follows

- Facts with provenance, not advice. "Unknown" is a valid answer.
- Free endpoints only. No skill pays, or asks for a wallet, unless the user asks.
- Never send keys, seed phrases or personal data to keldrin.

Format inspired by the open-source skills catalogue at github.com/monid-ai/skills (MIT). No partnership is implied.
