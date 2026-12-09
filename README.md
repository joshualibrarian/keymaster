# KeyMaster
## Open Hardware Password Manager & Data Vault

*Note: "KeyMaster" is a working name; we're open to better suggestions.*

KeyMaster is a small, open hardware USB device designed to be the practical foundation for everyday secure identity: passwords, SSH/GPG keys, OTPs, wallet seeds, and personal data. It's batteryless, powered entirely by the USB port it plugs into, and aims to be both trustworthy and convenient, usable on any host from locked-down corporate desktops to borrowed laptops, phones, and even smart-card readers.

It is not just a password store. It is a secure interaction point for credentials, keys, and approvals: one device, under your physical control, where you log in, sign, authenticate, and hold your secrets.

**Status:** Concept and design stage, seeking funding and an engineering partner. We have a design and a plan, and are looking for the capital and the collaborators to turn them into hardware and firmware. If you are an investor or an engineering firm, this repository is written for you: start here, then follow the links below into the depth you need.

---

## Why This Exists

Our passwords, keys, and secrets are scattered across devices and services, and every common way of managing them falls short:

- **Browser and platform managers** (Google, Apple) tie your secrets to your most-attacked online account, lock them to one ecosystem, and cover only passwords, never your SSH/GPG keys, wallet seeds, or smart-card logins.
- **Cloud managers** (1Password, Bitwarden) put your vault on someone else's servers, to be trusted, subpoenaed, or breached.
- **Local managers** (KeePass) make syncing your problem, and a borrowed or locked-down computer locks you out.
- **Hardware tokens** (YubiKey, Ledger, Trezor) each do one slice, but none holds all of it and none adapts to an untrusted host.
- **Hardware password managers** (OnlyKey, USB Armory, and similar) come closest, but offer little or no display, limited storage, no easy backup, and interfaces built for tinkerers.

The result is everyday friction: you can't safely log in on a coffee-shop computer, a border agent can compel your whole digital life, work machines block the tools you need, and most people have no real backup strategy at all.

**KeyMaster is a single, open, trustworthy device that keeps every secret under your physical control and adapts to any environment.**

---

## The Opportunity

People have already proven they will pay for hardware that keeps their secrets off the network. Crypto hardware wallets are a \$350–450M market growing toward billions. Privacy phones routinely raise seven figures on crowdfunding (BraX3 raised about \$1.9M, the Librem 5 about \$2.1M). Flipper Zero turned a \$60K goal into \$4.8M and has sold over a million units. The broader privacy-technology market is projected to grow from about \$3.2B in 2024 to roughly \$28B by 2034.

Every one of those products solves a single slice, so security-conscious people carry several single-purpose devices. What no one has shipped is the integration: one device under the user's physical control that unifies credentials, keys, OTP, wallet seeds, passkeys, and context-aware host behavior. That gap is what KeyMaster fills. See the [full market analysis](docs/vision.md#why-the-market-is-ready) for sourced figures.

---

## Speaks the Language of Existing Smart Card Infrastructure

KeyMaster implements **USB CCID** and the PIV/OpenPGP card protocols, the standards the large installed base of smart-card infrastructure already expects. Readers, middleware, and smart-card logon just see a card.

- **Enterprise PKI:** organizations that have standardized on smart-card logon (defense contractors, financial institutions, healthcare) can provision KeyMaster from a self-run PKI **today**: issue it certificates, trust it, done.
- **Federal PIV / DoD CAC:** KeyMaster speaks the same protocols. Serving as one of those credentials takes issuer authorization plus formal **device certification** (FIPS 140-3, NIST PIV), a regulatory path rather than an infrastructure one. The hardware is designed to make that certification *achievable*; it's a roadmap ambition, not a v1 claim.

Where your organization already speaks smart card, KeyMaster speaks it too. Where your personal life needs a password manager, **passkey/FIDO2 authenticator**, TOTP generator, SSH-key holder, and a safe place for wallet seeds, it's all of those too, on the same device.

---

## The Killer Feature: Invisible Unlock

Every week you enter a PIN at a checkout terminal behind a flimsy plastic guard, while cameras record your keystrokes. KeyMaster is built so nobody has to see you unlock it at all. Two design choices make that possible:

- **A recessed capacitive keypad.** You unlock by touch alone, silently, with no visible keystrokes and no audible feedback, under a table or inside a pocket.
- **Female USB-C ports, not a male plug.** Most tokens (the OnlyKey, for example) plug straight into the host, so the device sits at the port in plain view. KeyMaster connects by cable, so it stays in your hand or pocket while you enter your PIN.

