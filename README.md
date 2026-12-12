# Air-Commutated Polyphase Inertance Pump for Tide-Matched Flood Drainage and Irrigation

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Resilient Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=resilient-infrastructure)

---

### Why We Invented This Technology
Docket: open problem #12445 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
A transportable drainage pump with no rotating machinery in the water. A diesel-driven high-pressure fan supplies air at 15–20 kPa to four free-surface chambers mounted on one 12 m water duct laid through an existing koker (sluice). Fast air dampers pressurise the chambers in sequence. Between strokes the moving water slug draws extra canal water through passive flap valves, turning surplus air pressure into extra flow, as a hydraulic buck converter does. Phase-staggering four gravity-resonant chambers multiplies the commutation frequency fourfold, so the inertance fits a truck-length duct. The engine runs near constant power while discharge rises as tidal head falls. Estimated fuel use is 3–6 times lower than current 120 cfs units.

## Background & Prior Work
Guyana's drainage authority runs 33 diesel mobile pumps of 20–120 cfs; a 120 cfs unit costs about US$250,000 and fuel dominates running cost (Guyana Adaptation TNA, §5.4.3). Such units are typically axial pumps discharging through 0.9–1.1 m pipes over the sea defence. At 3.4 m³/s the velocity head alone is about 1.4 m, so total dynamic head is roughly 4–5 m against a tidal static head of 0–1.5 m (estimates).

Closest prior art:
- **Switched-inertance hydraulic converters** (Brown 1987; hydraulic buck converter) use a fast oil valve, inertance tube and check valve, and are confined to oil hydraulics.
- **US4699574A** is a low-head, high-volume reciprocating piston pump with flap valves.
- **Resonant joggle pumps** (FAO) are small inertia pumps.
- **Wave-driven resonant water-column pumps** (Czitrom) and the combustion-driven Humphrey pump use liquid pistons.

None switches low-pressure fan air onto polyphase free-surface chambers feeding a shared water inertance for tidal drainage.

## Competitive Landscape & Strategic Edge
Incumbent mobile pumps are hydraulic-drive or submersible axial units, and gate pumps are built into sluice gates. All are rotodynamic: at fixed pitch, flow falls as head falls, the opposite of what tidal drainage needs. Variable-pitch machines fix this at high cost. The blind spot is that fuel per cubic metre is proportional to instantaneous head, so the fuel-optimal machine should deliver flow inversely proportional to head at constant engine power. Vendors instead optimise impeller efficiency at one duty point and ignore the 3–4-fold parasitic head of small over-embankment pipes. This design does three things:
- removes the parasitic head;
- adds a loss-light head-to-flow transformer;
- moves all precision machinery into dry air, where weeds and silt cannot reach it.

## Core Concept
**Architecture.** A steel module with a 40 ft footprint (about 12 × 2.3 × 2.6 m) sits on the canal bed landward of a koker.
- **Inertance duct.** The lower 1.3 m is a rectangular duct, area A_d ≈ 3 m², length L ≈ 12 m. Its nose passes under the partly raised koker door through a bolted bulkhead plate with sandbag seal, and ends in a tide flap.
- **Chambers.** Above the duct sit N = 4 open-bottomed chambers, each of plan area A_c ≈ 5.75 m² and height 1.2 m, straddling canal level.
- **Flap banks.** Each chamber has an inlet bank from canal to chamber (at least 3 m²) and an outlet bank from chamber to duct header (at least 2 m²). A bypass ("freewheel") bank of at least 3 m² connects canal directly to header. All are rubber-on-grid flaps of the kind used on outfall tide gates.
- **Air side.** A belt-driven centrifugal high-pressure fan on the bank (about 3.5 m³/s at 20 kPa, about 90 kW shaft) feeds a plenum of at least 10 m³. Each chamber has two DN500–600 butterfly dampers, supply and vent, with actuators faster than 0.15 s. A Roots blower is a surge-immune alternative.

**Cycle.**
- *On-stroke.* The supply damper opens on chamber k. Air at p_f depresses its free surface, the inlet flap shuts, the outlet flap opens and the bypass shuts. The duct slug accelerates: L·dv/dt = g(p_f/ρg + z_k − H − h_L), where z_k is chamber level relative to canal, H is sea level minus canal level and h_L is loss head.
- *Off-phase.* The supply damper closes and trapped air expands briefly. The vent opens once chamber pressure falls to about ρg|z_k|, or after 80 ms. Slug inertia pulls header pressure just below canal head, the bypass flap opens, and canal water flows straight through with L·dv/dt = −g(H + h_L).
- *Averaged relations.* Duty D ≈ (H + h_L)/(p_f/ρg), and water flow Q_w ≈ Q_air/D. Surplus fan pressure therefore becomes extra flow instead of throttling loss. At p_f = 20 kPa (2.04 m of water), H = 1.0 m and h_L = 0.16 m give D ≈ 0.57.

