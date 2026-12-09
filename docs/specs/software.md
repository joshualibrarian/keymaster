# KeyMaster – Software Specification

**Version:** 0.3 (Draft)
**Status:** Design-in-progress

This document describes what KeyMaster's firmware and software must do, and how the work divides between its two processors. It is deliberately a description of capabilities, not an implementation: languages, libraries, protocol stacks, on-disk encodings, and interface layouts are the engineering partner's to choose (see the [engineering brief](../engagement.md)). Security properties referred to here are defined in the [security spec](security.md); the hardware is in the [hardware spec](hardware.md).

---

## Architecture

Two processors, kept deliberately separate:

| | Security MCU | Application processor (AP) |
|-|--------------|----------------------------|
| **Power** | On whenever the device has power | Powered only when needed, switched by the MCU |
| **Runs** | Small, auditable firmware; no general-purpose OS | Linux |
| **Owns** | Keypad, display, device secret, PIN entry, all vault cryptography, attempt cap and wipe, clock, tamper response | Encrypted store, sync, vault presentation to trusted hosts, inline encryption of external drives, optional local web management |
| **Presents to a host** | Smart card (CCID: OpenPGP, PIV), keyboard (HID), passkey authenticator (FIDO2) | USB Ethernet (link-local only) and storage, alongside the MCU's functions |

The MCU is the root of trust and works alone: on a smart-card reader's power, or on any host that should see only the minimum, the AP stays off. The AP never holds root keys (see the security spec's Trust Zones). How the two processors talk to each other is the partner's choice.

---

## Operating Modes

A mode describes what the host is allowed to see.

| Mode | Host sees | AP | When |
|------|-----------|----|------|
| **Minimal** | Smart card, keyboard, passkey; no storage | Off | Every host before unlock; any host the unlocked profile has not authorized; power-limited sources such as a smart-card reader |
| **Composite** | Minimal functions plus vault, storage, and network | On | After unlock, on a host the profile has authorized, with adequate power |
| **Backup (headless)** | Only the authenticated sync port; the vault stays **locked** | On | A designated backup that is powered and connected |

Headless sync is deliberate: a backup in a safe or a drawer must stay current without anyone entering a PIN. It moves only ciphertext, authenticated by device certificates rather than anything PIN-derived, and exposes nothing else: no web UI and no management services, the smallest possible surface for an always-on unit.

---

## Security MCU Firmware

- **Unlock.** Physical-only PIN or pattern entry; PIN-derived lookup of the profile; attempt counting, escalating delays, and a wipe at the cap (security spec, PIN Protection).
- **Vault cryptography.** All encryption and decryption of vault objects, sealing and opening of recipient bags, and key wrapping happen here, in the MCU's secure world.
- **Smart card (CCID).** An OpenPGP card for SSH and GPG signing, decryption, and authentication; PIV for interoperability with existing smart-card logon.
- **Keyboard auto-type (HID).** Types a chosen credential into whatever has focus. It must account for the host's keyboard layout (a fixed key code is not a fixed character on non-US layouts) and allow typing speed to be tuned for reliability.
- **Passkeys (FIDO2 / CTAP2).** A standard FIDO2 authenticator on its own HID interface, with discoverable credentials and on-device user verification. It runs on the MCU alone, so passkey sign-in works on an untrusted host with the vault never exposed. Passkeys are stored as ordinary vault entries, so they inherit profiles, deniability, sync, and backup, which phone-bound and most token-bound passkeys lack. Open implementations such as OpenSK and the SoloKeys firmware are useful references.
- **Display and confirmation.** The e-paper UI handles unlock, entry selection, TOTP codes, and confirmation: every signature, share, and pairing is approved on the device.
- **Time, tamper, and power loss.** Maintains the clock under the time-trust rule (see Timekeeping) and wipes or clears keys as the security spec's Tamper Response requires.

Wallet seeds and keys are stored as vault entries from the start. On-device transaction review and signing for specific blockchains is a later firmware workstream, not part of v1.

---

## Application Processor Software

- **Encrypted store.** Holds the object store and handles its replication, without ever seeing root keys.
- **Vault presentation (Composite mode only).** On a host the unlocked profile has authorized, a small helper app mounts the vault as a filesystem, talking to the device over the USB Ethernet link. The device serves decrypted content on demand, and nothing is written to the host's disk as a mounted volume. The vault is **not** exported as raw USB mass storage, which would force plaintext onto a host-visible volume.
- **Sync** (see below).
- **Inline encryption of external drives.** A drive on the downstream port is encrypted and decrypted in transit by the AP's hardware crypto engine, at line rate, using keys the AP's software cannot read.
- **Local web management (optional).** Served over the USB Ethernet link, only while unlocked in Composite mode, with sensitive actions confirmed on the device.
- **Network hygiene (required).** The USB Ethernet interface advertises link-local scope only, and **never a default route or DNS server**. A USB device that offers itself as a route is indistinguishable from the PoisonTap attack class and would rightly be flagged by enterprise security tools; refusing to do so is also a selling point for IT.

---

## Vault Storage

The vault is an encrypted object store on dedicated flash, in the "object-soup" format defined in the security spec's Deniability section: uniform encrypted objects with no plaintext metadata, one device-wide salt, PIN-derived lookup of profile roots, anonymous recipient bags, and random fill. Two consequences for software:

- **Garbage collection is conservative.** Unlocked as one profile, the device cannot see the others, so it deletes only objects the current profile clearly owns.
- **Everything per-profile lives in the store**, including groups, host policies, and profile settings. Device-wide configuration outside the store carries nothing per profile.

Entries hold the familiar fields (title, username, password, URL, notes, tags, TOTP seed, attachments, history) and are organized into groups. The concrete encoding is the partner's choice; staying close to the KeePass `.kdbx` model (see Host Software) is a useful constraint.

---

## Sync

A backup replicates whenever it is **powered and reachable**, and catches up the next time it connects. The expected setup is a backup that stays at home, always on, while the primary travels with its owner. There is no radio, so each unit reaches a network by wire:

1. **Direct, KeyMaster to KeyMaster,** over USB-C. No network needed.
2. **Through a computer** running the helper, which relays the sync protocol, and only that, between the device's point-to-point USB link and the network. It is not a general internet gateway.
3. **Standalone on the network** through a USB-C Ethernet adapter, with wall power on the other port: a network node with no computer involved. A single Power-over-Ethernet cable into a safe makes a natural backup dock.

Units need not share a network. An owner can choose to make a backup **reachable from the internet** (for example, through a forwarded port on a home router), so the primary keeps it current from anywhere it is connected. How a backup is made reachable, and how units find each other, is the partner's to design.

The protocol must be:

- **Mutually authenticated and encrypted,** between units that have paired with each other. An internet-reachable backup answers nothing else.
- **Ciphertext only.** A locked unit cannot read what it stores, so it replicates the store without interpreting it.
- **Incremental,** transferring only what changed.
- **Honest about conflicts.** Concurrent edits to the same entry on two units are reconciled on an unlocked unit and shown to the owner rather than silently dropped; deletions propagate.

---

## Pairing and Sharing

Pairing your own backup and sharing with another person rest on the same primitive: **seal to a public key.** Each profile has an X25519 keypair (security spec, Entry Encryption).

- **Private contacts, no directory.** A recipient's public key is kept privately inside your unlocked vault as a contact. Nothing about who can receive is published, and you must unlock to share. A hidden profile that never pairs never exposes its key.
- **Pairing channels.** KeyMaster has a display but no camera, so it can show a QR code but not read one:
  - KeyMaster to KeyMaster: plug one into the other (the primary method).
  - KeyMaster to a phone or computer: show a QR code for the other side's camera.
  - Remote: over the sync transport.
- **Man-in-the-middle defense.** Both sides display a short code derived from the exchanged keys; the people involved check that the codes match and confirm on each keypad.
- **Sharing.** Unlock, pick an entry, pick a contact, confirm. The entry's key is sealed to the contact's public key and delivered as an opaque blob, asynchronously, over the sync link or any untrusted relay. Sharing with a group seals to each member.
- **Rotation.** If a contact replaces a key or loses a device, re-pairing updates the contact, and shared entries are sealed again.

How a profile's own key material is established on a paired unit is the open item in the security spec's Key Hierarchy.

---

## Timekeeping

KeyMaster keeps wall-clock time so TOTP works anywhere, despite having no battery. Time is acquired opportunistically and degrades gracefully:

1. **A supercapacitor-backed clock:** the primary source, holding time for weeks unpowered.
2. **Network time,** when the AP is networked.
3. **The helper app,** which supplies the host's time when it connects.
4. **A best-effort host query:** one quiet request over the point-to-point link, made only when the owner asks for a TOTP code and the clock is unknown. Anything chattier would look like an implant to the host's security tools.
5. **Manual entry** on the keypad after long dormancy.

Host-derived time is **untrusted**: it may drive TOTP display only, never security timers (security spec, Time Trust).

---

## Host Software

- **Helper app and command-line tool** for Windows, macOS, and Linux: authorizing a computer for a profile, mounting the vault, relaying sync, import and export.
- **Browser integration:** autofill, saving new logins, passkeys.
- **SSH and GPG** through the smart-card interface with standard agents, or a PKCS#11 module.
- **KeePass-family compatibility** (an example integration, not yet committed). The `.kdbx` format is the common interchange for KeePassXC on the desktop and KeePassDX, KeePassium, and others on mobile. Supporting it, by import and export or by a live `.kdbx` view over the mounted vault, lets KeyMaster piggyback on a mature client ecosystem (browser extensions, mobile autofill) instead of rebuilding it. Which managers to support officially is an open decision.
- **Import** from common password managers.

---

## Updates

- Firmware for both processors is signed, verified before it runs, and installed to an inactive slot, with automatic rollback if the new image fails to come up.
- Anti-rollback prevents downgrades to older, vulnerable versions.
- Release signing requires a threshold of independent keys, so no single key holder can ship firmware.
- Updates arrive over USB from a host, or over the device's own wired network connection; there is no radio.

---

## Left to the Engineering Partner

Languages and libraries; the link between the processors; the exact USB gadget composition; the sync protocol stack; the on-disk encoding and entry format; the Linux distribution and board support package; the host-software stack. Which features ship in which release follows the roadmap in the [README](../../README.md).