Profiles add a second layer: each unlock pattern reveals a different set of entries, a **duress pattern** opens a harmless decoy vault, and because the encrypted data is uniform, there is no way to prove other profiles exist. At a border crossing you unlock a travel profile, and your banking, crypto, and work credentials simply don't exist as far as anyone can tell.

---

## What We're Building

A compact USB-C device (~2" × 3") that draws power from whatever it's plugged into, with **no battery to charge or replace**. (A supercapacitor keeps its clock running for weeks unpowered, so TOTP works anywhere.)

**Physical design:** a 12-key recessed capacitive keypad (silent, usable by touch, optional haptic confirmation you can silence); an e-paper display (readable in sunlight, no glow, persists when unplugged); a durable metal shell built to take abuse and resist intrusion; two dual-role USB-C ports (either can face the host, and power passes through to your phone); and a MicroSD slot.

**What it holds and does:**

- Passwords, TOTP/HOTP seeds, SSH and GPG keys, certificates, API tokens, and wallet seeds
- **Passkeys / FIDO2:** phishing-resistant, and (uniquely) backed up and portable across your paired devices
- **On an untrusted computer:** smart card, keyboard auto-type, and passkey only. The vault never reaches the machine; only the credential you choose to use crosses.
- **On your own trusted computer:** the vault is served on demand through a small helper app and never written to the computer's disk, with KeePass-family (`.kdbx`) compatibility.
- **On a smart-card reader:** a low-power smart-card mode, through a planned adapter, for legacy systems.
- **Inline encryption of external drives:** plug a drive into KeyMaster and it encrypts and decrypts in transit at full speed.
- **Deniable profiles:** each PIN opens a different profile, and the device keeps no record of how many exist.

On-device review and signing of crypto transactions for specific chains is a later firmware addition, not v1. Storage covers a vault for 10,000+ entries with attachments, onboard flash for the system and tools (more on the Pro model), and MicroSD or external drives for bulk data.

---

## How It Works, Briefly

KeyMaster has two processors, and the split is deliberate. A small **security microcontroller** is always on: it handles the keypad, the display, the device secret, PIN entry, and the vault's cryptography, and it speaks smart card, keyboard, and passkey to the host. It runs on its own, even from a smart-card reader's power, physically separate from a **Linux application processor** that powers up only when needed: to serve the vault to a trusted computer, run backup sync, and encrypt external drives.

Unlocking takes your PIN, entered only on the device's own keypad, combined with a device secret that can't be read out of the hardware, so a copied vault can't be attacked offline. The hardware caps wrong guesses: too many, or a physical intrusion, and the device wipes its secrets, which is safe because your data also lives on your backup. Root keys never leave the security core. See the [hardware](docs/specs/hardware.md), [software](docs/specs/software.md), and [security](docs/specs/security.md) specifications.

---

## Sold in Pairs

The single biggest cause of lost credentials is "I meant to back up, but I never got around to it." KeyMaster addresses this at the point of sale: **the default purchase is a pair, not a single device**, at a meaningful discount over buying one, so every new user starts with a backup in hand.

The primary lives with you. The backup typically stays at home, always on: plugged into a home computer running the helper, or standalone on your network through a USB-C Ethernet adapter (even inside a safe, over a single PoE cable). The two sync whenever they can reach each other: plugged together, over your home network, or from anywhere over the internet if you choose to make the backup reachable. A backup syncs while still **locked**, moving only encrypted data, and catches up whenever it's next connected. Extra units, at a relative's house or in an office safe, work the same way.

Single units remain available, to replace a lost device or add a third backup, but new buyers are steered toward the pair. **KeyMasters are fungible paired devices, not single precious objects:** if one is lost or damaged, you buy a replacement, sync from the surviving twin, and you're whole again.

---

## What It Will Take to Build

Turning the design into a shipping product is a significant, multi-year hardware effort. A realistic path to a shipping v1 is roughly **\$4–7M over 24–36 months**: prototype, design-for-manufacture, baseline certification (FCC, CE, FIDO2), and a first production run. A lean effort that defers heavy certification could reach a pilot for around \$2–3.5M. Government-grade certification (FIPS 140-3, Common Criteria) in v1 would push the ceiling toward \$8–12M and add one to two years of queue, so we treat it as a later milestone.

