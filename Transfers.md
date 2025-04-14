<html><head></head><body><h1>NFT Ownership via UTXO Binding (Single-Use Seals)</h1>
<p>This page describes a clear terminology and step-by-step process for creating, binding, and transferring NFTs on Bitcoin using <strong>UTXOs</strong> and <strong>Taproot commitments</strong>, without smart contracts or sidechains. This model is inspired by <strong>Single-Use Seals (SUS)</strong>, RGB, and Nostr-native identity.</p>
<hr>
<h2>📘 Overview</h2>
<p>An NFT in this system is defined by:</p>
<ul>
<li>
<p><strong>Metadata</strong> (off-chain): image, description, creator, etc.</p>
</li>
<li>
<p><strong>Commitment</strong>: a cryptographic binding of the NFT metadata to a <strong>Bitcoin UTXO</strong></p>
</li>
<li>
<p><strong>Ownership</strong>: whoever controls the UTXO owns the NFT</p>
</li>
</ul>
<p>All identities and addresses are based on a <strong>Taproot key</strong>, reused across:</p>
<ul>
<li>
<p>Bitcoin UTXOs</p>
</li>
<li>
<p>Nostr identity (<code inline="">npub1...</code>)</p>
</li>
<li>
<p>Metadata signing</p>
</li>
</ul>
<hr>
<h2>🔁 NFT Lifecycle Stages</h2>

Stage | Term (Technical) | Friendly Name | Description
-- | -- | -- | --
Initial | unbound UTXO | "🔓 Free UTXO" | No NFT or metadata bound to it
Bound | sealed UTXO | "🧷 Anchored NFT" | Metadata hash is committed to this UTXO (via tweak or script)
Verifiable | revealed commitment | "🔐 Proof-linked NFT" | Commitment is published, discoverable and verifiable
Transferred | closed seal | "🚪 Transferred NFT" | UTXO spent, ownership transferred
New owner | opened seal | "🧳 New Ownership State" | New UTXO receives the NFT commitment


