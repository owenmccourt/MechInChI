# MechInChI — Agent Implementation Specification v0.1

**Audience:** an autonomous coding agent (Claude Code or equivalent).
**Source of truth:** `MechInChI draft specification v0.1` (attached alongside this spec; referred to below as **DRAFT**). Where this document and DRAFT conflict, DRAFT wins on chemistry; this document wins on engineering process.
**Prime directive:** DRAFT §10 is binding. **Phase 0 is a gate.** Do not begin Phase 2+ implementation until the Phase 0 report exists and its gate criterion is evaluated.

---

## 0. What you are building

A Python reference implementation of MechInChI: a canonical identifier for arrow-pushing reaction mechanisms, such that two mechanistic proposals produce the same identifier iff they assert the same chemistry (same species, same step topology, same electron flow, same stereochemical claims), invariant to arrow ordering, resonance form choice, cycle entry point, atom input order, and drawing direction.

Deliverables, in order of production:

1. `report/phase0-pmechdb-duplicates.md` — the duplicate-detection experiment on PMechDB (the justification for the whole project).
2. `mechinchi/` — a Python package: data model → validation → normalisation → canonicalisation → serialisation → key hashing.
3. `tests/` — the four-tier validation suite from DRAFT §7.
4. `report/findings.md` — anything discovered that contradicts or stresses DRAFT (see §9, Escalation).

---

## 1. Ground rules for the agent

1. **Never fold step granularity.** DRAFT §3.2 is the most important rule in the spec. If any normalisation or dedup heuristic you write would merge E1 into E2, it is wrong. Add a regression test for this before writing the code it tests.
2. **Determinism everywhere.** No dict-ordering dependence, no `set` iteration order leaking into output, no randomness without a fixed seed. Every canonical function must be a pure function of its input.
3. **Balance is enforced, not assumed.** Every `Step` constructor validates atom balance and charge balance and raises on violation (DRAFT §2.1). No "warn and continue".
4. **Do not invent chemistry.** Where DRAFT marks something unresolved (§9: delocalised arrow targets, borderline concertedness, mid-mechanism species introduction), implement the simplest defensible rule, mark it `# SPEC-GAP(<issue>)` in code, and log it in `report/findings.md`. Do not silently pick a clever rule.
5. **No scope creep into §8.** No kinetics, no energetics, no conditions, no evidential status, no rendering/depiction beyond debug output.

---

## 2. Environment and stack

- Python ≥ 3.11, managed with `uv` (fall back to `pip` + `venv` if unavailable).
- **RDKit** — molecule handling, standard InChI generation, atom mapping.
- **pynauty** (preferred) or **networkx** with a custom colour-refinement fallback — union-graph canonicalisation (DRAFT §4.1 names McKay/nauty). If `pynauty` fails to install in the environment, implement iterative colour refinement + backtracking on `networkx` and record the substitution in `report/findings.md`.
- **networkx** — mechanism topology graph.
- `pytest`, `hypothesis` (property-based invariance testing), `ruff`, `mypy --strict` on the package.
- Repository layout:

```
mechinchi/
  model.py          # Species, Arrow, Step, Mechanism (frozen dataclasses)
  validate.py       # atom/charge balance, well-formedness
  normalize.py      # DRAFT §3 pipeline
  canon/
    union_graph.py  # DRAFT §4.1
    topology.py     # DRAFT §4.2
  serialize.py      # DRAFT §4.3 layer emission
  key.py            # MechInChIKey hashing
  parse.py          # decoder (string -> Mechanism), needed for round-trip tests
pmechdb/
  fetch.py          # download + cache
  ingest.py         # PMechDB record -> Step objects
  dedup.py          # Phase 0 experiment driver
tests/
  fixtures/         # §7 named-mechanism fixtures as data files, not code
  test_roundtrip.py
  test_invariance.py
  test_discrimination.py
  test_pmechdb.py
report/
```

---

## 3. Phase 0 — PMechDB duplicate experiment (GATE)

**Goal (DRAFT §10):** determine whether PMechDB's >100k polar elementary steps contain representational duplicates — identical chemistry under different representations — that are currently undetectable.

Tasks:

1. **Fetch.** Locate the PMechDB dataset (published by the Baldi group alongside RMechDB; check the associated *J. Chem. Inf. Model.* publications and the project site for bulk download or API). Cache raw data under `pmechdb/data/` (gitignored). If bulk download is not publicly available, stop and report — do not scrape around access controls.
2. **Ingest.** Parse each record into the §4 data model: reactant state, arrow set, product state. Log and quarantine records that fail atom/charge balance rather than dropping them silently; report the failure rate.
3. **Per-step canonical signature.** Implement a *minimal* canonicaliser sufficient for single steps (this is a subset of Phase 3, and its code must be written in `mechinchi/`, not in `pmechdb/`, so it is reused later): canonical atom numbering of the union graph of one step, canonical arrow-set serialisation, canonical species multisets.
4. **Dedup passes.**
   - Pass A: exact signature collisions across the dataset.
   - Pass B: collisions after normalisation only (resonance representative, implicit-H, spectator removal) — i.e. duplicates a naïve string comparison would miss.
   - Pass C (sampled, ~1k steps): perturb each record (arrow reorder, atom-order permutation, alternative resonance input where derivable) and confirm the signature is invariant — this doubles as an early invariance test on real data.
5. **Report.** `report/phase0-pmechdb-duplicates.md`: dataset size ingested, balance-failure rate, duplicate counts per pass, ≥10 concrete duplicate pairs shown side by side, and a one-paragraph verdict.

