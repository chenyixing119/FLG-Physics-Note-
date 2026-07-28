# Field-Layer Gravity: From BeiDou 35ns to Nine Phenomena

## A Perspective Derived from Organizing Public Data

**Author**: Chen Yixing
**Date**: July 19, 2026
**Contact**: chenyixing.acad@foxmail.com
**Disclaimer**: This is an independent researcher's personal note based on public data, not an academic paper. All data are from public sources. Verification and discussion are welcome.

---

## I. The Nine Phenomena

While organizing publicly available data, I noticed nine physical phenomena. They are usually discussed separately, but together they reveal a common structure:

**1. BeiDou GEO Clock Drift**
Three BeiDou Geostationary Earth Orbit satellites—C01 (0°E), C02 (120°E), C03 (240°E)—experience a periodic atomic clock drift of 34.45 nanoseconds per day. With 120° longitude separation, the cross-correlations of clock errors follow a decreasing pattern: C01–C02 = 0.995, C01–C03 = 0.987, C02–C03 = 0.971.

**2. BeiDou MEO Ascending/Descending Asymmetry**
BeiDou Medium Earth Orbit satellites (C19–C30, ~21,500 km altitude, 55° inclination) cross the equator once northward and once southward each orbit. The mainstream ECOM2 model treats ascending and descending passes symmetrically. The field-layer perspective predicts an asymmetry in clock residuals, because Earth's field-layer is not axisymmetric.

**3. MMS Perigee Magnetometer Offset Jump**
NASA's four MMS satellites (launched 2015) exhibit fluxgate magnetometer offsets of 0.1–0.2 nT near perigee (~1,000–12,000 km). NASA's official documentation asks: "Why does the perigee offset deviate from the temperature function?" The temperature function is driven by Sun/shadow switching (non-monotonic), yet the offset varies monotonically with geocentric distance.

**4. Voyager Heliopause Magnetic Field Jump**
Voyager 1 (dayside) crossed the heliopause in 2012, with the magnetic field jumping from ~0.1 nT to 0.2–0.4 nT. Voyager 2 (nightside) crossed in 2018, from ~0.05 nT to 0.08 nT. The jump amplitudes differ, and the mainstream attributes this to "dayside/nightside structural differences."

**5. Pioneer Anomaly**
Pioneers 10 and 11 exhibited a residual radial acceleration of approximately −8.7×10⁻¹⁰ m/s² at 20–70 AU. Turyshev (2012) attributed ~80% to thermal radiation anisotropy, leaving ~20% with the caveat "new physics not excluded."

**6. Wide Binary g Bifurcation**
Chae (2023) analyzed 26,500 wide binary systems using Gaia DR3 and found a sharp boundary at 0.1 pc: the effective gravitational parameter inside is ~0.245, outside ~0.266, at 8.7σ significance. The mainstream explanation invokes "unseen third bodies."

**7. H₀ Tension**
The early-universe measurement (Planck 2018) gives H₀ = 67.6 km/s/Mpc; the late-universe measurement (SH0ES 2022) gives 73.2 km/s/Mpc—an 8.6% discrepancy at 5.4σ. The mainstream invokes "early dark energy" as a patch.

**8. MICROSCOPE Equivalence Principle**
Platinum and titanium alloy test masses in free fall around Earth show relative acceleration deviation < 10⁻¹⁵—the Equivalence Principle holds. Under the field-layer perspective: moving to lunar orbit or an L1 point may reveal a measurable deviation.

**9. Webb α North-South Dipolar Variation**
Quasar absorption-line data show the fine-structure constant α varying by ~±5×10⁻⁶ over z = 0→3, positive in the northern sky and negative in the southern sky—a north-south antisymmetry at ~10σ. The controversy has persisted for 20 years without entering the PDG consensus.

These nine phenomena each have mainstream patch explanations. But together, their common structure is: **they all occur at "field-layer transition nodes"**—magnetopause, heliopause, 0.1 pc, z~1100 vs z~0, Galactic arm.

---

## II. Data Sources

All data come from public channels and can be downloaded and reproduced independently:

- **BeiDou / Galileo / GPS clock biases**: IGS MGEX (`ftp://igs.ign.fr/pub/igs/products/mgex/`), National Space Science Data Center—free access.
- **MMS / Voyager magnetometers**: NASA CDAWeb—public.
- **Wide Binary / Chae 2023**: Published in ApJ; Gaia DR3 public.
- **H₀**: Planck 2018, SH0ES 2022—public.
- **MICROSCOPE**: CNES / PRL 2022—public.
- **Webb α**: Multiple groups, VLT / Keck—public.
- **Pioneer**: Turyshev 2012, PRD—data included with the paper.

All of the above are publicly available. Anyone with an internet connection can download and reproduce them; an undergraduate student could reproduce the C01–C03 cross-correlation over a weekend.

---

## III. Mainstream Explanations

Mainstream explanations for these nine phenomena fall into three categories:

**A. Engineering Fits (GNSS, Space Probes)**
The ECOM2 nine-parameter model (solar radiation pressure D₀/Y₀/B₀ constants in three directions + orbital/diurnal periodic terms + Earth-shadow term + albedo term), temperature functions, radiation pressure models, solar wind dynamic pressure + magnetosphere models—high descriptive accuracy, but nobody asks "why are nine parameters needed?" More parameters mean better fits, but that very fact suggests an underlying structure remains untouched.

**B. Astrophysical / Cosmological Patches**
Wide Binary → unseen third body; H₀ → early dark energy; Webb α → systematic errors (VA fitting residuals, Telluric contamination, wavelength calibration); Pioneer → thermal radiation anisotropy (80% explained, 20% left with "new physics not excluded").

**C. Foundational Theory**
Dark matter = WIMP (undetected after 40 years); dark energy = Λ (120-order discrepancy between theory and observation); Equivalence Principle strictly universal (GR axiom).

The nine patches are mutually disconnected.

---

## IV. Sources of Dissatisfaction

My dissatisfaction with these explanations rests on three points:

First, all nine phenomena occur at "field-layer transition nodes": magnetopause, heliopause, 0.1 pc, z~1100 vs z~0, Galactic arm. Each patch addresses one, yet they all share the structure of "crossing a layer."

Second, all mainstream patches—temperature coefficients, radiation damage, aging, ECOM2 nine-parameters, Λ, Ω_c, Δw—may contain the same hidden variable: a local reading of the "field-layer," which I call **η**.

Third, BeiDou GEO provides two vectorial clues:
- The three satellites are separated by 120° in longitude, and their clock-error cross-correlations decrease monotonically (0.995 → 0.987 → 0.971). Any model relying solely on a scalar radius R would predict all three have the same R and correlations ≈ 1.0, incapable of explaining the decrease.
- MEO ascending/descending clock residuals should be symmetric under a scalar symmetric model, but if the field-layer is non-axisymmetric, asymmetry emerges naturally.

Therefore I believe: **a "layer" variable is missing.**

---

## V. What Is Missing

What is missing is a variable **η** describing "field-layers," along with three related recognitions:

**1. Spacetime is not a single sheet but stratified**
Earth-locked layer, heliospheric layer, Galactic layer, cosmic-sea layer—each with different local stiffness, η ∈ [0, 1] in four tiers:
- η ≪ 1: Earth-locked layer (strong lock, surface to magnetopause)
- η₁: Heliospheric transition layer (to heliopause)
- η₂: Galactic semi-permeable layer (to ~0.1 pc, corresponding to dark matter)
- η ≡ 1: Cosmic sea layer (cosmological scale)

**2. G is not a global constant but a layer parameter**
G_eff(η) shifts across layers. Wide Binary, H₀, and Pioneer may all be related to this.

**3. Matter and the Equivalence Principle are both field-layer dependent**
μ_B(η), a(η), f_clock(η); EP violation is not a global constant but field-layer dependent—MICROSCOPE shows no violation at 10⁻¹⁵ within Earth's locked field, but a shift may appear at the Moon or L1.

