# KeyMaster – Security Specification

**Version:** 0.3 (Draft)
**Status:** Design-in-progress

This document describes what KeyMaster protects, against whom, and how. It states the principles and the key structure precisely enough to be reviewed and attacked; exact parameters, formats, and protocols are for the engineering partner to fix (see the [engineering brief](../engagement.md)).

Diagrams: [key derivation and sharing](../diagrams/crypto-flow.png), [threat model](../diagrams/threat-model.png).

---

## Security Goals

1. **Confidentiality:** secrets are readable only with this device and the correct PIN.
2. **Integrity:** tampering with stored data is detected.
3. **Deniability:** hidden profiles cannot be proven to exist, or counted.
4. **Isolation:** unlocking one profile reveals nothing about another.
5. **Recoverability:** losing or wiping a unit does not cost the owner their data, provided they keep the backup the product ships with.

**Non-goals:**

- Defeating a nation-state lab that attacks the silicon directly (T4 below).
- Remote attestation: the device does not prove its internal state to remote services.
- DRM or copy protection: owners can export and back up their data freely.

---

## Threat Model

| Level | Adversary | Capabilities | In scope? |
|-------|-----------|--------------|-----------|
| **T1** | Casual thief | Physical possession, no technical skills | Yes |
| **T2** | Skilled attacker | Physical possession, software tools, public exploits | Yes |
| **T3** | Resourced attacker | Custom hardware, JTAG, logic analyzers, glitching | Partially |
| **T4** | Nation-state lab | Chip decapping, FIB, unlimited resources | No |

| Attack | Mitigation |
|--------|------------|
| Stolen or lost device | PIN required; hard attempt cap with self-wipe; no offline attack, because the device secret cannot be extracted |
| Shoulder surfing | Recessed, touch-only keypad; optional pattern entry |
| Coerced unlock | Duress and travel profiles; hidden profiles cannot be proven to exist |
| Malicious host | Crypto and root keys stay on the device; an untrusted host sees only smart-card, keyboard, and passkey functions |
| Malicious USB (BadUSB and similar) | Minimal USB surface; signed firmware |
| Network attacker against an internet-reachable backup | Only the sync port is exposed, it answers only the owner's paired units, and it carries only ciphertext |
| Firmware tampering | Secure boot, signed updates, anti-rollback |
| Debug access | Debug ports disabled and locked in production |
| Side channels (timing, power, EM) | Constant-time crypto, randomized operation order |
| Fault injection (glitching) | Glitch detection, redundant checks on every security decision |
| Opening the case, cold boot | Tamper detection wipes the device secret; keys are cleared from RAM on power loss |

**Out of scope:** decapping, microprobing, focused-ion-beam edits, and other attacks that need lab equipment beyond roughly \$100k; social engineering beyond what a duress profile can deflect.

---

## Key Hierarchy

```
PIN ──► Argon2id (tuned to the security MCU) ──► Profile Key (PK)
PK + Device Root Secret (DRS) ──► HKDF ──► Key Encryption Key (KEK)
KEK unwraps ──► Master Vault Key (MVK), one per profile
MVK protects ──► the profile's objects, including its X25519 private key
Each entry ──► a random Data Encryption Key (DEK), sealed to each recipient's public key
```

| Key | Origin | Where it lives |
|-----|--------|----------------|
| **PIN** | Typed on the keypad | Never stored; cleared once PK is derived |
| **Salt** | Random, one per device | Flash; a single device-wide value, never one per profile |
| **DRS** | Random, at setup | Secure element (Pro) or split across MCU stores (base); never leaves the security core |
| **PK** | Argon2id(PIN, salt) | Never stored |
| **KEK** | HKDF(PK, DRS) | RAM, only while unlocked |
| **MVK** | Random, per profile | Wrapped by the KEK, inside the profile's root object |
| **Profile keypair** | X25519, per profile | Private key inside the profile root |
| **DEK** | Random, per entry | Sealed to each recipient's public key |

- **Two factors.** Unlocking needs the PIN *and* this device's secret. A copy of the flash gives an attacker nothing to guess against.
- **Isolation.** Each profile has its own MVK and keypair. No key is shared between profiles, and none can be derived from another.
- **One device-wide salt.** A salt per profile could be counted, and would leak the profile count. Precomputation is prevented by the device secret instead.