**Resonant frequency multiplication.** Stated plainly: resonance cannot reduce the hydraulic work ρgQH. It is used here for two things.
1. *Chamber refill resonance.* Each vented chamber refills by gravity as a mass–gravity oscillator with ω_r = √(g/l_e), where l_e = h_w + (A_c/A_in)·l_in ≈ 2.5 m. The refill half-period is about 1.6 s. Sizing the inlet flap area at 0.5 A_c or more keeps the swing underdamped. The drawdown energy ½ρgA_c·s² then returns as overshoot. The overshoot is either caught by firing at the level peak or bleeds into the header as useful flow. This fixes the chamber cycle at f_c ≈ 0.33 Hz.
2. *Polyphase multiplication.* The four chambers are fired 90° apart into the common header, so the duct sees f_sw = N·f_c ≈ 1.33 Hz. Velocity ripple is Δv = g(H + h_L)(1 − D)/(L·f_sw).
   - With four phases and the example above, Δv ≈ 0.31 m/s on a mean of 1.13 m/s. Flow is continuous, flaps commutate softly and exit loss is low.
   - With one chamber, Δv ≈ 1.2 m/s. Flow would stop every cycle, and about 48 m of duct would be needed for the same ripple.

   Multiplying the frequency is what makes the inertance truck-transportable.

**Energy budget (estimates).** Hydraulic power is 33.4 kW per metre of head at 3.4 m³/s.
- Loss coefficient: h_L = kQ², with k ≈ 0.014 s²/m⁵ (flaps, entry, friction, exit).
- Efficiency chain: fan 0.78; air ducts and dampers 0.95; air elasticity 0.96 (stored elastic energy p²/2γp₀ is under 7% of p·V at 20 kPa); chamber drawdown 0.92. Product ≈ 0.65.
- Shaft power at 3.4 m³/s: about 59 kW at H = 1.0 m and about 85 kW at H = 1.5 m.
- Fuel at 0.25 L/kWh: about 15–21 L/h, against roughly 65–75 L/h for a 270–300 kW conventional unit (estimate).
- At H = 0.5 m the same engine delivers about 5.5 m³/s.
- When H < 0 the flaps pass gravity flow, Q ≈ √(−H/k), with the engine off.

**Control (PLC).**
1. Read canal and sea levels, chamber levels, plenum pressure and duct velocity (differential pressure across the entry contraction).
2. If H < −0.05 m, vent all chambers and idle the engine.
3. Otherwise fire the next chamber whose level has peaked (dz/dt crossing zero) once duct velocity falls to v̄ − Δv/2.
4. End the stroke at v̄ + Δv/2 or at minimum level.
5. Hold the engine at its best-efficiency speed. Trim speed so p_f sits between 10 and 20 kPa and D stays within 0.5–0.9. Open an anti-surge bleed if plenum pressure exceeds its limit.
6. Tide-weighted dispatch. To remove volume V per tidal cycle at minimum fuel, minimise ∫Q(H + kQ²)dt. This gives Q*(t) = √(max(0, λ − H(t))/3k), capped at Q_max, with λ found by bisection. Pumping is concentrated at low head.

**Built-in non-physics workarounds.**
- All wetted parts are plate steel and rubber flaps that Guyanese fabrication yards can make and repair.
- The fan can be driven from a 90–100 kW tractor PTO, so no dedicated engine is needed.
- The sealed module floats and can be towed along canals, then flooded and ballasted in place.
- The same unit lifts 0.3–1.5 m at conservancy or river intakes for dry-season irrigation.
- Estimated capital cost is US$140–160k (unverified estimate).

*Optional embodiment:* over-embankment siphon legs where no koker exists. The risk is air ingress and priming loss at the crest.

## Physics & Logical Feasibility
Energy is conserved: air work p_f·V_air equals water work ρg(H + h_L)·V_w plus the itemised losses. The flow gain Q_w/Q_air = 1/D is the established buck-converter relation, with slug inertia as inductor and flaps as diodes. At a pressure ratio of about 1.2, air behaves nearly incompressibly, so pneumatic transmission is efficient. Chamber air velocities of 12–21 m/s give dynamic pressures under 0.4 kPa. A fan pressure of 20 kPa implies an impeller tip speed near 180 m/s, within single-stage industrial practice. Reverse sea inflow is blocked by two non-return barriers in series.