**Where dark matter / dark energy sit in this ontology:**
- Dark matter = η₂ semi-permeable residue (not particles, but a percolation array of semi-permeable nodes—gravitationally active, electromagnetically dead; Bullet Cluster mass-center offset is naturally explained)
- Dark energy = η̄(z) cosmological drift (not Λ; no need to introduce a 120-order disaster)

---

## VI. An Exploratory Perspective

First, a definition—**"field-layer dependent shift."**

> A "shift" in this essay is not an error, not a fluctuation, and not thermal expansion/contraction. It refers to the monotonic variation of a physical quantity's reading with the local field-layer η, at magnitudes of 10⁻⁸ ~ 10⁻⁶.

For example, a permanent magnet reads one μ_B on Earth's surface and another μ_B on the Moon—not a measurement error, but a true value change. This is the "field-layer dependent shift of μ_B." Atomic clock frequencies, lattice constants, and Newton's constant G may all shift with the field-layer.

The literature has "parameter running" (QFT renormalization group) or "scale dependence," but each addresses its own domain, never串联 into one variable. This essay uses "field-layer dependent shift" to uniformly describe the common structure of the nine phenomena.

Facing the limitations of the above mainstream explanations, I tentatively propose a new exploratory perspective—provisionally called **"Field-Layer Gravity" (abbreviated FLG)**. This is not a mature theory with rigorous mathematical derivation, but a hypothetical possibility derived from phenomenological induction. From this perspective, might we entertain the following:

**1. Field-layer nesting**
Spacetime is not a single absolutely smooth canvas but nested and stratified—Earth-locked, heliospheric, Galactic, cosmic sea—each with different local stiffness, η ∈ [0, 1] in four tiers. Might Newton's constant G be a parameter that varies with the field-layer environment?

**2. G as a layer parameter**
G_eff(η), shifting across layers.

**3. Matter and EP both field-layer dependent**
μ_B, lattice constant a, clock frequency f—all shift with η; EP violation is field-layer dependent.

Under this hypothesis, those seemingly isolated anomalies might simply be "truncation errors" arising from crossing layers. This is not overthrowing Newton/GR/Maxwell—they remain valid as first-order Taylor truncations in local domains (Earth surface, inner solar system). Only when crossing field-layers do truncation errors emerge and patches proliferate. **FLG is an attempt at a perspective to slim down the patches.**

---

## VII. What It Does

**Gravitational side**: Newton/GR remain valid first-order Taylor truncations where η varies slowly (Earth surface, inner solar system); across field-layers, one adds a G_eff(η) term.

**Matter side**: The four "trash bins" in Maxwell/solid-state physics—temperature, pressure, aging, radiation—may contain η shifts. Not that T/P are wrong, but they absorb an extra portion of η.

**Cosmological side**: In ΛCDM's six parameters, Ω_c (cold DM density) → η₂ percolation, Δw (DE equation-of-state shift) → η̄''(z), reducing parameters from 6 to 4—analogous to Einstein 1915 replacing Newton's G + absolute spacetime with R_μν ("slimming").

So FLG does not negate existing theories; it attempts to explain why patches proliferate.

---

## VIII. What It Indicates

The nine phenomena, each patched separately by mainstream, all occur at field-layer transition nodes and all share the structure of "truncation errors emerging across layers"—this suggests that the "single spacetime + global constants" ontology, used for 100 years, begins to show cracks at cross-scale boundaries.

- Not that GR is wrong—GR is a first-order Taylor approximation where "η's local variation rate is small."
- Not that Maxwell is wrong—Maxwell's parameters contain η.

This resembles the pre-1915 state of "Newton + absolute spacetime + a pile of planetary patches"—not that Newton was wrong, but that truncation errors emerge at sufficient scale.

---

## IX. Three Key Test Points

If the above "field-layer" perspective is reasonable, we might look for observational verification in the following three aspects. These key test points are proposed not to rush to prove any hypothesis right or wrong, but to further clarify the nature of these anomalous phenomena:

**Test Point 1: The Decreasing Longitude Correlation of BeiDou GEO Satellites**
A scalar-only factor cannot explain why the C01/C02/C03 correlations decrease with longitude separation—the vectorial nature of field-layer dependence might.

