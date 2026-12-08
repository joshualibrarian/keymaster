# KeyMaster – Hardware Specification

**Version:** 0.3 (Draft)
**Status:** Design-in-progress

This document sets out the hardware requirements an engineering partner needs to scope and quote KeyMaster. It defines the envelope (what the hardware must do and why) rather than the implementation.

> **A note on component choices.** Every specific part named below is an *existence-proof example* of a class that meets a requirement, not a mandated selection. Final silicon, passives, and mechanicals are the design partner's call, optimized for availability, cost, and their own experience.

---

## 1. Overview

KeyMaster is a USB-powered hardware password manager and data vault with:

- **Two processors in two power domains:** a small, always-on **security MCU** and a higher-power **application processor (AP)** running Linux. §4 explains why they stay separate.
- On-device PIN entry on a recessed capacitive keypad, and an e-paper display.
- Smart-card, FIDO2/passkey, and keyboard emulation.
- Encrypted vault storage, plus a hardware crypto path fast enough for line-rate encryption of external drives.
- An un-extractable device secret, and tamper response that wipes it on intrusion.
- No battery: power comes from the USB port, with supercapacitors for clean shutdown, tamper response, and timekeeping.

**Target:** a prototype-ready design package (schematics, PCB layout, enclosure CAD, firmware skeleton). See §12.

---

## 2. Physical Design

| Parameter  | Specification |
| ---------- | ------------- |
| Dimensions | ~2" × 3" × ~0.7" (50 × 75 × ~18 mm); final thickness is a mechanical-design decision, not a hard target |
| Weight     | Modest heft; the metal shell's mass is part of the physical-security story |
| Material   | Durable metal shell, polycarbonate bezel (see §8) |

- **Face A, keypad:** 12-key recessed capacitive pad in a 3×4 grid, each key inset so it can be found by touch alone; silent, with no mechanical switches.
- **Face B, display:** e-paper, roughly 2.7" to 3.5", with partial refresh for a responsive UI; the image persists with power removed.
- **Edges:** only the two USB-C ports and the MicroSD slot need edge access, plus a reinforced keychain point. Everything else is internal, so there is ample edge space.
- **Indicators:** one or two LEDs at the bezel edge for power and status.

**Mechanical integration.** The cavity holds a keypad electrode layer, the e-paper panel, and a logic board carrying both processor domains, the USB subsystem, storage, and the supercapacitors. This is a dense build: a small Linux computer plus a security core in a keychain-sized body. Expect modern packaging (HDI PCB, package-on-package or a compact system-on-module for the AP) and a deliberate component-height plan so tall parts clear the display and keypad planes.

---

## 3. Electronics Architecture

```
 USB-C A ──┐                    ┌──────────────────────────────────┐
           ├── Port / PD ───────┤ Security MCU (always on)         ├── keypad, e-paper
 USB-C B ──┘   switching        │  device secret, PIN, vault       ├── tamper sensors, RTC
                  │             │  crypto, CCID / HID / FIDO2      ├── vault flash
                  │             └───────────────┬──────────────────┘── secure element (Pro)
                  │                             │ power-gates,
                  │                             │ internal link
                  │             ┌───────────────▼──────────────────┐
                  └─────────────┤ Application processor (Linux)    ├── onboard flash
                                │  vault presentation, sync,       ├── MicroSD
                                │  inline encryption of drives     │
                                └──────────────────────────────────┘
```

With the AP off, the security MCU reaches the host on its own. With the AP on, both processors' functions reach the host together (behind an internal hub, or relayed through the AP: the partner's choice), so the host sees one coherent KeyMaster. The security MCU controls power to the AP.

---

## 4. Security Domain (Security MCU)

The low-power domain is the **security core**, and it is **architecturally non-negotiable**. It handles PIN entry, unlock, and all vault cryptography, and it must run **standalone**, with the AP completely powered off, on as little as a smart-card reader can supply (see §7). This is what lets KeyMaster act as a pure smart card or FIDO authenticator on a legacy reader or a power-starved host, and it keeps the small, auditable security domain **physically separate** from the large, network-facing Linux processor. Do not collapse this domain into the AP.

### MCU Class

| Requirement | Specification |
| ----------- | ------------- |
| Core        | Cortex-M33 class with TrustZone (or an equivalent secure world) |
| Crypto      | Hardware AES, ECC, and SHA acceleration |
| Secret      | A **true hardware-secret key** usable by the crypto engine but never readable by software (not merely a public unique ID) |
| Memory      | Enough on-chip RAM to run the PIN-stretch KDF (parameters are tuned to the part; see the security spec) |
| USB         | USB 2.0 device, carrying CCID, keyboard HID, and FIDO2 HID |
| Power       | The whole security domain within the smart-card-reader budget in §7 |

