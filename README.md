# Flocking Captive Scrubbers for a Narrow-Neck Stackable Household Water Container

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Water Treatment](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=water-treatment)

---

### Why We Invented This Technology
Docket: open problem #12650 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
Emergency water containers force a trade-off. Narrow necks keep hands and cups out but prevent cleaning, while wide mouths do the reverse. This disclosure removes the trade-off. Each 20 L container permanently holds eight palm-sized scrubbers too wide to leave through its 38 mm neck. Raked elastomer lamellae make each scrubber slide nose-first when the nearly empty container is swirled by hand. One in-plane ferrite magnet per scrubber supplies attraction, alignment and side-to-side separation, so the group tends to sweep walls in overlapping echelons. Bodies nest for shipping, then close permanently, stack when full and dispense by tap. A three-container set stores 60 L. Cleaner walls consume less chlorine, extending protection of treated water. Performance figures are calculations awaiting prototype testing.

## Background & Prior Work
Household kits commonly supply 20–40 L of jerrycan capacity. Field guidance for narrow-necked cans already recommends shaking grit or pebbles inside, followed by chlorine ([Emergency WASH eCompendium](https://www.emergency-wash.org/water/en/technologies/technology/household-water-container)). US 9,681,742 shakes multiple loose bristle balls in a small container, and [US 12,295,487](https://patents.justia.com/patent/12295487) shakes a weighted scrubber ball that is then removed. Shaken scrubbing is therefore not new.

Separately, physicists have shown that polar grains and bristle-bots move collectively and gather at boundaries ([arXiv:0710.5101](https://arxiv.org/pdf/0710.5101), [arXiv:1302.5952](https://arxiv.org/abs/1302.5952)). My searches found no use of this behaviour for cleaning vessels.

The difference is directional motion. Pebbles and balls have no preferred heading, so they largely slosh back and forth. These scrubbers convert each swirl into net travel, interact through designed flocking forces, and remain captive.

## Competitive Landscape & Strategic Edge
Current options are rigid and collapsible jerrycans, lidded buckets with taps, and safe-storage vessels. Suppliers compete on resin weight, drop strength and freight volume, and treat cleaning as the user's problem, handled by hygiene promotion. Consumer bottle cleaners are separate items that can be lost, and are sized for bottles. Powered self-cleaning bottles need electronics and hold little water. The missed opportunity is that a cleaning tool never needing removal frees the designer to choose the safest opening. The edge here is a passive mechanism with no battery and no replaceable brush, made by injection moulding and overmoulding. It also works alongside the chlorine tablets, tap stands and distribution systems that agencies already use.

## Core Concept
**Container.** The HDPE body is a tapered cuboid: 270 × 270 mm base, 300 × 300 mm top, 270 mm high, 2.2 mm walls. Gross volume is about 21.9 L, giving 20 L usable after flock displacement and headspace. The 3.2° draft lets open bodies nest at roughly 45 mm pitch, so ten occupy about 675 mm of height. All internal edges have 25 mm fillets, and faces are smooth, without ribs or handle hollows. The scrubbers are dropped in at a regional hub. The lid is then hot-plate welded, or closed by a one-way snap over a flush silicone gasket with an internal step of 0.3 mm or less. The lid carries a 38 mm neck, a flush-plugged screw cap with a padlock eye, and moulded sockets that locate the container above. The tap sits on a 45° chamfer along the lower front edge, inside the cuboid envelope, so the container can rest on any face. A flush guard keeps scrubbers off the tap inlet, and a screened check valve admits air during dispensing.

**Scrubber.** Each body is 60 mm long, 45 mm wide and 22 mm thick, with a rounded nose. It cannot pass the 38 mm neck in any orientation. It has an open polypropylene frame of about 35 cm³ displaced volume and about 70 g mass, including a sealed, overmoulded ferrite cylinder (12 mm diameter × 30 mm, remanence about 0.38 T, moment about 1 A·m²) lying along the heading. Top and bottom each carry two smooth runners and eight silicone or TPV lamellae (Shore A 60–70, 0.3 mm tip, 38 mm wide), raked about 25° from the surface normal. Because the two faces are identical and share one heading, a flipped scrubber still works. A 6 mm flexible fringe reaches into the fillets. The elastomer is softer than HDPE, which should avoid the scratching grit can cause.

**Rule 0, propulsion.** The lamellae act as a friction ratchet. Moving forward, they trail and fold, and the runners carry most of the load. Pushed backward, they jam as struts, because wet elastomer friction (target 0.5 or more) exceeds tan 25° = 0.47. Design targets are a friction coefficient of 0.25 or less forward and 0.70 or more backward. The production check is a wet HDPE ramp: the scrubber must slide nose-down by 14° and hold tail-down to 35°. With 1 L of wash water (about 12 mm deep), buoyancy reduces each scrubber's contact load to about 0.52 N. It then slips forward above about 1.9 m/s² of wall acceleration and backward only above about 5.2 m/s². Hand-swirling in a 30 mm radius circle at 2 Hz gives:

a = Aω² = 0.03 × (12.57)² ≈ 4.7 m/s²

This lies inside the window. Integrating the slip over one cycle gives roughly 53–75 mm of net forward travel for an aligned scrubber. Circular swirling drives every heading in turn, whereas straight shaking favours one axis.

**Rules 1–3, flocking.** One dipole per scrubber encodes all three rules through the interaction energy:

U = (μ₀m²/4πr³)(1 − 3cos²θ), for parallel dipoles, where θ is the angle between heading and line of centres.

- *Cohesion:* neighbours within about 55° of the nose or tail attract, with about 0.04 N at 70 mm spacing.
- *Separation:* parallel neighbours side by side repel, so swaths do not stack. The soft fringe sets a minimum gap.
- *Alignment:* dipole torque, flank contact, and a friction centre placed 5–8 mm behind the centre of mass turn scrubbers toward a shared heading.

The attractive sector favours staggered echelons whose 45 mm swaths overlap. The magnetic force is deliberately weaker than the friction threshold (about 0.13 N) and the inertial drive (about 0.33 N). It steers scrubbers while they slip but cannot lock them. Antiparallel pairs do attract, but because their propulsion directions oppose, they shear apart.

**Coverage.** Eight scrubbers cover about 22 × 10³ mm², or 30% of the base, near the 30–40% coverage reported for flocking in one vibrated-disc system. Assume 53 mm travel per swirl and only 30% efficiency for misalignment and collisions. The flock then sweeps about 57 cm² per swirl. In 90 swirls (45 seconds), a 900 cm² face receives about 5.7 mean passes. If coverage were random, about 0.3% would be missed. Wall crowding would worsen this, so the procedure includes redistribution steps.

**Cleaning procedure (weekly, and before first use).**
1. Drain the container to the 1 L mark.
2. Add one 33 mg NaDCC tablet, giving about 20 mg/L free chlorine, and close the cap.
3. Hold the container (about 2.8 kg) on one face and swirl 6 cm circles, two per second, for 45 seconds. Reverse direction halfway.
4. Use gentle swirling for the first 15 seconds, when scrubbers should favour edges, then full tempo to draw them inward.
5. Turn to the next face, which re-scatters the flock. Repeat for all six faces, about 4.5 minutes in total.
6. Stand for 10 minutes, then drain through the tap, which disinfects the tap as well.

**Storage procedure.** Three containers rotate: one filling, one holding, one dispensing. Each is emptied before refilling, so old and new water never mix. The container collects as well as stores, removing the transfer step where contamination often occurs.

**What flocking does not do.** Flocking cannot disinfect water. The complete safety function needs three parts: flocking keeps walls clean, the closed neck and tap exclude hands and cups, and normal chlorination supplies the residual.

**Optional embodiment.** Copper-alloy or rechargeable N-halamine scrubbing surfaces could add contact disinfection. Risks are copper leaching (WHO guideline 2 mg/L), chlorine by-products and additional approvals, so the primary design omits them.

**Contribution from taste technologies.** The rearward-raked lamellae resemble the tongue's filiform papillae. Taste also sets a design limit: people reject strongly chlorinated water, so preserving a modest dose is preferable to raising it.

## Physics & Logical Feasibility
The user supplies all energy. Peak swirling force is about 2.8 kg × 4.7 m/s² ≈ 13 N. Lamella tips carrying 0.12 N at 0.5 friction over about 91 mm² apply roughly 0.6 kPa of shear, likely far above that of rinsing alone.

Chlorine decay follows C = C₀exp[−(k_b + k_w·A/V)t]. Here A/V is about 24 m⁻¹. Assuming clear water with k_b = 0.015 h⁻¹ and negligible wall demand, 1.0 mg/L falls to 0.2 mg/L in about 4.5 days. A fouled wall with k_w = 0.002 m/h shortens this to about 26 hours. These rate constants are illustrative assumptions, and turbid water will decay faster.

Critical prerequisites are achieving the friction ratio on wet HDPE and maintaining useful flock mixing at only eight scrubbers.

## Implementation Readiness & Key Constraints
Estimated readiness is TRL 2–3; every component process is established.

- **Months 0–6:** 3D-print scrubbers, run ramp tests, and film flocks in a transparent container. Compare magnetised, unmagnetised and non-directional versions.
- **Months 6–12:** Grow biofilm on HDPE coupons on all six faces, and measure removal against pebbles and rinsing.
- **Months 12–24:** Pilot tooling, drop, stack and leak tests, potable-material testing, and household trials.
- **Months 24–36:** Agency specification and regional production.

Proceed only if directional flocking outperforms an equal mass of non-directional scrubbers. The main challenges are lamella wear, creep under stacked loads, seam hygiene and users maintaining the correct tempo. A low-cost pendulum or song-based cue can teach two swirls per second. Estimated development cost is $3–6 million, far below the ceiling.

## Utility & Purpose
The design serves displaced families who collect treated water but lose its safety at home. A three-container set gives 60 L, above the 20–40 L kit level. For five people drinking 3 L each daily, this is four days of drinking water; at 15 L per person for all uses, it covers most of one day, so larger households need additional modules. Each filled container weighs about 22 kg, similar to a standard full jerrycan, and part-filling suits children or older carriers. Immediate users include camps, cholera responses, water-trucking programmes, and homes with intermittent supply. The locked cap and tap prevent dipping, while the captive flock makes cleaning possible without brushes, sand or access through the neck.

## Potential Applications & Impact
The same mechanism could clean rainwater drums, camp-kitchen containers, clinic water dispensers, backpack tanks, and food or milk cans where hand access is poor. Larger vessels could use a rocking cradle, and small tanks a low-power shaker. Researchers could use the transparent version as an inexpensive test bed for magnetic active matter in closed, three-dimensional containers.

The wider significance is an enabling principle: useful collective behaviour can be moulded into passive parts, without sensors, software or power. This could influence the cleaning of pipes, bioreactors and heat exchangers. For humanitarian standards, a proven version could shift attention from container volume alone to whether a safely closed container can be cleaned. Open publication would let regional moulders produce it without licensing.

## Market/Adoption Feasibility (If Applicable)
Estimated volume production cost is about $6 per container: $1.60 resin, $1 fittings, $2 for eight scrubbers, and the remainder for conversion and assembly. A 60 L set would cost about $18. That is more than basic jerrycans, so adoption depends on demonstrated lower contamination and longer service. Nested shipping reduces freight volume, but welding needs a regional hub; the snap lid suits dispersed distribution. Buyers would be UN agencies, NGOs, governments and local retailers. Existing tablets, tap stands and kit channels remain unchanged. If budgets are tight, agencies could supply one flocking container for drinking water alongside existing jerrycans for washing.

## Risk & Counterarguments
The strongest objection is that ordinary bristle balls may clean adequately; a direct comparison must settle this. Scrubbers may crowd at walls, jam, or lose their friction ratio through wear or scale. They add surface area where biofilm can grow, so open frames and chlorine soaking are essential. Users may skip a 4.5-minute task. A cracked scrubber could expose ferrite, and magnets are hazardous if swallowed. Captivity, sealed overmoulding, large size and avoidance of neodymium reduce that risk. Broken containers need collection for recycling. Permanent closure prevents visual inspection, so translucent HDPE is preferred. Materials need potable-water approval, such as NSF/ANSI/CAN 61 or national equivalents.

## Open Questions & Future Research Directions
Key questions are the minimum flock size, the best magnetic moment, and whether echelons actually form under human swirling. Tests should map radius, tempo, water depth and coverage, and measure missed area separately on faces, fillets and seams. Biofilm trials should use mixed natural communities and turbid water. Chlorine studies must measure wall demand before and after cleaning, rather than relying on assumed constants. Further work could examine whether walking with a part-filled container provides useful scrubbing, whether four larger scrubbers could cut cost, and whether split-body scrubbers could be inserted into existing jerrycans and locked open. Recycling methods should separate ferrite from polymer.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis, not a new physical principle. The closest cleaning art is US 9,681,742 (multiple shaken, removable bristle balls), [US 12,295,487](https://patents.justia.com/patent/12295487) and grit shaking. The closest physics is bristle-bot and polar-rod swarming. None of the excerpts reviewed disclosed the central combination: permanently captive, friction-ratcheted scrubbers driven by hand-swirling, each with one heading-aligned dipole giving cohesion, alignment and separation for wall sweeping. The distinction from the sibling tub is a mechanical cleaning mechanism rather than chlorine metering. Three searches of excerpts, not full claims, cannot prove absolute novelty.

## References & Prior Art Checks
- [Emergency WASH eCompendium, Household Water Container](https://www.emergency-wash.org/water/en/technologies/technology/household-water-container)
- [US 9,681,742, Small container scrubber](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9681742)
- [US 12,295,487, Bottle-cleaning utensil](https://patents.justia.com/patent/12295487)
- [US 9,393,389, Self cleaning shunt](https://patents.google.com/patent/US9393389B2/en) (externally driven magnetic brush)
- [Vibrated polar rods, arXiv:0710.5101](https://arxiv.org/pdf/0710.5101)
- [Giomi et al., bristle-bots, arXiv:1302.5952](https://arxiv.org/abs/1302.5952)
- [Walking grains, ESPCI](https://www.ec2m.espci.fr/home/research/active-matter/walking-grains.html) (30–40% flocking coverage)

**Prior art searched:**
1. "water storage container jerrycan captive internal scrubbing elements retained inside, cleaned by shaking, patent cleaning balls bottle interior biofilm": used the eCompendium and US 12,295,487.
2. "vibrated polar grains anisotropic friction directional bristles self-propelled collective motion flocking used for cleaning inner walls of closed container": used arXiv:0710.5101, arXiv:1302.5952 and the ESPCI page.
3. "patent self-cleaning water container captive magnetic scrubber bodies inside vessel cannot pass neck, inclined bristles ratchet locomotion when shaken, permanent magnets align multiple cleaning elements": used US 9,681,742 and US 9,393,389. The tool shortened this query, omitting the neck, ratchet and alignment terms.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/flocking-captive-scrubbers-for-a-narrow-neck-stackable-household-water-container)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-flocking-captive-scrubbers-for-a-narrow-neck-stackable-household-water-container)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-flocking-captive-scrubbers-for-a-narrow-neck-stackable-household-water-container)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Flocking-Captive-Scrubbers-for-a-Narrow-Neck-Stackable-Household-Water-Container.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Flocking-Captive-Scrubbers-for-a-Narrow-Neck-Stackable-Household-Water.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Flocking-Captive-Scrubbers-for-a-Narrow-Neck-Stackable-Household-Wat.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/h2DwUEz1hunTFYHFICWwlfZ08zdh6IZjjMpGeV6frUc)
- [View Implementation Guide on Arweave](https://arweave.net/_U-Ym0HLRl_zN8P1W378-0bGpJUUHPGMarX-YKdfDME)

**Suggested Citation:**
> Unpatentable.org (2026). *Flocking Captive Scrubbers for a Narrow-Neck Stackable Household Water Container.* Defensive Publication Series.
> https://unpatentable.org/innovation/flocking-captive-scrubbers-for-a-narrow-neck-stackable-household-water-container

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Water Treatment",
  "published": "2026-12-26",
  "arweave_main_tx": "h2DwUEz1hunTFYHFICWwlfZ08zdh6IZjjMpGeV6frUc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "_U-Ym0HLRl_zN8P1W378-0bGpJUUHPGMarX-YKdfDME",
  "value_unlocked": "$0.33B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
