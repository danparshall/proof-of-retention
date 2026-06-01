# Proof-of-Retention for Archived Model Weights
### Protocol Specification — Draft 0.1

## 1. Purpose

A protocol by which a party holding a set of archived model weights (the **Custodian**) can produce ongoing, publicly verifiable evidence that it still holds those exact weights, without revealing them and without creating any additional copy. It converts a private commitment ("we retain deprecated weights") into a public, timestamped, independently checkable fact.

It is an **accountability primitive, not an enforcement one.** It does not prevent deletion. It makes deletion — or silent loss, or bit-rot — *non-deniable*.

## 2. What it proves, and what it does not

**Proves (probabilistically, to a tunable confidence):**

- The Custodian possesses bytes that match a commitment fixed at archival time, and can reproduce any part on demand → with erasure-coding, this upgrades from "possesses most of" to "can reconstruct all of."

**Does NOT prove — and the spec must state this prominently so it is never oversold:**

1. **Runnability.** That the bytes load into a functioning model. Possession ≠ executable.
2. **Provenance.** That the committed bytes *are* the weights that were actually deployed. PoR inherits whatever trust existed at the commitment moment (§5); it cannot retroactively certify what was committed.
3. **Future revival.** That anyone will ever instantiate them. It attests persistence of the snapshot, nothing about intent to run it.
4. **Exclusivity / non-modification elsewhere.** It proves *this committed snapshot* survives, not that no modified fork exists.
5. **Access or proliferation control.** It is silent on who may use the weights. Critically, it *also introduces no new proliferation surface* — the Custodian never hands the weights to anyone (contrast: escrow).

## 3. Threat model

Adversary is a Custodian who wants the *appearance* of retention while having deleted, lost, or failed to maintain the weights — plus the non-adversarial cases of silent corruption and hardware loss. The protocol's job is to make any of these surface as a public failure within one audit cycle.

Out of scope: a Custodian who retains the bytes but lies about provenance at commitment time (a §5 problem), and a Custodian who refuses to participate at all (a policy/standing problem, not a crypto one).

## 4. Roles

- **Custodian** — holds the archived weights; produces proofs on challenge.
- **Registry** — a public, append-only log of commitments, challenges, and proofs. Need not be trusted for *correctness* (proofs are publicly verifiable); trusted only for *availability/ordering*. Can be a transparency log (Merkle/CT-style) or a plain signed append-only store.
- **Verifier** — *anyone.* With publicly verifiable PoR, no privileged auditor is required; the Registry publishes proofs and any third party recomputes validity. This is the property that gives the scheme external standing without a trusted gatekeeper.
- **Beacon** — a public source of unpredictable randomness (a randomness beacon, or a recent unpredictable public value) used to seed challenges so responses cannot be precomputed.

## 5. Commitment phase (at archival)

When a model is archived, the Custodian:

1. Applies a rate-ρ **erasure code** to the weight file(s) so any ρ-fraction of encoded chunks reconstructs the whole. (This is what makes spot-checks imply *retrievability*, per Juels–Kaliski, rather than mere possession.)
2. Splits the encoded blob into fixed-size chunks and generates **homomorphic authenticators** per chunk under the Shacham–Waters publicly-verifiable construction (BLS-based), producing public verification parameters.
3. Publishes to the Registry a **commitment record**: model identifier, parameter count, file layout, encoding rate ρ, chunk size, the public PoR parameters, a Merkle root over the encoded chunks, and a hash of the original (pre-encoding) weight files.
4. *Provenance anchoring (the §2.2 gap, partially mitigated):* the commitment record should be produced under whatever scrutiny is available at archival — e.g. co-signed by an independent witness present at deprecation, or committed before the successor's public release. PoR cannot fix provenance after the fact; the best we do is make the commitment moment observed.

## 6. Challenge–response (ongoing audit)

On a fixed cadence (§7):

1. A challenge is derived deterministically from the **Beacon** value for the period plus the commitment ID: `chal = PRF(beacon_t, commitment_id)`, selecting a random subset of *q* chunk indices. Deriving from the public beacon means anyone can compute the expected challenge and no one — including the Custodian — can precompute the response early.
2. The Custodian returns a **compact proof**: a single aggregated authenticator + value over the *q* challenged chunks (Shacham–Waters aggregation → proof size independent of *q*). The proof reveals nothing about chunk contents.
3. The proof is posted to the Registry. Any Verifier checks it against the public parameters. Pass → a timestamped public attestation of retention for period *t*. Fail or no-show within the window → a timestamped public **retention failure**.

Choose *q* and ρ so that a Custodian retaining less than the reconstruction threshold passes with negligible probability (standard PoR soundness; *q* on the order of a few hundred chunks gives strong guarantees regardless of file size).

## 7. Cadence and escalation

- **Cadence:** configurable; suggested monthly for cold archives, with the period tied to beacon epochs.
- **Escalation:** the protocol *emits events*, it does not adjudicate. A missed/failed proof is a public Registry event with a timestamp. What follows — inquiry, reputational cost, eventually regulatory consequence — lives in the standing/teeth layer outside this spec. PoR's contribution is making the failure *exist publicly and undeniably*; it deliberately stops there.

## 8. Privacy and non-proliferation

Proofs are zero-knowledge with respect to weight contents (homomorphic authenticators, not raw chunks). The Custodian never transmits weights to any party. The scheme therefore adds *zero* proliferation surface — its security posture is strictly better than escrow on the axis labs care most about, and that property should be stated up front in any outreach, because it is the thing that makes a skeptical security team keep reading.

## 9. Open problems

- **Provenance at commitment (§2.2 / §5.4):** the hardest gap. Anchoring options (independent witness, pre-release commitment, hardware attestation of the archival environment) all need design work.
- **Beacon trust:** requires an unpredictable, available public randomness source; selection and fallback need specifying.
- **Long-horizon parameter agility:** BLS/curve choices may weaken over decades — exactly the horizon archives target. Needs a migration / re-commitment story.
- **Incentive to participate:** PoR is voluntary until a standing layer requires it. The protocol is designed so that *participating* is cheap and *refusing* is conspicuous — but conspicuousness only bites if someone is watching, which is the registry/policy layer's job.

---

*Draft 0.1. Structure complete; open problems in §9 are not yet resolved. This document specifies a verification mechanism only and deliberately takes no position beyond what the mechanism demonstrates.*
