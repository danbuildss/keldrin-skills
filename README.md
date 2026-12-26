<p align="center">
  <img src="docs/assets/hero.svg" alt="keldrin skills: one task each, install in one line. Agent skills for tokenized stocks on Base, built on keldrin's free API and MCP." width="100%">
</p>

<p align="center">
  <a href="https://usekeldrin.co">usekeldrin.co</a> ·
  <a href="https://usekeldrin.co/products">Products</a> ·
  <a href="https://usekeldrin.co/docs">Docs</a> ·
  <a href="https://usekeldrin.co/skill.md">Agent guide</a> ·
  <a href="https://github.com/danbuildss/Keldrin">Main repo</a>
</p>

<div align="center">

[![Skills](https://img.shields.io/badge/skills-3-0000FF?style=flat-square&labelColor=111111)](#skills)
[![Cost](https://img.shields.io/badge/cost-free-0000FF?style=flat-square&labelColor=111111)](#rules-every-skill-follows)
[![Format](https://img.shields.io/badge/format-agent--skills-0000FF?style=flat-square&labelColor=111111)](https://agentskills.io)
[![License](https://img.shields.io/badge/license-MIT-0000FF?style=flat-square&labelColor=111111)](LICENSE)

</div>

Installable agent skills for [keldrin](https://usekeldrin.co), the verified record for tokenized stocks on Base. Each skill is one task, built on keldrin's free API and MCP, with a real test run in `verify/`. Works with Claude Code and other agents that read skills.

<p align="center">
  <img src="docs/assets/skills.svg" alt="Three skills: tokenized-stock-check, dividend-watch and verify-nav. All free." width="100%">
</p>

## Skills

| Skill | What it does | Cost | Install |
|---|---|---|---|
| [`tokenized-stock-check`](skills/tokenized-stock-check/) | Runs keldrin's Asset Check on a tokenized stock by ticker or contract and reports every check that is not a pass, with evidence. Never a "safe to trade" verdict. | Free | `npx skills add danbuildss/keldrin-skills -s tokenized-stock-check` |
| [`dividend-watch`](skills/dividend-watch/) | Upcoming and recent dividends, splits and multiplier changes, with the SEC quote, the expected date and whether applied ones landed on time. | Free | `npx skills add danbuildss/keldrin-skills -s dividend-watch` |
| [`verify-nav`](skills/verify-nav/) | Re-reads keldrin's served NAV rounds from the Chainlink feed on Base with the published CLI and reports match or MISMATCH per round. | Free | `npx skills add danbuildss/keldrin-skills -s verify-nav` |

Planned: `stock-pair-adoption`.

## Starter kits

Templates for adding keldrin to a product in an afternoon: the check to run, when, copy-paste code, a ready-made card and a live example. Pages: [usekeldrin.co/kits](https://usekeldrin.co/kits)

| Kit | For | Folder |
|---|---|---|
| Launch Kit | Launchpads: a keldrin check in the launch preview when a token is paired with a tokenized stock | [`kits/launch`](kits/launch/) |
| Agent Kit | AI agents: MCP setup plus a "check before you act" rule | [`kits/agent`](kits/agent/) |

## Install

```bash
# List the skills in this repo
npx skills add danbuildss/keldrin-skills --list

# Install one (swap in any name from the table)
npx skills add danbuildss/keldrin-skills -s tokenized-stock-check

# Install for a specific agent
npx skills add danbuildss/keldrin-skills -s dividend-watch -a claude-code
```

Your agent picks the skill up in its next session. No account or key is needed: every skill uses keldrin's free endpoints.

Without the skills CLI: clone this repo and copy a skill's folder (for example `skills/dividend-watch/`) into your agent's skills directory, or just read its `SKILL.md`.

## Use keldrin directly

- REST: `https://usekeldrin.co/v1/...` (tickers work wherever a contract address goes, e.g. `/v1/assets/NVDA/check`)
- MCP: `claude mcp add --transport http keldrin https://usekeldrin.co/mcp`
- CLI: `npx keldrin verify-nav NVDAc`
- Agent guide: [usekeldrin.co/skill.md](https://usekeldrin.co/skill.md)
- All products: [usekeldrin.co/products](https://usekeldrin.co/products)

## Rules every skill follows

- Facts with provenance, not advice. "Unknown" is a valid answer; a skill never fills a gap from memory.
- Free endpoints only. No skill pays, or asks for a wallet, unless the user asks.
- Never send keys, seed phrases or personal data to keldrin.

## Licence

[MIT](LICENSE).
