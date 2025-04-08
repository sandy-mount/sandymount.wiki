# DID Nostr

**DID Nostr** is a method for creating [Decentralized Identifiers (DIDs)](https://www.w3.org/TR/did-core/) using Nostr public keys as the cryptographic foundation.

This approach provides lightweight, location-independent identities that can be used across decentralized protocols, apps, and networks—without relying on any centralized registry or blockchain.

## 🌱 What is DID Nostr?

- A **DID method** that maps directly to a Nostr public key.
- Enables portable identity that can be resolved by any party using the Nostr protocol.
- Built for fast, simple verification with minimal dependencies.
- Designed to integrate smoothly with identity-aware apps, wallets, agents, and relays.

Example DID:
```
did:nostr:hexsomerandomstringhere...
```

## Spec

**https://nostrcg.github.io/did-nostr/**


## 🔍 Resolver

A DID Resolver for `did:nostr` is available here:  
**https://nostr-labs.github.io/did-nostr-resolver/**

Just paste a Nostr `npub` key or DID into the interface to view the resolved document.

## 📄 DID Document Structure

The resolved document typically includes:

- `id`: The full DID
- `verificationMethod`: A `SchnorrVerification2023` key based on the Nostr pubkey
- `authentication`: A reference to the pubkey
- `assertionMethod`: Same as authentication
- Optional service entries, such as Nostr relays

Example:
```json
{
  "@context": ["https://w3id.org/did", "https://w3id.org/nostr/context"],
  "id": "did:nostr:npub1xyz...",
  "verificationMethod": [{
    "id": "did:nostr:npub1xyz...#key1",
    "type": "SchnorrVerification2023",
    "controller": "did:nostr:npub1xyz...",
    "publicKey": "..."
  }],
  "authentication": ["#key1"],
  "assertionMethod": ["#key1"],
  "service": [
    {
      "id": "did:nostr:npub1xyz...#relay1",
      "type": "Relay",
      "serviceEndpoint": "wss://relay.example.org"
    }
  ]
}
```

## 📚 Further Reading

> **Scaling Nostr**  
> by [[Sondre Bjellås](https://medium.com/@sondreb)](https://medium.com/@sondreb)  
> [https://medium.com/@sondreb/scaling-nostr-e50276774367](https://medium.com/@sondreb/scaling-nostr-e50276774367)

This article outlines some of the challenges and opportunities for scaling Nostr—particularly relevant to how identity and routing may evolve.

## 🚧 Status

- `did:nostr` is experimental and evolving.
- Looking for feedback and contributors to help refine the method and adoption path.

## 💬 Get Involved

If you're building with Nostr, DIDs, or agent systems, we'd love to hear from you!

- Discuss on Nostr using the tag `#didnostr`
- Open issues or PRs on [[GitHub](https://github.com/nostrcg/did-nostr)](https://github.com/nostrcg/did-nostr)
