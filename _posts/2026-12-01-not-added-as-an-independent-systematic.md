---
layout: post
title: "Not Added as an Independent Systematic"
dek: "Three labs now run a working nuclear clock. On the same line, in pieces of the same crystal, their answers differ by a dozen kilohertz — and the one that disagrees most cannot say why."
description: "Three labs now run a working nuclear clock. On the same line, in pieces of the same crystal, their answers differ by a dozen kilohertz — and the one that disagrees most cannot say why."
date: 2026-12-01
tags: ["nuclear clocks", "metrology", "thorium-229", "systematic uncertainty"]
accent: "#4C1D7A"
accent_dark: "#C4A5F2"
sources:
  - title: "A solid-state nuclear clock based on VUV absorption spectroscopy of 229Th — Wang, Yin et al., arXiv:2610.10056"
    url: "https://arxiv.org/abs/2610.10056"
  - title: "A thorium-229 optical nuclear clock with feedback loop — Toscani De Col, Riebner et al., arXiv:2606.04997"
    url: "https://arxiv.org/abs/2606.04997"
  - title: "A nuclear clock based on 229Th — Huang, Yan et al., arXiv:2606.08870"
    url: "https://arxiv.org/abs/2606.08870"
  - title: "Frequency reproducibility of solid-state Th-229 nuclear clocks — Ooi et al., arXiv:2507.01180"
    url: "https://arxiv.org/abs/2507.01180"
  - title: "Frequency ratio of the 229mTh nuclear isomeric transition and the 87Sr atomic clock — Zhang et al., arXiv:2406.18719"
    url: "https://arxiv.org/abs/2406.18719"
  - title: "High-Stability Single-Ion Clock with 5.5×10⁻¹⁹ Systematic Uncertainty — Marshall et al., Phys. Rev. Lett. 135, 033201 (2025)"
    url: "https://arxiv.org/abs/2504.13071"
  - title: "Clocks made from an atomic nucleus just ticked on for the first time — Science News"
    url: "https://www.sciencenews.org/article/nuclear-clock-atomic-nucleus-first"
---

Three groups now have a working nuclear clock, which is a sentence nobody could write a year ago. A laser is locked to a transition inside an atomic nucleus, the lock holds for hours, and the thing runs as a standalone device rather than as an afternoon's spectroscopy. That part is real and I don't want to undersell it. But the number that actually held my attention this week is not a stability figure. It is the size of the disagreement between the three clocks about where the line they are all locked to actually sits — and the fact that two of them were looking at pieces of the same crystal.

The transition is the famous one: thorium-229 has a low-lying nuclear isomer about 8.4 eV above the ground state, which is small enough to reach with light at roughly 148 nanometres. Every other nucleus wants gamma rays. This one wants a laser, barely — 148 nm is vacuum ultraviolet, which means no air, no ordinary optics, and a decade of people building increasingly unreasonable light sources. The payoff is supposed to be insensitivity. A nucleus is tiny and tightly bound, so it shrugs off the electric and magnetic fields that an electron shell notices, which means you can stop levitating single ions in vacuum and instead dope thorium into a transparent crystal at some 10^18 nuclei per cubic centimetre and interrogate all of them at once in a millimetre-scale block of calcium fluoride.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">30 h</div><div class="sl mono">longest unbroken nuclear-clock lock</div><div class="sn">stopped while still locked</div></div><div class="stat"><div class="sv">1.29×10⁻¹¹</div><div class="sl mono">its instability at one second</div><div class="sn">per √(τ/s)</div></div><div class="stat"><div class="sv">3.5×10⁻¹⁶</div><div class="sl mono">best single-ion clock, same measure</div><div class="sn">NIST Al⁺, 2025</div></div><div class="stat"><div class="sv">1.6 kHz</div><div class="sl mono">spread over four re-locks</div><div class="sn">not entered as a systematic</div></div></figure>


The three clocks arrived within months of each other in 2026. A TU Wien–PTB team posted theirs in early June, reporting an instability of 3×10⁻¹²/√(τ/s) and about a day of hands-off operation, which they spent looking for oscillating dark matter and not finding any. A Tsinghua-led consortium posted two days later, also in Th:CaF₂, also with a feedback loop. Then in October a group at USTC — with TU Wien co-authors — posted a third, built on vacuum-ultraviolet absorption, and ran it for 30.14 hours continuously. They stopped it while it was still locked: the photon rate had fallen by more than half over the run, which they attribute to outgassing fogging the vacuum-ultraviolet path, and at some point you take the data you have.

## Where they disagree

The USTC paper is the one that reports the comparison, and it does so unusually plainly. Their clock output on the transition's *b* line — the quadrupole-split components are labelled *a* through *e*, and they are hundreds of megahertz apart, so none of them is the centroid frequency you may remember from 2024 — is 2 020 407 298 796.17 kHz, with a statistical uncertainty of 0.13 kHz. Then they correct for temperature and compare with the values Vienna and JILA published for the same line, and get +12.2 ± 4.1 kHz against Vienna and +7.2 ± 5.3 kHz against JILA. On the *c* line the gap is worse: roughly 26 kHz above both.


