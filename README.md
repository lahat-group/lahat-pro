# Lahat Pro — wardrobe skill, CLI and MCP server for AI agents

[Lahat Pro](https://pro.lahat.group/) designs and sells custom built-in wardrobes in Israel. This repository
lets an AI agent do it for a person: pick a ready design or build one, check it, get Lahat Pro's estimated
price (VAT included, with assembly, transport and measurement beside it) and a short link the person
opens to see the design and keep it in their own account. **No account and no key are needed for that.**

The price is an estimate; the final price is set after a measurement visit. Ordering always needs a person.

## The skill

`skills/lahat-pro/` is an [Agent Skills](https://agentskills.io) skill that teaches an agent the
`lahat-pro` CLI.

```bash
npx skills add lahat-group/lahat-pro            # any agent the skills CLI supports
```

Claude Code, as a plugin:

```bash
claude plugin marketplace add lahat-group/lahat-pro
claude plugin install lahat-pro@lahat-pro
```

## The CLI

[`@lahat-group/cli`](https://www.npmjs.com/package/@lahat-group/cli) — a thin HTTP client; every rule
and price comes from Lahat Pro's API.

```bash
npx @lahat-group/cli catalog designs                    # ready designs
npx @lahat-group/cli init --width 240 > wardrobe.json   # or: init --from <slug>
npx @lahat-group/cli validate wardrobe.json
npx @lahat-group/cli price wardrobe.json                # the estimate
npx @lahat-group/cli link wardrobe.json                 # the address to give the person
```

Designers and office staff sign in with `lahat-pro login` to save designs into their projects and
send quotes.

## Without the CLI

- MCP server (Streamable HTTP, no key): `https://pro.lahat.group/mcp` — listed in the
  [MCP Registry](https://registry.modelcontextprotocol.io) as `group.lahat.pro/lahat-pro` (`server.json`).
- REST API: [OpenAPI](https://pro.lahat.group/agents/openapi.json), docs at
  [pro.lahat.group/developers](https://pro.lahat.group/developers/).
- [llms.txt](https://pro.lahat.group/llms.txt) · [pricing](https://pro.lahat.group/pricing.md) ·
  [policies](https://pro.lahat.group/legal/policies.txt)

## About this repository

The files here are generated from Lahat Pro's own repository at each CLI release; changes made here
directly are overwritten. Questions: [office@lahat.group](mailto:office@lahat.group).

The skill and the CLI are MIT licensed (`LICENSE`). Lahat Pro's API, prices, catalog and brand are not
covered by that license.