Assumptions needing test:
- flap banks operating at 1.33 Hz with loss coefficients near 1;
- fan stability under plenum pressure ripple of a few kPa;
- ballast or spuds resisting up to about 140 kN of chamber buoyancy;
- positive static head rarely exceeding 1.6 m.

Head above p_f/ρg cannot be pumped.

## Implementation Readiness & Key Constraints
Every component exists: industrial fans, dampers, PLCs, pressure and level transmitters, outfall flaps and plate steelwork.
- **Months 0–9:** 1:4 Froude-scale flume rig to measure flap losses, refill recovery and ripple, and to validate a lumped-parameter model.
- **Months 9–20:** single full-size chamber-and-duct segment on a test canal.
- **Months 20–36:** four-phase unit at one koker, metered against an adjacent conventional pump.

Constraints:
- koker openings vary, so the bulkhead plate is site-fitted;
- canal depth near the koker must be about 2 m;
- flap hinges are consumables, at roughly 10⁵ cycles per day;
- module mass of about 12 t needs a lowbed or canal towing;
- salt-air coatings are needed;
- operator training is limited to damper, flap and fan upkeep.

## Utility & Purpose
The unit attacks the largest cost of Guyana's mobile fleet, fuel, by removing parasitic head and matching the engine to the tidal head. It also raises drainage rate when head is low, which is when most volume can be moved per litre. A fleet could clear floodwater faster within the same fuel budget, or keep present performance at a fraction of the cost. Beneficiaries are coastal residents, rice and sugar farmers and the drainage authority, plus similar tidal lowlands in Suriname, Bangladesh, the Mekong delta and West African estuaries. The same unit lifts irrigation water in the dry season.

## Potential Applications & Impact
- polder and koker drainage;
- emergency dewatering behind sea defences;
- low-lift irrigation headworks;
- aquaculture pond exchange;
- stormwater outfalls subject to tide-lock;
- temporary bypass pumping during sluice repair.

Because the wetted path is open ducts and flaps, the unit tolerates weeds and silt, and may be gentler on fish than impellers (untested).

More broadly, the design shows that switched-inertance conversion, so far confined to high-pressure oil hydraulics, scales to civil water flows when commutation is done on the air side. That could seed a class of impedance-matching low-head machines, including reversible versions for tidal energy recovery or wave-flume flow generation. Open publication keeps the head-tracking polyphase architecture available to small fabricators in flood-prone countries.

## Market/Adoption Feasibility (If Applicable)
Estimated unit cost of US$140–160k is below the US$250k benchmark, and lower still with tractor-PTO drive. Fuel savings of perhaps 40–55 L/h (estimate) would repay a fan-and-module retrofit within a few flood seasons. Scaling is modular: two modules can share one koker bay. The enabling factors are commodity fans, inexpensive PLCs and local steel fabrication. The barriers are:
- procurement habits geared to catalogue pumps;
- the need for an independently metered demonstration;
- site preparation at kokers.

Donor adaptation finance is a natural funding route. The unit needs no new civil works or grid power, and it uses existing diesel logistics.

## Risk & Counterarguments
- **Efficiency chain.** A fixed-duty axial pump in the same low-loss duct could match fuel per cubic metre at design head. The advantage here is head-adaptive flow, dry machinery and cost, not peak efficiency.
- **Fan surge.** Pulsed air demand may push a centrifugal fan toward surge. Mitigations are a larger plenum, a Roots blower or a bleed valve.
- **Flap wear.** Flap fatigue, slam noise and debris jamming could raise upkeep.
- **Siting.** Bed scour, seal leakage under the koker door and buoyancy demand careful siting.
- **Head limit.** Extreme surge heads above about 1.6 m exceed capability.
- **Regulation.** Saline backflow must be shown to be impossible with the engine stopped.

## Open Questions & Future Research Directions
- What damping do full-scale flap banks impose on the refill swing, and what recovery fraction is achievable?
- What is the best number of phases and the best chamber aspect ratio?
- Could a rotary air distributor replace the eight dampers?
- Does a diffusing outlet recover enough exit head at 6 m³/s?
- How does performance degrade with weed loading?
- Can forecast-driven dispatch using tide tables and rainfall nowcasts be run across a whole fleet?
- Would fabric plenums or HDPE ducts cut mass?
- Could a reversible version generate power on ebb tides?

