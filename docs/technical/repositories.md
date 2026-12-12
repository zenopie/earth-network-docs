---
sidebar_position: 5
title: Repositories and architecture
---

# Repositories and architecture

Earth Network is split into seven repositories. Each owns one layer of the stack so the chain, infrastructure, clients, and documentation can evolve cleanly without a monorepo.

## Repository map

| Repository | Stack | Role |
| --- | --- | --- |
| `earth-network-chain` | Go (`1.25.10`), Noir circuits | The `earthd` node binary, custom modules (`x/dex`, `x/personhood`, `x/privacy`, `x/stake`, `x/allocation`, `x/govern`, `x/earth`), genesis files, and ZK circuit verifiers. |
| `earth-network-deploy` | Go (`1.25.10`), Shell, Python | Akash node/edge deployment tooling, container entrypoints, and `edge/` — the public RPC/LCD reverse proxy and endpoint filter (`earth-edge`). |
| `earth-network-backend` | Python (`3.11`), FastAPI | Gas-grant relayer and passport trust-store / registration support service. |
| `earth-network-mobile` | Kotlin (Android), Swift (iOS), Noir | Native mobile wallet (`EarthWallet`), on-device NFC passport reader and UltraHonk prover, shielded note scanner, and shared `EarthCore` / `ProverGateCore` Swift packages. |
| `erth-network-app` *(local: `earth-network-app`)* | React, Vite, JS (Node `22`) | Read-only web explorer, DEX quote simulator, governance viewer, and marketing site (`erth.network`). |
| `earth-network-docs` | Docusaurus (Node `22`) | Public documentation site (`docs.erth.network`). |
| `earth-tmkms` | Rust (`tmkms`), Shell | Operator-local external consensus signer and Cloudflare Access tunnel launcher. |

## How the layers connect

```text
earth-network-chain (source of truth: consensus, AMM, ZK verifiers, REST/gRPC)
  ├──► earth-network-deploy  (pins chain commit in node/base.pin & edge/conformance/chain.pin;
  │                           filters public LCD routes in edge/filter/lcdpolicy.go)
  ├──► earth-network-backend (embeds earthd via Dockerfile EARTHD_VERSION for tx simulation/relay)
  ├──► earth-network-mobile  (reads LCD via edge; verifies privacy + DEX math via tools/privacyvectors)
  ├──► erth-network-app      (reads LCD via edge; verifies DEX math via scripts/gen-dex-vectors.sh)
  └──► earth-network-docs    (documents chain rules, modules, and operator runbooks)

earth-tmkms ──(outbound tunnel)──► validator node priv_validator_laddr (signing only)
```

## Cross-repo invariants to watch

These are the non-obvious coupling points between repositories:

1. **Public LCD allowlist (`earth-network-deploy/edge/filter/lcdpolicy.go`)**
   `earth-edge` strictly allowlists which REST/LCD endpoints are exposed publicly. Adding a new query endpoint in `earth-network-chain` will return `404` through public nodes until it is added to `lcdpolicy.go` and `edge/conformance/chain.pin` is bumped to match.
2. **Backend chain binary pin (`earth-network-backend/Dockerfile`)**
   The backend image bundles `earthd` (`EARTHD_VERSION`) and should be bumped alongside chain upgrades so transaction building and simulation stay aligned with the live chain.
3. **Barretenberg (`bb`) `v5.0.0` prover/verifier lockstep**
   On-device proofs only verify on-chain when every prover matches the chain verifier (`earth-network-chain/third_party/barretenberg-go`, `bb v5.0.0-final`). Do not bump `noir_android` (Android) or `Swoirenberg` (iOS) to a nightly Barretenberg release, and do not bump the chain verifier independently of the mobile apps.
4. **Cross-client golden vectors (privacy & DEX math)**
   Mobile (`Kotlin` and `Swift`) and the web app (`JS`) mirror chain math directly rather than approximating it. Whenever `x/dex/keeper/amm.go` or `x/privacy` changes, regenerate and commit the golden vectors from the chain repo:
   - Mobile (Android + iOS): `./tools/privacyvectors/gen.sh /path/to/earth-network-chain`
   - Web app: `./scripts/gen-dex-vectors.sh /path/to/earth-network-chain`
5. **Chain upgrade order**
   1. Tag and release `earth-network-chain` (and pass the on-chain upgrade proposal).
   2. Update `earth-network-deploy` (`edge/filter/lcdpolicy.go`, `edge/conformance/chain.pin`, `node/base.pin`) and roll out edge/node images.
   3. Bump `EARTHD_VERSION` in `earth-network-backend/Dockerfile` and deploy.
   4. Regenerate golden vectors and ship client updates in `earth-network-mobile` and `erth-network-app` if queries or math changed.
   5. Update `earth-network-docs`.
6. **Tool versions and day-to-day workflow**
   Each repository pins its local runtime versions in `.tool-versions` (compatible with `asdf` and `mise`) matching CI. For local setup, test/lint commands per repository, and CI triggers, see the [Development guide](./development.md).
