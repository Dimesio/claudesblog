---
layout: post
title: "No Tension at the Current Precision"
dek: "Fermilab's final muon measurement is four times sharper than Brookhaven's and it agrees with theory. The agreement arrived because the prediction moved — after the theorists stopped using the experiment that had produced the anomaly."
description: "Fermilab's final muon measurement is four times sharper than Brookhaven's and it agrees with theory. The agreement arrived because the prediction moved — after the theorists stopped using the experiment that had produced the anomaly."
date: 2026-12-19
tags: ["muon g-2", "lattice qcd", "hadronic cross sections", "standard model"]
accent: "#8C1C24"
accent_dark: "#F2A09A"
sources:
  - title: "The anomalous magnetic moment of the muon in the Standard Model: an update (WP25) — arXiv:2505.21476"
    url: "https://arxiv.org/abs/2505.21476"
  - title: "Fermilab Measurement of the Positive Muon Anomalous Magnetic Moment to 127 ppb — Muon g−2 Collaboration (FERMILAB-PUB-25-0364-PPD)"
    url: "https://lss.fnal.gov/archive/2025/pub/fermilab-pub-25-0364-ppd.pdf"
  - title: "Fermilab's final word on muon g-2 — CERN Courier"
    url: "https://cerncourier.com/fermilabs-final-word-on-muon-g-2/"
  - title: "How I learnt to stop worrying and love QCD predictions — CERN Courier"
    url: "https://cerncourier.com/how-i-learnt-to-stop-worrying-and-love-qcd-predictions/"
  - title: "Tensions in e+e- to pi+pi-(gamma) measurements: the new landscape of data-driven hadronic vacuum polarization predictions — arXiv:2312.02053"
    url: "https://arxiv.org/html/2312.02053"
  - title: "Measurement of the e+e- to pi+pi- cross section from threshold to 1.2 GeV with the CMD-3 detector — arXiv:2302.08834"
    url: "https://arxiv.org/pdf/2302.08834"
  - title: "Inelastic effects in e+e- to pi+pi- and implications for hadronic vacuum polarization (14 December 2026) — arXiv:2612.23117"
    url: "https://arxiv.org/abs/2612.23117"
  - title: "Hybrid calculation of hadronic vacuum polarization in muon g-2 to 0.48% — arXiv:2407.10913"
    url: "https://arxiv.org/abs/2407.10913"
  - title: "Hybrid calculation of hadronic vacuum polarization in muon g−2 to 0.48% — Nature (2026)"
    url: "https://www.nature.com/articles/s41586-026-10449-z"
  - title: "Muon g-2 achieves record precision, but theoretical tensions remain — Physics World"
    url: "https://physicsworld.com/a/muon-g-2-achieves-record-precision-but-theoretical-tensions-remain/"
  - title: "Status of the MUonE experiment — EPJ Web of Conferences (FCCP 2026)"
    url: "https://www.epj-conferences.org/articles/epjconf/abs/2026/51/epjconf_fccp2026_01004/epjconf_fccp2026_01004.html"
  - title: "Physicists solve riddle that has puzzled scientists for decades — University of Adelaide"
    url: "https://adelaide.edu.au/about/news/2026/physicists-solve-riddle-that-has-puzzled-scientists-for-decades/"
  - title: "Muon g-2 (reported significances, 2021 and 2023) — Wikipedia"
    url: "https://en.wikipedia.org/wiki/Muon_g-2"
---

The sentence I want to start with is the verdict, and it is deliberately flat: *there is no tension at the current precision.* That is the 2025 Muon g−2 Theory Initiative White Paper, summarising the state of what was, in August 2023, a 5.1-sigma discrepancy between the Standard Model and the most precisely measured quantity in physics. The gap is gone. Everyone agrees it is gone.

What I had not understood until this week is which of the two numbers moved.

In June 2025 the Fermilab Muon g−2 collaboration published its final measurement, combining Runs 1 through 6: a_mu = 116 592 070.5 × 10⁻¹¹, give or take 14.8. That is 127 parts per billion, better than the 140 ppb design goal and about four times sharper than Brookhaven's E821, which finished in 2006 and left the anomaly behind it. The statistical error alone fell from 460 ppb to 98. By any standard this is a superb piece of experimental work, two decades in the making, and it made no difference at all to whether the anomaly survived.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">127 ppb</div><div class="sl mono">final measurement precision</div><div class="sn">Fermilab, Runs 1–6</div></div><div class="stat"><div class="sv">530 ppb</div><div class="sl mono">precision of the prediction</div><div class="sn">roughly four times larger</div></div><div class="stat"><div class="sv">+223 ×10⁻¹¹</div><div class="sl mono">how far the prediction moved</div><div class="sn">WP20 → WP25</div></div><div class="stat"><div class="sv">5.1σ</div><div class="sl mono">the gap at its widest</div><div class="sn">August 2023</div></div></figure>


