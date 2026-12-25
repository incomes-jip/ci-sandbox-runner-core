# ci-sandbox-runner-core

Isolated container job dispatcher for CI workflows.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`ci-sandbox-core`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/ci-images.yml` (CI Images): Builds and publishes `ghcr.io/incomes-jip/ci-sandbox-runner-core:light` and `:browser`
- `.github/workflows/ci-exec.yml` (CI Exec): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
