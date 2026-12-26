<div align="center"><img src="assets/logo.svg" alt="mcp-lock-action logo" width="120" height="120" /><h1>mcp-lock-action</h1><p><strong>Fail CI when your pinned MCP tool schemas drift.</strong></p><p><a href="https://github.com/marketplace/actions/mcp-lock-mcp-schema-drift-gate"><img src="https://img.shields.io/badge/GitHub%20Marketplace-mcp--lock--action-2ea44f?logo=github" alt="GitHub Marketplace: mcp-lock-action" /></a> <a href="https://github.com/omnilertlab/mcp-lock-action/releases"><img src="https://img.shields.io/github/v/release/omnilertlab/mcp-lock-action?color=2088FF" alt="Latest release" /></a> <a href="https://www.npmjs.com/package/@omnilertlab/mcp-lock"><img src="https://img.shields.io/npm/v/@omnilertlab/mcp-lock?color=CB3837&label=mcp-lock%20CLI" alt="mcp-lock CLI on npm" /></a> <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-MIT-8B5CF6.svg" alt="Licence: MIT" /></a></p><p><a href="https://github.com/omnilertlab/mcp-lock">mcp-lock CLI</a> · <a href="https://github.com/omnilertlab/mcp-doctor">mcp-doctor</a> · <a href="https://ledger.omnilert.tech">Trust Ledger</a> · <a href="SECURITY.md">Security</a> · <a href="https://github.com/omnilertlab/mcp-lock-action/issues">Issues</a></p></div>

MCP servers can change a tool's name, description or input schema in any
release, and your agents start using the new version without anyone reviewing
it. That's the "rug pull" risk for agent toolchains (and where tool-poisoning
hides). This Action runs [**mcp-lock**](https://github.com/omnilertlab/mcp-lock)
in CI: it compares the SHA-256 hashes pinned in your `mcp-lock.json` with the
current tool schemas and **fails the job on any unreviewed drift**, so a silent
change becomes a reviewed diff.

## Quick start

**1. Create the lockfile once, locally**, and commit it:

```bash
npx @omnilertlab/mcp-lock init     # reads .mcp.json / Cursor / VS Code / Claude configs
git add mcp-lock.json && git commit -m "Pin MCP tool schemas"
```

**2. Add the gate** to `.github/workflows/mcp-lock.yml`:

```yaml
name: MCP schema drift
on: [push, pull_request]

jobs:
  mcp-lock:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: omnilertlab/mcp-lock-action@v1
```

That's the whole integration. It runs
`npx @omnilertlab/mcp-lock@0.2.1 verify` against `mcp-lock.json` in your repo
root.

**3. When it fails**, review what changed, then accept it on purpose:

```bash
npx @omnilertlab/mcp-lock update <server>   # re-pin after review
```

## Example: stricter, live, on a schedule

```yaml
on:
  schedule:
    - cron: "0 6 * * *"   # catch drift even when nobody pushes
jobs:
  mcp-lock:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: omnilertlab/mcp-lock-action@v1
        with:
          lockfile: config/mcp-lock.json
          live: "true"     # probe servers directly (read-only: initialize + tools/list)
          strict: "true"   # fail on servers the Ledger hasn't indexed yet
```

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `lockfile` | `mcp-lock.json` | Path to the lockfile |
| `api` | `https://ledger-api.omnilert.tech` | Ledger API base URL |
| `live` | `false` | Re-probe servers live instead of comparing with the Ledger baseline |
| `strict` | `false` | Treat unindexed servers as failures |
| `version` | `0.2.1` | Exact `@omnilertlab/mcp-lock` version to run (semver pin enforced) |

Inputs are passed to the script through environment variables and validated
(`live`/`strict` must be `true`/`false`, `version` must be an exact semver), so
a crafted input can't inject shell commands.

## Pair it with mcp-doctor

mcp-lock tells you **when** a server's tools change.
[**mcp-doctor**](https://github.com/omnilertlab/mcp-doctor) tells you whether
the config is **safe to run at all**: leaked keys, whole-disk filesystem
access, shell servers, unpinned `npx -y`, tool-poisoning signals. It has its
own Action, so both gates can sit in the same job:

```yaml
      - uses: omnilertlab/mcp-doctor@v1
      - uses: omnilertlab/mcp-lock-action@v1
```

## Links

- CLI source and docs: https://github.com/omnilertlab/mcp-lock
- CLI on npm: https://www.npmjs.com/package/@omnilertlab/mcp-lock
- Directory & dossiers: https://ledger.omnilert.tech
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md)
- Support: hi@omnilert.tech

If this gate caught a drift for you, a ⭐ helps other agent builders find it.

MIT © OmniLertLab