<hr>
<h2>🧠 How to Bind an NFT to a UTXO</h2>
<h3>Step 1: Define Metadata</h3>
<pre><code class="language-json">{
  "id": "stone-tiger-2025",
  "name": "Stone Tiger",
  "image": "ipfs://bafy...jpg",
  "creator": "bc1p...abc",
  "description": "A digital sculpture minted on Bitcoin."
}
</code></pre>
<ul>
<li>
<p>Store off-chain (IPFS, .well-known, Nostr)</p>
</li>
<li>
<p>Hash the metadata (e.g. <code inline="">sha256(metadata)</code>)</p>
</li>
</ul>
<h3>Step 2: Bind with Commitment</h3>
<h4>✅ Option A: Taproot Tweak (Recommended)</h4>
<ul>
<li>
<p>Derive tweaked Taproot key: <code inline="">Q = P + H(P || hash)·G</code></p>
</li>
<li>
<p>Generate address from <code inline="">Q</code></p>
</li>
<li>
<p>Send UTXO to that address — this becomes the NFT anchor</p>
</li>
</ul>
<h4>✅ Option B: OP_RETURN (Simpler)</h4>
<ul>
<li>
<p>Include hash of metadata in <code inline="">OP_RETURN</code></p>
</li>
<li>
<p>Link NFT metadata to that txid:vout</p>
</li>
</ul>
<h4>Option C: Witness Script</h4>
<ul>
<li>
<p>Embed commitment in <code inline="">scriptSig</code> or <code inline="">witness</code></p>
</li>
</ul>
<hr>
<h2>🔁 Ownership Transfer</h2>
<p>To transfer the NFT:</p>
<ol>
<li>
<p>Seller spends the current UTXO (closing the seal)</p>
</li>
<li>
<p>Buyer provides a new Taproot address (derived from their key)</p>
</li>
<li>
<p>Seller creates new commitment to that address</p>
</li>
<li>
<p>New UTXO becomes the new owner’s NFT</p>
</li>
</ol>
<hr>
<h2>🧩 Identity = Taproot Key</h2>
<p>All roles are tied to a single Taproot x-only pubkey:</p>
<ul>
<li>
<p><strong>Nostr identity</strong>: <code inline="">npub1...</code> (Bech32-encoded x-only pubkey)</p>
</li>
<li>
<p><strong>Bitcoin address</strong>: <code inline="">bc1p...</code> Taproot address</p>
</li>
<li>
<p><strong>NFT owner</strong>: controls the UTXO</p>
</li>
<li>
<p><strong>Signer</strong>: author of metadata, offers, messages</p>
</li>
</ul>
<hr>
<h2>🧾 NFT Metadata with UTXO</h2>
<pre><code class="language-json">{
  "id": "stone-tiger-2025",
  "image": "ipfs://bafy...jpg",
  "owner": {
    "pubkey": "f3c9a1...",
    "address": "bc1pf3...",
    "utxo": "7a9603...:0"
  },
  "commitment": "sha256(...)",
  "binding_method": "taproot-tweak"
}
</code></pre>
<hr>
<h2>📚 Glossary</h2>
<ul>
<li>
<p><strong>Unbound UTXO</strong>: regular UTXO, not linked to an NFT</p>
</li>
<li>
<p><strong>Sealed</strong>: metadata hash is cryptographically committed to a UTXO</p>
</li>
<li>
<p><strong>Closed Seal</strong>: UTXO is spent, binding is broken</p>
</li>
<li>
<p><strong>Opened Seal</strong>: new UTXO is created with updated commitment</p>
</li>
<li>
<p><strong>Taproot Tweak</strong>: method for hiding commitments in pubkeys</p>
</li>
</ul>
<hr>
<h2>🔧 Tools to Build</h2>
<ul>
<li>
<p><a href="https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki">Bitcoin Taproot libraries (BIP340)</a></p>
</li>
<li>
<p><a href="https://github.com/nbd-wtf/nostr-tools">Nostr-tools</a></p>
</li>
<li>
<p>IPFS or <code inline="">.well-known</code> hosting</p>
</li>
<li>
<p>Hashing tool: <code inline="">sha256sum metadata.json</code></p>
</li>
</ul>
<hr>
<h2>🧭 Future Enhancements</h2>
<ul>
<li>
<p>Use of <code inline="">HTLC</code> to transfer NFTs via trustless offers</p>
</li>
<li>
<p>Signed metadata using same Taproot key</p>
</li>
<li>
<p>Explore <code inline="">RGB</code> or <code inline="">Taro</code> for richer state management</p>
</li>
<li>
<p>Integration with Nostr relays for NFT discovery</p>
</li>
</ul>
<hr>
<h2>📌 Summary</h2>
<blockquote>
<p>NFT ownership on Bitcoin can be modeled using UTXOs and Taproot commitments. By carefully binding metadata to a UTXO using cryptographic techniques like key tweaks, and representing identity with the same Taproot key across Bitcoin and Nostr, we create a scalable, interoperable, and trust-minimized NFT standard — fully Bitcoin-native.</p>
</blockquote></body></html># NFT Ownership via UTXO Binding (Single-Use Seals)

This page describes a clear terminology and step-by-step process for creating, binding, and transferring NFTs on Bitcoin using **UTXOs** and **Taproot commitments**, without smart contracts or sidechains. This model is inspired by **Single-Use Seals (SUS)**, RGB, and Nostr-native identity.

---

## 📘 Overview

An NFT in this system is defined by:

- **Metadata** (off-chain): image, description, creator, etc.
- **Commitment**: a cryptographic binding of the NFT metadata to a **Bitcoin UTXO**
- **Ownership**: whoever controls the UTXO owns the NFT

All identities and addresses are based on a **Taproot key**, reused across:
- Bitcoin UTXOs
- Nostr identity (`npub1...`)
- Metadata signing

---

## 🔁 NFT Lifecycle Stages

