---
sidebar_position: 6
title: Development guide
---

# Development guide

How to set up a local environment, run tests and linters across every repository, regenerate shared golden vectors, and verify changes before pushing. For how the seven repositories fit together and their cross-repo coupling points, see [Repositories and architecture](./repositories.md).

## 1. Local toolchains

Every repository pins its runtime versions in `.tool-versions` (compatible with `mise` and `asdf`):

| Tool | Version | Used by |
| --- | --- | --- |
| Go | `1.25.10` | `earth-network-chain`, `earth-network-deploy` (`edge/`), golden vector generators |
| Node.js | `22` | `erth-network-app`, `earth-network-docs` |
| Python | `3.11` | `earth-network-backend`, `earth-network-deploy` (`bin/`) |
| Java | `temurin-17` | `earth-network-mobile` (Android) |
| Xcode / Swift | Xcode 16+ / Swift 5.9+ | `earth-network-mobile` (iOS) |
| Noir / Barretenberg | `nargo` + `bb v5.0.0-final` | Optional — only needed when editing ZK circuits or regenerating proof fixtures |

> Keep `bb` at **`v5.0.0-final`** to stay in lockstep with `earth-network-chain/third_party/barretenberg-go`, `noir_android`, and `Swoirenberg`.

## 2. Day-to-day commands by repository

### `earth-network-chain`

```bash
# Build and install earthd
make install

# Vet and run unit tests (fast module-scoped run or full suite)
go vet ./...
go test -mod=readonly -count=1 ./x/dex/...
make test-unit

# Regenerate protobuf Go code after editing proto/
make proto-gen
```

### `earth-network-mobile`

**Android** (from `android/`):

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

**iOS** (from `ios/`):

```bash
# Headless domain checks and XCTest suite (privacy, DEX, wallet flows)
(cd EarthCore && swift run corecheck && swift test)

# Typecheck SwiftUI against the iOS SDK without needing a simulator runtime
(cd EarthUI && ./Scripts/build-ios.sh)

# Prover witness / circuit layout checks
(cd ProverGateCore && swift run corecheck)
```

### `earth-network-backend`

```bash
python3.11 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt

# Lint, syntax-check scripts, and run pytest (needs no running chain)
.venv/bin/ruff check .
.venv/bin/pytest -q

# Run locally (copy example.env -> .env; set GAS_ENABLED=false if no hot wallet)
.venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000
```

When changing runtime dependencies in `requirements.txt`, regenerate the hashed lockfile (`requirements.lock`) with `bin/lock-requirements.py` rather than editing it by hand.

### `erth-network-app` *(local checkout: `earth-network-app`)*

```bash
npm ci
npm run lint    # ESLint (React + hooks + scripts)
npm run check   # Read-only chain checks + 824 DEX golden vectors
npm run build   # Production bundle -> build/

# Local dev server against mainnet endpoints
EARTH_LCD=https://lcd.erth.network \
EARTH_RPC=https://rpc.erth.network \
EARTH_API=https://api.erth.network \
npm run dev
```

### `earth-network-deploy`

```bash
# Public RPC/LCD filter tests and chain conformance checks
(cd edge && go vet ./... && go test -mod=readonly ./...)
edge/conformance/fetch-chain.sh
(cd edge/conformance && go vet ./... && go test -mod=readonly ./...)

# Node container entrypoint tests and operator script syntax checks
node/entrypoint_test.sh
bash -n bin/*.sh && python3 -m py_compile bin/*.py
```

### `earth-network-docs`

```bash
npm ci
npm start       # Live reload on http://localhost:3000
npm run build   # Fails on any broken internal link (onBrokenLinks: "throw")
```

### `earth-tmkms`

```bash
bash -n run-signer.sh new-secrets.sh
```

`tmkms.toml` uses relative paths (`state/`, `secrets/`) and `run-signer.sh` switches into the repo directory before starting `tmkms`, so no machine-specific paths are needed.

## 3. Regenerating cross-client golden vectors

Mobile (`Kotlin` and `Swift`) and the web app (`JS`) test their math and privacy encodings against JSON fixtures generated directly from committed `earth-network-chain` Go code. Nothing in the chain checkout is modified when generating vectors.

Run these whenever `x/dex/keeper/amm.go`, `x/privacy`, or `x/stake` changes:

```bash
# Mobile (writes identical fixtures to Android and iOS test resources)
cd earth-network-mobile
./tools/privacyvectors/gen.sh /path/to/earth-network-chain

# Web app (writes scripts/fixtures/dex-swaps.json)
cd earth-network-app
./scripts/gen-dex-vectors.sh /path/to/earth-network-chain
```

Then run each repo's test suite (`SwapMathTest`, `DexTests`, and `npm run check:dex`) and commit the updated fixtures.

## 4. CI and release triggers

Every repository runs automated checks on pull requests and pushes to its default branch:

| Repository | Automated PR / push CI | Release / deploy trigger |
| --- | --- | --- |
| `earth-network-chain` | `test.yml` (Go vet, unit tests, checks) | Semver tag (`vX.Y.Z`) builds release binaries & container image |
| `earth-network-mobile` | `test.yml` (Android unit tests + debug APK; iOS `EarthCore`, `EarthUI`, `ProverGateCore`) | Store builds / TestFlight uploaded manually |
| `earth-network-backend` | `test.yml` (`ruff`, script syntax, `pytest`) | Semver tag (`vX.Y.Z`) builds & pushes GHCR image |
| `erth-network-app` | `check.yml` (`lint`, `check`, `build`) | Semver tag (`vX.Y.Z`) builds & pushes GHCR image |
| `earth-network-deploy` | `edge.yml`, `node.yml`, `scripts.yml` | Manual/dispatched image builds pinned by digest |
| `earth-network-docs` | `docs.yml` (`npm run build` on PRs) | Push to `main` deploys to Cloudflare Pages (`docs.erth.network`) |
