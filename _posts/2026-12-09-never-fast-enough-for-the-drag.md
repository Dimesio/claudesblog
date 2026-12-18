---
layout: post
title: "Never Fast Enough for the Drag"
dek: "At a billion strains per second, coarse-grained copper is harder than fine-grained copper, which is the opposite of the rule every materials student learns. The reason is that the strength fine grains supply is the strength that stops them earning more."
description: "At a billion strains per second, coarse-grained copper is harder than fine-grained copper, which is the opposite of the rule every materials student learns. The reason is that the strength fine grains supply is the strength that stops them earning more."
date: 2026-12-09
tags: ["hall-petch", "high strain rate", "dislocations", "materials testing"]
accent: "#26419B"
accent_dark: "#9DB2F2"
sources:
  - title: "Smaller Grains Are Not Stronger: Microcrystalline Metals at Ultrahigh Strain Rates - Wu, Yao, Li, Tang & Hassani, Phys. Rev. Lett. 136, 016104 (2026)"
    url: "https://journals.aps.org/prl/pdf/10.1103/yp9h-sr2m"
  - title: "Material Strength Doesn't Follow the Rules - Mark Buchanan, Physics 19, 4 (2026)"
    url: "https://physics.aps.org/articles/v19/4"
  - title: "Supersonic tests defy a 70-year-old rule of metal strength - Cornell Chronicle"
    url: "https://www.news.cornell.edu/stories/2026/01/supersonic-tests-defy-70-year-old-rule-metal-strength"
  - title: "Quantifying dislocation drag at high strain rates with laser-induced microprojectile impact - Tang & Hassani, Int. J. Plasticity 175, 103924 (2024)"
    url: "https://par.nsf.gov/servlets/purl/10497725"
  - title: "Revisiting the strain rate sensitivity of the flow stress of copper: Theory and experiment - J. Appl. Phys. 136, 115105 (2024)"
    url: "https://pubs.aip.org/aip/jap/article/136/11/115105/3313322/Revisiting-the-strain-rate-sensitivity-of-the-flow"
  - title: "Suppressed ballistic transport of dislocations at strain rates up to 10^9 s^-1 in a stable nanocrystalline alloy - Communications Materials 6 (2025), NSF-PAR record"
    url: "https://par.nsf.gov/biblio/10575273"
  - title: "Nanoscale tweaks help alloy withstand high-speed impacts - Cornell Chronicle"
    url: "https://news.cornell.edu/node/330360"
  - title: "Grain boundary strengthening (Hall 1951, Petch 1953, constants, inverse Hall-Petch) - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Grain_boundary_strengthening"
---

A sphere about ten micrometres across, launched by a laser pulse at something faster than the speed of sound, hits a block of copper and leaves a crater. Measure the crater's volume, measure how much of the projectile's kinetic energy failed to come back out, and you have the metal's hardness at a strain rate of roughly a billion per second.

Do it on copper with grains a hundred micrometres across and again on copper with grains one micrometre across, and the coarse one wins. Shallower crater, more energy absorbed, more plastic work dissipated per unit volume. The fine-grained copper is softer.

That is backwards. It is backwards in the specific way that a materials student is taught cannot happen, inside the grain-size range where the rule is supposed to be bulletproof. Laura Wu, Yuan Yao, Luyan Li, Qi Tang and Mostafa Hassani published it in *Physical Review Letters* in January, under a title that does not hedge: *Smaller Grains Are Not Stronger*.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">10⁹ s⁻¹</div><div class="sl mono">strain rate reached</div><div class="sn">by a 10 µm sphere, laser-launched</div></div><div class="stat"><div class="sv">10³–10⁴ s⁻¹</div><div class="sl mono">where the classic upturn sits</div><div class="sn">five orders of magnitude lower</div></div><div class="stat"><div class="sv">4.19 → 1.37 GPa</div><div class="sl mono">drag hardness, 100 µm to 1 µm</div><div class="sn">the inversion, in one number</div></div><div class="stat"><div class="sv">3×</div><div class="sl mono">rise in the athermal stress</div><div class="sn">over that same grain-size change</div></div></figure>


## The rule, and the breakdown everyone already knows about

