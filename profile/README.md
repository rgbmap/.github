<p align="center">
  <img src="https://raw.githubusercontent.com/rgbmap/.github/main/profile/media/rgbmap.svg" alt="RGBMap" width="640">
</p>

<p align="center">
  <strong>Open public registry and supply-coverage map for RGB assets.</strong>
</p>

<p align="center">
  <a href="https://rgbmap.org">Website</a> |
  <a href="https://rgbmap.org/docs">Docs</a> |
  <a href="https://rgbmap.org/docs/what-rgbmap-does-not-state">Scope &amp; Non-Goals</a> |
  <a href="https://rgbmap.org/docs/verification">Verification Spec</a>
</p>

## Overview

RGB contracts are validated client-side rather than stored on a global blockchain. Multiple contracts can reuse the same ticker, and chain scanning alone cannot reveal where circulating supply resides.

RGBMap defines an open archival format and index over two kinds of public records:
- **Issuer declarations**: signed asset and collection metadata published to Arweave.
- **Holder consignments**: voluntarily published transfer proofs that establish verifiable UTXO ownership.

Every underlying object is archived publicly so any third party can independently reproduce the entire index without trusting the hosted API.

## Supply Coverage & Browser Inspector

Because RGB transfers stay private between counterparties, coverage is strictly opt-in. Each highlighted cell on an asset's coverage grid corresponds to a consignment a holder chose to publish.

<p align="center">
  <img src="https://raw.githubusercontent.com/rgbmap/.github/main/profile/media/asset-map.png" alt="Asset consignment coverage grid showing confirmed unspent supply versus unconfirmed witness transactions" width="900">
</p>

<p align="center">
  <sub>Each cell represents 1% of issued supply backed by a published consignment.</sub>
</p>

The browser-based **[Consignment Inspector](https://rgbmap.org/mainnet/consignment)** parses consignment files locally using `rgb-lib` compiled to WebAssembly. No account, wallet connection, or server upload is required; files stay in your browser unless you explicitly publish them.

<p align="center">
  <img src="https://raw.githubusercontent.com/rgbmap/.github/main/profile/media/consignment.png" alt="Step-by-step consignment inspection running locally in the browser" width="880">
</p>

## Data Model

- **Assets**: contract ID, schema, protocol version, name, ticker, precision, issuer signature, and media hashes.
- **Collections**: declared collection size and member claims linked back to issuer signatures.
- **Transfers**: verified transfer outputs extracted from archived consignments, each pointing to its Arweave transaction.
- **Verification**: deterministic rules and open-source verifiers that read directly from public archives and Bitcoin RPC/electrum data.

## Architecture

```mermaid
flowchart LR
  I["Issuer<br/>Signed manifest"] --> A
  H["Holder<br/>Published consignment"] --> A
  A["RGBMap Indexer<br/>Fetch, hash, archive"] --> O["Object Store<br/>data.rgbmap.org"]
  A --> X["Query API<br/>api.rgbmap.org"]
  A --> W["Arweave<br/>Permanent archive"]
  O --> R["Clients &amp; Verifiers<br/>Independent recomputation"]
  X --> R
  W --> R
```

RGBMap mirrors and indexes public artifacts; there is no private submission channel.

## Non-Goals

- **No endorsements or ratings**: RGBMap reports individual cryptographic checks rather than a combined "verified" badge or `isValid` boolean.
- **No manual gatekeeping**: Registrations are not pre-approved, curated, or censored.
- **No delisting on conflict**: Contracts with colliding tickers or competing claims remain visible alongside the detected conflict.
- **No promotional listings**: Integrators are not advertised; issuer names appear only as record attribution.
- **No user tracking**: Reading the site or API requires no login, session cookie, or wallet address.

## Quick Start

Install the JavaScript or Rust SDK to query the index or verify records locally against the archived bytes:

```sh
npm install @rgb-map/sdk          # JavaScript
cargo add rgbmap                  # Rust
```

```js
import { client } from '@rgb-map/sdk'

const rgbmap = client({ network: 'mainnet' })

const asset = await rgbmap.resolve('rgb:…')
asset.status.issuer_signed        // individual check flags; no combined verdict
asset.same_ticker.count           // number of other contracts using the same ticker
```

If local verification disagrees with the hosted index, treat the local verification result as authoritative. To avoid revealing which contracts a user holds, fetch the network asset list in a single request and filter locally.

## Repositories & Documentation

- **[rgbmap/sdk](https://github.com/rgbmap/sdk)** — Protocol primitives, verifying client, and offline checker in JavaScript and Rust sharing one test-vector suite (MIT).

Guides at [rgbmap.org/docs](https://rgbmap.org/docs):
- [Complete the map](https://rgbmap.org/docs/asset-map) — Color legend, local consignment inspection, and publishing flow
- [Register an asset](https://rgbmap.org/docs/registering-an-asset) — Manifest format, signatures, and issuer proofs
- [Call the API](https://rgbmap.org/docs/query-api) — Read endpoints and attached proof payloads
- [Check a claim](https://rgbmap.org/docs/verification) — Verification steps, source bytes, and limits of each check
- [SDK](https://rgbmap.org/docs/sdk-javascript) — JavaScript and Rust usage with shared test vectors

---

Contact: `core@rgbmap.org`