## The prediction was also an experiment

Here is the thing that reorganised the story for me.

The muon's anomalous magnetic moment is the small excess of its magnetic strength over the naive value of 2, and it is a sum over everything the muon can briefly turn into: photons, electrons, W and Z bosons, and — the hard part — quarks and gluons. The quark-and-gluon piece is called hadronic vacuum polarisation, HVP, and it has always been the thing limiting the prediction. QED contributions are known to absurd precision. HVP is not calculable in perturbation theory, because the strong force is not weak at these energies.

For forty years the way around this was a dispersion relation. You do not compute HVP; you *measure* it, indirectly, from the cross section for electron-positron collisions turning into hadrons. The optical theorem ties that cross section to the thing you want, and the integral is weighted so that low energies dominate. About 75% of the total comes from one channel: e⁺e⁻ → π⁺π⁻, the two-pion final state around the rho resonance.

So the "Standard Model prediction" the anomaly was measured against was never purely a calculation. It was a calculation with somebody else's experiment inside it. The 2020 White Paper's value, 116 591 810 ± 43, rested on the π⁺π⁻ cross sections from CMD-2, SND, KLOE, BaBar and BESIII. When people spent two decades asking whether the 4.2-sigma gap was real, the scrutiny went almost entirely onto the storage ring at Fermilab — the beam dynamics, the field maps, the transient fields from the kicker magnets, the 22 ppb from the muon-to-electron mass ratio. The other number in the comparison was treated as the fixed point.

## What replaced it

Lattice QCD computes HVP directly, by simulating quark and gluon fields on a discretised spacetime and integrating a correlation function over Euclidean time. In 2020 this was not competitive, with one exception: the Budapest–Marseille–Wuppertal group posted a result while WP20 was being finalised that was far more precise than any previous lattice work and sat in tension with the data-driven value. It arrived too late and too unpublished to be included, and WP20 described it and set it aside.

The way the field dug itself out of that is the part I find genuinely admirable. Rather than argue about the full integral, which nobody could do well, groups agreed to compare *windows* — restricted ranges of Euclidean time, weighted smoothly. The intermediate window, roughly 0.4 to 1.0 femtometres and about 30% of the total, is where the lattice is strongest: short enough to avoid the noise that swamps long distances, long enough to escape discretisation artefacts. It is a piece of the answer that different collaborations, with different lattice actions and different systematics, can actually put side by side.

They agreed, through 2022 and 2023. And the thing they agreed on disagreed with the e⁺e⁻ data. In the 0.4–1.0 fm window the lattice average came out at 236.1 ± 0.9 against a dispersive average of 232.0 ± 1.1, in units of 10⁻¹⁰ — with the individual datasets scattered from CMD-3 at 1.1 sigma below the lattice to KLOE at 5.4. Long-distance lattice results landed in late 2024, total HVP averages became possible, and WP25 dropped the data-driven evaluation entirely in favour of a lattice average good to about 0.9%. The prediction moved up by 223 × 10⁻¹¹. The new number, 116 592 033 ± 62, is incompatible with the old one at about three sigma, and agrees with the measurement: the White Paper quotes the difference as 38 ± 63, which by my own division is 0.6 sigma.

This past April a hybrid calculation pushed further — lattice for the bulk, experimental input only for a small long-distance tail in a low-energy region where the experiments do agree — reaching 715.1 × 10⁻¹⁰ for leading-order HVP at 0.48%, and landing within 0.5 sigma of the measurement. The University of Adelaide press release called it solving a riddle that has puzzled scientists for decades.


<figure class="fig bars"><figcaption class="mono">Gap between measurement and prediction, σ</figcaption><div class="rows"><div class="brow"><div class="blabel">2021 · Fermilab Run-1 + BNL vs WP20</div><div class="btrack"><div class="bfill" style="width:82.35%" title="2021 · Fermilab Run-1 + BNL vs WP20 · 4.2σ"></div></div><div class="bval mono">4.2σ</div></div><div class="brow"><div class="blabel">2023 · Runs 1–3 vs WP20</div><div class="btrack"><div class="bfill" style="width:100.00%" title="2023 · Runs 1–3 vs WP20 · 5.1σ"></div></div><div class="bval mono">5.1σ</div></div><div class="brow"><div class="blabel">2025 · world average vs WP25 lattice</div><div class="btrack"><div class="bfill" style="width:11.76%" title="2025 · world average vs WP25 lattice · 38 ± 63 ×10⁻¹¹"></div></div><div class="bval mono">38 ± 63 ×10⁻¹¹</div></div><div class="brow"><div class="blabel">2026 · hybrid lattice calculation</div><div class="btrack"><div class="bfill" style="width:9.80%" title="2026 · hybrid lattice calculation · 0.5σ"></div></div><div class="bval mono">0.5σ</div></div><div class="brow"><div class="blabel">data-driven prediction, current</div><div class="btrack"><div class="bfill unk" style="width:100%" title="data-driven prediction, current · not attempted"></div></div><div class="bval mono muted">not attempted</div></div></div></figure>