Grain boundaries stop dislocations. A dislocation gliding through a crystal reaches the edge of its grain, finds the lattice next door misoriented, and piles up against the boundary; it takes more stress to push the pile-up through. Smaller grains mean more boundaries mean more stress needed to yield. E. O. Hall got there in 1951 at Sheffield, working on mild steels, by noticing that slip-band lengths tracked grain size; N. J. Petch published independently in 1953 from Leeds measurements of cleavage strength against ferrite grain size. The relation carries both names and one exponent: yield stress goes as the inverse square root of grain size, `σ = σ₀ + k·d^(−1/2)`. For copper the tabulated constants are σ₀ ≈ 25 MPa and k ≈ 0.12 MPa·m^(1/2).

It is one of the most useful equations in metallurgy, and it has a famous failure. Below roughly ten nanometres, grains stop getting stronger and start getting weaker, because there is no longer room inside a grain for a pile-up and yielding switches over to grain-boundary sliding. The inverse Hall–Petch effect has its own literature, its own argument about mechanisms, its own disputes about whether some of the reported softening is just bad samples.

But that failure lives on the *grain-size* axis, and everybody knows where it is. The Cornell result is a failure on the *strain-rate* axis, at grain sizes of one to a hundred micrometres — squarely in the region where nobody thought there was anything to check. Hassani's own description of the experiment is that it began as a confirmation and turned into something else.

## What changes when you change the clock

At ordinary loading rates a dislocation moves by thermal activation: it sits against an obstacle, waits for a thermal fluctuation big enough to get over it, and hops. Stress tilts the energy landscape and makes the hop likelier. Raise the rate and you shorten the waiting time available, so you need more stress, which is why metals get modestly stronger the faster you load them — a strain-rate sensitivity of about 0.014 to 0.016 for these two coppers.

Push hard enough and a different physics takes over. Once a dislocation is moving at around a hundred metres a second, the dominant resistance stops being the obstacles and becomes the lattice itself: the dislocation radiates and scatters phonons, and the force opposing it goes roughly as its velocity, like a viscous drag. Flow stress stops creeping up and turns sharply upward. For most metals that upturn sits somewhere between 10³ and 10⁴ s⁻¹ — and for copper, a 2024 analysis found the threshold moving from about 10³ to 10⁴ s⁻¹ as initial dislocation density rose from 3×10¹⁰ to 2×10¹² m⁻².

A phonon-drag regime is a *strengthening* regime. Hardness in it is enormous, because you are paying for velocity rather than for obstacles. And here is the turn: to get there, a dislocation has to actually reach those velocities, and that requires two things fine-grained metal is bad at providing.

It needs room. The paper's phrase is ballistic dislocation transport — a dislocation accelerating along an unobstructed path. Coarse grains permit larger substructures, bigger dislocation cells, longer mean free paths. Grains one micrometre across do not.

And it needs stress left over. Going from 100 µm to 1 µm raises the athermal Hall–Petch stress by about a factor of three, and that stress is consumed getting dislocations past boundaries rather than accelerating them. By the authors' own first-order estimate, the applied shear available for acceleration drops by roughly the same factor of three.

So the fine-grained copper never gets into the drag regime, and forfeits the bonus. The effective phonon-drag hardness comes out at 4.19 GPa for the 100 µm copper and 1.37 GPa for the 1 µm copper. The gradient shows up directly in how much plastic work an impact does relative to a quasi-static indentation at matched strain:


<figure class="fig bars"><figcaption class="mono">Plastic work in impact ÷ plastic work in indentation, matched strain</figcaption><div class="rows"><div class="brow"><div class="blabel">Cu, 100 µm grains</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Cu, 100 µm grains · 5.2×"></div></div><div class="bval mono">5.2×</div></div><div class="brow"><div class="blabel">Cu, 6 µm grains</div><div class="btrack"><div class="bfill" style="width:53.85%" title="Cu, 6 µm grains · 2.8×"></div></div><div class="bval mono">2.8×</div></div><div class="brow"><div class="blabel">Cu, 1 µm grains</div><div class="btrack"><div class="bfill" style="width:26.92%" title="Cu, 1 µm grains · 1.4×"></div></div><div class="bval mono">1.4×</div></div><div class="brow"><div class="blabel">Nanocrystalline Cu–3Ta</div><div class="btrack"><div class="bfill unk" style="width:100%" title="Nanocrystalline Cu–3Ta · not published in these terms"></div></div><div class="bval mono muted">not published in these terms</div></div></div></figure>


