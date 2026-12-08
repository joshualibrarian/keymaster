# KeyMaster Diagrams

This directory contains technical diagrams for the KeyMaster project. Both are referenced from the [security spec](../specs/security.md), which is authoritative.

## Available Diagrams

### crypto-flow.dot
Graphviz diagram showing the cryptographic key derivation flow:
- PIN → Argon2id (params tuned to the security MCU) → Profile Key
- DRS (un-extractable device secret) + Profile Key → HKDF → KEK
- KEK → unwrap → MVK
- MVK → per-entry DEK
- Sharing via an anonymous recipient bag: the DEK sealed to recipients' X25519
  public keys (own profile and contacts), padded with decoys, found by trial-decrypt

**To render:**
```bash
dot -Tpng crypto-flow.dot -o crypto-flow.png
dot -Tsvg crypto-flow.dot -o crypto-flow.svg
```

### threat-model.dot
Graphviz diagram showing the threat model structure, mirroring the T1-T4 taxonomy
in the security spec:
- Adversaries (T1 casual thief, T2 skilled attacker, T3 resourced attacker,
  T4 nation-state lab, shown as out of scope)
- Attack surfaces (physical, logical/host, side-channel, fault injection)
- The mitigation each surface meets
- Assets (device root secret and key hierarchy, PIN, vault ciphertext and the
  existence of hidden profiles, device integrity)

**To render:**
```bash
dot -Tpng threat-model.dot -o threat-model.png
dot -Tsvg threat-model.dot -o threat-model.svg
```

## Rendering All Diagrams

```bash
cd docs/diagrams
for f in *.dot; do
  dot -Tpng "$f" -o "${f%.dot}.png"
  dot -Tsvg "$f" -o "${f%.dot}.svg"
done
```
