# `jilimb0/.github` — Shared Community Health & Reusable CI/CD Workflows

Centralized GitHub defaults and Reusable Workflows for the `jilimb0` Personal Ecosystem.

## Included Reusable Workflows

- `.github/workflows/reusable-node-ci.yml` — `pnpm` + `lint` + `typecheck` + `test` + `build` + optional `dependency-cruiser` and `knip`
- `.github/workflows/reusable-python-ci.yml` — `uv` + `ruff` + `mypy` + `pytest`
- `.github/workflows/reusable-security.yml` — `gitleaks` secret scan + `pnpm audit --audit-level=high`

## Example Caller (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: jilimb0/.github/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: "22"
      run-depcruise: true
      run-knip: true

  security:
    uses: jilimb0/.github/.github/workflows/reusable-security.yml@main
```