Space-debris analogies were examined and not used, because none improved the mechanism.

## Novelty Threshold Justification
**Medium Novelty.** The buck-converter flow-gain principle is published for oil hydraulics ([review](https://pdfs.semanticscholar.org/10e2/fdb215f8cb189d3f384e8b51b8272bc40cc9.pdf); [WO2017059542A1](https://patents.google.com/patent/WO2017059542A1/en)), and low-head flap-valve displacement pumps exist ([US4699574A](https://patents.google.com/patent/US4699574A)). The searches found no disclosure of the following combination:
- commutation on low-pressure fan air acting on free-surface chambers;
- N gravity-resonant chambers phase-staggered into one water inertance, multiplying switching frequency so the duct is transportable;
- tide-head duty control with the dispatch law Q*(t);
- deployment through an existing sluice.

Three searches cannot prove absence, so the claim is limited to this specific combination.

## References & Prior Art Checks
- Guyana Adaptation Technology Needs Assessment, §5.3.2 and §5.4.3 (as cited in the problem statement).
- F.T. Brown, "Switched reactance hydraulics", 1987 (recall).
- [A Review of Switched Inertance Hydraulic Converters](https://pdfs.semanticscholar.org/10e2/fdb215f8cb189d3f384e8b51b8272bc40cc9.pdf)
- [The Hydraulic Buck Converter – Concept and Experimental Results](https://www.researchgate.net/publication/278658262_The_Hydraulic_Buck_Converter_-_Concept_and_Experimental_Results)
- [WO2017059542A1, Switched inertance converter](https://patents.google.com/patent/WO2017059542A1/en)
- [US4699574A, Low head, high volume pump](https://patents.google.com/patent/US4699574A)
- [FAO, Reciprocating inertia (joggle) pumps](https://www.fao.org/4/ah810e/ah810e07.htm)
- [Tuning of a wave-driven oscillating-water-column seawater pump, arXiv 0705.2297](https://arxiv.org/pdf/0705.2297)
- [Humphrey pump, Wikipedia](https://en.wikipedia.org/wiki/Humphrey_pump)

**Prior art searched:**
1. Query: "switched inertance" hydraulic converter flow amplification low head water pump check valve buck converter analogy. Used: the Semantic Scholar review, the Hydraulic Buck Converter paper and WO2017059542A1.
2. Query: blower-driven air displacement pump multiple chambers flap valves low head high volume flood drainage pneumatic pump patent. Used: US4699574A; also noted [US4720246](https://www.freepatentsonline.com/4720246.html).
3. Query: resonant liquid piston oscillating water column pump air driven low-lift drainage inertia discharge pipe flow multiplier. Used: the FAO joggle pump page, arXiv 0705.2297 and the Humphrey pump article.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/air-commutated-polyphase-inertance-pump-for-tide-matched-flood-drainage-and-irrigation)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-air-commutated-polyphase-inertance-pump-for-tide-matched-flood-drainage-and-irrigation)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-air-commutated-polyphase-inertance-pump-for-tide-matched-flood-drainage-and-irrigation)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Air-Commutated-Polyphase-Inertance-Pump-for-Tide-Matched-Flood-Drainage-and-Irrigation.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Air-Commutated-Polyphase-Inertance-Pump-for-Tide-Matched-Flood-Drainag.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Air-Commutated-Polyphase-Inertance-Pump-for-Tide-Matched-Flood-Drain.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/nT1yj8GxHQtE58_pDFJOkQS1tY8dnhkdgEZEcvGCiuE)
- [View Implementation Guide on Arweave](https://arweave.net/8Jtv3d6rtd2MfNTPG9hN05h9-GmfTAKlAREng2tgJlE)

**Suggested Citation:**
> Unpatentable.org (2026). *Air-Commutated Polyphase Inertance Pump for Tide-Matched Flood Drainage and Irrigation.* Defensive Publication Series.
> https://unpatentable.org/innovation/air-commutated-polyphase-inertance-pump-for-tide-matched-flood-drainage-and-irrigation

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Resilient Infrastructure",
  "published": "2026-12-12",
  "arweave_main_tx": "nT1yj8GxHQtE58_pDFJOkQS1tY8dnhkdgEZEcvGCiuE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "8Jtv3d6rtd2MfNTPG9hN05h9-GmfTAKlAREng2tgJlE",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