**Example parts** (verify the hardware-secret facility per part): STMicro STM32U585, NXP LPC55S69.

> **Device-secret note.** The Device Root Secret (DRS) must be anchored in something an attacker cannot read out. The chip's public "unique device ID" is **not** a secret and must not be used. Acceptable anchors are a dedicated secure element (best), or an MCU hardware-secret key facility. Treat this as a hard selection criterion.

### Real-Time Clock and Timekeeping Supercapacitor

The device must keep wall-clock time across power removal so that **TOTP works on any host**. Because it has no battery, a **dedicated supercapacitor** backs an ultra-low-power RTC (RV-3028 class, drawing tens to hundreds of nA), sized for **weeks** of retention. The practical limit is the supercapacitor's own leakage, not the RTC's draw, so a low-leakage part is preferred and the retention target should be validated against a real leakage budget. Firmware refreshes the time opportunistically (see the software spec).

### Device Secret: Two Tiers

The device secret and the attempt counter live in tamper-resistant storage, at one of two tiers (see §10):

- **Base, "good":** the secret is **split across physically separate stores** (the MCU hardware-secret key, plus shares in locked flash and a second protected region), so no single memory read-out reveals it, with case-open tamper detection.
- **Pro, "best":** a dedicated **secure element** stores the secret and performs the unlock derivation *internally*, so the secret never leaves it, plus an active tamper mesh.

| Secure element (Pro) | Requirement |
| -------------------- | ----------- |
| Interface     | I2C or SPI to the security MCU |
| Certification | Common Criteria EAL5+ / FIPS-validated preferred (supports §12.1) |
| Function      | Holds the device secret and attempt counter; performs the derivation internally; active tamper detection and zeroization |

**Example parts:** NXP EdgeLock SE05x, STMicro ST33, Infineon SLE78. A PUF (a secret derived from manufacturing randomness, so nothing is stored to extract) is an option worth evaluating, not a requirement.

### Vault Storage

| Component | Size       | Purpose |
| --------- | ---------- | ------- |
| SPI-NOR   | 16–32 MB   | Security MCU firmware, bootloader, recovery |
| SPI-NAND  | 128–512 MB | Encrypted vault store (wear-leveled in firmware) |

---

## 5. Application Processor Domain