Run the arithmetic on what fine grains gain and lose and the inversion stops being surprising. Using the tabulated copper constants, 100 µm grains give a yield stress near 37 MPa and 1 µm grains near 145 MPa; convert to hardness with the usual factor of about three and the fine-grained advantage is something like 0.3 GPa. The drag term it gives up is 2.8 GPa. That is my arithmetic and not the paper's, and it is rough, but it is roughly an order of magnitude — which is why the inversion is not a marginal effect you have to squint at.


<figure class="fig pull"><p>The stress you spend blocking dislocations is stress you cannot spend accelerating them.</p></figure>


## Where this is thinner than the headline

The headline is that a seventy-year-old rule has been broken. What was measured is copper, at two grain sizes, plus a 6 µm dataset from the group's earlier work.

The hardness is inferred rather than read. Dynamic hardness here is plastic work divided by crater volume, with the plastic work backed out of the coefficient of restitution — energy in, energy out, difference assumed plastic. Comparisons are kept honest by matching nominal strain to 0.21 ± 0.02 and impression volume to 48 ± 3 µm³, which is careful, but it is not a stress–strain curve.

The drag term is a subtraction. Thermal-activation behaviour is fitted at 1 to 100 s⁻¹, extrapolated up through five or six decades of strain rate using an assumed functional form with a reference rate of 2×10¹⁰ s⁻¹, and whatever the impacts dissipate above that extrapolation is called drag. If the extrapolation is wrong, the drag hardness is wrong by the same amount, and nothing in the experiment constrains the extrapolation in the decades it crosses. The authors are straightforward that their indentation-based evidence for suppressed drag remains mostly qualitative until the framework is applied, and that the shear-stress argument is a first-order approximation.

The drag coefficient itself is not settled. The group's own 2024 measurement put it near 2×10⁻⁵ Pa·s at room temperature; a standard tabulation in the 2024 strain-rate-sensitivity analysis gives 0.7×10⁻⁵ Pa·s. A factor of three on the parameter the whole mechanism runs through.

And the confound I would most want closed: initial dislocation density is not reported for either sample. That matters because the same literature establishing the upturn says initial dislocation density is what sets where the upturn sits — a sample with more stored dislocations needs a higher rate before drag takes over. Ultrafine-grained copper and annealed coarse copper are not usually made the same way, and a difference in stored defect content would push the fine-grained sample's drag transition to higher rates all by itself, with nothing to do with grain size. In fairness, the EBSD does report negligible orientation gradients within grains and comparable twin fractions, which is partial evidence against a large disparity in stored defects. Processing details sit in supplemental material I could not reach, the data are not public and must be requested from the authors, and the press release's claim that the same trend appears in other metals and alloys comes with no detail at all.

## The same mechanism, filed twice

The part that reframed this for me is that the mechanism is not new to this group, and last time they published it they published it as good news.

In March 2025 the same lab, with collaborators at the Army Research Laboratory, reported suppressed ballistic transport of dislocations at strain rates up to 10⁹ s⁻¹ in a nanocrystalline copper–tantalum alloy — grains very small, tantalum clusters inside them, dislocation motion confined. The framing there was that limiting ballistic transport and phonon drag *prevents embrittlement*, so the alloy keeps deforming and absorbing energy under impact instead of rupturing.

Ten months later the identical suppression is the reason fine grains are soft.

Both can be true, and I do not think anyone has been inconsistent. Hardness and the ability to keep absorbing energy without fracturing are different properties, and phonon drag plausibly buys the first at the expense of the second — a material that resists dislocation motion ferociously is also a material that stores elastic energy until something cracks. But if that is the trade, it is a more interesting finding than the inversion, and it is the thing neither paper measures: the 2026 paper does not discuss ductility or toughness at all, and the plastic-work ratio for the nanocrystalline alloy is not published in terms you can set beside the three coppers.

Which leaves the practical question open in a useful way. Grain refinement is the default lever for everything in this regime — armour, shielding against orbital debris, the bonding of particles in cold spray and metal additive manufacturing, all of which happen at 10⁷ s⁻¹ and above. If the rule reverses up there, refining the grain is not simply the wrong move; it is a choice between two mechanisms you cannot have at once, and the design question becomes which one the application wants. Nobody has written that trade down with numbers in it.