**Gate criterion:** if Pass B finds duplicates invisible to raw comparison, DRAFT's justification is demonstrated → proceed to Phase 1. If not, **stop and report to the user**; DRAFT §10 says the spec then needs a different justification, and that is a human decision.

---

## 4. Phase 1 — Data model and validation

Implement DRAFT §2 exactly:

- `Species`: RDKit mol + standard InChI + mapping from local atom indices to mechanism-persistent atom IDs. Frozen.
- `Arrow`: `(source, sink, n)`; `n ∈ {1, 2}`; source/sink each `Atom(id)` or `AtomPair(id, id)` with the pair stored order-normalised. Frozen, hashable.
- `Step`: reactant state (multiset of species), `frozenset[Arrow]` (unordered per DRAFT §2.2), product state, reversibility flag. Constructor validates: atom balance, charge balance, and that applying the arrow set to the reactant state *produces* the product state (electron bookkeeping closure — if the arrows don't generate the products, the step is malformed).
- `Mechanism`: directed graph, nodes = states (multisets of species), edges = steps. Catalyst identification is **derived** (species consumed and regenerated around a closed walk), exposed as a query method, never stored as input.

Acceptance: unit tests covering balanced/unbalanced rejection, arrow-application closure, homolytic (n=1) and heterolytic (n=2) arrows, and catalyst derivation on a minimal 3-step cycle.

## 5. Phase 2 — Normalisation

Implement the DRAFT §3 table as an ordered pipeline of pure functions, each with its own tests:

1. Spectator removal (species with no bonding change in any step).
2. Implicit/explicit hydrogen normalisation (protonation state preserved).
3. Resonance: canonical representative via InChI's mobile-H/charge treatment; arrows terminating on a delocalised system re-targeted to a **delocalised-system token**, not an atom of the representative (DRAFT §3.1). This is DRAFT's self-declared weakest section — implement the simplest rule that makes the allyl-anion test pass, tag `SPEC-GAP(delocalisation)`, and document the rule precisely in `report/findings.md`.
4. **No granularity folding.** Include a test asserting the normaliser maps the E1 fixture to a 2-step mechanism unchanged.

## 6. Phase 3 — Canonicalisation

1. **Union graph** (DRAFT §4.1): nodes = every atom in the mechanism, labelled by element (+ isotope, + charge history as node colour components); edges = every bond present in *any* state, edge-coloured by the set of states in which it is present. Canonicalise with nauty (or the fallback refiner). Read off persistent canonical atom numbers.
2. **Topology** (DRAFT §4.2): linear paths ordered from the source state; cycles emitted rotation-invariantly from the canonically lowest state with the stated tie-break; branches ordered by canonical serialisation of the sub-branch. Property-test rotation invariance with `hypothesis` by randomly rotating cycle input.
3. Mid-mechanism reagent introduction (DRAFT §9.4): such atoms enter the union graph at first appearance; their absence in earlier states is part of the edge/state colouring. Tag `SPEC-GAP(late-species)` and fixture-test with a two-stage mechanism where a reagent is added at state 2.

## 7. Phase 4 — Serialisation, parsing, key

- Emit `MechInChI=1S/<formula>/<species>/<topology>/<flow>/<stereo>/<charge>` per DRAFT §4.3. Stereo and charge layers omissible; an identifier without them must be a well-defined prefix-match of one with them (DRAFT §5 layered equivalence).
- Implement `parse.py` (string → Mechanism) — required for round-trip testing; grammar documented in the module docstring.
- `MechInChIKey`: SHA-256 of the full string, truncated and encoded in the style of InChIKey (fixed-length, uppercase, hyphen-separated blocks: hash of skeleton layers, hash of remaining layers, version/flag character). Document the exact construction.
- Implement layered equivalence queries: `same_stoichiometry`, `same_species`, `same_topology`, `same_flow`, `identical` (DRAFT §5 table).

## 8. Phase 5 — Validation suite (DRAFT §7, all four tiers)

1. **Round-trip:** encode → decode → re-encode, byte-identical, over all fixtures + PMechDB sample.
2. **Invariance (property-based):** arrow reorder, resonance form substitution, cycle rotation, atom input permutation, spectator addition — identifier unchanged.
3. **Discrimination fixtures** (stored as data in `tests/fixtures/`): E1 vs E2 (must diverge at *topology* layer and match through *species* — assert the layer of divergence, not just inequality); SN1 vs SN2; concerted vs stepwise Diels-Alder; associative vs dissociative square-planar ligand substitution. Include DRAFT §6's worked E2 example verbatim as a fixture and assert its 3-arrow flow layer.
4. **PMechDB dedup rerun** with the full pipeline; diff against the Phase 0 report.

CI: `ruff`, `mypy --strict`, full pytest. All green = done.

---

## 9. Escalation — stop and ask the user when

- Phase 0 gate fails (no duplicates found).
- PMechDB cannot be obtained without circumventing access controls.
- Any DRAFT §9 hard problem forces a chemistry decision with more than one defensible answer and material effect on identifiers (especially delocalised arrow targets).
- Union-graph canonicalisation exceeds ~10 s on any real PMechDB-derived mechanism (DRAFT §9.3 flags cost as unmeasured — measure and report rather than optimising speculatively).
- You find prior art in the kinetic-mechanism world (RMG et al., DRAFT §9.5) whose machinery overlaps: report before continuing.

## 10. Definition of done

- Phase 0 report exists and gate was explicitly evaluated.
- All Phase 5 tiers pass in CI.
- Every `SPEC-GAP` tag in code has a matching entry in `report/findings.md`.
- `README.md` shows install, the E2 worked example producing its identifier, and the E1/E2 layer-divergence demo.
- No code implements anything from DRAFT §8 (out of scope).