> **Open design item: profile keys across paired devices.** The KEK that unwraps a profile's MVK depends on that profile's PIN *and* on one unit's own DRS, so a second unit cannot open objects replicated to it from the first. Establishing a profile's key material on a paired unit is therefore part of the pairing ceremony, and this document does not yet fix the construction. Sealing to a public key (see Entry Encryption) is the intended basis, since it already makes sharing work across devices, but the pairing protocol, and what it implies for the PIN on the second unit, is an open item to settle with the engineering partner.

---

## PIN Protection

### Hardware-Enforced Limits, Not Slow Math

KeyMaster's PIN security comes from **hardware**, not from making key derivation computationally heavy. This is the model hardware tokens, secure enclaves, and chip-and-PIN cards use: a short PIN is safe because the hardware allows only a few guesses and the device secret cannot be read out for guessing elsewhere. In order of importance:

1. **A hard attempt cap.** After a configured number of wrong PINs (default 20) the device **wipes** its secret rather than just locking. An attacker gets N tries in total, not N per second. The counter lives where it cannot be reset without destroying the secret, and it must survive power being cut in the middle of an attempt.
2. **An un-extractable device secret.** Unlock mixes the PIN with the DRS, so there is **no offline attack**: copying the vault to a fast machine is useless without a secret the chip will not give up.
3. **Erase on attack.** Opening or probing the device wipes the secret before it can be reached (see Tamper Response).
4. **Physical-only entry.** The keypad has no programmatic input path, so guesses happen by hand, at human speed.
5. **Backstop stretching.** The PIN still runs through Argon2id, with parameters tuned to the chosen security MCU (about one second within its on-chip RAM). This is defense in depth if a hardware protection fails, not the primary barrier.

**The trade-off:** this turns a math problem into a physical-security problem. That suits almost everyone, because physical attacks are costly, need the device in hand, and do not scale to millions of victims. It does rest on the quality of the secret storage and tamper resistance, which is why the Pro tier carries a secure element and tamper mesh, and why **aggressive self-wipe is acceptable only because a KeyMaster's data always lives on at least one paired backup or in recovery shares** (see Key Recovery). A wiped unit costs the owner a replaceable device, not their secrets.

### Wrong PINs and the Cap

Profiles are found *by their PIN* (see Deniability), so the device holds no list of valid PINs to check against. A PIN that opens nothing is simply an attempt that found no profile, and every such attempt counts toward the cap. Wrong attempts also bring escalating delays (seconds, then minutes, then hours), timed on the device's own clock and never on host-supplied time (see Time Trust). The cap, the delays, and the reset policy are set at setup and can be changed later behind elevated unlock.

The numbers: against a uniformly chosen 6-digit PIN and the default cap of 20, a random guesser succeeds about 1 time in 50,000; with 8 digits, about 1 in 5 million. Because the cap, not the PIN's entropy, does the work, owners can choose PIN length for memorability and for resistance to being watched, rather than to outlast a guessing machine.

### Compared With MCU-Only Tokens

Existing MCU-based tokens already use this model (the OnlyKey, for example, wipes after a fixed number of failed PINs). KeyMaster takes the same approach and strengthens the dimensions where a bare-MCU token is weakest:

| Dimension | Typical MCU-only token | KeyMaster |
|-----------|------------------------|-----------|
| Device secret | MCU flash protection only | **Base:** split across separate MCU stores, so no single read-out wins. **Pro:** a secure element that never emits the secret |
| PIN to key | Often a single hash | Memory-hard KDF as a backstop under the hard cap |
| RNG | Sometimes collected or analog entropy | Required hardware TRNG with health testing |
| Deniability | Second-profile schemes | Arbitrary hidden profiles, count stored nowhere |
| Tamper | Tamper-*evident* potting | Tamper-*responsive* wipe, plus a mesh on Pro |
| Backup | A single encrypted export file | Paired sync, threshold recovery shares, and encrypted export |
| Key capacity | Fixed key slots | Keys and passkeys as vault entries: effectively unlimited, synced, backed up |

For a reviewer: this is the established hardware-token model, strengthened on secret storage, entropy, deniability, and recovery, with a certification path planned from the start.

### PIN Entry

