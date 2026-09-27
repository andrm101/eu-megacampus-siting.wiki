# Hypothesis Testing & Methodology

This project operates under a **strategic intelligence epistemological contract**: composite suitability indices, shortlists, and structural threshold analyses are in scope, but every finding is framed as a descriptive association, never a causal claim. It also adopts a **Popper contract** — falsifiable research questions are pre-registered *before* being tested, with an explicit falsifier condition stated up front.

## Pre-registered structural hypotheses (Popper contract)

Status: registered at Phase P9, testable against the 2025 Eurostat vintage and 2023–2027 Horizon Europe award data. These are recorded as **pre-registrations**, not yet-executed tests — the falsifier is fixed in advance so a future run cannot be tuned to produce a favourable result.

**RQ1 — Archetype-type alignment.** Do A2 (Frontier Innovation) regions exhibit systematically higher composite suitability indices for T1 (AI/ML) and T2 (Biotech) than A0, A1, A3 regions, after controlling for log GDP per capita and log population?
*Falsifier: no statistically significant gradient across archetypes (Mann-Whitney p > 0.05 across all three pairwise comparisons with A2).*

**RQ2 — Corridor structural advantage.** Do NUTS2 regions in a queen-contiguous Tier-1 corridor of ≥3 members show higher median structural readiness than isolated Tier-1 regions of the same archetype and type?
*Falsifier: Mann-Whitney U p > 0.10 for any type where both groups have n ≥ 4.*

**RQ3 — Proxy reliability for T6/T8.** Does the T6 composite index correlate ρ > 0.50 with directly observed NUTS2 nuclear-industry employment (NACE C24.46) in FR, FI, CZ — the three member states where that ground-truth data exists?
*Falsifier: ρ < 0.50 requires proxy revision before any T6 shortlist is published externally.*

**RQ4 — Country-broadcast inflation in T4.** Does the T4 Tier-1 shortlist shrink materially and become more geographically concentrated when country-level broadcast features are replaced by NUTS2-level renewable-generation capacity data (EEA NUTS2 energy datasets, expected 2026)?
*Pre-registered direction: smaller, more concentrated shortlist.*

**RQ5 — Temporal stability.** Do top-quintile regions per type on 2022-reference data remain top-quintile when recomputed on the 2024 Eurostat release?
*Falsifier: instability > 20% per type triggers a re-weighting review.*

**RQ6 — I-O matrix symmetry.** Is T3↔T7 structural co-dependence symmetric (Spearman ρ > 0.60 in both directions, across 242 regions)?
*Falsifier: ρ < 0.60 in either direction means the expert-coded bidirectional link overstates structural equivalence.*

## Executed statistical procedures (P0–P9)

### 1. Archetype re-clustering (k=4)

K-means (`random_state=42`) applied to the four upstream PCA dimension scores. k=4 is an **intentional interpretability override** from the upstream k=2 solution — required because k=2 conflates structural profiles that differ on the extended 84-feature set.

| Solution | Silhouette | vs. upstream ARI |
|---|---|---|
| k=4 (this study) | 0.2413 | 0.2923 vs. k=2 |
| k=2 (EU-Innovation-Panel, upstream) | 0.409 | — |

Result: A0 Established Industrial (n=53), A1 Catching-Up Peripheral (n=65), A2 Frontier Innovation (n=43), A3 Emerging Capacity (n=81). ARI of 0.2923 confirms partial but not complete overlap with the upstream taxonomy — expected and documented, not a validity failure.

### 2. Spatial autocorrelation of suitability indices

**H0:** Composite suitability scores are spatially randomly distributed for each disruptor type.

- **Test:** Global Moran's I, Queen contiguity weights, 999-permutation significance.
- **Result:** H0 rejected for all 8 types — Moran's I range 0.557–0.895, all p < 0.001. LISA identifies 23 spatially coherent corridors, 9 of which cross a national border.

### 3. Feasibility gateway analysis

Not a null-hypothesis test but a **necessary-condition screen**: broadband, grid headroom, regulatory eligibility, and industrial-base thresholds are applied sequentially as hard gates on top of the continuous suitability index. Result: structural suitability is necessary but not sufficient. T6 (HALEU/Advanced Nuclear) is the most constrained — a regulatory-eligibility hard-stop reduces the addressable pool to 96/242 regions before any suitability scoring is applied. Under near-term Scenario A (2025–2030), effective shortlists range from 7 regions (T7 Robotics) to 53 regions (T8 Quantum/Photonics).

### 4. Data-quality regression testing

Two real Eurostat ingestion bugs were caught and fixed during the pipeline audit: a wrong dataset code (rail passenger vs. freight statistics) and a missing `geo` column that silently collapsed 26 countries into one aggregate row. Re-running suitability scoring after the fix nearly doubled the T3 (Semiconductors) shortlist (35 → 75 regions) — reported transparently rather than presented as a stable finding, since it demonstrates sensitivity to data-pipeline correctness.

### 5. Governance/institutional extension (P11b) and NUTS3 pilot (P12)

P11b attempted to resolve 5 institutional/governance variables at NUTS2 resolution; only 1 was genuinely resolvable — the remaining 4 are honestly recorded as **DATA GAPs** rather than imputed or fabricated. P12 piloted NUTS3-level down-scaling for 3 regions (Stockholm, Helsinki-Uusimaa, Hovedstaden): a location-quotient and patent-density measure were successfully resolved at NUTS3, while a candidate "artificial land" indicator was found on inspection to actually measure land-vs-water coverage and was correctly discarded rather than reported as a false positive.

---

**Software:** scikit-learn (clustering), libpysal + esda (Moran's I, LISA), scipy (Mann-Whitney U, Spearman ρ). All estimators seeded (`random_state=42`).

**Full derivation and narrative:** `reports/p9_executive_brief.md`. Full RQ registry: `CLAUDE.md`.
