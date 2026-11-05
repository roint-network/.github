<p align="center">
  <img src="./roint-network-banner.svg" alt="ROInt.network: the open network that teaches machines to smell" width="100%">
</p>

<p align="center">
  <b>Community-built ESP32 electronic noses + the Peaq blockchain + open AI.</b><br>
  Plug in a gas sensor anywhere in the world, prove it's real, stream signed data, earn test rewards,
  and help train an open model that names smells.
</p>

<p align="center">
  <a href="https://roint.network/explorer"><img alt="Status: public beta" src="https://img.shields.io/badge/status-public%20beta-2EF2C1?style=flat-square&labelColor=07090D"></a>
  <a href="https://github.com/roint-network/roint-firmware"><img alt="Hardware: ESP32 + MQ-135 / MQ-3" src="https://img.shields.io/badge/hardware-ESP32%20%2B%20MQ--135%20%2F%20MQ--3-8B7CFF?style=flat-square&labelColor=07090D"></a>
  <a href="https://roint.network/testnet"><img alt="Chain: Peaq Agung testnet" src="https://img.shields.io/badge/chain-Peaq%20Agung%20testnet-2EF2C1?style=flat-square&labelColor=07090D"></a>
  <a href="https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md#repositories"><img alt="License: code Apache-2.0, docs CC BY 4.0" src="https://img.shields.io/badge/license-Apache--2.0%20%C2%B7%20CC%20BY%204.0-8B7CFF?style=flat-square&labelColor=07090D"></a>
</p>

<p align="center">
  <a href="https://roint.network"><b>roint.network</b></a> ·
  <a href="https://roint.network/explorer">Explorer</a> ·
  <a href="https://app.roint.network">App</a> ·
  <a href="https://roint.network/developers">Developers &amp; API</a> ·
  <a href="https://roint.network/docs/quickstart">Docs</a> ·
  <a href="https://roint.network/brand">Brand</a>
</p>

---

## Join in about 15 minutes

You need an ESP32 (classic or S3), an MQ-135 or MQ-3 module, two resistors, a USB cable, Chrome or
Edge, and a wallet such as MetaMask.

1. **Pick your parts.** The join flow draws a wiring diagram for your exact board and sensors.
2. **Flash from the browser.** No toolchain needed; then watch live readings from your sensor.
3. **Verify and claim.** Your board signs a challenge with a key generated on the chip; your wallet claims it.
4. **Go live.** Enter Wi-Fi. Your node streams signed readings and appears on the world map.

Your board is now a **ROInt Node**: a sensor device with its own chip key that measures and signs data.
It's a data node in the DePIN sense, not a blockchain node. It doesn't store or validate the chain;
Peaq's own validators run the chain that holds the proofs and your node's on-chain identity.

## What's live

| | |
|---|---|
| **Explorer** | World map of nodes, live activity, uploads and on-chain commitments with block-explorer paging, run history per node, smell events, sample sessions |
| **Samples** | Guided, node-signed recordings of named samples (blank and ethanol calibration first), checked for integrity and physics |
| **Rewards** | 0.01 tROINT per valid upload (warm-up, stuck, maxed-out, and dead readings earn nothing), tiers from Sniffer to Master Nose, public leaderboard. Earnings are published on Peaq daily and claimed on-chain from the app. |
| **AI** | Automatic smell-event detection; owners label events; an open k-nearest-neighbour model names new ones, with leave-one-out accuracy published live |
| **On-chain (Peaq Agung)** | Every upload is signed by its node; every 10 minutes new uploads are sealed into a Merkle root on Peaq, each finished day's open dataset is hashed on-chain, nodes are registered in the NodeRegistry (the contract checks the chip's signature), and tROINT is claimed from the RewardDistributor |

## How it fits together

<p align="center">
  <img src="./roint-architecture.svg" alt="ESP32 nodes send signed readings over Wi-Fi to the ROInt server, which verifies, rewards, and runs the smell model, anchors batches on Peaq, and serves the explorer and API" width="100%">
</p>

## Repositories

| Repository | What it is |
|---|---|
| [roint-firmware](https://github.com/roint-network/roint-firmware) | ROInt Node firmware for ESP32 / ESP32-S3: device key, hardware verification, signed uploads, offline buffer, setup hotspot, sample sessions |
| [docs](https://github.com/roint-network/docs) | The project handbook: architecture, identity, data pipeline, on-chain layer, roadmap (CC BY 4.0) |
| roint-user-dashboard | The website and network server: join flow, explorer, rewards, AI, APIs (Next.js, MongoDB). *Opening soon* |
| roint-sdk | TypeScript SDK: network API client, node signature verification, reward-root verification and claims. *Opening soon* |
| roint-sdk-python | Python SDK: API client, proof and dataset verification, pandas. *Opening soon* |
| roint-network-core | The ROInt Open API spec (OpenAPI 3.1). Until it opens, the spec is at [roint.network/developers/reference](https://roint.network/developers/reference) |
| roint-contracts | Solidity, deployed on Agung: NodeRegistry, tROINT (ROIntToken), RewardDistributor. *Opening soon*; addresses are on [roint.network/testnet](https://roint.network/testnet) |
| hardware-design-files | Node hardware designs. *Coming later* |

Code is Apache-2.0; documentation and open datasets are CC BY 4.0. The other repositories open
one by one as they are ready.

## Contribute

Everyone is welcome: node builders, firmware and web developers, researchers, designers, writers, and
translators. Start with [CONTRIBUTING.md](https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md),
follow the [Code of Conduct](https://github.com/roint-network/.github/blob/main/CODE_OF_CONDUCT.md),
and report vulnerabilities privately per [SECURITY.md](https://github.com/roint-network/.github/blob/main/SECURITY.md).

## Contact

Questions, research collaborations, press, or partnerships: **[hello@roint.network](mailto:hello@roint.network)**
([roint.network/about](https://roint.network/about)). Security reports go through [SECURITY.md](https://github.com/roint-network/.github/blob/main/SECURITY.md).

## Support the project

ROInt is open source and community-funded: no investors, no token sale, no paywall. Donations pay
for hosting and backups, the free public API and open datasets, and sensor kits for new contributors.

| | |
|---|---|
| **Address (EVM)** | `0x27e3542a97D560470d1e9D9c7152E5674cFBE02F` |
| **Networks** | Polygon or Base (fees of a few cents), Ethereum for larger gifts |
| **Tokens** | USDC, USDT, ETH, POL |

Every donation is public: see the address on [Polygonscan](https://polygonscan.com/address/0x27e3542a97D560470d1e9D9c7152E5674cFBE02F),
[Basescan](https://basescan.org/address/0x27e3542a97D560470d1e9D9c7152E5674cFBE02F), and
[Etherscan](https://etherscan.io/address/0x27e3542a97D560470d1e9D9c7152E5674cFBE02F). A QR code and
details are at **[roint.network/support](https://roint.network/support)**.

A donation is a gift: it buys no tokens, rewards, or share of the project (tROINT is a test token
and is not for sale). ROInt never asks for money, seed phrases, or keys in direct messages; the only
official address is the one above and on roint.network.

<sub>ROInt (Real-time Olfactory Intelligence Network) runs on the Peaq Agung testnet. tROINT are test rewards with no
monetary value. Sensor values are raw and uncalibrated; ROInt is not a safety instrument.</sub>
