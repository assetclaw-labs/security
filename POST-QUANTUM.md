# Post-Quantum Security Posture

_Last reviewed: 2026-12-15._

AssetClaw does **not** claim to be "quantum-proof." Any non-custodial DeFi
application ultimately rests on the signature schemes of the blockchains it
touches, and those are not yet post-quantum. Instead of overclaiming, we take an
**inherit-and-monitor** stance — and our architecture is deliberately positioned
to adopt post-quantum cryptography the moment the chains and standards ship it.

As of late 2026, no deployed cryptographic algorithm has a published break. The
quantum threat is a future one, and we are preparing for it now.

## Where the risk is — and who owns it

- **Blockchain account signatures (ECDSA).** This is the largest theoretical
  quantum exposure for any on-chain application, and it is a chain-level problem,
  not an application one. AssetClaw's website and agent API are
  **non-custodial**: they hold no keys and do not control the signing scheme.
  The Telegram bot is the exception: it holds each user's wallet key, encrypted
  at rest, so those wallets share the same ECDSA exposure as any wallet. Ethereum and other chains are addressing
  this through *signature agility* (account abstraction), letting individual
  accounts adopt a post-quantum scheme without a protocol-wide migration. We
  inherit this as wallets and accounts adopt it.

- **Data in transit (TLS).** Connections to AssetClaw are served over TLS 1.3,
  where the post-quantum hybrid key exchange **X25519MLKEM768** is negotiated
  automatically with supporting clients. This defends against "harvest now,
  decrypt later." We continuously verify this coverage end to end.

## Why we are well-positioned

- **No key store on the website.** The website and agent API keep no user
  private keys, so the "steal the keys later" attack does not apply to them.
  The Telegram bot does store keys, encrypted with AES-256-GCM and locked by a
  separate key vault, which keeps a safe margin against quantum attacks; its
  main risk is ordinary theft, covered in [SECURITY.md](SECURITY.md).

- **Signature-agile by design.** AssetClaw builds *ready-to-sign* transactions and
  hands them to the user's or agent's own wallet, which signs with whatever scheme
  that account uses. When accounts move to post-quantum signatures, AssetClaw
  carries them through without re-architecture.

## What we do (and don't)

- We keep transport post-quantum and verify it.
- We do **not** reimplement signature cryptography ourselves — the chains and
  wallets own it, and reinventing it would be fragile security theater.
- We avoid hardcoding assumptions that break when signatures grow, since
  post-quantum signatures are substantially larger than today's ECDSA.
- We track the standards and roadmaps (NIST FIPS 203/204/205 and the in-progress
  FIPS 206; browser and CDN TLS signature rollouts; Ethereum's account-abstraction
  signature-agility path) and update this posture as they advance.

## In one line

A non-custodial website and API — no stored keys to harvest there — with
post-quantum TLS in transit, and signature-agile by design, ready to inherit
chain-level post-quantum signatures as they ship. The Telegram bot holds users'
keys, encrypted, as described in SECURITY.md.

---

Found an issue or have a question? See [SECURITY.md](SECURITY.md) to report it
privately.
