# mcp-lock — MCP schema drift gate

[![MCP Trust Ledger](https://ledger-api.omnilert.tech/v1/badge/omnilertlab-compliance-api.svg)](https://ledger.omnilert.tech/server/omnilertlab-compliance-api)

Fail CI when a pinned MCP server's tool schemas drift from your `mcp-lock.json`.
Powered by the [OmniLertLab MCP Trust Ledger](https://ledger.omnilert.tech) — a public
registry that pins SHA-256 hashes of MCP tool schemas and grades servers for protocol
conformance and auth posture.

## Usage

```yaml
- uses: omnilertlab/mcp-lock-action@v1
```

That is the whole integration. It runs
`npx @omnilertlab/mcp-lock@0.2.1 verify` against `mcp-lock.json` in your repo root
and fails the job on any unreviewed drift.

Create the lockfile once, locally:

```bash
npx @omnilertlab/mcp-lock init
```

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `lockfile` | `mcp-lock.json` | Path to the lockfile |
| `api` | `https://ledger-api.omnilert.tech` | Ledger API base URL |
| `live` | `false` | Re-probe servers live instead of comparing with the Ledger baseline |
| `strict` | `false` | Treat unindexed servers as failures |
| `version` | `0.2.1` | `@omnilertlab/mcp-lock` version to run |

## Why

MCP servers can change tool names, descriptions, and input schemas silently — the
"rug pull" risk for agent toolchains. Pinning exact hashes in a lockfile and verifying
in CI turns silent drift into a reviewed diff.

- Directory & dossiers: https://ledger.omnilert.tech
- CLI: https://www.npmjs.com/package/@omnilertlab/mcp-lock
- Support: hi@omnilert.tech

MIT © OmniLertLab
