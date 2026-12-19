# Xahau Agent Skill

**Propose-only agent access to Xahau.** An AI agent prepares
payments, Balance Reward claims (XAH and IOU), Remits, URIToken
operations and PWA publishes as Xaman payloads; the human signs
with a phone tap. The skill never receives or stores wallet seeds,
never trades on a DEX, and never installs Hooks.

- Repo: https://github.com/terramike/xahau-agent-skill
- Current release: v0.3.3
- Proven on mainnet: a clean end-to-end payment through Xaman —
  propose → payload → phone tap → validated `tesSUCCESS`
  (tx `9BB40E4FB19A01CC01089671224506E875582B3DF6B586147B4612B5538C00CF`).
- Safety: bring-your-own Xaman app credentials; policy limits per
  transaction and per day; destination allowlist; dry-run proposal
  envelopes before any payload is created.

New in v0.3.0: IOU reward claims, a known-asset registry (incl.
EURGH), price-oracle reads, and PWALoader publishes. v0.3.1 added
the ecosystem cross-links and `llms.txt`. v0.3.2 added the
[One Xahau via MCP guide](https://github.com/terramike/xahau-agent-skill/blob/main/ONEXAH.md)
— the DeFi companion surface, its 47-tool catalog, and liquidation
economics. v0.3.3 added the behavioral eval pack, `llms-full.txt`,
the `skill.json` manifest, `SECURITY.md`, and the changelog.
