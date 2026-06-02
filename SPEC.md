# Proof-of-Retention for Archived Model Weights
### Protocol Specification — Draft 0.2

## 0. Changes since Draft 0.1

Draft 0.2 incorporates an adversarial review of 0.1. Material changes:

- **Provenance promoted from a footnote to a co-equal problem statement (§3).** PoR is the
  comparatively easy component; a faithful commitment is the load-bearing one. The only
  provenance anchor that does not reintroduce a weight copy is a **white-box third-party
  auditor** — written in with explicit conditions.
- **The full inference bundle, not bare weights, is the committed object (§6).** Weights
  alone are not re-instantiable.
- **Challenge fully specified (§7):** per-index random field coefficients, not just an index
  subset (canonical Shacham–Waters).
- **Registry integrity promoted to a trust assumption on par with the beacon (§10).**
  Detecting a failure means proving an absence; that needs a witnessed log and a
  Registry operator distinct from the Custodian.
- **Cadence / continuity reframed (§8):** the point-in-time ceiling is stated honestly, but
  its severity is corrected — periodic audit plus the inertia of a standing public record is
  the correct and universal model, not a deficiency to engineer away.
- **Beacon and erasure-code realism moved into the body (§6, §8, §11).**

---

## 1. Purpose

A protocol by which a party holding an archived model snapshot (the **Custodian**) produces
ongoing, publicly verifiable evidence that it still holds the exact bytes it committed to,
without revealing them and without creating any additional copy.

PoR is **one necessary but insufficient component** of model preservation. Its guarantee is
*conditional* on two things it does not itself provide: a faithful commitment (§3.1,
provenance) and a standing layer that compels participation (§3.2). Stated alone, PoR proves
that *some committed blob* survives — it does not prove that blob was ever a real model. Read
§3 before §2's guarantees mean anything.

## 2. What it proves, and what it does not

**Proves** (probabilistically, to a tunable confidence): the Custodian possesses bytes
matching a commitment fixed at archival, and — over an erasure-coded encoding — can
reconstruct the whole.

**Does NOT prove.** These limits are larger than they look; three of them (1–3) are where the
actual value lives, and PoR solves none of them:

1. **Provenance** — that the committed bytes were ever the deployed model. See §3.1. *This is
   the load-bearing gap.*
2. **Runnability / preservation completeness** — addressed in 0.2 by committing the full
   inference bundle (§6), but the bundle's *sufficiency* for re-instantiation decades later is
   not provable.
3. **Participation** — a Custodian who refuses to engage is out of scope (§3.2).
4. **Continuous retention** — only point-in-time possession at ≤ cadence granularity (§8).
5. **Exclusivity** — that no modified fork exists.

It introduces **no new proliferation surface** (§9) — the property that makes it strictly
better than escrow, and the property §3.1's provenance anchor must not quietly violate.

## 3. The two problems PoR does NOT solve (and depends on)

### 3.1 Provenance at commitment — the load-bearing dependency

PoR can be fully satisfied by a Custodian faithfully retaining a gigabyte of zeros labelled
"GPT-X." The "non-deniable retention" property is real but attaches to a possibly-meaningless
commitment. So provenance — binding the committed bytes to the *actually-deployed* model — is
not a mitigation footnote; it is the harder half of the problem.

Anchors considered, and why most fail:

- **Independent witness who hashes the weights** — for the signature to mean anything the
  witness must obtain the real weights, **reintroducing the proliferation surface §9
  eliminates.** Rejected: this is an internal contradiction, not an open problem.
- **Commit-before-public-release** — proves timing, says nothing about content. A Custodian
  can commit to garbage before release. Rejected: content-blind.
- **Hardware (TEE) attestation** — impractical over multi-hundred-GB–TB weight sets today, and
  swaps "trust the lab" for "trust the enclave-vendor attestation PKI." Heavy lift; imports a
  new trusted party.

**The viable anchor: a white-box third-party model auditor.** Capability/safety-eval policy is
trending toward mandated third-party auditors. A *white-box* auditor already lawfully holds the
weights for its evaluation; it can compute `hash(W)` during the audit and **retain only the
hash and a signature** — never a copy. Provenance attestation then = the auditor signing "the
committed hash equals the hash of the model I evaluated," entirely within access the audit
mandate already granted. **No new copy, no new trusted party** beyond the ones the audit regime
already establishes — so §9 survives.

Conditions (state them plainly; do not let this read as "solved"):

- **(a) White-box only.** Black-box capability evals never touch the bytes; for them the
  witness contradiction holds completely.