The AP runs Linux for vault presentation, sync, the composite USB functions, and **line-rate bulk encryption**: KeyMaster can act as an inline encrypting bridge for an external drive (plug a drive into the downstream port, and every byte is encrypted or decrypted in transit by the AP's hardware crypto engine). That capability, not the small vault, sets the AP's performance floor.

| Requirement | Specification |
| ----------- | ------------- |
| Core        | Quad Cortex-A53 / A55 class or better, Linux-capable |
| RAM         | 512 MB or more |
| USB         | **USB3 class**, ideally **two** dual-role controllers (one host for the external drive, one device for the upstream host) |
| Crypto      | Hardware AES engine with a **software-invisible key path** (keys usable by the engine but never exposed to the OS) |
| Secure boot | Verified boot with a documented, mainline-supported chain |
| Linux       | Mainline kernel support; long-term industrial availability |
| Power       | Fully power-gated by the security MCU |

**Example parts** (verify USB3 controller count, the invisible-key facility, mainline status, and availability horizon):

- **NXP i.MX 8M Plus:** two USB 3.0 dual-role controllers, CAAM crypto with keys invisible to software, strong mainline support, long industrial availability.
- **NXP i.MX 95:** newer, with an on-die secure enclave; the strongest security pedigree.
- **Rockchip RK3568:** best cost to capability; a consumer-grade secure-boot ecosystem and shorter availability guarantees.
- **STMicro STM32MP25:** Cortex-A35 plus an integrated M33, mirroring the two-processor model on one die; a consolidation option that gives up the physical separation in §4.

> **Why not a cheap USB 2 AP?** Presenting fast encrypted external storage to a host needs a USB3 device controller in the AP itself; adding speed with a bridge chip would move the data outside the AP's encryption path. The everyday vault is small and runs fine at USB 2.0.

### Onboard and Removable Storage

| Component    | Size | Purpose |
| ------------ | ---- | ------- |
| UFS or eMMC  | 8–16 GB base; higher capacity on Pro, in the same footprint | Linux, tools, read-only rescue image, onboard user capacity |
| MicroSD slot | Up to 1 TB | User data and encrypted partitions |

UFS is preferred for SSD-class speed in the same solder-down footprint; eMMC is an acceptable fallback where the chosen AP lacks a UFS controller or cost and availability favor it. Larger or faster storage goes on an external drive through the encrypting bridge.

---

## 6. USB Subsystem

Both USB-C ports are **fully dual-role in data and in power**, and several uses depend on that. Data role and power role negotiate independently under USB-C, so all of this holds regardless of data speed:

- Either port can be **upstream** (KeyMaster as a device to a host) or **downstream** (KeyMaster driving a peripheral).
- **Phone with power pass-through:** plug into a phone (KeyMaster is a data device to the phone) while a wall charger on the other port powers KeyMaster **and** charges the phone through it. Phones have one port, so this is how KeyMaster coexists with charging.
- **Standalone on a network:** KeyMaster drives a USB-C Ethernet adapter on one port while taking wall power on the other, giving a self-contained networked backup with no computer involved.
- **KeyMaster to KeyMaster:** two units connect directly for pairing and sync.

This takes per-port PD controllers (TI TPS6598x or Infineon CCG class), a USB3-class hub or equivalent, and switching for role selection and failover.

| Power delivery | Requirement |
| -------------- | ----------- |
| Sink           | 5 V / 3 A minimum, PD negotiation for more; a **≥30 W** input is recommended when charging a phone through the device |
| Source         | 5 V / 1.5 A to a downstream peripheral; more to a phone when input headroom allows |
| Charge-through | The phone receives the input power *minus* KeyMaster's own draw; state the budget in the PD design |

> With only phone power (no wall supply), KeyMaster runs the security domain alone: smart card, keyboard, and passkey. Storage and sync need an adequate powered source.

---

## 7. Power Management

| Domain     | Contents | Control |
| ---------- | -------- | ------- |
| Always-on  | Type-C/PD controllers, RTC and its supercapacitor | Enabled when VBUS is present; RTC held by supercap when unpowered |
| Security   | Security MCU, secure element, display, vault flash | On whenever powered |
| High-power | AP, USB hub, onboard flash, MicroSD | Load-switched by the security MCU |

| State      | Active | Current (target) | Trigger |
| ---------- | ------ | ---------------- | ------- |
| Off        | RTC on supercap only | nA | No VBUS |
| Low-power  | Security domain | ≤ ~60 mA | Default on plug-in; smart-card reader or phone power |
| High-power | Everything | 200–500 mA+ | Adequate power, after unlock (inline crypto can push higher) |
| Sleep      | MCU idle, display persists | < 1 mA | Idle timeout |

> The low-power budget is set by the weakest supported source: an ISO 7816 smart-card reader supplies on the order of 60 mA, so the whole security domain must work within that envelope.

**Energy storage:** one supercapacitor (on the order of 1–2 F) carries a clean shutdown, the e-paper's final refresh, and **completing a tamper wipe with USB power removed**; a separate low-leakage supercapacitor holds the RTC for weeks.

---

## 8. Enclosure

The enclosure is a physical-security component, not just a case: built to take real-world abuse and to resist intrusion.

| Component   | Material | Notes |
| ----------- | -------- | ----- |
| Shell       | **Durable metal** | Hard to cut, drill, or pry; corrosion-resistant; meaningful mass. Stainless steel, hard-anodized aluminum, or similar; the alloy is an engineering decision |
| Upper bezel | Polycarbonate or glass-filled nylon | Display window; RF-transparent for a possible future radio |
| Gaskets     | Silicone or EPDM | Sealing toward the IP target |

> **Material choice interacts with thermal design.** The AP doing line-rate crypto dissipates real power. Stainless steel resists intrusion best but conducts heat about 15× worse than aluminum, so it needs an internal heat spreader carrying AP heat to a deliberate surface; aluminum dissipates better but is softer. Either way, plan an internal thermal path and treat the hardness, thermal, and cost trade-off as part of enclosure design.

| Environmental | Target |
| ------------- | ------ |
| IP rating      | IP52 minimum, IP67 goal |
| Operating temp | 0 °C to 45 °C |
| Storage temp   | −20 °C to 60 °C |
| ESD            | IEC 61000-4-2 Level 4 |

**Tamper response:**

- Case-open detection on both tiers; an active tamper mesh around the secret store on Pro.
- On a tamper event the device secret is wiped, powered by the supercapacitor so it completes without USB power.

> **False-positive discipline (design requirement).** A tamper response destroys key material, so thresholds must tolerate drops, cold, power dropouts, and manufacturing tolerances without triggering; shipped products have destroyed customer data this way. Aggressive tamper response is acceptable here **only because a KeyMaster's data always lives on at least one paired backup or in recovery shares** (security spec, Key Recovery). If a unit wipes, from a real attack or a false trigger, the owner restores from the backup and replaces the hardware.

---

## 9. Keypad and Haptics

The keypad is 12 capacitive keys (self-capacitance preferred), sensed by the MCU's touch controller or a dedicated touch IC, with recessed key areas under a silicone overlay or flush window. Input is any sequence of touches, so owners can treat their PIN as digits or as a traced pattern.

**Optional haptic confirmation.** A capacitive keypad gives no tactile feedback, which makes it easy to drop or double a touch during eyes-free entry (in a pocket, under a table). A single LRA actuator under the keypad, driven from the security domain, can give a light tick on each *registered* touch. The tick must be **identical for every key**, so it reveals nothing about *which* key was touched; it does make the count and timing of touches observable to someone nearby, so it must be adjustable down to fully off, including a silent mode set before unlock.

---

## 10. SKU Matrix

The two SKUs differ mainly in the **tier of physical secret protection**: a "good" and a "best" tier of the same security model.

| Feature                    | KeyMaster ("good") | KeyMaster Pro ("best") |
| -------------------------- | ------------------ | ---------------------- |
| Security MCU               | Yes | Yes |
| Device-secret anchor       | Split across MCU hardware key, flash, and a second protected store | **Secret internal to a secure element** |
| Tamper detection           | Case-open | Active mesh + case-open |
| RTC + timekeeping supercap | Yes | Yes |
| Vault flash (SPI-NAND)     | 128 MB | 512 MB |
| Onboard storage            | 8–16 GB | Higher capacity, same footprint |
| MicroSD                    | Yes | Yes |

Both SKUs share a PCB; Pro populates the secure element, adds the tamper mesh, and fits larger flash. Both are sold, and strongly recommended, **as pairs**. Pricing lives in the README's *What It Will Take to Build*.

---

## 11. Firmware

Firmware and software requirements are in the [software spec](software.md); the security properties they must deliver are in the [security spec](security.md).

---

## 12. Development Deliverables

**Phase 1 deliverables:**

1. Schematic (KiCad or Altium)
2. PCB layout (Gerbers, drill files, assembly drawings)
3. Bill of materials with alternates and sourcing notes
4. Enclosure CAD (STEP)
5. Firmware skeleton (bootloader, drivers, basic vault operations)
6. Test procedures (power-on, USB enumeration, flash verification)

**Budget.** The capital picture, from prototype through certification and a first production run, is in the README's *What It Will Take to Build*. A secure, dual-processor device with on-device crypto, secure boot, smart-card and FIDO2 emulation, an e-paper UI, and tamper response is a substantial firmware effort; we would rather receive an honest quote than an optimistic one.

### 12.1 Certifiability as a Design Goal

v1 is not expected to carry formal certification, but the hardware should be **designed so that certification (FIPS 140-3, NIST PIV, Common Criteria) is achievable in a later revision**, keeping government and enterprise programs open without reworking the platform. Cheap to plan for now:

- A certified secure element for the device secret (Pro).
- A clean crypto-module boundary around the security domain.
- Only standards-approved algorithms, with validated implementations.
- A hardware RNG with health testing per NIST SP 800-90B.
- Tamper response mapped to the physical-security levels certification expects.

A pre-certified, public-datasheet secure element (for example the NXP EdgeLock SE05x) carries its own evaluation, which is the silicon vendor's cost, not ours; device-level certification of the Pro tier then builds on it rather than starting from scratch. Prefer turnkey, no-NDA parts over programmable smart-card ICs whose datasheets and minimum orders are gated.

Device-level FIPS 140-3 or Common Criteria is best treated as a funded fast-follow after v1: the CMVP validation queue alone has recently run 1.5 to 2 years.

---

## 13. Similar Products

- [OnlyKey](https://onlykey.io/): MCU-based, no display, auto-type focused
- [USB Armory Mk II](https://inversepath.com/usbarmory): full Linux, no display or keypad
- [Nitrokey](https://www.nitrokey.com/): open source, smart-card focus
- [Trezor](https://trezor.io/): crypto wallet with display and buttons

---

## 14. Open Questions

- Security MCU selection (crypto performance, hardware-secret facility, availability)
- Secure element selection (applet availability, certification path, NDA exposure)
- AP selection (USB3 controller count, invisible-key crypto, mainline support, availability horizon)
- RTC supercapacitor sizing against the target unpowered retention
- Tamper-threshold tuning across the environmental envelope
- IP52 versus IP67 cost and complexity
- Enclosure metal versus the AP's thermal path
- Final thickness within the ~18 mm envelope
- UFS versus eMMC against the chosen AP and cost
