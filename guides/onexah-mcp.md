# One Xahau via MCP

*The canonical guide lives in the agent skill repo as
[ONEXAH.md](https://github.com/terramike/xahau-agent-skill/blob/main/ONEXAH.md);
this page is the book edition. Verified live on 2026-12-19.*

[One Xahau](https://onexah.io) is the hook-powered DeFi ecosystem on
Xahau — AMM pools, lending, perpetuals, the Protocol X DAO, the
Vortex pool, Odin's Eye raven staking. Its MCP server at
`https://onexah.io/mcp` lets an AI agent read the whole protocol and
**draft** any action on it, under the same doctrine as the Xahau
Agent Skill: the agent can never sign, send, or move anything. Every
draft comes back as a Xaman sign link for the owner's phone tap.

## Connecting

OAuth 2.0 code flow with PKCE and dynamic client registration;
authorization server is onexah.io itself; resource
`https://onexah.io/mcp`. Scopes: `read` (state) and `trade`
(drafting). Per-wallet key links are also available under
Profile → AI on the site. Their own guide:
https://onexah.io/docs/ai-connect

Two verified gotchas: the server negotiates MCP protocol
**2025-03-26**, and Cloudflare bans the default Python-urllib user
agent — send a browser user agent.

## The catalog

47 tools: **17 read** (protocol state, pools, quotes, lending and
perps state, DAO, staking, recent activity, the liquidation board,
the linked wallet's positions, sign and transaction status) and
**30 draft** (swaps, liquidity, lending, perps, liquidation, DAO
actions, claims, Vortex, faucet, raven staking). The full annotated
catalog is in ONEXAH.md.

## Liquidations

Perps on One Xahau are pool-based: traders trade against the LP
pool. Maintenance margin is 10%, the trading fee is 1.00% of
notional per side, funding settles through the pool, and there is
no insurance fund — the pool is the backstop.

Liquidation is **permissionless**: anyone can liquidate an
underwater position, and the liquidator earns **up to 5.0% of
margin (sometimes zero — see ONEXAH.md)**; the rest goes to the
LP pool and the DAO.
Lending positions under a 1.0 health factor are liquidatable for
the pool's bonus. `onexah_liquidatable_positions` is the board;
`onexah_liquidate` is the draft.

## The watch and the cage

The reference deployment runs a 15-minute watch on the liquidation
board: silent while the board is empty, alerting only on a new
target — and pre-armed with exactly one draft tool,
`onexah_liquidate`, so the alert carries the ready sign link. The
operator's own wallet is never drafted against; it gets a warning
instead. The full pattern, and why the client-side allowlist is the
real boundary (a read-scope request was issued a read+trade grant),
is written up in ONEXAH.md and in the skill's wiki:
[The Liquidation Watch](https://github.com/terramike/xahau-agent-skill/wiki/The-Liquidation-Watch).