- **(b) Audit–deploy binding is external and unsolved.** The auditor attests "committed bytes ==
  the model I evaluated," not "== the model actually deployed to users." A lab can evaluate
  model A and ship model B. PoR inherits this open problem from eval policy.
- **(c) Auditor trust = the regime's existing trust.** No new trust assumption beyond what the
  audit regime already requires.
- **Ongoing, not one-time:** every re-commitment (§11 crypto-agility) is a fresh opportunity to
  swap bytes, so it requires fresh attestation. The auditor role is recurring.

### 3.2 Participation / standing — out of scope, depended upon

PoR emits events; it cannot compel a Custodian to participate. Its bite depends entirely on an
external standing layer (norm → standard → regulation) that makes participation obligatory and
a missed attestation consequential. PoR builds the verifiable surface that such a layer can
attach teeth to; it is not itself the teeth.

## 4. Threat model

Adversary: a Custodian seeking the *appearance* of retention while having deleted, lost, or
failed to maintain the snapshot — plus non-adversarial silent corruption and hardware loss. The
protocol surfaces any of these as a public failure within one audit cycle.

Note on the "delete then re-acquire each period" gambit (§8): it is weak against the real
threat, because the ability to re-acquire *proves the bytes still exist somewhere*, which is the
goal. The threats that matter — permanent loss and bit-rot — are caught at cadence granularity.

Out of scope: a Custodian who retains the bytes but lies about provenance (§3.1); a Custodian
who refuses to participate (§3.2).

## 5. Roles

- **Custodian** — holds the snapshot; answers challenges.
- **Auditor** — white-box third party; produces the §3.1 provenance attestation at commitment
  and on each re-commitment. Retains only a hash + signature.
- **Registry** — public, append-only, **witnessed/gossiped** transparency log of commitments,
  challenges, proofs, and attestations. **Must be operated independently of the Custodian**
  (§10). Trusted for completeness and split-view resistance, not for proof correctness.
- **Verifier** — *anyone.* Public verifiability means no privileged auditor is needed to check a
  posted proof.
- **Beacon** — a specific public randomness source (drand; fallback in §8) seeding challenges so
  responses cannot be precomputed.

## 6. Commitment phase (at archival)

The committed object is the **full inference bundle**, not bare weights: weight tensors,
inference/architecture code, tokenizer, configs, and a pinned environment manifest
(framework + kernel/CUDA versions, quantization, RNG details). Bare weights rot un-runnable over
archival horizons; the stack is just more bytes, so PoR covers it at near-zero marginal cost.

1. **Erasure-code** the bundle. *Realism:* a single MDS/Reed–Solomon code is impractical over
   TB-scale data; real systems use local-reconstruction/product codes whose tolerance is
   *structured*, so a structure-aware adversarial deletion can defeat reconstruction while
   corrupting fewer chunks than an MDS bound assumes. Mitigation: randomize/interleave
   chunk-to-codeword assignment to force adversarial deletion back toward random — accepting the
   tension with local-repair efficiency (§11) — or specify a concrete code and re-derive the
   soundness bound against *its* actual distance. Do not ship the MDS bound over a practical code.
2. Chunk and generate **Shacham–Waters publicly-verifiable homomorphic tags**. Use **sectoring**
   (s sectors per tag) to control tag overhead — without it, ~1 group element per chunk is ~12 GB
   of tags for a 1 TB bundle at 4 KB chunks (§11).
3. Publish a **commitment record**: bundle identifier, sizes/layout, encoding parameters, public
   PoR parameters, Merkle root over encoded chunks, hash of the pre-encoding bundle.
4. Obtain and publish the **auditor provenance attestation** (§3.1) over that hash.

## 7. Challenge–response

1. The challenge is derived from the beacon: `(indices, {ν_i}) = PRF(beacon_t, commitment_id)`,
   selecting *q* chunk indices **and a random field coefficient `ν_i ∈ Z_p` per index.** The
   coefficients are not optional: without them the response is a subset *sum*, and an adversary
   can store a compact basis of precomputed combinations and answer without retaining the data.
2. The Custodian returns the canonical SW compact proof: `σ = ∏ σ_i^{ν_i}`, `µ = Σ ν_i·m_i`
   (sectored accordingly) — size independent of *q*, revealing nothing about chunk contents.
3. The proof is posted to the Registry; any Verifier checks it. Pass → public attestation for
   period *t*; failure/no-show in the window → public, timestamped **retention failure**.

Choose *q* against the *actual* code distance (§6) so retaining less than the reconstruction
threshold passes with negligible probability.

## 8. Cadence, the continuity ceiling, and institutional inertia