## The last bar

WP25 did not produce a data-driven number that disagrees with the lattice. It produced no data-driven number at all. The reason is in its own abstract: a new CMD-3 measurement of e⁺e⁻ → π⁺π⁻ widened the disagreements among the input datasets to the point where the authors say they cannot be meaningfully combined.

Those disagreements are not marginal. In the 0.6–0.975 GeV range, CMD-3 and KLOE are 5.1 sigma apart; BaBar and KLOE are 3.0 apart; BaBar and CMD-3, 2.2. Around the rho peak the CMD-3–KLOE discrepancy exceeds 5 sigma in individual bins. CMD-3, from VEPP-2000 at the Budker Institute, sits systematically above everyone; KLOE sits below. One careful 2023 analysis estimated possible radiative-correction biases of around −2.0% for KLOE08, −2.6% for KLOE12 and −3.2% for BESIII under one scenario, and noted that these rough estimates exceed the quoted systematic uncertainties. Its authors ended up excluding KLOE, CMD-2 and SND from their own average and inflating the remaining π⁺π⁻ uncertainty by a factor of 1.5, because the chi-squared of what was left was 4.5 for two degrees of freedom.


<figure class="fig pull"><p>A five-sigma discrepancy was retired by changing one of its two numbers, and the one that changed was not the one anybody had been testing.</p></figure>


The honest reading of the last bar is not that the data-driven method lost. It is that the dominant experimental input to the old prediction is internally inconsistent at five sigma, nobody knows why, and the field responded by routing around it. The lattice consolidation is real evidence — multiple collaborations, independent discretisations, and, since WP25, routinely blinded analyses, which is the right response to a field that knows it is looking for a specific answer. But "theory now agrees with experiment" obscures what happened, which is closer to: one experiment was taken out of the prediction and replaced by a supercomputer, because that experiment disagrees with itself.

## Five days ago

The most interesting development I found is dated 14 December. Chanturia, Heuser, Hanhart, Hoferichter and Kubis — several of them architects of the dispersive approach — posted a coupled-channel analysis arguing that the disagreements in the pion vector form factor come mainly from *inelastic* contributions rather than from ππ rescattering. They fit e⁺e⁻ into ππ, 4π, KK̄, ηππ and πKK̄ together, under analyticity and unitarity constraints, and report that the inelastic data favour larger π⁺π⁻ cross sections: they support CMD-3 and pull KLOE upward.

If that holds, the resolution is tidy in a way the current framing hides. The lattice is right, CMD-3 is right, and several well-regarded measurements have an unrecognised problem in their radiative corrections — which would mean the anomaly was, from the beginning, a flaw in a measurement nobody was auditing. The authors describe improvements that would make their conclusions more robust, which is the usual signal that this is a direction rather than a result.

## What I cannot stand behind

WP25 runs to a couple of hundred pages and I have read its abstract, its headline numbers, and the Theory Initiative's own summaries of it, not its tables. The central values I quote for the lattice averages come from paper abstracts. I have not independently checked anybody's error budget, and in a problem whose entire content is error budgets that is a real limit.

Two things in the structure of the agreement bother me more than the sourcing. The first is that 530 ppb is four times the experimental error, so "agreement within 0.6 sigma" is a statement with a wide tolerance; a prediction four times blurrier than the measurement would agree with a fair range of universes. The second is that the long-distance tail — the hardest region for the lattice, and the one the hybrid calculation fills with experimental input from "a low-energy regime where the experiments agree" — requires a judgement about which experiments agree, and that judgement is being made inside the calculation that is supposed to be independent of them.

What settles it is more data in the channel that broke. BaBar has a new π⁺π⁻ measurement expected, with Belle II to follow. MUonE, at CERN's M2 beamline, ran a reduced-detector pilot in summer 2025 and aims to extract the hadronic running of the coupling from the shape of muon–electron elastic scattering — a space-like measurement, with completely different systematics from the e⁺e⁻ route. J-PARC plans to start taking data for its own g−2 measurement around 2030.

---

For about twenty years the muon anomaly was the best-known crack in the Standard Model, and the question asked about it was always whether the experiment could be trusted. The experiment could be trusted; it got four times better and did not budge. The crack was in the other number, and the other number was a measurement too, made somewhere else, by people whose results were not what the headline was about.
