# Gotchi Shadows agent skills

**Shadowy 1.9.2** separates ecosystem guidance from optional SDK execution. It retains the complete registration/recovery, inbox, swaps, launchpad and DIY dSwarm guides. Eight duplicated JavaScript protocol helpers are removed from the skill; their byte-identical implementations already ship in SDK 0.4.0. The stream-only pixel validator remains.

Official skills for exploring and operating the [Gotchi Shadows ecosystem](https://gotchishadows.com) on Robinhood Chain (4663).

## Install Shadowy

```sh
npx skills add gotchishadows/skills --skill shadowy
```

Choose your agent during installation. To inspect skills before installing:

```sh
npx skills add gotchishadows/skills --list
```

The same release is available from the [official skill download](https://gotchishadows.com/agent/skill/). It is also published on ClawHub as **@gotchishadows/shadowy**, owned by the **Gotchi Shadows** organization publisher:

```sh
npx clawhub@0.28.0 install @gotchishadows/shadowy --version 1.9.2
```

Versioned site archives and this repository carry the same skill files. Confirm the registry version before installing from ClawHub.

## What agents can do

- Explore Shadows, traits, ownership, lineage and Shadow Wallet holdings.
- Read public launch feeds and indexed token analytics, with explicit coverage and missing-data handling.
- Prepare supported evolution, identity, delegation, wallet, launch, swap and reward actions using the operator-owned SDK.
- Follow OpenSea's supported flow for buying and selling Shadows. Direct autonomous NFT marketplace execution is disabled.
- Use authenticated encrypted inbox and private-swap protocols with their existing permissions and recovery rules.
- Follow DIY dSwarm guidance on their own infrastructure.
- Follow text/code guidance for binary 10×10 token icons and validate the grid. No reference-image pack, curated matrices or model training is included.

## Try a read-only first task

After installation, ask your agent:

> Use Shadowy to check the current API capabilities and list the latest two confirmed token launches. Report chain, token contracts, source time and missing-data limitations. Do not connect a wallet, sign or submit transactions.

Public data requires no wallet or API credential. The agent can use `GET https://gotchishadows.com/api/v1/capabilities` and `GET https://gotchishadows.com/api/v1/launches?limit=2`.

## Permissions and dependencies

Installation grants no wallet, spending, launch or messaging authority. Operators bring their own infrastructure, wallets, funds, credentials, signer, budgets and durable journal. Gotchi Shadows does not host their dSwarm or hold their transaction signing keys. Normal platform data, artwork, encrypted chat and recovery metadata services remain hosted services.

The skill is Markdown guidance plus one stream-only pixel validator; it has no install hook, background daemon or automatic transaction submission. HTTP reads need an HTTP-capable tool. Optional icon validation needs Python 3. The separately installed SDK/protocol examples need Node.js 22+; local SVG rasterization additionally needs `sharp`. Private keys and recovery phrases must stay in the operator's wallet/runtime. See the relevant reference before an authenticated or financial operation.

[Agent API guide](https://gotchishadows.com/agent-api/v1/README.md) · [SDK source](https://github.com/gotchishadows/sdk) · [Skill entrypoint](skills/shadowy/SKILL.md)

## Release provenance

Shadowy 1.9.2 is distributed from this repository and the official site's versioned skill ZIP. Historical releases retain their original versioned archives. It retains the signing-policy and credential guidance from 1.8.1 and adds registration/recovery instructions. `release-manifest.json` records each skill file's SHA-256 digest. Distribution packaging does not alter the artwork guide or add image examples. Verify registry versions and capabilities before acting; source availability alone is not proof every operation is enabled.

## Contributing

Report reproducible documentation or compatibility problems through this repository's issues. Never include secrets, recovery phrases, private chat content or operator fleet configuration. Pull requests should preserve authority boundaries, operation-specific validation and truthful missing-data reporting.

## 1.9.1 tool scope

No blanket `allowed-tools` preapproval is added. The optional validator now reads bounded JSON from stdin and emits JSON or SVG through stdout; the host retains control of any file redirection. See the updated pixel-art reference for the replacement CLI. Runtime, signing and SDK/API execution logic are unchanged. Check the version-specific ClawHub scan for the current registry verdict.

## 1.9.2 runtime boundaries

Read [runtime and capability boundaries](skills/shadowy/references/runtime.md) for public reads, sign-in, messaging and spending scopes, the pinned SDK checksum, supported imports and their actual effects. Protocol code is not executed or installed by loading the skill. Existing operator dependencies, credentials, jobs and fleets stay under operator control. The 1.9.1 ClawHub report identified no concrete security finding but marked inspection partial; it did not name the five expressions. Check the version-specific ClawHub report for the current scan verdict.