| Stage        | Term (Technical)       | Friendly Name          | Description |
|--------------|------------------------|------------------------|-------------|
| Initial      | `unbound` UTXO         | "🔓 Free UTXO"         | No NFT or metadata bound to it |
| Bound        | `sealed` UTXO          | "🧷 Anchored NFT"      | Metadata hash is committed to this UTXO (via tweak or script) |
| Verifiable   | `revealed commitment`  | "🔐 Proof-linked NFT"  | Commitment is published, discoverable and verifiable |
| Transferred  | `closed seal`          | "🚪 Transferred NFT"   | UTXO spent, ownership transferred |
| New owner    | `opened seal`          | "🧳 New Ownership State" | New UTXO receives the NFT commitment |

---

## 🧠 How to Bind an NFT to a UTXO

### Step 1: Define Metadata

```json
{
  "id": "stone-tiger-2025",
  "name": "Stone Tiger",
  "image": "ipfs://bafy...jpg",
  "creator": "bc1p...abc",
  "description": "A digital sculpture minted on Bitcoin."
}
```

- Store off-chain (IPFS, .well-known, Nostr)
- Hash the metadata (e.g. `sha256(metadata)`)

### Step 2: Bind with Commitment

#### ✅ Option A: Taproot Tweak (Recommended)

- Derive tweaked Taproot key: `Q = P + H(P || hash)·G`
- Generate address from `Q`
- Send UTXO to that address — this becomes the NFT anchor

#### ✅ Option B: OP_RETURN (Simpler)

- Include hash of metadata in `OP_RETURN`
- Link NFT metadata to that txid:vout

#### Option C: Witness Script
- Embed commitment in `scriptSig` or `witness`

---

## 🔁 Ownership Transfer

To transfer the NFT:
1. Seller spends the current UTXO (closing the seal)
2. Buyer provides a new Taproot address (derived from their key)
3. Seller creates new commitment to that address
4. New UTXO becomes the new owner’s NFT

---

## 🧩 Identity = Taproot Key

All roles are tied to a single Taproot x-only pubkey:

- **Nostr identity**: `npub1...` (Bech32-encoded x-only pubkey)
- **Bitcoin address**: `bc1p...` Taproot address
- **NFT owner**: controls the UTXO
- **Signer**: author of metadata, offers, messages

---

## 🧾 NFT Metadata with UTXO

```json
{
  "id": "stone-tiger-2025",
  "image": "ipfs://bafy...jpg",
  "owner": {
    "pubkey": "f3c9a1...",
    "address": "bc1pf3...",
    "utxo": "7a9603...:0"
  },
  "commitment": "sha256(...)",
  "binding_method": "taproot-tweak"
}
```

---

## 📚 Glossary

- **Unbound UTXO**: regular UTXO, not linked to an NFT
- **Sealed**: metadata hash is cryptographically committed to a UTXO
- **Closed Seal**: UTXO is spent, binding is broken
- **Opened Seal**: new UTXO is created with updated commitment
- **Taproot Tweak**: method for hiding commitments in pubkeys

---

## 🔧 Tools to Build

- [[Bitcoin Taproot libraries (BIP340)](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)
- [[Nostr-tools](https://github.com/nbd-wtf/nostr-tools)](https://github.com/nbd-wtf/nostr-tools)
- IPFS or `.well-known` hosting
- Hashing tool: `sha256sum metadata.json`

---

## 🧭 Future Enhancements

- Use of `HTLC` to transfer NFTs via trustless offers
- Signed metadata using same Taproot key
- Explore `RGB` or `Taro` for richer state management
- Integration with Nostr relays for NFT discovery

---

## 📌 Summary

> NFT ownership on Bitcoin can be modeled using UTXOs and Taproot commitments. By carefully binding metadata to a UTXO using cryptographic techniques like key tweaks, and representing identity with the same Taproot key across Bitcoin and Nostr, we create a scalable, interoperable, and trust-minimized NFT standard — fully Bitcoin-native.