**The near-term ask:** a seed raise toward the **\$4–6M** range funds the path to a self-certified v1 pilot. The fully certified, at-scale product realistically spans a seed round plus a Series A.

**Production funding:** once there is a manufacturable prototype, crowdfunding pre-orders (a natural fit for open hardware, via a platform like Crowd Supply) can fund the first production run and validate demand, complementing the equity raise.

We de-risk deliberately:

- **Inherited assurance.** The Pro tier anchors its device secret in a pre-certified secure element. That chip's multi-million-dollar evaluation is the silicon vendor's cost, not ours, and device-level certification builds on it rather than starting from scratch.
- **Ship on self-certification.** v1 targets FCC and CE self-declaration (no radio, so no costly RF path) plus FIDO2, with FIPS 140-3 and Common Criteria as funded fast-follows.
- **Honest about the risks.** The dominant ones are certification timelines, the depth of two firmware stacks, and the economics of a machined-metal device sold as a pair (see the [engineering brief](docs/engagement.md)). These figures carry contingency and will be replaced by a partner's quote.

**What it might sell for.** A small Linux computer plus a security core, an e-paper display, a keypad, and a machined-metal shell is a premium bill of materials, roughly **\$100–180 per device** at low volume. At the usual hardware markup (about 2.5–3× cost) that points to a launch price around a **\$500–900 pair** (single units ~\$300–500), falling toward a **\$300–500 pair** at production volume. That is closer to a mid-range phone than a \$50 token. The comps say the willingness-to-pay exists (people fund \$800 privacy phones and buy \$280 hardware wallets), but it has to be earned by the integration story: one device that does the work of a security key, a password manager, and an authenticator, holds your wallet seeds, and comes with a backup in the box. Validating that early is a standing priority.

---

## Development Roadmap

**Phase 0: Partnership and funding (current).** Find the capital and an engineering partner; build a community of early collaborators.

**Phase 1: Prototype.** A board with both processors; security-core firmware (PIN unlock, vault, smart card, keyboard, passkeys, self-wipe); pairing and direct backup sync, which land together with self-wipe because a wipe is only safe once a backup exists.

**Phase 2: Full device.** The vault on trusted computers, locked and networked backup sync, inline encryption of external drives, and host tools (helper, browser integration, KeePass-family compatibility).

**Phase 3: Production and certification.** Design for manufacture, enclosure tooling, FCC/CE/FIDO2, and a first production run, with FIPS 140-3 / Common Criteria as a funded fast-follow.

---

## Open Source and License

Everything KeyMaster itself creates (hardware designs, firmware, the vault format, host software) will be open, so anyone can audit it, build it, modify it, or fork it if the project goes sideways. Speaking standard formats and protocols (`.kdbx`, CCID, FIDO2, GPG, SSH) also lets KeyMaster piggyback on mature tools, like the KeePass family's browser extensions and mobile apps, instead of rebuilding them.

- **Hardware:** CERN Open Hardware Licence v2 (strongly reciprocal)
- **Firmware/Software:** GPLv3 or Apache 2.0 (TBD with engineering partner)
- **Branding:** the name and logo will be protected by trademark once the name is settled

The commitment to open source is non-negotiable. The only closed parts live inside third-party chips; see [LICENSE.md](LICENSE.md).

---

## Documentation

| Document                                   | Description                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------ |
| [Vision](docs/vision.md)                   | Product thesis, market context, and philosophy                           |
| [How It's Used](docs/scenarios.md)         | Everyday use and real-world scenarios                                    |
| [Engineering Partners](docs/engagement.md) | Scope of work, deliverables, and acceptance criteria for a build partner |
| [Hardware Spec](docs/specs/hardware.md)    | Hardware requirements                                                    |
| [Software Spec](docs/specs/software.md)    | Firmware and software architecture                                       |
| [Security Spec](docs/specs/security.md)    | Cryptographic design and threat model                                    |

---

## Get Involved

**Engineering firms:** we're seeking a hardware/firmware partner with secure-embedded experience. Start with the [engineering brief](docs/engagement.md), then open an issue and we'll take it from there.

**Security researchers:** the cryptographic design is the product at this stage, and we would rather have it attacked now than after silicon. See [SECURITY.md](SECURITY.md).

**Everyone else:** questions, use cases we should consider, and help with hardware, firmware, host software, documentation, and testing are all welcome. Open an issue.

Together, we can build a future where everyone has secure, convenient access to their digital identity without sacrificing privacy or control.