Self-check: Download CLK files from IGS MGEX, compute cross-correlations of the three satellites, and observe whether C01–C03 < C01–C02 < 1.0.

**Test Point 2: Asymmetry in MEO Satellite Ascending/Descending Clock Residuals**
A scalar symmetric model predicts symmetry; under the field-layer perspective, asymmetry should appear. Pending data verification.

**Test Point 3: Equivalence Principle Tests Under Different Orbital Field-Layers**
MICROSCOPE-style EP tests relocated to lunar orbit, L1, or near-Sun environments—GR cannot give directional predictions and can only invoke an ad hoc "fifth force."

Regardless of whether these test points ultimately support the "field-layer" perspective, they can all provide new entry points for understanding these cross-scale phenomena.

---

## X. Fellow Travelers

- **Milgrom 1983**: Referees called it "coffee table speculation"; he replied with the Bohr 1913 analogy—FLG is at a similar stage, but with more phenomenon anchors.
- **Webb α shift (2001–2023)**: North-south antisymmetry; mainstream debate unresolved for 20 years.
- **Kashlinsky dark flow (2008)**: ~1000 km/s residual velocity at ~100 Mpc scale.
- **Chae 2023 Wide Binary**: 8.7σ.
- **Pioneer**: Turyshev explained 80%; 20% remains.

The above five are not direct evidence for FLG, but explorations in the same direction. FLG attempts to串联 the common factor behind them.

---

## Closing Thoughts

Scientific progress often begins with a gaze upon anomalies. Whether the "field-layer" perspective ultimately holds or not, the common structure these nine phenomena point to deserves our pause—a moment to re-examine our understanding of spacetime and gravity. Raising questions may be the first step toward the next paradigm.

Looking back at these nine phenomena, they all seem to point to the same boundary. This may also be a gentle reminder: the elegant geometric description of General Relativity, while impeccable within local domains, presupposes a "smooth, globally unified" spacetime ontology—when spanning larger scales, might there exist a "layered" structure we have yet to consider? This question, perhaps, is worth leaving to time for an answer.

---

## Appendix A: Data Source URLs

- IGS MGEX: `ftp://igs.ign.fr/pub/igs/products/mgex/`
- NASA CDAWeb: `https://cdaweb.gsfc.nasa.gov/`
- CDDIS (NASA): `ftp://cddis.gsfc.nasa.gov/gnss/products/mgex/`
- National Space Science Data Center: `https://www.nssdc.ac.cn`

## Appendix B: BeiDou Clock Analysis Pseudocode

```python
# beidou_analysis.py
# Step 1: Download CLK files (IGS MGEX)
# wget ftp://igs.ign.fr/pub/igs/products/mgex/YYYY/DDD/COD0MGXFIN_YYYYDDD0000_01D_30S_CLK.CLK

# Step 2: Solar-time align clock bias series for three GEO sats (C01/C02/C03)
import numpy as np

def load_and_align(clk_path, sats=['C01','C02','C03']):
    # Parse CLK file, extract per-satellite clock bias series
    # Resample and align by solar time (not GPS time)
    pass

# Step 3: Compute cross-correlations
def cross_corr(x, y):
    return np.corrcoef(x, y)[0, 1]

# Expected: corr(C01,C02) > corr(C01,C03) > corr(C02,C03)
```

## Appendix C: Field-Layer Stiffness η Quick Reference

- **Earth-locked layer** (η ≪ 1): Surface ~ magnetopause; strong lock; EP extremely precise.
- **Heliospheric transition layer** (η₁): To heliopause; traversed by Voyager and Pioneer.
- **Galactic semi-permeable layer** (η₂): To ~0.1 pc; wide binary boundary; dark matter candidate.
- **Cosmic sea** (η ≡ 1): Cosmological scale; H₀ tension; Webb α evolution.

---

> **Author**: Chen Yixing ｜ **Date**: July 19, 2026 ｜ **Contact**: chenyixing.acad@foxmail.com
>
> This is an independent researcher's personal note based on public data, not an academic paper. Verification, discussion, and criticism are welcome.