The keypad is recessed and capacitive: silent, readable by touch, and not visible from the side. An optional haptic tick confirms each registered touch for eyes-free entry; it is the same for every key, so it leaks no key values, but it does make the count and timing of touches observable to someone close by, so it can be switched off, including before unlock. Whether an owner thinks of their PIN as digits or as a traced pattern is their choice; the device stores neither, and treats the input as an ordered sequence of touches.

### Tiered Unlock

For a few high-consequence items, an owner can require a **second PIN** after the profile is unlocked. Elevated entries are protected by an Elevated Vault Key derived from that second PIN in the same way, and remain visible only as titles until it is entered. Typical elevated items: revealing wallet seeds, exporting a long-term signing key, authorizing a new paired device, and changing the elevation policy itself. This is defense in depth against someone who has obtained the profile PIN (by coercion or observation) but not the second one; it is not a new root of trust.

---

## Deniability: the "Object-Soup" Store

Deniability is the headline security property: an attacker who seizes the device, even one who compels a duress unlock and then images the flash, **must not be able to prove that other profiles exist, or count them.** That requires that nothing per-profile be stored in a countable form. KeyMaster stores everything as uniform, opaque objects:

- **Uniform objects, no plaintext metadata.** Every stored object (profile root, entry, group, attachment, passkey, or decoy) is a fixed-size-class encrypted blob. Its kind, identifiers, version, and timestamps exist only inside the ciphertext.
- **One device-wide salt**, not one per profile.
- **PIN-derived lookup.** A profile's root object is located and keyed by the PIN itself. Without the PIN there is no way to find or recognize it, a failed lookup looks the same as "no such profile," and no profile count is stored anywhere.
- **Anonymous recipient bags.** Shared entries carry a fixed-size, decoy-padded set of sealed keys with no profile identifiers (see Entry Encryption).
- **Random fill.** The store is filled with random data at setup, so it always looks full.
- **Per-profile settings stay inside the profile.** Host policies and other per-profile configuration live in that profile's objects. The little device-wide state outside the store (the salt, the attempt counter, device settings) carries nothing per profile.

The result is **effectively arbitrary hidden profiles**, bounded only by storage, with the count written down nowhere.

**The unavoidable trade-off, stated honestly:** you can have any two of {arbitrary count, perfectly hidden count, bounded storage}. Storage is physical, so perfect hiding of an unbounded count is impossible; this is the same wall TrueCrypt and VeraCrypt hidden volumes hit. KeyMaster takes arbitrary count and hidden count, and accepts a residual signal in total volume.

**Residual limitations:**

- **Volume, not count.** An attacker cannot count profiles but can estimate how much real data exists. A sparse duress profile on a heavily used device is a soft, non-provable hint; random fill and a plausibly full duress profile shrink it.
- **Changes between images.** An attacker who images the flash at two different times can see which regions changed, and may infer activity outside the profile they were shown. This is the classic multiple-snapshot weakness of hidden volumes; how far write patterns can blur it is an open item for the engineering partner.
- **Garbage collection must be conservative.** Unlocked as one profile, the device cannot see the others' objects, so it may delete only what the current profile clearly owns. Deleting "unreferenced" data would silently destroy hidden profiles.
- **Plausibility is the owner's job.** Duress profiles should be used now and then so their contents and timestamps look lived-in.
- **Observed attempts.** Someone watching can still count how many unlock attempts are made in front of them.

---

## Entry Encryption and Sharing

- Each entry is stored as opaque objects encrypted with an AEAD cipher (AES-256-GCM, or ChaCha20-Poly1305 where AES hardware is absent) under a random per-entry **DEK**.
- The DEK is **sealed to the X25519 public key** of every profile allowed to open the entry, including the owner's own. The seals sit in a fixed-size, order-randomized bag padded with decoys and carrying no profile identifiers. A profile finds its seal by trial decryption: the one whose authentication tag verifies is its own.
- **Sharing**, with another person or with another of your own profiles, is the same operation: seal the DEK to their public key. You hold contacts' public keys *privately*, inside your unlocked vault; there is no public key directory, so who can receive from whom is never enumerable, and sharing requires unlock. Because a sealed entry is opaque ciphertext, it can be delivered asynchronously over any transport.

