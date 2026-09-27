# EU MegaCampus Siting Intelligence

**Strategic site-intelligence analysis for 8 deep-tech disruptor ecosystem types across 242 EU NUTS2 regions.**
84 structural features · k=4 re-clustering · 6 pre-registered falsifiable hypotheses (Popper contract).

Second study in a three-project research programme — consumes the [EU-Innovation-Panel](https://github.com/andrm101/eu-innovation-panel) Gold layer (242 NUTS2 × 66 features) as its upstream base.

## Abstract

This brief synthesises structural suitability analysis across 242 EU NUTS2 regions for eight disruptor ecosystem types: AI/ML hubs, biotechnology clusters, semiconductor corridors, cleantech zones, hyperscale data-centre hubs, HALEU/advanced-nuclear industrial bases, deep-tech robotics campuses, and quantum/photonics research anchors. Composite suitability indices are constructed from 84 harmonised structural features. Spatial autocorrelation analysis confirms that high-index regions are geographically clustered for all eight types (Global Moran's I range: 0.557–0.895, all p < 0.001). A total of 23 spatial corridors are identified, of which 9 span two or more member states. Feasibility gateway analysis (broadband, grid headroom, regulatory eligibility, industrial base thresholds) confirms that structural suitability is necessary but not sufficient — gateway constraints materially reduce effective shortlists, from 7 regions (T7 Robotics) to 53 regions (T8 Quantum/Photonics) under near-term Scenario A. **All findings are descriptive associations derived from observational cross-sectional data; no causal claims are made** and indices do not constitute site-selection recommendations.

See [Hypothesis Testing & Methodology](Hypothesis-Testing-and-Methodology) for the full pre-registered research-question set and statistical procedures.

## Eight disruptor ecosystem types

| ID | Type | Primary structural indicators |
|---|---|---|
| T1 | AI / Machine Learning Hub | HRST, KIS LQ, BERD, tertiary attainment, broadband |
| T2 | Biotechnology / Life Sciences | KIS hi-tech LQ, university R&D, HRST, EPO patents |
| T3 | Semiconductors / Advanced Electronics | Advanced mfg LQ, industrial employment, energy cost, transport |
| T4 | Cleantech / Green Technology | Renewable energy share, energy LQ, GERD, BERD |
| T5 | Hyperscale Data Centre Hub | Grid headroom, electricity cost (inverse), broadband, water, land |
| T6 | HALEU / Advanced Nuclear Industrial Base | Nuclear capacity proximity, chemical LQ, regulatory flag, grid capacity |
| T7 | Deep-Tech Robotics Campus | Machinery/automotive LQ, university R&D, CORDIS EIC funding, HRST |
| T8 | Quantum / Photonics Research Anchor | Patent density, EuroHPC proximity, national quantum programme flag |

## Key results

| Question | Result |
|---|---|
| Are high-suitability regions spatially clustered? | Yes — Global Moran's I 0.557–0.895 across all 8 types, all p<0.001 |
| How many cross-border corridors exist? | 23 total, 9 spanning ≥2 member states |
| Does structural suitability guarantee feasibility? | No — gateway constraints (regulatory, grid, broadband) cut shortlists sharply; T6 pool reduced to 96/242 before scoring even starts |
| Did fixing 2 Eurostat ingestion bugs change results? | Yes — T3 (Semiconductors) shortlist nearly doubled, 35→75 regions |
| Does k=4 re-clustering track the upstream k=2 archetypes? | Partially — ARI=0.2923 vs. upstream k=2 solution (silhouette 0.2413 vs. 0.409) |

## Figures

![Composite suitability choropleth grid across 8 disruptor types](images/p4_choropleth_grid.png)
*Per-type composite suitability index, all 242 NUTS2 regions.*

![Spatial corridor map](images/p6_corridor_map.png)
*23 queen-contiguous spatial corridors identified across the 8 types; 9 cross-border.*

![LISA local spatial autocorrelation grid](images/p6_lisa_grid.png)
*Local Indicators of Spatial Association per disruptor type.*

![Feasibility gate waterfall](images/p7_gate_waterfall.png)
*Regions surviving successive feasibility gates (broadband, grid, regulatory, industrial base) — T6 is the most constrained.*

![Input-output structural co-dependence heatmap](images/p7_io_heatmap.png)
*Cross-type structural co-dependence (e.g. T3↔T7), underlying RQ6.*

![Tier composition by type](images/p5_tier_composition.png)
*Shortlist tier composition (≥0.60 rescaled threshold) per disruptor type.*

## Architecture

```mermaid
flowchart TD
    UpstreamGold["EU-Innovation-Panel Gold layer 242x66"] --> P1["P1 Data Inventory"]
    P1 --> P1b["P1b Download — 16 new datasets"]
    P1b --> P2["P2 Ingest+Harmonise — k=4 re-clustering"]
    P2 --> P3["P3 Extended EDA"]
    P3 --> P4["P4 Suitability Scores — 8 type composite indices"]
    P4 --> P5["P5 Shortlist & Gap Analysis"]
    P5 --> P6["P6 Spatial Analysis — corridors, Moran's I, LISA"]
    P6 --> P7["P7 Feasibility — I-O matrix, gate results"]
    P7 --> P8["P8 Dashboard"]
    P7 --> P9["P9 Executive Brief"]
    P4 --> P11b["P11b Governance/institutional variables"]
    P4 --> P12["P12 NUTS3 down-scaling pilot"]
```

## Pages

- [Hypothesis Testing & Methodology](Hypothesis-Testing-and-Methodology)
