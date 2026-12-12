# earth-network-docs

Documentation for the earth network, published at **https://docs.erth.network**.

    docs/                     user guides: what the chain is and how to use it
    docs/run-a-node/          node operators: joining, wallet node, remote signer, upgrades
    docs/operations/          runbooks for things that go wrong (trust-store-runbook.md)
    docs/technical/           technical notes: proof-of-personhood, allocation, dex, contracts, repositories, development

## Local

    npm ci
    npm start          # live reload on :3000
    npm run build      # what CI publishes

`onBrokenLinks: "throw"` — a page that lies about where something is, is worse
than a missing page, so a broken link fails the build rather than shipping.

## Publishing

Pushing to `main` builds and deploys to Cloudflare Pages at
**https://docs.erth.network** (via `.github/workflows/docs.yml`). `url` and
`baseUrl` are configured directly in `docusaurus.config.js`.

The chain itself lives at
[zenopie/earth-network-chain](https://github.com/zenopie/earth-network-chain) —
node software, genesis, and the image. Nothing here is needed to run a node;
this is only how it is explained.
