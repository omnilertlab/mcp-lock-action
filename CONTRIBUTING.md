# Contributing to mcp-lock-action

Thanks for helping keep MCP tool-schema drift visible in CI.

This repo is only the GitHub Action wrapper (`action.yml`). The hashing,
probing and diff logic live in [mcp-lock](https://github.com/omnilertlab/mcp-lock);
bugs in what gets reported as drift usually belong there.

## Before you start

- Search existing issues first; open one before a larger change.
- Security issues go through [SECURITY.md](SECURITY.md), not public issues.
- Never include real API keys, tokens or private MCP configs. Use fake values.

## Changing the Action

- Keep inputs flowing through `env:` and validated before use. Never
  interpolate `${{ inputs.* }}` directly into the `run:` script.
- Keep the default `version` an exact semver pin of `@omnilertlab/mcp-lock`.
- Test your branch from another repo with
  `uses: <your-fork>/mcp-lock-action@<branch>` and include the run link in the PR.
- Update the README inputs table when an input changes.

One focused change per pull request, with what changed and why.
