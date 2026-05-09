# adamant-bridge-bitcoin

The Bitcoin → ADM burn-to-mint bridge for Adamant Protocol.

Watches Bitcoin for proofs of burn to verifiably unspendable addresses, submits cryptographic attestations to Adamant, and triggers ADM minting at the protocol-defined rate.

## Status

Pre-alpha. Forthcoming alongside the reference implementation.

## What this is

The relayer infrastructure and on-chain logic that allows Bitcoin holders to acquire ADM by permanently destroying BTC. Specifically:

- Watches the Bitcoin chain for transactions to known unspendable addresses
- Constructs cryptographic proofs of burn (Merkle proofs against Bitcoin block headers)
- Submits proofs to Adamant, which mints ADM to the burner's specified address at the rate of 20 ADM per USD-equivalent burned

## Architecture

Trustless bridge. The Adamant chain verifies Bitcoin's proof-of-work and the cryptographic proof of burn. No multi-sig, no trusted relayer, no foundation custody. The bridge's only role is to convey proofs, not to authorise minting.

## What gets burned

The Bitcoin sent to the unspendable address is permanently destroyed. No party receives it. The cryptographic proof of destruction is what mints ADM on the Adamant side.

## License

Apache License 2.0. See `LICENSE`.

## Links

- Protocol: [adamant](https://github.com/adamant-protocol/adamant)
- Specification: [adamant-spec](https://github.com/adamant-protocol/adamant-spec)
- Other bridges: [adamant-bridge-ethereum](https://github.com/adamant-protocol/adamant-bridge-ethereum), [adamant-bridge-stablecoins](https://github.com/adamant-protocol/adamant-bridge-stablecoins)
