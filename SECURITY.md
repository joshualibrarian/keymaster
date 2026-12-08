# Security Policy

## Project status

KeyMaster is at the concept and design stage. There is no firmware, no host
software, and no hardware. Nothing in this repository can be exploited, because
nothing in it runs.

What *can* be wrong is the design. The cryptographic construction, the threat
model, and the deniability argument in
[docs/specs/security.md](docs/specs/security.md) are the product at this stage,
and a flaw found there now is far cheaper to fix than one found after silicon.

## What we would like reported

- Flaws in the key hierarchy, or in the cryptographic primitives and how they
  are combined.
- Any way to count, enumerate, or prove the existence of hidden profiles: the
  "object-soup" deniability claim is the property we most want attacked.
- Attacks that defeat the PIN attempt cap, the device-secret protection, or the
  tamper response.
- Anywhere the specifications claim a property the design does not actually
  deliver.

Design critique that is not a vulnerability is welcome too, as an ordinary issue.

## How to report

For anything you would rather not discuss in public, use GitHub's private
vulnerability reporting on this repository (the **Security** tab, then **Report
a vulnerability**). Reports there are visible only to the maintainers.

For anything else, open a public issue.

## What to expect

This is a design-stage project with no funded team, so we cannot promise a
response time, and there is no bug bounty. Reporters are credited in the
relevant document unless they ask otherwise.
