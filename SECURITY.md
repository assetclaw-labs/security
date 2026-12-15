# AssetClaw Security Policy

This policy covers the AssetClaw project:

- **The website** at [assetclaw.xyz](https://assetclaw.xyz): the bridge (RWA Native, Privacy and Standard), claims, history and the Genesis 625 page.
- **The AssetClaw backend** that prepares bridge quotes and claims and reports volume.
- **The AssetClaw Telegram bot** ([@assetclawbot](https://t.me/assetclawbot)) and its wallet, trading and monitoring service.
- **AssetClaw Markets** at [assetclaw.xyz/markets](https://assetclaw.xyz/markets): the Asset Chain token, NFT and portfolio screener.
- **The AssetClaw Markets API** at api.assetclaw.xyz.

The only official website is **assetclaw.xyz**. AssetClaw never sends the first direct message, and never asks for a seed phrase or private key.

## Reporting a vulnerability

Please report security issues privately. **Do not open a public issue.**

- Email: assetclawlabs@gmail.com
- Or contact an admin through the official channels listed on assetclaw.xyz

Please include:

- a description of the issue and its possible impact;
- steps to reproduce, if possible;
- any relevant addresses, transaction hashes or logs.

We aim to acknowledge reports promptly and will keep you updated on the fix. We credit reporters who wish to be acknowledged.

## Your wallet and keys

- **Website: non-custodial.** You connect your own wallet and sign every transaction yourself. AssetClaw never holds your keys or your funds.
- **Bridging with your bot wallet on the website.** Opened from the Telegram bot, the bridge on app.assetclaw.xyz can use your bot wallet instead (RWA Native and Standard routes). The page never sees or signs with the key: it asks the bot's server, which plans, checks, sends and claims with the same engine as the bot's in-chat bridge. Sign-in uses a one-time link from the bot (valid 10 minutes, kept only in that browser tab, ending after an hour without use); you get a Telegram alert each time, with a button to sign out everywhere.
- **Telegram bot: custodial.** The bot creates and holds a wallet for you so it can trade on your behalf (including TP/SL and other automatic orders). The key is stored encrypted and locked by a separate key vault. You can export it at any time, protected by your Wallet Password, and use it in any standard wallet. You are never locked in. The bot has no Terms of Use or Privacy Policy of its own yet; the website's terms describe the non-custodial website and do not cover the bot.

## Website and backend

**Every transaction is checked before your wallet opens.** For RWA Native bridging and claims, the website keeps its own list of the official Asset Chain bridge contracts and the AssetClaw treasury. Each approval, deposit, fee and claim prepared by our backend must match that list:

- the right bridge for the chain and token;
- the funds going to your own wallet on the destination chain;
- the fee going to the AssetClaw treasury, at no more than 1%.

If anything does not match, the website stops with a safety message and never asks your wallet to sign. Bridge approvals are for the exact amount you bridge, never unlimited.

**Robinhood route (Relay).** Each Relay transaction must pay out to your own wallet, and an approval to a plain wallet address is always refused. Contract addresses are also compared with Relay's own published list, fetched directly from Relay rather than through our servers.

**Markets payments and sign-ins.** The treasury address, the accepted stablecoins and the price limits come from the website's own copy, not from the server's answer, and the site only asks you to sign AssetClaw Markets messages for your connected wallet.

**Claims and statistics are verified on-chain.** A claim is reported to Asset Chain only after the backend confirms on-chain that it really happened. Bridge volume is only counted after the transaction is checked on-chain.

**Browser protections.** The website cannot be loaded inside another site (protection against clickjacking), is served only over HTTPS, and sends standard security headers. A strict content security policy is enforced: scripts may only load from assetclaw.xyz itself (plus Cloudflare's own analytics), so a compromised outside script host cannot inject code into the bridge.

**Phishing protection.** Every page reminds visitors to check they are on assetclaw.xyz.

**Secrets.** API keys, database credentials and signing credentials stay on the server, in environment configuration. They are never committed to source control or sent to the browser, and error messages never include internal details.

**Abuse limits.** Public endpoints are rate-limited per visitor, with tighter limits on those that use partner credentials. Admin endpoints require a key and are switched off when unset.

**Service status.** Live status and uptime history for the API, market data, website and the RWA Native bridge are public at [assetclaw.xyz/status](https://assetclaw.xyz/status), checked automatically every 5 minutes.

**Dependencies.** Packages are locked to exact, verified versions, including the SilentSwap SDK that builds Privacy and Standard swaps. Updates are reviewed and tested before release.

## Markets and the Markets API

**Read-only.** Markets and the Markets API only read public chain data. They never ask your wallet to sign a transaction or move funds.

**Trading from Markets goes through the bot.** The Buy and Sell buttons on Markets open the Telegram bot. Nothing is executed from the website: the bot shows a preview with the amount, the expected output and the fee, and only trades after you press Confirm.

**API keys.** You get a key by signing a free message with your wallet (no gas, no funds move). Keys are 256-bit random values, shown once and stored only as a SHA-256 hash, so a database leak does not reveal them. Each wallet has one key; asking again replaces the old one. Keys that break the terms of use can be switched off.

**Plans and limits.** Every key is rate-limited per minute and per day. The Genesis 625 holder plan is re-checked every 10 minutes, and falls back to the Free plan if the Claw leaves the wallet.

**Safety checks are information, not a guarantee.** Each token's sellability is tested by quoting a small sell on its main pool and simulating a holder's sell (nothing is signed or broadcast). Buy and sell tax are measured the same way, and the contract is read for powers such as minting, pausing or blacklisting. A token can still change after it is checked. Spam and lookalike tokens are hidden and never counted in portfolio values.

## Telegram bot

**Wallet key protection.** Each wallet key is encrypted (AES-256-GCM) with its own random data key, and that data key is locked by a separate key vault on Cloudflare that only the running bot can ask. There is no other copy of the key, so a leak of the bot's server or database alone opens no wallet. If the vault can't be reached, trading, withdrawals and export wait until it is back. Keys are decrypted only in memory, at the moment a transaction is signed, and are never stored or logged in plain text. Your Wallet Password guards export, withdrawals and trading after a break; it does not encrypt the key.

**Transaction safety.** Swaps go only through a fixed, trusted on-chain router. Slippage is capped (0.5%, 1% or 3%), every trade enforces a minimum output, and every transaction carries a short deadline so it cannot be executed late.

**Input validation.** Addresses and amounts are validated before use, and wallet actions only ever apply to the requesting user's own account.

**Untrusted token names.** Anyone can name a token anything. Token names and symbols are cleaned before the bot shows them (no markup, links or @mentions), so a malicious token cannot plant a fake link inside an AssetClaw message.

**Signed bridge links.** "Bridge to Asset Chain" links sent by the bot carry an expiry and a 256-bit HMAC-SHA256 signature. The website verifies the link before showing a bot wallet as the receiver, so nobody can forge a link that swaps in their own address.

**Wallet Password.** Withdraw and key export need your Wallet Password, stored only as a slow, salted hash (scrypt). Repeated wrong tries lock Withdraw, Export and trading for a while. An exported key deletes itself from the chat after 60 seconds.

**Trade lock after a break.** If you haven't used the bot for a while, your first trade (or new automatic order) asks for your Wallet Password. This stops someone who gets into your Telegram account from spending your balance. Orders you already set keep running.

**Security alerts.** The bot sends you a separate alert when your key is exported, trading is unlocked, your password is locked after wrong tries, or a withdrawal is sent, with steps to take if it wasn't you.

**Emergency pause and outflow monitoring.** Withdrawals are monitored, and unusual activity alerts the AssetClaw team, who can pause all trading, withdrawals and bridge sends at once. Your orders wait during a pause; none are cancelled.

**Secrets and data.** The master encryption key and other secrets live in environment configuration, never in source control or logs; error logs never include what you typed. The bot and the backend each use their own database login with only the access they need, and the database is backed up every night, encrypted with a key kept offline.

## Post-quantum readiness

A large quantum computer would break today's public-key cryptography (ECDSA, RSA, elliptic-curve key exchange). It would only weaken symmetric encryption and hashes, which stay safe at 256 bits.

- **Encrypted connections:** assetclaw.xyz is served through Cloudflare with hybrid post-quantum key exchange (X25519 + ML-KEM-768) for browsers that support it. Our servers run Node.js 22 (OpenSSL 3.5) and offer the same hybrid key exchange on their own connections to databases, RPC providers and other services. This protects against traffic being recorded today and decrypted later.
- **Data and secrets:** bot wallet keys are encrypted with AES-256-GCM, and API keys, signed links and tokens use 256-bit random values, SHA-256 and HMAC-SHA256, all of which keep a safe margin against quantum attacks.
- **Signed data:** Markets API responses are signed with Ed25519, and with the post-quantum **ML-DSA-65** (NIST FIPS 204) on request. The Genesis 625 holder check is always signed with both, so partners can keep proof that stays verifiable after quantum computers arrive.
- **Wallet signatures:** connecting a wallet, signing for an API key and every on-chain transaction use ECDSA (secp256k1). This is how Asset Chain and every EVM blockchain work, and it is **not** quantum-safe. It will change only when Asset Chain and Ethereum adopt post-quantum accounts; AssetClaw will follow when they do.

## Third parties

AssetClaw builds on infrastructure we do not control. We cannot guarantee their security or availability:

- **Asset Chain:** the RWA Native bridge contracts and the bridge orchestrator that signs claims. When its validators stop signing, claims wait until signing resumes; the website shows a notice and the status page tracks it.
- **SilentSwap:** routing for Privacy and Standard swaps. Approvals and in-transit funds follow SilentSwap's own design. SilentSwap has published security audits by [Halborn](https://www.halborn.com/audits/silentswap/v2---cps--gateway-3179a0), [Hacken](https://hacken.io/audits/silentswap/) and [CertiK](https://skynet.certik.com/projects/silent-swap).
- **Wallets, blockchain RPC providers, decentralized exchanges and price sources.**
- **Token contracts.** A token's contract is written by its own creators and may behave maliciously regardless of our safeguards. Always do your own research before trading a token.

## Reviews

We run regular internal security reviews of the website, backend and bot, covering transaction building and signing, wallet handling, access control, secrets and endpoints. An internal review was completed on 28 October 2026, and its findings were fixed or tracked before the Genesis 625 launch. A cryptography review on 4 December 2026 moved our servers to post-quantum key exchange, lengthened API keys and signed links to 256 bits, and confirmed the remaining public-key exposure is limited to blockchain wallet signatures (see above). A bot and infrastructure review on 4–5 December 2026 added the trade lock, security alerts, the emergency pause, encrypted backups and least-privilege database access, and a website review on 6 December 2026 checked every transaction and message the website asks users to sign.

This document describes our practices. It is not a warranty, and it is not a substitute for a formal third-party audit. Trading and bridging digital assets carries risk, including total loss.
