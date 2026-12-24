# Travelling-Null Photochromic Ruler That Shows Phototherapy Irradiance as a Speed

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Quantum-Classical Interfaces](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=quantum-classical-interfaces)

---

### Why We Invented This Technology
Newborns with severe jaundice, mostly in sub-Saharan Africa and South Asia, are the ones who suffer: [one secondary estimate](https://www.problemgenome.com/briefs/health-neonatal-jaundice-phototherapy-lmic) puts the toll at about 114,000 deaths and 63,000 cases of permanent brain damage (kernicterus) a year, though weak lamps cause only an unknown share of these, alongside late arrival, missed diagnosis and power cuts. Under-dosing is documented but goes unseen on the ward: a [survey in Java, Indonesia](https://link.springer.com/article/10.1186/s12887-019-1552-1) found nine hospitals below the 10 μW/cm²/nm floor for standard phototherapy and no light meter at any site visited, while a [2025 preprint](https://www.medrxiv.org/content/10.1101/2025.08.01.25332669.full.pdf) puts a typical meter at $2,000 or more. Nobody acts because a weak lamp still glows blue and the harm is rarely traced back to it; the window is widest in the next 2-5 years, before more lamps are bought and installed without any dose check, and for each baby it is only hours to days.

### The Innovation
## Abstract
Hospitals cannot see when a blue phototherapy lamp has become too weak to treat jaundice. This concept is a battery-free card laid beside the baby. A uniform photochromic lane fades under the lamp next to a printed grey wedge with a specific logistic profile. The point where lane and wedge look identical, the null, travels along a ruler at a constant speed proportional to irradiance. Staff note its position twice, five minutes apart, and the millimetres moved equal the irradiance in µW·cm⁻²·nm⁻¹. Earlier fading shifts only the starting point, not the speed. As in average-speed road enforcement, two time-stamped positions replace a calibrated instantaneous sensor. A null that does not move means the lamp has failed the check.

## Background & Prior Work
Electronic radiometers work, but they are often missing, uncalibrated or matched to another lamp type. Passive alternatives exist. MEH-PPV polymer films change colour as they photodegrade, including [a tunable 2–8 hour indicator](https://pubmed.ncbi.nlm.nih.gov/19292005/), [a multicolour blue-light dosimeter](https://www.sciencedirect.com/science/article/abs/pii/S0925400509006960) and [a low-cost disposable device](https://researchgate.net/publication/231960773_A_Novel_and_Low-Cost_Disposable_Device_for_Phototherapy_of_Neonatal_Jaundice). These show accumulated exposure as a colour state, so the reading depends on the film's starting condition.

Photochromic patches beside printed scales are also known, for example [US5581090A](https://patents.google.com/patent/US5581090A/en) for ultraviolet light. Photoswitch kinetics already convert a fitted time constant into light intensity [in laboratory imaging](https://arxiv.org/html/2506.20270). This concept differs in what is read. The observable is the constant velocity of a visual match along a kinetically linearised wedge, needing no known starting state, curve fitting or absolute photodetector.

## Competitive Landscape & Strategic Edge
Current options are handheld radiometers, lamps with built-in meters, colour-change films and phone-based light apps. Radiometers and built-in meters need purchase, calibration and trust in unseen electronics. Films need controlled storage, and phone cameras differ between models. The shared blind spot is the assumption that an indicator must begin in a known state and that intensity must be read instantaneously. Road authorities abandoned both assumptions. Average-speed enforcement times a vehicle between two points, and US sign maintenance permits visual comparison against panels of known retroreflectivity. Combining these ideas gives a check that uses a wall clock, works on any installed lamp, and exposes its own expiry because an exhausted null has visibly run off the ruler.

## Core Concept
**Inverted assumptions.** Conventional indicators fight fading, but here fading is the signal. Conventional checks assume a lamp works until shown otherwise, but here a lamp passes only if the null moves far enough. Conventional meters need a trusted absolute sensor, but here the reference is a photochemical rate, set by a molecule's absorption and quantum yield, and expressed as millimetres per minute.

**Card construction.** The card is about 25 × 70 mm, with these layers from the top:

1. A matte diffuser that improves angular response.
2. An existing deep-blue filter gel passing roughly 430–500 nm and blocking ultraviolet, with about 65% in-band transmission.
3. A 48 mm measuring zone in which photochromic lanes flank a printed wedge.
4. A white diffuse-reflecting base with a black surround.

An opaque slide covers the zone between readings. The preferred dye is a thermally stable fulgide of the Aberchrome 540 type in its coloured, ring-closed form. Blue light opens the ring and removes the colour, while re-colouring needs the ultraviolet that the gel blocks. The dye is dispersed at about 0.2 wt% in a 100 µm layer of ethyl cellulose softened with about 40 wt% acetyl tributyl citrate, then sealed under polyester. A soft matrix matters because rigid polymers trap molecules in differing environments, which spreads the reaction rates and breaks the kinetics below.

**Kinetics.** Let x be the lane's double-pass absorbance in natural-log units, σ the absorption cross-section, φ the ring-opening quantum yield and Φ the photon flux below the gel. In a thin scattering-backed layer with a colourless product:

- dx/dt = −k(1 − e⁻ˣ), with k ≈ 2σφΦ
- Defining y = ln(eˣ − 1) gives y(t) = y_d − k·t

The transformed variable y falls linearly even though the colour does not. Lane reflectance relative to the white base is 1/(1 + eʸ).

**The logistic wedge.** The grey wedge is printed in light-stable carbon ink with relative reflectance R(s) = 1/(1 + exp(y₀ − g·s)), where s is distance in millimetres and g is the wedge constant. Lane and wedge match where their y values are equal:

- s(t) = (y₀ − y_d)/g + (k/g)·t

The first term contains all earlier fading. The second is a constant speed proportional to irradiance. Subtracting two positions removes the first term, so shelf ageing and previous use shorten the remaining ruler but do not alter the measured speed. An ordinary linear or stepped grey scale would not behave this way.

**Worked design (calculated, not measured).**

| Quantity | Value |
|---|---|
| Design irradiance | 30 µW·cm⁻²·nm⁻¹ over 460–490 nm (0.9 mW/cm²) |
| Photon flux, incident / below gel | 2.15 × 10¹⁵ / 1.4 × 10¹⁵ cm⁻²·s⁻¹ |
| Dye absorptivity near 475 nm (estimate) | 7,400 M⁻¹cm⁻¹ |
| Quantum yield near 475 nm | about 0.064 |
| Rate k | about 5 × 10⁻³ s⁻¹ |
| Change in y over 5 min | about 1.5 |
| Wedge constant g | 0.051 per mm |
| Null travel over 5 min | 30 mm |
| Usable range | x from 2.2 to 0.6, about 45 mm |

The quantum yield lies within the [published 0.073–0.047 range for 436–546 nm](https://pmc.ncbi.nlm.nih.gov/articles/PMC5882931/). Other existing photoswitches can be substituted if the product of absorptivity and quantum yield is about 100–500 M⁻¹cm⁻¹, with g or the reading interval rescaled.

**Production calibration.** The equations give the starting design, but manufacture should copy the real film. Expose a batch sample to steady, radiometer-verified blue light, record R(t), and print the wedge as R(s) = R(t = s/v), where v is the wanted speed. This absorbs matrix and optical deviations, provided the rate stays proportional to irradiance and the lane has a single fading path.

**Gradient cancellation.** Two wedges run in opposite directions beside the same dye. Averaging their travel cancels a linear irradiance gradient along the card to first order. A large difference between them reveals a poorly aimed lamp.

**Reading procedure.**

1. Lay the card at the height of the baby's trunk, facing the lamp, with nothing shading it.
2. Open the slide, mark both nulls and note the time.
3. After five minutes, mark both nulls again and average the two travels.
4. Travel of 36 mm or more passes intensive phototherapy with a guard band. Travel of 8–35 mm prompts cleaning, repositioning and a repeat. Below 8 mm, move the baby to another lamp.
5. At high irradiance, read at 2.5 minutes and double the travel. At low irradiance, extend to 15 minutes and divide by three.
6. If either null leaves the ruler, discard the reading and use a new card.
7. Repeat at the head and foot positions, and after any lamp change.

Two time-stamped phone photographs can serve as the record. The phone only locates a match within one image, so its absolute light calibration does not matter.

**Optional embodiment.** Used lanes could be re-coloured in a sealed, interlocked 365 nm box. Incomplete resetting is tolerable because the starting state cancels. The risks are ultraviolet exposure if the interlock fails and dye fatigue after repeated cycles, so the primary embodiment is a disposable lane.

## Physics & Logical Feasibility
The lamp supplies all the energy. A fresh lane holds about 4 × 10¹⁶ dye molecules per cm². At the design irradiance roughly 7 × 10¹³ per cm² convert each second, so full travel takes minutes, consistent with the rate equation. Single-photon chemistry with no significant thermal reversal keeps the rate proportional to irradiance.

Assuming a 5% visible contrast threshold, null-location error is about 6% over 30 mm of travel. Adding an assumed 10% for batch, spectral and temperature effects gives about 12%, which motivates the 36 mm pass line. The critical assumption is single-path kinetics. It can be tested directly: lanes pre-faded by 0, 20 and 40% must show equal speeds within 5%. The card reads irradiance at its own position, not beneath the baby or within skin.

## Implementation Readiness & Key Constraints
All ingredients are existing classes of material: known photochromes, plasticised cellulose, lighting gel and calibrated greyscale printing. An estimated 24–30 month development plan is:

- **Months 0–8:** film formulation and pre-fade testing ($55,000).
- **Months 6–14:** wedge printing and batch calibration ($40,000), plus a reference radiometer and lamp rig ($30,000).
- **Months 12–22:** multi-hospital accuracy and usability study without changing patient care ($60,000).
- **Months 18–30:** quality system and regulatory file ($45,000).

A $15,000 reserve brings the total to $245,000. These are planning estimates that assume existing university and hospital facilities. The main dependencies are a reliable dye supply, because Aberchrome 540 may need custom synthesis, and separate correction factors for LED and fluorescent lamps. Development stops or changes dye if the pre-fade test fails.

## Utility & Purpose
Severe jaundice is estimated to cause about 114,000 deaths and 63,000 cases of lifelong brain damage each year. Some affected babies lie under lamps that glow blue but deliver too little useful light. The card turns that hidden failure into something a nurse, technician or parent can see. It responds to ageing, dust, excessive distance and poor aiming together, because each slows the same null. Immediate users are newborn units without a working radiometer, biomedical engineers checking donated or repaired lamps, and ministries auditing equipment. The immediate action is practical: clean, lower, re-aim or replace the lamp, then repeat the check.

## Potential Applications & Impact
Hospitals could adopt a three-part routine borrowed from vehicle inspection: acceptance checks for new lamps, periodic checks with a dated lamp sticker, and spot checks at the cot. Because the threshold is a minimum maintained level at the point of use, procurement contracts could specify delivered irradiance as well as factory output.

The wider enabling idea is a passive photon-to-velocity converter, linking molecular quantum yield to a macroscopic ruler. With other existing photochromes, travelling-null rulers could check dental curing lights, greenhouse lighting, ultraviolet water-treatment lamps or photochemical reactors. Any reaction that follows a single path and scales with its driver could use the same wedge-copying method. The long-term significance is cheap field measurement that tolerates imperfect storage, provided each application is validated separately.

## Market/Adoption Feasibility (If Applicable)
Each lane needs roughly 50 µg of dye, so even at several hundred dollars per gram the dye costs only cents. A finished card might cost $0.20–0.60 at volumes above 100,000, although this estimate needs supplier quotes. Cards fit existing lamps and need no power, software or network. Distribution could follow established newborn-care supply and equipment-maintenance programmes. The main barriers are recurring supply, staff time and confidence in a visual reading. Weekly checks plus a check after each lamp move would limit consumption. Open publication would let regional printers and laboratories manufacture cards, provided every batch passes the same radiometer-traceable release test.

## Risk & Counterarguments
The most serious failure is a false pass. Causes include a mistimed interval, poor batch calibration, warm film with an altered quantum yield, or light outside the therapeutic band. Controls are the guard band, ultraviolet and green blocking, a working temperature range and batch release testing. Dust on the card and ultraviolet leakage both slow the null, so they err towards caution. Readers with poor vision may misjudge the match, which photographs can mitigate. Glare requires brief viewing and normal staff eye protection. The card could be regulated as a medical-device accessory or a test tool, depending on jurisdiction. It must never delay treatment or replace bilirubin measurement, and it should stay out of the baby's reach.

## Open Questions & Future Research Directions
Key questions are whether plasticised films keep single-path kinetics after a year in hot, humid storage, and how strongly speed varies between 20 and 40 °C. Researchers should compare speeds under LED, special-blue fluorescent and filtered-sunlight sources, then publish lamp-specific factors. Reader studies should measure null-location error under real ward glare. A slower dye, with an absorptivity–yield product near 10 M⁻¹cm⁻¹, would stretch the five-minute reading to roughly four hours and capture average irradiance across a shift, including periods when the lamp was moved. Other work includes curved cards for body contours, lower-cost dyes and a safe reset limit for reusable lanes.

## Novelty Threshold Justification
**Medium Novelty**, as a substantial cross-domain synthesis. Colour-change phototherapy dosimeters, photochromic patches with printed scales, and kinetic actinometry are all established and are not claimed. The closest geometry found is [US5581090A](https://patents.google.com/patent/US5581090A/en), whose search excerpt describes colour comparison with a three-level scale. The closest kinetic principle found is [photoswitch-based intensity measurement](https://arxiv.org/html/2506.20270). What appears new is the combination of a logistic or film-copied wedge that makes the visual null travel at constant speed, a two-position reading that cancels unknown pre-fading, and opposed wedges that cancel gradients. The searches were limited and mostly returned excerpts, so this is not a formal freedom-to-operate opinion.

## References & Prior Art Checks
**From recall, not checked by search:** the American Academy of Pediatrics 2022 hyperbilirubinemia guideline (intensive phototherapy at 30 µW·cm⁻²·nm⁻¹ or more); IEC 60601-2-50 (infant phototherapy equipment); US Federal Highway Administration minimum sign retroreflectivity methods; Lahlou et al., "Fluorescence to measure light intensity," *Nature Methods*, 2023. Mortality and disability figures come from the supplied problem statement.

**Prior art searched:**

1. Query: "color-changing sticker dosimeter neonatal jaundice phototherapy blue light irradiance indicator photochromic label MEH-PPV"
   - [Novel indicator dosimeter for blue-light radiation](https://pubmed.ncbi.nlm.nih.gov/19292005/)
   - [Multicoloured blue-light dosimeter](https://www.sciencedirect.com/science/article/abs/pii/S0925400509006960)
   - [Low-cost disposable phototherapy device](https://researchgate.net/publication/231960773_A_Novel_and_Low-Cost_Disposable_Device_for_Phototherapy_of_Neonatal_Jaundice)
2. Query: "photochromic actinometer strip printed reference wedge moving match position rate proportional to irradiance independent of initial absorbance visual light meter patent"
   - [US5581090A](https://patents.google.com/patent/US5581090A/en)
3. Query: "visible light actinometer photoswitch kinetics time constant measures absolute irradiance independent of concentration, Aberchrome 540 fulgide ring-opening quantum yield 494 nm bleaching, fluorescence light intensity Dronpa-2"
   - [Luminescence macroscope](https://arxiv.org/html/2506.20270)
   - [Visible-light actinometer with Aberchrome 540 data](https://pmc.ncbi.nlm.nih.gov/articles/PMC5882931/)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/travelling-null-photochromic-ruler-that-shows-phototherapy-irradiance-as-a-speed)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-travelling-null-photochromic-ruler-that-shows-phototherapy-irradiance-as-a-speed)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-travelling-null-photochromic-ruler-that-shows-phototherapy-irradiance-as-a-speed)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Travelling-Null-Photochromic-Ruler-That-Shows-Phototherapy-Irradiance-as-a-Speed.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Travelling-Null-Photochromic-Ruler-That-Shows-Phototherapy-Irradiance-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Travelling-Null-Photochromic-Ruler-That-Shows-Phototherapy-Irradianc.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/9kbCtfCkVest7bZP2pAZTzHOsiRL-RpDPcWta2bpxZY)
- [View Implementation Guide on Arweave](https://arweave.net/viNW15LIhZJN8YcuRrEel0FrGF3msE_IUYG8ladrXnU)

**Suggested Citation:**
> Unpatentable.org (2026). *Travelling-Null Photochromic Ruler That Shows Phototherapy Irradiance as a Speed.* Defensive Publication Series.
> https://unpatentable.org/innovation/travelling-null-photochromic-ruler-that-shows-phototherapy-irradiance-as-a-speed

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Quantum-Classical Interfaces",
  "published": "2026-12-24",
  "arweave_main_tx": "9kbCtfCkVest7bZP2pAZTzHOsiRL-RpDPcWta2bpxZY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "viNW15LIhZJN8YcuRrEel0FrGF3msE_IUYG8ladrXnU",
  "value_unlocked": "$0.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
