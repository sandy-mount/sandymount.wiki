## URI Scheme Registration: txo

This document defines the `txo:` URI scheme for referencing Bitcoin transaction outputs (UTXOs), with optional metadata.

---

### Scheme name:
`txo`

### Status:
Provisional (Community Proposal)

### Scheme syntax:
```
txo:<network>:<txid>:<vout>[?amount=<satoshis>]
```

### Components:
- `<network>`: The network identifier. Valid values:
  - `btc` (Bitcoin mainnet)
  - `tbtc4` (Bitcoin testnet v4)
  - `tbtc3` (Bitcoin testnet v3)
  - `vtc` (Vertcoin)
  - `ltc` (Litecoin)
- `<txid>`: The transaction ID as a 64-character hexadecimal string (big-endian)
- `<vout>`: The output index (0-based integer)
- `?amount=<satoshis>` (optional): The number of satoshis in the output

### Examples:
```
txo:btc:7a96034dd6ed9c0e4c7eb9e7f9a2e657b6c0433ce9562d54be0bcbc38b0e3a68:0

txo:tbtc4:d1e1b0...abcd:1?amount=21001
```

### Semantics:
The `txo:` URI identifies a specific **transaction output (UTXO)** on a blockchain network. It can be used for referencing ownership commitments, NFT binding, colored coins, single-use seals, payment flows, or audit trails.

If the `amount` is included, it represents the expected satoshi value at the time of observation or commitment. This is not enforced by the scheme but is useful for indexing or metadata verification.

### Encoding considerations:
- All components must be UTF-8 encoded.
- The `txid` must be lowercase hexadecimal.
- The query string uses standard URI percent-encoding.

### Applications/protocols using this scheme:
- Bitcoin NFT protocols (UTXO-based)
- Single-Use Seal commitment models (e.g., RGB)
- Taproot-native asset indexing
- Nostr-bound NFT ownership declarations

### Interoperability considerations:
Compatible with Bitcoin and other Taproot-enabled chain tooling. Can be resolved against block explorers or custom chain indexers.

### Security considerations:
- Ownership of the UTXO must be cryptographically proven (not by possession of the URI).
- URI may reference spent outputs — users must verify state on-chain.

### Contact:
Proposed by: @melvincarvalho (github.com/melvincarvalho)

---

### Notes:
- This scheme is read-only; it does not imply payment or transfer.
- Consider pairing with `bitcoin:` for payment flows.
- Inspired by `txref:`, `ni:`, and `bitcoin:` URI schemes.