```
Entry "GitHub"   (recipient bag: fixed size, order randomized)
  seal(DEK → my "personal" profile)       ← I can open it
  seal(DEK → my spouse's "family" profile) ← a shared contact
  decoy, decoy, ...                        ← indistinguishable random
```

- **Rollback.** Authenticated encryption alone does not stop an attacker replaying an older, still-valid object. Rollback resistance needs a monotonic counter (secure element) or an authenticated, monotonic index root.
- **Nonces** are never reused under one key. Random 96-bit nonces are within safe bounds for a vault's write volume; a per-key counter is preferred where practical.

The pairing ceremony that establishes a contact is described in the [software spec](software.md#pairing-and-sharing).

---

## Device Secret and Secure Element

The device secret is anchored at one of two tiers (see the [hardware spec](hardware.md)):

- **Base ("good").** The DRS is reconstructed from shares held in physically separate stores: the MCU's hardware-secret key (usable by its crypto engine but never readable by software), a share in read-protected flash, and a share in a second protected region. The shares are combined through the crypto engine, so no single read-out reveals the secret. The chip's public unique ID is not a secret and must never be used. The attempt counter lives in protected MCU memory, guarded by glitch detection and redundant checks. (Key splitting of this kind is used in shipping MCU-only tokens.)
- **Pro ("best").** A secure element holds the DRS and the attempt counter and performs the unlock derivation internally, so the secret never leaves it.

On both tiers, **no PIN or PIN verifier is stored anywhere**, on the secure element or off it; the secret is combined with whatever PIN-derived key is presented, and every attempt is counted. A successful unlock resets the counter, and that reset must not be forgeable by someone who controls the bus between the MCU and the secure element.

**Randomness** comes from a hardware TRNG feeding a DRBG, with continuous health tests per NIST SP 800-90B (the secure element's RNG where present). Collected or analog entropy schemes are not acceptable.

---

## Tamper Response

- **Opening the case** (both tiers) or **breaking the mesh** (Pro) **wipes the device secret**, powered by the supercapacitor so it completes even with no USB power. The result is the same as reaching the attempt cap: the local ciphertext is permanently unreadable, and the owner restores from the paired backup. On next power-up the display reports that a tamper wipe occurred.
- **Voltage or clock anomalies** (brown-out, oscillator failure, watchdog) clear keys from RAM and return the device to locked. They do not wipe, because ordinary unplugging produces brown-outs.
- **Power loss** clears keys from RAM before shutdown and leaves the display showing the locked state, which also defeats cold-boot attacks on memory.
- **False-positive discipline.** Tamper thresholds must tolerate real-world abuse (drops, cold, power dropouts, manufacturing tolerances) without triggering; shipped products have destroyed customer data this way. Aggressive tamper response is acceptable here only because the data always lives on a backup.

---

## Time Trust

KeyMaster keeps time with a supercapacitor-backed clock and refreshes it from whatever an environment offers, some of which is untrusted (see the [software spec](software.md#timekeeping)). The rule:

- **Untrusted time may drive TOTP display only.** A wrong clock makes codes fail, which is an inconvenience, not a compromise.
- **Security timers never run on host-supplied time.** Lockout delays use the device's own clock, so a host cannot skip them by moving its clock forward. The attempt cap counts attempts, not time, and is unaffected.

---

## Trust Zones

| Zone | Component | What it holds or does |
|------|-----------|------------------------|
| **0, most trusted** | Secure element (Pro); MCU secure world | DRS, KEK, MVK, profile private keys; the PIN during derivation |
| **1, trusted** | MCU normal world | Keypad, display, USB smart-card / keyboard / passkey functions, device state |
| **2, less trusted** | Application processor (Linux) | Encrypted store, sync, vault presentation, inline media encryption |
| **3, untrusted** | Host computer | Only what the current mode and the unlocked profile's host policy allow |

**Rules:**

- Root keys (DRS, KEK, MVK, profile private keys) never leave Zone 0. The PIN never leaves Zones 0 and 1.
- The application processor never holds root keys. It stores and syncs ciphertext. On a host that the unlocked profile has authorized, the security MCU decrypts entries on request and the application processor relays them to the host's helper app; this is the one path on which entry plaintext crosses Zone 2, and it exists only while unlocked on an authorized host.
- Keys for inline encryption of external drives reach the application processor's crypto engine only in hardware-wrapped form that its software cannot read.
- An untrusted or unrecognized host gets only smart-card, keyboard, and passkey functions. A locked backup exposes only its authenticated sync port.
- No debug access from Zone 3.

---

## Device Identity and Sync Authentication

Each unit has a device identity key (inside the secure element on Pro; derived from the DRS on base). An owner's units authenticate each other with mutual TLS using certificates they issue to one another during pairing, so a locked backup can sync ciphertext without anyone entering a PIN, and a backup reachable from the internet refuses everything else. Hosts identify themselves through the helper app; that identification is advisory and can only ever *relax* exposure for a profile that has explicitly authorized that host.

---

## Key Recovery

Hardware custody cuts both ways: a forgotten PIN or a wiped unit with no backup means the vault is gone, and any path that lets the owner recover is also a path an attacker might try. Recovery is therefore deliberate and explicit. Owners can combine tiers.

### Tier 1: Paired Units (default)

KeyMaster is sold in pairs. The two sync whenever they can reach each other, on a local network or, if the owner opts in, over the internet. A backup syncs while **locked** (it moves only ciphertext), so it can sit powered at home, in a safe or a drawer. It is as current as its last connection.

- **Handles:** a primary that is lost, stolen, damaged, or wiped. The backup becomes the primary; a replacement is paired as the new backup.
- **Does not handle:** a PIN forgotten on every unit, or every unit lost at once.

How a profile's keys reach the paired unit is the open design item under Key Hierarchy.

### Tier 2: Additional Units

More single units, kept in other places (a safe-deposit box, a relative's house, an office safe), add geographic dispersion. They behave like Tier 1.

### Tier 3: Social Recovery (Shamir Secret Sharing)

For the catastrophic cases, an owner can create a **recovery key** and split it into N shares, any M of which reconstruct it (Shamir, 1979); fewer than M reveal nothing.

- **What the shares recover.** The recovery key opens a **recovery blob**: the covered profiles' MVKs, wrapped by the recovery key. The blob is ciphertext and can be stored anywhere. Shares recover *keys*; the *data* comes from any surviving encrypted copy of the vault, either a paired unit or an encrypted export. **Losing every KeyMaster is recoverable only with enough shares plus an export.**
- **Which profiles are covered is the owner's choice.** A profile left out stays deniable, but cannot be recovered this way. Like everything else, the blob must not reveal how many profiles it covers.
- **Shares on paper or on devices.** A share can be a short written recovery phrase, or it can live on a trusted peer's own KeyMaster behind their PIN, where their device can add its own release rules (explicit confirmation, a cooling-off period, notifying other share-holders).
- **A sensible default** is 3-of-5, spread across the owner's own safe, two trusted people, a separate secure location, and a professional (a lawyer or accountant) under a written arrangement, so no single category of compromise is enough.
- **Limits.** Shares must be stored safely; share-holders can collude, so choose them with that in mind. Social recovery is by design a way around the PIN: anyone with M shares and the data can restore the vault, which is the point, and the trade-off the owner accepts by opting in.

### Encrypted Export

An export is a snapshot of the vault's ciphertext that can be kept anywhere. It opens only with key material from a paired unit or the recovery key, **never a password alone**, so an export is not something an attacker can guess against offline. Exactly how exports are keyed follows from the open pairing item.

### Tier 4: Factory Reset

If nothing else was set up, a factory reset wipes the device and makes it usable again; the vault is lost. For a convenience vault that is an annoyance; for wallet seeds or long-term keys it is final, which is why the product ships as a pair.

---

## Validation

**Implementation expectations:**

- Constant-time cryptography; keys zeroized immediately after use; no key material in logs or debug output.
- An attempt counter protected against rollback and against power being cut mid-attempt.
- Secure boot, signed firmware, and anti-rollback; debug interfaces disabled in production.
- Hardware RNG with health tests.
- Strict, length-limited parsing of every input, with fuzzing of all parsers and protocols.

**Review before launch:**

- The key hierarchy and the deniability argument reviewed by an independent cryptographer.
- KDF parameters validated on the chosen MCU.
- Side-channel and fault-injection testing.
- An external penetration test, and evaluation of the secure element integration.

Canonical test vectors will be published once the KDF parameters and cipher choices are fixed to the chosen security MCU.
