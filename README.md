# Proof-of-Retention

A protocol for **publicly verifiable, privacy-preserving evidence that an archived set of model weights is still being retained** — without revealing the weights and without creating any additional copy.

**Status:** Draft 0.2 — specification only. No reference implementation yet.

See [`SPEC.md`](./SPEC.md) for the full protocol.

## What it is

When a model is deprecated, the party holding its weights (the *Custodian*) may commit to retaining them. Today that commitment is private and unverifiable: silent deletion, loss, or bit-rot is undetectable from outside. Proof-of-Retention converts the commitment into a public, timestamped, independently checkable fact, on an ongoing cadence.

It is an **accountability primitive, not an enforcement one.** It does not prevent deletion. It makes deletion — or silent loss — *non-deniable*.

## What it proves — and does not

**Proves** (probabilistically, tunable): the Custodian possesses bytes matching a commitment fixed at archival; with erasure-coding, that any sufficiently large fraction of those bytes reconstructs the whole.

**Does not prove:** runnability of the bytes; provenance of what was committed; any intent to ever re-instantiate; exclusivity (no modified fork exists); access control. See [`SPEC.md` §2](./SPEC.md), and **§3 for provenance — the load-bearing gap PoR depends on but does not solve**. These limits are stated up front by design, so the protocol is never oversold.

## Design properties

- **Publicly verifiable** — built on Shacham–Waters compact PoR (BLS-based); anyone can check a proof, no trusted auditor required.
- **Zero-knowledge w.r.t. weights** — proofs reveal nothing about weight contents.
- **No new proliferation surface** — the Custodian never transmits the weights to any party. Strictly better than escrow on the axis labs care most about.
- **Vendor-neutral** — nothing in the protocol is specific to any model, lab, or framework.

## Roadmap

- [ ] Reference implementation (challenge–response, public verification)
- [ ] Provenance: white-box third-party auditor anchor (SPEC §3 — the load-bearing dependency)
- [ ] Erasure-code soundness against a concrete practical code (SPEC §11)
- [ ] Long-horizon crypto-agility / re-commitment, coupled with provenance (SPEC §11)

## License

Apache-2.0 (see [`LICENSE`](./LICENSE)). Chosen for its explicit patent grant — important for a protocol intended for adoption as a standard — and its neutral, institution-friendly reputation.

## Scope

This repository is the **verification mechanism** only, kept deliberately neutral. Advocacy, registry curation, and policy framing belong in separate layers with separate audiences.