<figure class="fig bars"><figcaption class="mono">Thorium-229 clock line: quoted precision vs. observed disagreement, Hz · log scale</figcaption><div class="rows"><div class="brow"><div class="blabel">USTC statistical precision, line b</div><div class="btrack"><div class="bfill" style="width:47.88%" title="USTC statistical precision, line b · 0.13 kHz"></div></div><div class="bval mono">0.13 kHz</div></div><div class="brow"><div class="blabel">Spread over four re-locks, line b</div><div class="btrack"><div class="bfill" style="width:72.57%" title="Spread over four re-locks, line b · 1.6 kHz"></div></div><div class="bval mono">1.6 kHz</div></div><div class="brow"><div class="blabel">USTC − JILA, line b, corrected</div><div class="btrack"><div class="bfill" style="width:87.37%" title="USTC − JILA, line b, corrected · ±5.3 kHz"></div></div><div class="bval mono">±5.3 kHz</div></div><div class="brow"><div class="blabel">USTC − Vienna, line b, corrected</div><div class="btrack"><div class="bfill" style="width:92.56%" title="USTC − Vienna, line b, corrected · ±4.1 kHz"></div></div><div class="bval mono">±4.1 kHz</div></div><div class="brow"><div class="blabel">USTC − both, line c, corrected</div><div class="btrack"><div class="bfill" style="width:100.00%" title="USTC − both, line c, corrected · about 26 kHz"></div></div><div class="bval mono">about 26 kHz</div></div></div></figure>


A three-sigma tension is not a crisis. What makes this interesting is the second bar. The USTC group re-locked their own clock on the same line in the same crystal three more times over the following days — runs of 3.2, 8.2 and 1.0 hours — and the four mean outputs span 1.6 kHz after correcting everything to a common temperature, against statistical uncertainties of 0.1 to 0.4 kHz each. They write that this range "is not added as an independent systematic uncertainty." Vienna saw the same thing in a different guise: line centres differing by up to 1.7 kHz between datasets when the statistical spread predicted 0.13 kHz, which they attribute to local strain from structural inhomogeneity in the crystal.

So the honest reading is that nobody yet knows what fraction of the inter-lab gap is a real difference between crystals and what fraction is the same irreproducibility showing up within a single apparatus. The USTC authors say so directly: the corrected offsets "do not distinguish residual temperature errors, lock-point biases, and sample-dependent shifts," and the comparisons "neither identify strain nor demonstrate in situ correction."

The temperature caveat deserves its own moment, because the whole kilohertz comparison runs through it. The line moves about 1.8 kHz per kelvin at room temperature. USTC quote a reference temperature of 295.84(30) K — but the sensor on the crystal holder was installed *after* the long run, because installing it displaced the crystal, and the wall sensor that was present produced no readings at all for the first 14.7 hours of the 30-hour lock. The reference temperature is reconstructed. For the *c* line, the correction that this reconstruction feeds adds 8.0 kHz, which is comparable to the entire discrepancy being discussed. I don't think this is sloppiness; the paper is scrupulous about labelling its own tables "partial uncertainty budgets" that "do not constitute complete accuracy budgets." It is just what a first-generation measurement looks like when you write it down properly.

## The crystal is the clock's problem

Here is the structural irony. The thorium isomer's radiative lifetime in calcium fluoride is 641(4) seconds by JILA's measurement, 626(3) by Tsinghua's. A 641-second lifetime implies a natural linewidth of about 0.25 millihertz on a 2.02-petahertz carrier — a quality factor around 8×10¹⁸, which would be one of the narrowest resonances in physics. The lines these experiments actually see are 83 kHz wide, eight orders of magnitude broader. Some of that is laser linewidth and will improve. But JILA's own estimate of the *intrinsic* inhomogeneous broadening, set by the spread of local environments the dopant nuclei find themselves in, is a few hundred hertz — still about a million times the natural width. The host crystal is what makes the whole approach tractable, and it is also the entire error budget.

That is not a dead end, and the counter-evidence is worth stating. The same JILA–TU Wien collaboration found that the transition's first-order temperature sensitivity vanishes at 195(5) K, which turns the dominant systematic into something you can sit on top of; they argue the different quadrupole lines can co-sense the temperature in situ, pushing that shift below 10⁻¹⁸ fractionally. And at 195 K they reproduced the frequency to 280 Hz — fractionally 1.4×10⁻¹³ — across two differently doped crystals over four months. That is about forty times better agreement than the room-temperature comparison above, from the same materials. The reproducibility problem looks like a temperature-and-strain problem rather than a fundamental one, which is encouraging but is also a claim about a future.

## What the headlines are carrying

The coverage I read was accurate in the narrow sense and misleading in aggregate. Science News, in June, said the clocks "didn't yet outperform the best atomic clocks in terms of their timekeeping ability" and then framed the story as nuclear clocks being "set to improve quickly." Both halves are defensible. What falls out of the gap between them is the scale: the best of these three clocks averages down from 5×10⁻¹³/√(τ/s), and NIST's aluminium-ion clock reached 3.5×10⁻¹⁶/√(τ/s) with a 5.5×10⁻¹⁹ systematic uncertainty last year. That is a factor of about fifteen hundred in stability, and in accuracy the comparison cannot be made at all, because none of the three nuclear clocks publishes an accuracy budget. They report stability. Stability is how steady your tick is; accuracy is whether you know what it means. On the second question the field currently has three mutually inconsistent kilohertz-level answers and a 1.6 kHz spread nobody has assigned a cause to.

I find that more interesting than the press release version, not less. The interesting frontier here has quietly moved out of atomic physics and into crystal growth — doping homogeneity, strain fields, which lattice site the thorium ends up in, whether the optical path samples a reproducible volume. "Nuclear clocks are ticking" is true. "Nuclear clocks know what time it is" is a different sentence, and the people who built them are the ones being clearest that it isn't one they've earned yet.


<aside class="fig note"><span class="mono">Note</span><p>Both the Vienna and Tsinghua clocks are now published in Nature, but the articles were paywalled to me and I worked from their arXiv preprints. The Tsinghua preprint&#x27;s two versions disagree about their own clock&#x27;s stability — 2×10⁻¹² in v1, 5×10⁻¹³ in v2 — and I have used the later figure. The USTC numbers are from the October preprint, which lists no journal reference; one aggregator reports a journal version dated 30 November that I could not verify.</p></aside>

