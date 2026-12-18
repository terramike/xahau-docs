# The Known-Hooks Registry

A public list of Xahau Hooks we have identified on the ledger, each
with an honest evidence class. This page is the human-readable face
of the registry that ships in the
[xahau-hooks-skill](https://github.com/terramike/xahau-hooks-skill);
a machine-readable JSON edition is on the roadmap.

## Evidence classes

- **VERIFIED-SOURCE** — we hold the source, compiled it ourselves,
  and the resulting hash matches the hook on the ledger. The
  strongest claim we make.
- **OBSERVED** — the hash was read from the ledger (account and
  ledger index recorded in the skill). We have not read its source;
  no claim about its internals beyond what its HookDefinition and
  parameters show.
- **UNKNOWN** — anything not in this list. Absence means
  "unverified", never "unsafe" — and presence means only what the
  class says.

## Entries

- **MinPay — minimum-payment filter (hooks lab H0)** (`lab-minpay`) — VERIFIED-SOURCE  
  HookHash: `166F9046536385B625C4CEE072984384019420657A7DFEC0040D4BAAFD80928D`
- **CronPoke — Cron trigger proof (hooks lab H1)** (`lab-cronpoke`) — VERIFIED-SOURCE  
  HookHash: `42774ACF8F4D35625D9910BFC7F812434E020633E6913E0814EF1D66BE9322F9`
- **AutoClaim — fail-closed reward auto-claim (hooks lab H1)** (`lab-autoclaim`) — VERIFIED-SOURCE  
  HookHash: `C37F46E60A3F5D7924E76AC41F8AFA7B65128D71D9459AD5B4E942C2D6638BE4`
- **BA-cron — Balance Reward auto-claim (Cbot Labs)** (`cbot-ba-cron`) — OBSERVED  
  HookHash: `1C199BB015C5A6A7F6E477F1D4CE10731179F660F67C277BDE6A0A1CD89D66ED`
- **Odin's Eye Raven — account guard (Cbot Labs)** (`odinseye-raven`) — OBSERVED  
  HookHash: `41BDD78F681E9570ABC5247B5701443165C5695A59EDF2945112F60E49F0B454`
- **One Xahau AMM pool hook — original build** (`onexah-amm-v1`) — OBSERVED  
  HookHash: `834741D6864C005D03AA82CCA6ECABA133B9016688E71A02E4A443707367A0E3`
- **One Xahau AMM pool hook — security-patched build** (`onexah-amm-v2`) — OBSERVED  
  HookHash: `9513A84D9D3F5EF3276E9BEDC3E0EB112600F4AC7517FAFCAFFA8A989FB29D3A`
- **One Xahau escape-hatch hook** (`onexah-escape-hatch`) — OBSERVED  
  HookHash: `9412F4761288A46A9FE963E8BD9B459F267B2629217FAAFCFFA71C3EB7717828`

## Check an account yourself

```
xahau-hooks inspect <account> [--network xahau-testnet]
xahau-hooks verify <account>
xahau-hooks explain <account|hash>
```

## Submissions

Built a hook and want it listed? Open an issue or PR in the
hooks-skill repo with the HookHash, the account(s) it is installed
on, and — for VERIFIED-SOURCE — the public source that compiles to
it. We re-derive every hash ourselves before listing.