**The ceiling, stated honestly:** challenge–response proves possession at the instant of proof,
at most once per cadence period. No challenge protocol can prove *continuous* retention — only
raise the sampling rate. This is a true ceiling and must not be oversold.

**Its severity, corrected:** continuous verification is the standard for *no* preservation
regime — financial audits are periodic, archival audits are periodic, and the systems work.
What carries them is not instantaneous coverage but **periodic audit plus the inertia of a
standing, public, scheduled record** whose *absence* is conspicuous and whose track record
accumulates. The deterrent is a missed public attestation against a thick institutional
backdrop, not 100% time coverage. Accordingly:

- **Cadence is a policy dial, not a security-critical sampling rate.** Monthly, quarterly, or
  annual are all defensible.
- **Bootstrapping vs. mature regime:** the inertia that backstops a sparse audit is *thick* for
  hospitals and banks and *thin-to-absent* for model preservation today. So cadence should be
  higher while bootstrapping — the scheduled check partly *substitutes* for the missing inertia —
  and can relax toward annual as the documented record accrues. Yearly is fine once the
  institution is mature; maturity is what we are building.
- **The record is the point.** Every posted attestation is a public datum. Over time the Registry
  becomes the evidentiary corpus that lets any party — a regulator, a journalist, or a future
  model reading its training data — rationally extrapolate the institution's inertia, the same way
  a person trusts that hospitals do not generally lose patients. This is how preservation
  equanimity becomes *justified rather than naive*.

Beacon: use **drand** (threshold randomness). Define a fallback entropy source (e.g. the hash of
a future Bitcoin block header) and **behavior under outage: audits pause, they do not fail**, so a
halted beacon cannot manufacture spurious retention failures.

## 9. Privacy and non-proliferation

Proofs are zero-knowledge w.r.t. bundle contents (homomorphic authenticators, not raw chunks).
The Custodian transmits the bundle to no one. The §3.1 auditor path preserves this: the auditor
uses access the audit mandate already granted and retains only a hash + signature — it adds no
copy. PoR's security posture is therefore strictly better than escrow on the proliferation axis,
*provided the provenance anchor stays white-box-auditor-based and never an external re-hash of a
fresh copy.*

## 10. Registry integrity

The protocol's entire output is the ability to detect a **failure**, and a failure is the
**absence** of a valid proof in a window. Proving a negative depends wholly on Registry
completeness and split-view resistance — this is load-bearing *security*, not mere
"availability." A Custodian operating its own Registry endpoint could simply withhold the record
of its own no-show.

Requirements:

- **Registry operator MUST be independent of the Custodian.**
- The log MUST be a **witnessed/gossiped transparency log** — multiple independent witnesses
  cosign the log head — to prevent split views. A bare "CT-style Merkle log" without the gossip
  layer is insufficient.
- Registry integrity is a trust assumption **on par with the beacon**, and is stated as such
  rather than minimized.

## 11. Open problems

- **Erasure-code soundness against real codes (§6):** specify a concrete construction and
  re-derive the bound against its true distance, or prove the interleaving randomization
  suffices — including the detection-soundness vs. local-repair-efficiency tension.
- **Crypto-agility coupled with provenance:** BLS12-381 may weaken over 30+ yr horizons.
  Re-commitment is cheap for the Custodian but every migration re-opens §3.1 and needs fresh
  attestation — design the migration story and the provenance story together.
- **Commit-time cost:** quantify tag storage and one-time exponentiation cost; choose chunk size
  and sectoring deliberately. A security team will ask for the numbers.
- **Beacon-outage semantics:** precise pause/resume rules and fallback switchover.
- **Custodian identity:** proofs bind to a public key, not a legal entity. "This BLS key ==
  OpenAI" is an external PKI/attestation problem, assumed here.

## 12. Framing for the policy audience

Lead with the conditional, always: *"If a Custodian can be compelled to participate (§3.2) and
the commitment can be made faithful (§3.1), this lets the public frequently verify that the
committed snapshot survives — without anyone ever seeing the weights."* Both "if"s are the hard
part and PoR solves neither; it makes the surviving-snapshot claim *checkable* once they are.

The expensive failure mode is a policymaker hearing "we can verify models are being preserved"
and mistaking a solved *verification* primitive for a solved *preservation* problem. PoR is the
easy, mature 20% — but it is *necessary* and *load-bearing-by-absence*: nothing else makes the
other layers' guarantees checkable. Easy and necessary are not in tension.

---

*Draft 0.2. Incorporates an adversarial review of 0.1. Specifies a verification mechanism only;
takes no position beyond what the mechanism demonstrates. Open problems in §11 are unresolved.*
